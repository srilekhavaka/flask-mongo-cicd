# Student Registration System

A simple **Flask** web application to manage student records with **MongoDB** as the backend database. Users can **add, view, update, and delete** student details.

---

## Features

* List all students on the home page
* Add a new student
* Update existing student details
* Delete a student with confirmation
* Dedicated health check endpoint (`GET /health`) for automated CI/CD verification
* Simple and responsive UI using Bootstrap

---

## Tech Stack

* **Backend:** Python, Flask, Gunicorn
* **Database:** MongoDB (via `Flask-PyMongo` + `certifi` TLS)
* **Frontend:** HTML, Jinja2 templates, Bootstrap 5
* **Testing:** `pytest`
* **Containerization & Reverse Proxy:** Docker, Docker Compose, Nginx, Let's Encrypt (Certbot)
* **Cloud & CI/CD:** Amazon ECR, AWS EC2 (Custom VPC), Jenkins

---

## Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <repo-folder>
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
# Activate venv
# Windows:
venv\Scripts\activate
Install your packages using python -m pip
python -m pip install -r requirements.txt
# Linux / Mac:
source venv/bin/activate
```

**`requirements.txt` example:**

```
Flask
Flask-PyMongo
python-dotenv
certifi
gunicorn
pytest
```

### 4. Configure local environment variables

Copy .env.example to .env.local (or .env) for local development:
```
env
MONGO_URI=mongodb://localhost:27017/studentdb
SECRET_KEY=localtest
```

### 5. Run the application locally

```bash
python app.py
```

Open your browser at: [http://localhost:8000](http://localhost:8000)

---

## Run local unit tests(pytest)
```
powershell
$env:MONGO_URI="mongodb://localhost:27017/testdb"; $env:SECRET_KEY="localtest"; pytest -v
```


## Project Structure

```
project/
│
├── nginx/
│   └── default.conf          # Nginx reverse proxy & Let's Encrypt TLS config
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── add_student.html
│   └── update_student.html
│
├── tests/
│   └── test_app.py           # Pytest suite run as a CI quality gate
│
├── app.py
├── Dockerfile
├── .dockerignore
├── docker-compose.yml
├── Jenkinsfile
├── requirements.txt
├── .env.example              # Safe template (real .env files are gitignored)
├── .gitignore
└── README.md
```



## 🔐 Production Deployment (TLS Enabled)

When deploying to EC2/Jenkins, MongoDB traffic may cross public networks.  
Enable TLS on MongoDB and use:

```python
mongo = PyMongo(app, tlsCAFile=certifi.where())

Health Check Endpoint: Used by Jenkins post-deployment checks to verify container startup over TLS:python
@app.route("/health", methods=["GET"])
def health():
    return {"status": "ok"}, 200

Production WSGI Server: Runs via gunicorn on internal port 8000 inside Docker rather than Flask's built-in development server.
---
```
## 🔐 AWS Infrastructure Prerequisites
AWS Infrastructure Prerequisites

## AWS Infrastructure Prerequisites

All AWS resources are provisioned in the same AWS Region (`us-east-1`):

- **Amazon ECR Repository (`flask-mongo-app`):**
  - Private repository configured to store Docker images tagged with each Git commit SHA (`git rev-parse --short HEAD`).
- **IAM Least-Privilege Permissions:**
  - **EC2 IAM Instance Role (`EC2-ECR-Pull-Role`):** Attached `AmazonEC2ContainerRegistryReadOnly` so EC2 pulls images from ECR via `aws ecr get-login-password` without static AWS credentials stored on disk.
  - **External Jenkins IAM User (`jenkins-ecr-pusher`):** Programmatic access keys (`AKIA...`) with `AmazonEC2ContainerRegistryPowerUser` stored in Jenkins Credentials to push built images to ECR.
- **Custom VPC & Networking (`flask-vpc`):**
  - **VPC CIDR:** `10.0.0.0/16` (DNS resolution & DNS hostnames enabled)
  - **Public Subnet:** `10.0.0.0/20` (Auto-assign public IPv4 address enabled)
  - **Internet Gateway:** `flask-vpc-igw` attached to `flask-vpc`
  - **Route Table:** Public route `0.0.0.0/0` -> `flask-vpc-igw`
- **Security Group (`flask-vpc-sg`):**
  - **Port 22 (SSH):** Restricted strictly to the external Jenkins server's `/32` public IP address and admin `/32` IP (not `0.0.0.0/0`) for automated SSH deployments.
  - **Port 80 (HTTP):** Open to `0.0.0.0/0` for Let's Encrypt ACME HTTP-01 certificate validation and automatic HTTP-to-HTTPS redirects.
  - **Port 443 (HTTPS):** Open to `0.0.0.0/0` for encrypted TLS traffic and Jenkins post-deploy `/health` verification.
  - **Internal Application & Database Ports (`5000`, `27017`):** Closed to the public internet; `nginx`, `web`, and `mongo` communicate strictly over Docker Compose's private internal network.
- **EC2 Instance (`flask-mongo-ec2`):**
  - Ubuntu Server 24.04 LTS (`t3.small`), 8 GB gp3 EBS volume, `EC2-ECR-Pull-Role` attached, RSA `.pem` key pair configured, and an attached Elastic IP (`18.213.169.84`) mapped to `18.213.169.84.sslip.io`.


## EC2 Server Software & One-Time TLS Bootstrap

1. **Install Docker, Docker Compose v2, Git, and AWS CLI v2 on `flask-mongo-ec2`:**
   ```bash
   sudo apt-get update
   sudo apt-get install -y docker.io docker-compose-v2 unzip curl git
   sudo systemctl enable --now docker
   sudo usermod -aG docker ubuntu
   newgrp docker

   sudo snap install aws-cli --classic
   docker --version && docker compose version && aws --version && aws sts get-caller-identity
   ```
   
2. Create Deployment Directory & Verify ECR Login:bash
	```bash
	mkdir -p ~/app && cd ~/app
	aws ecr get-login-password --region <AWS_REGION> | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com
	```

3. One-Time Let's Encrypt Certificate Bootstrap:
Populates the shared app_certbot_conf Docker volume with a trusted TLS certificate before Nginx starts:
```bash
docker run --rm -p 80:80 \
  -v app_certbot_conf:/etc/letsencrypt \
  -v app_certbot_www:/var/www/certbot \
  certbot/certbot certonly --standalone --non-interactive \
  -d 18.213.169.84.sslip.io --register-unsafely-without-email --agree-tos
  ```


## Configuring Pipeline Secrets & Triggers

All sensitive values stay out of Git via `.gitignore` and `.dockerignore`. Store these 10 global entries under **Manage Jenkins -> Credentials -> System -> (global)**:

- `srilekha-aws-account-id` (*Secret text*): 12-digit AWS account number.
- `srilekha-aws-ecr-creds` (*AWS Credentials*): IAM user keys (`AKIA`) with ECR push access.
- `srilekha-ec2-ssh-key` (*SSH Username with private key*): User `ubuntu` and EC2 `.pem` key.
- `srilekha-ec2-host` (*Secret text*): Target SSH string `ubuntu@18.213.169.84`.
- `srilekha-ec2-health-url` (*Secret text*): Live TLS endpoint `https://sslip.io`.
- `srilekha-mongo-uri-prod`, `srilekha-mongo-root-user`, `srilekha-mongo-root-pass` (*Secret text*): Database credentials written to `.env.prod` on EC2.
- `srilekha-flask-secret-key` (*Secret text*): Random 64-character hex application key.
- `srilekha-gmail-app-password` (*Secret text*): 16-character Google App Password for SMTP alerts.

## Triggers & Notifications

- **GitHub Webhook Trigger:**
  - Pushing to `main` sends a JSON `push` payload to your Jenkins `/github-webhook/` URL and starts the job automatically.
- **Automated Email Alerts:**
  - Uses Python `smtplib.SMTP_SSL` (`gmail.com`, port `465`) authenticated with `srilekha-gmail-app-password`.
  - **Success (`[SUCCESS]`):** Reports the branch, commit SHA, ECR image tag, target host, and build URL.
  - **Failure (`[FAILURE]`):** Names the exact failed stage, branch, commit SHA, and direct console log URL.

## EC2 Deployment Connection Method (SSH vs. SSM)

- **Why SSH Was Selected:**
  - Because Jenkins runs outside AWS, `sshagent` with `scp` and `ssh` transfers `docker-compose.yml` and `nginx/` directly, writes `.env.prod`, and restarts containers without polling asynchronous SSM commands.
- **Security Hardening:**
  - Inbound TCP `22` in `flask-vpc-sg` allows only the Jenkins outbound `/32` IP and admin `/32` IP instead of `0.0.0.0/0`.
  - *(Note: AWS Systems Manager Run Command with `AmazonSSMManagedInstanceCore` can replace SSH if zero open inbound ports are required).*

## Reproducing a Deployment Manually (Without Jenkins)

If Jenkins is unavailable, you can test, build, push, and deploy a release manually from any workstation with Docker, AWS CLI, and SSH access:

Step 1: Run Tests, Build, and Push Image to Amazon ECR

From the local repository root:
```bash
# 1. Run pytest locally
MONGO_URI="mongodb://localhost:27017/testdb" SECRET_KEY="localtest" pytest -v

# 2. Build and push tagged with the short Git commit SHA
AWS_REGION="us-east-1"
AWS_ACCOUNT_ID="<YOUR_AWS_ACCOUNT_ID>"
ECR_REPO="flask-mongo-app"
ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
GIT_SHA=$(git rev-parse --short HEAD)
IMAGE_URI="${ECR_REGISTRY}/${ECR_REPO}:${GIT_SHA}"

aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
docker build -t ${IMAGE_URI} .
docker push ${IMAGE_URI}
```

Step 2: Sync Configuration Files to EC2

(Ensure your current workstation IP is temporarily allowed on TCP 22 in flask-vpc-sg if restricted).
```bash
scp -r -i /path/to/key.pem docker-compose.yml nginx ubuntu@18.213.169.84:~/app/
```

Step 3: Update .env.prod and Restart Containers on EC2

SSH into the EC2 instance and deploy the new image tag:
```bash
ssh -i /path/to/key.pem ubuntu@18.213.169.84
cd ~/app

# Ensure .env.prod exists with MONGO_INITDB_ROOT_USERNAME, MONGO_INITDB_ROOT_PASSWORD,
# MONGO_URI, SECRET_KEY, and update IMAGE_URI to match the pushed Git SHA:
sed -i "s|^IMAGE_URI=.*|IMAGE_URI=<FULL_IMAGE_URI_FROM_STEP_1>|" .env.prod

# Authenticate EC2 to ECR, pull the new web image, and restart containers
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
docker compose --env-file .env.prod pull web
docker compose --env-file .env.prod up -d --remove-orphans
docker image prune -f
```

Step 4: Verify Health & Reboot Persistence

Confirm all containers (nginx, web, mongo) are up and /health returns HTTP 200 over HTTPS:
```bash
docker compose --env-file .env.prod ps
curl -i https://sslip.io
```
(All services in docker-compose.yml use restart: unless-stopped, ensuring automatic recovery after an EC2 reboot).

## Failure-Path Verification

To confirm the CI/CD quality gate and failure notifications work properly:
1. Push a commit containing an intentionally failing test (e.g., assert 1 == 2) in tests/test_app.py.
2. Confirm Jenkins halts at Test (pytest), does not build/push a broken image or deploy to EC2, and sends a [FAILURE] email naming Failed Stage: Test (pytest) with the commit SHA and console log link.
3. Revert the failing commit and push to main to restore a green deployment.

## Jenkins IAM User & Permissions

- **Dedicated CI/CD IAM User (`jenkins-ecr-pusher`):**
  - Created an IAM user with programmatic access keys (`AKIA...`) instead of temporary AWS SSO session tokens (`ASIA...`), which expire after a few hours.
  - Attached `AmazonEC2ContainerRegistryPowerUser` so Jenkins can authenticate to ECR and push tagged Docker images without broad administrator privileges.
- **EC2 Instance Role (`EC2-ECR-Pull-Role`):**
  - Attached `AmazonEC2ContainerRegistryReadOnly` to `flask-mongo-ec2` so the server pulls images from ECR without storing static AWS credentials on disk.

## Issues Resolved During Deployment

- **ECR Authentication (`400 Bad Request` & Expired Tokens):**
  - Replaced temporary SSO keys (`ASIA...`) with permanent `jenkins-ecr-pusher` IAM keys (`AKIA...`) and corrected `srilekha-aws-account-id` to store only the 12-digit numeric AWS Account ID.
- **Container Startup (`gunicorn: executable file not found`):**
  - Added `gunicorn` to `requirements.txt` so the production WSGI server runs inside the Docker container.
- **EC2 SSH Timeout & Firewall Lock-Down:**
  - Verified `flask-mongo-ec2` was in the running state and restricted TCP `22` in `flask-vpc-sg` strictly to the Jenkins outbound `/32` IP identified in `/var/log/auth.log` and the admin `/32` IP.
- **TLS Health Check Redirect (`HTTP 301`) & Shell Loop:**
  - Updated `srilekha-ec2-health-url` from `http://` to `https://sslip.io` and replaced Bash `{1..12}` brace expansion with `seq 1 12` for POSIX `/bin/sh` compatibility.
- **Jenkins SMTP Timeout (`SocketTimeoutException`):**
  - Replaced Jenkins's timed-out built-in mail relay with a Python `smtplib.SMTP_SSL` call (`gmail.com`, port `465`) authenticated via a Google App Password (`srilekha-gmail-app-password`).


## Notes

* Make sure MongoDB is running and accessible via the URI in `.env`
* Delete action includes a confirmation page to prevent accidental deletion
* Uses `ObjectId` from `bson` to work with MongoDB document IDs
* If you use MongoDB Atlas on macOS, install dependencies again (`pip install -r requirements.txt`). This project now uses `certifi` CA bundle explicitly to avoid common TLS certificate verification failures with `pymongo`.

---

## License

MIT License

---



