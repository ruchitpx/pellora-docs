# Pellora Logging and Auditing

## 1. Purpose

This document defines logging and auditing requirements for the Pellora platform.

Logging and auditing help Pellora:

- Monitor application health.
- Investigate errors and failures.
- Detect suspicious activity.
- Track important user actions.
- Maintain accountability.
- Investigate security incidents.
- Support operational troubleshooting.
- Monitor booking and business workflows.

Pellora must maintain a clear distinction between application logs, infrastructure logs, security logs, and audit records.

These records serve different purposes and require appropriate access controls and retention policies.

---

## 2. Logging and Auditing Principles

### 2.1 Centralized Logging

Logs from different Pellora components should be collected in a centralized logging system where practical.

### 2.2 Structured Logging

Application logs should use structured formats, preferably JSON, to support searching, filtering, and analysis.

### 2.3 Data Minimization

Logs must contain only information required for operational or security purposes.

### 2.4 No Sensitive Information

Never log:

- Passwords.
- Authentication tokens.
- Refresh tokens.
- API secrets.
- Private keys.
- Payment credentials.
- Full sensitive documents.
- Unnecessary personal information.

### 2.5 Accountability

Important business and administrative actions should generate audit records.

### 2.6 Tamper Resistance

Security-sensitive audit records should be protected against unauthorized modification or deletion.

---

## 3. Logging Architecture

Pellora has several components that produce operational and security events.

```mermaid
flowchart TB
    A["Angular Frontend"] --> L["Centralized Logging"]
    B["Flutter Application"] --> L
    C["Django Backend"] --> L
    D["Background Workers"] --> L
    E["PostgreSQL"] --> L
    F["Infrastructure"] --> L

    C --> AU["Audit Records"]
    D --> AU
    G["Administrative Actions"] --> AU
    H["Important Business Events"] --> AU

    L --> M["Monitoring and Alerting"]
    AU --> R["Restricted Audit Storage"]
    M --> O["Operations and Security Team"]
    R --> O
```

This is a logical architecture. The actual logging and monitoring provider has not yet been selected.

### Responsibilities

| Component | Logging Responsibility |
|---|---|
| Angular | Client-side errors and diagnostics |
| Flutter | Mobile application errors and diagnostics |
| Django | API requests, errors, and business events |
| Background workers | Task execution and failures |
| PostgreSQL | Relevant database events |
| Infrastructure | Server and deployment events |
| Audit system | Important business and security actions |

---

## 4. Types of Logs

Pellora should maintain the following categories.

### 4.1 Application Logs

Application logs record normal application execution and errors.

Examples:

- API request processing.
- Service initialization.
- Application exceptions.
- Background task execution.
- External integration failures.

### 4.2 Security Logs

Security logs record events relevant to protecting the platform.

Examples:

- Failed login attempts.
- Unauthorized access attempts.
- Permission failures.
- Suspicious API activity.
- Rate-limit violations.
- Administrative access.

### 4.3 Infrastructure Logs

Infrastructure logs record events from the systems hosting Pellora.

Examples:

- Server startup and shutdown.
- Container failures.
- Network errors.
- Resource exhaustion.
- Database availability.
- Deployment activity.

### 4.4 Audit Logs

Audit logs record important actions performed by users, administrators, or automated processes.

Examples:

- Booking cancellation.
- Service price modification.
- Provider profile updates.
- Staff permission changes.
- Account deletion.
- Administrative intervention.

### 4.5 Performance Logs

Performance logs help identify slow or resource-intensive operations.

Examples:

- API response duration.
- Database query duration.
- Background task execution time.
- External API latency.
- File-processing duration.

---

## 5. Log Levels

Pellora should use consistent log levels.

| Level | Purpose | Example |
|---|---|---|
| DEBUG | Detailed development diagnostics | Internal processing details |
| INFO | Normal application events | Service started |
| WARNING | Unexpected but recoverable conditions | External service timeout |
| ERROR | Application operation failed | API request processing error |
| CRITICAL | Severe system failure | Application cannot initialize |

### Guidelines

- Avoid DEBUG logging in production unless temporarily required.
- Use INFO for meaningful operational events.
- Use WARNING for recoverable problems.
- Use ERROR for failed operations.
- Reserve CRITICAL for serious failures requiring immediate attention.

Do not generate excessive logs for routine operations.

---

## 6. Structured Logging

Pellora backend logs should use a consistent structured format.

Example:

```json
{
  "timestamp": "2026-12-15T18:30:00Z",
  "level": "INFO",
  "service": "pellora-back",
  "environment": "production",
  "event": "booking_created",
  "request_id": "req-example-123",
  "user_id": "user-example-456",
  "booking_id": "booking-example-789",
  "message": "Booking creation completed"
}
```

The identifiers above are illustrative.

### Recommended Fields

| Field | Description |
|---|---|
| `timestamp` | Event timestamp in UTC |
| `level` | Log severity |
| `service` | Application or service name |
| `environment` | Development, staging, or production |
| `event` | Machine-readable event name |
| `request_id` | Request correlation identifier |
| `user_id` | Relevant user identifier, when needed |
| `message` | Human-readable description |
| `exception` | Sanitized exception information |

Only include fields that are necessary for the event.

---

## 7. Request Correlation

Each incoming backend request should have a unique correlation identifier.

This helps connect related log entries.

### Requirements

- Generate or validate a request identifier at the backend boundary.
- Include it in relevant application logs.
- Return an appropriate correlation identifier in API responses when useful.
- Propagate it to background tasks when possible.
- Include it in external integration diagnostics where appropriate.

Do not blindly trust arbitrary client-provided correlation identifiers.

Example response header:

```http
X-Request-ID: req-example-123
```

The exact header name should be standardized across the API.

---

## 8. Backend Logging

The Django backend is the primary source of application and business-process logs.

### Backend Logging Responsibilities

- API request processing.
- Authentication failures.
- Authorization failures.
- Booking operations.
- Provider and service management.
- Notification processing.
- External integration failures.
- Database errors.
- Background task execution.

### Django Logging Configuration

An illustrative configuration:

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "verbose": {
            "format": (
                "{asctime} {levelname} "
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
}
```

This is a starting example.

Production logging should use an appropriate structured formatter and centralized log collection mechanism.

### Logger Naming

Use module-specific loggers.

```python
import logging

logger = logging.getLogger(__name__)

logger.info("Booking processing started")
```

Avoid using `print()` for production application logging.

---

## 9. API Request Logging

API request logging should provide operational visibility without recording sensitive request contents.

### Recommended Information

- HTTP method.
- Request path.
- Response status.
- Request duration.
- Correlation identifier.
- Authenticated user identifier when necessary.
- Client application or version where available.

### Information to Avoid

- Authorization headers.
- Cookies.
- Password fields.
- Refresh tokens.
- Full request bodies containing personal information.
- Sensitive query parameters.

### Example

```json
{
  "event": "api_request_completed",
  "method": "POST",
  "path": "/api/v1/bookings/",
  "status_code": 201,
  "duration_ms": 145,
  "request_id": "req-example-123"
}
```

API paths should be logged without sensitive query parameters.

---

## 10. Authentication and Security Logging

Authentication and authorization events are important security signals.

### Events to Record

- Successful authentication, where operationally justified.
- Failed login attempts.
- Account lockout or throttling.
- Token refresh failures.
- Password reset requests.
- Permission-denied responses.
- Suspicious access attempts.
- Administrative authentication.

### Security Considerations

- Never log passwords or tokens.
- Avoid logging complete authentication payloads.
- Do not expose whether a password was correct.
- Avoid storing unnecessary IP address or device information.
- Restrict access to security logs.

Repeated authentication failures may trigger monitoring alerts or additional protective controls.

---

## 11. Audit Logging

Audit logging records important actions that require accountability.

Audit records should be separate from ordinary diagnostic logs.

### Important Audit Events

| Category | Example |
|---|---|
| Account | Account creation or deletion |
| Profile | Customer or provider profile changes |
| Booking | Booking creation, confirmation, cancellation |
| Service | Service creation or price changes |
| Availability | Provider schedule changes |
| Staff | Staff creation or permission changes |
| Business | Business settings changes |
| Administration | Manual administrative intervention |
| Security | Permission or access configuration changes |

Not every minor interaction needs an audit record.

Focus on actions that affect business operations, customer data, access permissions, or security.

---

## 12. Booking Audit Events

Booking operations are particularly important for Pellora.

The backend should record relevant state transitions.

Possible events include:

- `booking_created`
- `booking_confirmed`
- `booking_completed`
- `booking_cancelled`
- `booking_marked_no_show`
- `booking_rescheduled`

### Audit Information

A booking audit record may contain:

| Field | Description |
|---|---|
| `booking_id` | Booking identifier |
| `actor_id` | User or system performing the action |
| `action` | Action performed |
| `old_status` | Previous booking status |
| `new_status` | New booking status |
| `timestamp` | Event time in UTC |
| `reason` | Reason, where applicable |
| `request_id` | Related API request |

The supported booking statuses are:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

The backend remains responsible for validating status transitions.

Creating a booking does not automatically mean it has been confirmed. The recorded transition must reflect the actual backend decision.

---

## 13. Audit Record Structure

An illustrative audit record:

```json
{
  "id": "audit-example-123",
  "actor_id": "user-example-456",
  "actor_type": "provider",
  "action": "booking_confirmed",
  "resource_type": "booking",
  "resource_id": "booking-example-789",
  "old_values": {
    "status": "requested"
  },
  "new_values": {
    "status": "confirmed"
  },
  "timestamp": "2026-12-15T18:30:00Z",
  "request_id": "req-example-123"
}
```

The identifiers are illustrative.

### Recommended Fields

- Audit record identifier.
- Actor identifier.
- Actor type.
- Action name.
- Resource type.
- Resource identifier.
- Previous values, where necessary.
- New values, where necessary.
- Timestamp.
- Request correlation identifier.
- Source classification, where useful.

Avoid copying entire database records into audit entries.

Store only the fields required to understand the change.

---

## 14. Audit Log Integrity

Audit records must be protected from unauthorized modification.

### Requirements

- Restrict audit write permissions.
- Restrict audit read permissions.
- Prevent ordinary users from modifying audit records.
- Avoid exposing audit deletion through normal application APIs.
- Monitor administrative access to audit records.
- Maintain appropriate backups.
- Consider immutable storage for critical records.

Where practical, application-level audit records should be append-only.

Administrative correction procedures should be documented rather than silently rewriting historical records.

---

## 15. Database Audit Logging

PostgreSQL may generate operational and security-related logs.

Relevant events include:

- Database connection failures.
- Authentication failures.
- Administrative operations.
- Migration execution.
- Query errors.
- Database availability problems.

### Requirements

- Configure appropriate PostgreSQL logging.
- Restrict database log access.
- Avoid logging sensitive query parameters unnecessarily.
- Monitor unusual connection patterns.
- Protect log storage.
- Review database administrative activity.

Database logs and business audit records serve different purposes and should not be treated as interchangeable.

---

## 16. Frontend Logging

Angular may capture client-side errors and operational diagnostics.

### Relevant Events

- Unhandled application errors.
- Failed API requests.
- Navigation failures.
- Unexpected application state.
- Critical UI workflow failures.

### Requirements

- Avoid logging authentication tokens.
- Avoid logging personal form contents.
- Avoid exposing internal errors to customers.
- Limit production diagnostic verbosity.
- Include correlation identifiers where available.
- Protect access to any external error-reporting service.

Frontend logs must not be treated as authoritative audit records because users can manipulate browser-side execution.

Important business actions must be recorded by the backend.

---

## 17. Mobile Application Logging

Flutter may capture application errors and diagnostics.

### Relevant Events

- Application crashes.
- Network failures.
- API errors.
- Notification processing failures.
- Local storage errors.
- Critical navigation or workflow failures.

### Requirements

- Avoid logging secure storage contents.
- Never log access or refresh tokens.
- Avoid unnecessary personal information.
- Reduce diagnostic verbosity in release builds.
- Use controlled error-reporting integrations.
- Prevent sensitive information from entering crash reports.

Mobile logs must not be treated as authoritative records of business operations.

---

## 18. Background Task Logging

Pellora may process notifications and other tasks asynchronously.

Each task should produce enough information to investigate its execution.

### Recommended Fields

- Task identifier.
- Task name.
- Execution status.
- Start timestamp.
- Completion timestamp.
- Duration.
- Retry count.
- Related business resource identifier.
- Sanitized failure information.

### Example Events

- `notification_task_started`
- `notification_task_completed`
- `notification_task_failed`
- `reminder_task_skipped`
- `file_processing_failed`

Do not log complete notification contents if they contain personal information.

---

## 19. External Integration Logging

Pellora may integrate with:

- Email services.
- Firebase Cloud Messaging.
- WhatsApp click-to-chat.
- Future payment providers.
- Future maps and location services.

### Logging Requirements

Record:

- Integration name.
- Operation.
- Request correlation identifier.
- Response status.
- Execution duration.
- Retry count.
- Failure category.

Avoid recording:

- API secrets.
- Authorization headers.
- Complete sensitive request payloads.
- Private customer information.
- Full payment credentials.

External service failures should be logged without exposing credentials or sensitive data.

---

## 20. Log Retention

Logs and audit records should have defined retention periods.

The actual retention policy must consider:

- Operational requirements.
- Security investigation needs.
- Storage costs.
- Privacy requirements.
- Applicable legal obligations.

Illustrative retention policy:

| Record Type | Suggested Retention |
|---|---|
| Debug logs | Short-term |
| Application logs | 30–90 days |
| Security logs | 90–180 days |
| Audit records | Based on business and legal requirements |
| Infrastructure logs | Based on operational requirements |

These are planning examples, not finalized retention commitments.

### Retention Requirements

- Define retention per log category.
- Apply automated expiration where appropriate.
- Protect archived records.
- Delete expired data securely.
- Document exceptions.
- Review retention policies periodically.

---

## 21. Log Access Control

Not everyone should have access to all logs.

### Suggested Access Model

| Role | Access |
|---|---|
| Developer | Relevant development and application logs |
| Operations | Infrastructure and operational logs |
| Security administrator | Security logs and approved audit records |
| Business administrator | Business audit information permitted by role |
| Customer | No direct access to internal logs |

Production log access should be restricted and auditable.

Sensitive audit information should not be available through ordinary customer-facing APIs.

---

## 22. Monitoring and Alerting

Logs should support proactive monitoring.

### Recommended Alerts

| Condition | Alert Priority |
|---|---|
| Repeated authentication failures | Medium |
| Unusual permission-denied activity | Medium |
| Critical application exception | High |
| Database unavailable | Critical |
| Repeated background task failures | Medium |
| Suspicious administrative activity | High |
| Backup failure | High |
| Unexpected production configuration change | High |

Alert thresholds should be tuned to reduce false positives.

### Alert Handling

Each alert should have:

- A defined owner.
- A severity level.
- A response procedure.
- An escalation path.
- A resolution record where appropriate.

---

## 23. Log Storage and Protection

Logs may contain operationally sensitive information and must be protected.

### Requirements

- Restrict log storage access.
- Encrypt stored logs where supported.
- Protect log transmission.
- Monitor storage capacity.
- Prevent unauthorized deletion.
- Maintain appropriate backups for important audit records.
- Separate production logs from development logs.

Do not store production logs in publicly accessible storage.

---

## 24. Time and Timestamp Standards

Pellora should use UTC for backend logs and audit timestamps.

### Requirements

- Generate backend timestamps in UTC.
- Store audit timestamps in UTC.
- Use timezone-aware datetime values.
- Avoid mixing local and UTC timestamps.
- Convert timestamps for display where necessary.

The default business timezone is `Asia/Kolkata`, but displayed timestamps should use the relevant business timezone when appropriate.

Audit timestamps should represent the actual event time, not a formatted local display time.

---

## 25. Logging and Auditing Testing

Testing should verify that logs and audit records are correct and safe.

### Application Logging

- [ ] Important errors are logged.
- [ ] Log levels are appropriate.
- [ ] Structured fields are consistent.
- [ ] Request correlation identifiers are propagated.
- [ ] Sensitive information is excluded.

### Security Logging

- [ ] Failed authentication events are recorded appropriately.
- [ ] Authorization failures are observable.
- [ ] Administrative actions are tracked.
- [ ] Suspicious activity can generate alerts.

### Audit Logging

- [ ] Important business actions create audit records.
- [ ] Booking status changes are recorded accurately.
- [ ] Actor identity is captured.
- [ ] Timestamps use UTC.
- [ ] Ordinary users cannot modify audit records.

### Operational Logging

- [ ] Background task failures are recorded.
- [ ] External integration failures are observable.
- [ ] Database errors are monitored.
- [ ] Log retention policies are applied.
- [ ] Log access is restricted.

---

## 26. Logging and Auditing Security Checklist

### Application Logs

- [ ] Structured logging is configured.
- [ ] Appropriate log levels are used.
- [ ] Request identifiers are included.
- [ ] Sensitive information is excluded.
- [ ] Production debug logging is restricted.

### Security Logs

- [ ] Authentication failures are monitored.
- [ ] Authorization failures are monitored.
- [ ] Administrative actions are recorded.
- [ ] Suspicious activity generates alerts.
- [ ] Security logs have restricted access.

### Audit Records

- [ ] Important business actions are audited.
- [ ] Booking transitions are recorded.
- [ ] Audit records identify the actor.
- [ ] Audit records use UTC timestamps.
- [ ] Audit records are protected against modification.

### Operations

- [ ] Log retention policies are defined.
- [ ] Log storage is protected.
- [ ] Centralized collection is configured where practical.
- [ ] Alerts have assigned owners.
- [ ] Audit and logging procedures are documented.

---

## 27. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Infrastructure Security](infrastructure-security.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Vulnerability Management](vulnerability-management.md)
- [Incident Response](incident-response.md)
- [Backend Audit Logging](../backend/audit-logging.md)
- [Backend Error Handling and Logging](../backend/error-handling-and-logging.md)
- [DevOps Monitoring and Logging](../devops/monitoring-and-logging.md)
- [DevOps Backup and Recovery](../devops/backup-and-recovery.md)

---

## 28. Maintenance

Review this document whenever:

- New application services are introduced.
- New business audit events are required.
- Logging infrastructure changes.
- Data retention requirements change.
- New external integrations are introduced.
- Security monitoring requirements change.
- A logging or auditing weakness is discovered.
- A security incident occurs.

Logging and auditing must provide reliable operational visibility and accountability while protecting customer, provider, and business information.