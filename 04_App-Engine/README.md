# 🚀 Deploying a Serverless Application on Google App Engine

![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Status](https://img.shields.io/badge/Deployment-Success-brightgreen)

This repository demonstrates how to deploy a **serverless Node.js application** on **Google App Engine (App Engine Standard Environment)** using the **Google Cloud Shell**.

---

## 📋 Table of Contents

1. [Prerequisites](#-prerequisites)
2. [Deployment Steps](#-deployment-steps)
3. [Preview](#-preview)
4. [Conclusion](#-conclusion)

---

## 🧰 Prerequisites

Before starting, make sure you have:

- A **Google Cloud Platform (GCP)** account with billing enabled
- A **Node.js application** ready for deployment (Node 24 or compatible)
- A configured **GCP project**

---

## ⚙️ Deployment Steps

### **1. Clone the Repository**

Clone your project repository using the Google Cloud Shell:

![Cloning Repository](./assets/clone.png)

```bash
git clone <REPOSITORY_URL>
```

---

### **2. Create the `app.yaml` Configuration**

Create an `app.yaml` file in the project root to define the App Engine runtime and instance settings.

```yaml
runtime: nodejs24
instance_class: F2

handlers:
  - url: /.*
    secure: always
    redirect_http_response_code: 301
    script: auto
```

---

### **3. Deploy the Application**

Deploy the app using:

```bash
gcloud app deploy
```

Once complete, the deployment will generate a service URL (e.g., `https://<your-project-id>.appspot.com`).

![Deployment Complete](./assets/deploy.png)
![Service List](./assets/servicelist.png)

---

## 🌐 Preview

After deployment, preview the running application in your browser:

![Application Preview](./assets/preview.png)

---

## 🧠 Conclusion

You have successfully deployed a **serverless Node.js application** on **Google App Engine** using the **Google Cloud Shell**.
This setup allows you to take advantage of App Engine’s fully managed environment with automatic scaling, load balancing, and minimal infrastructure management.

---
