# Week 9 – Securing Custom Domains with HTTPS on AWS

## 📌 Overview
This week’s task was to register and configure a custom domain, secure it with HTTPS using **AWS Certificate Manager (ACM)**, and serve static content from an **S3 bucket** through **CloudFront**.  
Instead of Freenom, I used **Cloudflare** to manage my domain (**usenlease.com**).

---

## 🛠️ Steps Followed

### 1. Domain Setup
- Domain: `usenlease.com` (active under Cloudflare).
- Configured Cloudflare DNS to later point to CloudFront.

### 2. S3 Static Website
- Created an S3 bucket named `usenlease.com`.
- Uploaded a sample `index.html` page for testing.
- Enabled CloudFront **Origin Access Control (OAC)** so only CloudFront can fetch objects.

### 3. SSL Certificate with ACM
- Requested a public SSL certificate in **us-east-1 (N. Virginia)** for:
  - `usenlease.com` (validated ✅)
  - `www.usenlease.com` (pending validation – optional)
- DNS validation completed by adding ACM CNAME records into Cloudflare DNS.
- Certificate status: **Issued**.

### 4. CloudFront Distribution
- Created CloudFront distribution with:
  - **Origin** = S3 bucket
  - **Viewer Protocol Policy** = Redirect HTTP → HTTPS
  - **Alternate Domain** = `usenlease.com`
  - **Custom SSL Certificate** = ACM certificate (`usenlease.com`)

### 5. DNS Configuration (Cloudflare)
- Updated Cloudflare DNS records:
  - `usenlease.com` → **CNAME** → `d1bto8sd52ttks.cloudfront.net`
  - Proxy status = **Proxied (Orange Cloud)** for CDN + WAF
- (Optional) Setup redirect rule to forward `www.usenlease.com` → `usenlease.com`

### 6. Testing
- Accessed `https://usenlease.com`
- Static page loads successfully with HTTPS padlock 🔒

---

## 📸 Deliverables (Screenshots)
- Route 53 / Cloudflare DNS records pointing to CloudFront  
- ACM Certificate with status **Issued**  
- CloudFront distribution with custom domain + SSL attached  
- Browser screenshot showing site accessible via `https://usenlease.com`  

---

## 🔑 Notes
- Freenom was unavailable, so Cloudflare was used as registrar + DNS.  
- Only the root domain (`usenlease.com`) was validated, but `www` can be added later by validating its ACM CNAME record.  
- Cloudflare Page Rules or redirects can ensure `www` → root domain consistency.  

---

✍️ **Author:** Nelson Ngumo  
📅 **Week 9 – AWS Cloud Bootcamp**
