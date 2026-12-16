# Email Integration

## 1. Purpose

This document defines the architecture, implementation approach, and operational requirements for integrating email services into Pellora.

Email is used to deliver transactional communication to customers, providers, and authorized staff.

Examples include:

- Account verification.
- Password reset instructions.
- Booking request notifications.
- Booking confirmations.
- Booking cancellation notifications.
- Booking reminders.
- Provider account notifications.
- Important service-related announcements.

The email provider has not yet been selected. The implementation should therefore remain provider-independent.

## 2. Architectural overview

All privileged email operations should be initiated and managed by the Django backend.

Angular and Flutter should communicate with the Pellora REST API rather than directly sending emails through a provider using privileged credentials.

```mermaid
flowchart TD
    A["Angular Frontend"] --> API["Django REST API"]
    B["Flutter Mobile App"] --> API

    API --> APP["Application Services"]
    APP --> DB["PostgreSQL"]
    APP --> OUTBOX["Notification Event / Outbox"]

    OUTBOX --> WORKER["Background Worker"]
    WORKER --> EMAIL["Email Integration Service"]
    EMAIL --> ADAPTER["Email Provider Adapter"]
    ADAPTER --> PROVIDER["External Email Provider"]
    PROVIDER --> RECIPIENT["Recipient Email Inbox"]
```

The architecture separates booking operations from email delivery.

A booking should not normally fail simply because an email provider is temporarily unavailable.

## 3. Email integration responsibilities

The email integration is responsible for:

- Sending transactional emails.
- Rendering approved email templates.
- Validating recipient addresses.
- Applying sender configuration.
- Communicating with the selected email provider.
- Handling provider responses.
- Recording delivery-related information.
- Handling temporary failures.
- Preventing unintended duplicate sends.
- Exposing operational metrics.

Business services remain responsible for deciding when an email should be sent and what business event it represents.

## 4. Provider selection

The email provider is an open implementation decision.

Potential provider categories include:

- Transactional email API services.
- SMTP-based email services.
- Managed cloud email services.

Provider evaluation should consider:

| Criterion | Evaluation |
|---|---|
| Deliverability | Inbox placement and reputation |
| Reliability | Service availability |
| API support | Developer experience and API capabilities |
| SMTP support | Compatibility with existing tooling |
| Templates | Support for reusable templates |
| Webhooks | Delivery, bounce, and complaint events |
| Security | Authentication and access controls |
| Rate limits | Sending quotas and throttling |
| Pricing | Cost at expected email volume |
| Regional support | Availability and data-handling considerations |

The selected provider should support reliable transactional email delivery and provide adequate operational visibility.

## 5. Backend integration structure

An illustrative Django structure:

```text
apps/
└── integrations/
    └── email/
        ├── __init__.py
        ├── interfaces.py
        ├── services.py
        ├── exceptions.py
        ├── templates.py
        ├── adapters/
        │   ├── __init__.py
        │   └── provider_adapter.py
        ├── tasks.py
        └── tests/
            ├── test_services.py
            ├── test_adapter.py
            └── test_tasks.py

templates/
└── emails/
    ├── base.html
    ├── account/
    ├── bookings/
    └── providers/
```

The final structure should align with the backend's actual application organization.

## 6. Email service interface

Application services should depend on a stable internal email interface.

Illustrative Python contract:

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass
class EmailMessage:
    recipient: str
    subject: str
    html_body: str
    text_body: str


@dataclass
class EmailResult:
    accepted: bool
    provider_reference: str | None = None


class EmailProvider(Protocol):
    def send(
        self,
        message: EmailMessage,
    ) -> EmailResult:
        ...
```

The actual implementation should define appropriate exceptions, operation identifiers, and delivery-state semantics.

Provider-specific request formats must remain inside the adapter.

## 7. Email categories

Pellora emails should be grouped by purpose.

### 7.1 Account emails

Examples:

- Account verification.
- Password reset.
- Security-related account notifications.
- Email address change confirmation.

Account emails should use secure, time-limited links or tokens where required.

### 7.2 Booking emails

Examples:

- Booking request received.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.
- Booking reminder.

Booking emails should reflect the actual booking state recorded by the backend.

### 7.3 Provider emails

Examples:

- New booking request.
- Booking cancellation.
- Upcoming appointment reminder.
- Important provider account notifications.

The recipient must be determined using the backend's authorization and account relationship rules.

### 7.4 Administrative emails

Administrative notifications should be limited to operationally necessary events.

Do not distribute customer or provider information broadly.

## 8. Booking notification triggers

Email notifications should be triggered by meaningful business events.

| Booking event | Possible recipient | Email purpose |
|---|---|---|
| Booking requested | Customer | Request acknowledgement |
| Booking requested | Provider | New request notification |
| Booking confirmed | Customer | Confirmation |
| Booking confirmed | Provider | Confirmation update |
| Booking cancelled | Relevant parties | Cancellation notification |
| Booking rescheduled | Relevant parties | Updated appointment details |
| Booking reminder due | Customer and/or provider | Appointment reminder |
| Booking completed | Customer | Follow-up communication |

The exact notification policy should be configurable and documented separately.

A notification must not imply that a booking is confirmed when its actual status is still `requested`.

## 9. Email templates

Email templates should be maintained centrally.

Recommended characteristics:

- Consistent Pellora branding.
- Responsive HTML layout.
- Plain-text alternative.
- Clear subject lines.
- Accessible typography.
- Meaningful links.
- Minimal personal information.
- Consistent footer.
- Support contact information where appropriate.

Example template structure:

```text
Subject: Your Pellora booking is confirmed

Hello {{ customer_name }},

Your booking has been confirmed.

Service: {{ service_name }}
Provider: {{ provider_name }}
Date: {{ booking_date }}
Time: {{ booking_time }}
Location: {{ booking_location }}

Booking reference: {{ booking_reference }}

Thank you for using Pellora.
```

Template variables must be escaped appropriately.

Never insert untrusted user input directly into HTML without context-appropriate escaping.

## 10. Template rendering

Template rendering should be separate from provider communication.

Recommended flow:

1. A business event is generated.
2. The notification service selects the appropriate template.
3. Booking and recipient data are prepared.
4. The template is rendered.
5. HTML and plain-text content are generated.
6. The email message is submitted to the provider adapter.
7. The operation result is recorded.

Templates should not contain business logic that independently changes booking status or permissions.

## 11. Email configuration

Configuration should be externalized and environment-specific.

Illustrative environment variables:

```env
EMAIL_ENABLED=true
EMAIL_PROVIDER=
EMAIL_API_KEY=
EMAIL_SENDER=
EMAIL_SENDER_NAME=Pellora

EMAIL_REPLY_TO=

EMAIL_CONNECTION_TIMEOUT=5
EMAIL_READ_TIMEOUT=10
EMAIL_MAX_RETRIES=3
```

The final names should be aligned with the backend environment configuration standard.

Rules:

- Do not commit provider credentials.
- Use different credentials for different environments.
- Use a verified sender identity in production.
- Validate required configuration.
- Keep development and production sending behavior separate.
- Never log API keys or authentication headers.

## 12. Sending strategy

### 12.1 Asynchronous delivery

Transactional emails should generally be sent asynchronously.

This avoids making user-facing API requests wait for external email delivery.

Recommended flow:

1. A booking event is committed to PostgreSQL.
2. A notification operation is recorded or reliably queued.
3. A worker retrieves the pending operation.
4. The email service renders the message.
5. The provider adapter sends it.
6. The operation result is recorded.

### 12.2 Reliable scheduling

Where email delivery must not be lost when a process crashes, use a reliable event scheduling mechanism.

A transactional outbox is one option:

- Commit the booking change and outbox event in the same database transaction.
- A worker reads pending outbox events.
- The worker creates or processes the email operation.
- Processing state is recorded.

The exact queue and worker technology remain implementation decisions.

## 13. Delivery states

Email operations should distinguish provider acceptance from actual delivery.

A suggested internal lifecycle:

| State | Meaning |
|---|---|
| `pending` | Waiting to be processed |
| `processing` | Currently being handled |
| `accepted` | Provider accepted the submission |
| `delivered` | Provider reported successful delivery |
| `bounced` | Provider reported a bounce |
| `failed` | Operation failed |
| `retry_scheduled` | Waiting for another attempt |
| `suppressed` | Sending was intentionally prevented |

Not every provider supports every state.

The implementation should document which states can be reliably observed.

A provider accepting an email request does not guarantee that the recipient received or read the email.

## 14. Email operation records

Pellora may maintain email operation records for tracking and troubleshooting.

Suggested fields:

| Field | Description |
|---|---|
| `id` | Internal operation identifier |
| `event_type` | Business event that triggered the email |
| `recipient` | Recipient address, subject to access controls |
| `template_key` | Template identifier |
| `status` | Current operation state |
| `provider_reference` | External provider reference |
| `attempt_count` | Number of attempts |
| `last_error_category` | Normalized error category |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |
| `sent_at` | Provider submission timestamp, when applicable |

Avoid storing complete rendered email content unless there is a justified operational requirement.

Apply access restrictions and retention rules to email records.

## 15. Duplicate prevention and idempotency

Duplicate email delivery can occur when tasks are retried or workers process an operation more than once.

Use a stable operation identifier.

For example, a booking confirmation operation can be associated with:

- Booking identifier.
- Notification event type.
- Relevant booking version or event identifier.

Enforce uniqueness at the appropriate application boundary.

Where supported, pass an idempotency key to the provider.

Be aware that provider idempotency support and retention periods vary.

A local record alone cannot guarantee that an email was not delivered twice if a worker crashes after provider acceptance but before recording the result. Design retries with this uncertainty in mind.

## 16. Retry and failure handling

Retry temporary failures only.

Potential retryable failures:

- Network connection failure.
- Temporary provider outage.
- Request timeout.
- Provider rate limiting.
- Temporary server errors.

Potential permanent failures:

- Invalid recipient address.
- Authentication failure.
- Authorization failure.
- Invalid message format.
- Unsupported sender identity.
- Provider rejection that cannot be corrected through retry.

Recommended behavior:

- Use bounded retries.
- Apply exponential backoff with jitter.
- Respect provider retry guidance.
- Record each attempt.
- Stop after the configured retry limit.
- Make permanently failed operations visible to authorized operators.
- Provide a controlled mechanism for manual retry where appropriate.

Avoid automatically retrying invalid recipient addresses indefinitely.

## 17. Bounce and complaint handling

If the selected provider supports delivery webhooks, Pellora should evaluate processing:

- Hard bounces.
- Soft bounces.
- Spam complaints.
- Delivery events.
- Suppression events.

A hard bounce may indicate that an address is invalid.

A complaint may indicate that the recipient does not want further communication.

These events should update the relevant email eligibility or suppression records according to the notification policy.

Do not assume all providers expose identical webhook events.

## 18. Webhook handling

Email provider webhooks should follow Pellora's webhook security standards.

Requirements:

- HTTPS endpoint.
- Signature verification.
- Event validation.
- Duplicate event detection.
- Safe persistence.
- Asynchronous processing where appropriate.
- Event processing logs.
- Controlled failure handling.

Do not trust an incoming delivery event solely because it contains a known email address or provider reference.

## 19. Security and privacy

Email integration must protect customer and provider information.

Requirements:

- Use verified sender identities.
- Protect API credentials.
- Use secure account-related links.
- Apply expiration to verification and password reset tokens.
- Avoid including passwords or authentication tokens in email content.
- Avoid exposing unnecessary personal details.
- Restrict access to email operation records.
- Redact sensitive information from logs.
- Avoid sending sensitive information through ordinary transactional email.

Password reset and verification flows must use the backend's authentication and security rules.

## 20. Rate limits and sending quotas

The selected provider may enforce sending limits.

Pellora should:

- Monitor sending volume.
- Respect provider quotas.
- Handle throttling responses.
- Avoid uncontrolled bursts.
- Apply appropriate queue concurrency.
- Prioritize time-sensitive transactional messages where justified.
- Alert operators when usage approaches important limits.

Provider-specific sending quotas should be documented after provider selection.

## 21. Testing strategy

Email integration should be tested at multiple levels.

### 21.1 Unit tests

Test:

- Template selection.
- Template rendering.
- Recipient validation.
- Sender configuration.
- Message construction.
- Provider response mapping.
- Error classification.
- Retry behavior.
- Duplicate prevention.

### 21.2 Adapter tests

Use mocked provider responses to test:

- Successful submission.
- Authentication failure.
- Rate limiting.
- Timeout.
- Invalid response.
- Provider server errors.

### 21.3 Integration tests

Where available, use provider sandbox accounts or dedicated test environments.

Verify:

- Authentication.
- Message submission.
- Sender configuration.
- Webhook signature validation.
- Delivery event processing.

### 21.4 End-to-end tests

Test important Pellora workflows:

1. A customer creates a booking request.
2. The backend records the booking.
3. A notification operation is scheduled.
4. A worker processes the operation.
5. The email provider accepts the message.
6. Pellora records the result.

Automated tests must not send unintended messages to real customers.

## 22. Monitoring and logging

Monitor the following metrics:

- Email operations created.
- Emails accepted by provider.
- Delivery events, when available.
- Bounce rate.
- Complaint rate.
- Failure rate.
- Provider response latency.
- Retry count.
- Pending email queue size.
- Permanently failed operations.

Structured logs should include:

- Operation identifier.
- Event type.
- Template key.
- Provider identifier.
- Result state.
- Error category.
- Duration.
- Correlation identifier.

Do not log complete email bodies, credentials, or unnecessary recipient information.

## 23. Operational procedures

Authorized operators should be able to investigate:

- Emails stuck in pending state.
- Repeated provider failures.
- Invalid sender configuration.
- Provider rate limits.
- Bounced messages.
- Webhook processing failures.
- Unexpected notification volume.

Operational procedures should define:

- How to inspect failed operations.
- How to identify provider outages.
- How to retry eligible messages.
- How to prevent duplicate sending.
- How to handle invalid recipient addresses.
- How to verify recovery after an incident.

Manual retry operations must be permission-controlled and auditable.

## 24. Development and production behavior

### Development

- Use a local email backend, mock provider, or dedicated test account.
- Avoid sending real customer emails.
- Display or capture test messages safely.
- Keep test credentials separate.

### Staging

- Use staging credentials and approved test recipients.
- Validate templates and provider configuration.
- Test webhook processing.
- Verify retry and failure behavior.

### Production

- Use verified sender identities.
- Protect provider credentials.
- Monitor sending quotas.
- Enable operational alerts.
- Apply approved notification policies.
- Restrict manual retry permissions.

## 25. Implementation checklist

### Architecture

- [ ] Email provider interface is defined.
- [ ] Provider adapter is isolated.
- [ ] Business services use the internal interface.
- [ ] Templates are maintained centrally.
- [ ] Email operations are decoupled from booking transactions.

### Configuration

- [ ] Provider is selected and documented.
- [ ] Credentials are environment-specific.
- [ ] Sender identity is verified.
- [ ] Timeouts are configured.
- [ ] Sending can be disabled safely.

### Reliability

- [ ] Asynchronous processing is implemented where appropriate.
- [ ] Important notification events are reliably scheduled.
- [ ] Retry policies are bounded.
- [ ] Duplicate prevention is implemented.
- [ ] Provider acceptance is distinguished from delivery.
- [ ] Failed operations can be investigated.

### Security

- [ ] Credentials are protected.
- [ ] Account links are secure and time-limited.
- [ ] Email content avoids unnecessary personal data.
- [ ] Webhooks are authenticated.
- [ ] Logs exclude secrets and sensitive content.

### Testing and monitoring

- [ ] Template tests exist.
- [ ] Adapter tests exist.
- [ ] Failure scenarios are tested.
- [ ] Provider sandbox testing is available where supported.
- [ ] Email metrics are monitored.
- [ ] Operational procedures are documented.

## 26. Related documentation

- [Integrations overview](README.md)
- [Integration architecture](integration-architecture.md)
- [Integration standards](integration-standards.md)
- [Push notifications integration](push-notifications-integration.md)
- [WhatsApp integration](whatsapp-integration.md)
- [File storage integration](file-storage-integration.md)
- [Webhook architecture](webhook-architecture.md)
- [External API security](external-api-security.md)
- [Retry and failure handling](retry-and-failure-handling.md)
- [Integration testing](integration-testing.md)
- [Integration monitoring](integration-monitoring.md)

---

**Document status:** Initial technical specification.

**Important:** The email provider, sending quotas, webhook capabilities, and exact delivery guarantees remain open decisions until a provider is selected and evaluated.