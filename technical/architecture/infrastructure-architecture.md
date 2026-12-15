# Pellora – Infrastructure Architecture

## 1. Introduction

This document describes the infrastructure architecture required to develop, deploy, operate and maintain Pellora.

Pellora uses separate repositories and independently deployable applications for the backend, web frontend and mobile application.

The infrastructure is designed to support local development, testing, staging and production environments.

## 2. Infrastructure Overview

Pellora infrastructure consists of the following components:

| Component | Technology | Purpose |
|---|---|---|
| Backend | Python, Django, DRF | Application APIs |
| Database | PostgreSQL | Persistent data storage |
| Frontend | Angular | Web application |
| Mobile | Flutter | Android and iOS applications |
| Web Hosting | Static hosting | Angular deployment |
| Backend Hosting | Python application hosting | Django deployment |
| Database Hosting | Managed PostgreSQL | Production database |
| Containerization | Docker | Consistent development environment |
| CI/CD | GitHub Actions | Automated testing and deployment |
| Version Control | GitHub | Source code management |
| Monitoring | Error tracking and logs | Application monitoring |

## 3. Infrastructure Architecture Diagram

```mermaid
flowchart TB
    USERS["Customers, Providers and Admins"]

    subgraph CLIENTS["Client Applications"]
        WEB["Angular Web Application"]
        ANDROID["Flutter Android App"]
        IOS["Flutter iOS App"]
    end

    subgraph HOSTING["Application Hosting"]
        FRONT_HOST["Frontend Hosting"]
        BACK_HOST["Backend Hosting"]
    end

    subgraph BACKEND["Backend Services"]
        DJANGO["Django REST API"]
        WORKER["Background Worker (Future)"]
    end

    subgraph DATA["Data Infrastructure"]
        DB[("PostgreSQL")]
        CACHE[("Redis - Future")]
    end

    subgraph EXTERNAL["External Services"]
        EMAIL["Email Provider"]
        PUSH["Push Notifications"]
        PAYMENT["Payment Gateway - Future"]
    end

    USERS --> WEB
    USERS --> ANDROID
    USERS --> IOS

    WEB --> FRONT_HOST
    ANDROID --> DJANGO
    IOS --> DJANGO

    FRONT_HOST --> DJANGO
    DJANGO --> DB
    DJANGO --> EMAIL
    DJANGO --> PUSH
    DJANGO --> PAYMENT

    WORKER --> DB
    WORKER --> CACHE
```

## 4. Repository Infrastructure

Pellora maintains four independent GitHub repositories.

| Repository | Infrastructure Responsibility |
|---|---|
| `pellora-back` | Django backend deployment |
| `pellora-front` | Angular frontend deployment |
| `pellora-app` | Flutter application builds |
| `pellora-docs` | Documentation management |

Each repository maintains its own source code, configuration and CI/CD workflow.

Shared architecture and technical standards are documented in `pellora-docs`.

## 5. Environment Architecture

Pellora uses three primary environments.

### 5.1 Development Environment

Purpose:

- Local development.
- Feature implementation.
- Debugging.
- Unit testing.
- API integration testing.

Typical configuration:

| Component | Development Setup |
|---|---|
| Backend | Django development server |
| Frontend | Angular development server |
| Mobile | Flutter development tools |
| Database | PostgreSQL using Docker |
| API | Local REST API |
| Debugging | Enabled |

Development services must use test data rather than production customer data.

### 5.2 Staging Environment

Purpose:

- Pre-production testing.
- Integration testing.
- User acceptance testing.
- Deployment verification.
- Performance checks.

Typical configuration:

| Component | Staging Setup |
|---|---|
| Backend | Hosted Django application |
| Frontend | Hosted Angular application |
| Database | Separate PostgreSQL database |
| Mobile | Internal testing builds |
| Debugging | Disabled or restricted |

Staging must remain separate from production.

### 5.3 Production Environment

Purpose:

- Live customer bookings.
- Provider operations.
- Administrative operations.
- Real application data.

Production requirements:

- HTTPS enabled.
- Debug mode disabled.
- Secure environment variables.
- Restricted database access.
- Database backups.
- Error monitoring.
- Application logging.
- Reliable deployment process.

Production data must never be used casually in development or testing.

## 6. Backend Infrastructure

### 6.1 Backend Technology

- Python.
- Django.
- Django REST Framework.
- Gunicorn or another suitable production WSGI server.
- PostgreSQL.
- Django migrations.

### 6.2 Backend Deployment

The Django application is deployed as an independent backend service.

Production architecture:

```text
Internet
   |
   v
HTTPS / Reverse Proxy
   |
   v
Django Application Server
   |
   +---- Django REST Framework
   |
   +---- PostgreSQL
   |
   +---- Email Service
   |
   +---- Push Notification Service
```

The development server (`runserver`) must not be used for production hosting.

### 6.3 Backend Requirements

- Production-grade application server.
- Environment-based configuration.
- Database connection configuration.
- Static file handling.
- Database migrations.
- Logging.
- Health checks.
- Secure secret management.

## 7. Frontend Infrastructure

### 7.1 Frontend Technology

- Angular.
- TypeScript.
- Angular CLI.
- Node.js and npm.
- Angular production build.

### 7.2 Frontend Deployment

Angular generates static production assets.

These assets can be deployed to static web hosting or served through a web server or CDN.

Deployment flow:

```text
Angular Source Code
       |
       v
npm install
       |
       v
npm run build
       |
       v
Production Build
       |
       v
Static Web Hosting
       |
       v
Customer / Provider Browser
```

The frontend communicates with the Django backend using the configured API base URL.

### 7.3 Frontend Requirements

- Production build optimization.
- Environment-specific API URLs.
- HTTPS.
- SPA route fallback configuration.
- Static asset caching.
- Error monitoring.

## 8. Mobile Infrastructure

### 8.1 Mobile Technology

- Flutter.
- Dart.
- Android SDK.
- Xcode for iOS builds.
- Flutter build tools.

### 8.2 Mobile Build and Distribution

Android:

```bash
flutter build apk --release
```

For Play Store distribution:

```bash
flutter build appbundle --release
```

iOS:

```bash
flutter build ipa --release
```

iOS builds require macOS and the appropriate Apple development configuration.

### 8.3 Mobile Distribution

| Platform | Distribution |
|---|---|
| Android | Google Play Store or internal APK distribution |
| iOS | Apple App Store or TestFlight |

The mobile application uses the same production API as the Angular application.

## 9. Database Infrastructure

### 9.1 Database Technology

PostgreSQL is the primary database.

### 9.2 Development Database

Use Docker Compose for local PostgreSQL development.

Example configuration:

```yaml
services:
  db:
    image: postgres:16
    container_name: pellora-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: pellora
      POSTGRES_USER: pellora
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Use a local `.env` file for the database password.

Never commit actual database credentials.

### 9.3 Production Database

Production PostgreSQL should use:

- Restricted network access.
- Strong authentication.
- Automated backups.
- Monitoring.
- Appropriate storage capacity.
- Tested recovery procedures.

The backend should be the only application component with direct database access.

## 10. Containerization

Docker provides consistent development and deployment environments.

Initial containerization priorities:

1. PostgreSQL database.
2. Django backend.
3. Optional Angular development container.
4. Background workers when introduced.

Docker Compose should be used for local multi-service development.

Production containers can be introduced according to hosting requirements.

## 11. CI/CD Infrastructure

GitHub Actions is used to automate testing and build processes.

Each repository maintains an independent CI/CD workflow.

### Backend Pipeline

```text
Code Push / Pull Request
          |
          v
GitHub Actions
          |
          v
Install Python Dependencies
          |
          v
Ruff Linting
          |
          v
Pytest
          |
          v
Build / Deployment Checks
          |
          v
Deployment (Configured Environment)
```

### Frontend Pipeline

```text
Code Push / Pull Request
          |
          v
GitHub Actions
          |
          v
Install npm Dependencies
          |
          v
Lint
          |
          v
Run Tests
          |
          v
Angular Production Build
          |
          v
Deployment (Configured Environment)
```

### Mobile Pipeline

```text
Code Push / Pull Request
          |
          v
GitHub Actions
          |
          v
Install Flutter SDK
          |
          v
Resolve Dependencies
          |
          v
Dart Analyze
          |
          v
Flutter Tests
          |
          v
Build Android Artifact
```

iOS builds require an appropriate macOS runner.

## 12. External Service Infrastructure

Pellora may use external services for additional functionality.

| Service | Purpose | Priority |
|---|---|---|
| Email Provider | Booking confirmations and reminders | Initial |
| Firebase Cloud Messaging | Mobile push notifications | Later |
| Web Push | Browser notifications | Later |
| WhatsApp | Manual communication links | Initial |
| Maps Provider | Location and distance calculations | Later |
| Payment Gateway | Online payments | Later |
| Error Monitoring | Application error tracking | Recommended |

External services must be accessed through backend integrations whenever practical.

## 13. Monitoring and Logging

Production infrastructure must provide visibility into application health.

Monitoring requirements:

- Backend application errors.
- Frontend runtime errors.
- API response failures.
- Database connectivity.
- Booking operation failures.
- Background job failures.
- Deployment failures.
- Service availability.

Sensitive information such as passwords, access tokens and complete payment details must never be written to logs.

## 14. Backup and Recovery

Database backups are essential because Pellora stores customer accounts, business information and appointment records.

Backup requirements:

1. Configure automated PostgreSQL backups.
2. Define backup retention periods.
3. Store backups separately from the primary database.
4. Restrict backup access.
5. Test database restoration.
6. Document recovery procedures.

A backup is not considered reliable until its restoration has been tested.

## 15. Infrastructure Security

Infrastructure security requirements:

- HTTPS for all production application traffic.
- Secure environment variables.
- Restricted database network access.
- Strong database credentials.
- Updated dependencies.
- Protected GitHub repository settings.
- Restricted production deployment permissions.
- Secure backup storage.
- Regular security reviews.

## 16. Scalability Strategy

The initial infrastructure should prioritize simplicity and cost efficiency.

Future improvements may include:

| Technology | Purpose |
|---|---|
| Redis | Caching and shared application state |
| Celery | Background task processing |
| CDN | Faster static asset delivery |
| Load Balancer | Distribute backend traffic |
| Database Read Replicas | Improve read scalability |
| Object Storage | Store images and documents |
| Centralized Logging | Aggregate application logs |

These services should be introduced when traffic and operational requirements justify them.

## 17. Deployment Strategy

Initial deployment should follow this sequence:

1. Configure production PostgreSQL.
2. Deploy Django backend.
3. Configure backend environment variables.
4. Run database migrations.
5. Verify API health.
6. Build Angular frontend.
7. Deploy Angular frontend.
8. Configure frontend API URL.
9. Verify frontend-backend communication.
10. Configure monitoring and backups.
11. Prepare Flutter release builds when the mobile application is ready.

All deployments must pass the relevant CI checks.

## 18. Infrastructure Decisions

| ID | Decision | Status |
|---|---|---|
| INF-001 | Use separate repositories for applications | Accepted |
| INF-002 | Use PostgreSQL as the primary database | Accepted |
| INF-003 | Use Docker for local database development | Accepted |
| INF-004 | Use GitHub Actions for CI/CD | Accepted |
| INF-005 | Deploy Angular independently | Proposed |
| INF-006 | Deploy Django independently | Proposed |
| INF-007 | Use managed PostgreSQL for production | Proposed |
| INF-008 | Introduce Redis and Celery when required | Planned |

Detailed infrastructure decisions should be maintained in the project decision records.

## 19. Related Documentation

| Document | Purpose |
|---|---|
| `system-architecture.md` | Overall system architecture |
| `application-architecture.md` | Application-level architecture |
| `../devops/docker-setup.md` | Docker configuration |
| `../devops/environment-configuration.md` | Environment variables |
| `../devops/ci-cd.md` | CI/CD configuration |
| `../devops/deployment.md` | Deployment procedures |
| `../devops/monitoring.md` | Monitoring and logging |
| `../database/backup-and-recovery.md` | Database backup procedures |

---

**Project:** Pellora  
**Infrastructure:** Cloud-based application infrastructure  
**Backend:** Python, Django, Django REST Framework  
**Database:** PostgreSQL  
**Frontend:** Angular, TypeScript  
**Mobile:** Flutter, Dart  
**Containerization:** Docker  
**CI/CD:** GitHub Actions