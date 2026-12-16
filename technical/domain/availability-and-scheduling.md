# Availability and Scheduling

## 1. Purpose

This document defines the availability and scheduling domain within Pellora.

Availability determines when a provider or staff member can accept customer appointments.

Scheduling coordinates service duration, working hours, unavailable periods, existing bookings, booking locations, and other operational constraints.

This document covers:

- Provider operating hours.
- Staff working schedules.
- Weekly availability.
- Date-specific availability.
- Unavailable periods and time off.
- Service duration and scheduling.
- Available time slot generation.
- Booking conflict prevention.
- Timezone handling.
- Location-related scheduling.
- Availability updates and validation.

## 2. Availability Overview

Pellora must determine whether a service can be booked at a requested date and time.

Availability depends on multiple domain entities.

```mermaid id="w2f6mh"
flowchart TD
    A["Provider Schedule"] --> E["Availability Calculation"]
    B["Staff Schedule"] --> E
    C["Service Duration"] --> E
    D["Unavailable Periods"] --> E
    F["Existing Bookings"] --> E
    G["Booking Location"] --> E
    E --> H["Available Time Slots"]
    H --> I["Customer Booking"]
    I --> J["Final Availability Validation"]
```

An available time slot is not a guaranteed booking.

The backend must revalidate availability when a booking is created because another customer may book the same time before the first customer completes the booking process.

## 3. Availability Ownership

Availability is managed primarily by providers.

Providers configure operating hours and manage the schedules of their staff.

Staff availability may be configured by the provider or by authorized staff members, depending on the permission model.

The backend is responsible for calculating authoritative availability.

Customers may view available slots but must not be able to modify provider or staff schedules.

## 4. Provider Operating Hours

Provider operating hours define when the business generally accepts appointments.

For example:

| Day | Opening | Closing |
|---|---|---|
| Monday | 09:00 | 18:00 |
| Tuesday | 09:00 | 18:00 |
| Wednesday | 09:00 | 18:00 |
| Thursday | 09:00 | 18:00 |
| Friday | 09:00 | 18:00 |
| Saturday | 10:00 | 16:00 |
| Sunday | Closed | Closed |

These values are illustrative.

A provider may configure different operating hours for each weekday.

### 4.1 Operating Hour Rules

Operating hours should support:

- Working days.
- Opening time.
- Closing time.
- Multiple working intervals where required.
- Closed days.
- Effective dates if schedule history is needed.

A provider may have a lunch break or another non-working interval.

Example:

```text
Monday:
  09:00–13:00
  14:00–18:00
```

The system should treat the break as unavailable time.

### 4.2 Provider Schedule Validation

The backend should validate:

- Opening time is earlier than closing time.
- Intervals do not overlap.
- Intervals are valid for the configured timezone.
- Schedule entries belong to the correct provider.
- Invalid or contradictory schedules are rejected.

Overnight schedules require explicit support if introduced.

## 5. Staff Working Schedules

Staff members may have individual working schedules.

A staff member's availability may differ from the provider's general operating hours.

Example:

| Staff | Working hours |
|---|---|
| Staff A | 09:00–17:00 |
| Staff B | 10:00–18:00 |
| Staff C | 12:00–20:00 |

The staff member should generally be considered available only when both the provider's operating conditions and the staff member's schedule permit the appointment.

### 5.1 Staff Schedule Configuration

Authorized users may configure:

- Working days.
- Start time.
- End time.
- Break periods.
- Effective dates.
- Temporary schedule changes.

A staff member should not be assigned to a service they are not eligible to perform.

### 5.2 Staff Schedule Changes

When a staff schedule changes, future availability calculations should reflect the new schedule.

Existing bookings should not be silently removed or moved.

If a schedule update conflicts with an existing appointment, the backend should reject the change or require an explicit conflict-resolution workflow.

## 6. Date-Specific Availability

Weekly schedules define regular working patterns, but providers and staff may need date-specific adjustments.

Examples include:

- Public holidays.
- Special opening hours.
- Temporary closures.
- Extended business hours.
- Staff leave.
- Training sessions.
- Private events.

Date-specific schedule entries should override or modify the regular weekly schedule according to clearly defined precedence rules.

The backend must avoid applying conflicting overrides unpredictably.

## 7. Unavailable Periods

Unavailable periods represent times when a provider or staff member cannot accept appointments.

Examples include:

- Breaks.
- Lunch periods.
- Personal leave.
- Holidays.
- Training.
- Maintenance.
- Temporary closures.

An unavailable period may apply to:

- An entire provider.
- A specific staff member.
- A specific resource, if resource scheduling is introduced.

### 7.1 Unavailable Period Information

A record may include:

| Field | Description |
|---|---|
| ID | Unique identifier |
| Provider | Associated provider |
| Staff | Optional staff member |
| Start time | Beginning of unavailable period |
| End time | End of unavailable period |
| Reason | Optional reason |
| Created by | User who created the period |
| Created at | Creation timestamp |

The final schema may differ.

### 7.2 Unavailable Period Validation

The backend should ensure:

- End time is after start time.
- The period belongs to the correct provider.
- Staff belongs to that provider when specified.
- The period uses valid timezone-aware timestamps.
- Conflicts with existing bookings are handled explicitly.

Creating an unavailable period must not silently cancel confirmed bookings.

## 8. Service Duration and Scheduling

Service duration determines how much time must be reserved for an appointment.

For example:

```text
Service: Facial
Duration: 60 minutes

Requested start: 10:00
Expected end: 11:00
```

The backend must calculate the end time using the authoritative service duration.

If buffer times are supported, the scheduling engine must include them according to the configured policy.

The customer-facing appointment duration and the actual calendar reservation duration may differ if operational buffers are enabled.

See [Pricing and Duration](pricing-and-duration.md) for the service duration domain.

## 9. Availability Calculation

The backend calculates availability by combining all relevant scheduling constraints.

A staff member may be considered available when:

1. The provider is eligible to receive bookings.
2. The service is active.
3. The staff member is eligible for the service.
4. The staff member belongs to the provider.
5. The requested location is supported.
6. The requested interval falls within valid provider operating hours.
7. The requested interval falls within staff working hours.
8. The interval does not overlap unavailable periods.
9. The interval does not conflict with active bookings.
10. Any applicable travel or buffer requirements are satisfied.

These conditions should be enforced consistently by the booking service.

### 9.1 Availability Intersection

Conceptually:

```text
Available Time =
    Provider Operating Time
    ∩ Staff Working Time
    − Unavailable Periods
    − Existing Booking Intervals
    − Required Buffers
```

The result is the set of time intervals that may be offered to customers.

### 9.2 Staff Assignment

If a service can be performed by multiple staff members, Pellora may:

- Let customers select a staff member.
- Automatically assign an eligible staff member.
- Display available times without exposing staff identities.

The final assignment policy should be explicit.

The backend must validate the selected staff member or assignment decision during booking creation.

## 10. Available Time Slots

Customers should be able to view available appointment slots for a selected service, provider, date, and location.

Example:

```text
Service: Haircut
Date: 18 December
Provider: Example Salon

Available slots:
  09:00
  09:30
  10:00
  11:00
  11:30
```

The list is illustrative.

### 10.1 Slot Generation

A scheduling engine may generate candidate start times based on:

- Provider operating intervals.
- Staff working intervals.
- Service duration.
- Configured slot interval.
- Unavailable periods.
- Existing bookings.
- Scheduling buffers.
- Booking notice requirements.

### 10.2 Slot Interval

The slot interval determines how frequently possible appointment start times are generated.

For example:

```text
Slot interval: 30 minutes

Possible starts:
  09:00
  09:30
  10:00
  10:30
```

The slot interval does not necessarily equal service duration.

A 60-minute service may have possible start times every 30 minutes, provided sufficient capacity exists.

### 10.3 Slot Boundaries

A candidate appointment must fit entirely within the applicable working interval.

For example:

```text
Working hours: 09:00–17:00
Service duration: 60 minutes

Latest valid start: 16:00
Latest valid end:   17:00
```

Appointments should not extend beyond permitted operating hours unless an explicit policy allows it.

## 11. Booking Conflict Prevention

Preventing overlapping appointments is a critical Pellora business requirement.

Two active bookings must not reserve overlapping time for the same staff member when that staff member cannot perform both appointments simultaneously.

### 11.1 Active Booking Statuses

The booking statuses that generally block staff availability are:

- `requested`
- `confirmed`

Other statuses generally do not block availability:

- `completed`
- `cancelled`
- `no_show`

The exact behavior of requested bookings depends on the finalized booking confirmation policy.

### 11.2 Time Interval Rules

Use half-open time intervals:

```text
[start_time, end_time)
```

This means the start is included and the end is excluded.

For example:

```text
Booking A: 10:00–11:00
Booking B: 11:00–12:00
```

These bookings do not overlap.

However:

```text
Booking A: 10:00–11:00
Booking B: 10:30–11:30
```

These bookings overlap and should conflict for the same staff member.

### 11.3 Database-Level Protection

Application-level availability checks alone are insufficient because two booking requests may execute concurrently.

PostgreSQL should enforce the no-overlap rule using an exclusion constraint with the `btree_gist` extension.

Conceptually:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING gist (
    staff_id WITH =,
    tstzrange(start_time, end_time, '[)') WITH &&
)
WHERE (
    staff_id IS NOT NULL
    AND status IN ('requested', 'confirmed')
);
```

This is an illustrative SQL definition. The actual table names, field types, status values, and migration implementation must match the final Django models.

### 11.4 Unassigned Bookings

If bookings can exist without a specific staff assignment, Pellora must define how capacity is reserved.

Possible approaches include:

- Assign staff before creating the booking.
- Reserve a provider-level capacity slot.
- Use a separate resource allocation model.

An unassigned booking must not accidentally bypass capacity and conflict rules.

## 12. Booking Creation and Availability Revalidation

Availability results may become outdated between discovery and booking creation.

For example:

1. Customer A views a 10:00 slot.
2. Customer B views the same slot.
3. Customer A submits a booking.
4. Customer B submits a booking before refreshing availability.

The backend must handle this safely.

A booking creation workflow should:

1. Authenticate the customer.
2. Validate the service and provider.
3. Resolve service duration.
4. Resolve staff assignment.
5. Validate the booking location.
6. Calculate the requested interval.
7. Revalidate schedule availability.
8. Create the booking inside a database transaction.
9. Allow database constraints to prevent conflicting reservations.
10. Return a clear conflict response if the slot has been taken.

The client should refresh availability after a conflict.

## 13. Timezone Handling

Pellora should use timezone-aware date and time handling.

### 13.1 Storage

Store booking timestamps in UTC.

Avoid storing ambiguous local timestamps without timezone context.

### 13.2 Display

Display appointment times in the relevant provider or business timezone.

The default timezone is:

```text
Asia/Kolkata
```

### 13.3 Schedule Configuration

Recurring weekly schedules may be stored as local wall-clock times associated with the provider's timezone.

Date-specific unavailable periods and bookings should use timezone-aware timestamps.

### 13.4 Daylight Saving Time

If Pellora expands into regions that observe daylight saving time, scheduling logic must account for:

- Local times that do not exist during clock changes.
- Local times that occur twice.
- Timezone-specific schedule interpretation.

UTC storage alone does not remove the need for correct local schedule handling.

## 14. Location-Based Scheduling

Pellora supports three booking location types:

| Value | Description |
|---|---|
| `at_provider` | Customer visits provider premises |
| `at_customer_home` | Provider visits customer home |
| `at_event_venue` | Provider visits an event venue |

Location can affect availability.

### 14.1 At Provider

For appointments at provider premises:

- Provider must be operating.
- Selected staff must be working.
- Service must support this location.
- Any required room or equipment capacity must be considered if introduced.

### 14.2 At Customer Home

For home appointments:

- Service must support home visits.
- Provider must serve the requested area.
- Staff must be eligible.
- Travel time may need to be considered.
- The address must be available for the booking workflow.

### 14.3 At Event Venue

For event appointments:

- Service must support event venue bookings.
- Provider must accept the event location.
- Staff and duration requirements must be satisfied.
- Additional setup or travel requirements may apply.

Travel and location-specific scheduling policies are not finalized.

## 15. Minimum Notice and Booking Window

Pellora may introduce booking restrictions such as:

- Minimum advance notice.
- Maximum days into the future.
- Same-day booking restrictions.
- Provider-specific booking windows.
- Special holiday rules.

Example:

```text
Minimum notice: 2 hours
Maximum booking window: 30 days
```

These values are illustrative.

The backend must validate booking requests against the configured policy.

The customer-facing availability response should not advertise slots that violate the applicable booking window.

## 16. Availability Updates

Providers and authorized staff may update schedules.

Examples:

- Change weekly operating hours.
- Add a holiday closure.
- Update staff working hours.
- Add an unavailable period.
- Reopen a previously closed day.

Updates must be validated against existing bookings.

A schedule update must not silently cancel or modify confirmed appointments.

If a conflict exists, the system should provide a controlled resolution process.

## 17. Availability Caching

Availability calculations may be expensive and may be cached for performance.

However, cached availability must never be treated as authoritative during booking creation.

Recommended principles:

- Cache only derived availability results.
- Use short, controlled cache lifetimes.
- Invalidate affected cache entries after schedule changes.
- Invalidate or refresh results after booking changes.
- Include relevant service, provider, date, location, and staff context in cache keys.
- Revalidate availability inside the booking transaction.

The database remains the source of truth.

## 18. Scheduling Data and Relationships

The domain may include the following entities:

| Entity | Responsibility |
|---|---|
| Provider schedule | Regular business operating hours |
| Staff schedule | Individual staff working hours |
| Schedule exception | Date-specific operating hour changes |
| Unavailable period | Time blocked from appointments |
| Service | Expected appointment duration |
| Booking | Reserved appointment interval |
| Staff assignment | Staff eligibility for services |

The exact schema should be designed according to the finalized scheduling model.

## 19. Domain Events

Potential availability and scheduling events include:

| Event | Description |
|---|---|
| `provider.schedule_updated` | Provider operating hours changed |
| `staff.schedule_updated` | Staff working hours changed |
| `schedule.exception_created` | Date-specific schedule change created |
| `availability.blocked` | An unavailable period was created |
| `availability.unblocked` | An unavailable period was removed |
| `availability.recalculated` | Availability was recalculated |
| `booking.slot_reserved` | Appointment interval reserved |
| `booking.slot_released` | Appointment interval released |

These event names are illustrative.

Events may be used for cache invalidation, notifications, audit logging, and background processing.

## 20. Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Provider configures weekly hours | Schedule saved |
| Provider configures invalid interval | Validation error |
| Staff schedule is narrower than provider hours | Only intersecting time is available |
| Staff member is on leave | Unavailable period excluded |
| Service exceeds remaining working time | Slot not offered |
| Booking ends exactly at closing time | Slot may be allowed |
| Two bookings overlap for the same staff | Conflict prevented |
| Two bookings are adjacent | Both may be allowed |
| Customer submits an outdated slot | Availability revalidated |
| Provider changes hours with future bookings | Conflict handled explicitly |
| Customer requests unsupported location | Booking rejected |
| Customer requests time outside booking window | Booking rejected |
| Cancelled booking releases staff time | Availability recalculated |
| Confirmed booking blocks staff time | Slot excluded |
| Two concurrent booking requests target same staff and time | At most one conflicting reservation succeeds |
| Timezone conversion crosses date boundary | Correct local date and time displayed |
| Cached availability becomes stale | Booking creation still uses current database state |

Concurrency tests should use PostgreSQL when validating the exclusion constraint.

## 21. Related Documentation

- [Domain Overview](domain-overview.md)
- [Provider Domain](provider-domain.md)
- [Staff Management](staff-management.md)
- [Service Catalog](service-catalog.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Business Rules](business-rules.md)
- [Availability Endpoints](../api/availability-endpoints.md)
- [Booking Endpoints](../api/booking-endpoints.md)
- [Availability Data Model](../database/availability-data-model.md)
- [Booking Data Model](../database/booking-data-model.md)
- [Constraints and Integrity](../database/constraints-and-integrity.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)

---

**Document status:** Initial availability and scheduling domain definition.

**Important:** Provider schedules, staff schedules, unavailable periods, and booking conflicts form the foundation of Pellora's scheduling system. Exact slot intervals, booking windows, staff assignment policies, travel buffers, and resource capacity rules require explicit product decisions. PostgreSQL-level overlap protection should remain part of the final implementation for staff-assigned active bookings.