# How to Run the E-Commerce Microservices App

This guide explains how to run the `ecom-app` project on your local machine.

## 📋 Prerequisites

Before starting, ensure you have the following installed:

1.  **Java 21** (Used: `C:\Program Files\Eclipse Adoptium\jdk-21.0.9.10-hotspot`)
    *   *Note: I have updated `run_working.ps1` to use this specific path.*
2.  **Docker Desktop** (REQUIRED for Kafka & Zookeeper)
    *   *Must be running before you start anything.*
3.  **Node.js** (Required for the `ecom-web-app` frontend)
    *   *You have it installed in `C:\Program Files\nodejs\`.*
4.  **GitHub Repository** (CRITICAL)
    *   **Action Required**: You MUST create a **public** repository named `ecom-app` on your GitHub account (`ChidoubReda`).
    *   **Why?**: The Config Service tries to fetch `application.properties` from `https://github.com/ChidoubReda/ecom-app.git`. If this repo doesn't exist or is empty, the app will fail.
    *   **Push Code**: After creating the repo, push this entire project to it.

## 🚀 Quick Start (Scripted)

1.  **Start Kafka**:
    ```powershell
    cd kafka-ecom
    docker-compose up -d
    cd ..
    ```

2.  **Run Services**:
    I have updated the script to use your specific JDK 21 path:
    ```powershell
    .\run_working.ps1
    ```

## 🛠️ Manual Startup Guide

If you prefer manual control:

### Phase 1: Infrastructure
1.  **Discovery Service** (Port 8761)
2.  **Config Service** (Port 9999) *(Needs GitHub Repo!)*

### Phase 2: Message Broker
3.  **Kafka & Zookeeper** (Docker)

### Phase 3: Core Services
4.  **Gateway Service** (Port 8888)
5.  **Customer Service** (Port 8081)
6.  **Inventory Service** (Port 8082)

### Phase 4: Business Logic & Analytics
7.  **Billing Service** (Port 8083)
8.  **Kafka Ecom** (Analytics Consumer)

### Phase 5: Frontend
9.  **Web App** (Port 4200)
    ```bash
    cd ecom-web-app
    npm install
    npm start
    ```

## 🔍 Access Points

*   **Discovery Dashboard**: [http://localhost:8761](http://localhost:8761)
*   **Web App**: [http://localhost:4200](http://localhost:4200)
