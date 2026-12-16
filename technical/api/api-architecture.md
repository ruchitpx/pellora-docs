# API Architecture

## 1. Purpose

This document describes the architecture of Pellora's REST API.

The API provides a centralized communication interface between Pellora's client applications and backend services.

It ensures that all clients use consistent business rules, data validation, authentication, authorization, and database operations.

## 2. Architecture overview

Pellora follows a centralized backend architecture.

The Angular web application and Flutter mobile application communicate with the same Django REST API.

```mermaid
flowchart TD
    subgraph Clients["Client Applications"]
        A["Angular Web Application"]
        B["Flutter Mobile Application"]
        C["Administrative Interface"]
    end

    subgraph API["API Layer"]
        D["HTTPS / REST API"]
        E["Django REST Framework"]
        F["Authentication"]
        G["Permissions"]
        H["Serializers and Validation"]
    end

    subgraph Backend["Business Layer"]
        I["Application Services"]
        J["Booking Logic"]
        K["Availability Logic"]
        L["Notification Logic"]
        M["Provider and Service Logic"]
    end

    subgraph Data["Data Layer"]
        N["Django ORM"]
        O["PostgreSQL"]
    end

    subgraph External["External Integrations"]
        P["Email"]
        Q["Firebase Cloud Messaging"]
        R["WhatsApp Click-to-Chat"]
        S["File Storage"]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    H --> I
    I --> J
    I --> K
    I --> L
    I --> M
    I --> N
    N --> O
    I --> P
    I --> Q
    I --> R
    I --> S
```

## 3. Architecture principles

The API architecture follows these principles:

- Centralized business logic.
- Resource-oriented REST design.
- Clear separation of responsibilities.
- Consistent request and response contracts.
- Secure authentication and authorization.
- Server-side validation.
- Database integrity.
- Client independence.
- Reusable backend services.
- Observable and maintainable integrations.

The API should remain independent of the presentation framework used by a client.

## 4. Client applications

### 4.1 Angular web application

The Angular application consumes REST endpoints for:

- User registration and login.
- Customer profile management.
- Provider discovery.
- Service browsing.
- Availability searches.
- Booking creation.
- Booking management.
- Notifications.
- Provider dashboard operations.
- Administrative operations where authorized.

Angular should handle presentation, user interaction, and client-side validation.

It must not be treated as the authority for business rules or permissions.

### 4.2 Flutter mobile application

The Flutter application uses the same API for mobile functionality.

It consumes endpoints for:

- Authentication.
- Profile management.
- Provider discovery.
- Service browsing.
- Availability searches.
- Booking operations.
- Booking history.
- Notifications.
- Device token registration.

The API should not require a separate business implementation for mobile clients.

### 4.3 Administrative interface

Administrative functionality should use protected API endpoints.

Administrative access must be controlled by backend permissions.

Administrative endpoints should not expose unrestricted database operations.

## 5. API communication

Clients communicate with the backend through HTTPS in deployed environments.

Communication uses:

- HTTP methods.
- JSON request bodies.
- JSON responses.
- HTTP status codes.
- Authentication headers or the selected cookie-based authentication mechanism.
- Standardized error responses.

Illustrative request:

```http
GET /api/v1/providers/ HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer <access_token>
```

The exact authentication transport must match the implemented JWT configuration.

## 6. API layer responsibilities

Django REST Framework provides the API interface.

Its responsibilities include:

### Request handling

- Route incoming requests.
- Identify the requested operation.
- Parse request data.
- Validate supported content types.
- Handle query parameters.

### Authentication

- Identify authenticated users.
- Validate credentials or tokens.
- Reject invalid authentication attempts.

### Authorization

- Check endpoint permissions.
- Check object ownership.
- Enforce role-specific access.
- Restrict administrative operations.

### Serialization

- Convert Python objects into API responses.
- Validate incoming data.
- Control exposed fields.
- Avoid leaking internal or sensitive information.

### Response handling

- Return appropriate HTTP status codes.
- Apply consistent response conventions.
- Return structured errors.
- Include pagination metadata where required.

## 7. Backend business layer

Business logic should be separated from HTTP request handling wherever practical.

The API layer should coordinate operations rather than contain all business rules directly.

Potential business modules include:

| Module | Responsibility |
|---|---|
| Authentication | Identity and account operations |
| Users | Customer profile management |
| Providers | Provider business profiles |
| Staff | Staff management |
| Services | Service catalog and pricing |
| Availability | Schedule and available-slot calculations |
| Bookings | Booking lifecycle and conflict prevention |
| Notifications | Notification generation and delivery coordination |
| Media | File metadata and upload handling |

These modules represent logical responsibilities. Their exact implementation and Django app boundaries may evolve.

## 8. Booking request lifecycle

Booking operations require particularly careful backend coordination.

Illustrative booking creation flow:

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Django REST API
    participant Auth as Authentication
    participant Booking as Booking Service
    participant DB as PostgreSQL
    participant N as Notification Service

    C->>API: Submit booking request
    API->>Auth: Validate identity
    Auth-->>API: Authentication result
    API->>Booking: Validate booking request
    Booking->>DB: Check availability
    DB-->>Booking: Availability result
    Booking->>DB: Create booking transactionally
    DB-->>Booking: Booking result
    Booking-->>API: Booking response
    API-->>C: HTTP response
    Booking->>N: Schedule notification
```

The diagram represents a logical flow. Actual notification scheduling may use an asynchronous task mechanism.

### Booking validation

The backend must verify:

- Customer identity.
- Provider availability.
- Staff availability.
- Service duration.
- Requested date and time.
- Booking location.
- Pricing.
- Existing booking conflicts.

### Transaction management

Booking creation must use an appropriate database transaction.

PostgreSQL constraints should prevent overlapping active bookings for the same staff member where applicable.

The system should safely handle concurrent booking attempts.

### Booking status

Supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Allowed status transitions must be enforced by backend business logic.

## 9. Availability architecture

Availability is calculated by the backend.

The calculation may consider:

- Provider working hours.
- Staff schedules.
- Service duration.
- Existing bookings.
- Time-off records.
- Schedule exceptions.
- Booking buffers.
- Provider closures.
- Booking location restrictions.

The client can display returned available slots but must not independently determine final booking eligibility.

Availability should be revalidated when a booking is created.

## 10. Database integration

Django ORM provides database access.

The API architecture follows this flow:

```text
Client Request
      |
      v
Django REST Framework
      |
      v
Validation and Permissions
      |
      v
Business Logic
      |
      v
Django ORM
      |
      v
PostgreSQL
```

Database access must remain within the backend.

Important requirements:

- Use database transactions for critical operations.
- Enforce relational integrity.
- Use appropriate indexes.
- Avoid unnecessary database queries.
- Handle database exceptions safely.
- Prevent SQL injection.
- Keep database credentials out of client applications.

## 11. External integration architecture

The backend coordinates external services.

Potential integrations include:

| Integration | Responsibility |
|---|---|
| Email | Transactional email delivery |
| Firebase Cloud Messaging | Push notifications |
| WhatsApp click-to-chat | User-initiated communication |
| File storage | Uploaded media storage |
| Maps | Location-related functionality |
| Payment gateway | Future payment processing |

The selected providers for email, file storage, maps, and payments have not been finalized.

Integration-specific credentials must remain on the backend.

External service failures should not unnecessarily interrupt core booking operations.

## 12. API authentication architecture

Pellora uses JWT-based authentication through Simple JWT.

The architecture should support:

- User authentication.
- Access token validation.
- Refresh token handling.
- Logout and token invalidation where configured.
- Protected endpoints.
- Role-based permissions.
- Object-level authorization.

The backend must validate every protected request.

Token lifetime, rotation, storage, and transport policies should follow the finalized authentication configuration.

## 13. API response architecture

Responses should follow consistent conventions.

A successful resource response may look like:

```json
{
  "id": 101,
  "name": "Example Provider",
  "status": "active"
}
```

A validation error may look like:

```json
{
  "detail": "The submitted data is invalid.",
  "errors": {
    "name": [
      "This field is required."
    ]
  }
}
```

These examples illustrate response shapes. The exact API response contract should be standardized separately and reflected in OpenAPI documentation.

## 14. API versioning architecture

The API uses URL-based versioning.

Example:

```text
/api/v1/
```

Versioning should provide a controlled path for introducing breaking changes.

Requirements:

- Maintain compatibility where practical.
- Document version changes.
- Avoid unexpected field removal.
- Coordinate client upgrades.
- Define deprecation periods.
- Test supported client versions.

## 15. API scalability

The API should support increasing request volume as Pellora grows.

Potential improvements include:

- Database query optimization.
- Appropriate indexing.
- Pagination.
- Caching.
- Connection pooling.
- Background task processing.
- Static asset delivery through separate infrastructure.
- Horizontal backend scaling.
- Rate limiting.
- Efficient serialization.

Scalability decisions should be driven by measured workload and operational requirements.

## 16. API reliability

Reliability requirements include:

- Consistent error handling.
- Database transaction management.
- Request validation.
- Idempotency for suitable operations.
- Controlled external API timeouts.
- Retry handling for suitable background operations.
- Structured logging.
- Request correlation IDs.
- Health checks.
- Monitoring and alerting.

A successful HTTP response should accurately represent the operation's completion state.

For example, accepting a notification for asynchronous delivery does not guarantee that the external provider delivered it.

## 17. API security architecture

Security must be enforced at the backend boundary.

Important controls include:

- HTTPS.
- JWT authentication.
- Endpoint permissions.
- Object-level authorization.
- Input validation.
- Output serialization controls.
- Rate limiting.
- CORS configuration.
- CSRF protection when cookie authentication is used.
- Secure file uploads.
- Webhook signature verification.
- Sensitive data redaction.

Frontend and mobile security controls are supplementary.

They cannot replace backend authorization.

## 18. API documentation architecture

Pellora uses OpenAPI documentation generated with `drf-spectacular`.

The API specification should document:

- Endpoint paths.
- HTTP methods.
- Authentication requirements.
- Request parameters.
- Request schemas.
- Response schemas.
- Error responses.
- Pagination.
- API versioning.

The generated specification should be maintained alongside backend implementation.

## 19. Testing architecture

API testing should include:

### Unit tests

Test individual business rules and validation functions.

### Integration tests

Test API views, serializers, permissions, database operations, and external integration boundaries.

### End-to-end tests

Verify complete user workflows through client applications.

### Concurrency tests

Verify that simultaneous booking requests cannot create overlapping active bookings for the same staff member.

PostgreSQL-specific constraints should be tested against PostgreSQL rather than relying exclusively on SQLite.

## 20. Architecture checklist

- [ ] Angular uses the centralized REST API.
- [ ] Flutter uses the same REST API.
- [ ] Administrative functionality uses protected endpoints.
- [ ] Django REST Framework handles API requests.
- [ ] Authentication is centralized.
- [ ] Authorization is enforced by the backend.
- [ ] Business logic is separated from request handling.
- [ ] Booking rules are enforced by the backend.
- [ ] Availability is calculated by the backend.
- [ ] PostgreSQL is accessed only through the backend.
- [ ] Critical booking operations use transactions.
- [ ] External integrations are coordinated through backend services.
- [ ] API versioning is defined.
- [ ] OpenAPI documentation is generated.
- [ ] API tests cover critical workflows.
- [ ] Logging and monitoring are implemented.
- [ ] Security controls are reviewed.

## 21. Related documentation

- [API Documentation Overview](README.md)
- [API Design Guidelines](api-design-guidelines.md)
- [API Versioning](api-versioning.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Database Architecture](../database/database-architecture.md)
- [Integration Architecture](../integrations/integration-architecture.md)
- [Security Architecture](../security/security-architecture.md)
- [Monitoring Architecture](../monitoring/monitoring-architecture.md)

---

**Document status:** API architecture standard.

**Important:** This document describes the intended architecture. Exact endpoint paths, serializers, application modules, authentication transport, and infrastructure choices must be confirmed against the implementation.