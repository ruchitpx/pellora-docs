# Pellora API Security

## 1. Purpose

This document defines security requirements for the Pellora REST API.

The API is implemented using Django REST Framework (DRF) and serves both the Angular web application and Flutter mobile application.

Because the API exposes business operations and sensitive information, every endpoint must enforce appropriate security controls.

The objectives are to:

- Prevent unauthorized access.
- Protect customer and provider information.
- Prevent manipulation of booking operations.
- Protect authentication credentials.
- Reduce exposure to common API vulnerabilities.
- Ensure consistent request validation.
- Protect API availability.
- Maintain reliable security logging.

---

## 2. API Security Architecture

All application clients communicate with the Django backend through HTTPS.

The backend is responsible for authenticating requests, checking permissions, validating input, applying business rules, and accessing protected resources.

```mermaid
flowchart TD
    C["Angular Client"]
    M["Flutter Client"]

    HTTPS["HTTPS / TLS"]
    API["Django REST API"]

    AUTH["Authentication"]
    RATE["Rate Limiting"]
    PERM["Authorization"]
    VALID["Input Validation"]
    BUSINESS["Business Logic"]

    DB[("PostgreSQL")]
    STORAGE["File Storage"]
    LOG["Security Logging"]

    C --> HTTPS
    M --> HTTPS

    HTTPS --> API
    API --> AUTH
    AUTH --> RATE
    RATE --> PERM
    PERM --> VALID
    VALID --> BUSINESS

    BUSINESS --> DB
    BUSINESS --> STORAGE
    API --> LOG
```

The diagram represents the logical security flow. Actual middleware, authentication, throttling, and permission execution order depends on the Django and DRF configuration.

---

## 3. HTTPS and Transport Security

All production API communication must use HTTPS.

### 3.1 Requirements

- Use valid TLS certificates.
- Redirect HTTP traffic to HTTPS.
- Avoid exposing authenticated endpoints over unencrypted connections.
- Use secure TLS configurations supported by the hosting environment.
- Protect API credentials and tokens during transmission.
- Configure trusted proxy headers correctly when operating behind a reverse proxy.

### 3.2 HSTS

Enable HTTP Strict Transport Security when the production HTTPS configuration is stable.

Example Django configuration:

```python
SECURE_SSL_REDIRECT = True

SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = False
```

These settings should only be enabled after confirming that all relevant production domains support HTTPS.

Do not enable HSTS preload without understanding its long-term implications.

---

## 4. Authentication Requirements

Protected API endpoints must require valid authentication.

Pellora uses JWT authentication through Simple JWT.

### 4.1 Authentication Rules

- Validate access tokens on protected requests.
- Reject expired tokens.
- Reject malformed tokens.
- Reject revoked or blacklisted refresh tokens where configured.
- Restrict access to inactive accounts.
- Avoid exposing authentication implementation details.
- Never accept identity claims directly from untrusted request payloads.

### 4.2 Public Endpoints

Some endpoints may be publicly accessible.

Examples:

- Provider discovery.
- Public service listings.
- Public business profiles.
- Registration.
- Login.
- Password reset requests.

Public endpoints must still validate input and apply appropriate abuse protections.

### 4.3 Protected Endpoints

Examples:

- Customer profile management.
- Booking management.
- Provider business management.
- Staff operations.
- Administrative operations.

Every protected endpoint must define its authentication and authorization requirements explicitly.

---

## 5. Authorization and Access Control

Authentication alone is insufficient.

Every API operation must verify that the authenticated user is authorized to perform the requested action.

### 5.1 Authorization Layers

1. Authentication.
2. Role-based permissions.
3. Object-level permissions.
4. Resource ownership.
5. Business-rule validation.

### 5.2 Object-Level Authorization

A user must not access another user's private resources by changing an identifier.

Example:

```http
GET /api/v1/bookings/BOOKING_UUID/
```

The backend must verify that the authenticated user has access to the requested booking.

### 5.3 Queryset Filtering

Private resources should be filtered according to the user's authorized scope.

Illustrative example:

```python
def get_queryset(self):
    user = self.request.user

    if user.is_superuser:
        return Booking.objects.all()

    if hasattr(user, "customer_profile"):
        return Booking.objects.filter(
            customer=user.customer_profile
        )

    if hasattr(user, "provider_profile"):
        return Booking.objects.filter(
            provider=user.provider_profile
        )

    return Booking.objects.none()
```

The actual implementation must follow Pellora's data model and permission architecture.

### 5.4 Deny by Default

New API endpoints should not be publicly accessible unless public access is intentional.

Avoid relying on global permission defaults without reviewing individual endpoints.

---

## 6. Input Validation

All API input must be treated as untrusted.

Validation must happen on the backend, regardless of whether Angular or Flutter already validates the same information.

### 6.1 Validation Requirements

Validate:

- Data types.
- Required fields.
- String lengths.
- Numeric ranges.
- UUID formats.
- Date and time values.
- Email addresses.
- Phone numbers.
- File metadata.
- Allowed enumeration values.
- Relationship identifiers.

### 6.2 Django REST Framework Serializers

Use serializers to validate incoming data.

Example:

```python
from rest_framework import serializers


class BookingCreateSerializer(serializers.Serializer):
    service_id = serializers.UUIDField()
    provider_id = serializers.UUIDField()
    start_time = serializers.DateTimeField()
    location_type = serializers.ChoiceField(
        choices=[
            "at_provider",
            "at_customer_home",
            "at_event_venue",
        ]
    )
```

This is an illustrative serializer. Actual fields and validation must match Pellora's booking requirements.

### 6.3 Business Validation

Data type validation does not replace business validation.

For booking creation, the backend must also verify:

- The service exists.
- The provider is eligible.
- The service belongs to the provider where required.
- The selected location is supported.
- The requested time is valid.
- The staff member is available where applicable.
- The requested slot does not conflict with another active booking.

---

## 7. SQL Injection Protection

SQL injection occurs when untrusted input changes the intended meaning of a database query.

### 7.1 Prevention

- Use Django ORM queries.
- Use parameterized queries when raw SQL is necessary.
- Avoid constructing SQL using string concatenation.
- Validate values used in filtering and ordering.
- Restrict dynamic query behavior to explicitly allowed options.

### 7.2 Unsafe Example

```python
query = f"SELECT * FROM users WHERE email = '{email}'"
```

This is unsafe because user input is directly inserted into SQL.

### 7.3 Safer Approach

```python
User.objects.filter(email=email)
```

When raw SQL is necessary, use parameterized query execution.

---

## 8. Cross-Origin Resource Sharing (CORS)

CORS controls which browser origins may access the API through cross-origin requests.

### 8.1 Requirements

- Maintain an explicit list of trusted frontend origins.
- Avoid unrestricted wildcard origins in production.
- Separate development and production CORS configuration.
- Review allowed methods and headers.
- Configure credential handling carefully.

Example:

```python
CORS_ALLOWED_ORIGINS = [
    "https://pellora.example.com",
    "https://www.pellora.example.com",
]
```

Replace example domains with actual deployment domains.

### 8.2 CORS Is Not Authorization

CORS does not prevent non-browser clients from calling the API.

It must never be treated as an authentication or authorization mechanism.

---

## 9. CSRF Protection

CSRF protection is particularly important when authentication uses browser cookies.

### 9.1 Cookie-Based Authentication

If Angular authentication uses cookies:

- Use HttpOnly cookies for sensitive tokens where appropriate.
- Set Secure in production.
- Configure SameSite appropriately.
- Enable CSRF protection for unsafe requests.
- Configure trusted origins correctly.
- Validate CSRF tokens.

### 9.2 Authorization Header Authentication

When using bearer tokens in the Authorization header, traditional cookie-based CSRF exposure is different.

However, XSS and token theft remain important risks.

The selected authentication architecture must determine the exact CSRF implementation.

---

## 10. Rate Limiting and Throttling

Rate limiting helps protect Pellora against abuse and resource exhaustion.

### 10.1 Sensitive Endpoints

Apply appropriate limits to:

- Login.
- Registration.
- Password reset.
- OTP requests.
- OTP verification.
- Search endpoints.
- Booking creation.
- File uploads.
- Expensive reporting operations.

### 10.2 DRF Throttling Example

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

These are illustrative starting values, not final production limits.

Adjust limits based on expected traffic, endpoint cost, and abuse patterns.

### 10.3 Additional Protections

For sensitive authentication endpoints, consider:

- IP-based restrictions.
- Account-based throttling.
- Progressive delays.
- Suspicious activity monitoring.
- CAPTCHA or equivalent challenges where justified.

DRF throttling is not a complete denial-of-service defense. Infrastructure-level protections may also be required.

---

## 11. Booking API Security

Booking operations are critical business operations.

The backend must prevent clients from manipulating booking data.

### 11.1 Booking Creation

The backend must independently determine or validate:

- Customer identity.
- Provider identity.
- Service eligibility.
- Price.
- Duration.
- Staff assignment.
- Booking availability.
- Location eligibility.
- Booking status.

Never trust client-submitted prices or calculated totals.

### 11.2 Booking Status

Supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Clients must not be allowed to submit arbitrary status changes.

The backend must validate allowed transitions based on the user's role and the current booking state.

### 11.3 Booking Concurrency

Availability checks and booking creation must be protected against concurrent requests.

Use database transactions and the appropriate PostgreSQL constraints to prevent overlapping active bookings for the same staff member.

### 11.4 Idempotency

Consider idempotency support for operations that may be retried.

For example, a customer may submit a booking request and experience a network timeout.

Without suitable duplicate-request protection, the retry could create an additional booking.

---

## 12. API Data Exposure

API responses must contain only information required by the requesting user.

### 12.1 Response Security

- Avoid exposing password hashes.
- Avoid exposing authentication secrets.
- Avoid exposing internal database fields.
- Restrict private customer information.
- Restrict provider business information according to access rules.
- Avoid exposing internal infrastructure details.
- Avoid returning unnecessary personal information.

### 12.2 Serializer Design

Use dedicated serializers for different operations and access contexts.

Examples:

- Public provider serializer.
- Provider management serializer.
- Customer booking serializer.
- Provider booking serializer.
- Administrative serializer.

Avoid using one unrestricted serializer for every user category.

---

## 13. API Error Security

Error responses should be useful without revealing sensitive implementation details.

### 13.1 Requirements

- Do not return stack traces in production.
- Do not expose database connection information.
- Do not reveal secret configuration.
- Do not expose internal file paths.
- Avoid detailed authentication failure messages.
- Use consistent HTTP status codes.
- Log detailed internal errors securely.

### 13.2 HTTP Status Codes

| Status | Meaning |
|---|---|
| 400 | Invalid request |
| 401 | Authentication required or invalid |
| 403 | Permission denied |
| 404 | Resource not found or intentionally hidden |
| 405 | Method not allowed |
| 409 | Resource conflict |
| 413 | Payload too large |
| 415 | Unsupported media type |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

---

## 14. File Upload API Security

File uploads require additional validation.

### 14.1 Requirements

- Enforce file-size limits.
- Validate file types.
- Validate file content.
- Generate safe filenames.
- Prevent path traversal.
- Restrict private file access.
- Avoid executing uploaded content.
- Scan files where appropriate.

### 14.2 Storage Rules

Do not assume that a file is safe because its extension is allowed.

The backend must validate uploaded content and enforce the appropriate storage policy.

---

## 15. Webhook Security

Pellora may receive webhooks from external integrations.

Examples:

- Payment notifications.
- Messaging delivery events.
- External service status updates.

### 15.1 Requirements

- Verify webhook signatures where supported.
- Use HTTPS.
- Reject invalid signatures.
- Validate payload structure.
- Prevent replay attacks where possible.
- Apply idempotent processing.
- Restrict accepted event types.
- Record relevant webhook activity.

### 15.2 Webhook Processing

A webhook must never be trusted solely because it contains a valid-looking event payload.

The backend must verify its origin and process it according to the integration's security requirements.

---

## 16. API Versioning

Pellora uses versioned API paths.

Example:

```text
/api/v1/
```

### 16.1 Security Requirements

- Apply security controls consistently across versions.
- Do not leave obsolete endpoints unintentionally exposed.
- Maintain authorization checks during migrations.
- Document deprecated endpoints.
- Remove unsupported versions through a controlled process.

Older mobile applications may continue using supported API versions.

Version compatibility must not weaken security controls.

---

## 17. Administrative API Security

Administrative endpoints require stronger access restrictions.

### 17.1 Requirements

- Require authenticated administrator accounts.
- Enforce explicit administrative permissions.
- Restrict sensitive operations.
- Record important administrative changes.
- Apply appropriate rate limits.
- Avoid exposing administrative APIs publicly without authentication.

### 17.2 Sensitive Operations

Examples:

- Suspending user accounts.
- Changing roles.
- Managing provider accounts.
- Reviewing sensitive records.
- Modifying platform settings.

Administrative access should follow the principle of least privilege.

---

## 18. API Security Headers

Configure appropriate HTTP security headers at the application or reverse-proxy layer.

Relevant headers include:

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` | Enforces HTTPS in supporting browsers |
| `X-Content-Type-Options` | Reduces MIME-type sniffing |
| `Referrer-Policy` | Controls referrer information |
| `Content-Security-Policy` | Restricts browser resource loading |
| `Permissions-Policy` | Controls access to browser features |

The exact policy should be reviewed against the frontend's functionality and hosting architecture.

---

## 19. API Security Testing

API security must be tested at multiple levels.

### 19.1 Authentication Tests

- Missing authentication token.
- Invalid token.
- Expired token.
- Revoked refresh token.
- Disabled user account.

### 19.2 Authorization Tests

- Customer accessing another customer's booking.
- Provider accessing another provider's data.
- Staff accessing unauthorized business resources.
- Non-administrator accessing administrative endpoints.
- User attempting unauthorized status changes.

### 19.3 Input Validation Tests

- Invalid UUID.
- Invalid date.
- Unexpected field.
- Missing required field.
- Excessively long string.
- Invalid enumeration.
- Malformed JSON.
- Unexpected numeric values.

### 19.4 Abuse Tests

- Repeated login attempts.
- Excessive password reset requests.
- Repeated booking submissions.
- Oversized file uploads.
- Repeated expensive API requests.

---

## 20. API Security Checklist

### Transport

- [ ] HTTPS enabled in production.
- [ ] TLS configuration reviewed.
- [ ] HTTP redirected to HTTPS.
- [ ] Secure proxy configuration verified.

### Authentication

- [ ] JWT validation configured.
- [ ] Protected endpoints require authentication.
- [ ] Token lifetimes reviewed.
- [ ] Refresh-token behavior tested.

### Authorization

- [ ] Default permissions reviewed.
- [ ] Object-level authorization implemented.
- [ ] Ownership checks implemented.
- [ ] Administrative endpoints restricted.
- [ ] Booking transitions validated.

### Input and Output

- [ ] Request validation implemented.
- [ ] ORM or parameterized queries used.
- [ ] Sensitive response fields restricted.
- [ ] Error responses do not expose internal details.

### Abuse Protection

- [ ] Rate limits configured.
- [ ] Authentication endpoints protected.
- [ ] File upload limits configured.
- [ ] Duplicate booking requests considered.
- [ ] Expensive endpoints monitored.

### Integration

- [ ] CORS configured explicitly.
- [ ] CSRF protection configured where required.
- [ ] Webhook signatures verified where supported.
- [ ] Security headers configured.

### Testing

- [ ] Authentication tests implemented.
- [ ] Authorization tests implemented.
- [ ] Input validation tests implemented.
- [ ] Abuse scenarios tested.
- [ ] Security regression tests included in CI.

---

## 21. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Database Security](database-security.md)
- [File Upload Security](file-upload-security.md)
- [Security Testing](security-testing.md)
- [Backend API Standards](../backend/api-standards.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Backend Security](../backend/security.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)

---

## 22. Maintenance

Review API security whenever:

- New endpoints are introduced.
- Authentication configuration changes.
- User roles or permissions change.
- Booking workflows change.
- New external integrations are added.
- File upload functionality changes.
- Security vulnerabilities are identified.

All API endpoints must follow the same fundamental security principles regardless of whether they are consumed by Angular, Flutter, or another authorized client.