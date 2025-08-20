# Week 8 – Hosting Static Websites on Amazon S3 with CloudFront

## 📌 Overview
The focus of Week 8 was to learn how to host a **static website** on AWS using **Amazon S3** and accelerate content delivery with **Amazon CloudFront (CDN)**.  
This demonstrated how to serve web content securely, reliably, and at scale with low latency.

---

## 🛠️ Steps Followed

### 1. Create and Configure S3 Bucket
- Created an S3 bucket named after the project (e.g., `csn-week8-site`).
- Enabled **Block Public Access OFF** for static hosting.
- Uploaded website files:
  - `index.html`
  - `error.html`
- Enabled **Static Website Hosting** under bucket properties.
- Set index document = `index.html`.

### 2. Configure Bucket Policy
- Added S3 bucket policy to allow public `GetObject` requests for website content.
- Ensured files could be accessed via bucket website endpoint.

### 3. Set Up CloudFront Distribution
- Created new **CloudFront distribution**.
- Origin domain = S3 bucket.
- Configured **Viewer Protocol Policy**: Redirect HTTP → HTTPS.
- Enabled caching and content delivery from edge locations.
- Assigned default root object = `index.html`.

### 4. Test Website
- Opened CloudFront domain URL (e.g., `dxxxx.cloudfront.net`).
- Verified static website loads correctly with HTTPS.

---

## 📸 Deliverables (Screenshots)
- Screenshot of S3 bucket with static website hosting enabled.
- Screenshot of bucket policy allowing public access.
- Screenshot of CloudFront distribution details.
- Screenshot of website loading via CloudFront domain.

---

## 🔑 Notes
- **Amazon S3** provides cost-effective static website hosting.  
- **CloudFront** ensures global performance improvements with edge caching.  
- Using CloudFront also adds an **HTTPS layer**, improving website security.  
- This setup is a building block for serverless architectures.  

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 8 – AWS Cloud Bootcamp**
