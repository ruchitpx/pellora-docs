# Pellora: Database Monitoring

## 1. Introduction

This document defines the database monitoring strategy for Pellora.

Pellora uses PostgreSQL as its primary relational database. The database stores critical application information, including:

- User accounts.
- Customer profiles.
- Provider profiles.
- Staff information.
- Services and pricing.
- Provider availability.
- Bookings.
- Booking status history where implemented.
- Notification records.
- Application configuration.
- Audit records.

Database monitoring helps identify availability problems, slow queries, connection issues, resource exhaustion, transaction failures, and data integrity risks.

The database is a critical component because booking, authentication, provider management, and availability operations depend on reliable database access.

---

## 2. Objectives

Database monitoring should:

1. Monitor PostgreSQL availability.
2. Track database connection utilization.
3. Identify slow queries.
4. Detect database performance degradation.
5. Monitor transaction activity.
6. Detect locks and deadlocks.
7. Track database storage growth.
8. Monitor replication health where applicable.
9. Monitor backup execution and recovery readiness.
10. Detect unusual database errors.
11. Support capacity planning.
12. Protect data integrity and availability.

---

## 3. Monitoring Scope

| Area | Monitoring Focus |
|---|---|
| Availability | Database connectivity and service health |
| Connections | Active, idle, and waiting connections |
| Query performance | Execution time and slow queries |
| Transactions | Commit, rollback, and transaction duration |
| Locks | Lock waits and deadlocks |
| Storage | Database size and disk utilization |
| Indexes | Index usage and maintenance |
| Replication | Replication lag and connection health |
| Backups | Backup success and recovery readiness |
| Security | Authentication and access anomalies |

Monitoring should cover both PostgreSQL-specific metrics and the infrastructure hosting the database.

---

## 4. Database Monitoring Architecture

```mermaid
flowchart TB
    subgraph Application
        API["Django REST API"]
        WORKER["Background Workers"]
    end

    subgraph Database
        PG[("PostgreSQL")]
        STATS["PostgreSQL Statistics"]
        LOGS["Database Logs"]
    end

    subgraph Collection
        EXPORTER["Metrics Exporter"]
        COLLECTOR["Monitoring Collector"]
    end

    subgraph Observability
        METRICS["Database Metrics"]
        LOGSTORE["Database Logs"]
        DASH["Database Dashboard"]
        ALERT["Database Alerts"]
    end

    API --> PG
    WORKER --> PG

    PG --> STATS
    PG --> LOGS

    STATS --> EXPORTER
    EXPORTER --> COLLECTOR
    LOGS --> COLLECTOR

    COLLECTOR --> METRICS
    COLLECTOR --> LOGSTORE

    METRICS --> DASH
    LOGSTORE --> DASH
    METRICS --> ALERT
```

The actual implementation may use PostgreSQL-native statistics, managed database monitoring, exporters, or a combination of these.

---

## 5. Database Availability Monitoring

Database availability is essential for normal application operation.

Monitor:

- PostgreSQL service status.
- Database connection success.
- Connection establishment failures.
- Database readiness.
- Database restart events.
- Connection timeout frequency.

### Availability Checks

A monitoring system should periodically verify that the database accepts connections and can execute a lightweight query.

Example:

```sql
SELECT 1;
```

A successful query indicates basic database connectivity, but it does not guarantee that every database operation is healthy.

### Application Connectivity

Monitor database connection failures from:

- Django API instances.
- Background workers.
- Scheduled tasks.
- Administrative processes.

A database may be running while the application is unable to connect because of incorrect credentials, network restrictions, connection limits, or configuration problems.

---

## 6. Connection Monitoring

PostgreSQL has a finite connection capacity.

Excessive database connections can reduce performance or prevent new application requests from connecting.

### Monitor

- Total connection limit.
- Current connection count.
- Active connections.
- Idle connections.
- Idle-in-transaction connections.
- Waiting connections.
- Connection failures.
- Connection duration.

### Example Query

```sql
SELECT
    state,
    COUNT(*) AS connection_count
FROM pg_stat_activity
GROUP BY state
ORDER BY connection_count DESC;
```

### Connection Usage

Example query for overall connection utilization:

```sql
SELECT
    COUNT(*) AS current_connections,
    current_setting('max_connections')::integer AS max_connections
FROM pg_stat_activity;
```

### Connection Problems

Investigate:

- Connection leaks.
- Excessive application instances.
- Incorrect connection pooling.
- Long-running transactions.
- Idle connections that remain open unnecessarily.
- Background workers creating excessive connections.

### Connection Pooling

If connection pooling is introduced, monitor:

- Pool size.
- Active pooled connections.
- Idle pooled connections.
- Waiting clients.
- Pool saturation.
- Connection acquisition timeouts.

Connection pool settings should be coordinated with PostgreSQL connection limits and the number of application processes.

---

## 7. Query Performance Monitoring

Slow queries can affect API response times, booking operations, and provider calendar performance.

### Monitor

- Query execution duration.
- Slow query frequency.
- Query volume.
- Rows returned.
- Rows scanned where observable.
- Sequential scans on important tables.
- Index usage.
- Query cancellation.
- Query timeouts.

### PostgreSQL Query Statistics

The PostgreSQL `pg_stat_statements` extension can provide aggregated query statistics.

It can help identify:

- Frequently executed queries.
- Queries with high total execution time.
- Queries with high average execution time.
- Queries with significant execution-time variation.
- Queries that process many rows.

The extension must be configured and enabled before its statistics are available.

### Slow Query Investigation

When a slow query is identified:

1. Identify the affected API or background operation.
2. Review the query structure.
3. Inspect relevant indexes.
4. Examine the execution plan.
5. Check table size and data distribution.
6. Review concurrent database activity.
7. Optimize the query where appropriate.
8. Re-test under realistic data volume.

Use `EXPLAIN` to understand query execution plans.

Use `EXPLAIN ANALYZE` carefully because it executes the query and may have side effects for data-modifying statements.

---

## 8. Transaction Monitoring

Transactions protect data consistency during operations involving multiple database changes.

Pellora should monitor:

- Transaction count.
- Commit count.
- Rollback count.
- Transaction duration.
- Long-running transactions.
- Transaction failures.
- Serialization failures where applicable.
- Deadlock-related transaction failures.

### Transaction Risks

Long-running transactions can:

- Hold locks.
- Increase contention.
- Delay maintenance operations.
- Prevent cleanup of obsolete row versions.
- Affect application performance.

### Booking Transactions

Booking creation should use appropriate database transactions.

Monitor:

- Booking transaction failures.
- Booking conflict errors.
- Transaction duration.
- Rollback frequency.
- Unexpected integrity errors.

Booking-related database operations should preserve consistency even when concurrent requests occur.

---

## 9. Lock and Deadlock Monitoring

PostgreSQL uses locks to coordinate concurrent database operations.

Monitoring should identify:

- Lock waits.
- Long-held locks.
- Deadlocks.
- Blocked queries.
- Transaction contention.

### Lock Investigation

Example query:

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query_start,
    query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

Access to query text should be restricted because queries may contain sensitive values.

### Deadlock Handling

A deadlock occurs when transactions wait on one another in a way that prevents progress.

Monitor:

- Deadlock count.
- Deadlock logs.
- Affected application operations.
- Repeated deadlock patterns.

Investigate transaction ordering and locking behavior before changing database constraints or isolation levels.

---

## 10. Booking Concurrency Monitoring

Booking concurrency is especially important for Pellora.

Multiple customers may attempt to book the same provider or staff member at overlapping times.

The backend and PostgreSQL must prevent conflicting active bookings according to the business rules.

### Monitor

- Booking conflict detections.
- Exclusion constraint violations.
- Unique constraint violations.
- Transaction rollbacks.
- Deadlocks during booking operations.
- Unexpected booking creation failures.

### PostgreSQL Exclusion Constraints

Pellora's planned overlap prevention uses PostgreSQL exclusion constraints, potentially with `btree_gist`.

Monitor the relevant database errors and verify that conflicts are handled as expected by the backend.

A conflict rejection may be a correct business outcome rather than a system failure.

### Operational Questions

- Are booking conflicts increasing unexpectedly?
- Are customers receiving appropriate responses?
- Are database constraint violations handled correctly?
- Are transactions being rolled back safely?
- Are duplicate booking requests being handled appropriately?

Do not rely only on application-side availability checks to prevent concurrent booking conflicts.

---

## 11. Storage Monitoring

Database storage should be monitored continuously.

Track:

- Total database size.
- Table sizes.
- Index sizes.
- WAL storage usage.
- Available disk space.
- Temporary file usage.
- Database growth trends.

### Database Size

Example:

```sql
SELECT
    pg_size_pretty(pg_database_size(current_database()))
        AS database_size;
```

### Largest Tables

Example:

```sql
SELECT
    relname AS table_name,
    pg_size_pretty(
        pg_total_relation_size(relid)
    ) AS total_size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;
```

### Storage Risks

Investigate:

- Unexpected database growth.
- Large audit tables.
- Excessive application logs stored in the database.
- Unnecessary duplicate data.
- Large indexes.
- Temporary file growth.
- WAL accumulation.

Storage capacity planning should use historical growth trends.

---

## 12. Index Monitoring

Indexes improve query performance but introduce storage and maintenance costs.

Monitor:

- Index size.
- Index usage.
- Index scan counts.
- Sequential scan patterns.
- Invalid indexes.
- Duplicate or redundant indexes.
- Index growth.

### Index Usage Example

```sql
SELECT
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

Low index usage does not automatically mean an index should be removed.

An index may support infrequent but important queries or enforce a constraint.

Review query patterns and application requirements before modifying indexes.

---

## 13. Vacuum and Maintenance Monitoring

PostgreSQL uses vacuum operations to maintain database health and manage obsolete row versions.

Monitor:

- Autovacuum activity.
- Vacuum duration.
- Analyze activity.
- Dead tuple estimates.
- Tables requiring maintenance.
- Transaction ID age.
- Autovacuum failures or delays.

### Maintenance Risks

Insufficient vacuum activity may cause:

- Table bloat.
- Increased storage usage.
- Poor query performance.
- Transaction ID wraparound risk.

Maintenance configuration should reflect actual database workload and hosting capabilities.

Avoid running disruptive manual maintenance commands without assessing their impact.

---

## 14. Replication Monitoring

Replication monitoring applies if Pellora introduces PostgreSQL replicas.

Monitor:

- Replication connection status.
- Replication lag.
- WAL transmission.
- WAL replay progress.
- Replica availability.
- Replication slot health.
- Replication storage usage.

### Replication Risks

Replication lag can result in:

- Stale reads.
- Delayed reporting.
- Inconsistent read-after-write behavior.
- Failover complications.

If replicas are introduced, define which operations may read from replicas.

Booking creation, availability decisions, and other consistency-sensitive operations should use a data source that provides the required consistency guarantees.

If Pellora uses a single PostgreSQL instance, replication metrics are not applicable.

---

## 15. Backup Monitoring

Database backups are essential for recovery.

Monitor:

- Backup job execution.
- Backup success and failure.
- Backup duration.
- Backup size.
- Backup age.
- Backup storage availability.
- Backup integrity.
- Restore test results.

### Backup Requirements

- [ ] Automated backups are configured.
- [ ] Backup failures generate alerts.
- [ ] Backup storage is protected.
- [ ] Backup retention is documented.
- [ ] Backup integrity is verified.
- [ ] Restore procedures are documented.
- [ ] Restore tests are performed periodically.

A successful backup job does not prove that recovery will work.

Restoration must be tested independently.

See `../devops/backup-and-recovery.md` for the broader backup strategy.

---

## 16. Database Security Monitoring

Monitor database security events where supported.

Important events include:

- Failed authentication attempts.
- Unexpected connection sources.
- Privilege changes.
- Role creation or modification.
- Sensitive schema changes.
- Unexpected administrative activity.
- Configuration changes.

### Security Requirements

- Restrict database access.
- Use separate application and administrative roles.
- Avoid granting unnecessary privileges.
- Protect database credentials.
- Encrypt connections where supported.
- Restrict monitoring-account permissions.
- Review database logs.
- Audit privileged operations.

Monitoring should not expose passwords, connection strings, or sensitive SQL parameter values.

---

## 17. Database Metrics

Recommended metrics include:

| Metric | Purpose |
|---|---|
| Database availability | Verify service health |
| Active connections | Monitor workload |
| Connection utilization | Detect saturation |
| Connection failures | Identify connectivity problems |
| Query duration | Detect slow operations |
| Transaction commits | Measure successful transactions |
| Transaction rollbacks | Detect failed operations |
| Deadlocks | Identify contention |
| Lock waits | Detect blocking |
| Database size | Monitor growth |
| WAL generation | Understand write activity |
| Replication lag | Monitor replica consistency |
| Backup age | Verify recovery readiness |
| Vacuum activity | Monitor maintenance |

Metric definitions, units, and collection intervals should be consistent.

---

## 18. Alerting Strategy

Suggested database alerts:

| Alert | Trigger Condition |
|---|---|
| Database unavailable | Connectivity checks repeatedly fail |
| High connection usage | Connection utilization approaches capacity |
| Connection failures | Unexpected connection errors increase |
| Slow query increase | Slow query frequency rises |
| Long-running transaction | Transaction exceeds an established limit |
| Deadlock increase | Deadlocks occur above expected levels |
| High lock contention | Lock waits remain elevated |
| Storage warning | Available disk space becomes low |
| Database growth anomaly | Storage grows unexpectedly |
| Replication lag | Lag exceeds the defined operational limit |
| Backup failure | Backup job fails |
| Backup stale | No successful backup within the required window |
| Vacuum issue | Maintenance activity falls behind |

Alert thresholds should be based on the actual database configuration, workload, and recovery requirements.

Each alert should include:

- Database instance.
- Environment.
- Severity.
- Trigger details.
- Detection time.
- Relevant dashboard.
- Recommended investigation steps.

---

## 19. Database Dashboards

A database monitoring dashboard should include the following sections.

### Availability

- Database health.
- Connection availability.
- Restart events.
- Connectivity failures.

### Connections

- Active connections.
- Idle connections.
- Waiting connections.
- Connection utilization.

### Performance

- Query duration.
- Slow query count.
- Transaction duration.
- Query throughput.

### Contention

- Lock waits.
- Deadlocks.
- Long-running transactions.
- Blocked sessions.

### Storage

- Database size.
- Table growth.
- Index size.
- Available disk space.
- WAL usage.

### Recovery

- Backup status.
- Last successful backup.
- Backup age.
- Restore test history.
- Replication health where applicable.

---

## 20. Incident Investigation Procedure

When a database alert is triggered:

1. Identify the affected environment and database.
2. Confirm whether the database is available.
3. Check active connections.
4. Review CPU, memory, and disk usage.
5. Inspect slow queries.
6. Check long-running transactions.
7. Inspect lock waits and deadlocks.
8. Review database logs.
9. Identify affected application workflows.
10. Apply the appropriate recovery or optimization procedure.
11. Verify database health.
12. Confirm that affected application workflows are operational.
13. Record the incident and its root cause.

Do not terminate database sessions or modify production data without understanding the operational impact and following the appropriate authorization process.

---

## 21. Implementation Recommendations

### Phase 1: Essential Monitoring

- Monitor database availability.
- Monitor connection count.
- Monitor disk capacity.
- Monitor database size.
- Monitor backup status.
- Capture database errors.

### Phase 2: Performance Monitoring

- Enable query statistics where appropriate.
- Identify slow queries.
- Monitor locks and deadlocks.
- Review index usage.
- Monitor vacuum activity.
- Create database dashboards.

### Phase 3: Advanced Monitoring

- Monitor replication where applicable.
- Establish query performance baselines.
- Analyze long-term database growth.
- Automate capacity reporting.
- Improve database alert correlation.
- Review database reliability objectives.

---

## 22. Database Monitoring Checklist

### Availability

- [ ] PostgreSQL availability is monitored.
- [ ] Database connectivity is checked.
- [ ] Database readiness is monitored.
- [ ] Connection failures are recorded.
- [ ] Database restarts are visible.

### Connections

- [ ] Active connections are monitored.
- [ ] Connection utilization is measured.
- [ ] Connection failures are tracked.
- [ ] Idle connections are reviewed.
- [ ] Connection pooling is monitored where used.

### Performance

- [ ] Query execution time is monitored.
- [ ] Slow queries are identified.
- [ ] Query statistics are available.
- [ ] Transaction duration is monitored.
- [ ] Database resource usage is monitored.

### Integrity and Concurrency

- [ ] Lock waits are monitored.
- [ ] Deadlocks are tracked.
- [ ] Booking conflict errors are monitored.
- [ ] Transaction rollbacks are tracked.
- [ ] Database constraints are functioning correctly.

### Storage and Maintenance

- [ ] Database size is monitored.
- [ ] Disk capacity is monitored.
- [ ] Table growth is reviewed.
- [ ] Index usage is reviewed.
- [ ] Vacuum activity is monitored.
- [ ] WAL storage is monitored.

### Backup and Recovery

- [ ] Backup jobs are monitored.
- [ ] Backup failures generate alerts.
- [ ] Backup age is monitored.
- [ ] Backup integrity is checked.
- [ ] Database restoration is tested.

### Security

- [ ] Database access is restricted.
- [ ] Failed authentication attempts are monitored.
- [ ] Privileged operations are reviewed.
- [ ] Monitoring credentials are protected.
- [ ] Sensitive information is excluded from telemetry.

---

## 23. Related Documentation

### Monitoring

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [Infrastructure Monitoring](infrastructure-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)
- [Uptime and Health Checks](uptime-and-health-checks.md)
- [Monitoring Checklist](monitoring-checklist.md)

### Backend

- [Database Configuration](../backend/database-configuration.md)
- [Models and Relationships](../backend/models-and-relationships.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Performance and Optimization](../backend/performance-and-optimization.md)
- [Backup and Recovery](../backend/backup-and-recovery.md)

### DevOps

- [Database Operations](../devops/database-operations.md)
- [Backup and Recovery](../devops/backup-and-recovery.md)
- [Disaster Recovery](../devops/disaster-recovery.md)
- [Infrastructure Monitoring](infrastructure-monitoring.md)

### Security

- [Database Security](../security/database-security.md)
- [Logging and Auditing](../security/logging-and-auditing.md)

---

## 24. Maintenance

Review database monitoring whenever:

- Database schema changes.
- Application query patterns change.
- Database hosting changes.
- Connection pooling is introduced.
- Replication is introduced.
- Database traffic increases.
- Storage growth changes significantly.
- New booking concurrency rules are introduced.
- Database incidents reveal monitoring gaps.

Database monitoring should evolve with Pellora's data model, application workload, and operational requirements.