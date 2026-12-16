# External API Security

## 1. Purpose

This document defines security requirements for communication between Pellora and external services.

Pellora integrates with or plans to integrate with services such as:

- Email delivery providers.
- Firebase Cloud Messaging (FCM).
- WhatsApp click-to-chat.
- File storage providers.
- Maps and location services.
- Payment gateways in a future phase.

External integrations introduce security risks involving credentials, sensitive data, network communication, third-party availability, and untrusted responses.

The Django backend is responsible for securely managing server-side integrations. Angular and Flutter clients must not receive private integration credentials or bypass backend authorization.

## 2. Security objectives

External API integrations must follow these objectives:

1. Protect API credentials and authentication tokens.
2. Encrypt communication between Pellora and external services.
3. Validate external responses before using them.
4. Minimize the personal data shared with third parties.
5. Prevent unauthorized API usage.
6. Handle failures without exposing internal information.
7. Verify incoming webhooks.
8. Maintain auditability and operational visibility.
9. Support credential rotation and revocation.
10. Isolate failures and security incidents affecting individual integrations.

## 3. Integration security architecture

External API communication should follow a controlled backend integration architecture.

```mermaid
flowchart TD
    A["Angular / Flutter"] -->|"HTTPS"| B["Django REST API"]
    B --> C["Authorization and Validation"]
    C --> D["Integration Service Layer"]
    D --> E["Credential Management"]
    D --> F["External API Adapter"]
    F --> G["External Provider"]
    G -->|"Response / Webhook"| H["Webhook Security Layer"]
    H --> I["Signature and Payload Validation"]
    I --> J["Internal Event Processing"]
    J --> B
```

### 3.1 Backend responsibilities

The backend must:

- Store and access server-side credentials securely.
- Authenticate with external providers.
- Validate outbound request data.
- Validate external responses.
- Apply timeouts and retry policies.
- Verify incoming webhook signatures.
- Enforce authorization before initiating integration operations.
- Record security-relevant integration events.
- Prevent sensitive information from entering application logs.

### 3.2 Client responsibilities

Angular and Flutter applications must:

- Communicate with Pellora APIs over HTTPS.
- Never contain private server-side API credentials.
- Avoid storing integration secrets in application configuration.
- Validate user input before submitting requests.
- Display safe, user-friendly integration errors.
- Avoid trusting client-provided integration status or payment status.

A public client key may be used only when the external provider explicitly supports public client-side credentials and the associated restrictions are correctly configured.

## 4. Credential management

### 4.1 Credential types

External integrations may require:

- API keys.
- OAuth client credentials.
- Access tokens.
- Refresh tokens.
- Webhook signing secrets.
- Service account credentials.
- Provider-specific certificates.

Each credential must have a documented owner, purpose, environment, and rotation procedure.

### 4.2 Secure storage

Credentials must be stored in an approved secret-management system or protected deployment environment.

Requirements:

- Never commit credentials to Git.
- Never place private credentials in frontend or mobile source code.
- Never include credentials in API responses.
- Restrict access to services and personnel that require them.
- Separate development, staging, and production credentials.
- Avoid sharing production credentials with local development environments.
- Encrypt credentials at rest where supported.

### 4.3 Credential rotation

Credential rotation should follow a controlled process:

1. Generate or obtain a replacement credential.
2. Store it in the approved secret-management system.
3. Update the integration configuration.
4. Verify connectivity using the replacement credential.
5. Revoke the old credential.
6. Record the rotation event.
7. Monitor the integration for authentication failures.

Where providers support overlapping credentials, use that capability to reduce downtime.

### 4.4 Credential revocation

Credentials must be revoked when:

- They are suspected of being exposed.
- An integration is discontinued.
- A provider account is compromised.
- A credential owner or service no longer requires access.
- A security incident requires immediate containment.

## 5. Secure outbound API communication

### 5.1 HTTPS requirements

All external API communication containing credentials or sensitive data must use HTTPS.

Requirements:

- Use TLS-protected connections.
- Verify server certificates.
- Do not disable certificate verification in production.
- Avoid transmitting credentials in URL query parameters.
- Use provider-supported secure authentication mechanisms.
- Reject unexpected or invalid connection configurations.

### 5.2 Request validation

Before sending data to an external service, validate:

- Required fields.
- Data types and formats.
- Maximum field lengths.
- Allowed values.
- Destination identifiers.
- User authorization.
- Business rules.
- Provider-specific request constraints.

Only the minimum information required by the external service should be included.

### 5.3 Response validation

External responses must be treated as untrusted input.

Validate:

- HTTP status codes.
- Response content type.
- Expected response structure.
- Required fields.
- Data types.
- Identifier formats.
- Provider transaction or event references.
- Unexpectedly large response bodies.

Do not assume that a successful HTTP response means the requested business operation was completed.

For example, a payment gateway accepting a request does not necessarily mean that a payment has been completed.

### 5.4 Request size limits

Set reasonable limits for outbound request payloads and external response bodies.

Avoid processing unexpectedly large responses or accepting arbitrary content from external services.

## 6. Authentication and authorization

### 6.1 Server-to-server authentication

Use the authentication method officially supported by each provider.

Examples include:

- API keys in designated authentication headers.
- OAuth 2.0 client credentials.
- Signed requests.
- Service account authentication.
- Provider-specific token mechanisms.

Credentials must be sent only to the intended provider endpoint.

### 6.2 User authorization

A valid user session does not automatically authorize every integration operation.

Before performing an operation, the backend must verify:

- The user is authenticated.
- The user has permission to perform the operation.
- The requested resource belongs to or is accessible by that user.
- The operation is valid in the current business context.
- Applicable rate limits and restrictions are satisfied.

For example, a customer must not be able to access another customer's private file by changing an identifier in an API request.

### 6.3 Least privilege

Use the smallest permission set required by each integration.

Where providers support scoped credentials, configure only the required scopes.

Avoid using administrator-level provider credentials for routine application operations.

## 7. Webhook security

Incoming webhooks must be treated as untrusted external requests.

### 7.1 Signature verification

When supported by the provider, verify webhook signatures using the provider's documented signing procedure.

Requirements:

- Use the correct environment-specific signing secret.
- Verify the signature before processing the event.
- Follow the provider's timestamp and replay-protection rules.
- Use the original request body when required by the signature algorithm.
- Compare signatures safely using an appropriate constant-time comparison method.
- Reject invalid signatures.

Do not invent a custom signature format when the provider supplies an official verification mechanism.

### 7.2 Replay protection

Use provider event identifiers and timestamps where available.

Prevent duplicate processing by:

- Recording received event identifiers.
- Enforcing database uniqueness for provider event IDs.
- Rejecting or safely ignoring duplicate events.
- Applying provider-supported timestamp validation.
- Making event processing idempotent.

### 7.3 Payload validation

After signature verification, validate the webhook payload.

Check:

- Event type.
- Provider account or merchant identity.
- Resource identifiers.
- Event timestamp.
- Required fields.
- Expected data types.
- Supported event versions.

Never execute arbitrary instructions or commands contained in a webhook payload.

### 7.4 Webhook endpoint protection

Webhook endpoints should:

- Use HTTPS.
- Be isolated from ordinary user-facing API operations.
- Apply request size limits.
- Validate provider identity and signatures.
- Avoid exposing internal processing details.
- Persist accepted events safely.
- Process events asynchronously when appropriate.

See `webhook-architecture.md` for the complete webhook processing design.

## 8. Integration-specific security requirements

### 8.1 Email

For email delivery:

- Protect provider credentials.
- Validate recipient addresses.
- Use approved templates.
- Avoid including passwords or sensitive personal information in email content.
- Use secure, expiring links for sensitive account actions.
- Protect password-reset and verification workflows against abuse.
- Avoid exposing recipient information in logs.
- Validate provider webhook signatures where supported.

### 8.2 Push notifications

For Firebase Cloud Messaging:

- Keep Firebase server credentials on the backend.
- Use environment-specific Firebase configuration.
- Associate device tokens with the correct user and installation.
- Validate ownership before sending notifications.
- Remove invalid or expired tokens.
- Avoid placing sensitive customer information in notification payloads.
- Require the application to retrieve protected information through authenticated APIs.

A push notification is not an authorization mechanism.

### 8.3 WhatsApp click-to-chat

Pellora initially uses WhatsApp click-to-chat rather than fully automated WhatsApp messaging.

Security requirements:

- Validate provider contact numbers on the backend.
- Generate links using the official WhatsApp click-to-chat format.
- Avoid placing sensitive personal or booking information in URL parameters.
- Do not expose private customer contact information unnecessarily.
- Ensure the user is authorized to access the displayed contact details.

The user must review and initiate the message in WhatsApp.

### 8.4 File storage

For external file storage:

- Use private storage for sensitive files.
- Keep storage credentials on the backend.
- Validate uploaded file types and sizes.
- Generate short-lived signed URLs when supported.
- Verify authorization before issuing download access.
- Avoid exposing internal storage paths.
- Restrict storage permissions to required operations.
- Protect file deletion and replacement operations.

See `file-storage-integration.md` for storage-specific requirements.

### 8.5 Maps and location

For maps and location providers:

- Protect private API keys.
- Restrict keys by API, application, domain, or platform where supported.
- Avoid sharing precise customer location unless necessary.
- Validate coordinates and address inputs.
- Apply rate limits to geocoding and location operations.
- Do not expose private provider credentials in mobile or web builds.

Location data should be collected and processed only for documented product purposes.

### 8.6 Payment gateways

When payment integration is introduced:

- Keep gateway secret keys on the backend.
- Use provider-hosted checkout or approved secure payment components.
- Verify payment webhooks.
- Validate transaction identifiers and amounts.
- Confirm payment status with the provider where required.
- Make payment operations idempotent.
- Prevent users from modifying payment amounts or statuses.
- Never store raw card details in Pellora databases or logs.

Payment confirmation must be based on verified provider information, not a frontend redirect alone.

## 9. Rate limiting and abuse prevention

External integrations may impose rate limits or usage quotas.

Pellora must protect both its own API and external provider accounts.

Recommended controls:

- Apply user-level and IP-level API throttling where appropriate.
- Limit expensive integration operations.
- Use bounded concurrency for external requests.
- Respect provider rate-limit headers and documented quotas.
- Apply exponential backoff with jitter where appropriate.
- Prevent repeated requests from creating duplicate business operations.
- Monitor unusual request patterns.
- Introduce provider-specific circuit breakers where justified.

Rate limits must be configurable and adjusted according to actual provider policies and production traffic.

## 10. SSRF and destination validation

Server-side request forgery (SSRF) can occur when backend functionality makes requests to destinations controlled by users.

Pellora must avoid arbitrary URL fetching.

Requirements:

- Prefer fixed, configured provider base URLs.
- Allowlist trusted provider hosts.
- Validate redirect destinations.
- Reject unexpected URL schemes.
- Block access to internal and private network destinations unless explicitly required and safely controlled.
- Do not allow users to supply arbitrary webhook callback or API destinations.
- Apply network-level egress restrictions where supported.

URL validation must account for DNS resolution and redirect behavior, not only string matching.

## 11. Error handling and information disclosure

External provider errors must not expose internal implementation details.

### 11.1 Safe client responses

Return clear, user-friendly errors such as:

```json
{
  "code": "INTEGRATION_UNAVAILABLE",
  "message": "This service is temporarily unavailable. Please try again later."
}
```

Do not expose:

- API keys.
- Access tokens.
- Provider credentials.
- Internal hostnames.
- Stack traces.
- Database connection details.
- Raw provider error payloads containing sensitive information.

### 11.2 Internal error records

Internal logs may record sanitized diagnostic information:

- Integration name.
- Operation name.
- Provider request reference.
- HTTP status code.
- Error category.
- Request correlation ID.
- Timestamp.
- Retry count.

Sensitive headers, request bodies, and response fields must be redacted.

## 12. Logging and auditing

Security-relevant integration activities should be auditable.

Record events such as:

- Credential rotation.
- Authentication failures.
- Webhook signature failures.
- Unexpected provider responses.
- Repeated rate-limit violations.
- Integration configuration changes.
- Suspicious request patterns.
- Manual replay of failed webhook events.
- Payment verification failures, when payment support is introduced.

Logs must not contain:

- API keys.
- Access or refresh tokens.
- Webhook signing secrets.
- Passwords.
- Full payment card information.
- Unnecessary personal information.

Restrict access to integration logs and audit records.

## 13. Environment isolation

Maintain separate integration configurations for:

- Local development.
- Automated testing.
- Staging.
- Production.

Each environment should use separate provider credentials and resources where supported.

Additional requirements:

- Use sandbox or test environments for development.
- Prevent development systems from accessing production credentials.
- Avoid sending test notifications to real customers.
- Validate production configuration before release.
- Restrict production credential access.
- Document provider account ownership and environment mappings.

## 14. Dependency and provider security

External providers and their SDKs are part of Pellora's security boundary.

Before introducing a new provider or SDK:

1. Review its official documentation.
2. Confirm supported authentication mechanisms.
3. Review permissions and requested data access.
4. Check maintenance and security update history.
5. Understand data retention and processing practices.
6. Review applicable contractual and privacy requirements.
7. Evaluate failure and incident notification procedures.
8. Document provider dependencies and exit options.

Keep SDKs and integration libraries updated through the normal dependency-management process.

Do not assume that using a well-known provider removes Pellora's responsibility for secure implementation.

## 15. Security testing

Integration security tests should cover:

| Area | Test cases |
|---|---|
| Credentials | Missing, invalid, expired, and rotated credentials |
| HTTPS | Secure connection and certificate validation |
| Request validation | Invalid, malformed, and oversized input |
| Response validation | Unexpected content type and malformed responses |
| Authorization | Unauthorized integration operations |
| Webhooks | Invalid signatures, duplicate events, replay attempts |
| Rate limiting | Excessive requests and provider quota handling |
| SSRF | Untrusted URLs and internal destination attempts |
| Logging | Credential and personal data redaction |
| Environment isolation | Incorrect provider credentials or endpoints |
| Payment | Invalid amount, transaction reference, and status verification |

Use provider sandbox environments wherever possible.

Security tests must not send uncontrolled requests to production services.

## 16. Incident response

If an external integration is suspected of being compromised:

1. Identify the affected provider and integration.
2. Determine which credentials and data may be exposed.
3. Disable or restrict the affected integration if necessary.
4. Revoke or rotate compromised credentials.
5. Review relevant logs and audit records.
6. Identify unauthorized requests or webhook activity.
7. Coordinate with the external provider.
8. Restore the integration using verified credentials.
9. Monitor for recurring suspicious activity.
10. Document the incident and corrective actions.

The incident response process must consider customer impact, data exposure, provider responsibilities, and applicable notification obligations.

See `technical/security/incident-response.md` for the broader incident response procedure.

## 17. Implementation checklist

### Credentials and configuration

- [ ] Credentials are stored securely.
- [ ] No private credentials are committed to Git.
- [ ] Credentials are not included in Angular or Flutter builds.
- [ ] Development and production credentials are separated.
- [ ] Credential rotation and revocation procedures are documented.
- [ ] Least-privilege access is configured.

### Communication and validation

- [ ] External communication uses HTTPS.
- [ ] Certificate verification is enabled.
- [ ] Outbound requests are validated.
- [ ] External responses are treated as untrusted.
- [ ] Request and response size limits are configured.
- [ ] Provider endpoints are restricted to trusted destinations.

### Webhooks

- [ ] Webhook signatures are verified where supported.
- [ ] Duplicate events are handled safely.
- [ ] Replay protection is implemented where supported.
- [ ] Payloads are validated.
- [ ] Accepted events are persisted safely.
- [ ] Webhook processing is idempotent.

### Application protection

- [ ] Backend authorization is enforced.
- [ ] Rate limits are configured.
- [ ] Sensitive information is minimized.
- [ ] Errors do not disclose internal details.
- [ ] Logs redact credentials and personal data.
- [ ] Integration operations are auditable.

### Testing and operations

- [ ] Sandbox environments are used for testing.
- [ ] Invalid credentials are tested.
- [ ] Failure and retry behavior is tested.
- [ ] Security tests cover webhook verification.
- [ ] Integration health is monitored.
- [ ] Incident response procedures are documented.

## 18. Related documentation

- `integration-architecture.md`
- `integration-standards.md`
- `email-integration.md`
- `push-notifications-integration.md`
- `whatsapp-integration.md`
- `file-storage-integration.md`
- `maps-and-location-integration.md`
- `payment-gateway-integration.md`
- `webhook-architecture.md`
- `retry-and-failure-handling.md`
- `integration-testing.md`
- `integration-monitoring.md`
- `technical/security/secrets-and-credentials.md`
- `technical/security/api-security.md`
- `technical/security/incident-response.md`
