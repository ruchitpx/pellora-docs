# Pellora: API Monitoring

## 1. Introduction

This document defines the API monitoring strategy for Pellora.

Pellora uses Django REST Framework (DRF) to provide a shared backend API consumed by:

- Angular web application.
- Flutter mobile application.
- Provider dashboard.
- Administrative interfaces.
- Background processes and internal services where applicable.

The API is responsible for enforcing business rules, authentication, authorization, booking operations, availability checks, and data validation.

API monitoring helps ensure that endpoints remain available, responsive, secure, and reliable.

The backend remains the source of truth for booking rules, availability, permissions, and booking status transitions.

---

## 2. Objectives

API monitoring should:

1. Track API availability.
2. Monitor response times.
3. Track request volume.
4. Identify HTTP errors.
5. Detect slow endpoints.
6. Monitor authentication failures.
7. Identify authorization problems.
8. Monitor booking workflow reliability.
9. Detect unusual traffic patterns.
10. Track API resource consumption.
11. Monitor external dependency failures.
12. Support troubleshooting and capacity planning.

---

## 3. API Monitoring Scope

| Area | Monitoring Focus |
|---|---|
| Availability | Endpoint and API service health |
| Traffic | Request volume and throughput |
| Latency | Response time and percentiles |
| Errors | HTTP 4xx and 5xx responses |
| Authentication | Login and token-related failures |
| Authorization | Permission and ownership failures |
| Booking operations | Booking creation and state transitions |
| Validation | Invalid request patterns |
| Rate limiting | Throttled requests |
| Dependencies | Database, workers, and external services |
| Security | Suspicious request patterns |
| API versions | Usage and compatibility |

---

## 4. API Monitoring Architecture

```mermaid
flowchart TB
    subgraph Clients
        WEB["Angular Web"]
        MOBILE["Flutter Mobile"]
        ADMIN["Admin Interface"]
    end

    subgraph Backend
        PROXY["Reverse Proxy"]
        API["Django REST API"]
        AUTH["Authentication"]
        SERVICES["Business Services"]
        DB[("PostgreSQL")]
        WORKER["Background Workers"]
    end

    subgraph Observability
        MIDDLEWARE["Request Instrumentation"]
        LOGS["Structured API Logs"]
        METRICS["API Metrics"]
        TRACES["Distributed Traces"]
        ERRORS["Error Tracking"]
        DASH["API Dashboard"]
        ALERTS["Alerting"]
    end

    WEB --> PROXY
    MOBILE --> PROXY
    ADMIN --> PROXY

    PROXY --> API
    API --> AUTH
    API --> SERVICES
    SERVICES --> DB
    SERVICES --> WORKER

    API --> MIDDLEWARE
    MIDDLEWARE --> LOGS
    MIDDLEWARE --> METRICS
    MIDDLEWARE --> TRACES
    API --> ERRORS

    LOGS --> DASH
    METRICS --> DASH
    TRACES --> DASH
    ERRORS --> DASH
    METRICS --> ALERTS
```

The monitoring implementation may use application instrumentation, reverse-proxy metrics, infrastructure metrics, and an external observability platform.

The specific monitoring provider has not yet been selected.

---

## 5. API Availability Monitoring

API availability indicates whether clients can successfully reach and use the backend.

Monitor:

- API service availability.
- Reverse-proxy availability.
- Health endpoint status.
- Database readiness.
- Authentication service availability.
- Critical endpoint availability.
- Unexpected service restarts.

### Health Endpoints

The backend should expose health endpoints appropriate to the deployment architecture.

Example endpoint structure:

```text
GET /health/live
GET /health/ready
```

These paths are illustrative and should match the actual implementation.

**Liveness check**

Determines whether the application process is running and should remain active.

**Readiness check**

Determines whether the application can accept normal traffic, including whether critical dependencies are available.

Avoid making liveness checks depend on every external service. Otherwise, a temporary dependency failure could trigger unnecessary application restarts.

### Critical API Checks

Monitor representative operations such as:

- Public service discovery.
- Provider profile retrieval.
- Availability lookup.
- Authentication.
- Booking creation.
- Customer booking retrieval.

Synthetic checks should use dedicated test accounts and controlled test data.

Do not create real customer bookings as part of routine production health checks.

---

## 6. Request Volume Monitoring

Request volume helps identify usage patterns and unexpected traffic increases.

Track:

- Total requests.
- Requests per minute.
- Requests per second.
- Requests by endpoint.
- Requests by HTTP method.
- Requests by client type.
- Requests by API version.
- Requests by environment.

### Client Categories

Where available, distinguish traffic from:

- Angular web application.
- Flutter mobile application.
- Administrative interfaces.
- Internal services.
- Monitoring probes.

Avoid relying solely on user-agent strings because they can be modified or spoofed.

### Traffic Analysis

Use request-volume trends to identify:

- Normal usage patterns.
- Sudden traffic spikes.
- Unexpected traffic drops.
- Repeated polling.
- Automated abuse.
- Inefficient client requests.

Traffic metrics should not expose individual customer activity unnecessarily.

---

## 7. Response Time Monitoring

API latency measures the time required to process a request.

Track response-time percentiles:

- P50: median response time.
- P90: response time below which 90% of requests complete.
- P95: response time below which 95% of requests complete.
- P99: response time below which 99% of requests complete.

Percentiles help identify slow experiences that averages can hide.

### Monitor by Endpoint

Important endpoint categories include:

| Endpoint Category | Monitoring Focus |
|---|---|
| Authentication | Login and token refresh latency |
| Service discovery | Catalog retrieval time |
| Provider profiles | Profile and service loading time |
| Availability | Calendar and slot calculation time |
| Booking | Creation and modification latency |
| Customer bookings | Booking history retrieval time |
| Provider dashboard | Calendar and management operations |
| Administration | Administrative query performance |

### Latency Investigation

When latency increases:

1. Identify affected endpoints.
2. Compare latency by percentile.
3. Check request volume.
4. Inspect database query time.
5. Review application logs.
6. Inspect external dependency calls.
7. Check CPU and memory usage.
8. Review recent deployments.
9. Identify inefficient queries or serialization.
10. Verify the improvement after remediation.

Establish production latency targets after observing real workloads.

---

## 8. HTTP Status Code Monitoring

Monitor response codes to understand API behavior.

| Status Code | Meaning | Monitoring Focus |
|---|---|---|
| 200 | Successful request | Normal response |
| 201 | Resource created | Creation operations |
| 204 | Successful request without response body | Delete or update operations |
| 400 | Invalid request | Validation failures |
| 401 | Unauthenticated | Authentication problems |
| 403 | Forbidden | Permission failures |
| 404 | Resource not found | Missing resources |
| 409 | Conflict | Booking or state conflicts |
| 422 | Unprocessable content, if used | Validation failures |
| 429 | Too many requests | Rate limiting |
| 500 | Internal server error | Application failures |
| 502 | Bad gateway | Upstream service problems |
| 503 | Service unavailable | Service or dependency unavailability |
| 504 | Gateway timeout | Upstream timeout |

The actual API should follow a consistent documented error contract.

### Important Distinction

Not every 4xx response represents a system failure.

Examples:

- A customer submitting invalid booking data may correctly receive a 400 response.
- A user accessing a resource they do not own may correctly receive a 403 or 404 response according to the API's information-disclosure policy.
- A booking overlapping an existing booking may correctly receive a conflict response.
- A rate-limited request may correctly receive a 429 response.

Monitor unexpected changes in these responses rather than treating every 4xx response as an incident.

---

## 9. Error Rate Monitoring

Track errors by:

- Endpoint.
- HTTP method.
- Status code.
- Application version.
- Environment.
- Client category.
- Error category.

### Error Categories

1. Request validation errors.
2. Authentication errors.
3. Authorization errors.
4. Booking conflicts.
5. Database errors.
6. Serialization errors.
7. External integration errors.
8. Unexpected application exceptions.
9. Infrastructure-related errors.
10. Timeout errors.

### Error Rate

A basic error-rate calculation is:

\[
\text{Error Rate} =
\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
\]

Define which response categories count as failures for each dashboard.

For example, an availability dashboard may track 5xx responses separately from expected booking conflicts and validation errors.

---

## 10. Authentication Monitoring

Authentication is a critical API security boundary.

Monitor:

- Login success rate.
- Login failure rate.
- Token issuance failures.
- Token refresh failures.
- Expired token responses.
- Invalid token responses.
- Account lockout or throttling events where implemented.
- Unusual authentication traffic.

### Security Considerations

Authentication logs must not contain:

- Passwords.
- Access tokens.
- Refresh tokens.
- Authorization headers.
- Secret keys.
- Full authentication request bodies.

Monitor aggregated authentication patterns and restrict access to detailed security events.

---

## 11. Authorization Monitoring

Authorization ensures users can access only the resources and operations permitted to them.

Monitor:

- Permission-denied responses.
- Cross-account access attempts.
- Provider ownership failures.
- Staff access violations.
- Administrative permission failures.
- Repeated access to restricted resources.

### Important Rules

- Backend permissions must be enforced independently of frontend controls.
- Object ownership must be verified server-side.
- Provider and staff access must follow the configured role and business rules.
- Administrative operations should be monitored separately.
- Sensitive resources should not be exposed through predictable identifiers.

A permission-denied response can be normal behavior. Repeated unusual patterns may indicate abuse or an authorization defect.

---

## 12. Booking API Monitoring

Booking operations are among Pellora's most important API workflows.

Monitor the complete booking lifecycle.

### Booking Operations

- Availability retrieval.
- Booking creation.
- Booking confirmation.
- Booking modification.
- Booking cancellation.
- Booking completion.
- No-show handling.
- Customer booking retrieval.
- Provider booking management.

### Booking Metrics

| Metric | Purpose |
|---|---|
| Booking creation requests | Measure booking demand |
| Successful booking creations | Measure successful operations |
| Booking conflict responses | Identify schedule contention |
| Booking validation failures | Identify invalid requests |
| Booking cancellations | Track cancellation activity |
| Confirmation operations | Track provider response |
| Booking modification failures | Identify workflow problems |
| Booking API latency | Measure customer experience |

### Booking Statuses

Pellora uses the following booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Monitor transitions between statuses according to the backend's implemented transition rules.

### Booking Locations

Booking operations may use:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Monitor validation and processing failures for each supported location type.

### Concurrency Monitoring

Multiple customers may request overlapping appointments.

Monitor:

- Conflict responses.
- Database exclusion constraint violations.
- Duplicate submission attempts.
- Transaction failures.
- Booking creation latency.
- Unexpected booking state inconsistencies.

A rejected conflicting booking is an expected business outcome, not necessarily an API error.

---

## 13. API Validation Monitoring

Input validation protects the backend from malformed or unsupported requests.

Monitor:

- Invalid field values.
- Missing required fields.
- Invalid date and time values.
- Invalid booking locations.
- Unsupported booking status changes.
- Invalid identifiers.
- Incorrect request content types.
- Payload-size violations.

### Validation Trends

Unexpected increases in validation failures may indicate:

- Frontend regressions.
- Mobile application compatibility issues.
- API contract changes.
- Client-side validation problems.
- Automated abuse.

Avoid storing complete request bodies in logs when they may contain personal or sensitive information.

---

## 14. Rate Limiting Monitoring

Rate limiting protects the API from excessive or abusive traffic.

Monitor:

- 429 response count.
- Rate-limit events by endpoint.
- Rate-limit events by client or account where safely identifiable.
- Repeated request patterns.
- Authentication endpoint traffic.
- Availability endpoint traffic.
- Excessive booking submissions.

### Rate Limiting Considerations

Different endpoint categories may require different limits.

For example:

- Authentication endpoints.
- Public service discovery.
- Availability searches.
- Booking creation.
- File uploads.
- Administrative operations.

Rate limits should account for legitimate customer behavior and mobile network retries.

Do not use rate limiting as a substitute for authorization or booking concurrency protection.

---

## 15. API Dependency Monitoring

API operations depend on internal and external services.

Monitor dependencies such as:

- PostgreSQL.
- Background workers.
- Notification services.
- Email providers.
- Push notification infrastructure.
- WhatsApp integration links or services where applicable.
- File storage.
- Future payment services.
- Future map and location services.

### Dependency Metrics

Track:

- Dependency availability.
- Request duration.
- Error rate.
- Timeout frequency.
- Retry count.
- Circuit-breaker state where implemented.
- Queue delay where applicable.

### Failure Isolation

A failure in an optional external service should not unnecessarily make unrelated API functionality unavailable.

For example, a notification provider failure should not automatically undo a successfully committed booking.

Where asynchronous processing is used, monitor the corresponding task and delivery status.

---

## 16. API Logging

API logs should support debugging, auditing, and incident investigation.

### Recommended Log Fields

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "INFO",
  "service": "pellora-back",
  "environment": "production",
  "request_id": "example-request-id",
  "method": "POST",
  "path": "/api/v1/bookings/",
  "status_code": 201,
  "duration_ms": 145,
  "client_type": "web"
}
```

This is an illustrative structure, not a finalized API log schema.

### Logging Requirements

- Use structured logs.
- Use UTC timestamps.
- Include request correlation identifiers.
- Record request method and route.
- Record response status.
- Record request duration.
- Include safe error categories.
- Exclude credentials and sensitive payloads.
- Apply appropriate log retention.
- Restrict access to production logs.

Prefer route templates over raw URLs when raw paths may contain sensitive identifiers.

---

## 17. Request Correlation and Distributed Tracing

A single user operation may involve several backend components.

For example, booking creation may involve:

1. API request handling.
2. Authentication.
3. Permission checks.
4. Availability validation.
5. Database queries.
6. Booking transaction.
7. Notification task scheduling.

A correlation identifier helps connect related logs.

Distributed tracing can provide visibility into time spent across these operations.

### Recommended Trace Attributes

- Service name.
- Environment.
- API route.
- HTTP method.
- HTTP status.
- Request duration.
- Database operation duration.
- External dependency duration.
- Trace identifier.
- Application version.

Avoid including sensitive personal information or authentication tokens in trace attributes.

See `distributed-tracing.md` for the detailed tracing strategy.

---

## 18. API Version Monitoring

Pellora's API may evolve as the Angular and Flutter applications develop.

Monitor:

- Requests by API version.
- Endpoint usage by client version.
- Deprecated endpoint usage.
- Unsupported client versions.
- API contract failures.
- Compatibility-related errors.

### Versioning Strategy

The API may use versioned paths such as:

```text
/api/v1/
```

This is an illustrative convention.

Before removing or changing an API contract:

1. Identify affected clients.
2. Review version usage.
3. Communicate the change.
4. Update supported clients.
5. Monitor migration progress.
6. Retire obsolete endpoints according to the compatibility policy.

Mobile applications may remain on older versions longer than the web application, so compatibility should be considered before introducing breaking changes.

---

## 19. API Security Monitoring

Monitor suspicious API behavior, including:

- Repeated failed authentication attempts.
- Unusual request rates.
- Unexpected access-denied patterns.
- Repeated invalid identifiers.
- Suspicious file upload attempts.
- Unexpected administrative operations.
- Unusual request sources.
- Excessive endpoint scanning.

### Security Requirements

- Enforce HTTPS.
- Protect authentication credentials.
- Apply endpoint-specific throttling.
- Validate request data.
- Enforce backend authorization.
- Avoid exposing stack traces.
- Monitor privileged operations.
- Protect API documentation and administrative endpoints according to access policy.

API monitoring should complement the security controls documented in `../security/api-security.md`.

---

## 20. API Metrics

Recommended metrics:

| Metric | Purpose |
|---|---|
| Total request count | Measure API traffic |
| Request rate | Monitor throughput |
| Request latency | Measure response time |
| P95 latency | Track slower requests |
| P99 latency | Identify tail latency |
| 4xx count | Monitor client-side failures |
| 5xx count | Monitor server-side failures |
| Error rate | Measure failure frequency |
| Authentication failures | Monitor login and token problems |
| Authorization failures | Monitor permission problems |
| 429 count | Monitor throttling |
| Booking creation count | Track booking demand |
| Booking conflict count | Track scheduling contention |
| Database duration | Identify database bottlenecks |
| Dependency duration | Identify external service delays |

Metrics should use consistent names, units, labels, and collection intervals.

Avoid using user IDs, booking IDs, or other high-cardinality values as metric labels.

---

## 21. Alerting Strategy

Suggested alerts:

| Alert | Trigger Condition |
|---|---|
| API unavailable | Health checks repeatedly fail |
| High 5xx rate | Server errors exceed the defined threshold |
| High latency | P95 or P99 latency exceeds the service objective |
| Traffic anomaly | Request volume changes unexpectedly |
| Authentication failure spike | Failed login activity rises unusually |
| Authorization anomaly | Unusual permission-denied patterns occur |
| Rate-limit spike | 429 responses increase unexpectedly |
| Booking failure increase | Booking operations fail more frequently |
| Database dependency failure | Database connectivity is degraded |
| External service failure | Dependency errors exceed acceptable levels |
| Queue backlog | Background task delay becomes excessive |
| API version issue | A client version produces unexpected failures |

Thresholds should be calibrated against real production traffic.

Alerts should include:

- Environment.
- Service.
- Endpoint or route category.
- Severity.
- Detection time.
- Relevant dashboard.
- Trace or request reference where available.
- Suggested investigation steps.

---

## 22. API Dashboards

### API Overview

Display:

- Total requests.
- Request rate.
- Error rate.
- P50, P95, and P99 latency.
- API availability.
- Current incidents.

### Endpoint Performance

Display:

- Most frequently used endpoints.
- Slowest endpoints.
- Endpoints with the highest error rates.
- Latency trends by endpoint.
- HTTP status distribution.

### Authentication and Security

Display:

- Login success and failure rates.
- Token refresh failures.
- Permission-denied responses.
- Rate-limit events.
- Suspicious traffic patterns.

### Booking Operations

Display:

- Booking creation attempts.
- Successful booking creations.
- Booking conflicts.
- Validation failures.
- Cancellation operations.
- Booking API latency.

### Dependencies

Display:

- Database response time.
- Worker availability.
- Queue delay.
- Notification provider failures.
- External dependency latency.

Dashboards should support filtering by environment, service, endpoint, and time range.

---

## 23. Incident Investigation Procedure

When an API alert occurs:

1. Identify the affected environment.
2. Check API health and availability.
3. Identify affected endpoints.
4. Review request volume and latency.
5. Examine HTTP status distributions.
6. Inspect relevant structured logs.
7. Follow request IDs or trace IDs.
8. Check database and dependency health.
9. Review recent deployments or configuration changes.
10. Identify affected customer or provider workflows.
11. Apply the appropriate mitigation.
12. Verify API recovery.
13. Record the root cause and follow-up actions.

For booking incidents, verify database consistency and booking state before attempting manual corrections.

---

## 24. Implementation Recommendations

### Phase 1: Essential Monitoring

- Add request logging.
- Add request correlation IDs.
- Monitor HTTP status codes.
- Monitor API availability.
- Track request volume.
- Track response time.
- Monitor server errors.

### Phase 2: Business and Security Monitoring

- Monitor authentication failures.
- Monitor authorization failures.
- Track booking operations.
- Monitor booking conflicts.
- Track rate-limit events.
- Monitor external dependencies.
- Build API dashboards.

### Phase 3: Advanced Observability

- Add distributed tracing.
- Establish endpoint-level performance baselines.
- Introduce synthetic API checks.
- Improve anomaly detection.
- Monitor API version adoption.
- Correlate frontend and backend errors.
- Refine alerting based on production behavior.

---

## 25. API Monitoring Checklist

### Availability

- [ ] API health endpoints are configured.
- [ ] API availability is monitored.
- [ ] Readiness checks cover critical dependencies.
- [ ] Critical API operations are tested.
- [ ] Service failures generate alerts.

### Performance

- [ ] Request volume is tracked.
- [ ] Response times are measured.
- [ ] P95 and P99 latency are monitored.
- [ ] Slow endpoints are identified.
- [ ] Database query time is observable.
- [ ] Dependency latency is tracked.

### Errors

- [ ] HTTP status codes are monitored.
- [ ] Server errors generate alerts.
- [ ] Validation failures are tracked.
- [ ] Authentication errors are monitored.
- [ ] Authorization errors are monitored.
- [ ] Booking conflicts are distinguished from unexpected failures.

### Booking Operations

- [ ] Booking creation is monitored.
- [ ] Booking status transitions are tracked.
- [ ] Booking cancellation is monitored.
- [ ] Availability failures are tracked.
- [ ] Concurrency conflicts are monitored.
- [ ] Booking transaction failures are investigated.

### Security

- [ ] Authentication activity is monitored.
- [ ] Authorization failures are reviewed.
- [ ] Rate-limit events are tracked.
- [ ] Suspicious request patterns are identified.
- [ ] Sensitive data is excluded from logs.
- [ ] Administrative operations are monitored.

### Observability

- [ ] Structured API logs are available.
- [ ] Request IDs are generated or propagated.
- [ ] Distributed tracing is configured where appropriate.
- [ ] API dashboards are available.
- [ ] Critical alerts are configured.
- [ ] Log and metric access is restricted.

### Compatibility

- [ ] API versions are monitored.
- [ ] Client versions can be identified safely.
- [ ] Deprecated endpoint usage is tracked.
- [ ] Mobile compatibility is considered.
- [ ] API contract changes are monitored.

---

## 26. Related Documentation

### Monitoring

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [Database Monitoring](database-monitoring.md)
- [Frontend Monitoring](frontend-monitoring.md)
- [Mobile Monitoring](mobile-monitoring.md)
- [Background Task Monitoring](background-task-monitoring.md)
- [External Integration Monitoring](external-integration-monitoring.md)
- [Logging Strategy](logging-strategy.md)
- [Distributed Tracing](distributed-tracing.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)

### Backend

- [API Standards](../backend/api-standards.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Error Handling and Logging](../backend/error-handling-and-logging.md)
- [API Documentation](../backend/api-documentation.md)

### Security

- [API Security](../security/api-security.md)
- [Authentication and Authorization](../security/authentication-and-authorization.md)
- [Logging and Auditing](../security/logging-and-auditing.md)

---

## 27. Maintenance

Review API monitoring whenever:

- New API endpoints are introduced.
- Existing API contracts change.
- Booking workflows change.
- Authentication or authorization rules change.
- New client applications are introduced.
- API traffic increases.
- External integrations are added.
- Performance incidents occur.
- New security risks are identified.

API monitoring should provide reliable visibility into Pellora's customer, provider, and administrative workflows while protecting application and user data.