# Availability Data Model

## 1. Purpose

This document defines the database design for Pellora's availability and scheduling domain.

Availability determines when a provider or staff member can accept bookings.

Pellora must support scheduling based on:

- Provider business hours.
- Staff working schedules.
- Service duration.
- Break periods.
- Holidays and time off.
- Temporary schedule exceptions.
- Existing bookings.
- Provider timezone.
- Booking location and service requirements.

The database stores scheduling information. The backend calculates actual bookable slots and validates every booking request.

## 2. Availability design principles

Follow these principles:

1. Store recurring schedules separately from individual booking records.
2. Associate staff schedules with the correct provider.
3. Interpret schedules in the provider's business timezone.
4. Store actual appointment timestamps in UTC.
5. Represent unavailable periods explicitly.
6. Treat existing active bookings as unavailable time.
7. Support schedule exceptions without modifying recurring rules unnecessarily.
8. Validate availability in the backend.
9. Prevent conflicting bookings at the database level.
10. Avoid treating a generated availability slot as a permanent reservation.

## 3. Availability domain overview

The availability domain may contain the following entities:

| Entity | Purpose |
|---|---|
| Provider | Business offering services |
| Staff | Person performing services |
| ProviderWorkingHours | Provider's recurring operating hours |
| StaffAvailability | Staff member's recurring schedule |
| AvailabilityException | One-time schedule change |
| TimeOff | Period when staff is unavailable |
| BreakPeriod | Scheduled break |
| Booking | Existing appointment occupying time |

The exact model boundaries should reflect the final scheduling workflow.

## 4. Availability relationships

Conceptual relationship diagram:

```mermaid
erDiagram
    PROVIDER ||--o{ STAFF : employs
    PROVIDER ||--o{ PROVIDER_WORKING_HOURS : defines
    STAFF ||--o{ STAFF_AVAILABILITY : has
    STAFF ||--o{ TIME_OFF : records
    STAFF ||--o{ AVAILABILITY_EXCEPTION : has
    STAFF ||--o{ BREAK_PERIOD : schedules
    STAFF ||--o{ BOOKING : receives
```

A provider-level schedule may define general operating hours, while individual staff schedules determine when specific employees can perform services.

## 5. Provider working hours

Provider working hours define the normal operating schedule of a business.

Example:

| Weekday | Opens | Closes |
|---|---|---|
| Monday | 09:00 | 18:00 |
| Tuesday | 09:00 | 18:00 |
| Wednesday | 09:00 | 18:00 |
| Thursday | 09:00 | 18:00 |
| Friday | 09:00 | 18:00 |
| Saturday | 10:00 | 16:00 |
| Sunday | Closed | Closed |

These values are examples only.

### 5.1 Django model

```python
class ProviderWorkingHours(models.Model):
    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.CASCADE,
        related_name="working_hours",
    )

    weekday = models.PositiveSmallIntegerField()
    opens_at = models.TimeField()
    closes_at = models.TimeField()

    is_closed = models.BooleanField(default=False)
```

The weekday convention should be consistent throughout the application. For example, Python's `date.weekday()` uses Monday as `0` and Sunday as `6`.

### 5.2 Constraints

Possible constraints include:

- Weekday must be in the supported range.
- Opening time must precede closing time for ordinary same-day schedules.
- Only one active schedule record should exist for a provider and weekday, if multiple periods are not supported.

If a provider can have multiple operating periods per day, use a model that supports multiple intervals rather than enforcing one record per weekday.

## 6. Staff availability

Staff availability defines when an individual staff member can perform services.

A staff member may work fewer hours than the provider's overall operating hours.

Example:

| Staff member | Weekday | Available |
|---|---|---|
| Staff A | Monday | 09:00–17:00 |
| Staff A | Tuesday | 10:00–18:00 |
| Staff B | Monday | 11:00–18:00 |

### 6.1 Django model

```python
from django.db import models
from django.db.models import F, Q


class StaffAvailability(models.Model):
    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
        related_name="availability_slots",
    )

    weekday = models.PositiveSmallIntegerField()
    start_time = models.TimeField()
    end_time = models.TimeField()

    is_active = models.BooleanField(default=True)

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=Q(end_time__gt=F("start_time")),
                name="staff_availability_end_after_start",
            ),
            models.CheckConstraint(
                condition=Q(weekday__gte=0) & Q(weekday__lte=6),
                name="staff_availability_weekday_valid",
            ),
        ]

        indexes = [
            models.Index(
                fields=["staff", "weekday"],
                name="availability_staff_weekday_idx",
            ),
        ]
```

This example assumes each schedule record represents a same-day interval.

Overnight working schedules require a different representation or explicit handling.

## 7. Multiple availability periods

A staff member may have more than one working period on a day.

Example:

```text
Monday:
09:00–13:00
14:00–18:00
```

Represent these as separate availability records.

This makes it easier to model:

- Lunch breaks.
- Split shifts.
- Different morning and evening schedules.
- Temporary schedule adjustments.

The backend should reject overlapping recurring intervals for the same staff member and weekday where overlapping schedules are not permitted.

## 8. Effective dates

Recurring availability may change over time.

For example, a staff member may move from one weekly schedule to another.

Consider adding effective dates:

```python
effective_from = models.DateField()
effective_until = models.DateField(
    null=True,
    blank=True,
)
```

These fields allow the backend to determine which recurring schedule applies to a particular date.

Validation should ensure that the effective end date is not earlier than the effective start date.

If schedule history is important, retain old records instead of overwriting them without an audit trail.

## 9. Availability exceptions

An availability exception represents a one-time change to the normal schedule.

Examples:

- Staff member works additional hours on a particular date.
- Staff member starts later than usual.
- Provider closes early for an event.
- A normally closed day becomes available.

Illustrative model:

```python
class AvailabilityException(models.Model):
    class ExceptionType(models.TextChoices):
        AVAILABLE = "available", "Additional availability"
        UNAVAILABLE = "unavailable", "Unavailable"

    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
        related_name="availability_exceptions",
    )

    exception_date = models.DateField()
    start_time = models.TimeField(null=True, blank=True)
    end_time = models.TimeField(null=True, blank=True)

    exception_type = models.CharField(
        max_length=20,
        choices=ExceptionType.choices,
    )

    reason = models.CharField(max_length=255, blank=True)
```

The backend should define how exceptions interact with recurring availability.

A reasonable default is:

1. Load the recurring schedule.
2. Apply date-specific exceptions.
3. Remove unavailable periods.
4. Add approved additional availability.
5. Apply provider operating restrictions.
6. Subtract breaks, time off, and active bookings.

The exact precedence rules must be documented and tested.

## 10. Staff time off

Time-off records represent periods when a staff member cannot accept bookings.

Examples:

- Annual leave.
- Sick leave.
- Personal leave.
- Training.
- Temporary unavailability.

### 10.1 Django model

```python
class StaffTimeOff(models.Model):
    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
        related_name="time_off_records",
    )

    start_at = models.DateTimeField()
    end_at = models.DateTimeField()

    reason = models.CharField(
        max_length=255,
        blank=True,
    )

    created_at = models.DateTimeField(auto_now_add=True)
```

### 10.2 Constraints

```python
class Meta:
    constraints = [
        models.CheckConstraint(
            condition=Q(end_at__gt=F("start_at")),
            name="staff_timeoff_end_after_start",
        ),
    ]
```

Time-off timestamps should be timezone-aware.

Store them in UTC and convert from the provider's business timezone when creating or displaying local scheduling periods.

### 10.3 Time-off and existing bookings

When time off is created, the backend should check whether existing bookings overlap.

The system must define what happens when conflicts exist:

- Reject the time-off request.
- Require the provider to reschedule affected bookings.
- Allow administrative override with an audit event.

Do not silently cancel existing bookings when creating time off.

## 11. Break periods

Break periods represent intervals during which staff members are not available for appointments.

Examples:

- Lunch breaks.
- Rest breaks.
- Preparation periods.
- Operational downtime.

A break may be represented as part of recurring availability or as a separate schedule entity.

Use a separate model when break management requires independent editing or auditing.

Illustrative model:

```python
class StaffBreak(models.Model):
    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
        related_name="breaks",
    )

    weekday = models.PositiveSmallIntegerField()
    start_time = models.TimeField()
    end_time = models.TimeField()
```

The backend should subtract break intervals when calculating bookable time.

If a break applies to a particular date rather than a recurring weekday, use a date-specific exception model.

## 12. Service duration and availability

Availability calculations must account for the selected service duration.

For example:

```text
Staff availability: 09:00–12:00
Service duration: 60 minutes
```

Potential appointment start times depend on the booking interval and any configured slot increment.

A service that requires 90 minutes cannot be offered in a 60-minute available period.

If preparation or cleanup buffers are configured, the scheduling calculation must account for them.

Do not assume every service has the same duration.

Service duration should come from trusted provider-service configuration or an approved booking-time snapshot.

## 13. Booking occupancy

Existing active bookings consume availability.

Pellora initially considers these statuses active:

- `requested`
- `confirmed`

A booking occupies the interval:

```text
[start_at, end_at)
```

The backend must exclude overlapping active bookings when calculating available slots.

Illustrative query:

```python
Booking.objects.filter(
    staff_id=staff_id,
    status__in=[
        Booking.Status.REQUESTED,
        Booking.Status.CONFIRMED,
    ],
    start_at__lt=requested_end,
    end_at__gt=requested_start,
)
```

This query detects interval overlap.

Cancelled, completed, and no-show bookings should not automatically block future scheduling. The exact behavior must follow the approved booking policy.

## 14. Timezone handling

Pellora uses UTC for stored appointment timestamps.

Provider schedules are generally defined in local business time.

The default business timezone is:

```text
Asia/Kolkata
```

### 14.1 Recurring schedules

Recurring schedules should store local wall-clock times and be interpreted using the provider's timezone.

For example:

```text
Weekday: Monday
Start: 09:00
End: 18:00
Timezone: Asia/Kolkata
```

### 14.2 Actual bookings

Actual appointment timestamps should be timezone-aware UTC values.

### 14.3 Daylight-saving considerations

If Pellora supports providers in regions with daylight-saving transitions, the backend must handle ambiguous and nonexistent local times.

Use IANA timezone identifiers rather than fixed UTC offsets.

Never assume that a provider's timezone is permanently equivalent to a particular UTC offset.

## 15. Overnight schedules

Some providers may operate across midnight.

For example:

```text
Monday 20:00
to Tuesday 02:00
```

A simple same-day `TimeField` validation using `end_time > start_time` cannot represent this schedule.

If overnight schedules are required, consider:

- Explicit day offsets.
- Effective start and end datetimes.
- A normalized interval model.

Do not introduce overnight complexity unless it is required by the supported provider workflows.

## 16. Availability calculation workflow

The backend should calculate availability from multiple sources.

Illustrative workflow:

```mermaid
flowchart TD
    A["Customer selects provider and service"] --> B["Load provider timezone"]
    B --> C["Load provider working hours"]
    C --> D["Load staff recurring availability"]
    D --> E["Apply date-specific exceptions"]
    E --> F["Subtract breaks and time off"]
    F --> G["Subtract active bookings"]
    G --> H["Apply service duration and buffers"]
    H --> I["Generate candidate slots"]
    I --> J["Return available slots"]
```

The final booking creation operation must validate availability again.

A previously returned slot is not a reservation unless the system explicitly implements a temporary hold mechanism.

## 17. Database constraints and integrity

Recommended constraints include:

| Rule | Enforcement |
|---|---|
| Valid weekday | Check constraint |
| Positive schedule interval | Check constraint |
| Valid time-off interval | Check constraint |
| Unique schedule entry where required | Unique constraint |
| Staff belongs to provider | Backend validation or specialized database design |
| No overlapping active staff bookings | PostgreSQL exclusion constraint |
| Exception values match exception type | Backend validation and suitable constraints |

For same-day recurring intervals:

```python
models.CheckConstraint(
    condition=Q(end_time__gt=F("start_time")),
    name="availability_end_after_start",
)
```

For timestamp-based time-off records:

```python
models.CheckConstraint(
    condition=Q(end_at__gt=F("start_at")),
    name="timeoff_end_after_start",
)
```

Database constraints should reflect the actual schedule representation.

## 18. Indexing strategy

Availability queries frequently filter by staff and weekday.

Candidate index:

```python
models.Index(
    fields=["staff", "weekday"],
    name="availability_staff_weekday_idx",
)
```

Time-off queries may use:

```python
models.Index(
    fields=["staff", "start_at"],
    name="timeoff_staff_start_idx",
)
```

For date-specific exceptions:

```python
models.Index(
    fields=["staff", "exception_date"],
    name="exception_staff_date_idx",
)
```

If time-off overlap queries become a significant workload, evaluate PostgreSQL range types and GiST indexes.

Do not add indexes without reviewing actual queries and existing indexes.

## 19. Caching availability

Availability calculations may be expensive because they combine schedules, exceptions, time off, and bookings.

Caching can improve read performance, but cached availability is not authoritative.

If caching is introduced:

- Use a short, controlled cache lifetime.
- Invalidate relevant entries when schedules change.
- Invalidate or update entries when bookings change.
- Include provider, staff, service, date, and timezone context in cache keys where relevant.
- Never skip final database validation when creating a booking.

A cache may display a slot that has just become unavailable. The backend must handle that conflict safely.

## 20. Schedule updates and audit history

Changes to availability should be auditable.

Examples:

- Staff working hours changed.
- Provider business hours changed.
- Time off added or removed.
- Break period modified.
- Temporary exception created.

Important changes should record:

- Actor.
- Affected staff or provider.
- Previous values.
- New values.
- Timestamp.
- Reason, where appropriate.

Audit information should avoid unnecessary sensitive personal details.

## 21. Testing requirements

### Recurring availability

- Correct weekday schedule is retrieved.
- Multiple periods per day are supported if configured.
- Inactive schedules are excluded.
- Effective dates are applied correctly.

### Exceptions

- Additional availability is applied correctly.
- Unavailable exceptions remove time.
- Exception precedence is consistent.
- Invalid exception intervals are rejected.

### Time off and breaks

- Time-off periods block affected availability.
- Break periods are excluded.
- Conflicts with existing bookings follow the approved policy.
- Adjacent non-overlapping intervals are handled correctly.

### Booking integration

- Service duration is respected.
- Active bookings consume availability.
- Cancelled bookings release time when permitted.
- Concurrent booking requests cannot create overlapping active bookings for the same staff member.

### Timezones

- Local schedules convert correctly to UTC booking intervals.
- Provider timezone is used for recurring schedules.
- Daylight-saving transitions are tested where relevant.
- Date boundaries are handled correctly.

Use PostgreSQL for tests involving exclusion constraints and PostgreSQL-specific range operations.

## 22. Review checklist

### Schedule design

- [ ] Provider working hours are represented.
- [ ] Staff availability is represented.
- [ ] Multiple daily intervals are supported if required.
- [ ] Effective schedule dates are defined.
- [ ] Date-specific exceptions are supported.
- [ ] Time-off records are supported.
- [ ] Break periods are handled.

### Availability calculation

- [ ] Provider timezone is applied.
- [ ] Service duration is respected.
- [ ] Active bookings are excluded.
- [ ] Time-off periods are excluded.
- [ ] Exceptions follow documented precedence rules.
- [ ] Returned slots are not treated as guaranteed reservations.

### Integrity and reliability

- [ ] Invalid schedule intervals are rejected.
- [ ] Staff-provider ownership is validated.
- [ ] Booking overlap prevention is enforced by PostgreSQL.
- [ ] Availability cache invalidation is considered.
- [ ] Schedule changes are auditable.
- [ ] PostgreSQL-specific behavior is tested.

## 23. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Schema](database-schema.md)
- [Relationships and Foreign Keys](relationships-and-foreign-keys.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Indexing Strategy](indexing-strategy.md)
- [Booking Data Model](booking-data-model.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Backend Performance and Optimization](../backend/performance-and-optimization.md)
- [Testing Strategy](../testing/testing-strategy.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** The models and scheduling rules in this document are proposed design guidance. Final availability behavior must be aligned with provider workflows, staff assignment rules, booking policies, timezone requirements, and the implemented Django schema.