# Payments and Refunds

## 1. Purpose

This document defines the payment and refund domain within Pellora.

Payments allow customers to pay for services booked through the platform.

Refunds handle situations where collected payments must be returned, either fully or partially.

The payment domain must remain separate from the booking lifecycle while maintaining a clear relationship with bookings.

This document covers:

- Payment responsibilities.
- Payment methods.
- Payment lifecycle.
- Payment and booking relationships.
- Refund lifecycle.
- Cancellation-related financial handling.
- Transaction integrity.
- Payment security.
- Reconciliation and reporting.

**Important:** Payment gateway integration is planned for a future phase. The payment provider, supported payment methods, marketplace settlement model, and exact financial policies have not been finalized.

## 2. Payment Domain Principles

Pellora's payment system should follow these principles:

1. **Backend authority:** The backend calculates amounts and validates payment state.
2. **Financial accuracy:** Monetary calculations must use decimal-safe representations.
3. **Transaction integrity:** Every payment operation must be traceable.
4. **Idempotency:** Duplicate requests must not create duplicate charges or refunds.
5. **Security:** Sensitive payment credentials must not be stored unnecessarily.
6. **Auditability:** Financial changes must preserve transaction history.
7. **Separation of concerns:** Booking status and payment status must remain independent.
8. **Reconciliation:** Internal financial records should be reconcilable with the payment provider.
9. **Provider independence:** Business logic should not depend directly on a specific gateway.

## 3. Payment Participants

The payment domain may involve the following participants:

| Participant | Responsibility |
|---|---|
| Customer | Initiates payment |
| Provider | Delivers the booked service |
| Pellora backend | Validates and records payment operations |
| Payment gateway | Processes payment transactions |
| Administrator | Handles authorized financial operations |
| Financial operations team | Reconciliation and reporting, if applicable |

The final commercial relationship between Pellora, customers, and providers is not finalized.

In particular, commission, platform fees, provider settlements, and payout responsibilities require separate product and business decisions.

## 4. Payment Methods

Potential payment methods include:

- UPI.
- Credit cards.
- Debit cards.
- Net banking.
- Wallets.
- Other methods supported by the selected payment provider.

The final payment methods depend on the selected gateway, merchant eligibility, geographic availability, and business requirements.

The application should avoid hardcoding payment-method-specific business logic into booking workflows.

## 5. Payment Lifecycle

Payment records should have their own lifecycle.

An illustrative payment status model is:

| Status | Description |
|---|---|
| `pending` | Payment operation has been initiated |
| `processing` | Payment provider is processing the transaction |
| `succeeded` | Payment has been successfully collected |
| `failed` | Payment attempt failed |
| `cancelled` | Payment operation was cancelled |
| `refunded` | Full refund has been completed |
| `partially_refunded` | Part of the collected amount has been refunded |

These statuses are proposed domain values and may be refined during implementation.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Pending --> Failed
    Pending --> Cancelled
    Processing --> Succeeded
    Processing --> Failed
    Processing --> Cancelled
    Succeeded --> Refunded
    Succeeded --> PartiallyRefunded
    PartiallyRefunded --> Refunded
```

A payment status must be updated only through validated backend operations.

## 6. Payment Initiation

A typical payment initiation workflow is:

```mermaid
flowchart TD
    A[Customer Starts Payment] --> B[Backend Loads Booking]
    B --> C[Validate Booking and Amount]
    C --> D[Create Payment Record]
    D --> E[Create Gateway Payment Session]
    E --> F[Return Checkout Information]
    F --> G[Customer Completes Payment]
    G --> H[Gateway Processes Payment]
    H --> I[Backend Verifies Result]
    I --> J[Update Payment Status]
    J --> K[Apply Booking Policy]
    K --> L[Notify Relevant Participants]
```

The backend should calculate the payable amount using trusted booking and pricing information.

It must not trust a client-submitted total.

## 7. Payment and Booking Relationship

A booking and its payment are related but independent records.

One booking may have:

- No payment, if payment is not required.
- One successful payment.
- Multiple payment attempts.
- A payment followed by one or more refund operations.

The data model should support payment history without requiring booking status to represent financial status.

### Example Scenarios

| Booking status | Payment status | Interpretation |
|---|---|---|
| `requested` | `pending` | Booking request exists; payment is pending |
| `confirmed` | `succeeded` | Booking is confirmed and payment succeeded |
| `cancelled` | `refunded` | Booking is cancelled and full refund completed |
| `cancelled` | `partially_refunded` | Booking is cancelled and partial refund completed |
| `cancelled` | `succeeded` | Booking cancelled, but refund may be pending or not applicable |
| `completed` | `succeeded` | Service completed and payment collected |

These are illustrative combinations, not a mandatory transition matrix.

The booking workflow must define whether payment is required before confirmation.

## 8. Payment Amount Calculation

The backend should calculate the payment amount from the booking's agreed pricing information.

Potential components include:

| Component | Description |
|---|---|
| Base service amount | Original service price |
| Location fee | Applicable location-related charge |
| Travel fee | Travel-related charge, if applicable |
| Event fee | Event-specific charge, if applicable |
| Discount | Valid promotional discount |
| Tax | Applicable tax |
| Additional charge | Explicitly approved additional amount |
| Final amount | Total payable amount |

Not all components will apply to every booking.

### 8.1 Monetary Representation

Financial values should use decimal-safe representations.

For example:

```python
from decimal import Decimal

service_amount = Decimal("1200.00")
travel_fee = Decimal("150.00")

total_amount = service_amount + travel_fee
```

Avoid floating-point arithmetic for financial calculations.

The API should use a consistent representation, such as decimal strings.

Example:

```json
{
  "currency": "INR",
  "subtotal": "1200.00",
  "travel_fee": "150.00",
  "total": "1350.00"
}
```

The example is illustrative.

## 9. Payment Record

A payment record may contain:

| Field | Description |
|---|---|
| Payment ID | Unique internal identifier |
| Booking ID | Associated booking |
| Customer ID | Paying customer |
| Provider ID | Associated provider, where applicable |
| Amount | Payment amount |
| Currency | Currency code |
| Status | Current payment status |
| Gateway | Payment provider |
| Gateway reference | External transaction reference |
| Idempotency key | Duplicate-operation protection |
| Created at | Creation timestamp |
| Updated at | Last modification timestamp |
| Succeeded at | Successful payment timestamp, if applicable |

The exact schema is not finalized.

Sensitive gateway credentials and raw card information should not be stored in this record.

## 10. Payment Verification

A client-side success screen is not sufficient proof of payment.

The backend must verify payment results using trusted provider mechanisms.

Possible verification methods include:

- Signed gateway callbacks.
- Verified webhooks.
- Gateway API status lookup.
- Server-side payment confirmation.

The backend should validate:

- Gateway transaction reference.
- Payment amount.
- Currency.
- Associated booking.
- Transaction status.
- Provider signature or authentication.
- Duplicate event handling.

Only verified payment results should update authoritative payment status.

## 11. Payment Webhooks

Payment providers may send webhook events to notify Pellora about transaction changes.

Examples include:

- Payment succeeded.
- Payment failed.
- Refund processed.
- Chargeback or dispute created.

Webhook processing should:

1. Receive the event.
2. Verify its authenticity.
3. Persist the event safely.
4. Deduplicate repeated deliveries.
5. Process the event.
6. Update the relevant payment record.
7. Record processing history.
8. Trigger required follow-up actions.

Webhook delivery may be repeated or delayed.

The system must not assume events arrive exactly once or in chronological order.

## 12. Refund Domain

A refund represents the return of previously collected money.

Refunds may occur because of:

- Customer cancellation.
- Provider cancellation.
- Service not delivered.
- Duplicate payment.
- Incorrect payment amount.
- Approved customer support resolution.
- Other valid financial adjustments.

A refund should be recorded separately from the original payment.

This preserves the financial history.

## 13. Refund Lifecycle

An illustrative refund status model is:

| Status | Description |
|---|---|
| `pending` | Refund request created |
| `processing` | Refund submitted for processing |
| `succeeded` | Refund completed |
| `failed` | Refund failed |
| `cancelled` | Refund operation cancelled where supported |

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Pending --> Cancelled
    Processing --> Succeeded
    Processing --> Failed
    Failed --> Pending
```

The final refund state model depends on the selected payment provider.

A failed refund should not be represented as a successful refund.

## 14. Refund Eligibility

Refund eligibility may depend on:

- Original payment status.
- Booking status.
- Cancellation initiator.
- Cancellation timing.
- Applicable cancellation policy.
- Service delivery status.
- Applicable fees.
- Previous refunds.
- Payment provider restrictions.

The backend should calculate refund eligibility.

Customers should not be allowed to choose arbitrary refund amounts.

## 15. Refund Calculation

A refund may be full or partial.

### Full Refund

The entire refundable amount is returned.

### Partial Refund

Only part of the collected amount is returned.

Potential deductions may include:

- Valid cancellation fees.
- Non-refundable charges where legally and contractually permitted.
- Previously refunded amounts.

Example:

```text
Original payment:       ₹1,500.00
Applicable fee:           ₹200.00
Previous refund:            ₹0.00
-----------------------------------
Refund amount:          ₹1,300.00
```

This is an illustrative calculation, not a finalized Pellora cancellation policy.

### 15.1 Refund Limits

The backend must ensure:

```text
Total Successful Refunds <= Original Successful Payment
```

The system should also prevent duplicate refund operations caused by retries or repeated user actions.

## 16. Refund Processing Workflow

```mermaid
flowchart TD
    A[Refund Request] --> B[Validate Original Payment]
    B --> C[Check Refund Eligibility]
    C --> D[Calculate Refund Amount]
    D --> E[Create Refund Record]
    E --> F[Submit Refund to Gateway]
    F --> G[Receive Gateway Result]
    G --> H[Verify Result]
    H --> I[Update Refund Status]
    I --> J[Update Payment Summary]
    J --> K[Notify Customer]
```

Refund processing may be asynchronous.

The system should retain the refund operation even when the gateway is temporarily unavailable.

## 17. Refund Record

A refund record may contain:

| Field | Description |
|---|---|
| Refund ID | Unique refund identifier |
| Payment ID | Original payment |
| Booking ID | Associated booking |
| Amount | Refund amount |
| Currency | Currency code |
| Reason | Refund reason |
| Status | Refund status |
| Gateway reference | External refund reference |
| Idempotency key | Duplicate-operation protection |
| Requested by | Initiating user or system |
| Created at | Creation timestamp |
| Completed at | Successful refund timestamp, if applicable |

Multiple partial refunds may be associated with a single payment, subject to the total refundable amount.

## 18. Cancellation and Refund Coordination

Booking cancellation and refund processing should be coordinated but not treated as one atomic external operation.

For example:

1. Customer cancels an eligible booking.
2. Backend updates booking status.
3. Cancellation history is recorded.
4. Refund eligibility is evaluated.
5. Refund operation is created.
6. Gateway processes the refund.
7. Refund status is updated independently.

The booking may be cancelled even when the refund is still processing.

A refund failure should trigger retry or manual review rather than silently reversing the cancellation.

## 19. Rescheduling and Payment Adjustments

Rescheduling may change the payable amount.

Possible outcomes include:

- No price difference.
- Additional payment required.
- Partial credit due.
- Refund required.
- Manual financial review.

The backend should calculate the difference using the agreed pricing rules.

The original payment history must remain intact.

The system should not overwrite an old payment record to represent a new transaction.

## 20. Payment Security

Payment processing must follow secure integration practices.

Pellora should:

- Use HTTPS.
- Store gateway credentials securely.
- Verify webhook signatures.
- Avoid storing raw card numbers or CVV values.
- Use hosted checkout or gateway-approved client SDKs where appropriate.
- Validate payment amounts server-side.
- Enforce idempotency.
- Restrict financial administrative permissions.
- Audit financial changes.
- Avoid exposing gateway secrets to Angular or Flutter clients.

The selected payment architecture must be reviewed against applicable payment security requirements.

## 21. Chargebacks and Disputes

The payment domain may eventually support disputes and chargebacks.

A dispute record may contain:

- Payment ID.
- Gateway dispute reference.
- Dispute amount.
- Dispute reason.
- Current dispute status.
- Relevant evidence references.
- Submission deadline.
- Resolution details.

Potential dispute states should follow the selected gateway's supported lifecycle.

Chargebacks must not be confused with ordinary refunds.

The initial payment integration scope has not yet established a dispute-management workflow.

## 22. Provider Settlements and Platform Fees

If Pellora collects payments on behalf of providers, additional financial capabilities may be required.

These may include:

- Platform commission.
- Provider earnings.
- Provider settlements.
- Payout scheduling.
- Settlement reconciliation.
- Tax and fee reporting.
- Provider account verification.

The commercial and technical settlement model has not been finalized.

These capabilities should be designed separately from basic customer payment collection.

## 23. Reconciliation

Payment reconciliation compares Pellora's internal records with payment gateway records.

Reconciliation helps identify:

- Missing payment updates.
- Duplicate transactions.
- Failed webhook processing.
- Refund mismatches.
- Amount discrepancies.
- Unresolved transactions.
- Gateway settlement differences.

A reconciliation workflow may use gateway reports or APIs.

Financial discrepancies should be investigated and resolved through auditable operations.

## 24. Reporting

Potential financial reports include:

- Successful payment totals.
- Failed payment attempts.
- Pending payments.
- Refund totals.
- Partial refunds.
- Payment method distribution.
- Booking revenue.
- Provider earnings, if supported.
- Platform fees, if supported.
- Reconciliation discrepancies.

Access to financial reports should be restricted according to administrative permissions.

Reports should clearly distinguish gross collections, refunds, fees, and net amounts.

## 25. Testing Scenarios

### Payment Tests

- Payment initiation creates a payment record.
- Backend calculates the correct amount.
- Client cannot modify the authoritative payment amount.
- Successful payment updates payment status.
- Failed payment is recorded correctly.
- Duplicate payment requests do not create duplicate charges.
- Invalid gateway signatures are rejected.
- Duplicate webhooks are safely ignored.
- Delayed webhook events are handled.
- Payment state remains separate from booking state.

### Refund Tests

- Eligible full refund succeeds.
- Eligible partial refund succeeds.
- Refund exceeding collected amount is rejected.
- Duplicate refund requests do not create duplicate refunds.
- Refund provider failure is handled.
- Failed refund remains available for recovery.
- Multiple partial refunds respect the original payment limit.
- Refund status updates correctly.
- Refund history is preserved.

### Security Tests

- Gateway secrets are not exposed to clients.
- Unauthorized users cannot initiate refunds.
- Customer cannot refund another customer's payment.
- Provider cannot access unrelated payment records.
- Webhook signature validation is enforced.
- Financial operations are audited.

### Reconciliation Tests

- Internal records match gateway transactions.
- Missing webhook updates are detected.
- Duplicate transactions are identified.
- Refund discrepancies are reported.
- Manual corrections preserve history.

## 26. Related Documentation

- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Business Rules](business-rules.md)
- [Payment Gateway Integration](../integrations/payment-gateway-integration.md)
- [Webhook Architecture](../integrations/webhook-architecture.md)
- [External API Security](../integrations/external-api-security.md)
- [Payment and Booking API Endpoints](../api/booking-endpoints.md)
- [Database Design Principles](../database/database-design-principles.md)
- [Database Security](../database/database-security.md)
- [Monitoring Architecture](../monitoring/monitoring-architecture.md)

---

**Document status:** Initial payments and refunds domain definition.

**Important:** Payment gateway, payment methods, payment-before-confirmation requirements, cancellation refund policy, marketplace settlement model, commission structure, taxes, and dispute-management workflow remain subject to product and business decisions.