# 🗄️ WheelsOnRent — PostgreSQL Database Architecture & Schema Specification

This document provides a comprehensive specification of the **WheelsOnRent** database, modeled as an enterprise-grade **PostgreSQL** relational database. It documents all entities (collections/tables), structural schemas, column definitions, data types, constraints, foreign key relations, indexing strategies, concurrency control mechanisms, and data access queries.

---

## 📌 Table of Contents

- [1. Database Architecture Overview](#1-database-architecture-overview)
- [2. Entity-Relationship Diagram (ERD)](#2-entity-relationship-diagram-erd)
- [3. PostgreSQL Custom Enums & Types](#3-postgresql-custom-enums--types)
- [4. Data Dictionary & Table Specifications](#4-data-dictionary--table-specifications)
  - [4.1 `locations`](#41-locations)
  - [4.2 `users`](#42-users)
  - [4.3 `teams`](#43-teams)
  - [4.4 `vendors`](#44-vendors)
  - [4.5 `vehicles`](#45-vehicles)
  - [4.6 `bookings`](#46-bookings)
  - [4.7 `dl_uploads`](#47-dl_uploads)
  - [4.8 `security_audit_logs`](#48-security_audit_logs)
- [5. Complete PostgreSQL DDL Script](#5-complete-postgresql-ddl-script)
- [6. Indexing & Query Optimization Strategy](#6-indexing--query-optimization-strategy)
- [7. Concurrency Controls & Anti-Double-Booking Architecture](#7-concurrency-controls--anti-double-booking-architecture)
- [8. Triggers & Automated Functions](#8-triggers--automated-functions)
- [9. Production SQL Queries & Access Patterns](#9-production-sql-queries--access-patterns)
- [10. MongoDB Collection to PostgreSQL Table Mapping](#10-mongodb-collection-to-postgresql-table-mapping)

---

## 1. Database Architecture Overview

The database is structured to support high read traffic (vehicle searches by university students), high-frequency write operations during peak booking hours, secure audit trails, and strict transaction isolation to eliminate double-bookings.

### Key Design Tenets
- **Primary Keys**: Universally Unique Identifiers (`UUIDv4`) generated via `uuid_generate_v4()` for distributed safety, obscuring business volume, and seamless multi-region sharding.
- **Timestamps**: All timestamps use `TIMESTAMP WITH TIME ZONE` (`TIMESTAMPTZ`) stored strictly in UTC.
- **Token Versioning & Security**: Accounts contain a `token_version` integer that increments upon password resets or session terminations, instantly invalidating active JWTs.
- **Audit Logging**: A dedicated `security_audit_logs` table records forensic context (masked IPs, endpoints, event types, payloads).
- **Concurrency Isolation**: Vehicle reservations utilize range types (`tsrange`) and PostgreSQL GiST exclusion constraints or atomic `SELECT ... FOR UPDATE` row-level locks to mathematically prevent overlapping booking intervals.

---

## 2. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    LOCATIONS ||--o{ VENDORS : "hosts"
    LOCATIONS ||--o{ VEHICLES : "located_at"
    VENDORS ||--o{ VEHICLES : "owns"
    USERS ||--o{ BOOKINGS : "places"
    VEHICLES ||--o{ BOOKINGS : "reserved_for"
    VENDORS ||--o{ BOOKINGS : "fulfills"
    USERS ||--o| DL_UPLOADS : "submits"
    USERS ||--o{ SECURITY_AUDIT_LOGS : "triggers"

    LOCATIONS {
        VARCHAR id PK
        VARCHAR name
        VARCHAR campus_name
        VARCHAR city
        VARCHAR state
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    USERS {
        UUID id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR phone UK
        VARCHAR password_hash
        user_role_enum role
        BOOLEAN is_verified
        VARCHAR otp
        TIMESTAMPTZ otp_expiry
        INTEGER token_version
        INTEGER login_attempts
        TIMESTAMPTZ last_attempt_time
        TIMESTAMPTZ last_login
        VARCHAR reset_code
        TIMESTAMPTZ reset_code_expiry
        BOOLEAN dl_uploaded
        BOOLEAN dl_verified
        VARCHAR dl_number
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    TEAMS {
        UUID id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR phone UK
        VARCHAR password_hash
        user_role_enum role
        BOOLEAN is_active
        INTEGER token_version
        INTEGER login_attempts
        TIMESTAMPTZ last_attempt_time
        TIMESTAMPTZ last_login
        VARCHAR reset_code
        TIMESTAMPTZ reset_code_expiry
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    VENDORS {
        UUID id PK
        VARCHAR name
        VARCHAR username UK
        VARCHAR email UK
        VARCHAR phone UK
        VARCHAR password_hash
        VARCHAR location_id FK
        user_role_enum role
        BOOLEAN is_active
        INTEGER token_version
        INTEGER login_attempts
        TIMESTAMPTZ last_attempt_time
        TIMESTAMPTZ last_login
        VARCHAR reset_code
        TIMESTAMPTZ reset_code_expiry
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    VEHICLES {
        UUID id PK
        UUID vendor_id FK
        VARCHAR location_id FK
        vehicle_type_enum vehicle_type
        VARCHAR model
        VARCHAR make
        INTEGER year
        VARCHAR license_plate UK
        NUMERIC daily_rate
        NUMERIC hourly_rate
        VARCHAR condition
        fuel_type_enum fuel_type
        TEXT description
        JSONB features
        JSONB images
        BOOLEAN is_available
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    BOOKINGS {
        UUID id PK
        UUID user_id FK
        UUID vehicle_id FK
        UUID vendor_id FK
        TIMESTAMPTZ start_date
        TIMESTAMPTZ end_date
        booking_type_enum booking_type
        NUMERIC rate
        NUMERIC final_amount
        VARCHAR total_duration
        booking_status_enum status
        TEXT dl_image
        dl_status_enum dl_verification_status
        BOOLEAN noc_agreed
        TEXT qr_code
        TIMESTAMPTZ ride_started_at
        TIMESTAMPTZ ride_completed_at
        TIMESTAMPTZ cancelled_at
        VARCHAR cancelled_by
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    DL_UPLOADS {
        UUID id PK
        UUID user_id FK
        VARCHAR dl_number
        TEXT image_url
        VARCHAR s3_key
        dl_status_enum status
        TEXT validation_message
        TIMESTAMPTZ uploaded_at
        TIMESTAMPTZ verified_at
    }

    SECURITY_AUDIT_LOGS {
        BIGSERIAL id PK
        VARCHAR event_type
        VARCHAR user_identifier
        VARCHAR ip_address
        VARCHAR endpoint
        VARCHAR http_method
        log_severity_enum severity
        JSONB details
        TIMESTAMPTZ created_at
    }
```

---

## 3. PostgreSQL Custom Enums & Types

```sql
-- Role types across the platform
CREATE TYPE user_role_enum AS ENUM ('user', 'vendor', 'team', 'admin');

-- Vehicle classification
CREATE TYPE vehicle_type_enum AS ENUM ('Scooter', 'Bike', 'Electric Scooter', 'Cruiser');

-- Propulsion types
CREATE TYPE fuel_type_enum AS ENUM ('Petrol', 'Electric', 'Hybrid');

-- Rental duration categories
CREATE TYPE booking_type_enum AS ENUM ('daily', 'hourly');

-- Ride & booking lifecycle state machine
CREATE TYPE booking_status_enum AS ENUM (
    'confirmed',
    'Upcoming',
    'pending_manual_verification',
    'active',
    'completed',
    'cancelled'
);

-- Driving license validation status
CREATE TYPE dl_status_enum AS ENUM ('verified', 'pending', 'rejected', 'not_provided');

-- Security log severity levels
CREATE TYPE log_severity_enum AS ENUM ('INFO', 'WARNING', 'CRITICAL');
```

---

## 4. Data Dictionary & Table Specifications

### 4.1 `locations`
Stores physical campus hubs and vehicle collection centers (e.g. Bidholi, Kandoli).

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `VARCHAR(50)` | No | None | `PRIMARY KEY` | Unique location slug (e.g. `'Bidholi'`, `'Kandoli'`) |
| `name` | `VARCHAR(100)` | No | None | None | Display name of the pickup point |
| `campus_name` | `VARCHAR(150)` | No | None | None | University campus name |
| `city` | `VARCHAR(100)` | No | `'Dehradun'` | None | City name |
| `state` | `VARCHAR(100)` | No | `'Uttarakhand'` | None | State name |
| `is_active` | `BOOLEAN` | No | `TRUE` | None | Operational availability status |
| `created_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Record creation timestamp |

---

### 4.2 `users`
Stores student / client credentials, OTP verification flags, session token versions, and DL status.

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | No | `uuid_generate_v4()`| `PRIMARY KEY` | Unique student UUID |
| `name` | `VARCHAR(100)` | No | None | None | Full legal name |
| `email` | `VARCHAR(255)` | No | None | `UNIQUE` | University / personal email |
| `phone` | `VARCHAR(20)` | No | None | `UNIQUE` | Mobile phone number |
| `password_hash` | `VARCHAR(255)` | No | None | None | Bcrypt hashed password (cost factor 12) |
| `role` | `user_role_enum` | No | `'user'` | None | Access role |
| `is_verified` | `BOOLEAN` | No | `FALSE` | None | Whether phone/email OTP is confirmed |
| `otp` | `VARCHAR(10)` | Yes | `NULL` | None | Transient 6-digit verification code |
| `otp_expiry` | `TIMESTAMPTZ` | Yes | `NULL` | None | OTP valid time window (5-minute TTL) |
| `token_version` | `INTEGER` | No | `0` | None | Incremented on logout for instant JWT revocation |
| `login_attempts` | `INTEGER` | No | `0` | None | Consecutive failed login counter |
| `last_attempt_time` | `TIMESTAMPTZ` | Yes | `NULL` | None | Timestamp of last failed attempt (15m lockout) |
| `last_login` | `TIMESTAMPTZ` | Yes | `NULL` | None | Last successful authentication timestamp |
| `reset_code` | `VARCHAR(10)` | Yes | `NULL` | None | 6-digit password recovery code |
| `reset_code_expiry` | `TIMESTAMPTZ` | Yes | `NULL` | None | Reset code expiry timestamp (15m TTL) |
| `dl_uploaded` | `BOOLEAN` | No | `FALSE` | None | Whether Driving License has been uploaded |
| `dl_verified` | `BOOLEAN` | No | `FALSE` | None | License approval status |
| `dl_number` | `VARCHAR(50)` | Yes | `NULL` | None | Validated Driving License alphanumeric number |
| `created_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Account creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Automatic update timestamp |

---

### 4.3 `teams`
Stores internal operations staff and superadmin accounts.

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | No | `uuid_generate_v4()`| `PRIMARY KEY` | Unique team member UUID |
| `name` | `VARCHAR(100)` | No | None | None | Staff member name |
| `email` | `VARCHAR(255)` | No | None | `UNIQUE` | Official operations email address |
| `phone` | `VARCHAR(20)` | No | None | `UNIQUE` | Contact mobile number |
| `password_hash` | `VARCHAR(255)` | No | None | None | Bcrypt password hash |
| `role` | `user_role_enum` | No | `'team'` | None | Staff role |
| `is_active` | `BOOLEAN` | No | `TRUE` | None | Active staff privilege switch |
| `token_version` | `INTEGER` | No | `0` | None | JWT revocation counter |
| `login_attempts` | `INTEGER` | No | `0` | None | Failed login attempt counter |
| `last_attempt_time` | `TIMESTAMPTZ` | Yes | `NULL` | None | Lockout timestamp |
| `last_login` | `TIMESTAMPTZ` | Yes | `NULL` | None | Timestamp of last login |
| `reset_code` | `VARCHAR(10)` | Yes | `NULL` | None | Password reset code |
| `reset_code_expiry` | `TIMESTAMPTZ` | Yes | `NULL` | None | Reset code expiry |
| `created_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Record creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Last update timestamp |

---

### 4.4 `vendors`
Stores two-wheeler fleet owners, their credentials, and campus hub assignments.

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | No | `uuid_generate_v4()`| `PRIMARY KEY` | Unique vendor UUID |
| `name` | `VARCHAR(150)` | No | None | None | Vendor / Agency business name |
| `username` | `VARCHAR(100)` | No | None | `UNIQUE` | Unique portal login username |
| `email` | `VARCHAR(255)` | No | None | `UNIQUE` | Vendor contact email |
| `phone` | `VARCHAR(20)` | No | None | `UNIQUE` | Vendor contact phone |
| `password_hash` | `VARCHAR(255)` | No | None | None | Bcrypt password hash |
| `location_id` | `VARCHAR(50)` | Yes | `NULL` | `REFERENCES locations(id)` | Campus location where vendor operates |
| `role` | `user_role_enum` | No | `'vendor'` | None | Access role |
| `is_active` | `BOOLEAN` | No | `TRUE` | None | Whether vendor is authorized to operate |
| `token_version` | `INTEGER` | No | `0` | None | JWT invalidation version |
| `login_attempts` | `INTEGER` | No | `0` | None | Failed login attempts |
| `last_attempt_time` | `TIMESTAMPTZ` | Yes | `NULL` | None | Throttling lockout timestamp |
| `last_login` | `TIMESTAMPTZ` | Yes | `NULL` | None | Last login timestamp |
| `reset_code` | `VARCHAR(10)` | Yes | `NULL` | None | Password reset code |
| `reset_code_expiry` | `TIMESTAMPTZ` | Yes | `NULL` | None | Password reset code expiry |
| `created_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Registration timestamp |
| `updated_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Last update timestamp |

---

### 4.5 `vehicles`
Stores individual bikes and scooters available in the fleet with rates and specifications.

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | No | `uuid_generate_v4()`| `PRIMARY KEY` | Unique vehicle UUID |
| `vendor_id` | `UUID` | No | None | `REFERENCES vendors(id) ON DELETE CASCADE` | Owning vendor reference |
| `location_id` | `VARCHAR(50)` | No | None | `REFERENCES locations(id)` | Current pickup hub |
| `vehicle_type` | `vehicle_type_enum`| No | None | None | Category (`Scooter`, `Bike`, etc.) |
| `model` | `VARCHAR(100)` | No | None | None | Commercial model (e.g. `'Activa 6G'`, `'Pulsar 150'`) |
| `make` | `VARCHAR(100)` | No | None | None | Manufacturer (e.g. `'Honda'`, `'Bajaj'`) |
| `year` | `INTEGER` | Yes | `NULL` | `CHECK (year >= 2010)` | Manufacturing year |
| `license_plate`| `VARCHAR(50)` | No | None | `UNIQUE` | State registration number (e.g. `'UK07AB1234'`) |
| `daily_rate` | `NUMERIC(10, 2)`| No | None | `CHECK (daily_rate >= 0)` | Price for 24-hour rental (INR) |
| `hourly_rate` | `NUMERIC(10, 2)`| Yes | `NULL` | `CHECK (hourly_rate >= 0)`| Price per hour rental (INR) |
| `condition` | `VARCHAR(100)` | Yes | `'Excellent'`| None | Physical / mechanical condition notes |
| `fuel_type` | `fuel_type_enum`| No | `'Petrol'` | None | Propulsion fuel type |
| `description` | `TEXT` | Yes | `NULL` | None | Detailed specifications & notes |
| `features` | `JSONB` | No | `'[]'::jsonb` | None | JSON array of features (e.g. `["Helmet Included", "USB Charger"]`) |
| `images` | `JSONB` | No | `'[]'::jsonb` | None | JSON array of vehicle S3 photo URLs |
| `is_available` | `BOOLEAN` | No | `TRUE` | None | General operational availability flag |
| `created_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Date added to inventory |
| `updated_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Last status/inventory update |

---

### 4.6 `bookings`
Core transaction table tracking vehicle reservations, time periods, QR codes, and ride execution.

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | No | `uuid_generate_v4()`| `PRIMARY KEY` | Unique reservation UUID |
| `user_id` | `UUID` | No | None | `REFERENCES users(id)` | Renter student reference |
| `vehicle_id` | `UUID` | No | None | `REFERENCES vehicles(id)` | Reserved two-wheeler |
| `vendor_id` | `UUID` | No | None | `REFERENCES vendors(id)` | Vehicle owner reference |
| `start_date` | `TIMESTAMPTZ` | No | None | None | Reservation pickup time |
| `end_date` | `TIMESTAMPTZ` | Yes | `NULL` | `CHECK (end_date IS NULL OR end_date > start_date)` | Scheduled return time |
| `booking_type` | `booking_type_enum`| No | `'daily'` | None | Tariff structure (`daily` or `hourly`) |
| `rate` | `NUMERIC(10, 2)`| No | None | `CHECK (rate >= 0)` | Contracted unit price (hourly or daily) |
| `final_amount` | `NUMERIC(10, 2)`| Yes | `NULL` | None | Final charged bill upon return |
| `total_duration`| `VARCHAR(50)` | Yes | `NULL` | None | Computed duration string (e.g. `'2 day(s)'`, `'3 hour(s)'`) |
| `status` | `booking_status_enum`| No | `'confirmed'` | None | Current ride state |
| `dl_image` | `TEXT` | Yes | `NULL` | None | S3 URI of the verified DL at booking time |
| `dl_verification_status`| `dl_status_enum`| No | `'verified'` | None | Status of DL attached to this trip |
| `noc_agreed` | `BOOLEAN` | No | `TRUE` | None | Signed digital indemnity agreement |
| `qr_code` | `TEXT` | Yes | `NULL` | None | Base64 encoded verification QR code |
| `ride_started_at`| `TIMESTAMPTZ` | Yes | `NULL` | None | Vendor QR check-in timestamp (handover) |
| `ride_completed_at`| `TIMESTAMPTZ`| Yes | `NULL` | None | Vendor return check-in timestamp (handback) |
| `cancelled_at` | `TIMESTAMPTZ` | Yes | `NULL` | None | Cancellation timestamp |
| `cancelled_by` | `VARCHAR(50)` | Yes | `NULL` | None | Actor initiating cancel (`'user'`, `'vendor'`, `'system'`) |
| `created_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Booking creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Last state transition timestamp |

---

### 4.7 `dl_uploads`
Stores uploaded Driving License documents, S3 storage keys, and manual review notes.

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `UUID` | No | `uuid_generate_v4()`| `PRIMARY KEY` | Unique document UUID |
| `user_id` | `UUID` | No | None | `REFERENCES users(id) ON DELETE CASCADE` | Student account reference |
| `dl_number` | `VARCHAR(50)` | No | `'UPLOADED'` | None | Extracted or submitted DL number |
| `image_url` | `TEXT` | No | None | None | Full AWS S3 file URL |
| `s3_key` | `VARCHAR(255)` | No | None | None | S3 storage object key for presigned URL generation |
| `status` | `dl_status_enum`| No | `'verified'` | None | Document status |
| `validation_message`| `TEXT` | Yes | `NULL` | None | System or manual audit remarks |
| `uploaded_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Document upload timestamp |
| `verified_at` | `TIMESTAMPTZ` | Yes | `CURRENT_TIMESTAMP`| None | Approval timestamp |

---

### 4.8 `security_audit_logs`
High-durability forensic logging table recording security events, throttling hits, and race detection.

| Column Name | Data Type | Nullable | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | No | Auto | `PRIMARY KEY` | Monotonically increasing log ID |
| `event_type` | `VARCHAR(100)` | No | None | None | Event name (`SIGNUP_ATTEMPT`, `LOGIN_FAIL`, etc.) |
| `user_identifier`| `VARCHAR(150)` | Yes | `NULL` | None | Masked phone, email, or user UUID |
| `ip_address` | `VARCHAR(50)` | Yes | `NULL` | None | Masked client IP address (`192.168.*.*`) |
| `endpoint` | `VARCHAR(255)` | Yes | `NULL` | None | API route invoked (e.g. `/bookings`) |
| `http_method` | `VARCHAR(10)` | Yes | `NULL` | None | HTTP verb (`POST`, `GET`, etc.) |
| `severity` | `log_severity_enum`| No | `'INFO'` | None | Alert priority |
| `details` | `JSONB` | No | `'{}'::jsonb` | None | Structured masked context payload |
| `created_at` | `TIMESTAMPTZ` | No | `CURRENT_TIMESTAMP`| None | Event recording timestamp |

---

## 5. Complete PostgreSQL DDL Script

Save the following DDL as `schema.sql` to instantiate the complete database:

```sql
-- ============================================================
-- WheelsOnRent — Complete PostgreSQL Schema DDL
-- Compatible with PostgreSQL 13+
-- ============================================================

-- 1. Enable UUID Extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "btree_gist";

-- 2. Define Custom Enums
CREATE TYPE user_role_enum AS ENUM ('user', 'vendor', 'team', 'admin');
CREATE TYPE vehicle_type_enum AS ENUM ('Scooter', 'Bike', 'Electric Scooter', 'Cruiser');
CREATE TYPE fuel_type_enum AS ENUM ('Petrol', 'Electric', 'Hybrid');
CREATE TYPE booking_type_enum AS ENUM ('daily', 'hourly');
CREATE TYPE booking_status_enum AS ENUM (
    'confirmed',
    'Upcoming',
    'pending_manual_verification',
    'active',
    'completed',
    'cancelled'
);
CREATE TYPE dl_status_enum AS ENUM ('verified', 'pending', 'rejected', 'not_provided');
CREATE TYPE log_severity_enum AS ENUM ('INFO', 'WARNING', 'CRITICAL');

-- 3. Table: locations
CREATE TABLE locations (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    campus_name VARCHAR(150) NOT NULL,
    city VARCHAR(100) NOT NULL DEFAULT 'Dehradun',
    state VARCHAR(100) NOT NULL DEFAULT 'Uttarakhand',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Seed Initial Campus Locations
INSERT INTO locations (id, name, campus_name, city, state) VALUES
('Bidholi', 'Bidholi Campus Hub', 'UPES Bidholi Campus', 'Dehradun', 'Uttarakhand'),
('Kandoli', 'Kandoli Campus Hub', 'UPES Kandoli Campus', 'Dehradun', 'Uttarakhand')
ON CONFLICT (id) DO NOTHING;

-- 4. Table: users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role user_role_enum NOT NULL DEFAULT 'user',
    is_verified BOOLEAN NOT NULL DEFAULT FALSE,
    otp VARCHAR(10),
    otp_expiry TIMESTAMPTZ,
    token_version INTEGER NOT NULL DEFAULT 0,
    login_attempts INTEGER NOT NULL DEFAULT 0,
    last_attempt_time TIMESTAMPTZ,
    last_login TIMESTAMPTZ,
    reset_code VARCHAR(10),
    reset_code_expiry TIMESTAMPTZ,
    dl_uploaded BOOLEAN NOT NULL DEFAULT FALSE,
    dl_verified BOOLEAN NOT NULL DEFAULT FALSE,
    dl_number VARCHAR(50),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 5. Table: teams
CREATE TABLE teams (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role user_role_enum NOT NULL DEFAULT 'team',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    token_version INTEGER NOT NULL DEFAULT 0,
    login_attempts INTEGER NOT NULL DEFAULT 0,
    last_attempt_time TIMESTAMPTZ,
    last_login TIMESTAMPTZ,
    reset_code VARCHAR(10),
    reset_code_expiry TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 6. Table: vendors
CREATE TABLE vendors (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(150) NOT NULL,
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    location_id VARCHAR(50) REFERENCES locations(id) ON UPDATE CASCADE ON DELETE SET NULL,
    role user_role_enum NOT NULL DEFAULT 'vendor',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    token_version INTEGER NOT NULL DEFAULT 0,
    login_attempts INTEGER NOT NULL DEFAULT 0,
    last_attempt_time TIMESTAMPTZ,
    last_login TIMESTAMPTZ,
    reset_code VARCHAR(10),
    reset_code_expiry TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 7. Table: vehicles
CREATE TABLE vehicles (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE CASCADE,
    location_id VARCHAR(50) NOT NULL REFERENCES locations(id) ON UPDATE CASCADE,
    vehicle_type vehicle_type_enum NOT NULL,
    model VARCHAR(100) NOT NULL,
    make VARCHAR(100) NOT NULL,
    year INTEGER CHECK (year IS NULL OR year >= 2010),
    license_plate VARCHAR(50) NOT NULL UNIQUE,
    daily_rate NUMERIC(10, 2) NOT NULL CHECK (daily_rate >= 0),
    hourly_rate NUMERIC(10, 2) CHECK (hourly_rate IS NULL OR hourly_rate >= 0),
    condition VARCHAR(100) DEFAULT 'Good',
    fuel_type fuel_type_enum NOT NULL DEFAULT 'Petrol',
    description TEXT,
    features JSONB NOT NULL DEFAULT '[]'::jsonb,
    images JSONB NOT NULL DEFAULT '[]'::jsonb,
    is_available BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 8. Table: bookings
CREATE TABLE bookings (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    vehicle_id UUID NOT NULL REFERENCES vehicles(id) ON DELETE RESTRICT,
    vendor_id UUID NOT NULL REFERENCES vendors(id) ON DELETE RESTRICT,
    start_date TIMESTAMPTZ NOT NULL,
    end_date TIMESTAMPTZ CHECK (end_date IS NULL OR end_date > start_date),
    booking_type booking_type_enum NOT NULL DEFAULT 'daily',
    rate NUMERIC(10, 2) NOT NULL CHECK (rate >= 0),
    final_amount NUMERIC(10, 2) CHECK (final_amount IS NULL OR final_amount >= 0),
    total_duration VARCHAR(50),
    status booking_status_enum NOT NULL DEFAULT 'confirmed',
    dl_image TEXT,
    dl_verification_status dl_status_enum NOT NULL DEFAULT 'verified',
    noc_agreed BOOLEAN NOT NULL DEFAULT TRUE,
    qr_code TEXT,
    ride_started_at TIMESTAMPTZ,
    ride_completed_at TIMESTAMPTZ,
    cancelled_at TIMESTAMPTZ,
    cancelled_by VARCHAR(50),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 9. Table: dl_uploads
CREATE TABLE dl_uploads (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    dl_number VARCHAR(50) NOT NULL DEFAULT 'UPLOADED',
    image_url TEXT NOT NULL,
    s3_key VARCHAR(255) NOT NULL,
    status dl_status_enum NOT NULL DEFAULT 'verified',
    validation_message TEXT,
    uploaded_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    verified_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- 10. Table: security_audit_logs
CREATE TABLE security_audit_logs (
    id BIGSERIAL PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    user_identifier VARCHAR(150),
    ip_address VARCHAR(50),
    endpoint VARCHAR(255),
    http_method VARCHAR(10),
    severity log_severity_enum NOT NULL DEFAULT 'INFO',
    details JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

---

## 6. Indexing & Query Optimization Strategy

The indexing topology balances rapid student search lookups with efficient booking conflict scans:

```sql
-- ============================================================
-- PERFORMANCE & INTEGRITY INDEXES
-- ============================================================

-- 1. Users Lookup Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_active_lookup ON users(phone) WHERE is_verified = TRUE;

-- 2. Vendors Indexes
CREATE INDEX idx_vendors_email ON vendors(email);
CREATE INDEX idx_vendors_username ON vendors(username);
CREATE INDEX idx_vendors_location ON vendors(location_id) WHERE is_active = TRUE;

-- 3. Vehicles Inventory Indexes
CREATE INDEX idx_vehicles_vendor ON vehicles(vendor_id);
CREATE INDEX idx_vehicles_location ON vehicles(location_id);
CREATE INDEX idx_vehicles_availability ON vehicles(is_available);
-- Composite filter index for catalog browsing:
CREATE INDEX idx_vehicles_search 
    ON vehicles(location_id, is_available, vehicle_type);

-- 4. Bookings Concurrency & History Indexes
CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);
CREATE INDEX idx_bookings_vendor ON bookings(vendor_id, created_at DESC);
CREATE INDEX idx_bookings_vehicle ON bookings(vehicle_id);
CREATE INDEX idx_bookings_status ON bookings(status);
-- Fast active/upcoming user reservation check:
CREATE INDEX idx_bookings_user_active 
    ON bookings(user_id, status) 
    WHERE status IN ('confirmed', 'active', 'Upcoming', 'pending_manual_verification');

-- 5. Time Slot Overlap Scan Index
-- Enables index-assisted collision detection:
CREATE INDEX idx_bookings_overlap_scan 
    ON bookings(vehicle_id, start_date, end_date) 
    WHERE status IN ('confirmed', 'active', 'Upcoming', 'pending_manual_verification');

-- 6. DL Uploads User Index
CREATE INDEX idx_dl_uploads_user ON dl_uploads(user_id);

-- 7. Audit Log Timestamp Index
CREATE INDEX idx_audit_created_at ON security_audit_logs(created_at DESC);
CREATE INDEX idx_audit_event_severity ON security_audit_logs(event_type, severity);
```

---

## 7. Concurrency Controls & Anti-Double-Booking Architecture

### A. The Conflict Overlap Problem
When two students request the same vehicle concurrently for overlapping time slots, a standard check-then-insert pattern suffers from Time-of-Check to Time-of-Use (TOCTOU) race conditions.

### B. PostgreSQL Exclusion Constraint (Zero-Collision Guarantee)
Using PostgreSQL's native `tsrange` and `btree_gist`, the database engine enforces collision-free booking windows at the hardware storage layer:

```sql
-- Optional Strict Engine-Level Anti-Overlap Constraint:
ALTER TABLE bookings 
ADD CONSTRAINT no_overlapping_vehicle_bookings 
EXCLUDE USING gist (
    vehicle_id WITH =,
    tsrange(start_date, COALESCE(end_date, 'infinity'::timestamptz), '[)') WITH &&
)
WHERE (status IN ('confirmed', 'active', 'Upcoming', 'pending_manual_verification'));
```

### C. Application-Level Atomic Transaction (PostgreSQL Implementation)
When using explicit row-level locking during the reservation transaction:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 1. Ensure user has no existing active reservations
SELECT id FROM bookings 
WHERE user_id = :user_id 
  AND status IN ('confirmed', 'active', 'Upcoming', 'pending_manual_verification')
FOR UPDATE;

-- 2. Lock the target vehicle row to prevent concurrent booking race
SELECT id, is_available, daily_rate, hourly_rate, vendor_id 
FROM vehicles 
WHERE id = :vehicle_id AND is_available = TRUE 
FOR UPDATE;

-- 3. Check for any overlapping bookings for this vehicle
SELECT id FROM bookings 
WHERE vehicle_id = :vehicle_id 
  AND status IN ('confirmed', 'active', 'Upcoming', 'pending_manual_verification')
  AND (start_date <= :requested_end_date AND COALESCE(end_date, 'infinity') >= :requested_start_date)
LIMIT 1;

-- If query returns 0 rows:
INSERT INTO bookings (
    user_id, vehicle_id, vendor_id, start_date, end_date, 
    booking_type, rate, status, dl_image, noc_agreed
) VALUES (
    :user_id, :vehicle_id, :vendor_id, :requested_start_date, :requested_end_date,
    :booking_type, :rate, 'confirmed', :dl_image_url, TRUE
) RETURNING id;

COMMIT;
```

---

## 8. Triggers & Automated Functions

### A. Auto-Update Timestamp Trigger
Maintains `updated_at` accuracy on records whenever modifications occur:

```sql
CREATE OR REPLACE FUNCTION trigger_set_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = CURRENT_TIMESTAMP;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_timestamp_users
BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION trigger_set_timestamp();

CREATE TRIGGER set_timestamp_vendors
BEFORE UPDATE ON vendors
FOR EACH ROW EXECUTE FUNCTION trigger_set_timestamp();

CREATE TRIGGER set_timestamp_vehicles
BEFORE UPDATE ON vehicles
FOR EACH ROW EXECUTE FUNCTION trigger_set_timestamp();

CREATE TRIGGER set_timestamp_bookings
BEFORE UPDATE ON bookings
FOR EACH ROW EXECUTE FUNCTION trigger_set_timestamp();
```

### B. Automated Ride Fare Calculation
Computes billable units and amounts when a vendor marks a ride as `'completed'`:

```sql
CREATE OR REPLACE FUNCTION calculate_ride_final_fare(
    p_booking_id UUID,
    p_completed_at TIMESTAMPTZ
)
RETURNS TABLE (
    final_amount NUMERIC(10, 2),
    total_duration VARCHAR(50)
) AS $$
DECLARE
    v_started_at TIMESTAMPTZ;
    v_rate NUMERIC(10, 2);
    v_type booking_type_enum;
    v_total_seconds NUMERIC;
    v_total_hours NUMERIC;
    v_billable_hours INTEGER;
    v_billable_days INTEGER;
    v_computed_amount NUMERIC(10, 2);
    v_duration_str VARCHAR(50);
BEGIN
    SELECT ride_started_at, rate, booking_type 
    INTO v_started_at, v_rate, v_type
    FROM bookings 
    WHERE id = p_booking_id;

    IF v_started_at IS NULL THEN
        -- Fallback if start time wasn't logged
        RETURN QUERY SELECT v_rate, '1 unit (fallback)'::VARCHAR(50);
        RETURN;
    END IF;

    v_total_seconds := EXTRACT(EPOCH FROM (p_completed_at - v_started_at));
    v_total_hours   := v_total_seconds / 3600.0;

    IF v_type = 'hourly' THEN
        -- Minimum 1 billable hour; ceiling fractional hours
        v_billable_hours := GREATEST(1, CEIL(v_total_hours));
        v_computed_amount := v_billable_hours * v_rate;
        v_duration_str := v_billable_hours || ' hour(s)';
    ELSE
        -- Daily rate: minimum 1 day; ceiling fractional days
        v_billable_days := GREATEST(1, CEIL(v_total_hours / 24.0));
        v_computed_amount := v_billable_days * v_rate;
        v_duration_str := v_billable_days || ' day(s)';
    END IF;

    RETURN QUERY SELECT v_computed_amount, v_duration_str;
END;
$$ LANGUAGE plpgsql;
```

---

## 9. Production SQL Queries & Access Patterns

### 1. Catalog Search: Available Vehicles at Campus with Date Collision Check
```sql
SELECT 
    v.id,
    v.model,
    v.make,
    v.vehicle_type,
    v.license_plate,
    v.daily_rate,
    v.hourly_rate,
    v.fuel_type,
    v.condition,
    ven.name AS vendor_name,
    v.location_id
FROM vehicles v
JOIN vendors ven ON v.vendor_id = ven.id
WHERE v.location_id = 'Bidholi'
  AND v.is_available = TRUE
  AND ven.is_active = TRUE
  AND NOT EXISTS (
      SELECT 1 FROM bookings b
      WHERE b.vehicle_id = v.id
        AND b.status IN ('confirmed', 'active', 'Upcoming', 'pending_manual_verification')
        AND b.start_date <= '2026-12-01T18:00:00Z'::timestamptz
        AND b.end_date   >= '2026-12-01T09:00:00Z'::timestamptz
  )
ORDER BY v.daily_rate ASC
LIMIT 20 OFFSET 0;
```

### 2. Vendor QR Verification Lookup
```sql
SELECT 
    b.id AS booking_id,
    b.status,
    b.start_date,
    b.end_date,
    b.booking_type,
    b.rate,
    b.dl_image,
    b.noc_agreed,
    u.name AS user_name,
    u.phone AS user_phone,
    v.model AS vehicle_model,
    v.license_plate,
    v.vehicle_type
FROM bookings b
JOIN users u ON b.user_id = u.id
JOIN vehicles v ON b.vehicle_id = v.id
WHERE b.id = :scanned_booking_id
  AND b.vendor_id = :vendor_id;
```

### 3. Transition Ride to Active (Vehicle Handover)
```sql
UPDATE bookings 
SET status = 'active',
    ride_started_at = CURRENT_TIMESTAMP
WHERE id = :booking_id 
  AND vendor_id = :vendor_id 
  AND status = 'confirmed';

-- Release availability flag on vehicle during active ride
UPDATE vehicles 
SET is_available = FALSE 
WHERE id = (SELECT vehicle_id FROM bookings WHERE id = :booking_id);
```

### 4. Transition Ride to Completed (Vehicle Return & Final Bill)
```sql
WITH fare_calc AS (
    SELECT * FROM calculate_ride_final_fare(:booking_id, CURRENT_TIMESTAMP)
)
UPDATE bookings b
SET status = 'completed',
    ride_completed_at = CURRENT_TIMESTAMP,
    final_amount = f.final_amount,
    total_duration = f.total_duration
FROM fare_calc f
WHERE b.id = :booking_id
RETURNING b.final_amount, b.total_duration;

-- Restore availability flag on vehicle
UPDATE vehicles 
SET is_available = TRUE 
WHERE id = (SELECT vehicle_id FROM bookings WHERE id = :booking_id);
```

### 5. Vendor Dashboard Analytics Summary
```sql
SELECT 
    COUNT(*) FILTER (WHERE status = 'confirmed') AS upcoming_bookings_count,
    COUNT(*) FILTER (WHERE status = 'active')    AS ongoing_rides_count,
    COUNT(*) FILTER (WHERE status = 'completed') AS completed_rides_count,
    COALESCE(SUM(final_amount) FILTER (WHERE status = 'completed'), 0) AS total_revenue_inr
FROM bookings
WHERE vendor_id = :vendor_id;
```

---

## 10. MongoDB Collection to PostgreSQL Table Mapping

For teams migrating or interfacing between the existing MongoDB documents and this PostgreSQL relational design:

| MongoDB Collection | PostgreSQL Table | Primary Key Mapping | Relationship Representation |
| :--- | :--- | :--- | :--- |
| `users` | `users` | `_id` (`ObjectId`) $\rightarrow$ `id` (`UUID`) | Direct table; embedded fields normalized |
| `teams` | `teams` | `_id` (`ObjectId`) $\rightarrow$ `id` (`UUID`) | Direct table |
| `vendors` | `vendors` | `_id` (`ObjectId`) $\rightarrow$ `id` (`UUID`) | `location_id` $\rightarrow$ Foreign Key to `locations(id)` |
| `vehicles` | `vehicles` | `_id` (`ObjectId`) $\rightarrow$ `id` (`UUID`) | `vendor_id` $\rightarrow$ Foreign Key to `vendors(id)` |
| `bookings` | `bookings` | `_id` (`ObjectId`) $\rightarrow$ `id` (`UUID`) | `user_id`, `vehicle_id`, `vendor_id` $\rightarrow$ Foreign Keys |
| `dl_uploads` | `dl_uploads`| `_id` (`ObjectId`) $\rightarrow$ `id` (`UUID`) | `user_id` $\rightarrow$ Foreign Key to `users(id)` |
| `locations` (distinct strings) | `locations` | String slug $\rightarrow$ `id` (`VARCHAR(50)`) | First-class relational lookup table |
| Logs in `security_audit.log` | `security_audit_logs` | Log line $\rightarrow$ `id` (`BIGSERIAL`) | Structured JSONB event table |

---

## 🎯 Summary

This PostgreSQL architecture offers:
1. **Mathematical Collision Prevention**: Sub-second booking resolution with exclusion constraints and row-level locks.
2. **Strict Referential Integrity**: Guaranteed referential consistency across users, vendors, campuses, and rental orders.
3. **Optimized Campus Catalog Search**: Composite B-Tree indexes delivering instant availability queries.
4. **Security by Design**: Token versioning, account-level lockouts, and masked audit trails.
