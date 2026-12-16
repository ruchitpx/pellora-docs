# Pellora: External Integration Monitoring

## 1. Introduction

This document defines how Pellora monitors its external service integrations.

Pellora may depend on external services for:

- Email delivery.
- Push notifications.
- File and media storage.
- Maps and location services in future releases.
- Payment processing in future releases.
- Other third-party APIs introduced as the platform evolves.

External services can fail independently of Pellora. Their failures may affect customer communication, provider workflows, booking experiences, or operational processes.

Integration monitoring should provide visibility into service availability, request performance, errors, rate limits, and recovery behavior.

The specific third-party providers have not all been finalized. Monitoring requirements should remain provider-independent wherever possible.

---

## 2. Objectives

External integration monitoring should:

1. Track the availability of external services.
2. Monitor API request success and failure rates.
3. Measure response times.
4. Detect timeouts and connection failures.
5. Monitor provider rate limits.
6. Track authentication and configuration errors.
7. Monitor webhook delivery and processing.
8. Track retry activity.
9. Detect integration outages.
10. Support incident investigation.
11. Protect sensitive integration data.
12. Measure the business impact of integration failures.

---

## 3. Integration Scope

| Integration | Current Status | Monitoring Focus |
|---|---|---|
| Email delivery | Planned integration | Submission success, errors, latency |
| Firebase Cloud Messaging | Planned integration | Push request results, invalid tokens |
| WhatsApp click-to-chat | Planned customer communication option | Link availability and user experience |
| File storage | Storage implementation dependent | Upload/download errors, availability |
| Maps and location APIs | Future consideration | API availability, latency, quotas |
| Payment gateway | Future consideration | Transaction processing, webhooks, reconciliation |
| Other external APIs | As introduced | Availability, latency, errors |

A planned integration should not be treated as an active production dependency until it has been implemented and configured.

---

## 4. Monitoring Architecture

```mermaid
flowchart TB
    subgraph Pellora
        BACKEND["Django Backend"]
        WORKERS["Background Workers"]
        LOGS["Structured Logs"]
        METRICS["Integration Metrics"]
        TRACES["Distributed Traces"]
    end

    subgraph External Services
        EMAIL["Email Provider"]
        PUSH["Push Notification Provider"]
        STORAGE["File Storage"]
        MAPS["Maps API"]
        PAYMENT["Payment Gateway"]
    end

    subgraph Observability
        DASHBOARD["Integration Dashboard"]
        ALERTS["Alerting"]
        INCIDENTS["Incident Management"]
    end

    BACKEND --> EMAIL
    WORKERS --> EMAIL
    BACKEND --> PUSH
    WORKERS --> PUSH
    BACKEND --> STORAGE
    BACKEND -.-> MAPS
    BACKEND -.-> PAYMENT

    EMAIL --> LOGS
    PUSH --> LOGS
    STORAGE --> LOGS

    BACKEND --> METRICS
    WORKERS --> METRICS
    BACKEND --> TRACES

    LOGS --> DASHBOARD
    METRICS --> DASHBOARD
    TRACES --> DASHBOARD

    DASHBOARD --> ALERTS
    ALERTS --> INCIDENTS
```

The diagram represents the logical monitoring model. Future integrations should be added when they become part of the implemented system.

---

## 5. Integration Health Monitoring

Each external integration should have a defined health-monitoring approach.

Monitor:

- Service availability.
- Connection success.
- Request success rate.
- Response latency.
- Timeout frequency.
- Authentication failures.
- Provider errors.
- Rate-limit responses.
- Configuration failures.

### Integration Health States

A useful internal classification is:

| State | Meaning |
|---|---|
| Healthy | Requests are succeeding within expected limits |
| Degraded | Requests are succeeding but performance or reliability is reduced |
| Unavailable | Requests cannot currently be completed |
| Unknown | There is insufficient monitoring information |

These states are operational classifications, not necessarily provider-defined statuses.

### Important Consideration

Avoid relying exclusively on external provider status pages.

A provider may report normal service health while Pellora experiences integration-specific failures caused by credentials, network configuration, quotas, or request payloads.

---

## 6. API Request Monitoring

For every server-to-server integration, monitor:

- Total requests.
- Successful requests.
- Failed requests.
- HTTP status codes.
- Response latency.
- Timeout count.
- Connection errors.
- Retry count.
- Rate-limit responses.

### Request Metrics

| Metric | Description |
|---|---|
| `integration_requests_total` | Total integration requests |
| `integration_requests_failed_total` | Failed integration requests |
| `integration_request_duration_seconds` | Request duration |
| `integration_timeouts_total` | Timed-out requests |
| `integration_retries_total` | Retried requests |
| `integration_rate_limit_total` | Rate-limit responses |

Metric names are illustrative and may be adapted to the selected monitoring platform.

### Request Classification

Group metrics by:

- Integration name.
- Operation category.
- Environment.
- Outcome category.

Avoid using customer IDs, booking IDs, email addresses, or other high-cardinality values as metric labels.

---

## 7. Email Integration Monitoring

Email may be used for:

- Account verification.
- Password reset.
- Booking confirmation.
- Booking cancellation.
- Booking reminders.
- Provider notifications.
- Operational communication.

### Monitoring Requirements

Track:

- Email task creation.
- Provider submission attempts.
- Submission success.
- Submission failures.
- Provider response time.
- Rate-limit responses.
- Retry attempts.
- Permanent failures.
- Bounce and complaint events where supported.

### Email Status Definitions

Distinguish between:

- Queued.
- Processing.
- Submitted to provider.
- Provider accepted.
- Delivered, when confirmed by provider events.
- Bounced.
- Rejected.
- Failed.
- Suppressed, where applicable.

A successful API response from an email provider does not guarantee that the message reached the recipient's inbox.

### Email Failure Scenarios

Investigate:

- Invalid API credentials.
- Invalid sender configuration.
- Provider outage.
- Rate limits.
- Invalid recipient addresses.
- Rejected message content.
- DNS or domain authentication problems.
- Network timeouts.

### Alerts

Consider alerts for:

- Sudden increase in email submission failures.
- Email queue backlog.
- Provider authentication failures.
- High bounce rates.
- Provider outage.
- Important booking emails remaining unprocessed.

Avoid repeatedly sending messages to recipients whose addresses have been permanently rejected or suppressed.

---

## 8. Push Notification Integration Monitoring

Pellora may use Firebase Cloud Messaging (FCM) for mobile push notifications.

Potential notifications include:

- Booking updates.
- Booking confirmations.
- Booking cancellations.
- Booking reminders.
- Provider booking alerts.

### Monitoring Requirements

Track:

- Notification task creation.
- FCM request attempts.
- Successful provider responses.
- Rejected requests.
- Invalid registration tokens.
- Authentication failures.
- Rate-limit responses.
- Timeouts.
- Retry attempts.
- Permanent failures.

### Token Monitoring

Monitor invalid or expired device registration tokens.

When the provider indicates that a token is no longer valid, update the associated device registration according to the application's token lifecycle rules.

Do not expose full registration tokens in ordinary application logs.

### Delivery Visibility

FCM acceptance does not necessarily confirm that a notification was displayed or read by the user.

Use separate metrics for:

- Notification requests.
- Provider acceptance.
- Delivery information where available.
- User interaction where supported and permitted.

### Alerts

Consider alerts for:

- FCM authentication failures.
- Significant increases in rejected requests.
- Push processing backlog.
- Provider unavailability.
- Invalid token spikes.

---

## 9. WhatsApp Click-to-Chat Monitoring

Pellora may provide WhatsApp click-to-chat links to help customers contact providers.

This is different from a server-side WhatsApp messaging integration.

### Monitoring Requirements

Track:

- Click-to-chat link generation.
- Link availability.
- Invalid destination configuration.
- Customer interaction with the contact option.
- Frontend navigation failures where observable.

### Privacy Considerations

Do not collect or inspect private WhatsApp conversation contents as part of ordinary platform monitoring.

If a future WhatsApp Business API integration is introduced, it should have its own monitoring scope covering:

- API availability.
- Message submission.
- Webhook processing.
- Delivery status events.
- Provider errors.
- Authentication.
- Rate limits.

---

## 10. File Storage Integration Monitoring

Pellora may use file storage for:

- Provider profile images.
- Service images.
- Customer uploads.
- Other approved media assets.

### Monitoring Requirements

Track:

- Upload success rate.
- Download success rate.
- Upload duration.
- Download duration.
- Storage availability.
- Storage capacity.
- Failed operations.
- Access-denied responses.
- Object-not-found responses.
- Storage API errors.

### Failure Scenarios

Investigate:

- Invalid storage credentials.
- Permission errors.
- Network failures.
- Storage service outage.
- Incorrect object paths.
- Missing files.
- Storage quota exhaustion.
- Misconfigured access policies.

### Security

Monitoring must not expose:

- Private file contents.
- Signed download URLs.
- Storage credentials.
- Access tokens.
- Sensitive file metadata.

File access authorization must remain enforced by the backend or the approved storage access mechanism.

---

## 11. Maps and Location Integration Monitoring

Maps and location services are future considerations for Pellora.

Potential capabilities include:

- Address search.
- Geocoding.
- Location selection.
- Map display.
- Distance estimation.
- Route assistance.

If introduced, monitor:

- API availability.
- Request success rate.
- Response latency.
- Quota usage.
- Rate-limit responses.
- Authentication errors.
- Invalid address responses.
- Geocoding failures.

### Cost and Quota Monitoring

External maps APIs may have usage-based pricing.

Monitor:

- Request volume.
- Quota consumption.
- Billing alerts where available.
- Unexpected usage spikes.
- Failed requests caused by quota exhaustion.

Do not assume a maps provider or pricing model until the integration is selected.

---

## 12. Payment Integration Monitoring

Payment processing is a future consideration.

If a payment gateway is introduced, it should receive dedicated operational monitoring.

### Monitoring Requirements

Track:

- Payment initiation.
- Provider request success.
- Payment authorization results.
- Capture results where applicable.
- Refund requests.
- Refund outcomes.
- Webhook delivery.
- Webhook processing.
- Reconciliation status.
- Duplicate event detection.

### Payment State Consistency

Payment state must be managed through verified backend operations.

Do not treat a browser redirect or frontend success screen as authoritative proof of payment.

Use provider-side verification and signed webhook validation where supported.

### Important Payment Alerts

Consider alerts for:

- Payment provider unavailability.
- Webhook processing failures.
- Payment reconciliation mismatches.
- Repeated authorization failures.
- Duplicate processing anomalies.
- Refund processing delays.

Never store or log full card numbers, CVV values, or other prohibited payment credentials.

---

## 13. Webhook Monitoring

External services may send webhook events to Pellora.

Potential examples include:

- Email delivery events.
- Payment events in the future.
- Other provider callbacks.

### Webhook Monitoring Requirements

Track:

- Incoming webhook count.
- Signature verification results.
- Request validation failures.
- Processing duration.
- Processing success.
- Processing failures.
- Duplicate event detection.
- Event age.
- Retry activity where supported.

### Webhook Processing Flow

```mermaid
flowchart TD
    PROVIDER["External Provider"] --> ENDPOINT["Webhook Endpoint"]
    ENDPOINT --> VERIFY["Verify Signature"]
    VERIFY --> VALIDATE["Validate Payload"]
    VALIDATE --> DEDUPE["Check Event Uniqueness"]
    DEDUPE --> STORE["Persist Event"]
    STORE --> PROCESS["Process Event"]
    PROCESS --> SUCCESS["Mark Processed"]
    VERIFY --> REJECT["Reject Invalid Event"]
    VALIDATE --> REJECT
    DEDUPE --> DUPLICATE["Handle Duplicate"]
    PROCESS --> FAILURE["Record Processing Failure"]
```

### Webhook Reliability

Webhook handling should:

- Verify provider signatures.
- Validate payload structure.
- Prevent unauthorized event processing.
- Handle duplicate deliveries.
- Persist important events before asynchronous processing where appropriate.
- Return suitable HTTP responses.
- Avoid long-running processing inside the webhook request.
- Support safe retries and recovery.

Webhook endpoints should not trust an event simply because it comes from a provider-looking URL or IP address.

---

## 14. Authentication and Credential Monitoring

External integrations often require API keys, service credentials, certificates, or signed requests.

Monitor:

- Authentication failures.
- Expired credentials.
- Invalid API keys.
- Permission errors.
- Certificate expiration.
- Configuration failures.
- Unexpected credential rotation issues.

### Security Requirements

- Store credentials in approved secret storage.
- Never commit credentials to Git.
- Avoid logging credentials.
- Restrict credential access.
- Rotate credentials according to operational policy.
- Separate credentials by environment.
- Remove unused credentials.
- Investigate unexpected authentication failures.

Do not include secret values in alerts or dashboard labels.

---

## 15. Rate Limit and Quota Monitoring

External providers may impose request limits or usage quotas.

Monitor:

- Rate-limit responses.
- Remaining quota where exposed.
- Daily or monthly usage.
- Request spikes.
- Retry frequency.
- Quota exhaustion.

### Rate Limit Handling

Use provider-specific retry guidance.

When a provider returns a retry-after instruction, respect it where applicable.

Avoid aggressive retries that can worsen provider throttling.

### Quota Alerts

Configure alerts when usage approaches operational or billing limits.

Thresholds should reflect actual provider policies and Pellora's expected traffic.

---

## 16. Timeout and Retry Monitoring

External requests should have explicit timeout policies.

Monitor:

- Connection timeout.
- Read timeout.
- Overall request duration.
- Retry attempts.
- Retry success rate.
- Exhausted retry attempts.

### Retry Considerations

Retry only when the operation is safe to repeat.

Examples:

| Operation | Retry Consideration |
|---|---|
| Read-only API request | Usually safe with appropriate limits |
| Email submission | Duplicate risk must be considered |
| Push submission | Duplicate notification risk must be considered |
| File upload | Verify object state before repeating |
| Payment operation | Requires provider-specific idempotency and verification |
| Webhook processing | Must be idempotent |

Use bounded retries and backoff.

Do not retry permanent failures indefinitely.

---

## 17. Circuit Breaker and Degraded Operation

For critical external dependencies, a circuit breaker may help prevent repeated requests to an unavailable provider.

Logical states:

- Closed: requests are allowed.
- Open: requests are temporarily blocked.
- Half-open: limited requests are allowed to test recovery.

### Monitoring Requirements

Track:

- Circuit state.
- State transitions.
- Failure threshold events.
- Recovery attempts.
- Requests blocked by the circuit breaker.

### Degraded Operation

Pellora should distinguish between essential platform operations and optional external features.

For example:

- Booking records should remain accessible when an email provider is unavailable.
- Booking state should not be changed merely because a notification fails.
- A maps outage should not affect unrelated account operations.
- A future payment outage should not produce an unverified successful payment state.

The backend should communicate failures or temporary unavailability through appropriate application behavior.

---

## 18. Integration Logging

Use structured logs for external service requests.

### Example

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "ERROR",
  "service": "pellora-back",
  "environment": "production",
  "integration": "email",
  "operation": "submit_notification",
  "event": "provider_request_failed",
  "status_code": 503,
  "duration_ms": 2500,
  "error_category": "provider_unavailable",
  "retry_attempt": 2,
  "correlation_id": "example-correlation-id"
}
```

This is an illustrative log structure.

### Logging Rules

- Record integration name and operation.
- Record request outcome.
- Record duration.
- Record safe provider error categories.
- Include correlation identifiers.
- Avoid storing complete request or response bodies by default.
- Redact personal information.
- Never log API keys or access tokens.
- Protect production logs with access controls.

---

## 19. Integration Metrics

Recommended metrics:

| Metric | Purpose |
|---|---|
| Integration request count | Measure usage |
| Integration success rate | Measure reliability |
| Integration failure rate | Detect service problems |
| Request latency | Identify slow providers |
| Timeout count | Detect connectivity issues |
| Retry count | Measure recovery activity |
| Authentication failures | Detect credential problems |
| Rate-limit count | Detect quota pressure |
| Webhook processing failures | Monitor inbound events |
| Webhook processing duration | Identify slow processing |
| Storage operation failures | Monitor file storage |
| Payment reconciliation mismatches | Monitor future payment consistency |

Separate metrics by integration and operation category.

Avoid exposing sensitive customer information in metric labels.

---

## 20. Dashboards

### Integration Overview

Display:

- Integration health state.
- Request volume.
- Success rate.
- Failure rate.
- Average and percentile latency.
- Current incidents.

### Email Dashboard

Display:

- Submission attempts.
- Accepted requests.
- Failed requests.
- Bounce events where available.
- Retry activity.
- Queue delays.

### Push Notification Dashboard

Display:

- Push request volume.
- Provider acceptance.
- Rejected requests.
- Invalid tokens.
- Retry activity.

### Storage Dashboard

Display:

- Upload volume.
- Download volume.
- Operation success rate.
- Storage capacity.
- Access errors.
- Request latency.

### Webhook Dashboard

Display:

- Incoming event volume.
- Signature verification failures.
- Duplicate events.
- Processing success rate.
- Processing delays.
- Failed events.

### Future Payment Dashboard

If payment processing is introduced, display:

- Initiated payments.
- Provider-confirmed outcomes.
- Failed payments.
- Refund processing.
- Webhook failures.
- Reconciliation mismatches.

Restrict sensitive dashboard information to authorized operational roles.

---

## 21. Alerting Strategy

Suggested alerts:

| Alert | Trigger Condition |
|---|---|
| Integration unavailable | Important provider cannot be reached |
| Failure rate increased | Provider requests fail unusually often |
| Latency increased | Response time exceeds expected limits |
| Authentication failure | Provider rejects credentials |
| Rate limit reached | Provider throttles requests |
| Quota approaching limit | Usage approaches configured quota |
| Webhook verification failure | Invalid signatures increase |
| Webhook processing failure | Important events remain unprocessed |
| Email delivery issue | Submission or delivery failures increase |
| Push notification issue | Push processing is degraded |
| Storage unavailable | Required file operations fail |
| Payment mismatch | Future payment reconciliation detects inconsistency |

### Alert Quality

Alerts should:

- Identify the affected integration.
- Describe the observed problem.
- Include the environment.
- Include a safe correlation reference.
- Indicate operational impact.
- Link to relevant dashboards or logs where available.

Avoid alerting on every isolated transient failure if automatic recovery is working normally.

---

## 22. Incident Response

When an integration incident occurs:

1. Identify the affected integration.
2. Confirm the environment and affected operation.
3. Review recent error rates and latency.
4. Check provider status information.
5. Inspect authentication and configuration.
6. Review rate limits and quotas.
7. Inspect retry and queue activity.
8. Determine the business impact.
9. Enable appropriate degraded behavior if needed.
10. Contact the provider when necessary.
11. Recover pending work safely.
12. Verify successful processing.
13. Record the incident and corrective actions.

### Business Impact Assessment

Consider whether the incident affects:

- Customer account operations.
- Provider workflows.
- Booking creation.
- Booking status updates.
- Notifications.
- File access.
- Payment processing, if introduced.

A failure in an optional integration should not unnecessarily interrupt unrelated Pellora functionality.

---

## 23. Implementation Recommendations

### Phase 1: Essential Monitoring

- Define integration health checks.
- Monitor external request success and failure.
- Record request duration.
- Monitor authentication errors.
- Add structured integration logs.
- Track email and push processing failures when implemented.

### Phase 2: Operational Monitoring

- Create integration dashboards.
- Monitor rate limits.
- Monitor retry activity.
- Track webhook processing.
- Configure provider-specific alerts.
- Document incident recovery procedures.

### Phase 3: Advanced Reliability

- Introduce circuit breakers where justified.
- Improve integration-level service objectives.
- Add automated recovery where safe.
- Improve webhook deduplication.
- Monitor usage and billing quotas.
- Add reconciliation monitoring for future payment processing.

---

## 24. External Integration Monitoring Checklist

### General

- [ ] Every active integration has a monitoring definition.
- [ ] Integration availability is monitored.
- [ ] Request success and failure rates are tracked.
- [ ] Request latency is measured.
- [ ] Timeouts are recorded.
- [ ] Authentication failures are detected.
- [ ] Rate-limit responses are monitored.

### Email

- [ ] Email submission results are monitored.
- [ ] Email failures are recorded.
- [ ] Retry activity is tracked.
- [ ] Bounce events are monitored where supported.
- [ ] Important booking email failures generate alerts.

### Push Notifications

- [ ] Push request results are monitored.
- [ ] Invalid device tokens are handled.
- [ ] Authentication failures are detected.
- [ ] Retry activity is monitored.
- [ ] Provider acceptance is distinguished from confirmed delivery.

### File Storage

- [ ] Upload operations are monitored.
- [ ] Download operations are monitored.
- [ ] Storage availability is tracked.
- [ ] Access errors are recorded.
- [ ] Storage capacity is monitored.

### Webhooks

- [ ] Webhook signatures are verified.
- [ ] Payload validation is implemented.
- [ ] Duplicate events are detected.
- [ ] Processing failures are tracked.
- [ ] Important events can be recovered safely.

### Security

- [ ] Integration credentials are stored securely.
- [ ] Credentials are not written to logs.
- [ ] Sensitive request data is redacted.
- [ ] Integration access is restricted.
- [ ] Production and non-production credentials are separated.

### Operations

- [ ] Integration dashboards are available.
- [ ] Important failures generate alerts.
- [ ] Retry policies are documented.
- [ ] Provider incidents have recovery procedures.
- [ ] Degraded operation is defined.
- [ ] Integration monitoring is reviewed periodically.

---

## 25. Related Documentation

### Monitoring

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [Background Task Monitoring](background-task-monitoring.md)
- [Logging Strategy](logging-strategy.md)
- [Distributed Tracing](distributed-tracing.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)

### Backend

- [Third-Party Integrations](../backend/third-party-integrations.md)
- [Notifications System](../backend/notifications-system.md)
- [File Storage and Media](../backend/file-storage-and-media.md)
- [Error Handling and Logging](../backend/error-handling-and-logging.md)
- [Security](../backend/security.md)

### Security

- [API Security](../security/api-security.md)
- [Secrets and Credentials](../security/secrets-and-credentials.md)
- [File Upload Security](../security/file-upload-security.md)
- [Logging and Auditing](../security/logging-and-auditing.md)

---

## 26. Maintenance

Review this document whenever:

- An external provider is added or removed.
- Integration credentials or authentication methods change.
- API usage increases significantly.
- Provider rate limits or quotas change.
- Webhook processing changes.
- Notification workflows change.
- Payment or maps integrations are introduced.
- Integration failures reveal monitoring gaps.

External integration monitoring should help Pellora detect provider failures early, understand their business impact, and recover without compromising booking consistency, security, or customer trust.