<div align="center">

# 🎓 Scholarship Management System
### SIM — Marielle Bong | Laravel 10 REST API

![Laravel](https://img.shields.io/badge/Laravel-10-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Sanctum](https://img.shields.io/badge/Sanctum-API_Auth-FF2D20?style=for-the-badge)

A full-featured RESTful API for managing student scholarship programs, applications, and evaluation — built with Laravel 10 and secured with Laravel Sanctum token authentication.

</div>

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Feature List](#-feature-list)
3. [Tech Stack](#-tech-stack)
4. [System Requirements](#-system-requirements)
5. [Installation & Setup](#-installation--setup)
6. [Database Structure](#-database-structure)
7. [Default Seeded Data](#-default-seeded-data)
8. [Authentication](#-authentication)
9. [Full API Reference](#-full-api-reference)
   - [Authentication](#authentication-endpoints)
   - [Users](#user-endpoints)
   - [Students](#student-endpoints)
   - [Scholarships](#scholarship-endpoints)
   - [Applications](#application-endpoints)
   - [Application Review](#application-review-endpoints)
   - [Reference Data](#reference-data-endpoints)
10. [Full Workflow Walkthrough](#-full-workflow-walkthrough)
11. [Application Status Flow](#-application-status-flow)
12. [Error Responses](#-error-responses)
13. [Postman Collection](#-postman-collection)

---

## 📌 Project Overview

The **Scholarship Management System (SIM)** is a web-based REST API application built using **Laravel 10**. It is designed to streamline the end-to-end management of student scholarship programs — from student registration, scholarship listing, application submission, document uploading, and admin review/evaluation.

All routes (except register and login) are **protected by Sanctum token authentication**.

---

## ✅ Feature List

### 1. User Authentication
- Register a new user account
- Login and receive an API token
- Logout and invalidate all tokens

### 2. User Management
- View all users
- View a specific user
- Create a user (admin only flow)
- Update user information
- Delete a user

### 3. Student Management
- Add a new student profile
- View all students (with course, year level, section)
- View a specific student
- Edit student information
- Delete a student record

### 4. Scholarship Management
- Add a new scholarship program
- View all scholarships
- View a specific scholarship
- Edit scholarship details
- Delete a scholarship

### 5. Application Management
- Submit a scholarship application
- Upload supporting documents (PDF, JPG, PNG)
- View all applications
- View a specific application
- Edit a pending application
- Cancel (delete) an application

### 6. Application Review & Evaluation
- Verify submitted documents
- Approve a verified application
- Reject a pending or verified application

### 7. Reference Data Management
- Full CRUD for Courses
- Full CRUD for Year Levels
- Full CRUD for Sections

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Laravel 10 |
| Language | PHP 8.1+ |
| Authentication | Laravel Sanctum |
| Database | MySQL 8.0 |
| API Format | JSON (REST) |
| File Storage | Laravel Storage (public disk) |

---

## 💻 System Requirements

Before installing, make sure you have the following installed:

- **PHP** 8.1 or higher
- **Composer** 2.x
- **MySQL** 8.0 or higher
- **Git**
- A terminal (Command Prompt, Git Bash, or any CLI)

---

## ⚙️ Installation & Setup

Follow these steps **exactly in order**:

### Step 1 — Clone the Repository

```bash
git clone https://github.com/mgbong/Marielle-sim.git
cd Marielle-sim
```

### Step 2 — Install PHP Dependencies

```bash
composer install
```

### Step 3 — Create the Environment File

```bash
cp .env.example .env
```

### Step 4 — Generate the Application Key

```bash
php artisan key:generate
```

### Step 5 — Configure Your Database

Open `.env` and update these lines to match your local MySQL setup:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=scholarship_sim
DB_USERNAME=root
DB_PASSWORD=your_password_here
```

> **Tip:** Create the database first in MySQL: `CREATE DATABASE scholarship_sim;`

### Step 6 — Run Migrations

This creates all tables and seeds the default data automatically:

```bash
php artisan migrate:fresh
```

### Step 7 — Create Storage Symlink

Required for document file uploads to work:

```bash
php artisan storage:link
```

### Step 8 — Start the Development Server

```bash
php artisan serve
```

Your API is now running at: **`http://127.0.0.1:8000`**

---

## 🗄 Database Structure

The system uses the following tables:

```
roles               — Admin, Student
user_statuses       — Active, Inactive
users               — Authenticated system users
year_levels         — 1st Year to 4th Year
courses             — BSIT, BSCS, etc.
sections            — A, B, C, D
students            — Student profiles
scholarships        — Scholarship programs
applications        — Student scholarship applications
personal_access_tokens — Sanctum auth tokens
```

### Entity Relationships

```
users ──────────────── roles
users ──────────────── user_statuses
students ───────────── courses
students ───────────── year_levels
students ───────────── sections
applications ───────── students
applications ───────── scholarships
```

---

## 🌱 Default Seeded Data

After running `php artisan migrate:fresh`, the following records are automatically created:

### Roles
| ID | Name |
|----|------|
| 1 | Admin |
| 2 | Student |

### User Statuses
| ID | Name |
|----|------|
| 1 | Active |
| 2 | Inactive |

### Year Levels
| ID | Name |
|----|------|
| 1 | 1st Year |
| 2 | 2nd Year |
| 3 | 3rd Year |
| 4 | 4th Year |

### Courses
| ID | Name |
|----|------|
| 1 | Bachelor of Science in Information Technology |
| 2 | Bachelor of Science in Computer Science |

### Sections
| ID | Name |
|----|------|
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | D |

### Default Admin Account
| Field | Value |
|-------|-------|
| Email | `admin@gmail.com` |
| Password | `password` |
| Role | Admin |
| Status | Active |

---

## 🔐 Authentication

This API uses **Laravel Sanctum** for token-based authentication.

### How It Works

1. Call `POST /api/login` with your credentials
2. You receive a **Bearer Token** in the response
3. Include that token in the `Authorization` header of every subsequent request:

```
Authorization: Bearer YOUR_TOKEN_HERE
```

### Public Routes (No token needed)
- `POST /api/register`
- `POST /api/login`

### Protected Routes (Token required)
All other routes require the `Authorization: Bearer {token}` header.

---

## 📡 Full API Reference

> **Base URL:** `http://127.0.0.1:8000`
> **Content-Type:** `application/json`
> **Accept:** `application/json`

---

### Authentication Endpoints

#### Register
```
POST /api/register
```
**Body (JSON):**
```json
{
  "first_name": "Juan",
  "middle_name": "Santos",
  "last_name": "Dela Cruz",
  "email": "juan@example.com",
  "password": "password123",
  "confirm_password": "password123"
}
```
**Success Response `201`:**
```json
{
  "message": "User registered successfully.",
  "user": {
    "id": 2,
    "first_name": "Juan",
    "last_name": "Dela Cruz",
    "email": "juan@example.com",
    "role": { "id": 2, "name": "Student" },
    "user_status": { "id": 1, "name": "Active" }
  }
}
```

---

#### Login
```
POST /api/login
```
**Body (JSON):**
```json
{
  "email": "admin@gmail.com",
  "password": "password"
}
```
**Success Response `200`:**
```json
{
  "message": "Logged in successfully.",
  "user": { ... },
  "token": "1|abcdefghijklmnop..."
}
```
> ⚠️ **Save this token** — you need it for all other requests.

---

#### Logout
```
POST /api/logout
Authorization: Bearer {token}
```
**Success Response `200`:**
```json
{
  "message": "Logged out successfully."
}
```

---

### User Endpoints

> All require: `Authorization: Bearer {token}`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users` | Get all users |
| GET | `/api/users/{id}` | Get user by ID |
| POST | `/api/users` | Create a user |
| PUT | `/api/users/{id}` | Update a user |
| DELETE | `/api/users/{id}` | Delete a user |

**Create/Update Body:**
```json
{
  "first_name": "Maria",
  "middle_name": "Reyes",
  "last_name": "Santos",
  "email": "maria@example.com",
  "password": "password123",
  "role_id": 2,
  "user_status_id": 1
}
```

---

### Student Endpoints

> All require: `Authorization: Bearer {token}`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| POST | `/api/students` | Add a student |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

**Create/Update Body:**
```json
{
  "first_name": "Ana",
  "middle_name": "Lim",
  "last_name": "Garcia",
  "id_number": "2024-0001",
  "course_id": 1,
  "year_level_id": 2,
  "section_id": 1
}
```

**Sample Response:**
```json
{
  "message": "Student created successfully.",
  "student": {
    "id": 1,
    "first_name": "Ana",
    "last_name": "Garcia",
    "id_number": "2024-0001",
    "course": { "id": 1, "name": "Bachelor of Science in Information Technology" },
    "year_level": { "id": 2, "name": "2nd Year" },
    "section": { "id": 1, "name": "A" }
  }
}
```

---

### Scholarship Endpoints

> All require: `Authorization: Bearer {token}`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/scholarships` | Get all scholarships |
| GET | `/api/scholarships/{id}` | Get scholarship by ID |
| POST | `/api/scholarships` | Create a scholarship |
| PUT | `/api/scholarships/{id}` | Update a scholarship |
| DELETE | `/api/scholarships/{id}` | Delete a scholarship |

**Create Body:**
```json
{
  "title": "DOST Scholarship",
  "description": "For science and technology students with high academic standing."
}
```

**Update Body (partial allowed):**
```json
{
  "title": "DOST Scholarship 2025",
  "description": "Updated description."
}
```

---

### Application Endpoints

> All require: `Authorization: Bearer {token}`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/applications` | Get all applications |
| GET | `/api/applications/{id}` | Get application by ID |
| POST | `/api/applications` | Submit an application |
| PUT | `/api/applications/{id}` | Edit pending application |
| DELETE | `/api/applications/{id}` | Cancel application |
| POST | `/api/applications/{id}/upload` | Upload document |

**Submit Application (form-data):**
```
student_id     = 1
scholarship_id = 1
document       = [file: PDF/JPG/PNG, max 2MB] (optional)
```

**Upload Document (form-data):**
```
document = [file: PDF/JPG/PNG, max 2MB] (required)
```

> 📝 **Note:** A student cannot have two active applications for the same scholarship. Duplicate submissions are blocked unless the previous one was rejected or cancelled.

---

### Application Review Endpoints

> All require: `Authorization: Bearer {token}`

| Method | Endpoint | Description | Allowed From |
|--------|----------|-------------|--------------|
| POST | `/api/applications/{id}/verify` | Verify documents | `pending` only |
| POST | `/api/applications/{id}/approve` | Approve application | `verified` only |
| POST | `/api/applications/{id}/reject` | Reject application | `pending` or `verified` |

No body is required for these endpoints — just the correct token and application ID.

---

### Reference Data Endpoints

> All require: `Authorization: Bearer {token}`

#### Courses
| Method | Endpoint |
|--------|----------|
| GET | `/api/courses` |
| GET | `/api/courses/{id}` |
| POST | `/api/courses` |
| PUT | `/api/courses/{id}` |
| DELETE | `/api/courses/{id}` |

**Body:** `{ "name": "Bachelor of Science in Nursing" }`

#### Year Levels
| Method | Endpoint |
|--------|----------|
| GET | `/api/year-levels` |
| GET | `/api/year-levels/{id}` |
| POST | `/api/year-levels` |
| PUT | `/api/year-levels/{id}` |
| DELETE | `/api/year-levels/{id}` |

**Body:** `{ "name": "5th Year" }`

#### Sections
| Method | Endpoint |
|--------|----------|
| GET | `/api/sections` |
| GET | `/api/sections/{id}` |
| POST | `/api/sections` |
| PUT | `/api/sections/{id}` |
| DELETE | `/api/sections/{id}` |

**Body:** `{ "name": "E" }`

---

## 🔄 Full Workflow Walkthrough

This is the **complete step-by-step workflow** from setup to a fully reviewed scholarship application.

---

### 🟦 PHASE 1 — Setup (Run Once)

```
[1] php artisan migrate:fresh     → Creates all tables + seeds default data
[2] php artisan storage:link      → Enables file uploads
[3] php artisan serve             → Starts server at http://127.0.0.1:8000
```

---

### 🟩 PHASE 2 — Admin Logs In

**Step 1: Login as Admin**

```http
POST /api/login
Content-Type: application/json

{
  "email": "admin@gmail.com",
  "password": "password"
}
```
✅ You receive a `token`. Use it in all further requests.

---

### 🟨 PHASE 3 — Admin Sets Up Reference Data

Before adding students, make sure courses, year levels, and sections exist.
These are already seeded, but you can add more.

**Step 2: (Optional) Add a Course**
```http
POST /api/courses
Authorization: Bearer {token}

{ "name": "Bachelor of Science in Nursing" }
```

**Step 3: (Optional) Add a Year Level**
```http
POST /api/year-levels
Authorization: Bearer {token}

{ "name": "5th Year" }
```

**Step 4: (Optional) Add a Section**
```http
POST /api/sections
Authorization: Bearer {token}

{ "name": "E" }
```

---

### 🟧 PHASE 4 — Admin Creates Scholarship Programs

**Step 5: Add a Scholarship**
```http
POST /api/scholarships
Authorization: Bearer {token}

{
  "title": "DOST Scholarship",
  "description": "For science and technology students with high academic standing."
}
```
✅ Note the `id` returned — e.g., `scholarship_id: 1`

---

### 🟥 PHASE 5 — Student Registration & Profile Setup

**Step 6: Register a New User (Student)**
```http
POST /api/register

{
  "first_name": "Ana",
  "middle_name": "Lim",
  "last_name": "Garcia",
  "email": "ana@example.com",
  "password": "password123",
  "confirm_password": "password123"
}
```

**Step 7: Admin Adds the Student Profile**

> A `User` (login account) and a `Student` (profile) are separate records.
> Admin must create the student profile linked to course/year level/section.

```http
POST /api/students
Authorization: Bearer {token}

{
  "first_name": "Ana",
  "middle_name": "Lim",
  "last_name": "Garcia",
  "id_number": "2024-0001",
  "course_id": 1,
  "year_level_id": 2,
  "section_id": 1
}
```
✅ Note the `id` returned — e.g., `student_id: 1`

---

### 🟣 PHASE 6 — Student Submits an Application

**Step 8: Submit a Scholarship Application**

Use `form-data` (not JSON) to support file uploads.

```http
POST /api/applications
Authorization: Bearer {token}
Content-Type: multipart/form-data

student_id     = 1
scholarship_id = 1
document       = [attach your PDF/image here] (optional)
```

✅ Application is created with status: **`pending`**
✅ Note the `id` returned — e.g., `application_id: 1`

**Step 9: (Optional) Upload Document Separately**

If you didn't upload during submission, you can upload after:

```http
POST /api/applications/1/upload
Authorization: Bearer {token}
Content-Type: multipart/form-data

document = [attach your PDF/image here]
```

**Step 10: (Optional) Edit the Application**

Only allowed while status is `pending`:

```http
PUT /api/applications/1
Authorization: Bearer {token}
Content-Type: multipart/form-data

student_id     = 1
scholarship_id = 2
```

---

### ⚫ PHASE 7 — Admin Reviews the Application

**Step 11: View All Applications**
```http
GET /api/applications
Authorization: Bearer {token}
```

**Step 12: Verify the Application (Check Documents)**
```http
POST /api/applications/1/verify
Authorization: Bearer {token}
```
✅ Status changes: `pending` → **`verified`**

**Step 13A: Approve the Application**
```http
POST /api/applications/1/approve
Authorization: Bearer {token}
```
✅ Status changes: `verified` → **`approved`**

**Step 13B: OR — Reject the Application**
```http
POST /api/applications/1/reject
Authorization: Bearer {token}
```
✅ Status changes: `pending`/`verified` → **`rejected`**

---

### ✅ PHASE 8 — View Final Status

**Step 14: Check Application Result**
```http
GET /api/applications/1
Authorization: Bearer {token}
```

**Sample Final Response:**
```json
{
  "application": {
    "id": 1,
    "status": "approved",
    "document": "documents/abc123.pdf",
    "student": {
      "first_name": "Ana",
      "last_name": "Garcia",
      "id_number": "2024-0001"
    },
    "scholarship": {
      "title": "DOST Scholarship"
    }
  }
}
```

---

## 📊 Application Status Flow

```
                  ┌─────────────────────────────────────────┐
                  │           APPLICATION SUBMITTED          │
                  │              status: pending             │
                  └────────────────┬────────────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                   ▼                    │
              │        POST /applications/{id}/verify  │
              │                   │                    │
              │       ┌───────────▼──────────┐         │
              │       │  status: verified    │         │
              │       └───────────┬──────────┘         │
              │                   │                    │
              │     ┌─────────────┼──────────────┐     │
              │     │             ▼              │     │
              │     │   POST /approve            │     │
              │     │             │              │     │
              │     │  ┌──────────▼──────────┐  │     │
              │     │  │  status: approved   │  │     │
              │     │  └─────────────────────┘  │     │
              │     │                           │     │
              │     └── POST /reject            │     │
              │                  │              │     │
              │       ┌──────────▼──────────┐  │     │
              │       │  status: rejected   │  │     │
              │       └─────────────────────┘  │     │
              │                                │     │
              └──────── POST /reject ──────────┘     │
                                │                    │
                     ┌──────────▼──────────┐         │
                     │  status: rejected   │         │
                     └─────────────────────┘         │
                                                     │
              └──── DELETE /applications/{id} ───────┘
                             (cancel)
```

### Status Rules Summary

| Current Status | Can Verify | Can Approve | Can Reject | Can Edit |
|---------------|:----------:|:-----------:|:----------:|:--------:|
| `pending` | ✅ | ❌ | ✅ | ✅ |
| `verified` | ❌ | ✅ | ✅ | ❌ |
| `approved` | ❌ | ❌ | ❌ | ❌ |
| `rejected` | ❌ | ❌ | ❌ | ❌ |
| `cancelled` | ❌ | ❌ | ❌ | ❌ |

---

## ⚠️ Error Responses

| HTTP Code | Meaning | Common Cause |
|-----------|---------|-------------|
| `401` | Unauthorized | Missing or invalid token |
| `422` | Unprocessable Entity | Validation failed or business rule violated |
| `404` | Not Found | Record does not exist |
| `500` | Server Error | Misconfiguration or missing `.env` setup |

**Example Validation Error `422`:**
```json
{
  "message": "The email field is required.",
  "errors": {
    "email": ["The email field is required."]
  }
}
```

**Example Business Rule Error `422`:**
```json
{
  "message": "Student already has an active application for this scholarship."
}
```

---

## 📬 Postman Collection

A ready-to-import Postman collection is included in the repository.

### How to Use
1. Open **Postman**
2. Click **Import**
3. Select `Marielle-SIM.postman_collection.json`
4. Run **Login** first — token saves automatically
5. Test all endpoints

### Collection Variables
| Variable | Default Value | Description |
|----------|---------------|-------------|
| `base_url` | `http://127.0.0.1:8000` | Your server URL |
| `token` | *(auto-filled on login)* | Bearer token for auth |

---

## 👩‍💻 Developer

**Marielle Bong**
Scholarship Management System — Laravel 10 REST API
GitHub: [https://github.com/mgbong/Marielle-sim](https://github.com/mgbong/Marielle-sim)

---

<div align="center">
Built with ❤️ using Laravel 10
</div>