# Pellora: Background Task Monitoring

## 1. Introduction

This document defines the background task monitoring strategy for Pellora.

Pellora uses background processing for operations that should not block normal customer or provider API requests.

Examples include:

- Booking notifications.
- Email delivery.
- Push notification dispatch.
- Booking reminders.
- Scheduled maintenance.
- Data cleanup.
- Retry processing.
- Periodic operational tasks.

Background tasks are important because some application operations depend on successful asynchronous processing even after the original API request has completed.

Monitoring should ensure that background tasks are executed reliably, failures are detected, and delayed work can be recovered safely.

The specific background task queue and worker technology have not yet been finalized. The monitoring approach should remain compatible with the selected implementation.

---

## 2. Objectives

Background task monitoring should:

1. Monitor worker availability.
2. Track task execution.
3. Detect failed tasks.
4. Monitor queue depth.
5. Measure task execution duration.
6. Identify delayed tasks.
7. Monitor retry behavior.
8. Detect tasks that become stuck.
9. Track scheduled task execution.
10. Monitor notification processing.
11. Support safe recovery.
12. Prevent duplicate business operations.

---

## 3. Monitoring Scope

| Area | Monitoring Focus |
|---|---|
| Workers | Worker availability and health |
| Queues | Queue depth and waiting time |
| Execution | Task duration and throughput |
| Failures | Task exceptions and failed jobs |
| Retries | Retry count and retry success |
| Scheduling | Scheduled task execution |
| Notifications | Email and push processing |
| Booking events | Booking-related asynchronous work |
| Dead-letter handling | Permanently failed tasks |
| Resources | CPU, memory, and worker capacity |
| Dependencies | Database, broker, and external services |

---

## 4. Background Task Architecture

```mermaid
flowchart TB
    subgraph Application
        API["Django REST API"]
        SCHEDULER["Task Scheduler"]
    end

    subgraph Processing
        BROKER["Message Broker / Queue"]
        WORKERS["Background Workers"]
        RETRIES["Retry Mechanism"]
        FAILED["Failed Task Storage"]
    end

    subgraph Tasks
        EMAIL["Email Tasks"]
        PUSH["Push Notification Tasks"]
        REMINDER["Booking Reminder Tasks"]
        MAINTENANCE["Maintenance Tasks"]
    end

    subgraph Observability
        METRICS["Task Metrics"]
        LOGS["Task Logs"]
        ALERTS["Alerts"]
        DASH["Task Dashboard"]
    end

    API --> BROKER
    SCHEDULER --> BROKER
    BROKER --> WORKERS

    WORKERS --> EMAIL
    WORKERS --> PUSH
    WORKERS --> REMINDER
    WORKERS --> MAINTENANCE

    WORKERS --> RETRIES
    RETRIES --> BROKER
    WORKERS --> FAILED

    WORKERS --> METRICS
    WORKERS --> LOGS
    METRICS --> DASH
    LOGS --> DASH
    METRICS --> ALERTS
```

This diagram represents a logical architecture. The actual queue, broker, scheduler, retry mechanism, and failed-task storage depend on the background processing technology selected for Pellora.

---

## 5. Worker Availability Monitoring

Workers execute queued background tasks.

Monitor:

- Worker process availability.
- Worker heartbeat.
- Worker restart events.
- Worker count.
- Worker health.
- Worker resource usage.
- Worker connection to the queue.
- Worker connection to PostgreSQL.

### Worker Health

A healthy worker should:

- Be running.
- Be connected to the required queue or broker.
- Be able to receive work.
- Execute tasks successfully.
- Report failures.
- Release resources after task execution.

### Worker Failure Scenarios

Investigate:

- Worker process termination.
- Memory exhaustion.
- Broker connection failures.
- Database connection failures.
- Unexpected worker restarts.
- Worker starvation.
- Long-running task execution.

A worker process being active does not guarantee that it is processing tasks successfully.

---

## 6. Queue Monitoring

Queues store tasks waiting for execution.

Monitor:

- Queue depth.
- Pending task count.
- Queue waiting time.
- Oldest pending task age.
- Task throughput.
- Queue growth rate.
- Queue connection health.

### Queue Depth

Queue depth represents the number of tasks waiting to be processed.

A growing queue may indicate:

- Insufficient worker capacity.
- Slow task execution.
- External service failures.
- Worker crashes.
- Unexpected traffic increases.

### Queue Waiting Time

Queue waiting time measures the duration between task enqueueing and execution start.

It is often more useful than queue depth alone because different task types may have different processing requirements.

### Queue Separation

If Pellora introduces separate queues, monitor them independently.

Potential categories include:

- Notifications.
- Booking reminders.
- Maintenance.
- Data processing.

Queue separation should reflect actual operational needs rather than creating unnecessary infrastructure complexity.

---

## 7. Task Execution Monitoring

Each task execution should produce measurable operational information.

Monitor:

- Task name.
- Task identifier.
- Execution start time.
- Execution completion time.
- Execution duration.
- Execution result.
- Retry count.
- Failure category.
- Worker identifier.
- Environment.

### Task Lifecycle

A task may move through the following logical states:

```text
queued
  |
  v
running
  |
  +----> succeeded
  |
  +----> retry_pending
  |
  +----> failed
```

The actual task states depend on the selected queue implementation.

### Execution Metrics

Track:

- Tasks started.
- Tasks completed.
- Tasks failed.
- Tasks retried.
- Average execution duration.
- P95 execution duration.
- Tasks waiting for execution.
- Tasks currently running.

Use task categories rather than high-cardinality task identifiers in aggregate metrics.

---

## 8. Task Failure Monitoring

Task failures should be visible and actionable.

Monitor:

- Task exception count.
- Failure rate.
- Failure category.
- Repeated failures.
- Failed task age.
- Failure patterns by task type.
- Dependency-related failures.

### Failure Categories

Examples include:

- Database connection errors.
- Database transaction errors.
- External provider errors.
- Invalid task payloads.
- Missing referenced records.
- Authentication or authorization configuration errors.
- Timeout errors.
- Unexpected application exceptions.

### Failure Investigation

When a task fails:

1. Identify the task category.
2. Inspect its sanitized execution logs.
3. Check the exception category.
4. Review retry history.
5. Inspect required dependencies.
6. Determine whether the task is safe to retry.
7. Correct the underlying issue.
8. Retry or recover the task according to policy.
9. Verify the final outcome.

Do not expose sensitive task payloads in monitoring dashboards.

---

## 9. Retry Monitoring

Retries help recover from temporary failures.

Examples include:

- Temporary network failures.
- External notification provider outages.
- Database connection interruptions.
- Temporary service rate limits.

Monitor:

- Retry attempts.
- Retry success rate.
- Retry delay.
- Maximum retry count.
- Tasks awaiting retry.
- Tasks exceeding retry limits.

### Retry Strategy

Use controlled retry policies.

A typical strategy may include exponential backoff:

\[
d_n = \min(d_{\max}, d_0 \times 2^n)
\]

Where:

- \(d_n\) is the delay before retry attempt \(n\).
- \(d_0\) is the initial delay.
- \(d_{\max}\) is the maximum delay.

Add jitter where appropriate to avoid many tasks retrying simultaneously.

### Retry Safety

Not every task can be retried safely.

For example, a notification provider may have accepted a message even when the worker failed to receive the response.

A retry could create a duplicate notification.

Tasks should use idempotency mechanisms where necessary.

---

## 10. Booking-Related Background Tasks

Booking-related asynchronous processing is important to Pellora's customer and provider experience.

Potential operations include:

- Booking confirmation notifications.
- Booking cancellation notifications.
- Booking reminders.
- Provider booking alerts.
- Customer booking updates.
- Post-booking operational events.

### Booking Statuses

Pellora uses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Background tasks must respect the current backend booking state.

For example, a reminder task should not send an active appointment reminder if the booking has already been cancelled.

### Monitoring Requirements

Track:

- Booking event task creation.
- Booking notification task execution.
- Reminder scheduling.
- Reminder delivery attempts.
- Stale reminder tasks.
- Booking event processing failures.

### Booking Consistency

The booking transaction and notification task scheduling should be designed to avoid losing events when one operation succeeds and the other fails.

A transactional outbox pattern may be considered when reliable event publication is required.

The database remains the source of truth for booking state. Background tasks must not independently override booking status.

---

## 11. Notification Task Monitoring

Pellora may use asynchronous processing for:

- Email notifications.
- Push notifications.
- Booking reminders.
- Provider updates.

Monitor each notification channel separately.

### Email Tasks

Track:

- Email task creation.
- Queue waiting time.
- Provider submission success.
- Provider submission failures.
- Retry attempts.
- Permanent failures.

### Push Notification Tasks

Track:

- Push task creation.
- FCM submission attempts.
- Provider acceptance or rejection.
- Invalid token responses.
- Retry attempts.
- Failed delivery processing where observable.

### Important Distinction

A task completing successfully may mean that the external provider accepted the notification request.

It does not necessarily mean the message reached the recipient's device or was read.

Notification status definitions should distinguish:

- Queued.
- Processing.
- Submitted to provider.
- Provider accepted.
- Failed.
- Delivery confirmed, where supported.
- Opened, where supported and permitted.

---

## 12. Scheduled Task Monitoring

Scheduled tasks execute at predefined intervals or times.

Potential Pellora scheduled operations include:

- Booking reminders.
- Expired temporary data cleanup.
- Periodic maintenance.
- Operational summaries.
- Notification retry processing.
- Data consistency checks.

Monitor:

- Scheduler availability.
- Schedule registration.
- Expected execution time.
- Actual execution time.
- Execution success.
- Execution duration.
- Missed executions.
- Duplicate executions.

### Missed Schedule Detection

For every important scheduled task, define:

- Expected frequency.
- Acceptable execution delay.
- Maximum execution duration.
- Failure handling procedure.

Alert when an important scheduled task does not execute within its expected operational window.

### Timezone Handling

Store timestamps in UTC.

For customer-facing and provider-facing schedules, use the applicable business timezone.

Pellora's default business timezone is `Asia/Kolkata`.

Scheduled reminder execution should account for timezone conversion and daylight-saving rules where relevant to supported business locations.

---

## 13. Dead-Letter and Permanently Failed Tasks

Some tasks cannot succeed after the configured retry limit.

These tasks should be recorded for investigation rather than retried indefinitely.

Monitor:

- Permanently failed task count.
- Failed task age.
- Failure category.
- Task type.
- Retry history.
- Recovery status.

### Recovery Procedure

1. Identify the failed task.
2. Review its failure reason.
3. Confirm whether the underlying business event is still valid.
4. Correct the cause.
5. Verify that repeating the operation is safe.
6. Retry or recreate the task using the approved recovery procedure.
7. Confirm the expected outcome.
8. Record the recovery action.

Do not manually replay tasks without understanding their business effects.

---

## 14. Task Scheduling and Duplicate Prevention

Duplicate background execution can cause undesirable outcomes.

Examples include:

- Duplicate booking notifications.
- Duplicate reminder messages.
- Repeated maintenance operations.
- Duplicate data processing.

### Prevention Mechanisms

Use appropriate mechanisms such as:

- Idempotency keys.
- Unique event identifiers.
- Database uniqueness constraints.
- Task deduplication.
- Transactional outbox records.
- Safe retry policies.
- Distributed locks where justified.

### Monitoring

Track:

- Duplicate task detection.
- Repeated task execution.
- Idempotency conflicts.
- Duplicate notification attempts.
- Unexpected repeated scheduled runs.

Idempotency should be implemented at the business-operation level, not assumed from queue behavior.

---

## 15. External Dependency Monitoring

Background workers often depend on external systems.

Monitor:

- PostgreSQL.
- Message broker.
- Email provider.
- Firebase Cloud Messaging.
- File storage.
- External APIs.
- Network connectivity.

### Dependency Metrics

Track:

- Availability.
- Response time.
- Timeout count.
- Error rate.
- Retry count.
- Connection failures.
- Provider throttling responses.

When an external service becomes unavailable, tasks should follow controlled retry and failure policies.

A temporary provider outage should not cause uncontrolled queue growth or resource exhaustion.

---

## 16. Resource Monitoring

Background workers consume infrastructure resources.

Monitor:

- CPU usage.
- Memory usage.
- Worker process count.
- Process restarts.
- Open database connections.
- Broker connections.
- Disk usage.
- Network traffic.

### Resource Problems

Investigate:

- Memory leaks.
- Excessive worker concurrency.
- Tasks consuming too much CPU.
- Long-running operations.
- Excessive database connections.
- Large task payloads.
- Unbounded queue growth.

Worker concurrency should be configured according to task behavior and available database and infrastructure capacity.

---

## 17. Background Task Logging

Background task logs should provide sufficient information for investigation.

### Recommended Log Structure

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "INFO",
  "service": "pellora-back-worker",
  "environment": "production",
  "task_name": "send_booking_notification",
  "task_id": "example-task-id",
  "event": "task_completed",
  "duration_ms": 320,
  "attempt": 1,
  "result": "success"
}
```

This is an illustrative structure.

### Logging Requirements

- Use structured logs.
- Use UTC timestamps.
- Record task category.
- Record execution duration.
- Record retry attempts.
- Include safe correlation identifiers.
- Exclude credentials.
- Avoid logging full task payloads.
- Restrict access to production task logs.
- Apply appropriate retention policies.

### Correlation

Where possible, link task logs to:

- Original API request.
- Booking event.
- Notification record.
- Related trace identifier.

Use safe internal references and avoid exposing sensitive identifiers unnecessarily.

---

## 18. Background Task Metrics

Recommended metrics:

| Metric | Purpose |
|---|---|
| Worker availability | Monitor worker health |
| Active worker count | Monitor processing capacity |
| Queue depth | Measure pending work |
| Oldest task age | Identify delayed processing |
| Task throughput | Measure processing volume |
| Task execution duration | Identify slow tasks |
| Task failure rate | Measure reliability |
| Retry count | Identify temporary failures |
| Retry success rate | Measure recovery effectiveness |
| Permanently failed tasks | Track unrecoverable work |
| Scheduled task delay | Detect missed or late execution |
| Notification task failures | Monitor notification processing |
| Worker memory usage | Detect resource pressure |

Metrics should be separated by task category and environment.

Avoid using individual task IDs or customer IDs as metric labels.

---

## 19. Alerting Strategy

Suggested alerts:

| Alert | Trigger Condition |
|---|---|
| Worker unavailable | Required worker stops responding |
| Queue backlog | Pending task count exceeds expected capacity |
| Oldest task delayed | Task age exceeds its processing objective |
| Task failure spike | Failure rate increases unexpectedly |
| Retry spike | Retry activity rises significantly |
| Permanently failed task | Important task reaches its retry limit |
| Scheduler unavailable | Scheduled task system stops operating |
| Missed scheduled task | Expected task does not execute |
| Notification processing delay | Notification queue becomes delayed |
| External dependency failure | Provider or broker errors increase |
| Worker resource exhaustion | CPU or memory approaches unsafe levels |
| Duplicate processing anomaly | Repeated business events are detected |

Thresholds should be based on task priority, workload, and actual production behavior.

### Alert Priority

Critical alerts should be reserved for failures affecting essential operations.

Examples:

- All workers unavailable.
- Booking notification processing completely stopped.
- Critical reminder scheduling unavailable.
- Queue storage or broker unavailable.

Lower-priority alerts may include isolated task failures that are automatically recovered.

---

## 20. Background Task Dashboards

### Worker Overview

Display:

- Active workers.
- Worker availability.
- Worker restarts.
- CPU and memory usage.
- Queue connectivity.

### Queue Dashboard

Display:

- Queue depth.
- Oldest pending task.
- Queue waiting time.
- Task throughput.
- Queue growth trends.

### Task Execution Dashboard

Display:

- Tasks started.
- Tasks completed.
- Tasks failed.
- Task duration.
- Retry activity.
- Permanently failed tasks.

### Notification Dashboard

Display:

- Email processing.
- Push notification processing.
- Provider submission results.
- Retry activity.
- Failed notification tasks.

### Scheduler Dashboard

Display:

- Scheduled tasks.
- Last successful execution.
- Next expected execution.
- Missed schedules.
- Execution duration.

---

## 21. Incident Investigation Procedure

When a background task alert occurs:

1. Identify the affected environment.
2. Identify the affected queue or task category.
3. Check worker availability.
4. Review queue depth and oldest task age.
5. Inspect task failure logs.
6. Check retry activity.
7. Verify database and broker health.
8. Inspect external provider status.
9. Review recent application deployments.
10. Identify affected booking or notification workflows.
11. Apply the appropriate recovery procedure.
12. Confirm queue processing has recovered.
13. Verify important business outcomes.
14. Record the incident and corrective actions.

For booking-related tasks, verify current booking state before replaying any task.

---

## 22. Implementation Recommendations

### Phase 1: Essential Monitoring

- Monitor worker availability.
- Track queue depth.
- Record task execution results.
- Monitor task failures.
- Track retry attempts.
- Monitor scheduled task execution.

### Phase 2: Operational Monitoring

- Monitor queue waiting time.
- Track task execution duration.
- Monitor notification processing.
- Detect permanently failed tasks.
- Build worker and queue dashboards.
- Configure operational alerts.

### Phase 3: Advanced Reliability

- Introduce transactional outbox processing where appropriate.
- Improve task idempotency.
- Add queue-specific service objectives.
- Improve automated recovery.
- Monitor long-term task throughput.
- Correlate background tasks with API traces.
- Test failure and recovery scenarios.

---

## 23. Background Task Monitoring Checklist

### Workers

- [ ] Worker availability is monitored.
- [ ] Worker restarts are recorded.
- [ ] Worker resource usage is monitored.
- [ ] Worker connectivity is checked.
- [ ] Worker failures generate alerts.

### Queues

- [ ] Queue depth is monitored.
- [ ] Oldest pending task age is tracked.
- [ ] Queue waiting time is measured.
- [ ] Queue growth is reviewed.
- [ ] Queue failures generate alerts.

### Execution

- [ ] Task execution results are recorded.
- [ ] Task duration is monitored.
- [ ] Failed tasks are tracked.
- [ ] Retry attempts are recorded.
- [ ] Permanently failed tasks are visible.

### Scheduling

- [ ] Scheduler health is monitored.
- [ ] Scheduled task execution is recorded.
- [ ] Missed executions are detected.
- [ ] Timezone handling is verified.
- [ ] Duplicate scheduled execution is prevented where required.

### Booking and Notifications

- [ ] Booking-related tasks are monitored.
- [ ] Notification processing is tracked.
- [ ] Reminder tasks respect current booking state.
- [ ] Duplicate notification risks are handled.
- [ ] Task recovery does not corrupt booking state.

### Dependencies and Resources

- [ ] Database connectivity is monitored.
- [ ] Broker availability is monitored.
- [ ] External provider failures are tracked.
- [ ] CPU and memory usage are monitored.
- [ ] Worker capacity is reviewed.

### Security and Reliability

- [ ] Task logs exclude sensitive payloads.
- [ ] Task retries are controlled.
- [ ] Idempotency is implemented where needed.
- [ ] Failed task recovery is documented.
- [ ] Production task access is restricted.

---

## 24. Related Documentation

### Monitoring

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [Database Monitoring](database-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [External Integration Monitoring](external-integration-monitoring.md)
- [Logging Strategy](logging-strategy.md)
- [Distributed Tracing](distributed-tracing.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)

### Backend

- [Notifications System](../backend/notifications-system.md)
- [Management Commands and Tasks](../backend/management-commands-and-tasks.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Error Handling and Logging](../backend/error-handling-and-logging.md)
- [Performance and Optimization](../backend/performance-and-optimization.md)

### DevOps

- [Docker Compose](../devops/docker-compose.md)
- [Infrastructure Architecture](../devops/infrastructure-architecture.md)
- [Monitoring and Logging](../devops/monitoring-and-logging.md)
- [Backup and Recovery](../devops/backup-and-recovery.md)

---

## 25. Maintenance

Review background task monitoring whenever:

- A new task category is introduced.
- The queue or worker technology changes.
- Notification workflows change.
- Booking workflows change.
- Retry policies are modified.
- Scheduled tasks are introduced.
- External providers change.
- Queue volume increases.
- Production incidents reveal monitoring gaps.

Background task monitoring should ensure that Pellora's asynchronous operations remain observable, recoverable, and consistent with the application's business rules.