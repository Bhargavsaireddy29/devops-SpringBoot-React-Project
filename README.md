# 🚀 Student Management Platform – DevOps Project

## 📌 Project Overview

This project is a **Full Stack Student Management Platform** built using **Spring Boot (Backend)** and **React (Frontend)** and deployed using a **complete DevOps pipeline**.

The main goal of this project is to demonstrate how a modern full-stack application can be **containerized, automated, and deployed using DevOps tools** such as Docker, Jenkins, and Kubernetes.

This project includes:

* Backend REST APIs using Spring Boot
* Frontend UI using React
* MySQL database
* Docker containerization
* Jenkins CI/CD pipeline
* Kubernetes deployment

---

# 🧱 Tech Stack

### Backend

* Java
* Spring Boot
* Spring Data JPA
* REST APIs
* MySQL

### Frontend

* React
* HTML
* CSS
* JavaScript

### DevOps Tools

* Docker
* Jenkins
* Kubernetes
* Git & GitHub

---

# 🏗️ Project Architecture

```
React Frontend
      │
      ▼
Spring Boot Backend (REST API)
      │
      ▼
MySQL Database
```

Deployment Architecture:

```
GitHub
   │
   ▼
Jenkins CI/CD Pipeline
   │
   ▼
Docker Build & Push
   │
   ▼
Kubernetes Cluster
   │
   ▼
Running Application
```

---

# ⚙️ Features

* Add Student
* View Students
* Update Student Details
* Delete Student
* REST API Integration
* Frontend UI with React
* Full DevOps CI/CD pipeline

---

# 🐳 Docker Setup

The application is containerized using **Docker**.

### Build Docker Image

```
docker build -t student-backend .
```

### Run Container

```
docker run -p 8080:8080 student-backend
```

---

# 🔄 CI/CD Pipeline (Jenkins)

The CI/CD pipeline performs the following steps:

1. Pull code from GitHub
2. Build the Spring Boot application
3. Build Docker image
4. Push Docker image to Docker registry
5. Deploy application to Kubernetes

---

# ☸️ Kubernetes Deployment

The application is deployed using Kubernetes.

Kubernetes components used:

* Deployment
* Service
* Pods

Example command:

```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

---

# 📂 Project Structure

```
studentapp
│
├── backend (Spring Boot)
│
├── frontend (React)
│
├── docker
│
├── kubernetes
│
└── Jenkinsfile
```

---

# 🚀 How to Run Locally

### 1 Clone Repository

```
git clone <repository-url>
```

### 2 Run Backend

```
mvn spring-boot:run
```

### 3 Run Frontend

```
npm install
npm start
```

---

# 🎯 Learning Outcomes

Through this project I learned:

* Building REST APIs using Spring Boot
* Creating frontend applications using React
* Containerizing applications using Docker
* Automating builds using Jenkins
* Deploying applications using Kubernetes
* Implementing a complete DevOps workflow

---

# 👨‍💻 Author

**Sai Bhargav Reddy**

Final Year Engineering Student
Full Stack Developer | DevOps Enthusiast
