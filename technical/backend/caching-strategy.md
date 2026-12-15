# Backend Caching Strategy

## 1. Overview

This document defines the caching strategy for the Pellora backend (`pellora-back`).

Caching improves application performance by reducing repeated database queries, expensive computations, and unnecessary external API requests.

Pellora may use caching for:

- Service catalog data.
- Business and provider profiles.
- Staff information.
- Availability calculations.
- Frequently accessed configuration.
- API responses.
- Rate-limiting data.
- Background task coordination.

Caching must never compromise booking accuracy, authorization, or data consistency.

---

## 2. Technology Stack

| Area | Technology |
|---|---|
| Backend | Django |
| Cache Framework | Django Cache Framework |
| Cache Backend | Redis |
| Cache Client | django-redis |
| Database | PostgreSQL |
| Background Tasks | Celery |
| Task Broker | Redis |

Redis is the recommended production cache backend.

For local development, Django's local-memory cache may be sufficient for basic testing. It is not a substitute for Redis in multi-process or multi-instance environments.

---

## 3. Caching Architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Django REST API"]
    B --> C{"Cache Lookup"}
    C -->|"Cache Hit"| D["Return Cached Data"]
    C -->|"Cache Miss"| E["PostgreSQL"]
    E --> F["Store Result in Redis"]
    F --> D
    B --> G["Cache Invalidation"]
    G --> H["Redis"]
```

### Request Flow

1. Client sends an API request.
2. Backend checks whether the requested data exists in Redis.
3. If cached, the backend returns the cached result.
4. If not cached, the backend retrieves data from PostgreSQL.
5. The result is stored in Redis when appropriate.
6. Subsequent requests can use the cached result.

---

## 4. What Should Be Cached?

### Recommended Cache Candidates

| Data | Cache | Reason |
|---|---|---|
| Service categories | Yes | Frequently accessed |
| Public service catalog | Yes | Changes less frequently |
| Public business profiles | Yes | Frequently viewed |
| Staff public profiles | Yes | Repeatedly accessed |
| Static application configuration | Yes | Rarely changes |
| Search results | Selectively | Can be expensive |
| Availability results | Carefully | Changes frequently |
| Customer profile | Selectively | User-specific data |
| Booking records | Usually no | Requires current information |
| Payment status | No general caching | Financial accuracy |
| Authorization decisions | Avoid general caching | Permission changes must take effect |

Cache only data that can tolerate a defined period of staleness.

---

## 5. Redis Configuration

Install the required package:

```bash
pip install django-redis
```

Example Django cache configuration:

```python
CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": env("REDIS_CACHE_URL"),
        "OPTIONS": {
            "CLIENT_CLASS": "django_redis.client.DefaultClient",
        },
        "TIMEOUT": 300,
        "KEY_PREFIX": "pellora",
    }
}
```

Example environment variable:

```env
REDIS_CACHE_URL=redis://localhost:6379/1
```

Use a separate Redis database or appropriately isolated key namespace for caching and Celery workloads.

For production, configure authentication, network restrictions, TLS where appropriate, and resource limits.

---

## 6. Cache Expiration Strategy

Set expiration according to how frequently the underlying data changes.

Suggested initial values:

| Data | Suggested TTL |
|---|---:|
| Service categories | 1 hour |
| Public service catalog | 5 minutes |
| Business public profile | 5 minutes |
| Staff public profile | 5 minutes |
| Application configuration | 1 hour |
| Search results | 1–3 minutes |
| Availability results | 15–30 seconds |
| User-specific dashboard summary | 30–60 seconds |

TTL values are starting points, not fixed requirements.

Adjust them based on measured traffic, update frequency, and acceptable staleness.

---

## 7. Cache Key Naming Convention

Use consistent and descriptive cache keys.

Recommended format:

```text
pellora:<environment>:<module>:<resource>:<identifier>:<version>
```

Examples:

```text
pellora:prod:catalog:categories:v1

pellora:prod:catalog:business:123:services:v1

pellora:prod:availability:staff:456:2026-12-20:v1

pellora:prod:business:123:profile:v1
```

Cache keys should:

- Include relevant identifiers.
- Include tenant or business context where applicable.
- Include parameters that affect the result.
- Avoid storing sensitive information in key names.
- Support targeted invalidation.

---

## 8. Django Cache Usage

Example:

```python
from django.core.cache import cache


def get_service_categories():
    cache_key = "pellora:catalog:categories:v1"

    cached_data = cache.get(cache_key)

    if cached_data is not None:
        return cached_data

    categories = list(
        ServiceCategory.objects.filter(
            is_active=True
        ).values("id", "name", "slug")
    )

    cache.set(
        cache_key,
        categories,
        timeout=3600,
    )

    return categories
```

Keep cache operations inside an appropriate service or query layer.

Avoid spreading cache logic throughout views and serializers.

---

## 9. Cache Invalidation

Cache invalidation is required whenever cached data changes.

Examples:

| Event | Cache to Invalidate |
|---|---|
| Service category updated | Category cache |
| Service price changed | Related service cache |
| Business profile updated | Business profile cache |
| Staff profile updated | Staff profile cache |
| Working hours changed | Availability cache |
| Staff time off added | Availability cache |
| Booking created | Related availability cache |
| Booking cancelled | Related availability cache |
| Booking rescheduled | Old and new availability caches |

Prefer targeted invalidation instead of clearing the entire Redis cache.

### Invalidation Workflow

```mermaid
flowchart TD
    A["Data Updated"] --> B["Database Transaction"]
    B --> C["Transaction Committed"]
    C --> D["Invalidate Related Cache"]
    D --> E["Future Request Rebuilds Cache"]
```

Use Django's `transaction.on_commit()` when scheduling cache invalidation after a database transaction.

Example:

```python
from django.db import transaction
from django.core.cache import cache


def update_service(service, data):
    with transaction.atomic():
        service.name = data["name"]
        service.save()

        transaction.on_commit(
            lambda: cache.delete(
                f"pellora:catalog:service:{service.id}:v1"
            )
        )
```

If cache invalidation fails after the database transaction commits, log the failure and use an appropriate retry or recovery strategy for important cache entries.

---

## 10. Availability Caching

Availability is particularly sensitive because booking changes can make cached slots incorrect.

Recommended approach:

- Use short TTL values.
- Include business, staff, service, and date in the cache key.
- Invalidate affected dates when bookings change.
- Invalidate when working hours change.
- Invalidate when time off or schedule exceptions change.
- Revalidate availability during booking creation.

**Important:** Cached availability is only a performance optimization.

The booking creation process must always verify availability against current database state and enforce database-level conflict protection.

Never trust a previously cached slot as proof that a booking can be created.

---

## 11. User-Specific Cache Isolation

For user-specific data, include the authenticated user's identifier and relevant authorization context in the cache key.

Example:

```text
pellora:prod:user:123:dashboard:v1
```

For business-specific data:

```text
pellora:prod:business:456:dashboard:v1
```

Do not share cached private responses between users.

Do not cache permission decisions without a clear invalidation strategy.

Sensitive endpoints should generally use private or non-cacheable HTTP response headers.

---

## 12. API Response Caching

Public read-only endpoints may benefit from response caching.

Examples:

- Public service categories.
- Public business profiles.
- Public service listings.

Avoid general response caching for:

- Booking creation.
- Booking cancellation.
- Payment operations.
- User-specific private records.
- Authorization-sensitive responses.

When using HTTP caching, consider:

- `Cache-Control`.
- `ETag`.
- `Last-Modified`.
- `Vary`.

Example:

```http
Cache-Control: public, max-age=300
```

Use public caching only for data that is genuinely safe to share.

---

## 13. Cache Stampede Protection

A cache stampede occurs when many requests attempt to rebuild the same expired cache entry simultaneously.

Possible solutions:

- Use a Redis lock for expensive computations.
- Add randomized TTL variation.
- Precompute frequently requested data.
- Use background tasks for expensive refresh operations.
- Use stale-while-revalidate patterns where appropriate.

Do not introduce distributed locking for simple cache entries without a demonstrated need.

---

## 14. Cache Failure Handling

Redis should not become a single point of failure for normal business operations.

Define fallback behavior:

| Situation | Expected Behavior |
|---|---|
| Redis unavailable | Read from PostgreSQL where safe |
| Cache miss | Query database |
| Cache write failure | Log and continue |
| Invalid cached data | Delete and rebuild |
| Cache timeout | Recalculate or retrieve source data |

Booking integrity must depend on PostgreSQL transactions and constraints, not Redis availability.

---

## 15. Monitoring and Optimization

Monitor:

- Cache hit rate.
- Cache miss rate.
- Redis memory usage.
- Redis response time.
- Cache eviction count.
- Cache connection failures.
- Expired key count.
- Frequently rebuilt cache entries.

Use monitoring data to identify ineffective caching.

A high cache hit rate is not useful if the cache returns stale or incorrect data.

---

## 16. Testing Caching

Test:

- Cache hit behavior.
- Cache miss behavior.
- Cache expiration.
- Cache invalidation.
- Cache isolation between users.
- Cache isolation between businesses.
- Redis unavailable behavior.
- Availability refresh after booking changes.
- Cache rebuilding after data updates.

Use a dedicated test cache backend or isolated Redis database.

Avoid tests that depend on the order in which other tests execute.

---

## 17. Development and Production Considerations

### Development

- Use local Redis through Docker Compose when required.
- Allow cache clearing during development.
- Keep cache keys predictable.
- Use short TTLs while developing frequently changing functionality.

### Production

- Use a managed or properly maintained Redis deployment.
- Restrict Redis network access.
- Configure authentication.
- Monitor memory and connection usage.
- Separate cache workloads from critical task workloads where appropriate.
- Establish a cache recovery strategy.

---

## 18. Implementation Roadmap

### Phase 1: Initial Development

- Configure Django cache framework.
- Add Redis support.
- Cache service categories.
- Cache public business profiles.
- Define cache key conventions.

### Phase 2: Booking and Availability

- Add short-lived availability caching.
- Implement targeted invalidation.
- Test booking-related cache updates.
- Measure availability query performance.

### Phase 3: Optimization

- Add caching to expensive search queries.
- Add cache stampede protection where necessary.
- Introduce precomputation for expensive data.
- Monitor cache performance.

---

## 19. Caching Checklist

- [ ] Redis configured.
- [ ] Cache key conventions documented.
- [ ] TTL values defined.
- [ ] Cache invalidation implemented.
- [ ] User-specific cache isolation enforced.
- [ ] Business-specific cache isolation enforced.
- [ ] Availability cache uses short expiration.
- [ ] Booking creation revalidates availability.
- [ ] Cache failure does not break booking integrity.
- [ ] Cache metrics monitored.
- [ ] Cache behavior tested.

---

## 20. Final Guidelines

- Cache frequently accessed, relatively stable data.
- Avoid caching sensitive or rapidly changing information without a clear strategy.
- Use Redis for production caching.
- Use descriptive cache keys.
- Set appropriate expiration times.
- Invalidate related cache entries after updates.
- Keep user and business data isolated.
- Never rely on cached availability to authorize a booking.
- Keep PostgreSQL as the source of truth.
- Measure performance before adding complex caching mechanisms.