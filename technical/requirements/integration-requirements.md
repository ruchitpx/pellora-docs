# Integration Requirements

## 1. Purpose

This document defines the requirements for integrating Pellora with external services and platforms.

Pellora uses a centralized Django backend to communicate with external systems. The Angular web application and Flutter mobile application must access integration capabilities through the backend API rather than connecting directly to private third-party services.

The integration architecture should support:

- Reliable communication with external services.
- Secure credential management.
- Consistent error handling.
- Controlled retries.
- Monitoring and operational visibility.
- Provider replacement without major business logic changes.
- Independent testing of external dependencies.

## 2. Scope

Integration requirements cover:

- Email delivery.
- Push notifications.
- WhatsApp click-to-chat.
- File and media storage.
- Maps and location services.
- Payment gateway integration.
- Webhooks.
- External API security.
- Integration failure handling.
- Integration monitoring.
- Integration testing.

## 3. Requirement Identification

Integration requirements use the following identifier format:

`INT-<CATEGORY>-<NUMBER>`

Examples:

- `INT-ARCH-001`
- `INT-EMAIL-001`
- `INT-PUSH-001`
- `INT-PAY-001`
- `INT-WEBHOOK-001`

Each requirement should include:

- Requirement ID.
- Description.
- Priority.
- Status.
- Responsible component.
- Acceptance criteria.
- Verification method.
- Related documentation.

## 4. Integration Architecture Requirements

### INT-ARCH-001 — Centralized Integration Management

**Priority:** Must Have  
**Status:** Proposed

External service communication must be managed through the Django backend.

Acceptance criteria:

- External integration credentials remain on the backend.
- Angular and Flutter do not contain private provider credentials.
- Backend services control external API communication.
- Integration failures are handled centrally.
- Integration behavior can be tested independently.

### INT-ARCH-002 — Provider Abstraction

**Priority:** Should Have  
**Status:** Proposed

Integration implementations should be separated from core business logic.

Acceptance criteria:

- External providers are accessed through defined service interfaces or adapters.
- Provider-specific request and response formats do not leak throughout the domain layer.
- Provider configuration is environment-specific.
- Replacing an external provider does not require rewriting unrelated booking logic.
- Integration behavior is documented.

### INT-ARCH-003 — Independent Integration Failure Handling

**Priority:** Must Have  
**Status:** Proposed

Failure of an external integration must not unnecessarily disrupt unrelated Pellora functionality.

Acceptance criteria:

- Integration errors are handled separately from core business errors.
- Timeouts are configured for external requests.
- Appropriate failures are recorded.
- Retry behavior is controlled.
- Core booking operations do not depend on optional integrations unless explicitly required by an approved business rule.

### INT-ARCH-004 — Integration Configuration

**Priority:** Must Have  
**Status:** Proposed

Integration configuration must be managed separately for development, staging, and production.

Acceptance criteria:

- Provider credentials are environment-specific.
- Configuration is not hardcoded.
- Missing configuration produces understandable errors.
- Production credentials are not used in development or test environments.
- Configuration changes are reviewed and documented.

## 5. Email Integration Requirements

Email is intended for transactional communication.

The email service provider has not yet been selected.

### INT-EMAIL-001 — Transactional Email Delivery

**Priority:** Should Have  
**Status:** Proposed

Pellora should support sending transactional emails.

Potential email events include:

- Account registration.
- Account verification.
- Password recovery.
- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Appointment reminders.

Acceptance criteria:

- Email messages are generated from approved templates.
- Recipient addresses are validated.
- Email content is appropriate to the event.
- Delivery attempts are recorded.
- Sensitive information is not unnecessarily included.

### INT-EMAIL-002 — Email Provider Abstraction

**Priority:** Should Have  
**Status:** Proposed

Email delivery should support changing providers.

Acceptance criteria:

- Business logic does not depend directly on a provider-specific SDK.
- Provider configuration is isolated.
- Provider failures are normalized.
- Email sending can be tested using a mock or sandbox.
- Provider selection is documented when finalized.

### INT-EMAIL-003 — Email Delivery Tracking

**Priority:** Should Have  
**Status:** Proposed

Pellora should maintain appropriate email delivery information.

Acceptance criteria:

- Email attempts can be associated with relevant events.
- Provider acceptance is distinguished from confirmed delivery.
- Bounce and complaint events are processed where supported.
- Failed deliveries can be investigated.
- Sensitive message content is not unnecessarily stored in logs.

## 6. Push Notification Requirements

Firebase Cloud Messaging (FCM) is the planned push notification service.

### INT-PUSH-001 — FCM Integration

**Priority:** Should Have  
**Status:** Proposed

Pellora should support push notifications through FCM.

Acceptance criteria:

- Backend services initiate push notification requests.
- Firebase credentials remain outside mobile application source code.
- Device tokens are associated with authenticated users.
- Invalid or expired tokens can be identified and removed.
- Notification payloads contain only necessary information.

### INT-PUSH-002 — Device Token Management

**Priority:** Should Have  
**Status:** Proposed

Pellora should manage mobile device registration and token lifecycle.

Acceptance criteria:

- Authenticated users can register device tokens.
- Token refreshes are handled.
- Users can remove device registrations where supported.
- Multiple devices can be supported.
- Tokens are not exposed through public APIs.
- Device ownership is verified by the backend.

### INT-PUSH-003 — Notification Delivery Handling

**Priority:** Should Have  
**Status:** Proposed

Push notification delivery outcomes should be handled appropriately.

Acceptance criteria:

- FCM request results are recorded.
- Provider acceptance is not treated as guaranteed device delivery.
- Transient errors may be retried.
- Invalid tokens are handled appropriately.
- Push failures do not invalidate committed bookings.

### INT-PUSH-004 — Mobile Notification Compatibility

**Priority:** Should Have  
**Status:** Proposed

The Flutter application should handle notifications across supported application states.

Acceptance criteria:

- Foreground notification behavior is defined.
- Background notification behavior is tested.
- Notification interaction can open the relevant application screen.
- Deep links require normal authentication and authorization.
- Notification permission denial does not prevent ordinary booking functionality.

## 7. WhatsApp Integration Requirements

The initial WhatsApp capability is click-to-chat.

It does not represent automated WhatsApp messaging.

### INT-WHATSAPP-001 — Click-to-Chat Support

**Priority:** Should Have  
**Status:** Proposed

Pellora should allow customers to initiate WhatsApp conversations with eligible providers.

Acceptance criteria:

- Provider contact details are validated by the backend.
- The application can open an appropriate WhatsApp conversation link.
- The customer can review the conversation before sending a message.
- The user remains in control of sending the message.
- Unsupported devices have a reasonable fallback.

The initial implementation may use the official WhatsApp click-to-chat URL format:

`https://wa.me/<international-phone-number>`

### INT-WHATSAPP-002 — Contact Information Protection

**Priority:** Must Have  
**Status:** Proposed

Provider contact details must be exposed only according to approved business rules.

Acceptance criteria:

- Provider contact visibility is controlled.
- Invalid or unauthorized contact requests are rejected.
- Contact details are not exposed in unrelated public responses.
- Personal information is not included unnecessarily in prefilled messages.

### INT-WHATSAPP-003 — Click-to-Chat Limitations

**Priority:** Must Have  
**Status:** Proposed

The implementation must distinguish click-to-chat from automated messaging.

Acceptance criteria:

- Pellora does not claim to know whether a user sent a message.
- Pellora does not claim to know whether a provider read a message.
- Automated delivery tracking is not assumed.
- WhatsApp Business Platform functionality is treated as a separate future integration.

## 8. File Storage Integration Requirements

The external file storage provider has not been finalized.

### INT-STORAGE-001 — Centralized File Storage

**Priority:** Should Have  
**Status:** Proposed

Pellora should use a centralized backend-managed storage integration for uploaded files.

Acceptance criteria:

- File storage operations are managed through backend services.
- Storage credentials are not exposed to clients.
- File metadata is maintained separately from binary content where appropriate.
- Upload and download access is authorized.
- Storage failures are handled safely.

### INT-STORAGE-002 — Private and Public File Access

**Priority:** Must Have  
**Status:** Proposed

File access must respect visibility and authorization rules.

Acceptance criteria:

- Public media is exposed only when approved.
- Private media requires authorization.
- Temporary access links are time-limited where used.
- Unauthorized downloads are rejected.
- File deletion and replacement are handled consistently.

### INT-STORAGE-003 — File Validation

**Priority:** Must Have  
**Status:** Proposed

Uploaded files must be validated before being accepted.

Acceptance criteria:

- File extensions are checked against an allowlist.
- MIME types and file content are validated.
- File size limits are enforced.
- Unsafe filenames are not used directly.
- Malware scanning is considered where appropriate.
- Invalid files are rejected with understandable errors.

### INT-STORAGE-004 — Storage Failure Recovery

**Priority:** Should Have  
**Status:** Proposed

Pellora should handle partial failures between database and storage operations.

Acceptance criteria:

- Failed uploads do not create misleading successful records.
- Orphaned objects can be identified.
- Failed deletions can be reconciled.
- Cleanup operations are safe and repeatable.
- Storage operation failures are observable.

## 9. Maps and Location Integration Requirements

Maps and location services are future capabilities. No provider has been selected.

### INT-MAPS-001 — Location Service Abstraction

**Priority:** Could Have  
**Status:** Proposed

Pellora should support integration with an external maps or geolocation provider when introduced.

Acceptance criteria:

- Provider-specific APIs are isolated.
- Location functionality can be disabled or replaced.
- Provider credentials are managed securely.
- Integration failures do not block manual address entry.
- Location services are tested independently.

### INT-MAPS-002 — Address and Coordinate Support

**Priority:** Could Have  
**Status:** Proposed

Pellora should support structured address and geographic information where required.

Acceptance criteria:

- Address data is validated appropriately.
- Coordinates use a documented format.
- Invalid coordinates are rejected.
- Location data is associated with the correct business or booking.
- Sensitive location details are protected.

### INT-MAPS-003 — Location Privacy

**Priority:** Must Have  
**Status:** Proposed

Location data must be processed with appropriate privacy controls.

Acceptance criteria:

- Device location access is optional unless an approved feature requires it.
- Users are informed when location access is requested.
- Manual location entry remains available where practical.
- Precise location is not collected unnecessarily.
- Location data is not exposed through public APIs without authorization.

## 10. Payment Gateway Integration Requirements

Payment functionality is deferred to a future release. No payment gateway has been selected.

### INT-PAY-001 — Backend-Controlled Payment Processing

**Priority:** Could Have  
**Status:** Deferred

When payment functionality is introduced, the backend must control payment initiation and verification.

Acceptance criteria:

- Payment amounts are calculated or validated by the backend.
- Currency is determined by approved business configuration.
- Payment attempts are associated with relevant bookings or orders.
- Client-side success screens are not treated as proof of payment.
- Gateway credentials remain on the backend.

### INT-PAY-002 — Secure Payment Provider Communication

**Priority:** Must Have  
**Status:** Proposed

Payment communication must follow the selected gateway's security requirements.

Acceptance criteria:

- HTTPS is used.
- Provider authentication is implemented securely.
- Webhook signatures are verified.
- Payment identifiers are validated.
- Raw card information is not unnecessarily handled or stored by Pellora.

### INT-PAY-003 — Payment Idempotency

**Priority:** Must Have  
**Status:** Proposed

Payment operations must protect against accidental duplicate processing.

Acceptance criteria:

- Appropriate idempotency keys are supported.
- Duplicate requests do not create unintended duplicate payment operations.
- Repeated webhook events are handled safely.
- Ambiguous outcomes can be reconciled.
- Payment attempts remain auditable.

### INT-PAY-004 — Refund Integration

**Priority:** Could Have  
**Status:** Deferred

Future payment integration should support controlled refund operations where supported by the selected provider.

Acceptance criteria:

- Refund requests are authorized by the backend.
- Refund amounts are validated.
- Refund operations are recorded separately.
- Provider responses are verified.
- Refund failures can be investigated and reconciled.

## 11. Webhook Requirements

### INT-WEBHOOK-001 — Secure Webhook Endpoints

**Priority:** Should Have  
**Status:** Proposed

External webhook endpoints must validate incoming requests.

Acceptance criteria:

- Provider signatures are verified where supported.
- Invalid signatures are rejected.
- Secrets are stored securely.
- Payload sizes are limited.
- Webhook requests are not trusted solely because they originate from a provider.

### INT-WEBHOOK-002 — Event Deduplication

**Priority:** Must Have  
**Status:** Proposed

Webhook processing must handle repeated events safely.

Acceptance criteria:

- Provider event identifiers are stored where available.
- Duplicate events are detected.
- Repeated events do not repeat non-idempotent business actions.
- Processing outcomes are recorded.
- Deduplication behavior is tested.

### INT-WEBHOOK-003 — Reliable Event Processing

**Priority:** Should Have  
**Status:** Proposed

Webhook processing should be reliable and observable.

Acceptance criteria:

- Events are persisted before lengthy processing where appropriate.
- Processing can occur asynchronously.
- Failed events can be retried safely.
- Event ordering is considered.
- Failed events can be investigated and replayed under controlled conditions.

## 12. External API Security Requirements

### INT-SEC-001 — Credential Protection

**Priority:** Must Have  
**Status:** Proposed

External API credentials must be protected.

Acceptance criteria:

- Credentials are not committed to source control.
- Credentials are not embedded in Angular or Flutter bundles.
- Access is restricted to required backend components.
- Credential rotation is supported.
- Credential exposure is treated as a security incident.

### INT-SEC-002 — Request Validation

**Priority:** Must Have  
**Status:** Proposed

External API responses and webhook payloads must be validated.

Acceptance criteria:

- External responses are not trusted automatically.
- Expected response structures are checked.
- Unexpected data is handled safely.
- External content is escaped or sanitized before rendering.
- Invalid provider responses are recorded without leaking sensitive data.

### INT-SEC-003 — Network and Request Security

**Priority:** Must Have  
**Status:** Proposed

External requests must use secure communication practices.

Acceptance criteria:

- HTTPS is used for external API calls.
- TLS certificate verification remains enabled.
- Request timeouts are configured.
- Redirect behavior is controlled.
- Sensitive headers and credentials are not logged.

### INT-SEC-004 — Least-Privilege Access

**Priority:** Should Have  
**Status:** Proposed

External integration credentials should have only the permissions required.

Acceptance criteria:

- Provider permissions are reviewed.
- Unnecessary API scopes are avoided.
- Separate credentials are used across environments.
- Access is revoked when integrations are retired.
- Credential usage can be audited where supported.

## 13. Retry and Failure Handling Requirements

### INT-RETRY-001 — Bounded Retries

**Priority:** Must Have  
**Status:** Proposed

Transient integration failures may be retried using controlled policies.

Acceptance criteria:

- Retry attempts are limited.
- Exponential backoff is considered.
- Jitter is used where appropriate.
- Permanent failures are not retried indefinitely.
- Provider rate-limit instructions are respected where available.

### INT-RETRY-002 — Timeout Handling

**Priority:** Must Have  
**Status:** Proposed

External requests must have defined timeout behavior.

Acceptance criteria:

- Connection and response timeouts are configured.
- Long-running requests do not block application resources indefinitely.
- Timeout errors are classified.
- User-facing errors remain understandable.
- Timeout behavior is tested.

### INT-RETRY-003 — Idempotent Operations

**Priority:** Must Have  
**Status:** Proposed

Retryable operations must avoid unintended duplicate side effects.

Acceptance criteria:

- Operations are classified by idempotency.
- Idempotency keys or deduplication are implemented where necessary.
- Ambiguous outcomes are handled explicitly.
- Booking and payment operations preserve consistency.
- Retry behavior is documented.

### INT-RETRY-004 — Integration Failure Visibility

**Priority:** Should Have  
**Status:** Proposed

Integration failures must be observable.

Acceptance criteria:

- Failures are logged with correlation identifiers.
- Sensitive information is redacted.
- Repeated failures can trigger alerts.
- Operators can identify affected integration services.
- Recovery actions are documented.

## 14. Integration Testing Requirements

### INT-TEST-001 — Independent Integration Testing

**Priority:** Must Have  
**Status:** Proposed

Each integration must be testable independently of production services.

Acceptance criteria:

- Mock or fake implementations are available where appropriate.
- External API failures can be simulated.
- Authentication failures are tested.
- Timeout behavior is tested.
- Integration tests do not depend on production credentials.

### INT-TEST-002 — Provider Sandbox Testing

**Priority:** Should Have  
**Status:** Proposed

Provider sandbox environments should be used when available.

Acceptance criteria:

- Sandbox credentials are isolated.
- Test data is synthetic.
- Provider-specific behavior is verified.
- Sandbox limitations are documented.
- Production endpoints are not accidentally used in ordinary tests.

### INT-TEST-003 — Integration Regression Testing

**Priority:** Should Have  
**Status:** Proposed

Changes to integration code must include regression testing.

Acceptance criteria:

- Existing integration behavior remains covered.
- Error handling is tested.
- Retry behavior is tested.
- Webhook processing is tested where applicable.
- API contract changes are reviewed.

## 15. Integration Monitoring Requirements

### INT-MON-001 — Integration Health Monitoring

**Priority:** Should Have  
**Status:** Proposed

Pellora should monitor the operational health of external integrations.

Acceptance criteria:

- Integration availability is monitored where measurable.
- Request failures are tracked.
- Latency is recorded.
- Rate-limit responses are monitored.
- Repeated failures can trigger alerts.

### INT-MON-002 — Integration Delivery Monitoring

**Priority:** Should Have  
**Status:** Proposed

Asynchronous integration delivery should be monitored.

Acceptance criteria:

- Pending work can be identified.
- Failed attempts are visible.
- Retry counts are recorded.
- Permanently failed operations can be investigated.
- Recovery actions are documented.

### INT-MON-003 — Integration Observability

**Priority:** Should Have  
**Status:** Proposed

Integration operations should be traceable across Pellora services.

Acceptance criteria:

- Correlation identifiers are propagated where possible.
- Provider request identifiers are recorded where appropriate.
- Logs avoid unnecessary personal data.
- Integration metrics are available.
- Operational dashboards distinguish integrations.

## 16. Integration Priority Summary

| Integration | Initial Direction | Priority | Status |
|---|---|---|---|
| Email | Transactional email | Should Have | Provider not selected |
| Push notifications | Firebase Cloud Messaging | Should Have | Planned |
| WhatsApp | Click-to-chat | Should Have | Initial approach |
| File storage | Backend-managed storage | Should Have | Provider not selected |
| Maps and location | External maps/location provider | Could Have | Future |
| Payment gateway | Backend-controlled payments | Could Have | Deferred |
| Webhooks | Secure event processing | Should Have | As required by providers |

Priorities describe product requirements and do not confirm that an integration has already been implemented.

## 17. Integration Acceptance Criteria

An integration is ready for release when:

- Its purpose and ownership are documented.
- Provider selection and configuration are approved.
- Credentials are stored securely.
- Requests and responses are validated.
- Timeouts and error handling are implemented.
- Retry behavior is bounded and safe.
- Idempotency is implemented where necessary.
- Sensitive information is protected.
- Automated tests cover important success and failure scenarios.
- Monitoring and operational procedures are available.
- Deployment configuration is reviewed.
- Recovery and provider outage behavior are understood.

## 18. Open Integration Decisions

| Decision | Current Status |
|---|---|
| Email provider | Not selected |
| FCM project and rollout configuration | Requires finalization |
| WhatsApp Business Platform | Not part of initial click-to-chat scope |
| File storage provider | Not selected |
| Maps provider | Future decision |
| Payment gateway | Future decision |
| Payment methods | Not finalized |
| Webhook processing infrastructure | Not selected |
| Background task and queue technology | Not selected |
| Integration monitoring provider | Not selected |
| Retry limits and timeout values | Require implementation-specific tuning |
| Provider-specific sandbox strategy | Requires provider selection |

## 19. Related Documentation

- `technical/integrations/README.md`
- `technical/integrations/integration-architecture.md`
- `technical/integrations/integration-standards.md`
- `technical/integrations/email-integration.md`
- `technical/integrations/push-notifications-integration.md`
- `technical/integrations/whatsapp-integration.md`
- `technical/integrations/file-storage-integration.md`
- `technical/integrations/maps-and-location-integration.md`
- `technical/integrations/payment-gateway-integration.md`
- `technical/integrations/webhook-architecture.md`
- `technical/integrations/external-api-security.md`
- `technical/integrations/retry-and-failure-handling.md`
- `technical/integrations/integration-testing.md`
- `technical/integrations/integration-monitoring.md`
- `technical/requirements/security-requirements.md`
- `technical/requirements/notification-requirements.md`
- `technical/requirements/payment-requirements.md`

## 20. Final Notes

Pellora should maintain a clear separation between its core business functionality and external integration providers.

The initial integration direction is:

- FCM for planned push notifications.
- WhatsApp click-to-chat for direct customer-provider communication.
- Transactional email through a provider to be selected.
- Backend-managed file storage through a provider to be selected.
- Maps and payment integrations in future releases.

All external integrations must follow the platform's security, reliability, testing, and monitoring standards.