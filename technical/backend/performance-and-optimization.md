# Backend Performance and Optimization

## 1. Overview

Pellora must provide fast, reliable, and scalable API responses as the number of customers, providers, businesses, staff members, and bookings increases.

Performance optimization should focus on:

- Fast API responses.
- Efficient database queries.
- Optimized booking availability calculations.
- Reduced unnecessary network requests.
- Efficient background processing.
- Controlled resource consumption.
- Scalable application architecture.

Optimization should be based on monitoring and profiling rather than assumptions.

---

## 2. Performance Architecture

```mermaid
flowchart TD
    A["Angular / Flutter"] --> B["Django REST API"]
    B --> C["Application Services"]
    C --> D["PostgreSQL"]
    C --> E["Redis Cache - Optional"]
    C --> F["Background Workers - Optional"]
    F --> G["Email / Notifications"]

    D --> H["Database Indexes"]
    E --> I["Cached Data"]
    B --> J["Monitoring"]
```

### Performance Responsibilities

| Component | Optimization |
|---|---|
| Angular | Lazy loading and efficient rendering |
| Flutter | Efficient widget rendering |
| Django | Efficient application logic |
| DRF | Pagination and serialization |
| PostgreSQL | Indexes and query optimization |
| Redis | Caching and shared state |
| Celery | Background processing |
| Infrastructure | Resource scaling and monitoring |

---

## 3. Database Optimization

PostgreSQL is the primary database, so database performance is critical.

### 3.1 Indexing

Create indexes for frequently filtered and joined fields.

Potential indexes include:

- User email.
- Business slug.
- Business status.
- Service category.
- Staff-to-business relationship.
- Booking customer.
- Booking staff.
- Booking status.
- Booking start time.
- Booking date.

Example:

```python
class Booking(models.Model):
    customer = models.ForeignKey(
        "accounts.User",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    status = models.CharField(max_length=30)

    start_at = models.DateTimeField()

    class Meta:
        indexes = [
            models.Index(
                fields=["customer", "-start_at"]
            ),
            models.Index(
                fields=["status", "start_at"]
            ),
        ]
```

Choose indexes based on actual query patterns.

Too many indexes increase storage requirements and slow down writes.

### 3.2 Query Optimization

Use Django ORM optimization techniques.

#### Use `select_related()`

For foreign-key and one-to-one relationships:

```python
Booking.objects.select_related(
    "customer",
    "business",
    "service",
    "staff",
)
```

#### Use `prefetch_related()`

For many-to-many and reverse relationships:

```python
Business.objects.prefetch_related(
    "services",
    "members",
)
```

#### Avoid N+1 Queries

Do not execute additional database queries for every item in a serialized collection.

Review serializers and querysets together.

### 3.3 Query Analysis

Use:

```python
queryset.explain()
```

For more detailed analysis, use PostgreSQL's `EXPLAIN ANALYZE` in a safe environment.

Review:

- Sequential scans.
- Index usage.
- Join operations.
- Query execution time.
- Rows returned.
- Repeated queries.

Do not optimize queries without understanding their actual execution plans.

---

## 4. Booking and Availability Optimization

Booking availability is one of Pellora's most important performance-sensitive features.

Availability calculations may depend on:

- Business working hours.
- Staff working hours.
- Staff availability.
- Time off.
- Schedule exceptions.
- Service duration.
- Service buffers.
- Existing bookings.
- Business timezone.

### Optimization Guidelines

1. Retrieve relevant schedule data in a small number of queries.
2. Avoid loading unrelated bookings.
3. Restrict booking queries to the requested date range.
4. Generate available slots in application services.
5. Cache suitable read-only schedule data where appropriate.
6. Revalidate availability during booking creation.
7. Use database constraints to prevent overlapping bookings.

### Important Rule

Cached availability is only a suggestion.

The booking creation transaction must always validate availability against current database state.

---

## 5. API Optimization

### Pagination

Never return unlimited records from collection endpoints.

Example:

```json
{
  "count": 120,
  "next": "/api/v1/bookings/?page=2",
  "previous": null,
  "results": []
}
```

Use pagination for:

- Business listings.
- Booking history.
- Reviews.
- Notifications.
- Administrative records.

### Filtering

Apply filters at the database level.

Examples:

- Booking status.
- Booking date.
- Business category.
- Service category.
- Staff member.
- Business location.

Avoid retrieving all records and filtering them in Python.

### Response Size

- Return only necessary fields.
- Avoid deeply nested serializers.
- Use dedicated list and detail serializers.
- Avoid unnecessary related objects.
- Paginate large collections.

---

## 6. Caching Strategy

Redis may be introduced for caching and shared application state.

### Potential Cache Candidates

| Data | Cache Suitability |
|---|---|
| Public business profiles | High |
| Public service catalog | High |
| Service categories | High |
| Business opening hours | Medium |
| Staff schedules | Medium |
| Availability slots | Short-lived only |
| Customer bookings | Low |
| Payment status | Avoid general caching |

### Cache Guidelines

- Define expiration times.
- Invalidate cache after relevant updates.
- Avoid caching sensitive information without a clear requirement.
- Never treat cached booking availability as authoritative.
- Use shared cache infrastructure for multiple application instances.

### Example

```python
from django.core.cache import cache

cache_key = "service_categories"

categories = cache.get(cache_key)

if categories is None:
    categories = list(
        ServiceCategory.objects.filter(
            is_active=True
        )
    )

    cache.set(
        cache_key,
        categories,
        timeout=300,
    )
```

The example is illustrative. Cache serialized or otherwise safely reusable data where appropriate.

---

## 7. Background Processing

Long-running operations should not unnecessarily block API responses.

Potential background tasks:

- Booking confirmation emails.
- Booking reminders.
- Push notifications.
- Notification retries.
- Image processing.
- Report generation.
- Scheduled cleanup tasks.

Use Celery with Redis or another suitable task infrastructure when asynchronous processing is introduced.

### Guidelines

- Keep API requests short.
- Use bounded retries.
- Make tasks idempotent where possible.
- Track task failures.
- Avoid duplicate notifications.
- Monitor worker queues.

Critical booking database operations must not be moved into unreliable asynchronous workflows.

---

## 8. Database Connection Management

Database connections should be configured according to the deployment environment.

Consider:

- Django persistent connections.
- PostgreSQL connection limits.
- Number of application workers.
- Background worker connections.
- Connection pooling when required.

Do not increase connection limits without evaluating database capacity.

For larger deployments, consider a connection pooler such as PgBouncer.

---

## 9. Django Performance Optimization

### General Guidelines

- Use efficient ORM queries.
- Avoid unnecessary model loading.
- Use bulk operations where appropriate.
- Avoid expensive calculations inside serializers.
- Move expensive operations to background workers.
- Use pagination.
- Profile slow API endpoints.
- Keep service-layer logic efficient.

### Bulk Operations

Example:

```python
Notification.objects.bulk_create(
    notification_objects,
    batch_size=500,
)
```

Remember that bulk operations may bypass model `save()` methods and signals. Do not use them where required business behavior depends on those mechanisms unless that behavior is handled explicitly.

---

## 10. Angular Performance

The Angular frontend should use:

- Lazy-loaded feature routes.
- Standalone components where appropriate.
- Efficient change detection.
- OnPush change detection where suitable.
- Track expressions for repeated lists.
- Pagination or virtual scrolling for large collections.
- Optimized production builds.
- Appropriate image sizes.
- RxJS operators to avoid unnecessary requests.

Avoid excessive global state management.

Use Angular Signals or RxJS according to the complexity of the feature.

---

## 11. Flutter Performance

The Flutter application should use:

- Efficient widget composition.
- `const` widgets where possible.
- Lazy list rendering.
- Image caching.
- Pagination.
- Avoidance of unnecessary rebuilds.
- Efficient state management.
- Proper disposal of controllers and subscriptions.

Profile performance on representative physical devices.

---

## 12. Image and Media Optimization

Pellora may display many business and service images.

### Guidelines

- Compress uploaded images.
- Generate appropriate image sizes.
- Use modern formats where supported.
- Avoid serving original high-resolution images unnecessarily.
- Use CDN delivery where appropriate.
- Restrict upload dimensions and file sizes.
- Cache public media appropriately.

Do not expose private media through public storage URLs.

---

## 13. Monitoring and Profiling

Monitor performance continuously.

### API Metrics

- Average response time.
- Median response time.
- 95th percentile response time.
- 99th percentile response time.
- Requests per second.
- HTTP error rate.

### Database Metrics

- Slow queries.
- Query count.
- Connection usage.
- Lock waits.
- Index usage.
- Database CPU and memory.

### Background Processing Metrics

- Queue length.
- Task execution time.
- Task failure rate.
- Retry count.
- Worker availability.

### Useful Tools

- Django Debug Toolbar for development.
- PostgreSQL query analysis.
- Application performance monitoring tools.
- OpenTelemetry-compatible monitoring.
- Infrastructure monitoring.

Do not enable verbose SQL logging indiscriminately in production.

---

## 14. Load Testing

Load testing should be performed before major production releases.

Potential tools:

- Locust.
- k6.
- Apache JMeter.

### Important Test Scenarios

1. Public business discovery.
2. Service catalog browsing.
3. Availability searches.
4. Concurrent booking attempts.
5. Customer booking history.
6. Provider dashboard requests.
7. Authentication requests.

### Booking Concurrency Testing

Test multiple customers attempting to reserve overlapping slots.

Verify:

- No overlapping active bookings are created.
- Database constraints remain effective.
- Conflict responses are correct.
- Transactions complete safely.
- API latency remains acceptable.

Run load tests against isolated environments, not production systems without explicit operational approval.

---

## 15. Performance Targets

Initial targets should be treated as engineering goals rather than guarantees.

| Metric | Initial Target |
|---|---|
| Typical read API response | Under 300 ms |
| Typical write API response | Under 500 ms |
| Availability lookup | Under 500 ms |
| Public listing API | Under 500 ms |
| HTTP 5xx error rate | Below 1% |
| Background notification processing | Within configured delivery window |

Measure targets using realistic data volumes and representative infrastructure.

Review and adjust them as actual usage becomes available.

---

## 16. Scaling Strategy

### Initial Stage

- Single backend deployment.
- Managed PostgreSQL.
- Basic monitoring.
- Database indexes.
- Pagination.
- Efficient ORM queries.

### Growth Stage

- Multiple backend instances.
- Shared Redis cache.
- Background workers.
- CDN for media.
- Database connection pooling.
- Centralized logging.

### Large Scale

- Database read replicas where appropriate.
- Dedicated worker infrastructure.
- Advanced monitoring.
- Partitioning for suitable large tables.
- Carefully designed service boundaries.

Do not introduce distributed architecture before actual requirements justify it.

---

## 17. Performance Testing Checklist

- [ ] Review database indexes.
- [ ] Check for N+1 queries.
- [ ] Optimize availability calculations.
- [ ] Implement pagination.
- [ ] Reduce unnecessary API response fields.
- [ ] Evaluate cache candidates.
- [ ] Move suitable operations to background workers.
- [ ] Review database connection usage.
- [ ] Optimize image delivery.
- [ ] Profile Angular performance.
- [ ] Profile Flutter performance.
- [ ] Run load tests.
- [ ] Monitor production response times.

---

## 18. Final Guidelines

- Measure before optimizing.
- Keep database queries efficient.
- Treat booking availability as a performance-critical feature.
- Never trust cached availability during booking confirmation.
- Use pagination for large datasets.
- Cache suitable read-heavy data.
- Use background processing for non-blocking tasks.
- Monitor API and database performance.
- Scale infrastructure according to actual usage.
- Preserve correctness and data integrity while optimizing.