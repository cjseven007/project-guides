# Deploying Fast API on Google Cloud Run

---- 
- [Deploying Fast API on Google Cloud Run](#deploying-fast-api-on-google-cloud-run)
  - [1.0 Prerequisites](#10-prerequisites)
  - [2.0 Build and Test a Local Docker Image](#20-build-and-test-a-local-docker-image)
  - [3.0 Build an image in Artifact Registry](#30-build-an-image-in-artifact-registry)
    - [Option 1: Tag \& push your local image to Artifact Registry](#option-1-tag--push-your-local-image-to-artifact-registry)
    - [Option 2: Build in the cloud with Cloud Build (recommended for native deps)](#option-2-build-in-the-cloud-with-cloud-build-recommended-for-native-deps)
  - [4.0 Deploy on Cloud Run (Console UI)](#40-deploy-on-cloud-run-console-ui)


## 1.0 Prerequisites
Visit the ```Facial Recognition with InsightFace and FastAPI``` project for the source code.

Ensure that the ```Dockerfile``` and ```entrypoint.sh``` is ready.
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

## 2.0 Build and Test a Local Docker Image
**Prerequisites:** Docker Desktop installed and running.
1. From the project root (where your ```Dockerfile``` is):
```bash
docker build -t face-api:local .
```
2. Run the container (choose ONE env approach):
- Option 1: pass an ```.env``` file (easiest):
```bash
docker run --rm -p 8080:8080 \
  --env-file .env \
  -e PORT=8080 \
  face-api:local
```
- Option 2: set envs explicitly
```bash
docker run --rm -p 8080:8080 \
  -e PORT=8080 \
  -e DB_HOST=<your-db-host-or-host.docker.internal> \
  -e DB_PORT=3306 \
  -e DB_USER=face_ro \
  -e DB_PASS=123456 \
  -e DB_NAME=bethere \
  -e MODEL_NAME=buffalo_l \
  -e DEFAULT_THRESHOLD=0.45 \
  -e CORS_DEV=1 \
  face-api:local
```
> If your MySQL is on your laptop, use ```DB_HOST=host.docker.internal``` (Windows/macOS).
Container logs should show Uvicorn on ```0.0.0.0:8080```.

3. Test the container:
```bash
curl http://127.0.0.1:8080/health

curl -X POST http://127.0.0.1:8080/embed \
  -F "image=@/absolute/path/to/face.jpg"

curl -X POST http://127.0.0.1:8080/identify \
  -F "image=@/absolute/path/to/face.jpg" \
  -F "threshold=0.45"
```

## 3.0 Build an image in Artifact Registry
Ensure that ```Google Cloud CLI``` is installed in your local machine.
### Option 1: Tag & push your local image to Artifact Registry
1. Set variables (adjust region/repo names):
```bash
REGION=asia-southeast1
PROJECT=$(gcloud config get-value project)
REPO=face-api
IMAGE_URI="$REGION-docker.pkg.dev/$PROJECT/$REPO/face-api:manual"
```
2. Create the repository (one-time; safe to re-run):
```bash
gcloud services enable artifactregistry.googleapis.com
gcloud artifacts repositories create $REPO \
  --repository-format=docker \
  --location=$REGION || true
```
3. Auth Docker to push:
```bash
gcloud auth configure-docker $REGION-docker.pkg.dev
```
4. Tag & push your existing local image:
```bash
docker tag face-api:local $IMAGE_URI
docker push $IMAGE_URI
```
Once done, your image should show in Artifact Registry.

### Option 2: Build in the cloud with Cloud Build (recommended for native deps)
This compiles any native parts (e.g., ```insightface```) on Google’s infra, matching Cloud Run CPUs.
1. In **Cloud Shell**, (Console top bar → “>_” icon), go to your project folder containing ```Dockerfile```, ```requirements.txt```, and ```app/```. *If does not exist, pull the source code into the Cloud Shell.*
2. Enable services & create repo (one-time):
```bash
REGION=asia-southeast1
PROJECT=$(gcloud config get-value project)
REPO=face-api
IMAGE_URI="$REGION-docker.pkg.dev/$PROJECT/$REPO/face-api:cloud"

gcloud services enable run.googleapis.com artifactregistry.googleapis.com cloudbuild.googleapis.com
gcloud artifacts repositories create $REPO --repository-format=docker --location=$REGION || true
```
3. Build & push (Cloud Build reads your ```Dockerfile```):
```bash
gcloud builds submit --tag "$IMAGE_URI" .
```
When it says ```SUCCESS```, your image is in Artifact Registry.

## 4.0 Deploy on Cloud Run (Console UI)
1. Open Cloud Run
- In Google Cloud Console, left nav → Cloud Run → Create service.
2. Choose your container image
- “Deploy one revision from an existing container image”.
- Click Select → Artifact Registry → pick your repo and image (e.g., ```asia-southeast1-docker.pkg.dev/<PROJECT>/face-api/face-api:cloud```).
- Service name: ```face-api```
- Region: your region (e.g., ```asia-southeast1```).
- Authentication: Allow unauthenticated (if you want a public URL).
3. Container settings
- Container port: ```8080``` (must match your uvicorn ```--port ${PORT}```).
- Click Container(s), variables & secrets, connections (the expandable section).
4. Resources (first deployment)
- CPU: 1 vCPU
- Memory: 2 GiB (safe for first run; you can tune down later)
- Request concurrency: 4 (InsightFace is CPU-heavy)
- Timeout: 300 s (first cold start may download/init the model)
- CPU allocation: enable Startup CPU boost (if shown)
- Minimum instances: 0 (set 1 later if you want fewer cold starts)
- Maximum instances: Optional (e.g., 3–10)
5. Environment variables → Add variable
```ini
DB_HOST=<your-db-host>     # IP/DNS of your MySQL
DB_PORT=3306
DB_USER=<your-user>
DB_PASS=<your-password>
DB_NAME=<your-db>
MODEL_NAME=buffalo_l      # start with smaller model; you can switch to buffalo_l later
DEFAULT_THRESHOLD=0.45
CORS_DEV=0

# Keep native libs from oversubscribing CPU threads:
OMP_NUM_THREADS=1
OPENBLAS_NUM_THREADS=1
MKL_NUM_THREADS=1
```
6. Deploy
- Click Create / Deploy.
- Wait until status is Ready; copy the Service URL.

7. Quick test
From your local machine:
```bash
# Health
curl https://<SERVICE-URL>/health

# Embed (use a real face image)
curl -X POST https://<SERVICE-URL>/embed \
  -F "image=@/absolute/path/to/face.jpg"

# Identify
curl -X POST https://<SERVICE-URL>/identify \
  -F "image=@/absolute/path/to/face.jpg" \
  -F "threshold=0.45"
```