# Fitness App

A Fitness App built using Microservices architecture that allows users to track activities, manage user data, and provides scalable backend services.

## 🧠 Project Overview

This repository contains a **microservices-based fitness application**. It includes multiple services like:

| Service | Purpose |
|---------|---------|
| `eureka` | Service registry for all backend services |
| `gateway` | API Gateway for routing requests |
| `userservice` | Handles user-related operations |
| `activityservice` | Manages fitness activity data |
| `configserver` | Central configuration management |
| `fitness-app-frontend` | Frontend UI for fitness app |

Each service runs independently, making the app scalable and easy to maintain. :contentReference[oaicite:1]{index=1}

---

## 🚀 Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Java (Spring Boot) |
| Service Discovery | Eureka |
| API Gateway | Spring Cloud Gateway |
| Frontend | (JavaScript / HTML / CSS) |
| Config Server | Spring Cloud Config |
| Build Tool | Gradle/Maven |
| Version Control | Git & GitHub | :contentReference[oaicite:2]{index=2}

---

## 📁 Folder Structure

Fitness_App/
├── eureka/
├── gateway/
├── userservice/
├── activityservice/
├── configserver/
└── fitness-app-frontend/

yaml
Copy code

Each module contains its own code and configuration. :contentReference[oaicite:3]{index=3}

---

## 🛠️ How To Run

### 🔹 Prerequisites

Make sure you have installed:

- Java JDK 11+
- Maven or Gradle
- Node.js (if frontend uses npm)
- Git

### 🔹 Clone This Repo

```bash
git clone https://github.com/triptii190804/Fitness_App.git
cd Fitness_App
🔹 Start Backend Services (Example with Maven)
Start services in separate terminals:

bash
Copy code
cd eureka
mvn spring-boot:run

cd ../configserver
mvn spring-boot:run

cd ../userservice
mvn spring-boot:run

cd ../activityservice
mvn spring-boot:run

cd ../gateway
mvn spring-boot:run
📌 Frontend
If the frontend is a static app (HTML/CSS/JS), just open the index.html or serve it with a local server:

bash
Copy code
cd fitness-app-frontend
npx http-server
Visit: http://localhost:8080 (or configured port)

🧪 Features
✔ Service Discovery with Eureka
✔ Centralized Config Server
✔ API Routing with Gateway
✔ User management & Activity tracking
✔ Modular microservices architecture 
GitHub

📊 Architecture Diagram (Simple)
scss
Copy code
User → API Gateway → (Users / Activity)  
               │  
         Eureka (Service Registry)  
               │  
        Config Server (Properties)
👩‍💻 Author
Tripti Singh
✨ GitHub: https://github.com/triptii190804

📝 License
This project is open-source and free to use ✨
