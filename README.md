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

# Architecture

```text
GitHub
   │
   ▼

Jenkins Pipeline
   │
   ▼

Docker Build
   │
   ▼

Docker Registry
   │
   ▼

Kubernetes Cluster

 ┌──────────────────┐
 │ React Frontend   │
 └──────────────────┘
           │
           ▼
 ┌──────────────────┐
 │ Spring Boot API  │
 └──────────────────┘
           │
           ▼
 ┌──────────────────┐
 │ MySQL Database   │
 └──────────────────┘

           │
           ▼
           AWS
```

---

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
