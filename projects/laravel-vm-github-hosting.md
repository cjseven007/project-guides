# Deploying Laravel on Google Cloud VM via GitHub Actions (Ubuntu 22.04 + Apache + PHP-FPM)

---

- [Deploying Laravel on Google Cloud VM via GitHub Actions (Ubuntu 22.04 + Apache + PHP-FPM)](#deploying-laravel-on-google-cloud-vm-via-github-actions-ubuntu-2204--apache--php-fpm)
  - [Overview](#overview)
  - [1.0 Prerequisites](#10-prerequisites)
  - [2.0 VM: Install Apache + PHP-FPM](#20-vm-install-apache--php-fpm)
  - [3.0 VM: Create deploy user \& app directory](#30-vm-create-deploy-user--app-directory)
  - [4.0 VM: Add your SSH public key to ```deployer```](#40-vm-add-your-ssh-public-key-to-deployer)
  - [5.0 VM: Apache vhost (HTTP first)](#50-vm-apache-vhost-http-first)
  - [6.0 VM: Create production ```.env``` (kept on server)](#60-vm-create-production-env-kept-on-server)
  - [7.0 GitHub repo: add Actions secrete](#70-github-repo-add-actions-secrete)
  - [8.0 GitHub Actions workflow](#80-github-actions-workflow)
  - [9.0 HTTPS (Let's Encrypt)](#90-https-lets-encrypt)
  - [10.0 Troubleshooting](#100-troubleshooting)
    - [10.1 How to update the ```.env``` on the VM](#101-how-to-update-the-env-on-the-vm)
    - [10.2 Apache default page shows](#102-apache-default-page-shows)
    - [10.3 HTTPS redirect in Apache](#103-https-redirect-in-apache)



## Overview
- **Build in CI**: Composer install + Vite build in GitHub Actions
- **Ship artifact**: Upload tarball to VM via SSH
- **Deploy on VM**: Sync into ```/var/www/laravel```, reuse server ```.env```
- **Stack**: Ubuntu 22.04, Apache + PHP-FPM 8.2 (no Composer/ Node on VM)

## 1.0 Prerequisites
- Google Compute Engine VM (Ubuntu 22.04) with External IP
- Firewall allows TCP 22 (SSH) and 80/443 (HTTP/ HTTPS)
- Domain (optional): pointed to VM (e.g., Cloudflare)
- Local machine with an SSH keypair

## 2.0 VM: Install Apache + PHP-FPM
```bash
# PHP 8.2 + common extensions
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt -y install php8.2 php8.2-fpm php8.2-cli php8.2-mbstring php8.2-xml php8.2-curl \
  php8.2-zip php8.2-mysql php8.2-intl php8.2-bcmath unzip

# Apache + FPM glue
sudo apt -y install apache2 libapache2-mod-fcgid
sudo a2enmod proxy_fcgi setenvif rewrite headers
sudo a2enconf php8.2-fpm
sudo systemctl enable --now php8.2-fpm apache2
```

## 3.0 VM: Create deploy user & app directory
```bash
# Dedicated CI user
sudo adduser deployer
sudo usermod -aG www-data deployer

# App location
sudo mkdir -p /var/www/laravel
sudo chown -R deployer:www-data /var/www/laravel
sudo chmod -R 775 /var/www/laravel
```

## 4.0 VM: Add your SSH public key to ```deployer```
On your local machine (Windows example):
```powershell
ssh-keygen -t ed25519 -C "github-actions" -f C:\Users\USER\.ssh\gce_deploy
type C:\Users\USER\.ssh\gce_deploy.pub  # copy this line
```
On the VM:
```bash
sudo -u deployer mkdir -p /home/deployer/.ssh
sudo -u deployer chmod 700 /home/deployer/.ssh
# paste your public key into authorized_keys:
sudo bash -c 'cat >> /home/deployer/.ssh/authorized_keys' <<'KEY'
ssh-ed25519 AAAA... your-comment
KEY
sudo chown deployer:deployer /home/deployer/.ssh/authorized_keys
sudo chmod 600 /home/deployer/.ssh/authorized_keys
```
Test from local:
```powershell
ssh -i "C:\Users\USER\.ssh\gce_deploy" deployer@<VM_EXTERNAL_IP> "echo ok"
```

## 5.0 VM: Apache vhost (HTTP first)
```bash
sudo tee /etc/apache2/sites-available/your-domain.conf >/dev/null <<'CONF'
<VirtualHost *:80>
    ServerName your-domain.tld
    ServerAlias www.your-domain.tld
    DocumentRoot /var/www/laravel/public

    <Directory /var/www/laravel/public>
        AllowOverride All
        Require all granted
    </Directory>

    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php/php8.2-fpm.sock|fcgi://localhost/"
    </FilesMatch>

    ErrorLog ${APACHE_LOG_DIR}/laravel_error.log
    CustomLog ${APACHE_LOG_DIR}/laravel_access.log combined
</VirtualHost>
CONF

sudo a2ensite your-domain.conf
sudo a2dissite 000-default.conf 2>/dev/null || true
sudo apachectl configtest && sudo systemctl restart apache2
```
> If you don’t have a domain yet, set ```ServerName``` to the VM IP or keep this as the default site that serves ```/var/www/laravel/public```.


## 6.0 VM: Create production ```.env``` (kept on server)
```bash
sudo -u deployer bash -c 'cat > /var/www/laravel/.env' <<'ENV'
APP_NAME=Laravel
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=http://your-domain.tld

LOG_CHANNEL=stack
LOG_LEVEL=info

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=appuser
DB_PASSWORD=StrongPass123!

CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_CONNECTION=sync
FILESYSTEM_DISK=public
ENV
```
> **Why server-side?** CI/CD never touches secrets. The deploy step keeps ```.env``` intact.

## 7.0 GitHub repo: add Actions secrete
Repo > Settings > Secretes and variables > New repository secret:
- ```SSH_HOST``` = ```<VM_EXTERNAL_IP>```
- ```SSH_USER``` = ```deployer```
- ```SSH_PORT``` = ```22```
- ```SSH_KEY``` = **private key content** (the full```-----BEGIN OPENSSH PRIVATE KEY----- ...```)
- ```APP_PATH``` = ```/var/www/laravel```

## 8.0 GitHub Actions workflow
Create ```.github/workflows/deploy.yml```:
```yaml
name: Deploy Laravel (Vite) to GCE VM

on:
  push:
    branches: [ main ]
  workflow_dispatch: {}

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
          tools: composer
          coverage: none
          extensions: mbstring, intl, pdo_mysql, bcmath, curl, xml, zip

      - name: Install Composer deps (no dev)
        run: composer install --no-dev --prefer-dist --no-interaction --no-progress

      - name: Setup Node (Vite)
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install & build frontend
        run: |
          npm ci
          npm run build

      - name: Pack artifact (stable)
        run: |
          STAGE="/tmp/pkg"
          rm -rf "$STAGE"
          mkdir -p "$STAGE"
          rsync -a \
            --delete \
            --exclude='.git' \
            --exclude='.gitignore' \
            --exclude='.gitattributes' \
            --exclude='.github' \
            --exclude='tests' \
            --exclude='storage/logs/*' \
            --exclude='node_modules' \
            ./ "$STAGE/"
          tar -czf app.tgz -C "$STAGE" .
          du -h app.tgz

      - name: Upload to VM (scp)
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          port: ${{ secrets.SSH_PORT }}
          key: ${{ secrets.SSH_KEY }}
          source: app.tgz
          target: /tmp/

      - name: Remote deploy (ssh)
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          port: ${{ secrets.SSH_PORT }}
          key: ${{ secrets.SSH_KEY }}
        # Reuse server .env, no DB migrations here
          script: |
            set -e
            APP_PATH="${{ secrets.APP_PATH }}"
            TMP_DIR="/tmp/deploy_$(date +%s)"

            mkdir -p "$TMP_DIR"
            tar -xzf /tmp/app.tgz -C "$TMP_DIR"
            rm -f /tmp/app.tgz

            # keep existing .env
            if [ -f "$APP_PATH/.env" ]; then
              cp "$APP_PATH/.env" "$TMP_DIR/.env"
            fi

            # sync into place (no sudo needed if deployer owns APP_PATH)
            mkdir -p "$APP_PATH"
            rsync -a --delete "$TMP_DIR"/ "$APP_PATH"/

            # permissions
            mkdir -p "$APP_PATH/storage" "$APP_PATH/bootstrap/cache"
            find "$APP_PATH/storage" -type d -exec chmod 775 {} \;
            find "$APP_PATH/bootstrap/cache" -type d -exec chmod 775 {} \;

            # Laravel housekeeping
            cd "$APP_PATH"
            php artisan key:generate --force || true
            php artisan storage:link || true

            php artisan config:clear  || true
            php artisan route:clear   || true
            php artisan view:clear    || true
            php artisan event:clear   || true

            php artisan config:cache  || true
            php artisan route:cache   || true
            php artisan view:cache    || true
            php artisan event:cache   || true
```
Trigger by pushing to **main** or using **Run workflow**.

## 9.0 HTTPS (Let's Encrypt)
```bash
sudo apt -y install certbot python3-certbot-apache
sudo certbot --apache -d your-domain.tld -d www.your-domain.tld
```
Choose **"Redirect"** when prompted, then set Cloudflare **SSL/TLS** → **Full (strict)** and you can re-enable **proxy (orange)**.

## 10.0 Troubleshooting
### 10.1 How to update the ```.env``` on the VM
Location: ```/var/www/laravel/.env```
Edit:
```bash
# if logged in as deployer:
nano /var/www/laravel/.env
# or explicitly:
sudo -u deployer nano /var/www/laravel/.env
```
Apply changes to the app:
```bash
cd /var/www/laravel
php artisan config:clear
php artisan config:cache
# (optional) reload Apache if you changed app-level behavior like APP_URL
sudo systemctl reload apache2
```

### 10.2 Apache default page shows
Enable your site & disable default:
```bash
sudo a2ensite your-domain.conf
sudo a2dissite 000-default.conf
sudo systemctl restart apache2
```

### 10.3 HTTPS redirect in Apache
If Certbot didn’t add it automatically, add a port 80 vhost that redirects:
```apache
<VirtualHost *:80>
  ServerName your-domain.tld
  ServerAlias www.your-domain.tld
  Redirect permanent / https://your-domain.tld/
</VirtualHost>
```