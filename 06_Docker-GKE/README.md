# 🚀 Deploying Dockerized Applications on Google Kubernetes Engine (GKE)

![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Deployment Status](https://img.shields.io/badge/Deployment-Success-brightgreen)

This repository provides a **step-by-step guide** for deploying **Dockerized applications** on **Google Kubernetes Engine (GKE)** using the **Google Cloud Console** and **Cloud Shell**.
GKE provides a fully managed, scalable, and secure environment to run containerized workloads.

---

## 📋 Table of Contents

1. [Prerequisites](#-prerequisites)
2. [Step 1 – Build and Push Docker Images](#-step-1--build-and-push-docker-images)
3. [Step 2 – Create and Configure the GKE Cluster](#-step-2--create-and-configure-the-gke-cluster)
4. [Preview](#-preview)
5. [Conclusion](#-conclusion)

---

## 🧰 Prerequisites

Before you begin, ensure the following:

- You have a **Google Cloud Platform (GCP)** account with **billing enabled**
- An active **GCP project** configured for **Kubernetes Engine**
- **Docker** installed locally or accessible via **Cloud Shell**
- Your **Docker images** are stored in **Artifact Registry** or another accessible container registry

---

## ⚙️ Step 1 – Build and Push Docker Images

### **1. Access the Cloud Shell**

1. Open the **[Google Cloud Console](https://console.cloud.google.com/)**.
2. Click the **Cloud Shell** icon in the top-right corner to open a terminal.
3. Clone your source code repository:

   ```bash
   git clone <REPOSITORY_URL>
   ```

---

### **2. Create Dockerfiles**

Create a `Dockerfile` in each project directory with the following content:

#### 🐹 Go Project

```dockerfile
FROM golang:alpine3.22

WORKDIR /app

COPY ./go.mod /app/.
COPY ./go.sum /app/.
RUN go mod download

COPY . /app/.

EXPOSE 80

CMD ["go", "run", "main.go"]
```

#### 🌐 Node.js Project

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY ./package.json /app/.

RUN npm install

COPY . /app/.

RUN npm run build

EXPOSE 3000

CMD ["npm", "run", "start"]
```

---

### **3. Build and Push Images to Artifact Registry**

1. Navigate to **Artifact Registry** in the Google Cloud Console and create a **Docker repository**.
2. Build and push both Docker images:

   ```bash
   # Build and push Go application
   cd ~/expense-tracker
   docker build -t expense:1 .
   gcloud auth configure-docker <LOCATION>-docker.pkg.dev
   docker tag expense:1 <LOCATION>-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>/expense:1
   docker push <LOCATION>-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>/expense:1

   # Build and push Node.js application
   cd ~/synergykit
   docker build -t synergy:1 .
   gcloud auth configure-docker <LOCATION>-docker.pkg.dev
   docker tag synergy:1 <LOCATION>-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>/synergy:1
   docker push <LOCATION>-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>/synergy:1
   ```

📸 **Snapshots**

![Editor Image](./assets/editor.png)
![Expense Image](./assets/expense.png)
![Synergy Image](./assets/synergy.png)
![Artifact Registry Repository](./assets/repos.png)

---

## ☸️ Step 2 – Create and Configure the GKE Cluster

### **1. Create the Cluster**

1. In the Google Cloud Console, navigate to:
   **Kubernetes Engine → Clusters → Create Cluster**
2. Choose **Standard** mode (not Autopilot).
3. Configure your desired region, node pool, and machine type.
4. Click **Create** to provision the cluster.

📸 **Snapshot**

![Cluster Image](./assets/cluster.png)

---

### **2. Connect to the Cluster via Cloud Shell**

Once the cluster is ready, connect to it:

```bash
mkdir ~/gke
cd ~/gke

gcloud container clusters get-credentials cluster-1 \
  --region europe-west1 \
  --project <PROJECT_ID> \
  --dns-endpoint
```

---

### **3. Deploy the Applications**

Apply your Kubernetes manifests:

```bash
kubectl apply -f node-deployments.yml
kubectl apply -f node-service.yml
kubectl apply -f go-deployments.yml
kubectl apply -f go-service.yml
```

Then verify that the resources are running:

```bash
kubectl get deployments
kubectl get pods
kubectl get nodes
kubectl get services
```

📸 **Snapshot**

![Deployment Complete](./assets/deploy.png)

---

## 🌐 Preview

Once your pods are running, get the **External IP** of the service:

```bash
kubectl get svc
```

Wait until the service shows an external IP (it may take a few minutes), then open it in your browser:

```
http://<EXTERNAL-IP>
```

📸 **Application Preview**

![First Application Preview](./assets/preview1.png)
![Second Application Preview](./assets/preview2.png)

---

## 🧠 Conclusion

You have successfully deployed **Dockerized applications** on **Google Kubernetes Engine (GKE)** using the **Google Cloud Console** and **Cloud Shell**.
This setup provides a scalable, secure, and highly available environment for running containerized workloads.

### ✅ Key Takeaways

- **Artifact Registry** stores your Docker images securely.
- **GKE** handles orchestration, scaling, and management of your containers.
- **Kubernetes Services** expose your applications for external access.

By following this workflow, you can continuously build, deploy, and scale modern containerized applications on GCP with minimal manual overhead.

---
