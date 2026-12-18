# 🚀 E-Commerce Application on AWS

## Project Overview

A scalable E-Commerce Application deployed using modern DevOps practices and AWS cloud infrastructure.

The application follows a three-tier architecture consisting of React frontend, Spring Boot backend, and MySQL database with complete CI/CD automation.

---

# 💻 Technology Stack

## Frontend

- ReactJS
- HTML5
- CSS3
- JavaScript

## Backend

- Java 17
- Spring Boot
- Maven

## Database

- MySQL

## DevOps

- Git
- GitHub
- Jenkins
- Docker
- Kubernetes
- Terraform
- AWS

---

# Features

### User Module

- User Registration
- User Login
- Profile Management

### Product Module

- Add Product
- Update Product
- Delete Product
- View Product

### Cart Module

- Add to Cart
- Remove from Cart
- Checkout

### Order Module

- Place Order
- Track Order

---
## 🏗️ AWS DevOps Project Architecture

### 🔄 CI/CD Pipeline

```text
GitHub Repository
       |
       v
Jenkins CI/CD Pipeline
       |
       v
Maven Build & Unit Testing
       |
       v
Docker Image Build
       |
       v
Amazon ECR
       |
       v
Amazon EKS Deployment
```

### ☁️ AWS Cloud Infrastructure

```text
AWS Cloud
|
|-- Amazon VPC
|   |
|   |-- Public Subnets
|   |   |
|   |   |-- Application Load Balancer
|   |   |-- NAT Gateway
|   |
|   |-- Private Subnets
|       |
|       |-- Amazon EKS Cluster
|       |   |
|       |   |-- React Frontend Pods
|       |   |-- Spring Boot Backend Pods
|       |
|       |-- Amazon RDS MySQL
|
|-- Amazon ECR
|   |-- Frontend Docker Image
|   |-- Backend Docker Image
|
|-- Amazon EC2
|   |-- Jenkins Server
|
|-- Amazon CloudWatch
|   |-- Application Logs
|   |-- Infrastructure Monitoring
```

### 🖥️ Three-Tier Application Architecture

```text
             INTERNET USERS
                    |
                    v
        AWS APPLICATION LOAD BALANCER
                    |
                    v
        +------------------------+
        |   FRONTEND LAYER       |
        |   ReactJS + Nginx      |
        |   Kubernetes Pods      |
        +------------------------+
                    |
                    v
        +------------------------+
        |   BACKEND LAYER        |
        |   Java Spring Boot     |
        |   REST APIs            |
        |   Kubernetes Pods      |
        +------------------------+
                    |
                    v
        +------------------------+
        |   DATABASE LAYER       |
        |   Amazon RDS MySQL     |
        |   Private Database     |
        +------------------------+
```

### 📊 Monitoring & Logging

```text
Amazon EKS Cluster
       |
       |-- Prometheus
       |      |
       |      v
       |   Grafana Dashboards
       |
       |-- Amazon CloudWatch
              |
              |-- Application Logs
              |-- Container Logs
              |-- Infrastructure Metrics
```

### 🛠️ Infrastructure Automation

```text
Terraform
   |
   |-- AWS VPC
   |-- Public & Private Subnets
   |-- IAM Roles & Policies
   |-- Amazon EC2
   |-- Amazon EKS
   |-- Amazon ECR
   |-- Amazon RDS MySQL
   |-- Application Load Balancer
   |-- Security Groups
```

---

### 🚀 Complete DevOps Workflow

1. **Developer** pushes application code to GitHub.
2. **Jenkins** triggers the CI/CD pipeline.
3. **Maven** builds and tests the Spring Boot application.
4. **Docker** builds frontend and backend container images.
5. **Amazon ECR** stores the container images.
6. **Amazon EKS** deploys the application using Kubernetes.
7. **AWS ALB** routes incoming application traffic.
8. **Amazon RDS MySQL** stores application data.
9. **Prometheus & Grafana** monitor application performance.
10. **AWS CloudWatch** collects infrastructure and application logs.
11. **Terraform** manages AWS infrastructure using Infrastructure as Code.

------

# CI/CD Pipeline

## Source Code

```bash
git clone repository
```

## Build

```bash
mvn clean package
```

## Docker Build

```bash
docker build -t ecommerce-app .
```

## Deployment

```bash
kubectl apply -f kubernetes/
```

---

# Docker

Build Image

```bash
docker build -t ecommerce-app .
```

Run Container

```bash
docker run -p 8080:8080 ecommerce-app
```

---

# Kubernetes

Deploy Application

```bash
kubectl apply -f deployment.yaml
```

Expose Service

```bash
kubectl apply -f service.yaml
```

Verify

```bash
kubectl get pods

kubectl get svc
```

---

# Terraform

Initialize

```bash
terraform init
```

Plan

```bash
terraform plan
```

Apply

```bash
terraform apply
```

---

# Security

✅ IAM

✅ Security Groups

✅ Kubernetes RBAC

✅ Secrets

✅ Infrastructure as Code

---

# Monitoring

- Prometheus
- Grafana
- CloudWatch

---

# Screenshots

```text
images/

├── architecture.png
├── github.png
├── jenkins.png
├── docker.png
├── kubernetes.png
├── terraform.png
├── homepage.png
└── dashboard.png
```

---

# Key Achievements

- Built E-Commerce APIs using Spring Boot.
- Integrated MySQL Database.
- Implemented CI/CD using Jenkins.
- Containerized application using Docker.
- Deployed application on Kubernetes.
- Provisioned AWS infrastructure using Terraform.
- Implemented monitoring and observability.

---

# Resume Description

Designed and deployed an E-Commerce Application using Java Spring Boot, ReactJS, MySQL, Docker, Jenkins, Kubernetes, Terraform, and AWS. Implemented CI/CD automation, containerization, cloud infrastructure provisioning, and application deployment using DevOps best practices.

---

# Skills Demonstrated

Java

Spring Boot

ReactJS

MySQL

Docker

Jenkins

Kubernetes

Terraform

AWS

Git

GitHub

CI/CD

DevOps

---

# Author

Shivprasad Vishwanath Suryakar
