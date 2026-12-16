# Retry and Failure Handling

## 1. Purpose

This document defines how Pellora handles failures when communicating with external services.

External integrations may fail because of network interruptions, provider outages, authentication problems, rate limits, invalid requests, timeouts, or unexpected responses.

Pellora must handle these failures without compromising booking integrity, losing important events, duplicating operations, or exposing sensitive information.

This document covers:

- External API failures.
- Network timeouts.
- Retry policies.
- Exponential backoff.
- Idempotency.
- Circuit breakers.
- Asynchronous processing.
- Dead-letter handling.
- Recovery and reconciliation.
- Monitoring and testing.

## 2. Design principles

Integration failure handling must follow these principles:

1. **Fail safely:** A provider failure must not corrupt Pellora data.
2. **Avoid duplicate operations:** Retried requests must not unintentionally create duplicate business actions.
3. **Use bounded retries:** Never retry indefinitely.
4. **Preserve important events:** Important operations must be recoverable.
5. **Separate business state from provider state:** An external service failure must not automatically change a booking's business status.
6. **Isolate failures:** One provider outage should not bring down unrelated application functionality.
7. **Make failures observable:** Record enough information to diagnose and recover from failures.
8. **Support manual recovery:** Authorized operators should be able to investigate and retry eligible operations.

## 3. Integration failure categories

External integration failures should be classified before applying recovery behavior.

| Failure category | Example | Typical handling |
|---|---|---|
| Network failure | Connection unavailable | Retry with backoff |
| Connection timeout | Provider does not respond | Retry if safe |
| Read timeout | Response takes too long | Verify outcome before retrying |
| Rate limit | HTTP 429 | Respect retry guidance |
| Server error | HTTP 500 or 503 | Retry with bounded backoff |
| Authentication error | HTTP 401 or 403 | Investigate credentials |
| Invalid request | HTTP 400 or 422 | Correct request; do not retry unchanged |
| Resource not found | HTTP 404 | Check resource and operation |
| Conflict | HTTP 409 | Reconcile current state |
| Provider maintenance | Service unavailable | Defer and monitor |
| Invalid response | Malformed JSON | Record failure and investigate |
| Business rejection | Payment declined | Follow business-specific handling |

The exact behavior must follow the external provider's API documentation.

## 4. Failure-handling architecture

Pellora should centralize retry and failure handling within its backend integration layer.

```mermaid
flowchart TD
    A["Business Operation"] --> B["Integration Service"]
    B --> C["External API Adapter"]
    C --> D["External Provider"]
    D --> E{"Request Successful?"}
    E -->|Yes| F["Validate Response"]
    F --> G["Update Internal State"]
    E -->|No| H["Classify Failure"]
    H --> I{"Retryable?"}
    I -->|Yes| J["Schedule Retry"]
    J --> C
    I -->|No| K["Record Failure"]
    K --> L["Alert or Manual Recovery"]
    G --> M["Complete Operation"]
```

### 4.1 Responsibilities

**Business service**

- Initiates the business operation.
- Validates business rules.
- Determines whether the operation can proceed without the external service.
- Maintains the internal business state.

**Integration service**

- Coordinates external communication.
- Applies timeouts and retry policies.
- Handles provider-specific errors.
- Records operation outcomes.

**Provider adapter**

- Builds provider-specific requests.
- Authenticates requests.
- Parses responses.
- Converts provider errors into internal error categories.

**Background worker**

- Executes deferred operations.
- Processes scheduled retries.
- Tracks retry attempts.
- Handles exhausted operations.

**Monitoring system**

- Tracks failures and retry rates.
- Detects prolonged provider outages.
- Alerts operators when intervention is needed.

## 5. Retry eligibility

Not every failure should trigger a retry.

### 5.1 Retryable failures

Common retry candidates include:

- Temporary network failures.
- Connection timeouts.
- Temporary DNS resolution failures.
- HTTP 408 Request Timeout.
- HTTP 429 Too Many Requests.
- HTTP 500 Internal Server Error.
- HTTP 502 Bad Gateway.
- HTTP 503 Service Unavailable.
- HTTP 504 Gateway Timeout.

The provider's documented behavior takes precedence over generic HTTP classifications.

### 5.2 Non-retryable failures

Generally, do not automatically retry:

- Invalid request payloads.
- Missing required fields.
- Invalid credentials.
- Insufficient permissions.
- Unsupported operations.
- Invalid resource identifiers.
- Business validation failures.
- Permanent recipient rejection.

These failures usually require correction, configuration changes, or business-level handling.

### 5.3 Ambiguous outcomes

Some failures occur after the external provider has already processed a request.

For example:

1. Pellora sends a payment request.
2. The provider processes the payment.
3. The network connection fails before Pellora receives the response.

Pellora cannot safely assume that the payment failed.

In these cases:

- Mark the operation as having an uncertain outcome.
- Avoid blindly submitting the same operation again.
- Query the provider using a transaction reference or idempotency key where supported.
- Reconcile the provider's state with Pellora's records.
- Retry only after determining that doing so is safe.

## 6. Timeout configuration

Every external API operation must have an explicit timeout.

Timeouts should be configured separately where appropriate:

- Connection timeout.
- Response/read timeout.
- Overall operation deadline.

Example configuration:

```python
INTEGRATION_TIMEOUTS = {
    "email": {
        "connect": 3,
        "read": 10,
    },
    "push": {
        "connect": 3,
        "read": 10,
    },
    "maps": {
        "connect": 3,
        "read": 8,
    },
}
```

These values are illustrative starting points, not confirmed production settings.

Timeout values should account for:

- Provider response characteristics.
- User-facing latency requirements.
- Worker execution limits.
- Network conditions.
- Provider service-level commitments.

Avoid allowing an external request to block a web request indefinitely.

## 7. Retry strategies

### 7.1 Exponential backoff

Exponential backoff increases the delay between successive retry attempts.

A simplified formula is:

\[
delay = \min(maxDelay,\ baseDelay \times 2^{attempt})
\]

For example:

| Retry attempt | Example delay |
|---|---:|
| 1 | 2 seconds |
| 2 | 4 seconds |
| 3 | 8 seconds |
| 4 | 16 seconds |
| 5 | 32 seconds |

These are illustrative values. Actual retry schedules should be configurable by integration.

### 7.2 Jitter

Jitter introduces a random component into retry delays.

This prevents multiple operations from retrying simultaneously after a provider outage.

A full-jitter strategy can be expressed as:

\[
delay = random(0,\min(maxDelay,\ baseDelay \times 2^{attempt}))
\]

Use an appropriate randomization mechanism in the backend implementation.

### 7.3 Respect provider retry instructions

When a provider returns a `Retry-After` header or equivalent retry instruction:

- Parse and validate the value.
- Respect the provider's documented retry policy.
- Apply an application-level maximum delay.
- Avoid retrying earlier than permitted.
- Record the provider's retry guidance.

### 7.4 Maximum attempts

Every retry policy must define:

- Maximum attempts.
- Maximum elapsed retry duration.
- Maximum delay.
- Retryable error categories.
- Conditions requiring manual intervention.

When the retry limit is reached, mark the operation as exhausted and move it into an appropriate recovery process.

## 8. Idempotency

Idempotency prevents repeated requests from creating duplicate business operations.

It is especially important when network failures make the outcome uncertain.

### 8.1 Operations requiring idempotency

Examples include:

- Payment creation.
- Refund requests.
- Email delivery requests.
- Push notification dispatch.
- Webhook event processing.
- File processing jobs.
- Booking-related external side effects.

### 8.2 Idempotency keys

Generate a stable unique identifier for each logical operation.

Example:

```text
payment:create:booking-12345
notification:booking-confirmed:booking-12345
email:booking-reminder:booking-12345
```

Use opaque identifiers where appropriate and avoid exposing sensitive information in keys.

Where supported, pass the key to the external provider using its documented idempotency mechanism.

### 8.3 Internal idempotency

Even when a provider does not support idempotency keys, Pellora should maintain internal operation records.

Before performing an operation:

1. Look up the existing logical operation.
2. Determine whether it has already completed.
3. Check whether it is currently being processed.
4. Determine whether a retry is allowed.
5. Record the result of the operation.

Database uniqueness constraints should protect against duplicate operation records where appropriate.

### 8.4 Idempotent webhook processing

Webhook events must be processed safely when providers deliver the same event multiple times.

Use:

- Provider event identifiers.
- Unique database constraints.
- Processing state.
- Transactional updates.
- Safe duplicate-event handling.

See `webhook-architecture.md` for webhook-specific behavior.

## 9. Retry queues and background processing

Long-running retries should not block ordinary API requests.

Pellora should use background processing for operations that can be deferred.

Potential background operations include:

- Transactional email delivery.
- Push notification delivery.
- Webhook processing.
- File processing.
- Provider reconciliation.
- Scheduled reminders.

The background task technology has not yet been finalized.

### 9.1 Task lifecycle

A background integration operation may follow this lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Processing --> Succeeded
    Processing --> RetryScheduled
    RetryScheduled --> Processing
    Processing --> Failed
    Failed --> ManualReview
    ManualReview --> RetryScheduled
    Succeeded --> [*]
```

### 9.2 Task records

A retryable operation should store enough information for safe processing.

Suggested fields:

| Field | Description |
|---|---|
| `id` | Internal operation identifier |
| `integration` | Provider or integration name |
| `operation_type` | Logical operation |
| `idempotency_key` | Stable operation key |
| `status` | Current operation state |
| `attempt_count` | Number of attempts |
| `next_retry_at` | Scheduled retry time |
| `last_error_code` | Sanitized error category |
| `provider_reference` | External reference, if available |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |

The exact implementation may use a dedicated integration-operation model or an existing task/outbox system.

Avoid storing unnecessary copies of sensitive request and response payloads.

## 10. Transactional consistency

A common integration problem occurs when Pellora updates its database but fails to dispatch the corresponding external operation.

For example:

1. A booking is confirmed.
2. Pellora saves the booking.
3. Notification dispatch fails.
4. The customer does not receive the confirmation message.

The booking must remain confirmed even if notification delivery fails.

### 10.1 Transactional outbox pattern

For important asynchronous side effects, consider the transactional outbox pattern.

Within one database transaction:

1. Update the business record.
2. Create an outbox event.
3. Commit both changes.

A background worker later reads the outbox event and dispatches the operation.

```mermaid
flowchart TD
    A["Booking Confirmation"] --> B["Database Transaction"]
    B --> C["Update Booking"]
    B --> D["Insert Outbox Event"]
    C --> E["Commit"]
    D --> E
    E --> F["Background Worker"]
    F --> G["External Provider"]
    G --> H["Update Outbox Status"]
```

This prevents a successfully committed business operation from losing its corresponding event merely because the application process failed before dispatch.

### 10.2 Outbox processing requirements

- Process events in bounded batches.
- Claim events safely across workers.
- Use idempotent dispatch.
- Record attempt counts.
- Schedule retries.
- Track exhausted events.
- Support controlled replay.
- Monitor processing delays.

The outbox should be introduced where reliability requirements justify the additional complexity.

## 11. Circuit breaker pattern

A circuit breaker protects Pellora from repeatedly calling a provider that is experiencing sustained failures.

### 11.1 States

A circuit breaker generally has three states:

| State | Behavior |
|---|---|
| Closed | Requests are allowed normally |
| Open | Requests are temporarily blocked |
| Half-open | Limited requests test whether recovery has occurred |

### 11.2 Behavior

When repeated failures exceed a configured threshold:

1. Open the circuit.
2. Stop sending ordinary requests to the provider.
3. Return a controlled failure or defer the operation.
4. Wait for the configured recovery interval.
5. Allow a limited number of test requests.
6. Close the circuit if the provider recovers.

Circuit breaker settings must be configured independently for each integration.

### 11.3 Important considerations

- Do not treat ordinary business rejections as provider outages.
- Avoid opening a circuit because of a single transient failure.
- Ensure half-open requests are limited.
- Keep circuit state observable.
- Avoid making the circuit breaker a single point of failure.

## 12. Integration-specific failure behavior

### 12.1 Email delivery

If email delivery fails:

- Preserve the business operation.
- Record the notification failure.
- Schedule a retry for eligible errors.
- Avoid sending duplicate emails where provider support permits idempotency or delivery reconciliation.
- Track permanent recipient rejection separately.
- Allow authorized operators to investigate exhausted operations.

A successful provider submission does not guarantee delivery to the recipient.

### 12.2 Push notifications

If FCM dispatch fails:

- Preserve booking and account state.
- Retry temporary provider failures.
- Remove invalid device tokens when the provider identifies them.
- Avoid repeatedly retrying permanently invalid tokens.
- Record dispatch outcomes.
- Allow the mobile application to retrieve current information through authenticated APIs.

Push notification delivery is best-effort.

### 12.3 WhatsApp click-to-chat

The initial WhatsApp integration launches a user-controlled click-to-chat link.

Pellora does not control whether the user sends the message or whether WhatsApp delivers it.

If the application cannot open the link:

- Display a safe error.
- Offer a copyable contact number or message where appropriate.
- Preserve the user's booking state.
- Do not mark a message as sent or delivered.

Automated WhatsApp messaging, if introduced later, requires a separate provider integration and retry policy.

### 12.4 File storage

If a storage operation fails:

- Do not mark an upload as complete before confirming successful storage.
- Preserve metadata about pending operations.
- Retry eligible transient failures.
- Avoid creating duplicate objects.
- Reconcile orphaned objects and incomplete uploads.
- Protect file access during recovery.

### 12.5 Maps and location

If a maps provider becomes unavailable:

- Display a controlled error.
- Preserve manually entered address information.
- Use cached results only when appropriate.
- Avoid blocking unrelated booking operations.
- Do not fabricate route, distance, or geocoding results.

### 12.6 Payment gateway

Payment failures require stricter handling because an operation may have an uncertain financial outcome.

Requirements:

- Use provider-supported idempotency keys.
- Persist transaction references.
- Distinguish failed, pending, successful, and uncertain outcomes.
- Verify uncertain transactions with the provider.
- Process payment webhooks idempotently.
- Reconcile internal records against provider records.
- Never repeat a payment solely because the client did not receive a response.

The payment gateway remains unselected, so final retry behavior must follow the chosen provider's documentation.

## 13. Failure states and operation lifecycle

Integration operation states should distinguish temporary failures from permanent failures.

Suggested states:

| Status | Meaning |
|---|---|
| `pending` | Waiting to be processed |
| `processing` | Currently being executed |
| `retry_scheduled` | Waiting for another attempt |
| `succeeded` | Operation completed successfully |
| `failed` | Operation failed permanently or exhausted retries |
| `uncertain` | External outcome cannot yet be confirmed |
| `manual_review` | Requires operator investigation |
| `cancelled` | Operation was intentionally stopped |

These states are for integration operations and must not be confused with Pellora booking statuses.

For example, a failed confirmation email does not change a booking from `confirmed` to `cancelled`.

## 14. Manual recovery and replay

Some failures require operator intervention.

Authorized recovery tools should allow operators to:

- View failed operations.
- Inspect sanitized error details.
- View retry history.
- Check provider references.
- Identify uncertain outcomes.
- Retry eligible operations.
- Mark operations as manually resolved.
- Record recovery actions.

### 14.1 Replay safety

Before replaying an operation:

1. Verify the operation's original business purpose.
2. Check whether the provider already processed it.
3. Verify its current internal state.
4. Confirm the idempotency key.
5. Ensure the operation is still valid.
6. Record the operator and reason for replay.

Manual replay must not bypass authorization or business rules.

### 14.2 Audit requirements

Record:

- Operation identifier.
- Previous state.
- New state.
- Recovery action.
- Operator identifier.
- Timestamp.
- Reason.
- Provider reference, where applicable.

## 15. Monitoring and alerting

Monitor integration reliability continuously.

Recommended metrics include:

| Metric | Purpose |
|---|---|
| Request count | Measures integration usage |
| Success rate | Measures provider operation reliability |
| Failure rate | Detects provider or application problems |
| Timeout count | Identifies slow or unavailable providers |
| Retry count | Measures recovery activity |
| Exhausted operation count | Identifies unresolved failures |
| Queue depth | Detects processing backlogs |
| Queue waiting time | Measures processing delay |
| Circuit breaker state | Shows provider availability protection |
| Uncertain operation count | Identifies operations needing reconciliation |

Suggested alerts:

- Sustained provider failure rate.
- Repeated authentication failures.
- Large retry backlog.
- Excessive queue waiting time.
- Circuit breaker remaining open.
- Growth in exhausted operations.
- Unresolved payment operations.
- Webhook processing backlog.

Thresholds should be calibrated using real production traffic and provider expectations.

See `integration-monitoring.md` for the complete monitoring strategy.

## 16. Configuration

Retry behavior should be configurable rather than scattered throughout application code.

Example configuration:

```python
INTEGRATION_RETRY_POLICIES = {
    "email": {
        "max_attempts": 5,
        "base_delay_seconds": 10,
        "max_delay_seconds": 900,
    },
    "push": {
        "max_attempts": 4,
        "base_delay_seconds": 5,
        "max_delay_seconds": 300,
    },
    "storage": {
        "max_attempts": 4,
        "base_delay_seconds": 5,
        "max_delay_seconds": 300,
    },
}
```

These are illustrative starting values only.

Configuration should support:

- Environment-specific values.
- Integration-specific policies.
- Maximum operation deadlines.
- Retryable error categories.
- Maximum concurrency.
- Circuit breaker thresholds.
- Queue processing limits.

Do not place credentials or secrets inside retry configuration.

## 17. Testing requirements

Retry and failure handling must be tested independently of successful integration behavior.

| Scenario | Expected result |
|---|---|
| Connection timeout | Eligible retry scheduled |
| HTTP 429 | Provider retry guidance respected |
| HTTP 503 | Bounded retry |
| HTTP 400 | No unchanged automatic retry |
| Invalid credentials | Failure recorded and investigated |
| Duplicate task execution | No duplicate business effect |
| Duplicate webhook | Event processed once |
| Provider response lost | Outcome reconciled before retry |
| Retry limit reached | Operation marked exhausted |
| Circuit breaker opens | Further calls temporarily blocked |
| Provider recovers | Circuit returns to normal |
| Worker crashes | Unfinished operation can be recovered |
| Manual replay | Authorization and idempotency enforced |
| Database transaction failure | No inconsistent business/outbox state |

Tests should use mocked provider responses for ordinary automated cases and provider sandbox environments for integration-level validation.

Use PostgreSQL-backed tests where database constraints and transactional behavior are important.

## 18. Implementation checklist

### Failure classification

- [ ] Failure categories are defined.
- [ ] Retryable and permanent errors are distinguished.
- [ ] Ambiguous outcomes are handled safely.
- [ ] Provider-specific error behavior is documented.

### Retry mechanisms

- [ ] Timeouts are configured.
- [ ] Exponential backoff is implemented where appropriate.
- [ ] Jitter is used to reduce retry synchronization.
- [ ] Provider retry instructions are respected.
- [ ] Maximum attempts and elapsed time are bounded.
- [ ] Retry policies are configurable.

### Reliability

- [ ] Important operations are idempotent.
- [ ] Duplicate tasks cannot create duplicate business effects.
- [ ] Background operations are recoverable.
- [ ] Transactional outbox is considered for critical events.
- [ ] Circuit breakers are used where justified.
- [ ] Uncertain outcomes can be reconciled.

### Operations

- [ ] Failed operations can be inspected.
- [ ] Manual replay is authorized and audited.
- [ ] Exhausted operations are monitored.
- [ ] Queue backlog is monitored.
- [ ] Integration recovery procedures are documented.

### Testing

- [ ] Transient failures are tested.
- [ ] Permanent failures are tested.
- [ ] Duplicate operations are tested.
- [ ] Worker recovery is tested.
- [ ] Webhook replay is tested.
- [ ] Provider outage behavior is tested.
- [ ] Payment uncertainty is tested when payment support is introduced.

## 19. Related documentation

- `integration-architecture.md`
- `integration-standards.md`
- `email-integration.md`
- `push-notifications-integration.md`
- `whatsapp-integration.md`
- `file-storage-integration.md`
- `maps-and-location-integration.md`
- `payment-gateway-integration.md`
- `webhook-architecture.md`
- `external-api-security.md`
- `integration-testing.md`
- `integration-monitoring.md`
- `technical/backend/management-commands-and-tasks.md`
- `technical/backend/booking-and-availability-logic.md`
- `technical/monitoring/alerting-strategy.md`
