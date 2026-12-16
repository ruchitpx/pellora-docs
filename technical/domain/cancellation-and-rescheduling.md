# Cancellation and Rescheduling

## 1. Purpose

This document defines Pellora's domain rules for cancelling and rescheduling appointments.

Customers and providers may need to change an appointment because of:

- Changes in personal schedules.
- Provider or staff unavailability.
- Unexpected circumstances.
- Incorrect booking details.
- Location changes.
- Operational issues.

Cancellation and rescheduling must be handled consistently across the Angular frontend, Flutter application, and backend API.

The backend is the authoritative source for cancellation eligibility, rescheduling rules, availability validation, and booking status changes.

## 2. Cancellation Overview

Cancellation means that an existing appointment will no longer take place.

A cancellation should:

1. Validate the booking.
2. Authenticate the requesting user.
3. Verify authorization.
4. Check cancellation eligibility.
5. Apply applicable business policies.
6. Update booking status.
7. Record cancellation history.
8. Release reserved availability.
9. Trigger relevant notifications.
10. Initiate payment or refund handling where applicable.

Cancellation must not simply delete the booking.

Historical booking information should remain available for operational and reporting purposes.

## 3. Who Can Cancel a Booking?

The following roles may have cancellation permissions.

| Role | Cancellation capability |
|---|---|
| Customer | Cancel their own eligible bookings |
| Provider | Cancel bookings associated with their business |
| Assigned staff | Only if explicitly authorized |
| Administrator | Cancel bookings within administrative permissions |
| System | Perform policy-driven cancellation when explicitly configured |

All cancellation operations must be validated by the backend.

A customer must not be able to cancel another customer's booking by changing a booking ID.

A provider must not be able to cancel bookings belonging to another provider.

## 4. Booking Status Eligibility

The initial cancellation rules are:

| Current status | Can cancel? |
|---|---|
| `requested` | Yes |
| `confirmed` | Yes, subject to policy |
| `completed` | No through ordinary cancellation |
| `cancelled` | No duplicate cancellation |
| `no_show` | No through ordinary cancellation |

Completed, cancelled, and no-show bookings are treated as terminal in the ordinary booking lifecycle.

Any administrative correction must use a separate controlled process.

## 5. Cancellation Reasons

Pellora should support structured cancellation reasons.

Possible reasons include:

### Customer-Initiated

- Change of plans.
- Incorrect appointment details.
- Unable to attend.
- Found another appointment.
- Other.

### Provider-Initiated

- Staff unavailable.
- Business unavailable.
- Service unavailable.
- Operational issue.
- Other.

### Administrative

- Duplicate booking.
- Policy violation.
- Fraud or abuse concern.
- Operational correction.
- Other.

Cancellation reasons should use controlled values where possible.

An optional explanation may be collected when appropriate.

Free-text explanations should not be exposed publicly without authorization.

## 6. Cancellation Policy

A cancellation policy determines when and under what conditions a booking can be cancelled.

Potential policy elements include:

| Policy element | Description |
|---|---|
| Cancellation deadline | Latest time cancellation is allowed under standard rules |
| Free cancellation window | Period during which cancellation has no penalty |
| Late cancellation | Cancellation after the free cancellation period |
| Cancellation fee | Applicable fee, if any |
| Refund eligibility | Whether payment is refundable |
| Provider cancellation rules | Conditions applicable to provider-initiated cancellations |
| Administrative override | Controlled exception mechanism |

The final cancellation policy has not been established.

Pellora should support configurable policy rules rather than hardcoding assumptions throughout the application.

## 7. Customer Cancellation Workflow

A typical customer cancellation workflow is:

```mermaid
flowchart TD
    A[Open Booking] --> B[Select Cancel]
    B --> C[Load Cancellation Policy]
    C --> D[Validate Booking Eligibility]
    D --> E{Cancellation Allowed?}
    E -->|No| F[Show Restriction]
    E -->|Yes| G[Collect Cancellation Reason]
    G --> H[Submit Cancellation]
    H --> I[Backend Validates Request]
    I --> J[Update Booking Transactionally]
    J --> K[Record Cancellation History]
    K --> L[Release Availability]
    L --> M[Schedule Notifications]
    M --> N[Evaluate Payment or Refund]
```

The customer should receive clear information before confirming cancellation.

Where a cancellation fee or refund adjustment applies, the expected financial outcome should be presented before submission when it can be determined.

## 8. Provider Cancellation Workflow

Providers may need to cancel bookings because of operational problems.

A provider cancellation should:

- Verify provider ownership.
- Validate the current booking status.
- Record the cancellation reason.
- Apply applicable provider cancellation rules.
- Update the booking status.
- Release reserved availability.
- Notify the customer.
- Trigger payment or refund processing where required.
- Record the responsible user.

Provider cancellation should not silently remove the customer's booking history.

Repeated provider cancellations may become relevant to operational quality reporting.

## 9. Administrative Cancellation

Administrators may need to intervene in exceptional cases.

Potential reasons include:

- Duplicate bookings.
- Fraudulent activity.
- Provider suspension.
- Platform operational incidents.
- Customer support resolutions.
- Data correction.

Administrative cancellation should require appropriate permissions.

The system should record:

- Administrator identity.
- Previous booking status.
- New booking status.
- Reason for intervention.
- Timestamp.
- Relevant support or incident reference.

Administrative privileges should not remove the requirement for audit history.

## 10. Cancellation and Availability

Cancellation changes the availability state of the assigned staff member.

The initial active booking statuses are:

- `requested`
- `confirmed`

When a booking becomes `cancelled`, its reserved appointment interval should no longer block future bookings.

The release operation must be consistent with PostgreSQL booking constraints.

### 10.1 Concurrent Booking Requests

Consider two customers attempting to book the same staff member and time.

If one booking is cancelled while another request is being created, the backend must preserve consistency.

Availability must be recalculated or revalidated within the booking transaction.

Cached availability must never be treated as the final authority.

## 11. Cancellation and Payments

Booking cancellation and payment processing are separate domain operations.

A cancelled booking does not automatically mean that a refund has been completed.

Possible outcomes include:

- No payment was collected.
- Full refund is required.
- Partial refund is required.
- Cancellation fee applies.
- Refund is not permitted under the applicable policy.
- Payment outcome requires manual review.

The payment domain must record the actual financial outcome independently.

### 11.1 Refund Processing

Where refunds are supported:

1. Determine refund eligibility.
2. Calculate the applicable refund amount.
3. Create a refund operation.
4. Submit the refund through the payment integration.
5. Track the provider's response.
6. Update refund status.
7. Notify the customer.

Refund operations must be idempotent.

A network timeout must not cause duplicate refunds.

### 11.2 Cancellation Fee

If cancellation fees are introduced, the system should preserve:

- Original booking price.
- Applicable cancellation policy.
- Fee calculation.
- Refund amount.
- Final financial outcome.

The calculation should be performed by the backend.

## 12. Rescheduling Overview

Rescheduling means changing an existing appointment's scheduled date or time.

Depending on the business policy, rescheduling may also involve changes to:

- Assigned staff.
- Provider location.
- Customer address.
- Event venue.
- Appointment duration.
- Service.

Not every modification should be treated as a simple time change.

Changes that affect service eligibility or pricing must undergo additional validation.

## 13. Rescheduling Eligibility

A booking may be rescheduled only when:

- It is in an eligible status.
- The requesting user has permission.
- The applicable rescheduling policy permits the change.
- The new appointment time is valid.
- The provider remains eligible.
- The selected service remains available.
- Staff assignment is valid.
- Location requirements are satisfied.
- Pricing and payment implications are handled.

The initial lifecycle model should generally allow rescheduling of requested or confirmed bookings, subject to finalized policy.

Completed, cancelled, and no-show bookings should not be rescheduled through ordinary operations.

## 14. Rescheduling Workflow

A typical rescheduling workflow is:

```mermaid
flowchart TD
    A[Open Existing Booking] --> B[Select Reschedule]
    B --> C[Validate Rescheduling Eligibility]
    C --> D[Choose New Date and Time]
    D --> E[Check Availability]
    E --> F{Slot Available?}
    F -->|No| G[Show Alternative Slots]
    G --> D
    F -->|Yes| H[Review Changes]
    H --> I[Submit Reschedule]
    I --> J[Revalidate in Backend]
    J --> K[Update Booking Transactionally]
    K --> L[Record Booking History]
    L --> M[Update Availability]
    M --> N[Schedule Notifications]
```

The backend must revalidate the selected slot at submission time.

A slot displayed by the frontend may have been booked by another customer before the rescheduling request is submitted.

## 15. Rescheduling Strategies

There are two primary implementation approaches.

### 15.1 Update Existing Booking

The existing booking is modified while retaining its identity.

Advantages:

- Simple customer experience.
- One booking record.
- Existing references remain stable.
- Easier booking history navigation.

Requirements:

- Preserve original appointment details in history.
- Record old and new appointment times.
- Revalidate availability.
- Apply pricing adjustments where necessary.
- Ensure the update is atomic.

### 15.2 Cancel and Create Replacement

The original booking is cancelled and a new booking is created.

Advantages:

- Clear separation between original and replacement appointment.
- Each appointment has its own lifecycle.
- Easier representation of certain operational workflows.

Requirements:

- Preserve the relationship between original and replacement bookings.
- Avoid releasing the original slot before the replacement is safely secured.
- Prevent duplicate reservations.
- Handle payment and refund implications.
- Notify participants appropriately.

### 15.3 Initial Recommendation

For ordinary date and time changes, updating the existing booking with a complete history record is a reasonable initial approach.

For substantial changes that create a different service arrangement, a replacement booking may be more appropriate.

The final implementation strategy is not yet finalized.

## 16. Atomic Rescheduling

Rescheduling must avoid leaving a booking in an inconsistent state.

For example, the system must not:

1. Release the original appointment.
2. Fail to reserve the new appointment.
3. Leave the customer without a valid booking.

The operation should validate the new slot and update the booking within a database transaction.

PostgreSQL constraints should protect against overlapping active bookings.

Where a transaction cannot safely complete, the original booking should remain valid.

## 17. Rescheduling Limits and Fees

Potential policy rules include:

- Maximum number of reschedules.
- Minimum notice before appointment time.
- Free rescheduling period.
- Late rescheduling fee.
- Provider approval requirement.
- Restrictions after payment.
- Restrictions for event bookings.

These rules are not finalized.

They should be configurable according to service, provider, or platform policy where required.

## 18. Pricing Changes During Rescheduling

Rescheduling may change the total booking amount.

Examples:

- A different service duration is selected.
- The provider changes the service price.
- A different staff member has a different pricing rule.
- A home visit requires a different travel fee.
- A different location is selected.

The backend must calculate the new amount.

The system should clearly distinguish:

- Original booking amount.
- New calculated amount.
- Additional amount payable.
- Refund or credit amount, if applicable.

Historical pricing must remain available for audit and support purposes.

## 19. Booking History

Cancellation and rescheduling should generate history records.

A history record may include:

| Field | Description |
|---|---|
| History ID | Unique history identifier |
| Booking ID | Associated booking |
| Action | Cancellation or rescheduling |
| Previous status | Status before the operation |
| New status | Status after the operation |
| Previous start time | Original appointment time |
| New start time | Updated appointment time |
| Previous location | Original location, where applicable |
| New location | Updated location, where applicable |
| Changed by | User or system actor |
| Reason | Optional explanation |
| Created at | Event timestamp |

History records should be append-oriented.

The current booking record represents the latest state, while history records preserve previous states.

## 20. Notifications

Cancellation and rescheduling may trigger notifications.

| Event | Customer | Provider |
|---|---|---|
| Customer cancels | Confirmation | Cancellation update |
| Provider cancels | Cancellation update | Confirmation |
| Administrator cancels | Update where applicable | Update where applicable |
| Booking rescheduled | Updated appointment details | Updated appointment details |

Notifications may use:

- In-app notifications.
- Email.
- Push notifications through FCM.

WhatsApp initially supports user-initiated click-to-chat.

Notification delivery failures must not reverse a completed cancellation or rescheduling transaction.

## 21. Idempotency and Concurrency

Cancellation and rescheduling endpoints must handle duplicate and concurrent requests safely.

Examples:

- Customer submits cancellation twice.
- Mobile application retries after a timeout.
- Provider cancels while customer attempts to reschedule.
- Two users select different replacement slots simultaneously.

The backend should use:

- Transactional updates.
- Current-status validation.
- Row-level locking where appropriate.
- Idempotency keys for supported operations.
- Database constraints.
- Explicit conflict responses.

A stale request must not overwrite a newer booking state.

## 22. Error Handling

| Scenario | Expected behavior |
|---|---|
| Booking does not exist | Return not found |
| User does not own booking | Deny access |
| Booking already cancelled | Return current state or conflict |
| Booking completed | Reject ordinary cancellation |
| Cancellation deadline passed | Apply configured policy |
| New slot unavailable | Return availability conflict |
| Booking no longer eligible for rescheduling | Reject request |
| Provider becomes inactive | Apply operational policy |
| Refund provider unavailable | Preserve refund operation for retry or review |
| Duplicate cancellation request | Avoid duplicate side effects |
| Concurrent rescheduling | Accept only a valid transition |
| Notification delivery fails | Preserve booking operation |

Error messages should explain the issue without exposing internal implementation details.

## 23. Testing Scenarios

### Cancellation Tests

- Customer cancels own requested booking.
- Customer cancels own confirmed booking.
- Customer cannot cancel another customer's booking.
- Provider cancels a booking within their business.
- Provider cannot cancel another provider's booking.
- Unauthorized staff cancellation is rejected.
- Completed booking cannot be ordinarily cancelled.
- Duplicate cancellation does not create duplicate effects.
- Cancelled booking releases availability.
- Cancellation history is recorded.
- Cancellation notification is scheduled.
- Refund processing is independent of booking status.

### Rescheduling Tests

- Customer reschedules an eligible booking.
- Provider reschedules an eligible booking.
- Unauthorized user cannot reschedule.
- New slot must be available.
- New slot is revalidated during submission.
- Original slot remains protected if rescheduling fails.
- Successful rescheduling updates availability.
- Previous appointment details remain in history.
- Location changes trigger eligibility validation.
- Pricing changes are recalculated.
- Concurrent rescheduling requests are handled safely.
- Duplicate requests do not create duplicate operations.

## 24. Related Documentation

- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Payments and Refunds](payments-and-refunds.md)
- [Notifications Domain](notifications-domain.md)
- [Business Rules](business-rules.md)
- [Booking Endpoints](../api/booking-endpoints.md)
- [Booking Data Model](../database/booking-data-model.md)
- [Constraints and Integrity](../database/constraints-and-integrity.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)

---

**Document status:** Initial cancellation and rescheduling definition.

**Important:** Cancellation deadlines, refund calculations, rescheduling limits, provider approval requirements, and final rescheduling implementation strategy remain product decisions. These policies must be finalized before they are enforced in production.