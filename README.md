# AWS Portfolio Website

This project showcases my personal portfolio website, originally hosted on GitHub Pages and later migrated to AWS to improve scalability, performance, and security.

## 🌐 Live Website
https://rkportfolio.co.uk

## 🔄 Project Evolution

The portfolio was initially deployed using GitHub Pages as a simple static site.

To build hands-on cloud experience and create a more production-like setup, I migrated the site to AWS using a custom domain and a secure architecture.

This allowed me to move from a basic hosting solution to a more scalable and industry-relevant setup.

## 🧱 Architecture

The current architecture is built using AWS services:

- Route 53 handles DNS and routes traffic from the custom domain  
- CloudFront provides HTTPS and global content delivery  
- S3 stores the static website files in a private bucket  
- CloudFront accesses S3 securely using Origin Access Control  

![Architecture](assets/images/architecture.png)

## ⚙️ Technologies Used

- Amazon S3 (static storage)
- Amazon CloudFront (CDN + HTTPS)
- Amazon Route 53 (DNS routing)
- AWS Certificate Manager (SSL)
- GitHub (initial hosting and version control)

## 🚀 Features

- Custom domain with HTTPS  
- Secure private S3 bucket (not publicly accessible)  
- Global content delivery via CloudFront  
- Migration from GitHub Pages to AWS  

## 🧠 Key Decisions

- Migrated from GitHub Pages to AWS to gain hands-on cloud experience  
- Used S3 for cost-effective static hosting  
- Implemented CloudFront to improve performance and enforce HTTPS  
- Kept S3 private using Origin Access Control for better security  

## 🔧 Challenges

- Configuring DNS validation for SSL certificates  
- Setting up correct S3 bucket policies with CloudFront  
- Debugging AccessDenied errors caused by permissions and caching  

## 🔄 Improvements

- Implement CI/CD pipeline (GitHub → AWS deployment)  
- Add monitoring and logging (CloudWatch)  
- Improve frontend design and responsiveness  
- Expand portfolio with additional AWS-based projects  

## 📂 Repository Structure
