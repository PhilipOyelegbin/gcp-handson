# 🚀 Deploying a Dockerized Application on Google Cloud Run

![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Deployment Status](https://img.shields.io/badge/Deployment-Success-brightgreen)

This repository provides a step-by-step guide to deploying a **Dockerized serverless application** on **Google Cloud Run** using the **Google Cloud Console**.
Cloud Run allows you to run containers in a fully managed environment with automatic scaling and pay-per-use efficiency.

---

## 📋 Table of Contents

1. [Prerequisites](#-prerequisites)
2. [Deployment Steps](#-deployment-steps)
3. [Preview](#-preview)
4. [Conclusion](#-conclusion)

---

## 🧰 Prerequisites

Before beginning the deployment, ensure you have the following:

- A **Google Cloud Platform (GCP)** account with billing enabled
- An active **GCP project** configured for Cloud Run
- A **Docker image** stored in **Artifact Registry** or another accessible container registry

---

## ⚙️ Deployment Steps

### **1. Access Cloud Run**

1. Open the **[Google Cloud Console](https://console.cloud.google.com/)**.
2. In the left navigation panel, go to **Cloud Run**.
3. Click on **Create Service** or **Deploy Container**.

---

### **2. Configure Deployment Settings**

1. In the _Deploy from an existing container image_ section, enter your **container image URI** (for example: `us-central1-docker.pkg.dev/<PROJECT_ID>/<REPO>/<IMAGE_NAME>:tag`).
2. Choose the **region** where you want to deploy your service.
3. Adjust **memory, CPU, and concurrency** settings as needed.
4. Configure **authentication**:

   - Select _Allow unauthenticated invocations_ if you want your service to be publicly accessible.

---

### **3. Deploy the Application**

After configuring your settings, click **Create** to start the deployment process.
Once deployment is complete, Cloud Run will provide a unique **service URL** where your application is hosted.

![Deployment Complete](./assets/deploy.png)

---

## 🌐 Preview

Once deployed, you can access and test your application directly from the provided service URL in your browser.

![Application Preview](./assets/preview.png)

---

## 🧠 Conclusion

You have successfully deployed a **Dockerized, serverless application** on **Google Cloud Run** using the **Google Cloud Console**.
This deployment approach offers several advantages:

- **Scalability:** Automatically scales up or down based on traffic.
- **Cost Efficiency:** Pay only for the resources used during request handling.
- **Simplicity:** No infrastructure or server management required.
- **Portability:** Deploy any language, framework, or runtime supported by Docker.

By leveraging **Cloud Run**, you can focus on building and improving your application while Google Cloud handles the infrastructure.

---
