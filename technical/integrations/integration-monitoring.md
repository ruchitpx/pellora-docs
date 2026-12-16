# Integration Monitoring

## 1. Purpose

This document defines how Pellora monitors the health, reliability, performance, and security of its external integrations.

Pellora depends on external services for several capabilities, including:

- Email delivery.
- Push notifications through Firebase Cloud Messaging (FCM).
- WhatsApp click-to-chat.
- File storage.
- Maps and location services.
- Payment gateways in a future phase.
- Incoming and outgoing webhooks.

External providers may experience outages, latency, rate limits, authentication failures, or unexpected behavior.

Integration monitoring helps the team identify these problems, understand their impact, and restore normal operation.

## 2. Monitoring objectives

Integration monitoring must:

1. Detect provider availability problems.
2. Measure request success and failure rates.
3. Track API response times.
4. Identify authentication and authorization failures.
5. Monitor retry activity and exhausted operations.
6. Detect background queue backlogs.
7. Monitor webhook delivery and processing.
8. Identify unusual usage and rate-limit violations.
9. Provide sufficient information for troubleshooting.
10. Protect customer information and integration credentials.

## 3. Monitoring architecture

Integration monitoring should use the application's existing observability architecture.

```mermaid
flowchart TD
    A["Pellora Integration Layer"] --> B["Integration Metrics"]
    A --> C["Structured Logs"]
    A --> D["Distributed Traces"]
    A --> E["Operation Records"]
    B --> F["Metrics Collection"]
    C --> G["Log Collection"]
    D --> H["Trace Collection"]
    E --> I["Integration Status"]
    F --> J["Monitoring Dashboards"]
    G --> J
    H --> J
    I --> J
    J --> K["Alerts and Notifications"]
    K --> L["Engineering / Operations Team"]
```

Monitoring components should be independent of external provider availability wherever possible.

The specific monitoring platform has not yet been selected.

## 4. Monitoring responsibilities

### 4.1 Integration service

The integration service should record:

- Integration name.
- Operation type.
- Provider request reference.
- Execution duration.
- Outcome.
- Error category.
- Retry attempt.
- Environment.
- Correlation identifier.

### 4.2 Background workers

Workers should expose:

- Pending operation count.
- Processing operation count.
- Completed operation count.
- Failed operation count.
- Retry backlog.
- Oldest pending operation age.
- Processing duration.
- Worker availability.

### 4.3 Webhook processing

Webhook monitoring should track:

- Incoming event count.
- Signature verification failures.
- Duplicate events.
- Accepted events.
- Processing failures.
- Processing duration.
- Unprocessed event count.
- Delayed events.

### 4.4 Operations team

The operations team should:

- Review integration dashboards.
- Investigate alerts.
- Coordinate provider-related incidents.
- Monitor recovery.
- Review recurring failures.
- Maintain integration runbooks.

## 5. Standard integration metrics

Use consistent metric names and definitions across integrations.

| Metric | Description |
|---|---|
| `integration_requests_total` | Total external API requests |
| `integration_success_total` | Successful external operations |
| `integration_failures_total` | Failed external operations |
| `integration_request_duration_seconds` | External request duration |
| `integration_timeouts_total` | Timed-out requests |
| `integration_retries_total` | Retry attempts |
| `integration_rate_limits_total` | Rate-limit responses |
| `integration_auth_failures_total` | Authentication failures |
| `integration_operations_pending` | Pending integration operations |
| `integration_operations_failed` | Failed operations |
| `integration_webhooks_received_total` | Incoming webhook events |
| `integration_webhooks_failed_total` | Failed webhook processing |

These names are illustrative conventions. The final metric implementation should follow the selected observability platform.

### 5.1 Metric dimensions

Useful metric dimensions include:

- Integration name.
- Operation type.
- Environment.
- Outcome category.
- HTTP status class.
- Application version.

Avoid using high-cardinality or sensitive values such as:

- Customer IDs.
- Email addresses.
- Phone numbers.
- Access tokens.
- Full request URLs containing identifiers.
- Raw provider response content.

## 6. Provider availability monitoring

Monitor each external provider independently.

Availability monitoring may use:

- Successful request ratios.
- Provider health endpoints where available.
- Scheduled lightweight checks where supported.
- Request timeout rates.
- Authentication success rates.
- Provider status notifications.

### 6.1 Active health checks

Active health checks should only be used when supported and appropriate.

Requirements:

- Avoid expensive provider operations.
- Use dedicated test resources where necessary.
- Respect provider rate limits.
- Avoid triggering real customer notifications.
- Separate monitoring checks from business transactions.

A provider's public status page is useful context but does not guarantee that Pellora's specific integration is working.

### 6.2 Passive monitoring

Passive monitoring uses actual application requests to evaluate provider health.

It should track:

- Success rate.
- Error rate.
- Response latency.
- Timeout frequency.
- Rate-limit responses.
- Authentication failures.

Passive monitoring is generally preferred for normal integration operations.

## 7. Response-time monitoring

Measure external request duration separately from total application request duration.

Important measurements include:

- Connection establishment time.
- Provider response time.
- Total integration operation duration.
- Queue waiting time.
- Background processing duration.

Track latency distributions such as:

- Median (p50).
- p90.
- p95.
- p99.

This helps distinguish occasional slow requests from sustained provider degradation.

### 7.1 Latency objectives

Latency targets should be defined separately for each provider and operation.

Consider:

- User-facing requirements.
- Provider service expectations.
- Network conditions.
- Retry behavior.
- Worker execution constraints.

Do not apply one universal latency threshold to all integrations.

## 8. Failure monitoring

Failures should be categorized consistently.

Suggested categories:

| Category | Example |
|---|---|
| Network | Connection failure |
| Timeout | Provider response timeout |
| Authentication | Invalid API credentials |
| Authorization | Insufficient provider permissions |
| Rate limit | HTTP 429 |
| Provider server error | HTTP 5xx |
| Validation | Invalid request or response |
| Business rejection | Payment declined |
| Webhook verification | Invalid signature |
| Internal processing | Database or worker failure |

Monitoring should distinguish provider-side failures from Pellora application failures.

### 8.1 Failure-rate calculations

A simple failure-rate calculation is:

\[
Failure\ Rate =
\frac{Failed\ Operations}{Total\ Operations}
\times 100
\]

Use consistent definitions for attempted operations, retries, and logical business operations.

For example, five retries of one logical email operation should not automatically be counted as five independent customer notification failures in a business-level dashboard.

## 9. Retry and queue monitoring

Retry monitoring helps detect temporary failures that are not immediately visible to users.

Track:

- Retry attempts per integration.
- Retry success rate.
- Retry delay.
- Operations awaiting retry.
- Operations that exhausted retry limits.
- Oldest scheduled retry.
- Queue depth.
- Queue processing delay.

### 9.1 Queue health

A healthy background-processing system should:

- Process eligible tasks continuously.
- Recover from worker interruptions.
- Avoid unlimited queue growth.
- Prevent duplicate business effects.
- Expose failed and delayed tasks.

Monitor both queue depth and the age of the oldest pending operation.

Queue depth alone may not reveal a problem when a small number of tasks remain stuck for a long time.

### 9.2 Exhausted operations

Operations that exceed retry limits should be visible for investigation.

Examples include:

- Failed booking confirmation emails.
- Repeated push notification failures.
- Failed file processing.
- Unprocessed webhook events.
- Uncertain payment operations.

High-impact exhausted operations should trigger alerts.

## 10. Webhook monitoring

Monitor webhook delivery and processing as separate stages.

### 10.1 Incoming webhook metrics

Track:

- Total received events.
- Valid signatures.
- Invalid signatures.
- Duplicate events.
- Unknown event types.
- Invalid payloads.
- Provider identity mismatches.

### 10.2 Processing metrics

Track:

- Accepted events.
- Pending events.
- Processing duration.
- Successful processing.
- Failed processing.
- Retry count.
- Dead-letter or manual-review count.

### 10.3 Webhook security alerts

Generate alerts for suspicious patterns such as:

- Sudden increases in invalid signatures.
- Repeated requests with invalid authentication.
- Unusual event volume.
- Repeated replay attempts.
- Unexpected provider identifiers.

Webhook monitoring must avoid logging full sensitive payloads.

## 11. Integration-specific monitoring

### 11.1 Email monitoring

Monitor:

- Submission attempts.
- Provider acceptance.
- Rejection responses.
- Delivery events where available.
- Bounce events.
- Complaint events where available.
- Authentication failures.
- Rate limits.
- Delivery webhook processing.

Distinguish provider acceptance from actual delivery.

### 11.2 Push notification monitoring

Monitor:

- FCM request count.
- Successful provider responses.
- Failed dispatches.
- Invalid registration tokens.
- Token cleanup.
- Retry attempts.
- Notification processing delay.

FCM acceptance does not guarantee that a notification reached the device or was displayed.

### 11.3 WhatsApp click-to-chat monitoring

The initial WhatsApp integration uses user-controlled click-to-chat links.

Pellora can monitor:

- Link generation attempts.
- Invalid contact number errors.
- Link generation failures.
- Application-level external link launch errors where observable.

Pellora cannot reliably monitor whether the user sent the message or whether WhatsApp delivered it.

Do not report click-to-chat link generation as confirmed message delivery.

### 11.4 File storage monitoring

Monitor:

- Upload attempts.
- Upload success and failure.
- Download request failures.
- Storage latency.
- Storage capacity and quota.
- Signed URL generation failures.
- Deletion failures.
- Incomplete uploads.
- Orphaned objects.

Storage monitoring should also identify inconsistencies between database metadata and stored files.

### 11.5 Maps and location monitoring

Monitor:

- Geocoding request volume.
- Provider response times.
- Successful lookups.
- Failed lookups.
- Rate-limit responses.
- Invalid responses.
- Cache hit rate.
- Provider quota usage where available.

Avoid recording precise customer coordinates in ordinary monitoring metrics or logs.

### 11.6 Payment gateway monitoring

When payment integration is introduced, monitor:

- Payment creation attempts.
- Successful and failed transactions.
- Pending transactions.
- Uncertain outcomes.
- Webhook verification failures.
- Refund attempts.
- Refund failures.
- Provider reconciliation mismatches.

Payment monitoring should distinguish:

- Technical request success.
- Provider transaction acceptance.
- Verified payment completion.
- Refund completion.

Financial reconciliation issues require appropriate operational attention.

## 12. Logging and trace correlation

Integration logs should use structured fields.

Example:

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "ERROR",
  "service": "pellora-back",
  "integration": "email",
  "operation": "send_booking_confirmation",
  "status": "retry_scheduled",
  "attempt": 2,
  "error_category": "provider_timeout",
  "correlation_id": "example-correlation-id",
  "duration_ms": 8500
}
```

This example contains illustrative values.

### 12.1 Correlation

Use correlation identifiers to connect:

- User API requests.
- Business operations.
- Background jobs.
- External API requests.
- Webhook processing.
- Related log entries.

Do not use correlation identifiers as authentication credentials.

### 12.2 Sensitive data protection

Never log:

- API keys.
- OAuth tokens.
- Passwords.
- Webhook secrets.
- Private signing keys.
- Full payment details.
- Unnecessary customer contact information.
- Sensitive request or response payloads.

Apply redaction before logs are exported to monitoring systems.

## 13. Dashboards

Pellora should provide dashboards at multiple levels.

### 13.1 Integration overview dashboard

Show:

- Overall integration status.
- Success rate by provider.
- Failure rate by provider.
- Request latency.
- Timeout count.
- Retry volume.
- Pending operations.
- Exhausted operations.
- Active alerts.

### 13.2 Provider-specific dashboard

Each provider dashboard should include:

- Request volume.
- Success and failure counts.
- Response-time distribution.
- Error categories.
- Rate-limit responses.
- Authentication failures.
- Retry behavior.
- Provider-specific metrics.

### 13.3 Webhook dashboard

Show:

- Incoming event volume.
- Signature verification results.
- Duplicate event count.
- Processing success rate.
- Pending events.
- Failed events.
- Processing delay.

### 13.4 Background processing dashboard

Show:

- Queue depth.
- Oldest pending operation age.
- Worker availability.
- Processing throughput.
- Retry backlog.
- Exhausted tasks.
- Dead-letter or manual-review operations.

### 13.5 Business impact dashboard

Where appropriate, aggregate integration metrics alongside business outcomes.

Examples:

- Booking confirmations awaiting notification.
- Reminder delivery failures.
- File uploads awaiting processing.
- Unresolved payment operations.
- Webhook events affecting booking or payment state.

Business dashboards must avoid unnecessary exposure of customer-level personal information.

## 14. Alerting strategy

Alerts should identify actionable problems rather than every individual failed request.

### 14.1 Alert severity

| Severity | Description | Example |
|---|---|---|
| Critical | Major business or security impact | Payment processing outage |
| High | Important integration unavailable | Sustained email provider outage |
| Medium | Degraded integration behavior | Increasing retry backlog |
| Low | Minor or isolated issue | Occasional transient timeout |

### 14.2 Recommended alerts

| Alert | Condition |
|---|---|
| Provider unavailable | Sustained request failure rate |
| High latency | Provider response time exceeds configured objective |
| Authentication failure | Repeated credential rejection |
| Rate-limit pressure | Sustained HTTP 429 responses |
| Retry backlog | Pending retries exceed expected levels |
| Exhausted operations | Important operations exceed retry limits |
| Webhook backlog | Accepted events remain unprocessed |
| Signature failures | Unusual increase in invalid signatures |
| Storage inconsistency | Metadata and object state mismatch |
| Payment uncertainty | Transaction outcome remains unresolved |

Alert thresholds must be calibrated using real traffic and provider behavior.

### 14.3 Alert routing

Route alerts to the appropriate responsible team.

Examples:

- Application integration failures: backend engineering.
- Infrastructure connectivity: operations.
- Credential or signature anomalies: security and engineering.
- Payment reconciliation: authorized finance or operations personnel.

Avoid including credentials or personal information in alert messages.

## 15. Provider outage handling

When an external provider experiences an outage:

1. Detect the problem through monitoring.
2. Determine the affected integration and operations.
3. Assess customer and business impact.
4. Check the provider's official status information.
5. Enable appropriate retry or circuit-breaker behavior.
6. Preserve pending operations.
7. Communicate internally.
8. Monitor provider recovery.
9. Reprocess eligible operations safely.
10. Verify that backlogs have cleared.

A provider outage must not automatically make unrelated Pellora functionality unavailable.

For example, a temporary email outage should not prevent a booking from being confirmed if email delivery is an asynchronous side effect.

## 16. Monitoring security and privacy

Monitoring systems must follow Pellora's security and privacy requirements.

Requirements:

- Restrict access to dashboards and logs.
- Use role-based access where supported.
- Redact sensitive information.
- Protect monitoring credentials.
- Encrypt monitoring traffic where supported.
- Define log and metric retention policies.
- Audit access to sensitive operational records.
- Avoid exposing customer-level details in shared dashboards.
- Keep production monitoring separate from development monitoring.

Monitoring must not become a secondary source of unnecessary personal data.

## 17. Implementation recommendations

Monitoring should be introduced incrementally.

### Phase 1: Basic integration visibility

- Add structured integration logs.
- Track success and failure counts.
- Measure request durations.
- Record error categories.
- Include correlation identifiers.

### Phase 2: Reliability monitoring

- Track retries and timeouts.
- Monitor background queues.
- Track exhausted operations.
- Add provider-specific dashboards.
- Configure operational alerts.

### Phase 3: Advanced observability

- Introduce distributed tracing.
- Add provider-specific service objectives.
- Track webhook processing delays.
- Monitor circuit-breaker state.
- Add business impact dashboards.
- Introduce automated anomaly detection where justified.

The monitoring vendor and deployment approach remain unselected.

## 18. Implementation checklist

### Metrics

- [ ] Request volume is measured.
- [ ] Success and failure rates are tracked.
- [ ] Response durations are recorded.
- [ ] Timeout and rate-limit events are tracked.
- [ ] Retry activity is measured.
- [ ] Queue health is monitored.
- [ ] Webhook processing is monitored.

### Logs and traces

- [ ] Structured logging is implemented.
- [ ] Correlation identifiers are propagated.
- [ ] Sensitive information is redacted.
- [ ] Provider request references are recorded where available.
- [ ] Trace correlation is supported where practical.

### Dashboards

- [ ] Integration overview dashboard exists.
- [ ] Provider-specific metrics are available.
- [ ] Webhook dashboard exists.
- [ ] Background processing dashboard exists.
- [ ] Business impact metrics are available where appropriate.

### Alerts

- [ ] Provider outages trigger alerts.
- [ ] Authentication failures are monitored.
- [ ] Retry backlogs are monitored.
- [ ] Exhausted operations are visible.
- [ ] Webhook failures trigger appropriate alerts.
- [ ] Payment uncertainty is monitored when payment support is introduced.

### Security and operations

- [ ] Dashboard access is restricted.
- [ ] Monitoring data is protected.
- [ ] Retention policies are defined.
- [ ] Provider outage procedures are documented.
- [ ] Alerts have responsible owners.
- [ ] Monitoring configuration is tested.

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
- `retry-and-failure-handling.md`
- `integration-testing.md`
- `integration-checklist.md`
- `technical/monitoring/monitoring-architecture.md`
- `technical/monitoring/metrics-and-dashboards.md`
- `technical/monitoring/alerting-strategy.md`
- `technical/monitoring/logging-strategy.md`
