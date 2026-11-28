# 🛵 WheelsOnRent — Campus Two-Wheeler Rental Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Backend-Flask%20%7C%20Eventlet-lightgrey.svg)](https://flask.palletsprojects.com/)
[![React 18](https://img.shields.io/badge/Frontend-React%2018%20%7C%20Vite-61dafb.svg)](https://reactjs.org/)
[![PostgreSQL / MongoDB](https://img.shields.io/badge/Database-PostgreSQL%20%7C%20MongoDB-336791.svg)](database.md)
[![Redis](https://img.shields.io/badge/Cache-Redis%207-red.svg)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Deployment-Docker%20Compose-2496ed.svg)](https://www.docker.com/)

**WheelsOnRent** is an enterprise-grade scooter and bike rental web application tailored specifically for university campuses (**Bidholi and Kandoli campuses in Dehradun**). It replaces traditional, error-prone manual telephone bookings with a fully digital, secure, and real-time fleet management and reservation ecosystem.

---

## 📌 Table of Contents

- [Problem Statement & Solution](#-problem-statement--solution)
- [Key Features](#-key-features)
  - [Student / User Portal](#-student--user-portal)
  - [Vendor Panel](#-vendor-panel)
  - [Operations Team / Admin Panel](#-operations-team--admin-panel)
- [System Architecture & Tech Stack](#-system-architecture--tech-stack)
- [Security & Concurrency Engineering](#-security--concurrency-engineering)
- [Project Directory Structure](#-project-directory-structure)
- [Database Overview](#-database-overview)
- [API Reference](#-api-reference)
- [Environment Variables](#-environment-variables)
- [Installation & Local Setup](#-installation--local-setup)
- [Production Deployment (Docker Compose)](#-production-deployment-docker-compose)
- [Contributing & License](#-contributing--license)

---

## 📌 Problem Statement & Solution

### The Challenge
University students in Bidholi and Kandoli rely heavily on rented scooters and motorbikes for campus commute and traveling to Dehradun city. Historically, rentals operated through informal phone calls and paper notebooks, leading to:
- Frequent **double-bookings** and schedule clashes during peak weekend rush.
- Lack of verified **Driving License (DL)** records and signed liability agreements.
- Inability for vendors to track live inventory, availability, and return status.
- Zero price transparency and disputes over hourly versus daily rates.

### The WheelsOnRent Solution
A centralized digital booking platform that enforces:
- **Instant Vehicle Discovery**: Real-time filtering by campus location, dates, vehicle model, and rates.
- **Overlap Shield Concurrency Control**: Strict server-side collision checks preventing any duplicate vehicle reservations.
- **Paperless Onboarding**: Seamless Driving License (DL) upload with secure AWS S3 storage and digital No Objection Certificate (NOC) signing.
- **QR Code Pickup & Drop-Off**: Expiring cryptographically nonced QR codes scanned by vendors for instant check-in, ride initiation, and automated fare calculation.
- **Live Notifications**: Real-time WebSockets (Socket.IO + Redis message broker) alerting vendors and users on booking status transitions.

---

## ✨ Key Features

### 👨‍🎓 Student / User Portal
- **Campus-Centric Fleet Search**: Select campus pickup points (Bidholi or Kandoli) and filter available scooters and bikes.
- **Flexible Reservation Models**: Choose between hourly rentals for short campus runs or daily rentals for weekend travel.
- **Document Verification**: Upload Driving License (PNG, JPG, PDF up to 5MB) directly to AWS S3 with integrity and MIME validation.
- **Digital NOC Agreement**: Acceptance of terms and conditions recorded before booking confirmation.
- **Replay-Safe QR Ticket**: Dynamic base64 booking QR code with 5-minute expiry timestamp and cryptographic nonce, delivered in-app and via email.
- **Booking & Ride History**: Comprehensive dashboard showing upcoming, active, completed, and cancelled bookings with real-time status updates.
- **One-Click Cancellation**: Cancel upcoming reservations with automatic vehicle release back to the inventory pool.

### 🏢 Vendor Panel
- **Vehicle Garage Management**: Add, update, view, and retire vehicles with make, model, license plate, condition, fuel type, daily rate, and hourly rate.
- **Webcam QR Scanner**: Integrated HTML5 QR camera scanner to instantly verify incoming students at pickup time.
- **Ride State Machine Controls**:
  - `confirmed` $\rightarrow$ `active`: Starts the ride timer upon physical vehicle handover.
  - `active` $\rightarrow$ `completed`: Closes the ride upon vehicle return and automatically computes billable duration and final fare.
  - Reject / Cancel: Rejects invalid or expired reservations.
- **Rental Orders Management**: Paginated listing of all historical and active bookings with DL preview and customer contact details.
- **Live Booking Alerts**: WebSockets immediately notify vendors when a new booking is placed for their fleet.

### 🛠️ Operations Team / Admin Panel
- **Vendor Onboarding**: Register new rental vendors, assign them to campus locations, and generate secure credentials.
- **Vendor Governance**: Toggle vendor operational status (`is_active`), update contact information, or remove vendors.
- **Fleet Analytics**: Monitor total registered vendors, vehicle counts, and campus coverage.

---

## 🏗️ System Architecture & Tech Stack

```mermaid
flowchart TD
    subgraph Client ["Frontend (Vite + React 18)"]
        UI_User["User Portal (Student)"]
        UI_Vendor["Vendor Panel (Fleet & Scanner)"]
        UI_Team["Team Panel (Operations)"]
    end

    subgraph Gateway ["Reverse Proxy & Network"]
        Nginx["Nginx / ProxyFix"]
    end

    subgraph Backend ["Backend API (Flask + Eventlet)"]
        Auth["Auth & JWT Token Service"]
        Limiter["Flask-Limiter (Rate Limiting)"]
        Bookings["Booking & Overlap Engine"]
        QR_Svc["QR Generation & Verification"]
        Socket_Svc["Flask-SocketIO Engine"]
    end

    subgraph Infrastructure ["Data & Cloud Services"]
        Redis[("Redis 7 Cache & PubSub")]
        DB[("PostgreSQL / Database Engine")]
        S3[("AWS S3 Storage (Documents & DL)")]
        Resend["Resend API (Transactional Email)"]
    end

    UI_User & UI_Vendor & UI_Team -->|HTTPS / WSS| Nginx
    Nginx -->|Reverse Proxy| Backend
    Backend -->|Cache & Session Pub/Sub| Redis
    Backend -->|Relational Queries & ACID| DB
    Backend -->|Presigned URLs & Uploads| S3
    Backend -->|OTP & QR Confirmation| Resend
```

### Technology Matrix

| Layer | Technologies | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | React 18, Vite 7, React Router v6 | High-performance SPA with lazy-loaded route splitting |
| **State & Networking** | Axios, Native Fetch, HTML5-QRCode | API calls, 401 response interceptor, camera QR scanner |
| **Real-Time Client** | Socket.IO Client (v4.6.1) | Live bidirectional communication for bookings and rides |
| **Backend Server** | Python 3.10+, Flask 3.x, Werkzeug, Gunicorn, Eventlet | High-concurrency WSGI/ASGI application |
| **Authentication** | PyJWT (HS256) with Token Versioning, Bcrypt | Stateless authentication with server-side revocation |
| **Database** | PostgreSQL / Document DB | Structured persistence, ACID transactions, relational indexing |
| **Cache & Message Broker** | Redis 7 Alpine | Fast inventory caching and Socket.IO inter-process message bus |
| **Storage & Cloud** | AWS S3, Boto3, Botocore | Secure, tamper-proof Driving License document repository |
| **Email Communication** | Resend Python SDK | Reliable delivery of OTP verification and QR tickets |
| **Containerization** | Docker, Docker Compose (Multi-stage builds) | Predictable deployment with hard memory caps (768MB limit) |

---

## 🔒 Security & Concurrency Engineering

1. **Token Version Revocation**:
   Every user, vendor, and team record maintains a `token_version` counter. When a user logs out or changes credentials, the token version increments, immediately invalidating any active JWT across all devices.
2. **Account-Level Throttling & Lockout**:
   Protects against credential stuffing. Five consecutive invalid password attempts triggers an automatic 15-minute account lockout.
3. **Anti-Race Condition "Overlap Shield"**:
   Vehicle bookings execute a two-tier concurrency check. Before reservation, the system validates slot availability. Immediately after insertion, a secondary conflict check runs. If a parallel request slipped in, the collision is rolled back atomically.
4. **Replay-Proof QR Verification**:
   QR payloads contain booking UUIDs, vehicle identifiers, a cryptographic UUID nonce, and an explicit ISO 8601 UTC expiry timestamp (5-minute TTL). Scanners reject expired or replayed codes.
5. **Secure S3 Document Handling**:
   Uploaded licenses undergo magic byte image verification via PIL (`Image.verify()`) and strict MIME/extension whitelisting. Files are rendered via short-lived AWS S3 Presigned URLs (`ExpiresIn=3600`), preventing direct bucket exposure.
6. **Masked Security Audit Logging**:
   All sensitive actions (`SIGNUP_ATTEMPT`, `LOGIN_FAIL`, `ACCOUNT_LOCKED`, `RACE_CONDITION_DETECTED`, `QR_SCAN_SUCCESS`) are captured by a rotating file handler with phone numbers, emails, passwords, and IP addresses securely masked.

---

## 📂 Project Directory Structure

```text
wheelsonrent/
├── backend/
│   ├── app.py                 # Flask app entrypoint, routes & middleware
│   ├── config.py              # Environment configuration & validation
│   ├── database.py            # Database client initialization & indexes
│   ├── cache_service.py       # Redis caching utilities & pattern clearing
│   ├── socket_service.py      # Socket.IO event handlers & rooms
│   ├── storage.py             # AWS S3 file upload & presigned URL generator
│   ├── email_service.py       # Resend email templates (OTP, Ride Confirmation)
│   ├── dl_upload.py           # Driving License upload & verification handler
│   ├── dl_validator.py        # Document size & magic byte integrity checks
│   ├── register.py            # User registration & OTP verification
│   ├── login.py               # Multi-role authentication & password reset
│   ├── logout.py              # Session termination & cookie invalidation
│   ├── ride_history.py        # Booking creation, overlap check & cancellations
│   ├── vendor_panel.py        # Vendor vehicle inventory & order endpoints
│   ├── team_panel.py          # Team member administration & vendor onboarding
│   ├── qr.py                  # QR code generation, verification & ride lifecycle
│   ├── security_logger.py     # Rotating security audit logger with PII masking
│   ├── requirements.txt       # Backend Python dependencies
│   ├── Dockerfile             # Multi-stage production container build
│   └── .env.example           # Backend environment variable template
├── frontend/
│   ├── public/                # Static web assets
│   ├── src/
│   │   ├── assets/            # Brand logos and hero imagery
│   │   ├── components/        # Reusable UI widgets, Navbars, Status badges
│   │   ├── pages/
│   │   │   ├── Landing.jsx    # Hero page with campus selector & FAQs
│   │   │   ├── Login.jsx      # Multi-role login (Student / Vendor / Team)
│   │   │   ├── Registration.jsx # Registration form with email OTP verification
│   │   │   ├── PasswordReset.jsx # Password recovery workflow
│   │   │   ├── UserPortal.jsx # Student dashboard (Bookings, Vehicles, DL)
│   │   │   ├── VendorPanel.jsx # Fleet management, Bookings & QR Scanner
│   │   │   ├── MyTeamPanel.jsx # Admin dashboard for vendor management
│   │   │   └── AddVendor.jsx  # Vendor registration portal
│   │   ├── services/
│   │   │   └── api.js         # Axios HTTP service instance
│   │   ├── apiConfig.js       # Base API URL configuration
│   │   ├── socket.js          # Socket.IO connection manager
│   │   ├── App.jsx            # Route definitions & AuthContext provider
│   │   └── main.jsx           # React DOM root mounting
│   ├── package.json           # Node.js dependencies & scripts
│   ├── vite.config.js         # Vite configuration
│   └── Dockerfile             # Frontend production container configuration
├── database.md                # Comprehensive PostgreSQL schema specification
├── docker-compose.yml         # Local development orchestration
├── docker-compose.prod.yml    # Hardened EC2/Production Compose setup
└── README.md                  # Project documentation
```

---

## 🗄️ Database Overview

The WheelsOnRent data tier is designed around clean relational entities with referential integrity, detailed in [database.md](database.md):

- **`locations`**: Pickup points across campuses (`Bidholi`, `Kandoli`).
- **`users`**: Student accounts with phone/email verification and license status.
- **`teams`**: Internal operations and administrator credentials.
- **`vendors`**: Two-wheeler fleet owners assigned to campuses.
- **`vehicles`**: Scooters and motorbikes with rates, models, and availability flags.
- **`bookings`**: Central transaction entity managing time slots, fares, states, and QR payloads.
- **`dl_uploads`**: License documents backed by AWS S3.
- **`security_audit_logs`**: Forensic event trail.

For full PostgreSQL DDL schemas, ER diagrams, foreign key graphs, indexes, and sample queries, see [database.md](database.md).

---

## 🔌 API Reference

### Authentication & Profiles
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | Public (Rate-limited) | Register user and dispatch email OTP |
| `POST` | `/verify-otp` | Public (Rate-limited) | Validate OTP and activate user account |
| `POST` | `/login` | Public (Rate-limited) | Unified login for Users, Vendors, and Team |
| `POST` | `/vendor/login` | Public (Rate-limited) | Vendor credential login |
| `POST` | `/logout` | Authenticated | Revoke session and clear cookies |
| `GET` | `/profile` | Authenticated | Fetch current profile by token |
| `POST` | `/forgot-password` | Public (Rate-limited) | Send 6-digit password reset code |
| `POST` | `/reset-password` | Public (Rate-limited) | Set new password with reset code |

### Student / User Services
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/locations` | Public | List available pickup locations (Cached) |
| `GET` | `/vendors` | User | List active vendors (Cached) |
| `GET` | `/vehicles/available` | User | Filter available vehicles with date overlap checks |
| `GET` | `/vehicles/vendor/:id`| User | Get active vehicles for a specific vendor |
| `POST` | `/bookings` | User | Create a vehicle booking with atomic collision protection |
| `GET` | `/bookings` | User | Paginated ride and reservation history |
| `POST` | `/bookings/cancel` | User | Cancel an upcoming booking |
| `GET` | `/bookings/qr` | User | Retrieve or generate base64 QR pickup ticket |
| `POST` | `/dl/upload` | User | Upload Driving License file to S3 |
| `GET` | `/dl/status` | User | Check Driving License verification status |

### Vendor Management
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/vendor/profile` | Vendor | Get vendor details and location |
| `PUT` | `/vendor/profile` | Vendor | Update vendor profile information |
| `GET` | `/vendor/vehicles` | Vendor | Paginated list of vendor's vehicles |
| `POST` | `/vendor/vehicles` | Vendor | Add a new vehicle to vendor fleet |
| `PUT` | `/vendor/vehicle/:id` | Vendor | Update vehicle rates or details |
| `GET` | `/vendor/bookings` | Vendor | Paginated list of bookings for vendor vehicles |
| `POST` | `/vendor/qr/verify` | Vendor | Scan student QR code and validate booking |
| `POST` | `/vendor/ride/status` | Vendor | Transition ride (`active` $\rightarrow$ `completed` $\rightarrow$ `cancelled`) |

### Team / Operations
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/team/vendors` | Team | View all onboarded vendors |
| `POST` | `/team/add-vendor` | Team | Register a new vendor to the platform |
| `PUT` | `/team/vendor/:id` | Team | Update vendor metadata or active status |
| `DELETE`| `/team/vendor/:id` | Team | Remove vendor account |

---

## ⚙️ Environment Variables

Create a `.env` file in the `backend/` directory based on `backend/.env.example`:

```ini
# Flask Core
SECRET_KEY=your_super_secret_jwt_key_at_least_32_chars
FLASK_ENV=production
FRONTEND_URL=http://localhost:5173
PORT=5000

# Database
# If running PostgreSQL:
DATABASE_URL=postgresql://wheelsonrent_user:secure_password@localhost:5432/wheelsonrent_db
# Or MongoDB:
MONGO_URI=mongodb://localhost:27017/WheelsOnRent

# Redis Cache & Socket.IO Broker
REDIS_URL=redis://localhost:6379/0

# Transactional Email (Resend)
RESEND_APIKEY=re_your_api_key_here

# AWS S3 Storage (Documents & DL)
S3_BUCKET_NAME=wheelsonrent-documents
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=ap-south-1
```

For the frontend, configure `frontend/src/apiConfig.js` or `.env`:
```ini
VITE_API_URL=http://localhost:5000
```

---

## 🚀 Installation & Local Setup

### Prerequisites
- **Node.js** 18+ and **npm**
- **Python** 3.10+ and **pip**
- **Redis** running locally (`redis-server`)
- **PostgreSQL** or **MongoDB** running locally

### Step 1: Clone Repository
```bash
git clone https://github.com/your-username/wheelsonrent.git
cd wheelsonrent
```

### Step 2: Backend Setup
```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
# Edit .env with your credentials

python app.py
```
Backend will start on `http://localhost:5000`.

### Step 3: Frontend Setup
```bash
cd ../frontend
npm install
npm run dev
```
Frontend will start on `http://localhost:5173`.

---

## 🐳 Production Deployment (Docker Compose)

The repository provides a production-hardened `docker-compose.prod.yml` configured for lightweight host instances (e.g. AWS EC2 `t3.micro`):

- **Loopback binding (`127.0.0.1:5000`)** ensures the API is only exposed through a reverse proxy like Nginx with SSL termination.
- **Resource Limits**: Caps backend memory at `768M` and Redis at `128M` (with `allkeys-lru` eviction policy) to avoid Out-Of-Memory (OOM) crashes.
- **Automated Healthchecks**: Validates `/health` ping and Redis responsiveness.

```bash
# Build and launch production containers
docker compose -f docker-compose.prod.yml build --no-cache
docker compose -f docker-compose.prod.yml up -d

# Inspect live container logs
docker compose -f docker-compose.prod.yml logs -f backend

# Verify health status
docker compose -f docker-compose.prod.yml ps
```

---

## 📄 Contributing & License

Contributions, bug reports, and pull requests are welcome!

This project is licensed under the **MIT License**. Created for academic and operational fleet management.
