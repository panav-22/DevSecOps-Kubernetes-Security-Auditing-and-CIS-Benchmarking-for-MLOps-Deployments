# DevSecOps: Kubernetes Security Auditing & CIS Benchmarking for MLOps Deployments

[![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/flask-%23000.svg?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![XGBoost](https://img.shields.io/badge/xgboost-%231E90FF.svg?style=flat)](https://xgboost.readthedocs.io/)

This repository demonstrates an end-to-end **DevSecOps** workflow for auditing and securing Machine Learning Operations (MLOps) applications deployed on Kubernetes. 

A Rainfall Prediction Web Application (built with Flask and XGBoost) is intentionally deployed with several common Kubernetes security misconfigurations (such as privileged root access, excessive RBAC cluster privileges, and insecure host path mounts). We then perform automated security scans using **Kube-Hunter** (to find active vulnerabilities) and **Kube-Bench** (to audit CIS benchmark compliance), parsing the results into clean executive summaries.

---

## 🏗️ Project Architecture

Below is the design architecture showing the flow of data preprocessing, model training, containerization, deployment, and security auditing with Kube-Hunter and Kube-Bench on a Minikube cluster:

![Project Architecture](images/ARCHITECTURE.png)

---

## 📂 Repository Structure

The codebase is organized as follows:

```
├── src/                               # Core Python source packages
│   ├── data_processing.py             # Preprocessing & label encoding for weather data
│   ├── model_training.py              # XGBoost training & model evaluation
│   ├── logger.py                      # Custom application logging utility
│   └── custom_exception.py            # Error handling wrapper
├── pipeline/
│   └── training_pipeline.py           # Orchestration pipeline for data & model training
├── notebook/
│   └── notebook.ipynb                 # Jupyter notebook containing EDA & modeling experiments
├── templates/ & static/               # Flask UI templates & stylesheets
├── application.py                     # Flask web app serving model inference requests
├── Dockerfile                         # Flask application containerization config
├── k8s-deployment.yaml                # Vulnerable deployment & service configuration
├── insecure-rbac.yaml                 # Vulnerable RBAC ServiceAccount configuration
├── kube-hunter.yaml                   # Kubernetes security scanner Job
├── kube-bench.yaml                    # CIS Kubernetes Benchmark evaluation Pod
└── kubebench-report-generator.py     # Python parser converting JSON results to Markdown
```

---

## ⚠️ Simulated Vulnerabilities

To demonstrate Kubernetes auditing capabilities, the deployment manifests introduce critical vulnerabilities:
1. **Privileged Escalation**: Containers are run as root (`runAsUser: 0`) with `privileged: true`.
2. **Host Path Mounts**: The host system `/` root directory is mounted into the container at `/host`, granting container escape potential.
3. **Hardcoded Secrets**: Insecure transmission of passwords/tokens via raw environment variables (`SECRET_PASSWORD`).
4. **Excessive RBAC Bindings**: A ServiceAccount is bound to the high-privilege `cluster-admin` role, allowing full cluster takeover if the pod is compromised.
5. **Excessive Linux Capabilities**: Deployments are configured with powerful root-level permissions (`SYS_ADMIN`, `NET_ADMIN`).

---

## 🚀 Step-by-Step Deployment & Setup Guide

### 1. Provision GCP Compute Instance (or local machine)
We recommend running this cluster on a clean virtual machine instance:
* **Machine Type**: E2 standard instance (Minimum 16 GB RAM)
* **Boot Disk**: 150 GB (Ubuntu 24.04 LTS)
* **Networking**: Enable HTTP and HTTPS traffic, and open port forwarding for port `5000`.

---

### 2. VM Setup and Installation
Connect to your VM via SSH and update packages:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget apt-transport-https ca-certificates gnupg lsb-release python3-pip git
```

#### Install Docker
Follow the official steps to install Docker:
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Configure Docker to run without `sudo` and enable services to start on boot:
```bash
sudo usermod -aG docker $USER
newgrp docker

sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

#### Install Minikube
Download and install Minikube:
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```
Start the Minikube cluster:
```bash
minikube start
```

#### Install kubectl
```bash
sudo snap install kubectl --classic
```

Verify the installation:
```bash
kubectl version --client
minikube status
```

---

### 3. Deploy the Vulnerable MLOps Application

#### Create Namespace
Create a dedicated namespace for our vulnerable workloads:
```bash
kubectl create namespace vulnerable-test
```

#### Build Flask Container Inside Minikube
Point your local shell's Docker CLI to use Minikube's Docker daemon so the built image is directly available to Kubernetes:
```bash
eval $(minikube docker-env)
```

Build the Flask Web Application image:
```bash
docker build -t flask-app:latest .
```

#### Deploy Manifests
Deploy the insecure RBAC configurations and vulnerable web application:
```bash
kubectl apply -f insecure-rbac.yaml
kubectl apply -f k8s-deployment.yaml
```

Check deployment status:
```bash
kubectl get pods -n vulnerable-test
```

#### Access the Application
Expose the service port via Port Forwarding to access the Flask web application locally:
```bash
kubectl port-forward svc/vulnerable-flask-service 5000:80 -n vulnerable-test --address 0.0.0.0
```
Open a browser and navigate to `http://<YOUR-VM-IP>:5000` to interact with the Rain Prediction model.

---

## 🔍 Security Auditing Procedures

### 1. Active Vulnerability Scanning with Kube-Hunter
Run **Kube-Hunter** inside the cluster to probe for vulnerabilities:
```bash
kubectl create -f kube-hunter.yaml
```

Retrieve the scanner pod name and inspect the logs to view discovered vulnerability details:
```bash
kubectl get pods
kubectl logs <kube-hunter-pod-name>
```

#### Manual Vulnerability Exploitation Verifications
* **Verify Host Filesystem Escape Access**:
  ```bash
  # Check if we can view the host VM root filesystem from within the pod mount
  kubectl exec -it <vulnerable-flask-pod-name> -n vulnerable-test -- ls /host
  ```
* **Verify Over-privileged Container Shell Access**:
  ```bash
  kubectl exec -it <vulnerable-flask-pod-name> -n vulnerable-test -- /bin/bash
  ```
* **Verify Service Account Over-Privilege**:
  Check the high-level actions that the compromised ServiceAccount is allowed to run on the cluster APIs:
  ```bash
  kubectl auth can-i --list --as=system:serviceaccount:vulnerable-test:insecure-service-account
  ```

---

### 2. CIS Compliance Assessment with Kube-Bench
Run **Kube-Bench** to perform CIS Benchmarks configuration audits:
```bash
kubectl apply -f kube-bench.yaml
```

Wait for the pod to complete, then download the logs and format them into a clean JSON structure:
```bash
kubectl logs kube-bench | sed -n '/^{/,/^}$/p' > kube-bench-results.json
```

#### Generate a Human-Readable Compliance Report
Run the report parsing script to scan `kube-bench-results.json` and generate a clean Markdown summary (`kube_bench_report.md`):
```bash
python3 kubebench-report-generator.py
```
This parses through all checks (Pass, Fail, Warning, Info) and formats them alongside direct remediation steps recommended by the CIS Benchmarks.

---

## 🛠️ Local Machine Model Development
For developers wishing to retrain or modify the underlying machine learning models:
1. Ensure **Python 3.11** is installed locally.
2. Initialize virtual environment and install packages:
   ```bash
   pip install -e .
   ```
3. Run the processing and training script:
   ```bash
   python pipeline/training_pipeline.py
   ```
This updates the model binaries under `artifacts/models/model.pkl` used by the Flask service.
