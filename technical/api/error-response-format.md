# Error Response Format

## 1. Purpose

This document defines the standard error response format for Pellora's REST API.

Consistent error handling helps:

- Angular and Flutter clients interpret failures predictably.
- Users receive clear and actionable error messages.
- Developers diagnose API issues efficiently.
- Backend services distinguish validation failures from business conflicts.
- Monitoring systems classify application errors.
- Automated tests verify expected failure behavior.

All Django REST Framework endpoints should follow these conventions unless a documented exception is necessary.

## 2. Error handling architecture

Pellora uses Django REST Framework as its centralized API layer.

```mermaid
flowchart TD
    A["Angular / Flutter Request"] --> B["Django REST API"]
    B --> C["Authentication"]
    C --> D["Permissions"]
    D --> E["Request Validation"]
    E --> F["Business Logic"]
    F --> G["Database / External Services"]
    C --> H["Exception Handler"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["Standardized Error Response"]
    I --> J["Client Error Handler"]
    J --> K["User Feedback / Recovery"]
```

Errors should be handled at the appropriate layer.

The backend is responsible for returning safe, consistent error information. Client applications are responsible for interpreting those errors and presenting appropriate feedback.

## 3. Standard error response

Recommended JSON structure:

```json
{
  "success": false,
  "error": {
    "code": "validation_error",
    "message": "The submitted data is invalid.",
    "details": {}
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `success` | Boolean | Indicates whether the operation succeeded |
| `error` | Object | Contains error information |
| `error.code` | String | Stable machine-readable error identifier |
| `error.message` | String | Human-readable error summary |
| `error.details` | Object or array | Optional field-level or contextual information |

The `details` field may be omitted when no additional information is appropriate.

Error responses must not expose internal stack traces, database queries, credentials, or sensitive implementation details.

## 4. Error code conventions

Error codes should use lowercase `snake_case`.

Examples:

```text
validation_error
authentication_required
permission_denied
resource_not_found
slot_unavailable
invalid_status_transition
rate_limit_exceeded
internal_server_error
```

Requirements:

- Error codes must be stable across API releases where possible.
- Codes should describe the failure rather than the UI presentation.
- Different failure conditions should use distinguishable codes.
- Error codes should not contain sensitive information.
- Clients should use codes for programmatic handling.
- Human-readable messages may change without changing the code.

Avoid making client applications depend on exact error message wording.

## 5. HTTP status codes

The backend must return appropriate HTTP status codes.

| Status | Meaning | Example |
|---|---|---|
| 400 | Bad Request | Invalid request parameters |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated user lacks permission |
| 404 | Not Found | Resource does not exist or is inaccessible |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 409 | Conflict | Booking slot unavailable |
| 413 | Content Too Large | File exceeds upload limit |
| 415 | Unsupported Media Type | Unsupported content type |
| 422 | Unprocessable Content | Optional semantic validation convention |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected backend failure |
| 502 | Bad Gateway | Upstream service failure |
| 503 | Service Unavailable | Temporary service unavailability |
| 504 | Gateway Timeout | Upstream request timed out |

Pellora should adopt a consistent validation convention, particularly when choosing between HTTP 400 and 422.

Django REST Framework commonly uses HTTP 400 for serializer validation errors. The implementation should document any deliberate deviation.

## 6. Validation errors

Validation errors occur when submitted data does not satisfy the API contract.

### Example response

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

### Common validation failures

- Required field missing.
- Invalid email address.
- Invalid phone number.
- Invalid date or timestamp.
- Unsupported enumeration value.
- Negative price.
- Invalid duration.
- Invalid file type.
- Invalid relationship identifier.
- Field length exceeded.

### Requirements

- Return field-specific errors where practical.
- Use documented API field names.
- Keep messages understandable.
- Avoid exposing internal validation implementation.
- Support multiple errors for one field.
- Ensure clients can identify the affected field.

## 7. Authentication errors

Authentication errors occur when a request cannot be associated with a valid authenticated identity.

### Example response

```json
{
  "success": false,
  "error": {
    "code": "authentication_required",
    "message": "Authentication is required to access this resource."
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `authentication_required` | Authentication credentials are missing |
| `invalid_credentials` | Submitted login credentials are invalid |
| `invalid_token` | Access token is invalid |
| `token_expired` | Access token has expired |
| `refresh_token_invalid` | Refresh token is invalid or expired |
| `account_inactive` | Account cannot currently authenticate |

### Requirements

- Return HTTP 401 for authentication failures.
- Do not reveal whether an email address belongs to an account during login or recovery flows.
- Avoid exposing token contents.
- Apply configured JWT refresh and revocation behavior.
- Keep authentication errors separate from permission errors.

The exact error codes should match the configured authentication implementation.

## 8. Authorization errors

Authorization errors occur when an authenticated user attempts an operation they are not permitted to perform.

### Example response

```json
{
  "success": false,
  "error": {
    "code": "permission_denied",
    "message": "You do not have permission to perform this operation."
  }
}
```

Possible error codes:

- `permission_denied`
- `resource_access_denied`
- `admin_permission_denied`
- `provider_access_denied`
- `booking_access_denied`

### Requirements

- Return HTTP 403 when access is explicitly denied.
- Enforce permissions in the backend.
- Verify resource ownership.
- Apply role-specific access rules.
- Avoid leaking private resource details.
- Do not rely on frontend route guards as security controls.

Where revealing whether a resource exists would expose sensitive information, the backend may return HTTP 404 instead of HTTP 403.

## 9. Resource not found errors

A resource not found error occurs when the requested resource does not exist or is not visible to the requesting user.

### Example response

```json
{
  "success": false,
  "error": {
    "code": "resource_not_found",
    "message": "The requested resource could not be found."
  }
}
```

Possible error codes:

- `user_not_found`
- `provider_not_found`
- `staff_not_found`
- `service_not_found`
- `booking_not_found`
- `notification_not_found`
- `media_not_found`

Requirements:

- Return HTTP 404.
- Avoid exposing database identifiers or internal query information.
- Use consistent messages.
- Apply resource visibility rules.
- Avoid distinguishing inaccessible private resources from nonexistent resources when that distinction is sensitive.

## 10. Booking-related errors

Booking operations require additional error handling because they involve availability, scheduling, and state transitions.

### 10.1 Slot unavailable

Example:

```json
{
  "success": false,
  "error": {
    "code": "slot_unavailable",
    "message": "The selected time slot is no longer available."
  }
}
```

HTTP status:

```http
409 Conflict
```

Possible causes:

- Another booking has occupied the slot.
- Provider availability has changed.
- Staff availability has changed.
- The service is no longer bookable.
- A scheduling restriction prevents the booking.

The backend must revalidate availability when creating a booking.

An availability response shown earlier to the client does not guarantee that the slot remains available.

### 10.2 Invalid booking transition

Example:

```json
{
  "success": false,
  "error": {
    "code": "invalid_status_transition",
    "message": "The booking cannot be moved to the requested status."
  }
}
```

Possible causes:

- Attempting to complete a cancelled booking.
- Attempting to confirm a booking that is no longer eligible.
- Attempting to cancel an already completed booking.
- Attempting an unauthorized status transition.

### 10.3 Booking policy errors

Possible error codes:

- `booking_not_cancellable`
- `booking_time_in_past`
- `service_not_bookable`
- `provider_not_available`
- `staff_not_available`
- `location_not_supported`
- `booking_conflict`

The backend should return the most specific safe error code.

### 10.4 Booking error requirements

- Preserve existing booking records when an operation fails.
- Use database transactions for critical booking operations.
- Enforce overlap prevention in PostgreSQL.
- Handle concurrent requests safely.
- Use idempotency where appropriate.
- Avoid exposing another customer's booking information.
- Return enough information for the client to recover.

## 11. Rate limit errors

Rate limiting protects the API from excessive requests.

### Example response

```json
{
  "success": false,
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Too many requests. Please try again later."
  }
}
```

HTTP status:

```http
429 Too Many Requests
```

The response may include:

```http
Retry-After: 60
```

Requirements:

- Return HTTP 429 when the configured limit is exceeded.
- Include retry information when available.
- Avoid revealing internal throttling implementation.
- Apply appropriate limits to authentication, uploads, and sensitive operations.
- Ensure clients do not retry continuously.

Angular and Flutter clients should respect `Retry-After` when provided.

## 12. File upload errors

File upload endpoints may return specialized errors.

Example:

```json
{
  "success": false,
  "error": {
    "code": "file_type_not_allowed",
    "message": "The uploaded file type is not supported."
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `file_required` | No file was submitted |
| `file_type_not_allowed` | Unsupported file type |
| `file_too_large` | File exceeds configured size limit |
| `invalid_file_content` | File content is invalid |
| `unsafe_file` | File failed security validation |
| `storage_unavailable` | Storage service is unavailable |
| `media_access_denied` | User cannot access the media |

Requirements:

- Use appropriate HTTP status codes.
- Do not expose internal storage paths.
- Avoid returning uploaded file contents in error responses.
- Distinguish validation failures from temporary storage failures.

## 13. External integration errors

Pellora may depend on external services such as:

- Email delivery.
- Firebase Cloud Messaging.
- File storage.
- WhatsApp click-to-chat links.
- Future maps services.
- Future payment gateways.

External service failures should be normalized before reaching API clients.

Example:

```json
{
  "success": false,
  "error": {
    "code": "external_service_unavailable",
    "message": "The requested service is temporarily unavailable."
  }
}
```

Possible error codes:

- `external_service_unavailable`
- `external_service_timeout`
- `notification_delivery_failed`
- `file_storage_unavailable`
- `payment_processing_unavailable`

### Requirements

- Do not expose provider credentials.
- Avoid returning raw external provider responses.
- Distinguish temporary failures from permanent failures.
- Log provider-specific diagnostics securely.
- Retry transient operations where appropriate.
- Avoid retrying non-idempotent operations without protection.

For asynchronous notifications, an accepted API request does not necessarily mean that the external provider successfully delivered the message.

## 14. Server errors

Unexpected backend failures should return a generic response.

### Example

```json
{
  "success": false,
  "error": {
    "code": "internal_server_error",
    "message": "An unexpected error occurred. Please try again later."
  }
}
```

HTTP status:

```http
500 Internal Server Error
```

### Requirements

- Never expose stack traces to ordinary API clients.
- Log the original exception securely.
- Include a request identifier where available.
- Alert the appropriate operational team when required.
- Preserve useful diagnostic information in internal logs.
- Avoid returning database or infrastructure details.

Production error responses should be generic and safe.

## 15. Request correlation information

Error responses should support request tracing.

Example:

```http
X-Request-ID: req-123456789
```

The client can use the identifier when reporting an issue.

Where appropriate, the backend may include it in the response body:

```json
{
  "success": false,
  "error": {
    "code": "internal_server_error",
    "message": "An unexpected error occurred."
  },
  "request_id": "req-123456789"
}
```

Requirements:

- Use a safe request identifier.
- Include it in structured logs.
- Avoid exposing internal trace data.
- Never treat it as an authentication credential.

## 16. Angular error handling

Angular should use a centralized HTTP error-handling strategy.

Recommended structure:

```text
src/app/core/
├── errors/
│   ├── api-error.model.ts
│   ├── error-handler.service.ts
│   └── error-message.service.ts
└── interceptors/
    └── api-error.interceptor.ts
```

Example error model:

```typescript
export interface ApiErrorResponse {
  success: false;
  error: {
    code: string;
    message: string;
    details?: Record<string, string[]>;
  };
  request_id?: string;
}
```

### Angular responsibilities

- Normalize HTTP errors.
- Recognize common authentication failures.
- Handle expired access tokens according to the refresh strategy.
- Display useful validation messages.
- Handle booking conflicts.
- Respect rate-limit retry information.
- Avoid displaying raw server exceptions.
- Provide retry options only when appropriate.

An HTTP interceptor should not automatically retry every failed request.

State-changing operations require particular care because a network failure does not always mean the backend failed to process the request.

## 17. Flutter error handling

Flutter should centralize API error interpretation.

Recommended structure:

```text
lib/core/
├── errors/
│   ├── api_exception.dart
│   ├── api_error_model.dart
│   └── error_handler.dart
└── network/
    └── interceptors/
        └── error_interceptor.dart
```

Example model:

```dart
class ApiError {
  final String code;
  final String message;
  final Map<String, dynamic>? details;
  final String? requestId;

  const ApiError({
    required this.code,
    required this.message,
    this.details,
    this.requestId,
  });
}
```

### Flutter responsibilities

- Parse standardized API errors.
- Handle connection failures.
- Handle authentication expiration.
- Display field validation errors.
- Handle booking conflicts.
- Respect retry information.
- Avoid exposing internal exception details.
- Provide appropriate offline and retry feedback.

Mobile clients should distinguish network failures from API responses.

## 18. Network errors versus API errors

Not every failure contains an API error response.

### API errors

These occur when the server receives a request and returns an HTTP error.

Examples:

- HTTP 400.
- HTTP 401.
- HTTP 403.
- HTTP 404.
- HTTP 409.
- HTTP 500.

### Network errors

These occur when the client cannot reliably communicate with the server.

Examples:

- No internet connection.
- DNS resolution failure.
- Connection timeout.
- TLS connection failure.
- Connection interrupted.
- Client request timeout.

Network errors may not contain a response body.

Clients should provide appropriate fallback messages without assuming the backend returned a structured error.

## 19. Retry strategy

Retries should depend on the operation and error type.

| Failure | Recommended behavior |
|---|---|
| Validation error | Do not retry without correcting input |
| Authentication error | Refresh or reauthenticate according to policy |
| Permission error | Do not retry automatically |
| Not found | Do not retry automatically |
| Booking conflict | Refresh availability and request a new selection |
| Rate limit | Respect `Retry-After` |
| Temporary network failure | Retry safe operations where appropriate |
| Temporary upstream failure | Use bounded retries where appropriate |
| Unknown server failure | Avoid uncontrolled retries |

### Important considerations

- Use exponential backoff for eligible transient failures.
- Add jitter to reduce synchronized retry bursts.
- Limit retry attempts.
- Respect operation deadlines.
- Use idempotency for operations that may be repeated.
- Do not blindly retry booking creation or payment operations.

A timeout may occur after the backend has successfully processed a request. Clients should reconcile the result before submitting another state-changing request.

## 20. Backend implementation

The Django REST Framework backend should centralize exception normalization where appropriate.

Recommended responsibilities:

| Component | Responsibility |
|---|---|
| Serializers | Validate request data |
| Permissions | Reject unauthorized operations |
| Views | Coordinate request processing |
| Business services | Raise meaningful domain errors |
| Exception handler | Normalize API exceptions |
| Logging | Record internal diagnostics |
| Monitoring | Track error rates and operational failures |

A custom DRF exception handler may be used to standardize the error envelope.

Illustrative implementation:

```python
from rest_framework.views import exception_handler


def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)

    if response is None:
        return response

    response.data = {
        "success": False,
        "error": {
            "code": "api_error",
            "message": "The request could not be completed.",
            "details": response.data,
        },
    }

    return response
```

This is a simplified example.

A production implementation should map known exceptions to stable error codes, preserve appropriate status codes, normalize nested validation errors, and avoid leaking sensitive details.

Unexpected exceptions must also be handled safely by the application's production error-handling configuration.

## 21. Logging and monitoring

API errors should be observable without exposing sensitive information.

Recommended log fields:

```json
{
  "level": "ERROR",
  "event": "api_request_failed",
  "request_id": "req-123456789",
  "method": "POST",
  "path": "/api/v1/bookings/",
  "status_code": 409,
  "error_code": "slot_unavailable",
  "timestamp": "2026-12-17T03:30:00Z"
}
```

Monitoring should track:

- Error rate by endpoint.
- Error rate by HTTP status.
- Validation failure frequency.
- Authentication failures.
- Permission failures.
- Booking conflicts.
- Rate-limit events.
- External integration failures.
- Unexpected server exceptions.

Do not log:

- Passwords.
- Access or refresh tokens.
- Secret keys.
- Full payment credentials.
- Unnecessary personal information.
- Private file contents.

## 22. Error handling and user experience

Error messages should help users understand what happened and what they can do next.

Examples:

| Situation | Suggested user-facing message |
|---|---|
| Invalid form input | Please review the highlighted fields. |
| Session expired | Your session has expired. Please sign in again. |
| Booking slot unavailable | This time slot is no longer available. Please choose another time. |
| Network unavailable | Check your internet connection and try again. |
| Upload too large | The selected file exceeds the allowed size. |
| Temporary service failure | The service is temporarily unavailable. Please try again later. |
| Permission denied | You do not have permission to perform this action. |

Client applications may translate messages into supported languages.

Machine-readable error codes should remain stable and language-independent.

## 23. Testing checklist

### Response format

- [ ] All API errors follow the standard structure.
- [ ] Error codes are stable and documented.
- [ ] Messages are safe and understandable.
- [ ] Optional details are handled correctly.
- [ ] HTTP status codes are appropriate.
- [ ] Request identifiers are included where applicable.

### Validation and authentication

- [ ] Missing required fields return validation errors.
- [ ] Invalid fields return useful details.
- [ ] Invalid tokens return authentication errors.
- [ ] Expired tokens follow the refresh policy.
- [ ] Unauthorized roles receive permission errors.
- [ ] Private resource access does not leak information.

### Booking errors

- [ ] Unavailable slots return conflict errors.
- [ ] Invalid booking transitions are rejected.
- [ ] Concurrent booking requests are handled safely.
- [ ] Idempotent requests do not create duplicate bookings.
- [ ] Failed booking operations preserve data integrity.

### Client handling

- [ ] Angular normalizes API errors.
- [ ] Flutter normalizes API errors.
- [ ] Network failures are handled separately.
- [ ] Validation errors appear against relevant fields.
- [ ] Authentication errors follow the session policy.
- [ ] Rate limits are respected.
- [ ] Retries are bounded and operation-aware.

### Security and monitoring

- [ ] Stack traces are not exposed.
- [ ] Credentials are not logged.
- [ ] Sensitive data is excluded from error responses.
- [ ] Unexpected failures are logged.
- [ ] Error rates can be monitored.
- [ ] Request identifiers support troubleshooting.

## 24. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Request and Response Format](request-and-response-format.md)
- [Pagination, Filtering and Sorting](pagination-filtering-and-sorting.md)
- [Rate Limiting](rate-limiting.md)
- [API Security](api-security.md)
- [Backend Error Handling and Logging](../backend/error-handling-and-logging.md)
- [Frontend Error Handling](../frontend/error-handling.md)
- [Mobile Error Handling](../mobile/error-handling.md)
- [Monitoring and Logging](../monitoring/logging-strategy.md)

---

**Document status:** API error response specification.

**Important:** Error codes, response envelope, status-code conventions, retry behavior, and DRF exception handling are proposed standards. Finalize them centrally in the backend and keep the Angular, Flutter, and OpenAPI contracts aligned.