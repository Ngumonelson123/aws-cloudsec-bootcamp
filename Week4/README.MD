# Week 4 – Cloud Networking with AWS VPCs and Subnets

## 📌 Overview
The focus of Week 4 was to build hands-on experience with **AWS networking** by creating and connecting multiple **Virtual Private Clouds (VPCs)**.  
This task introduced concepts of **VPC peering**, **subnets**, and **route tables**, which are essential for designing scalable and secure cloud network architectures.

---

## 🛠️ Steps Followed

### 1. Create VPCs
- Created **VPC-A** with CIDR block `10.10.0.0/16`.
- Created **VPC-B** with CIDR block `10.20.0.0/16`.

### 2. Create Subnets in Each VPC
- For each VPC:
  - **Public Subnet** (for resources requiring internet access in real-world use).
  - **Private Subnet** (isolated internal resources).
- Did not attach Internet Gateway or NAT Gateway since not required for this simulation.

### 3. Establish VPC Peering Connection
- Created a **VPC Peering Connection** between VPC-A and VPC-B.
- Accepted the connection request to activate the peering link.

### 4. Update Route Tables
- Modified **route tables** in each VPC:
  - VPC-A route table → Added route to VPC-B (`10.20.0.0/16`) via the peering connection.
  - VPC-B route table → Added route to VPC-A (`10.10.0.0/16`) via the peering connection.
- Ensured that traffic could flow between instances in both VPCs.

---

## 📸 Deliverables (Screenshots)
- Screenshot of the **two VPCs** with their respective CIDR blocks.  
- Screenshot of **public and private subnets** in each VPC.  
- Screenshot of the **VPC Peering connection** in Active status.  
- Screenshot of **route tables** showing routes pointing to the other VPC’s CIDR via the peering connection.  

---

## 🔑 Notes
- **VPC peering** allows communication between two VPCs using private IPs, but it is non-transitive (only directly connected VPCs can talk to each other).  
- Using **separate CIDR ranges** (`10.10.0.0/16` and `10.20.0.0/16`) is required for successful peering.  
- Subnetting within VPCs enables segregation of workloads (public vs private).  

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 4 – AWS Cloud Bootcamp**
