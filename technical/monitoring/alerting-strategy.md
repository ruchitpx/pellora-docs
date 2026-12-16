# Alerting Strategy

## 1. Purpose

This document defines how Pellora detects, prioritizes, routes, and manages operational alerts.

Alerting helps the engineering and operations teams identify problems that require attention before they significantly affect customers, providers, or business operations.

The alerting strategy should:

- Detect service failures and degradation.
- Identify issues affecting important booking workflows.
- Notify the appropriate responsible people.
- Reduce unnecessary and repetitive notifications.
- Provide enough context to investigate incidents.
- Support timely recovery and post-incident improvement.

Alerts should be actionable. A notification that does not require investigation or action should generally be treated as dashboard information rather than an alert.

## 2. Alerting principles

Pellora should follow these principles:

1. **Actionable alerts:** Every alert should indicate a condition that requires attention.
2. **User impact first:** Prioritize problems affecting customers, providers, and bookings.
3. **Severity-based response:** Assign severity according to impact and urgency.
4. **Meaningful thresholds:** Use measured production behavior to establish thresholds.
5. **Low noise:** Avoid duplicate, excessively sensitive, or frequently recurring alerts.
6. **Clear ownership:** Every critical alert should have a responsible team or owner.
7. **Useful context:** Include the affected component, environment, time, and relevant dashboard.
8. **Secure notifications:** Never include credentials, tokens, or unnecessary personal information.
9. **Continuous improvement:** Review alerts after incidents and adjust ineffective rules.

## 3. Alerting architecture

The alerting system should integrate with Pellora's observability architecture.

```mermaid
flowchart TD
    A["Angular / Flutter / Django"] --> M["Metrics"]
    B["PostgreSQL / Workers"] --> M
    C["Infrastructure / Integrations"] --> M

    M --> E["Alert Evaluation"]
    L["Logs and Traces"] --> I["Incident Investigation"]
    E --> R["Alert Routing"]
    R --> N["Notification Channels"]
    N --> O["Engineering / Operations Team"]

    O --> I
    I --> F["Incident Resolution"]
    F --> D["Post-Incident Review"]
```

The implementation may use a monitoring platform, alert evaluation engine, notification service, and incident management workflow.

The specific vendors and hosting arrangements have not been selected.

## 4. What should generate alerts?

Alerts should be created for conditions that indicate meaningful operational risk.

### 4.1 Availability problems

Examples:

- Backend API is unavailable.
- Database cannot accept connections.
- Frontend application cannot be served.
- Critical background workers are unavailable.
- Required infrastructure health checks fail.
- An important external dependency becomes unavailable.

### 4.2 Performance degradation

Examples:

- API response times exceed agreed thresholds.
- Database queries become unusually slow.
- Booking creation latency increases significantly.
- Background task queues accumulate.
- Mobile or frontend performance degrades after a release.

### 4.3 Error rate increases

Examples:

- HTTP 5xx responses increase.
- Booking creation failures increase unexpectedly.
- Authentication service errors increase.
- Database connection failures occur.
- External integration requests repeatedly fail.

### 4.4 Business workflow problems

Examples:

- Booking confirmation processing stops.
- Booking state transitions fail unexpectedly.
- Notification processing is delayed.
- Availability calculations return unexpected errors.
- Booking conflict handling produces unexpected database failures.

### 4.5 Security-related events

Examples:

- Repeated authentication failures indicate possible abuse.
- Rate limits are repeatedly exceeded.
- Suspicious administrative activity is detected.
- Unauthorized access attempts increase.
- Security monitoring detects a high-risk vulnerability or exposure.

Security alerts should be routed according to the security incident response process.

## 5. Severity levels

Pellora should use a consistent severity model.

| Severity | Meaning | Expected response |
|---|---|---|
| SEV-1 Critical | Major outage, security emergency, or severe business disruption | Immediate response |
| SEV-2 High | Significant degradation affecting important workflows | Urgent investigation |
| SEV-3 Medium | Limited impact or partially degraded functionality | Planned timely investigation |
| SEV-4 Low | Informational or minor operational issue | Review during routine operations |

Severity should be based on:

- Number of affected users.
- Business impact.
- Duration.
- Availability of workarounds.
- Data integrity risk.
- Security implications.
- Whether a critical workflow is blocked.

A security incident may require high severity even when the immediate number of affected users is unknown.

## 6. Alert classification

Alerts should be grouped by operational domain.

| Category | Examples |
|---|---|
| Application | Backend exceptions, application process failures |
| API | High error rate, elevated latency |
| Database | Connection exhaustion, deadlocks, storage pressure |
| Infrastructure | CPU, memory, disk, network problems |
| Booking | Booking creation or confirmation failures |
| Background processing | Queue backlog, worker failures |
| Notifications | Email or push processing failures |
| External integrations | Provider outages, repeated timeouts |
| Frontend | JavaScript errors, unavailable assets |
| Mobile | Crash rate increase, API failures |
| Security | Suspicious authentication activity, unauthorized access |

Classification helps route alerts to the right owner and identify recurring problem areas.

## 7. Alert rules

Alert rules should define a measurable condition and the required response.

Each alert definition should include:

- Unique alert name.
- Description.
- Component.
- Environment.
- Severity.
- Evaluation condition.
- Evaluation window.
- Required duration before firing.
- Notification destination.
- Responsible owner.
- Dashboard or investigation reference.
- Recovery condition.

### 7.1 Example alert definition

The following is an illustrative configuration format:

```yaml
name: backend-api-high-error-rate
description: Backend API server error rate is elevated
component: backend-api
environment: production
severity: SEV-2

condition:
  metric: http_5xx_error_rate
  operator: greater_than
  threshold: 5
  unit: percent

evaluation:
  window: 5m
  for: 3m

routing:
  team: backend-operations

references:
  dashboard: backend-overview
  runbook: backend-api-errors
```

This example is conceptual and does not represent a specific monitoring platform's configuration syntax.

The threshold should be validated against actual production traffic.

## 8. Recommended alert categories and initial rules

The following rules are starting points for production planning. They must be calibrated using actual traffic, service capacity, and business expectations.

### 8.1 Backend API alerts

| Alert | Example condition | Suggested severity |
|---|---|---|
| API unavailable | Health checks fail repeatedly | SEV-1 |
| High 5xx rate | 5xx rate exceeds an agreed threshold | SEV-2 |
| High API latency | p95 latency exceeds target for a sustained period | SEV-2 |
| Request timeout increase | Timeout rate rises unexpectedly | SEV-2 |
| Unexpected traffic drop | Request volume drops significantly during expected activity | SEV-3 |

Traffic drops should be interpreted carefully because they may reflect normal demand changes.

### 8.2 Database alerts

| Alert | Example condition | Suggested severity |
|---|---|---|
| Database unavailable | Database health check fails | SEV-1 |
| Connection exhaustion | Connections approach configured capacity | SEV-2 |
| High query latency | Query duration exceeds baseline | SEV-2 |
| Deadlock increase | Deadlocks occur more frequently than expected | SEV-3 |
| Storage pressure | Available storage approaches a critical limit | SEV-2 |
| Backup failure | Required backup does not complete successfully | SEV-2 |

Database alerts should include the affected environment and database instance reference, without exposing credentials.

### 8.3 Booking workflow alerts

| Alert | Example condition | Suggested severity |
|---|---|---|
| Booking creation failures | Valid booking operations fail above the agreed rate | SEV-1 or SEV-2 |
| Confirmation processing failure | Confirmation workflow stops or repeatedly fails | SEV-2 |
| Unexpected state transition failures | Invalid or failed transitions increase | SEV-2 |
| Availability calculation errors | Availability requests fail unexpectedly | SEV-2 |
| Booking conflict anomaly | Unexpected database conflict errors increase | SEV-3 |

Expected booking conflicts should not be treated as infrastructure failures.

The backend must remain the source of truth for booking state and availability.

### 8.4 Background task alerts

| Alert | Example condition | Suggested severity |
|---|---|---|
| Worker unavailable | Required worker pool stops processing | SEV-2 |
| Queue backlog | Queue depth exceeds an agreed limit | SEV-2 |
| Old queued tasks | Oldest task age exceeds the processing target | SEV-2 |
| Repeated task failures | Failure rate exceeds the baseline | SEV-3 |
| Scheduled task missed | Critical scheduled operation does not execute | SEV-2 |

Queue depth and task age should be evaluated together.

### 8.5 Notification alerts

| Alert | Example condition | Suggested severity |
|---|---|---|
| Notification processing stopped | Required notification tasks are not processed | SEV-2 |
| Email provider failure | Repeated provider errors | SEV-3 |
| Push notification failure | FCM request failures increase | SEV-3 |
| Notification backlog | Pending notifications exceed expected delay | SEV-3 |

A provider accepting a notification request does not prove successful delivery to the recipient.

### 8.6 Infrastructure alerts

| Alert | Example condition | Suggested severity |
|---|---|---|
| CPU saturation | CPU remains near capacity | SEV-2 |
| Memory pressure | Memory usage remains critically high | SEV-2 |
| Disk pressure | Free disk space approaches a critical limit | SEV-2 |
| Network failure | Important network connectivity is lost | SEV-1 or SEV-2 |
| Container restart loop | Critical service repeatedly restarts | SEV-2 |
| TLS certificate expiry | Certificate approaches its renewal deadline | SEV-3 |

Thresholds should account for workload patterns and available scaling capacity.

### 8.7 Security alerts

| Alert | Example condition | Suggested severity |
|---|---|---|
| Suspicious login activity | Unusual repeated authentication failures | SEV-3 |
| Privileged account anomaly | Unexpected administrative activity | SEV-2 or SEV-1 |
| Credential exposure | Secret or credential is exposed | SEV-1 |
| Unauthorized access pattern | Evidence of unauthorized access | SEV-1 or SEV-2 |
| Critical vulnerability | High-risk exploitable vulnerability identified | SEV-2 or SEV-1 |

Security alerts must follow the incident response and vulnerability management procedures.

## 9. Alert evaluation and noise reduction

Alert rules should avoid triggering on temporary or harmless fluctuations.

Recommended techniques:

### 9.1 Evaluation windows

Use an evaluation window to determine whether a condition is sustained.

For example, a short increase in API latency may not require an alert if performance returns to normal quickly.

### 9.2 Minimum duration

Require a condition to remain active for a defined period before firing.

This helps avoid alerts caused by short-lived spikes.

### 9.3 Hysteresis

Use different thresholds for firing and recovery where appropriate.

For example:

- Fire when CPU utilization remains above 90%.
- Recover when utilization drops below 80%.

This prevents repeated notifications when a metric fluctuates around a single threshold.

These values are illustrative and should be tuned for the production environment.

### 9.4 Deduplication

Group repeated alerts describing the same underlying problem.

For example, one database outage may cause multiple API endpoints to fail. The alerting system should avoid sending a separate urgent notification for every affected endpoint when one root-cause alert is sufficient.

### 9.5 Alert inhibition

Suppress dependent alerts when a higher-level failure already explains them.

For example, if the database is unavailable, secondary alerts for database-dependent API failures may be grouped or suppressed.

Do not suppress alerts that provide independent evidence of additional impact.

### 9.6 Maintenance windows

Planned maintenance may temporarily suppress selected alerts.

Maintenance windows should:

- Have an approved owner.
- Include a defined start and end.
- Identify affected services.
- Preserve security and safety-critical alerts.
- Be reviewed after completion.

## 10. Alert routing

Alerts should be routed according to component, severity, and ownership.

| Alert category | Primary owner |
|---|---|
| Backend API | Backend engineering |
| PostgreSQL | Database or backend operations |
| Angular frontend | Frontend engineering |
| Flutter mobile | Mobile engineering |
| Infrastructure | Platform or operations |
| Background tasks | Backend or platform operations |
| External integrations | Integration owner |
| Security | Security or designated incident owner |

For a small initial team, one person may own multiple categories. Ownership should still be explicitly documented.

### 10.1 Routing requirements

Every actionable alert should include:

- Alert name.
- Severity.
- Environment.
- Affected component.
- Detection time.
- Summary of the condition.
- Current metric value.
- Relevant threshold.
- Dashboard reference.
- Runbook reference.
- Assigned owner or team.

## 11. Notification channels

Possible notification channels include:

- Email.
- Team messaging platform.
- Incident management platform.
- On-call notification service.
- Dashboard notifications.

The actual channels have not yet been selected.

Suggested usage:

| Severity | Notification approach |
|---|---|
| SEV-1 | Immediate notification through an urgent channel |
| SEV-2 | Prompt notification to the responsible team |
| SEV-3 | Team notification or operational queue |
| SEV-4 | Dashboard or routine summary |

Critical alerts should not depend exclusively on a single notification channel.

## 12. Alert lifecycle

An alert should follow a defined lifecycle.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Pending: Condition detected
    Pending --> Firing: Condition persists
    Pending --> Normal: Condition clears
    Firing --> Acknowledged: Owner accepts
    Acknowledged --> Resolved: Issue fixed
    Firing --> Resolved: Condition clears
    Resolved --> [*]
```

### 12.1 Normal

The monitored condition is within acceptable limits.

### 12.2 Pending

The condition has been detected but has not yet met the firing duration.

### 12.3 Firing

The alert condition has been met and notifications are sent.

### 12.4 Acknowledged

A responsible person has accepted ownership and started investigation.

### 12.5 Resolved

The underlying condition has recovered or the incident has been addressed.

Alert resolution should not automatically imply that the incident review is complete.

## 13. On-call and escalation policy

Critical production alerts should have an escalation process.

A suggested initial approach:

1. Notify the primary responsible person.
2. If the alert is not acknowledged within the agreed response window, notify the secondary contact.
3. Escalate unresolved critical incidents to the designated technical or business owner.
4. Continue incident communication until the issue is stabilized.

Response windows should be agreed by the team based on its operational capacity.

Do not establish an on-call commitment that the team cannot reliably support.

### 13.1 Escalation information

The escalation policy should document:

- Primary contact.
- Secondary contact.
- Technical incident owner.
- Business escalation contact.
- Escalation timing.
- Contact methods.
- Availability expectations.

## 14. Runbooks

Important alerts should link to a runbook.

A runbook should contain:

1. Alert description.
2. Potential causes.
3. User impact.
4. Relevant dashboards.
5. Relevant logs and traces.
6. Diagnostic steps.
7. Safe mitigation steps.
8. Escalation instructions.
9. Recovery verification.
10. Follow-up actions.

Example runbook topics:

```text
runbooks/
├── backend-api-unavailable.md
├── backend-high-error-rate.md
├── database-unavailable.md
├── database-connection-exhaustion.md
├── booking-creation-failures.md
├── background-queue-backlog.md
├── notification-processing-failures.md
├── frontend-unavailable.md
├── mobile-crash-spike.md
└── external-integration-failure.md
```

Runbooks should be maintained alongside technical documentation and updated when application architecture changes.

## 15. Booking-specific alerting

Booking functionality is central to Pellora and requires dedicated operational attention.

### 15.1 Booking creation

Monitor:

- Valid booking attempts.
- Successful booking creation.
- Failed booking creation.
- Request latency.
- Database transaction failures.
- Availability conflict outcomes.

An increase in expected availability conflicts does not necessarily indicate a platform failure.

### 15.2 Booking confirmation

Monitor:

- Confirmation attempts.
- Successful confirmations.
- Failed state transitions.
- Delayed confirmation processing.
- Related notification processing.

### 15.3 Booking cancellation

Monitor:

- Cancellation requests.
- Successful cancellations.
- Failed cancellation operations.
- Unexpected state transition errors.

### 15.4 Booking consistency

Monitor for unexpected conditions such as:

- Invalid status transitions.
- Duplicate processing of the same operation.
- Overlapping active bookings that should be prevented by database constraints.
- Booking records inconsistent with associated operational data.

Potential data-integrity incidents should receive appropriate severity even if request error rates appear normal.

## 16. Security and privacy

Alerting data must follow Pellora's security requirements.

Do not include:

- Passwords.
- Access tokens.
- Refresh tokens.
- API keys.
- Payment credentials.
- Full authentication headers.
- Unnecessary customer or provider personal information.

Use safe identifiers and references when investigation requires correlation.

Alert access should be restricted to authorized personnel.

Security-sensitive alerts should not be sent through public or unapproved communication channels.

## 17. Alert testing

Alert rules should be tested before relying on them in production.

Testing should include:

- Simulated service unavailability.
- Elevated API error rates.
- Database connection pressure in a controlled environment.
- Background task failures.
- Queue backlog conditions.
- External integration failures.
- Alert notification delivery.
- Deduplication behavior.
- Recovery notifications.
- Escalation behavior.

Testing must not intentionally disrupt production services without an approved exercise and recovery plan.

## 18. Alert review and maintenance

Alert rules should be reviewed regularly.

Review questions:

- Does this alert represent a real operational problem?
- Is the severity appropriate?
- Is the threshold based on observed behavior?
- Does the alert have a clear owner?
- Does it include enough diagnostic information?
- Is the notification delivered through the correct channel?
- Does it duplicate another alert?
- Does the runbook still match the implementation?
- Does the alert fire during expected maintenance?
- Can the team respond within the expected timeframe?

Repeated false positives should lead to rule refinement.

Repeated incidents without alerts should lead to additional monitoring coverage.

## 19. Implementation phases

### Phase 1: Essential production alerts

Implement alerts for:

- Backend API availability.
- Database availability.
- Critical API error rates.
- Infrastructure resource exhaustion.
- Backup failures.
- Critical background worker failures.

### Phase 2: Booking and integration alerts

Add alerts for:

- Booking creation failures.
- Booking confirmation failures.
- Unexpected booking state transition errors.
- Background notification delays.
- External integration failures.

### Phase 3: Client-side alerts

Add alerts for:

- Angular application errors.
- Frontend performance degradation.
- Flutter crash spikes.
- Mobile API failure increases.
- Release-specific regressions.

### Phase 4: Advanced reliability alerting

Introduce:

- SLO-based alerts.
- Error budget alerts.
- Anomaly detection where useful.
- Alert dependency grouping.
- Automated escalation.
- Periodic alert effectiveness reviews.

## 20. Operational checklist

### Alert definitions

- [ ] Critical services have availability alerts.
- [ ] API error rates are monitored.
- [ ] API latency alerts are defined.
- [ ] Database health alerts are defined.
- [ ] Infrastructure capacity alerts are defined.
- [ ] Background task alerts are defined.
- [ ] Booking workflow alerts are defined.
- [ ] External integration alerts are defined.
- [ ] Security alerts are defined.
- [ ] Alert severity is documented.

### Routing and response

- [ ] Every critical alert has an owner.
- [ ] Notification channels are configured.
- [ ] Escalation contacts are documented.
- [ ] Alert acknowledgment is supported.
- [ ] Resolution behavior is defined.
- [ ] Critical alerts include investigation context.

### Noise reduction

- [ ] Evaluation windows are configured.
- [ ] Minimum firing durations are defined.
- [ ] Deduplication is enabled where appropriate.
- [ ] Dependent alerts are grouped or inhibited safely.
- [ ] Maintenance windows are documented.
- [ ] False positives are reviewed.

### Operational readiness

- [ ] Critical alerts have runbooks.
- [ ] Alert delivery is tested.
- [ ] Escalation is tested.
- [ ] Recovery notifications are tested.
- [ ] Alert rules are reviewed periodically.
- [ ] Security and privacy requirements are followed.

## 21. Related documentation

- [Monitoring overview](README.md)
- [Monitoring architecture](monitoring-architecture.md)
- [Application monitoring](application-monitoring.md)
- [Infrastructure monitoring](infrastructure-monitoring.md)
- [Database monitoring](database-monitoring.md)
- [API monitoring](api-monitoring.md)
- [Background task monitoring](background-task-monitoring.md)
- [External integration monitoring](external-integration-monitoring.md)
- [Metrics and dashboards](metrics-and-dashboards.md)
- [Logging strategy](logging-strategy.md)
- [Distributed tracing](distributed-tracing.md)
- [Uptime and health checks](uptime-and-health-checks.md)
- [Monitoring checklist](monitoring-checklist.md)
- [Security incident response](../security/incident-response.md)
- [Disaster recovery](../devops/disaster-recovery.md)

---

**Document status:** Initial technical specification.

**Important:** Alert thresholds, severity assignments, notification channels, escalation windows, and on-call arrangements are proposed standards. Final values should be established according to production behavior, team capacity, and business impact.