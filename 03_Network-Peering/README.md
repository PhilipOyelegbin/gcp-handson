# Setup Network Peering on Google Cloud Platform (GCP)

## Overview

This document outlines the setup and configuration of a secure network peering infrastructure on **Google Cloud Platform (GCP)**.
It covers the creation of Virtual Private Clouds (VPCs), firewall configurations, and the establishment of VPC Network Peering connections to enable secure inter-VPC communication.

---

## Infrastructure Components

### 1. Virtual Private Cloud (VPC)

Two new VPCs were created using the **Google Cloud Console**, each containing:

- **Public Subnet:** Enables external internet access for web traffic and public-facing resources.
- **Private Subnet:** Designed for internal services and non-public workloads.

#### Firewall Configuration

Firewall rules were configured to ensure secure access control while minimizing exposure.

**Allowed Internal Traffic (VPC-to-VPC):**

- Port **3306** – MySQL
- Port **5432** – PostgreSQL
- Port **27017** – MongoDB
- Port **6379** – Redis

**Allowed Public Inbound Traffic:**

- Port **22** – SSH
- Port **80** – HTTP
- Port **443** – HTTPS

> All other inbound traffic is denied by default to enhance network security.

**Screenshot:**
![VPC Created](./assets/vpc.png)

---

### 2. VPC Network Peering

To enable internal communication between the two VPCs, **VPC Network Peering** connections were created:

- **app-2-db-peering**
- **db-2-app-peering**

These peerings facilitate secure, low-latency communication between resources across both VPCs without requiring external IPs or VPNs.

**Screenshots:**
![Peering 1 Created](./assets/peering1.png)
![Peering 2 Created](./assets/peering2.png)

---

## Summary

This setup establishes a secure and scalable network foundation on GCP, featuring:

- Segregated **public/private subnet architecture**
- Controlled **firewall policies** for both internal and external access
- Reliable **VPC network peering** between two environments for seamless data exchange

This configuration provides a robust base for deploying distributed applications and services that require secure communication between multiple VPC environments.

---
