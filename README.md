<div align="center">

# 🏪 Anuradha Agencies

### Wholesale Catalogue & Ordering Platform

A full-stack B2B catalogue and ordering system built for a wholesale distribution shop — customers browse products across multiple agencies and place orders with zero friction, while the owner manages the entire catalogue and order pipeline from a dedicated admin dashboard.

[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.5-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT-black?style=flat&logo=jsonwebtokens)](https://jwt.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](#license)

</div>

---

## 📖 Overview

Anuradha Agencies replaces a manual, phone-call-driven ordering process with a self-serve web app. Customers need **no account at all** — they open the site, browse or search products from 15+ agencies, build a cart, and check out with just a shop name and phone number. The order is saved to the database and optionally forwarded to the owner's WhatsApp as a pre-filled message. The owner logs in separately to a secured dashboard to manage agencies, products, variants, and incoming orders.

The project is deliberately built with a **clean separation of concerns**: a stateless Spring Boot REST API secured with JWT, and a single-page React frontend that talks to it exclusively over HTTP — meaning the same backend can serve the web app, a Capacitor-wrapped Android app, or any future client without modification.

## ✨ Features

### For Customers (no login required)
- Browse all products at a glance, or filter by agency
- Live product search across every agency at once (debounced)
- Product variants (sizes) selected via dropdown with a quantity stepper
- Persistent cart with add/remove and running item count
- One-step checkout — just shop name + phone number
- Optional WhatsApp handoff with a pre-filled order message
- Installable as a Progressive Web App (home-screen icon, works offline-shell)

### For the Owner (JWT-authenticated)
- Secure login, independent of the customer flow
- Full CRUD on Agencies, Products, and Product Variants (soft-delete/deactivate)
- Live order queue with status transitions: `NEW → ACCEPTED → COMPLETED` (or `REJECTED`)
- Change password from within the app
- Sidebar-based dashboard with a responsive mobile drawer

### Engineering
- Stateless JWT authentication (BCrypt-hashed passwords, no session state)
- Centralized global exception handling with consistent JSON error shapes
- Environment-variable-driven configuration (zero secrets hardcoded for deployment)
- CORS configured for web, PWA, and native (Capacitor) origins
- Scheduled cleanup job purging orders older than 10 days
- Toast/confirm UI system replacing all native browser dialogs
- Fully responsive: card grids, mobile sidebar drawer, no fixed-width overflow

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.5.5, Spring Security, Spring Data JPA (Hibernate) |
| Auth | JWT (`jjwt` 0.12.6), BCrypt password hashing |
| Database | MySQL |
| Frontend | React 18, Vite 5, plain CSS (custom design system, no UI framework) |
| Mobile | Capacitor 6 (Android), Web App Manifest + Service Worker (PWA) |
| Deployment | Netlify (frontend), Render (backend, Docker), Aiven (managed MySQL) |

## 🏗️ Architecture

```
Browser / PWA / Capacitor Android App
              │
              │  HTTPS (JSON)
              ▼
     ┌─────────────────────┐
     │   Spring Boot API    │
     │  ┌────────────────┐  │
     │  │  Controllers    │  │   /api/auth   (owner login only)
     │  │  Services       │  │   /api/catalogue  (public)
     │  │  Repositories    │  │   /api/orders     (public)
     │  │  Security (JWT)  │  │   /api/owner      (JWT + ROLE_OWNER)
     │  └────────────────┘  │
     └──────────┬───────────┘
                │ JPA / Hibernate
                ▼
           ┌─────────┐
           │  MySQL  │
           └─────────┘
```

### Backend package structure
```
shop_catalogue/
├── controller/     REST endpoints (Auth, Catalogue, Order, Owner, OwnerOrder)
├── service/        Business logic (AuthService, OrderService, DataInitializer, OrderCleanupService)
├── repository/     Spring Data JPA interfaces
├── entity/         JPA entities (Agency, Product, ProductVariant, ShopOrder, OrderItem, User)
├── dto/            Request/response records, decoupled from entities
└── security/       JWT filter, SecurityConfig, CORS
```

### Frontend structure
```
frontend/
├── src/
│   ├── App.jsx      All components (Home, Owner Login, Customer flow, Owner Dashboard)
│   ├── App.css       Design system (CSS variables, animations, responsive layout)
│   └── main.jsx       Entry point + service worker registration
└── public/            PWA manifest, icons, service worker
```

## 🔐 Security Model

| Route prefix | Access |
|---|---|
| `/api/auth/login` | Public — owner login only (no customer accounts exist) |
| `/api/catalogue/**` | Public — browsing and search |
| `/api/orders` | Public — placing an order requires no account |
| `/api/owner/**` | **JWT required**, `ROLE_OWNER` only |

Every write operation on the owner side is authorized server-side via Spring Security — the frontend hiding a button is a UX convenience, never the actual access control.

## 🚀 Getting Started

### Prerequisites
- Java 21 (JDK)
- MySQL Server
- Node.js 18+
- Maven (or use an IDE's built-in support — this project has been developed in both Eclipse and IntelliJ)

### 1. Clone and configure the database
```bash
git clone https://github.com/<your-username>/anuradha-agencies.git
cd anuradha-agencies
```
```sql
CREATE DATABASE shop_catalogue;
```

### 2. Backend
```bash
cd backend/shop-catalogue-backend
```
Edit `src/main/resources/application.properties` (or set the equivalent environment variables — see table below) with your MySQL credentials, WhatsApp number, and owner login, then:
```bash
mvn spring-boot:run
```
The API starts on `http://localhost:8080`, and an owner account is created automatically on first run from your configured credentials.

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173`.

## ⚙️ Environment Variables

Every value below can be set as an environment variable, falling back to `application.properties` defaults for local development:

| Variable | Purpose |
|---|---|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | MySQL connection |
| `PORT` | Server port (auto-assigned by most cloud hosts) |
| `JWT_SECRET` | Signing key for JWT tokens (32+ characters) |
| `WHATSAPP_NUMBER` | Number that receives order notifications |
| `OWNER_EMAIL`, `OWNER_PASSWORD`, `OWNER_NAME`, `OWNER_SHOP_NAME`, `OWNER_PHONE` | Initial owner account (created once, on first run) |

Frontend (`frontend/.env`):

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend base URL (defaults to `http://localhost:8080` if unset) |

## 📡 API Reference

<details>
<summary><strong>Public endpoints</strong> (click to expand)</summary>

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Owner login → JWT |
| GET | `/api/catalogue/agencies` | List active agencies |
| GET | `/api/catalogue/products` | List every active product across all agencies |
| GET | `/api/catalogue/agencies/{agencyId}/products` | Products within one agency |
| GET | `/api/catalogue/products/{productId}/variants` | Variants (sizes) for a product |
| GET | `/api/catalogue/search?q=` | Search products by name, across all agencies |
| POST | `/api/orders` | Place an order (shop name, phone, cart items) |

</details>

<details>
<summary><strong>Owner-only endpoints</strong> (JWT + ROLE_OWNER required)</summary>

| Method | Endpoint | Description |
|---|---|---|
| PUT | `/api/owner/account/password` | Change own password |
| POST / PUT / DELETE | `/api/owner/agencies[/{id}]` | Manage agencies |
| POST / PUT / DELETE | `/api/owner/products[/{id}]` | Manage products |
| POST / PUT / DELETE | `/api/owner/products/{productId}/variants`, `/api/owner/variants/{id}` | Manage variants |
| GET | `/api/owner/orders` | List all orders |
| PUT | `/api/owner/orders/{id}/status` | Update order status |

</details>

## 🗃️ Database Schema

| Entity | Notes |
|---|---|
| `User` | Owner account only — password BCrypt-hashed, never serialized in API responses |
| `Agency` | Distributor/brand (e.g. Dabur, Colgate) — soft-deletable via `active` flag |
| `Product` | Belongs to one Agency |
| `ProductVariant` | Size/unit/MRP options for a Product |
| `ShopOrder` | Captures `shopName` + `phone` directly (no customer account link) |
| `OrderItem` | Line items, snapshotting product name/size/unit at order time |

Order lifecycle: `NEW → ACCEPTED → COMPLETED` (or `REJECTED` at the `NEW` stage). Orders older than 10 days are purged automatically by a scheduled job.

## 📱 Mobile

- **PWA**: installable directly from any browser (Add to Home Screen) — works on Android and iOS
- **Native Android**: wrapped via [Capacitor](https://capacitorjs.com/); see `frontend/capacitor.config.json`. Requires pointing `VITE_API_URL` at a network-reachable backend before building (see in-code comments in `App.jsx`)

## ☁️ Deployment

This repo is pre-configured for a fully free-tier deployment path:

| Layer | Service | Config file |
|---|---|---|
| Frontend | [Netlify](https://netlify.com) | `netlify.toml` |
| Backend | [Render](https://render.com) (Docker) | `backend/shop-catalogue-backend/Dockerfile` |
| Database | [Aiven](https://aiven.io) (managed MySQL) | — |

CORS is pre-configured to accept any `*.netlify.app` origin automatically.

## 🗺️ Roadmap

- [ ] Reactivation flow for deactivated agencies/products/variants
- [ ] Customer-facing order status lookup (by phone number, no login)
- [ ] Image upload instead of external image URLs
- [ ] Automated backend tests (JUnit + MockMvc)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 👤 Author

**Sandeep Vankayala**
Full Stack Developer (Java · Spring Boot · React)

---

<div align="center">
Built as a real-world, end-to-end wholesale ordering system — from database design to a deployed, installable mobile-ready app.
</div>
