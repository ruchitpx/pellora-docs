# Webhook Architecture

## 1. Purpose

This document defines the architecture, security requirements, processing workflows, and operational standards for receiving and processing webhooks in Pellora.

Webhooks allow external services to notify Pellora when an event occurs without requiring Pellora to continuously poll the external service.

Potential webhook sources include:

- Payment gateways.
- Email delivery providers.
- Push notification services.
- File storage providers.
- Future third-party business integrations.

The exact providers and webhook capabilities will depend on the integrations selected for Pellora.

## 2. Goals

The webhook architecture should provide:

- Secure event reception.
- Signature verification.
- Reliable event persistence.
- Duplicate event detection.
- Idempotent processing.
- Safe asynchronous processing.
- Event ordering protection.
- Retry and failure handling.
- Monitoring and auditability.
- Provider-independent event handling.

Webhook processing must not bypass Pellora's backend business rules.

## 3. Architecture overview

All external webhook events should enter through dedicated Django REST API endpoints.

```mermaid
flowchart TD
    A["External Provider"] --> B["Webhook Endpoint"]
    B --> C["Request Validation"]
    C --> D["Signature Verification"]
    D --> E["Event Deduplication"]
    E --> F["Webhook Event Store"]
    F --> G["Background Processing"]
    G --> H["Domain Services"]
    H --> I["PostgreSQL"]
    H --> J["Notifications"]
    H --> K["Monitoring and Audit Logs"]
```

### 3.1 Component responsibilities

| Component | Responsibility |
|---|---|
| External provider | Sends webhook events |
| Webhook endpoint | Receives HTTP requests |
| Request validation | Checks headers, payload size, and structure |
| Signature verification | Confirms authenticity where supported |
| Event deduplication | Prevents repeated event processing |
| Webhook event store | Persists received events |
| Background worker | Processes events asynchronously |
| Domain services | Applies business rules and state transitions |
| Monitoring | Tracks failures, delays, and processing health |

The webhook endpoint should remain lightweight. Complex business operations should generally happen after the event has been durably recorded.

## 4. Webhook event lifecycle

A webhook event should follow a controlled lifecycle.

Suggested event states:

| Status | Description |
|---|---|
| `received` | Request has been accepted and persisted |
| `processing` | Event processing has started |
| `processed` | Event completed successfully |
| `retry_pending` | Processing failed temporarily and will be retried |
| `failed` | Processing failed permanently or exceeded retry limits |
| `ignored` | Event was valid but not relevant to Pellora |
| `requires_review` | Event requires manual investigation |

Example lifecycle:

```mermaid
stateDiagram-v2
    [*] --> received
    received --> processing
    processing --> processed
    processing --> retry_pending
    retry_pending --> processing
    processing --> failed
    processing --> ignored
    processing --> requires_review
```

These statuses describe internal processing. They should not be confused with the business status of a payment, notification, or booking.

## 5. Webhook endpoint design

Use dedicated webhook endpoints for external providers.

Illustrative endpoint structure:

```text
POST /api/v1/webhooks/payments/{provider}/
POST /api/v1/webhooks/email/{provider}/
POST /api/v1/webhooks/storage/{provider}/
```

These paths are proposed conventions. The final endpoint structure should follow the selected provider's requirements.

### 5.1 Endpoint requirements

- Use HTTPS.
- Accept only supported HTTP methods.
- Enforce request body size limits.
- Validate content type where applicable.
- Preserve the raw request body when signature verification requires it.
- Verify provider signatures.
- Reject malformed or unauthenticated events.
- Avoid exposing internal errors.
- Record accepted events before acknowledging them.

### 5.2 Authentication differences

Webhook endpoints generally cannot use the same customer JWT authentication flow as ordinary API endpoints.

Instead, they should use provider-specific authentication mechanisms, such as:

- HMAC signatures.
- Asymmetric signatures.
- Provider-issued signing secrets.
- Mutual TLS, where supported.
- Other documented verification methods.

A secret URL path or unverified source IP address should not be treated as sufficient authentication by itself.

## 6. Webhook signature verification

Signature verification is a critical security requirement.

### 6.1 Verification process

The verification process generally includes:

1. Receive the raw request body.
2. Extract the required signature headers.
3. Retrieve the provider-specific verification secret or public key.
4. Apply the provider's documented verification algorithm.
5. Validate timestamps or replay protections where supported.
6. Reject invalid signatures.
7. Continue to event persistence only after successful verification.

The exact algorithm depends on the provider.

### 6.2 HMAC example

The following is a simplified illustration of HMAC-SHA256 verification. It is not a replacement for a provider's official webhook verification library or documented protocol.

```python
import hashlib
import hmac


def verify_hmac_signature(
    payload: bytes,
    received_signature: str,
    secret: str,
) -> bool:
    expected_signature = hmac.new(
        secret.encode("utf-8"),
        payload,
        hashlib.sha256,
    ).hexdigest()

    return hmac.compare_digest(
        expected_signature,
        received_signature,
    )
```

Production verification must also account for the provider's signature encoding, header format, timestamp rules, and canonicalization requirements.

### 6.3 Verification failures

When verification fails:

- Reject the request.
- Do not execute business logic.
- Do not persist the payload as a trusted event.
- Record a security-relevant failure with minimal metadata.
- Avoid logging secrets or full sensitive payloads.
- Monitor repeated invalid requests.

## 7. Webhook event model

Persist webhook events to support reliable processing and investigation.

A conceptual Django model:

```python
class WebhookEvent:
    id: UUID
    provider: str
    provider_event_id: str | None
    event_type: str
    payload: dict
    status: str
    received_at: datetime
    processed_at: datetime | None
    attempt_count: int
    next_retry_at: datetime | None
    last_error: str | None
```

The final implementation may use JSON fields or a more structured event representation.

### 7.1 Recommended fields

| Field | Description |
|---|---|
| `id` | Internal event identifier |
| `provider` | External provider name |
| `provider_event_id` | Provider-generated event identifier |
| `event_type` | Type of received event |
| `payload` | Validated event data |
| `status` | Internal processing status |
| `received_at` | Event reception timestamp |
| `processed_at` | Successful processing timestamp |
| `attempt_count` | Number of processing attempts |
| `next_retry_at` | Scheduled retry time |
| `last_error` | Sanitized failure description |

Additional fields may include:

- Provider account or environment identifier.
- Payload checksum.
- Related internal resource ID.
- Correlation ID.
- Event schema version.
- Processing duration.

### 7.2 Event uniqueness

When the provider supplies a stable event identifier, enforce uniqueness using an appropriate database constraint.

A possible uniqueness scope is:

```text
(provider, provider_event_id)
```

If event identifiers are unique only within an account or environment, include that scope in the constraint.

Do not assume all providers generate globally unique event IDs.

## 8. Event reception workflow

The endpoint should perform only the work required to safely accept an event.

```mermaid
sequenceDiagram
    participant Provider
    participant API as Django Webhook API
    participant DB as PostgreSQL
    participant Worker as Background Worker

    Provider->>API: Send webhook
    API->>API: Validate request
    API->>API: Verify signature
    API->>DB: Persist event
    DB-->>API: Commit successful
    API-->>Provider: Acknowledge event
    Worker->>DB: Retrieve pending event
    Worker->>Worker: Process event
    Worker->>DB: Update event status
```

### 8.1 Acceptance requirements

The endpoint should acknowledge an event only after it has been durably recorded or otherwise safely accepted according to the chosen architecture.

If persistence fails, return an appropriate error so that the provider can retry where its delivery policy supports retries.

### 8.2 Response handling

Webhook response codes must follow provider-specific expectations.

Common conventions include:

- Successful acknowledgment after durable acceptance.
- Client error for invalid or unverifiable requests.
- Server error for temporary failures that should be retried.

Do not assume every provider retries the same HTTP status codes or uses the same retry schedule.

## 9. Asynchronous event processing

Webhook business logic should generally run in background workers.

Benefits include:

- Shorter endpoint response times.
- Better handling of temporary failures.
- Controlled processing concurrency.
- Independent retry policies.
- Improved operational visibility.

### 9.1 Worker responsibilities

Workers should:

- Retrieve pending events.
- Claim events safely.
- Validate event schema.
- Resolve related Pellora records.
- Apply domain service operations.
- Update event status.
- Record processing outcomes.
- Schedule retries where appropriate.

The worker implementation must prevent multiple workers from applying the same event concurrently.

### 9.2 Transaction boundaries

Database changes related to one event should be handled using appropriate transaction boundaries.

External API calls should generally not be made while holding long-running database transactions.

If event processing requires both database updates and follow-up external operations, use durable task scheduling or an outbox pattern where appropriate.

## 10. Idempotency

External providers may deliver the same event multiple times.

Pellora must process events idempotently.

### 10.1 Idempotency requirements

- Detect previously received provider event IDs.
- Prevent duplicate business state transitions.
- Use database constraints where appropriate.
- Make worker operations safe to retry.
- Ensure notification side effects are not duplicated unintentionally.
- Preserve the original processing result for investigation.

### 10.2 Example

A payment gateway may send the same successful payment event more than once.

The backend should:

1. Identify the event.
2. Check whether it has already been processed.
3. Verify the associated payment reference.
4. Confirm the payment state transition is valid.
5. Apply the transition only once.
6. Avoid generating duplicate confirmation notifications.

### 10.3 Events without identifiers

If a provider does not supply a stable event identifier, consider a provider-specific deduplication strategy using documented event fields and a carefully designed payload fingerprint.

A payload hash alone may not reliably distinguish separate legitimate events with identical content.

## 11. Event ordering

Webhook delivery order is not guaranteed unless the provider explicitly documents ordering guarantees.

Possible scenarios:

- A payment success event arrives before a payment processing event.
- A refund event arrives before a delayed payment notification.
- An older status event arrives after a newer one.
- Events are delivered concurrently.

### 11.1 Ordering strategy

The backend should:

- Validate permitted state transitions.
- Avoid blindly applying older event states.
- Use provider sequence numbers or timestamps when reliable.
- Retrieve the current provider resource state when necessary.
- Compare event information with current database state.
- Route ambiguous cases to reconciliation or manual review.

Provider event timestamps should not be treated as sufficient proof of ordering unless the provider documents their semantics.

## 12. Provider-specific event handlers

Use separate handlers or adapters for different providers.

Example structure:

```text
integrations/
└── webhooks/
    ├── base.py
    ├── registry.py
    ├── handlers/
    │   ├── payments.py
    │   ├── email.py
    │   └── storage.py
    ├── services/
    │   ├── event_ingestion.py
    │   ├── event_processing.py
    │   └── event_reconciliation.py
    └── tasks/
        └── process_webhook_event.py
```

This is a suggested structure and should be adapted to the actual backend repository organization.

### 12.1 Handler responsibilities

Each provider handler should define:

- Supported event types.
- Signature verification.
- Payload parsing.
- Event normalization.
- Related resource lookup.
- Domain service invocation.
- Provider-specific error handling.

### 12.2 Normalized event representation

Provider-specific payloads should be translated into an internal event representation.

Example:

```python
{
    "provider": "example_gateway",
    "event_id": "external-event-id",
    "event_type": "payment.succeeded",
    "resource_type": "payment",
    "resource_id": "external-payment-id",
    "occurred_at": "2026-12-16T10:30:00Z",
}
```

This is an internal illustrative structure, not a required provider payload.

Domain services should operate on normalized data wherever practical.

## 13. Retry and failure handling

Webhook processing must distinguish between transient and permanent failures.

### 13.1 Retryable failures

Examples:

- Temporary database unavailability.
- External provider timeout.
- Temporary dependency failure.
- Worker interruption.
- Rate limiting.
- Temporary resource lookup failure.

### 13.2 Non-retryable failures

Examples:

- Invalid event schema.
- Unsupported event type.
- Permanently missing resource.
- Invalid business state transition.
- Event that cannot be safely associated with a Pellora resource.

Some events may require manual review rather than automatic permanent failure.

### 13.3 Retry strategy

Use:

- Bounded retries.
- Exponential backoff.
- Randomized jitter where appropriate.
- Maximum retry counts.
- Retry scheduling.
- Dead-letter or failed-event handling.

Example retry schedule:

```text
Attempt 1: Immediate
Attempt 2: After 1 minute
Attempt 3: After 5 minutes
Attempt 4: After 15 minutes
Attempt 5: After 1 hour
```

These values are illustrative and should be calibrated to provider delivery behavior and business requirements.

### 13.4 Failed events

Events that exceed retry limits should:

- Be marked as failed or requiring review.
- Retain sufficient diagnostic metadata.
- Trigger appropriate operational alerts.
- Be available for authorized investigation.
- Support controlled replay after the underlying issue is resolved.

Do not repeatedly replay events without understanding their failure cause.

## 14. Event replay and recovery

Event replay allows an authorized operator or recovery process to retry previously failed events.

### 14.1 Replay requirements

- Require appropriate administrative permissions.
- Preserve the original event record.
- Record who initiated the replay.
- Record the replay reason.
- Reuse idempotent processing logic.
- Avoid bypassing signature and ingestion security for new external requests.
- Prevent concurrent replay of the same event.
- Preserve replay history.

### 14.2 Replay limitations

Not every failed event should be replayed.

Before replaying:

- Verify that the related business resource exists.
- Confirm that the current business state permits processing.
- Check whether the event has already been applied.
- Determine whether any side effects have already occurred.
- Confirm that replay will not duplicate notifications or financial operations.

## 15. Webhook security

Webhook endpoints are public-facing integration boundaries and must be protected.

### 15.1 Request security

- Require HTTPS.
- Verify signatures or equivalent provider authentication.
- Enforce request size limits.
- Validate content types.
- Validate payload schemas.
- Protect against replay attacks where supported.
- Apply rate limits.
- Avoid trusting arbitrary forwarded headers.

### 15.2 Secret management

- Store webhook signing secrets securely.
- Use separate secrets per environment.
- Support secret rotation.
- Restrict access to verification credentials.
- Never log signing secrets.
- Never commit webhook credentials to source control.

### 15.3 Payload handling

External payloads must be treated as untrusted input even after signature verification.

Validate:

- Required fields.
- Data types.
- Identifier formats.
- Supported event types.
- Numeric ranges.
- Timestamp formats.
- Expected resource relationships.

A valid signature confirms the source and integrity according to the provider's protocol. It does not guarantee that the event is valid for Pellora's business rules.

### 15.4 Network restrictions

IP allowlisting may be used as an additional defense when the provider publishes stable source ranges.

It should not replace cryptographic signature verification unless the provider's documented security model explicitly requires another approach.

## 16. Database and persistence considerations

Webhook persistence must support reliable processing.

Recommended practices:

- Use database transactions for event creation.
- Enforce provider event uniqueness where possible.
- Index frequently queried event fields.
- Track processing attempts.
- Store timestamps in UTC.
- Keep processing state separate from domain state.
- Avoid unnecessary duplication of sensitive payload data.
- Define event retention and archival policies.

### 16.1 Payload storage

Webhook payloads may contain personal, financial, or other sensitive information.

Where possible:

- Store only fields required for processing.
- Redact unnecessary sensitive fields.
- Encrypt sensitive stored data where appropriate.
- Restrict access to raw payloads.
- Define retention periods.
- Avoid exposing payloads in administrative interfaces by default.

## 17. Integration with Pellora domain services

Webhook handlers should invoke existing domain services rather than directly implementing business rules.

Examples:

| Event source | Example event | Pellora action |
|---|---|---|
| Payment gateway | Payment succeeded | Update verified payment state |
| Payment gateway | Refund completed | Update refund state |
| Email provider | Message bounced | Update delivery record |
| Email provider | Message delivered | Update delivery status where supported |
| Storage provider | Object removed | Reconcile file metadata |
| Future integration | External resource updated | Invoke the relevant domain service |

### 17.1 Booking consistency

Payment webhook processing may affect booking workflows, but it must not bypass booking rules.

For example:

- A verified payment may make a booking eligible for confirmation.
- The booking must still satisfy its confirmation rules.
- A payment failure must not incorrectly mark a booking as completed.
- A refund event must not independently determine booking cancellation status.

### 17.2 Notifications

Notifications triggered by webhook events should be generated through Pellora's notification services.

Use idempotency controls to prevent duplicate messages.

## 18. Monitoring and observability

Monitor webhook processing across ingestion and execution.

### 18.1 Key metrics

- Incoming webhook request volume.
- Signature verification failures.
- Accepted event count.
- Duplicate event count.
- Event processing latency.
- Processing success rate.
- Retry count.
- Failed event count.
- Pending event backlog.
- Oldest unprocessed event age.
- Replay activity.
- Provider-specific failure rates.

### 18.2 Structured logging

Recommended fields:

```json
{
  "event": "webhook.processed",
  "provider": "example_provider",
  "event_id": "external-event-id",
  "event_type": "payment.succeeded",
  "internal_event_id": "internal-uuid",
  "status": "processed",
  "duration_ms": 120,
  "correlation_id": "request-correlation-id"
}
```

This is an illustrative logging structure.

Avoid logging:

- Signing secrets.
- Authentication tokens.
- Full sensitive payloads.
- Payment credentials.
- Private customer information.

### 18.3 Alerting

Alerts may be triggered by:

- A sudden increase in signature failures.
- High webhook processing latency.
- A growing event backlog.
- Repeated worker failures.
- Events stuck in processing.
- Payment event reconciliation discrepancies.
- Unusual replay activity.

Thresholds should be established from observed production behavior.

## 19. Testing strategy

### 19.1 Unit tests

Test:

- Signature verification.
- Payload validation.
- Event normalization.
- Duplicate detection.
- Idempotency.
- State transition validation.
- Retry classification.
- Provider handler behavior.
- Event replay authorization.

### 19.2 Integration tests

Test:

- Webhook endpoint acceptance.
- Invalid signature rejection.
- Event persistence.
- Duplicate event handling.
- Background processing.
- Database transaction behavior.
- Retry scheduling.
- Failed event recovery.

### 19.3 Security tests

Test:

- Invalid signature attempts.
- Modified payloads.
- Replayed events.
- Oversized requests.
- Malformed JSON.
- Unsupported content types.
- Missing required headers.
- Unauthorized replay operations.
- Payload injection attempts.
- Sensitive information leakage.

### 19.4 End-to-end tests

Use provider sandbox environments or controlled webhook simulators to test complete integration workflows.

Verify that external events produce the correct Pellora domain state changes without duplicate side effects.

## 20. Operational procedures

Operational procedures should cover:

### 20.1 Investigating failed events

1. Locate the event using its internal or provider event ID.
2. Review its processing status and attempt history.
3. Inspect sanitized error details.
4. Identify the failing dependency or business rule.
5. Verify the current state of the related resource.
6. Decide whether retry, replay, or manual correction is appropriate.
7. Record the resolution.

### 20.2 Handling provider outages

1. Confirm the provider outage.
2. Check whether incoming webhooks are still being delivered.
3. Monitor the pending event backlog.
4. Avoid unsafe bulk replay operations.
5. Allow controlled retries after recovery.
6. Reconcile critical resources with provider state.
7. Verify that the event backlog has returned to normal.

### 20.3 Secret rotation

1. Review the provider's secret rotation procedure.
2. Prepare the replacement secret.
3. Support overlapping secrets if the provider allows it.
4. Update the secure configuration.
5. Verify webhook delivery.
6. Remove the old secret after the transition.
7. Record the rotation.

## 21. Implementation phases

### Phase 1: Foundation

- Define webhook endpoint conventions.
- Implement provider signature verification.
- Create the webhook event model.
- Add durable event persistence.
- Add duplicate detection.
- Define event lifecycle statuses.

### Phase 2: Processing

- Implement background event processing.
- Add provider-specific handlers.
- Normalize event representations.
- Add idempotency.
- Implement retry and failure handling.
- Add event monitoring.

### Phase 3: Operations

- Add controlled event replay.
- Add failed-event investigation tools.
- Implement reconciliation workflows.
- Add secret rotation procedures.
- Define event retention policies.
- Add operational alerts.

## 22. Implementation checklist

### Architecture

- [ ] Dedicated webhook endpoints defined.
- [ ] Provider-specific handlers separated from domain services.
- [ ] Event persistence implemented.
- [ ] Background processing architecture defined.
- [ ] Event lifecycle documented.

### Security

- [ ] HTTPS enforced.
- [ ] Signature verification implemented.
- [ ] Replay protection implemented where supported.
- [ ] Request size limits configured.
- [ ] Payload validation implemented.
- [ ] Signing secrets stored securely.
- [ ] Sensitive payload information protected.

### Reliability

- [ ] Event uniqueness constraints implemented.
- [ ] Duplicate delivery handled.
- [ ] Processing idempotency implemented.
- [ ] Event ordering handled safely.
- [ ] Retry policies defined.
- [ ] Failed-event handling implemented.
- [ ] Replay operations controlled.

### Operations

- [ ] Event processing metrics available.
- [ ] Failed event alerts configured.
- [ ] Backlog monitoring configured.
- [ ] Event retention policy documented.
- [ ] Secret rotation procedure documented.
- [ ] Provider outage recovery documented.

### Testing

- [ ] Signature verification tests added.
- [ ] Duplicate event tests added.
- [ ] Retry tests added.
- [ ] Event replay tests added.
- [ ] Security tests completed.
- [ ] Provider sandbox tests completed.

## 23. Related documentation

- `technical/integrations/README.md`
- `technical/integrations/integration-architecture.md`
- `technical/integrations/integration-standards.md`
- `technical/integrations/payment-gateway-integration.md`
- `technical/integrations/email-integration.md`
- `technical/integrations/push-notifications-integration.md`
- `technical/integrations/retry-and-failure-handling.md`
- `technical/integrations/external-api-security.md`
- `technical/backend/notifications-system.md`
- `technical/backend/audit-logging.md`
- `technical/backend/management-commands-and-tasks.md`
- `technical/security/api-security.md`
- `technical/monitoring/distributed-tracing.md`

## 24. Future considerations

The following decisions remain open:

- Webhook providers and supported event types.
- Signature verification methods per provider.
- Event retention duration.
- Background worker and queue technology.
- Event replay administration interface.
- Reconciliation frequency.
- Payload encryption and redaction requirements.
- Provider-specific delivery and retry behavior.
- Operational ownership and escalation procedures.

These decisions should be finalized as each external integration is implemented.