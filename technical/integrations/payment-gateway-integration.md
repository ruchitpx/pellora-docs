# Payment Gateway Integration

## 1. Purpose

This document defines the architecture, security requirements, workflows, and operational standards for integrating payment gateways with Pellora.

Pellora is a booking platform for beauty, grooming, and wellness services. Payment integration may allow customers to pay for services when creating bookings or through a later payment flow.

The payment gateway has not yet been selected. This document therefore describes a provider-independent design that can support one or more payment providers in the future.

Payment functionality should be introduced only after business requirements, provider capabilities, applicable regulations, and operational responsibilities have been reviewed.

## 2. Goals

The payment integration should support:

- Secure payment initiation.
- Payment authorization and confirmation.
- Payment success and failure handling.
- Booking-to-payment association.
- Payment status tracking.
- Refund processing.
- Payment reconciliation.
- Webhook-based payment updates.
- Transaction history.
- Payment failure recovery.
- Secure handling of payment-related data.

The integration must preserve the backend as the source of truth for booking and payment state.

## 3. Integration architecture

All payment operations must be coordinated by the Django backend.

```mermaid
flowchart TD
    A["Angular Web Application"] --> B["Django REST API"]
    C["Flutter Mobile Application"] --> B
    B --> D["Payment Integration Layer"]
    D --> E["Payment Gateway"]
    E --> F["Gateway Webhooks"]
    F --> B
    B --> G["PostgreSQL"]
    B --> H["Notification System"]
```

### 3.1 Component responsibilities

| Component | Responsibility |
|---|---|
| Angular | Payment initiation and checkout interface |
| Flutter | Mobile checkout interface |
| Django REST API | Payment authorization, validation, and business rules |
| Payment integration layer | Provider-independent payment operations |
| Payment gateway | Payment processing and transaction execution |
| Webhook handler | Processing verified gateway events |
| PostgreSQL | Payment records, transaction references, and statuses |
| Notification system | Payment-related customer and provider notifications |

The client must never be trusted to declare a payment successful.

## 4. Payment provider selection

The payment gateway has not been finalized.

Provider selection should consider:

- Supported countries and currencies.
- Payment methods available to customers.
- Hosted checkout support.
- API and SDK quality.
- Webhook reliability.
- Refund capabilities.
- Transaction fees.
- Settlement schedules.
- Reconciliation capabilities.
- Dispute and chargeback handling.
- Security certifications.
- Regulatory and contractual requirements.
- Availability of test and sandbox environments.

The provider should support the payment flows required by Pellora's business model.

### 4.1 India-specific considerations

If Pellora initially operates in India, provider evaluation may include support for applicable Indian payment methods and settlement requirements.

Potential payment methods may include:

- UPI.
- Debit cards.
- Credit cards.
- Net banking.
- Other gateway-supported methods.

The final payment methods must depend on the selected provider, merchant eligibility, and applicable requirements.

Do not assume that every payment method is supported by every gateway.

## 5. Payment domain model

Payment data should be separated from booking data.

A booking represents a service reservation. A payment represents a financial transaction or payment obligation associated with that booking.

### 5.1 Payment model

A conceptual model:

```python
class Payment:
    id: UUID
    booking_id: UUID
    customer_id: UUID
    amount: Decimal
    currency: str
    status: str
    gateway: str
    gateway_payment_id: str | None
    idempotency_key: str
    created_at: datetime
    updated_at: datetime
```

This is an illustrative model, not a finalized Django implementation.

### 5.2 Payment transaction model

A separate transaction record may be used to track gateway interactions.

```python
class PaymentTransaction:
    id: UUID
    payment_id: UUID
    gateway_transaction_id: str | None
    transaction_type: str
    amount: Decimal
    status: str
    gateway_response_reference: str | None
    created_at: datetime
```

Transaction records should preserve the history of payment operations rather than overwriting earlier attempts.

### 5.3 Refund model

Refunds should be represented independently.

```python
class Refund:
    id: UUID
    payment_id: UUID
    amount: Decimal
    status: str
    gateway_refund_id: str | None
    reason: str | None
    created_at: datetime
    updated_at: datetime
```

The final model may include additional fields for administrative approval, provider settlement, and reconciliation.

## 6. Payment status lifecycle

Payment status must be explicitly managed by the backend.

Suggested payment statuses:

| Status | Description |
|---|---|
| `pending` | Payment has been created but not completed |
| `processing` | Gateway is processing the payment |
| `authorized` | Payment has been authorized, where supported |
| `succeeded` | Payment has been successfully captured or completed |
| `failed` | Payment attempt failed |
| `cancelled` | Payment attempt was cancelled |
| `partially_refunded` | Part of the payment has been refunded |
| `refunded` | Full payment has been refunded |
| `requires_review` | Payment needs investigation or reconciliation |

These statuses are proposed domain values. The final lifecycle must match the selected gateway's payment model.

### 6.1 Status transition rules

Example transitions:

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> processing
    pending --> failed
    pending --> cancelled
    processing --> authorized
    processing --> succeeded
    processing --> failed
    processing --> requires_review
    authorized --> succeeded
    authorized --> cancelled
    succeeded --> partially_refunded
    succeeded --> refunded
    partially_refunded --> refunded
```

Not every gateway supports authorization and capture as separate operations.

The backend must validate every transition and reject invalid or unauthorized changes.

### 6.2 Payment and booking statuses

Payment status and booking status must remain separate.

Pellora booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

A successful payment does not automatically imply that a booking is confirmed unless the booking workflow explicitly defines that relationship.

Similarly, cancelling a booking does not automatically mean that a refund has been completed.

## 7. Payment initiation workflow

The payment initiation flow should be controlled by the backend.

```mermaid
sequenceDiagram
    participant Customer
    participant Client
    participant API as Django API
    participant DB as PostgreSQL
    participant Gateway as Payment Gateway

    Customer->>Client: Select payment option
    Client->>API: Request payment initiation
    API->>API: Validate booking and amount
    API->>DB: Create pending payment
    API->>Gateway: Create gateway payment
    Gateway-->>API: Gateway payment reference
    API->>DB: Save gateway reference
    API-->>Client: Checkout information
    Client->>Gateway: Complete checkout
    Gateway-->>Client: Checkout result
    Gateway->>API: Payment webhook
    API->>API: Verify webhook
    API->>DB: Update payment status
    API-->>Client: Updated payment status
```

### 7.1 Initiation steps

1. The customer selects a payment option.
2. The client requests payment initiation.
3. The backend authenticates the customer.
4. The backend validates the booking and its current state.
5. The backend calculates the payable amount.
6. The backend creates a pending payment record.
7. The backend sends a payment request to the gateway.
8. The gateway returns a payment reference or checkout information.
9. The backend stores the gateway reference.
10. The client receives the permitted checkout information.
11. The customer completes the gateway checkout.
12. The backend processes the verified payment result.

The backend must calculate the amount using authoritative booking and pricing data.

## 8. Amount and currency handling

Money must be represented safely.

### 8.1 Monetary values

Use decimal arithmetic for monetary values.

Do not use floating-point arithmetic for financial calculations.

Example:

```python
from decimal import Decimal

service_amount = Decimal("1200.00")
tax_amount = Decimal("216.00")
total_amount = service_amount + tax_amount
```

### 8.2 Currency

Every payment must have an explicit currency.

For example:

```text
amount: 1416.00
currency: INR
```

The example is illustrative.

The backend must not infer currency from a browser locale or device setting.

### 8.3 Amount validation

Before initiating a payment, verify:

- The booking exists.
- The booking belongs to the requesting customer or is otherwise accessible.
- The booking is eligible for payment.
- The service price is valid.
- Applicable taxes and fees are calculated correctly.
- Discounts and adjustments are applied according to backend rules.
- The payable amount is greater than the permitted minimum.
- The currency is supported.

The amount sent to the gateway must match the amount recorded in the payment record.

### 8.4 Price snapshots

The booking should preserve the agreed pricing information.

A later service price change must not silently modify an existing payment obligation.

Store relevant pricing components with the booking or associated payment records.

## 9. Payment gateway abstraction

Pellora should isolate provider-specific implementation behind a payment adapter.

Example conceptual interface:

```python
from typing import Protocol


class PaymentGateway(Protocol):
    def create_payment(
        self,
        *,
        amount: Decimal,
        currency: str,
        reference: str,
        idempotency_key: str,
    ) -> dict:
        ...

    def fetch_payment(
        self,
        gateway_payment_id: str,
    ) -> dict:
        ...

    def refund_payment(
        self,
        gateway_payment_id: str,
        amount: Decimal,
        idempotency_key: str,
    ) -> dict:
        ...

    def verify_webhook(
        self,
        payload: bytes,
        headers: dict,
    ) -> bool:
        ...
```

The interface is illustrative. The final implementation must reflect the selected gateway's API and security model.

### 9.1 Adapter responsibilities

The adapter should handle:

- Gateway authentication.
- Payment creation.
- Payment status retrieval.
- Refund requests.
- Webhook signature verification.
- Provider error translation.
- Request timeouts.
- Provider-specific identifiers.
- Idempotency support.

Business services should not depend directly on provider SDKs.

## 10. Checkout integration

The checkout experience may use:

- Hosted payment pages.
- Provider-supported embedded checkout.
- Native mobile SDKs.
- Redirect-based payment flows.

The final approach depends on the selected provider and supported payment methods.

### 10.1 Hosted checkout

Hosted checkout can reduce the amount of sensitive payment processing handled directly by Pellora.

The backend creates the checkout session and returns the permitted checkout URL or session information.

The customer completes payment through the provider-controlled interface.

### 10.2 Embedded checkout

If embedded checkout is selected:

- Follow the provider's integration instructions.
- Avoid handling raw card information directly unless explicitly approved and compliant.
- Use provider-supported client SDKs.
- Keep payment verification on the backend.
- Protect checkout session information.

### 10.3 Mobile checkout

Flutter should use an approved gateway SDK or hosted checkout flow.

The mobile application must not contain permanent gateway secrets.

Return from the payment interface should trigger a status refresh, not a client-side success update.

## 11. Webhook architecture

Webhooks allow the payment gateway to notify Pellora about payment events.

Possible events include:

- Payment initiated.
- Payment authorized.
- Payment succeeded.
- Payment failed.
- Refund initiated.
- Refund succeeded.
- Refund failed.
- Dispute or chargeback updates, where supported.

### 11.1 Webhook processing flow

```mermaid
sequenceDiagram
    participant Gateway as Payment Gateway
    participant API as Django Webhook Endpoint
    participant Verify as Signature Verification
    participant DB as PostgreSQL
    participant Worker as Background Worker

    Gateway->>API: Webhook event
    API->>Verify: Verify signature
    Verify-->>API: Verification result
    API->>DB: Record event
    API->>API: Check duplicate event
    API->>DB: Update payment state
    API->>Worker: Schedule follow-up work
    API-->>Gateway: Acknowledge event
```

### 11.2 Webhook requirements

- Verify signatures using the provider's documented method.
- Use the raw request body when required by signature verification.
- Reject invalid signatures.
- Record event identifiers.
- Handle duplicate delivery.
- Process events idempotently.
- Validate payment references and amounts.
- Avoid trusting event order.
- Handle delayed events.
- Monitor repeated failures.

### 11.3 Event ordering

Payment gateways may deliver events more than once or out of order.

The backend must not blindly overwrite a successful payment state with an older event.

Use provider transaction retrieval or other authoritative verification when necessary.

### 11.4 Webhook acknowledgment

Webhook endpoints should acknowledge verified events promptly.

If complex processing is required, persist the event and process it asynchronously.

Do not acknowledge an event as successfully processed before it has been durably recorded.

## 12. Idempotency and duplicate prevention

Payment creation and refund operations must protect against duplicate requests.

### 12.1 Payment initiation

Generate a unique idempotency key for each logical payment operation.

The backend should ensure that repeated requests for the same operation do not create multiple unintended payments.

### 12.2 Webhook idempotency

Store provider event identifiers and enforce uniqueness where appropriate.

When an event is received again:

- Detect that it has already been processed.
- Avoid applying the same financial state transition twice.
- Return an appropriate acknowledgment.

### 12.3 Refund idempotency

Refund requests must also use unique operation identifiers.

A retry after a timeout must first determine whether the original refund was already accepted or completed.

## 13. Refund processing

Refunds may be required when:

- A booking is cancelled.
- A provider cannot deliver the service.
- An administrator approves a refund.
- A payment was duplicated.
- A payment dispute is resolved in the customer's favor.

Refund eligibility must be defined by Pellora's cancellation and refund policies.

### 13.1 Refund workflow

1. An authorized user requests a refund.
2. The backend verifies the payment and booking.
3. The backend checks refund eligibility.
4. The backend calculates the permitted amount.
5. The backend creates a pending refund record.
6. The backend submits the refund request to the gateway.
7. The gateway returns a refund reference.
8. The backend updates the refund record.
9. The backend processes verified refund updates.
10. The customer receives an appropriate notification.

### 13.2 Partial refunds

The system should support partial refunds if required by the business model.

The backend must verify that the total refunded amount does not exceed the captured payment amount, accounting for any prior refunds.

### 13.3 Refund status

Suggested refund statuses:

- `pending`
- `processing`
- `succeeded`
- `failed`
- `requires_review`

A refund request being accepted by the gateway does not necessarily mean that the funds have reached the customer's account.

The customer-facing interface should distinguish between refund initiation and confirmed completion.

## 14. Booking cancellation and payment handling

Booking cancellation and payment refund are separate operations.

The cancellation workflow should:

1. Validate that the booking can be cancelled.
2. Apply the configured cancellation policy.
3. Determine whether a refund is required.
4. Update the booking according to the cancellation workflow.
5. Create a refund request if eligible.
6. Track refund processing independently.
7. Notify the customer of the relevant outcomes.

The system must handle cases where:

- A booking is cancelled before payment.
- A booking is cancelled after payment.
- A refund is pending.
- A refund fails.
- A gateway reports a delayed payment success.
- A booking and payment state require manual reconciliation.

Do not assume that a cancelled booking is automatically refunded.

## 15. Payment security

Payment integration must follow the Pellora security architecture.

### 15.1 Gateway credentials

- Store secret keys in the approved secrets-management system.
- Never include secret keys in Angular or Flutter builds.
- Never commit payment credentials to source control.
- Use separate credentials for development, staging, and production.
- Rotate credentials according to the security policy.
- Apply least-privilege access wherever supported.

### 15.2 Payment data

Pellora should avoid collecting or storing raw card details.

Use provider-hosted checkout or approved SDKs that minimize direct handling of sensitive payment information.

Do not store:

- Card security codes.
- Raw card numbers unless explicitly required and appropriately authorized.
- Payment passwords.
- Gateway secret keys.
- Sensitive authentication data.

Any card-related metadata retained must be limited to what is permitted and necessary, such as provider-returned card brand or masked details where supported.

### 15.3 API security

- Require authentication for customer payment operations.
- Enforce ownership checks.
- Validate amounts on the backend.
- Protect payment initiation from abuse.
- Verify webhook signatures.
- Apply rate limits.
- Use HTTPS.
- Prevent unauthorized refund operations.
- Audit sensitive administrative actions.

### 15.4 PCI and regulatory considerations

Payment processing responsibilities depend on the chosen gateway, integration method, merchant setup, and applicable requirements.

Pellora must determine its actual compliance obligations before production payment processing.

Using hosted checkout or a provider SDK may reduce the scope of sensitive payment handling, but it does not automatically remove all compliance responsibilities.

## 16. Payment API design

The backend may expose payment-related endpoints.

Illustrative endpoint structure:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/payments/` | Initiate payment |
| GET | `/api/v1/payments/{id}/` | Retrieve payment status |
| POST | `/api/v1/payments/{id}/verify/` | Request backend verification |
| POST | `/api/v1/payments/{id}/refunds/` | Request refund |
| GET | `/api/v1/bookings/{id}/payments/` | Retrieve permitted booking payment history |
| POST | `/api/v1/webhooks/payments/{provider}/` | Receive gateway events |

These are proposed endpoints and must be aligned with the final API architecture.

### 16.1 API response example

A payment initiation response may look like:

```json
{
  "id": "payment-uuid",
  "booking_id": "booking-uuid",
  "amount": "1416.00",
  "currency": "INR",
  "status": "pending",
  "checkout_url": "https://gateway.example/checkout"
}
```

The URL is illustrative. The backend should return only the checkout information required by the selected provider.

### 16.2 Payment status response

A status response may contain:

```json
{
  "id": "payment-uuid",
  "status": "succeeded",
  "amount": "1416.00",
  "currency": "INR",
  "updated_at": "2026-12-16T10:30:00Z"
}
```

The status must come from the backend's verified payment record.

## 17. Payment reconciliation

Reconciliation compares Pellora's payment records with gateway transaction records.

It is necessary because:

- Webhooks may be delayed.
- Webhooks may fail.
- Network timeouts may create uncertain outcomes.
- Gateway and application records may temporarily differ.
- Refunds may complete asynchronously.

### 17.1 Reconciliation workflow

1. Retrieve payment records from the gateway where supported.
2. Compare them with Pellora payment records.
3. Identify missing or inconsistent transactions.
4. Verify uncertain transactions.
5. Update records through controlled state transitions.
6. Flag unresolved cases for manual review.
7. Preserve reconciliation history.

### 17.2 Reconciliation categories

| Category | Example |
|---|---|
| Matched | Gateway and Pellora show the same final status |
| Missing locally | Gateway has a transaction without a matching Pellora record |
| Missing at gateway | Pellora has a payment reference that cannot be found |
| Amount mismatch | Recorded amounts differ |
| Status mismatch | Payment statuses differ |
| Refund mismatch | Refund states differ |

Financial reconciliation should be treated as an operational requirement, not merely a reporting feature.

## 18. Failure handling

Payment operations require careful handling of uncertain outcomes.

| Failure | Expected handling |
|---|---|
| Gateway unavailable | Keep payment attempt in a controlled pending or failed state |
| Payment creation timeout | Query gateway before retrying |
| Checkout cancelled | Update status based on verified gateway information |
| Payment failure | Record failure and allow a permitted retry |
| Webhook signature invalid | Reject event and record a security event |
| Duplicate webhook | Process idempotently |
| Delayed payment success | Verify and reconcile before updating |
| Refund timeout | Query gateway before retrying |
| Amount mismatch | Mark for review and prevent unsafe state changes |
| Reconciliation failure | Alert operations and retry safely |

### 18.1 Retry requirements

- Retry only transient failures.
- Use bounded retries and exponential backoff.
- Respect provider rate limits.
- Use idempotency keys.
- Verify uncertain transactions before retrying.
- Avoid creating duplicate financial operations.

### 18.2 Uncertain payment outcomes

A timeout does not necessarily mean that a payment failed.

If a gateway request times out:

1. Preserve the payment attempt.
2. Mark the outcome as uncertain or processing where appropriate.
3. Query the gateway using the available reference.
4. Wait for verified webhook information if necessary.
5. Reconcile the final result.
6. Avoid creating a new payment until the original outcome is understood.

## 19. Notifications

Payment-related notifications may include:

- Payment initiated.
- Payment successful.
- Payment failed.
- Refund initiated.
- Refund completed.
- Refund failed or requires attention.

Notifications should be triggered from verified backend payment state transitions.

### 19.1 Notification requirements

- Avoid sending success messages based only on client redirects.
- Avoid exposing sensitive payment details.
- Include booking references where appropriate.
- Prevent duplicate notifications.
- Respect notification preferences.
- Use the existing notification integration layer.

## 20. Monitoring and logging

Monitor:

- Payment initiation volume.
- Payment success and failure rates.
- Gateway API latency.
- Webhook delivery and processing failures.
- Duplicate event frequency.
- Refund volume and failures.
- Reconciliation discrepancies.
- Amount mismatches.
- Unresolved payment outcomes.
- Gateway availability.
- Settlement and transaction reporting where available.

### 20.1 Logging requirements

Logs may contain:

- Payment ID.
- Booking ID.
- Gateway name.
- Gateway transaction reference.
- Operation type.
- Status transition.
- Correlation ID.
- Error category.

Do not log:

- Payment credentials.
- Raw card details.
- Card security codes.
- Full checkout secrets.
- Webhook signing secrets.
- Sensitive authentication information.

Sensitive financial operations should also be recorded in the audit logging system.

## 21. Testing strategy

### 21.1 Unit tests

Test:

- Payment amount calculation.
- Currency validation.
- Payment status transitions.
- Refund eligibility.
- Partial refund calculations.
- Idempotency handling.
- Gateway response normalization.
- Booking-payment relationships.
- Authorization checks.

### 21.2 Integration tests

Test:

- Payment creation.
- Payment status retrieval.
- Webhook signature verification.
- Duplicate webhook processing.
- Delayed webhook handling.
- Refund requests.
- Gateway timeout handling.
- Reconciliation.
- Payment persistence.

Use the gateway's sandbox environment or controlled mocks.

### 21.3 Security tests

Test:

- Unauthorized payment initiation.
- Access to another customer's payment.
- Client-side amount manipulation.
- Invalid webhook signatures.
- Replay and duplicate webhook events.
- Unauthorized refund requests.
- Credential exposure.
- Payment identifier enumeration.
- Sensitive information in logs.

### 21.4 End-to-end tests

Test the complete payment journey:

1. Customer selects a service.
2. Customer creates a booking.
3. Customer initiates payment.
4. Customer completes checkout.
5. Backend verifies payment.
6. Booking follows the configured confirmation rules.
7. Customer receives payment status.
8. Refund flow is tested where applicable.

Use sandbox transactions only for automated payment tests.

## 22. Implementation phases

### Phase 1: Payment requirements

- Define the business payment model.
- Decide when customers must pay.
- Define deposit and full-payment requirements.
- Define cancellation and refund policies.
- Evaluate gateway providers.
- Identify applicable compliance requirements.

### Phase 2: Backend foundation

- Implement payment models.
- Implement payment status transitions.
- Add the payment adapter interface.
- Add payment initiation.
- Add payment verification.
- Implement idempotency.
- Add webhook processing.
- Add payment audit events.

### Phase 3: Client integration

- Integrate Angular checkout.
- Integrate Flutter checkout when mobile payment support is introduced.
- Add payment status screens.
- Handle redirects and app return flows.
- Add retry and error experiences.

### Phase 4: Financial operations

- Implement refunds.
- Add reconciliation.
- Add payment reporting.
- Add operational alerts.
- Document settlement procedures.
- Test recovery from uncertain outcomes.

## 23. Implementation checklist

### Business requirements

- [ ] Payment model defined.
- [ ] Payment timing defined.
- [ ] Supported currencies identified.
- [ ] Supported payment methods identified.
- [ ] Cancellation and refund policies documented.
- [ ] Booking and payment status relationship defined.

### Architecture

- [ ] Payment provider selected.
- [ ] Payment adapter implemented.
- [ ] Backend owns payment verification.
- [ ] Payment records separated from booking records.
- [ ] Transaction history preserved.

### Security

- [ ] Gateway credentials secured.
- [ ] Client applications contain no permanent secrets.
- [ ] Webhook signatures verified.
- [ ] Payment ownership enforced.
- [ ] Amounts calculated by backend.
- [ ] Raw sensitive payment data avoided.
- [ ] Sensitive actions audited.

### Reliability

- [ ] Payment idempotency implemented.
- [ ] Duplicate webhook handling implemented.
- [ ] Uncertain outcomes handled.
- [ ] Retry policies defined.
- [ ] Refund operations are idempotent.
- [ ] Reconciliation process defined.

### Client integration

- [ ] Angular checkout integrated.
- [ ] Flutter checkout approach documented.
- [ ] Payment status refresh implemented.
- [ ] Client redirects are not trusted as payment proof.
- [ ] User-facing failure states implemented.

### Operations and testing

- [ ] Sandbox testing completed.
- [ ] Payment monitoring configured.
- [ ] Refund monitoring configured.
- [ ] Reconciliation alerts configured.
- [ ] Payment failure recovery tested.
- [ ] Production operational procedures documented.

## 24. Related documentation

- `technical/integrations/README.md`
- `technical/integrations/integration-architecture.md`
- `technical/integrations/integration-standards.md`
- `technical/integrations/webhook-architecture.md`
- `technical/integrations/external-api-security.md`
- `technical/integrations/retry-and-failure-handling.md`
- `technical/backend/booking-and-availability-logic.md`
- `technical/backend/models-and-relationships.md`
- `technical/backend/notifications-system.md`
- `technical/backend/audit-logging.md`
- `technical/security/api-security.md`
- `technical/security/data-protection-and-privacy.md`
- `technical/monitoring/integration-monitoring.md`

## 25. Future considerations

The following decisions remain open:

- Payment gateway provider.
- Supported payment methods.
- Supported currencies.
- Full payment versus deposit collection.
- Payment timing relative to booking confirmation.
- Provider payout and settlement model.
- Platform commission model.
- Cancellation and refund policy.
- Partial refund requirements.
- Dispute and chargeback handling.
- Payment reconciliation frequency.
- Applicable compliance requirements.
- Payment reporting and administrative capabilities.

These decisions should be finalized before enabling production payment processing.