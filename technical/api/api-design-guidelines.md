# API Design Guidelines

## 1. Purpose

This document defines the REST API design standards for Pellora.

The goal is to make APIs:

- Consistent.
- Predictable.
- Secure.
- Easy to understand.
- Easy to test.
- Easy to maintain.
- Compatible with Angular and Flutter clients.

All backend API developers should follow these guidelines when creating or modifying endpoints.

## 2. API design principles

Pellora APIs follow these principles:

1. Use resource-oriented REST design.
2. Use standard HTTP methods.
3. Use plural resource names.
4. Use consistent URL naming.
5. Return appropriate HTTP status codes.
6. Validate all incoming data on the backend.
7. Use consistent response structures.
8. Document endpoints through OpenAPI.
9. Apply authentication and authorization consistently.
10. Avoid exposing internal implementation details.
11. Design for backward compatibility.
12. Keep business logic outside presentation-specific code.

## 3. Base URL structure

Pellora uses URL-based API versioning.

General structure:

```text
https://api.example.com/api/v1/<resource>/
```

Examples:

```text
/api/v1/auth/
/api/v1/users/
/api/v1/providers/
/api/v1/services/
/api/v1/availability/
/api/v1/bookings/
```

The production hostname is illustrative and will be configured during deployment.

## 4. URL naming conventions

Use lowercase, plural resource names.

Recommended:

```text
/api/v1/providers/
/api/v1/bookings/
/api/v1/services/
```

Avoid:

```text
/api/v1/getProviders/
/api/v1/Booking/
/api/v1/service-list/
```

### Naming rules

- Use lowercase letters.
- Use plural nouns for collections.
- Use hyphens only when necessary for compound resource names.
- Use trailing slashes consistently according to Django REST Framework routing configuration.
- Avoid unnecessary verbs in resource paths.
- Keep nested resources shallow where practical.

## 5. Resource-oriented design

Endpoints should represent business resources.

Examples:

| Resource | Endpoint |
|---|---|
| Users | `/api/v1/users/` |
| Providers | `/api/v1/providers/` |
| Staff | `/api/v1/staff/` |
| Services | `/api/v1/services/` |
| Bookings | `/api/v1/bookings/` |
| Notifications | `/api/v1/notifications/` |

A collection endpoint represents multiple resources.

An individual resource endpoint uses its identifier.

Example:

```text
GET /api/v1/providers/
GET /api/v1/providers/123/
```

## 6. HTTP methods

Use HTTP methods according to their intended semantics.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve resources | `GET /bookings/` |
| POST | Create a resource or execute a defined operation | `POST /bookings/` |
| PUT | Replace a resource representation | `PUT /users/123/` |
| PATCH | Partially update a resource | `PATCH /users/123/` |
| DELETE | Delete a resource where permitted | `DELETE /users/123/` |

### 6.1 GET

Use GET to retrieve information.

Example:

```http
GET /api/v1/providers/123/
```

GET requests should not modify business data.

### 6.2 POST

Use POST to create resources.

Example:

```http
POST /api/v1/bookings/
```

POST may also be used for explicitly defined actions that do not map naturally to ordinary resource updates.

### 6.3 PUT

Use PUT when replacing a resource representation.

Clients should provide the fields required by the replacement contract.

### 6.4 PATCH

Use PATCH for partial updates.

Example:

```http
PATCH /api/v1/bookings/123/
```

Only permitted fields should be editable.

### 6.5 DELETE

Use DELETE when resource deletion is allowed.

For important business records such as bookings, cancellation may be more appropriate than permanent deletion.

Deletion and retention rules must be enforced by the backend.

## 7. HTTP status codes

Use standard HTTP status codes.

| Status | Meaning | Example |
|---|---|---|
| 200 | OK | Successful retrieval or update |
| 201 | Created | Resource created |
| 202 | Accepted | Operation accepted for asynchronous processing |
| 204 | No Content | Successful operation without response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or invalid |
| 403 | Forbidden | Permission denied |
| 404 | Not Found | Resource does not exist or is not accessible |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 409 | Conflict | Booking conflict |
| 415 | Unsupported Media Type | Unsupported request format |
| 422 | Unprocessable Content | Optional semantic validation convention |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Temporary service unavailability |

Use a consistent mapping between business errors and HTTP responses.

## 8. Request format

JSON should be the default request format for ordinary API operations.

Example:

```http
POST /api/v1/bookings/
Content-Type: application/json
Authorization: Bearer <access_token>
```

```json
{
  "provider_id": 123,
  "service_id": 45,
  "staff_id": 9,
  "start_time": "2026-12-20T10:00:00Z",
  "location_type": "at_provider"
}
```

The example illustrates a possible booking request. Actual fields and validation requirements must follow the implemented booking model.

### Request guidelines

- Use descriptive field names.
- Use consistent naming conventions.
- Validate required fields.
- Reject unsupported fields where appropriate.
- Avoid accepting client-controlled ownership fields without authorization checks.
- Validate identifiers and relationships.
- Validate timestamps and timezone assumptions.
- Use decimal-safe representations for monetary values.

## 9. Response format

API responses should be predictable.

Example resource response:

```json
{
  "id": 123,
  "name": "Example Provider",
  "status": "active"
}
```

Collection responses may include pagination metadata.

Example:

```json
{
  "count": 100,
  "next": "https://api.example.com/api/v1/providers/?page=2",
  "previous": null,
  "results": [
    {
      "id": 123,
      "name": "Example Provider"
    }
  ]
}
```

The exact response envelope should be standardized across endpoints rather than introduced inconsistently.

## 10. Field naming conventions

Use consistent field naming across the API.

Recommended conventions:

- `snake_case` for JSON fields.
- Clear and descriptive names.
- Consistent identifier naming.
- Explicit timestamp field names.
- Consistent boolean naming.

Examples:

```json
{
  "provider_id": 123,
  "service_id": 45,
  "is_active": true,
  "start_time": "2026-12-20T10:00:00Z",
  "created_at": "2026-12-16T10:00:00Z"
}
```

Avoid mixing naming conventions such as:

```json
{
  "providerId": 123,
  "service_id": 45,
  "createdAt": "2026-12-16T10:00:00Z"
}
```

## 11. Filtering, sorting, and searching

Collection endpoints should support query parameters where appropriate.

Example:

```text
GET /api/v1/bookings/?status=confirmed
GET /api/v1/services/?provider_id=123
GET /api/v1/providers/?search=beauty
GET /api/v1/bookings/?ordering=-created_at
```

Guidelines:

- Use query parameters for filtering.
- Use a documented search parameter.
- Allowlist sortable fields.
- Define default ordering.
- Validate filter values.
- Apply authorization before returning filtered results.
- Avoid exposing unrestricted database query capabilities.

## 12. Pagination

Collection endpoints should use pagination when datasets may become large.

Possible strategies include:

- Page-number pagination.
- Limit-offset pagination.
- Cursor pagination.

The appropriate strategy depends on endpoint behavior and dataset characteristics.

Pagination should define:

- Default page size.
- Maximum page size.
- Navigation metadata.
- Ordering behavior.
- Invalid parameter handling.

Avoid returning unbounded collections for large resources.

## 13. Authentication and authorization

Protected endpoints must enforce backend authentication and authorization.

Pellora uses JWT authentication through Simple JWT.

Example:

```http
Authorization: Bearer <access_token>
```

Guidelines:

- Require authentication for protected operations.
- Validate the authenticated user's identity.
- Apply role-based permissions.
- Enforce object-level ownership.
- Prevent unauthorized resource enumeration.
- Never trust client-supplied role information.
- Never rely exclusively on frontend route guards.

Public endpoints should be explicitly identified.

## 14. Validation standards

All client input must be validated on the backend.

Validation should cover:

- Required fields.
- Data types.
- String lengths.
- Numeric ranges.
- Valid identifiers.
- Foreign-key relationships.
- Date and time formats.
- Business-specific rules.
- Allowed enumeration values.
- File type and size where applicable.

Example:

```python
from rest_framework import serializers


class BookingRequestSerializer(serializers.Serializer):
    provider_id = serializers.IntegerField()
    service_id = serializers.IntegerField()
    start_time = serializers.DateTimeField()
    location_type = serializers.ChoiceField(
        choices=[
            "at_provider",
            "at_customer_home",
            "at_event_venue",
        ]
    )
```

This is an illustrative serializer. Actual validation should also verify ownership, service availability, staff assignment, and booking conflicts through backend business logic.

## 15. Booking API design

Booking endpoints require additional care because they affect scheduling and business operations.

Guidelines:

- Validate availability before creating a booking.
- Revalidate availability during the booking transaction.
- Prevent overlapping active bookings for the same staff member.
- Enforce valid booking status transitions.
- Validate booking location.
- Calculate authoritative pricing on the backend.
- Avoid trusting client-supplied prices.
- Use idempotency protection where appropriate.
- Return clear conflict responses.

Supported booking statuses:

```text
requested
confirmed
completed
cancelled
no_show
```

Supported location types:

```text
at_provider
at_customer_home
at_event_venue
```

A booking conflict may return:

```http
409 Conflict
```

## 16. Date and time conventions

Pellora stores booking timestamps in UTC.

API timestamps should use ISO 8601 representations.

Example:

```text
2026-12-20T10:00:00Z
```

Guidelines:

- Use timezone-aware timestamps.
- Store canonical timestamps in UTC.
- Convert timestamps for display using the relevant business timezone.
- Use the provider's configured timezone where applicable.
- Use Asia/Kolkata as the default business timezone when no other timezone is configured.
- Validate ambiguous local times carefully.
- Avoid relying on the client's device timezone for business calculations.

## 17. Monetary values

Monetary values must use decimal-safe handling.

Guidelines:

- Avoid floating-point arithmetic for money.
- Calculate authoritative prices on the backend.
- Define currency explicitly.
- Document rounding rules.
- Validate discounts and additional charges.
- Preserve the agreed booking price where business rules require it.

Example:

```json
{
  "amount": "1500.00",
  "currency": "INR"
}
```

This is an illustrative representation.

## 18. Idempotency

Idempotency prevents duplicate execution of operations when clients retry requests.

It is particularly important for:

- Booking creation.
- Payment operations if introduced.
- Refund operations if introduced.
- External integration requests.
- Other operations with significant side effects.

Example header:

```http
Idempotency-Key: 4f6f5d7c-example
```

The backend should define:

- Which endpoints support idempotency.
- How keys are scoped.
- How long keys remain valid.
- How request payload conflicts are handled.
- How concurrent requests using the same key behave.

A header alone does not provide idempotency. The backend must implement durable deduplication behavior.

## 19. Error handling

API errors should use consistent structures.

Example:

```json
{
  "detail": "The requested booking time is unavailable.",
  "code": "booking_conflict"
}
```

Validation errors may include field-specific information:

```json
{
  "detail": "The submitted data is invalid.",
  "errors": {
    "start_time": [
      "The requested time is invalid."
    ]
  }
}
```

Guidelines:

- Use stable error codes.
- Provide useful but safe messages.
- Avoid exposing stack traces.
- Avoid exposing SQL errors.
- Avoid leaking internal implementation details.
- Keep error structures consistent.

## 20. API security guidelines

Every endpoint should be reviewed for:

- Authentication requirements.
- Authorization requirements.
- Object ownership.
- Input validation.
- Output field exposure.
- Rate limiting.
- Sensitive information.
- Abuse potential.
- Resource consumption.
- File upload security.
- External service interactions.

Additional requirements:

- Enforce HTTPS in deployed environments.
- Configure CORS explicitly.
- Apply CSRF protection when cookie-based authentication is used.
- Validate webhook signatures.
- Protect against mass assignment.
- Avoid unrestricted object access.

## 21. API documentation

Every endpoint should be documented using OpenAPI.

Documentation should include:

- Endpoint path.
- HTTP method.
- Description.
- Authentication requirements.
- Permissions.
- Path parameters.
- Query parameters.
- Request body.
- Response schema.
- Error responses.
- Examples.

Use `drf-spectacular` to generate and maintain the API schema.

Documentation must reflect actual backend behavior.

## 22. API testing requirements

API tests should verify:

- Correct HTTP methods.
- Correct status codes.
- Request validation.
- Response structures.
- Authentication.
- Authorization.
- Object ownership.
- Filtering and pagination.
- Error responses.
- Booking conflict handling.
- Idempotency behavior.
- Rate limiting.
- API version compatibility.

Critical booking concurrency behavior must be tested using PostgreSQL.

## 23. Design review checklist

Before approving a new endpoint:

- [ ] Endpoint represents a clear business resource or operation.
- [ ] URL follows naming conventions.
- [ ] HTTP method is appropriate.
- [ ] Request schema is documented.
- [ ] Response schema is documented.
- [ ] HTTP status codes are appropriate.
- [ ] Input validation is implemented.
- [ ] Authentication requirements are defined.
- [ ] Authorization requirements are defined.
- [ ] Object ownership is checked.
- [ ] Error responses are consistent.
- [ ] Pagination is considered.
- [ ] Filtering and sorting are controlled.
- [ ] Sensitive fields are protected.
- [ ] Idempotency is considered where necessary.
- [ ] OpenAPI documentation is updated.
- [ ] API tests are implemented.
- [ ] Backward compatibility is reviewed.

## 24. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Versioning](api-versioning.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [Pagination, Filtering, and Sorting](pagination-filtering-and-sorting.md)
- [Rate Limiting](rate-limiting.md)
- [API Security](api-security.md)
- [API Testing](api-testing.md)
- [Backend API Standards](../backend/api-standards.md)

---

**Document status:** API design and implementation standard.

**Important:** Examples are illustrative. Final request fields, response structures, endpoint paths, and status-code conventions must be aligned with the implemented Django REST Framework API.