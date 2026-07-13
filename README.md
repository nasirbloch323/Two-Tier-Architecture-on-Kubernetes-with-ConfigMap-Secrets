# Two-Tier Flask + MySQL App on Kubernetes (KIND) with ConfigMap & Secrets

## 📌 Overview
A secure, cost-effective **two-tier application deployment** (Flask frontend + MySQL backend) on a **KIND Kubernetes cluster** running inside an **AWS EC2 instance**. Sensitive data (DB credentials) is managed via **Kubernetes Secrets**, and non-sensitive configuration via **ConfigMaps**.

## 🏗️ Architecture
```
                ┌─────────────────────────────┐
                │        AWS EC2 (Ubuntu)      │
                │  ┌─────────────────────────┐ │
                │  │   KIND Kubernetes Cluster │ │
                │  │                          │ │
                │  │  Namespace: flask-app     │ │
                │  │  ┌────────────────────┐  │ │
User → :5000 ───┼──┼─►│ Flask Deployment    │  │ │
                │  │  │ (NodePort Service)  │  │ │
                │  │  └─────────┬──────────┘  │ │
                │  │            │             │ │
                │  │  Namespace: mysql-db      │ │
                │  │  ┌─────────▼──────────┐  │ │
                │  │  │ MySQL Deployment    │  │ │
                │  │  │ (ClusterIP Service) │  │ │
                │  │  └────────────────────┘  │ │
                │  └─────────────────────────┘ │
                └─────────────────────────────┘
```

## 🧰 Tech Stack
- **Frontend/API:** Flask (Python)
- **Database:** MySQL 8
- **Orchestration:** Kubernetes (KIND)
- **Infra:** AWS EC2 (Ubuntu 22.04, t2.medium)
- **Security:** Kubernetes Secrets + ConfigMaps

## 📁 Project Structure
```
two-tier-app/
│
├── app.py                     # Flask app
├── requirements.txt           # Python dependencies
├── Dockerfile                 # Docker image definition
├── .env                       # Environment variables (MySQL creds, DB name, etc.)
│
├── kind-config.yml            # KIND cluster config
│
├── k8s-manifests/
│   ├── namespaces/
│   │   ├── flask-app.yaml
│   │   └── mysql-db.yaml
│   ├── flask-app/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── mysql-db/
│       ├── deployment.yaml
│       └── service.yaml
│
└── README.md
```

## 🚀 Setup Steps

### 1. Launch EC2 Instance
- AMI: Ubuntu 22.04 LTS
- Type: t2.medium (2 vCPU, 4GB RAM)
- Security Group: allow SSH (22), HTTP (80), Custom TCP 5000, MySQL (3306)

### 2. Install Docker
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
newgrp docker
```

### 3. Install kubectl & KIND
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/kubectl

curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

### 4. Create KIND Cluster
```bash
kind create cluster --name two-tier-cluster --config kind-config.yml
kubectl get nodes
```

### 5. Create Namespaces
```bash
kubectl apply -f k8s-manifests/namespaces/flask-app.yaml
kubectl apply -f k8s-manifests/namespaces/mysql-db.yaml
```

### 6. Create ConfigMap & Secret (in **both** namespaces)
> ⚠️ ConfigMaps/Secrets are namespace-scoped — must be created separately in each namespace that references them.
```bash
kubectl create configmap mysql-config --from-env-file=.env --namespace=mysql-db
kubectl create secret generic mysql-secret --from-env-file=.env --namespace=mysql-db

kubectl create configmap mysql-config --from-env-file=.env --namespace=flask-app
kubectl create secret generic mysql-secret --from-env-file=.env --namespace=flask-app
```

### 7. Build & Push Docker Image
```bash
docker build -t <dockerhub-username>/flask-two-tier:latest .
docker push <dockerhub-username>/flask-two-tier:latest
```

### 8. Deploy to Kubernetes
```bash
kubectl apply -f k8s-manifests/mysql-db/deployment.yaml
kubectl apply -f k8s-manifests/mysql-db/service.yaml
kubectl apply -f k8s-manifests/flask-app/deployment.yaml
kubectl apply -f k8s-manifests/flask-app/service.yaml
```

### 9. Verify
```bash
kubectl get pods -n mysql-db
kubectl get pods -n flask-app
kubectl get svc -n mysql-db
kubectl get svc -n flask-app
```

### 10. Access the App
```bash
kubectl port-forward svc/flask-service 5000:5000 -n flask-app --address 0.0.0.0
```
Open in browser:
```
http://<EC2_PUBLIC_IP>:5000
```
> Make sure port **5000** is open in the EC2 Security Group inbound rules.

## 🔐 ConfigMap vs Secret

| Feature   | ConfigMap (Non-sensitive)              | Secret (Sensitive)                     |
|-----------|-----------------------------------------|------------------------------------------|
| Purpose   | DB name, ENV variables, app mode        | DB passwords, API keys, TLS certs        |
| Encoding  | Plain text                              | Base64-encoded                           |
| Use Case  | App config, DB names, URLs              | Credentials, tokens, certificates        |
| Security  | Not encrypted by default                | Designed for confidential data           |

**Best Practice:** Use ConfigMap for DB name/host/port, Secret for username/password.

## 🩹 Common Issues & Fixes

| Issue | Cause | Fix |
|---|---|---|
| `InvalidImageName` | `<dockerhub-username>` placeholder not replaced in deployment.yaml | Replace with actual DockerHub username |
| `CreateContainerConfigError` / `configmap not found` | ConfigMap/Secret created in wrong namespace | Create the ConfigMap/Secret in the **same namespace** as the pod referencing it |
| `curl: Failed to connect to localhost port 5000` | `kubectl port-forward` was stopped (Ctrl+C) | Re-run port-forward, keep it running (use `&`, `screen`, or `tmux`) |
| App not reachable from browser via public IP | Security Group missing inbound rule for port 5000 | Add inbound rule: Custom TCP, port 5000, source 0.0.0.0/0 |
| MySQL root login refused from other hosts | `MYSQL_ROOT_HOST` not set | Add `MYSQL_ROOT_HOST: "%"` env var to allow root from any host |

## ✅ Key Takeaways
- **Cost-Effective** → KIND on EC2 avoids EKS costs while simulating production.
- **Secure** → Secrets and ConfigMaps protect sensitive credentials and configs.
- **Organized** → Namespaces separate app and database layers.
- **Scalable** → Containerized workloads can be easily scaled horizontally.
- **Future-Ready** → Foundation for CI/CD, monitoring, and migration to EKS.
