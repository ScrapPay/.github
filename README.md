<p align="center">
  <img src="./logo.png" alt="ScrapPay Logo" width="180"/>
</p>

<h1 align="center">ScrapPay</h1>

<p align="center">
  A scalable digital platform transforming scrap collection into a structured, transparent, and cashless ecosystem.
</p>

<p align="center">
  ♻️ Sustainability • 💳 Digital Payments • 📍 Location-based Stores • 🚚 Last-mile Pickup
</p>

---

## 🌍 About ScrapPay

**ScrapPay** is a technology-first scrap collection and recycling platform designed to digitize and organize the unstructured scrap market.

The platform enables users to:

* Discover nearby scrap stores based on location
* View accepted scrap items and live rates
* Schedule doorstep pickup with OTP verification
* Receive transparent, secure payments

For stores and operations teams, ScrapPay provides:

* Centralized order management
* Driver allocation and tracking
* City-wise operational oversight
* Audit-ready workflows

ScrapPay is built with a **global-first architecture**, starting in India and designed to scale across geographies with minimal structural change.

---

## 🏗️ Platform Architecture (High Level)

ScrapPay follows a **microservices-based backend architecture** with strict service boundaries and centralized authentication.

### Core Principles

* Single JWT issuer (Auth Service)
* Database-per-service isolation
* Clear separation of public vs internal APIs
* Ops-first control and auditability

---

## 🧩 Backend Microservices

| Service         | Responsibility                            |
| --------------- | ----------------------------------------- |
| Auth Service    | Authentication, JWT issuance, roles       |
| User Service    | End-user profiles and addresses           |
| Store Service   | Scrap stores, drivers, store inventory    |
| Catalog Service | Master scrap items and translations       |
| Order Service   | Order lifecycle, OTP, pickup flow         |
| Payment Service | Payments, settlements                     |
| OPS Service     | City-wise operations, escalations, audits |

Each service:

* Owns its database
* Exposes public and internal APIs
* Independently deployable

---

## 🔐 Security Model

* **Centralized Authentication** via Auth Service
* **JWT-based Authorization** across all services
* **Role-based Access Control (RBAC)**
* **Service-to-Service Security** using internal tokens
* **City / Store scoped access enforcement**

Security is enforced at **every service boundary**, not just at the edge.

---

## 🧑‍💻 Team Structure

ScrapPay is currently developed by a focused, high-ownership team:

### Backend Engineering

* **Ravi Kumar** — Backend Engineer & Platform Owner
* **Anukrity** — Backend Engineer

### Frontend / Mobile App

* **Alok** — Frontend & Mobile App Developer

Backend and frontend collaborate closely on API contracts, integration, and release cycles.

---

## 🧪 Engineering Standards

We follow pragmatic engineering practices inspired by mature platforms:

* RESTful APIs with versioning
* DTO-based request/response models
* Environment-based configuration
* Clear error contracts
* Structured logging & audit trails
* Minimal early abstraction, scalable by design

---

## 🚀 Current Status

* ✅ Core backend services bootstrapped
* ✅ Microservice boundaries finalized
* ✅ Security architecture locked
* 🔄 Active development (Phase 1 – MVP)

---

## 🗺️ Roadmap (High Level)

* API Gateway introduction
* Service Discovery & Config Server
* Event-driven async workflows
* Advanced OPS dashboards
* Multi-country rollout support

---

## 🤝 Contribution & Collaboration

This repository organization is currently private and under active development.

Internal contributions follow:

* Feature branches
* Clean commit history
* Peer review before merge

---

## 📜 License

All repositories under this organization are licensed under the **Apache License 2.0**, unless stated otherwise.

---

## 📬 Contact

For platform discussions, architecture decisions, or collaboration:

* GitHub Organization: **ScrapPay**
* Maintainers: Backend Team

---

<p align="center">
  Building infrastructure for a cleaner, smarter recycling economy.
</p>
