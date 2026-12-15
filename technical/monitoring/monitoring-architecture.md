# Pellora: Monitoring Architecture

## 1. Introduction

This document describes the monitoring architecture for Pellora.

The monitoring architecture defines how application health, infrastructure performance, database operations, background tasks, external integrations, and business workflows are observed across the platform.

Pellora uses multiple application components:

- `pellora-back` — Django and Django REST Framework backend.
- `pellora-front` — Angular and TypeScript web application.
- `pellora-app` — Flutter and Dart mobile application.
- PostgreSQL — primary relational database.
- Background workers — asynchronous processing.
- External services — email, push notifications, and WhatsApp integrations.

The monitoring architecture should provide a unified operational view without requiring every component to use the same monitoring technology.

The actual hosting platform and monitoring vendors remain implementation decisions.

---

## 2. Architecture Objectives

The monitoring architecture should:

1. Provide visibility into all important application components.
2. Detect failures before they significantly affect users.
3. Measure API availability and performance.
4. Identify database bottlenecks.
5. Monitor background task execution.
6. Capture frontend and mobile application errors.
7. Track external integration reliability.
8. Correlate related events across services.
9. Generate actionable operational alerts.
10. Protect sensitive application and customer information.
11. Support troubleshooting and incident investigation.
12. Scale as Pellora's traffic and infrastructure grow.

---

## 3. High-Level Architecture

The proposed architecture separates application workloads from observability infrastructure.

```mermaid
flowchart TB
    subgraph Clients["Client Applications"]
        WEB["Angular Web"]
        MOB["Flutter Mobile"]
    end

    subgraph Application["Application Layer"]
        API["Django REST API"]
        WORKER["Background Workers"]
        SCHEDULER["Scheduled Tasks"]
    end

    subgraph Data["Data and Dependencies"]
        DB[("PostgreSQL")]
        QUEUE[("Task Queue")]
        EMAIL["Email Service"]
        PUSH["Push Notification Service"]
        WHATSAPP["WhatsApp Integration"]
    end

    subgraph Collection["Observability Collection"]
        AGENT["Collection Agents / SDKs"]
        LOGS["Log Collection"]
        METRICS["Metrics Collection"]
        TRACES["Trace Collection"]
        ERRORS["Error Collection"]
    end

    subgraph Platform["Monitoring Platform"]
        STORAGE["Observability Storage"]
        DASH["Dashboards"]
        ALERTS["Alert Evaluation"]
    end

    subgraph Operations["Operations"]
        TEAM["Engineering / Operations"]
        INCIDENT["Incident Management"]
    end

    WEB --> API
    MOB --> API

    API --> DB
    API --> QUEUE
    QUEUE --> WORKER
    SCHEDULER --> WORKER

    WORKER --> EMAIL
    WORKER --> PUSH
    WORKER --> WHATSAPP

    WEB --> AGENT
    MOB --> AGENT
    API --> AGENT
    WORKER --> AGENT
    DB --> METRICS
    QUEUE --> METRICS

    AGENT --> LOGS
    AGENT --> METRICS
    AGENT --> TRACES
    AGENT --> ERRORS

    LOGS --> STORAGE
    METRICS --> STORAGE
    TRACES --> STORAGE
    ERRORS --> STORAGE

    STORAGE --> DASH
    STORAGE --> ALERTS

    DASH --> TEAM
    ALERTS --> TEAM
    TEAM --> INCIDENT
```

This is a logical architecture. Actual collection mechanisms depend on the selected monitoring tools and deployment environment.

---

## 4. Architecture Layers

### 4.1 Client Layer

The client layer consists of:

- Angular web application.
- Flutter mobile application.

Client-side monitoring should capture:

- Application crashes.
- Unhandled exceptions.
- Failed network requests.
- Navigation failures.
- Application startup problems.
- Important user interaction failures.
- Performance issues.

Client monitoring should avoid collecting unnecessary personal information.

### 4.2 Application Layer

The application layer consists of Django services and background processing components.

It is responsible for:

- API request processing.
- Authentication and authorization.
- Booking business logic.
- Availability calculations.
- Database operations.
- Notification orchestration.
- Background task execution.

Application instrumentation should expose useful operational information through logs, metrics, and traces.

### 4.3 Data Layer

The data layer includes:

- PostgreSQL.
- Background task queues.
- File storage where configured.
- Other persistent application dependencies.

Monitoring should cover availability, performance, resource consumption, and operational failures.

### 4.4 External Integration Layer

External integrations include:

- Email providers.
- Push notification services.
- WhatsApp click-to-chat workflows.
- Future payment providers.
- Future mapping services.

Monitor integration health through:

- Request success rates.
- Failure rates.
- Response times.
- Timeouts.
- Retry counts.
- Provider error responses.

### 4.5 Observability Layer

The observability layer collects and stores:

- Logs.
- Metrics.
- Traces.
- Application errors.
- Health-check results.

It should make this information available for dashboards, alerts, and incident investigation.

### 4.6 Operations Layer

The operations layer uses monitoring information to:

- Investigate problems.
- Respond to alerts.
- Manage incidents.
- Analyze reliability.
- Plan infrastructure capacity.
- Improve application performance.

---

## 5. Observability Signals

Pellora should use three primary observability signals.

### 5.1 Logs

Logs describe individual events.

Examples:

```text
INFO  Application started
INFO  API request completed
WARNING External notification request timed out
ERROR Database transaction failed
ERROR Background task execution failed
```

Logs should include useful context such as:

- Timestamp.
- Environment.
- Application component.
- Severity.
- Event name.
- Request identifier.
- Trace identifier where available.
- Error details.

Do not log passwords, access tokens, refresh tokens, or unnecessary personal information.

### 5.2 Metrics

Metrics provide numerical measurements over time.

Examples:

| Metric | Purpose |
|---|---|
| HTTP request count | Measure API traffic |
| HTTP error rate | Identify application failures |
| Request duration | Measure API latency |
| Database connections | Monitor connection usage |
| Queue depth | Identify background processing delays |
| Worker failures | Monitor task reliability |
| CPU usage | Monitor compute resources |
| Memory usage | Monitor memory consumption |
| Application crash rate | Monitor client stability |

Metrics should use consistent names, labels, and units.

Avoid using customer IDs, booking IDs, email addresses, or other high-cardinality personal identifiers as metric labels.

### 5.3 Distributed Traces

Traces represent the execution path of a request across multiple components.

Example:

```text
Booking request
    |
    v
Angular client
    |
    v
Django API
    |
    v
Authentication
    |
    v
Booking validation
    |
    v
Availability verification
    |
    v
PostgreSQL transaction
    |
    v
Booking response
    |
    v
Notification task
```

Tracing should help engineers identify:

- Slow operations.
- Failed dependencies.
- Database delays.
- External service delays.
- Unexpected processing paths.

Trace propagation should use standard mechanisms where supported.

---

## 6. Instrumentation Architecture

Instrumentation is the process of collecting monitoring information from application components.

### Backend Instrumentation

The Django application should expose:

- Structured application logs.
- Request and response metrics.
- Error metrics.
- Database operation timing.
- Background task metrics.
- Health-check endpoints.
- Trace context.

Recommended implementation considerations:

- Use Python's logging framework.
- Use structured logging.
- Add request correlation identifiers.
- Instrument important service operations.
- Use OpenTelemetry-compatible instrumentation where appropriate.
- Avoid logging sensitive request and response bodies.

### Frontend Instrumentation

The Angular application should capture:

- Unhandled JavaScript errors.
- Failed HTTP requests.
- Application startup failures.
- Important navigation failures.
- Performance measurements.

Use Angular's error-handling mechanisms and HTTP interceptors to capture relevant failures.

### Mobile Instrumentation

The Flutter application should capture:

- Unhandled exceptions.
- Flutter framework errors.
- Failed API requests.
- Application crashes.
- Startup performance.
- Important navigation failures.

Monitoring SDKs should be configured according to the selected provider.

### Database Instrumentation

PostgreSQL monitoring should provide:

- Database availability.
- Active connection count.
- Query performance.
- Slow query information.
- Lock contention.
- Deadlock information.
- Storage utilization.

Database monitoring should use restricted credentials and avoid exposing sensitive records.

---

## 7. Health Check Architecture

Health checks help determine whether an application component is operational.

Pellora should distinguish between different health-check purposes.

### 7.1 Liveness Check

Determines whether an application process is running and able to continue operating.

A liveness check should generally avoid depending on external services.

Example:

```http
GET /health/live
```

Example response:

```json
{
  "status": "ok"
}
```

### 7.2 Readiness Check

Determines whether an application is ready to receive traffic.

It may verify essential dependencies such as database connectivity.

Example:

```http
GET /health/ready
```

Example response:

```json
{
  "status": "ready",
  "dependencies": {
    "database": "available"
  }
}
```

The response should not expose credentials, connection strings, or internal infrastructure details.

### 7.3 Dependency Health

Individual dependency checks may cover:

- PostgreSQL.
- Task queue.
- Object storage.
- Critical external services.

A temporary failure in an optional integration should not necessarily make the entire API unready.

Health-check behavior should reflect actual application dependencies.

---

## 8. Request Correlation

A request identifier helps engineers follow an operation across application components.

For example:

```text
Customer submits booking
        |
        v
Request ID: req-123
        |
        v
Django API
        |
        v
Booking service
        |
        v
Database transaction
        |
        v
Notification task
```

Recommended behavior:

1. Generate a request identifier when one is not supplied.
2. Validate externally supplied identifiers before accepting them.
3. Include the identifier in relevant logs.
4. Propagate trace context to supported downstream services.
5. Return a safe correlation identifier in error responses where appropriate.

Request identifiers must not be treated as authentication credentials.

---

## 9. Booking Workflow Observability

Booking is a critical Pellora business operation.

The monitoring architecture should provide visibility into the booking lifecycle.

Important events include:

- Availability lookup started.
- Availability lookup completed.
- Booking request received.
- Booking validation failed.
- Booking conflict detected.
- Booking created.
- Booking confirmed.
- Booking cancelled.
- Booking completed.
- Notification task scheduled.
- Notification delivery failed.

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

Monitoring should help identify unusual failure patterns without exposing customer details.

For example, an increase in booking conflict errors may indicate:

- High demand for particular time slots.
- Incorrect availability calculations.
- Concurrent booking attempts.
- A database constraint or transaction problem.

The backend remains the source of truth for booking rules and status transitions.

---

## 10. Alerting Architecture

Alerting should operate independently of ordinary application request processing.

Conceptually:

```mermaid
flowchart LR
    METRICS["Metrics and Logs"] --> EVAL["Alert Evaluation"]
    EVAL --> RULES["Alert Rules"]
    RULES --> NOTIFY["Notification Channel"]
    NOTIFY --> TEAM["Responsible Team"]
    TEAM --> ACTION["Investigation and Response"]
```

### Alert Categories

| Category | Example |
|---|---|
| Availability | Backend unavailable |
| Performance | Sustained high API latency |
| Database | Connection saturation |
| Background processing | Queue backlog |
| Integration | Repeated notification failures |
| Client applications | Increased crash rate |
| Infrastructure | Disk capacity warning |
| Backup | Backup job failure |
| Security | Unusual authentication failures |

Each alert should have:

- Unique name.
- Description.
- Severity.
- Trigger condition.
- Evaluation window.
- Owner.
- Response guidance.

Alert thresholds should be calibrated using production measurements and business requirements.

---

## 11. Dashboard Architecture

Dashboards should organize monitoring information by operational responsibility.

### Platform Overview

Displays:

- Overall application availability.
- Backend health.
- Frontend availability.
- Database health.
- Background task health.
- Active alerts.
- Recent incidents.

### Backend Dashboard

Displays:

- API request volume.
- Error rate.
- Response latency.
- Slow endpoints.
- Application exceptions.
- Resource usage.

### Database Dashboard

Displays:

- Connection utilization.
- Query performance.
- Slow queries.
- Locks and deadlocks.
- Storage utilization.
- Database availability.

### Client Application Dashboard

Displays:

- Angular application errors.
- Flutter crash rate.
- Failed API requests.
- Application startup performance.
- Platform-specific issues.

### Business Operations Dashboard

Displays aggregated information such as:

- Booking creation volume.
- Booking failure rate.
- Booking conflict rate.
- Booking status transition failures.
- Notification failure rate.

Dashboards should use role-appropriate access controls.

---

## 12. Data Flow and Retention

Monitoring data flows from application components into collection systems and then into observability storage.

The architecture should define:

- Collection frequency.
- Data transmission method.
- Storage location.
- Retention period.
- Access permissions.
- Data deletion process.
- Backup requirements where applicable.

Retention periods should be selected according to:

- Operational needs.
- Storage cost.
- Security requirements.
- Privacy obligations.
- Applicable legal requirements.

Do not retain sensitive monitoring information indefinitely without a documented reason.

---

## 13. Security Architecture

Monitoring infrastructure must be protected.

### Access Control

- Restrict dashboard access.
- Use role-based permissions.
- Protect monitoring credentials.
- Separate development and production access.
- Review administrative permissions.

### Data Protection

- Use encrypted communication.
- Protect log storage.
- Avoid collecting unnecessary personal data.
- Redact sensitive values.
- Define retention policies.

### Operational Security

- Monitor access to production monitoring systems.
- Protect alert destinations.
- Review monitoring configuration changes.
- Restrict access to raw production logs.
- Avoid exposing internal infrastructure information through public health endpoints.

---

## 14. Reliability and Failure Handling

Monitoring infrastructure should not become a critical dependency for ordinary booking operations.

If a monitoring service becomes unavailable:

- Customer booking requests should continue where possible.
- Core business operations should not depend on dashboard availability.
- Application logging should degrade safely.
- Local buffering may be used where supported.
- Telemetry failures should not cause request failures.
- Recovery should restore observability without requiring business data reconstruction.

Monitoring collection should be asynchronous or non-blocking where practical.

---

## 15. Scalability Considerations

The monitoring architecture should support future growth.

Consider:

- Increasing API traffic.
- More concurrent bookings.
- Additional background workers.
- Increased log volume.
- Additional mobile clients.
- New external integrations.
- More application instances.
- Additional deployment environments.

Scalability measures may include:

- Centralized collection.
- Sampling of high-volume traces.
- Log filtering.
- Metric aggregation.
- Retention tiers.
- Asynchronous telemetry export.
- Resource limits for monitoring agents.

Monitoring overhead should remain proportionate to application workloads.

---

## 16. Implementation Phases

### Phase 1: Basic Monitoring

- Backend health checks.
- Structured application logs.
- Database availability monitoring.
- Infrastructure resource monitoring.
- Basic error alerts.
- Backup status monitoring.

### Phase 2: Application Monitoring

- Angular error monitoring.
- Flutter crash monitoring.
- API latency metrics.
- Background task monitoring.
- External integration monitoring.
- Operational dashboards.

### Phase 3: Advanced Observability

- Distributed tracing.
- Business workflow metrics.
- Advanced alert rules.
- Service-level indicators.
- Capacity planning.
- Reliability reporting.

These phases are recommendations and should be adjusted according to operational priorities.

---

## 17. Architecture Decisions

The following decisions should be documented as the implementation evolves.

| Decision | Current Direction |
|---|---|
| Backend framework | Django |
| Web framework | Angular |
| Mobile framework | Flutter |
| Primary database | PostgreSQL |
| Logging format | Structured logs |
| Monitoring signals | Logs, metrics, traces |
| Request correlation | Correlation and trace identifiers |
| Health checks | Liveness and readiness |
| Monitoring provider | To be selected |
| Log storage provider | To be selected |
| Error tracking provider | To be selected |
| Metrics backend | To be selected |
| Alert notification channel | To be selected |
| Deployment platform | To be selected |

---

## 18. Acceptance Criteria

The monitoring architecture is ready for implementation when:

- [ ] All major application components are included.
- [ ] Monitoring responsibilities are defined.
- [ ] Logs, metrics, and traces are distinguished.
- [ ] Backend instrumentation requirements are documented.
- [ ] Frontend instrumentation requirements are documented.
- [ ] Mobile instrumentation requirements are documented.
- [ ] Database monitoring requirements are documented.
- [ ] Background task monitoring is included.
- [ ] External integration monitoring is included.
- [ ] Health-check responsibilities are defined.
- [ ] Request correlation is documented.
- [ ] Alerting responsibilities are defined.
- [ ] Dashboard requirements are documented.
- [ ] Security and privacy controls are considered.
- [ ] Monitoring failure behavior is understood.
- [ ] Implementation dependencies are identified.

---

## 19. Related Documentation

- [Monitoring Overview](README.md)
- [Application Monitoring](application-monitoring.md)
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

Review this architecture whenever:

- Application components are added or removed.
- Backend architecture changes.
- Deployment infrastructure changes.
- Monitoring tools are selected or replaced.
- New external integrations are introduced.
- Production traffic increases significantly.
- Security or privacy requirements change.
- Operational incidents reveal observability gaps.

The monitoring architecture should remain aligned with Pellora's actual implementation and operational requirements.