📌 Project Overview

Designed and deployed a secure multi-tier web architecture on AWS with frontend and backend separated via Application Load Balancers and database isolated in a private subnet.

This project demonstrates production-level cloud architecture design using Docker, AWS networking best practices, and secure application deployment.

🏗 Architecture Design

This project follows a 3-Tier Architecture Model:

1️⃣ Presentation Tier

React (Vite) Frontend

Dockerized

Deployed behind AWS Application Load Balancer (Public Subnet)

2️⃣ Application Tier

Node.js + Express Backend

Google OAuth Authentication

JWT Authorization

Dockerized

Deployed behind separate AWS ALB

3️⃣ Data Tier

Database deployed in Private Subnet

Not publicly accessible

Accessible only from backend security group

</code> 🌐 Architecture Flow

User
  ↓
Frontend ALB (Public Subnet)
  ↓
Frontend Container (Docker)
  ↓
Backend ALB (Public Subnet)
  ↓
Backend Container (Docker)
  ↓
Database (Private Subnet)

☁️ AWS Services Used

VPC

Public & Private Subnets

Internet Gateway

Route Tables

Application Load Balancer (ALB)

Security Groups

IAM Roles

Docker

MongoDB / RDS

CloudWatch

🔐 Security Best Practices Implemented

Database isolated in private subnet

Backend accessible only via ALB

Strict Security Group rules

Environment variables used for secrets

No hardcoded credentials

🐳 Dockerization

Both frontend and backend are containerized.

Backend

docker build -t backend .
docker run -p 5000:5000 --env-file .env backend

Frontend

docker build -t frontend .
docker run -p 3000:3000 frontend

📈 Key DevOps Skills Demonstrated

VPC Architecture Design

Multi-tier deployment

Subnet segregation

Load Balancer configuration

Docker containerization

Secure environment variable management

OAuth integration in cloud

Debugging container networking issues


