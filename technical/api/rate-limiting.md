# API Rate Limiting

## 1. Purpose

This document defines rate-limiting standards for Pellora's REST API.

Rate limiting controls how frequently clients can access API endpoints within a defined period.

It helps:

- Protect backend resources.
- Reduce accidental request spikes.
- Mitigate brute-force authentication attempts.
- Prevent API abuse.
- Protect database performance.
- Control external integration usage.
- Maintain service availability.
- Provide predictable client retry behavior.

Rate limiting should be implemented centrally in the Django REST Framework backend, with additional protection at the infrastructure level where appropriate.

## 2. Rate-limiting architecture

Pellora uses a centralized API architecture.

Angular and Flutter communicate with the same Django REST API, so rate limits should be enforced consistently regardless of the client application.

```mermaid id="m8v2kd"
flowchart TD
    A["Angular Web Client"] --> D["API Gateway / Reverse Proxy"]
    B["Flutter Mobile Client"] --> D
    C["Admin Client"] --> D
    D --> E["Django REST API"]
    E --> F["Rate Limit Evaluation"]
    F --> G{"Request Allowed?"}
    G -->|Yes| H["Authentication and Authorization"]
    H --> I["Business Logic"]
    I --> J["PostgreSQL / External Services"]
    G -->|No| K["HTTP 429 Response"]
```

Rate limiting should be applied before expensive application operations whenever practical.

## 3. Rate-limiting principles

Pellora should follow these principles:

1. Protect sensitive and expensive endpoints.
2. Apply limits on the backend rather than relying on client behavior.
3. Use different policies for different endpoint categories.
4. Avoid unnecessarily restricting ordinary user activity.
5. Return predictable rate-limit responses.
6. Support legitimate traffic spikes through configurable policies.
7. Monitor rate-limit events.
8. Avoid exposing sensitive account or infrastructure information.
9. Use shared rate-limit state when running multiple backend instances.
10. Review limits using real production traffic.

Rate limiting is one layer of API protection, not a replacement for authentication, authorization, validation, or infrastructure security.

## 4. Rate-limiting categories

Different API operations have different risk profiles.

| Category | Examples | Protection priority |
|---|---|---|
| Authentication | Login, registration, password reset | High |
| Public discovery | Provider and service listings | Medium |
| Booking | Create, cancel, reschedule | High |
| Availability | Available slot searches | Medium to high |
| File uploads | Image and document uploads | High |
| Notifications | Device registration, notification actions | Medium |
| Administrative | User and provider management | High |
| Reporting | Dashboard and analytical queries | Medium to high |
| General API | Ordinary authenticated requests | Standard |

Limits should be configurable independently for each category.

## 5. Rate-limit dimensions

A rate limit can be evaluated using one or more dimensions.

### 5.1 IP address

Useful for:

- Login attempts.
- Registration requests.
- Public discovery.
- Anonymous API access.
- Suspicious traffic detection.

IP-based limits should account for shared networks, mobile carriers, proxies, and reverse proxies.

The backend must only trust forwarded client IP headers from explicitly trusted proxy infrastructure.

### 5.2 Authenticated user

Useful for:

- Booking operations.
- Profile updates.
- Notification actions.
- Service management.
- Other authenticated API requests.

User-based limits help prevent one account from generating excessive traffic.

### 5.3 Endpoint

Useful for operations with different processing costs.

For example:

- Login may have a strict limit.
- Provider discovery may allow more requests.
- File uploads may have lower request limits.
- Reporting endpoints may have stricter limits.

### 5.4 Provider or business account

Some operations may need limits based on the provider account rather than an individual staff user.

Examples:

- Staff management.
- Service management.
- Booking administration.
- Bulk operations.
- Reporting.

### 5.5 API credential or integration identity

If Pellora later introduces external API access, limits may be associated with individual API credentials or integration identities.

Credentials must be securely identified and must not be exposed in logs.

## 6. Proposed initial rate limits

The following table provides illustrative starting values.

| Endpoint category | Suggested limit | Window |
|---|---:|---|
| Login | 5 attempts | 1 minute |
| Registration | 5 requests | 1 hour |
| Password reset | 3 requests | 1 hour |
| Public discovery | 60 requests | 1 minute |
| Availability search | 30 requests | 1 minute |
| Booking creation | 10 requests | 1 minute |
| Booking cancellation | 10 requests | 1 minute |
| Profile updates | 20 requests | 1 minute |
| File uploads | 10 requests | 1 hour |
| Notification actions | 30 requests | 1 minute |
| General authenticated API | 120 requests | 1 minute |
| Administrative operations | 60 requests | 1 minute |

These values are not finalized production limits.

Actual policies should consider:

- Expected user behavior.
- API response times.
- Database query cost.
- External service quotas.
- Infrastructure capacity.
- Abuse patterns.
- Legitimate concurrent activity.

## 7. Authentication endpoint protection

Authentication endpoints require additional protection because they are common targets for automated abuse.

Important endpoints include:

```text
POST /api/v1/auth/login/
POST /api/v1/auth/register/
POST /api/v1/auth/password-reset/
POST /api/v1/auth/token/refresh/
```

Recommended protections:

- IP-based rate limiting.
- Account-aware abuse detection.
- Request validation.
- Generic login failure messages.
- Monitoring of repeated failures.
- Temporary restrictions for suspicious activity.
- Appropriate password-reset controls.

### Important considerations

- Avoid permanently locking accounts based only on unauthenticated requests.
- Do not reveal whether an email address exists.
- Do not expose authentication credentials in logs.
- Avoid allowing refresh-token requests to bypass all abuse controls.
- Consider legitimate users behind shared IP addresses.

Rate limits should not become an easy mechanism for attackers to deny service to other users.

## 8. Booking endpoint protection

Booking operations affect important business data and should have dedicated protections.

Potential endpoints:

```text
POST /api/v1/bookings/
POST /api/v1/bookings/{id}/cancel/
POST /api/v1/bookings/{id}/reschedule/
POST /api/v1/bookings/{id}/confirm/
```

Requirements:

- Apply authenticated user or provider-level limits.
- Validate booking ownership and permissions.
- Revalidate availability on the backend.
- Use database transactions.
- Enforce booking conflict constraints.
- Apply idempotency where appropriate.
- Monitor repeated failed booking attempts.

### Rate limiting and idempotency

Rate limiting does not prevent duplicate bookings by itself.

For example, a client may submit the same booking request twice because of a network timeout.

The backend should use an idempotency mechanism where appropriate to recognize repeated requests and avoid creating duplicate operations.

Booking availability must remain protected by PostgreSQL integrity constraints, including the planned exclusion constraint for overlapping active bookings per staff member.

## 9. Availability search protection

Availability searches can generate substantial database activity.

Potential endpoint:

```text
GET /api/v1/availability/slots/
```

Recommended protections:

- Per-user request limits.
- IP-based limits for public access.
- Date-range validation.
- Maximum search window.
- Maximum number of requested resources.
- Query optimization.
- Appropriate caching.
- Monitoring of expensive searches.

The backend should reject excessively broad queries rather than allowing unrestricted availability calculations.

Cached availability results must not replace transactional validation during booking creation.

## 10. File upload protection

File uploads consume bandwidth, storage, and processing resources.

Recommended controls:

- Limit upload requests.
- Enforce maximum file sizes.
- Validate file extensions.
- Validate MIME types and actual file content.
- Restrict allowed formats.
- Apply user and IP-based limits where appropriate.
- Prevent repeated storage abuse.
- Monitor failed uploads.
- Apply malware scanning where appropriate.

Infrastructure-level request-size limits should complement application-level validation.

## 11. Administrative API protection

Administrative endpoints may perform sensitive or expensive operations.

Examples:

- User management.
- Provider approval.
- Account suspension.
- Booking administration.
- Reporting.
- Audit log access.

Requirements:

- Require appropriate administrative permissions.
- Apply per-user limits.
- Apply stricter limits to expensive operations.
- Record sensitive administrative actions.
- Monitor unusual request patterns.
- Avoid exposing administrative endpoints publicly without authentication.

Rate limits must not replace role-based authorization.

## 12. HTTP 429 response

When a client exceeds its allowed request rate, the API should return HTTP 429.

Example:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 60
```

Recommended response body:

```json
{
  "success": false,
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Too many requests. Please try again later."
  }
}
```

The response may include additional retry information when appropriate.

### Response requirements

- Return HTTP 429.
- Use the standard Pellora error structure.
- Include `Retry-After` when a reliable retry time is available.
- Avoid exposing internal rate-limit configuration.
- Do not reveal sensitive user or account information.

## 13. Rate-limit response headers

The API may expose standard rate-limit metadata.

Example:

```http
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 15
X-RateLimit-Reset: 1797480000
Retry-After: 30
```

These headers are illustrative.

Recommended fields:

| Header | Description |
|---|---|
| `X-RateLimit-Limit` | Maximum requests in the current window |
| `X-RateLimit-Remaining` | Remaining requests in the current window |
| `X-RateLimit-Reset` | Time when the current limit window resets |
| `Retry-After` | Suggested waiting period before retrying |

The final header convention should be consistent across the API.

Do not expose internal identifiers or sensitive throttling keys in headers.

## 14. Django REST Framework implementation

Django REST Framework provides built-in throttling classes.

Common options include:

- `AnonRateThrottle`
- `UserRateThrottle`
- `ScopedRateThrottle`

Illustrative configuration:

```python
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "60/minute",
        "user": "120/minute",
        "login": "5/minute",
        "booking": "10/minute",
        "availability": "30/minute",
        "uploads": "10/hour",
    },
}
```

The exact settings should be adjusted for the deployed architecture.

### 14.1 Scoped throttling

Endpoint-specific throttling can be configured using scopes.

Illustrative example:

```python
from rest_framework.throttling import ScopedRateThrottle
from rest_framework.views import APIView


class BookingCreateView(APIView):
    throttle_classes = [ScopedRateThrottle]
    throttle_scope = "booking"

    def post(self, request):
        ...
```

The endpoint must also implement the required authentication, authorization, validation, and booking logic.

### 14.2 Important limitations

DRF's built-in throttling is useful for application-level request control, but it should not be treated as a complete denial-of-service defense.

Its default cache-based behavior is not guaranteed to provide perfectly atomic limits under high concurrency.

For production deployments:

- Use a shared cache or rate-limit store when multiple backend instances are involved.
- Evaluate concurrency behavior.
- Consider infrastructure-level request limiting.
- Monitor actual throttling effectiveness.
- Avoid relying exclusively on application-level throttling for large-scale abuse protection.

## 15. Shared rate-limit storage

When Pellora runs multiple backend instances, rate-limit state should be shared.

Otherwise, each instance may maintain separate counters and allow more requests than intended.

A shared storage system should support:

- Fast counter updates.
- Expiration of old counters.
- Consistent behavior across instances.
- Monitoring.
- Appropriate availability and capacity.

Redis is one possible implementation, but the production cache and rate-limit infrastructure have not been finalized.

The selected implementation should be documented before deployment.

## 16. Infrastructure-level protection

Application throttling should be complemented by infrastructure controls.

Possible controls include:

- Reverse proxy request limits.
- API gateway throttling.
- Web application firewall rules.
- Connection limits.
- Request body size restrictions.
- Timeout configuration.
- Network-level abuse protection.
- DDoS protection provided by the hosting platform.

The exact infrastructure solution depends on the deployment platform, which has not yet been selected.

Infrastructure-level controls should be configured without blocking legitimate customers or mobile users.

## 17. Angular client behavior

The Angular application should handle HTTP 429 responses centrally.

Recommended behavior:

- Read `Retry-After` when available.
- Display a clear message.
- Disable repeated submissions temporarily when appropriate.
- Avoid automatically retrying every failed request.
- Preserve user-entered form data.
- Prevent accidental duplicate booking submissions.
- Restore normal interaction after the waiting period.

Example:

```typescript
if (error.status === 429) {
  const retryAfter = error.headers.get('Retry-After');

  // Display an appropriate waiting message.
  // Avoid retrying until the allowed time.
}
```

The client should not attempt to bypass rate limits by changing request headers or repeatedly creating new sessions.

## 18. Flutter client behavior

The Flutter application should handle rate-limit responses through its centralized networking and error-handling layer.

Recommended behavior:

- Detect HTTP 429.
- Parse `Retry-After`.
- Display a useful message.
- Prevent repeated button submissions.
- Preserve form data.
- Avoid uncontrolled automatic retries.
- Restore normal interaction after the waiting period.

Illustrative Dio handling:

```dart
if (error.response?.statusCode == 429) {
  final retryAfter =
      error.response?.headers.value('retry-after');

  // Parse retry information.
  // Inform the user and delay eligible retries.
}
```

The mobile application should not assume that every endpoint uses the same rate limit.

## 19. Monitoring and alerting

Rate-limit events should be monitored as part of API operations.

Recommended metrics:

| Metric | Purpose |
|---|---|
| Total HTTP 429 responses | Measures throttling activity |
| Rate-limit events by endpoint | Identifies heavily restricted operations |
| Rate-limit events by user category | Detects unusual usage patterns |
| Repeated authentication failures | Identifies possible credential attacks |
| Repeated booking failures | Detects suspicious or problematic behavior |
| Upload rejection rate | Identifies storage abuse or validation issues |
| Request volume by IP | Helps identify unusual traffic patterns |

Monitoring should avoid exposing personal data unnecessarily.

### Alert examples

Potential alerts include:

- Sudden increase in HTTP 429 responses.
- Unusual login failure volume.
- Repeated suspicious requests from one source.
- Unexpected increases in booking creation attempts.
- Excessive file upload activity.
- Rate-limit storage unavailable.

Thresholds should be calibrated using real traffic.

## 20. Rate-limit bypass prevention

Rate limiting must be implemented so clients cannot trivially bypass restrictions.

Important controls:

- Do not trust arbitrary forwarded IP headers.
- Use authenticated identities where available.
- Normalize rate-limit keys.
- Avoid using client-controlled identifiers as trusted identity.
- Apply limits at multiple relevant dimensions.
- Protect refresh-token endpoints.
- Avoid unrestricted anonymous endpoints.
- Ensure all backend instances share the intended state.
- Restrict administrative configuration changes.

Rate-limit keys should not contain raw credentials or unnecessary personal information.

## 21. Testing strategy

Rate limiting should be tested independently and as part of API integration tests.

### Functional tests

- [ ] Requests below the configured limit succeed.
- [ ] Requests above the limit return HTTP 429.
- [ ] Retry information is returned when configured.
- [ ] Different endpoint scopes use the correct limits.
- [ ] Anonymous and authenticated requests are handled correctly.
- [ ] Limits reset according to the configured window.

### Security tests

- [ ] IP spoofing does not bypass limits.
- [ ] Authentication endpoints are protected.
- [ ] User identifiers cannot be manipulated.
- [ ] Sensitive values are not included in rate-limit keys.
- [ ] Administrative endpoints have appropriate restrictions.
- [ ] Shared storage behaves consistently across instances.

### Client tests

- [ ] Angular handles HTTP 429.
- [ ] Flutter handles HTTP 429.
- [ ] Retry information is parsed correctly.
- [ ] Repeated submissions are prevented where appropriate.
- [ ] User-entered data is preserved.
- [ ] Automatic retries are bounded.

### Performance tests

- [ ] Rate-limit evaluation adds acceptable overhead.
- [ ] Shared storage handles expected request volume.
- [ ] Concurrent requests behave as expected.
- [ ] Rate-limit storage failure is handled safely.
- [ ] Infrastructure limits do not block legitimate traffic.

## 22. Operational considerations

Rate limits should be reviewed periodically.

Review factors:

- Growth in customer activity.
- Provider usage patterns.
- Mobile traffic characteristics.
- API response times.
- Database load.
- External service quotas.
- Abuse reports.
- False-positive throttling.
- Infrastructure capacity.

Changes to production rate limits should be controlled and documented.

If rate limits are temporarily increased during an incident or traffic spike, the change should have an owner and a review point.

## 23. Implementation checklist

### Backend

- [ ] Configure default API throttling.
- [ ] Define endpoint-specific scopes.
- [ ] Protect authentication endpoints.
- [ ] Protect booking operations.
- [ ] Protect availability searches.
- [ ] Protect file uploads.
- [ ] Protect administrative endpoints.
- [ ] Standardize HTTP 429 responses.
- [ ] Configure shared rate-limit storage where required.

### Infrastructure

- [ ] Configure reverse proxy or gateway protection.
- [ ] Set request size limits.
- [ ] Configure appropriate timeouts.
- [ ] Protect against abusive traffic.
- [ ] Monitor shared storage health.
- [ ] Review trusted proxy configuration.

### Frontend and mobile

- [ ] Handle HTTP 429 consistently.
- [ ] Respect retry information.
- [ ] Prevent accidental repeated submissions.
- [ ] Avoid uncontrolled retries.
- [ ] Preserve user-entered data.

### Operations

- [ ] Monitor rate-limit metrics.
- [ ] Configure appropriate alerts.
- [ ] Review false positives.
- [ ] Adjust limits based on traffic.
- [ ] Document production changes.

## 24. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [API Security](api-security.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [Booking Endpoints](booking-endpoints.md)
- [Media Endpoints](media-endpoints.md)
- [Security Architecture](../security/security-architecture.md)
- [Monitoring and Logging](../monitoring/api-monitoring.md)
- [Backend Performance and Optimization](../backend/performance-and-optimization.md)

---

**Document status:** API rate-limiting standards.

**Important:** Rate limits, storage technology, infrastructure protections, and monitoring thresholds are proposed guidelines. Finalize them according to actual traffic, deployment architecture, security requirements, and production performance.