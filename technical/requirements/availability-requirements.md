# Pellora Availability Requirements

## 1. Purpose

This document defines the functional requirements for availability and scheduling in Pellora.

Availability determines when a provider or eligible staff member can deliver a selected service.

The system must calculate bookable appointment slots using business operating hours, staff schedules, unavailable periods, service duration, existing bookings, and appointment location constraints.

Availability requirements cover:

- Provider operating hours.
- Staff working schedules.
- Unavailable periods.
- Service duration.
- Appointment slot generation.
- Booking conflict prevention.
- Appointment location eligibility.
- Timezone handling.
- Availability discovery.
- Concurrent booking protection.
- Schedule updates.

## 2. Scope

### 2.1 In Scope

The availability system shall support:

- Provider business hours.
- Staff working hours.
- Staff unavailable periods.
- Provider closure periods.
- Service duration-based slot calculations.
- Existing booking conflict checks.
- Staff-service eligibility.
- Location-based availability restrictions.
- Available slot discovery.
- Availability validation during booking.
- Timezone-aware scheduling.
- Concurrent booking protection.

### 2.2 Deferred or Conditional Scope

The following capabilities may be introduced later:

- Advanced recurring schedule rules.
- Automatic staff assignment.
- Travel-time optimization.
- Geographic service-area calculations.
- Dynamic scheduling buffers.
- Multi-resource scheduling.
- Advanced capacity management.
- Waitlists.
- Automatic appointment recommendations.
- External calendar synchronization.

## 3. Availability Concepts

### 3.1 Provider Operating Hours

Provider operating hours define when a business normally accepts appointments.

They may vary by:

- Day of the week.
- Business location.
- Special operating date.
- Holiday or closure period.

### 3.2 Staff Working Hours

Staff working hours define when an individual staff member is scheduled to work.

A staff member can only be considered for an appointment when their schedule permits it.

### 3.3 Unavailable Period

An unavailable period represents a time interval during which a provider or staff member cannot accept appointments.

Examples:

- Leave.
- Breaks.
- Business closures.
- Personal unavailability.
- Temporary operational restrictions.

### 3.4 Service Duration

Service duration represents the expected time required to deliver a selected service.

It determines the appointment interval and must come from authoritative service information.

### 3.5 Available Slot

An available slot is a candidate appointment start time that satisfies the applicable scheduling rules.

A displayed slot is not a confirmed reservation. The backend must revalidate availability when a booking is submitted.

### 3.6 Active Booking

The booking statuses that generally block availability are:

- `requested`
- `confirmed`

Other statuses do not ordinarily reserve the staff member's schedule.

The exact policy must remain consistent across availability calculations and booking lifecycle operations.

## 4. Requirement Identification

Availability requirements use the following identifier format:

`FR-AVAIL-<NUMBER>`

Example:

`FR-AVAIL-001` — Configure provider operating hours.

### Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Required for the agreed release |
| Should Have | Important capability |
| Could Have | Optional enhancement |
| Won't Have Now | Deferred from current scope |

Requirements are proposed until reviewed and approved.

## 5. Provider Operating Hours

### FR-AVAIL-001 — Configure Operating Hours

**Priority:** Must Have

The system shall allow authorized providers to configure business operating hours.

Acceptance criteria:

- Providers can configure supported operating days.
- Opening and closing times are validated.
- Invalid time ranges are rejected.
- Operating hours are associated with the correct provider.
- Changes affect future availability calculations.

### FR-AVAIL-002 — View Operating Hours

**Priority:** Must Have

The system shall allow authorized providers to review configured operating hours.

### FR-AVAIL-003 — Update Operating Hours

**Priority:** Must Have

The system shall allow providers to update operating hours.

Acceptance criteria:

- Provider ownership is verified.
- Updated values are validated.
- Existing appointments remain preserved.
- Availability is recalculated using the updated schedule.

### FR-AVAIL-004 — Configure Different Daily Hours

**Priority:** Should Have

The system should allow providers to configure different operating hours for different days.

### FR-AVAIL-005 — Configure Special Operating Hours

**Priority:** Could Have

The system may support special operating hours for selected dates.

Examples:

- Extended business hours.
- Reduced operating hours.
- Special holiday schedules.

Special schedules must follow an approved precedence policy.

### FR-AVAIL-006 — Configure Business Closures

**Priority:** Must Have

The system shall allow providers to configure full or partial business closures.

Acceptance criteria:

- Closure dates and times are validated.
- Affected availability is removed.
- Existing bookings are identified.
- Closure creation does not silently cancel existing appointments.

### FR-AVAIL-007 — Prevent Invalid Operating Hours

**Priority:** Must Have

The system shall reject invalid operating-hour configurations.

Examples:

- Closing time equal to opening time when zero-length schedules are not supported.
- Invalid time values.
- Unsupported schedule ranges.
- Conflicting schedule definitions.

Overnight operating hours, if required, must have an explicit representation.

## 6. Staff Working Schedules

### FR-AVAIL-008 — Configure Staff Working Hours

**Priority:** Must Have

The system shall allow authorized providers to configure staff working hours.

Acceptance criteria:

- Staff belongs to the provider.
- Schedule values are valid.
- Schedule is associated with the correct staff member.
- Applicable business operating hours are respected.

### FR-AVAIL-009 — View Staff Working Hours

**Priority:** Must Have

The system shall allow authorized users to review staff schedules.

### FR-AVAIL-010 — Update Staff Working Hours

**Priority:** Must Have

The system shall allow authorized providers to update staff schedules.

Acceptance criteria:

- Provider ownership is verified.
- Changes are validated.
- Existing bookings are preserved.
- Conflicts with existing appointments are identified.

### FR-AVAIL-011 — Configure Different Staff Schedules

**Priority:** Should Have

The system should support different schedules for individual staff members.

### FR-AVAIL-012 — Handle Inactive Staff

**Priority:** Must Have

The system shall exclude inactive or suspended staff from new booking eligibility.

Existing appointments assigned to inactive staff must remain accessible for appropriate operational handling.

### FR-AVAIL-013 — Handle Staff Without a Schedule

**Priority:** Must Have

The system shall follow an explicit policy when a staff member has no configured working schedule.

The system must not assume unlimited availability.

## 7. Unavailable Periods

### FR-AVAIL-014 — Create Staff Unavailable Period

**Priority:** Must Have

The system shall allow authorized providers to record staff unavailable periods.

Acceptance criteria:

- Staff ownership is verified.
- Start and end times are valid.
- The unavailable interval is recorded.
- Affected availability is recalculated.

### FR-AVAIL-015 — Update Unavailable Period

**Priority:** Should Have

The system should allow authorized users to update existing unavailable periods.

### FR-AVAIL-016 — Delete or Cancel Unavailable Period

**Priority:** Should Have

The system should allow authorized users to remove or cancel an unavailable period where policy permits.

### FR-AVAIL-017 — View Unavailable Periods

**Priority:** Must Have

The system shall allow authorized providers to view unavailable periods associated with their staff.

### FR-AVAIL-018 — Support Recurring Unavailability

**Priority:** Could Have

The system may support recurring unavailable periods.

Examples:

- Regular breaks.
- Weekly personal commitments.
- Recurring leave patterns.

Recurring rules must be expanded or evaluated consistently when calculating availability.

### FR-AVAIL-019 — Validate Unavailable Periods

**Priority:** Must Have

The system shall validate unavailable-period definitions.

Acceptance criteria:

- Start time precedes end time.
- Required date and time values are present.
- Staff or provider association is valid.
- Invalid intervals are rejected.

### FR-AVAIL-020 — Identify Existing Booking Conflicts

**Priority:** Must Have

The system shall identify existing bookings affected by a newly created or updated unavailable period.

The system must not silently cancel or modify existing appointments.

## 8. Service-Based Availability

### FR-AVAIL-021 — Use Service Duration

**Priority:** Must Have

The system shall calculate appointment availability using the selected service's authoritative duration.

### FR-AVAIL-022 — Validate Service Status

**Priority:** Must Have

The system shall exclude inactive or otherwise ineligible services from new booking availability.

### FR-AVAIL-023 — Validate Service-Staff Assignment

**Priority:** Must Have

The system shall consider staff-service assignments when calculating eligible appointment slots.

### FR-AVAIL-024 — Support Service-Specific Scheduling Rules

**Priority:** Could Have

The system may support service-specific scheduling restrictions.

Potential rules:

- Minimum advance booking time.
- Maximum advance booking period.
- Service-specific buffers.
- Special operating hours.
- Required staff capabilities.

These rules require explicit approval.

### FR-AVAIL-025 — Handle Service Duration Changes

**Priority:** Must Have

The system shall apply updated service duration to future availability calculations without silently changing existing appointments.

## 9. Appointment Slot Generation

### FR-AVAIL-026 — Generate Available Slots

**Priority:** Must Have

The backend shall generate candidate appointment slots based on applicable scheduling rules.

Acceptance criteria:

- Provider operating hours are considered.
- Staff working hours are considered.
- Staff unavailable periods are considered.
- Existing active bookings are considered.
- Service duration is considered.
- Supported appointment locations are considered.
- Only valid candidate slots are returned.

### FR-AVAIL-027 — Validate Slot Start Time

**Priority:** Must Have

The system shall reject appointment start times that fall outside eligible working periods.

### FR-AVAIL-028 — Validate Appointment End Time

**Priority:** Must Have

The system shall ensure the complete appointment interval fits within the eligible schedule.

A slot must not be offered merely because its start time falls within working hours.

### FR-AVAIL-029 — Configure Slot Intervals

**Priority:** Should Have

The system should support a consistent method for determining candidate start times.

Potential approaches include:

- Fixed intervals.
- Service-duration increments.
- Configurable scheduling intervals.

The final slot-generation strategy requires approval.

### FR-AVAIL-030 — Prevent Duplicate Slots

**Priority:** Must Have

The system shall avoid returning duplicate candidate slots for the same eligible resource and appointment conditions.

### FR-AVAIL-031 — Filter Slots by Selected Location

**Priority:** Must Have

The system shall return only slots eligible for the selected appointment location.

### FR-AVAIL-032 — Return Slot Time Information

**Priority:** Must Have

The system shall return sufficient time information for clients to display appointment slots correctly.

Responses should identify the appointment date and time with unambiguous timezone information.

## 10. Existing Booking Conflicts

### FR-AVAIL-033 — Exclude Requested Bookings

**Priority:** Must Have

The availability system shall consider `requested` bookings when determining whether a staff member is available, according to the approved reservation policy.

### FR-AVAIL-034 — Exclude Confirmed Bookings

**Priority:** Must Have

The availability system shall exclude intervals occupied by `confirmed` bookings.

### FR-AVAIL-035 — Release Cancelled Booking Intervals

**Priority:** Must Have

The system shall release an appointment interval from active availability restrictions when a booking is validly cancelled.

### FR-AVAIL-036 — Preserve Completed Booking History

**Priority:** Must Have

The system shall preserve completed appointments as historical records without treating them as future active reservations.

### FR-AVAIL-037 — Handle No-Show Bookings

**Priority:** Must Have

The system shall preserve no-show booking history and apply the approved scheduling policy to the associated appointment interval.

### FR-AVAIL-038 — Handle Concurrent Booking Requests

**Priority:** Must Have

The system shall prevent concurrent requests from successfully reserving overlapping appointment intervals for the same staff member.

### FR-AVAIL-039 — Revalidate Availability During Booking

**Priority:** Must Have

The backend shall revalidate availability immediately before accepting a booking.

Previously displayed availability must not be treated as proof that a slot is still available.

## 11. Location-Based Availability

### FR-AVAIL-040 — Validate Provider Location

**Priority:** Must Have

The system shall validate that the provider supports the selected appointment location.

### FR-AVAIL-041 — Validate Customer-Home Service Availability

**Priority:** Should Have

The system should validate that a provider and selected service support appointments at customer homes.

### FR-AVAIL-042 — Validate Event-Venue Service Availability

**Priority:** Should Have

The system should validate that a provider and selected service support event-venue appointments.

### FR-AVAIL-043 — Apply Location-Specific Staff Eligibility

**Priority:** Should Have

The system should consider staff capabilities and restrictions for different appointment locations.

### FR-AVAIL-044 — Consider Travel Restrictions

**Priority:** Could Have

The system may consider travel restrictions when determining availability for off-site appointments.

Potential factors:

- Provider-defined service areas.
- Travel distance.
- Travel duration.
- Required travel buffers.
- Staff location.

The geographic and travel-time model is not finalized.

## 12. Customer Availability Discovery

### FR-AVAIL-045 — View Available Dates

**Priority:** Must Have

The system shall allow customers to discover dates with eligible appointment availability.

### FR-AVAIL-046 — View Available Times

**Priority:** Must Have

The system shall allow customers to view available appointment times for a selected service, provider, and date.

### FR-AVAIL-047 — Select Appointment Location

**Priority:** Must Have

The system shall allow customers to select an eligible appointment location before final availability validation.

### FR-AVAIL-048 — Refresh Availability

**Priority:** Should Have

The system should allow clients to refresh availability when displayed slots may be outdated.

### FR-AVAIL-049 — Communicate Unavailability

**Priority:** Must Have

The system shall clearly communicate when no eligible slots are available.

### FR-AVAIL-050 — Avoid Exposing Internal Schedule Data

**Priority:** Must Have

Customer-facing availability responses shall not expose private staff schedules, personal unavailable-period reasons, or unrelated booking details.

## 13. Timezone and Date Handling

### FR-AVAIL-051 — Store Appointment Times in UTC

**Priority:** Must Have

The system shall persist appointment timestamps in UTC.

### FR-AVAIL-052 — Display Local Appointment Times

**Priority:** Must Have

The system shall display appointment times in the applicable provider or business timezone.

Asia/Kolkata is the default timezone.

### FR-AVAIL-053 — Use Explicit Timezone Information

**Priority:** Must Have

The system shall use unambiguous timezone information when accepting or returning appointment times.

### FR-AVAIL-054 — Handle Daylight Saving Time

**Priority:** Should Have

The system should support timezone-aware date and time calculations for locations that observe daylight saving time.

### FR-AVAIL-055 — Handle Date Boundaries

**Priority:** Must Have

The system shall correctly handle appointments crossing date boundaries and timezone conversions.

### FR-AVAIL-056 — Validate Past Appointment Times

**Priority:** Must Have

The system shall reject appointment slots that are no longer valid because their start time has passed, subject to the approved booking policy.

## 14. Availability Performance and Caching

### FR-AVAIL-057 — Return Availability Efficiently

**Priority:** Must Have

The system shall calculate and return availability efficiently enough to support the customer booking workflow.

Quantitative performance targets must be approved separately.

### FR-AVAIL-058 — Support Availability Caching

**Priority:** Could Have

The system may cache availability results where appropriate.

Acceptance criteria:

- Cached information is not treated as authoritative.
- Relevant schedule or booking changes invalidate or refresh affected results.
- Booking submission always performs backend validation.
- Cache failure does not bypass scheduling integrity.

### FR-AVAIL-059 — Avoid Duplicate Availability Queries

**Priority:** Should Have

The system should avoid unnecessary repeated availability calculations.

Potential optimizations include:

- Bounded date-range queries.
- Appropriate database indexes.
- Query optimization.
- Controlled caching.
- Efficient schedule evaluation.

### FR-AVAIL-060 — Support Availability Pagination or Date Ranges

**Priority:** Should Have

The system should limit availability queries to reasonable date ranges.

Large date-range requests must be controlled to avoid unnecessary database load.

## 15. Data Integrity and Concurrency

### FR-AVAIL-061 — Prevent Overlapping Active Bookings

**Priority:** Must Have

The database shall protect against overlapping active bookings assigned to the same staff member.

The proposed PostgreSQL implementation uses:

- The `btree_gist` extension.
- A timestamp range representing the appointment interval.
- An exclusion constraint preventing overlapping active intervals for the same staff member.

The constraint should apply to the booking statuses that reserve availability, generally `requested` and `confirmed`.

### FR-AVAIL-062 — Use Consistent Appointment Intervals

**Priority:** Must Have

The system should use half-open appointment intervals:

`[start_time, end_time)`

This allows one appointment to end at the same instant another appointment begins without treating the intervals as overlapping.

### FR-AVAIL-063 — Validate Booking Assignment Changes

**Priority:** Must Have

The backend shall revalidate availability when an appointment's staff assignment or time changes.

### FR-AVAIL-064 — Handle Database Conflict Errors

**Priority:** Must Have

The system shall handle database scheduling conflicts gracefully.

Acceptance criteria:

- Conflicts are detected.
- The booking operation does not partially succeed.
- The client receives a clear conflict response.
- The user can refresh availability and choose another slot.

### FR-AVAIL-065 — Maintain Schedule Consistency

**Priority:** Must Have

Availability calculations shall use consistent schedule, booking, and staff eligibility information.

## 16. Security and Authorization

### FR-AVAIL-066 — Enforce Provider Ownership

**Priority:** Must Have

Providers shall only manage availability belonging to their business.

### FR-AVAIL-067 — Enforce Staff Schedule Permissions

**Priority:** Must Have

Only authorized providers, staff members, or administrators may access or modify staff schedules.

### FR-AVAIL-068 — Protect Private Schedule Information

**Priority:** Must Have

The system shall prevent unauthorized disclosure of personal unavailable periods and private staff scheduling information.

### FR-AVAIL-069 — Validate Availability Requests

**Priority:** Must Have

The backend shall validate all availability request parameters.

Potential validation includes:

- Provider identity.
- Service identity.
- Appointment date.
- Location.
- Staff eligibility.
- Date-range limits.
- Timezone information.

### FR-AVAIL-070 — Audit Schedule Changes

**Priority:** Should Have

Important schedule changes should be auditable.

Potential events:

- Operating-hour changes.
- Staff schedule changes.
- Unavailable-period creation.
- Unavailable-period updates.
- Staff activation or deactivation.
- Appointment assignment changes.

## 17. Availability User Experience

### FR-AVAIL-071 — Display Clear Availability

**Priority:** Must Have

Customer-facing interfaces shall present available appointment dates and times clearly.

### FR-AVAIL-072 — Display Schedule Changes

**Priority:** Should Have

Provider-facing interfaces should communicate schedule updates and affected appointments.

### FR-AVAIL-073 — Display Loading Feedback

**Priority:** Must Have

Availability interfaces shall indicate when date or time options are being loaded.

### FR-AVAIL-074 — Display Conflict Feedback

**Priority:** Must Have

The system shall clearly communicate when a previously selected appointment slot is no longer available.

### FR-AVAIL-075 — Support Accessible Scheduling

**Priority:** Should Have

Scheduling interfaces should support keyboard navigation, readable labels, and accessible date and time selection.

## 18. Availability Requirement Dependencies

| Dependency | Affected requirements |
|---|---|
| Provider operating-hour model | FR-AVAIL-001 to FR-AVAIL-007 |
| Staff schedule model | FR-AVAIL-008 to FR-AVAIL-013 |
| Unavailable-period model | FR-AVAIL-014 to FR-AVAIL-020 |
| Service catalog | FR-AVAIL-021 to FR-AVAIL-025 |
| Slot generation rules | FR-AVAIL-026 to FR-AVAIL-032 |
| Booking lifecycle | FR-AVAIL-033 to FR-AVAIL-039 |
| Location eligibility | FR-AVAIL-040 to FR-AVAIL-044 |
| Customer discovery | FR-AVAIL-045 to FR-AVAIL-050 |
| Timezone configuration | FR-AVAIL-051 to FR-AVAIL-056 |
| Performance architecture | FR-AVAIL-057 to FR-AVAIL-060 |
| PostgreSQL integrity | FR-AVAIL-061 to FR-AVAIL-065 |
| Security and permissions | FR-AVAIL-066 to FR-AVAIL-070 |

## 19. Availability Requirement Verification

Availability requirements should be verified through:

- Backend unit tests.
- Backend integration tests.
- PostgreSQL constraint tests.
- Availability API tests.
- Booking concurrency tests.
- Timezone conversion tests.
- Staff schedule tests.
- Service duration tests.
- Location eligibility tests.
- Angular booking workflow tests.
- Flutter booking workflow tests when mobile booking is introduced.
- Performance tests.

Important scenarios include:

1. Provider configures operating hours.
2. Staff schedule limits available appointment times.
3. Staff unavailable periods remove affected slots.
4. Business closures remove affected availability.
5. Service duration determines appointment end time.
6. Existing requested bookings block relevant intervals.
7. Existing confirmed bookings block relevant intervals.
8. Cancelled bookings release eligible intervals.
9. Inactive staff are excluded from new availability.
10. Unsupported locations are rejected.
11. Timezone conversion displays correct local appointment times.
12. Two concurrent requests cannot reserve overlapping active intervals for the same staff member.
13. A previously displayed slot is rejected if it becomes unavailable before booking submission.
14. Schedule changes preserve existing appointment records.

Concurrency tests must use PostgreSQL when verifying PostgreSQL-specific exclusion constraints. A substitute database may not reproduce the same behavior.

## 20. Open Decisions

The following availability decisions require approval:

| Decision | Consideration |
|---|---|
| Slot interval | Fixed increments or service-duration-based |
| Schedule model | Provider-level, staff-level, or both |
| Staff assignment | Mandatory, optional, or automatic |
| Provider capacity | Whether provider-level bookings can exist without staff assignment |
| Buffer time | Before or after appointments |
| Break management | Provider-managed or staff-managed |
| Recurring schedules | Supported recurrence patterns |
| Overnight hours | Representation and validation |
| Booking horizon | How far into the future customers can book |
| Advance notice | Minimum time before appointment |
| Requested booking expiry | How long a request reserves availability |
| Cancellation behavior | When a cancelled booking releases availability |
| Rescheduling | Slot replacement and conflict handling |
| Location eligibility | Provider, home, and event coverage rules |
| Travel time | Whether off-site travel affects scheduling |
| Caching | Whether and how availability is cached |
| Timezone policy | Provider timezone configuration and updates |

## 21. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/staff-requirements.md`
- `technical/requirements/service-catalog-requirements.md`
- `technical/requirements/booking-requirements.md`
- `technical/domain/availability-and-scheduling.md`
- `technical/domain/booking-domain.md`
- `technical/domain/booking-lifecycle.md`
- `technical/domain/booking-locations.md`
- `technical/backend/booking-and-availability-logic.md`
- `technical/api/availability-endpoints.md`
- `technical/api/booking-endpoints.md`
- `technical/database/constraints-and-integrity.md`
- `technical/database/indexing-strategy.md`
- `technical/testing/performance-testing.md`

## 22. Maintenance

Availability requirements should be reviewed when:

- Provider operating-hour policies change.
- Staff scheduling capabilities expand.
- Service duration rules change.
- Appointment location options expand.
- Booking lifecycle rules change.
- Staff assignment policies change.
- Timezone handling changes.
- Scheduling performance requirements change.

Approved changes should be reflected in domain documentation, API contracts, database constraints, application workflows, and automated tests.

## 23. Baseline Principle

Availability is a calculated representation of whether a service can be delivered under the current business, staff, booking, and location constraints.

The system must follow these principles:

1. Backend availability calculations are authoritative.
2. Displayed slots are not guaranteed reservations.
3. Booking creation must revalidate availability.
4. Concurrent requests must not create overlapping active appointments for the same staff member.
5. Existing bookings must be preserved when schedules change.
6. Timezone handling must remain consistent across all clients.
7. Database constraints must protect critical scheduling integrity.

The availability system must prioritize correctness and booking integrity over optimistic slot presentation.