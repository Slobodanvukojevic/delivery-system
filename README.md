# Package Delivery Platform (`delivery-system`)

A full-stack microservices platform for package delivery management, consisting of Spring Boot backend microservices, an Angular web dashboard, and a native Kotlin Android application.

## Architecture Overview

The backend follows a **Database-per-Service** microservices architecture orchestrated with Spring Cloud and containerized using Docker Compose:

- **API Gateway (`8080`)** – Single entry point for clients (`frontend-angular` and `android-app`), handling request routing and JWT validation.
- **Eureka Server (`8761`)** – Service discovery and registration.
- **Config Server (`8888`)** – Centralized configuration for microservices.
- **Domain Microservices (with isolated MySQL 8.0 instances):**
  - `user-service` (`8082` | DB: `user_db` on host port `3306`)
  - `delivery-service` (`8081` | DB: `delivery_db` on host port `3307`)
  - `payment-service` (`8083` | DB: `payment_db` on host port `3308`)
  - `notification-service` (`8084` | DB: `notification_db` on host port `3309`)
  - `report-service` (`8086` | DB: `report_db` on host port `3310`)
- **MailHog (`1025` SMTP / `8025` Web UI)** – Local SMTP server for capturing and inspecting outgoing email notifications during development.

### Clients
- **`frontend-angular`** – Angular web dashboard for branch workers to manage orders, couriers, parcel lockers, and package shops.
- **`android-app`** – Native Kotlin Android application featuring Google Maps integration, Room database for offline support, and dual phone/tablet layouts.

---

## Tech Stack

- **Backend:** Java, Spring Boot, Spring Cloud (API Gateway, Eureka, Config Server, OpenFeign), Spring Security (JWT)
- **Frontend:** Angular, TypeScript, HTML, CSS
- **Mobile:** Kotlin, Android SDK, Room, Google Maps
- **Databases:** MySQL 8.0, SQLite (via Room)
- **DevOps & Tooling:** Docker, Docker Compose, MailHog

---

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js & Angular CLI (for running `frontend-angular`)
- Android Studio (for running `android-app`)

### 1. Run Backend & Infrastructure (Docker Compose)

From the root directory, start Eureka, Config Server, API Gateway, all 5 domain microservices, their dedicated MySQL databases, and MailHog:

```bash
docker compose up --build -d
```

Service health checks ensure MySQL databases and Eureka are ready before dependent services connect.

- **API Gateway:** `http://localhost:8080`
- **Eureka Dashboard:** `http://localhost:8761`
- **MailHog Web UI:** `http://localhost:8025`

To stop all containers:

```bash
docker compose down
```

*(Add `-v` if you also want to remove persisted MySQL volumes.)*

### 2. Run Angular Frontend

```bash
cd frontend-angular
npm install
ng serve
```

The web dashboard will be available at `http://localhost:4200`.

### 3. Run Android App

Open the `android-app` folder in **Android Studio**, configure your local Google Maps API key if required, and run the app on an emulator or physical device.
