# Week 6 – Deploying WordPress on AWS ECS with RDS

## 📌 Overview
The focus of Week 6 was to deploy a **multi-tier application** on AWS by combining **Amazon ECS (Fargate)** for the application layer and **Amazon RDS (MySQL)** for the database layer.  
We deployed **WordPress** using ECS tasks while connecting it to an RDS backend, simulating a production-ready architecture.

---

## 🛠️ Steps Followed

### 1. Create RDS Instance
- Opened **RDS Console → Create Database**.
- Engine: **MySQL (Community Edition)**.
- Deployment: **Free tier** eligible, single AZ.
- Database name: `wordpressdb`.
- Master username/password created and stored securely.
- Placed in **private subnet** for security (no public access).
- Enabled Security Group to allow inbound MySQL (port 3306) only from ECS tasks.

### 2. Create ECS Cluster
- ECS Console → **Create Cluster**.
- Type: **Fargate (serverless)**.
- Named cluster `CSN-Bootcamp-Week6`.

### 3. Create Task Definition for WordPress
- Added container definition:
  - Image: `wordpress:latest`
  - Port mapping: **80 → 80**
  - Environment variables configured to point to RDS database:
    - `WORDPRESS_DB_HOST=<RDS-endpoint>`
    - `WORDPRESS_DB_USER=<db-username>`
    - `WORDPRESS_DB_PASSWORD=<db-password>`
    - `WORDPRESS_DB_NAME=wordpressdb`
- Configured task CPU/Memory (0.5 vCPU / 1GB RAM).

### 4. Create ECS Service
- Deployed service using task definition.
- Placed in **public subnet** with a Security Group that allowed HTTP (port 80).
- Load-balanced ECS tasks so WordPress is accessible from browser.

### 5. Test WordPress
- Retrieved ECS service public IP.
- Opened in browser:  
- WordPress installation wizard loaded, successfully connecting to RDS database.

---

## 📸 Deliverables (Screenshots)
- Screenshot of RDS MySQL database instance.
- Screenshot of ECS task definition for WordPress.
- Screenshot of ECS service running tasks.
- Browser screenshot of WordPress setup page.

---

## 🔑 Notes
- Deploying WordPress demonstrated a **multi-tier architecture**:
- **ECS (Fargate)** for compute.
- **RDS (MySQL)** for persistence.
- Separation of app and DB layers improves scalability, availability, and security.
- This design is similar to production setups used in enterprise environments.

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 6 – AWS Cloud Bootcamp**
