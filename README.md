# 🚆 IRCTC Backend — Distributed Railway Booking Platform

> A production-style microservices backend inspired by IRCTC, built to demonstrate scalable distributed systems architecture, event-driven communication, and real-world backend engineering practices.

**Author:** Yaduvar Kansal

---

## 📋 Table of Contents

* Overview
* Architecture
* Tech Stack
* Core Engineering Concepts
* Services
* Kafka Event Flow
* Infrastructure
* Getting Started
* API Documentation
* Environment Variables
* Project Structure

---

# 🎯 Overview

IRCTC Backend is a fully distributed railway booking platform designed using modern microservices architecture principles. The system focuses on scalability, fault tolerance, asynchronous communication, distributed locking, and production-grade backend patterns commonly used in large-scale systems.

This project demonstrates how real-world booking platforms coordinate multiple independent services while maintaining consistency, reliability, and performance under concurrent workloads.

---

# ✨ Key Features

### 🔐 Authentication & Security

* JWT Authentication (Access + Refresh Tokens)
* OTP-based Email Verification
* Google OAuth Integration
* Role-based authorization
* Secure internal service communication

### ⚡ Distributed Systems Concepts

* API Gateway Architecture
* Database-per-Service Pattern
* Event-Driven Communication using Kafka
* Saga-based Booking Workflow
* Circuit Breakers & Rate Limiting
* Dead Letter Queue (DLQ) Handling

### 🚄 Booking & Inventory

* Distributed Seat Locking using Redis
* Concurrent Booking Handling
* Booking Expiry & Automatic Unlocking
* Payment Verification Workflow
* Booking Cancellation & Refund Flow

### 🔍 Search & Discovery

* Elasticsearch-powered Train Search
* Station Autocomplete
* Real-time Seat Availability Updates

### 📦 Infrastructure & DevOps

* Dockerized Development Environment
* Kafka + Zookeeper Setup
* Redis Stack + RedisInsight
* PostgreSQL + Prisma ORM
* Kibana + Kafka UI + pgAdmin

---

# 🏗️ High-Level Architecture

```text
Frontend (React)
        │
        ▼
API Gateway
(JWT, Rate Limit, Circuit Breaker)
        │
 ┌──────┼───────────────────────────┐
 │      │        │        │         │
 ▼      ▼        ▼        ▼         ▼
User  Search   Admin   Booking   Payment
Svc    Svc      Svc      Svc       Svc
 │                              │
 └──────────────┬───────────────┘
                ▼
          Inventory Service
                │
                ▼
        Kafka Event Bus
                │
                ▼
      Notification Service
```

---

# 🧠 Engineering Concepts Implemented

This project demonstrates several advanced backend engineering patterns:

| Concept                   | Implementation                     |
| ------------------------- | ---------------------------------- |
| API Gateway               | Centralized request routing & auth |
| Saga Pattern              | Distributed booking coordination   |
| Distributed Locking       | Redis-based seat locks             |
| Event-Driven Architecture | Kafka producers & consumers        |
| Circuit Breaker           | Downstream failure isolation       |
| Rate Limiting             | Redis-backed throttling            |
| DLQ Handling              | Kafka consumer retry strategy      |
| Database-per-Service      | Independent service ownership      |
| Search Indexing           | Elasticsearch sync consumers       |

---

# 🛠️ Tech Stack

## Backend

* Node.js
* Express.js
* Prisma ORM
* PostgreSQL
* Redis
* Kafka
* Elasticsearch
* Razorpay
* SendGrid

## Frontend

* React 18
* Vite
* Tailwind CSS
* Zustand
* React Hook Form

## DevOps & Infrastructure

* Docker
* Docker Compose
* Kafka UI
* Kibana
* RedisInsight
* pgAdmin

---

# 🚀 Why This Project?

The goal of this project was to deeply understand how scalable backend systems are designed in production environments.

Instead of building a monolithic CRUD application, this platform focuses on:

* distributed communication,
* service isolation,
* asynchronous workflows,
* failure recovery,
* concurrency management,
* and infrastructure orchestration.

The architecture intentionally mirrors patterns used in large-scale systems such as:

* railway reservation platforms,
* ticket booking systems,
* fintech transaction systems,
* and e-commerce order pipelines.

---

# 👨‍💻 Author

### Yaduvar Kansal

Backend & Distributed Systems Enthusiast

Focused on:

* Scalable Backend Architecture
* Distributed Systems
* System Design
* Kafka & Event-Driven Systems
* High-Performance APIs
* Microservices Infrastructure

---
