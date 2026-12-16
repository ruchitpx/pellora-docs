# Integration Architecture

## 1. Purpose

This document defines the architecture for connecting Pellora with external services, third-party APIs, and infrastructure dependencies.

The integration architecture establishes a consistent approach for:

- Communicating with external providers.
- Isolating provider-specific implementations.
- Managing credentials and configuration.
- Handling external service failures.
- Processing asynchronous operations.
- Securing external communication.
- Monitoring integration health.
- Supporting future provider changes.

The Django backend owns external service communication that requires privileged credentials or business-rule enforcement.

## 2. Architectural principles

Pellora integrations should follow these principles.

### 2.1 Centralized integration management

External service communication should be managed through the backend integration layer.

Angular and Flutter should not independently implement privileged integrations using secret API credentials.

The backend remains responsible for:

- Validating application requests.
- Applying business rules.
- Authorizing operations.
- Selecting the appropriate integration.
- Handling provider responses.
- Recording relevant operational outcomes.

### 2.2 Separation of concerns

Business logic should not directly depend on a specific external provider.

For example, booking logic should request that a notification be sent without depending on the implementation details of an email provider or push notification SDK.

### 2.3 Provider independence

Provider-specific code should be isolated behind well-defined interfaces.

This allows Pellora to replace an email provider or storage provider without rewriting unrelated business logic.

### 2.4 Failure isolation

External service failures should not unnecessarily interrupt core booking operations.

For example, a temporary email outage should not prevent a valid booking from being created when the notification can safely be queued for later processing.

### 2.5 Observability

Integration operations should generate sufficient logs, metrics, and traces to support investigation.

Sensitive credentials and personal information must not be exposed through telemetry.

## 3. High-level architecture

```mermaid
flowchart TD
    A["Angular Frontend"] --> API["Django REST API"]
    B["Flutter Mobile App"] --> API

    API --> APP["Application Services"]
    APP --> INT["Integration Layer"]

    APP --> DB["PostgreSQL"]
    APP --> Q["Background Task Processing"]

    INT --> EMAIL["Email Adapter"]
    INT --> PUSH["Push Notification Adapter"]
    INT --> WA["WhatsApp Adapter"]
    INT --> STORAGE["Storage Adapter"]

    EMAIL --> EP["Email Provider"]
    PUSH --> FCM["Firebase Cloud Messaging"]
    WA --> WHATSAPP["WhatsApp"]
    STORAGE --> FS["Storage Service"]

    Q --> INT
```

The integration layer acts as the boundary between Pellora's application services and external systems.

The exact task queue and storage technologies remain implementation decisions.

## 4. Integration layers

The backend integration architecture can be divided into several layers.

### 4.1 Application layer

The application layer contains Pellora's business use cases.

Examples:

- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Notification scheduling.
- Provider profile management.
- Media upload workflows.

Application services should coordinate integration operations without containing provider-specific HTTP or SDK details.

### 4.2 Integration interface layer

This layer defines contracts used by application services.

Examples:

```python
from typing import Protocol


class EmailProvider(Protocol):
    def send_email(
        self,
        recipient: str,
        subject: str,
        body: str,
    ) -> None:
        ...


class PushNotificationProvider(Protocol):
    def send_notification(
        self,
        device_token: str,
        title: str,
        message: str,
    ) -> None:
        ...


class FileStorageProvider(Protocol):
    def save(
        self,
        file,
        path: str,
    ) -> str:
        ...
```

These interfaces are illustrative. Production contracts should define appropriate return types, domain-specific exceptions, delivery semantics, and metadata.

### 4.3 Provider adapter layer

Provider adapters implement the integration interfaces.

Examples:

- SMTP email adapter.
- Transactional email API adapter.
- Firebase Cloud Messaging adapter.
- Cloud storage adapter.
- Local development storage adapter.

An adapter translates Pellora's internal operations into the provider's required request format.

### 4.4 Infrastructure layer

This layer manages shared technical concerns:

- HTTP communication.
- Authentication.
- Timeouts.
- Retry policies.
- Configuration.
- Logging.
- Metrics.
- Exception translation.

Infrastructure code should be reusable across integrations where appropriate.

## 5. Integration categories

Pellora integrations can be grouped into the following categories.

| Category | Purpose | Current direction |
|---|---|---|
| Email | Transactional communication | Provider to be selected |
| Push notifications | Mobile notifications | Firebase Cloud Messaging |
| WhatsApp | Customer-provider communication | Click-to-chat |
| File storage | Media and document storage | Provider to be selected |
| Maps | Location and geographical services | Future |
| Payments | Payment collection and verification | Future |

Each integration should have its own implementation and operational documentation.

## 6. Integration lifecycle

Every integration should follow a consistent lifecycle.

```mermaid
flowchart TD
    A["Application Request"] --> B["Validate Request"]
    B --> C["Authorize Operation"]
    C --> D["Create Integration Operation"]
    D --> E["Execute Adapter"]
    E --> F{"Success?"}
    F -->|Yes| G["Record Success"]
    F -->|No| H["Classify Failure"]
    H --> I{"Retryable?"}
    I -->|Yes| J["Schedule Retry"]
    I -->|No| K["Record Permanent Failure"]
    J --> E
    G --> L["Return Result"]
    K --> L
```

The lifecycle varies depending on whether an integration is synchronous or asynchronous.

For asynchronous operations, the API may acknowledge that the operation has been scheduled without claiming that the external action has completed.

## 7. Synchronous and asynchronous integrations

### 7.1 Synchronous operations

A synchronous integration waits for the external provider to respond before completing the current operation.

Suitable examples may include:

- Validating a request against a required external service.
- Generating a storage reference.
- Retrieving information needed immediately by an application workflow.

Synchronous operations should:

- Use bounded timeouts.
- Handle provider errors.
- Avoid blocking unnecessarily.
- Return meaningful application-level errors.
- Record relevant operational information.

### 7.2 Asynchronous operations

An asynchronous integration processes work independently from the original API request.

Suitable examples include:

- Email notifications.
- Push notifications.
- Booking reminders.
- Large file processing.
- Periodic synchronization.

The backend should persist or reliably enqueue important work before acknowledging it as scheduled.

The implementation should account for process crashes, duplicate task execution, and retry behavior.

## 8. Background processing architecture

Asynchronous integration operations may use a background task system.

A recommended conceptual flow:

1. An application service creates an integration operation.
2. The operation is persisted or reliably scheduled.
3. A worker retrieves the pending operation.
4. The worker invokes the relevant adapter.
5. The adapter communicates with the provider.
6. The result is recorded.
7. Temporary failures are retried according to policy.
8. Permanent failures are made available for investigation.

### 8.1 Reliable task scheduling

Where the application requires reliable event delivery, consider a transactional outbox pattern.

The booking transaction and its related outbox event are committed together in PostgreSQL.

A background worker later processes the event and initiates the external operation.

This reduces the risk of a booking being committed while its corresponding notification event is lost.

### 8.2 Idempotent processing

Workers may process the same operation more than once.

Integration handlers should therefore use stable operation identifiers or idempotency mechanisms where supported.

Duplicate processing should not create unintended duplicate business effects.

## 9. Integration configuration

Provider configuration should be externalized.

Configuration may include:

- Provider selection.
- API base URL.
- API key or credentials.
- Sender identity.
- Request timeout.
- Retry settings.
- Storage bucket or container.
- Region.
- Webhook configuration.

Configuration must be environment-specific.

Example environment variable names:

```env
EMAIL_PROVIDER=
EMAIL_API_KEY=
EMAIL_SENDER=

FCM_PROJECT_ID=

STORAGE_PROVIDER=
STORAGE_BUCKET=

INTEGRATION_TIMEOUT_SECONDS=10
INTEGRATION_MAX_RETRIES=3
```

These names are illustrative and should be aligned with the final environment configuration standard.

Secrets must not be committed to source control.

## 10. Error handling

Integration failures should be translated into consistent internal error categories.

Recommended categories:

| Error category | Description |
|---|---|
| Authentication failure | Provider rejected credentials |
| Authorization failure | Provider account lacks permission |
| Validation failure | Request is invalid |
| Rate limit | Provider rejected requests due to limits |
| Timeout | Provider did not respond in time |
| Connection failure | Network communication failed |
| Provider error | Provider returned an unsuccessful response |
| Invalid response | Response could not be interpreted |
| Permanent failure | Operation cannot be retried safely |

The integration layer should distinguish retryable failures from permanent failures.

Application services should not need to understand provider-specific error codes.

## 11. Retry strategy

Retries should be controlled and predictable.

Recommended behavior:

- Retry temporary network failures.
- Retry provider rate limits according to provider guidance.
- Use exponential backoff with jitter where appropriate.
- Respect provider retry headers where available.
- Set a maximum retry count.
- Avoid retrying permanent validation failures.
- Track retry attempts.
- Provide a mechanism for investigating exhausted retries.

A retry policy should be defined separately for each integration because external providers have different guarantees and rate limits.

## 12. Timeouts and circuit breakers

### 12.1 Timeouts

Every external request should have a defined timeout.

Timeout values should reflect:

- Provider response characteristics.
- User-facing latency requirements.
- Operation criticality.
- Network behavior.
- Retry policy.

Avoid unlimited waiting.

### 12.2 Circuit breakers

A circuit breaker can temporarily stop calls to a failing external service.

Typical states:

- Closed: Requests are allowed.
- Open: Requests are rejected or deferred.
- Half-open: A limited number of requests are allowed to test recovery.

Circuit breakers are useful when repeated provider failures could consume resources or destabilize Pellora.

They should be applied according to integration requirements rather than automatically to every dependency.

## 13. Authentication and credentials

External provider credentials must be managed securely.

Requirements:

- Store secrets in approved secret storage or secure environment configuration.
- Never expose privileged credentials to Angular or Flutter.
- Restrict credentials to the minimum required permissions.
- Rotate credentials when required.
- Avoid logging authentication headers.
- Use provider-supported secure authentication methods.
- Separate credentials across development, staging, and production.

For incoming webhooks, validate provider signatures or another supported authenticity mechanism.

## 14. Webhook architecture

Some providers may communicate with Pellora through webhooks.

Webhook handling should include:

- Public HTTPS endpoint.
- Signature verification.
- Request validation.
- Event identification.
- Duplicate event detection.
- Safe event persistence.
- Asynchronous processing where appropriate.
- Processing outcome logging.
- Retry and failure handling.

Webhook handlers should return a suitable response after accepting or rejecting the request.

Expensive business processing should generally be moved to a background worker after the event has been safely recorded.

Detailed webhook standards are documented separately in `webhook-architecture.md`.

## 15. Data contracts

Integration adapters should translate external data into Pellora's internal representations.

Recommended practices:

- Validate external responses.
- Avoid exposing provider response formats directly to application services.
- Normalize provider error information.
- Handle missing or unexpected fields.
- Version internal contracts when necessary.
- Avoid storing unnecessary provider data.
- Preserve provider references required for support or reconciliation.

Provider-specific models should remain within the integration boundary where practical.

## 16. Integration security

The integration architecture should enforce:

- HTTPS communication.
- Secure credential storage.
- Request and response validation.
- Webhook authenticity checks.
- Least-privilege permissions.
- Restricted outbound access where practical.
- Safe file handling.
- Rate limiting where appropriate.
- Sensitive data redaction.
- Audit logging for privileged operations.

Integration failures should not expose internal stack traces or credentials through public API responses.

## 17. Monitoring and observability

Each integration should expose operational signals.

### Metrics

- Request count.
- Success count.
- Failure count.
- Request latency.
- Timeout count.
- Retry count.
- Rate-limit responses.
- Pending operation count.
- Permanent failure count.

### Logs

Integration logs should include:

- Integration name.
- Operation type.
- Environment.
- Result.
- Error category.
- Correlation identifier.
- Provider request reference where safe.
- Duration.

Do not log API keys, authentication headers, or unnecessary personal information.

### Tracing

Where distributed tracing is supported, include spans for:

- Integration adapter execution.
- External HTTP requests.
- Background task processing.
- Webhook receipt and processing.

See the monitoring documentation for detailed observability standards.

## 18. Testing architecture

Every integration should have tests at multiple levels.

### Unit tests

Test:

- Adapter request construction.
- Response parsing.
- Error translation.
- Retry classification.
- Configuration validation.
- Idempotency behavior.

### Integration tests

Test:

- Communication with a provider's sandbox where available.
- Authentication.
- Request and response compatibility.
- Provider-specific failure handling.
- Webhook verification.

### End-to-end tests

Test complete application workflows involving integrations.

For example:

1. A booking is created.
2. A notification operation is scheduled.
3. A worker processes the operation.
4. The provider accepts the request.
5. Pellora records the outcome.

Tests should not send real customer notifications unintentionally.

## 19. Provider replacement strategy

Pellora should minimize dependence on individual providers.

When replacing a provider:

1. Identify the existing integration contract.
2. Review the new provider's capabilities.
3. Implement a new adapter.
4. Map provider responses to internal contracts.
5. Add tests.
6. Validate credentials and configuration.
7. Test in a non-production environment.
8. Plan migration and rollback.
9. Monitor behavior after deployment.

Provider replacement should preserve core business logic wherever possible.

## 20. Implementation phases

### Phase 1: Foundation

- Establish integration interfaces.
- Define configuration standards.
- Implement shared HTTP and error-handling utilities.
- Establish secure credential management.
- Add structured integration logging.

### Phase 2: Initial integrations

- Implement email provider adapter.
- Implement FCM adapter.
- Implement WhatsApp click-to-chat support.
- Implement file storage adapter.

### Phase 3: Reliability

- Add asynchronous processing where required.
- Introduce retry policies.
- Add idempotent processing.
- Introduce transactional outbox where justified.
- Add integration dashboards and alerts.

### Phase 4: Expansion

- Evaluate maps integration.
- Evaluate payment gateway integration.
- Introduce additional webhook handlers.
- Review provider replacement requirements.

## 21. Architecture checklist

### Structure

- [ ] Integration layer is separated from business logic.
- [ ] Provider-specific adapters are implemented.
- [ ] Internal integration contracts are documented.
- [ ] Application services depend on stable interfaces.
- [ ] Provider configuration is externalized.

### Reliability

- [ ] External requests have timeouts.
- [ ] Retry behavior is documented.
- [ ] Retryable and permanent errors are distinguished.
- [ ] Idempotency is considered.
- [ ] Asynchronous operations are handled safely.
- [ ] Important task scheduling is reliable.
- [ ] Provider failures do not unnecessarily block bookings.

### Security

- [ ] Credentials are stored securely.
- [ ] Privileged credentials remain on the backend.
- [ ] HTTPS is used.
- [ ] Webhook authenticity is verified.
- [ ] Sensitive information is excluded from logs.
- [ ] Provider permissions follow least privilege.

### Observability

- [ ] Integration metrics are collected.
- [ ] Integration errors are logged.
- [ ] Integration operations can be correlated.
- [ ] Dashboards are available.
- [ ] Important failures generate alerts.

### Testing

- [ ] Adapter unit tests exist.
- [ ] Provider sandbox tests are available where supported.
- [ ] Error handling is tested.
- [ ] Retry behavior is tested.
- [ ] Duplicate processing is tested.
- [ ] Complete integration workflows are tested.

## 22. Related documentation

- [Integrations overview](README.md)
- [Integration standards](integration-standards.md)
- [Email integration](email-integration.md)
- [Push notifications integration](push-notifications-integration.md)
- [WhatsApp integration](whatsapp-integration.md)
- [File storage integration](file-storage-integration.md)
- [Maps and location integration](maps-and-location-integration.md)
- [Payment gateway integration](payment-gateway-integration.md)
- [Webhook architecture](webhook-architecture.md)
- [External API security](external-api-security.md)
- [Retry and failure handling](retry-and-failure-handling.md)
- [Integration testing](integration-testing.md)
- [Integration monitoring](integration-monitoring.md)
- [Integration checklist](integration-checklist.md)

---

**Document status:** Initial technical specification.

**Important:** The integration architecture defines recommended boundaries and patterns. Specific providers, task queue technology, storage infrastructure, and deployment arrangements remain subject to implementation decisions.