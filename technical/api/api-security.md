# API Security

## 1. Purpose

This document defines security requirements for Pellora's REST API.

The API is the central communication layer between the Angular frontend, Flutter mobile application, and backend services. It handles sensitive operations involving customer accounts, provider businesses, staff, bookings, notifications, and uploaded media.

API security helps:

- Protect customer and provider information.
- Prevent unauthorized access.
- Protect booking and payment-related workflows.
- Reduce API abuse.
- Prevent data manipulation.
- Secure communication between clients and backend services.
- Protect external integrations.
- Maintain data integrity and service availability.

Security controls must be enforced primarily by the Django backend. Frontend and mobile applications provide additional protection but are not trusted security boundaries.

## 2. API security architecture

Pellora follows a layered API security model.

```mermaid id="x9q3kp"
flowchart TD
    A["Angular Client"] --> D["HTTPS API"]
    B["Flutter Client"] --> D
    C["Admin Client"] --> D
    D --> E["Network and Request Protection"]
    E --> F["Rate Limiting"]
    F --> G["Authentication"]
    G --> H["Authorization"]
    H --> I["Input Validation"]
    I --> J["Business Logic"]
    J --> K["PostgreSQL"]
    J --> L["External Integrations"]
    J --> M["Secure Logging and Auditing"]
```

Each layer should independently enforce the security controls relevant to its responsibility.

## 3. Security principles

Pellora should follow these principles:

1. Backend-first security enforcement.
2. Least-privilege access.
3. Defense in depth.
4. Secure defaults.
5. Explicit authorization.
6. Input validation at trust boundaries.
7. Minimal data exposure.
8. Secure credential handling.
9. Protection against automated abuse.
10. Auditability of sensitive operations.
11. Secure communication.
12. Regular security testing.

These principles apply to all API endpoints, including public endpoints.

## 4. HTTPS and transport security

All non-local API communication must use HTTPS.

Requirements:

- Use valid TLS certificates.
- Redirect HTTP traffic to HTTPS.
- Disable obsolete TLS protocols.
- Use secure reverse proxy configuration.
- Avoid transmitting credentials over plain HTTP.
- Apply appropriate security headers.
- Monitor certificate expiration.
- Protect internal service communication where appropriate.

Local development may use HTTP on localhost.

Example:

```text
Local:
http://localhost:8000/api/v1/

Production:
https://api.example.com/api/v1/
```

The production hostname is illustrative.

## 5. Authentication

Pellora uses JWT authentication through Django REST Framework and Simple JWT.

Authentication verifies the identity associated with an API request.

Typical authentication operations include:

```text
POST /api/v1/auth/register/
POST /api/v1/auth/login/
POST /api/v1/auth/token/refresh/
POST /api/v1/auth/logout/
```

These paths are illustrative and should match the actual backend URL configuration.

### 5.1 Authentication requirements

- Require authentication for protected resources.
- Validate access tokens on authenticated requests.
- Apply token expiration.
- Use secure refresh-token handling.
- Revoke or blacklist refresh tokens where configured.
- Protect password-reset workflows.
- Apply authentication endpoint rate limits.
- Avoid exposing account existence unnecessarily.

### 5.2 Token handling

Access and refresh tokens must be treated as sensitive credentials.

Recommended considerations:

- Keep access-token lifetimes limited.
- Rotate refresh tokens where supported.
- Use refresh-token revocation where supported.
- Avoid logging tokens.
- Avoid placing tokens in URLs.
- Prevent token exposure through error messages.
- Use secure storage appropriate to each client.

Browser token storage requires careful evaluation. HttpOnly, Secure, SameSite cookies may be appropriate depending on the authentication architecture, with corresponding CSRF protection.

Flutter should use platform-backed secure storage for sensitive tokens.

## 6. Authorization

Authentication confirms identity. Authorization determines whether the identity can perform an operation.

Pellora may support the following user categories:

- Customer.
- Provider.
- Staff.
- Administrator.

The exact role model and permissions must match the implemented authorization system.

### 6.1 Authorization requirements

- Verify permissions on every protected operation.
- Enforce resource ownership.
- Validate business-level access.
- Restrict administrative operations.
- Prevent unauthorized state transitions.
- Avoid trusting role information submitted by clients.
- Apply object-level permissions where required.

### 6.2 Ownership validation

Examples:

- Customers can access their own bookings.
- Providers can manage their own business information.
- Providers can manage staff belonging to their business.
- Staff can access only resources permitted by their assigned permissions.
- Administrators can perform actions allowed by their administrative role.

Changing a resource identifier in a request must not grant access to another user's resource.

## 7. Object-level authorization

Object-level authorization is especially important for APIs that accept resource identifiers.

Potentially sensitive endpoints include:

```text
GET /api/v1/bookings/{id}/
PATCH /api/v1/bookings/{id}/
DELETE /api/v1/media/{id}/
GET /api/v1/providers/{id}/
```

The backend must verify access to the specific resource.

For example, knowing a booking ID must not allow a customer to retrieve another customer's booking.

Use appropriately restricted querysets and object-level permission checks.

## 8. Input validation

All API input must be treated as untrusted.

Django REST Framework serializers should validate incoming data before business logic processes it.

Validate:

- Required fields.
- Data types.
- String lengths.
- Numeric ranges.
- Enumeration values.
- Date and timestamp formats.
- Related object identifiers.
- File metadata and content.
- Business constraints.

Example:

```python
from rest_framework import serializers


class ServiceSerializer(serializers.Serializer):
    name = serializers.CharField(max_length=150)
    duration_minutes = serializers.IntegerField(min_value=1)
    price = serializers.DecimalField(
        max_digits=10,
        decimal_places=2,
        min_value=0,
    )
```

This example illustrates serializer validation. Actual field limits should follow the implemented data model.

## 9. SQL injection prevention

Pellora uses Django ORM with PostgreSQL.

Requirements:

- Prefer ORM query construction.
- Use parameterized queries when raw SQL is necessary.
- Never concatenate untrusted input into SQL statements.
- Validate dynamic ordering and filtering fields.
- Restrict raw query access.
- Review database functions and custom SQL.

Avoid constructing queries directly from user-controlled strings.

## 10. Cross-Origin Resource Sharing

CORS controls which browser origins may access the API.

The backend should configure an explicit allowlist of trusted frontend origins.

Illustrative local configuration:

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:4200",
]
```

Production origins should be configured separately.

Requirements:

- Avoid unrestricted wildcard origins for authenticated APIs.
- Review allowed HTTP methods.
- Review allowed headers.
- Configure credentials only when required.
- Avoid trusting arbitrary origins.
- Keep local, staging, and production settings separate.

CORS is not an authorization mechanism. It does not prevent direct API requests from non-browser clients.

## 11. CSRF protection

CSRF protection is relevant when browser authentication relies on cookies automatically attached to requests.

Requirements:

- Enable appropriate Django CSRF protections.
- Configure trusted origins.
- Use secure cookie settings.
- Validate CSRF tokens on state-changing requests.
- Review SameSite behavior.
- Avoid assuming CORS alone prevents CSRF.

If browser authentication uses a different token transport strategy, document the corresponding security trade-offs.

## 12. Rate limiting and abuse prevention

Rate limiting protects the API against excessive requests.

Important endpoints include:

- Login.
- Registration.
- Password reset.
- Booking creation.
- Availability search.
- File upload.
- Administrative operations.

Requirements:

- Apply endpoint-specific limits.
- Consider IP and authenticated-user limits.
- Use shared rate-limit storage when multiple backend instances require consistent counters.
- Return HTTP 429 when limits are exceeded.
- Monitor suspicious request patterns.
- Avoid exposing internal rate-limit implementation.

Refer to `rate-limiting.md` for detailed policies.

## 13. Booking API security

Booking operations are sensitive because they affect availability, business schedules, and customer commitments.

Requirements:

- Verify customer identity.
- Verify provider ownership.
- Verify staff permissions.
- Validate service eligibility.
- Recalculate authoritative price and duration.
- Revalidate availability inside the booking operation.
- Prevent overlapping active bookings.
- Use database transactions.
- Enforce valid booking state transitions.
- Protect cancellation and rescheduling.
- Use idempotency where appropriate.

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

The backend must remain the source of truth for booking status and availability.

### 13.1 Concurrency protection

The API must not rely only on an availability check performed before booking creation.

Concurrent requests may attempt to reserve the same staff member and time range.

The planned PostgreSQL exclusion constraint using `btree_gist` should prevent overlapping active bookings per staff member.

The application should handle database conflicts safely and return an appropriate conflict response.

## 14. Sensitive data protection

API responses should contain only the data required by the requesting user.

Potentially sensitive information includes:

- Personal contact details.
- Account information.
- Booking details.
- Provider business information.
- Staff information.
- Authentication data.
- Private media.
- Internal operational metadata.

Requirements:

- Use explicit serializers.
- Avoid exposing internal model fields.
- Enforce field-level permissions.
- Avoid unnecessary personal data in responses.
- Protect private contact information.
- Restrict access to sensitive administrative data.
- Avoid exposing internal database identifiers where unnecessary.

## 15. Password and account security

Password-related operations require additional protection.

Requirements:

- Use Django's password hashing framework.
- Never store plaintext passwords.
- Avoid returning password fields in API responses.
- Apply appropriate password validation.
- Rate-limit authentication attempts.
- Protect password reset tokens.
- Use generic responses where account enumeration is a risk.
- Revoke affected sessions or refresh tokens when appropriate after account security events.

Password reset endpoints should use short-lived, single-use recovery tokens where applicable.

## 16. File upload security

Pellora may allow providers and customers to upload images or other supported files.

All uploads must be treated as untrusted.

Requirements:

- Allowlist accepted file extensions.
- Validate MIME type and actual file content.
- Enforce file size limits.
- Generate safe storage filenames.
- Avoid trusting client-supplied filenames.
- Store private files outside publicly accessible paths.
- Apply authorization to private downloads.
- Consider malware scanning.
- Strip unnecessary image metadata where appropriate.
- Prevent path traversal.
- Monitor upload activity.

File upload validation must happen on the backend even if Angular or Flutter performs client-side validation.

Refer to the file upload and media integration documentation for additional requirements.

## 17. API response security

Error responses should not reveal internal implementation details.

Avoid returning:

- Stack traces.
- SQL statements.
- Database credentials.
- Secret keys.
- Authentication tokens.
- Internal filesystem paths.
- External provider credentials.
- Private infrastructure information.

Use standardized error responses.

Example:

```json
{
  "success": false,
  "error": {
    "code": "permission_denied",
    "message": "You do not have permission to perform this operation."
  }
}
```

Unexpected server errors should return generic messages while retaining diagnostic details in protected internal logs.

## 18. Security headers

The API's HTTP responses should use appropriate security headers.

Depending on the deployment architecture, relevant headers include:

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` | Enforces HTTPS in supporting browsers |
| `X-Content-Type-Options` | Prevents MIME-type sniffing |
| `Content-Security-Policy` | Restricts browser resource loading where applicable |
| `Referrer-Policy` | Controls referrer information |
| `Cache-Control` | Controls sensitive response caching |

Headers should be configured at the appropriate application or reverse-proxy layer.

Do not apply browser-oriented policies blindly to every API response; validate compatibility with the frontend and deployment architecture.

## 19. Idempotency and replay protection

Some API operations may be repeated because of network failures, client retries, or duplicate submissions.

Potential operations include:

- Booking creation.
- Payment initiation in a future integration.
- Refund requests.
- Other state-changing actions.

An idempotency mechanism may use a client-generated key:

```http
Idempotency-Key: 9f6a2d7b-example
```

Requirements:

- Scope keys to the authenticated identity and operation.
- Store enough information to recognize repeated requests.
- Define key expiration.
- Detect conflicting reuse of the same key.
- Return a consistent result for valid repeated requests.
- Ensure concurrent duplicate requests are handled safely.

An idempotency header alone does not provide protection. The backend must implement durable deduplication behavior.

## 20. External integration security

Pellora may communicate with external services such as:

- Email providers.
- Firebase Cloud Messaging.
- File storage.
- Future maps services.
- Future payment gateways.

Requirements:

- Store provider credentials securely.
- Use HTTPS.
- Apply least-privilege credentials.
- Validate external responses.
- Configure request timeouts.
- Avoid logging secrets.
- Verify webhook signatures where supported.
- Apply bounded retries.
- Monitor integration failures.
- Rotate compromised credentials.

External integration credentials must remain on the backend and must never be embedded in Angular or Flutter applications.

WhatsApp click-to-chat should use validated destination information and avoid exposing sensitive booking information in prefilled message content.

## 21. Webhook security

Webhook endpoints must treat incoming requests as untrusted.

Requirements:

- Verify provider signatures where supported.
- Validate timestamps where the provider supports replay protection.
- Reject invalid payloads.
- Deduplicate event identifiers.
- Persist events safely before asynchronous processing where appropriate.
- Avoid trusting webhook data without validation.
- Protect webhook secrets.
- Monitor repeated failures.
- Support controlled event replay.

Webhook endpoints should not assume that a request is legitimate merely because it contains a valid-looking JSON body.

## 22. Logging and auditing

Security-relevant API activity should be logged appropriately.

Examples:

- Authentication failures.
- Permission denials.
- Sensitive account changes.
- Provider approval or suspension.
- Booking status transitions.
- Administrative actions.
- Credential rotation events.
- Suspicious upload activity.

Logs must not contain:

- Passwords.
- Access tokens.
- Refresh tokens.
- Secret keys.
- Full payment credentials.
- Unnecessary personal information.

Audit records should capture who performed an action, what changed, when it occurred, and the relevant resource context.

Ordinary application logs and business audit records should remain conceptually separate.

## 23. API versioning security

Pellora uses URL-based API versioning.

Example:

```text
/api/v1/
```

Security requirements:

- Apply security controls to every supported API version.
- Do not allow older versions to bypass newer authorization requirements.
- Review deprecated endpoints.
- Remove unsupported versions through a controlled process.
- Document security-related contract changes.
- Ensure old clients cannot access newly restricted functionality.

Versioning must not create weaker security boundaries.

## 24. Angular API security

The Angular application should follow secure browser development practices.

Requirements:

- Use HTTPS outside local development.
- Protect authentication credentials.
- Apply appropriate XSS protections.
- Avoid unsafe DOM manipulation.
- Configure CSRF protection when cookie-based authentication is used.
- Use route guards for navigation, not authorization enforcement.
- Avoid storing secrets in frontend configuration.
- Restrict sensitive response caching.
- Review third-party dependencies.
- Handle API errors without exposing internal information.

All access decisions must still be enforced by the backend.

## 25. Flutter API security

The Flutter application should follow secure mobile development practices.

Requirements:

- Use HTTPS.
- Store sensitive tokens using platform-backed secure storage.
- Avoid embedding backend secrets.
- Validate API responses.
- Handle authentication expiration safely.
- Request only necessary device permissions.
- Protect sensitive local data.
- Use secure release signing.
- Review third-party dependencies.
- Avoid exposing sensitive information in crash reports.

Application obfuscation may make reverse engineering harder but does not make embedded secrets safe.

## 26. Security testing

API security should be tested throughout development.

### Authentication testing

- [ ] Missing authentication is rejected.
- [ ] Invalid tokens are rejected.
- [ ] Expired tokens follow the configured policy.
- [ ] Refresh-token revocation works.
- [ ] Password reset protections work.
- [ ] Authentication rate limits are enforced.

### Authorization testing

- [ ] Customers cannot access other customers' bookings.
- [ ] Providers cannot manage another provider's resources.
- [ ] Staff permissions are enforced.
- [ ] Administrative operations are restricted.
- [ ] Object-level authorization is verified.
- [ ] Unauthorized status transitions are rejected.

### Input and data protection

- [ ] Invalid input is rejected.
- [ ] SQL injection protections are tested.
- [ ] Sensitive fields are excluded.
- [ ] File upload validation works.
- [ ] Error responses do not expose stack traces.
- [ ] Private media access is protected.

### Abuse and integration testing

- [ ] Rate limits work.
- [ ] Idempotency behavior is verified.
- [ ] Booking concurrency is tested.
- [ ] Webhook signatures are validated.
- [ ] External integration credentials are protected.
- [ ] Logs do not contain secrets.

## 27. Security incident considerations

If an API security incident occurs:

1. Identify affected endpoints and resources.
2. Determine whether authentication or authorization was bypassed.
3. Restrict affected access where necessary.
4. Revoke compromised credentials or tokens.
5. Preserve relevant logs and evidence.
6. Investigate affected accounts and records.
7. Restore secure service operation.
8. Review the root cause.
9. Apply corrective controls.
10. Document lessons learned.

Incident response should follow the broader Pellora security incident response procedure.

## 28. API security checklist

### Transport and authentication

- [ ] HTTPS is enforced outside local development.
- [ ] JWT configuration is reviewed.
- [ ] Token lifetimes are appropriate.
- [ ] Refresh-token handling is secure.
- [ ] Authentication endpoints are rate-limited.
- [ ] Password handling follows Django security practices.

### Authorization

- [ ] Permissions are enforced on the backend.
- [ ] Resource ownership is checked.
- [ ] Administrative permissions are restricted.
- [ ] Sensitive object access is tested.
- [ ] State transitions are validated.

### Request and response handling

- [ ] Input validation is applied.
- [ ] SQL injection risks are addressed.
- [ ] CORS is explicitly configured.
- [ ] CSRF is addressed where applicable.
- [ ] Error responses are standardized.
- [ ] Sensitive fields are excluded.

### Data and integrations

- [ ] File uploads are validated.
- [ ] Private media is protected.
- [ ] External credentials are secure.
- [ ] Webhooks are verified.
- [ ] Idempotency is implemented where required.
- [ ] Sensitive data is not unnecessarily logged.

### Operations

- [ ] Rate limits are monitored.
- [ ] Security events are logged.
- [ ] API dependencies are scanned.
- [ ] Security tests run in CI.
- [ ] Production configuration is reviewed.
- [ ] Incident response procedures are available.

## 29. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [Rate Limiting](rate-limiting.md)
- [OpenAPI and Swagger](openapi-and-swagger.md)
- [Security Architecture](../security/security-architecture.md)
- [Authentication and Authorization](../security/authentication-and-authorization.md)
- [Data Protection and Privacy](../security/data-protection-and-privacy.md)
- [File Upload Security](../security/file-upload-security.md)
- [External API Security](../integrations/external-api-security.md)
- [Incident Response](../security/incident-response.md)

---

**Document status:** API security standards.

**Important:** This document defines security requirements and proposed controls. Final implementation must be verified against the actual authentication configuration, role model, API endpoints, hosting architecture, and applicable legal requirements.