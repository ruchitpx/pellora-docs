# Payment Requirements

## 1. Purpose

This document defines the functional and operational requirements for payment processing and refunds in Pellora.

It describes how customers may pay for bookings, how payment outcomes are verified, and how refunds are managed.

Payment functionality is planned for a future release. The payment gateway, supported payment methods, payment timing, and commercial policies have not yet been finalized.

## 2. Scope

Payment requirements cover:

- Payment initiation and checkout.
- Booking-to-payment association.
- Payment amount and currency validation.
- Payment status tracking.
- Payment confirmation and verification.
- Payment failure and cancellation handling.
- Refund initiation and tracking.
- Payment gateway webhooks.
- Payment reconciliation.
- Payment security and audit history.
- Payment-related notifications and reporting.

### 2.1 Out of Scope Until Approved

The following are not confirmed product capabilities:

- A specific payment gateway.
- A finalized list of supported payment methods.
- Automatic provider payouts.
- Platform commissions or transaction fees.
- Provider subscriptions.
- Settlement schedules.
- Chargeback management workflows.
- A finalized cancellation and refund policy.

These capabilities require separate business and technical decisions.

## 3. Requirement Identification

Payment requirements use the following identifier format:

`FR-PAY-<NUMBER>`

Example:

`FR-PAY-001`

Each requirement should have:

- Requirement ID.
- Description.
- Priority.
- Status.
- Acceptance criteria.
- Related business rules.
- Related implementation and test references.

## 4. Actors

| Actor | Responsibility |
|---|---|
| Customer | Initiates payment and views payment status |
| Provider | Views payment information when authorized |
| Administrator | Reviews payment records and handles permitted operational actions |
| Pellora backend | Creates payment records and verifies payment outcomes |
| Payment gateway | Processes payment transactions |
| Background worker | Processes asynchronous payment events and reconciliation tasks |

The backend remains authoritative for payment amounts, payment status, and refund records.

## 5. Functional Requirements

### 5.1 Payment Initiation

#### FR-PAY-001 — Payment Initiation

**Priority:** Could Have  
**Status:** Proposed

The system should allow a customer to initiate payment for an eligible booking when payment functionality is enabled.

Acceptance criteria:

- The customer can initiate payment from an eligible booking.
- The backend verifies that the booking exists and belongs to the customer.
- The backend determines whether payment is required.
- The backend calculates the payable amount.
- The system creates a payment record associated with the booking.
- Duplicate requests do not create unintended duplicate charges.

#### FR-PAY-002 — Payment Eligibility

**Priority:** Should Have  
**Status:** Proposed

The system must verify that a booking is eligible for payment before creating a payment session.

Acceptance criteria:

- The booking must exist.
- The customer must be authorized to pay for the booking.
- The booking must satisfy the configured payment policy.
- Cancelled or otherwise ineligible bookings cannot initiate ordinary payment.
- Existing successful payments are checked before another payment is initiated.

#### FR-PAY-003 — Payment Amount Calculation

**Priority:** Must Have  
**Status:** Proposed

The backend must determine the payment amount using authoritative booking and pricing information.

Acceptance criteria:

- The client cannot override the payable amount.
- The amount is calculated using server-side pricing rules.
- Financial values use decimal-safe representations.
- The payment amount is associated with the relevant booking.
- Any approved discounts, taxes, or additional charges are calculated by the backend.
- Amount changes are recorded appropriately.

#### FR-PAY-004 — Currency Handling

**Priority:** Should Have  
**Status:** Proposed

The system should explicitly associate a currency with every payment.

Acceptance criteria:

- Every payment record identifies its currency.
- Currency values follow a consistent representation.
- Gateway requests use the configured currency.
- The system does not silently mix currencies.
- Currency conversion, if introduced, follows an approved policy.

The initial currency has not been formally finalized.

### 5.2 Checkout and Payment Processing

#### FR-PAY-005 — Checkout Session

**Priority:** Could Have  
**Status:** Proposed

The system should create a checkout session using the selected payment gateway.

Acceptance criteria:

- Checkout sessions are created through the backend.
- The session is associated with the correct payment record.
- Gateway credentials remain on the server.
- The customer receives the required checkout information.
- Expired or invalid sessions are handled safely.
- Sensitive payment information is not unnecessarily stored by Pellora.

The implementation may use hosted checkout or an approved provider SDK, depending on gateway capabilities.

#### FR-PAY-006 — Supported Payment Methods

**Priority:** Could Have  
**Status:** Proposed

The system may support payment methods offered by the selected gateway.

Potential methods include:

- UPI.
- Debit and credit cards.
- Net banking.
- Digital wallets.
- Other gateway-supported methods approved by the business.

These are examples, not confirmed payment options.

Acceptance criteria:

- Only configured payment methods are presented.
- Unsupported methods cannot be selected.
- The backend validates the payment method against gateway capabilities.
- Payment method information is stored only to the extent necessary for transaction records.

#### FR-PAY-007 — Payment Attempt Tracking

**Priority:** Should Have  
**Status:** Proposed

The system should maintain records of payment attempts.

Acceptance criteria:

- Each payment attempt has a unique internal identifier.
- Gateway references are stored when available.
- Attempt timestamps are recorded.
- Attempt outcomes are associated with the relevant payment.
- Repeated attempts remain distinguishable.
- Sensitive authentication or card information is not stored in attempt records.

#### FR-PAY-008 — Payment Processing Status

**Priority:** Must Have  
**Status:** Proposed

The system must maintain a payment status independently from the booking status.

Proposed payment statuses:

| Status | Description |
|---|---|
| `pending` | Payment has been created but not completed |
| `processing` | Payment is being processed |
| `succeeded` | Payment has been verified as successful |
| `failed` | Payment attempt has failed |
| `cancelled` | Payment was cancelled |
| `refunded` | Payment has been fully refunded |
| `partially_refunded` | A portion of the payment has been refunded |

Acceptance criteria:

- Payment status changes follow controlled backend rules.
- Status transitions are recorded.
- Client applications cannot directly mark payments successful.
- Gateway events are verified before updating payment status.
- Duplicate or outdated events do not corrupt payment state.

The final state model must be reviewed against the selected gateway.

### 5.3 Payment Verification

#### FR-PAY-009 — Server-Side Verification

**Priority:** Must Have  
**Status:** Proposed

The backend must verify payment outcomes using trusted gateway information.

Acceptance criteria:

- The backend verifies gateway transaction references.
- The backend validates the payment amount and currency.
- The backend verifies the payment's association with the expected booking.
- A browser redirect or mobile success screen is not accepted as proof of payment.
- Payment status is updated only after successful verification.
- Verification failures are logged without exposing sensitive information.

#### FR-PAY-010 — Duplicate Payment Protection

**Priority:** Must Have  
**Status:** Proposed

The system must prevent duplicate processing of the same payment operation.

Acceptance criteria:

- Payment initiation supports idempotent request handling.
- Repeated requests with the same idempotency key return the existing operation where appropriate.
- Gateway transaction references are checked for duplication.
- Webhook events are processed idempotently.
- Duplicate successful payment events do not create duplicate payment records.

#### FR-PAY-011 — Uncertain Payment Outcomes

**Priority:** Must Have  
**Status:** Proposed

The system must handle situations where the gateway outcome is temporarily unknown.

Examples include:

- Network timeout after checkout submission.
- Browser closure during payment.
- Delayed gateway response.
- Webhook delivery failure.
- Temporary gateway unavailability.

Acceptance criteria:

- The system does not automatically assume that an uncertain payment failed.
- The payment remains in an appropriate pending or processing state.
- The backend can query the gateway when supported.
- Reconciliation can resolve uncertain outcomes.
- The customer receives a clear status without being encouraged to make unnecessary duplicate payments.

### 5.4 Payment and Booking Relationship

#### FR-PAY-012 — Independent Booking and Payment States

**Priority:** Must Have  
**Status:** Proposed

Payment state and booking state must remain separate.

Acceptance criteria:

- A booking retains its own lifecycle status.
- A payment retains its own financial status.
- A booking cancellation does not automatically imply that a refund has succeeded.
- A refund can remain pending after booking cancellation.
- A successful payment does not automatically confirm a booking unless the approved booking workflow requires it.
- Payment failures do not produce unauthorized booking status changes.

Booking statuses remain:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

#### FR-PAY-013 — Payment History

**Priority:** Should Have  
**Status:** Proposed

The system should maintain payment history for authorized users.

Acceptance criteria:

- Customers can view payment information for their own bookings.
- Providers can access payment information only when permitted.
- Administrators can access payment records according to their permissions.
- Payment history includes relevant status changes and timestamps.
- Sensitive gateway information is not exposed unnecessarily.

### 5.5 Refund Management

#### FR-PAY-014 — Refund Initiation

**Priority:** Could Have  
**Status:** Proposed

The system should support refunds for eligible payments when refund functionality is enabled.

Acceptance criteria:

- The backend verifies the original payment.
- Refund eligibility is checked against the approved policy.
- The refund is associated with the original payment.
- The refund amount is calculated and validated by the backend.
- Refund requests are protected against duplicate processing.
- The refund operation is recorded.

#### FR-PAY-015 — Full and Partial Refunds

**Priority:** Could Have  
**Status:** Proposed

The system may support full and partial refunds.

Acceptance criteria:

- Full refunds cannot exceed the remaining refundable amount.
- Partial refunds cannot exceed the remaining refundable amount.
- Multiple partial refunds are tracked individually.
- The total successful refund amount cannot exceed the original successful payment amount.
- Refund calculations use decimal-safe arithmetic.
- Refund amounts and currency are recorded.

Whether partial refunds will be supported in the initial payment release remains undecided.

#### FR-PAY-016 — Refund Status Tracking

**Priority:** Should Have  
**Status:** Proposed

The system should maintain an independent refund lifecycle.

Proposed refund statuses:

| Status | Description |
|---|---|
| `pending` | Refund request has been created |
| `processing` | Gateway is processing the refund |
| `succeeded` | Refund has been verified as successful |
| `failed` | Refund processing failed |
| `cancelled` | Refund operation was cancelled where supported |

Acceptance criteria:

- Each refund has a unique identifier.
- Refund status transitions are controlled by the backend.
- Gateway references are stored when available.
- Refund timestamps are maintained.
- Duplicate webhook events do not duplicate successful refunds.
- Failed refunds can be investigated and retried according to policy.

#### FR-PAY-017 — Refund Eligibility

**Priority:** Should Have  
**Status:** Proposed

The system should evaluate refund eligibility using approved business rules.

Acceptance criteria:

- The original payment must be eligible for refund.
- The requested amount must be within the refundable balance.
- Booking cancellation rules are considered where applicable.
- Administrative refund actions require appropriate authorization.
- Refund decisions and reasons are recorded.

Cancellation windows, fees, refund percentages, and exceptions have not been finalized.

### 5.6 Payment Gateway Webhooks

#### FR-PAY-018 — Webhook Verification

**Priority:** Must Have  
**Status:** Proposed

The backend must verify incoming payment gateway webhooks.

Acceptance criteria:

- Webhook signatures are verified using the configured gateway mechanism.
- Invalid signatures are rejected.
- Webhook secrets remain server-side.
- Webhook payloads are validated before processing.
- Untrusted webhook data cannot directly modify payment records.

#### FR-PAY-019 — Webhook Event Persistence

**Priority:** Must Have  
**Status:** Proposed

The system should persist valid webhook events before processing them.

Acceptance criteria:

- Each event has a unique event identifier where provided.
- Duplicate events are detected.
- Event receipt timestamps are recorded.
- Processing status is tracked.
- Failed events can be investigated.
- Event payload retention follows privacy and security requirements.

#### FR-PAY-020 — Webhook Processing

**Priority:** Must Have  
**Status:** Proposed

The system should process verified payment events safely.

Acceptance criteria:

- Event processing is idempotent.
- Events are associated with the correct internal payment.
- Out-of-order events do not incorrectly reverse a verified final state.
- Processing failures can be retried safely.
- Payment updates are committed transactionally.
- Unrecognized event types are handled without corrupting payment data.

### 5.7 Reconciliation and Reporting

#### FR-PAY-021 — Payment Reconciliation

**Priority:** Should Have  
**Status:** Proposed

The system should support reconciliation between Pellora payment records and gateway transaction records.

Acceptance criteria:

- Payment records can be compared with gateway transaction information.
- Unmatched transactions can be identified.
- Amount and currency discrepancies can be flagged.
- Uncertain payment outcomes can be investigated.
- Reconciliation results are recorded.
- Corrective actions require appropriate authorization and audit history.

#### FR-PAY-022 — Payment Reporting

**Priority:** Could Have  
**Status:** Proposed

The system may provide payment summaries to authorized administrators.

Potential reporting information:

- Total successful payment amount.
- Failed payment attempts.
- Pending transactions.
- Refund totals.
- Partial refund totals.
- Payment status distribution.
- Gateway transaction references.
- Reconciliation exceptions.

Acceptance criteria:

- Reports respect administrator permissions.
- Financial calculations are based on verified records.
- Refunds are represented separately from original payments.
- Reporting does not expose unnecessary customer payment information.
- Exported reports follow access-control and data-protection rules.

## 6. Payment Data Requirements

The following fields are illustrative and require confirmation during database design.

### 6.1 Payment Record

A payment record may contain:

| Field | Description |
|---|---|
| `id` | Internal payment identifier |
| `booking_id` | Associated booking |
| `customer_id` | Customer associated with payment |
| `amount` | Original payment amount |
| `currency` | Payment currency |
| `status` | Current payment status |
| `gateway` | Selected payment provider |
| `gateway_reference` | External transaction reference |
| `idempotency_key` | Identifier for duplicate request protection |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |
| `succeeded_at` | Verified successful payment timestamp |

### 6.2 Payment Attempt Record

A payment attempt may contain:

- Internal attempt identifier.
- Payment identifier.
- Gateway reference.
- Attempt status.
- Payment method category, where appropriate.
- Request timestamp.
- Response timestamp.
- Failure code.
- Safe failure description.
- Gateway response reference.

Sensitive payment credentials must not be stored.

### 6.3 Refund Record

A refund record may contain:

| Field | Description |
|---|---|
| `id` | Internal refund identifier |
| `payment_id` | Original payment |
| `amount` | Refund amount |
| `currency` | Refund currency |
| `status` | Refund status |
| `reason` | Refund reason |
| `gateway_reference` | Gateway refund reference |
| `requested_by` | User or administrator initiating refund |
| `created_at` | Refund creation timestamp |
| `updated_at` | Last update timestamp |
| `succeeded_at` | Verified successful refund timestamp |

### 6.4 Financial Data Integrity

The system must ensure:

- Payment amounts are non-negative.
- Refund amounts are positive.
- Refund totals cannot exceed the original successful payment.
- Currency is consistent between payment and associated refunds.
- Payment records reference valid bookings.
- Gateway references are handled with appropriate uniqueness rules.
- Financial status changes are auditable.
- Historical financial records are not silently overwritten.

## 7. Security Requirements

Payment functionality must follow the platform's security standards.

### 7.1 Payment Data Protection

- Do not store raw card numbers or CVV values.
- Prefer gateway-hosted payment collection.
- Store only necessary transaction references and metadata.
- Protect payment records through backend authorization.
- Do not expose gateway secrets in Angular or Flutter applications.
- Use HTTPS for payment-related communication.

### 7.2 Authorization

- Customers can access only their own payment records.
- Providers can access only information permitted by the business permission model.
- Administrative refund operations require explicit authorization.
- Payment status changes must be performed by trusted backend processes.

### 7.3 Gateway Security

- Store gateway credentials in approved secret storage.
- Verify webhook signatures.
- Rotate credentials according to security policy.
- Separate sandbox and production credentials.
- Restrict access to payment configuration.
- Monitor suspicious payment activity.

### 7.4 Compliance Review

Before enabling real payment processing, the project must review applicable:

- Payment gateway requirements.
- PCI DSS responsibilities.
- Data protection and privacy obligations.
- Applicable financial and consumer protection requirements.
- Tax and invoicing obligations, where relevant.

Using a third-party gateway does not automatically establish that Pellora satisfies every applicable compliance requirement.

## 8. Notifications

Payment-related notifications may include:

- Payment successful.
- Payment failed.
- Refund initiated.
- Refund processing.
- Refund completed.
- Refund failed.

Acceptance criteria:

- Notifications are sent only after the corresponding backend event is verified.
- Sensitive payment information is excluded.
- Notification failures do not reverse financial transactions.
- Notification delivery state is separate from payment state.
- Duplicate payment events do not create duplicate notifications.

Email and push delivery must follow the existing integration and notification requirements.

## 9. User Experience Requirements

### 9.1 Customer Experience

The customer interface should:

- Clearly display the payable amount and currency.
- Explain the payment process.
- Show an appropriate pending state.
- Display verified success or failure outcomes.
- Avoid reporting success based only on a redirect.
- Allow customers to revisit payment status.
- Clearly distinguish payment status from booking status.
- Explain refund progress when applicable.

### 9.2 Provider Experience

Where provider payment visibility is approved, the provider interface should:

- Display authorized payment information.
- Distinguish booking status from payment status.
- Show refund information where permitted.
- Avoid exposing unnecessary gateway details.

### 9.3 Administrator Experience

Authorized administrators may need to:

- Search payment records.
- Inspect payment attempts.
- Review gateway references.
- Investigate uncertain transactions.
- Review refund history.
- Trigger approved corrective actions.
- Access reconciliation reports.

Administrative operations must be permission-controlled and auditable.

## 10. Reliability and Performance Requirements

Payment functionality should:

- Use bounded timeouts for gateway requests.
- Handle gateway unavailability gracefully.
- Avoid duplicate payment creation.
- Support safe retry behavior.
- Persist webhook events reliably.
- Process asynchronous events without blocking ordinary booking operations.
- Monitor failed and delayed payment operations.
- Preserve transaction history during failures.
- Support reconciliation of uncertain outcomes.

Exact latency, availability, and recovery targets must be established before production rollout.

## 11. Acceptance Criteria

Payment functionality is acceptable for release only when:

- The backend calculates payment amounts.
- Payment records are associated with the correct bookings.
- Payment status is independently maintained.
- Gateway outcomes are verified server-side.
- Duplicate payment requests are handled safely.
- Webhook signatures are verified.
- Webhook processing is idempotent.
- Refund amounts cannot exceed the refundable balance.
- Payment and refund history is retained.
- Authorization is enforced.
- Sensitive payment information is not stored unnecessarily.
- Failure and uncertain-outcome scenarios are tested.
- Monitoring and operational recovery procedures exist.
- Applicable security and compliance reviews are completed.

These criteria apply when payment functionality is implemented and enabled.

## 12. Testing Requirements

### 12.1 Functional Tests

- Initiate payment for an eligible booking.
- Reject payment for an ineligible booking.
- Verify backend-calculated amount.
- Validate currency.
- Track multiple payment attempts.
- Handle successful payment.
- Handle failed payment.
- Handle cancelled payment.
- Display pending payment status.
- Initiate full refund.
- Initiate partial refund where supported.
- Reject refunds exceeding the refundable balance.
- Verify payment history permissions.

### 12.2 Security Tests

- Attempt to access another customer's payment.
- Attempt unauthorized refund operations.
- Submit a modified payment amount.
- Submit an invalid gateway reference.
- Submit a forged webhook.
- Replay an already processed webhook.
- Attempt duplicate payment initiation.
- Verify that secrets and sensitive payment information are not exposed.

### 12.3 Reliability Tests

- Simulate gateway timeout.
- Simulate gateway unavailability.
- Simulate delayed webhook delivery.
- Simulate duplicate webhook delivery.
- Simulate out-of-order events.
- Simulate an uncertain payment outcome.
- Simulate refund processing failure.
- Verify reconciliation behavior.
- Verify safe recovery after background processing failures.

### 12.4 Integration Tests

- Test against the selected gateway sandbox.
- Verify checkout session creation.
- Verify server-side payment verification.
- Verify webhook signatures.
- Verify payment and refund status updates.
- Verify gateway error handling.
- Verify reconciliation against gateway transaction data.

Production transactions must not be used for ordinary automated tests.

## 13. Open Business and Technical Decisions

| Decision | Current Status |
|---|---|
| Payment gateway | Not selected |
| Initial supported payment methods | Not finalized |
| Initial payment currency | Not finalized |
| Payment required for every booking | Not finalized |
| Payment timing | Not finalized |
| Advance payment or deposit support | Not finalized |
| Cash or offline payment support | Not finalized |
| Full refund policy | Not finalized |
| Partial refund support | Not finalized |
| Cancellation fees | Not finalized |
| Refund processing expectations | Not finalized |
| Provider payouts | Not finalized |
| Platform commissions | Not finalized |
| Settlement schedule | Not finalized |
| Chargeback handling | Not finalized |
| Payment receipt and invoice requirements | Requires review |
| Payment reconciliation frequency | Not finalized |
| Gateway webhook retry policy | Depends on provider |
| Payment record retention | Requires policy review |

These decisions must be approved before the relevant payment capabilities are implemented.

## 14. Related Documentation

- `technical/domain/payments-and-refunds.md`
- `technical/domain/booking-domain.md`
- `technical/domain/cancellation-and-rescheduling.md`
- `technical/domain/business-rules.md`
- `technical/requirements/booking-requirements.md`
- `technical/requirements/business-requirements.md`
- `technical/requirements/security-requirements.md`
- `technical/api/booking-endpoints.md`
- `technical/api/admin-endpoints.md`
- `technical/integrations/payment-gateway-integration.md`
- `technical/integrations/webhook-architecture.md`
- `technical/integrations/external-api-security.md`
- `technical/integrations/retry-and-failure-handling.md`
- `technical/database/constraints-and-integrity.md`
- `technical/security/data-protection-and-privacy.md`
- `technical/testing/integration-testing.md`

## 15. Requirement Status Summary

Payment functionality is planned but deferred.

The requirements in this document establish a foundation for future implementation. They do not indicate that a payment gateway has been integrated or that Pellora currently processes real payments.

Gateway selection, payment policies, commercial rules, security review, and operational readiness must be completed before production activation.