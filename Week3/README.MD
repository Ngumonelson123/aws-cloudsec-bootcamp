# Week 3 – Provisioning and Securing Windows EC2 Instances

## 📌 Overview
The focus of Week 3 was to provision a **Windows Server EC2 instance** in AWS, secure it with proper networking configurations, and establish a secure **Remote Desktop (RDP)** connection from a trusted IP.  
This exercise introduced core concepts of EC2 provisioning, networking, and access management.

---

## 🛠️ Steps Followed

### 1. Launch a Windows Server EC2 Instance
- Opened the **AWS Management Console → EC2 → Launch Instance**.
- Selected **Amazon Windows Server 2019 Base AMI**.
- Chose instance type: **t2.micro** (Free Tier eligible).
- Configured instance details:
  - Deployed into a **public subnet** within a VPC.
  - Enabled auto-assign public IP.

### 2. Configure Security Group
- Created a new **Security Group** with the following rules:
  - **Inbound Rule**: Allow RDP (TCP, port 3389) **only from my public IP address**.
  - Denied all other inbound RDP access to enforce least privilege.
- Allowed default outbound traffic for internet access.

### 3. Add Tags
- Added an instance tag:
  - **Key**: Name
  - **Value**: `CSN-Bootcamp-Week3`

### 4. Generate and Use Key Pair
- Created/selected an existing key pair (`.pem` file) for authentication.
- Downloaded and securely stored the private key.

### 5. Connect via Remote Desktop (RDP)
- Retrieved the instance’s **Public IP address** from the EC2 dashboard.
- Decrypted the Windows Administrator password using the `.pem` key.
- Connected via **Remote Desktop Protocol (RDP)** client:
  - IP: `<EC2 Public IP>`
  - Username: `Administrator`
  - Password: (decrypted from AWS)

---

## 📸 Deliverables (Screenshots)
- Screenshot of the **EC2 dashboard** showing:
  - Instance `Name = CSN-Bootcamp-Week3`
  - Instance running state
- Screenshot of the **Security Group** inbound rules allowing only RDP (3389) from my public IP
- Screenshot of a successful **RDP session** into the Windows EC2 instance

---

## 🔑 Notes
- Restricting RDP to a single trusted IP greatly reduces attack surface.  
- Tagging EC2 resources is critical for identification and cost tracking.  
- This week emphasized **secure provisioning practices** for cloud-hosted virtual machines.  

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 3 – AWS Cloud Bootcamp**
