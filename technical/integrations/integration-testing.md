# Integration Testing

## 1. Purpose

This document defines the testing strategy for external service integrations in Pellora.

Integration testing verifies that Pellora communicates correctly with external providers, handles responses safely, and recovers from failures without compromising application data or business operations.

Pellora integrates with or plans to integrate with:

- Email delivery providers.
- Firebase Cloud Messaging (FCM).
- WhatsApp click-to-chat.
- File storage providers.
- Maps and location services.
- Payment gateways in a future phase.
- External webhook providers.

The selected providers for several integrations have not yet been finalized. Tests must therefore support provider-independent application logic and provider-specific adapters.

## 2. Testing objectives

Integration testing should verify that:

1. External API requests are constructed correctly.
2. Authentication and credentials are handled securely.
3. External responses are validated correctly.
4. Integration failures do not corrupt internal data.
5. Retry and timeout policies work as expected.
6. Duplicate operations do not create duplicate business effects.
7. Webhooks are authenticated and processed safely.
8. Provider-specific behavior is isolated behind adapters.
9. Sensitive information is not exposed.
10. Integration behavior remains consistent across development, staging, and production configurations.

## 3. Testing levels

Pellora should use multiple levels of integration testing.

| Test level | Purpose | External provider required |
|---|---|---|
| Unit tests | Test integration logic and validation | No |
| Adapter tests | Verify provider-specific request and response handling | Usually no |
| Contract tests | Verify expected provider API contracts | Optional |
| Integration tests | Test interaction between application components | Sometimes |
| Sandbox tests | Verify behavior against provider test environments | Yes |
| End-to-end tests | Validate complete user-facing workflows | Optional |
| Failure tests | Verify timeout, retry, and recovery behavior | Usually simulated |

Most automated CI tests should run without depending on live external providers.

## 4. Integration testing architecture

External integrations should be tested through the same interfaces used by application services.

```mermaid
flowchart TD
    A["Automated Test Suite"] --> B["Business Service"]
    B --> C["Integration Interface"]
    C --> D{"Test Mode"}
    D -->|Mock| E["Mock Provider"]
    D -->|Fake| F["Fake Adapter"]
    D -->|Sandbox| G["Provider Sandbox"]
    E --> H["Assertions"]
    F --> H
    G --> H
```

### 4.1 Provider abstraction

Integration services should depend on internal interfaces rather than directly coupling business logic to provider SDKs.

For example:

```python
from typing import Protocol


class EmailProvider(Protocol):
    def send_email(
        self,
        recipient: str,
        subject: str,
        body: str,
    ) -> str:
        ...
```

A test implementation can simulate successful and failed responses without sending real email.

### 4.2 Test isolation

Tests should:

- Use isolated test data.
- Avoid modifying production resources.
- Avoid sending real customer communications.
- Avoid depending on external network availability.
- Reset temporary provider state after execution.
- Use deterministic test fixtures where possible.

## 5. Test environments

### 5.1 Local development

Local integration tests should primarily use:

- Mock providers.
- Fake adapters.
- Local database instances.
- Synthetic customer and provider data.
- Test credentials where external access is necessary.

Developers should be able to run the integration test suite without requiring production provider credentials.

### 5.2 Automated CI

CI tests should:

- Run automatically during pull requests.
- Use mocked external dependencies by default.
- Validate integration contracts.
- Test error handling and retry behavior.
- Verify credential redaction.
- Avoid sending real emails or notifications.

Sandbox tests may run as a separate controlled workflow when required.

### 5.3 Staging

Staging should use provider sandbox environments wherever available.

Validate:

- Environment-specific configuration.
- Authentication.
- Request and response compatibility.
- Webhook registration and verification.
- Failure handling.
- Operational monitoring.

Use test accounts and synthetic data.

### 5.4 Production

Production should not be used for ordinary automated integration testing.

If production smoke tests are necessary:

- Obtain appropriate operational approval.
- Use dedicated test accounts or resources.
- Avoid contacting real customers.
- Use controlled amounts for payment verification, if applicable.
- Avoid destructive operations.
- Record and monitor the test.
- Clean up test resources safely.

## 6. Test data management

Use synthetic data that represents realistic Pellora operations.

Example test entities:

| Entity | Example |
|---|---|
| Customer | Test customer account |
| Provider | Test beauty service provider |
| Service | Hair styling |
| Booking | Confirmed test booking |
| Email | Synthetic recipient address |
| Device | Test FCM registration |
| File | Synthetic image upload |
| Location | Test address and coordinates |
| Payment | Sandbox transaction |

Test data must not contain unnecessary production customer information.

### 6.1 Data isolation

- Use separate test database records.
- Generate unique identifiers where needed.
- Avoid shared mutable fixtures.
- Clean up temporary records after execution.
- Ensure parallel tests do not conflict.
- Keep provider sandbox resources isolated where supported.

### 6.2 Sensitive test data

Never commit:

- Production API keys.
- Real access tokens.
- Private customer documents.
- Real payment credentials.
- Production webhook secrets.

Use controlled test secrets through CI configuration when external sandbox access is necessary.

## 7. Email integration tests

Email tests should verify request construction, template rendering, provider response handling, and failure recovery.

### 7.1 Functional tests

Test scenarios:

- Valid email request.
- Valid recipient address.
- Missing recipient.
- Invalid recipient format.
- Missing template variables.
- Template rendering.
- Subject and sender configuration.
- Provider acceptance.
- Provider rejection.
- Duplicate dispatch prevention.

### 7.2 Failure tests

Simulate:

- Connection timeout.
- Authentication failure.
- Rate limiting.
- Provider outage.
- Invalid response.
- Permanent recipient rejection.

Verify that retryable failures are retried and permanent failures are handled appropriately.

### 7.3 Delivery status

Where the provider supports delivery webhooks, test:

- Accepted events.
- Delivered events.
- Bounced events.
- Rejected events.
- Duplicate events.
- Invalid webhook signatures.

Provider acceptance must not be treated as proof of successful recipient delivery.

## 8. Push notification integration tests

Pellora plans to use Firebase Cloud Messaging for mobile push notifications.

### 8.1 Functional tests

Verify:

- Device token registration.
- Token ownership.
- Token updates.
- Token removal.
- Notification payload construction.
- Notification targeting.
- User notification preferences.
- Provider response handling.
- Invalid token cleanup.

### 8.2 Security tests

Verify:

- One user cannot register a device token for another user's account without authorization.
- Private Firebase credentials are not exposed.
- Notification payloads do not contain unnecessary sensitive information.
- Device tokens are not treated as authentication credentials.
- Protected information is retrieved through authenticated APIs.

### 8.3 Delivery behavior

Test application behavior in relevant states:

- Foreground.
- Background.
- Terminated.
- Notification permission denied.
- Device offline.
- Invalid or expired token.

Use Flutter integration tests and Firebase test configurations where appropriate.

Push notification delivery is not guaranteed, so tests should distinguish provider acceptance from actual device receipt.

## 9. WhatsApp click-to-chat tests

The initial WhatsApp implementation launches a user-controlled click-to-chat link.

Tests should verify:

- Correct contact number formatting.
- Correct link generation.
- Proper URL encoding.
- Invalid contact number handling.
- Message text generation.
- Absence of sensitive information in URLs.
- User authorization to access provider contact information.
- Application behavior when WhatsApp is unavailable.

### 9.1 Platform testing

Test on:

- Supported mobile browsers.
- Android devices.
- iOS devices.
- Desktop browsers.

Verify that users can open the link or use an appropriate fallback.

Do not test automated WhatsApp message delivery because that capability is not part of the initial integration.

## 10. File storage integration tests

Storage tests should verify secure upload, retrieval, deletion, and failure handling.

### 10.1 Upload tests

Test:

- Valid image upload.
- Unsupported file extension.
- Incorrect MIME type.
- Oversized file.
- Empty file.
- Malformed image.
- Duplicate upload.
- Storage provider rejection.
- Interrupted upload.

### 10.2 Access control tests

Verify:

- Public files are accessible only when intended.
- Private files require authorization.
- Signed URLs expire correctly.
- Unauthorized users cannot download private files.
- Internal storage paths are not exposed.
- Deleted files are no longer accessible.

### 10.3 Recovery tests

Test:

- Failed uploads.
- Incomplete uploads.
- Failed deletion.
- Orphaned storage objects.
- Database metadata and storage consistency.
- Safe retry behavior.

Use a local storage test adapter or provider sandbox where available.

## 11. Maps and location integration tests

Maps and location provider tests should validate request construction, result parsing, and fallback behavior.

Test scenarios:

- Valid address lookup.
- Invalid address.
- Missing address fields.
- Valid coordinates.
- Out-of-range coordinates.
- Empty geocoding result.
- Provider timeout.
- Rate-limit response.
- Unexpected provider response.
- Cached result behavior.
- Manual address fallback.

### 11.1 Privacy tests

Verify:

- Precise location is requested only when needed.
- Location data is not unnecessarily logged.
- Users can manually enter an address.
- Private API credentials are not exposed.
- Unauthorized users cannot access another user's private location data.

Maps and location services must not become a mandatory dependency for ordinary booking operations unless a specific business rule requires them.

## 12. Payment gateway integration tests

Payment integration will be introduced in a future phase.

The following test strategy should be implemented when a gateway is selected.

### 12.1 Functional tests

Test:

- Payment session creation.
- Valid payment amount.
- Invalid payment amount.
- Currency handling.
- Successful payment.
- Declined payment.
- Pending payment.
- Cancelled payment.
- Refund request.
- Refund completion.
- Provider transaction references.

### 12.2 Security tests

Verify:

- Payment amounts are calculated by the backend.
- Users cannot modify payment status.
- Webhook signatures are verified.
- Duplicate payment events are handled safely.
- Payment operations are idempotent.
- Payment credentials remain server-side.
- Raw card information is not stored by Pellora.

### 12.3 Failure and reconciliation tests

Test:

- Payment provider timeout.
- Response lost after provider processing.
- Duplicate payment request.
- Delayed webhook.
- Out-of-order webhook events.
- Invalid transaction reference.
- Refund failure.
- Internal and provider status mismatch.

Payment status must be based on verified provider information, not solely on frontend redirects.

## 13. Webhook integration tests

Webhook tests are critical because external providers may deliver duplicate, delayed, or malformed events.

Test scenarios:

| Scenario | Expected behavior |
|---|---|
| Valid signature | Accept event for processing |
| Invalid signature | Reject event |
| Missing signature | Reject when signature is required |
| Duplicate event | Avoid duplicate business effects |
| Old timestamp | Apply provider-specific replay rules |
| Malformed payload | Reject or quarantine safely |
| Unknown event type | Record and handle safely |
| Delayed event | Process according to event semantics |
| Out-of-order event | Preserve valid internal state |
| Processing failure | Retry safely |

### 13.1 Webhook persistence

Verify that:

- Accepted events are persisted durably.
- Duplicate event identifiers are constrained.
- Processing state is updated safely.
- Failed events can be investigated.
- Replay does not create duplicate operations.

## 14. Retry and timeout testing

Retry behavior must be tested using controlled failures.

Test:

- Connection timeout.
- Read timeout.
- HTTP 408.
- HTTP 429.
- HTTP 500.
- HTTP 502.
- HTTP 503.
- HTTP 504.
- Invalid credentials.
- Permanent validation errors.
- Retry limit reached.
- Provider recovery.

Verify:

- Retry count increases correctly.
- Delay calculations are correct.
- Jitter is applied where configured.
- `Retry-After` is respected.
- Permanent failures are not retried indefinitely.
- Duplicate operations are prevented.
- Exhausted operations are visible to operators.

## 15. Security testing

Security tests should cover the entire integration boundary.

| Security area | Test coverage |
|---|---|
| Credentials | Missing, invalid, and expired credentials |
| Authorization | Unauthorized integration access |
| Transport | HTTPS and certificate verification |
| Input validation | Malformed and oversized requests |
| Response validation | Unexpected external responses |
| Webhooks | Signature verification and replay protection |
| SSRF | Untrusted destinations and redirects |
| Logging | Secret and personal data redaction |
| Rate limiting | Excessive requests |
| File storage | Private file access restrictions |
| Payments | Amount and transaction verification |

Security tests should be integrated into the relevant backend and CI testing workflows.

## 16. Contract testing

Contract tests verify that Pellora's integration adapters follow the expected external API contract.

They should validate:

- Endpoint paths.
- HTTP methods.
- Authentication headers.
- Request field names.
- Required fields.
- Response structures.
- Status codes.
- Error formats.
- Webhook payload formats.

Provider API contracts may change over time.

Where practical:

- Maintain versioned provider adapter tests.
- Monitor provider API deprecation announcements.
- Test upgrades before deployment.
- Avoid coupling internal business services to provider-specific response structures.

## 17. Test automation

### 17.1 Backend

Use:

- pytest.
- pytest-django.
- Django test utilities.
- DRF API test clients.
- Mocking utilities.
- PostgreSQL test databases.

Backend tests should cover integration services, adapters, webhooks, persistence, authorization, and retry behavior.

### 17.2 Frontend

Use Angular testing tools and Playwright.

Test:

- Integration-related user workflows.
- Error messages.
- External link handling.
- Loading and retry states.
- Browser navigation behavior.
- Unauthorized access handling.

Frontend tests must not treat client-side integration responses as authoritative business state.

### 17.3 Mobile

Use:

- Flutter Test.
- `integration_test`.
- Mock HTTP clients.
- Firebase test configuration where applicable.

Test:

- Notification registration.
- Notification handling.
- External link launching.
- Network failure behavior.
- Retry presentation.
- Secure application configuration.

### 17.4 CI pipeline

A typical integration testing pipeline:

```mermaid id="8dufne"
flowchart TD
    A["Pull Request"] --> B["Lint and Static Checks"]
    B --> C["Backend Unit Tests"]
    C --> D["Integration Adapter Tests"]
    D --> E["Webhook and Security Tests"]
    E --> F["Frontend and Mobile Tests"]
    F --> G["Build Validation"]
    G --> H["Optional Sandbox Tests"]
    H --> I["Publish Test Results"]
```

Sandbox tests may be separated from the default pull-request pipeline to avoid unnecessary external dependencies.

## 18. Test reporting

Test reports should include:

- Integration name.
- Test environment.
- Provider or adapter version.
- Test scenario.
- Execution result.
- Failure details.
- Relevant sanitized request reference.
- Timestamp.
- Build or commit identifier.

Do not include credentials, access tokens, or unnecessary personal information in test reports.

Failed tests should be reproducible using documented fixtures and configuration.

## 19. Implementation checklist

### Architecture

- [ ] Provider interfaces are defined.
- [ ] Provider-specific adapters are isolated.
- [ ] Business services can be tested independently.
- [ ] Test implementations exist for external providers.

### Functional testing

- [ ] Email integration is tested.
- [ ] Push notification integration is tested.
- [ ] WhatsApp link generation is tested.
- [ ] File storage operations are tested.
- [ ] Maps and location behavior is tested.
- [ ] Payment testing is planned for the payment phase.
- [ ] Webhook processing is tested.

### Reliability

- [ ] Timeouts are tested.
- [ ] Retry behavior is tested.
- [ ] Idempotency is tested.
- [ ] Duplicate events are tested.
- [ ] Provider outage behavior is tested.
- [ ] Manual recovery is tested.

### Security

- [ ] Credentials are protected.
- [ ] Authorization is tested.
- [ ] Webhook signatures are verified.
- [ ] SSRF protections are tested.
- [ ] Sensitive data redaction is verified.
- [ ] Private file access is tested.

### Automation

- [ ] Backend tests run in CI.
- [ ] Frontend tests run in CI.
- [ ] Mobile tests run in CI.
- [ ] Sandbox tests are controlled.
- [ ] Test reports are retained.
- [ ] Production smoke tests require controlled execution.

## 20. Related documentation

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
- `integration-monitoring.md`
- `integration-checklist.md`
- `technical/testing/testing-strategy.md`
- `technical/backend/testing-strategy.md`
- `technical/frontend/testing-strategy.md`
- `technical/mobile/testing-strategy.md`
