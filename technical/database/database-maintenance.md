# Database Maintenance

## 1. Purpose

This document defines routine database maintenance practices for Pellora's PostgreSQL database.

Database maintenance helps ensure:

- Reliable database operations.
- Consistent query performance.
- Efficient storage utilization.
- Healthy indexes.
- Controlled database growth.
- Early detection of operational problems.
- Long-term data integrity.

Maintenance activities should be planned, monitored, and documented.

## 2. Scope

This document covers:

- PostgreSQL maintenance.
- Vacuum and analyze operations.
- Index maintenance.
- Database statistics.
- Connection management.
- Storage monitoring.
- Query performance.
- Table growth.
- Database health checks.
- Maintenance scheduling.
- Operational procedures.

It complements the backup, recovery, security, and monitoring documentation.

## 3. Maintenance principles

Follow these principles:

1. Prefer PostgreSQL's automatic maintenance mechanisms where appropriate.
2. Monitor database health continuously.
3. Investigate performance degradation before making changes.
4. Avoid unnecessary maintenance operations.
5. Test potentially disruptive changes outside production.
6. Schedule maintenance during suitable operational windows.
7. Maintain backups before high-risk operations.
8. Monitor database growth.
9. Review slow queries regularly.
10. Document important maintenance activities.

Routine maintenance should minimize disruption to customer bookings and provider operations.

## 4. PostgreSQL maintenance architecture

Pellora uses PostgreSQL as its primary database.

Django interacts with PostgreSQL through the backend application.

```mermaid
flowchart TD
    A["Pellora Backend"] --> B["PostgreSQL"]
    B --> C["Autovacuum"]
    B --> D["Analyze Statistics"]
    B --> E["Index Management"]
    B --> F["Storage Monitoring"]
    B --> G["Query Monitoring"]
    C --> H["Database Health"]
    D --> H
    E --> H
    F --> H
    G --> H
```

PostgreSQL provides several automatic maintenance mechanisms.

These should be configured and monitored rather than routinely disabled.

## 5. Routine maintenance schedule

The following schedule is a starting point.

| Activity | Suggested frequency |
|---|---|
| Database availability checks | Continuous |
| Connection monitoring | Continuous |
| Storage monitoring | Continuous |
| Slow query review | Regular |
| Autovacuum monitoring | Regular |
| Table and index growth review | Weekly |
| Index usage review | Monthly |
| Database configuration review | Periodic |
| PostgreSQL version review | Periodic |
| Maintenance procedure review | Periodic |

Actual frequency should depend on database activity, size, growth, and production requirements.

## 6. Vacuum and autovacuum

PostgreSQL uses Multi-Version Concurrency Control (MVCC).

Updates and deletes create obsolete row versions that eventually need cleanup.

Vacuuming helps reclaim reusable space and maintain database health.

### 6.1 Autovacuum

PostgreSQL provides automatic vacuuming through the autovacuum process.

Autovacuum performs operations such as:

- Removing obsolete row versions.
- Updating visibility information.
- Preventing transaction ID wraparound.
- Maintaining table health.

Pellora should normally keep autovacuum enabled.

Example configuration:

```conf
autovacuum = on
```

Other autovacuum settings should be reviewed based on database workload.

### 6.2 Manual vacuum

Manual vacuuming may be useful when investigating or resolving maintenance issues.

Example:

```sql
VACUUM (VERBOSE, ANALYZE) bookings_booking;
```

This performs vacuuming and updates planner statistics for the specified table.

Regular manual vacuuming should not replace properly configured autovacuum.

### 6.3 Vacuum full

`VACUUM FULL` rewrites a table and can return space to the operating system.

However, it requires stronger locking and can cause significant operational disruption.

Example:

```sql
VACUUM FULL bookings_booking;
```

Do not run this casually in production.

Use it only after evaluating:

- Table size.
- Available disk space.
- Locking impact.
- Application availability.
- Maintenance window.
- Recovery plan.

## 7. Analyze and query statistics

PostgreSQL's query planner uses table statistics to select execution plans.

The `ANALYZE` command collects statistics about table contents.

Example:

```sql
ANALYZE bookings_booking;
```

For a broader database operation:

```sql
ANALYZE;
```

Autovacuum normally performs automatic analysis when required.

Investigate outdated statistics when query performance changes unexpectedly.

## 8. Index maintenance

Indexes improve query performance but consume storage and add overhead to inserts, updates, and deletes.

Pellora should periodically review index effectiveness.

### 8.1 Index health

Inspect index information:

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

This helps identify frequently used indexes.

Indexes with low usage should be investigated rather than automatically deleted.

Some indexes may support constraints or infrequent but important operations.

### 8.2 Index size

Inspect index storage:

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;
```

Large indexes should be reviewed for:

- Query usefulness.
- Duplicate definitions.
- Appropriate column order.
- Index type.
- Write overhead.
- Table growth.

### 8.3 Reindexing

Reindexing rebuilds an index.

Example:

```sql
REINDEX INDEX index_name;
```

For suitable production scenarios, PostgreSQL supports concurrent reindexing:

```sql
REINDEX INDEX CONCURRENTLY index_name;
```

Concurrent operations have their own restrictions and resource costs.

Review PostgreSQL version compatibility and operational impact before execution.

Do not reindex every index without evidence of a problem.

## 9. Database size monitoring

Database growth should be monitored to avoid unexpected storage exhaustion.

### 9.1 Database size

```sql
SELECT
    datname,
    pg_size_pretty(
        pg_database_size(datname)
    ) AS database_size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

### 9.2 Table size

```sql
SELECT
    schemaname,
    relname AS table_name,
    pg_size_pretty(
        pg_total_relation_size(relid)
    ) AS total_size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

### 9.3 Growth analysis

Track:

- Total database size.
- Largest tables.
- Index size.
- Table growth rate.
- WAL storage consumption.
- Backup storage consumption.
- Available disk space.

Unexpected growth may indicate:

- Increased booking activity.
- Excessive audit records.
- Unbounded notification history.
- Large JSON payloads.
- Missing cleanup policies.
- Index duplication.
- Abnormal application behavior.

## 10. Connection management

Database connections consume server resources.

Pellora's Django backend should use a controlled connection strategy.

Monitor:

- Active connections.
- Idle connections.
- Waiting connections.
- Connection failures.
- Long-running transactions.
- Connection utilization.

Example:

```sql
SELECT
    state,
    COUNT(*) AS connection_count
FROM pg_stat_activity
GROUP BY state
ORDER BY connection_count DESC;
```

Inspect active queries:

```sql
SELECT
    pid,
    usename,
    state,
    query_start,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY query_start;
```

Avoid exposing sensitive query parameters in operational logs or monitoring dashboards.

Connection pooling may be considered when application concurrency requires it.

The pooling implementation and configuration have not yet been finalized.

## 11. Long-running transactions

Long-running transactions can prevent PostgreSQL from cleaning up obsolete row versions.

They may also contribute to:

- Table bloat.
- Lock contention.
- Increased storage usage.
- Query delays.
- Transaction ID maintenance pressure.

Inspect transaction age:

```sql
SELECT
    pid,
    usename,
    state,
    xact_start,
    now() - xact_start AS transaction_age,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Investigate transactions that remain open unexpectedly.

Application code should:

- Keep transaction boundaries appropriate.
- Avoid waiting for external services inside database transactions.
- Avoid unnecessary long-running operations.
- Close database resources correctly.
- Handle transaction failures safely.

## 12. Lock monitoring

Database locks coordinate concurrent operations.

Unexpected lock contention can affect booking creation and updates.

Inspect outstanding locks:

```sql
SELECT
    locktype,
    relation::regclass AS relation,
    mode,
    granted,
    pid
FROM pg_locks
WHERE NOT granted;
```

Investigate:

- Long-running transactions.
- Conflicting schema changes.
- High-contention update operations.
- Booking concurrency issues.
- Unexpected application queries.

Avoid terminating database sessions without understanding their impact.

## 13. Booking workload considerations

Booking operations are particularly sensitive to concurrency and data consistency.

Database maintenance must preserve booking integrity.

Important considerations:

- Keep booking transactions short.
- Preserve exclusion constraints preventing overlapping active bookings per staff.
- Avoid disruptive schema operations during peak booking activity.
- Monitor lock waits involving booking tables.
- Review query performance for availability searches.
- Validate recurring availability queries.
- Test maintenance changes against realistic booking workloads.

The backend remains responsible for booking rules and status transitions.

Database maintenance must never bypass those rules.

## 14. Database configuration review

PostgreSQL configuration should be reviewed periodically.

Important configuration areas include:

| Configuration | Purpose |
|---|---|
| `shared_buffers` | Shared memory cache |
| `work_mem` | Memory available for individual query operations |
| `maintenance_work_mem` | Memory available for maintenance operations |
| `max_connections` | Connection capacity |
| `effective_cache_size` | Planner estimate of available cache |
| `autovacuum` | Automatic vacuuming |
| `log_min_duration_statement` | Slow-query logging threshold |
| `statement_timeout` | Query execution time limit |
| `idle_in_transaction_session_timeout` | Limit for idle transactions |

Values should be selected based on:

- Available memory.
- CPU resources.
- Database size.
- Query workload.
- Application concurrency.
- PostgreSQL version.

Do not copy arbitrary configuration values into production.

## 15. Slow query investigation

Slow queries can degrade customer booking and provider dashboard performance.

Use `EXPLAIN` to inspect query plans.

Example:

```sql
EXPLAIN
SELECT *
FROM bookings_booking
WHERE provider_id = 10;
```

For execution measurements:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM bookings_booking
WHERE provider_id = 10;
```

`EXPLAIN ANALYZE` executes the query.

Use it carefully, especially for queries that modify data.

Investigate:

- Sequential scans on large tables.
- Inefficient joins.
- Missing or unsuitable indexes.
- Excessive row retrieval.
- Repeated database queries.
- Incorrect query filters.
- Outdated statistics.

Optimize queries based on actual execution plans rather than assumptions.

## 16. Database maintenance through Django

Django provides management commands useful for database operations.

Examples:

```bash
python manage.py check
```

Check migration state:

```bash
python manage.py showmigrations
```

Inspect planned migrations:

```bash
python manage.py migrate --plan
```

Check whether model changes have corresponding migrations:

```bash
python manage.py makemigrations --check --dry-run
```

These commands support application-level database maintenance.

They do not replace PostgreSQL-level monitoring, backups, vacuuming, or integrity checks.

## 17. Data retention and cleanup

Database growth may be affected by historical data.

Pellora may accumulate:

- Old notifications.
- Expired verification records.
- Temporary records.
- Audit history.
- Integration delivery attempts.
- Background task execution history.

Define retention policies based on business and legal requirements.

Before deleting records:

1. Identify ownership and dependencies.
2. Determine retention requirements.
3. Review foreign-key relationships.
4. Evaluate audit requirements.
5. Use controlled deletion processes.
6. Record important cleanup operations.
7. Verify the result.

Do not delete historical booking or audit information merely to reduce database size.

Where records must be retained, consider archival strategies.

## 18. Maintenance deployment practices

Database maintenance sometimes requires schema changes or configuration changes.

Follow a controlled process:

1. Identify the maintenance requirement.
2. Review the affected tables and queries.
3. Assess performance and locking impact.
4. Test in development or staging.
5. Confirm backup and recovery readiness.
6. Schedule production execution if needed.
7. Monitor database health during execution.
8. Validate the result.
9. Document the operation.

For large schema changes, prefer backward-compatible expand-and-contract migrations.

Avoid combining unrelated maintenance operations into one high-risk deployment.

## 19. Maintenance monitoring and alerts

Monitor the following indicators:

| Area | Indicators |
|---|---|
| Availability | Database connection and readiness |
| Storage | Disk usage and growth |
| Connections | Active and waiting connections |
| Transactions | Long-running transactions |
| Locks | Lock waits and contention |
| Vacuum | Autovacuum activity and delays |
| Indexes | Size and usage |
| Queries | Slow query count and latency |
| WAL | Generation and archival status |
| Backups | Backup success and age |

Alert thresholds should be calibrated using actual production behavior.

Unexpected changes should be investigated before they become service-impacting incidents.

## 20. Maintenance checklist

### Routine health

- [ ] PostgreSQL availability is monitored.
- [ ] Database storage is monitored.
- [ ] Connection usage is reviewed.
- [ ] Long-running transactions are investigated.
- [ ] Lock contention is reviewed.
- [ ] Autovacuum is enabled and healthy.

### Performance

- [ ] Slow queries are reviewed.
- [ ] Query plans are inspected when needed.
- [ ] Index usage is reviewed.
- [ ] Table and index growth are tracked.
- [ ] Database statistics are current.
- [ ] Connection capacity is sufficient.

### Data management

- [ ] Retention policies are documented.
- [ ] Cleanup operations are reviewed.
- [ ] Audit data is protected.
- [ ] Backup and recovery procedures are tested.
- [ ] Data integrity is maintained.

### Operational readiness

- [ ] PostgreSQL configuration is reviewed.
- [ ] Maintenance operations are documented.
- [ ] High-risk changes are tested.
- [ ] Production changes are monitored.
- [ ] Responsible operators are identified.

## 21. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Indexing Strategy](indexing-strategy.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Query Optimization](query-optimization.md)
- [Migration Strategy](migration-strategy.md)
- [Database Security](database-security.md)
- [Database Backup and Recovery](database-backup-and-recovery.md)
- [Database Operations](../devops/database-operations.md)
- [Database Monitoring](../monitoring/database-monitoring.md)

---

**Document status:** Technical standard and operational maintenance guidance.

**Important:** Maintenance schedules and configuration values are starting points. Final settings should be based on measured production workload, PostgreSQL version, infrastructure capacity, and operational requirements.