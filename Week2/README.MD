# Week 2 – AWS Identity Center & Permission Sets

## 📌 Overview
The focus of Week 2 was learning how to configure **AWS Identity Center** (formerly AWS SSO), create users, and assign them appropriate permission sets to follow the principle of least privilege.  
This ensures that users only get the exact permissions they need to perform their jobs securely.

---

## 🛠️ Steps Followed

### 1. Enable AWS Identity Center
- Navigated to **AWS Identity Center** in the Management Console.  
- Enabled Identity Center in the chosen region.  
- Linked Identity Center to the AWS Organization for centralized identity and access management.  

### 2. Create a New User
- Created a new user directly in AWS Identity Center (email-based login).  
- Provided login details so the user can authenticate into the AWS portal.  

### 3. Assign Permission Set
- Created a new **Permission Set** using a predefined AWS policy:
  - **SecurityAudit** job function policy.  
- Assigned this permission set to the newly created user.  
- This gave the user auditing permissions without granting unnecessary privileges.  

### 4. User Login Test
- User received an email invite with login link.  
- Verified that the user could successfully sign in to AWS Identity Center and only had SecurityAudit-level access.  

---

## 📸 Deliverables (Screenshots)
- Screenshot of **AWS Identity Center** instance showing the new user.  
- Screenshot of the **Permission Set (SecurityAudit)** assigned to the user.  
- Screenshot of the user login / assigned application permissions.  

---

## 🔑 Notes
- **AWS Identity Center** is the evolution of AWS SSO — integrates with AWS Organizations for centralized management.  
- Using **predefined job function policies** (like SecurityAudit) simplifies applying least-privilege principles.  
- This setup prepares for role-based access control (RBAC) in larger enterprise environments.  

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 2 – AWS Cloud Bootcamp**
