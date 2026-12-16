# Booking Endpoints

## 1. Purpose

This document describes the REST API endpoints responsible for managing bookings in Pellora.

Bookings connect customers with providers, services, staff members, appointment times, and booking locations.

The booking API supports:

- Creating booking requests.
- Retrieving customer bookings.
- Retrieving provider bookings.
- Viewing booking details.
- Confirming booking requests.
- Rescheduling appointments.
- Cancelling bookings.
- Marking bookings as completed.
- Recording no-shows.
- Managing booking status transitions.
- Preventing overlapping appointments.

The backend is the single source of truth for booking operations.

Angular and Flutter applications must use the same booking API and must not independently implement booking business rules.

## 2. Booking architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Booking API"]
    B --> C["JWT Authentication"]
    C --> D["Permissions and Ownership"]
    D --> E["Booking Serializer"]
    E --> F["Booking Business Service"]
    F --> G["Availability Validation"]
    F --> H["Pricing Validation"]
    F --> I["Booking Status Rules"]
    G --> J["PostgreSQL Transaction"]
    H --> J
    I --> J
    J --> K["Booking Record"]
    K --> L["Notification Processing"]
    K --> M["API Response"]
```

The booking business service coordinates validation, availability, pricing, persistence, and status transitions.

## 3. Booking resource model

A booking represents an appointment between a customer and a provider.

A booking may contain:

| Field | Description |
|---|---|
| ID | Unique booking identifier |
| Customer | Customer who created the booking |
| Provider | Provider delivering the service |
| Service | Selected service |
| Staff | Assigned staff member, where applicable |
| Start time | Appointment start timestamp |
| End time | Appointment end timestamp |
| Timezone | Relevant business timezone |
| Location type | Appointment location category |
| Address | Appointment address, where applicable |
| Price | Agreed booking price |
| Currency | Booking currency |
| Status | Current booking status |
| Customer notes | Optional customer instructions |
| Provider notes | Internal provider notes |
| Created at | Booking creation timestamp |
| Updated at | Last modification timestamp |

The actual database schema may contain additional fields.

## 4. Booking statuses

Pellora uses the following booking statuses:

| Status | Description |
|---|---|
| `requested` | Booking request submitted and awaiting confirmation |
| `confirmed` | Provider has accepted the booking |
| `completed` | Appointment has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend or receive the appointment according to policy |

### 4.1 Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> requested
    requested --> confirmed
    requested --> cancelled
    confirmed --> completed
    confirmed --> cancelled
    confirmed --> no_show
```

This is the proposed standard lifecycle.

Additional transitions, such as provider rejection or automatic expiration, should be introduced only when the corresponding business rules are defined.

### 4.2 Status transition rules

- Customers may create booking requests.
- Providers or authorized staff may confirm requests.
- Customers and providers may cancel bookings according to cancellation policy.
- Authorized providers or staff may mark appointments completed.
- Authorized providers or staff may record no-shows.
- Completed and cancelled bookings should not be silently reopened.
- Every status change should be validated by the backend.
- Status changes should be recorded for auditing.

Clients must not directly assign arbitrary booking statuses.

## 5. Booking location types

Pellora supports three booking location types:

| Location type | Description |
|---|---|
| `at_provider` | Customer visits the provider's location |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Service takes place at an event venue |

The backend must validate that the selected service and provider support the requested location.

Location-specific validation may include:

- Provider location.
- Customer address.
- Event venue address.
- Provider service area.
- Staff travel availability.
- Travel buffers.
- Location-specific pricing.

## 6. Base URL

Local development:

```text
http://localhost:8000/api/v1/
```

Illustrative production structure:

```text
https://api.example.com/api/v1/
```

## 7. Endpoint overview

The following endpoint paths are proposed API contracts.

| Method | Endpoint | Purpose | Authorization |
|---|---|---|---|
| POST | `/bookings/` | Create booking | Customer |
| GET | `/bookings/` | List current user's bookings | Authenticated |
| GET | `/bookings/{id}/` | Retrieve booking details | Booking participant |
| POST | `/bookings/{id}/confirm/` | Confirm booking | Provider authorization |
| POST | `/bookings/{id}/cancel/` | Cancel booking | Authorized participant |
| POST | `/bookings/{id}/reschedule/` | Reschedule booking | Authorized participant |
| POST | `/bookings/{id}/complete/` | Mark completed | Provider authorization |
| POST | `/bookings/{id}/no-show/` | Mark no-show | Provider authorization |
| GET | `/providers/me/bookings/` | List provider bookings | Provider authorization |
| GET | `/providers/me/bookings/{id}/` | Retrieve provider booking | Provider authorization |

The final endpoint design should reflect the implemented booking permissions and workflow.

## 8. Create booking

### Endpoint

```http
POST /api/v1/bookings/
```

### Purpose

Creates a booking request for a selected provider, service, date, time, and location.

### Example request

```json
{
  "provider_id": 201,
  "service_id": 501,
  "staff_id": 401,
  "start_time": "2026-12-17T09:00:00+05:30",
  "location_type": "at_provider",
  "address_id": null,
  "customer_notes": "Please call when you arrive."
}
```

The customer identity must be derived from the authenticated user rather than trusted from the request body.

### Example response

```json
{
  "success": true,
  "message": "Booking request created successfully.",
  "data": {
    "id": 9001,
    "status": "requested",
    "provider_id": 201,
    "service_id": 501,
    "staff_id": 401,
    "start_time": "2026-12-17T03:30:00Z",
    "end_time": "2026-12-17T04:30:00Z",
    "timezone": "Asia/Kolkata",
    "location_type": "at_provider",
    "price": "1200.00",
    "currency": "INR"
  }
}
```

### Backend validation

The backend must:

1. Authenticate the customer.
2. Validate provider eligibility.
3. Validate service ownership and status.
4. Validate staff eligibility if a staff member is specified.
5. Confirm the service is assigned to the selected staff member.
6. Validate the requested location type.
7. Calculate the appointment duration.
8. Calculate the appointment end time.
9. Validate provider and staff schedules.
10. Check existing bookings and unavailable periods.
11. Calculate the authoritative booking price.
12. Create the booking inside a database transaction.
13. Record the initial booking status.
14. Trigger notification processing after successful persistence.

The backend must not trust a customer-submitted price, duration, end time, or status.

### Transaction and concurrency requirements

Availability must be revalidated during booking creation.

A previously returned available slot may have been booked by another customer.

Pellora should use PostgreSQL transaction handling and an exclusion constraint with `btree_gist` to prevent overlapping active bookings for the same staff member.

If a conflict occurs, the transaction must fail safely and return an appropriate availability error.

For bookings without a specific staff member, the backend must apply an explicit staff assignment or capacity policy. It must not assume that a staff-specific exclusion constraint alone protects all scheduling scenarios.

## 9. List customer bookings

### Endpoint

```http
GET /api/v1/bookings/
```

### Purpose

Returns bookings associated with the authenticated customer.

### Example request

```http
GET /api/v1/bookings/?status=confirmed&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 9001,
      "provider": {
        "id": 201,
        "business_name": "Glow Beauty Studio"
      },
      "service": {
        "id": 501,
        "name": "Premium Hair Styling"
      },
      "start_time": "2026-12-17T03:30:00Z",
      "end_time": "2026-12-17T04:30:00Z",
      "timezone": "Asia/Kolkata",
      "status": "confirmed",
      "price": "1200.00",
      "currency": "INR"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `status` | Filter by booking status |
| `date_from` | Filter by starting date |
| `date_to` | Filter by ending date |
| `provider` | Filter by provider |
| `service` | Filter by service |
| `page` | Page number |
| `page_size` | Results per page |
| `ordering` | Approved ordering field |

### Requirements

- Return only bookings belonging to the authenticated customer.
- Validate filter values.
- Apply pagination.
- Use efficient database queries.
- Avoid exposing internal provider notes.
- Return consistent timezone information.

## 10. Retrieve booking details

### Endpoint

```http
GET /api/v1/bookings/{id}/
```

### Purpose

Returns details of a specific booking.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 9001,
    "status": "confirmed",
    "provider": {
      "id": 201,
      "business_name": "Glow Beauty Studio"
    },
    "service": {
      "id": 501,
      "name": "Premium Hair Styling",
      "duration_minutes": 60
    },
    "staff": {
      "id": 401,
      "name": "Assigned Professional"
    },
    "start_time": "2026-12-17T03:30:00Z",
    "end_time": "2026-12-17T04:30:00Z",
    "timezone": "Asia/Kolkata",
    "location_type": "at_provider",
    "price": "1200.00",
    "currency": "INR"
  }
}
```

### Requirements

- Verify the requesting user is authorized to access the booking.
- Allow access to the customer and authorized provider personnel.
- Apply field-level visibility rules.
- Avoid exposing private customer or provider information.
- Return historical booking details accurately.

## 11. Confirm booking

### Endpoint

```http
POST /api/v1/bookings/{id}/confirm/
```

### Purpose

Confirms a booking request.

### Example response

```json
{
  "success": true,
  "message": "Booking confirmed successfully.",
  "data": {
    "id": 9001,
    "status": "confirmed"
  }
}
```

### Requirements

- Require provider authorization.
- Verify booking belongs to the provider.
- Confirm the current status is `requested`.
- Revalidate relevant scheduling constraints.
- Apply any required staff assignment.
- Record confirmation timestamp and actor.
- Trigger customer notification processing.
- Reject invalid status transitions.

Confirmation must be idempotent where practical. Repeated requests must not create duplicate notifications or inconsistent state changes.

## 12. Cancel booking

### Endpoint

```http
POST /api/v1/bookings/{id}/cancel/
```

### Purpose

Cancels an existing booking.

### Example request

```json
{
  "reason": "Customer requested cancellation."
}
```

### Example response

```json
{
  "success": true,
  "message": "Booking cancelled successfully.",
  "data": {
    "id": 9001,
    "status": "cancelled",
    "cancelled_at": "2026-12-16T10:00:00Z"
  }
}
```

### Requirements

- Authenticate the requesting user.
- Verify the user is an authorized booking participant.
- Check whether cancellation is permitted.
- Validate the current booking status.
- Apply the cancellation policy.
- Record cancellation reason where permitted.
- Record who cancelled the booking.
- Release the relevant scheduling capacity.
- Trigger notification processing.

Cancellation rules may differ for customers and providers.

Any applicable cancellation fees or refund calculations must be handled by backend business logic.

Payment integration is a future capability and must not be assumed to exist.

## 13. Reschedule booking

### Endpoint

```http
POST /api/v1/bookings/{id}/reschedule/
```

### Purpose

Changes the appointment time or other permitted scheduling details.

### Example request

```json
{
  "start_time": "2026-12-18T11:00:00+05:30",
  "staff_id": 401
}
```

### Example response

```json
{
  "success": true,
  "message": "Booking rescheduled successfully.",
  "data": {
    "id": 9001,
    "status": "confirmed",
    "start_time": "2026-12-18T05:30:00Z",
    "end_time": "2026-12-18T06:30:00Z",
    "timezone": "Asia/Kolkata"
  }
}
```

### Requirements

- Verify booking ownership or provider authorization.
- Validate current booking status.
- Apply rescheduling policy.
- Recalculate end time using authoritative service duration.
- Revalidate provider and staff availability.
- Check overlapping bookings.
- Update booking atomically.
- Preserve the previous appointment details in audit history.
- Notify affected participants.

The backend should not implement rescheduling as an unprotected sequence of cancellation followed by creation.

A reschedule should be handled as an atomic business operation so that the original booking is not lost when the new time is unavailable.

## 14. Mark booking completed

### Endpoint

```http
POST /api/v1/bookings/{id}/complete/
```

### Purpose

Marks a confirmed booking as completed.

### Example response

```json
{
  "success": true,
  "message": "Booking marked as completed.",
  "data": {
    "id": 9001,
    "status": "completed"
  }
}
```

### Requirements

- Require provider authorization.
- Verify booking ownership.
- Confirm the current status permits completion.
- Apply appointment completion policy.
- Record completion timestamp and actor.
- Prevent duplicate or invalid transitions.
- Trigger relevant post-booking workflows if configured.

## 15. Mark booking as no-show

### Endpoint

```http
POST /api/v1/bookings/{id}/no-show/
```

### Purpose

Records a no-show according to Pellora's booking policy.

### Example request

```json
{
  "reason": "Customer did not attend the appointment."
}
```

### Example response

```json
{
  "success": true,
  "message": "Booking marked as no-show.",
  "data": {
    "id": 9001,
    "status": "no_show"
  }
}
```

### Requirements

- Require authorized provider personnel.
- Verify booking ownership.
- Validate the current status.
- Apply configured no-show policy.
- Record the actor and timestamp.
- Preserve the booking history.
- Prevent unauthorized status changes.

## 16. List provider bookings

### Endpoint

```http
GET /api/v1/providers/me/bookings/
```

### Purpose

Returns bookings associated with the authenticated provider.

### Example request

```http
GET /api/v1/providers/me/bookings/?date=2026-12-17&status=confirmed
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 9001,
      "customer": {
        "id": 301,
        "display_name": "Customer"
      },
      "service": {
        "id": 501,
        "name": "Premium Hair Styling"
      },
      "staff": {
        "id": 401,
        "name": "Assigned Professional"
      },
      "start_time": "2026-12-17T03:30:00Z",
      "end_time": "2026-12-17T04:30:00Z",
      "status": "confirmed"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `status` | Filter by status |
| `date` | Filter by local appointment date |
| `date_from` | Starting date |
| `date_to` | Ending date |
| `staff` | Filter by staff member |
| `service` | Filter by service |
| `page` | Page number |
| `page_size` | Results per page |

### Requirements

- Return only provider-owned bookings.
- Respect staff-level permissions.
- Avoid exposing unrelated customer records.
- Support efficient date-range queries.
- Apply pagination.
- Use the provider timezone when interpreting local date filters.

## 17. Booking pricing rules

The backend must calculate and preserve booking prices.

The customer must not be allowed to determine the final booking price by submitting arbitrary values.

The booking record should preserve:

- Agreed service price.
- Currency.
- Any applicable adjustments.
- Final payable amount, if introduced.
- Relevant pricing details at booking time.

Example:

```json
{
  "price": "1200.00",
  "currency": "INR"
}
```

Use decimal-safe calculations.

Discounts, taxes, fees, deposits, and payment calculations should be introduced only with explicit business rules.

## 18. Booking notifications

Booking operations may trigger notifications.

| Event | Recipient |
|---|---|
| Booking requested | Provider |
| Booking confirmed | Customer |
| Booking cancelled | Other booking participant |
| Booking rescheduled | Affected participants |
| Booking completed | Customer, if configured |
| Booking reminder | Relevant participant |

Notifications should be processed through the backend notification system.

Notification delivery failure must not silently undo a successfully persisted booking.

Where asynchronous processing is used, event creation should be reliably coordinated with the database transaction, for example through a transactional outbox.

## 19. Idempotency and duplicate requests

Booking creation and important booking actions should be protected against accidental duplicate requests.

An idempotency mechanism may be used for operations such as:

- Booking creation.
- Booking rescheduling.
- Cancellation.
- Payment operations if introduced.

A client-generated idempotency key alone is not sufficient.

The backend must persist and validate idempotency records and ensure repeated requests do not create duplicate business operations.

The exact key format, retention period, and storage strategy should be defined during implementation.

## 20. Error handling

All booking endpoints should follow the shared API error response format.

### Booking conflict

```json
{
  "success": false,
  "error": {
    "code": "slot_unavailable",
    "message": "The selected appointment time is no longer available."
  }
}
```

### Invalid status transition

```json
{
  "success": false,
  "error": {
    "code": "invalid_booking_transition",
    "message": "This booking cannot be changed to the requested status."
  }
}
```

### Possible error codes

| Error code | Meaning |
|---|---|
| `booking_not_found` | Booking does not exist or is inaccessible |
| `booking_access_denied` | User is not authorized |
| `provider_not_found` | Provider does not exist |
| `service_not_found` | Service does not exist |
| `staff_not_found` | Staff member does not exist |
| `slot_unavailable` | Requested time is unavailable |
| `invalid_booking_transition` | Status transition is not permitted |
| `booking_already_cancelled` | Booking is already cancelled |
| `booking_already_completed` | Booking is already completed |
| `cancellation_not_allowed` | Cancellation policy prevents the operation |
| `reschedule_not_allowed` | Rescheduling is not permitted |
| `invalid_location_type` | Unsupported booking location |
| `validation_error` | Submitted data is invalid |

The backend should avoid revealing whether another customer's booking exists when the requester lacks permission to access it.

## 21. Security requirements

Booking endpoints must enforce:

- JWT authentication.
- Customer and provider authorization.
- Object-level ownership checks.
- Role-based permissions.
- Server-side price calculation.
- Server-side availability validation.
- Safe status transitions.
- Input validation.
- Rate limiting.
- Audit logging.
- HTTPS outside local development.

Frontend route guards and hidden interface controls are not security boundaries.

## 22. Audit history

Important booking operations should be auditable.

Record events such as:

- Booking created.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.
- Booking marked as no-show.
- Staff assignment changed.
- Relevant booking details modified.

Audit records should include:

- Booking reference.
- Action.
- Previous value where applicable.
- New value where applicable.
- Actor.
- Timestamp in UTC.
- Correlation or request identifier where available.

Audit records should not expose unnecessary customer personal information.

## 23. Testing checklist

### Booking creation

- [ ] Authenticated customers can create valid booking requests.
- [ ] Unauthenticated requests are rejected.
- [ ] Provider eligibility is validated.
- [ ] Service eligibility is validated.
- [ ] Staff assignment is validated.
- [ ] Location requirements are validated.
- [ ] Price is calculated by the backend.
- [ ] End time is calculated by the backend.
- [ ] Booking is persisted successfully.

### Booking retrieval

- [ ] Customers can retrieve their bookings.
- [ ] Providers can retrieve their bookings.
- [ ] Unauthorized users cannot access unrelated bookings.
- [ ] Pagination works correctly.
- [ ] Filters return correct results.

### Booking lifecycle

- [ ] Valid confirmation succeeds.
- [ ] Invalid confirmation is rejected.
- [ ] Valid cancellation succeeds.
- [ ] Cancellation policy is enforced.
- [ ] Valid rescheduling succeeds.
- [ ] Conflicting rescheduling is rejected.
- [ ] Completion is authorized.
- [ ] No-show is authorized.
- [ ] Invalid status transitions are rejected.

### Availability and concurrency

- [ ] Existing bookings are considered.
- [ ] Unavailable periods are considered.
- [ ] Overlapping appointments are rejected.
- [ ] Concurrent booking requests are tested.
- [ ] PostgreSQL exclusion constraints are verified.
- [ ] Rescheduling is atomic.

### Reliability and security

- [ ] Duplicate requests are handled safely.
- [ ] Idempotency behavior is tested.
- [ ] Notification failures do not corrupt booking state.
- [ ] Booking actions are audited.
- [ ] Sensitive fields are protected.
- [ ] Error responses do not leak private information.

## 24. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [Provider Endpoints](provider-endpoints.md)
- [Staff Endpoints](staff-endpoints.md)
- [Service Endpoints](service-endpoints.md)
- [Availability Endpoints](availability-endpoints.md)
- [Notification Endpoints](notification-endpoints.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Database Booking Data Model](../database/booking-data-model.md)
- [Database Constraints and Integrity](../database/constraints-and-integrity.md)
- [Integration Retry and Failure Handling](../integrations/retry-and-failure-handling.md)

---

**Document status:** Booking API specification.

**Important:** Endpoint paths, cancellation policy, rescheduling rules, staff assignment behavior, pricing adjustments, and notification triggers are proposed contracts. Finalize them against the implemented booking model and business requirements.