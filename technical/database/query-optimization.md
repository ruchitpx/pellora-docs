# Database Query Optimization

## 1. Purpose

This document defines the query optimization strategy for Pellora.

Pellora uses PostgreSQL as its primary database and Django ORM for database access.

As the platform grows, inefficient queries can affect:

- API response times.
- Booking availability calculations.
- Provider dashboard performance.
- Customer search and discovery.
- Staff scheduling.
- Notification processing.
- Background task execution.

The goal is to retrieve data efficiently while preserving correctness, consistency, and maintainability.

## 2. Optimization principles

Follow these principles:

1. Measure query performance before optimizing.
2. Retrieve only the data required by the operation.
3. Avoid unnecessary database round trips.
4. Prevent N+1 query problems.
5. Use appropriate indexes.
6. Apply pagination to large result sets.
7. Use database-side filtering and aggregation where appropriate.
8. Keep transactions short.
9. Avoid premature caching.
10. Verify improvements with realistic data and query plans.

Optimization should improve actual application workloads rather than target isolated queries without considering their usage.

## 3. Query execution architecture

Pellora's typical data retrieval flow is:

```mermaid id="x6f3vz"
flowchart TD
    A["Angular or Flutter request"] --> B["Django REST API"]
    B --> C["Application service"]
    C --> D["Django ORM"]
    D --> E["PostgreSQL"]
    E --> D
    D --> C
    C --> B
    B --> A
```

The backend should control database access.

Frontend and mobile clients must not connect directly to PostgreSQL.

Query optimization should consider the complete API operation, including serialization, business logic, database access, and response size.

## 4. Identify slow queries

Start by identifying queries that contribute significantly to request latency.

Useful signals include:

- Query execution duration.
- Query frequency.
- Number of rows scanned.
- Number of rows returned.
- Database CPU usage.
- Lock waits.
- Connection usage.
- Repeated queries.
- API endpoint latency.

A query that takes a moderate amount of time but executes thousands of times may be more important than a single slower query executed rarely.

## 5. Django query logging

During local development, Django database query logging can help identify expensive operations.

Example development configuration:

```python id="6s6ukc"
LOGGING = {
    "version": 1,
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
        },
    },
    "loggers": {
        "django.db.backends": {
            "handlers": ["console"],
            "level": "DEBUG",
        },
    },
}
```

Enable detailed SQL logging only in controlled development or diagnostic environments.

Avoid unrestricted SQL logging in production because it can generate excessive output and expose sensitive values.

## 6. Avoid N+1 queries

An N+1 problem occurs when an application retrieves a collection of records and then performs an additional query for each related object.

### 6.1 Inefficient example

```python id="c9n3sm"
bookings = Booking.objects.all()

for booking in bookings:
    print(booking.customer.email)
    print(booking.provider.name)
```

Depending on the model relationships, this can generate many additional database queries.

### 6.2 Optimized example

Use `select_related()` for foreign-key and one-to-one relationships:

```python id="z4h8kj"
bookings = Booking.objects.select_related(
    "customer",
    "provider",
    "staff",
)
```

For many-to-many and reverse relationships, use `prefetch_related()`:

```python id="3lzhhd"
providers = Provider.objects.prefetch_related(
    "locations",
    "categories",
)
```

### 6.3 Combined example

```python id="a7wh6e"
bookings = (
    Booking.objects
    .select_related(
        "customer",
        "provider",
        "staff",
        "provider_service",
    )
    .prefetch_related(
        "notifications",
    )
)
```

Choose related-object loading based on the actual serializer and application requirements.

Do not prefetch large collections that the response does not use.

## 7. Retrieve only required fields

Avoid loading every column when an operation needs only a few fields.

Use `only()` or `defer()` where appropriate.

Example:

```python id="9a3t6z"
providers = Provider.objects.only(
    "id",
    "name",
    "slug",
    "status",
)
```

For read-only reporting or lightweight operations, use `values()`:

```python id="4y3v6n"
providers = Provider.objects.values(
    "id",
    "name",
    "slug",
)
```

These approaches reduce unnecessary data transfer between PostgreSQL and Django.

Be careful with deferred fields. Accessing an omitted field later may trigger another query.

## 8. Use database-side filtering

Prefer filtering in PostgreSQL rather than loading large collections into Python.

### Inefficient example

```python id="l7c2qr"
bookings = Booking.objects.all()

active_bookings = [
    booking
    for booking in bookings
    if booking.status in ["requested", "confirmed"]
]
```

### Optimized example

```python id="v9h2js"
active_bookings = Booking.objects.filter(
    status__in=["requested", "confirmed"],
)
```

PostgreSQL can filter records using indexes and query execution strategies.

Use database-side operations for:

- Filtering.
- Sorting.
- Aggregation.
- Counting.
- Grouping.
- Existence checks.

## 9. Use `exists()` and `count()` appropriately

When only checking whether a record exists, use `exists()`.

```python id="f3r8qy"
has_active_bookings = Booking.objects.filter(
    provider_id=provider_id,
    status__in=["requested", "confirmed"],
).exists()
```

When only the count is required, use `count()`:

```python id="6t8vsk"
booking_count = Booking.objects.filter(
    provider_id=provider_id,
).count()
```

Avoid retrieving every matching record merely to determine whether records exist or how many there are.

## 10. Index optimization

Indexes help PostgreSQL locate records without scanning an entire table in many common query patterns.

Potential indexing targets include:

- Foreign-key columns.
- Frequently filtered status fields.
- Booking timestamps.
- Provider slugs.
- Staff and weekday combinations.
- Notification recipient and read state.

Example:

```python id="p7f4xe"
class Meta:
    indexes = [
        models.Index(
            fields=["provider", "status"],
            name="booking_provider_status_idx",
        ),
        models.Index(
            fields=["staff", "start_at"],
            name="booking_staff_start_idx",
        ),
    ]
```

### 10.1 Composite indexes

A composite index can help when queries filter by multiple fields.

For example:

```sql
SELECT *
FROM bookings_booking
WHERE provider_id = '...'
  AND status = 'confirmed';
```

An index on `(provider_id, status)` may be useful for this query pattern.

The order of columns matters.

Choose index order based on actual filtering, sorting, and selectivity patterns.

### 10.2 Avoid excessive indexes

Indexes introduce costs:

- Additional disk usage.
- Slower inserts.
- Slower updates to indexed columns.
- Additional maintenance work.

Do not create indexes for every field.

Review query plans and actual application workloads before adding or removing indexes.

## 11. Query execution plans

PostgreSQL provides `EXPLAIN` to inspect query plans.

Example:

```sql
EXPLAIN
SELECT *
FROM bookings_booking
WHERE provider_id = '...'
  AND status = 'confirmed';
```

For actual execution statistics:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM bookings_booking
WHERE provider_id = '...'
  AND status = 'confirmed';
```

Important plan information includes:

- Sequential scans.
- Index scans.
- Bitmap scans.
- Join operations.
- Estimated row counts.
- Actual row counts.
- Execution time.
- Buffer reads and hits.

`EXPLAIN ANALYZE` executes the query.

Use it carefully with expensive queries and production data.

## 12. Booking query optimization

Booking operations are central to Pellora.

Common queries include:

- Customer booking history.
- Provider booking lists.
- Staff schedules.
- Upcoming appointments.
- Active booking conflicts.
- Booking status counts.

### 12.1 Customer booking history

```python id="p4k8qn"
bookings = (
    Booking.objects
    .filter(customer_id=customer_id)
    .select_related(
        "provider",
        "provider_service",
        "staff",
    )
    .order_by("-start_at")
)
```

A candidate index is:

```python id="b1n9rv"
models.Index(
    fields=["customer", "-start_at"],
    name="booking_customer_start_idx",
)
```

### 12.2 Provider booking dashboard

```python id="w8s3hj"
bookings = (
    Booking.objects
    .filter(
        provider_id=provider_id,
        start_at__gte=start_at,
        start_at__lt=end_at,
    )
    .select_related(
        "customer",
        "staff",
        "provider_service",
    )
    .order_by("start_at")
)
```

A candidate index may include provider and appointment start time.

The best index depends on the additional filters and sort order used by the dashboard.

### 12.3 Active booking conflict lookup

```python id="t5x7kc"
conflicts = Booking.objects.filter(
    staff_id=staff_id,
    status__in=["requested", "confirmed"],
    start_at__lt=requested_end,
    end_at__gt=requested_start,
)
```

The overlap conditions use half-open appointment intervals:

```text
[start_at, end_at)
```

An index on staff and start time may help some query patterns, but interval overlap performance should be measured with realistic data.

PostgreSQL range types and GiST indexes may be appropriate for more advanced scheduling queries.

The booking exclusion constraint remains essential for preventing overlapping active bookings. A fast availability query is not a substitute for database-level integrity.

## 13. Availability query optimization

Availability calculations may combine:

- Provider operating hours.
- Staff recurring schedules.
- Schedule exceptions.
- Time off.
- Break periods.
- Existing bookings.
- Service duration.
- Booking location requirements.

Avoid executing separate database queries inside a loop for every candidate time slot.

Instead:

1. Identify the requested provider, staff, and date range.
2. Load the applicable recurring schedules.
3. Load date-specific exceptions.
4. Load relevant time-off intervals.
5. Retrieve existing bookings for the required interval.
6. Calculate candidate slots in application memory or with appropriate database operations.

Example:

```python id="m8c4vw"
bookings = Booking.objects.filter(
    staff_id=staff_id,
    status__in=["requested", "confirmed"],
    start_at__lt=range_end,
    end_at__gt=range_start,
).only(
    "start_at",
    "end_at",
)
```

This retrieves only the fields needed for overlap calculation.

The availability response may be cached, but final booking creation must always revalidate against authoritative database state.

## 14. Pagination

Large API responses increase:

- Database workload.
- Memory consumption.
- Network transfer.
- Frontend rendering time.

Paginate large collections.

Example:

```python id="w6z2pm"
from rest_framework.pagination import PageNumberPagination


class StandardPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = "page_size"
    max_page_size = 100
```

Use pagination for:

- Provider search results.
- Booking history.
- Provider dashboard lists.
- Notification history.
- Administrative records.

For large, frequently changing datasets, cursor pagination may provide more stable performance than offset-based pagination.

Do not expose unlimited page sizes to clients.

## 15. Aggregation and annotations

Use PostgreSQL aggregation for summary values instead of retrieving all records into Python.

Example:

```python id="q2x7mf"
from django.db.models import Count, Q


provider_stats = Booking.objects.filter(
    provider_id=provider_id,
).aggregate(
    total_bookings=Count("id"),
    active_bookings=Count(
        "id",
        filter=Q(
            status__in=["requested", "confirmed"],
        ),
    ),
)
```

This calculates aggregate values in the database.

For dashboard queries, annotations can also calculate related counts without loading every related object.

Ensure aggregation queries do not accidentally multiply rows because of joins across multiple one-to-many relationships.

## 16. Bulk operations

When processing many records, avoid unnecessary individual save operations.

Django supports bulk operations.

### 16.1 Bulk create

```python id="4xq1sv"
Notification.objects.bulk_create(
    notification_objects,
    batch_size=500,
)
```

### 16.2 Bulk update

```python id="g4m1nz"
Booking.objects.filter(
    id__in=booking_ids,
).update(
    status=Booking.Status.CANCELLED,
)
```

Bulk operations can improve performance but bypass some model behavior.

In particular:

- `save()` is not called for each object.
- Model signals are not emitted in the usual way.
- Automatic field behavior may differ from ordinary saves.

Use bulk operations only when the business logic and audit requirements are handled explicitly.

## 17. Transaction optimization

Transactions should be as short as practical.

Long-running transactions can:

- Hold locks.
- Increase contention.
- Delay vacuum cleanup.
- Cause other operations to wait.
- Increase the impact of failures.

Example:

```python id="e8p4qn"
from django.db import transaction


with transaction.atomic():
    booking = create_booking_record(...)
    update_related_records(booking)
```

Avoid performing slow external API calls inside database transactions.

For notifications and other external operations, use transaction-safe asynchronous dispatch.

When booking creation requires conflict protection, keep the relevant validation and database writes inside an appropriately designed transaction.

## 18. Connection management

Database connections have resource costs.

Pellora should configure Django database connection behavior according to its deployment environment.

Potential considerations:

- Connection lifetime.
- Maximum database connections.
- Application worker count.
- Connection pooling.
- Connection health checks.
- Idle connection behavior.

Example setting:

```python id="v9z5ft"
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "CONN_MAX_AGE": 60,
        "CONN_HEALTH_CHECKS": True,
        "OPTIONS": {},
    }
}
```

The value shown is illustrative.

The final configuration must account for the selected deployment platform, PostgreSQL connection limits, application worker model, and any connection pooler.

Do not assume a particular pooling product has been selected.

## 19. Search and filtering

Provider discovery may require filtering by:

- Category.
- Location.
- Service.
- Provider status.
- Rating, if introduced.
- Service price.
- Availability.

Apply filters in PostgreSQL wherever possible.

For text search, evaluate appropriate PostgreSQL capabilities, such as:

- Case-insensitive matching.
- Full-text search.
- Trigram indexes.
- Structured search fields.

Do not assume ordinary substring matching will scale well for large provider catalogs.

If geographic discovery becomes important, evaluate PostgreSQL-compatible geographic indexing and the selected maps/location architecture.

## 20. Caching and query optimization

Caching can reduce repeated database reads, but it should not replace query optimization.

Potential cache candidates include:

- Public provider profile data.
- Provider categories.
- Static service metadata.
- Public configuration.
- Frequently requested read-only information.

Avoid caching sensitive user-specific data without appropriate access controls.

Availability caching requires particular care because booking and schedule changes can invalidate previously calculated slots.

The database remains authoritative for booking creation and status transitions.

## 21. Read and write workload considerations

Different operations have different database requirements.

| Operation | Main concern |
|---|---|
| Provider discovery | Efficient filtering and pagination |
| Provider profile | Related-object loading |
| Booking creation | Transaction safety and conflict prevention |
| Booking history | Filtering and pagination |
| Availability calculation | Interval retrieval and computation |
| Notification inbox | Recipient-scoped indexed queries |
| Dashboard statistics | Aggregation |
| Background tasks | Batching and bounded workloads |

Optimize based on actual workload characteristics.

Do not sacrifice booking correctness for read performance.

## 22. Performance testing

Query optimization should be validated using realistic data volumes.

Measure:

- Query count per API request.
- Query execution duration.
- API response latency.
- Database CPU and memory.
- Connection usage.
- Rows scanned and returned.
- Lock contention.
- Cache hit ratio where caching is used.

Test important workflows:

- Provider search.
- Provider profile loading.
- Booking creation.
- Booking availability lookup.
- Customer booking history.
- Provider dashboard.
- Notification history.

Compare performance before and after optimization.

## 23. Common performance problems

| Problem | Possible solution |
|---|---|
| N+1 queries | `select_related()` and `prefetch_related()` |
| Large result sets | Pagination |
| Unnecessary columns | `only()`, `defer()`, or `values()` |
| Repeated existence queries | `exists()` |
| Python-side filtering | Database-side filtering |
| Slow filters | Review indexes and query plans |
| Expensive dashboard counts | Aggregation and annotations |
| Too many writes | Appropriate bulk operations |
| Long transactions | Reduce transaction scope |
| Excessive connections | Review worker and connection configuration |
| Repeated read queries | Evaluate caching |
| Slow text search | Evaluate PostgreSQL search capabilities |

## 24. Query optimization review checklist

### Query design

- [ ] Queries retrieve only required records.
- [ ] N+1 query patterns are avoided.
- [ ] Related objects are loaded appropriately.
- [ ] Filtering occurs in PostgreSQL where practical.
- [ ] Large result sets are paginated.
- [ ] Aggregations use database operations where appropriate.

### Indexes and execution plans

- [ ] Common query patterns are identified.
- [ ] Candidate indexes are reviewed.
- [ ] Duplicate indexes are avoided.
- [ ] Slow queries are inspected using execution plans.
- [ ] Index usage is monitored.

### Transactions and connections

- [ ] Transactions remain short.
- [ ] External calls are not made inside database transactions unnecessarily.
- [ ] Connection settings match deployment requirements.
- [ ] Connection limits are considered.

### Pellora business workflows

- [ ] Booking overlap validation remains correct.
- [ ] Availability calculations avoid unnecessary queries.
- [ ] Notification retrieval is recipient-scoped.
- [ ] Provider and staff queries are tenant-scoped.
- [ ] Caching does not replace final booking validation.

## 25. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Database Schema](database-schema.md)
- [Indexing Strategy](indexing-strategy.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Booking Data Model](booking-data-model.md)
- [Availability Data Model](availability-data-model.md)
- [Backend Performance and Optimization](../backend/performance-and-optimization.md)
- [Caching Strategy](../backend/caching-strategy.md)
- [Database Monitoring](../monitoring/database-monitoring.md)
- [Performance Testing](../testing/performance-testing.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** Query examples and configuration values are illustrative. Final optimization decisions should be based on actual PostgreSQL query plans, representative datasets, API workload measurements, and production monitoring.