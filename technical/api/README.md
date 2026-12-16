# API Documentation

## 1. Overview

This section documents the API architecture, standards, endpoints, and integration contracts used by Pellora.

Pellora uses a centralized REST API built with Django REST Framework (DRF).

The API acts as the communication layer between the backend and client applications.

The primary consumers are:

- Pellora customer web application.
- Pellora provider dashboard.
- Pellora administrative interface.
- Pellora Flutter mobile application.

All clients use the same backend API and follow the same business rules.

## 2. API architecture

```mermaid
flowchart TD
    A["Angular Web Application"] --> D["Pellora REST API"]
    B["Flutter Mobile Application"] --> D
    C["Administrative Interface"] --> D
    D --> E["Django REST Framework"]
    E --> F["Authentication and Authorization"]
    E --> G["Business Logic"]
    G --> H["PostgreSQL Database"]
    G --> I["External Integrations"]
```

The backend is responsible for:

- Authentication.
- Authorization.
- Input validation.
- Business rules.
- Booking management.
- Availability calculations.
- Data persistence.
- Notifications.
- External integrations.
- Error handling.

Frontend and mobile applications must not independently implement authoritative business rules.

## 3. API design principles

Pellora API development follows these principles:

1. RESTful resource-oriented design.
2. Consistent endpoint naming.
3. Predictable request and response structures.
4. Standard HTTP methods and status codes.
5. Centralized authentication and authorization.
6. Server-side input validation.
7. Consistent error responses.
8. Pagination for collection endpoints where appropriate.
9. Explicit API versioning.
10. Backward-compatible changes wherever practical.
11. Secure handling of personal and business data.
12. Documented API contracts.

## 4. API technology

| Component | Technology |
|---|---|
| Backend language | Python |
| Backend framework | Django |
| REST framework | Django REST Framework |
| Authentication | JWT / Simple JWT |
| API specification | OpenAPI |
| API documentation | drf-spectacular |
| Database | PostgreSQL |
| Backend testing | pytest / pytest-django |

The API should expose a consistent contract regardless of whether the request originates from Angular or Flutter.

## 5. API base URL

API base URLs should be environment-specific.

Illustrative configuration:

| Environment | Example base URL |
|---|---|
| Local development | `http://localhost:8000/api/v1/` |
| Staging | `https://api-staging.example.com/api/v1/` |
| Production | `https://api.example.com/api/v1/` |

The actual production domain will be configured when infrastructure is finalized.

Client applications should read API base URLs from environment-specific configuration.

## 6. API versioning

Pellora uses URL-based API versioning.

Example:

```text
/api/v1/
```

Versioning allows the API to evolve while reducing unexpected changes for existing clients.

Guidelines:

- Add backward-compatible fields without unnecessarily changing existing behavior.
- Avoid renaming or removing fields without a migration plan.
- Introduce a new API version for breaking changes.
- Document deprecated endpoints.
- Provide migration guidance for affected clients.
- Coordinate backend, Angular, and Flutter releases.

## 7. API endpoint organization

Endpoints should be organized around business resources.

Proposed resource groups:

| Resource group | Purpose |
|---|---|
| Authentication | Login, logout, token refresh |
| Users | User profile and account operations |
| Providers | Provider profiles and business information |
| Staff | Provider staff management |
| Services | Service catalog and pricing |
| Availability | Schedules, time off, and available slots |
| Bookings | Booking creation and management |
| Notifications | Notification preferences and history |
| Media | Upload and media management |
| Administration | Administrative operations |

These groups represent the intended API organization. Exact endpoint paths and available operations must follow the implementation.

## 8. API documentation structure

This directory contains the following documentation:

```text
technical/
└── api/
    ├── README.md
    ├── api-architecture.md
    ├── api-design-guidelines.md
    ├── api-versioning.md
    ├── authentication-endpoints.md
    ├── user-endpoints.md
    ├── provider-endpoints.md
    ├── staff-endpoints.md
    ├── service-endpoints.md
    ├── availability-endpoints.md
    ├── booking-endpoints.md
    ├── notification-endpoints.md
    ├── media-endpoints.md
    ├── admin-endpoints.md
    ├── request-and-response-format.md
    ├── error-response-format.md
    ├── pagination-filtering-and-sorting.md
    ├── rate-limiting.md
    ├── openapi-and-swagger.md
    ├── api-security.md
    ├── api-testing.md
    └── api-changelog.md
```

## 9. API documentation standards

Every documented endpoint should include relevant information:

- Endpoint name.
- HTTP method.
- URL path.
- Purpose.
- Authentication requirement.
- Required permissions.
- Path parameters.
- Query parameters.
- Request headers.
- Request body.
- Response structure.
- HTTP status codes.
- Validation rules.
- Error scenarios.
- Related business rules.
- Example request.
- Example response.

Examples must reflect the actual implementation.

Illustrative endpoint definitions should be clearly identified as proposals until implemented.

## 10. Authentication and authorization

Pellora uses JWT-based authentication through Django REST Framework and Simple JWT.

The API should distinguish between:

- Public endpoints.
- Authenticated customer endpoints.
- Provider endpoints.
- Staff endpoints.
- Administrative endpoints.

Authentication identifies the requesting user.

Authorization determines which operations and resources the user can access.

The backend must enforce ownership and permission checks for protected resources.

Client-side route guards are not a substitute for API authorization.

## 11. Booking API requirements

Booking endpoints are among the most important API resources in Pellora.

The backend must validate:

- Customer identity.
- Provider availability.
- Staff availability.
- Service duration.
- Booking date and time.
- Booking location.
- Booking price.
- Existing booking conflicts.
- Allowed booking status transitions.

Supported booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Supported booking locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Booking creation must be protected against concurrent requests that attempt to reserve overlapping staff availability.

The database and backend must enforce booking integrity.

## 12. OpenAPI documentation

Pellora uses OpenAPI specifications generated through `drf-spectacular`.

The API schema should describe:

- Available endpoints.
- HTTP methods.
- Request parameters.
- Request bodies.
- Response schemas.
- Authentication requirements.
- Error responses.
- Pagination behavior.

Swagger UI or another compatible interface may be used to explore the API.

The generated schema should be validated as part of the backend development and release process.

## 13. API testing

API testing should cover:

- Authentication.
- Authorization.
- Request validation.
- Response structures.
- HTTP status codes.
- Booking workflows.
- Availability calculations.
- Concurrent booking requests.
- Pagination and filtering.
- Rate limiting.
- Error handling.
- Security controls.
- API compatibility.

Testing should use the actual supported database behavior where PostgreSQL-specific constraints are involved.

## 14. API security requirements

API security must include:

- HTTPS in deployed environments.
- JWT validation.
- Permission checks.
- Object-level authorization.
- Input validation.
- Safe serialization.
- Rate limiting.
- CORS configuration.
- CSRF protection where cookie-based authentication is used.
- Secure error responses.
- Protection against mass assignment.
- Webhook signature validation where applicable.

Never expose passwords, access tokens, secret keys, or unnecessary personal information in API responses.

## 15. API documentation maintenance

API documentation must evolve alongside backend implementation.

Development guidelines:

1. Update endpoint documentation when behavior changes.
2. Keep OpenAPI schemas synchronized with serializers and views.
3. Review breaking changes before merging.
4. Document deprecated endpoints.
5. Include relevant API tests.
6. Validate generated OpenAPI specifications.
7. Coordinate changes with Angular and Flutter developers.

The backend API contract is the shared integration boundary for all Pellora clients.

## 16. Related documentation

### Backend

- [Backend Documentation](../backend/README.md)
- [API Standards](../backend/api-standards.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)
- [API Documentation Configuration](../backend/api-documentation.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)

### Client applications

- [Frontend API Integration](../frontend/api-integration.md)
- [Mobile API Integration](../mobile/api-integration.md)

### Supporting technical documentation

- [Security Documentation](../security/README.md)
- [Testing Documentation](../testing/README.md)
- [Integration Documentation](../integrations/README.md)

---

**Document status:** API documentation overview and structure.

**Important:** Endpoint paths, request schemas, response fields, and permissions must be verified against the implemented backend before being treated as finalized API contracts.