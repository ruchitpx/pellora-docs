# Booking Lifecycle

## 1. Purpose

This document defines the lifecycle of a booking within Pellora.

A booking moves through a controlled set of states, from the initial customer request to completion, cancellation, or no-show.

The lifecycle ensures that customers and providers have a consistent understanding of appointment progress.

It also defines how booking transitions affect:

- Availability.
- Staff schedules.
- Notifications.
- Booking history.
- Customer and provider operations.
- Payments and refunds, when supported.

## 2. Booking Lifecycle Overview

Pellora uses the following primary booking statuses:

| Status | Description |
|---|---|
| `requested` | Customer has submitted a booking request |
| `confirmed` | Booking has been accepted |
| `completed` | Appointment has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend according to the applicable policy |

These statuses form the initial booking lifecycle model.

```mermaid id="v2b6mq"
stateDiagram-v2
    [*] --> Requested
    Requested --> Confirmed
    Requested --> Cancelled
    Confirmed --> Completed
    Confirmed --> Cancelled
    Confirmed --> NoShow
```

A booking should not transition arbitrarily between statuses.

The backend must validate every transition.

## 3. Requested

The `requested` status indicates that a customer has submitted an appointment request.

The request has been recorded, but provider acceptance may still be required.

### 3.1 Entry Conditions

A booking may enter the requested state when:

- Customer is authenticated.
- Provider is eligible.
- Service is active.
- Requested location is supported.
- Appointment time is valid.
- Availability has been validated.
- Required booking information has been provided.

### 3.2 Availability Reservation

The initial scheduling model treats requested bookings as active reservations.

This prevents multiple customers from requesting the same staff member and time simultaneously while waiting for provider confirmation.

If Pellora later supports non-blocking booking requests, its capacity and conflict model must be revised explicitly.

### 3.3 Provider Actions

A provider may:

- Review booking details.
- Confirm the request.
- Cancel the request according to policy.

A provider should not confirm a request that violates availability or service eligibility rules.

### 3.4 Customer Actions

A customer may:

- View booking details.
- View request status.
- Cancel the request according to the applicable policy.

A customer should not be able to confirm their own request on behalf of the provider when provider acceptance is required.

## 4. Confirmed

The `confirmed` status indicates that the booking has been accepted.

The appointment is expected to take place at the agreed date, time, and location.

### 4.1 Entry Conditions

A booking may become confirmed when:

- It is currently requested.
- The confirming user is authorized.
- Provider and service remain eligible.
- Staff assignment is valid, if applicable.
- Appointment details remain valid.
- Required business rules are satisfied.

If confirmation requires payment, payment eligibility must also be validated according to the finalized payment policy.

### 4.2 Confirmation Actions

When a booking is confirmed, the system should:

1. Update the booking status.
2. Record the transition.
3. Preserve booking details.
4. Ensure the appointment interval remains reserved.
5. Trigger customer notification.
6. Trigger any required provider-side operational actions.

Notifications should be processed independently so an external delivery failure does not reverse a valid confirmation.

### 4.3 Customer Visibility

Customers should be able to see:

- Confirmed status.
- Service details.
- Provider information.
- Appointment date and time.
- Location information.
- Agreed pricing details.
- Applicable booking instructions.

Sensitive internal provider information must not be exposed.

## 5. Completed

The `completed` status indicates that the appointment has been performed.

### 5.1 Entry Conditions

A booking may become completed when:

- It is currently confirmed.
- The appointment has taken place.
- The user or system workflow is authorized to complete it.
- Any required operational checks are satisfied.

The exact completion permissions should be defined by the provider and staff role model.

### 5.2 Completion Actions

When a booking is completed, the system should:

- Update the booking status.
- Record the completion timestamp.
- Record who completed the booking.
- Preserve booking and pricing history.
- Trigger any applicable notification.
- Make the booking available for eligible review workflows.
- Update relevant reporting data.

### 5.3 Completion Restrictions

Completed bookings should generally be treated as terminal.

They should not be reopened through ordinary status update operations.

If an administrative correction is required, it should use a controlled, auditable process.

## 6. Cancelled

The `cancelled` status indicates that the appointment will not take place.

Cancellation may be initiated by an authorized customer, provider, or administrator.

### 6.1 Cancellation Reasons

Potential reasons include:

- Customer requested cancellation.
- Provider unavailable.
- Staff unavailable.
- Service no longer offered.
- Operational issue.
- Duplicate booking.
- Administrative intervention.

Cancellation reasons should be represented using controlled values where useful, with optional explanatory text.

### 6.2 Cancellation Actions

When a booking is cancelled, the system should:

1. Verify the current status.
2. Verify the requesting user's permissions.
3. Apply cancellation policy.
4. Record cancellation details.
5. Update the booking status.
6. Release the reserved staff interval.
7. Preserve historical booking information.
8. Trigger relevant notifications.
9. Initiate applicable payment or refund workflows, if supported.

### 6.3 Cancellation Restrictions

The backend should prevent invalid cancellation transitions.

For example, a completed booking should not be cancelled through the ordinary cancellation endpoint.

Administrative correction must be separate from normal cancellation.

## 7. No Show

The `no_show` status indicates that the customer did not attend the appointment according to the applicable attendance policy.

### 7.1 Entry Conditions

A booking may become no-show when:

- It is currently confirmed.
- The appointment attendance window has passed.
- The customer did not attend.
- An authorized user or system workflow records the outcome.

The exact attendance window and evidence requirements must be defined by product policy.

### 7.2 No-Show Actions

When a booking is marked no-show, the system should:

- Update the status.
- Record the timestamp.
- Record who marked it.
- Store an optional reason or note.
- Preserve booking history.
- Update relevant reporting.
- Trigger notifications if required.

### 7.3 No-Show Restrictions

A no-show booking should generally be treated as terminal.

It should not be reopened through ordinary status transitions.

Any correction should be authorized and auditable.

## 8. Transition Rules

The initial transition matrix is:

| Current status | Target status | Allowed |
|---|---|---|
| New | `requested` | Yes |
| `requested` | `confirmed` | Yes |
| `requested` | `cancelled` | Yes |
| `confirmed` | `completed` | Yes |
| `confirmed` | `cancelled` | Yes |
| `confirmed` | `no_show` | Yes |
| `completed` | `confirmed` | No |
| `completed` | `cancelled` | No |
| `cancelled` | `confirmed` | No |
| `no_show` | `confirmed` | No |
| `cancelled` | `completed` | No |
| `no_show` | `completed` | No |

This matrix represents the initial domain model. Any additional transitions require explicit business rules.

## 9. Transition Permissions

Different user roles may perform different transitions.

An illustrative permission matrix:

| Action | Customer | Provider | Assigned staff | Administrator |
|---|---|---|---|---|
| Create booking | Yes | According to policy | According to policy | Yes |
| View own booking | Yes | Yes, within provider scope | If authorized | Yes |
| Confirm booking | No | Yes | If authorized | Yes |
| Cancel booking | Yes, subject to policy | Yes, subject to policy | If authorized | Yes |
| Complete booking | No | Yes | If authorized | Yes |
| Mark no-show | No | Yes | If authorized | Yes |

The final permission matrix must align with Pellora's authentication and authorization model.

Authorization must be enforced by the backend, not only by frontend controls.

## 10. Booking Transition Processing

A status transition should be performed through a controlled backend operation.

Conceptually:

```text
Transition Booking
    |
    v
Load Booking
    |
    v
Authenticate User
    |
    v
Validate Object Access
    |
    v
Validate Current Status
    |
    v
Validate Target Transition
    |
    v
Validate Business Conditions
    |
    v
Update Booking Transactionally
    |
    v
Write Booking History
    |
    v
Schedule Notifications
    |
    v
Return Updated Booking
```

The backend should avoid allowing arbitrary status assignment through generic update operations.

## 11. Transactional Consistency

Booking status changes may affect several related operations.

Examples:

- Releasing staff availability.
- Updating booking history.
- Creating payment or refund records.
- Scheduling notifications.
- Updating reporting information.

Operations that must remain consistent should be handled transactionally.

External integrations should generally be triggered after the database transaction commits, using a reliable asynchronous processing approach where appropriate.

A notification delivery failure must not leave the booking in an inconsistent status.

## 12. Booking History

Every important lifecycle transition should be recorded.

A booking history record may contain:

| Field | Description |
|---|---|
| History ID | Unique record identifier |
| Booking ID | Related booking |
| Previous status | Status before transition |
| New status | Status after transition |
| Changed by | User or system actor |
| Changed at | Transition timestamp |
| Reason | Optional reason |
| Metadata | Additional controlled information |

History should be append-oriented.

Ordinary users must not be able to rewrite or delete historical transition records.

Sensitive information should not be unnecessarily copied into history metadata.

## 13. Availability Impact

Booking status affects staff availability.

The initial active booking statuses are:

- `requested`
- `confirmed`

These statuses generally block the assigned staff member's appointment interval.

The following statuses release the interval:

- `completed`
- `cancelled`
- `no_show`

This behavior must be consistent in both application logic and PostgreSQL constraints.

### 13.1 Cancellation

When a booking becomes cancelled, its interval should no longer block future bookings.

### 13.2 Completion

A completed appointment is historical and should not block future availability.

### 13.3 No Show

A no-show appointment is also historical and should not block future availability after the appointment interval has passed.

## 14. Payment and Refund Implications

Booking lifecycle and payment lifecycle are related but separate domains.

For example:

- A booking may be confirmed before payment, depending on policy.
- A booking may require successful payment before confirmation.
- A cancelled booking may require a refund.
- A no-show booking may be subject to a different refund policy.

The booking status must not be used as a substitute for payment status.

Payment records should maintain their own lifecycle.

Refund decisions should follow explicit payment and cancellation policies.

See [Payments and Refunds](payments-and-refunds.md) for the payment domain.

## 15. Notification Triggers

Lifecycle transitions may trigger notifications.

| Transition | Possible notification |
|---|---|
| Booking created | Provider receives request |
| Requested → Confirmed | Customer receives confirmation |
| Requested → Cancelled | Customer and provider receive cancellation update |
| Confirmed → Cancelled | Affected participants are notified |
| Confirmed → Completed | Customer receives completion update |
| Confirmed → No Show | Relevant participants receive update |

Notification channels may include:

- In-app notifications.
- Email.
- Push notifications through FCM.

WhatsApp initially supports user-initiated click-to-chat rather than automatic delivery.

Notification content should avoid exposing unnecessary personal or sensitive information.

## 16. Time-Based Lifecycle Operations

Some lifecycle operations depend on appointment time.

Examples include:

- Sending reminders.
- Identifying overdue appointments.
- Determining whether no-show processing is permitted.
- Preventing confirmation after a configured cutoff.

Scheduled tasks may support these operations.

Automated status transitions should be introduced only after their rules are clearly defined.

A system must not automatically mark a customer as no-show solely because a scheduled job runs late or an appointment time has passed without considering the applicable policy.

## 17. Idempotency and Concurrent Transitions

Booking lifecycle operations may be submitted more than once.

Examples include:

- A provider double-clicks Confirm.
- A mobile client retries after a network timeout.
- Two authorized users attempt to cancel simultaneously.
- A background task processes an event more than once.

The backend should ensure lifecycle operations are safe against duplicate processing.

Potential protections include:

- Database transactions.
- Row-level locking where appropriate.
- Conditional state updates.
- Idempotency keys for supported operations.
- Unique event-processing records.
- Explicit transition validation.

Only one valid transition should win when conflicting operations happen concurrently.

## 18. Domain Events

Potential lifecycle events include:

| Event | Description |
|---|---|
| `booking.requested` | Booking created in requested state |
| `booking.confirmed` | Booking accepted |
| `booking.cancelled` | Booking cancelled |
| `booking.completed` | Appointment completed |
| `booking.no_show` | Appointment marked no-show |
| `booking.rescheduled` | Appointment time changed |

Events should be generated only after the relevant database state is committed.

A transactional outbox may be appropriate if reliable event delivery becomes necessary.

## 19. Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Customer creates booking | Initial status is requested |
| Provider confirms requested booking | Status becomes confirmed |
| Customer attempts to confirm own request | Permission denied |
| Provider cancels requested booking | Status becomes cancelled |
| Provider completes confirmed booking | Status becomes completed |
| Provider marks confirmed booking no-show | Status becomes no-show |
| Completed booking is cancelled | Transition rejected |
| Cancelled booking is confirmed | Transition rejected |
| No-show booking is completed | Transition rejected |
| Unauthorized user changes status | Access denied |
| Customer cancels another customer's booking | Access denied |
| Duplicate confirmation request | No duplicate side effects |
| Two users perform conflicting transitions | Only a valid transition succeeds |
| Cancelled booking releases availability | Interval becomes available |
| Confirmation notification fails | Booking remains confirmed |
| Status changes | History record created |
| External event is processed twice | Duplicate effects prevented |

## 20. Related Documentation

- [Domain Overview](domain-overview.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Staff Management](staff-management.md)
- [Booking Domain](booking-domain.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Locations](booking-locations.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Notifications Domain](notifications-domain.md)
- [Payments and Refunds](payments-and-refunds.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Business Rules](business-rules.md)
- [Booking Endpoints](../api/booking-endpoints.md)
- [Booking Data Model](../database/booking-data-model.md)
- [Constraints and Integrity](../database/constraints-and-integrity.md)
- [Notifications System](../backend/notifications-system.md)

---

**Document status:** Initial booking lifecycle definition.

**Important:** The five booking statuses form the initial lifecycle model. Confirmation permissions, cancellation cutoffs, no-show rules, payment dependencies, and automated transitions require explicit product decisions before implementation.