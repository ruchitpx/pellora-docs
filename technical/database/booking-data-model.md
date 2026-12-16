# Booking Data Model

## 1. Purpose

This document defines the database design for Pellora's booking domain.

The booking system connects customers with beauty, grooming, and wellness providers. A booking records the selected service, provider, optional staff assignment, appointment time, service location, pricing, and booking lifecycle.

The booking data model must support:

- Customer booking requests.
- Provider booking management.
- Staff assignment.
- Provider service selection.
- Availability validation.
- Booking confirmation and cancellation.
- Completion and no-show tracking.
- Historical booking information.
- Concurrent booking protection.
- Notifications and audit history.

PostgreSQL is the primary database, and Django ORM manages database access.

## 2. Booking design principles

Follow these principles:

1. The backend is the source of truth for booking operations.
2. Every booking must reference a valid customer and provider.
3. The selected service must belong to the selected provider.
4. Staff assignment must be consistent with provider ownership.
5. Booking times must be timezone-aware.
6. Store timestamps in UTC.
7. Preserve the agreed service and pricing information at booking time.
8. Enforce booking conflict prevention in PostgreSQL.
9. Use transactions for booking creation and state changes.
10. Preserve historical booking records according to the retention policy.

## 3. Booking domain overview

A booking represents a customer's reservation with a provider.

The primary entities are:

| Entity | Purpose |
|---|---|
| Booking | Main appointment record |
| User | Customer who creates the booking |
| Provider | Business receiving the booking |
| ProviderService | Service offered by the provider |
| Staff | Person assigned to perform the service |
| ProviderLocation | Provider's physical service location, if modeled |
| BookingAudit | Booking-related history |
| Notification | Booking-related communication |
| Payment | Payment information, if introduced |

The exact schema may evolve as the booking workflow becomes more detailed.

## 4. Booking lifecycle

Pellora uses the following booking statuses:

| Status | Description |
|---|---|
| `requested` | Customer has submitted a booking request |
| `confirmed` | Provider has accepted the booking |
| `completed` | Service has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend |

Illustrative lifecycle:

```mermaid
stateDiagram-v2
    [*] --> requested
    requested --> confirmed
    requested --> cancelled
    confirmed --> completed
    confirmed --> cancelled
    confirmed --> no_show
```

The transition rules are enforced by backend business logic.

The diagram represents a proposed default workflow. Additional transitions, such as provider rejection or rescheduling, may be introduced if product requirements require them.

### 4.1 Status definitions

**Requested**

- A customer has submitted a booking.
- The provider may need to review it.
- The slot may need to be protected against another active booking.

**Confirmed**

- The provider has accepted the booking.
- The appointment is expected to take place.

**Completed**

- The appointment has been performed.
- The booking remains available for historical reporting.

**Cancelled**

- The booking has been cancelled according to the applicable cancellation rules.
- The slot may become available again.

**No-show**

- The customer did not attend.
- The booking remains part of the provider's history.

## 5. Booking location types

Pellora supports three booking location types.

| Value | Description |
|---|---|
| `at_provider` | Customer visits the provider's location |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Service takes place at an event venue |

Use Django choices:

```python
class Booking(models.Model):
    class LocationType(models.TextChoices):
        AT_PROVIDER = "at_provider", "At provider"
        AT_CUSTOMER_HOME = "at_customer_home", "At customer home"
        AT_EVENT_VENUE = "at_event_venue", "At event venue"
```

Location information should be stored according to the selected type.

For example:

- `at_provider` may reference a provider location.
- `at_customer_home` may store the customer's selected service address.
- `at_event_venue` may store the event venue address and relevant instructions.

The implementation should avoid requiring unrelated address fields for every location type.

## 6. Core booking model

The following model is illustrative.

```python
from django.db import models
from django.db.models import F, Q


class Booking(models.Model):
    class Status(models.TextChoices):
        REQUESTED = "requested", "Requested"
        CONFIRMED = "confirmed", "Confirmed"
        COMPLETED = "completed", "Completed"
        CANCELLED = "cancelled", "Cancelled"
        NO_SHOW = "no_show", "No show"

    class LocationType(models.TextChoices):
        AT_PROVIDER = "at_provider", "At provider"
        AT_CUSTOMER_HOME = "at_customer_home", "At customer home"
        AT_EVENT_VENUE = "at_event_venue", "At event venue"

    customer = models.ForeignKey(
        "accounts.User",
        on_delete=models.PROTECT,
        related_name="customer_bookings",
    )

    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    provider_service = models.ForeignKey(
        "providers.ProviderService",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.PROTECT,
        null=True,
        blank=True,
        related_name="bookings",
    )

    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.REQUESTED,
    )

    location_type = models.CharField(
        max_length=30,
        choices=LocationType.choices,
    )

    start_at = models.DateTimeField()
    end_at = models.DateTimeField()

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=Q(end_at__gt=F("start_at")),
                name="booking_end_after_start",
            ),
            models.CheckConstraint(
                condition=Q(
                    status__in=[
                        "requested",
                        "confirmed",
                        "completed",
                        "cancelled",
                        "no_show",
                    ]
                ),
                name="booking_status_valid",
            ),
            models.CheckConstraint(
                condition=Q(
                    location_type__in=[
                        "at_provider",
                        "at_customer_home",
                        "at_event_venue",
                    ]
                ),
                name="booking_location_valid",
            ),
        ]

        indexes = [
            models.Index(
                fields=["customer", "-created_at"],
                name="booking_customer_created_idx",
            ),
            models.Index(
                fields=["provider", "start_at"],
                name="booking_provider_start_idx",
            ),
            models.Index(
                fields=["staff", "start_at"],
                name="booking_staff_start_idx",
            ),
        ]
```

The model should be adjusted to match the final provider, staff, service, and location schema.

## 7. Customer relationship

Every booking belongs to a customer.

The customer relationship identifies the user who requested the appointment.

Important rules:

- A customer can create multiple bookings.
- A booking must have exactly one customer.
- A customer can access only their authorized bookings.
- Customer account deactivation should not erase booking history.
- Customer identity and ownership must be checked by the backend.

The database foreign key ensures that the customer record exists. It does not independently enforce API access permissions.

## 8. Provider relationship

Every booking belongs to a provider.

The provider relationship is used for:

- Provider booking dashboards.
- Calendar views.
- Booking acceptance.
- Service management.
- Reporting.
- Staff assignment.
- Business-level access control.

The backend must verify that the selected provider is eligible to receive bookings.

A provider's deactivation should not automatically delete historical bookings.

## 9. Service relationship and snapshots

A booking should reference the provider-specific service selected by the customer.

The provider-service record contains the current service configuration, but its price or duration may change over time.

A historical booking must preserve the agreed terms at the time of booking.

Recommended snapshot fields:

| Field | Purpose |
|---|---|
| `service_name_snapshot` | Service name at booking time |
| `service_duration_minutes_snapshot` | Agreed duration |
| `service_price_snapshot` | Agreed service price |
| `currency_code` | Currency used for the booking |

Illustrative model extension:

```python
class Booking(models.Model):
    service_name_snapshot = models.CharField(max_length=200)

    service_duration_minutes_snapshot = (
        models.PositiveIntegerField()
    )

    service_price_snapshot = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )

    currency_code = models.CharField(max_length=3)
```

Snapshot values should be created by the backend using trusted provider-service data.

Clients must not be allowed to choose arbitrary prices or durations.

If pricing later includes discounts, taxes, add-ons, or travel fees, the booking pricing model should be expanded to represent those components explicitly.

## 10. Staff assignment

A booking may be assigned to a specific staff member.

Whether staff assignment is mandatory at booking creation depends on the provider's workflow.

Possible approaches:

- Customer selects a specific staff member.
- Backend assigns an available staff member.
- Provider assigns staff after receiving a request.
- Provider operates without individual staff assignments.

If unassigned bookings are supported, the `staff` foreign key may be nullable.

The backend must verify that any assigned staff member belongs to the booking's provider.

Staff assignment changes must also revalidate availability and booking conflicts.

## 11. Booking time and timezone handling

Pellora stores booking timestamps in UTC.

The provider's business timezone is used to interpret working hours and display appointment times.

The default business timezone is:

```text
Asia/Kolkata
```

Use Django timezone support:

```python
USE_TZ = True
```

Store timestamps using timezone-aware values.

### 11.1 Booking interval

Represent booking periods as half-open intervals:

```text
[start_at, end_at)
```

For example:

```text
Booking A: 10:00–11:00
Booking B: 11:00–12:00
```

These bookings do not overlap.

### 11.2 Duration

The booking duration should be derived from the selected service and applicable scheduling rules.

If preparation or cleanup buffers are required, model those separately from the customer's appointment duration.

### 11.3 Display

Convert UTC timestamps into the relevant provider or viewer timezone when presenting them.

Do not store local timestamps without timezone context.

## 12. Booking location data

Location information depends on the selected location type.

A dedicated booking address or location snapshot may be appropriate.

Potential fields:

```python
location_name = models.CharField(
    max_length=200,
    blank=True,
)

location_address = models.TextField(
    blank=True,
)

location_latitude = models.DecimalField(
    max_digits=10,
    decimal_places=7,
    null=True,
    blank=True,
)

location_longitude = models.DecimalField(
    max_digits=10,
    decimal_places=7,
    null=True,
    blank=True,
)
```

These are illustrative fields.

Important considerations:

- Validate location information according to the location type.
- Avoid collecting coordinates unless needed.
- Restrict access to customer addresses.
- Preserve booking-time location details when required for historical accuracy.
- Do not expose private customer addresses to unrelated users.

## 13. Booking cancellation information

Cancellation may require additional information.

Potential fields:

```python
cancelled_at = models.DateTimeField(
    null=True,
    blank=True,
)

cancelled_by = models.ForeignKey(
    "accounts.User",
    on_delete=models.SET_NULL,
    null=True,
    blank=True,
    related_name="cancelled_bookings",
)

cancellation_reason = models.TextField(
    blank=True,
)
```

Cancellation rules should define:

- Who may cancel.
- When cancellation is allowed.
- Whether provider approval is required.
- Whether cancellation fees apply.
- How refunds are handled if payments are introduced.

The booking status should be updated transactionally with relevant audit information.

## 14. Booking audit history

Important booking events should be recorded.

Potential events include:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Staff assigned.
- Appointment rescheduled.
- Booking completed.
- Customer marked as no-show.

An audit model may contain:

```python
class BookingAudit(models.Model):
    booking = models.ForeignKey(
        "bookings.Booking",
        on_delete=models.PROTECT,
        related_name="audit_events",
    )

    actor = models.ForeignKey(
        "accounts.User",
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
    )

    event_type = models.CharField(max_length=100)
    previous_value = models.JSONField(
        null=True,
        blank=True,
    )
    new_value = models.JSONField(
        null=True,
        blank=True,
    )

    created_at = models.DateTimeField(auto_now_add=True)
```

The audit model is illustrative. Sensitive personal information and unnecessary payload data should not be copied into audit records.

## 15. Booking conflict prevention

Pellora must prevent overlapping active bookings for the same staff member.

Active statuses are initially defined as:

- `requested`
- `confirmed`

The PostgreSQL exclusion constraint is the final integrity mechanism.

Illustrative SQL:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings_booking
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING gist (
    staff_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (status IN ('requested', 'confirmed'));
```

This example assumes a non-null staff assignment and a corresponding booking table structure. If unassigned bookings are supported, the final constraint and workflow must account for them.

The backend should also check availability before attempting to create a booking so users receive useful feedback.

The database constraint protects against concurrent requests that pass application-level checks simultaneously.

## 16. Booking creation transaction

Booking creation may involve several operations:

1. Validate customer identity and permissions.
2. Validate provider eligibility.
3. Validate the selected provider service.
4. Validate staff assignment, if applicable.
5. Validate the requested time.
6. Calculate pricing and duration from trusted data.
7. Create the booking.
8. Create an audit event.
9. Schedule notifications after the transaction commits.

Use a database transaction for related database writes.

Illustrative service:

```python
from django.db import IntegrityError, transaction


@transaction.atomic
def create_booking(customer, validated_data):
    booking = Booking.objects.create(
        customer=customer,
        **validated_data,
    )

    BookingAudit.objects.create(
        booking=booking,
        actor=customer,
        event_type="booking_requested",
    )

    transaction.on_commit(
        lambda: enqueue_booking_notification(booking.id)
    )

    return booking
```

This is a simplified example. Real implementation must perform ownership, service, price, duration, and availability validation before writing the booking.

The notification function must handle asynchronous failures independently of the committed booking.

## 17. Booking updates and rescheduling

Rescheduling changes the appointment time and may affect staff assignment.

The backend should:

1. Verify the requesting user's permission.
2. Check whether rescheduling is allowed.
3. Validate the new time against provider availability.
4. Validate staff availability.
5. Update the booking transactionally.
6. Preserve the previous appointment information in audit history.
7. Notify relevant parties after commit.

Concurrent rescheduling must be protected against conflicting bookings.

The database exclusion constraint should remain active throughout the operation.

## 18. Booking and payment relationship

Payment is a separate domain from booking.

If payment support is introduced, use a dedicated payment model rather than embedding all payment information in the booking record.

Conceptual relationship:

```text
Booking
   |
   | one-to-many or one-to-one,
   | depending on payment lifecycle
   |
Payment
```

A booking may involve:

- Initial payment.
- Additional payment.
- Refund.
- Payment retry.
- Multiple payment attempts.

The final relationship depends on the chosen payment workflow.

Payment status must not be inferred solely from booking status.

The backend must verify payment outcomes using trusted gateway responses or verified webhooks.

## 19. Booking and notification relationship

A booking may produce multiple notifications.

Examples:

- Booking request acknowledgement.
- Booking confirmation.
- Cancellation notification.
- Appointment reminder.
- Rescheduling notification.

Notifications should generally be separate records so delivery status, channel, retries, and recipient details can be managed independently.

A notification may reference a booking without making the booking dependent on notification delivery.

Notification failures must not silently undo a valid booking.

## 20. Booking indexes

Candidate indexes include:

```python
class Meta:
    indexes = [
        models.Index(
            fields=["customer", "-created_at"],
            name="booking_customer_created_idx",
        ),
        models.Index(
            fields=["provider", "start_at"],
            name="booking_provider_start_idx",
        ),
        models.Index(
            fields=["staff", "start_at"],
            name="booking_staff_start_idx",
        ),
    ]
```

A partial index may support active booking queries:

```python
models.Index(
    fields=["staff", "start_at"],
    condition=Q(
        status__in=["requested", "confirmed"]
    ),
    name="booking_active_staff_start_idx",
)
```

The final index set must be validated against actual queries and representative data.

Do not add duplicate indexes where an existing constraint or composite index already provides the required lookup.

## 21. Booking data retention

Booking records contain business and potentially personal information.

Retention requirements should define:

- How long completed bookings are retained.
- How cancelled bookings are retained.
- Whether customer data can be anonymized.
- How audit history is preserved.
- How booking addresses are retained or removed.
- How financial records are retained if payments are introduced.

Physical deletion should not be used casually because it may break reporting, audit, or financial history.

Retention and deletion policies must be reviewed against applicable legal and contractual requirements.

## 22. Testing requirements

### Model validation

- Required booking relationships are present.
- Booking end time is later than start time.
- Supported statuses are enforced.
- Supported location types are enforced.
- Monetary values use appropriate decimal precision.

### Relationship validation

- Customer ownership is correct.
- Provider-service association is valid.
- Staff belongs to the selected provider.
- Historical snapshots remain unchanged when service configuration changes.

### Booking lifecycle

- Requested bookings can be confirmed according to policy.
- Valid cancellation transitions are accepted.
- Invalid status transitions are rejected.
- Completed bookings preserve historical information.
- No-show handling follows provider permissions.

### Availability and concurrency

- Bookings cannot overlap for the same staff member when active.
- Non-overlapping bookings are accepted.
- Cancelled bookings release the slot when permitted.
- Concurrent requests cannot create conflicting bookings.
- Rescheduling cannot bypass conflict prevention.

### Transactions and integrations

- Failed booking creation rolls back related database changes.
- Audit events are created consistently.
- Notification failures do not corrupt booking state.
- Duplicate requests are handled safely.

PostgreSQL-specific exclusion behavior must be tested using PostgreSQL.

## 23. Review checklist

### Booking model

- [ ] Booking references a valid customer.
- [ ] Booking references a valid provider.
- [ ] Booking references the selected provider service.
- [ ] Staff assignment follows the selected workflow.
- [ ] Booking status uses supported values.
- [ ] Booking location uses supported values.
- [ ] Booking time uses UTC timestamps.
- [ ] End time is later than start time.

### Business integrity

- [ ] Provider-service ownership is validated.
- [ ] Staff-provider ownership is validated.
- [ ] Pricing and duration are calculated by the backend.
- [ ] Booking-time snapshots preserve agreed terms.
- [ ] Valid status transitions are enforced.
- [ ] Cancellation and rescheduling rules are defined.

### Reliability

- [ ] Active booking conflicts are prevented in PostgreSQL.
- [ ] Booking operations use appropriate transactions.
- [ ] Audit events preserve important state changes.
- [ ] Notification delivery is independent of booking persistence.
- [ ] Duplicate requests are handled safely.
- [ ] Historical booking data follows retention policy.

## 24. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Schema](database-schema.md)
- [Relationships and Foreign Keys](relationships-and-foreign-keys.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Indexing Strategy](indexing-strategy.md)
- [Availability Data Model](availability-data-model.md)
- [User and Provider Data Model](user-and-provider-data-model.md)
- [Notification Data Model](notification-data-model.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Integration Webhook Architecture](../integrations/webhook-architecture.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** This document describes the intended booking data model. Final fields, relationships, constraints, status transitions, pricing rules, and location requirements must be confirmed against Pellora's implemented product requirements and Django schema.