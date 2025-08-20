# Week 5 – Deploying Docker Containers to AWS ECS (Grafana on Fargate)

## 📌 Overview
The focus of Week 5 was to deploy a containerized application using **Amazon ECS with Fargate**.  
We deployed **Grafana**, a popular open-source dashboarding tool, from its official Docker image.  
This exercise introduced **container orchestration** on AWS and reinforced concepts of security groups, networking, and ECS service/task definitions.

---

## 🛠️ Steps Followed

### 1. Create ECS Cluster
- Opened **ECS Console → Create Cluster**.
- Selected **Networking only (Fargate)** option.
- Provided a cluster name (e.g., `CSN-Bootcamp-Week5`).

### 2. Create Task Definition
- Opened **Task Definitions → Create new task definition**.
- Launch type: **Fargate**.
- Added container definition:
  - Image: `grafana/grafana`
  - Port mappings: **3000 → 3000**
- Configured task memory/CPU (e.g., 512MB/0.25 vCPU).
- Saved the task definition.

### 3. Create ECS Service
- Launched a service using the task definition.
- Service type: **Fargate**.
- Number of tasks: **1**.
- Subnet: Placed in **public subnet** (so Grafana is accessible via browser).
- Assigned a **Security Group** that allowed:
  - Inbound: **TCP 3000** only from my public IP.
  - Outbound: Default (all traffic).

### 4. Run the Task
- ECS pulled the `grafana/grafana` image from Docker Hub.
- Task moved to **RUNNING** state.
- Retrieved the **Public IP** of the running task from ECS task details.

### 5. Access Grafana
- Opened browser:  
- Verified Grafana login page.
- Logged in with default credentials:
- **Username**: `admin`
- **Password**: `admin`

---

## 📸 Deliverables (Screenshots)
- ECS Cluster with service/task running.
- Task definition showing container `grafana/grafana` on port 3000.
- Security group rules allowing inbound traffic on port 3000.
- Grafana login page accessible in browser.

---

## 🔑 Notes
- **Amazon ECS with Fargate** allows running containers without managing EC2 instances.  
- Security is enforced by limiting inbound port 3000 traffic to only my public IP.  
- Grafana demonstrates how containerized apps can be deployed and accessed securely in the cloud.  

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 5 – AWS Cloud Bootcamp**
