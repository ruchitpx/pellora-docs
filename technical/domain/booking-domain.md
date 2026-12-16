# Booking Domain

## 1. Purpose

This document defines the booking domain within Pellora.

A booking represents a customer's request or confirmed appointment for a service offered by a provider.

It connects customers, providers, services, staff members, availability, appointment locations, pricing, and notifications.

The booking domain is central to Pellora because it coordinates the complete appointment process between customers and service providers.

This document covers:

- Booking concepts and ownership.
- Booking information and relationships.
- Booking creation.
- Booking status.
- Appointment scheduling.
- Pricing and duration snapshots.
- Booking locations.
- Booking validation.
- Booking modifications.
- Booking history.
- Booking conflict prevention.
- Domain events and testing.

## 2. Booking Overview

A customer creates a booking by selecting an eligible service and requesting an appointment.

A booking typically includes:

- Customer.
- Provider.
- Service.
- Optional or assigned staff member.
- Appointment date and time.
- Expected duration.
- Price snapshot.
- Booking location.
- Booking status.

A booking may initially be a request that requires provider confirmation, depending on the finalized booking policy.

```mermaid id="q8p6wd"
flowchart TD
    A["Customer"] --> B["Select Service"]
    B --> C["Select Provider"]
    C --> D["Select Date and Time"]
    D --> E["Select Booking Location"]
    E --> F["Submit Booking"]
    F --> G["Backend Validation"]
    G --> H["Create Booking"]
    H --> I["Booking Lifecycle"]
    I --> J["Notifications"]
```

## 3. Booking Participants

A booking connects multiple domain entities.

### 3.1 Customer

The customer requests and receives the service.

Customer responsibilities may include:

- Selecting a service.
- Selecting a provider.
- Selecting an appointment time.
- Providing required booking information.
- Choosing a supported booking location.
- Reviewing booking details.
- Cancelling or requesting changes according to policy.
- Attending the appointment.

### 3.2 Provider

The provider offers the service and manages appointment operations.

Provider responsibilities may include:

- Managing service offerings.
- Managing availability.
- Reviewing booking requests.
- Confirming eligible bookings.
- Completing appointments.
- Recording no-shows.
- Cancelling appointments according to policy.
- Communicating with customers.

### 3.3 Staff Member

A staff member may be assigned to perform the service.

Staff assignment may happen:

- During booking creation.
- Automatically through backend allocation.
- During provider confirmation.

The final assignment strategy depends on the product workflow.

A staff member must belong to the selected provider and be eligible to perform the service.

## 4. Booking Information

A booking may contain the following information:

| Field | Description |
|---|---|
| Booking ID | Unique booking identifier |
| Customer ID | Customer who requested the appointment |
| Provider ID | Provider offering the service |
| Service ID | Selected service |
| Staff ID | Assigned staff member, when applicable |
| Start time | Appointment start timestamp |
| End time | Appointment end timestamp |
| Status | Current booking status |
| Location type | Appointment location category |
| Location details | Address or provider location reference |
| Price snapshot | Agreed pricing information |
| Duration snapshot | Service duration used |
| Customer notes | Optional customer instructions |
| Provider notes | Internal provider notes, if supported |
| Created at | Booking creation timestamp |
| Updated at | Last modification timestamp |

The final database structure may contain additional fields or separate related records.

## 5. Booking Relationships

A booking connects the major entities of Pellora.

```mermaid id="v38m1h"
erDiagram
    CUSTOMER ||--o{ BOOKING : creates
    PROVIDER ||--o{ BOOKING : receives
    SERVICE ||--o{ BOOKING : selected_for
    STAFF ||--o{ BOOKING : performs
    BOOKING ||--o{ BOOKING_HISTORY : records
    BOOKING ||--o{ NOTIFICATION : generates

    CUSTOMER {
        uuid id
        string name
    }

    PROVIDER {
        uuid id
        string name
    }

    SERVICE {
        uuid id
        string name
    }

    STAFF {
        uuid id
        string name
    }

    BOOKING {
        uuid id
        uuid customer_id
        uuid provider_id
        uuid service_id
        uuid staff_id
        datetime start_time
        datetime end_time
        string status
    }

    BOOKING_HISTORY {
        uuid id
        uuid booking_id
        string previous_status
        string new_status
    }

    NOTIFICATION {
        uuid id
        uuid booking_id
        string type
    }
```

The diagram is conceptual and does not represent the finalized physical database schema.

## 6. Booking Creation

Booking creation begins when a customer selects a service and requests an appointment.

### 6.1 Customer Booking Workflow

A typical workflow is:

1. Customer authenticates.
2. Customer browses available services.
3. Customer selects a service.
4. Customer selects a provider.
5. Customer selects an appointment date.
6. Pellora retrieves available time slots.
7. Customer selects an available time.
8. Customer selects or confirms the booking location.
9. Customer provides any required additional information.
10. Customer reviews the booking summary.
11. Customer submits the booking request.
12. Backend validates all booking details.
13. Backend revalidates availability.
14. Backend calculates authoritative price and duration.
15. Backend creates the booking transactionally.
16. Backend records the initial booking status.
17. Relevant notifications are scheduled.

The exact screen order may differ between Angular and Flutter applications.

### 6.2 Backend Validation

The backend must not trust booking information simply because it was submitted by an authenticated customer.

It must validate:

- Customer identity.
- Provider eligibility.
- Service ownership.
- Service status.
- Staff eligibility.
- Booking location.
- Appointment start time.
- Service duration.
- Price.
- Booking window restrictions.
- Availability.
- Existing booking conflicts.
- Applicable business policies.

## 7. Booking Status

Pellora uses the following booking statuses:

| Status | Description |
|---|---|
| `requested` | Booking request has been submitted |
| `confirmed` | Provider or authorized workflow has confirmed the appointment |
| `completed` | Appointment has been completed |
| `cancelled` | Appointment has been cancelled |
| `no_show` | Customer did not attend according to the applicable policy |

These statuses represent the initial booking lifecycle model.

### 7.1 Requested

A booking is requested when the customer submits an appointment request.

The provider may need to review and confirm it.

Whether a requested booking immediately reserves staff capacity must be enforced consistently. The initial scheduling model treats `requested` and `confirmed` bookings as blocking active intervals.

### 7.2 Confirmed

A booking becomes confirmed when the provider or authorized booking workflow accepts the appointment.

The customer should receive an appropriate confirmation notification.

### 7.3 Completed

A booking becomes completed after the service has been performed.

Only authorized users or system workflows should be allowed to mark bookings completed.

### 7.4 Cancelled

A booking becomes cancelled when an authorized party cancels it according to the applicable cancellation policy.

Cancelled bookings should no longer block staff availability.

### 7.5 No Show

A booking becomes a no-show when the customer does not attend according to the defined attendance policy.

No-show handling may affect reporting, customer history, or future business policies.

## 8. Booking Status Transitions

The booking lifecycle should enforce valid transitions.

A possible transition model is:

```mermaid id="gk6d3w"
stateDiagram-v2
    [*] --> Requested
    Requested --> Confirmed
    Requested --> Cancelled
    Confirmed --> Completed
    Confirmed --> Cancelled
    Confirmed --> NoShow
```

The following transitions should generally be prohibited without a dedicated correction workflow:

- `completed` to `confirmed`.
- `cancelled` to `confirmed`.
- `no_show` to `confirmed`.
- `completed` to `cancelled`.

The backend must enforce transition permissions and rules.

## 9. Booking Locations

Pellora supports three booking location types:

| Value | Description |
|---|---|
| `at_provider` | Customer visits provider premises |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Provider visits an event venue |

### 9.1 At Provider

The customer visits the provider's registered service location.

The booking may reference a provider location record.

### 9.2 At Customer Home

The provider visits the customer's requested address.

The booking should retain the address information applicable to the appointment.

Private customer address information must be accessible only to authorized parties.

### 9.3 At Event Venue

The provider performs the service at an event venue.

The booking may require:

- Venue name.
- Venue address.
- Contact information.
- Event instructions.
- Additional scheduling details.

The exact fields depend on product requirements.

## 10. Booking Price Snapshot

A booking must preserve the price agreed at the relevant booking stage.

Service prices may change after a booking is created.

The booking should therefore maintain a historical pricing snapshot.

Potential snapshot information includes:

- Service price.
- Currency.
- Discount.
- Additional charges.
- Tax, if applicable.
- Final amount.

For example:

```json id="y3r8w4"
{
  "base_amount": "1200.00",
  "discount_amount": "100.00",
  "additional_charges": "0.00",
  "tax_amount": "0.00",
  "total_amount": "1100.00",
  "currency": "INR"
}
```

This is an illustrative structure.

Changes to the service's current price must not silently alter an existing booking.

## 11. Booking Duration Snapshot

The booking should preserve the duration used when its appointment interval was calculated.

For example:

```text id="b1a0j7"
Service duration at booking time: 60 minutes

Booking start: 10:00
Booking end:   11:00
```

If the provider later changes the service duration to 75 minutes, the existing booking should retain its original appointment interval unless an explicit rescheduling or modification process is completed.

## 12. Booking Scheduling

Bookings reserve time in provider or staff schedules.

The backend must validate availability during creation and modification.

### 12.1 Appointment Interval

Booking intervals should use:

```text id="x1v7cq"
[start_time, end_time)
```

This allows adjacent appointments without treating them as overlapping.

Example:

```text id="0m9z4x"
Booking A: 10:00–11:00
Booking B: 11:00–12:00
```

These appointments are adjacent and do not conflict.

### 12.2 Conflict Prevention

The backend must prevent overlapping active bookings for the same staff member.

PostgreSQL should enforce this requirement through an exclusion constraint using `btree_gist`.

Application-level checks should be combined with database-level protection to handle concurrent booking requests safely.

### 12.3 Booking Without Assigned Staff

If bookings can be created before staff assignment, Pellora must define how provider-level capacity is reserved.

An unassigned booking must not bypass scheduling constraints.

## 13. Booking Modification

A booking may require changes after creation.

Potential modifications include:

- Appointment date.
- Appointment time.
- Staff assignment.
- Location details.
- Additional customer instructions.

Modifications must be authorized and validated.

A booking update should not bypass availability checks.

### 13.1 Rescheduling

Rescheduling should be handled as an explicit operation.

The backend should:

1. Verify the requesting user's permissions.
2. Validate the current booking status.
3. Validate the proposed new time.
4. Recalculate the relevant interval.
5. Check provider and staff availability.
6. Apply conflict prevention transactionally.
7. Update the booking.
8. Preserve appropriate modification history.
9. Notify affected participants.

The detailed rescheduling policy is covered in the cancellation and rescheduling document.

## 14. Booking Cancellation

Bookings may be cancelled by authorized customers, providers, or administrators according to policy.

Cancellation should:

- Validate the current booking status.
- Validate the user's permissions.
- Apply the relevant cancellation rules.
- Record the cancellation.
- Release the reserved staff interval.
- Preserve historical booking details.
- Trigger relevant notifications.

Cancellation fees and refund rules are separate business decisions.

## 15. Booking History and Audit Trail

Pellora should maintain an appropriate record of important booking changes.

Potential history information includes:

- Previous status.
- New status.
- Changed by.
- Change timestamp.
- Change reason.
- Previous appointment time.
- New appointment time.
- Relevant pricing adjustments.

A history record helps support:

- Customer inquiries.
- Provider operations.
- Dispute investigation.
- Booking reporting.
- Operational audits.

Ordinary users should not be able to modify historical audit records.

## 16. Booking Notifications

Booking actions may trigger notifications.

Examples include:

| Event | Possible recipient |
|---|---|
| Booking requested | Provider |
| Booking confirmed | Customer |
| Booking cancelled | Affected participants |
| Booking rescheduled | Affected participants |
| Appointment reminder | Customer and/or provider |
| Booking completed | Customer |
| Booking marked no-show | Relevant parties |

Notifications may use:

- In-app notifications.
- Email.
- Push notifications through FCM.

WhatsApp initially supports click-to-chat rather than automatic message delivery.

Notification delivery should be handled separately from the booking transaction so temporary provider failures do not corrupt booking state.

## 17. Booking Data Integrity

Important booking integrity requirements include:

- Every booking references a valid customer.
- Every booking references a valid provider.
- The service belongs to the selected provider.
- The assigned staff member belongs to the provider.
- The assigned staff member is eligible for the service.
- Appointment end time is after start time.
- Booking status uses a recognized value.
- Location type uses a recognized value.
- Pricing snapshot is valid.
- Duration snapshot is positive.
- Historical information remains consistent.
- Active staff booking conflicts are prevented.

Database constraints and backend domain validation should work together.

## 18. Booking Domain Events

Potential booking-related events include:

| Event | Description |
|---|---|
| `booking.requested` | Customer submitted booking |
| `booking.confirmed` | Booking confirmed |
| `booking.cancelled` | Booking cancelled |
| `booking.completed` | Appointment completed |
| `booking.no_show` | Customer did not attend |
| `booking.rescheduled` | Appointment time changed |
| `booking.staff_assigned` | Staff member assigned |
| `booking.location_updated` | Booking location changed |
| `booking.price_adjusted` | Authorized pricing adjustment |

These event names are illustrative.

Events may be used for notifications, audit history, reporting, and integration workflows.

## 19. Booking Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Customer creates valid booking | Booking created |
| Unauthenticated user creates booking | Authentication required |
| Customer selects inactive service | Booking rejected |
| Customer selects another provider's service | Booking rejected |
| Customer selects unsupported location | Booking rejected |
| Customer submits manipulated price | Backend calculates authoritative price |
| Customer requests unavailable time | Booking rejected |
| Two customers request same staff and time | Conflict prevented |
| Adjacent appointments are requested | Both may be accepted |
| Provider confirms requested booking | Status updated |
| Unauthorized customer modifies another booking | Access denied |
| Provider cancels booking | Status updated according to policy |
| Cancelled booking releases staff time | Availability recalculated |
| Completed booking is cancelled | Transition rejected unless correction workflow exists |
| Service price changes after booking | Historical amount preserved |
| Service duration changes after booking | Historical duration preserved |
| Booking is rescheduled | Availability revalidated |
| Booking notification provider fails | Booking remains consistent |

Concurrency tests should use PostgreSQL to verify database-level conflict prevention.

## 20. Related Documentation

- [Domain Overview](domain-overview.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Provider Onboarding](provider-onboarding.md)
- [Staff Management](staff-management.md)
- [Service Catalog](service-catalog.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Notifications Domain](notifications-domain.md)
- [Payments and Refunds](payments-and-refunds.md)
- [Business Rules](business-rules.md)
- [Booking Endpoints](../api/booking-endpoints.md)
- [Booking Data Model](../database/booking-data-model.md)
- [Constraints and Integrity](../database/constraints-and-integrity.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)

---

**Document status:** Initial booking domain definition.

**Important:** This document defines the core booking entity and its relationships. Exact confirmation policies, cancellation rules, payment requirements, staff assignment strategy, and booking modification permissions must be finalized as separate business decisions.