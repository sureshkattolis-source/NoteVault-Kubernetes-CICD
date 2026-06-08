# 📝 NoteVault – 3-Tier App on Kubernetes with Jenkins CI/CD

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

A fully containerized 3-tier notepad web application deployed on Kubernetes (Minikube) on AWS EC2, with a fully automated Jenkins CI/CD pipeline.

---

## 🏗️ Architecture

```
Developer pushes code to GitHub
            ↓
GitHub Webhook triggers Jenkins automatically
            ↓
Jenkins Pipeline (5 stages):
   ├── 📥 Clone Code from GitHub
   ├── 🐳 Build Docker Images
   ├── 📦 Push Images to Docker Hub
   ├── ☸️  Deploy to Kubernetes (kubectl apply)
   └── ✅ Verify Deployment (kubectl get pods)
            ↓
Kubernetes Cluster (Minikube on AWS EC2 t3.medium)
   ├── Nginx Pod    → Reverse Proxy (port 30080)
   ├── Frontend Pod × 2  → HTML/CSS/JS
   ├── Backend Pod  × 2  → FastAPI Python
   └── MySQL Pod    → Database (Persistent Volume)
            ↓
App live on http://EC2_IP:30080 🌍
```

---

## 📁 Project Structure

```
notepad-docker-jenkins/
├── backend/
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   ├── css/
│   └── js/
├── database/
│   └── schema.sql
├── nginx/
│   └── nginx.conf
├── k8s/
│   ├── secrets.yaml
│   ├── mysql-deployment.yaml
│   ├── backend-deployment.yaml
│   ├── frontend-deployment.yaml
│   └── nginx-deployment.yaml
├── Jenkinsfile
└── README.md
```

---

## ☸️ Kubernetes Files Explained

| File | Purpose |
|------|---------|
| `secrets.yaml` | Stores DB password securely |
| `mysql-deployment.yaml` | MySQL database + persistent storage |
| `backend-deployment.yaml` | FastAPI backend (2 replicas) |
| `frontend-deployment.yaml` | Nginx frontend (2 replicas) |
| `nginx-deployment.yaml` | Reverse proxy + NodePort service |

---

## 🚀 Setup on AWS EC2

### Step 1 — Launch EC2
```
Instance: t3.medium
OS: Ubuntu 22.04
Storage: 20GB
Ports: 22, 80, 30080
```

### Step 2 — Install Docker
```bash
sudo apt update -y
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
newgrp docker
```

### Step 3 — Install kubectl
```bash
curl -LO "https://dl.k8s.io/release/$(curl -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

### Step 4 — Install Minikube
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube start --driver=docker
```

### Step 5 — Clone and Deploy
```bash
git clone https://github.com/sureshkattolis-source/notepad-docker-jenkins.git
cd notepad-docker-jenkins

kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/mysql-deployment.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/nginx-deployment.yaml
```

### Step 6 — Check Status
```bash
kubectl get pods
kubectl get services
```

### Step 7 — Access App
```bash
minikube service nginx --url
# OR
http://EC2_IP:30080
```

---

## 🔄 Jenkins CI/CD Pipeline

### Pipeline Stages

| Stage | What it does |
|-------|-------------|
| Clone Code | Pulls latest code from GitHub |
| Build Docker Images | Builds backend and frontend images |
| Push to Docker Hub | Pushes images to kattolisuresh registry |
| Deploy to Kubernetes | Runs kubectl apply on EC2 |
| Verify Deployment | Shows pods and services status |

### Jenkins Credentials Required

| ID | Type | Purpose |
|----|------|---------|
| `dockerhub-creds` | Username & Password | Docker Hub login |
| `ec2-ssh-key` | SSH Private Key | SSH into EC2 |

### GitHub Webhook
```
Payload URL: http://JENKINS_IP:8080/github-webhook/
Content type: application/json
Event: Push
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/notes` | Get all notes |
| GET | `/api/notes/{id}` | Get single note |
| POST | `/api/notes` | Create new note |
| PUT | `/api/notes/{id}` | Update a note |
| DELETE | `/api/notes/{id}` | Delete a note |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Python 3.11, FastAPI |
| Database | MySQL 8.0 |
| Reverse Proxy | Nginx |
| Containers | Docker |
| Orchestration | Kubernetes (Minikube) |
| CI/CD | Jenkins, GitHub Webhooks |
| Cloud | AWS EC2 (t3.medium) |
| Registry | Docker Hub |

---

## 🛠️ Useful kubectl Commands

```bash
# Check all pods
kubectl get pods

# Check all services
kubectl get services

# Check pod logs
kubectl logs <pod-name>

# Restart a deployment
kubectl rollout restart deployment/backend

# Delete all resources
kubectl delete -f k8s/

# Check pod details
kubectl describe pod <pod-name>
```

---

## 🙌 Author

**Suresh Kattoli**
- GitHub: [@sureshkattolis-source](https://github.com/sureshkattolis-source)
- Docker Hub: [kattolisuresh](https://hub.docker.com/u/kattolisuresh)
- Portfolio: [sureshkattoli.netlify.app](https://sureshkattoli.netlify.app)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
