# Pellora – Technical Documentation

## 1. Introduction

This directory contains the technical documentation for **Pellora**, an online booking platform for beauty, grooming and wellness services.

It documents the application's architecture, technology stack, backend, frontend, mobile application, database, APIs, security, infrastructure and development standards.

The purpose of this documentation is to maintain a clear technical reference throughout the development and maintenance of Pellora.

## 2. Technology Stack

Pellora follows a client-server architecture with a centralized backend API.

| Layer | Technology |
|---|---|
| Backend Language | Python |
| Backend Framework | Django |
| REST API Framework | Django REST Framework |
| Database | PostgreSQL |
| Web Frontend | Angular |
| Frontend Language | TypeScript |
| Mobile Framework | Flutter |
| Mobile Language | Dart |
| Authentication | JWT |
| API Documentation | OpenAPI / Swagger |
| Backend Testing | Pytest / pytest-django |
| Frontend Testing | Angular testing tools |
| Mobile Testing | Flutter Test |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Version Control | Git / GitHub |

## 3. Application Architecture

Pellora consists of three primary applications:

### 3.1 Backend – `pellora-back`

The backend is responsible for:

- User authentication and authorization.
- Customer and provider management.
- Business and staff management.
- Service categories and service management.
- Booking creation and management.
- Availability and scheduling.
- Payment integration (future).
- Notifications and reminders.
- Reviews and ratings.
- Administrative operations.

**Technology:** Python, Django, Django REST Framework and PostgreSQL.

### 3.2 Web Frontend – `pellora-front`

The web application provides interfaces for:

- Customers.
- Service providers.
- Provider staff.
- Administrators.

Responsibilities include:

- Displaying business profiles and services.
- Searching and discovering providers.
- Managing the booking process.
- Displaying available appointment slots.
- Managing customer and provider accounts.
- Managing provider dashboards.
- Communicating with the backend through REST APIs.

**Technology:** Angular and TypeScript.

### 3.3 Mobile Application – `pellora-app`

The mobile application will provide a mobile experience for Pellora customers and service providers.

Responsibilities include:

- Customer registration and authentication.
- Discovering beauty and wellness services.
- Booking appointments.
- Managing appointments.
- Provider dashboard functionality.
- Push notifications.
- Profile management.

**Technology:** Flutter and Dart.

The mobile application will be developed after the initial web application pilot.

## 4. Documentation Structure

| Directory | Description |
|---|---|
| `architecture/` | Overall system and application architecture |
| `backend/` | Django and Django REST Framework documentation |
| `frontend/` | Angular and TypeScript documentation |
| `mobile/` | Flutter and Dart documentation |
| `database/` | PostgreSQL database documentation |
| `api/` | REST API specifications and endpoint documentation |
| `security/` | Authentication, authorization and security |
| `devops/` | Docker, deployment, CI/CD and infrastructure |
| `standards/` | Coding standards and development conventions |

## 5. Architecture Principles

Pellora follows these architectural principles:

1. **Centralized Backend:** All business logic is implemented in the Django backend.
2. **API-First Development:** Angular and Flutter communicate with the backend through REST APIs.
3. **Single Source of Truth:** PostgreSQL is the primary application database.
4. **Separation of Concerns:** Backend, frontend and mobile applications have independent responsibilities.
5. **Security by Design:** Authentication, authorization and data validation are enforced on the backend.
6. **Scalability:** The architecture should support future business growth and additional services.
7. **Maintainability:** Applications follow consistent project structures and coding standards.
8. **Mobile Compatibility:** Backend APIs are designed to support both web and mobile clients.

## 6. Development Repositories

Pellora uses four separate GitHub repositories.

| Repository | Responsibility |
|---|---|
| `pellora-back` | Django backend and REST APIs |
| `pellora-front` | Angular web application |
| `pellora-app` | Flutter mobile application |
| `pellora-docs` | Project and technical documentation |

## 7. Development Approach

Development will follow these stages:

1. Project architecture and database design.
2. Backend project setup and configuration.
3. Authentication and account management.
4. Business, staff and service management.
5. Booking and availability engine.
6. Angular frontend development.
7. Backend and frontend integration.
8. Testing and quality assurance.
9. Initial web application pilot.
10. Flutter mobile application development.
11. Production deployment and monitoring.

## 8. Documentation Maintenance

All technical documentation must be maintained alongside the development process.

Guidelines:

- Update documentation whenever architecture changes.
- Document important technical decisions.
- Keep API documentation synchronized with backend implementations.
- Update database documentation when models or relationships change.
- Document environment variables without exposing actual secrets.
- Maintain consistent naming conventions.
- Keep obsolete documentation updated or remove it when no longer relevant.

## 9. Related Documentation

Refer to the following documentation directories:

- `architecture/` – System architecture.
- `backend/` – Backend development.
- `frontend/` – Web frontend development.
- `mobile/` – Mobile application development.
- `database/` – Database design.
- `api/` – API documentation.
- `security/` – Application security.
- `devops/` – Deployment and infrastructure.
- `standards/` – Development standards.

---

**Project:** Pellora  
**Documentation:** Technical Documentation  
**Backend:** Python, Django, Django REST Framework  
**Database:** PostgreSQL  
**Frontend:** Angular, TypeScript  
**Mobile:** Flutter, Dart