# Pellora: Application Monitoring

## 1. Introduction

This document defines the application monitoring strategy for Pellora.

Application monitoring provides visibility into the health, availability, performance, and behavior of the software components that power Pellora.

The platform consists of:

- `pellora-back` — Django and Django REST Framework backend.
- `pellora-front` — Angular and TypeScript web application.
- `pellora-app` — Flutter and Dart mobile application.
- Background workers and scheduled tasks.
- PostgreSQL and other application dependencies.

Application monitoring should help the engineering team identify failures, understand performance problems, investigate unexpected behavior, and maintain reliable customer and provider experiences.

This document focuses on application-level monitoring. Infrastructure, database, API, frontend, mobile, and background task monitoring are covered in more specialized documents.

---

## 2. Objectives

Application monitoring should:

1. Detect application failures.
2. Identify unhandled exceptions.
3. Monitor application availability.
4. Measure application performance.
5. Track important application operations.
6. Identify dependency failures.
7. Detect unusual error patterns.
8. Support production troubleshooting.
9. Provide actionable alerts.
10. Help prevent recurring incidents.

Monitoring should prioritize failures that affect important user workflows.

---

## 3. Monitoring Scope

The monitoring scope includes:

| Component | Monitoring Responsibility |
|---|---|
| Django backend | Application health, exceptions, resource usage |
| Angular frontend | Runtime errors and user experience |
| Flutter mobile | Crashes and application failures |
| Background workers | Task execution and failures |
| Scheduled tasks | Execution status and timing |
| Application dependencies | Availability and integration failures |
| Business workflows | Important operational events |

Each component should provide enough operational information to support troubleshooting without exposing sensitive data.

---

## 4. Monitoring Architecture

The application monitoring flow is:

```mermaid
flowchart TB
    subgraph Applications
        BACK["Django Backend"]
        FRONT["Angular Frontend"]
        MOBILE["Flutter Mobile"]
        WORKERS["Background Workers"]
    end

    subgraph Instrumentation
        LOGGER["Structured Logging"]
        METRICS["Application Metrics"]
        ERRORS["Error Tracking"]
        TRACES["Distributed Tracing"]
    end

    subgraph Collection
        COLLECTOR["Telemetry Collection"]
    end

    subgraph Observability
        STORAGE["Monitoring Storage"]
        DASHBOARD["Dashboards"]
        ALERTS["Alerting"]
    end

    BACK --> LOGGER
    BACK --> METRICS
    BACK --> ERRORS
    BACK --> TRACES

    FRONT --> ERRORS
    FRONT --> METRICS

    MOBILE --> ERRORS
    MOBILE --> METRICS

    WORKERS --> LOGGER
    WORKERS --> METRICS
    WORKERS --> ERRORS

    LOGGER --> COLLECTOR
    METRICS --> COLLECTOR
    ERRORS --> COLLECTOR
    TRACES --> COLLECTOR

    COLLECTOR --> STORAGE
    STORAGE --> DASHBOARD
    STORAGE --> ALERTS
```

The actual implementation may use separate tools for logging, metrics, tracing, and error tracking.

---

## 5. Application Health Monitoring

Application health monitoring determines whether application components are operating correctly.

### 5.1 Backend Health

Monitor:

- Django application startup.
- API process availability.
- Application readiness.
- Database connectivity.
- Critical dependency availability.
- Worker process availability.

Example health endpoints:

```http
GET /health/live
GET /health/ready
```

Liveness checks should determine whether the application process is operational.

Readiness checks should determine whether the application can accept requests based on essential dependencies.

Avoid exposing internal configuration or sensitive infrastructure details through public health endpoints.

### 5.2 Frontend Health

Monitor:

- Application loading failures.
- JavaScript runtime exceptions.
- Failed static asset loading.
- Failed API communication.
- Routing failures.
- Unexpected application shutdown or blank screens.

### 5.3 Mobile Health

Monitor:

- Application startup failures.
- Unhandled Flutter exceptions.
- Native application crashes.
- Failed network requests.
- Unexpected application termination.
- Device-specific failures.

### 5.4 Worker Health

Monitor:

- Worker availability.
- Task processing status.
- Worker restart events.
- Task execution duration.
- Task failure rate.
- Queue backlog.

---

## 6. Application Error Monitoring

Error monitoring helps identify unexpected application behavior.

### Error Categories

| Category | Example |
|---|---|
| Validation | Invalid booking request |
| Authentication | Invalid or expired token |
| Authorization | User attempts unauthorized operation |
| Database | Transaction failure |
| Integration | Email provider timeout |
| Application | Unexpected exception |
| Background task | Task execution failure |
| Client runtime | JavaScript or Flutter exception |

Expected business validation failures should be distinguished from unexpected application failures.

For example, a customer attempting to book an unavailable slot is not necessarily an application defect.

However, an unexpected exception during availability calculation should be investigated.

### Error Information

An error event may contain:

- Timestamp.
- Environment.
- Application component.
- Error category.
- Severity.
- Exception type.
- Safe error message.
- Request identifier.
- Trace identifier.
- Application version.
- Relevant non-sensitive context.

Do not collect passwords, tokens, full payment information, or unnecessary personal data.

---

## 7. Backend Application Monitoring

Repository: `pellora-back`

Technology:

- Python.
- Django.
- Django REST Framework.
- PostgreSQL.

### 7.1 Application Events

Monitor important backend events:

- Application startup.
- Application shutdown.
- API request completion.
- API request failure.
- Authentication failure.
- Authorization failure.
- Booking creation.
- Booking status transition.
- Booking cancellation.
- Availability lookup.
- Database transaction failure.
- Background task scheduling.
- External integration failure.

### 7.2 Application Metrics

Recommended metrics include:

| Metric | Description |
|---|---|
| Request count | Number of requests processed |
| Request duration | Time spent processing requests |
| Error count | Number of failed operations |
| Exception count | Unexpected application exceptions |
| Database operation duration | Time spent in database operations |
| Active requests | Requests currently being processed |
| Worker task duration | Background task execution time |
| Worker task failures | Failed background operations |

### 7.3 Django Logging

Use Python's standard logging framework.

Example:

```python
import logging

logger = logging.getLogger(__name__)


def process_booking(booking_id):
    logger.info(
        "Booking processing started",
        extra={
            "booking_id": booking_id,
            "event": "booking.processing.started",
        },
    )

    try:
        # Perform booking processing.
        pass

    except Exception:
        logger.exception(
            "Unexpected booking processing failure",
            extra={
                "booking_id": booking_id,
                "event": "booking.processing.failed",
            },
        )
        raise
```

This example is illustrative.

In production, avoid including personal information or unrestricted business data in log context. Prefer opaque identifiers and approved structured fields.

### 7.4 Request Monitoring

For API requests, capture:

- HTTP method.
- Route or endpoint template.
- Response status.
- Request duration.
- Request identifier.
- Environment.
- Application version.

Avoid recording sensitive query parameters or request bodies.

### 7.5 Exception Handling

Application exceptions should:

- Be logged with appropriate severity.
- Preserve useful diagnostic information.
- Return safe API responses.
- Avoid exposing internal stack traces to customers.
- Include correlation identifiers where appropriate.

Do not silently suppress unexpected exceptions.

---

## 8. Frontend Application Monitoring

Repository: `pellora-front`

Technology:

- Angular.
- TypeScript.
- RxJS.
- Angular Router.
- Angular HttpClient.

### 8.1 Runtime Errors

Monitor:

- Unhandled JavaScript exceptions.
- Unhandled promise rejections.
- Component initialization failures.
- Unexpected rendering failures.
- Router navigation failures.

### 8.2 API Communication

Monitor:

- Failed HTTP requests.
- Request timeouts.
- Unexpected response structures.
- Authentication failures.
- Authorization failures.
- Network interruptions.

Angular HTTP interceptors can capture relevant request failures and attach correlation information where appropriate.

### 8.3 Application Performance

Monitor:

- Initial application loading.
- Route navigation duration.
- Important screen rendering.
- API request duration.
- Large data rendering.
- Resource loading failures.

### 8.4 Booking Workflow Monitoring

Pay particular attention to:

- Service selection failures.
- Provider search failures.
- Availability loading failures.
- Date and time selection failures.
- Booking submission failures.
- Booking history loading failures.
- Cancellation failures.

Client-side monitoring should capture operational failures without duplicating sensitive booking information.

---

## 9. Mobile Application Monitoring

Repository: `pellora-app`

Technology:

- Flutter.
- Dart.
- Riverpod.
- GoRouter.
- Dio.

### 9.1 Crash Monitoring

Capture:

- Unhandled Dart exceptions.
- Flutter framework errors.
- Native crashes where supported.
- Application startup failures.
- Unexpected termination.

### 9.2 Network Monitoring

Capture:

- API request failures.
- Connection timeouts.
- DNS failures where observable.
- Server errors.
- Authentication failures.
- Network interruptions.

### 9.3 Performance Monitoring

Measure:

- Application startup duration.
- Screen rendering performance.
- Navigation delays.
- API request duration.
- Memory-related problems.
- Long-running operations.

### 9.4 Platform Context

Where appropriate, collect:

- Application version.
- Build number.
- Operating system.
- OS version.
- Device model category.
- Network type where permitted.
- Crash stack information.

Avoid collecting unnecessary device identifiers or personal information.

### 9.5 Release Monitoring

After a mobile release, monitor:

- Crash rate.
- Startup failures.
- API compatibility problems.
- Device-specific issues.
- Notification registration failures.
- User-reported problems.

---

## 10. Background Worker Monitoring

Background workers perform operations outside the immediate HTTP request lifecycle.

Examples include:

- Sending email notifications.
- Dispatching push notifications.
- Processing scheduled reminders.
- Retrying failed integrations.
- Performing maintenance operations.

Monitor:

- Worker availability.
- Queue depth.
- Task execution duration.
- Task success rate.
- Task failure rate.
- Retry count.
- Permanently failed tasks.
- Delayed task execution.

A task that repeatedly fails should become visible to the responsible team.

Retries should be bounded and use appropriate retry delays to avoid overwhelming external services.

---

## 11. Business Workflow Monitoring

Pellora should monitor critical business operations in addition to technical events.

### Booking Operations

Monitor aggregated counts and rates for:

- Booking requests.
- Successful booking creation.
- Booking validation failures.
- Booking conflicts.
- Booking confirmation.
- Booking cancellation.
- Booking completion.
- Booking status transition failures.

### Availability Operations

Monitor:

- Availability lookup volume.
- Availability calculation failures.
- Availability response duration.
- Unexpected empty results.
- Booking conflict detection.

### Notification Operations

Monitor:

- Notifications scheduled.
- Notifications sent.
- Notifications failed.
- Notification retries.
- Notification processing delay.

### Business Event Naming

Use consistent event names.

Examples:

```text
booking.created
booking.confirmed
booking.cancelled
booking.completed
booking.conflict.detected
availability.lookup.completed
availability.lookup.failed
notification.scheduled
notification.sent
notification.failed
```

Business events should represent actual completed operations, not merely attempted actions.

---

## 12. Application Performance Monitoring

Application performance monitoring should help identify slow or inefficient operations.

Important measurements include:

- Request duration.
- Database query duration.
- External integration duration.
- Background task duration.
- Client-side rendering duration.
- Application startup duration.

### Performance Investigation

When performance degrades:

1. Identify the affected application component.
2. Determine the affected environment.
3. Examine request and error metrics.
4. Review relevant logs.
5. Inspect distributed traces where available.
6. Identify slow database operations.
7. Check external dependency performance.
8. Compare against historical measurements.
9. Implement and verify improvements.

Performance targets should be defined from actual product requirements and measured behavior.

---

## 13. Alerting

Application alerts should focus on conditions requiring investigation.

Suggested alerts:

| Alert | Example Trigger |
|---|---|
| Backend unavailable | Health checks repeatedly fail |
| API error increase | Error rate exceeds an established threshold |
| High API latency | Sustained latency degradation |
| Frontend error increase | Unusual rise in client exceptions |
| Mobile crash increase | Crash rate rises after release |
| Worker unavailable | No healthy worker remains |
| Task failures | Repeated failures exceed an established threshold |
| Booking failures | Significant increase in booking processing failures |
| Integration failure | External service repeatedly fails |

Each alert should include:

- Component.
- Environment.
- Severity.
- Trigger details.
- Detection time.
- Relevant dashboard.
- Investigation instructions.
- Responsible owner.

Avoid alerting on every individual expected validation failure.

---

## 14. Application Version Tracking

Every deployed application version should be identifiable.

Track:

### Backend

- Git commit or release identifier.
- Deployment version.
- Deployment timestamp.
- Environment.

### Frontend

- Application version.
- Build identifier.
- Git commit.
- Deployment environment.

### Mobile

- Application version.
- Build number.
- Platform.
- Release channel.

Version information helps identify whether a failure started after a particular deployment.

---

## 15. Environment-Specific Monitoring

### Development

- Detailed diagnostic logs.
- Developer-visible errors.
- Local application health.
- Test instrumentation.

### Staging

- Integration errors.
- API performance.
- Background task failures.
- Release candidate behavior.
- Test environment health.

### Production

- Application availability.
- Error rates.
- Performance.
- Security events.
- Booking workflow reliability.
- External integration failures.
- Infrastructure dependencies.

Production logging must avoid debug-level data that exposes sensitive application details.

---

## 16. Security and Privacy

Application monitoring must follow Pellora's security and privacy principles.

Requirements:

- Never log passwords.
- Never log access or refresh tokens.
- Avoid logging authentication headers.
- Avoid unrestricted request-body logging.
- Avoid storing unnecessary customer addresses.
- Avoid exposing customer contact information.
- Restrict error-report access.
- Protect monitoring credentials.
- Encrypt telemetry transmission.
- Define retention periods.
- Review third-party monitoring SDK permissions.

Monitoring tools should collect only information needed for operational and diagnostic purposes.

---

## 17. Implementation Recommendations

### Backend

- Configure structured logging.
- Add request correlation identifiers.
- Instrument important business operations.
- Add health-check endpoints.
- Track application exceptions.
- Measure critical request durations.
- Instrument background workers.
- Integrate telemetry collection where selected.

### Frontend

- Configure global error handling.
- Monitor failed HTTP requests.
- Capture important runtime exceptions.
- Track application version.
- Monitor important user workflows.

### Mobile

- Configure Flutter and platform error reporting.
- Track application crashes.
- Monitor API failures.
- Track application version.
- Validate monitoring behavior on Android and iOS.

### Operations

- Centralize important logs.
- Create application dashboards.
- Define alert rules.
- Document incident investigation steps.
- Review monitoring coverage after releases.

---

## 18. Application Monitoring Checklist

### Backend

- [ ] Application startup is monitored.
- [ ] API health is monitored.
- [ ] Application exceptions are captured.
- [ ] Structured logging is configured.
- [ ] Request identifiers are available.
- [ ] API latency is measured.
- [ ] Important business operations are instrumented.
- [ ] Background worker failures are captured.

### Frontend

- [ ] Runtime errors are captured.
- [ ] API failures are monitored.
- [ ] Application startup is monitored.
- [ ] Important workflow failures are visible.
- [ ] Application version is recorded.

### Mobile

- [ ] Flutter exceptions are captured.
- [ ] Native crashes are monitored where supported.
- [ ] API failures are monitored.
- [ ] Application startup is measured.
- [ ] Release version is recorded.
- [ ] Android and iOS behavior is validated.

### Operations

- [ ] Monitoring dashboards are available.
- [ ] Alerts are configured.
- [ ] Production access is restricted.
- [ ] Sensitive information is excluded.
- [ ] Retention policies are documented.
- [ ] Monitoring failure behavior is reviewed.
- [ ] Monitoring is validated after deployment.

---

## 19. Related Documentation

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Infrastructure Monitoring](infrastructure-monitoring.md)
- [Database Monitoring](database-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [Frontend Monitoring](frontend-monitoring.md)
- [Mobile Monitoring](mobile-monitoring.md)
- [Background Task Monitoring](background-task-monitoring.md)
- [External Integration Monitoring](external-integration-monitoring.md)
- [Logging Strategy](logging-strategy.md)
- [Distributed Tracing](distributed-tracing.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)
- [Uptime and Health Checks](uptime-and-health-checks.md)
- [Monitoring Checklist](monitoring-checklist.md)

---

## 20. Maintenance

Review application monitoring whenever:

- New application features are introduced.
- Backend services change.
- Angular or Flutter architecture changes.
- Background workers are added.
- New integrations are introduced.
- Application releases introduce new errors.
- Production incidents reveal monitoring gaps.
- Security or privacy requirements change.

Application monitoring should evolve with Pellora and remain focused on the reliability of actual user-facing workflows.