# Error Handling and Logging

## 1. Overview

Pellora must handle application errors consistently across the backend API and its connected clients.

The error-handling system should:

- Return predictable API error responses.
- Validate incoming data.
- Handle business rule violations.
- Handle database errors.
- Protect sensitive information.
- Record application failures.
- Support debugging and monitoring.
- Help developers identify and resolve issues.

Error handling must be implemented centrally wherever possible.

---

## 2. Error Handling Architecture

```mermaid
flowchart TD
    A["Incoming API Request"] --> B["Django REST Framework"]
    B --> C["Authentication and Validation"]
    C --> D["Business Service"]
    D --> E["Database / External Service"]

    E --> F{"Error Occurred?"}
    F -->|No| G["Return Success Response"]
    F -->|Yes| H["Exception Handler"]

    H --> I["Classify Error"]
    I --> J["Log Error"]
    J --> K["Format API Response"]
    K --> L["Return HTTP Error Response"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Serializer | Input validation |
| Permission Class | Authorization errors |
| Service Layer | Business rule errors |
| Exception Handler | Consistent API error responses |
| Logger | Record application events |
| Monitoring | Detect and report failures |

---

## 3. Error Categories

Pellora should distinguish between different error categories.

| Category | Example | HTTP Status |
|---|---|---|
| Validation | Invalid booking date | 400 |
| Authentication | Invalid JWT token | 401 |
| Authorization | User lacks permission | 403 |
| Not Found | Booking does not exist | 404 |
| Conflict | Booking slot unavailable | 409 |
| Rate Limit | Too many login attempts | 429 |
| External Service | Email provider unavailable | 503 |
| Internal Error | Unexpected application failure | 500 |

Use appropriate HTTP status codes based on the actual error.

---

## 4. Standard API Error Response

All API errors should follow a consistent structure.

Example:

```json
{
  "success": false,
  "message": "Validation failed.",
  "errors": {
    "booking_date": [
      "The selected date is invalid."
    ],
    "staff": [
      "The selected staff member is unavailable."
    ]
  }
}
```

### Response Fields

| Field | Description |
|---|---|
| `success` | Indicates request failure |
| `message` | Human-readable error message |
| `errors` | Field-level or general error details |

For unexpected server errors, do not expose internal exception messages or stack traces.

---

## 5. Custom Exception Handler

Django REST Framework supports centralized exception handling.

Recommended structure:

```text
config/
    exceptions.py
```

Example:

```python
from rest_framework.views import (
    exception_handler as drf_exception_handler,
)


def custom_exception_handler(exc, context):
    response = drf_exception_handler(
        exc,
        context,
    )

    if response is None:
        return None

    response.data = {
        "success": False,
        "message": "Request failed.",
        "errors": response.data,
    }

    return response
```

Configure it in Django settings:

```python
REST_FRAMEWORK = {
    "EXCEPTION_HANDLER": (
        "config.exceptions.custom_exception_handler"
    ),
}
```

This is a starting example. The production implementation should classify exceptions and provide appropriate messages without exposing sensitive information.

---

## 6. Custom Business Exceptions

Business logic should use meaningful application exceptions.

Recommended structure:

```text
common/
    exceptions.py
```

Example:

```python
class PelloraException(Exception):
    default_message = "An application error occurred."


class BookingUnavailableError(PelloraException):
    default_message = (
        "The selected booking slot is unavailable."
    )


class BusinessPermissionError(PelloraException):
    default_message = (
        "You do not have permission to access this business."
    )
```

Business exceptions should be translated into appropriate DRF API exceptions or handled by a centralized exception mapping layer.

Do not return raw Python exceptions directly to API clients.

---

## 7. Validation Errors

Input validation should primarily happen through DRF serializers.

Example:

```python
from rest_framework import serializers


class BookingSerializer(serializers.Serializer):

    booking_date = serializers.DateField()

    start_at = serializers.DateTimeField()

    def validate(self, attrs):
        if attrs["booking_date"] is None:
            raise serializers.ValidationError(
                "Booking date is required."
            )

        return attrs
```

### Validation Guidelines

- Validate required fields.
- Validate data types.
- Validate field lengths.
- Validate date and time values.
- Validate relationships.
- Validate business rules.
- Return field-level error messages where possible.

Never trust data submitted by Angular or Flutter.

---

## 8. Booking Error Handling

Booking operations require special error handling.

Common booking errors:

| Error | HTTP Status |
|---|---|
| Invalid service | 400 |
| Invalid staff member | 400 |
| Business unavailable | 400 or 409, depending on the condition |
| Slot already booked | 409 |
| Booking not found | 404 |
| Unauthorized booking access | 403 or 404, according to disclosure policy |
| Invalid status transition | 400 or 409 |

### Booking Conflict Example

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

### Database Conflict Handling

PostgreSQL exclusion constraints should protect against overlapping bookings.

When a constraint violation occurs:

1. Roll back the transaction.
2. Identify the expected booking conflict.
3. Convert it into a controlled application error.
4. Return HTTP 409.
5. Log unexpected database failures separately.

Do not expose raw SQL errors.

---

## 9. Database Error Handling

Database operations may fail because of:

- Connection failures.
- Constraint violations.
- Transaction conflicts.
- Migration problems.
- Query timeouts.
- Database unavailability.

### Guidelines

- Use transactions for critical operations.
- Catch database exceptions at appropriate service boundaries.
- Avoid swallowing exceptions.
- Do not continue using a broken transaction.
- Log unexpected database failures.
- Return generic errors to clients.

Use Django's transaction management rather than implementing manual transaction handling unnecessarily.

---

## 10. External Service Errors

Pellora may depend on external services.

Examples:

- Email providers.
- Push notification providers.
- WhatsApp providers.
- Payment gateways in the future.
- Map services in the future.

External failures must not compromise core application data.

### Example

If booking creation succeeds but email delivery fails:

- Keep the booking successfully created.
- Record the failed notification delivery.
- Schedule a retry where appropriate.
- Notify operational monitoring if failures continue.

### External Service Guidelines

- Use timeouts.
- Implement bounded retries.
- Use exponential backoff where appropriate.
- Handle provider-specific errors.
- Avoid retrying permanent failures indefinitely.
- Log sanitized error information.

---

## 11. Logging Architecture

Use Python's built-in logging framework.

Recommended structure:

```text
config/
    logging.py
```

Logging should be configured centrally.

### Logging Levels

| Level | Purpose |
|---|---|
| DEBUG | Detailed development information |
| INFO | Normal application events |
| WARNING | Unexpected but recoverable situations |
| ERROR | Application operation failures |
| CRITICAL | Severe failures requiring immediate attention |

### Logging Guidelines

- Use DEBUG primarily in development.
- Use INFO for important production events.
- Use WARNING for recoverable problems.
- Use ERROR for failed operations.
- Use CRITICAL for serious system failures.

Avoid excessive logging of normal application activity.

---

## 12. Logging Configuration

Example:

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,

    "formatters": {
        "verbose": {
            "format": (
                "{levelname} {asctime} "
                "{name} {message}"
            ),
            "style": "{",
        },
    },

    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "verbose",
        },
    },

    "root": {
        "handlers": ["console"],
        "level": "INFO",
    },

    "loggers": {
        "django": {
            "handlers": ["console"],
            "level": "INFO",
            "propagate": False,
        },
    },
}
```

This configuration is suitable as a starting point.

Production deployments should forward logs to a centralized logging system.

---

## 13. Application Logging

Create module-level loggers.

Example:

```python
import logging

logger = logging.getLogger(__name__)


def process_booking(booking_id):
    logger.info(
        "Processing booking",
        extra={
            "booking_id": str(booking_id),
        },
    )
```

Useful events to log:

- User registration.
- Authentication failures.
- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Booking rescheduling.
- Notification delivery failures.
- External integration failures.
- Administrative operations.

Avoid logging every successful API request at ERROR or WARNING level.

---

## 14. Request Correlation IDs

A request correlation ID helps trace an operation across application components.

Example:

```text
X-Request-ID: 9c5e2f8a-1234-4567-8901-abcdef123456
```

### Benefits

- Trace API requests.
- Correlate logs.
- Investigate errors.
- Connect background tasks to originating requests.
- Improve production debugging.

### Guidelines

- Generate an ID when one is not supplied.
- Validate externally supplied IDs.
- Include the ID in API responses where appropriate.
- Include it in structured logs.
- Pass it to background tasks when useful.

Do not use request IDs as authentication credentials.

---

## 15. Sensitive Information Protection

Never log:

- Passwords.
- Access tokens.
- Refresh tokens.
- OTP values.
- Password reset tokens.
- Full payment card information.
- Database credentials.
- Secret API keys.

Avoid unnecessarily logging:

- Full customer addresses.
- Private customer messages.
- Personal contact information.
- Sensitive booking notes.

Use redaction and structured logging to minimize accidental exposure.

---

## 16. Frontend Error Handling

Angular and Flutter must handle API errors consistently.

### Angular

Recommended structure:

```text
src/app/core/
    interceptors/
        error.interceptor.ts
    services/
        notification.service.ts
```

Responsibilities:

- Handle HTTP errors centrally.
- Display useful messages.
- Handle authentication expiration.
- Handle network failures.
- Avoid exposing backend stack traces.
- Provide retry options where appropriate.

### Flutter

Recommended structure:

```text
lib/core/
    network/
        api_client.dart
        api_exception.dart
```

Responsibilities:

- Convert HTTP errors into application exceptions.
- Handle expired tokens.
- Handle network connectivity failures.
- Display understandable messages.
- Support retry where appropriate.

Frontend error handling improves user experience but does not replace backend validation.

---

## 17. Monitoring and Alerting

Production systems should monitor important application metrics.

### Application Metrics

- API error rate.
- API response time.
- HTTP 500 responses.
- Database connection failures.
- Booking creation failures.
- Booking conflict frequency.
- Background task failures.
- Notification delivery failures.

### Infrastructure Metrics

- CPU usage.
- Memory usage.
- Disk usage.
- Database connections.
- Database storage.
- Worker availability.

### Alert Examples

| Condition | Priority |
|---|---|
| API unavailable | Critical |
| Database unavailable | Critical |
| High HTTP 500 rate | High |
| Notification failures increasing | Medium |
| Background worker stopped | High |
| High API latency | Medium |

Monitoring tools can be selected based on deployment infrastructure.

---

## 18. Error Reporting

A production error-reporting service may be integrated to capture unexpected exceptions.

Examples include:

- Sentry.
- OpenTelemetry-compatible monitoring platforms.

Error reporting should capture:

- Exception type.
- Application location.
- Request correlation ID.
- Environment.
- Relevant non-sensitive context.

Do not send passwords, tokens, or unnecessary personal information to external monitoring services.

---

## 19. Testing Requirements

### Exception Tests

- Validation errors.
- Authentication errors.
- Permission errors.
- Missing resources.
- Booking conflicts.
- Database failures.
- External provider failures.

### Logging Tests

- Important events are logged.
- Unexpected exceptions are logged.
- Sensitive values are not logged.
- Request IDs are included where expected.

### Integration Tests

- API error response consistency.
- Transaction rollback.
- Booking conflict conversion.
- Notification failure handling.
- Background task retry behavior.

---

## 20. Implementation Checklist

- [ ] Configure centralized logging.
- [ ] Implement a DRF exception handler.
- [ ] Define application-specific exceptions.
- [ ] Standardize API error responses.
- [ ] Implement booking conflict handling.
- [ ] Handle database failures.
- [ ] Handle external service failures.
- [ ] Add request correlation IDs.
- [ ] Protect sensitive information in logs.
- [ ] Implement frontend error handling.
- [ ] Configure production monitoring.
- [ ] Add error-handling tests.

---

## 21. Final Guidelines

- Handle errors centrally.
- Return consistent API responses.
- Use meaningful business exceptions.
- Never expose internal stack traces.
- Protect sensitive information.
- Log important application events.
- Use request correlation IDs.
- Handle external service failures gracefully.
- Monitor production application health.
- Test error scenarios before deployment.