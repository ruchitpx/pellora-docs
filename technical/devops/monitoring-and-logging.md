# Monitoring and Logging

## 1. Purpose

This document defines the monitoring, logging, alerting, and operational visibility strategy for Pellora.

Monitoring and logging help the development and operations teams understand application health, identify failures, investigate incidents, and maintain reliable services.

Pellora consists of multiple applications and infrastructure components:

- Django backend.
- Angular frontend.
- Flutter mobile application.
- PostgreSQL database.
- Background processing services.
- External integrations.
- Deployment infrastructure.

Each component should provide sufficient operational information without exposing sensitive customer or business data.

This document covers:

- Monitoring architecture.
- Application logging.
- Backend monitoring.
- Frontend monitoring.
- Mobile monitoring.
- Database monitoring.
- Infrastructure monitoring.
- Error tracking.
- Performance monitoring.
- Alerting.
- Incident investigation.
- Operational dashboards.

The specific monitoring vendor or platform has not yet been selected. The practices in this document are technology-independent.

---

## 2. Monitoring Objectives

Pellora monitoring should help answer these questions:

1. Is the application available?
2. Are API requests succeeding?
3. Are users experiencing errors?
4. Are booking operations working correctly?
5. Is the database healthy?
6. Are background tasks completing?
7. Are external integrations responding?
8. Is application performance degrading?
9. Is infrastructure approaching capacity?
10. Are there security-related operational events?

### 2.1 Primary Goals

| Goal | Description |
|---|---|
| Availability | Detect service outages |
| Reliability | Identify recurring failures |
| Performance | Track response times |
| Error detection | Capture application exceptions |
| Capacity planning | Identify resource constraints |
| Security visibility | Detect suspicious activity |
| Business visibility | Monitor important application workflows |

---

## 3. Monitoring Architecture

Pellora should use centralized monitoring where practical.

```mermaid
flowchart TB
    subgraph CLIENTS["Client Applications"]
        WEB["Angular Frontend"]
        MOBILE["Flutter Mobile"]
    end

    subgraph BACKEND["Backend Services"]
        API["Django REST API"]
        WORKER["Background Workers"]
    end

    DB[("PostgreSQL")]
    EXT["External Integrations"]

    subgraph OBS["Monitoring and Observability"]
        LOG["Centralized Logging"]
        METRIC["Metrics Collection"]
        ERROR["Error Tracking"]
        DASH["Dashboards"]
        ALERT["Alert Management"]
    end

    WEB --> API
    MOBILE --> API
    API --> DB
    API --> EXT
    API --> WORKER
    WORKER --> DB

    WEB --> ERROR
    MOBILE --> ERROR
    API --> LOG
    API --> METRIC
    WORKER --> LOG
    WORKER --> METRIC
    DB --> METRIC

    LOG --> DASH
    METRIC --> DASH
    ERROR --> DASH

    DASH --> ALERT
```

The monitoring infrastructure should be independent of the application wherever practical.

Application failure should not prevent the monitoring system from reporting that failure.

---

## 4. Monitoring Categories

Pellora monitoring is divided into several categories.

| Category | What It Monitors |
|---|---|
| Application | Backend, frontend, and mobile behavior |
| API | Request volume, latency, and failures |
| Database | Connections, queries, storage, and locks |
| Infrastructure | CPU, memory, storage, and network |
| Background tasks | Queue processing and task failures |
| Integrations | Email, messaging, and external APIs |
| Security | Authentication failures and suspicious activity |
| Business operations | Booking workflow health |

---

## 5. Backend Logging

The Django backend should generate structured logs.

Logs should provide enough information to investigate application behavior without exposing sensitive data.

### 5.1 Log Levels

Use standard logging levels.

| Level | Purpose | Example |
|---|---|---|
| DEBUG | Detailed development information | Internal processing details |
| INFO | Normal application events | API request completed |
| WARNING | Unexpected but recoverable condition | External service temporarily unavailable |
| ERROR | Operation failed | Booking creation failed |
| CRITICAL | Severe application failure | Essential service unavailable |

Production logging should normally use `INFO` or a more restrictive level, with temporary adjustments when investigating specific issues.

### 5.2 Structured Logging

Prefer structured logs over unformatted text.

Example:

```json
{
  "timestamp": "2026-12-15T10:30:00Z",
  "level": "INFO",
  "service": "pellora-back",
  "environment": "production",
  "message": "API request completed",
  "request_id": "example-request-id",
  "method": "POST",
  "path": "/api/v1/bookings/",
  "status_code": 201,
  "duration_ms": 145
}
```

This is an illustrative log record.

### 5.3 Recommended Log Fields

Where applicable, backend logs should include:

- Timestamp.
- Log level.
- Service name.
- Environment.
- Message.
- Request or correlation ID.
- HTTP method.
- API route.
- Response status.
- Processing duration.
- Relevant internal resource identifier.

Avoid including complete request or response bodies by default.

### 5.4 Sensitive Information

Never log:

- Passwords.
- Authentication tokens.
- JWT signing secrets.
- Database passwords.
- Private API keys.
- Payment credentials.
- Full payment information.
- Unnecessary personal information.

Sensitive values must be filtered or redacted before logs are stored.

---

## 6. Request Correlation

Each API request should have a correlation identifier.

A correlation ID helps connect events across:

- Django request processing.
- Database operations.
- Background tasks.
- External service calls.
- Error reports.

### 6.1 Request ID Example

```text
request_id: 7b8f2a1c-example
```

The actual identifier should be generated using a suitable unique identifier mechanism.

### 6.2 Correlation Rules

- Generate an ID when a request enters the backend.
- Propagate it to relevant internal operations.
- Include it in application logs.
- Return it in API responses where appropriate.
- Include it in error reports.
- Avoid trusting arbitrary client-provided IDs without validation.

A correlation ID must not be used as an authentication or authorization mechanism.

---

## 7. API Monitoring

The Django REST API is the primary interface used by Angular and Flutter.

API monitoring is essential for identifying user-facing problems.

### 7.1 Important API Metrics

| Metric | Description |
|---|---|
| Request count | Number of incoming requests |
| Request rate | Requests per second |
| Response time | Time required to process requests |
| Error rate | Percentage of failed requests |
| HTTP 4xx count | Client-side errors |
| HTTP 5xx count | Server-side errors |
| Timeout count | Requests exceeding expected duration |
| Active requests | Requests currently being processed |

### 7.2 Endpoint Monitoring

Important API areas include:

- Authentication.
- Provider discovery.
- Service discovery.
- Availability.
- Booking creation.
- Booking management.
- Customer profiles.
- Provider dashboards.
- Notifications.

Track endpoint-level performance using route templates rather than raw URLs containing identifiers.

### 7.3 API Health Checks

Provide a lightweight health endpoint.

Example:

```text
GET /health/
```

Possible response:

```json
{
  "status": "ok"
}
```

A separate readiness endpoint may verify whether essential dependencies are available.

For example:

```text
GET /ready/
```

Health checks should not expose:

- Database credentials.
- Internal hostnames.
- Environment secrets.
- Detailed infrastructure information.

### 7.4 Health Check Types

| Check | Purpose |
|---|---|
| Liveness | Determines whether the process is running |
| Readiness | Determines whether the service can accept traffic |
| Dependency health | Checks required external resources |

Avoid making liveness checks depend on every external service. A temporary external integration failure should not automatically cause unnecessary application restarts.

---

## 8. Error Tracking

Error tracking captures application exceptions and groups related failures.

### 8.1 Backend Error Tracking

Monitor:

- Unhandled exceptions.
- API failures.
- Database errors.
- Background task failures.
- Integration failures.
- Unexpected application states.

### 8.2 Frontend Error Tracking

Angular monitoring should capture:

- Unhandled JavaScript errors.
- Failed API requests.
- Route-level failures.
- Unexpected UI states.
- Important rendering problems.

### 8.3 Mobile Error Tracking

Flutter monitoring should capture:

- Unhandled Dart exceptions.
- Flutter framework errors.
- Failed API requests.
- Application startup failures.
- Crash reports.
- Device-specific problems.

### 8.4 Error Context

An error report may include:

- Error type.
- Error message.
- Stack trace.
- Application version.
- Environment.
- Request or correlation ID.
- Relevant non-sensitive operation context.

Do not collect unnecessary personal information or sensitive application data.

---

## 9. Frontend Monitoring

The Angular application should provide visibility into real user experience.

### 9.1 Important Metrics

- Page loading time.
- Route navigation duration.
- JavaScript errors.
- API request failures.
- Failed asset loading.
- Application startup performance.
- Core Web Vitals.

### 9.2 Core Web Vitals

Monitor the following metrics:

| Metric | Purpose |
|---|---|
| LCP | Largest Contentful Paint |
| INP | Interaction to Next Paint |
| CLS | Cumulative Layout Shift |

These metrics help evaluate the perceived loading and interaction experience.

### 9.3 Frontend Logging Rules

- Do not log authentication tokens.
- Do not expose internal backend errors.
- Avoid sending unnecessary user information.
- Do not log full form submissions.
- Avoid storing sensitive data in browser logs.
- Use production-safe error messages.

---

## 10. Mobile Monitoring

The Flutter application should provide visibility into application stability and user experience.

### 10.1 Important Metrics

- Crash-free sessions.
- Application startup duration.
- API request latency.
- API failure rate.
- Screen loading duration.
- Push notification delivery and handling outcomes.
- Application version distribution.
- Device and operating system compatibility.

### 10.2 Crash Reporting

Capture unexpected application failures with:

- Stack trace.
- Application version.
- Operating system version.
- Device category.
- Environment.
- Relevant non-sensitive context.

### 10.3 Mobile Network Failures

Mobile users may experience unstable network connections.

Monitor:

- Connection timeouts.
- DNS failures.
- Server errors.
- Request cancellation.
- Offline behavior.
- Retry outcomes.

Do not retry non-idempotent operations blindly.

For booking creation, use an appropriate idempotency strategy to avoid duplicate bookings when a client retries after an uncertain network outcome.

---

## 11. Database Monitoring

PostgreSQL monitoring is necessary for database reliability.

### 11.1 Important Metrics

| Metric | Description |
|---|---|
| CPU usage | Database processing load |
| Memory usage | Memory consumption |
| Storage usage | Database storage consumption |
| Active connections | Current database connections |
| Connection saturation | Proximity to connection limit |
| Query duration | Query performance |
| Lock waits | Query and transaction contention |
| Deadlocks | Conflicting transaction locks |
| Cache hit ratio | Buffer cache effectiveness |
| Replication lag | Delay between primary and replica, if used |

### 11.2 Database Availability

Monitor:

- Database connectivity.
- Authentication failures.
- Unexpected restarts.
- Connection exhaustion.
- Disk capacity.
- Backup job status.

### 11.3 Slow Query Monitoring

Identify queries that exceed acceptable execution times.

Common areas to inspect:

- Provider booking lists.
- Customer booking history.
- Availability searches.
- Provider service lists.
- Dashboard statistics.

Use PostgreSQL query plans and Django query analysis when investigating performance problems.

### 11.4 Database Alerts

Recommended alerts:

- Database unavailable.
- Storage approaching capacity.
- Connection limit approaching capacity.
- Repeated deadlocks.
- Unusually long transactions.
- Unexpected database restart.

---

## 12. Background Task Monitoring

Pellora may use background workers for operations that should not block API responses.

Potential tasks include:

- Email notifications.
- Booking reminders.
- Push notifications.
- Scheduled cleanup.
- Data exports.
- External integration processing.

### 12.1 Important Metrics

| Metric | Description |
|---|---|
| Queue size | Number of pending tasks |
| Processing rate | Tasks completed over time |
| Task duration | Time required per task |
| Failure count | Failed tasks |
| Retry count | Repeated execution attempts |
| Oldest pending task | Age of the oldest waiting task |

### 12.2 Task Logging

Each background task should log:

- Task identifier.
- Task type.
- Start time.
- Completion time.
- Execution result.
- Retry count.
- Failure reason.
- Related internal resource identifier where appropriate.

### 12.3 Failure Handling

- Retry temporary failures where appropriate.
- Avoid unlimited retries.
- Record permanent failures.
- Prevent duplicate side effects.
- Alert on repeated failures.
- Provide a way to investigate and safely reprocess failed tasks.

---

## 13. External Integration Monitoring

Pellora may depend on external services.

Potential integrations include:

- Email delivery.
- WhatsApp messaging.
- Firebase Cloud Messaging.
- Maps services.
- Payment providers.
- File storage providers.

Only integrations actually implemented should be included in production monitoring.

### 13.1 Integration Metrics

Monitor:

- Request count.
- Success rate.
- Failure rate.
- Response duration.
- Timeout count.
- Rate-limit responses.
- Authentication failures.
- Retry count.

### 13.2 Integration Failure Strategy

External service failures should not unnecessarily bring down the entire booking platform.

For example:

- A temporary email failure should not automatically invalidate a successfully created booking.
- A push notification failure should not automatically cancel a confirmed booking.
- A payment provider failure should be handled according to the payment workflow.

The backend should record notification and integration outcomes for later investigation.

### 13.3 Integration Alerts

Create alerts for:

- Repeated authentication failures.
- Sustained service unavailability.
- High failure rates.
- Repeated rate-limit responses.
- Excessive retry activity.

---

## 14. Infrastructure Monitoring

Monitor the resources supporting Pellora.

### 14.1 Server Metrics

| Metric | Description |
|---|---|
| CPU | Processing utilization |
| Memory | Memory utilization |
| Disk | Available storage |
| Network | Incoming and outgoing traffic |
| Process health | Application process status |
| Restart count | Unexpected restarts |

### 14.2 Container Monitoring

For containerized deployments, monitor:

- Container status.
- Restart count.
- CPU usage.
- Memory usage.
- Health check status.
- Container logs.
- Resource limits.

### 14.3 Storage Monitoring

Monitor:

- Database storage.
- Uploaded media storage.
- Backup storage.
- Application log storage.
- Temporary file storage.

Unexpected storage growth should generate an alert.

---

## 15. Security Monitoring

Security monitoring helps identify suspicious activity.

### 15.1 Important Events

Monitor:

- Repeated authentication failures.
- Account lockout events, if implemented.
- Unusual API request patterns.
- Permission-denied events.
- Unexpected administrative operations.
- Suspicious token usage.
- Repeated webhook verification failures.
- Unusual access patterns.

### 15.2 Security Log Requirements

Security logs should record relevant events without storing:

- Passwords.
- Access tokens.
- Private keys.
- Full payment credentials.
- Other unnecessary sensitive information.

### 15.3 Administrative Activity

Important administrative operations should be auditable.

Examples:

- Provider account suspension.
- User account status changes.
- Booking intervention.
- Permission changes.
- Configuration changes.

Refer to the backend audit logging documentation for detailed audit requirements.

---

## 16. Business Workflow Monitoring

Technical metrics alone do not show whether the platform's core business workflows are operating correctly.

Pellora should monitor important booking operations.

### 16.1 Booking Metrics

Potential metrics include:

- Booking requests created.
- Booking confirmation rate.
- Booking cancellation rate.
- Booking completion rate.
- Booking creation failures.
- Availability lookup failures.
- Booking conflict rejections.

### 16.2 Booking Lifecycle

Pellora uses these statuses:

| Status | Meaning |
|---|---|
| `requested` | Booking request submitted |
| `confirmed` | Booking accepted |
| `completed` | Service completed |
| `cancelled` | Booking cancelled |
| `no_show` | Customer did not attend |

Monitoring should respect the actual booking lifecycle.

A booking request should not be treated as a confirmed booking unless the backend has performed the required transition.

### 16.3 Booking Locations

Supported booking locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Location metrics may help identify usage patterns and operational requirements.

### 16.4 Business Data Protection

Business metrics should use aggregated or appropriately anonymized data.

Do not send customer names, phone numbers, addresses, or other unnecessary personal information to monitoring dashboards.

---

## 17. Alerting Strategy

Alerts should identify actionable problems.

Too many alerts can create alert fatigue and cause important incidents to be missed.

### 17.1 Alert Severity

| Severity | Meaning | Example |
|---|---|---|
| Critical | Major service outage or serious impact | Production API unavailable |
| High | Significant functionality affected | Booking creation repeatedly failing |
| Medium | Degraded service | API latency increased |
| Low | Informational or minor issue | Non-critical integration warning |

### 17.2 Recommended Alerts

| Alert | Severity |
|---|---|
| Backend unavailable | Critical |
| Database unavailable | Critical |
| Production API 5xx rate elevated | High |
| Booking creation failures elevated | High |
| Database storage nearly full | High |
| Backup job failed | High |
| Background queue growing continuously | Medium |
| External notification failures increased | Medium |
| Frontend JavaScript errors increased | Medium |
| Mobile crash rate increased | High |
| Unusual authentication failures | Based on risk |

### 17.3 Alert Design Rules

- Use meaningful thresholds.
- Avoid duplicate alerts.
- Include environment and service information.
- Include links to relevant dashboards or logs.
- Define an escalation path.
- Review alert effectiveness periodically.

---

## 18. Dashboards

Pellora should maintain dashboards for different operational responsibilities.

### 18.1 Platform Overview Dashboard

Display:

- Overall application health.
- Backend availability.
- API request volume.
- API error rate.
- API response time.
- Database availability.
- Infrastructure resource usage.
- Active alerts.

### 18.2 Backend Dashboard

Display:

- Request rate.
- Endpoint latency.
- HTTP status distribution.
- Application exceptions.
- Database query performance.
- Background task performance.

### 18.3 Database Dashboard

Display:

- CPU and memory.
- Active connections.
- Storage usage.
- Query duration.
- Lock waits.
- Deadlocks.
- Backup status.

### 18.4 Frontend Dashboard

Display:

- Page performance.
- Core Web Vitals.
- JavaScript error rate.
- API failures.
- Browser compatibility issues.

### 18.5 Mobile Dashboard

Display:

- Crash-free sessions.
- Application startup time.
- API failures.
- Application version distribution.
- Operating system distribution.
- Push notification handling outcomes.

### 18.6 Business Dashboard

Display aggregated operational metrics:

- Booking requests.
- Confirmed bookings.
- Cancellations.
- Completed bookings.
- Booking creation failures.

Business dashboards should be separate from infrastructure dashboards where practical.

---

## 19. Monitoring and Logging Retention

Logs and monitoring data should have defined retention policies.

Retention depends on:

- Operational requirements.
- Storage capacity.
- Privacy requirements.
- Applicable legal obligations.
- Security policies.
- Cost.

### 19.1 Retention Categories

| Data Type | Retention Considerations |
|---|---|
| Application logs | Operational investigation needs |
| Security logs | Security and audit requirements |
| Error reports | Debugging and reliability |
| Performance metrics | Trend analysis |
| Infrastructure metrics | Capacity planning |
| Audit records | Business and compliance requirements |

### 19.2 Retention Rules

- Define retention periods.
- Remove unnecessary sensitive information.
- Restrict access to historical logs.
- Protect log storage.
- Prevent unauthorized modification.
- Review retention policies periodically.

Do not assume that application logs are a replacement for formal audit records.

---

## 20. Incident Investigation

When an operational alert occurs, follow a consistent investigation process.

### 20.1 Initial Investigation

1. Identify the affected environment.
2. Identify the affected service.
3. Check current service health.
4. Review recent alerts.
5. Inspect relevant logs.
6. Check recent deployments.
7. Review database and infrastructure metrics.
8. Identify affected application workflows.

### 20.2 Root Cause Investigation

Investigate:

- Application code changes.
- Database migrations.
- Configuration changes.
- Resource exhaustion.
- External service outages.
- Network failures.
- Authentication or permission changes.

### 20.3 Recovery

Depending on the incident:

- Restore service availability.
- Roll back an application release.
- Correct configuration.
- Restart affected workers when appropriate.
- Restore database service.
- Reprocess failed background tasks safely.

Database rollback and recovery must follow the database recovery strategy.

### 20.4 Incident Documentation

Record:

- Incident identifier.
- Start and resolution times.
- Affected services.
- User impact.
- Root cause.
- Recovery actions.
- Follow-up improvements.

---

## 21. Monitoring in Development and Staging

Monitoring should not be limited to production.

### Development

Use logs and debugging tools to identify:

- Application errors.
- API integration failures.
- Database problems.
- Configuration mistakes.

Development environments may use more verbose logging.

### Staging

Staging should provide production-like operational visibility where practical.

Validate:

- Health endpoints.
- Log collection.
- Error reporting.
- Alert configuration.
- Background task monitoring.
- Deployment health checks.

Do not send real production customer data into staging monitoring systems unnecessarily.

---

## 22. Observability Standards

Pellora should adopt consistent observability conventions.

### 22.1 Service Names

Use consistent service identifiers.

Examples:

```text
pellora-back
pellora-front
pellora-app
pellora-worker
pellora-database
```

### 22.2 Environment Names

Use consistent environment identifiers:

```text
local
development
testing
staging
production
```

### 22.3 Correlation

Use request IDs and task IDs to connect related events.

### 22.4 Metrics Naming

Use clear and consistent metric names.

Examples:

```text
http_requests_total
http_request_duration_seconds
database_connections_active
background_tasks_pending
background_tasks_failed
booking_creation_failures_total
```

These are illustrative names, not a requirement to adopt a particular monitoring implementation.

### 22.5 OpenTelemetry

OpenTelemetry may be adopted for standardized traces, metrics, and logs.

It can help connect backend requests, database operations, and external service calls.

Instrumentation should avoid collecting sensitive information.

---

## 23. Monitoring Implementation Checklist

### Backend

- [ ] Structured logging is configured.
- [ ] Request correlation IDs are implemented.
- [ ] API health checks are available.
- [ ] API latency is monitored.
- [ ] API error rates are monitored.
- [ ] Unhandled exceptions are captured.
- [ ] Sensitive data is filtered from logs.

### Frontend

- [ ] JavaScript errors are captured.
- [ ] API failures are observable.
- [ ] Page performance is monitored.
- [ ] Core Web Vitals are tracked.
- [ ] Sensitive browser data is excluded.

### Mobile

- [ ] Flutter exceptions are captured.
- [ ] Crash reporting is configured.
- [ ] API failures are monitored.
- [ ] Application version is recorded.
- [ ] Sensitive local data is excluded.

### Database

- [ ] Database availability is monitored.
- [ ] Connection usage is monitored.
- [ ] Query performance is monitored.
- [ ] Storage capacity is monitored.
- [ ] Backup status is monitored.

### Infrastructure

- [ ] CPU usage is monitored.
- [ ] Memory usage is monitored.
- [ ] Disk usage is monitored.
- [ ] Container health is monitored where applicable.
- [ ] Unexpected restarts are detected.

### Operations

- [ ] Critical alerts are configured.
- [ ] Dashboards are available.
- [ ] Incident procedures are documented.
- [ ] Log retention is configured.
- [ ] Monitoring access is restricted.
- [ ] Staging monitoring has been validated.

---

## 24. Related Documentation

- [Infrastructure Architecture](infrastructure-architecture.md)
- [Backend Deployment](backend-deployment.md)
- [Frontend Deployment](frontend-deployment.md)
- [Database Operations](database-operations.md)
- [Secrets Management](secrets-management.md)
- [Backup and Recovery](backup-and-recovery.md)
- [Release Management](release-management.md)
- [Disaster Recovery](disaster-recovery.md)
- [Backend Error Handling and Logging](../backend/error-handling-and-logging.md)
- [Backend Audit Logging](../backend/audit-logging.md)
- [Backend Performance and Optimization](../backend/performance-and-optimization.md)
- [Frontend Error Handling](../frontend/error-handling.md)
- [Mobile Error Handling](../mobile/error-handling.md)