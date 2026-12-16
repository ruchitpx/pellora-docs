# Pellora: Distributed Tracing

## 1. Introduction

This document defines the distributed tracing strategy for Pellora.

Distributed tracing helps developers and operators understand how a request or business operation moves through different application components.

Pellora has multiple application layers:

- Angular frontend (`pellora-front`).
- Flutter mobile application (`pellora-app`).
- Django REST backend (`pellora-back`).
- PostgreSQL database.
- Background workers.
- External service integrations.

A single customer action may involve several components. For example, submitting a booking request may involve frontend validation, an API request, backend business logic, database operations, and asynchronous notification processing.

Distributed tracing helps connect these operations so that delays, failures, and bottlenecks can be investigated.

The tracing implementation and observability vendor have not yet been selected. OpenTelemetry-compatible instrumentation is a suitable provider-neutral direction.

---

## 2. Objectives

Distributed tracing should:

1. Follow requests across application boundaries.
2. Identify slow application operations.
3. Locate performance bottlenecks.
4. Investigate API failures.
5. Connect backend operations with database activity.
6. Correlate background tasks with originating requests.
7. Observe external service calls.
8. Support booking workflow investigation.
9. Improve production troubleshooting.
10. Provide context for performance optimization.

---

## 3. What Is Distributed Tracing?

A distributed trace represents the execution path of an operation across one or more services.

A trace contains multiple spans.

- **Trace:** The complete operation being observed.
- **Span:** One unit of work within the operation.
- **Parent span:** The span that initiated another span.
- **Trace ID:** An identifier shared by spans in the same trace.
- **Span ID:** An identifier for an individual span.
- **Attributes:** Additional information describing a span.
- **Events:** Important occurrences recorded during a span.

### Example

A customer submits a booking request.

```mermaid
flowchart TD
    A["Customer Action"] --> B["Angular Booking Page"]
    B --> C["HTTP API Request"]
    C --> D["Django API View"]
    D --> E["Booking Business Logic"]
    E --> F["PostgreSQL Transaction"]
    D --> G["Schedule Notification Task"]
    G --> H["Background Worker"]
    H --> I["Email Provider"]
```

A trace can connect the relevant operations and show their duration and relationships.

---

## 4. Distributed Tracing Architecture

```mermaid
flowchart TB
    subgraph Clients
        ANGULAR["Angular Frontend"]
        FLUTTER["Flutter Mobile"]
    end

    subgraph Backend
        API["Django REST API"]
        SERVICES["Application Services"]
        DB["PostgreSQL"]
        WORKER["Background Workers"]
    end

    subgraph External
        EMAIL["Email Provider"]
        PUSH["Push Provider"]
        STORAGE["File Storage"]
    end

    subgraph Observability
        SDK["Tracing Instrumentation"]
        COLLECTOR["Trace Collector"]
        BACKEND_TRACE["Trace Storage / Backend"]
        UI["Trace Explorer"]
    end

    ANGULAR --> API
    FLUTTER --> API
    API --> SERVICES
    SERVICES --> DB
    SERVICES --> WORKER
    WORKER --> EMAIL
    API --> PUSH
    API --> STORAGE

    ANGULAR -.-> SDK
    FLUTTER -.-> SDK
    API -.-> SDK
    SERVICES -.-> SDK
    WORKER -.-> SDK

    SDK --> COLLECTOR
    COLLECTOR --> BACKEND_TRACE
    BACKEND_TRACE --> UI
```

This is a logical architecture. Actual instrumentation libraries, collectors, storage, and trace exploration tools depend on the selected observability platform.

---

## 5. Trace Context Propagation

Trace context allows different application components to participate in the same trace.

### HTTP Propagation

When supported, use the W3C Trace Context standard.

Common headers include:

- `traceparent`
- `tracestate`

These headers allow trace identifiers and parent relationships to be propagated between services.

### Example Request Flow

1. Angular sends an API request.
2. The request carries valid trace context.
3. Django extracts or establishes trace context.
4. Backend operations create child spans.
5. Database instrumentation records relevant operations.
6. Background task scheduling propagates trace context where appropriate.
7. Workers create spans associated with the asynchronous operation.
8. External requests create additional spans.

### Security Requirements

- Trace headers must never be treated as authentication credentials.
- Validate incoming trace context.
- Do not trust trace identifiers for authorization.
- Avoid placing personal information in tracing baggage.
- Do not propagate arbitrary sensitive metadata.

---

## 6. Trace Naming and Span Conventions

Consistent naming improves trace search and analysis.

### Recommended Span Names

| Operation | Suggested Span Name |
|---|---|
| API request | `HTTP POST /api/v1/bookings` |
| Booking processing | `booking.create` |
| Availability check | `booking.check_availability` |
| Database operation | `db.query` |
| Notification scheduling | `notification.schedule` |
| Email submission | `email.submit` |
| Push submission | `push.submit` |
| File upload | `storage.upload` |
| Background task | `task.send_booking_notification` |

Use stable operation names rather than dynamically inserting customer or booking identifiers into span names.

### Span Attributes

Potential attributes include:

- Service name.
- Service version.
- Environment.
- HTTP method.
- HTTP route.
- HTTP response status.
- Database system.
- Task category.
- External integration name.
- Error category.

Use standard semantic conventions where available.

---

## 7. Backend Tracing

The Django backend should be the primary source of server-side tracing.

### Instrumentation Scope

Trace:

- Incoming HTTP requests.
- Django request processing.
- Application service execution.
- Database operations.
- Background task scheduling.
- External API requests.
- File storage operations.
- Exception paths.

### Example Trace

```text
Trace: booking.create

HTTP POST /api/v1/bookings
  |
  +-- authentication.validate
  |
  +-- booking.create
  |     |
  |     +-- booking.validate_service
  |     |
  |     +-- booking.check_availability
  |     |     |
  |     |     +-- db.query
  |     |
  |     +-- booking.persist
  |           |
  |           +-- db.transaction
  |
  +-- notification.schedule
```

This is an illustrative trace structure, not a finalized implementation.

### Backend Requirements

- Instrument Django request processing.
- Capture application service boundaries.
- Monitor database operations.
- Trace external requests.
- Record exceptions safely.
- Propagate trace context to background tasks where supported.

Avoid creating unnecessary spans for every small internal function.

---

## 8. Frontend Tracing

Angular frontend tracing can help identify delays between user actions and backend responses.

### Instrumentation Scope

Monitor:

- Page navigation.
- Critical user interactions.
- HTTP requests.
- API response duration.
- Failed requests.
- Booking workflow operations.
- Important frontend exceptions.

### Example User Journey

```text
Customer opens booking page
  |
  +-- Load provider information
  |
  +-- Load available services
  |
  +-- Select service
  |
  +-- Request available slots
  |
  +-- Submit booking
        |
        +-- Backend API request
```

### Frontend Requirements

- Capture important navigation and interaction timings.
- Connect HTTP requests to backend traces where supported.
- Record application version.
- Avoid capturing sensitive form values.
- Remove personal information from URLs and attributes.
- Apply sampling to high-volume client telemetry where appropriate.

Frontend instrumentation should not collect unnecessary user behavior.

---

## 9. Mobile Tracing

The Flutter application should support tracing for important API operations and customer workflows.

### Instrumentation Scope

Trace:

- Application startup where useful.
- API requests.
- Authentication operations.
- Booking workflows.
- Availability requests.
- File uploads.
- Notification-related backend requests.
- External service interactions, if introduced.

### Mobile Requirements

- Include application version.
- Include platform and OS information where appropriate.
- Propagate trace context through Dio requests where supported.
- Avoid logging authentication tokens.
- Avoid including customer information in span attributes.
- Handle temporary network failures.
- Limit telemetry collection in offline conditions.

Mobile tracing should be designed to avoid excessive battery, network, and storage consumption.

---

## 10. Database Tracing

Database spans help identify slow or problematic database operations.

Pellora uses PostgreSQL as its primary database.

### Monitoring Scope

Trace or observe:

- Query execution duration.
- Transaction duration.
- Database connection acquisition.
- Lock waits.
- Slow queries.
- Database errors.
- Connection pool delays.

### Booking Operations

Database tracing is particularly useful for:

- Availability checks.
- Booking creation.
- Booking updates.
- Overlapping booking prevention.
- Transaction failures.
- Lock contention.

### Privacy and Security

Database spans should not expose:

- Passwords.
- Authentication tokens.
- Full personal records.
- Sensitive SQL parameters.
- Private customer information.

Prefer query operation names or normalized statements over raw parameter values.

---

## 11. Background Task Tracing

Background tasks introduce asynchronous boundaries into the trace.

For example, booking creation may schedule a notification task that executes later.

### Trace Relationship

```mermaid
flowchart TD
    A["Booking API Request"] --> B["Create Booking"]
    B --> C["Schedule Notification"]
    C -. "Trace Context" .-> D["Background Worker"]
    D --> E["Build Notification"]
    E --> F["Submit to Email Provider"]
```

### Requirements

- Propagate trace context when scheduling tasks.
- Record task identifiers.
- Record task category.
- Trace task execution.
- Record retry attempts.
- Connect task spans to the originating operation where appropriate.
- Handle traces that continue after the original HTTP request ends.

### Long-Running Operations

For delayed tasks, a span may execute much later than the originating request.

Do not keep an HTTP request span open while waiting for a background task.

Use appropriate parent-child relationships or span links depending on the asynchronous execution model.

---

## 12. External Integration Tracing

External requests should be represented as spans where instrumentation supports it.

Potential integrations include:

- Email provider.
- Firebase Cloud Messaging.
- File storage.
- Maps APIs in the future.
- Payment gateway in the future.

### External Request Attributes

Record:

- Integration name.
- Operation.
- Request duration.
- Response status.
- Error category.
- Retry attempt where relevant.

### Trace Boundaries

Tracing should stop at the external service boundary unless the provider supports trace context propagation.

Do not assume that Pellora can inspect internal processing inside a third-party service.

### Sensitive Data

Do not attach:

- API keys.
- Authorization headers.
- Full request payloads.
- Private file URLs.
- Payment credentials.
- Customer contact information.

---

## 13. Booking Workflow Tracing

Booking is one of Pellora's most important business workflows.

Tracing should make it possible to understand how booking operations execute across application layers.

### Booking Creation

A booking creation trace may contain:

1. Incoming API request.
2. Authentication.
3. Permission validation.
4. Service validation.
5. Provider availability lookup.
6. Conflict prevention.
7. Database transaction.
8. Booking persistence.
9. Event or notification scheduling.
10. API response.

### Booking Status Changes

Pellora supports these booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Important status transitions should be observable.

### Booking Locations

Pellora supports:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Trace attributes may record the booking location category when it is useful and does not expose private address information.

### Important Rule

The backend remains the source of truth for booking state and availability.

Tracing observes operations; it must never change business behavior or determine booking validity.

---

## 14. Trace Sampling

Tracing every operation can create significant storage and processing overhead.

Sampling controls which traces are retained.

### Sampling Strategies

**Head-based sampling**

The sampling decision is made when the trace starts.

Advantages:

- Lower overhead.
- Predictable collection volume.
- Suitable for high-volume systems.

**Tail-based sampling**

The decision is made after trace data is collected.

Advantages:

- Can retain slow or failed traces.
- Can prioritize unusual operations.
- Supports more useful incident investigation.

### Recommended Approach

Start with a conservative sampling configuration.

Consider retaining a higher proportion of:

- Failed traces.
- Slow traces.
- Critical booking operations.
- External integration failures.
- Production incidents.

The exact sampling strategy should be calibrated using actual traffic and observability costs.

Do not sample required security audit records or critical business records as a substitute for durable event storage.

---

## 15. Error and Exception Tracing

Exceptions should be associated with the relevant span when supported.

### Recommended Information

- Error status.
- Exception category.
- Safe error message.
- Relevant service name.
- Trace ID.
- Span ID.
- Operation name.

### Error Handling Requirements

- Record exceptions at the appropriate boundary.
- Avoid recording the same exception repeatedly.
- Preserve stack traces in protected diagnostic systems.
- Return safe API errors to clients.
- Avoid including personal information in exception messages.
- Do not expose internal trace details unnecessarily.

A trace error does not automatically indicate a customer-visible failure. Some errors may be handled through valid fallback or retry behavior.

---

## 16. Trace-to-Log Correlation

Logs and traces should work together.

A log entry should include trace identifiers when a trace is active.

### Example

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "ERROR",
  "service": "pellora-back",
  "event": "booking_processing_failed",
  "trace_id": "example-trace-id",
  "span_id": "example-span-id",
  "error_code": "BOOKING_PROCESSING_ERROR"
}
```

This allows an operator to:

1. Find an error in logs.
2. Open the associated trace.
3. Inspect the execution path.
4. Identify the slow or failed operation.
5. Review related service activity.

Do not use trace IDs as secrets or access-control tokens.

---

## 17. Trace-to-Metrics Correlation

Metrics provide aggregated system behavior, while traces provide details about individual operations.

Useful relationships include:

| Metric | Trace Investigation |
|---|---|
| API latency increase | Identify slow request spans |
| Database latency increase | Inspect database spans |
| Booking failures increase | Inspect booking traces |
| Email failures increase | Inspect provider request spans |
| Background task delays | Inspect task execution traces |
| High error rate | Identify failing service boundaries |

Where supported, use trace exemplars or equivalent correlation features to connect metric observations to representative traces.

---

## 18. Trace Storage and Retention

Tracing data should have an explicit storage and retention policy.

### Requirements

- Store traces in approved observability infrastructure.
- Apply retention limits.
- Restrict access.
- Protect trace data.
- Monitor storage consumption.
- Apply sampling.
- Avoid storing sensitive attributes.
- Support incident investigation.

Trace retention may differ from application log and audit record retention.

The retention period should reflect diagnostic needs, privacy considerations, and operational cost.

---

## 19. Distributed Tracing Security

Tracing data may contain internal architecture and operational information.

Security requirements include:

- Do not record passwords or tokens.
- Do not include API keys.
- Do not record full request bodies.
- Avoid personal information in span attributes.
- Validate incoming trace context.
- Restrict access to trace storage.
- Protect collector endpoints.
- Use encrypted transport where appropriate.
- Apply retention policies.
- Review instrumentation for accidental data exposure.

Tracing must not become a channel for collecting unnecessary customer information.

---

## 20. Performance Considerations

Instrumentation should provide useful visibility without significantly affecting application performance.

Recommendations:

- Use standard instrumentation libraries.
- Avoid excessive custom spans.
- Use sampling.
- Avoid expensive attribute generation.
- Avoid capturing large payloads.
- Use asynchronous export where supported.
- Configure bounded queues and buffers.
- Monitor collector performance.
- Prevent telemetry failures from blocking booking operations.

If the tracing collector is unavailable, normal application operations should continue whenever possible.

---

## 21. Dashboards and Trace Exploration

Useful tracing dashboards should support investigation by service, operation, and business workflow.

### Service Overview

Display:

- Request volume.
- Average latency.
- P95 and P99 latency.
- Error rate.
- Service dependency map.

### API Trace Dashboard

Display:

- Slow endpoints.
- Failed requests.
- Request duration distribution.
- Database time.
- External dependency time.

### Booking Trace Dashboard

Display:

- Booking creation duration.
- Availability lookup duration.
- Booking transaction duration.
- Notification scheduling duration.
- Booking-related failures.

### Background Task Dashboard

Display:

- Task execution duration.
- Failed task traces.
- Retry-related traces.
- External provider call duration.

### Integration Dashboard

Display:

- Provider request duration.
- Timeout events.
- Failed provider requests.
- Dependency latency.

---

## 22. Alerting and Investigation

Distributed tracing is primarily diagnostic. Metrics and health checks should generally drive threshold-based alerts.

Tracing can provide the detail needed to investigate an alert.

### Investigation Workflow

1. Identify an alert or reported failure.
2. Open the relevant service dashboard.
3. Locate the affected time range.
4. Find representative failed or slow traces.
5. Inspect the span hierarchy.
6. Identify the slow or failing component.
7. Open related logs using trace identifiers.
8. Check dependency and database health.
9. Identify the root cause.
10. Implement and verify a correction.

### Example Investigation

If booking creation becomes slow:

- Inspect API request duration.
- Compare application processing time.
- Check availability lookup spans.
- Inspect PostgreSQL query duration.
- Review lock waits.
- Inspect notification scheduling.
- Compare with recent deployments.

This helps distinguish application problems from database or external dependency problems.

---

## 23. Implementation Recommendations

### Phase 1: Foundation

- Define tracing conventions.
- Select an OpenTelemetry-compatible approach.
- Instrument Django requests.
- Instrument important database operations.
- Add trace IDs to structured logs.
- Establish secure trace collection.

### Phase 2: Cross-Service Tracing

- Instrument Angular HTTP requests where appropriate.
- Instrument Flutter API requests where appropriate.
- Propagate trace context.
- Instrument background workers.
- Instrument external service calls.
- Build trace exploration dashboards.

### Phase 3: Advanced Observability

- Introduce tail-based sampling where justified.
- Correlate traces with metrics.
- Improve booking workflow traces.
- Add service dependency visualization.
- Optimize instrumentation overhead.
- Review privacy and retention policies.

---

## 24. Distributed Tracing Checklist

### Instrumentation

- [ ] Backend request tracing is enabled.
- [ ] Important backend service operations are traced.
- [ ] Database operations are observable.
- [ ] Background tasks are traced.
- [ ] External requests are traced.
- [ ] Frontend tracing is configured where appropriate.
- [ ] Mobile tracing is configured where appropriate.

### Propagation

- [ ] Trace context propagation is supported.
- [ ] Incoming trace headers are validated.
- [ ] Internal services propagate trace context.
- [ ] Background tasks preserve relevant trace relationships.
- [ ] Trace identifiers are not used for authorization.

### Security

- [ ] Credentials are excluded.
- [ ] Sensitive payloads are not recorded.
- [ ] Personal information is minimized.
- [ ] Collector endpoints are protected.
- [ ] Trace storage access is restricted.

### Operations

- [ ] Sampling is configured.
- [ ] Trace storage retention is defined.
- [ ] Logs include trace identifiers.
- [ ] Metrics can link to traces where supported.
- [ ] Dashboards support investigation.
- [ ] Telemetry failures do not interrupt critical operations.

### Business Workflows

- [ ] Booking creation is observable.
- [ ] Availability checks are observable.
- [ ] Booking status transitions are traceable.
- [ ] Notification scheduling is observable.
- [ ] External integration calls are identifiable.

---

## 25. Related Documentation

### Monitoring

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [Background Task Monitoring](background-task-monitoring.md)
- [External Integration Monitoring](external-integration-monitoring.md)
- [Logging Strategy](logging-strategy.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)

### Backend

- [API Standards](../backend/api-standards.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Error Handling and Logging](../backend/error-handling-and-logging.md)
- [Performance and Optimization](../backend/performance-and-optimization.md)
- [Management Commands and Tasks](../backend/management-commands-and-tasks.md)

### DevOps

- [Monitoring and Logging](../devops/monitoring-and-logging.md)
- [Infrastructure Architecture](../devops/infrastructure-architecture.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

## 26. Maintenance

Review distributed tracing whenever:

- A new backend service is introduced.
- A new external integration is added.
- Background processing changes.
- API architecture changes.
- Database performance issues occur.
- Observability infrastructure changes.
- Privacy requirements change.
- Production incidents reveal tracing gaps.

Distributed tracing should help Pellora understand how operations move through its system, identify performance bottlenecks, and investigate failures without affecting application correctness or customer privacy.