# 🌐 Secure Static Website on AWS (CloudFront + WAF + Monitoring)

![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonaws\&logoColor=white)
![CloudFront](https://img.shields.io/badge/CDN-CloudFront-orange)
![WAF](https://img.shields.io/badge/Security-AWS%20WAF-red)
![S3](https://img.shields.io/badge/Storage-S3-blue)
![CloudWatch](https://img.shields.io/badge/Monitoring-CloudWatch-green)
![SNS](https://img.shields.io/badge/Alerts-SNS-yellow)
![HTTPS](https://img.shields.io/badge/Security-HTTPS-brightgreen)

---

## 📌 Overview

Modern websites are targeted constantly — SQL injection, XSS, bot floods, and credential stuffing are daily realities. Hosting a static site without edge protection means threats reach the origin unchallenged. Without logging and alerting, attacks go completely undetected. A professional portfolio site must be fast, encrypted, hardened, and monitored — because it represents the image of the brand.
This project demonstrates how to build a **secure, globally distributed static website** using AWS with:

* Private S3 origin (no public access)
* CloudFront CDN with HTTPS
* AWS WAF for edge protection
* Real-time logging and alerting
* Custom domain via DNS

---

## 🏗️ Architecture

![Archicturaldiagram](docs/Archiectural.png)

# 🚀 Deployment (End-to-End)

---

## 1️⃣ Build Static Website (Local)

```bash id="l2sykq"
/solar-port
  ├── index.html
  ├── styles.css
  └── scripts.js
```

---

## 2️⃣ Upload to S3 & Validate Website (HTTP Test)

Using Amazon S3:

* Create bucket (e.g. `solar-port`)
* Upload:

  * `index.html`
  * `styles.css`
  * `scripts.js`

---

### ⚠️ Critical Step — Temporary Public Access for Validation

By default:

* S3 blocks public access
* Website **will NOT load even if files exist**

To validate functionality, add a temporary policy:

```json id="n7i1xb"
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::solar-port/*"
    }
  ]
}
```

---

### 📸 Evidence — Direct S3 Access (Not Secure)

![S3 HTTP Site](docs/s3.png)

* Site loads via S3 endpoint
* ❌ Marked **“Not Secure” (HTTP)**
* ❌ Publicly accessible (not production safe)

---

## 3️⃣ Secure the Origin (Remove Public Access)

After confirming the site works:

* ❌ Remove public bucket policy
* ✅ Keep S3 fully private

---

## 4️⃣ Create CloudFront Distribution (OAC Enabled)

Using Amazon CloudFront:

* Origin: S3 bucket
* Enable **Origin Access Control (OAC)**
* Let CloudFront generate bucket policy

### 🔐 Replace Policy

* Remove public policy
* Apply OAC-generated policy

👉 Result:

* Only CloudFront can access S3
* Direct S3 access is blocked

---

## 5️⃣ Enable HTTPS with SSL Certificate

Using AWS Certificate Manager:

* Request certificate in **us-east-1**
* Validate via DNS in GoDaddy

---

## 6️⃣ Attach Custom Domain to CloudFront

* Add custom domain (e.g. `resume.yourdomain.com`)
* Attach ACM certificate
* Enable HTTP → HTTPS redirect

---

## 7️⃣ Configure DNS

In GoDaddy:

* Type: CNAME
* Host: `resume`
* Value: CloudFront distribution domain

---

## 8️⃣ Enable AWS WAF

Using AWS WAF:

* Create Web ACL
* Add managed rules
* Attach to CloudFront

---

## 9️⃣ Enable Logging & Alerts

* WAF → CloudWatch Logs
* Metric filter:

```text id="x4trgq"
{ $.action = "BLOCK" }
```

* CloudWatch Alarm
* SNS → Email notification

---

## 📸 Final Result — Secure Production Site

![CloudFront HTTPS Site](docs/cloudfront.png)

* 🔐 HTTPS enabled
* 🛡️ Protected by WAF
* ⚡ Served via CDN
* 🔒 S3 no longer publicly accessible

---

## 🚨 Alert Pipeline

```text id="4b2v1r"
AWS WAF → CloudWatch Logs → Metric Filter → Alarm → SNS → Email
```

---

## 📊 Key Outcomes

* 🔐 HTTPS enforced
* 🛡️ Edge protection via WAF
* 🔒 Private S3 origin (OAC)
* 📊 Real-time monitoring
* 📧 Automated alerts
* ⚡ Global performance

---

## 🧠 Key Insight

> Always validate functionality before enforcing security.

This project followed a real-world workflow:

1. ✅ Verified site works via S3 (HTTP)
2. 🔒 Removed public access
3. 🚀 Introduced CloudFront + HTTPS + WAF

---

## 📌 Summary

This project demonstrates a **production-ready static website architecture** where:

* Content is delivered globally via CDN
* Traffic is filtered at the edge
* Origin is never publicly exposed
* Threats are logged and alerted in real time

---
