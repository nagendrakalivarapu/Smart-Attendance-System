# Smart Attendance System

**An intelligent, web-based attendance management system powered by facial recognition, Spring Boot, FastAPI, and React.**

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" alt="Java 21">
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?logo=springboot" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react" alt="React">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite" alt="Vite">
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql" alt="MySQL">
</p>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Key Features](#2-key-features)
3. [System Architecture](#3-system-architecture)
4. [Technology Stack](#4-technology-stack)
5. [Project Structure](#5-project-structure)
6. [System Requirements](#6-system-requirements)
7. [Installation and Setup](#7-installation-and-setup)
   - Database Setup
   - Backend Setup
   - Face Recognition API Setup
   - Frontend Setup
8. [Environment Configuration](#8-environment-configuration)
9. [Application Workflow](#9-application-workflow)
10. [Authentication and Authorization](#10-authentication-and-authorization)
11. [Face Recognition Infrastructure](#11-face-recognition-infrastructure)
12. [Attendance Management Workflow](#12-attendance-management-workflow)
13. [API Architecture](#13-api-architecture)
14. [Database Infrastructure](#14-database-infrastructure)
15. [Deployment Architecture](#15-deployment-architecture)
16. [Security Considerations](#16-security-considerations)
17. [Troubleshooting](#17-troubleshooting)
18. [Testing](#18-testing)
19. [Future Improvements](#19-future-improvements)
20. [Contributing](#20-contributing)
21. [License](#21-license)

---

# 1. Project Overview

The **Smart Attendance System** is a full-stack attendance management application designed to simplify and automate attendance tracking in educational institutions.

Traditional attendance systems often depend on manual registers, roll calls, or separate attendance management software. These approaches can be time-consuming, difficult to maintain, and vulnerable to proxy attendance.

This project introduces facial recognition-based attendance verification alongside conventional attendance management functionality.

The system uses a web-based interface for administrators, teachers, and students. A Spring Boot backend manages application logic, authentication, authorization, attendance records, and database operations. A dedicated Python FastAPI service performs facial recognition using InsightFace and ONNX Runtime.

The application is divided into three independently running components:

- **Frontend:** React application for user interaction.
- **Backend:** Spring Boot REST API for application management.
- **Face Recognition Service:** Python FastAPI service for face detection, registration, and recognition.

MySQL is used as the primary relational database.

### Main objectives

- Automate attendance marking through facial recognition.
- Provide secure role-based access.
- Simplify student and teacher management.
- Organize courses and student enrollments.
- Maintain attendance records and reports.
- Provide course-wise and student-wise attendance analytics.
- Reduce manual attendance management.
- Maintain centralized application data.

---

# 2. Key Features

## 2.1 Administrator

Administrators have access to administrative functionality, including:

- Administrative dashboard.
- Student management.
- Teacher management.
- Administrator management.
- Course management.
- Student enrollment management.
- Attendance management.
- Attendance reports and analytics.
- Face registration and replacement management.

## 2.2 Teacher

Teachers can access teaching and attendance-related functionality:

- Teacher dashboard.
- View assigned courses.
- View enrolled students.
- Manage attendance sessions where authorized.
- Mark attendance manually.
- View course attendance records.
- View attendance history.
- Analyze course attendance.
- Identify students with low attendance.

## 2.3 Student

Students can access their own academic and attendance information:

- Student dashboard.
- View personal profile.
- View enrolled courses.
- Register a face through the authorized registration workflow.
- Mark attendance using facial recognition.
- View personal attendance history.
- View attendance summaries.
- View course-wise attendance percentages.

## 2.4 Facial Recognition

The facial recognition service provides:

- Face detection.
- Face registration.
- Face recognition.
- Face replacement.
- Image validation.
- Face-quality validation.
- Face embedding generation.
- Similarity-based face matching.
- Persistent face embedding storage.

The recognition implementation uses InsightFace with the `buffalo_l` model.

---

# 3. System Architecture

The project follows a three-component client-server architecture.

### High-level architecture

```mermaid
flowchart TD
    U[Users: Admin, Teacher, Student]
    FE[React + Vite Frontend]
    BE[Spring Boot REST API]
    DB[(MySQL Database)]
    FR[FastAPI Face Recognition Service]
    MODEL[InsightFace buffalo_l]
    STORAGE[Face Images and Embeddings]

    U --> FE
    FE -->|REST API / JWT| BE
    BE -->|JPA / Hibernate| DB
    BE -->|Authenticated HTTP / Multipart| FR
    FR --> MODEL
    FR --> STORAGE
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| React frontend | User interface and application navigation |
| Spring Boot | Business logic, authentication, authorization, attendance |
| FastAPI | Face processing and recognition |
| InsightFace | Face detection and feature extraction |
| ONNX Runtime | Model inference execution |
| MySQL | Application data persistence |
| Local face storage | Face images and embedding files |

### Communication flow

1. Users interact with the React frontend.
2. The frontend sends HTTP requests to Spring Boot.
3. Spring Boot validates authentication and authorization.
4. Application data is read from or written to MySQL.
5. When facial recognition is needed, Spring Boot sends an image to FastAPI.
6. FastAPI validates the request and processes the image.
7. InsightFace generates face embeddings and performs matching.
8. FastAPI returns a structured recognition response.
9. Spring Boot validates the recognized identity against the authenticated user and attendance session.
10. The frontend displays the result.

**Important:** FastAPI is an independent internal service. It is not a replacement for the Spring Boot application backend.

---

# 4. Technology Stack

## Frontend

| Technology | Purpose |
|---|---|
| React 19 | Component-based user interface |
| Vite 8 | Frontend development server and build tool |
| JavaScript ES Modules | Application programming |
| TanStack Router | Application routing |
| TanStack Query | Server-state management |
| Tailwind CSS 4 | Styling |
| Radix UI | Accessible UI primitives |
| React Hook Form | Form management |
| Zod | Data validation |
| Recharts | Charts and analytics |
| Lucide React | Icons |
| Vitest | Frontend testing |
| ESLint | Code quality |

## Backend

| Technology | Purpose |
|---|---|
| Java 21 | Backend programming language |
| Spring Boot 4.1.0 | Application framework |
| Spring Web | REST API development |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Database operations |
| Hibernate | ORM |
| MySQL Connector/J | MySQL connectivity |
| JWT / JJWT 0.12.6 | Token authentication |
| Jakarta Validation | Request validation |
| Spring Mail | OTP email delivery |
| Lombok | Boilerplate reduction |
| Maven | Dependency management and build |
| Spring Boot Actuator | Application monitoring |

## Face Recognition

| Technology | Purpose |
|---|---|
| Python | Face service programming |
| FastAPI | Face recognition REST API |
| InsightFace | Face analysis |
| buffalo_l | Face analysis model |
| ONNX Runtime | Neural network inference |
| OpenCV | Image processing |
| NumPy | Numerical computation |
| Pillow | Image validation |
| Pydantic | Request and response validation |
| Uvicorn | ASGI application server |

## Database

| Technology | Purpose |
|---|---|
| MySQL | Relational database |
| Spring Data JPA | Persistence abstraction |
| Hibernate | ORM and entity management |

---

# 5. Project Structure

```text
Smart-Attendance-System/
│
├── backend/
│   │
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/smartattendance/
│   │   │   │       │
│   │   │   │       ├── config/
│   │   │   │       ├── controller/
│   │   │   │       ├── dto/
│   │   │   │       ├── entity/
│   │   │   │       ├── repository/
│   │   │   │       ├── security/
│   │   │   │       ├── service/
│   │   │   │       └── ...
│   │   │   │
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       ├── application-dev.properties
│   │   │       └── application-prod.properties
│   │   │
│   │   └── test/
│   │
│   └── pom.xml
│
├── face-recognition-api/
│   │
│   ├── app/
│   │   ├── main.py
│   │   ├── routes/
│   │   │   └── face.py
│   │   ├── services/
│   │   │   └── face_service.py
│   │   └── models/
│   │       └── face_model.py
│   │
│   ├── embeddings/
│   ├── uploads/
│   └── requirements.txt
│
├── frontend/
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── routes/
│   │   ├── lib/
│   │   ├── hooks/
│   │   └── ...
│   │
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── ...
│
└── .gitignore
```

### Folder descriptions

**backend/**

Contains the Spring Boot application.

- `config/`: Application and security configuration.
- `controller/`: REST API controllers.
- `dto/`: Request and response objects.
- `entity/`: Database entity classes.
- `repository/`: Database access interfaces.
- `security/`: JWT authentication and security-related functionality.
- `service/`: Business logic and service implementations.
- `resources/`: Application configuration.

**face-recognition-api/**

Contains the Python facial recognition application.

- `app/routes/`: Face API endpoints.
- `app/services/`: Face processing, registration, and recognition logic.
- `app/models/`: Structured API response models.
- `embeddings/`: Generated student face embedding files.
- `uploads/`: Stored student face images.

The embedding and upload directories are created automatically by the face service when initialized.

**frontend/**

Contains the React application.

- `components/`: Reusable UI components.
- `routes/`: Application pages and route definitions.
- `lib/`: API communication, authentication, and server configuration.
- `hooks/`: Reusable React hooks.

---

# 6. System Requirements

Install the following before running the project.

| Requirement | Version |
|---|---|
| Java JDK | 21 |
| Maven | Compatible with Spring Boot 4.1.0 |
| Python | Compatible with the pinned face-service dependencies |
| Node.js | Compatible with Vite 8 |
| npm | Compatible with the installed Node.js |
| MySQL Server | 8.0 or compatible |
| Git | Latest stable version |

A working internet connection is recommended for downloading dependencies and the InsightFace model during initial setup.

---

# 7. Installation and Setup

## 7.1 Clone the Repository

```bash
git clone https://github.com/nagendrakalivarapu/Smart-Attendance-System.git

cd Smart-Attendance-System
```

The repository contains three independently running components.

## 7.2 Database Setup

Install and start MySQL.

Log in:

```bash
mysql -u root -p
```

Create the database:

```sql
CREATE DATABASE smart_attendence;

SHOW DATABASES;
```

The database name above matches the current Spring Boot default configuration.

Exit MySQL:

```sql
EXIT;
```

Hibernate is configured with:

```properties
spring.jpa.hibernate.ddl-auto=update
```

This allows Hibernate to update the database schema based on the application's entities.

For production, use controlled database migrations rather than relying on automatic schema updates.

## 7.3 Spring Boot Backend Setup

Navigate to the backend:

```bash
cd backend
```

Configure the required environment variables.

Example for Linux/macOS:

```bash
export SERVER_PORT=8080

export DB_URL="jdbc:mysql://localhost:3306/smart_attendence?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"

export DB_USERNAME=root
export DB_PASSWORD="your_mysql_password"

export JWT_SECRET="replace_with_a_secure_secret_of_at_least_32_bytes"

export FACE_API_URL="http://127.0.0.1:8000"
export FACE_API_KEY="your_shared_face_api_key_at_least_32_characters"

export FRONTEND_URL="http://localhost:5173"

export ADMIN_NAME="Administrator"
export ADMIN_EMAIL="admin@example.com"
export ADMIN_PASSWORD="your_initial_admin_password"
```

For OTP email functionality:

```bash
export MAIL_USERNAME="your_email@gmail.com"
export MAIL_PASSWORD="your_gmail_app_password"
```

The SMTP configuration currently uses Gmail on port 587 with STARTTLS.

Build the application:

```bash
mvn clean install
```

Run the application:

```bash
mvn spring-boot:run
```

Alternatively:

```bash
mvn clean package
java -jar target/attendance-backend-0.0.1-SNAPSHOT.jar
```

The backend will run at:

```text
http://localhost:8080
```

The main API prefix is:

```text
http://localhost:8080/api
```

## 7.4 Face Recognition API Setup

Open another terminal.

Navigate to:

```bash
cd Smart-Attendance-System/face-recognition-api
```

Create a Python virtual environment:

```bash
python3 -m venv venv
```

Activate it on Linux/macOS:

```bash
source venv/bin/activate
```

On Windows:

```powershell
venv\Scripts\activate
```

Install dependencies:

```bash
pip install --upgrade pip

pip install -r requirements.txt
```

Configure the internal API key.

Linux/macOS:

```bash
export FACE_API_KEY="your_shared_face_api_key_at_least_32_characters"
```

On Windows PowerShell:

```powershell
$env:FACE_API_KEY="your_shared_face_api_key_at_least_32_characters"
```

The key must match the `FACE_API_KEY` value configured in Spring Boot.

Start the FastAPI application:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

The face recognition service will be available at:

```text
http://localhost:8000
```

### API documentation

FastAPI provides interactive documentation at:

```text
http://localhost:8000/docs
```

Alternative documentation:

```text
http://localhost:8000/redoc
```

Health endpoint:

```text
http://localhost:8000/face/health
```

### Model initialization

The service initializes InsightFace using:

```python
FaceAnalysis(name="buffalo_l")
```

The model is prepared using the configured detection size and execution context.

On the first startup, the required model files may need to be downloaded.

Ensure that the runtime has access to the required model files and that the environment has sufficient memory and processing resources.

The model configuration and generated face data are managed by the Python service.

## 7.5 React Frontend Setup

Open another terminal:

```bash
cd Smart-Attendance-System/frontend
```

Install dependencies:

```bash
npm install
```

Create a frontend environment file if you want to override the defaults.

Create:

```text
frontend/.env
```

Add:

```env
VITE_API_URL=http://localhost:8080/api
VITE_FACE_API_URL=http://127.0.0.1:8000
```

Start the frontend:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

### Frontend commands

Development:

```bash
npm run dev
```

Production build:

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

Lint:

```bash
npm run lint
```

Tests:

```bash
npm test
```

---

# 8. Environment Configuration

The application uses environment variables to separate application configuration from sensitive credentials.

Never commit real passwords, tokens, API keys, or database credentials to GitHub.

## 8.1 Spring Boot environment variables

| Variable | Purpose | Example |
|---|---|---|
| `SERVER_PORT` | Backend port | `8080` |
| `DB_URL` | MySQL connection URL | `jdbc:mysql://localhost:3306/smart_attendence` |
| `DB_USERNAME` | Database username | `root` |
| `DB_PASSWORD` | Database password | Secret |
| `JWT_SECRET` | JWT signing key | Secret, minimum 32 bytes |
| `FACE_API_URL` | FastAPI service URL | `http://127.0.0.1:8000` |
| `FACE_API_KEY` | Internal face-service key | Secret |
| `FRONTEND_URL` | Allowed frontend origin | `http://localhost:5173` |
| `MAIL_USERNAME` | SMTP email account | Email address |
| `MAIL_PASSWORD` | SMTP app password | Secret |
| `ADMIN_NAME` | Initial administrator name | `Administrator` |
| `ADMIN_EMAIL` | Initial administrator email | Email address |
| `ADMIN_PASSWORD` | Initial administrator password | Secret |
| `COOKIE_SECURE` | Cookie security configuration | `false` locally, `true` in production |
| `COOKIE_SAME_SITE` | Cookie SameSite configuration | `Lax` |

Note: The current authentication implementation uses bearer JWTs in the Authorization header. The cookie configuration properties are present in the configuration but are not the active authentication mechanism in the current controller implementation.

## 8.2 Face Recognition environment variables

The face service supports the following configuration variables:

| Variable | Default | Purpose |
|---|---|---|
| `FACE_API_KEY` | Required | Internal API authentication |
| `FACE_MODEL` | `buffalo_l` | InsightFace model |
| `FACE_DET_SIZE` | `640` | Face detection input size |
| `FACE_CTX_ID` | `0` | InsightFace execution context |
| `FACE_RECOGNITION_THRESHOLD` | `0.60` | Recognition threshold |
| `FACE_MIN_MARGIN` | `0.02` | Minimum matching margin |
| `FACE_MIN_DET_SCORE` | `0.50` | Minimum detection confidence |
| `FACE_MIN_FACE_SIZE` | `80` | Minimum face size |
| `FACE_MIN_BLUR_SCORE` | `45` | Minimum sharpness score |
| `FACE_MIN_BRIGHTNESS` | `35` | Minimum image brightness |
| `FACE_MAX_BRIGHTNESS` | `235` | Maximum image brightness |
| `FACE_MAX_IMAGE_SIZE` | `1600` | Maximum processed image dimension |
| `FACE_EMBEDDING_DIM` | `512` | Embedding dimension |

The recognition thresholds should be calibrated using representative images and measured false-acceptance and false-rejection rates before production use.

## 8.3 Frontend environment variables

| Variable | Purpose | Default |
|---|---|---|
| `VITE_API_URL` | Spring Boot API base URL | `http://localhost:8080/api` |
| `VITE_FACE_API_URL` | Face service URL | `http://127.0.0.1:8000` |

The frontend also supports saved server URLs through its server configuration module.

---

# 9. Application Workflow

The application follows a role-based workflow.

```mermaid
flowchart TD
    A[Open Application] --> B[Login]
    B --> C{User Role}
    C -->|Admin| D[Admin Dashboard]
    C -->|Teacher| E[Teacher Dashboard]
    C -->|Student| F[Student Dashboard]

    D --> G[Manage Students and Teachers]
    D --> H[Manage Courses and Enrollments]
    D --> I[Manage Face Registration]
    D --> J[Attendance Analytics]

    E --> K[View Assigned Courses]
    K --> L[Manage Attendance]
    L --> M[Attendance Reports]

    F --> N[View Enrolled Courses]
    N --> O[Face Recognition Attendance]
    O --> P[View Attendance History]
```

## Administrator workflow

1. Administrator logs in.
2. The system validates credentials.
3. OTP verification is required for administrator authentication.
4. A JWT is issued after successful OTP verification.
5. The administrator accesses the dashboard.
6. The administrator manages students, teachers, courses, and enrollments.
7. The administrator can access attendance reports and administrative functionality.

## Teacher workflow

1. Teacher enters login credentials.
2. Spring Boot validates the credentials.
3. An OTP is sent to the registered email.
4. Teacher verifies the OTP.
5. A JWT is returned.
6. The teacher accesses authorized teaching functionality.
7. The teacher can view course information and manage attendance according to permissions.

## Student workflow

1. Student enters registered email and password.
2. Spring Boot validates credentials.
3. A JWT is returned after successful authentication.
4. The student accesses the dashboard.
5. The student views enrolled courses and attendance information.
6. The student submits a face image for attendance verification.
7. The system checks the recognized identity and attendance session.
8. Attendance is recorded if all validations succeed.

---

# 10. Authentication and Authorization

Spring Security manages backend authentication and access control.

## JWT authentication

The application uses JWT bearer authentication.

The frontend stores the token in browser local storage.

For authenticated API requests, it automatically adds:

```http
Authorization: Bearer <JWT_TOKEN>
```

Spring Boot's `JwtAuthenticationFilter`:

1. Reads the Authorization header.
2. Extracts the JWT.
3. Checks whether the token has been revoked.
4. Extracts the authenticated email.
5. Loads user information from the database.
6. Validates the JWT.
7. Establishes the Spring Security authentication context.

## OTP verification

Administrator and teacher accounts require OTP verification.

Student accounts receive a JWT immediately after successful login.

Authentication endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Authenticate user |
| POST | `/api/auth/verify-otp` | Verify OTP |
| POST | `/api/auth/resend-otp` | Resend OTP |
| GET | `/api/auth/me` | Get authenticated user |
| POST | `/api/auth/logout` | Revoke current JWT |

## Role-based authorization

The system supports three main roles:

- `ADMIN`
- `TEACHER`
- `STUDENT`

Spring Security enforces authorization through request matchers and method-level security.

Examples:

```java
@PreAuthorize("hasRole('ADMIN')")
```

```java
@PreAuthorize("hasAnyRole('ADMIN','TEACHER')")
```

Protected resources are accessible only to users with the appropriate authorities.

---

# 11. Face Recognition Infrastructure

The facial recognition component uses InsightFace and the `buffalo_l` model.

It operates as a separate FastAPI application.

## 11.1 Face registration

The registration process:

1. Receives a student identifier and image.
2. Validates the uploaded image.
3. Checks file format and dimensions.
4. Rejects empty or oversized files.
5. Detects faces using InsightFace.
6. Validates face quality.
7. Generates a face embedding.
8. Stores the face image and embedding.
9. Updates the in-memory embedding cache.

Only valid face images should be accepted.

## 11.2 Face detection and quality checks

The service evaluates:

- Face detection confidence.
- Number of detected faces.
- Face dimensions.
- Image brightness.
- Image sharpness.
- Image validity.

Supported uploaded formats:

- JPEG
- PNG

The upload size is limited to 5 MB.

## 11.3 Face embedding generation

A face embedding is a numerical representation of facial features.

The InsightFace recognition model generates a 512-dimensional embedding.

The embedding is used for similarity-based comparison.

The current implementation stores embeddings as NumPy files.

## 11.4 Face recognition

The recognition process:

1. Receives a face image.
2. Validates the image.
3. Detects the face.
4. Checks image quality.
5. Generates an embedding.
6. Compares the embedding against stored student embeddings.
7. Evaluates similarity and matching margin.
8. Returns the recognized student identifier if the matching conditions are satisfied.

The current default recognition threshold is `0.60`.

## 11.5 Face replacement

The face service also provides a dedicated replacement operation.

The replacement process updates an existing student's registered face and uses backup and rollback handling in the service implementation.

The internal FastAPI API key authenticates calls from the Spring Boot service.

**Important authorization rule:** The API key identifies the calling service, not the human user. The administrator-only face replacement policy must be enforced by Spring Boot before invoking the internal replacement endpoint.

## 11.6 Face service endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/face/health` | Service health |
| POST | `/face/detect` | Detect faces |
| POST | `/face/register` | Register student face |
| POST | `/face/recognize` | Recognize face |
| PUT | `/face/replace` | Replace registered face |

Except for the health endpoint, these face operations require the `X-Face-API-Key` header.

Example:

```http
X-Face-API-Key: <YOUR_FACE_API_KEY>
```

These are internal service endpoints. The frontend should use Spring Boot for authenticated application operations rather than directly calling protected face operations.

---

# 12. Attendance Management Workflow

The application supports both manual attendance and facial recognition-based attendance.

## 12.1 Manual attendance

Teachers and administrators can mark attendance through the Spring Boot API.

The manual attendance endpoint is:

```http
POST /api/attendance
```

The request is validated and passed to the attendance service.

## 12.2 Face recognition attendance

The student face attendance endpoint is:

```http
POST /api/attendance/face/{sessionId}
```

Content type:

```http
multipart/form-data
```

Request field:

```text
image
```

The endpoint is restricted to authenticated students.

### Detailed attendance process

```mermaid
sequenceDiagram
    participant S as Student
    participant F as React Frontend
    participant B as Spring Boot
    participant R as FastAPI
    participant I as InsightFace
    participant D as MySQL

    S->>F: Submit face image
    F->>B: POST /api/attendance/face/{sessionId}
    B->>B: Validate JWT and student role
    B->>R: Send image with internal API key
    R->>I: Detect face and generate embedding
    I-->>R: Face embedding
    R->>R: Compare stored embeddings
    R-->>B: Recognized student identifier
    B->>B: Verify authenticated student identity
    B->>B: Validate attendance session and enrollment
    B->>D: Save attendance record
    D-->>B: Attendance result
    B-->>F: Attendance response
    F-->>S: Display result
```

### Attendance validation

Before attendance is saved, the backend is responsible for checking:

- The student is authenticated.
- The student identity matches the recognized registration number.
- The attendance session is valid.
- The student is enrolled in the relevant course.
- Attendance has not already been marked for the session.

This ensures that facial recognition is not treated as the only authorization mechanism.

## 12.3 Attendance reporting

The application also supports:

- Student-wise attendance.
- Course-wise attendance.
- Date-wise attendance.
- Student attendance summaries.
- Course-wise student attendance.
- Low-attendance student reports.
- Course attendance analytics.
- Student course attendance reports.
- Administrator attendance dashboard.

The default low-attendance threshold in relevant reporting endpoints is 75%, and it can be supplied as a request parameter.

---

# 13. API Architecture

Spring Boot provides the main REST API.

Base URL:

```text
http://localhost:8080/api
```

## Authentication APIs

```text
POST /api/auth/login
POST /api/auth/verify-otp
POST /api/auth/resend-otp
GET  /api/auth/me
POST /api/auth/logout
```

## Attendance APIs

```text
POST   /api/attendance
GET    /api/attendance/student/{studentId}
GET    /api/attendance/course/{courseId}
GET    /api/attendance/date/{date}
PUT    /api/attendance/{id}
DELETE /api/attendance/{id}

GET /api/attendance/admin/dashboard

GET /api/attendance/me/summary
GET /api/attendance/me/courses

GET /api/attendance/student/{studentId}/summary
GET /api/attendance/student/{studentId}/courses

GET /api/attendance/course/{courseId}/low-attendance
GET /api/attendance/course/{courseId}/analytics
GET /api/attendance/course/{courseId}/student-report

POST /api/attendance/face/{sessionId}
```

Some attendance operations require particular roles.

Refer to `AttendanceController.java` and the service layer for the exact authorization and validation requirements.

## Face Recognition APIs

Base URL:

```text
http://localhost:8000
```

```text
GET  /face/health
POST /face/detect
POST /face/register
POST /face/recognize
PUT  /face/replace
```

---

# 14. Database Infrastructure

MySQL is the primary relational database.

Spring Data JPA and Hibernate handle persistence.

The backend configuration uses:

```properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/smart_attendence?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC}

spring.datasource.username=${DB_USERNAME:root}

spring.datasource.password=${DB_PASSWORD}
```

Hibernate configuration:

```properties
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.open-in-view=false
```

The relational database stores application information such as user accounts, student and teacher details, courses, enrollments, and attendance records.

Face embeddings and registered face images are currently maintained separately by the Python service rather than being stored as ordinary MySQL records.

This separation allows the recognition service to manage model inference and face-related files independently of the main application database.

**Storage requirement:** Back up the face-service storage together with the database. A database backup alone is not sufficient to restore all registered face data.

---

# 15. Deployment Architecture

The application contains three independently deployable components.

A typical production arrangement is:

| Component | Deployment requirement |
|---|---|
| React frontend | Static hosting or web server |
| Spring Boot backend | Java 21 runtime |
| FastAPI service | Python runtime with ONNX Runtime and InsightFace |
| MySQL | Managed or persistent MySQL server |
| Face storage | Persistent disk or durable object storage |

### Production architecture

```mermaid
flowchart TD
    USER[Users]
    WEB[Frontend Hosting]
    API[Spring Boot Backend]
    FACE[FastAPI Face Service]
    DB[(Managed MySQL)]
    DISK[(Persistent Face Storage)]

    USER --> WEB
    WEB -->|HTTPS / REST| API
    API --> DB
    API -->|Private or secured HTTPS| FACE
    FACE --> DISK
```

### Frontend deployment

Build the frontend:

```bash
npm run build
```

The generated production files are placed in:

```text
frontend/dist/
```

Configure the frontend API URL to point to the deployed Spring Boot service.

For example:

```env
VITE_API_URL=https://your-backend-domain.example/api
VITE_FACE_API_URL=https://your-face-service-domain.example
```

These are example URLs, not actual deployment addresses.

### Spring Boot deployment

Build the JAR:

```bash
mvn clean package
```

Run:

```bash
java -jar target/attendance-backend-0.0.1-SNAPSHOT.jar
```

Configure the production environment variables through the hosting provider's secret management system.

Activate the production profile where appropriate:

```bash
export SPRING_PROFILES_ACTIVE=prod
```

### FastAPI deployment

Install the Python dependencies in the deployment environment.

Start the service using an ASGI server:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Set `FACE_API_KEY` and the required model configuration through deployment environment variables.

### Important deployment considerations

1. Configure HTTPS for public-facing services.
2. Use a persistent database.
3. Use persistent storage for face embeddings and registered images.
4. Ensure model files remain available after restarts.
5. Configure the frontend origin in Spring Boot CORS settings.
6. Update the FastAPI CORS allowlist in `app/main.py` for the deployed frontend origin if browser requests to the health endpoint are required.
7. Configure the correct internal face-service URL.
8. Keep the face API key private.
9. Do not expose internal face-registration and replacement operations directly to untrusted clients.
10. Monitor memory usage during model initialization and inference.

**Persistent storage is especially important:** The current face service writes embedding and image files to its local application directories. Ephemeral hosting storage can result in registered face data being lost after a restart or redeployment.

---

# 16. Security Considerations

Security is an important part of an attendance system because it processes personal information and biometric data.

The current implementation includes several security measures:

- JWT bearer authentication.
- Role-based authorization.
- OTP verification for administrators and teachers.
- Login and OTP rate limiting.
- Token revocation.
- Request validation.
- Restricted face API access through an internal API key.
- Image size and format validation.
- Face detection quality checks.
- Student identity verification during face attendance.
- Configurable CORS restrictions.

### Security recommendations

- Never commit `.env` files or credentials.
- Use strong JWT signing secrets.
- Rotate compromised credentials immediately.
- Store production secrets in a secret manager.
- Use HTTPS in production.
- Restrict internal service access.
- Back up face data securely.
- Restrict access to biometric records.
- Establish appropriate consent and retention policies.
- Evaluate recognition accuracy and demographic performance before institutional deployment.
- Consider the security implications of storing JWTs in browser local storage and assess an HttpOnly-cookie design as a future improvement.

Biometric information is sensitive personal data. Its collection, processing, storage, and deletion should follow applicable laws and institutional policies.

---

# 17. Troubleshooting

## Backend cannot connect to MySQL

Possible causes:

- MySQL server is not running.
- Database does not exist.
- Incorrect username or password.
- Incorrect database URL.

Check MySQL:

```bash
sudo systemctl status mysql
```

Verify the database:

```bash
mysql -u root -p
```

Check the database:

```sql
SHOW DATABASES;
```

## Frontend cannot connect to Spring Boot

Verify that the backend is running:

```text
http://localhost:8080
```

Check the frontend environment:

```env
VITE_API_URL=http://localhost:8080/api
```

Restart Vite after changing environment variables.

Also verify that `FRONTEND_URL` matches the browser's actual frontend origin.

## Face recognition API is unavailable

Check the FastAPI process.

Verify:

```text
http://localhost:8000/face/health
```

Check that both services use the same `FACE_API_KEY`.

Verify that Spring Boot uses the correct `FACE_API_URL`.

## Face model initialization fails

Possible causes:

- Missing model files.
- Failed model download.
- Insufficient memory.
- Incompatible Python or ONNX Runtime environment.
- Incorrect execution context.

Check the FastAPI startup logs and verify that InsightFace initializes successfully.

## Face recognition does not identify a student

Possible causes:

- Student has not registered a face.
- Incorrect lighting.
- Blurry image.
- Multiple faces in the image.
- Face too small.
- Recognition threshold too strict.
- Embedding storage unavailable.

Use the face detection endpoint and inspect the service logs to diagnose image-quality problems.

## OTP email is not delivered

Verify:

```text
MAIL_USERNAME
MAIL_PASSWORD
```

Check that the Gmail account is configured for app-password authentication where required.

Verify outbound SMTP connectivity and port 587 availability.

## Authentication fails after restart

Check:

- JWT secret configuration.
- Token expiration.
- Token revocation state.
- Database availability.
- Whether the frontend still has a valid stored JWT.

---

# 18. Testing

## Backend tests

Navigate to:

```bash
cd backend
```

Execute:

```bash
mvn test
```

## Frontend tests

Navigate to:

```bash
cd frontend
```

Execute:

```bash
npm test
```

Run lint:

```bash
npm run lint
```

Build verification:

```bash
npm run build
```

## Face recognition verification

Start the FastAPI service and access:

```text
http://localhost:8000/face/health
```

The interactive API documentation is available at:

```text
http://localhost:8000/docs
```

Test face detection, registration, recognition, and replacement using valid test images and the configured internal API key.

---

# 19. Future Improvements

Potential development improvements include:

- Migrating InsightFace `buffalo_l` inference into Spring Boot using ONNX Runtime Java.
- Centralized biometric storage.
- Persistent face embedding management.
- Automated CI/CD pipelines.
- Docker-based deployment.
- Database migration management.
- Improved automated backend integration tests.
- Advanced attendance analytics.
- Audit logging for administrative operations.
- Improved biometric data retention and deletion controls.
- Monitoring and health checks across all services.
- Improved authentication session management.
- Face recognition performance optimization.

The ONNX Runtime Java migration is a proposed architectural improvement. The current implementation continues to use the separate Python FastAPI face-recognition service.

---

# 20. Contributing

Contributions, suggestions, and bug reports are welcome.

To contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Test the affected components.
5. Commit your changes.
6. Submit a pull request.

Example:

```bash
git checkout -b feature/your-feature-name

git add .

git commit -m "Add your feature description"

git push origin feature/your-feature-name
```

Please avoid committing credentials, generated files, biometric datasets, or personal information.

---

# 21. License

No license file is currently included in this repository.

A license should be added by the repository owner before granting others explicit permission to reuse, modify, or distribute the project.

---

## Project Repository

**GitHub:** https://github.com/nagendrakalivarapu/Smart-Attendance-System

**Project:** Smart Attendance System

**Architecture:** React + Spring Boot + FastAPI + InsightFace + MySQL

---

<p align="center">
  <strong>Smart Attendance System</strong>
  <br>
  Intelligent Attendance Management Through Facial Recognition
</p>
