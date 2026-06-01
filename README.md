# Save to the Cloud ☁️

A full-stack cloud file management web application built on AWS infrastructure. Users can securely upload, retrieve, update, and delete files stored in Amazon S3 — with a private account system and a clean responsive interface.

[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![AngularJS](https://img.shields.io/badge/AngularJS-E23237?style=flat&logo=angularjs&logoColor=white)](https://angularjs.org)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://mysql.com)

---

## What it does

- **Upload files** to Amazon S3 with a single click
- **Retrieve, update, and delete** previously uploaded files
- **Private accounts** — each user only sees their own files
- **Responsive UI** — works on desktop and mobile
- Displays upload time, file name, update history per file

---

## Architecture

```
User → AngularJS Frontend
     → Node.js / Express.js Backend
     → Amazon S3 (file storage)
     → Amazon RDS MySQL (user data)
     → Elastic Beanstalk (deployment)
     → CloudFront (CDN)
     → CloudWatch + Lambda (monitoring & alerts)
```

**AWS services used:** S3, EC2, Elastic Beanstalk, RDS (MySQL), CloudFront, CloudWatch, SNS, Lambda, Auto Scaling, Elastic Load Balancing

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | AngularJS (MVC), Materialize CSS |
| Backend | Node.js, Express.js, Multer, AWS SDK |
| Database | Amazon RDS (MySQL) |
| Storage | Amazon S3 |
| Deployment | Elastic Beanstalk, EC2, Auto Scaling |
| Monitoring | CloudWatch, SNS, Lambda |

---

## Running locally

```bash
# Clone the repo
git clone https://github.com/blitztarun/AWS-cloud-project.git
cd AWS-cloud-project

# Install dependencies
npm install

# Start the server
node server.js
# App runs at http://localhost:8081
```

**Prerequisites:**
- Node.js installed
- AWS account with an S3 bucket configured
- Amazon RDS MySQL instance set up
- Add your AWS credentials and bucket name to `config.json`

---

## Key features

- Full CRUD operations on user-uploaded files
- S3 lifecycle management (S3 → S3-IA → Glacier)
- CloudWatch alarms with Lambda-triggered SNS notifications
- Auto Scaling group ensures availability during outages
- Elastic Load Balancing distributes traffic across EC2 instances

---

## Author

**Tarun Naga Sai Garlapati**  
AI Analyst @ Cialfor Research Labs · B.Tech CSE @ GCET  
[Portfolio](https://tarun-portfolio-kohl.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/garlapatitarun) · [Email](mailto:22r11a6949@gcet.edu.in)
