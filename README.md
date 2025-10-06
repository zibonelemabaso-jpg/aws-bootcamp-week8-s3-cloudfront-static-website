# aws-bootcamp-week8-s3-cloudfront-static-website
“Static Website Hosting using AWS S3 and CloudFront | AWS Bootcamp Week 8”

# AWS Bootcamp Week 8 — Deploying a Static Website on S3 with CloudFront

This project demonstrates how I deployed a **personal static website** using **Amazon S3** for hosting and **Amazon CloudFront** for secure, high-performance content delivery.

---

## 🎯 Objective
To host a static website using AWS services, implement content distribution through CloudFront, and ensure secure, scalable, and cost-effective website delivery.

---

## ⚙️ Steps Completed

1. **Created an Amazon S3 Bucket**
   - Created a new S3 bucket to store static website files.
   - Uploaded all necessary HTML, CSS, and supporting files.

2. **Enabled Static Website Hosting**
   - Activated static website hosting in the S3 bucket settings.
   - Set the **index document** to `index.html`.

3. **Configured Bucket Policy**
   - Applied a bucket policy to allow **public read access** for website content.
   - Ensured all objects were accessible through the bucket’s website endpoint.

4. **Tested S3 Static Website**
   - Verified that the S3 static website endpoint was working correctly and accessible via HTTP.

5. **Created a CloudFront Distribution**
   - Used the S3 bucket as the **origin** for the CloudFront distribution.
   - Configured **viewer protocol policy** to redirect HTTP to HTTPS for secure access.

6. **Deployed and Validated**
   - Waited for CloudFront distribution deployment to complete.
   - Accessed the live website using the **CloudFront domain name** to confirm successful delivery.

---

## 📸 Screenshots
Included in the [`/screenshots`](./screenshots) folder:
- S3 Bucket configuration  
- Bucket policy with public read access  
- CloudFront distribution details  
- Live website loaded through CloudFront  

---

## ✅ Outcome
The static website was successfully deployed and delivered through **Amazon CloudFront**, ensuring faster content delivery, improved security, and global scalability.

---

## 🧠 Skills Demonstrated
- S3 static website hosting  
- CloudFront content distribution  
- IAM & bucket policy configuration  
- Web performance optimization on AWS  
- Secure content delivery with HTTPS  

---

**LinkedIn:** [www.linkedin.com/in/mpendulo-mabaso-50a1b8315](https://www.linkedin.com/in/mpendulo-mabaso-50a1b8315)  
**GitHub:** [https://github.com/zibonelemabaso-jpg](https://github.com/zibonelemabaso-jpg)
