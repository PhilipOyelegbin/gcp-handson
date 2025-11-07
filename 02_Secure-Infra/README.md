# Secure Infrastructure Setup on Google Cloud Platform (GCP)

This project demonstrates the setup of a **secure server infrastructure** on **Google Cloud Platform (GCP)**. The environment includes a **VPC** configured with both **public and private subnets**, a **firewall** with restricted inbound access, and a **virtual machine** (VM) running **NGINX** accessible via HTTP and HTTPS ports.

---

## Overview

The goal of this setup is to provision a secure, cloud-based infrastructure that can host web applications while adhering to basic networking and security best practices.

Key components include:

- A **Virtual Private Cloud (VPC)** with **public** and **private** subnets
- **Firewall rules** allowing only essential inbound traffic (HTTP, HTTPS, and custom port 8443)
- A **Compute Engine virtual machine** (VM) attached to the public subnet
- An **NGINX web server** installed and verified for external accessibility

---

## Infrastructure Components

### 1. Virtual Private Cloud (VPC)

A new VPC was created via the **Google Cloud Console**, containing:

- **Public Subnet:** Allows external internet access for web traffic.
- **Private Subnet:** Used for internal services and non-public workloads.

**Screenshot:**
![VPC Created](./assets/vpc.png)

---

### 2. Firewall Configuration

A firewall rule was created to ensure secure access while limiting unnecessary exposure. The configuration allows inbound traffic on:

- **Port 22 (SSH)**
- **Port 80 (HTTP)**
- **Port 443 (HTTPS)**
- **Port 8443 (Custom HTTPS/Management)**

All other inbound traffic is denied by default.

**Screenshot:**
![Firewall Setup](./assets/firewall.png)

---

### 3. Virtual Machine (VM) Deployment

A **Compute Engine** virtual machine was provisioned and attached to the VPC’s public subnet. The VM serves as the host for the NGINX web server.

**Screenshot:**
![Server Created](./assets/vm.png)

---

### 4. Web Server Installation

**NGINX** was installed and configured on the virtual machine to handle HTTP and HTTPS requests.

**Installation Commands (Example):**

```bash
sudo apt update -y
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

**Screenshot:**
![NGINX Installed](./assets/nginx.png)

---

### 5. Verification

Once the setup was complete, the NGINX default welcome page was successfully accessed using the VM’s **external IP address** via a web browser.

**Screenshot:**
![Browser Access](./assets/preview.png)

---

## Summary

This project established a foundational secure infrastructure on GCP featuring:

- Segregated public/private network architecture
- Controlled inbound traffic via firewall rules
- A web-accessible virtual machine running NGINX

This configuration provides a secure and scalable base for deploying web applications and services within a controlled cloud environment.

---
