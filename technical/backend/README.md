# Pellora – Backend Documentation

## 1. Introduction

This directory contains the technical documentation for the Pellora backend application.

The backend is responsible for handling application business logic, authentication, authorization, database operations, booking management, availability calculations and REST API communication.

Pellora uses a centralized backend architecture in which both the Angular web application and Flutter mobile application communicate with the same backend.

## 2. Backend Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django | Backend web framework |
| Django REST Framework | REST API development |
| PostgreSQL | Relational database |
| Django ORM | Database operations |
| Simple JWT | JWT authentication |
| django-environ | Environment configuration |
| django-cors-headers | CORS configuration |
| drf-spectacular | OpenAPI documentation |
| pytest | Automated testing |
| pytest-django | Django testing integration |
| Ruff | Python linting and formatting |
| Docker | Development environment |

## 3. Backend Repository

**Repository:** `pellora-back`

The backend repository contains:

- Django project configuration.
- Django applications.
- Database models.
- REST API endpoints.
- Serializers.
- Business services.
- Authentication and permissions.
- Background tasks.
- Automated tests.
- Deployment configuration.

## 4. Backend Architecture

Pellora follows a modular layered architecture.

The backend separates responsibilities into:

1. API Layer.
2. Serializer Layer.
3. Service Layer.
4. Model Layer.
5. Database Layer.

### Architecture Diagram

```mermaid
flowchart TB
    CLIENT["Angular / Flutter"]

    API["Django REST Framework<br/>Views and ViewSets"]

    SERIALIZER["Serializers<br/>Validation and Transformation"]

    SERVICE["Service Layer<br/>Business Logic"]

    MODEL["Django Models<br/>ORM"]

    DB[("PostgreSQL")]

    CLIENT --> API
    API --> SERIALIZER
    SERIALIZER --> SERVICE
    SERVICE --> MODEL
    MODEL --> DB
```

## 5. Backend Django Applications

The backend is divided into independent Django applications.

| Application | Responsibility |
|---|---|
| `accounts` | Users, authentication and roles |
| `businesses` | Business profiles, providers and staff |
| `catalog` | Service categories and services |
| `bookings` | Booking lifecycle management |
| `availability` | Working hours, time off and available slots |
| `notifications` | Email, push and reminder management |
| `reviews` | Customer reviews and ratings |
| `payments` | Payment processing (future) |

Each application should maintain clear boundaries and avoid unnecessary dependencies on other applications.

## 6. Backend Directory Structure

Proposed project structure:

```text
pellora-back/
│
├── config/
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── development.py
│   │   ├── production.py
│   │   └── test.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── apps/
│   ├── accounts/
│   ├── businesses/
│   ├── catalog/
│   ├── bookings/
│   ├── availability/
│   ├── notifications/
│   ├── reviews/
│   └── payments/
│
├── common/
│   ├── permissions/
│   ├── exceptions/
│   ├── pagination/
│   └── utilities/
│
├── tests/
│
├── static/
├── media/
│
├── manage.py
├── requirements.txt
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
└── README.md
```

The structure may evolve as the application grows.

## 7. Backend API Standards

All REST API endpoints must follow consistent conventions.

| Convention | Standard |
|---|---|
| API Base Path | `/api/v1/` |
| Communication | HTTPS |
| Request Format | JSON |
| Response Format | JSON |
| Authentication | JWT |
| API Documentation | OpenAPI / Swagger |
| Resource Naming | Plural nouns |
| Versioning | URL-based versioning |

Example:

```text
GET    /api/v1/businesses/
GET    /api/v1/businesses/{id}/
POST   /api/v1/bookings/
GET    /api/v1/bookings/{id}/
PATCH  /api/v1/bookings/{id}/
```

## 8. Authentication and Authorization

Pellora uses JWT authentication.

The backend manages:

- User registration.
- User login.
- Token generation.
- Token refresh.
- Token validation.
- User roles.
- API permissions.
- Account activation and deactivation.

Supported roles:

| Role | Responsibility |
|---|---|
| Customer | Book and manage appointments |
| Staff | Manage assigned appointments |
| Provider Owner | Manage business operations |
| Admin | Manage the platform |

Authorization must be enforced by the backend.

## 9. Database Integration

PostgreSQL is the primary database.

Django ORM is used for database operations.

Database responsibilities include:

- User account storage.
- Business information.
- Service catalog.
- Staff availability.
- Time-off records.
- Booking records.
- Booking history.
- Reviews.
- Notifications.

Use Django migrations to manage database schema changes.

Important database constraints must be enforced at the database level whenever possible.

## 10. Booking and Availability

The backend owns all booking and availability rules.

Core responsibilities:

- Calculate available appointment slots.
- Validate selected services.
- Calculate appointment duration.
- Consider staff working hours.
- Consider breaks and time off.
- Consider existing bookings.
- Account for applicable buffers and travel time.
- Prevent overlapping appointments.
- Manage booking status transitions.

PostgreSQL exclusion constraints should be used to prevent overlapping active bookings for the same staff member.

## 11. Notifications

The backend manages notification generation and delivery.

Supported channels:

| Channel | Purpose |
|---|---|
| Email | Booking confirmations and reminders |
| Web Push | Browser notifications |
| Mobile Push | Flutter application notifications |
| WhatsApp Link | Manual customer communication |

Automatic reminders should be processed using scheduled background jobs.

A background task system such as Celery may be introduced when required.

## 12. Environment Configuration

The backend must use environment variables for configuration.

Example variables:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Django secret key |
| `DEBUG` | Debug configuration |
| `ALLOWED_HOSTS` | Allowed host names |
| `DATABASE_URL` | PostgreSQL connection |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins |
| `JWT_ACCESS_MINUTES` | Access token lifetime |
| `JWT_REFRESH_DAYS` | Refresh token lifetime |
| `EMAIL_HOST` | Email server |
| `EMAIL_PORT` | Email server port |
| `EMAIL_HOST_USER` | Email account |
| `EMAIL_HOST_PASSWORD` | Email credentials |
| `DEFAULT_FROM_EMAIL` | Sender email |
| `SENTRY_DSN` | Optional error monitoring |

Never commit actual secrets.

## 13. Backend Testing

Backend testing uses:

- pytest.
- pytest-django.
- Django test utilities.

Testing priorities:

1. Model tests.
2. Serializer validation tests.
3. Service-layer tests.
4. API endpoint tests.
5. Authentication tests.
6. Permission tests.
7. Booking lifecycle tests.
8. Availability tests.
9. Concurrent booking tests.
10. Database constraint tests.

Booking and availability functionality must receive special testing attention.

## 14. Code Quality

Backend code must follow consistent development standards.

Tools:

| Tool | Purpose |
|---|---|
| Ruff | Linting |
| Ruff Formatter | Code formatting |
| pytest | Automated tests |
| Type Hints | Code clarity |
| Pre-commit | Local quality checks |

Guidelines:

- Follow PEP 8.
- Use meaningful variable and function names.
- Keep views lightweight.
- Move complex business operations into service functions.
- Validate all incoming data.
- Avoid duplicated business logic.
- Write automated tests for important operations.

## 15. Backend Development Workflow

Recommended development sequence:

1. Configure Django project.
2. Configure PostgreSQL.
3. Create the custom user model.
4. Implement authentication.
5. Implement user roles and permissions.
6. Develop business management.
7. Develop service catalog.
8. Develop staff management.
9. Implement availability management.
10. Implement booking management.
11. Implement notifications.
12. Implement reviews.
13. Integrate APIs with Angular.
14. Add automated tests.
15. Configure production deployment.

## 16. Related Backend Documentation

| File | Description |
|---|---|
| `django-setup.md` | Django installation and initial setup |
| `project-structure.md` | Detailed backend directory structure |
| `database-design.md` | Backend database models |
| `api-design.md` | REST API conventions |
| `authentication.md` | Authentication implementation |
| `authorization.md` | Roles and permissions |
| `booking-engine.md` | Booking lifecycle and business rules |
| `availability-engine.md` | Availability calculations |
| `notification-system.md` | Notification implementation |
| `testing.md` | Backend testing strategy |

---

**Project:** Pellora  
**Repository:** `pellora-back`  
**Language:** Python  
**Framework:** Django  
**API Framework:** Django REST Framework  
**Database:** PostgreSQL  
**Authentication:** JWT