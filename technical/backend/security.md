# Backend Security

## 1. Overview

Security is a core requirement for Pellora because the platform manages customer accounts, business information, staff details, bookings, contact information, and potentially payment-related data.

The Django backend is responsible for enforcing security across all clients, including Angular and Flutter.

Security must be implemented at the API, application, database, infrastructure, and integration levels.

### Security Objectives

- Protect customer and business information.
- Prevent unauthorized access.
- Secure authentication and sessions.
- Enforce role-based permissions.
- Protect booking and payment operations.
- Prevent common web application vulnerabilities.
- Secure external integrations.
- Maintain auditability.

---

## 2. Security Architecture

```mermaid
flowchart TD
    U["Angular / Flutter Client"] --> HTTPS["HTTPS"]
    HTTPS --> API["Django REST API"]

    API --> AUTH["Authentication"]
    AUTH --> PERM["Authorization"]
    PERM --> VALID["Input Validation"]
    VALID --> SERVICE["Business Services"]

    SERVICE --> DB[("PostgreSQL")]
    SERVICE --> EXT["External Services"]

    API --> LOG["Security Logging"]
    SERVICE --> AUDIT["Audit Records"]
```

### Security Responsibilities

| Layer | Responsibility |
|---|---|
| Transport | HTTPS communication |
| Authentication | Verify user identity |
| Authorization | Enforce access permissions |
| Validation | Validate incoming data |
| Business logic | Enforce business rules |
| Database | Protect stored information |
| Logging | Record security-relevant events |
| Infrastructure | Secure servers and deployments |

---

## 3. Authentication Security

Pellora uses JWT-based authentication through Django REST Framework and Simple JWT.

### Requirements

- Use short-lived access tokens.
- Use appropriately protected refresh tokens.
- Validate token signatures and expiration.
- Reject expired or invalid tokens.
- Support token rotation.
- Support refresh-token blacklisting where configured.
- Protect authentication endpoints against abuse.

### Token Guidelines

| Token | Purpose |
|---|---|
| Access token | Authorize API requests |
| Refresh token | Obtain a new access token |

### Important Rules

- Never store passwords in plaintext.
- Never log access or refresh tokens.
- Never expose signing keys.
- Do not place tokens in URL query parameters.
- Use HTTPS for all authenticated requests.

For browser clients, carefully evaluate token storage and CSRF implications. Prefer secure, HttpOnly cookies when using cookie-based authentication, with appropriate CSRF protection. If using bearer tokens, protect client-side storage against cross-site scripting.

Flutter applications should use platform-secure storage for sensitive authentication credentials.

---

## 4. Password Security

Use Django's password hashing framework.

### Requirements

- Use Django's supported password hashers.
- Enforce reasonable password validation.
- Prevent common weak passwords where practical.
- Rate-limit login attempts.
- Avoid revealing whether an email address is registered during sensitive account recovery flows.
- Require appropriate authentication for password changes.
- Invalidate relevant sessions or refresh tokens after password changes.

### Password Reset

Password reset tokens must:

- Be generated securely.
- Have limited validity.
- Be single-use.
- Be invalidated after successful reset.
- Never appear in application logs.

Never implement custom password hashing.

---

## 5. Authorization and Access Control

Every protected API endpoint must verify permissions.

Pellora has several user roles.

| Role | Access |
|---|---|
| Customer | Own profile and bookings |
| Provider Owner | Own business and business operations |
| Business Manager | Assigned business permissions |
| Staff | Assigned operational access |
| Platform Admin | Authorized platform administration |

### Authorization Rules

- Customers can access only their own private information.
- Providers can manage only businesses they are authorized to access.
- Staff can access only permitted business resources.
- Business managers cannot access unrelated businesses.
- Platform administrators must use controlled administrative permissions.

### Object-Level Authorization

Do not rely only on URL identifiers.

Example:

```python
def get_queryset(self):
    return Booking.objects.filter(
        customer=self.request.user
    )
```

Provider booking access should similarly be restricted to businesses and staff assignments the authenticated user is permitted to manage.

Always validate ownership and membership on the backend.

---

## 6. API Security

All API endpoints must follow consistent security practices.

### Requirements

- Use HTTPS.
- Validate incoming data.
- Enforce authentication where required.
- Enforce endpoint permissions.
- Apply rate limits to sensitive endpoints.
- Restrict allowed request methods.
- Limit request body sizes.
- Avoid exposing internal error details.
- Validate uploaded files.
- Use pagination for large collections.

### Public Endpoints

Some endpoints may be publicly accessible:

- Business discovery.
- Public business profiles.
- Public service catalogs.
- Available booking slots.

Public access must not expose private customer, staff, or business information.

---

## 7. CORS and CSRF Security

### CORS

Configure allowed origins explicitly.

Example:

```python
CORS_ALLOWED_ORIGINS = [
    "https://app.pellora.com",
]
```

Do not use unrestricted CORS in production.

### CSRF

CSRF protection is particularly important when authentication relies on browser cookies.

Requirements:

- Use Django CSRF protection.
- Configure trusted origins.
- Protect state-changing requests.
- Use secure cookie settings.
- Validate requests using the expected CSRF token mechanism.

CORS and CSRF serve different security purposes. CORS configuration does not replace CSRF protection.

---

## 8. SQL Injection Protection

Use Django ORM queries and parameterized database operations.

Safe example:

```python
Booking.objects.filter(
    customer=request.user,
    status="confirmed",
)
```

Avoid constructing SQL queries by directly concatenating user input.

When raw SQL is necessary, use parameterized queries.

Never trust client-provided filtering or sorting expressions without validation.

---

## 9. Cross-Site Scripting (XSS)

XSS occurs when untrusted content is executed as browser code.

### Prevention

- Use Angular's built-in template escaping.
- Avoid unsafe HTML rendering.
- Sanitize user-generated rich text where supported.
- Validate uploaded content.
- Use appropriate Content Security Policy headers.
- Avoid inserting untrusted data directly into HTML.

Do not bypass Angular's security mechanisms unless there is a reviewed and justified requirement.

---

## 10. File Upload Security

Pellora may support uploads such as:

- Business logos.
- Staff profile images.
- Service images.
- Other approved documents.

### Security Requirements

- Validate file extensions.
- Validate actual file content and MIME type.
- Restrict file size.
- Generate safe filenames.
- Prevent executable uploads.
- Store files outside executable application directories.
- Restrict access to private files.
- Scan uploads where appropriate.

Never trust the file extension supplied by the client.

---

## 11. Booking Security

Booking operations require strict server-side validation.

### Requirements

- Verify customer identity.
- Verify service availability.
- Verify business and staff ownership.
- Validate booking location.
- Validate date and time.
- Recalculate prices on the backend.
- Prevent overlapping bookings.
- Enforce valid status transitions.
- Restrict cancellation and rescheduling permissions.

### Double-Booking Prevention

Use PostgreSQL transactions and exclusion constraints to prevent overlapping active bookings.

The backend must remain authoritative even when multiple customers attempt to reserve the same slot.

Never rely on frontend availability checks as the only protection against double-booking.

---

## 12. Payment Security

Payment integration may be introduced in a later phase.

When implemented:

- Use a trusted payment gateway.
- Never store raw card numbers or CVV values.
- Verify payment webhook signatures.
- Validate payment amounts on the backend.
- Use idempotency for payment operations.
- Record payment status changes.
- Prevent unauthorized refunds.
- Restrict access to financial records.

Do not treat a frontend payment success message as proof of payment.

Payment status must be confirmed through trusted server-side verification.

---

## 13. Rate Limiting

Apply rate limiting to sensitive endpoints.

| Endpoint | Recommended Protection |
|---|---|
| Login | Strict rate limit |
| Registration | Rate limit |
| OTP verification | Strict rate limit |
| Password reset | Strict rate limit |
| Public discovery | General rate limit |
| Booking creation | Abuse protection |
| Review submission | Rate limit |

Rate limits should be configured according to expected usage and operational requirements.

Use a shared cache or gateway-level rate limiting when multiple backend instances are deployed.

Do not rely only on in-memory counters in a multi-instance production environment.

---

## 14. Data Protection and Privacy

Pellora should collect only the information required to provide its services.

### Requirements

- Restrict access to customer information.
- Protect private business data.
- Avoid unnecessary personal data collection.
- Define data retention policies.
- Support account deletion workflows.
- Protect data exports.
- Restrict access to administrative data.
- Use encryption for sensitive data in transit and at rest.

### Sensitive Data

Examples include:

- Password credentials.
- Phone numbers.
- Email addresses.
- Home addresses.
- Booking notes.
- Payment-related information.

Sensitive information must not be exposed through public API responses or logs.

---

## 15. Database Security

### Requirements

- Use dedicated database credentials.
- Restrict network access.
- Avoid exposing PostgreSQL publicly.
- Use strong passwords.
- Apply least-privilege database permissions.
- Use encrypted database connections where supported.
- Maintain backups.
- Protect backup access.
- Keep database software updated.

The application database user should not have unnecessary administrative privileges.

---

## 16. Secrets Management

Secrets include:

- Django secret key.
- Database password.
- JWT signing key, if separately configured.
- Email credentials.
- External API keys.
- Payment gateway secrets.
- Cloud storage credentials.

### Rules

- Never commit secrets to Git.
- Never expose secrets to Angular or Flutter.
- Never print secrets in logs.
- Rotate credentials when compromised.
- Use secure environment or secret-management services.
- Restrict secret access to authorized deployment processes.

---

## 17. Security Headers

Configure appropriate HTTP security headers.

Examples include:

- Strict-Transport-Security.
- X-Content-Type-Options.
- Content-Security-Policy.
- Referrer-Policy.
- Frame protection through CSP `frame-ancestors` or appropriate legacy headers.

Configure headers at Django or the reverse proxy layer.

Test the final deployed response because proxy configuration may override application headers.

---

## 18. Audit Logging

Record important security and administrative events.

Examples:

- Login failures.
- Password changes.
- Account status changes.
- Permission changes.
- Business ownership changes.
- Booking cancellations by providers.
- Refund operations.
- Administrative actions.

Audit records should contain:

- Event type.
- Actor.
- Target resource.
- Timestamp.
- Relevant non-sensitive metadata.

Audit logs should not contain passwords, authentication tokens, or unnecessary personal information.

Restrict modification and deletion of audit records.

---

## 19. Dependency Security

Keep backend dependencies maintained.

Recommended practices:

- Pin production dependencies.
- Review dependency updates.
- Remove unused packages.
- Monitor known vulnerabilities.
- Run dependency security scans.
- Update Python and Django regularly.
- Review third-party packages before adoption.

Security scanning should be part of the development and release process.

---

## 20. Security Testing

Security tests should cover:

### Authentication

- Invalid credentials.
- Expired tokens.
- Refresh-token handling.
- Unauthorized requests.
- Password reset behavior.

### Authorization

- Customer accessing another customer's booking.
- Staff accessing another business.
- Provider accessing an unrelated business.
- Unauthorized administrative operations.

### API Security

- Invalid input.
- SQL injection attempts.
- Rate-limit enforcement.
- Unauthorized file access.
- Oversized uploads.

### Booking Security

- Double-booking attempts.
- Unauthorized cancellation.
- Invalid status transitions.
- Price manipulation.
- Staff assignment manipulation.

### Infrastructure

- HTTPS enforcement.
- Secure headers.
- Secret exposure checks.
- Database access restrictions.

---

## 21. Security Incident Response

If a security incident occurs:

1. Identify the affected system.
2. Contain the incident.
3. Revoke compromised credentials.
4. Investigate logs and access records.
5. Assess affected customer information.
6. Restore secure operations.
7. Apply necessary fixes.
8. Document the incident.
9. Complete required notifications according to applicable obligations.

Maintain a documented incident response procedure before production launch.

---

## 22. Security Implementation Checklist

### Authentication and Authorization

- [ ] JWT authentication configured.
- [ ] Password hashing configured.
- [ ] Token expiration configured.
- [ ] Refresh-token protection implemented.
- [ ] Role-based permissions implemented.
- [ ] Object-level permissions implemented.

### API Security

- [ ] HTTPS enforced.
- [ ] CORS restricted.
- [ ] CSRF protection configured where applicable.
- [ ] Input validation implemented.
- [ ] Rate limiting configured.
- [ ] Error responses sanitized.

### Data Security

- [ ] Database access restricted.
- [ ] Sensitive data protected.
- [ ] Secrets stored securely.
- [ ] Upload validation implemented.
- [ ] Backups protected.
- [ ] Audit logging implemented.

### Operations

- [ ] Dependencies scanned.
- [ ] Security tests implemented.
- [ ] Monitoring configured.
- [ ] Incident response procedure documented.

---

## 23. Final Guidelines

- Treat the backend as the source of truth for all permissions and business rules.
- Never trust frontend validation alone.
- Protect authentication credentials.
- Enforce object-level authorization.
- Secure booking and payment operations.
- Protect customer and business information.
- Keep secrets outside source control.
- Monitor security-relevant events.
- Test security controls continuously.