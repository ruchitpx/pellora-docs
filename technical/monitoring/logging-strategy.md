# Pellora: Logging Strategy

## 1. Introduction

This document defines the centralized logging strategy for Pellora.

Logging provides a record of application activity, system behavior, errors, security events, and operational incidents.

Pellora consists of multiple applications and services:

- Django backend (`pellora-back`).
- Angular frontend (`pellora-front`).
- Flutter mobile application (`pellora-app`).
- PostgreSQL database.
- Background workers and scheduled tasks.
- External integrations.
- Infrastructure and deployment components.

Each component should produce useful, consistent, and secure logs.

The logging strategy should make it possible to investigate issues across application boundaries without exposing customer information, credentials, or other sensitive data.

---

## 2. Objectives

The logging system should:

1. Provide visibility into application behavior.
2. Support debugging and incident investigation.
3. Track API requests and responses safely.
4. Record application errors.
5. Monitor booking-related business events.
6. Support security investigations.
7. Correlate events across services.
8. Provide consistent log formats.
9. Protect sensitive information.
10. Support log search and analysis.
11. Define retention and access policies.
12. Support production operations.

---

## 3. Logging Architecture

```mermaid
flowchart TB
    subgraph Applications
        BACK["Django Backend"]
        FRONT["Angular Frontend"]
        MOBILE["Flutter Application"]
        WORKER["Background Workers"]
    end

    subgraph Infrastructure
        DB["PostgreSQL"]
        PROXY["Reverse Proxy"]
        CONTAINER["Containers / Runtime"]
    end

    subgraph Logging
        COLLECTOR["Log Collection"]
        PROCESSOR["Log Processing"]
        STORAGE["Centralized Log Storage"]
        SEARCH["Log Search"]
    end

    subgraph Operations
        DASHBOARD["Log Dashboards"]
        ALERTS["Log-based Alerts"]
        INCIDENTS["Incident Investigation"]
    end

    BACK --> COLLECTOR
    FRONT --> COLLECTOR
    MOBILE --> COLLECTOR
    WORKER --> COLLECTOR
    DB --> COLLECTOR
    PROXY --> COLLECTOR
    CONTAINER --> COLLECTOR

    COLLECTOR --> PROCESSOR
    PROCESSOR --> STORAGE
    STORAGE --> SEARCH

    SEARCH --> DASHBOARD
    SEARCH --> ALERTS
    DASHBOARD --> INCIDENTS
    ALERTS --> INCIDENTS
```

This is a logical architecture. The actual log collection, processing, and storage tools have not yet been selected.

---

## 4. Logging Principles

### 4.1 Structured Logging

Logs should use structured formats rather than relying exclusively on free-form text.

JSON is recommended for backend and worker logs.

Structured logs make it easier to:

- Search by event type.
- Filter by service.
- Group errors.
- Correlate requests.
- Build dashboards.
- Generate alerts.

### 4.2 Consistent Fields

Applications should use common fields wherever possible.

Examples:

- Timestamp.
- Log level.
- Service name.
- Environment.
- Event name.
- Request identifier.
- Correlation identifier.
- Error category.

### 4.3 Useful Context

A log entry should provide enough context to understand what happened.

Avoid logging excessive information that does not help debugging or operations.

### 4.4 Security and Privacy

Never log:

- Passwords.
- Access tokens.
- Refresh tokens.
- API keys.
- Secret credentials.
- Full payment card details.
- CVV values.
- Private authentication headers.

Sensitive personal information should be excluded or redacted.

### 4.5 Centralized Access

Production logs should be accessible through approved operational tools with role-based access.

Do not require developers to access production servers directly merely to inspect routine application logs.

---

## 5. Log Levels

Pellora should use consistent log levels.

| Level | Purpose | Example |
|---|---|---|
| DEBUG | Detailed diagnostic information | Internal processing details in development |
| INFO | Normal application events | API request completed |
| WARNING | Unexpected but recoverable condition | External provider temporarily unavailable |
| ERROR | Operation failed | Booking notification processing failed |
| CRITICAL | Severe failure requiring urgent attention | Essential application service unavailable |

### DEBUG

Use for detailed diagnostic information.

Examples:

- Internal function execution.
- Non-sensitive configuration diagnostics.
- Development-only troubleshooting.

DEBUG logging should normally be disabled or restricted in production.

### INFO

Use for meaningful application activity.

Examples:

- User authentication succeeded.
- Booking created.
- Booking status changed.
- Background task completed.

### WARNING

Use when something unexpected occurs but the application can continue.

Examples:

- Temporary external service failure.
- Retry scheduled.
- Deprecated API usage.
- Unusual but recoverable application condition.

### ERROR

Use when an operation fails.

Examples:

- Database transaction failure.
- API dependency failure.
- Background task failure.
- File upload failure.

### CRITICAL

Use for severe conditions affecting essential system operation.

Examples:

- Application cannot initialize.
- Critical database dependency unavailable.
- Required processing service has stopped.

Log levels should reflect operational severity, not simply the importance of a business event.

---

## 6. Common Log Format

A common JSON structure should be used across backend services and workers.

### Example

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "INFO",
  "service": "pellora-back",
  "environment": "production",
  "event": "booking_created",
  "message": "Booking created successfully",
  "request_id": "example-request-id",
  "correlation_id": "example-correlation-id",
  "booking_reference": "example-booking-reference",
  "duration_ms": 145
}
```

This is an illustrative format. Field names can be adjusted to the selected logging framework.

### Recommended Fields

| Field | Description |
|---|---|
| `timestamp` | Event timestamp in UTC |
| `level` | Severity level |
| `service` | Application or service name |
| `environment` | Development, staging, or production |
| `event` | Machine-readable event name |
| `message` | Human-readable description |
| `request_id` | Identifier for an individual request |
| `correlation_id` | Identifier connecting related operations |
| `trace_id` | Distributed trace identifier when available |
| `duration_ms` | Operation duration |
| `error_code` | Safe application error identifier |
| `exception_type` | Exception class or category |

Include only fields relevant to the event.

---

## 7. Backend Logging

The Django backend is the central application service and should provide the primary application logs.

### Logging Scope

Monitor and record:

- Application startup and shutdown.
- API requests.
- Authentication events.
- Authorization failures.
- Booking operations.
- Database failures.
- Background task execution.
- External integration requests.
- File operations.
- Unexpected exceptions.
- Administrative operations.

### Django Logging Configuration

Django's built-in logging configuration can be used as the starting point.

Illustrative configuration:

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "json": {
            "()": "pythonjsonlogger.json.JsonFormatter",
            "format": (
                "%(asctime)s %(levelname)s %(name)s "
                "%(message)s"
            ),
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "json",
        },
    },
    "root": {
        "handlers": ["console"],
        "level": "INFO",
    },
}
```

This is an example, not a finalized project configuration. The JSON formatter dependency and configuration must be verified against the chosen package version.

### Application Logger

Use module-level loggers:

```python
import logging

logger = logging.getLogger(__name__)

def process_booking(booking_reference):
    logger.info(
        "Processing booking",
        extra={
            "event": "booking_processing_started",
            "booking_reference": booking_reference,
        },
    )
```

Ensure custom fields are supported by the selected formatter.

### Backend Logging Requirements

- Use structured logs.
- Use UTC timestamps.
- Include request correlation information.
- Record unexpected exceptions with stack traces.
- Avoid logging complete request bodies.
- Avoid logging authentication headers.
- Separate application and security events where useful.

---

## 8. Frontend Logging

The Angular application should record client-side errors and operational information needed for troubleshooting.

### Logging Scope

Track:

- JavaScript runtime errors.
- Angular application errors.
- Unhandled promise rejections.
- API request failures.
- Route loading failures.
- Critical booking workflow failures.
- Asset loading problems.
- Frontend release information.

### Frontend Log Example

```typescript
interface ClientLog {
  timestamp: string;
  level: 'info' | 'warning' | 'error';
  event: string;
  message: string;
  release?: string;
  correlationId?: string;
  route?: string;
}
```

### Frontend Logging Rules

- Do not log authentication tokens.
- Avoid logging full form values.
- Avoid logging customer contact information.
- Remove sensitive query parameters.
- Do not send every routine UI event to the logging service.
- Use a centralized error handling approach.
- Include release and application version information.

### Production Behavior

Production logging should focus on actionable errors and important operational events.

Verbose debugging should remain disabled unless temporarily enabled through a controlled diagnostic process.

---

## 9. Mobile Logging

The Flutter application should record relevant client-side operational events.

### Logging Scope

Track:

- Application startup.
- Unhandled Dart exceptions.
- Flutter framework errors.
- API failures.
- Navigation failures.
- Booking workflow errors.
- Push notification processing errors.
- Local storage failures.
- Application version and build information.
- Platform and OS version where appropriate.

### Mobile Logging Rules

- Never log access or refresh tokens.
- Do not log sensitive customer or provider information.
- Avoid logging full API response bodies.
- Redact personal information.
- Restrict production diagnostic data.
- Avoid excessive disk writes.
- Use an approved crash reporting or logging solution when selected.

### Offline Logging

If diagnostic events are buffered locally:

- Limit buffer size.
- Apply retention limits.
- Protect local storage.
- Remove expired entries.
- Avoid storing sensitive data.
- Upload only through authenticated and approved mechanisms.

---

## 10. API Request Logging

API request logs should provide visibility into HTTP traffic.

### Recommended Fields

- HTTP method.
- Route template.
- Response status code.
- Request duration.
- Request identifier.
- Client category.
- Environment.
- Error category.

### Example

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "INFO",
  "service": "pellora-back",
  "event": "http_request_completed",
  "method": "POST",
  "route": "/api/v1/bookings/",
  "status_code": 201,
  "duration_ms": 145,
  "request_id": "example-request-id"
}
```

### Request Logging Rules

- Log route templates rather than sensitive raw paths.
- Avoid query strings containing personal information.
- Do not log authorization headers.
- Do not log passwords or submitted credentials.
- Avoid full request and response body logging.
- Record failed requests with appropriate severity.

Successful requests should not all be logged at WARNING or ERROR level.

---

## 11. Booking Business Event Logging

Pellora should record important business events separately from ordinary technical diagnostics.

Examples include:

- Booking requested.
- Booking confirmed.
- Booking completed.
- Booking cancelled.
- Booking marked as no-show.
- Booking location changed.
- Provider assignment changed.

### Booking Statuses

The supported booking statuses are:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

### Booking Event Example

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "INFO",
  "service": "pellora-back",
  "event": "booking_status_changed",
  "booking_reference": "example-booking-reference",
  "previous_status": "requested",
  "new_status": "confirmed",
  "correlation_id": "example-correlation-id"
}
```

This example excludes customer contact details and other unnecessary personal information.

### Business Event Requirements

- Record meaningful state transitions.
- Record event timestamps.
- Identify the responsible actor through an appropriate internal reference.
- Include a safe booking reference.
- Preserve event ordering where required.
- Keep audit records separate from ordinary diagnostic logs.

A log entry is not automatically a durable audit record. Important business changes should use the dedicated audit logging mechanism.

---

## 12. Security Event Logging

Security events should be recorded in a way that supports investigation.

Examples:

- Authentication failures.
- Repeated login attempts.
- Authorization failures.
- Account security changes.
- Suspicious API activity.
- Permission changes.
- Administrative actions.
- Invalid webhook signatures.
- Unexpected credential failures.

### Security Logging Rules

- Record event type and timestamp.
- Record safe actor references where appropriate.
- Include request correlation information.
- Avoid logging credentials.
- Avoid recording unnecessary personal information.
- Restrict access to security logs.
- Protect security logs against unauthorized modification.

Security logging should be proportionate and should not create unnecessary surveillance of customers or providers.

---

## 13. Background Task Logging

Background workers should use the same core logging conventions as the backend.

### Logging Scope

Track:

- Task started.
- Task completed.
- Task failed.
- Retry scheduled.
- Retry exhausted.
- Scheduled task executed.
- Queue processing errors.

### Example

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "ERROR",
  "service": "pellora-back-worker",
  "event": "task_failed",
  "task_name": "send_booking_notification",
  "task_id": "example-task-id",
  "attempt": 2,
  "error_code": "EMAIL_PROVIDER_UNAVAILABLE",
  "correlation_id": "example-correlation-id"
}
```

### Requirements

- Use consistent event names.
- Include task identifiers.
- Record retry attempts.
- Record execution duration.
- Link tasks to originating operations when possible.
- Exclude sensitive task payloads.

---

## 14. Database Logging

PostgreSQL provides database-level logs that can support operational troubleshooting.

Monitor:

- Connection failures.
- Authentication failures.
- Slow queries.
- Deadlocks.
- Constraint violations.
- Database restarts.
- Replication issues where applicable.
- Storage and resource problems.

### Database Logging Rules

- Avoid logging sensitive SQL parameters unnecessarily.
- Protect database logs.
- Restrict access.
- Monitor log volume.
- Use query analysis tools for performance investigations.
- Avoid enabling excessively verbose query logging in production without a clear need.

Database logs should complement application logs, not replace application-level diagnostics.

---

## 15. Infrastructure Logging

Infrastructure components should produce logs for operational investigation.

Potential sources include:

- Reverse proxy.
- Container runtime.
- Host operating system.
- Deployment process.
- Network and security controls.
- Storage services.
- Database infrastructure.
- Scheduled maintenance jobs.

### Infrastructure Events

Record:

- Service startup and shutdown.
- Container restarts.
- Deployment failures.
- Health check failures.
- Resource exhaustion.
- Network connection errors.
- TLS and certificate problems.
- Access-control events.

Infrastructure logs should be collected according to the capabilities of the selected hosting platform.

---

## 16. Correlation and Request Identification

Correlation identifiers help connect events across services.

For example:

1. Customer submits a booking request.
2. Angular sends an API request.
3. Django processes the booking.
4. A database transaction commits.
5. A background task is scheduled.
6. A notification provider receives a request.

A correlation identifier can help connect related logs across these operations.

### Identifier Types

| Identifier | Purpose |
|---|---|
| Request ID | Identifies an individual request |
| Correlation ID | Connects related operations |
| Trace ID | Identifies a distributed trace |
| Task ID | Identifies a background task |
| Booking Reference | Identifies a booking safely |

### Requirements

- Generate identifiers using a trusted mechanism.
- Validate incoming correlation headers.
- Do not use correlation IDs for authorization.
- Propagate identifiers across internal services.
- Include them in relevant background task logs.
- Avoid exposing sensitive internal information.

---

## 17. Exception and Stack Trace Logging

Unexpected exceptions should be logged with enough information to support investigation.

### Recommended Information

- Exception category.
- Error code.
- Stack trace.
- Service name.
- Environment.
- Request or task identifier.
- Correlation identifier.
- Relevant safe operation context.

### Exception Handling Rules

- Do not silently suppress unexpected exceptions.
- Avoid logging the same exception repeatedly at every application layer.
- Preserve the original exception context.
- Return safe error responses to clients.
- Keep detailed diagnostic information in protected logs.
- Do not expose stack traces to production users.

---

## 18. Sensitive Data Redaction

Sensitive information must be excluded or redacted before logs are stored.

### Sensitive Data Examples

| Data | Logging Policy |
|---|---|
| Passwords | Never log |
| Access tokens | Never log |
| Refresh tokens | Never log |
| API keys | Never log |
| Authorization headers | Never log |
| Payment card data | Never log |
| CVV | Never log |
| Full personal contact details | Avoid unless strictly necessary and approved |
| Private file URLs | Redact |
| Session secrets | Never log |

### Redaction Strategy

Use centralized redaction rules for:

- HTTP headers.
- Request payloads.
- Response payloads.
- Exception messages.
- External provider responses.
- Task payloads.

Redaction should occur before logs reach centralized storage.

Do not rely solely on developers remembering to remove sensitive fields manually.

---

## 19. Log Retention

Log retention should reflect operational needs, privacy requirements, and storage capacity.

### Retention Categories

| Log Category | Retention Consideration |
|---|---|
| Application logs | Operational troubleshooting period |
| API access logs | Security and performance investigation |
| Error logs | Incident investigation |
| Security logs | Security investigation and applicable obligations |
| Audit records | Business and legal retention requirements |
| Infrastructure logs | Operational and incident investigation |
| Mobile diagnostics | Limited diagnostic retention |

Actual retention periods should be defined through the data retention policy and applicable legal review.

### Retention Requirements

- Define retention by log category.
- Automatically expire logs where appropriate.
- Protect retained logs.
- Restrict access.
- Support approved deletion procedures.
- Avoid keeping diagnostic data indefinitely.

Audit records may have different retention requirements from ordinary application logs.

---

## 20. Log Access Control

Production logs may contain operational information that should not be publicly accessible.

### Access Principles

- Apply least privilege.
- Restrict production log access.
- Separate operational and administrative permissions.
- Audit sensitive log access where appropriate.
- Protect log storage.
- Use secure authentication.
- Review access periodically.

### Suggested Roles

| Role | Access |
|---|---|
| Developer | Approved application diagnostics |
| DevOps engineer | Infrastructure and operational logs |
| Security operator | Security-related logs |
| Administrator | Access based on assigned responsibilities |

These roles are illustrative. Actual access should follow Pellora's implemented authorization model.

---

## 21. Log Collection and Centralization

Production logs should be collected through an approved centralized mechanism.

### Collection Requirements

- Collect logs from backend services.
- Collect logs from background workers.
- Collect infrastructure logs where available.
- Include environment and service identifiers.
- Preserve timestamps.
- Handle temporary collection failures.
- Monitor log ingestion health.

### Application Output

Containerized applications should generally write logs to standard output and standard error.

The runtime or logging infrastructure can then collect and forward them.

Avoid relying exclusively on files inside ephemeral containers.

### Collection Failure

Monitoring should detect:

- Collector unavailability.
- Log ingestion delays.
- Dropped log events.
- Storage capacity issues.
- Parsing failures.

Logging infrastructure should not become a critical dependency for normal booking operations.

---

## 22. Log Search and Dashboards

Log search should support filtering by:

- Time range.
- Service.
- Environment.
- Log level.
- Event name.
- Request ID.
- Correlation ID.
- Trace ID.
- Task ID.
- Error category.

### Recommended Dashboards

**Application errors**

- Error count by service.
- Error count by category.
- Recent exceptions.
- Error trends.

**API activity**

- Request volume.
- HTTP status distribution.
- Slow requests.
- Failed requests.

**Booking operations**

- Booking event volume.
- Status transition errors.
- Booking processing failures.

**Background tasks**

- Task failures.
- Retry events.
- Long-running tasks.
- Permanently failed tasks.

**Security**

- Authentication failures.
- Authorization failures.
- Suspicious activity.
- Administrative actions.

Dashboards should use aggregated information wherever possible.

---

## 23. Log-Based Alerting

Log-based alerts can identify important conditions that are not captured by metrics alone.

Examples:

| Alert | Condition |
|---|---|
| Critical application exception | Critical error event recorded |
| Database connection failure | Repeated connection errors |
| Authentication failure spike | Unusual increase in failed authentication |
| Background task failure | Important task repeatedly fails |
| Webhook signature failure | Invalid signature events increase |
| Deployment failure | Deployment process reports failure |
| Log ingestion failure | Logs stop arriving unexpectedly |
| Sensitive configuration error | Required configuration is missing |

Alerts should be based on meaningful patterns and should avoid excessive notifications.

Where possible, use metrics for numeric thresholds and logs for diagnostic context.

---

## 24. Development and Production Logging

Logging behavior should vary by environment.

| Environment | Logging Approach |
|---|---|
| Local development | Detailed diagnostic logging |
| CI | Test failures and concise execution logs |
| Staging | Production-like structured logging |
| Production | Controlled structured logging with privacy protections |

### Local Development

- Enable useful debugging information.
- Avoid real customer data.
- Keep logs readable.
- Use local log output.

### CI

- Capture test failures.
- Preserve relevant build logs.
- Avoid exposing secrets in job output.
- Apply CI log retention controls.

### Staging

- Use production-like formats.
- Verify log collection.
- Test redaction.
- Test correlation identifiers.
- Validate alerts where practical.

### Production

- Avoid DEBUG by default.
- Use structured logs.
- Apply redaction.
- Restrict access.
- Configure retention.
- Monitor collection health.

---

## 25. Logging Performance Considerations

Logging should not significantly degrade application performance.

Recommendations:

- Avoid excessive logging in hot paths.
- Use appropriate log levels.
- Avoid serializing large objects.
- Avoid synchronous network logging in request-critical paths.
- Use buffered or asynchronous log shipping where supported.
- Monitor log volume.
- Avoid duplicate exception logging.
- Apply sampling to high-volume diagnostic events when appropriate.

Do not sample security events or critical business audit records in a way that compromises required completeness.

---

## 26. Implementation Recommendations

### Phase 1: Foundation

- Define common log fields.
- Configure Django structured logging.
- Configure worker logging.
- Add Angular error logging.
- Add Flutter diagnostic logging.
- Define sensitive data redaction.
- Standardize UTC timestamps.

### Phase 2: Centralization

- Select a centralized logging solution.
- Collect backend and worker logs.
- Integrate infrastructure logs.
- Enable log search.
- Configure retention.
- Apply role-based access.

### Phase 3: Advanced Observability

- Integrate trace identifiers.
- Build operational dashboards.
- Add log-based alerts.
- Improve cross-service correlation.
- Monitor ingestion reliability.
- Review log volume and retention.

---

## 27. Logging Checklist

### Format and Standards

- [ ] Structured logging is implemented.
- [ ] Common fields are standardized.
- [ ] Timestamps use UTC.
- [ ] Log levels are used consistently.
- [ ] Event names are machine-readable.

### Applications

- [ ] Django logs application events.
- [ ] Angular captures relevant client errors.
- [ ] Flutter captures relevant mobile errors.
- [ ] Background workers use consistent logging.
- [ ] API requests are logged safely.

### Business and Security

- [ ] Important booking events are observable.
- [ ] Security events are recorded.
- [ ] Audit records are separate from diagnostic logs.
- [ ] Correlation identifiers are propagated.
- [ ] Sensitive information is redacted.

### Infrastructure

- [ ] Infrastructure logs are collected where available.
- [ ] Database errors are monitored.
- [ ] Deployment events are recorded.
- [ ] Log collection health is monitored.

### Operations

- [ ] Production logs are centralized.
- [ ] Log retention is defined.
- [ ] Access is restricted.
- [ ] Search and dashboards are available.
- [ ] Important log patterns generate alerts.
- [ ] Logging overhead is reviewed.

---

## 28. Related Documentation

### Monitoring

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [Background Task Monitoring](background-task-monitoring.md)
- [External Integration Monitoring](external-integration-monitoring.md)
- [Distributed Tracing](distributed-tracing.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)

### Backend

- [Error Handling and Logging](../backend/error-handling-and-logging.md)
- [Audit Logging](../backend/audit-logging.md)
- [Security](../backend/security.md)

### Security

- [Logging and Auditing](../security/logging-and-auditing.md)
- [Data Protection and Privacy](../security/data-protection-and-privacy.md)
- [Secrets and Credentials](../security/secrets-and-credentials.md)

### DevOps

- [Monitoring and Logging](../devops/monitoring-and-logging.md)
- [Infrastructure Architecture](../devops/infrastructure-architecture.md)
- [Secrets Management](../devops/secrets-management.md)

---

## 29. Maintenance

Review the logging strategy whenever:

- A new application service is introduced.
- A new external integration is added.
- Logging infrastructure changes.
- Security requirements change.
- Data retention policies change.
- New business events need auditability.
- Production incidents reveal missing diagnostic information.

Pellora's logging strategy should provide reliable operational visibility while protecting customer privacy, provider information, credentials, and business data.