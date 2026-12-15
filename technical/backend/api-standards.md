# API Standards

## 1. Overview

Pellora uses a RESTful API built with Django REST Framework (DRF).

The backend API is the central communication layer between:

- Angular web application.
- Flutter mobile application.
- Provider dashboard.
- Admin interfaces.
- Future third-party integrations.

Both web and mobile clients must use the same API and follow consistent request, response, authentication, validation, and error-handling standards.

---

## 2. API Design Principles

Pellora APIs should follow these principles:

1. Use REST conventions.
2. Use JSON for request and response bodies.
3. Use meaningful resource-based URLs.
4. Use HTTP methods correctly.
5. Use consistent response structures.
6. Validate input on the backend.
7. Enforce permissions on every protected resource.
8. Use pagination for collection endpoints.
9. Document endpoints using OpenAPI.
10. Maintain backward compatibility when possible.

Business logic must remain in the backend. Frontend applications must not be responsible for enforcing critical booking rules.

---

## 3. API Base URL

Use the following API structure:

```text
/api/v1/
```

### Environment URLs

| Environment | Base URL |
|---|---|
| Development | `http://localhost:8000/api/v1/` |
| Staging | `https://staging-api.pellora.example/api/v1/` |
| Production | `https://api.pellora.example/api/v1/` |

The example domains are placeholders and must be replaced with actual deployment domains.

---

## 4. URL Naming Conventions

Use lowercase, plural nouns for resource endpoints.

Examples:

```text
/api/v1/users/
/api/v1/businesses/
/api/v1/services/
/api/v1/bookings/
/api/v1/reviews/
```

Use nested resources when the relationship is clear.

Examples:

```text
/api/v1/businesses/{business_id}/services/

/api/v1/businesses/{business_id}/staff/

/api/v1/staff/{staff_id}/availability/
```

### URL Guidelines

- Use lowercase.
- Separate words with hyphens.
- Use plural resource names.
- Use trailing slashes consistently.
- Avoid verbs in resource URLs.
- Use query parameters for filtering and sorting.

---

## 5. HTTP Methods

Use standard HTTP methods.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve resources | Get bookings |
| POST | Create a resource or perform an action | Create booking |
| PUT | Replace a resource | Replace service details |
| PATCH | Partially update a resource | Update booking status |
| DELETE | Delete a resource | Delete a service |

### Examples

```http
GET /api/v1/services/
```

```http
POST /api/v1/bookings/
```

```http
PATCH /api/v1/bookings/123/
```

```http
DELETE /api/v1/services/456/
```

Do not use GET requests to modify application data.

---

## 6. HTTP Status Codes

Use appropriate HTTP status codes.

| Status Code | Meaning | Usage |
|---|---|---|
| 200 | OK | Successful retrieval or update |
| 201 | Created | Resource created |
| 202 | Accepted | Request accepted for asynchronous processing |
| 204 | No Content | Successful deletion without response body |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | User lacks permission |
| 404 | Not Found | Resource does not exist or is inaccessible |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 409 | Conflict | Booking or resource conflict |
| 415 | Unsupported Media Type | Unsupported request format |
| 422 | Unprocessable Content | Optional application-specific validation response |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 503 | Service Unavailable | Service temporarily unavailable |

Use DRF's standard validation response behavior consistently. If the project adopts a custom error format, apply it across all endpoints.

---

## 7. Standard Success Response

Use a consistent response structure where practical.

Example:

```json
{
  "success": true,
  "message": "Booking retrieved successfully.",
  "data": {
    "id": 123,
    "status": "confirmed"
  }
}
```

### Guidelines

- `success`: Indicates whether the request succeeded.
- `message`: Human-readable result message.
- `data`: Returned resource or result.

For collection endpoints, `data` should contain the collection and pagination metadata.

Example:

```json
{
  "success": true,
  "message": "Services retrieved successfully.",
  "data": {
    "results": [
      {
        "id": 1,
        "name": "Haircut",
        "price": "499.00"
      },
      {
        "id": 2,
        "name": "Facial",
        "price": "899.00"
      }
    ],
    "pagination": {
      "count": 2,
      "next": null,
      "previous": null
    }
  }
}
```

The project should implement this response convention through reusable response utilities or serializers rather than duplicating response formatting in every view.

---

## 8. Standard Error Response

Errors must follow a predictable structure.

Example:

```json
{
  "success": false,
  "message": "Validation failed.",
  "errors": {
    "date": [
      "The selected date is invalid."
    ],
    "staff": [
      "The selected staff member is unavailable."
    ]
  }
}
```

### Error Guidelines

- Provide a clear message.
- Identify invalid fields when applicable.
- Never expose internal stack traces.
- Never expose database credentials or secrets.
- Do not reveal sensitive information about other users.
- Use appropriate HTTP status codes.

Unexpected server errors should be logged internally and returned as generic error messages.

---

## 9. Authentication

Pellora uses JWT authentication through Django REST Framework Simple JWT.

### Authentication Header

Protected API requests must include:

```http
Authorization: Bearer <access_token>
```

### Authentication Endpoints

```text
POST /api/v1/auth/register/
POST /api/v1/auth/login/
POST /api/v1/auth/token/refresh/
POST /api/v1/auth/logout/
POST /api/v1/auth/password-reset/
POST /api/v1/auth/password-reset/confirm/
GET  /api/v1/auth/me/
```

These endpoints are implemented in the accounts application.

### Authentication Guidelines

- Use short-lived access tokens.
- Support refresh token rotation.
- Blacklist rotated or logged-out refresh tokens.
- Validate token expiration.
- Protect private endpoints.
- Avoid exposing authentication tokens in logs.
- Define secure token storage for Angular and Flutter clients.

---

## 10. Authorization and Permissions

Authentication identifies the user.

Authorization determines what the user can access or modify.

Pellora supports the following roles:

| Role | Responsibility |
|---|---|
| Customer | Search services and manage own bookings |
| Provider | Manage business, services, staff, and bookings |
| Staff | Access permitted assigned work |
| Admin | Manage and monitor the platform |

### Permission Examples

| Operation | Customer | Provider | Staff | Admin |
|---|---:|---:|---:|---:|
| View public services | Yes | Yes | Yes | Yes |
| Create booking | Yes | Configurable | Configurable | Yes |
| View own bookings | Yes | Yes | Yes | Yes |
| Manage business services | No | Yes | No | Yes |
| Manage staff | No | Yes | No | Yes |
| Update assigned booking | No | Yes | Yes, if permitted | Yes |
| Manage platform users | No | No | No | Yes |

Permissions must be enforced in the backend.

Do not rely on hiding buttons or pages in Angular or Flutter as a security mechanism.

Always verify object ownership and business membership before allowing access.

---

## 11. Pagination

Collection endpoints should use pagination.

Example:

```http
GET /api/v1/bookings/?page=1&page_size=20
```

Example response:

```json
{
  "success": true,
  "message": "Bookings retrieved successfully.",
  "data": {
    "results": [],
    "pagination": {
      "count": 100,
      "next": "https://api.pellora.example/api/v1/bookings/?page=2",
      "previous": null
    }
  }
}
```

### Pagination Guidelines

- Use a default page size of 20.
- Allow a configurable maximum page size.
- Avoid returning unlimited collections.
- Use suitable pagination strategies for large datasets.
- Consider cursor pagination for frequently changing collections.

The backend should validate requested page sizes.

---

## 12. Filtering, Searching, and Sorting

Use query parameters for collection filtering.

### Filtering Example

```http
GET /api/v1/bookings/?status=confirmed
```

### Date Filtering

```http
GET /api/v1/bookings/?start_date=2026-12-15&end_date=2026-12-31
```

### Searching

```http
GET /api/v1/services/?search=haircut
```

### Sorting

```http
GET /api/v1/services/?ordering=price
```

Descending order:

```http
GET /api/v1/services/?ordering=-price
```

### Guidelines

- Document supported filters.
- Validate filter values.
- Restrict searchable fields.
- Restrict ordering fields.
- Add database indexes for frequently used filters.
- Avoid exposing internal database fields.

---

## 13. Date and Time Standards

Use ISO 8601 formats for dates and timestamps.

Date example:

```text
2026-12-15
```

UTC timestamp example:

```text
2026-12-15T10:30:00Z
```

Timezone-aware timestamp example:

```text
2026-12-15T16:00:00+05:30
```

### Booking Time Guidelines

- Store timestamps in UTC.
- Use timezone-aware datetime values.
- Maintain the business timezone.
- Display booking times in the relevant business timezone.
- Validate availability on the backend.
- Never trust a frontend-generated availability result without server-side validation.

---

## 14. Booking API Standards

Booking operations require additional validation because they affect provider availability and customer commitments.

### Create Booking

```http
POST /api/v1/bookings/
```

Example request:

```json
{
  "business": 10,
  "service": 25,
  "staff": 5,
  "booking_date": "2026-12-20",
  "start_time": "14:00:00",
  "location_type": "at_provider",
  "notes": "Please confirm the appointment."
}
```

Example response:

```json
{
  "success": true,
  "message": "Booking created successfully.",
  "data": {
    "id": 1001,
    "status": "requested",
    "booking_date": "2026-12-20",
    "start_time": "14:00:00"
  }
}
```

### Booking Status Values

```text
requested
confirmed
completed
cancelled
no_show
```

### Booking Location Values

```text
at_provider
at_customer_home
at_event_venue
```

### Booking Validation Requirements

The backend must validate:

1. The customer is authenticated.
2. The business exists and is active.
3. The service belongs to the selected business.
4. The selected staff member can perform the service.
5. The requested date is valid.
6. The requested time falls within availability.
7. The booking does not overlap another active booking.
8. The selected location type is supported.
9. Any required location information is provided.

### Concurrency Protection

Availability validation must happen inside a database transaction.

Use PostgreSQL constraints to prevent overlapping active bookings for the same staff member.

Application-level validation alone is not sufficient to prevent simultaneous booking conflicts.

If a conflict occurs, return:

```http
409 Conflict
```

Example:

```json
{
  "success": false,
  "message": "The selected time slot is no longer available.",
  "errors": {
    "booking": [
      "Please select another time slot."
    ]
  }
}
```

---

## 15. Idempotency

Use idempotency protection for operations where duplicate requests could create unwanted effects.

Important examples:

- Booking creation.
- Payment initiation in the future.
- Refund requests in the future.
- External notification dispatch.

For booking creation, the client may provide an idempotency key:

```http
Idempotency-Key: 8a2c7d9e-7f42-4a2d-9e5c-123456789abc
```

The backend should store and validate the key within an appropriate scope.

Repeated requests using the same key should not create duplicate bookings.

Idempotency behavior must be documented for each endpoint that supports it.

---

## 16. File Upload Standards

Use multipart form data for file uploads.

Example:

```http
POST /api/v1/businesses/10/images/
Content-Type: multipart/form-data
```

### Upload Guidelines

- Validate file type.
- Validate file size.
- Generate safe server-side filenames.
- Do not trust the original filename.
- Restrict upload permissions.
- Store files using suitable media storage.
- Prevent executable file uploads.
- Consider image processing and optimization.

Never expose private files through unrestricted public URLs.

---

## 17. API Versioning

Use URL-based versioning.

Example:

```text
/api/v1/
```

When introducing breaking changes, create a new version:

```text
/api/v2/
```

### Versioning Guidelines

- Avoid unnecessary breaking changes.
- Keep existing clients functional during migrations.
- Document deprecated endpoints.
- Communicate version changes.
- Remove deprecated endpoints only after an announced transition period.

Non-breaking additions should generally remain compatible with existing clients.

---

## 18. Rate Limiting

Configure DRF throttling for sensitive endpoints.

Important endpoints include:

- Login.
- Registration.
- Password reset.
- OTP verification, if implemented.
- Booking creation.
- Search endpoints.

Example configuration:

```python
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "100/hour",
        "user": "1000/hour",
    },
}
```

These values are starting examples, not final production limits.

Apply stricter endpoint-specific limits to authentication and other sensitive operations.

Rate limiting should also be considered at the reverse proxy or API gateway level.

---

## 19. OpenAPI Documentation

Use `drf-spectacular` to generate OpenAPI documentation.

Documentation endpoints:

```text
/api/schema/
/api/docs/
/api/redoc/
```

Every API endpoint should document:

- Endpoint URL.
- HTTP method.
- Authentication requirements.
- Required permissions.
- Path parameters.
- Query parameters.
- Request body.
- Successful responses.
- Error responses.
- Validation rules.

Use serializer annotations where needed to improve generated documentation.

Keep API documentation synchronized with implementation.

---

## 20. API Module Organization

Organize API endpoints according to Django applications.

Recommended structure:

```text
apps/
│
├── accounts/
│   ├── api/
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── permissions.py
│   │   └── urls.py
│
├── businesses/
│   ├── api/
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── permissions.py
│   │   └── urls.py
│
├── catalog/
│   ├── api/
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│
├── bookings/
│   ├── api/
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── permissions.py
│   │   └── urls.py
```

Keep business logic in service modules rather than placing complex workflows directly inside views or serializers.

---

## 21. API Testing Standards

Every API module should include tests for:

- Successful requests.
- Invalid request data.
- Authentication failures.
- Permission failures.
- Missing resources.
- Filtering and pagination.
- Business rule validation.
- Unexpected conflicts.
- Duplicate requests where idempotency applies.

Booking tests should additionally cover simultaneous booking attempts and database conflict handling.

Use DRF's `APITestCase` or `APIClient`, together with pytest and pytest-django where appropriate.

---

## 22. API Security Checklist

- [ ] Use HTTPS in production.
- [ ] Require authentication for protected endpoints.
- [ ] Enforce object-level permissions.
- [ ] Validate all incoming data.
- [ ] Apply rate limiting.
- [ ] Protect against duplicate booking requests.
- [ ] Avoid exposing sensitive information.
- [ ] Restrict file uploads.
- [ ] Configure CORS correctly.
- [ ] Keep dependencies updated.
- [ ] Log important security events.
- [ ] Never expose internal exceptions to clients.

---

## 23. Final Guidelines

- Keep API behavior consistent across all modules.
- Use RESTful resource naming.
- Use appropriate HTTP methods and status codes.
- Keep response and error formats predictable.
- Validate business rules in the backend.
- Protect booking operations against concurrency conflicts.
- Document endpoints using OpenAPI.
- Maintain compatibility between Angular, Flutter, and backend releases.
- Write tests before considering an endpoint complete.