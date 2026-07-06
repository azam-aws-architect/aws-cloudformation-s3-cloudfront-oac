# Project 45: Automated Secure Static Website Infrastructure via AWS CloudFormation

## 🎯 Architecture Overview
This project automates the deployment of a highly secure, production-ready static website hosting infrastructure on AWS using **Infrastructure as Code (IaC)** via **AWS CloudFormation**. 

The architecture ensures that the S3 bucket remains completely private, forcing all traffic to safely route through Amazon CloudFront via **Origin Access Control (OAC)** with automated HTTPS enforcement.

---

## 🛠️ Tech Stack & Services
* **Infrastructure as Code (IaC):** AWS CloudFormation (YAML blueprinting)
* **Storage Component:** Amazon S3 (Fully Private, Block Public Access enabled)
* **Content Delivery Network (CDN):** Amazon CloudFront (Global edge caching)
* **Security Layer:** Origin Access Control (OAC), IAM Bucket Policies, Secure TLS/HTTPS

---

## 🚀 Key Features Implemented
* **Zero Public S3 Exposure:** Configured `PublicAccessBlockConfiguration` to strictly block all public ACLs and bucket policies, ensuring data isolation.
* **CloudFront OAC Integration:** Utilized modern Origin Access Control (OAC) instead of legacy OAI to sign requests to the S3 origin natively using AWS Signature Version 4 (SigV4).
* **Automated HTTPS Enforcement:** Configured CloudFront default cache behaviors to automatically redirect insecure `http://` requests to secure `https://`.
* **Dynamic Resource Naming:** Used CloudFormation intrinsic functions like `!Sub` and `!GetAtt` to maintain dynamic stack deployment flexibility and reuse.

---

## 💻 Deployment Steps

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/YOUR_GITHUB_USERNAME/aws-cloudformation-s3-cloudfront-oac.git](https://github.com/YOUR_GITHUB_USERNAME/aws-cloudformation-s3-cloudfront-oac.git)
