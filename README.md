# Tutofy

Tutofy is an online tutoring platform built as a diploma project at Astana IT University (AITU). It connects students with tutors for course-based learning: browsing and enrolling in courses, attending lessons, submitting assignments and quizzes, tracking progress, messaging, payments, reviews, and certificates.

The system is built as a **Go microservices backend** (gRPC services behind a single HTTP/JSON API gateway) with a **React + Vite frontend**.

## Table of Contents

- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Services](#services)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Running with Docker Compose](#running-with-docker-compose)
  - [Running Services Locally (without Docker)](#running-services-locally-without-docker)
  - [Running the Frontend](#running-the-frontend)
- [API Gateway](#api-gateway)
- [Environment Variables](#environment-variables)
- [Roles](#roles)

## Architecture

Tutofy follows a microservices architecture:

- Each domain (auth, users, courses, lessons, assignments, grading, etc.) is its own independent Go service, exposing a **gRPC** API and owning its own PostgreSQL database/schema.
- The **API Gateway** is the single public entry point. It accepts HTTP/JSON requests from the frontend, translates them into gRPC calls to the appropriate backend service, and forwards the caller's Bearer token as gRPC metadata. It contains no business or authentication logic itself.
- Services communicate with each other over gRPC directly (e.g. `enrollment-service` calls `course-service` and `payment-service`) and via **NATS** for asynchronous/event-driven communication (e.g. lesson, progress, and notification events).
- Shared infrastructure includes **PostgreSQL** (one logical database per service), **Redis** (caching/sessions), and **MinIO** (S3-compatible object storage for media/files).

```
Frontend (React) ──HTTP/JSON──▶ API Gateway ──gRPC──▶ [ auth, user, course, enrollment,
                                                          lesson, assignment, grading,
                                                          notification, progress, payment,
                                                          messaging, media, review,
                                                          submission, quiz, certificate ]
                                                                │
                                                      PostgreSQL / Redis / MinIO / NATS
```

## Tech Stack

**Backend**
- Go 1.25
- gRPC + Protocol Buffers
- PostgreSQL 16
- Redis 7 (caching / sessions)
- MinIO (S3-compatible media storage)
- NATS (event messaging)
- JWT-based authentication
- Docker / Docker Compose

**Frontend**
- React 19 + Vite
- React Router
- TanStack Query (React Query)
- Axios
- Tailwind CSS
- ESLint, Playwright (e2e tests)

## Project Structure

```
tutofy/
├── api-gateway/          # HTTP/JSON ⇄ gRPC translation layer, single entry point (port 8080)
│   ├── cmd/               # main.go entrypoint
│   ├── internal/
│   │   ├── config/
│   │   ├── handler/       # one file per domain (auth, course, lesson, payment, ...)
│   │   ├── middleware/
│   │   └── proxy/
│   └── Dockerfile
│
├── services/             # Independent Go microservices (one folder per domain)
│   ├── auth-service/
│   ├── user-service/
│   ├── course-service/
│   ├── enrollment-service/
│   ├── lesson-service/
│   ├── assignment-service/
│   ├── grading-service/
│   ├── notification-service/
│   ├── progress-service/
│   ├── payment-service/
│   ├── messaging-service/
│   ├── media-service/
│   ├── review-service/
│   ├── submission-service/
│   ├── quiz-service/
│   ├── certificate-service/
│   ├── docker-compose.yml # Orchestrates all services + infrastructure
│   └── init-db.sql        # Creates one database per service on Postgres startup
│
└── frontend/             # React + Vite single-page application
    └── src/
        ├── api/            # Axios wrappers per domain, calling the API gateway
        ├── components/     # Shared UI (ui/, layout/) and route guards
        ├── contexts/        # AuthContext
        ├── pages/
        │   ├── public/     # Landing page, marketplace, tutor profiles
        │   ├── auth/       # Login, registration, email verification
        │   ├── student/    # Student dashboard, courses, assignments, quizzes, schedule...
        │   ├── tutor/      # Tutor dashboard, course management, grading, students...
        │   └── admin/      # Admin dashboard, user/course/payment management
        └── router/
```

Each individual service (and the api-gateway) typically follows this internal layout:

```
<service>/
├── cmd/            # main.go entrypoint
├── internal/
│   ├── config/      # env-based configuration
│   ├── handler/     # gRPC handlers
│   ├── middleware/
│   ├── model/       # domain models
│   ├── repository/  # database access layer
│   └── service/     # business logic
├── proto/           # .proto definitions + generated Go code
├── migrations/       # SQL migrations
├── schema.sql        # database schema
├── Dockerfile
└── README.md
```

## Services

| Service | Port | Responsibility |
|---|---|---|
| `api-gateway` | 8080 | HTTP/JSON entry point for the frontend; routes requests to backend services over gRPC |
| `auth-service` | 50051 | Registration, login, JWT issuance and validation |
| `user-service` | 50052 | User profiles (student/tutor/admin/parent) |
| `course-service` | 50053 | Course catalog and management |
| `enrollment-service` | 50054 | Student enrollment into courses |
| `lesson-service` | 50055 | Lessons and scheduling (with Google Calendar integration) |
| `grading-service` | 50056 | Grading of submissions |
| `notification-service` | 50057 | Email and in-app notifications, scheduled reminders |
| `progress-service` | 50058 | Student progress tracking per course |
| `assignment-service` | 50059 | Assignment definitions |
| `messaging-service` | 50060 | Direct messaging between users |
| `payment-service` | 50061 | Payments for course enrollment |
| `media-service` | 50062 | File/media upload and storage via MinIO/S3 |
| `submission-service` | 50063 | Student assignment submissions |
| `quiz-service` | 50064 | Quizzes and quiz attempts |
| `review-service` | 50065 | Course/tutor reviews |
| `certificate-service` | 50066 | Course completion certificates |

Each service has its own `README.md` with its specific gRPC endpoints and environment variables.

## Getting Started

### Prerequisites

- [Go](https://go.dev/dl/) 1.25+
- [Node.js](https://nodejs.org/) (for the frontend, React 19 / Vite 8)
- [Docker](https://www.docker.com/) and Docker Compose

### Running with Docker Compose

The easiest way to spin up the entire backend (all services + PostgreSQL, Redis, MinIO, and NATS) is via Docker Compose:

```bash
cd tutofy/services
docker compose up --build
```

This will start:
- **PostgreSQL** on `5433` (with a database created per service via `init-db.sql`)
- **Redis** on `6379`
- **MinIO** on `9000` (API) / `9001` (console) with a `tutofy-media` bucket created automatically
- **NATS** on `4222`
- All 16 microservices
- The **API Gateway** on `8080`

To start a single service (with its dependencies):

```bash
docker compose up auth-service
```

> **Note:** The default credentials and secrets in `docker-compose.yml` (Postgres password, MinIO keys, JWT secret) are development-only placeholders. Replace them for any non-local environment.

### Running Services Locally (without Docker)

Each service can be run directly with Go, pointing at its own database and any dependent services. For example, to run `auth-service` locally:

```bash
cd tutofy/services/auth-service
DB_URL=postgres://user:pass@localhost/auth?sslmode=disable \
JWT_SECRET=mysecret \
go run ./cmd
```

See each service's own `README.md` for its required environment variables.

### Running the Frontend

```bash
cd tutofy/frontend
npm install
npm run dev
```

This starts the Vite dev server (default `http://localhost:5173`), which talks to the API gateway at `http://localhost:8080` (configurable in `src/api/client.js`).

Other available scripts:

```bash
npm run build     # Production build
npm run preview   # Preview the production build
npm run lint      # Run ESLint
```

## API Gateway

The API gateway is the only service the frontend talks to. It extracts the `Authorization: Bearer <token>` header and forwards it as gRPC metadata to downstream services — it does not itself implement authentication logic.

Example routes:

| Method | Path | Service |
|---|---|---|
| POST | `/auth/register` | auth-service |
| POST | `/auth/login` | auth-service |
| GET/PUT/DELETE | `/users/{id}` | user-service |
| POST/GET | `/courses` | course-service |
| GET/PUT/DELETE | `/courses/{id}` | course-service |
| POST | `/enrollments` | enrollment-service |
| GET | `/users/{id}/enrollments` | enrollment-service |
| POST/GET | `/lessons` | lesson-service |
| POST/GET | `/assignments` | assignment-service |
| POST | `/grades` | grading-service |
| GET | `/notifications` | notification-service |
| GET | `/progress/{student_id}/{course_id}` | progress-service |
| POST/GET | `/payments` | payment-service |
| POST/GET | `/messages` | messaging-service |
| GET/DELETE | `/media/{id}` | media-service |

See [`tutofy/api-gateway/README.md`](tutofy/api-gateway/README.md) for the full route table and its own environment variables.

## Environment Variables

Common variables used across services (see each service's README for its full list):

| Variable | Description |
|---|---|
| `DB_URL` | PostgreSQL connection string for that service's database |
| `PORT` | gRPC (or HTTP, for the gateway) port the service listens on |
| `REDIS_ADDR` | Redis address, used for caching/sessions |
| `NATS_ADDR` | NATS server address, used for async events |
| `JWT_SECRET` | Secret used by `auth-service` to sign/verify JWTs |
| `*_SERVICE_ADDR` | Address of a dependent service, used for inter-service gRPC calls |
| `SMTP_*` | SMTP configuration for transactional email (auth, notifications) |
| `S3_*` | MinIO/S3 configuration for media storage |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` | Google OAuth, used for Google sign-in and lesson-service's Google Calendar integration |

## Roles

The platform supports four user roles, enforced at the auth/user layer and reflected in the frontend's route structure (`pages/student`, `pages/tutor`, `pages/admin`, `pages/public`):

- **Student** — browses the marketplace, enrolls in courses, attends lessons, submits assignments/quizzes, messages tutors, tracks progress, and earns certificates.
- **Tutor** — creates and manages courses, schedules lessons, grades submissions, and communicates with students.
- **Admin** — manages users, courses, tutor applications, and payments platform-wide.
- **Parent** — a supported account role in `auth-service`, intended for monitoring a student's activity.

---

*This is a diploma project developed at Astana IT University (AITU).*
