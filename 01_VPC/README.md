# Create a Secure Database VPC Network on Google Cloud Platform (GCP)

## Overview

This document describes the process of creating a **secure Virtual Private Cloud (VPC)** network on **Google Cloud Platform (GCP)** for hosting database workloads.

The setup focuses on building a private, isolated network with strict firewall rules to enhance data security and minimize exposure to external networks.

---

## Infrastructure Components

### 1. Virtual Private Cloud (VPC)

A new **VPC** was created using the **Google Cloud Console** to serve as the foundation for the secure database environment.

**Screenshot:**
![VPC Created](./assets/vpc.png)

---

### 2. Private Subnet

A **private subnet** was added within the VPC to host internal services and non-public workloads, ensuring that sensitive database instances remain inaccessible from the public internet.

**Screenshot:**
![Subnet Created](./assets/subnet.png)

---

### 3. Firewall Configuration

A **firewall rule** was configured to secure the network while allowing essential internal communications between trusted services.

**Allowed Internal Traffic:**

- Port **3306** – MySQL
- Port **5432** – PostgreSQL
- Port **27017** – MongoDB
- Port **6379** – Redis

> All other inbound traffic is denied by default, enforcing a least-privilege access model.

**Screenshot:**
![Firewall Setup](./assets/firewall.png)

---

### 4. Verification

After configuration, the setup was verified via the **VPC overview page** to confirm the network, subnet, and firewall rules were correctly deployed.

**Screenshot:**
![Verification](./assets/preview.png)

---

## Summary

This setup establishes a **secure and isolated network environment** on GCP designed specifically for database workloads. It provides:

- A **segregated private subnet** architecture
- **Strict firewall rules** to control access and reduce attack surface

This configuration offers a strong foundation for deploying secure, reliable, and scalable database systems within a controlled cloud infrastructure.

---
