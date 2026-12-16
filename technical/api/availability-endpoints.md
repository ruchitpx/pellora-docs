# Availability Endpoints

## 1. Purpose

This document describes the REST API endpoints responsible for managing and retrieving provider and staff availability in Pellora.

Availability determines when a provider or staff member can accept customer bookings.

The availability API supports:

- Provider operating hours.
- Staff working schedules.
- Date-specific availability.
- Breaks and unavailable periods.
- Available appointment slots.
- Service-duration calculations.
- Booking conflict prevention.
- Availability validation during booking creation.

The backend is the authoritative source for availability.

Angular and Flutter applications must never independently determine whether a time slot can be booked.

## 2. Availability architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Availability API"]
    B --> C["Authentication and Permissions"]
    C --> D["Availability Service"]
    D --> E["Provider Schedule"]
    D --> F["Staff Schedule"]
    D --> G["Existing Bookings"]
    D --> H["Service Duration"]
    E --> I["Availability Calculation"]
    F --> I
    G --> I
    H --> I
    I --> J["Available Time Slots"]
    J --> A
```

Availability calculations must consider all relevant scheduling constraints.

These include:

- Provider operating hours.
- Staff working hours.
- Staff service assignments.
- Existing active bookings.
- Breaks and blocked periods.
- Service duration.
- Booking location requirements.
- Configured booking buffers.
- Provider timezone.

## 3. Core scheduling concepts

### 3.1 Provider availability

Provider availability defines the periods during which a provider operates.

Example:

| Day | Opening time | Closing time |
|---|---|---|
| Monday | 09:00 | 18:00 |
| Tuesday | 09:00 | 18:00 |
| Wednesday | 09:00 | 18:00 |
| Thursday | 09:00 | 18:00 |
| Friday | 09:00 | 18:00 |
| Saturday | 10:00 | 16:00 |
| Sunday | Closed | Closed |

These are illustrative business hours.

### 3.2 Staff availability

Staff availability defines the working periods of individual staff members.

A staff member may have a schedule different from the provider's overall operating hours.

### 3.3 Available slots

An available slot is a time interval that satisfies the scheduling rules for the requested service, provider, staff member, and location.

A displayed slot is not a reservation.

The backend must validate availability again when a booking is submitted.

### 3.4 Unavailable periods

Unavailable periods represent times when bookings should not be accepted.

Examples include:

- Lunch breaks.
- Personal leave.
- Holidays.
- Provider closures.
- Staff leave.
- Maintenance periods.
- Manually blocked times.

## 4. Timezone conventions

Pellora stores timestamps in UTC.

Availability schedules should be interpreted using the relevant provider or business timezone.

The default business timezone is:

```text
Asia/Kolkata
```

API requirements:

- Accept dates in ISO 8601-compatible formats.
- Include timezone information when transmitting timestamps.
- Store appointment timestamps in UTC.
- Calculate local operating hours in the relevant business timezone.
- Return timezone information with availability results.
- Handle daylight-saving transitions for supported timezones.

Example timestamp:

```text
2026-12-17T09:00:00+05:30
```

The backend must use timezone-aware datetime operations.

A client must not assume that every provider operates in the customer's device timezone.

## 5. Endpoint overview

The following endpoint paths are proposed API contracts.

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| GET | `/providers/{id}/availability/` | Retrieve provider availability | Public or authenticated |
| GET | `/providers/{id}/available-slots/` | Retrieve available slots | Public or authenticated |
| GET | `/providers/me/availability/` | Retrieve own availability configuration | Provider authorization |
| PUT | `/providers/me/availability/` | Replace provider weekly schedule | Provider authorization |
| GET | `/providers/me/staff/{id}/availability/` | Retrieve staff schedule | Provider authorization |
| PUT | `/providers/me/staff/{id}/availability/` | Replace staff schedule | Provider authorization |
| POST | `/providers/me/availability/blocks/` | Create unavailable period | Provider authorization |
| GET | `/providers/me/availability/blocks/` | List unavailable periods | Provider authorization |
| PATCH | `/providers/me/availability/blocks/{id}/` | Update unavailable period | Provider authorization |
| DELETE | `/providers/me/availability/blocks/{id}/` | Remove unavailable period | Provider authorization |

The final endpoint design should reflect the implemented availability model.

## 6. Retrieve public provider availability

### Endpoint

```http
GET /api/v1/providers/{id}/availability/
```

### Purpose

Returns public scheduling information for a provider.

### Example request

```http
GET /api/v1/providers/201/availability/?date=2026-12-17
```

### Example response

```json
{
  "success": true,
  "data": {
    "provider_id": 201,
    "date": "2026-12-17",
    "timezone": "Asia/Kolkata",
    "is_open": true,
    "opening_time": "09:00",
    "closing_time": "18:00"
  }
}
```

### Requirements

- Return only publicly accessible scheduling information.
- Validate provider existence and visibility.
- Interpret the requested date in the provider timezone.
- Account for provider closures and special operating hours.
- Avoid exposing private staff information.

## 7. Retrieve available appointment slots

### Endpoint

```http
GET /api/v1/providers/{id}/available-slots/
```

### Purpose

Returns possible appointment slots for a selected provider and service.

### Example request

```http
GET /api/v1/providers/201/available-slots/?service_id=501&date=2026-12-17
```

Optional staff selection:

```http
GET /api/v1/providers/201/available-slots/?service_id=501&staff_id=401&date=2026-12-17
```

### Example response

```json
{
  "success": true,
  "data": {
    "provider_id": 201,
    "service_id": 501,
    "date": "2026-12-17",
    "timezone": "Asia/Kolkata",
    "duration_minutes": 60,
    "available_slots": [
      {
        "start_time": "2026-12-17T09:00:00+05:30",
        "end_time": "2026-12-17T10:00:00+05:30"
      },
      {
        "start_time": "2026-12-17T10:00:00+05:30",
        "end_time": "2026-12-17T11:00:00+05:30"
      },
      {
        "start_time": "2026-12-17T11:00:00+05:30",
        "end_time": "2026-12-17T12:00:00+05:30"
      }
    ]
  }
}
```

The returned slots are illustrative.

Actual slots depend on provider schedules, staff schedules, bookings, service duration, and other applicable constraints.

### Query parameters

| Parameter | Required | Description |
|---|---|---|
| `service_id` | Yes | Selected service |
| `date` | Yes | Requested local calendar date |
| `staff_id` | No | Preferred staff member |
| `location_type` | No | Requested booking location |
| `location_id` | No | Provider location, where applicable |

### Requirements

- Validate provider and service relationship.
- Confirm service is active.
- Validate selected staff eligibility.
- Calculate duration using backend service data.
- Exclude existing booking conflicts.
- Exclude unavailable periods.
- Respect provider operating hours.
- Apply location-specific constraints.
- Return timezone-aware slot values.

## 8. Retrieve provider schedule configuration

### Endpoint

```http
GET /api/v1/providers/me/availability/
```

### Purpose

Returns the weekly operating schedule configured by the authenticated provider.

### Example response

```json
{
  "success": true,
  "data": {
    "timezone": "Asia/Kolkata",
    "weekly_schedule": [
      {
        "day": "monday",
        "is_open": true,
        "start_time": "09:00",
        "end_time": "18:00"
      },
      {
        "day": "tuesday",
        "is_open": true,
        "start_time": "09:00",
        "end_time": "18:00"
      },
      {
        "day": "sunday",
        "is_open": false,
        "start_time": null,
        "end_time": null
      }
    ]
  }
}
```

### Requirements

- Require provider authorization.
- Verify provider ownership.
- Return configured operating hours.
- Include the provider timezone.
- Handle providers without a configured schedule.

## 9. Update provider schedule

### Endpoint

```http
PUT /api/v1/providers/me/availability/
```

### Purpose

Replaces the provider's weekly operating schedule.

### Example request

```json
{
  "timezone": "Asia/Kolkata",
  "weekly_schedule": [
    {
      "day": "monday",
      "is_open": true,
      "start_time": "09:00",
      "end_time": "18:00"
    },
    {
      "day": "tuesday",
      "is_open": true,
      "start_time": "09:00",
      "end_time": "18:00"
    },
    {
      "day": "sunday",
      "is_open": false,
      "start_time": null,
      "end_time": null
    }
  ]
}
```

### Requirements

- Require provider authorization.
- Validate timezone.
- Validate weekday values.
- Validate opening and closing times.
- Reject invalid or overlapping schedule intervals.
- Define how existing bookings are affected.
- Preserve historical booking information.
- Record schedule changes.

Changing operating hours must not silently cancel confirmed bookings.

If a proposed schedule conflicts with existing appointments, the backend should reject the conflicting change or require an explicit resolution workflow.

## 10. Retrieve staff availability

### Endpoint

```http
GET /api/v1/providers/me/staff/{id}/availability/
```

### Purpose

Returns the working schedule of a staff member.

### Example response

```json
{
  "success": true,
  "data": {
    "staff_id": 401,
    "timezone": "Asia/Kolkata",
    "weekly_schedule": [
      {
        "day": "monday",
        "is_available": true,
        "start_time": "10:00",
        "end_time": "18:00"
      },
      {
        "day": "tuesday",
        "is_available": true,
        "start_time": "10:00",
        "end_time": "18:00"
      }
    ]
  }
}
```

### Requirements

- Verify provider ownership.
- Verify staff belongs to the provider.
- Return only authorized schedule information.
- Apply the staff status rules.
- Include the relevant timezone.

## 11. Update staff availability

### Endpoint

```http
PUT /api/v1/providers/me/staff/{id}/availability/
```

### Purpose

Updates the working schedule for a specific staff member.

### Example request

```json
{
  "weekly_schedule": [
    {
      "day": "monday",
      "is_available": true,
      "start_time": "10:00",
      "end_time": "18:00"
    },
    {
      "day": "tuesday",
      "is_available": true,
      "start_time": "10:00",
      "end_time": "18:00"
    }
  ]
}
```

### Requirements

- Verify provider ownership.
- Verify staff membership.
- Validate schedule intervals.
- Respect provider operating hours.
- Check existing bookings before applying changes.
- Record schedule changes.
- Avoid silently invalidating confirmed appointments.

Staff schedules should be constrained by provider operating hours unless the business rules explicitly support exceptions.

## 12. Create unavailable period

### Endpoint

```http
POST /api/v1/providers/me/availability/blocks/
```

### Purpose

Creates an unavailable period for a provider or staff member.

Examples include:

- Breaks.
- Leave.
- Holidays.
- Personal appointments.
- Temporary closures.

### Example request

```json
{
  "staff_id": 401,
  "start_time": "2026-12-17T13:00:00+05:30",
  "end_time": "2026-12-17T14:00:00+05:30",
  "reason": "Lunch break"
}
```

A provider-wide block may omit `staff_id` when the implementation supports provider-level blocks.

### Example response

```json
{
  "success": true,
  "message": "Unavailable period created successfully.",
  "data": {
    "id": 701,
    "staff_id": 401,
    "start_time": "2026-12-17T07:30:00Z",
    "end_time": "2026-12-17T08:30:00Z",
    "reason": "Lunch break"
  }
}
```

### Requirements

- Require provider authorization.
- Validate staff ownership when a staff member is specified.
- Validate start and end timestamps.
- Require the end time to be later than the start time.
- Prevent invalid overlapping blocks according to policy.
- Check existing bookings.
- Protect private block reasons from public exposure.
- Record the operation.

The backend should use UTC for persisted timestamps.

## 13. List unavailable periods

### Endpoint

```http
GET /api/v1/providers/me/availability/blocks/
```

### Purpose

Returns unavailable periods associated with the authenticated provider.

### Example request

```http
GET /api/v1/providers/me/availability/blocks/?date=2026-12-17&staff_id=401
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 701,
      "staff_id": 401,
      "start_time": "2026-12-17T07:30:00Z",
      "end_time": "2026-12-17T08:30:00Z",
      "reason": "Lunch break"
    }
  ]
}
```

### Requirements

- Verify provider ownership.
- Apply date and staff filters.
- Use pagination if necessary.
- Avoid exposing private scheduling information publicly.

## 14. Update unavailable period

### Endpoint

```http
PATCH /api/v1/providers/me/availability/blocks/{id}/
```

### Purpose

Updates an existing unavailable period.

### Example request

```json
{
  "start_time": "2026-12-17T13:30:00+05:30",
  "end_time": "2026-12-17T14:30:00+05:30"
}
```

### Requirements

- Verify provider ownership.
- Validate updated timestamps.
- Check existing booking conflicts.
- Preserve historical audit information.
- Reject invalid time intervals.
- Record the change.

## 15. Delete unavailable period

### Endpoint

```http
DELETE /api/v1/providers/me/availability/blocks/{id}/
```

### Purpose

Removes an unavailable period from the scheduling configuration.

### Example response

```json
{
  "success": true,
  "message": "Unavailable period removed successfully."
}
```

The backend should verify ownership and ensure that removal does not violate scheduling rules.

## 16. Available slot calculation

The availability service must calculate slots using authoritative backend data.

A simplified calculation process is:

1. Retrieve the provider.
2. Validate provider eligibility.
3. Retrieve the selected service.
4. Validate service ownership and status.
5. Retrieve the provider operating schedule.
6. Retrieve eligible staff members.
7. Apply staff working schedules.
8. Retrieve existing active bookings.
9. Retrieve unavailable periods.
10. Apply service duration and configured buffers.
11. Apply location constraints.
12. Generate candidate time intervals.
13. Remove conflicting intervals.
14. Return valid candidate slots.

The calculation must account for the full appointment interval, not just its start time.

## 17. Booking conflict prevention

Availability retrieval is informational.

A slot may become unavailable after the customer retrieves it.

Therefore, booking creation must revalidate availability inside a transaction.

Pellora uses PostgreSQL as its primary database.

A PostgreSQL exclusion constraint using `btree_gist` should prevent overlapping active bookings for the same staff member.

The constraint should consider the relevant active booking statuses, typically:

- `requested`
- `confirmed`

The final implementation must define the precise conflict rules.

A simplified interval-overlap condition is:

```text
new_start < existing_end
AND
new_end > existing_start
```

Intervals should use consistent boundary semantics, preferably half-open intervals such as `[start, end)` so adjacent appointments can meet without overlapping.

The backend must handle database constraint violations and return a suitable availability conflict response.

## 18. Booking locations and availability

Pellora supports:

| Location | Availability consideration |
|---|---|
| `at_provider` | Provider location and operating hours |
| `at_customer_home` | Staff availability and service-area rules |
| `at_event_venue` | Staff availability and event-location requirements |

The backend must verify that the service supports the requested location.

For travel-based bookings, additional constraints may eventually include:

- Travel time.
- Distance.
- Service area.
- Location-specific pricing.
- Travel buffers.

Maps integration is planned for a future phase.

## 19. Availability caching

Availability results may be cached to improve performance.

However:

- Cache entries must have a controlled lifetime.
- Schedule changes must invalidate affected entries.
- Booking creation must never rely solely on cached availability.
- Cache keys must include relevant provider, service, staff, date, and location parameters.
- Cached results must not expose private staff schedules.

The database and booking validation service remain authoritative.

## 20. Error handling

Example response when a requested time is no longer available:

```json
{
  "success": false,
  "error": {
    "code": "slot_unavailable",
    "message": "The selected appointment time is no longer available."
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `provider_not_found` | Provider does not exist |
| `service_not_found` | Service does not exist |
| `staff_not_found` | Staff member does not exist |
| `provider_not_active` | Provider cannot accept bookings |
| `service_not_active` | Service is inactive |
| `staff_not_available` | Staff member is unavailable |
| `invalid_schedule` | Schedule configuration is invalid |
| `invalid_time_range` | Start and end times are invalid |
| `slot_unavailable` | Requested time conflicts with availability |
| `invalid_location_type` | Unsupported booking location |
| `validation_error` | Submitted data is invalid |

Error responses should follow the shared Pellora API error structure.

## 21. Security requirements

Availability endpoints must enforce:

- Authentication for provider management operations.
- Provider ownership checks.
- Staff ownership checks.
- Server-side schedule validation.
- Input validation.
- Rate limiting for public slot searches.
- Protection of private staff information.
- Audit logging for schedule changes.
- HTTPS outside local development.

Public availability responses should contain only the information necessary for customer booking.

## 22. Testing checklist

### Provider schedules

- [ ] Weekly schedules can be retrieved.
- [ ] Valid schedule updates succeed.
- [ ] Invalid time intervals are rejected.
- [ ] Provider timezone is respected.
- [ ] Existing bookings are protected during schedule changes.

### Staff schedules

- [ ] Staff schedules are scoped to the correct provider.
- [ ] Inactive staff cannot receive new bookings.
- [ ] Staff schedules respect provider operating hours.
- [ ] Staff ownership checks are enforced.

### Unavailable periods

- [ ] Unavailable periods can be created.
- [ ] Invalid intervals are rejected.
- [ ] Existing bookings are checked.
- [ ] Private reasons are not exposed publicly.
- [ ] Updates and deletions are authorized.

### Available slots

- [ ] Service duration is applied correctly.
- [ ] Existing bookings are excluded.
- [ ] Staff breaks are excluded.
- [ ] Provider closures are respected.
- [ ] Location requirements are validated.
- [ ] Timezone conversions are correct.
- [ ] Stale availability cannot bypass booking validation.

### Concurrency

- [ ] Simultaneous booking requests are tested.
- [ ] Overlapping active bookings are rejected.
- [ ] PostgreSQL exclusion constraints are verified.
- [ ] Constraint violations are translated into appropriate API errors.

Concurrency tests that depend on PostgreSQL-specific constraints must run against PostgreSQL rather than relying only on SQLite.

## 23. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Provider Endpoints](provider-endpoints.md)
- [Staff Endpoints](staff-endpoints.md)
- [Service Endpoints](service-endpoints.md)
- [Booking Endpoints](booking-endpoints.md)
- [Request and Response Format](request-and-response-format.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Database Constraints and Integrity](../database/constraints-and-integrity.md)
- [Database Availability Data Model](../database/availability-data-model.md)
- [Maps and Location Integration](../integrations/maps-and-location-integration.md)

---

**Document status:** Availability API specification.

**Important:** Endpoint paths, schedule structures, slot-generation behavior, buffers, and availability policies are proposed contracts. Finalize them against the implemented scheduling model and PostgreSQL booking-conflict rules.