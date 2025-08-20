# Week 7 – Monitoring & Observability with Amazon CloudWatch

## 📌 Overview
The focus of Week 7 was to implement **monitoring and observability** on AWS using **CloudWatch**.  
This exercise introduced concepts of metrics, dashboards, and alarms, which are critical for ensuring application health and proactive issue detection.

---

## 🛠️ Steps Followed

### 1. Explore CloudWatch Metrics
- Navigated to **CloudWatch Console → Metrics**.
- Observed built-in metrics for:
  - **EC2 Instances** (CPU utilization, network in/out, disk reads/writes).
  - **RDS Database** (CPU usage, free storage, connections).
  - **ECS Tasks/Services** (CPU/Memory utilization).

### 2. Create a Custom Dashboard
- Created a **CloudWatch Dashboard** named `CSN-Bootcamp-Week7`.
- Added widgets for:
  - EC2 CPU Utilization
  - RDS Free Storage Space
  - ECS Task CPU/Memory usage
- Configured graphs for real-time visualization.

### 3. Configure Alarms
- Created CloudWatch alarms to notify on thresholds:
  - EC2 CPU Utilization > 70% (High load condition).
  - RDS Free Storage < 500MB (Low storage alert).
- Connected alarms to **SNS Topic** for email notifications.

### 4. Test Monitoring
- Stress-tested EC2 instance using load generation to trigger the CPU alarm.
- Observed metrics update on dashboard.
- Verified alarm email notification delivery.

---

## 📸 Deliverables (Screenshots)
- Screenshot of CloudWatch dashboard with multiple widgets.
- Screenshot of CloudWatch alarms configuration.
- Screenshot of an email/SNS notification triggered by an alarm.

---

## 🔑 Notes
- CloudWatch provides a **single pane of glass** for monitoring AWS resources.
- **Dashboards** enable real-time visibility.
- **Alarms + SNS** provide proactive alerts, crucial for production reliability.
- Monitoring + observability = cornerstone of DevOps practices.

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 7 – AWS Cloud Bootcamp**
