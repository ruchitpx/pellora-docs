# Pellora – System Architecture

## 1. Introduction

This document describes the overall system architecture of Pellora.

Pellora follows a client-server architecture in which the backend provides centralized business logic and REST APIs consumed by the Angular web application and Flutter mobile application.

The architecture is designed to support customers, service providers, provider staff and administrators through a unified platform.

## 2. Architecture Overview

Pellora consists of the following primary components:

1. Angular Web Application.
2. Flutter Mobile Application.
3. Django Backend Application.
4. Django REST Framework API.
5. PostgreSQL Database.
6. External Notification Services.

### 2.1 High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENTS["Client Applications"]
        C["Customer"]
        P["Service Provider"]
        S["Provider Staff"]
        A["Administrator"]
    end

    subgraph FRONTEND["Frontend Applications"]
        WEB["pellora-front<br/>Angular + TypeScript"]
        MOBILE["pellora-app<br/>Flutter + Dart"]
    end

    subgraph BACKEND["Backend Application"]
        API["Django REST Framework API"]
        AUTH["Authentication & Authorization"]
        BUSINESS["Business Logic"]
        BOOKING["Booking & Availability Engine"]
        NOTIFICATION["Notification Service"]
    end

    DB[("PostgreSQL Database")]

    EMAIL["Email Service"]
    PUSH["Push Notification Service"]
    WHATSAPP["WhatsApp Click-to-Chat"]

    C --> WEB
    P --> WEB
    S --> WEB
    A --> WEB

    C --> MOBILE
    P --> MOBILE
    S --> MOBILE

    WEB -->|"HTTPS / JSON"| API
    MOBILE -->|"HTTPS / JSON"| API

    API --> AUTH
    API --> BUSINESS
    API --> BOOKING

    BUSINESS --> DB
    AUTH --> DB
    BOOKING --> DB

    BUSINESS --> NOTIFICATION
    NOTIFICATION --> EMAIL
    NOTIFICATION --> PUSH
    NOTIFICATION --> WHATSAPP
```

## 3. Architecture Components

### 3.1 Angular Web Application

**Repository:** `pellora-front`

**Technology:** Angular and TypeScript.

The web application provides the primary browser-based interface.

It supports:

- Customer registration and login.
- Business and service discovery.
- Provider profiles.
- Appointment booking.
- Customer booking management.
- Provider dashboards.
- Staff management.
- Service and pricing management.
- Availability management.
- Administrative dashboards.

The frontend communicates with the backend using REST APIs over HTTPS.

The frontend must not independently implement critical business rules such as booking validation, authorization or availability calculations.

### 3.2 Flutter Mobile Application

**Repository:** `pellora-app`

**Technology:** Flutter and Dart.

The mobile application provides native mobile experiences for Android and iOS.

It supports:

- Customer authentication.
- Service discovery.
- Provider discovery.
- Appointment booking.
- Appointment tracking.
- Provider management features.
- Push notifications.
- Account and profile management.

The Flutter application uses the same backend APIs as the Angular application.

The mobile application will be developed after the initial web application pilot.

### 3.3 Django Backend

**Repository:** `pellora-back`

**Technology:**
- Python
- Django
- Django REST Framework

The backend is responsible for all application business logic.

Primary responsibilities:

- User and account management.
- Authentication and authorization.
- Business and staff management.
- Service catalog management.
- Booking management.
- Availability calculations.
- Booking conflict prevention.
- Reviews and ratings.
- Notifications and reminders.
- Administrative operations.

Django REST Framework exposes the application functionality through REST APIs.

### 3.4 PostgreSQL Database

PostgreSQL is the primary database for Pellora.

It stores:

- User accounts.
- Business information.
- Staff information.
- Service categories.
- Services and pricing.
- Working hours.
- Time-off schedules.
- Bookings.
- Booking items.
- Reviews.
- Notifications.

Database constraints and transactions are used to maintain data integrity and prevent conflicting bookings.

### 3.5 External Services

Pellora may integrate with external services for:

| Service | Purpose |
|---|---|
| Email Provider | Booking confirmations and reminders |
| Push Notification Service | Mobile and web notifications |
| WhatsApp | Manual customer communication |
| Maps Provider | Location and distance information |
| Payment Gateway | Online payments (future) |
| Error Monitoring | Application error tracking |

External services should be integrated through dedicated backend service modules.

## 4. Application Communication

All client applications communicate with the backend through REST APIs.

### 4.1 Communication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Angular / Flutter
    participant B as Django REST API
    participant D as PostgreSQL

    U->>F: Perform an action
    F->>B: Send HTTPS API request
    B->>B: Authenticate and authorize
    B->>B: Validate request
    B->>D: Read or update data
    D-->>B: Return database result
    B-->>F: Return JSON response
    F-->>U: Display result
```

### 4.2 API Communication Standards

- Protocol: HTTPS.
- API style: REST.
- Data format: JSON.
- API versioning: `/api/v1/`.
- Authentication: JWT.
- Request and response timestamps: ISO 8601.
- API documentation: OpenAPI / Swagger.

Example API request:

```http
GET /api/v1/businesses/123/services/
Authorization: Bearer <access_token>
Accept: application/json
```

Example response:

```json
{
  "id": 123,
  "name": "Beauty Studio",
  "services": [
    {
      "id": 1,
      "name": "Hair Styling",
      "duration_minutes": 45,
      "price": "500.00"
    }
  ]
}
```

## 5. Backend Architecture

The Django backend follows a modular application structure.

Proposed backend modules:

| Module | Responsibility |
|---|---|
| Accounts | Users, authentication and roles |
| Businesses | Providers, staff and business profiles |
| Catalog | Service categories and services |
| Bookings | Booking creation and management |
| Availability | Scheduling and available time slots |
| Notifications | Email, push and reminder management |
| Reviews | Ratings and customer feedback |
| Payments | Payment processing (future) |

Each module should have clearly defined responsibilities.

Business logic should be implemented in reusable service layers rather than placing complex operations directly inside API views.

## 6. User Roles

Pellora supports the following primary roles:

| Role | Description |
|---|---|
| Customer | Discovers services and books appointments |
| Staff | Manages assigned appointments |
| Provider Owner | Manages business, services, staff and bookings |
| Admin | Manages and monitors the platform |

Role-based permissions are enforced by the Django backend.

The frontend may hide or display features according to user roles, but backend authorization remains mandatory.

## 7. Booking Architecture

Booking management is one of the most important components of Pellora.

The booking system must support:

- Service selection.
- Provider selection.
- Staff selection.
- Appointment date and time.
- Service location selection.
- Availability checking.
- Booking confirmation.
- Booking cancellation.
- Booking rescheduling.
- Booking completion.

### 7.1 Booking Flow

```mermaid
flowchart TD
    A["Customer selects service"] --> B["Select provider"]
    B --> C["Select staff or available provider"]
    C --> D["Select service location"]
    D --> E["Select appointment date"]
    E --> F["Fetch available slots"]
    F --> G{"Slot available?"}

    G -->|No| F
    G -->|Yes| H["Customer selects time"]
    H --> I["Submit booking request"]
    I --> J["Backend validates availability"]
    J --> K{"Booking valid?"}

    K -->|No| L["Return booking error"]
    K -->|Yes| M["Save booking in PostgreSQL"]
    M --> N["Return booking confirmation"]
    N --> O["Send notification"]
```

The backend is responsible for the final availability validation.

PostgreSQL constraints and database transactions protect against concurrent booking conflicts.

## 8. Database Architecture

Pellora uses PostgreSQL as its relational database.

The database follows a relational structure with foreign keys and appropriate constraints.

Primary entities include:

- User
- Business
- Staff
- ServiceCategory
- Service
- AvailabilityRule
- TimeOff
- Booking
- BookingItem
- Review
- Notification

Important database principles:

1. Use primary keys for all entities.
2. Use foreign keys to maintain relationships.
3. Use database constraints for data integrity.
4. Use indexes for frequently queried fields.
5. Store appointment timestamps consistently in UTC.
6. Store the business time zone separately.
7. Use transactions for critical booking operations.
8. Preserve historical booking prices and durations.

Detailed database structures are documented in `database/`.

## 9. Security Architecture

Security is enforced primarily at the backend level.

Key security measures:

- JWT authentication.
- Role-based authorization.
- Object-level permissions.
- HTTPS communication.
- Input validation.
- Secure password hashing.
- Rate limiting.
- Restricted CORS origins.
- Environment-based secrets.
- Database access restrictions.
- Sensitive information protection.

Customer addresses and other private booking information must only be accessible to authorized users.

## 10. Deployment Architecture

The applications are deployed independently.

| Component | Deployment |
|---|---|
| Angular Web | Static web hosting |
| Django Backend | Python application hosting |
| PostgreSQL | Managed PostgreSQL or dedicated database server |
| Flutter Android | Google Play Store or APK distribution |
| Flutter iOS | Apple App Store |
| Documentation | GitHub repository |

Production deployment must use HTTPS and environment-specific configuration.

Development, staging and production environments should remain logically separated.

## 11. Scalability Considerations

The initial architecture should remain simple while allowing future expansion.

Potential improvements include:

- Redis caching.
- Celery background tasks.
- Database connection pooling.
- CDN for static assets.
- Dedicated background workers.
- Horizontal backend scaling.
- Database read replicas.
- Centralized logging.
- Application performance monitoring.

These improvements should be introduced when actual application requirements justify them.

## 12. Architecture Principles and Rules

The following rules must be followed throughout development:

1. Angular and Flutter must use the same backend API.
2. Business logic must remain in Django.
3. PostgreSQL is the primary source of application data.
4. Client applications must not access the production database directly.
5. API permissions must be enforced on the backend.
6. Booking conflicts must be prevented at the database level.
7. All API communication must use HTTPS in production.
8. Backend APIs must be versioned.
9. Technical decisions must be documented.
10. New integrations must follow the existing architecture.

## 13. Related Documentation

| Document | Purpose |
|---|---|
| `application-architecture.md` | Detailed application architecture |
| `infrastructure-architecture.md` | Hosting and infrastructure architecture |
| `../backend/README.md` | Backend technical documentation |
| `../frontend/README.md` | Angular frontend documentation |
| `../mobile/README.md` | Flutter mobile documentation |
| `../database/README.md` | Database documentation |
| `../api/README.md` | API documentation |
| `../security/README.md` | Security documentation |

---

**Project:** Pellora  
**Architecture:** Client-Server Architecture  
**Backend:** Python, Django, Django REST Framework  
**Database:** PostgreSQL  
**Frontend:** Angular, TypeScript  
**Mobile:** Flutter, Dart  
**API:** REST / JSON