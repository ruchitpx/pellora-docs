# Metrics and Dashboards

## 1. Purpose

This document defines how Pellora collects, organizes, visualizes, and interprets operational and business metrics.

Metrics and dashboards help the team understand:

- Whether Pellora services are available and healthy.
- Whether APIs and user-facing applications perform reliably.
- Whether database and background processing capacity is sufficient.
- Whether booking workflows are functioning correctly.
- Whether external integrations are operating as expected.
- Whether recent releases introduce performance or reliability regressions.

The monitoring approach should remain provider-independent until an observability platform is selected.

## 2. Monitoring scope

Metrics should cover the complete Pellora architecture.

| Component | Important measurements |
|---|---|
| Angular frontend | Page performance, JavaScript errors, API failures |
| Flutter mobile | Crashes, startup time, screen performance |
| Django backend | Request volume, latency, errors, resource usage |
| PostgreSQL | Connections, query performance, locks, storage |
| Background workers | Queue depth, execution time, failures |
| External integrations | Availability, latency, failures, retries |
| Infrastructure | CPU, memory, disk, network |
| Business workflows | Booking creation, confirmation, cancellation |

Metrics should help identify both technical problems and failures in important customer journeys.

## 3. Metric categories

### 3.1 Availability metrics

Availability metrics indicate whether a service is reachable and capable of performing its intended function.

Examples:

- Backend API availability.
- Database availability.
- Frontend availability.
- Background worker availability.
- External integration availability.
- Health-check success rate.

Availability should be measured using meaningful health checks rather than relying only on whether a process is running.

### 3.2 Performance metrics

Performance metrics describe how quickly the system responds.

Examples:

- API response time.
- Database query duration.
- Frontend page-load performance.
- Mobile application startup time.
- Background task execution time.
- External API response time.

Latency should be measured using percentiles where possible:

- p50: Median response time.
- p90: Response time below which 90% of requests complete.
- p95: Response time below which 95% of requests complete.
- p99: Response time below which 99% of requests complete.

Percentiles reveal slow requests that averages can hide.

### 3.3 Reliability metrics

Reliability metrics indicate whether operations complete successfully.

Examples:

- HTTP 5xx error rate.
- Failed booking creation attempts.
- Failed background tasks.
- Notification delivery failures.
- Database connection failures.
- External integration errors.

Failures should be classified by component and operation to support investigation.

### 3.4 Resource utilization metrics

Resource metrics help identify capacity constraints.

Examples:

- CPU utilization.
- Memory utilization.
- Disk usage.
- Network traffic.
- Database connection utilization.
- Database storage growth.
- Worker utilization.
- Queue depth.

Resource utilization should be interpreted alongside service performance and error rates.

### 3.5 Business metrics

Business metrics describe important product activity.

Examples:

- Booking requests created.
- Bookings confirmed.
- Bookings completed.
- Bookings cancelled.
- Bookings marked as no-show.
- Booking confirmation rate.
- Booking cancellation rate.
- Availability search volume.
- Notification attempts and outcomes.

Business metrics should be aggregated and designed to avoid exposing customer or provider personal information.

## 4. Metric naming and conventions

Metrics should use consistent naming conventions.

Recommended practices:

- Use descriptive names.
- Include the component or subsystem where useful.
- Use consistent units.
- Document what each metric measures.
- Define whether a metric is a counter, gauge, or histogram.
- Avoid names that depend on a specific deployment environment.
- Keep labels consistent across services.

Common metric types:

| Type | Purpose | Example |
|---|---|---|
| Counter | Tracks cumulative events | Total API requests |
| Gauge | Tracks a value that can increase or decrease | Active database connections |
| Histogram | Tracks distributions | API request duration |

Example metric names:

```text
pellora_api_requests_total
pellora_api_request_duration_seconds
pellora_booking_requests_total
pellora_booking_failures_total
pellora_notification_attempts_total
pellora_worker_queue_depth
pellora_database_connections_active
```

These are naming examples, not requirements for a particular monitoring product.

## 5. Backend metrics

The Django backend is the central application service and should expose meaningful operational metrics.

### 5.1 HTTP request metrics

Track:

- Total requests.
- Requests per endpoint or route group.
- Requests by HTTP method.
- Requests by response status.
- Request duration.
- 4xx and 5xx error rates.
- Request timeouts.

Avoid using raw user IDs, booking IDs, email addresses, or other high-cardinality values as metric labels.

### 5.2 Authentication metrics

Track:

- Successful login attempts.
- Failed login attempts.
- Token refresh failures.
- Authentication failures.
- Permission-denied responses.
- Rate-limit events.

Metrics should not contain passwords, access tokens, refresh tokens, or other credentials.

### 5.3 Booking metrics

Track important booking operations:

- Booking creation attempts.
- Successful booking creation.
- Booking confirmation.
- Booking cancellation.
- Booking completion.
- No-show transitions.
- Availability conflicts.
- Booking validation failures.

Group metrics by safe dimensions where useful, such as operation type and application version.

Booking status metrics should use the canonical statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

A metric should distinguish between an operation being attempted and the corresponding state transition succeeding.

## 6. Database metrics

PostgreSQL monitoring should include:

| Metric | Purpose |
|---|---|
| Active connections | Understand current connection usage |
| Maximum connections | Identify connection capacity |
| Query duration | Detect slow queries |
| Lock waits | Identify contention |
| Deadlocks | Detect conflicting transactions |
| Transaction rate | Understand database workload |
| Cache hit ratio | Assess database cache effectiveness |
| Table size | Track data growth |
| Index size | Understand index storage |
| Disk utilization | Detect storage pressure |
| Replication lag | Monitor replicas if configured |
| Backup status | Verify recovery readiness |

Database metrics should be reviewed alongside API latency and application errors.

### 6.1 Booking concurrency metrics

Pellora must protect against overlapping active bookings for the same staff member.

Monitor:

- Booking conflict attempts.
- Database constraint violations associated with booking conflicts.
- Transaction failures.
- Lock wait duration.
- Booking creation latency.

A conflict is not automatically an application failure. Expected scheduling conflicts should be distinguished from unexpected database errors.

## 7. Frontend metrics

Angular frontend metrics should help identify problems affecting customer and provider experiences.

Track:

- Initial page-load duration.
- Largest Contentful Paint (LCP).
- Interaction to Next Paint (INP).
- Cumulative Layout Shift (CLS).
- JavaScript errors.
- Failed API requests.
- Route navigation duration.
- Asset loading failures.
- Browser compatibility errors.

Core Web Vitals should be interpreted using real-user measurements where practical.

Avoid collecting form contents, authentication credentials, or sensitive booking information as telemetry.

## 8. Mobile metrics

Flutter mobile monitoring should cover application stability and user experience.

Track:

- Application crash rate.
- Application startup duration.
- Screen rendering duration.
- API request duration.
- API request failure rate.
- Network connectivity errors.
- Notification registration failures.
- Push notification handling failures.
- Application version distribution.
- Supported operating system versions.

Mobile metrics should be grouped by application version and platform where useful.

Device identifiers should not be exposed as unrestricted metric labels.

## 9. Background task metrics

Background processing should expose metrics that make delayed or failed work visible.

Track:

- Queue depth.
- Oldest queued task age.
- Task execution duration.
- Task success count.
- Task failure count.
- Retry count.
- Permanently failed task count.
- Worker availability.
- Scheduled task execution status.

Important Pellora background operations may include:

- Booking-related notifications.
- Email delivery.
- Reminder processing.
- Scheduled cleanup.
- Data export and import jobs.

Queue depth alone is insufficient. A small queue containing tasks that have been waiting too long can still indicate a serious problem.

## 10. External integration metrics

Monitor external services independently.

| Integration | Suggested metrics |
|---|---|
| Email provider | Request count, failures, delivery events where available |
| Firebase Cloud Messaging | Send attempts, errors, invalid token responses |
| WhatsApp click-to-chat | Link generation and related application errors |
| File storage | Upload failures, download failures, latency |
| Maps integration | API errors and latency when introduced |
| Payment gateway | Transaction outcomes and webhook processing when introduced |

The monitoring system should distinguish between:

- Request accepted by an external provider.
- Message or operation successfully delivered.
- Delivery status unknown.
- Permanent failure.
- Temporary failure eligible for retry.

Do not report a notification as delivered merely because a provider accepted the request.

## 11. Dashboard design principles

Dashboards should make important information easy to understand.

Recommended principles:

1. Keep each dashboard focused on a specific audience or operational concern.
2. Display the most important metrics first.
3. Include time ranges and units.
4. Show trends rather than isolated values.
5. Include error rates and request volumes together.
6. Use consistent terminology.
7. Provide links or references to relevant logs and traces.
8. Avoid unnecessary personal information.
9. Avoid excessive numbers of charts.
10. Ensure dashboard queries do not create significant production load.

Dashboards should support investigation, not replace logs, traces, or incident procedures.

## 12. Recommended dashboards

### 12.1 Platform overview dashboard

Purpose: Provide a high-level view of Pellora's operational health.

Suggested panels:

- Overall service availability.
- Backend API request rate.
- API p95 latency.
- API error rate.
- Database availability.
- Active database connections.
- Background queue depth.
- Worker availability.
- External integration health.
- Recent deployment markers.

This should be the primary dashboard for routine operational reviews.

### 12.2 Backend dashboard

Purpose: Understand Django backend performance and reliability.

Suggested panels:

- Requests per second.
- Request latency by percentile.
- HTTP status distribution.
- 4xx and 5xx error rates.
- Slow endpoint groups.
- Authentication failures.
- Permission-denied responses.
- Booking operation success and failure rates.
- Worker-related API delays.
- Application CPU and memory usage.

### 12.3 Database dashboard

Purpose: Monitor PostgreSQL health and performance.

Suggested panels:

- Database availability.
- Active and idle connections.
- Connection utilization.
- Query duration.
- Slow query count.
- Lock waits.
- Deadlocks.
- Transaction rate.
- Storage utilization.
- Table and index growth.
- Backup completion status.
- Replication lag, if applicable.

### 12.4 Booking operations dashboard

Purpose: Understand the health of the primary Pellora booking workflow.

Suggested panels:

- Booking creation attempts.
- Successful booking creation.
- Booking creation failures.
- Confirmation operations.
- Cancellation operations.
- Completion operations.
- No-show transitions.
- Availability conflict rate.
- Booking API latency.
- Booking-related notification failures.

Booking counts should be interpreted with business context. A sudden reduction in bookings may reflect lower demand, a technical issue, or a combination of both.

### 12.5 Frontend dashboard

Purpose: Monitor Angular application experience.

Suggested panels:

- Page-load performance.
- LCP, INP, and CLS distributions.
- JavaScript error rate.
- Failed API request rate.
- Route navigation duration.
- Asset loading failures.
- Browser and application version distribution.

### 12.6 Mobile dashboard

Purpose: Monitor Flutter application reliability.

Suggested panels:

- Crash-free session rate.
- Crash count.
- Startup duration.
- Screen performance.
- API failure rate.
- Network error rate.
- Push notification registration failures.
- Application version distribution.
- Platform and operating system distribution.

### 12.7 Background processing dashboard

Purpose: Detect delayed or failed asynchronous operations.

Suggested panels:

- Queue depth.
- Oldest task age.
- Task execution duration.
- Task success rate.
- Task failure rate.
- Retry count.
- Permanently failed tasks.
- Worker availability.
- Scheduled task execution status.

### 12.8 External integrations dashboard

Purpose: Monitor dependencies outside Pellora.

Suggested panels:

- Integration availability.
- Request volume.
- Response latency.
- Error rate.
- Timeout count.
- Retry count.
- Provider-specific delivery outcomes where available.
- Last successful operation.

## 13. Service-level indicators

Service-level indicators (SLIs) measure the actual reliability or performance experienced by users.

Possible Pellora SLIs include:

| SLI | Measurement |
|---|---|
| API availability | Successful eligible requests divided by total eligible requests |
| API latency | Percentage of eligible requests completing within a defined threshold |
| Booking success | Valid booking operations completed successfully |
| Notification processing | Eligible notification tasks processed successfully |
| Frontend performance | Percentage of page experiences meeting selected performance thresholds |
| Mobile stability | Crash-free sessions or users |

Each SLI needs a clear definition, measurement window, and exclusion policy.

For example, expected validation errors should not necessarily count as infrastructure failures.

## 14. Service-level objectives

Service-level objectives (SLOs) define internal reliability targets for Pellora services.

Illustrative initial targets:

| Service area | Example objective |
|---|---|
| Backend API availability | 99.5% monthly |
| API latency | 95% of eligible requests below an agreed threshold |
| Booking creation | 99% of valid attempts processed successfully |
| Background task processing | 95% of eligible tasks begin within an agreed time |
| Frontend performance | Improve Core Web Vitals over successive releases |
| Database availability | Meet the agreed production availability objective |

These values are starting points for discussion, not confirmed service guarantees.

SLOs should be finalized after observing actual production behavior and understanding business expectations.

## 15. Error budgets

An error budget represents the amount of unreliability permitted by an SLO over a defined period.

For example, if a service has a monthly availability objective of 99.5%, the remaining 0.5% represents its error budget.

The team can use error budgets to:

- Understand reliability trends.
- Prioritize reliability improvements.
- Evaluate release risk.
- Decide when to slow feature delivery.
- Identify services that need architectural improvements.

Error budgets should be based on agreed SLIs and SLOs rather than arbitrary dashboard values.

## 16. Metric labels and cardinality

Metric labels help group and filter measurements.

Useful low-cardinality labels may include:

- Environment.
- Application component.
- HTTP method.
- HTTP status class.
- API route template.
- Operation type.
- Application platform.
- Application release version.

Avoid labels containing:

- Customer email addresses.
- Phone numbers.
- User IDs.
- Booking IDs.
- Session IDs.
- Access tokens.
- Arbitrary request parameters.

High-cardinality labels can increase monitoring storage and processing costs significantly.

Use logs and traces for individual request investigation instead of adding unique identifiers to metric labels.

## 17. Dashboard access and security

Dashboards may expose operational details and should be protected.

Requirements:

- Require authentication.
- Apply role-based access.
- Restrict administrative dashboards.
- Avoid displaying secrets.
- Avoid exposing personal information.
- Review access periodically.
- Protect dashboard configuration.
- Separate production and non-production data where appropriate.
- Audit administrative access when supported.

Public dashboards should not expose internal infrastructure or application details.

## 18. Dashboard maintenance

Dashboards should evolve with the platform.

Maintenance activities:

- Review dashboard usefulness periodically.
- Remove obsolete panels.
- Update metrics when application behavior changes.
- Verify that queries return valid data.
- Review dashboard access.
- Check data retention and aggregation.
- Add deployment annotations.
- Validate dashboards during incident exercises.

Every important dashboard should have a clear owner or responsible team.

## 19. Implementation approach

### Phase 1: Establish essential metrics

- Collect backend request counts and latency.
- Collect backend error rates.
- Monitor PostgreSQL availability and connections.
- Monitor infrastructure resource utilization.
- Track background task failures.
- Create a platform overview dashboard.

### Phase 2: Add workflow metrics

- Instrument booking operations.
- Track booking state transitions.
- Monitor availability conflicts.
- Track notification processing.
- Add booking operations and background processing dashboards.

### Phase 3: Add client-side metrics

- Collect Angular performance measurements.
- Track frontend errors.
- Add Flutter crash and performance monitoring when mobile is introduced.
- Group metrics by release version.

### Phase 4: Establish SLOs

- Define measurable SLIs.
- Review production baselines.
- Agree on realistic SLO targets.
- Introduce error budget reporting.
- Connect SLO breaches to the alerting strategy.

### Phase 5: Improve operational visibility

- Correlate metrics with logs and traces.
- Add deployment annotations.
- Review dashboard performance.
- Refine metric labels.
- Automate recurring operational reports where appropriate.

## 20. Operational review process

Metrics and dashboards should support regular operational reviews.

Suggested review activities:

- Check platform availability.
- Review API latency and error trends.
- Review database health.
- Inspect background task delays.
- Check external integration failures.
- Review booking workflow metrics.
- Compare performance across releases.
- Identify capacity trends.
- Track unresolved reliability problems.

Operational reviews should produce actionable work items when recurring problems are identified.

## 21. Checklist

### Metrics

- [ ] Backend request metrics are available.
- [ ] API latency percentiles are tracked.
- [ ] Error rates are measured.
- [ ] PostgreSQL metrics are collected.
- [ ] Background task metrics are available.
- [ ] External integration metrics are collected.
- [ ] Booking workflow metrics are defined.
- [ ] Angular performance metrics are collected.
- [ ] Flutter metrics are included when mobile is introduced.
- [ ] Metric labels avoid sensitive and high-cardinality values.

### Dashboards

- [ ] Platform overview dashboard exists.
- [ ] Backend dashboard exists.
- [ ] Database dashboard exists.
- [ ] Booking operations dashboard exists.
- [ ] Frontend dashboard exists.
- [ ] Mobile dashboard exists when applicable.
- [ ] Background processing dashboard exists.
- [ ] External integrations dashboard exists.
- [ ] Dashboard access is restricted appropriately.
- [ ] Dashboard ownership is defined.

### Reliability objectives

- [ ] Important SLIs are defined.
- [ ] SLOs have measurable thresholds.
- [ ] Measurement windows are documented.
- [ ] Error budgets are understood.
- [ ] Objectives are reviewed against production behavior.

## 22. Related documentation

- [Monitoring overview](README.md)
- [Monitoring architecture](monitoring-architecture.md)
- [Application monitoring](application-monitoring.md)
- [Infrastructure monitoring](infrastructure-monitoring.md)
- [Database monitoring](database-monitoring.md)
- [API monitoring](api-monitoring.md)
- [Frontend monitoring](frontend-monitoring.md)
- [Mobile monitoring](mobile-monitoring.md)
- [Background task monitoring](background-task-monitoring.md)
- [External integration monitoring](external-integration-monitoring.md)
- [Logging strategy](logging-strategy.md)
- [Distributed tracing](distributed-tracing.md)
- [Alerting strategy](alerting-strategy.md)
- [Uptime and health checks](uptime-and-health-checks.md)
- [Monitoring checklist](monitoring-checklist.md)

---

**Document status:** Initial technical specification.

**Important:** Metric names, dashboard layouts, thresholds, and SLO values are proposed standards. Final implementation should reflect the selected monitoring platform, production traffic, operational requirements, and actual application behavior.