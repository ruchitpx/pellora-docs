# Indexing Strategy

## 1. Purpose

This document defines the indexing strategy for Pellora's PostgreSQL database.

Indexes improve query performance by helping PostgreSQL locate and retrieve records without scanning entire tables. They are especially important for frequently accessed data such as:

- Customer and provider accounts.
- Provider services and staff.
- Availability schedules.
- Bookings and booking history.
- Notifications and device registrations.
- Audit records.

Indexes must be designed around actual query patterns. Adding indexes indiscriminately can increase storage usage and slow down inserts, updates, and deletes.

## 2. Technology

| Area | Technology |
|---|---|
| Database | PostgreSQL |
| ORM | Django ORM |
| Schema management | Django migrations |
| Model-level indexes | Django `Meta.indexes` |
| Unique indexes | Django `UniqueConstraint` |
| Query analysis | PostgreSQL `EXPLAIN` |
| Performance monitoring | PostgreSQL statistics views |

The exact indexes should evolve as Pellora's query patterns and data volume become clearer.

## 3. Indexing principles

Follow these principles when designing indexes:

1. Index columns used frequently in filtering, joining, and sorting.
2. Prefer indexes that support real application queries.
3. Use composite indexes when queries consistently filter by multiple columns.
4. Match composite index column order to query predicates and sorting requirements.
5. Use partial indexes when queries frequently target a well-defined subset of records.
6. Avoid duplicate or overlapping indexes.
7. Review index usage and write overhead periodically.
8. Measure performance before and after adding an index.
9. Preserve database constraints even when they introduce additional indexes.
10. Do not use indexes as a substitute for efficient query design.

## 4. PostgreSQL index types

### 4.1 B-tree indexes

B-tree is PostgreSQL's default index type and is suitable for most application queries.

Typical use cases:

- Exact matching.
- Equality filters.
- Range comparisons.
- Sorting.
- Foreign-key lookups.
- Date and timestamp filtering.

Example:

```sql
CREATE INDEX idx_booking_customer
ON bookings_booking (customer_id);
```

Django example:

```python
class Booking(models.Model):
    customer = models.ForeignKey(
        "accounts.User",
        on_delete=models.PROTECT,
    )

    class Meta:
        indexes = [
            models.Index(
                fields=["customer"],
                name="booking_customer_idx",
            ),
        ]
```

Django normally creates an index for a `ForeignKey` unless indexing is explicitly disabled. Verify existing indexes before adding another one.

### 4.2 Composite indexes

Composite indexes cover queries that filter or sort using multiple columns.

Example query:

```sql
SELECT *
FROM bookings_booking
WHERE provider_id = 10
  AND status = 'confirmed'
ORDER BY start_at;
```

A suitable index might be:

```sql
CREATE INDEX booking_provider_status_start_idx
ON bookings_booking (provider_id, status, start_at);
```

Django example:

```python
class Meta:
    indexes = [
        models.Index(
            fields=["provider", "status", "start_at"],
            name="booking_provider_status_start_idx",
        ),
    ]
```

Column order matters. An index beginning with `provider_id` is generally more useful for queries filtering by provider than one beginning with `start_at`.

Review the actual query patterns before selecting the order.

### 4.3 Partial indexes

Partial indexes contain entries only for rows satisfying a condition.

They are useful when Pellora frequently queries a smaller subset of a table.

For example, active bookings may use the statuses `requested` and `confirmed`.

```sql
CREATE INDEX booking_active_provider_start_idx
ON bookings_booking (provider_id, start_at)
WHERE status IN ('requested', 'confirmed');
```

Django example:

```python
from django.db import models
from django.db.models import Q

class Booking(models.Model):
    class Status(models.TextChoices):
        REQUESTED = "requested", "Requested"
        CONFIRMED = "confirmed", "Confirmed"
        COMPLETED = "completed", "Completed"
        CANCELLED = "cancelled", "Cancelled"
        NO_SHOW = "no_show", "No show"

    class Meta:
        indexes = [
            models.Index(
                fields=["provider", "start_at"],
                condition=Q(
                    status__in=["requested", "confirmed"]
                ),
                name="booking_active_provider_start_idx",
            ),
        ]
```

PostgreSQL can use a partial index when the query predicate is compatible with the index condition. Verify this using `EXPLAIN`.

### 4.4 Unique indexes

Unique constraints enforce uniqueness and are backed by unique indexes in PostgreSQL.

Examples include:

- Unique account email, if required by the identity policy.
- Unique provider-service associations.
- Unique device registration identifiers, subject to the chosen device model.
- Unique external event identifiers within an integration.

Django example:

```python
class ProviderService(models.Model):
    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.CASCADE,
    )
    service = models.ForeignKey(
        "services.Service",
        on_delete=models.PROTECT,
    )

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["provider", "service"],
                name="unique_provider_service",
            ),
        ]
```

Do not add a separate identical index when the unique constraint already provides the required index.

### 4.5 GiST indexes

GiST indexes support PostgreSQL data types and operations that ordinary B-tree indexes do not handle as effectively.

They are relevant to Pellora's booking-overlap protection.

A booking interval can be represented as a PostgreSQL range. A GiST exclusion constraint can prevent overlapping active bookings for the same staff member.

The `btree_gist` extension allows equality comparisons on staff identifiers to participate in the same exclusion constraint.

Illustrative SQL:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings_booking
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING gist (
    staff_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (status IN ('requested', 'confirmed'));
```

The exact constraint must reflect the final schema and booking rules.

The exclusion constraint is an integrity mechanism, not merely a performance optimization. Its backing index should not be replaced by an ordinary index.

## 5. Pellora indexing requirements

The following table identifies candidate indexes based on expected application queries. These are design recommendations, not a statement that every index has already been implemented.

| Entity | Query pattern | Candidate index |
|---|---|---|
| User | Find account by email | Unique or normalized email index |
| Provider | Find provider by active state | Active-state index if selective and useful |
| Provider | Search by location | Location-specific index based on search implementation |
| Staff | Find staff belonging to provider | Provider foreign-key index |
| Provider service | List services for provider | Provider and active-state composite index |
| Availability | Find schedules for staff and weekday | Staff and weekday composite index |
| Time off | Find time-off records for staff and date range | Staff and date-related index |
| Booking | Customer booking history | Customer and creation-time index |
| Booking | Provider booking calendar | Provider and start-time index |
| Booking | Staff schedule | Staff and start-time index |
| Booking | Filter active bookings | Partial index on active statuses |
| Notification | Retrieve recipient notifications | Recipient and creation-time index |
| Notification | Find pending notifications | Partial index on delivery status |
| Device | Look up device registration | Unique or lookup index on token |
| Audit log | Retrieve actor activity | Actor and creation-time index |
| Audit log | Retrieve entity history | Entity type, entity ID, and creation-time index |

Index decisions should account for the actual application schema, query frequency, data distribution, and expected volume.

## 6. Booking indexes

Booking queries are among the most important database operations in Pellora.

The application needs to retrieve bookings by:

- Customer.
- Provider.
- Staff member.
- Booking status.
- Start date and time.
- Date range.
- Booking creation time.

### 6.1 Customer booking history

Typical query:

```python
Booking.objects.filter(
    customer_id=customer_id,
).order_by("-created_at")
```

Candidate index:

```python
models.Index(
    fields=["customer", "-created_at"],
    name="booking_customer_created_idx",
)
```

### 6.2 Provider calendar

Typical query:

```python
Booking.objects.filter(
    provider_id=provider_id,
    start_at__gte=range_start,
    start_at__lt=range_end,
).order_by("start_at")
```

Candidate index:

```python
models.Index(
    fields=["provider", "start_at"],
    name="booking_provider_start_idx",
)
```

### 6.3 Staff calendar

Typical query:

```python
Booking.objects.filter(
    staff_id=staff_id,
    start_at__gte=range_start,
    start_at__lt=range_end,
).order_by("start_at")
```

Candidate index:

```python
models.Index(
    fields=["staff", "start_at"],
    name="booking_staff_start_idx",
)
```

### 6.4 Active booking queries

For queries that consistently filter active statuses, consider a partial index.

```python
models.Index(
    fields=["staff", "start_at"],
    condition=Q(
        status__in=["requested", "confirmed"]
    ),
    name="booking_active_staff_start_idx",
)
```

The index condition must remain consistent with the application's definition of active bookings.

### 6.5 Overlap prevention

Booking overlap prevention must be enforced by PostgreSQL, not only by application-level availability checks.

The exclusion constraint described in the database integrity documentation protects against concurrent booking requests that might otherwise pass separate availability checks.

An ordinary B-tree index on `staff` and `start_at` does not provide equivalent protection.

## 7. Provider and service indexes

Provider discovery and service selection are frequent customer-facing operations.

Potential queries include:

- Finding active providers.
- Filtering providers by service category.
- Retrieving services offered by a provider.
- Finding staff associated with a provider.
- Searching providers by service area.

Candidate Django indexes:

```python
class ProviderService(models.Model):
    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.CASCADE,
    )
    is_active = models.BooleanField(default=True)

    class Meta:
        indexes = [
            models.Index(
                fields=["provider", "is_active"],
                name="provider_service_active_idx",
            ),
        ]
```

A Boolean column alone is usually not selective enough to justify an index. Consider a partial index or a composite index based on the real query.

If provider discovery later uses geographic radius or distance queries, evaluate PostgreSQL spatial indexing or an appropriate geographic search design. Do not add geographic indexes before the corresponding feature and query implementation exist.

## 8. Availability and time-off indexes

Availability queries may involve:

- Staff member.
- Weekday.
- Effective date range.
- Active schedule state.
- Provider time-off periods.
- Staff-specific exceptions.

A candidate index for recurring availability:

```python
class Meta:
    indexes = [
        models.Index(
            fields=["staff", "weekday"],
            name="availability_staff_weekday_idx",
        ),
    ]
```

For time-off records:

```python
class Meta:
    indexes = [
        models.Index(
            fields=["staff", "start_at"],
            name="timeoff_staff_start_idx",
        ),
    ]
```

For substantial overlap-query workloads, evaluate PostgreSQL range columns and GiST indexes.

Availability must still be calculated using the provider's business timezone and the correct date. Indexing does not replace timezone-aware business logic.

## 9. Notification and device indexes

Notification queries commonly retrieve recent notifications for a recipient.

Candidate index:

```python
models.Index(
    fields=["recipient", "-created_at"],
    name="notification_recipient_created_idx",
)
```

For pending notifications:

```python
models.Index(
    fields=["created_at"],
    condition=Q(status="pending"),
    name="notification_pending_created_idx",
)
```

The exact fields depend on whether notification delivery is represented by one record per recipient, channel, or delivery attempt.

Device registration records may need:

- Unique token lookup.
- User lookup.
- Platform filtering.
- Active-device filtering.

Device tokens must be protected as sensitive operational data. Indexing them does not make them appropriate for unrestricted logging.

## 10. Audit-log indexes

Audit records can grow significantly over time.

Common queries include:

- Activity performed by an actor.
- History for a particular entity.
- Events within a date range.
- Events ordered by creation time.

Candidate composite indexes:

```python
class Meta:
    indexes = [
        models.Index(
            fields=["actor", "-created_at"],
            name="audit_actor_created_idx",
        ),
        models.Index(
            fields=[
                "entity_type",
                "entity_id",
                "-created_at",
            ],
            name="audit_entity_created_idx",
        ),
    ]
```

If the audit table becomes very large, evaluate partitioning and retention policies separately. Partitioning is an architectural decision and should not be introduced solely because a table has grown.

## 11. Functional indexes

A functional index stores the result of an expression.

For example, if account lookup is case-insensitive and the query uses `LOWER(email)`, a matching expression index may be appropriate.

```sql
CREATE INDEX user_email_lower_idx
ON accounts_user (LOWER(email));
```

The query must use a compatible expression:

```sql
SELECT *
FROM accounts_user
WHERE LOWER(email) = LOWER('customer@example.com');
```

Django supports expression-based indexes:

```python
from django.db import models
from django.db.models.functions import Lower

class Meta:
    indexes = [
        models.Index(
            Lower("email"),
            name="user_email_lower_idx",
        ),
    ]
```

Before adding this index, determine the account identity and uniqueness policy. If case-insensitive uniqueness is required, enforce it through an appropriate unique constraint or unique expression index rather than relying only on application validation.

## 12. Foreign-key indexes

PostgreSQL does not automatically create an index on the referencing side of every foreign-key constraint.

Django generally creates an index for `ForeignKey` fields by default.

Review foreign-key indexes for:

- Booking customer.
- Booking provider.
- Booking staff.
- Provider service provider.
- Staff provider.
- Availability staff.
- Notification recipient.
- Audit actor.

Avoid creating another index if an existing composite or unique index already supports the relevant lookup.

For example, an index on `(provider_id, status)` can support queries filtering by `provider_id`. It may make a separate index on `provider_id` unnecessary, depending on the workload.

## 13. Index naming conventions

Use descriptive, consistent names.

Recommended format:

```text
<table>_<columns>_<purpose>_idx
```

Examples:

```text
booking_customer_created_idx
booking_provider_start_idx
booking_active_staff_start_idx
availability_staff_weekday_idx
notification_recipient_created_idx
audit_entity_created_idx
```

Unique constraints should use clear constraint names:

```text
unique_provider_service
unique_device_registration
```

Keep PostgreSQL identifier length limits in mind when designing names.

## 14. Measuring index effectiveness

Indexes should be introduced and retained based on measurable benefits.

### 14.1 Explain query plans

Use PostgreSQL `EXPLAIN` to understand how a query is executed.

```sql
EXPLAIN
SELECT *
FROM bookings_booking
WHERE provider_id = 10
  AND start_at >= '2026-12-01T00:00:00Z'
  AND start_at < '2026-12-02T00:00:00Z'
ORDER BY start_at;
```

For deeper analysis:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM bookings_booking
WHERE provider_id = 10
ORDER BY start_at;
```

`EXPLAIN ANALYZE` executes the query. Use representative data and review expensive or potentially mutating statements before running them against production.

Look for:

- Sequential scans on large tables where an index could help.
- Index scans and bitmap index scans.
- Estimated versus actual row counts.
- Sort operations.
- Buffer reads and cache hits.
- Join strategies.
- Execution time.

A sequential scan is not automatically a problem. It may be the most efficient plan for a small table or a query returning a large proportion of rows.

### 14.2 PostgreSQL statistics

Where available, inspect index usage:

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

Inspect table-level activity:

```sql
SELECT
    relname AS table_name,
    seq_scan,
    seq_tup_read,
    idx_scan,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

These statistics are cumulative and can reset. Interpret them alongside uptime, workload, and query frequency.

### 14.3 Query statistics

If `pg_stat_statements` is enabled, use it to identify frequently executed or expensive queries.

Review:

- Total execution time.
- Mean execution time.
- Number of calls.
- Rows returned.
- Shared block reads and hits.

The extension must be enabled and configured appropriately before its statistics are available.

## 15. Index maintenance and operational considerations

Indexes require disk space and maintenance.

Consider the following:

- Inserts, updates, and deletes must maintain relevant indexes.
- Large indexes increase storage requirements.
- Unused indexes may create unnecessary write overhead.
- Frequently updated indexed columns can increase maintenance costs.
- PostgreSQL statistics must be current for good query planning.
- Routine vacuuming and analyze operations remain important.
- Index bloat should be investigated when evidence indicates a problem.

Do not remove an index solely because its scan count is low over a short observation period. Some indexes support infrequent but critical administrative or recovery operations.

## 16. Creating indexes through Django migrations

Define indexes in Django models and generate migrations.

```bash
python manage.py makemigrations
python manage.py sqlmigrate bookings 0005
python manage.py migrate
```

Review generated SQL before applying migrations to important environments.

For large tables, ordinary index creation may hold locks that affect application availability.

PostgreSQL supports concurrent index creation:

```sql
CREATE INDEX CONCURRENTLY booking_provider_start_idx
ON bookings_booking (provider_id, start_at);
```

Concurrent index creation has transaction restrictions. It must not be placed blindly inside a normal atomic Django migration.

Where supported by the project's Django version, use the appropriate concurrent index migration operation, such as `AddIndexConcurrently`, with a non-atomic migration.

Example pattern:

```python
from django.contrib.postgres.operations import AddIndexConcurrently
from django.db import migrations, models

class Migration(migrations.Migration):
    atomic = False

    dependencies = [
        ("bookings", "0004_previous"),
    ]

    operations = [
        AddIndexConcurrently(
            model_name="booking",
            index=models.Index(
                fields=["provider", "start_at"],
                name="booking_provider_start_idx",
            ),
        ),
    ]
```

Confirm the operation's availability and compatibility with the installed Django version.

Plan large index changes with:

- Database size and expected index build duration.
- Available disk space.
- Locking and write workload.
- Deployment timing.
- Failure recovery.
- Migration state consistency.

Do not manually create an index and leave Django's migration state unaware of it.

## 17. Avoiding redundant indexes

Before adding an index, inspect:

1. Existing primary-key indexes.
2. Existing unique-constraint indexes.
3. Automatic foreign-key indexes.
4. Composite indexes that already support the query.
5. Partial indexes with overlapping predicates.
6. Indexes created by previous migrations.

For example, an index on:

```text
(provider_id, start_at)
```

may already support queries filtering only by `provider_id`.

A separate index on `provider_id` should be justified by measured workload differences, not added automatically.

## 18. Index review workflow

Use the following workflow when introducing an index:

1. Identify a slow or frequently executed query.
2. Capture the actual ORM-generated SQL.
3. Inspect the current query plan.
4. Review existing indexes.
5. Determine the most appropriate index type and column order.
6. Add the index through a Django migration.
7. Test with representative data.
8. Compare query plans and execution characteristics.
9. Evaluate write overhead and storage impact.
10. Monitor the index after deployment.
11. Document the reason for retaining or removing it.

Index changes should be reviewed alongside the application queries that depend on them.

## 19. Testing requirements

Index-related testing should include:

- Verification that migrations create the intended indexes.
- Verification that unique constraints reject duplicate records.
- Verification that booking exclusion constraints reject overlapping active bookings.
- Query-plan inspection for important booking and provider discovery queries.
- Performance comparisons using representative data volumes.
- Migration testing in CI or a representative staging environment.
- Regression checks for query behavior after index changes.

Do not make automated tests depend on a particular query plan for tiny test datasets. PostgreSQL may correctly choose a sequential scan when a table contains only a few records.

## 20. Review checklist

### Index design

- [ ] Indexes support frequently executed queries.
- [ ] Composite index column order matches query patterns.
- [ ] Partial indexes have useful and compatible predicates.
- [ ] Functional indexes match the expressions used by queries.
- [ ] GiST indexes are used where range or exclusion operations require them.
- [ ] Foreign-key indexes have been reviewed.
- [ ] Unique constraints are not duplicated by unnecessary indexes.
- [ ] No unnecessary low-selectivity indexes have been added.

### Booking performance and integrity

- [ ] Customer booking history queries are considered.
- [ ] Provider calendar queries are considered.
- [ ] Staff calendar queries are considered.
- [ ] Active booking queries are considered.
- [ ] Availability and time-off queries are considered.
- [ ] PostgreSQL overlap prevention remains enforced by an exclusion constraint.
- [ ] Concurrent booking behavior is tested against PostgreSQL.

### Operations

- [ ] Generated migration SQL has been reviewed.
- [ ] Large index creation has an operational plan.
- [ ] Concurrent index creation is used where appropriate.
- [ ] Query plans have been reviewed with representative data.
- [ ] Index usage and storage are monitored.
- [ ] Redundant indexes are periodically reviewed.
- [ ] Index changes are documented.

## 21. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Entity Relationship Diagram](entity-relationship-diagram.md)
- [Database Schema](database-schema.md)
- [Data Types and Conventions](data-types-and-conventions.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Relationships and Foreign Keys](relationships-and-foreign-keys.md)
- [Booking Data Model](booking-data-model.md)
- [Query Optimization](query-optimization.md)
- [Database Maintenance](database-maintenance.md)
- [Backend Performance and Optimization](../backend/performance-and-optimization.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** Index definitions in this document are candidates based on expected Pellora workloads. Final index selection must be validated against the implemented schema, actual SQL queries, representative data, and PostgreSQL query plans.