# Booking and Availability Logic

## 1. Overview

Booking and availability management are core features of Pellora.

Customers must be able to:

- Browse available services.
- Select a business.
- Select a service.
- Select a staff member or available provider.
- Choose a booking location.
- Select a date and time.
- Create a booking.
- Track booking status.
- Cancel or reschedule bookings according to business rules.

Providers must be able to:

- Configure working hours.
- Manage staff schedules.
- Configure service durations.
- Set availability.
- Manage time off.
- Review incoming bookings.
- Confirm or reject booking requests.
- Complete bookings.

All booking and availability rules must be enforced by the backend.

---

## 2. Booking Architecture

The booking system is implemented through the Django applications:

```text
apps/
├── bookings/
├── availability/
├── businesses/
└── catalog/
```

### Responsibilities

| Application | Responsibility |
|---|---|
| Bookings | Booking creation and lifecycle |
| Availability | Working hours and available time slots |
| Businesses | Business and staff information |
| Catalog | Services, durations, and pricing |

The booking application coordinates with availability and catalog services to validate booking requests.

---

## 3. Booking Flow

```mermaid
flowchart TD
    A["Customer Opens Pellora"] --> B["Search Businesses"]
    B --> C["Select Business"]
    C --> D["Select Service"]
    D --> E["Select Staff or Any Available Staff"]
    E --> F["Select Location"]
    F --> G["Select Date"]
    G --> H["Check Available Slots"]
    H --> I{"Slots Available?"}
    I -->|No| J["Choose Another Date or Time"]
    J --> H
    I -->|Yes| K["Select Time Slot"]
    K --> L["Submit Booking"]
    L --> M["Backend Revalidates Availability"]
    M --> N{"Booking Valid?"}
    N -->|No| O["Return Validation or Conflict Error"]
    N -->|Yes| P["Create Booking"]
    P --> Q["Send Notifications"]
    Q --> R["Booking Confirmation or Request"]
```

Availability shown to customers is indicative.

The backend must validate availability again when the booking is submitted.

---

## 4. Booking Data Model

The primary booking model should contain:

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Unique booking identifier |
| `customer` | Foreign Key | Customer who created the booking |
| `business` | Foreign Key | Selected business |
| `service` | Foreign Key | Selected service |
| `staff` | Foreign Key | Assigned staff member |
| `booking_date` | Date | Business-local booking date |
| `start_at` | DateTime | Booking start timestamp |
| `end_at` | DateTime | Booking end timestamp |
| `status` | Choice | Current booking status |
| `location_type` | Choice | Booking location |
| `address` | Text/Foreign Key | Booking address where applicable |
| `price` | Decimal | Price snapshot |
| `notes` | Text | Customer notes |
| `created_at` | DateTime | Creation timestamp |
| `updated_at` | DateTime | Last update timestamp |

Use UUIDs or another consistent identifier strategy across the application.

### Important Design Rules

- Store timestamps as timezone-aware values.
- Store timestamps in UTC.
- Preserve the business timezone for interpreting booking dates.
- Save the agreed price at booking creation.
- Preserve the service name and duration as historical snapshots where required.
- Do not rely on the current service price to display historical bookings.

---

## 5. Booking Status Lifecycle

Pellora uses the following booking statuses:

```text
requested
confirmed
completed
cancelled
no_show
```

### Status Definitions

| Status | Description |
|---|---|
| Requested | Booking submitted and awaiting provider action |
| Confirmed | Provider accepted the booking |
| Completed | Service was delivered |
| Cancelled | Booking was cancelled |
| No Show | Customer did not attend |

### Status Flow

```mermaid
stateDiagram-v2
    [*] --> requested
    requested --> confirmed
    requested --> cancelled
    confirmed --> completed
    confirmed --> cancelled
    confirmed --> no_show
```

The backend must validate every status transition.

For example:

- A completed booking cannot return to requested.
- A cancelled booking cannot be completed.
- A customer cannot directly mark a booking as completed.
- Only authorized users can confirm or reject booking requests.

A rejected request may be represented by the `cancelled` status with an appropriate cancellation reason, unless a separate `rejected` status is introduced later.

---

## 6. Booking Location Types

Pellora supports three booking locations:

```text
at_provider
at_customer_home
at_event_venue
```

### Location Definitions

| Location | Description |
|---|---|
| At Provider | Customer visits the provider's studio or business location |
| At Customer Home | Provider visits the customer's home |
| At Event Venue | Provider delivers services at an event venue |

### Location Validation

For `at_provider`:

- Business location must exist.
- Business must support the selected service at that location.

For `at_customer_home`:

- Customer address must be provided.
- Provider must support home visits.
- Service area restrictions must be checked.

For `at_event_venue`:

- Event venue address must be provided.
- Provider must support event bookings.
- Additional scheduling or travel requirements may apply.

Location validation belongs in backend services.

---

## 7. Availability Data Model

Availability depends on several data sources.

| Model | Purpose |
|---|---|
| WorkingHours | Regular business or staff working hours |
| StaffAvailability | Staff-specific availability |
| TimeOff | Staff leave and unavailable periods |
| ScheduleException | Special working-hour changes |
| Booking | Existing appointments |
| Service | Service duration and requirements |

### Working Hours Example

| Day | Start | End |
|---|---|---|
| Monday | 09:00 | 18:00 |
| Tuesday | 09:00 | 18:00 |
| Wednesday | 09:00 | 18:00 |
| Thursday | 09:00 | 18:00 |
| Friday | 09:00 | 18:00 |
| Saturday | 10:00 | 16:00 |
| Sunday | Closed | Closed |

Working hours may differ by business location and staff member.

---

## 8. Availability Calculation

Availability must consider:

1. Business working hours.
2. Staff working hours.
3. Staff-specific availability.
4. Staff time off.
5. Schedule exceptions.
6. Existing active bookings.
7. Service duration.
8. Buffer time.
9. Booking location.
10. Minimum booking notice.
11. Maximum advance booking period.

A time slot is available only when all applicable rules are satisfied.

### Example

Assume:

```text
Business hours: 09:00 - 18:00
Staff hours:    10:00 - 17:00
Service duration: 60 minutes
Buffer time: 15 minutes
Existing booking: 13:00 - 14:00
```

Possible availability:

```text
10:00 - 11:15
11:15 - 12:30
12:30 - 13:00  Not enough time
13:00 - 14:00  Existing booking
14:00 - 15:15
15:15 - 16:30
```

Actual slot generation should follow the configured slot interval and booking rules.

The example illustrates duration and buffer handling rather than a fixed Pellora scheduling algorithm.

---

## 9. Slot Generation

The backend should generate available slots based on:

- Requested date.
- Business timezone.
- Staff working hours.
- Service duration.
- Buffer duration.
- Existing bookings.
- Availability exceptions.

Example API:

```http
GET /api/v1/availability/slots/
```

Query parameters:

```text
business_id
service_id
staff_id
date
location_type
```

Example:

```http
GET /api/v1/availability/slots/?business_id=10&service_id=25&staff_id=5&date=2026-12-20&location_type=at_provider
```

Example response:

```json
{
  "success": true,
  "message": "Available slots retrieved successfully.",
  "data": {
    "date": "2026-12-20",
    "timezone": "Asia/Kolkata",
    "slots": [
      {
        "start_at": "2026-12-20T04:30:00Z",
        "end_at": "2026-12-20T05:45:00Z",
        "display_start": "10:00",
        "display_end": "11:15",
        "staff_id": 5,
        "available": true
      }
    ]
  }
}
```

The UTC timestamps and display times represent the same interval in the business timezone.

---

## 10. Booking Creation

Endpoint:

```http
POST /api/v1/bookings/
```

Example request:

```json
{
  "business": 10,
  "service": 25,
  "staff": 5,
  "booking_date": "2026-12-20",
  "start_at": "2026-12-20T04:30:00Z",
  "location_type": "at_provider",
  "notes": "Please confirm the appointment."
}
```

### Booking Creation Process

1. Authenticate the customer.
2. Validate the business.
3. Validate the service.
4. Validate the staff member.
5. Validate staff-service assignment.
6. Validate booking location.
7. Calculate the end timestamp using service duration and applicable buffers.
8. Validate working hours.
9. Validate time off and schedule exceptions.
10. Check existing bookings.
11. Start a database transaction.
12. Recheck critical booking constraints.
13. Create the booking.
14. Save price and service snapshots.
15. Record booking status history.
16. Commit the transaction.
17. Schedule notifications.

Never trust the frontend to supply the final booking price or end timestamp.

The backend must calculate these values.

---

## 11. Preventing Double Booking

Preventing overlapping bookings is one of the most important requirements.

Two customers must not be able to reserve overlapping time periods for the same staff member.

### Application-Level Validation

Before creating a booking, check for overlapping active bookings.

Two intervals overlap when:

```text
existing_start < new_end
AND
existing_end > new_start
```

Example Django query:

```python
Booking.objects.filter(
    staff=staff,
    start_at__lt=new_end,
    end_at__gt=new_start,
    status__in=["requested", "confirmed"],
).exists()
```

### Database-Level Protection

Application-level validation alone is insufficient because two requests may execute simultaneously.

Use PostgreSQL exclusion constraints to prevent overlapping active bookings.

A recommended approach is:

- Enable the PostgreSQL `btree_gist` extension.
- Use a timestamp range for booking intervals.
- Exclude overlapping ranges for the same staff member.
- Apply the constraint only to active booking statuses.
- Ensure cancelled bookings no longer block availability.

Conceptual SQL:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings_booking
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING gist (
    staff_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (
    status IN ('requested', 'confirmed')
);
```

The exact table and column names must match the actual Django schema.

The `[)` interval convention treats the start as inclusive and the end as exclusive, allowing one appointment to start exactly when another ends.

### Conflict Handling

When a database exclusion constraint rejects a booking:

- Roll back the transaction.
- Convert the database conflict into a controlled application response.
- Return HTTP `409 Conflict`.
- Ask the customer to select another slot.

---

## 12. Database Transactions

Booking creation must use database transactions.

Example:

```python
from django.db import transaction


@transaction.atomic
def create_booking(data):
    # Validate business and service.
    # Calculate booking interval.
    # Validate availability.
    # Create booking.
    # Create booking status history.
    # Return booking.
    pass
```

This is a structural example. The actual service should handle database conflicts and avoid catching database exceptions inside a broken transaction.

### Transaction Guidelines

- Keep transactions as short as possible.
- Avoid external API calls inside database transactions.
- Use database constraints for critical integrity rules.
- Handle concurrent booking requests.
- Use `transaction.on_commit()` to schedule post-commit work.
- Ensure failed booking creation does not leave partial records.

---

## 13. Staff Selection

Customers may select:

1. A specific staff member.
2. Any available staff member.

For automatic assignment:

- Identify eligible staff members.
- Check service qualifications.
- Check availability.
- Apply business assignment rules.
- Assign one eligible staff member.
- Revalidate availability during booking creation.

The backend must perform final assignment.

Do not let the client randomly select a staff member without server-side validation.

---

## 14. Booking Cancellation

Endpoint:

```http
POST /api/v1/bookings/{booking_id}/cancel/
```

Example request:

```json
{
  "reason": "Customer requested cancellation."
}
```

### Cancellation Rules

- Customer may cancel their own eligible booking.
- Provider may cancel bookings belonging to their business.
- Staff may cancel only when explicitly permitted.
- Completed bookings cannot be cancelled through the normal workflow.
- Cancellation policy must be validated.
- Cancellation reason should be recorded.
- Booking status history must be updated.

Cancelled bookings should release the corresponding availability interval.

---

## 15. Booking Rescheduling

Rescheduling changes the booking date, time, or assigned staff member.

Endpoint:

```http
POST /api/v1/bookings/{booking_id}/reschedule/
```

Example request:

```json
{
  "start_at": "2026-12-21T05:30:00Z",
  "staff_id": 6,
  "reason": "Customer requested a new appointment time."
}
```

### Rescheduling Rules

1. Validate the existing booking.
2. Check whether rescheduling is permitted.
3. Validate the new staff member.
4. Calculate the new booking interval.
5. Validate new availability.
6. Apply the change within a transaction.
7. Preserve booking history.
8. Record the rescheduling reason.
9. Trigger notifications after commit.

The old booking interval must not remain blocked after a successful reschedule.

---

## 16. Booking Confirmation

Endpoint:

```http
POST /api/v1/bookings/{booking_id}/confirm/
```

### Confirmation Rules

- Only authorized business users may confirm.
- Booking must be in `requested` status.
- The assigned staff member must remain eligible.
- Any required availability conditions must be satisfied.
- Booking status history must be recorded.
- Customer must receive a notification.

The confirmation operation should be safe against repeated requests.

---

## 17. Booking Completion

Endpoint:

```http
POST /api/v1/bookings/{booking_id}/complete/
```

### Completion Rules

- Only authorized provider or staff users may complete a booking.
- Booking must be confirmed.
- Completion time should be recorded.
- Booking status history must be updated.
- Review eligibility may be enabled after completion.

A customer should not be able to mark a booking completed unless a separate verification workflow is implemented.

---

## 18. Booking Status History

Every important booking status change should be recorded.

Recommended fields:

| Field | Description |
|---|---|
| `booking` | Related booking |
| `previous_status` | Previous status |
| `new_status` | New status |
| `changed_by` | User who made the change |
| `reason` | Reason for the change |
| `created_at` | Change timestamp |

This provides an audit trail.

Do not overwrite historical status changes.

---

## 19. Notifications

Booking events may trigger notifications.

| Event | Recipient |
|---|---|
| Booking requested | Provider |
| Booking confirmed | Customer |
| Booking cancelled | Customer and provider |
| Booking rescheduled | Customer and provider |
| Booking completed | Customer |
| Upcoming booking reminder | Customer and provider |

Notifications should be scheduled after the database transaction commits.

Use background tasks for reliable delivery as the system grows.

Notification failure must not silently reverse a successfully created booking.

---

## 20. Availability API Endpoints

Recommended endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/availability/slots/` | Retrieve available slots |
| GET | `/api/v1/availability/staff/` | Retrieve eligible staff |
| GET | `/api/v1/availability/calendar/` | Retrieve availability calendar |
| GET | `/api/v1/businesses/{id}/working-hours/` | Retrieve business hours |
| POST | `/api/v1/businesses/{id}/working-hours/` | Configure business hours |
| PATCH | `/api/v1/staff/{id}/availability/` | Update staff availability |
| POST | `/api/v1/staff/{id}/time-off/` | Add staff time off |
| DELETE | `/api/v1/staff/{id}/time-off/{time_off_id}/` | Remove staff time off |

All management endpoints must enforce business-level permissions.

---

## 21. Booking API Endpoints

Recommended endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/bookings/` | Create booking |
| GET | `/api/v1/bookings/` | List accessible bookings |
| GET | `/api/v1/bookings/{id}/` | Retrieve booking |
| POST | `/api/v1/bookings/{id}/confirm/` | Confirm booking |
| POST | `/api/v1/bookings/{id}/cancel/` | Cancel booking |
| POST | `/api/v1/bookings/{id}/reschedule/` | Reschedule booking |
| POST | `/api/v1/bookings/{id}/complete/` | Complete booking |

Avoid allowing clients to update protected booking status fields directly through unrestricted PATCH requests.

Use dedicated operations for sensitive lifecycle transitions.

---

## 22. Booking Testing Requirements

### Availability Tests

- Business working hours.
- Staff working hours.
- Staff time off.
- Schedule exceptions.
- Service duration.
- Buffer duration.
- Existing bookings.
- Business timezone.
- Location restrictions.

### Booking Tests

- Successful booking.
- Invalid business.
- Invalid service.
- Invalid staff.
- Invalid location.
- Unavailable slot.
- Overlapping booking.
- Concurrent booking requests.
- Cancellation.
- Rescheduling.
- Confirmation.
- Completion.
- Status history.

### Concurrency Tests

Test simultaneous requests attempting to reserve overlapping intervals for the same staff member.

Verify that no more than one active booking succeeds for the conflicting interval.

Use PostgreSQL for tests involving PostgreSQL-specific exclusion constraints.

---

## 23. Performance Considerations

- Index booking start and end timestamps.
- Index staff and booking status.
- Index business and booking date.
- Limit availability queries to requested date ranges.
- Avoid loading all bookings for a business.
- Use database queries efficiently.
- Cache suitable public availability results cautiously.
- Always revalidate availability before creating a booking.

Cached availability must never replace database-level booking conflict protection.

---

## 24. Booking Security Checklist

- [ ] Authenticate booking creation requests.
- [ ] Validate customer ownership.
- [ ] Validate business membership.
- [ ] Validate service and staff relationships.
- [ ] Validate booking location.
- [ ] Validate business timezone.
- [ ] Validate working hours.
- [ ] Validate staff availability.
- [ ] Prevent overlapping bookings.
- [ ] Use database transactions.
- [ ] Implement PostgreSQL exclusion constraints.
- [ ] Protect booking status transitions.
- [ ] Record booking status history.
- [ ] Protect cancellation and rescheduling.
- [ ] Test concurrent booking attempts.

---

## 25. Final Guidelines

- Keep booking business logic in backend services.
- Treat availability results as temporary.
- Revalidate availability during booking creation.
- Use UTC timestamps internally.
- Apply business timezone when interpreting customer selections.
- Calculate prices and durations on the backend.
- Use transactions and database constraints.
- Maintain a complete booking history.
- Notify users after successful state changes.
- Test all booking operations, including concurrent requests.