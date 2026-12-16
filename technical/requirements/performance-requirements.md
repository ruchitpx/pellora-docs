# Performance Requirements

## 1. Purpose

This document defines performance requirements for Pellora.

The goal is to ensure that customers, providers, staff, and administrators can use the platform efficiently, particularly during service discovery, availability searches, booking creation, and booking management.

Performance must be evaluated across the complete application architecture:

- Angular web application.
- Flutter mobile application.
- Django and Django REST Framework backend.
- PostgreSQL database.
- Background processing.
- External integrations.
- Infrastructure and network communication.

Performance targets must be validated through measurement rather than assumed from development environments.

## 2. Scope

Performance requirements cover:

- API response times.
- Database query performance.
- Provider and service discovery.
- Availability calculation.
- Booking creation and concurrency.
- Frontend rendering.
- Mobile application responsiveness.
- Background task execution.
- External integration latency.
- Resource utilization.
- Scalability.
- Caching.
- Performance monitoring.

## 3. Requirement Identification

Performance requirements use the identifier format:

`PERF-<CATEGORY>-<NUMBER>`

Examples:

- `PERF-API-001`
- `PERF-DB-001`
- `PERF-BOOK-001`
- `PERF-WEB-001`
- `PERF-MOBILE-001`

Each requirement should include:

- Requirement ID.
- Description.
- Priority.
- Status.
- Measurement method.
- Acceptance criteria.
- Related test cases.

## 4. Performance Principles

### 4.1 User-Centered Performance

Performance should be evaluated from the user's perspective.

Important user journeys include:

- Opening the application.
- Browsing providers.
- Searching services.
- Viewing provider details.
- Checking availability.
- Creating a booking.
- Viewing booking history.
- Managing appointments.
- Updating provider schedules.

### 4.2 Backend Efficiency

The backend should process requests efficiently without unnecessary database queries, repeated calculations, or blocking operations.

### 4.3 Database Efficiency

PostgreSQL queries should use appropriate indexes, bounded result sets, and efficient relationships.

### 4.4 Predictable Performance

Performance should remain acceptable under expected concurrent usage and realistic data volumes.

### 4.5 Correctness Before Speed

Performance optimizations must not compromise:

- Booking correctness.
- Availability accuracy.
- Authorization.
- Data integrity.
- Payment correctness when introduced.
- Historical booking records.

Caching and asynchronous processing must not become alternative sources of truth for critical business state.

## 5. API Performance Requirements

### PERF-API-001 — API Response Time

**Priority:** Must Have  
**Status:** Proposed

The backend should respond within agreed performance targets for ordinary API requests.

Acceptance criteria:

- API response times are measured.
- Latency is tracked using percentiles, including p50, p95, and p99.
- Slow endpoints are identified.
- Performance targets are documented for important endpoint categories.
- Production measurements are reviewed regularly.

Illustrative initial targets for planning:

| Endpoint Category | Proposed p95 Target |
|---|---:|
| Authentication | 500 ms |
| Customer profile | 400 ms |
| Provider listing | 700 ms |
| Service listing | 700 ms |
| Booking history | 700 ms |
| Booking details | 500 ms |
| Booking creation | 1,000 ms |
| Availability search | 1,000 ms |
| Administrative listing | 1,000 ms |

These values are provisional engineering targets, not measured results or production guarantees. They must be validated against realistic workloads and infrastructure.

### PERF-API-002 — Efficient API Responses

**Priority:** Must Have  
**Status:** Proposed

API responses should include only the information required by the requesting client.

Acceptance criteria:

- Unnecessary fields are excluded.
- Related objects are not expanded without justification.
- Large collections use pagination.
- Sensitive information is not included in public responses.
- Response payload sizes are monitored.
- Different endpoints avoid returning unnecessarily large nested structures.

### PERF-API-003 — Pagination

**Priority:** Must Have  
**Status:** Proposed

List endpoints must support pagination where result sets can grow significantly.

Acceptance criteria:

- Pagination is applied consistently.
- Default and maximum page sizes are configured.
- Large unbounded responses are avoided.
- Ordering is deterministic.
- Filtering is applied efficiently.
- Authorization is enforced before results are returned.

### PERF-API-004 — Concurrent API Requests

**Priority:** Should Have  
**Status:** Proposed

The backend should support concurrent client requests without unnecessary resource contention.

Acceptance criteria:

- Concurrent requests are tested.
- Database connection usage is monitored.
- Long-running requests are investigated.
- Resource-intensive operations do not block unrelated ordinary requests unnecessarily.
- Rate limits protect critical resources.

## 6. Database Performance Requirements

### PERF-DB-001 — Query Efficiency

**Priority:** Must Have  
**Status:** Proposed

Database queries must be designed and monitored for efficient execution.

Acceptance criteria:

- Slow queries are identified.
- Query plans are reviewed for expensive operations.
- Appropriate indexes are maintained.
- Unnecessary full-table scans are investigated.
- Query execution time is measured.
- ORM queries are reviewed for efficiency.

### PERF-DB-002 — N+1 Query Prevention

**Priority:** Must Have  
**Status:** Proposed

The backend should avoid unnecessary repeated queries when retrieving related records.

Acceptance criteria:

- Django ORM relationship loading is reviewed.
- `select_related()` is used for appropriate single-valued relationships.
- `prefetch_related()` is used for appropriate multi-valued relationships.
- Query counts are checked in important API tests.
- Unnecessary nested serialization queries are avoided.

### PERF-DB-003 — Database Indexing

**Priority:** Must Have  
**Status:** Proposed

Frequently queried fields must be evaluated for indexing.

Potential indexing areas include:

- Booking identifiers.
- Customer relationships.
- Provider relationships.
- Staff relationships.
- Booking status.
- Appointment start time.
- Service category.
- Notification recipient and read status.
- Creation timestamps.

Acceptance criteria:

- Indexes support actual query patterns.
- Index usage is reviewed.
- Unnecessary indexes are avoided.
- Index changes are managed through migrations.
- Booking conflict protection remains intact.

### PERF-DB-004 — Connection Management

**Priority:** Must Have  
**Status:** Proposed

Database connections must be managed efficiently.

Acceptance criteria:

- Connection usage is monitored.
- Connection limits are configured appropriately.
- Persistent connections are evaluated against deployment architecture.
- Connection exhaustion is detected.
- Application instances do not exceed database capacity.
- Connection pooling is evaluated where justified.

No specific connection-pooling product has been selected.

### PERF-DB-005 — Database Growth

**Priority:** Should Have  
**Status:** Proposed

The database should support growth in users, providers, services, bookings, and notifications.

Acceptance criteria:

- Table growth is monitored.
- Index size is monitored.
- Query performance is reviewed as data grows.
- Retention policies are defined.
- Archival strategies are evaluated when necessary.
- Database capacity planning uses measured trends.

## 7. Provider and Service Discovery Performance

### PERF-DISC-001 — Provider Listing

**Priority:** Must Have  
**Status:** Proposed

Provider discovery should return results efficiently.

Acceptance criteria:

- Results are paginated.
- Search fields are indexed where appropriate.
- Inactive or ineligible providers are excluded according to business rules.
- Response payloads remain bounded.
- Filtering and sorting are optimized.

### PERF-DISC-002 — Service Listing

**Priority:** Must Have  
**Status:** Proposed

Service discovery should remain responsive as the service catalog grows.

Acceptance criteria:

- Service results are paginated.
- Category filtering is efficient.
- Provider relationships are retrieved efficiently.
- Unpublished or inactive services are excluded from public results.
- Search behavior is consistent across clients.

### PERF-DISC-003 — Search Performance

**Priority:** Should Have  
**Status:** Proposed

Search functionality should perform efficiently for supported search criteria.

Acceptance criteria:

- Search fields are explicitly defined.
- Search queries use suitable database techniques.
- Search result limits are enforced.
- Unnecessary wildcard searches are avoided.
- Search performance is measured with realistic data.

A dedicated search engine is not currently selected or required.

## 8. Availability Performance Requirements

### PERF-AVAIL-001 — Availability Calculation

**Priority:** Must Have  
**Status:** Proposed

Availability calculations must complete within an agreed response-time target.

Acceptance criteria:

- Availability queries use bounded date ranges.
- Provider and staff schedules are retrieved efficiently.
- Existing active bookings are considered.
- Service duration is included in slot validation.
- Location eligibility is considered where applicable.
- Database queries are optimized.
- Calculation performance is monitored.

### PERF-AVAIL-002 — Availability Query Bounds

**Priority:** Must Have  
**Status:** Proposed

Availability requests must be constrained to reasonable search ranges.

Acceptance criteria:

- Maximum query date ranges are configurable.
- Excessively broad requests are rejected or constrained.
- Large slot collections are bounded.
- Timezone conversion is performed consistently.
- Invalid date ranges are rejected.

### PERF-AVAIL-003 — Availability Caching

**Priority:** Could Have  
**Status:** Proposed

The system may cache availability results to improve read performance.

Acceptance criteria:

- Cache entries have controlled expiration.
- Cache keys include relevant provider, staff, service, date, and location context.
- Schedule changes invalidate or bypass affected cached results.
- Booking creation always revalidates availability.
- Cached data is never treated as authoritative.

### PERF-AVAIL-004 — Concurrent Availability Requests

**Priority:** Should Have  
**Status:** Proposed

The system should handle concurrent availability searches efficiently.

Acceptance criteria:

- Concurrent read requests are tested.
- Database load is monitored.
- Cache behavior is evaluated.
- Expensive repeated calculations are minimized.
- Booking correctness is not weakened by optimization.

## 9. Booking Performance Requirements

### PERF-BOOK-001 — Booking Creation

**Priority:** Must Have  
**Status:** Proposed

Booking creation should complete efficiently while preserving transactional correctness.

Acceptance criteria:

- Booking creation uses an appropriate database transaction.
- Required validation is performed efficiently.
- Service price and duration are derived from authoritative backend data.
- Availability is revalidated during creation.
- Booking conflict protection remains effective.
- Unnecessary external API calls do not block the critical transaction.
- Performance is measured under concurrent requests.

### PERF-BOOK-002 — Booking Conflict Protection

**Priority:** Must Have  
**Status:** Proposed

The system must preserve booking conflict prevention under concurrent load.

Acceptance criteria:

- PostgreSQL exclusion constraints using `btree_gist` protect active booking intervals per staff member.
- The application handles constraint violations safely.
- Concurrent booking attempts are tested using PostgreSQL.
- Only valid non-conflicting bookings are committed.
- Error responses communicate booking conflicts clearly.

The relevant active statuses are expected to include `requested` and `confirmed`, subject to the finalized booking policy.

### PERF-BOOK-003 — Booking History

**Priority:** Should Have  
**Status:** Proposed

Booking history must remain efficient as customer and provider activity grows.

Acceptance criteria:

- Booking history is paginated.
- Queries use appropriate relationship and date indexes.
- Related service and provider data is retrieved efficiently.
- Large histories do not create unbounded responses.
- Historical booking snapshots are preserved.

### PERF-BOOK-004 — Booking State Transitions

**Priority:** Should Have  
**Status:** Proposed

Booking state changes should complete efficiently.

Acceptance criteria:

- State transitions use transactional updates.
- Permission checks are efficient.
- Audit records are created reliably.
- Notification delivery does not unnecessarily block the booking transaction.
- Concurrent state changes are handled safely.

## 10. Frontend Performance Requirements

### PERF-WEB-001 — Initial Application Load

**Priority:** Must Have  
**Status:** Proposed

The Angular web application should load efficiently on supported devices and networks.

Acceptance criteria:

- Production builds use optimized compilation.
- Unnecessary JavaScript is minimized.
- Large features are lazy-loaded where appropriate.
- Static assets are compressed.
- Asset caching is configured.
- Initial loading performance is measured.

### PERF-WEB-002 — Core Web Vitals

**Priority:** Should Have  
**Status:** Proposed

The web application should be evaluated using Core Web Vitals.

Metrics include:

| Metric | Recommended Good Threshold |
|---|---:|
| Largest Contentful Paint (LCP) | ≤ 2.5 seconds |
| Interaction to Next Paint (INP) | ≤ 200 ms |
| Cumulative Layout Shift (CLS) | ≤ 0.1 |

These are recommended web performance thresholds, not guaranteed Pellora measurements.

Acceptance criteria:

- Metrics are measured on representative pages.
- Performance regressions are investigated.
- Important booking journeys are included.
- Results are reviewed across supported devices and networks.

### PERF-WEB-003 — Route and Component Performance

**Priority:** Should Have  
**Status:** Proposed

Angular routes and components should render efficiently.

Acceptance criteria:

- Lazy loading is used where beneficial.
- Unnecessary component re-rendering and change detection work are reduced.
- Large lists use appropriate rendering strategies.
- Images are optimized.
- Heavy computations do not block the main thread unnecessarily.

### PERF-WEB-004 — Frontend Network Efficiency

**Priority:** Should Have  
**Status:** Proposed

The web application should minimize unnecessary network requests.

Acceptance criteria:

- Duplicate requests are avoided where appropriate.
- API responses are reused when safe.
- Request cancellation is supported where appropriate.
- Large payloads are avoided.
- Loading states communicate ongoing operations.

## 11. Mobile Performance Requirements

### PERF-MOBILE-001 — Application Startup

**Priority:** Must Have  
**Status:** Proposed

The Flutter application should start efficiently.

Acceptance criteria:

- Startup performance is measured.
- Unnecessary initialization is deferred.
- Large resources are not loaded before required.
- Startup errors are monitored.
- Performance is evaluated on representative Android and iOS devices.

### PERF-MOBILE-002 — Screen Responsiveness

**Priority:** Must Have  
**Status:** Proposed

Mobile screens should respond smoothly to user interaction.

Acceptance criteria:

- Scrolling remains responsive.
- Large lists use efficient rendering.
- Heavy computations do not block the UI isolate unnecessarily.
- Network requests do not block the interface.
- Loading, empty, and error states are implemented.

### PERF-MOBILE-003 — Network Efficiency

**Priority:** Should Have  
**Status:** Proposed

The Flutter application should use network resources efficiently.

Acceptance criteria:

- API calls are minimized where appropriate.
- Large responses are avoided.
- Images are resized or cached appropriately.
- Retry behavior is controlled.
- Unnecessary background polling is avoided.

### PERF-MOBILE-004 — Mobile Resource Usage

**Priority:** Should Have  
**Status:** Proposed

The mobile application should manage device resources efficiently.

Acceptance criteria:

- Memory usage is monitored.
- Unnecessary background activity is avoided.
- Image and media resources are released appropriately.
- Battery-intensive operations are minimized.
- Performance is tested on lower-capability supported devices.

## 12. Background Processing Performance

### PERF-TASK-001 — Asynchronous Processing

**Priority:** Should Have  
**Status:** Proposed

Operations that do not require an immediate response should be processed asynchronously where appropriate.

Potential tasks include:

- Email delivery.
- Push notifications.
- Reminder scheduling.
- Image processing.
- Report generation.
- Payment webhook processing when introduced.

Acceptance criteria:

- Long-running work does not unnecessarily block user-facing requests.
- Background task execution is monitored.
- Failures can be retried safely.
- Tasks are idempotent where appropriate.
- Booking transactions remain independent of notification delivery.

The background task framework has not been selected.

### PERF-TASK-002 — Queue Processing

**Priority:** Should Have  
**Status:** Proposed

If a task queue is introduced, queue processing must remain measurable and controlled.

Acceptance criteria:

- Queue depth is monitored.
- Task waiting time is measured.
- Task execution time is recorded.
- Failed tasks can be investigated.
- Retry behavior is bounded.
- Queue capacity is reviewed against workload.

### PERF-TASK-003 — Scheduled Tasks

**Priority:** Should Have  
**Status:** Proposed

Scheduled operations should execute reliably within their expected time windows.

Acceptance criteria:

- Scheduled task execution is monitored.
- Duplicate execution is handled safely.
- Missed executions can be detected.
- Reminder timing respects the provider or business timezone.
- Scheduled operations do not create duplicate notifications.

## 13. External Integration Performance

### PERF-INT-001 — Integration Timeouts

**Priority:** Must Have  
**Status:** Proposed

External requests must use bounded timeouts.

Acceptance criteria:

- Connection and response timeouts are configured.
- Timeouts are appropriate to the operation.
- Unresponsive services do not block application workers indefinitely.
- Timeout events are monitored.

### PERF-INT-002 — Integration Latency Monitoring

**Priority:** Should Have  
**Status:** Proposed

The system should measure external integration latency.

Acceptance criteria:

- Request duration is recorded.
- Slow integrations can be identified.
- Success and failure rates are monitored.
- Metrics are separated by integration.
- Sensitive request and response data is excluded from monitoring.

### PERF-INT-003 — Integration Failure Isolation

**Priority:** Must Have  
**Status:** Proposed

External integration delays should not unnecessarily degrade core platform operations.

Acceptance criteria:

- Notification delivery is asynchronous where appropriate.
- Retry behavior is bounded.
- Circuit breakers may be used where justified.
- Core booking operations do not depend on unrelated external service availability.
- Failed integrations can recover without losing required events.

## 14. Caching Requirements

### PERF-CACHE-001 — Appropriate Cache Usage

**Priority:** Should Have  
**Status:** Proposed

Caching should be used where it provides measurable performance benefits.

Potential cache candidates:

- Public service categories.
- Public provider information.
- Public service listings.
- Static configuration.
- Frequently accessed reference data.
- Selected availability results.

Acceptance criteria:

- Cache usage is justified by measured needs.
- Cache keys include relevant context.
- Expiration policies are defined.
- Sensitive information is not shared across users.
- Cache failures do not break core correctness.

### PERF-CACHE-002 — Cache Invalidation

**Priority:** Must Have  
**Status:** Proposed

Cached information must be invalidated or refreshed when relevant source data changes.

Acceptance criteria:

- Service updates invalidate affected cached information.
- Provider status changes affect public visibility.
- Schedule changes refresh relevant availability data.
- Cache expiration is configured.
- Stale cache data cannot authorize booking creation.

### PERF-CACHE-003 — Cache Failure Handling

**Priority:** Should Have  
**Status:** Proposed

The platform should remain functionally correct if a cache becomes unavailable.

Acceptance criteria:

- Cache failures are detected.
- Critical operations can use authoritative database reads.
- Cache outages do not bypass authorization.
- Cache recovery does not create inconsistent booking data.

## 15. Scalability Requirements

### PERF-SCALE-001 — Application Scalability

**Priority:** Should Have  
**Status:** Proposed

The backend should support horizontal scaling where deployment architecture allows it.

Acceptance criteria:

- Application instances do not depend on local-only critical state.
- Shared infrastructure is used where required.
- Database connection capacity is considered.
- Background processing can scale independently where appropriate.
- Session and cache architecture supports multiple instances.

### PERF-SCALE-002 — Database Scalability

**Priority:** Should Have  
**Status:** Proposed

The database architecture should support increasing data volume and transaction load.

Acceptance criteria:

- Query performance is measured over realistic datasets.
- Index growth is monitored.
- Connection capacity is planned.
- Expensive queries are optimized.
- Scaling decisions are based on measured bottlenecks.

### PERF-SCALE-003 — Media Scalability

**Priority:** Should Have  
**Status:** Proposed

Media storage and delivery should support growth in provider and service images.

Acceptance criteria:

- Large media files are not unnecessarily served through database queries.
- Image optimization is considered.
- Storage capacity is monitored.
- CDN use may be evaluated where appropriate.
- Private media authorization remains intact.

### PERF-SCALE-004 — Growth Planning

**Priority:** Should Have  
**Status:** Proposed

The project should periodically review capacity needs.

Potential growth indicators:

- Active customers.
- Active providers.
- Services.
- Bookings per day.
- Concurrent users.
- API requests.
- Database size.
- Notification volume.
- Uploaded media volume.

Acceptance criteria:

- Growth trends are measured.
- Capacity limits are identified.
- Scaling actions are documented.
- Performance testing is repeated after major architectural changes.

## 16. Performance Monitoring Requirements

### PERF-MON-001 — Performance Metrics

**Priority:** Must Have  
**Status:** Proposed

The platform must collect performance metrics for critical components.

Metrics should include:

- API latency.
- API request volume.
- API error rates.
- Database query latency.
- Database connection usage.
- Availability calculation duration.
- Booking creation duration.
- Frontend rendering performance.
- Mobile startup and screen performance.
- Background task duration.
- Integration latency.

Acceptance criteria:

- Metrics are collected consistently.
- Important performance regressions can be identified.
- Dashboards support investigation.
- Metrics avoid unnecessary personal information.

### PERF-MON-002 — Performance Alerts

**Priority:** Should Have  
**Status:** Proposed

The platform should alert responsible personnel when important performance thresholds are exceeded.

Acceptance criteria:

- Thresholds are based on measured baselines.
- Critical booking workflow degradation triggers alerts.
- Alert noise is controlled.
- Alerts include useful diagnostic context.
- Alert rules are reviewed periodically.

## 17. Performance Testing Requirements

### 17.1 Load Testing

Load tests should simulate expected concurrent usage.

Scenarios include:

- Provider discovery.
- Service discovery.
- Availability searches.
- Booking creation.
- Booking history.
- Provider dashboard usage.
- Notification processing.

Acceptance criteria:

- Tests use realistic data distributions.
- Concurrency levels are documented.
- Response time percentiles are measured.
- Error rates are recorded.
- Resource utilization is monitored.

### 17.2 Stress Testing

Stress tests should identify system behavior beyond expected capacity.

Acceptance criteria:

- Bottlenecks are identified.
- Failure behavior is observed.
- Recovery after load reduction is evaluated.
- Data integrity is verified.
- Booking conflict protection remains effective.

### 17.3 Spike Testing

Spike tests should simulate sudden increases in traffic.

Examples:

- Sudden provider discovery traffic.
- A large number of availability searches.
- Concentrated booking attempts.
- Notification bursts.

Acceptance criteria:

- System degradation is measured.
- Recovery behavior is reviewed.
- Rate limiting is validated.
- Critical workflows remain protected.

### 17.4 Endurance Testing

Endurance tests should evaluate sustained workload behavior.

Acceptance criteria:

- Memory growth is monitored.
- Database connections are monitored.
- Queue growth is monitored.
- Resource leaks are investigated.
- Performance degradation over time is measured.

### 17.5 Client Performance Testing

Angular and Flutter performance should be tested on representative devices and network conditions.

Acceptance criteria:

- Initial loading is measured.
- Important user journeys are profiled.
- Large lists are tested.
- Low-bandwidth behavior is reviewed.
- Memory and responsiveness are evaluated.

## 18. Proposed Initial Performance Targets

The following table provides a starting point for performance planning.

| Area | Proposed Target | Status |
|---|---|---|
| Ordinary API requests | p95 ≤ 700 ms | Proposed |
| Booking creation | p95 ≤ 1 second | Proposed |
| Availability search | p95 ≤ 1 second | Proposed |
| Provider listing | p95 ≤ 700 ms | Proposed |
| Database ordinary queries | p95 ≤ 200 ms | Proposed |
| Web LCP | ≤ 2.5 seconds | Recommended threshold |
| Web INP | ≤ 200 ms | Recommended threshold |
| Web CLS | ≤ 0.1 | Recommended threshold |
| Mobile startup | Target to be established | Pending |
| Background notification processing | Target to be established | Pending |
| Production uptime | Defined in reliability planning | Pending |

These values are planning references. They must not be presented as achieved performance or production service-level commitments.

Final targets depend on:

- Expected traffic.
- Data volume.
- Deployment architecture.
- Geographic distribution.
- External service behavior.
- Device capabilities.
- Budget and operational constraints.

## 19. Performance Acceptance Criteria

Performance readiness requires:

- Critical API endpoints are measured.
- Important database queries are reviewed.
- Provider and service discovery are tested.
- Availability calculations are benchmarked.
- Booking creation is tested under concurrency.
- Database conflict protection remains effective.
- Angular performance is measured.
- Flutter performance is measured when mobile functionality is introduced.
- Background processing is monitored.
- External integration timeouts are configured.
- Caching does not compromise correctness.
- Load and stress testing are performed before major production releases.
- Performance bottlenecks have documented owners and remediation plans.

## 20. Open Performance Decisions

| Decision | Current Status |
|---|---|
| Expected concurrent users | Not finalized |
| Expected daily bookings | Not finalized |
| API latency targets | Proposed; requires validation |
| Database latency targets | Proposed; requires validation |
| Availability search range | Not finalized |
| Maximum pagination size | Defined separately in API planning |
| Cache technology | Not selected |
| Cache expiration values | Not finalized |
| Background task framework | Not selected |
| Queue infrastructure | Not selected |
| CDN provider | Not selected |
| Production hosting capacity | Not selected |
| Mobile startup target | Not finalized |
| Load-testing tool | Not finalized |
| Performance monitoring provider | Not selected |
| Production scaling strategy | Requires deployment planning |

## 21. Related Documentation

- `technical/requirements/non-functional-requirements.md`
- `technical/requirements/availability-requirements.md`
- `technical/requirements/booking-requirements.md`
- `technical/backend/performance-and-optimization.md`
- `technical/frontend/performance-and-optimization.md`
- `technical/mobile/performance-and-optimization.md`
- `technical/database/query-optimization.md`
- `technical/database/indexing-strategy.md`
- `technical/monitoring/metrics-and-dashboards.md`
- `technical/monitoring/api-monitoring.md`
- `technical/monitoring/database-monitoring.md`
- `technical/monitoring/frontend-monitoring.md`
- `technical/monitoring/mobile-monitoring.md`
- `technical/monitoring/background-task-monitoring.md`
- `technical/testing/performance-testing.md`
- `technical/devops/infrastructure-architecture.md`

## 22. Requirement Status Summary

Performance is a cross-cutting quality requirement for Pellora.

The initial focus should be on provider and service discovery, availability searches, booking creation, database efficiency, and responsive user interfaces.

Performance targets must be measured and refined using realistic workloads. No proposed target in this document should be treated as a verified production result.

Optimization must preserve security, booking correctness, and database integrity.