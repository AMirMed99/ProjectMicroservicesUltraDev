# Travel Agency – Microservices Architecture

## 📚 Academic Project

This project is a collaborative academic work and represents our first practical implementation of a distributed microservices architecture.

The goal was to design and deploy a scalable travel agency platform using service discovery, API gateway routing, containerization, and independent service deployment.

---

## 🏗 Architecture Overview

The system follows a distributed microservices architecture.

### Core Infrastructure
- **Eureka Server** – Service Discovery
- **API Gateway** – Centralized routing
- **Docker & Docker Compose** – Container orchestration

### Microservices Implemented
1. User Service (Node.js + Express + MongoDB)
2. Hotel Service (Spring Boot + MySQL)
3. Reclamation Service (Spring Boot + H2)
4. Promotions Service (Spring Boot + H2)
5. Restaurant / Places Service (Spring Boot + H2)
6. Blog Service (Spring Boot + H2)

Each service is independently developed, deployed, and registered to the Eureka Discovery Server.

---

## 🐳 Containerization

All services are containerized using Docker.

The entire system is orchestrated using:
docker-compose up --build

This command builds and runs all services, databases, and infrastructure components as a multi-container application.

---

## 🛠 Technologies Used

### Backend
- Java 8
- Spring Boot
- Spring Data JPA
- Netflix Eureka
- API Gateway
- Node.js
- Express.js

### Frontend
- React.js

### Databases
- MySQL
- MongoDB
- H2 (in-memory)

### DevOps
- Docker
- Docker Compose

---

## 🚀 Key Concepts Implemented

- Service Discovery with Eureka
- Centralized API Gateway Routing
- Independent Microservice Deployment
- RESTful API Communication
- Containerized Distributed System

---
