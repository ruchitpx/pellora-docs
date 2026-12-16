# Request and Response Format

## 1. Purpose

This document defines the standard request and response formats used by Pellora's REST API.

Consistent API formatting helps:

- Simplify Angular and Flutter API integration.
- Standardize backend serializer behavior.
- Improve error handling.
- Make API documentation easier to maintain.
- Reduce client-side conditional logic.
- Improve automated testing.
- Provide predictable communication between frontend applications and the backend.

All API modules should follow these conventions unless an endpoint has a documented reason to use a different format.

## 2. API communication architecture

Pellora uses a centralized REST API built with Django REST Framework.

```mermaid id="f9v1x2"
flowchart TD
    A["Angular Web Client"] --> D["Django REST API"]
    B["Flutter Mobile Client"] --> D
    C["Admin Interface"] --> D
    D --> E["Authentication"]
    E --> F["Validation"]
    F --> G["Business Logic"]
    G --> H["PostgreSQL"]
    G --> I["External Integrations"]
    D --> J["Standardized JSON Response"]
```

The backend is responsible for validating requests, applying business rules, and returning consistent responses.

## 3. Base API URL

The API uses versioned URL paths.

Local development:

```text
http://localhost:8000/api/v1/
```

Illustrative staging URL:

```text
https://staging-api.example.com/api/v1/
```

Illustrative production URL:

```text
https://api.example.com/api/v1/
```

The production hostname has not been finalized.

## 4. Request conventions

### 4.1 HTTP methods

Use standard HTTP methods according to the operation.

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or execute explicit actions |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete or deactivate a resource |

Examples:

```http
GET /api/v1/providers/
POST /api/v1/bookings/
GET /api/v1/bookings/9001/
PATCH /api/v1/providers/me/
DELETE /api/v1/media/7001/
```

The backend should use methods consistently and avoid unnecessary state-changing GET requests.

### 4.2 Request headers

Common request headers:

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>
```

For multipart file uploads:

```http
Accept: application/json
Content-Type: multipart/form-data
Authorization: Bearer <access_token>
```

The HTTP client should generate the multipart boundary automatically.

Do not manually set an incomplete multipart content type without the required boundary.

### 4.3 Authentication header

Authenticated requests should include the access token according to the configured JWT authentication strategy.

Example:

```http
Authorization: Bearer eyJhbGciOi...
```

The example token is illustrative.

Never log, commit, or expose real authentication tokens.

### 4.4 Request body format

JSON is the default format for structured API requests.

Example:

```json
{
  "business_name": "Glow Beauty Studio",
  "description": "Beauty and grooming services.",
  "is_active": true
}
```

Request bodies should:

- Use valid JSON.
- Use consistent field naming.
- Include only fields accepted by the endpoint.
- Avoid sending server-managed fields.
- Use correct data types.
- Avoid unnecessary null values.
- Follow documented validation rules.

## 5. Naming conventions

Pellora should use `snake_case` for JSON field names.

Example:

```json
{
  "first_name": "Ravi",
  "last_name": "Shah",
  "phone_number": "+919876543210",
  "created_at": "2026-12-17T03:30:00Z"
}
```

Avoid inconsistent alternatives such as:

```json
{
  "firstName": "Ravi",
  "phoneNumber": "+919876543210"
}
```

The same field naming convention should be used across backend serializers, OpenAPI schemas, Angular interfaces, and Flutter models.

## 6. Standard success response

Successful JSON responses should use a consistent envelope where appropriate.

Recommended structure:

```json
{
  "success": true,
  "message": "Operation completed successfully.",
  "data": {}
}
```

Fields:

| Field | Type | Description |
|---|---|---|
| `success` | Boolean | Indicates successful processing |
| `message` | String | Human-readable result message |
| `data` | Object or array | Returned resource or result |

The `message` field may be omitted for endpoints where it adds no useful information.

The exact response envelope should be implemented consistently through shared DRF response conventions.

## 7. Single-resource response

For an endpoint returning one resource:

```json
{
  "success": true,
  "data": {
    "id": 501,
    "name": "Premium Hair Styling",
    "description": "Professional hair styling service.",
    "duration_minutes": 60,
    "price": "1200.00",
    "currency": "INR",
    "is_active": true
  }
}
```

Requirements:

- Include the resource identifier.
- Return only permitted fields.
- Use stable field names.
- Use consistent data types.
- Avoid exposing internal database information.

## 8. Collection response

For endpoints returning multiple resources:

```json
{
  "success": true,
  "data": [
    {
      "id": 501,
      "name": "Premium Hair Styling",
      "price": "1200.00"
    },
    {
      "id": 502,
      "name": "Hair Treatment",
      "price": "1800.00"
    }
  ]
}
```

Collection responses should support pagination when the result set may grow.

## 9. Paginated response

Paginated endpoints should return a consistent pagination structure.

Example:

```json
{
  "success": true,
  "data": [
    {
      "id": 501,
      "name": "Premium Hair Styling"
    },
    {
      "id": 502,
      "name": "Hair Treatment"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 45,
    "total_pages": 3,
    "next": "https://api.example.com/api/v1/services/?page=2",
    "previous": null
  }
}
```

Pagination fields:

| Field | Description |
|---|---|
| `page` | Current page |
| `page_size` | Number of records per page |
| `total` | Total matching records |
| `total_pages` | Total number of pages |
| `next` | URL for next page, if available |
| `previous` | URL for previous page, if available |

The exact pagination structure should be implemented consistently across list endpoints.

The backend must enforce a maximum page size.

## 10. Empty collection response

When no records match a valid request, return an empty collection rather than treating the result as an error.

Example:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 0,
    "total_pages": 0,
    "next": null,
    "previous": null
  }
}
```

An empty collection is a valid API result.

## 11. Field data types

Use consistent data types across API resources.

| Data | Recommended representation | Example |
|---|---|---|
| Identifier | Integer or UUID string, consistently chosen | `501` |
| Text | String | `"Hair Styling"` |
| Boolean | Boolean | `true` |
| Count | Integer | `12` |
| Money | Decimal string | `"1200.00"` |
| Date | ISO 8601 date | `"2026-12-17"` |
| Timestamp | ISO 8601 timestamp | `"2026-12-17T03:30:00Z"` |
| Duration | Integer minutes | `60` |
| URL | String | `"https://example.com/image.webp"` |
| Optional value | `null` when meaningful | `null` |
| Collection | Array | `[]` |

Avoid using floating-point numbers for financial amounts.

## 12. Date and time format

Pellora stores timestamps in UTC.

API timestamps should use ISO 8601 format.

Example:

```json
{
  "start_time": "2026-12-17T03:30:00Z",
  "end_time": "2026-12-17T04:30:00Z",
  "timezone": "Asia/Kolkata"
}
```

An offset-aware timestamp may also be accepted where documented:

```json
{
  "start_time": "2026-12-17T09:00:00+05:30"
}
```

Requirements:

- Accept valid timezone-aware input.
- Normalize timestamps to UTC for persistence.
- Avoid ambiguous local timestamps.
- Include timezone context where local scheduling matters.
- Display appointment times in the appropriate provider or business timezone.
- Use Asia/Kolkata as the default timezone where no business-specific timezone is configured.

Date-only filters must define which timezone determines the date boundary.

## 13. Money and currency format

Money should use decimal-safe representations.

Example:

```json
{
  "price": "1200.00",
  "currency": "INR"
}
```

Requirements:

- Represent money using decimal strings in API responses.
- Avoid floating-point arithmetic for financial values.
- Include currency where monetary values are returned.
- Calculate authoritative amounts on the backend.
- Preserve booking price snapshots where applicable.

Clients must not be trusted to calculate final booking prices.

## 14. Null and optional fields

Optional fields should use consistent null handling.

Example:

```json
{
  "staff_id": null,
  "customer_notes": null,
  "cancelled_at": null
}
```

Guidelines:

- Use `null` when a field exists but has no value.
- Omit fields that are not part of the response contract.
- Do not use empty strings as substitutes for missing values unless the field specifically requires them.
- Document whether null is accepted during updates.
- Distinguish between omitted PATCH fields and explicitly null fields.

For example:

```json
{
  "customer_notes": null
}
```

may mean clearing an existing value, while omitting `customer_notes` means leaving it unchanged.

## 15. Boolean field conventions

Boolean fields should use actual JSON boolean values.

Correct:

```json
{
  "is_active": true,
  "is_read": false
}
```

Avoid string representations:

```json
{
  "is_active": "true",
  "is_read": "false"
}
```

Use consistent names such as:

- `is_active`
- `is_verified`
- `is_read`
- `is_available`

## 16. Enumeration values

Fields with a fixed set of supported values should use stable identifiers.

Example booking:

```json
{
  "status": "confirmed"
}
```

Supported booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Supported booking location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Enumeration values should be:

- Consistent across clients.
- Documented in OpenAPI.
- Validated by the backend.
- Independent of translated display labels.

Frontend applications may display more readable labels, but they must send the documented identifiers.

## 17. Validation error response

Validation errors should follow a consistent structure.

Example:

```json
{
  "success": false,
  "error": {
    "code": "validation_error",
    "message": "The submitted data is invalid.",
    "details": {
      "email": [
        "Enter a valid email address."
      ],
      "phone_number": [
        "This field is required."
      ]
    }
  }
}
```

Requirements:

- Include a stable error code.
- Provide a readable general message.
- Include field-specific details where appropriate.
- Avoid exposing internal exception details.
- Keep error structures predictable.

Field errors should use API field names rather than client-specific display labels.

## 18. Action response format

Some endpoints execute business actions rather than returning ordinary resource data.

Examples:

- Confirm booking.
- Cancel booking.
- Mark notification as read.
- Approve provider.
- Suspend user.

Recommended response:

```json
{
  "success": true,
  "message": "Booking confirmed successfully.",
  "data": {
    "id": 9001,
    "status": "confirmed"
  }
}
```

Action endpoints should return enough information for clients to update their interfaces without requiring unnecessary additional requests.

## 19. File upload response format

File uploads use multipart requests but may return JSON responses.

Example:

```json
{
  "success": true,
  "message": "File uploaded successfully.",
  "data": {
    "id": 7001,
    "file_name": "profile-image.webp",
    "mime_type": "image/webp",
    "file_size": 180240,
    "file_url": "https://media.example.com/profiles/7001.webp"
  }
}
```

Requirements:

- Validate the actual file content.
- Return safe file metadata.
- Apply access control.
- Avoid exposing internal storage credentials or private storage keys.

## 20. HTTP status codes

The backend should use appropriate HTTP status codes.

| Status | Meaning | Example |
|---|---|---|
| 200 | OK | Successful retrieval or update |
| 201 | Created | Resource successfully created |
| 202 | Accepted | Asynchronous operation accepted |
| 204 | No Content | Successful deletion without response body |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated user lacks permission |
| 404 | Not Found | Resource does not exist or is inaccessible |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 409 | Conflict | Booking slot unavailable or state conflict |
| 413 | Content Too Large | Upload exceeds configured limit |
| 415 | Unsupported Media Type | Unsupported request content type |
| 422 | Unprocessable Content | Optional semantic validation convention |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 502 | Bad Gateway | Upstream service failure |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream request timed out |

The implementation should choose a consistent validation status convention, particularly between 400 and 422.

## 21. Request identifiers and tracing

The API should support request correlation identifiers.

Example:

```http
X-Request-ID: req-123456789
```

A request identifier helps correlate:

- Client errors.
- Backend logs.
- Database operations.
- Background tasks.
- External integration calls.

Requirements:

- Accept or generate a safe request identifier.
- Include it in relevant response headers.
- Include it in structured logs.
- Propagate correlation context where appropriate.
- Never use request IDs as authentication credentials.

## 22. Content negotiation

JSON is the standard API response format.

Recommended headers:

```http
Accept: application/json
```

The backend should reject unsupported content types with an appropriate HTTP response.

Multipart endpoints should explicitly document their accepted content types.

The API should not return HTML error pages to ordinary JSON API clients unless a documented infrastructure-level response requires it.

## 23. Angular integration conventions

The Angular application should use shared API infrastructure.

Recommended structure:

```text
src/app/core/
├── api/
│   ├── api-client.service.ts
│   ├── api-response.model.ts
│   ├── api-error.model.ts
│   └── api-interceptor.ts
├── models/
└── services/
```

Example response interface:

```typescript
export interface ApiResponse<T> {
  success: boolean;
  message?: string;
  data: T;
}
```

Example paginated response:

```typescript
export interface PaginatedResponse<T> {
  success: boolean;
  data: T[];
  pagination: {
    page: number;
    page_size: number;
    total: number;
    total_pages: number;
    next: string | null;
    previous: string | null;
  };
}
```

Angular services should use typed responses.

HTTP interceptors may handle common headers, authentication, and error normalization.

## 24. Flutter integration conventions

The Flutter application should use shared API models and response parsing.

Recommended structure:

```text
lib/core/
├── network/
│   ├── api_client.dart
│   ├── api_response.dart
│   ├── api_error.dart
│   └── interceptors/
└── models/
```

Example model:

```dart
class ApiResponse<T> {
  final bool success;
  final String? message;
  final T? data;

  const ApiResponse({
    required this.success,
    this.message,
    this.data,
  });
}
```

The actual parsing implementation should handle generic data types safely.

Flutter API services should:

- Parse JSON consistently.
- Handle nullable values.
- Convert timestamps safely.
- Handle decimal monetary values without losing precision.
- Normalize errors.
- Avoid exposing authentication tokens.

## 25. Backend implementation conventions

The Django REST Framework backend should centralize reusable response and validation behavior where appropriate.

Recommended responsibilities:

- Serializers validate incoming data.
- Permissions enforce access.
- Business services apply domain rules.
- Views coordinate HTTP requests and responses.
- Exception handlers normalize errors.
- Pagination classes standardize collection responses.
- OpenAPI schemas document the contract.

Avoid duplicating business logic in serializers, views, and frontend clients.

A consistent response format should not force every endpoint into an unnecessary custom abstraction.

DRF's built-in response and pagination behavior may be retained where it provides a clearer or more maintainable implementation.

## 26. API response security

API responses must not expose:

- Password hashes.
- Access or refresh tokens unnecessarily.
- Internal storage credentials.
- Database connection details.
- Secret keys.
- Internal exception stack traces.
- Sensitive provider credentials.
- Private customer information without authorization.

Additional requirements:

- Use field-level serializers.
- Enforce object-level permissions.
- Avoid mass assignment.
- Validate all client input.
- Apply rate limiting.
- Use HTTPS outside local development.

## 27. Testing checklist

### Request formatting

- [ ] Requests use documented HTTP methods.
- [ ] JSON bodies follow snake_case conventions.
- [ ] Required headers are validated.
- [ ] Unsupported content types are rejected.
- [ ] Optional and null values behave consistently.
- [ ] Enum values are validated.

### Response formatting

- [ ] Success responses follow the documented convention.
- [ ] Resource responses use consistent fields.
- [ ] Collection responses are predictable.
- [ ] Pagination metadata is correct.
- [ ] Empty collections are returned correctly.
- [ ] Validation errors follow the standard structure.
- [ ] HTTP status codes are appropriate.

### Data handling

- [ ] Timestamps use ISO 8601.
- [ ] UTC persistence is maintained.
- [ ] Timezone-aware scheduling works.
- [ ] Money uses decimal-safe representations.
- [ ] Boolean fields use JSON booleans.
- [ ] Nullable fields are handled correctly.

### Client integration

- [ ] Angular models match API contracts.
- [ ] Flutter models match API contracts.
- [ ] Authentication headers are applied correctly.
- [ ] API errors are normalized.
- [ ] Pagination is handled consistently.
- [ ] File uploads use multipart requests.

### Security

- [ ] Sensitive fields are excluded.
- [ ] Authentication is enforced.
- [ ] Authorization is enforced.
- [ ] Invalid input is rejected.
- [ ] Request identifiers are safe.
- [ ] Error messages do not leak internal information.

## 28. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [API Versioning](api-versioning.md)
- [Error Response Format](error-response-format.md)
- [Pagination, Filtering and Sorting](pagination-filtering-and-sorting.md)
- [OpenAPI and Swagger](openapi-and-swagger.md)
- [Backend API Standards](../backend/api-standards.md)
- [Frontend API Integration](../frontend/api-integration.md)
- [Mobile API Integration](../mobile/api-integration.md)
- [Backend Error Handling and Logging](../backend/error-handling-and-logging.md)

---

**Document status:** API request and response standards.

**Important:** The response envelope, pagination fields, validation error structure, request identifier header, and status-code conventions are proposed standards. Finalize them centrally in the Django REST Framework implementation and document the resulting contract in OpenAPI.