# Backend Project Structure

## 1. Overview

The Pellora backend uses a modular Django architecture.

Each business domain is implemented as an independent Django application. Shared functionality is maintained in common modules.

The architecture aims to provide:

- Clear separation of responsibilities.
- Reusable business logic.
- Maintainable application modules.
- Consistent API development.
- Easier testing.
- Scalability as the platform grows.

---

## 2. Root Directory Structure

Recommended structure for `pellora-back`:

```text
pellora-back/
│
├── config/
│   ├── __init__.py
│   │
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── development.py
│   │   ├── production.py
│   │   └── testing.py
│   │
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── apps/
│   ├── __init__.py
│   │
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
│   ├── __init__.py
│   ├── exceptions.py
│   ├── permissions.py
│   ├── pagination.py
│   ├── response.py
│   ├── validators.py
│   ├── constants.py
│   └── utils.py
│
├── tests/
│   ├── conftest.py
│   ├── factories/
│   └── integration/
│
├── scripts/
│
├── docs/
│
├── .env.example
├── .gitignore
├── .dockerignore
├── Dockerfile
├── docker-compose.yml
├── manage.py
├── pytest.ini
├── requirements.txt
└── README.md
```

Some directories, such as payments, can be introduced when their functionality is scheduled for development.

---

## 3. Configuration Directory

Path:

```text
config/
```

The `config` package contains Django project configuration.

### Files

| File | Responsibility |
|---|---|
| `settings/base.py` | Shared Django settings |
| `settings/development.py` | Local development settings |
| `settings/production.py` | Production settings |
| `settings/testing.py` | Test settings |
| `urls.py` | Root API URL configuration |
| `asgi.py` | ASGI application entry point |
| `wsgi.py` | WSGI application entry point |

### Guidelines

- Keep environment-specific settings separate.
- Read credentials from environment variables.
- Avoid putting business logic in configuration files.
- Keep shared settings in `base.py`.

---

## 4. Apps Directory

Path:

```text
apps/
```

The `apps` directory contains Pellora's business modules.

Each application should represent a clear business responsibility.

### 4.1 Accounts

Path:

```text
apps/accounts/
```

Responsible for user identity and authentication.

Features:

- User registration.
- Login and logout.
- JWT authentication.
- User profile.
- Password management.
- Account status.
- Role and permission management.

### 4.2 Businesses

Path:

```text
apps/businesses/
```

Responsible for provider and business management.

Features:

- Business registration.
- Business profiles.
- Business locations.
- Provider information.
- Staff management.
- Business operating details.
- Business verification.

### 4.3 Catalog

Path:

```text
apps/catalog/
```

Responsible for services and service categories.

Features:

- Service categories.
- Service listings.
- Service descriptions.
- Service pricing.
- Service duration.
- Service availability settings.
- Provider-specific services.

### 4.4 Bookings

Path:

```text
apps/bookings/
```

Responsible for customer bookings.

Features:

- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Booking completion.
- Booking history.
- Booking status management.
- Booking conflict prevention.
- Booking location details.

Supported booking statuses:

```text
requested
confirmed
completed
cancelled
no_show
```

Supported service locations:

```text
at_provider
at_customer_home
at_event_venue
```

### 4.5 Availability

Path:

```text
apps/availability/
```

Responsible for scheduling and provider availability.

Features:

- Working hours.
- Staff schedules.
- Break times.
- Holidays.
- Time off.
- Available time slots.
- Schedule exceptions.

Availability calculations must account for existing active bookings and service duration.

### 4.6 Notifications

Path:

```text
apps/notifications/
```

Responsible for customer and provider notifications.

Features:

- Email notifications.
- Booking confirmations.
- Booking cancellation notifications.
- Booking reminders.
- Provider notifications.
- Notification history.
- Notification delivery status.

External notification providers should be integrated through service classes rather than directly inside API views.

### 4.7 Reviews

Path:

```text
apps/reviews/
```

Responsible for customer feedback.

Features:

- Service reviews.
- Provider ratings.
- Review submission.
- Review moderation.
- Review visibility.
- Rating calculations.

Only eligible customers should be able to submit reviews for completed bookings.

### 4.8 Payments

Path:

```text
apps/payments/
```

Reserved for future payment functionality.

Potential features:

- Payment initiation.
- Payment status.
- Refund management.
- Transaction history.
- Payment provider integration.
- Payment webhook processing.

Implement this application when payment functionality enters the development roadmap.

---

## 5. Standard Django Application Structure

Each Django application should follow a consistent structure where appropriate.

Example using the bookings application:

```text
apps/bookings/
│
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── tests.py
├── migrations/
│
├── serializers/
│   ├── __init__.py
│   ├── booking_serializer.py
│   └── booking_status_serializer.py
│
├── views/
│   ├── __init__.py
│   ├── booking_view.py
│   └── booking_history_view.py
│
├── services/
│   ├── __init__.py
│   ├── booking_service.py
│   └── booking_cancellation_service.py
│
├── selectors/
│   ├── __init__.py
│   └── booking_selector.py
│
├── permissions.py
├── urls.py
├── filters.py
└── constants.py
```

Not every application needs every directory.

Create additional modules only when they provide a clear separation of responsibility.

### File Responsibilities

| File or Directory | Responsibility |
|---|---|
| `models.py` | Database models and relationships |
| `serializers/` | Request validation and response serialization |
| `views/` | HTTP request handling |
| `services/` | Business operations and workflows |
| `selectors/` | Reusable database read queries |
| `permissions.py` | Application-specific access control |
| `urls.py` | Application API routes |
| `filters.py` | Query filtering |
| `constants.py` | Application-specific constants |
| `migrations/` | Database schema changes |
| `admin.py` | Django admin registration |
| `tests.py` or `tests/` | Application tests |

---

## 6. Common Directory

Path:

```text
common/
```

Contains reusable functionality shared by multiple applications.

Recommended modules:

| File | Responsibility |
|---|---|
| `exceptions.py` | Shared custom exceptions |
| `permissions.py` | Common permission classes |
| `pagination.py` | Shared pagination classes |
| `response.py` | Standard response helpers |
| `validators.py` | Reusable validation functions |
| `constants.py` | Global constants |
| `utils.py` | General reusable utilities |

### Guidelines

- Do not place application-specific business logic in `common`.
- Avoid turning `common` into a collection of unrelated functions.
- Keep shared utilities independent of specific business domains where practical.

---

## 7. Tests Directory

Path:

```text
tests/
```

Contains cross-application and integration tests.

Recommended structure:

```text
tests/
│
├── conftest.py
│
├── factories/
│   ├── user_factory.py
│   ├── business_factory.py
│   ├── service_factory.py
│   └── booking_factory.py
│
└── integration/
    ├── test_booking_flow.py
    ├── test_authentication_flow.py
    └── test_availability_flow.py
```

Application-specific tests should remain close to their applications when practical.

Use integration tests for workflows involving multiple applications.

---

## 8. Scripts Directory

Path:

```text
scripts/
```

Contains development and maintenance scripts.

Examples:

- Database initialization.
- Development data seeding.
- Administrative maintenance.
- Data import and export.
- Deployment support scripts.

Scripts must be documented and should not bypass application validation or security rules.

---

## 9. Dependency and Import Guidelines

Follow these dependency principles:

1. Views may call services and selectors.
2. Services may use models, selectors, and other services.
3. Serializers handle API representation and request validation.
4. Models define database structure and model-level behavior.
5. Shared utilities must not depend on specific application workflows.
6. Avoid circular imports between Django applications.
7. Keep complex business operations inside service modules.

Example request flow:

```text
HTTP Request
     |
     v
URL Router
     |
     v
API View
     |
     v
Serializer Validation
     |
     v
Booking Service
     |
     v
Availability Validation
     |
     v
Database Transaction
     |
     v
PostgreSQL
     |
     v
Serialized API Response
```

---

## 10. Database Organization

Use Django models to define the database schema.

Recommended business entities include:

| Application | Main Entities |
|---|---|
| Accounts | User, UserProfile |
| Businesses | Business, BusinessLocation, Staff |
| Catalog | ServiceCategory, Service |
| Availability | WorkingHours, StaffAvailability, TimeOff |
| Bookings | Booking, BookingStatusHistory |
| Notifications | Notification, NotificationTemplate |
| Reviews | Review |

Use migrations to manage schema changes.

For booking conflict prevention, use PostgreSQL database constraints in addition to application-level availability checks.

---

## 11. Naming Conventions

Follow consistent naming conventions.

| Item | Convention | Example |
|---|---|---|
| Django application | lowercase | `bookings` |
| Python module | snake_case | `booking_service.py` |
| Class | PascalCase | `BookingService` |
| Function | snake_case | `create_booking()` |
| Constant | UPPER_SNAKE_CASE | `BOOKING_STATUS` |
| Database table | Django-managed naming | `bookings_booking` |
| API route | lowercase plural | `/bookings/` |

Use descriptive names that reflect business responsibilities.

---

## 12. Architecture Guidelines

The backend should follow these principles:

### Separation of Concerns

Each layer should have a clearly defined responsibility.

### Reusability

Shared functionality should be implemented once and reused where appropriate.

### Testability

Business services should be testable independently from HTTP request handling.

### Security

Apply authentication, authorization, input validation, and database constraints.

### Consistency

Follow common naming, response, error-handling, and API conventions.

### Scalability

Keep applications modular so new capabilities can be introduced without unnecessary changes to existing modules.

---

## 13. Implementation Order

Create and implement backend modules in this order:

| Phase | Application | Priority |
|---|---|---|
| 1 | Accounts | Critical |
| 2 | Businesses | Critical |
| 3 | Catalog | Critical |
| 4 | Availability | Critical |
| 5 | Bookings | Critical |
| 6 | Notifications | High |
| 7 | Reviews | Medium |
| 8 | Payments | Future |

The exact implementation order may be adjusted when dependencies or product requirements change.

---

## 14. Final Guidelines

- Keep the backend organized by business domain.
- Use consistent application structures.
- Keep API views lightweight.
- Put business workflows in service modules.
- Use selectors for reusable database read operations.
- Keep shared code inside `common`.
- Write tests for critical business workflows.
- Use database transactions for operations that must be atomic.
- Keep environment-specific configuration separate.
- Document architectural changes as the project evolves.