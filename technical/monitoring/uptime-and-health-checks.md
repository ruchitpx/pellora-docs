# Uptime and Health Checks

## 1. Purpose

This document defines how Pellora monitors service availability and verifies that application components are healthy and ready to handle requests.

Uptime monitoring determines whether important services are reachable. Health checks provide information about whether those services can perform their intended functions.

The objectives are to:

- Detect service outages quickly.
- Identify partial service failures.
- Verify application readiness.
- Monitor dependencies such as PostgreSQL.
- Support deployment and recovery procedures.
- Reduce false-positive availability reports.
- Provide reliable operational status information.

Health checks and uptime monitoring should complement metrics, logs, traces, and alerting.

## 2. Scope

Uptime and health monitoring should cover the main Pellora components.

| Component | Health and availability checks |
|---|---|
| Angular frontend | Application availability and asset delivery |
| Django backend | API process and readiness |
| PostgreSQL | Database connectivity and readiness |
| Background workers | Worker availability and task processing |
| Scheduled tasks | Expected execution and completion |
| File storage | Required storage accessibility |
| External integrations | Provider availability where supported |
| Infrastructure | Host, container, network, and service availability |
| Flutter mobile | Application startup and backend connectivity |

Flutter is a client application rather than a continuously hosted service. Its availability should be evaluated through crash reporting, client-side telemetry, and API connectivity measurements rather than a traditional server uptime probe.

## 3. Availability concepts

### 3.1 Uptime

Uptime represents the period during which a service is available according to a defined measurement method.

For example, an API uptime monitor may periodically request a public health endpoint and record whether the expected response is received.

### 3.2 Downtime

Downtime represents a period when a service cannot perform its expected function.

Examples:

- Backend API is unreachable.
- Frontend application cannot be loaded.
- Database connections cannot be established.
- Critical background processing has stopped.
- Required infrastructure is unavailable.

Not every failed request represents service downtime. Individual user errors, invalid requests, and expected business validation failures should be distinguished from infrastructure failures.

### 3.3 Availability percentage

Availability can be calculated as:

\[
\text{Availability} =
\frac{\text{Total time} - \text{Downtime}}
{\text{Total time}} \times 100
\]

For example, a monthly availability objective of 99.5% allows approximately 0.5% of the measurement period to be unavailable.

Availability calculations must define:

- Measurement period.
- Monitoring locations.
- Failure criteria.
- Planned maintenance treatment.
- Dependency treatment.
- Whether partial service degradation counts as downtime.

## 4. Health check types

Pellora should distinguish between liveness, readiness, and dependency health checks.

### 4.1 Liveness check

A liveness check determines whether an application process is running and functioning sufficiently to continue.

It should answer:

- Is the process alive?
- Is the application able to respond to a basic internal health request?
- Is the process stuck or unable to make progress?

A liveness check should generally avoid depending on external services such as PostgreSQL or third-party APIs.

If a database becomes temporarily unavailable, restarting every application process may make the situation worse rather than improve it.

### 4.2 Readiness check

A readiness check determines whether a service is prepared to receive traffic.

It may verify:

- Application initialization is complete.
- Required configuration is loaded.
- Database connectivity is available when required.
- Essential dependencies are usable.
- The application is not undergoing shutdown or maintenance.

An application that is alive but cannot process requests correctly should not be considered ready.

### 4.3 Dependency health check

A dependency health check verifies the status of a required external or internal dependency.

Examples:

- PostgreSQL connectivity.
- File storage accessibility.
- Required cache connectivity, if introduced.
- Message broker connectivity, if introduced.
- External provider connectivity when essential.

Dependency checks should have timeouts and should not cause health endpoints to hang indefinitely.

## 5. Recommended health endpoint design

The Django backend should expose health endpoints with clearly defined responsibilities.

Illustrative endpoints:

| Endpoint | Purpose | Authentication |
|---|---|---|
| `/health/live` | Basic process liveness | No authentication, restricted exposure where appropriate |
| `/health/ready` | Application readiness | No authentication, restricted exposure where appropriate |
| `/health/dependencies` | Detailed dependency information | Internal or administrative access |

These paths are proposed conventions and may be adjusted to match the implemented API structure.

### 5.1 Liveness response

Example:

```json
{
  "status": "ok"
}
```

The response should remain lightweight and should not expose internal application details.

### 5.2 Readiness response

Example:

```json
{
  "status": "ready"
}
```

A readiness endpoint may return a non-success HTTP status when the application cannot safely handle traffic.

### 5.3 Dependency response

Example internal response:

```json
{
  "status": "degraded",
  "dependencies": {
    "database": "healthy",
    "storage": "unavailable"
  }
}
```

Detailed dependency responses should not be publicly exposed unless the information is intentionally designed for public consumption.

They must not reveal:

- Database connection strings.
- Internal hostnames.
- Credentials.
- Tokens.
- Private infrastructure addresses.
- Sensitive exception details.

## 6. Backend health checks

The Django backend should provide health checks that reflect its operational state.

Recommended checks:

- Application process responds.
- Application configuration is loaded.
- Database connectivity works.
- Required storage is accessible when necessary.
- Critical application dependencies are initialized.

Health checks should be implemented with bounded execution time and controlled database queries.

### 6.1 Database readiness

A readiness check may execute a lightweight database query to verify connectivity.

For example:

```python
from django.db import connection


def database_is_ready() -> bool:
    try:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
            cursor.fetchone()
        return True
    except Exception:
        return False
```

This is an illustrative implementation. Production code should use the application's standard exception handling and logging conventions.

The check should not expose raw exception messages to clients.

### 6.2 Backend startup

During startup, the application should not report readiness until required initialization is complete.

Readiness should be withdrawn during controlled shutdown so that new traffic can be directed elsewhere when the deployment platform supports it.

## 7. Database health checks

PostgreSQL health monitoring should verify more than whether the database process exists.

Recommended checks:

- Database accepts connections.
- A lightweight query executes successfully.
- Connection capacity is not exhausted.
- Database storage is available.
- Required database is accessible.
- Database is not in an unexpected recovery or unavailable state.

Operational monitoring should additionally track:

- Active connections.
- Connection saturation.
- Query latency.
- Lock waits.
- Deadlocks.
- Disk utilization.
- Replication health, if configured.
- Backup status.

Database health checks should not execute expensive queries.

A successful connection check does not prove that all database operations are performing normally.

## 8. Frontend uptime monitoring

The Angular frontend should be monitored independently from the backend.

Recommended checks:

- Public application URL is reachable.
- The expected application document is returned.
- Required static assets can be loaded.
- TLS certificate is valid.
- DNS resolution works.
- CDN or reverse proxy behavior is correct, if used.

A successful HTTP response from the frontend does not guarantee that the application can complete API requests.

Frontend monitoring should therefore be combined with backend API checks and real-user performance monitoring.

### 8.1 Single-page application routing

Angular applications commonly use client-side routing.

Production web server configuration should support the appropriate fallback behavior so that valid application routes return the application entry document.

Uptime checks should include at least one representative deep link when practical.

## 9. Background worker health

Background workers are important for notifications and other asynchronous operations.

A worker process being alive does not necessarily mean it is processing tasks.

Monitor:

- Worker process availability.
- Last successful task execution.
- Queue depth.
- Oldest queued task age.
- Task processing duration.
- Task failure rate.
- Retry activity.

A worker may appear healthy at the process level while a queue is continuously accumulating work.

For this reason, worker health should combine process checks and task-processing evidence.

## 10. Scheduled task health

Scheduled tasks should have expected execution windows and completion evidence.

For each critical scheduled task, document:

- Task name.
- Expected schedule.
- Expected completion window.
- Last successful execution.
- Failure behavior.
- Retry policy.
- Responsible owner.

Examples include:

- Booking reminders.
- Scheduled notifications.
- Cleanup tasks.
- Periodic maintenance.
- Data export jobs.

A missing scheduled execution should generate an alert when the task is important to business operations.

The scheduling technology has not yet been finalized.

## 11. External dependency health

External dependencies should be monitored according to their role in the application.

| Dependency | Suggested health signal |
|---|---|
| Email provider | Provider status, API failures, delivery events |
| Firebase Cloud Messaging | Request success and provider errors |
| File storage | Controlled upload or access checks |
| WhatsApp click-to-chat | Link generation and application behavior |
| Maps provider | API availability when introduced |
| Payment provider | Transaction and webhook processing when introduced |

Avoid making every external provider a mandatory dependency for general application readiness.

For example, temporary email provider downtime should not necessarily make the booking API unavailable if bookings can still be created and notifications can be retried safely.

Dependency criticality should be documented explicitly.

## 12. Uptime monitoring strategy

Pellora should use external or independent uptime probes where practical.

Monitoring from outside the application infrastructure helps identify problems that internal monitoring may miss.

Possible monitoring locations:

- Independent monitoring service.
- Separate infrastructure environment.
- Multiple geographic locations where supported.

A single monitoring location may incorrectly report failure because of its own network problem.

Multiple probes can improve confidence when detecting public service outages.

The selected uptime monitoring provider has not been decided.

## 13. Monitoring intervals

Probe intervals should balance detection speed, monitoring cost, and service load.

Illustrative starting intervals:

| Target | Example interval |
|---|---:|
| Public frontend | 1–5 minutes |
| Public API health endpoint | 1–5 minutes |
| Internal readiness | 15–60 seconds |
| Database connectivity | 15–60 seconds |
| Worker processing evidence | 1–5 minutes |
| External dependency status | Based on criticality and provider limits |

These intervals are examples and should be tuned to the production architecture.

Health checks should not generate unnecessary database or external API traffic.

## 14. Timeouts and retries

Health monitoring must account for network latency and temporary failures.

Recommended practices:

- Define connection timeouts.
- Define response timeouts.
- Use bounded retry attempts.
- Apply backoff where appropriate.
- Avoid excessive concurrent probes.
- Distinguish timeout from connection refusal.
- Avoid retry storms during outages.

A health check should not wait indefinitely for a dependency.

Repeated retries should not create additional load on an already degraded service.

## 15. Uptime and availability alerts

Uptime checks should connect to the alerting strategy.

Recommended alert categories:

| Alert | Condition | Suggested severity |
|---|---|---|
| Backend unavailable | Repeated public API probe failures | SEV-1 |
| Frontend unavailable | Repeated application URL failures | SEV-1 or SEV-2 |
| Database unavailable | Required database check fails | SEV-1 |
| Backend not ready | Readiness remains unhealthy | SEV-2 |
| Worker processing stopped | No expected task progress | SEV-2 |
| Scheduled task missed | Critical task misses its execution window | SEV-2 |
| TLS certificate expiring | Renewal deadline approaches | SEV-3 |
| DNS resolution failure | Important public domain cannot resolve | SEV-1 or SEV-2 |

Severity should reflect actual customer and business impact.

Alerts should include the affected environment, component, detection time, dashboard, and runbook reference.

## 16. Deployment integration

Health checks should be part of the deployment process.

Recommended deployment sequence:

1. Start the new application instance.
2. Wait for application initialization.
3. Verify liveness.
4. Verify readiness.
5. Verify required dependencies.
6. Route traffic to the new instance when supported.
7. Run a controlled smoke test.
8. Monitor error rates and latency.
9. Confirm deployment success.

If health checks fail, the deployment should stop or enter the documented recovery process.

### 16.1 Graceful shutdown

During application shutdown:

- Stop accepting new work when supported.
- Allow in-flight requests to complete within a defined limit.
- Stop or drain background task processing safely.
- Close database connections.
- Release resources.
- Exit cleanly.

The shutdown strategy should avoid losing important booking or notification work.

## 17. Smoke tests

Health checks verify service state, while smoke tests verify that essential user-facing operations work.

Suggested smoke tests:

### Backend

- API health endpoint responds.
- Authentication endpoint is reachable.
- A safe read-only API operation succeeds.
- OpenAPI documentation endpoint is available where enabled.

### Frontend

- Application entry page loads.
- Static assets load.
- A representative route opens.
- Frontend can reach the backend.

### Database

- Database connectivity succeeds.
- A lightweight query executes.
- Expected schema version is present where appropriate.

### Booking workflow

Use a dedicated test environment to verify:

- Service listing works.
- Provider availability can be retrieved.
- Booking validation works.
- Booking creation succeeds with controlled test data.
- Booking status can be retrieved.

Do not create unnecessary production bookings as part of routine smoke tests.

## 18. Status page

Pellora may introduce a public or internal status page as operational maturity increases.

Possible status components:

- Customer-facing web application.
- Backend API.
- Booking services.
- Authentication.
- Notifications.
- Provider dashboard.
- Mobile API.
- External integrations where relevant.

A status page should communicate service impact without exposing internal infrastructure details.

### 18.1 Status categories

Suggested states:

| Status | Meaning |
|---|---|
| Operational | Service is functioning normally |
| Degraded performance | Service is available but slower or less reliable |
| Partial outage | Some functionality is unavailable |
| Major outage | Critical functionality is unavailable |
| Maintenance | Planned maintenance is in progress |

### 18.2 Status updates

During significant incidents, status updates should explain:

- Affected service.
- User-visible impact.
- Current investigation or recovery state.
- Workaround, if available.
- Resolution status.

Do not publish unverified root causes or sensitive operational details.

## 19. Maintenance windows

Planned maintenance should be coordinated with uptime monitoring.

Before maintenance:

- Identify affected components.
- Determine customer impact.
- Define the maintenance window.
- Notify relevant stakeholders when appropriate.
- Confirm backup and rollback requirements.
- Configure alert suppression only where justified.

After maintenance:

- Verify health checks.
- Run smoke tests.
- Confirm normal request processing.
- Review monitoring alerts.
- Communicate completion where necessary.

Maintenance windows should not hide unrelated outages or security incidents.

## 20. Uptime reporting

Availability reports should be generated from consistent measurement definitions.

Recommended reporting periods:

- Daily operational review.
- Weekly reliability review.
- Monthly availability report.
- Release-specific availability comparison.

Reports may include:

- Total monitored time.
- Detected downtime.
- Availability percentage.
- Incident count.
- Mean time to detect.
- Mean time to recover.
- Partial degradation periods.
- Planned maintenance periods.

The report should distinguish measured availability from an SLO target.

## 21. Recovery verification

A service should not be considered fully recovered solely because its health endpoint returns success.

Recovery verification should include:

- Liveness succeeds.
- Readiness succeeds.
- Required dependencies are accessible.
- API requests succeed.
- Error rates return to acceptable levels.
- Latency returns to expected ranges.
- Background queues are processing.
- Booking workflows operate correctly.
- No unexpected data-integrity problems remain.

For significant incidents, continue monitoring after recovery to identify recurring failures.

## 22. Security considerations

Health endpoints can reveal infrastructure details and must be designed carefully.

Requirements:

- Keep public responses minimal.
- Do not expose credentials or connection strings.
- Restrict detailed dependency information.
- Apply appropriate network access controls.
- Use HTTPS for public endpoints.
- Avoid returning stack traces.
- Prevent expensive health-check operations.
- Log health-check failures without exposing sensitive information.

Health endpoints should not become an unauthenticated interface for internal system discovery.

## 23. Implementation phases

### Phase 1: Basic service health

- Implement backend liveness.
- Implement backend readiness.
- Monitor public frontend availability.
- Monitor public API availability.
- Monitor PostgreSQL connectivity.
- Add basic uptime alerts.

### Phase 2: Dependency and worker health

- Add dependency checks.
- Monitor background worker activity.
- Track scheduled task execution.
- Monitor storage availability.
- Add worker and dependency alerts.

### Phase 3: Deployment verification

- Integrate health checks into deployment workflows.
- Add smoke tests.
- Implement graceful shutdown.
- Verify readiness before routing traffic.
- Document rollback behavior.

### Phase 4: Advanced availability monitoring

- Introduce independent uptime probes.
- Add multi-location monitoring where useful.
- Establish availability reports.
- Introduce service-level objectives.
- Add status-page capabilities if required.

## 24. Operational checklist

### Health endpoints

- [ ] Backend liveness endpoint exists.
- [ ] Backend readiness endpoint exists.
- [ ] Health checks have bounded execution time.
- [ ] Database readiness is verified.
- [ ] Dependency failures are handled correctly.
- [ ] Detailed health information is protected.
- [ ] Health responses do not expose sensitive details.

### Uptime monitoring

- [ ] Public frontend is monitored.
- [ ] Public backend API is monitored.
- [ ] Database health is monitored.
- [ ] Worker processing is monitored.
- [ ] Scheduled task execution is monitored.
- [ ] Important external dependencies are monitored.
- [ ] Probe intervals are documented.
- [ ] Probe timeouts and retries are configured.

### Deployment and recovery

- [ ] Deployment readiness checks are configured.
- [ ] Smoke tests are available.
- [ ] Graceful shutdown is implemented.
- [ ] Failed deployment recovery is documented.
- [ ] Recovery verification is defined.
- [ ] Uptime alerts have owners and runbooks.

### Reporting

- [ ] Availability measurement rules are documented.
- [ ] Downtime periods are recorded.
- [ ] Maintenance periods are identified.
- [ ] Availability reports are reviewed.
- [ ] SLOs are compared with measured results.

## 25. Related documentation

- [Monitoring overview](README.md)
- [Monitoring architecture](monitoring-architecture.md)
- [Application monitoring](application-monitoring.md)
- [Infrastructure monitoring](infrastructure-monitoring.md)
- [Database monitoring](database-monitoring.md)
- [API monitoring](api-monitoring.md)
- [Background task monitoring](background-task-monitoring.md)
- [Metrics and dashboards](metrics-and-dashboards.md)
- [Alerting strategy](alerting-strategy.md)
- [Distributed tracing](distributed-tracing.md)
- [Logging strategy](logging-strategy.md)
- [Monitoring checklist](monitoring-checklist.md)
- [CI/CD pipeline](../devops/ci-cd-pipeline.md)
- [Backend deployment](../devops/backend-deployment.md)
- [Disaster recovery](../devops/disaster-recovery.md)
- [Security architecture](../security/security-architecture.md)

---

**Document status:** Initial technical specification.

**Important:** Health endpoint paths, probe intervals, uptime targets, and alert thresholds are proposed conventions. Final implementation should reflect the selected infrastructure, deployment platform, service dependencies, and operational requirements.