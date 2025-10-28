# Facial Recognition with InsightFace and FastAPI

---
- [Facial Recognition with InsightFace and FastAPI](#facial-recognition-with-insightface-and-fastapi)
  - [1.0 Folder Structure](#10-folder-structure)
  - [2.0 Required Dependencies](#20-required-dependencies)
  - [3.0 Helper Code](#30-helper-code)
  - [4.0 Routes Code](#40-routes-code)
  - [5.0 Main Code](#50-main-code)
  - [6.0 ```.env``` File](#60-env-file)
  - [7.0 Test in Local Host](#70-test-in-local-host)
  - [8.0 Preparing for Docker](#80-preparing-for-docker)
  - [9.0 Additional](#90-additional)

## 1.0 Folder Structure
```
facerec
|-app
|   |-routes
|   |   |- debug.py
|   |   |- embed.py
|   |   |- health.py
|   |   |- identify.py
|   |-services
|   |   |- face.py
|   |-config.py
|   |-db.py
|   |-main.py
|   |-schemas.py
|-.dockerignore
|-.env
|-.gitignore
|-Dockerfile
|-entrypoint.sh
|-requirements.txt
```

## 2.0 Required Dependencies
```requirements.txt```
```txt
fastapi
uvicorn[standard]
python-multipart
numpy
opencv-python-headless
pymysql
python-dotenv
insightface
cryptography
onnxruntime
```
Create a virtual environment in your root directory and activate it:
```bash
python -m venv .venv
.venv\Scripts\activate
```
Install all the dependecies:
```bash
pip install -r requirements.txt
```

## 3.0 Helper Code
```config.py```
```python
import os
from dotenv import load_dotenv

load_dotenv()


class Settings:
    DB_HOST: str = os.getenv("DB_HOST", "127.0.0.1")
    DB_PORT: int = int(os.getenv("DB_PORT", "3306"))
    DB_USER: str = os.getenv("DB_USER", "face_ro")
    DB_PASS: str = os.getenv("DB_PASS", "123456")
    DB_NAME: str = os.getenv("DB_NAME", "bethere")

    MODEL_NAME: str = os.getenv("MODEL_NAME", "buffalo_l")
    EMB_DIM: int = 512
    DEFAULT_THRESHOLD: float = float(os.getenv("DEFAULT_THRESHOLD", "0.45"))

    CORS_DEV: bool = os.getenv("CORS_DEV", "1") == "1"


settings = Settings()
```

```db.py```
```python
# app/db.py
import json
import numpy as np
import base64
import pymysql
from typing import List, Tuple, Optional
from pymysql.cursors import DictCursor
from app.config import settings


def db_conn():
    return pymysql.connect(
        host=settings.DB_HOST,
        port=settings.DB_PORT,
        user=settings.DB_USER,
        password=settings.DB_PASS,
        database=settings.DB_NAME,
        cursorclass=DictCursor,
        autocommit=True,
        charset="utf8mb4",
    )


def emb_to_b64(emb: np.ndarray) -> str:
    """Encode float32 embedding (shape [512]) to base64 bytes for transport."""
    return base64.b64encode(emb.astype(np.float32).tobytes()).decode("ascii")


def b64_to_emb(b64: str, dim: int) -> Optional[np.ndarray]:
    """Decode base64 back to float32 vector. (Kept for completeness; JSON is the DB source of truth now.)"""
    try:
        raw = base64.b64decode(b64.encode("ascii"))
        vec = np.frombuffer(raw, dtype=np.float32)
        if vec.shape[0] != dim:
            return None
        return vec
    except Exception:
        return None


def insert_embedding(employee_id: int, emb: np.ndarray, model: str) -> int:
    """
    Inserts an embedding as a JSON array (512 floats) into face_embeddings.vector (JSON).
    """
    # ensure float (py) not numpy types so json.dumps is clean
    vec_list = [float(x) for x in emb.tolist()]
    sql = """
    INSERT INTO face_embeddings (employee_id, model, vector)
    VALUES (%s, %s, %s)
    """
    with db_conn() as conn:
        with conn.cursor() as cur:
            cur.execute(sql, (employee_id, model, json.dumps(vec_list)))
            return cur.lastrowid


def load_all_embeddings(model: str, dim: int) -> List[Tuple[int, np.ndarray]]:
    """
    Loads (employee_id, emb) from JSON column. Ensures L2-normalized vectors.
    """
    sql = "SELECT employee_id, vector FROM face_embeddings WHERE model = %s"
    out: List[Tuple[int, np.ndarray]] = []
    with db_conn() as conn:
        with conn.cursor() as cur:
            cur.execute(sql, (model,))
            rows = cur.fetchall()
    for r in rows:
        eid = int(r["employee_id"])
        try:
            vec_list = r["vector"] if isinstance(
                r["vector"], list) else json.loads(r["vector"])
        except Exception:
            continue
        v = np.asarray(vec_list, dtype=np.float32)
        if v.shape[0] != dim:
            continue
        # normalize to be safe
        n = np.linalg.norm(v)
        if n > 0:
            v = v / n
        out.append((eid, v))
    return out
```

```schemas.py```
```python
from typing import Optional
from pydantic import BaseModel


class EmbedResponse(BaseModel):
    ok: bool
    model: str
    dim: int
    embedding_b64: str
    embedding: list[float]


class IdentifyResponse(BaseModel):
    ok: bool
    match: Optional[int]
    score: Optional[float]
    threshold: float


class EnrollResponse(BaseModel):
    ok: bool
    employee_id: int
    model: str
    dim: int
    row_id: int
```

```face.py```
```python
from typing import Optional
import numpy as np
import cv2
from insightface.app import FaceAnalysis

from app.config import settings

_face_app = None  # singleton


def init_face_app():
    global _face_app
    if _face_app is None:
        _face_app = FaceAnalysis(name=settings.MODEL_NAME)
        # CPU for local dev
        _face_app.prepare(ctx_id=-1, det_size=(320, 320))
    return _face_app


def image_bytes_to_bgr(image_bytes: bytes):
    arr = np.frombuffer(image_bytes, dtype=np.uint8)
    return cv2.imdecode(arr, cv2.IMREAD_COLOR)  # BGR image


def embed_from_image_bytes(image_bytes: bytes) -> Optional[np.ndarray]:
    app = init_face_app()
    img = image_bytes_to_bgr(image_bytes)
    if img is None:
        return None
    faces = app.get(img)
    if not faces:
        return None
    faces.sort(key=lambda f: (f.bbox[2]-f.bbox[0])
               * (f.bbox[3]-f.bbox[1]), reverse=True)
    emb = faces[0].normed_embedding  # already L2-normalized (float32, len=512)
    if emb is None or len(emb) != settings.EMB_DIM:
        return None
    return emb.astype(np.float32)
```

## 4.0 Routes Code
```debug.py```
```python
from fastapi import APIRouter, UploadFile, File, Form, HTTPException
from app.schemas import EnrollResponse
from app.services.face import embed_from_image_bytes
from app.db import insert_embedding
from app.config import settings

router = APIRouter(prefix="/debug", tags=["debug"])


@router.post("/enroll", response_model=EnrollResponse)
async def enroll(
    employee_id: int = Form(...),
    image: UploadFile = File(...),
):
    """
    Generates an embedding for `image` and inserts it to `face_embeddings`.
    Use only for local/manual testing.
    """
    data = await image.read()
    emb = embed_from_image_bytes(data)
    if emb is None:
        raise HTTPException(
            status_code=422, detail="No face detected or bad image")

    row_id = insert_embedding(employee_id, emb, settings.MODEL_NAME)
    return EnrollResponse(
        ok=True,
        employee_id=employee_id,
        model=settings.MODEL_NAME,
        dim=settings.EMB_DIM,
        row_id=row_id,
    )
```

```embed.py```
```python
from fastapi import APIRouter, UploadFile, File, HTTPException
from app.services.face import embed_from_image_bytes
from app.schemas import EmbedResponse
from app.db import emb_to_b64
from app.config import settings

router = APIRouter(prefix="", tags=["embed"])


@router.post("/embed", response_model=EmbedResponse)
async def embed(image: UploadFile = File(...)):
    data = await image.read()
    emb = embed_from_image_bytes(data)
    if emb is None:
        raise HTTPException(
            status_code=422, detail="No face detected or bad image")
    return EmbedResponse(
        ok=True,
        model=settings.MODEL_NAME,
        dim=settings.EMB_DIM,
        embedding_b64=emb_to_b64(emb),
        embedding=[float(x) for x in emb.tolist()],
    )
```

```health.py```
```python
from fastapi import APIRouter

router = APIRouter(prefix="/health", tags=["health"])


@router.get("")
def health():
    return {"ok": True, "service": "face", "status": "healthy"}
```

```identify.py```
```python
from fastapi import APIRouter, UploadFile, File, Form
import numpy as np

from app.schemas import IdentifyResponse
from app.services.face import embed_from_image_bytes
from app.db import load_all_embeddings
from app.config import settings

router = APIRouter(prefix="", tags=["identify"])


def cosine(a: np.ndarray, b: np.ndarray) -> float:
    return float(np.dot(a, b))  # L2-normalized, so dot == cosine


@router.post("/identify", response_model=IdentifyResponse)
async def identify(
    image: UploadFile = File(...),
    threshold: float = Form(settings.DEFAULT_THRESHOLD),
):
    data = await image.read()
    q = embed_from_image_bytes(data)
    if q is None:
        return IdentifyResponse(ok=True, match=None, score=None, threshold=threshold)

    # load gallery
    gallery = load_all_embeddings(settings.MODEL_NAME, settings.EMB_DIM)
    if not gallery:
        return IdentifyResponse(ok=True, match=None, score=None, threshold=threshold)

    # top-1
    best_id, best_score = None, -1.0
    for eid, emb in gallery:
        s = cosine(q, emb)
        if s > best_score:
            best_id, best_score = eid, s

    if best_score >= threshold:
        return IdentifyResponse(ok=True, match=best_id, score=best_score, threshold=threshold)
    else:
        return IdentifyResponse(ok=True, match=None, score=best_score, threshold=threshold)
```

## 5.0 Main Code
```main.py```
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.config import settings
from app.routes import health, embed, identify, debug
from app.services.face import init_face_app

app = FastAPI(title="Face Service (Minimal)")

# Warm up model on start (CPU ctx_id=-1 is inside service)
init_face_app()

if settings.CORS_DEV:
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["http://localhost", "http://127.0.0.1",
                       "http://localhost:5173", "http://localhost:8000"],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

app.include_router(health.router)
app.include_router(embed.router)
app.include_router(identify.router)
app.include_router(debug.router)  # local testing helpers
```

## 6.0 ```.env``` File
```.env
DB_HOST=host
DB_PORT=3306
DB_USER=db_user
DB_PASS=db_pass
DB_NAME=db_name
MODEL_NAME=buffalo_l
DEFAULT_THRESHOLD=0.45
CORS_DEV=1
```

## 7.0 Test in Local Host
Run the app:
```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```
Smoke test:
```bash
# Health
curl http://127.0.0.1:8000/health

# Embed (send an actual face image)
curl -X POST http://127.0.0.1:8000/embed \
  -F "image=@/absolute/path/to/face.jpg"

# Identify
curl -X POST http://127.0.0.1:8000/identify \
  -F "image=@/absolute/path/to/face.jpg" \
  -F "threshold=0.45"
```

> Windows tip: use ```curl.exe``` and full Windows paths, e.g. ```curl.exe -X POST http://127.0.0.1:8000/embed -F "image=@C:\path\to\face.jpg"```


## 8.0 Preparing for Docker
```.dockerignore```
```
.git
.gitignore
.DS_Store
.vscode
.idea
__pycache__/
*.py[cod]
*.log
.venv
venv
.env
.env.*
.insightface/
models/
dist
build
data/
```
```Dockerfile```
```Dockerfile
FROM python:3.10-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    INSIGHTFACE_HOME=/models \
    OMP_NUM_THREADS=1 \
    OPENBLAS_NUM_THREADS=1 \
    MKL_NUM_THREADS=1

# Runtime + build deps (g++ needed to build insightface face3d)
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 \
    libglib2.0-0 \
    build-essential \
    python3-dev \
    cmake \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy requirements first for layer caching
COPY requirements.txt .

# Upgrade pip, install core deps explicitly, then the rest
# (Do NOT force --only-binary here; allow source builds in Cloud Build)
RUN pip install --upgrade pip \
    && pip install "numpy<2.0" "onnxruntime>=1.16,<1.20" \
    && pip install -r requirements.txt

# Copy app code
COPY app ./app

# JSON-form entrypoint; avoids the CMD warning and forwards signals cleanly
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```
```entrypoint.sh```
```sh
#!/usr/bin/env bash
set -euo pipefail
PORT="${PORT:-8080}"
exec uvicorn app.main:app --host 0.0.0.0 --port "$PORT"
```

## 9.0 Additional
```.gitignore```
```
# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
*.so
*.egg-info/
.eggs/
dist/
build/
pip-wheel-metadata/
.venv/
venv/
ENV/
env/
.python-version
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
coverage.xml
htmlcov/
.ipynb_checkpoints/

# Editors/OS
.DS_Store
Thumbs.db
.idea/
.vscode/

# Env & secrets
.env
.env.*
!.env.example

# Logs & tmp
*.log
logs/
tmp/
.cache/

# InsightFace & model caches (optional but recommended)
.insightface/
models/


data/
```