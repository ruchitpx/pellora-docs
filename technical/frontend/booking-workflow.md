# Frontend Booking Workflow

## 1. Purpose

This document defines the customer-facing booking workflow in the Pellora Angular application.

Customers should be able to:

1. Discover beauty, grooming, and wellness services.
2. Search for businesses and providers.
3. Select a service.
4. Select a provider or staff member.
5. Choose a booking location.
6. Select an available date and time.
7. Review booking details.
8. Submit a booking.
9. View booking status and details.
10. Cancel or reschedule a booking when permitted.

The Angular application handles presentation and user interactions. All booking rules, availability validation, pricing calculations, permissions, and booking status transitions must be enforced by the Django REST API.

---

## 2. Booking Workflow Overview

```mermaid
flowchart TD
    A["Customer opens Pellora"] --> B["Search services or businesses"]
    B --> C["Select business"]
    C --> D["Select service"]
    D --> E["Select staff or provider"]
    E --> F["Select booking location"]
    F --> G["Select date"]
    G --> H["Load available time slots"]
    H --> I["Select time slot"]
    I --> J["Review booking details"]
    J --> K["Submit booking"]
    K --> L["Backend validates availability"]
    L --> M{"Booking accepted?"}
    M -->|Yes| N["Show booking confirmation"]
    M -->|No| O["Show error and refresh availability"]
    O --> H
```

The workflow may be adjusted based on the selected business and service.

For example, a business may allow customers to choose a staff member, while another may automatically assign an available staff member.

---

## 3. Booking Routes

Suggested Angular routes:

```text
/book
/book/search
/book/business/:businessId
/book/service/:serviceId
/book/staff
/book/location
/book/schedule
/book/review
/book/confirmation/:bookingId

/customer/bookings
/customer/bookings/:bookingId
```

Routes should be designed around the booking experience.

Not every step must have a separate URL. Keep the workflow simple while supporting browser navigation and page refresh where appropriate.

---

## 4. Feature Structure

Recommended structure:

```text
src/app/features/booking/
├── pages/
│   ├── booking-search-page/
│   ├── business-details-page/
│   ├── service-selection-page/
│   ├── staff-selection-page/
│   ├── location-selection-page/
│   ├── schedule-selection-page/
│   ├── booking-review-page/
│   └── booking-confirmation-page/
│
├── components/
│   ├── booking-progress/
│   ├── booking-summary/
│   ├── service-card/
│   ├── staff-card/
│   ├── location-selector/
│   ├── date-selector/
│   ├── time-slot-selector/
│   └── booking-status-badge/
│
├── services/
│   ├── booking-api.service.ts
│   ├── availability-api.service.ts
│   └── booking-state.service.ts
│
├── models/
│   ├── booking.model.ts
│   ├── booking-request.model.ts
│   ├── availability.model.ts
│   └── booking-step.model.ts
│
└── booking.routes.ts
```

Keep API communication separate from presentation components.

---

## 5. Booking Data Models

Use TypeScript interfaces to represent API data.

### 5.1 Service

```typescript
export interface Service {
  id: string;
  name: string;
  description: string;
  durationMinutes: number;
  price: number;
  currency: string;
}
```

### 5.2 Business

```typescript
export interface Business {
  id: string;
  name: string;
  description?: string;
  address?: string;
  timezone: string;
}
```

### 5.3 Staff

```typescript
export interface Staff {
  id: string;
  name: string;
  profileImage?: string;
}
```

### 5.4 Booking Location

```typescript
export type BookingLocationType =
  | 'at_provider'
  | 'at_customer_home'
  | 'at_event_venue';

export interface BookingLocation {
  type: BookingLocationType;
  address?: string;
  latitude?: number;
  longitude?: number;
  instructions?: string;
}
```

### 5.5 Availability Slot

```typescript
export interface AvailabilitySlot {
  startAt: string;
  endAt: string;
  available: boolean;
}
```

### 5.6 Booking

```typescript
export type BookingStatus =
  | 'requested'
  | 'confirmed'
  | 'completed'
  | 'cancelled'
  | 'no_show';

export interface Booking {
  id: string;
  businessId: string;
  serviceId: string;
  staffId: string;
  status: BookingStatus;
  locationType: BookingLocationType;
  startAt: string;
  endAt: string;
  totalPrice: number;
  currency: string;
}
```

The actual interface definitions must match the backend OpenAPI contract. Adjust identifiers and field names if the API uses different formats.

---

## 6. Booking State Management

The booking workflow requires temporary state while the customer moves between steps.

Recommended state:

```typescript
export interface BookingDraft {
  businessId: string | null;
  serviceId: string | null;
  staffId: string | null;
  location: BookingLocation | null;
  date: string | null;
  startAt: string | null;
  endAt: string | null;
}
```

Use an Angular service with Signals to manage the draft.

Responsibilities:

- Store selected business.
- Store selected service.
- Store selected staff.
- Store location details.
- Store selected date and time.
- Track current workflow step.
- Validate whether the next step can be opened.
- Clear invalid downstream selections when earlier selections change.

Example:

```typescript
import { Injectable, signal } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class BookingStateService {
  private readonly initialDraft: BookingDraft = {
    businessId: null,
    serviceId: null,
    staffId: null,
    location: null,
    date: null,
    startAt: null,
    endAt: null
  };

  readonly draft = signal<BookingDraft>({
    ...this.initialDraft
  });

  updateDraft(update: Partial<BookingDraft>): void {
    this.draft.update(current => ({
      ...current,
      ...update
    }));
  }

  clearDraft(): void {
    this.draft.set({
      ...this.initialDraft
    });
  }
}
```

When a customer changes the service, staff member, location, or date, invalidate any dependent time selection.

The frontend draft is temporary UI state, not an authoritative booking record.

---

## 7. Step 1: Search and Discover

Customers should be able to discover services and businesses.

Possible search filters:

- Service category.
- Service name.
- Business name.
- Location.
- Price range.
- Rating.
- Available date.
- Service delivery location.

Example API:

```http
GET /api/v1/businesses/
GET /api/v1/services/
GET /api/v1/categories/
```

Frontend responsibilities:

- Display search results.
- Support filtering and sorting.
- Display business information.
- Display service information.
- Handle loading and empty states.
- Support pagination.

Do not load the entire business and service catalog at once.

---

## 8. Step 2: Select Business

Display business details:

- Business name.
- Description.
- Images.
- Address.
- Ratings.
- Available services.
- Operating information.

After selecting a business, store its ID in the booking draft.

Clear previously selected service, staff, location, date, and time if the business changes.

---

## 9. Step 3: Select Service

Display available services for the selected business.

Each service card should show:

- Service name.
- Description.
- Duration.
- Price.
- Optional image.
- Availability information where supported.

Example API:

```http
GET /api/v1/businesses/{businessId}/services/
```

When a service is selected:

1. Store its ID.
2. Store display information for the summary.
3. Clear any incompatible staff selection.
4. Clear previously selected date and time.
5. Continue to the next step.

The backend must validate that the selected service belongs to the selected business and is bookable.

---

## 10. Step 4: Select Staff

Allow customers to:

- Select a specific staff member.
- Select any available staff member, if supported.

Display:

- Staff name.
- Profile image.
- Specialization.
- Relevant service eligibility.

Example API:

```http
GET /api/v1/businesses/{businessId}/staff/
GET /api/v1/services/{serviceId}/staff/
```

If automatic staff assignment is supported, represent it explicitly in the booking request.

Do not assume that every business allows customer-selected staff.

---

## 11. Step 5: Select Booking Location

Pellora supports three booking location types:

| Location Type | Description |
|---|---|
| `at_provider` | Customer visits the provider's location |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Provider visits an event venue |

### At Provider

Display the business location and allow the customer to select an eligible branch when supported.

### At Customer Home

Collect the customer's service address.

### At Event Venue

Collect event venue details and any required instructions.

The frontend should display only location options supported by the selected business and service.

The backend must validate service-area restrictions, travel requirements, and any additional charges.

---

## 12. Step 6: Select Date

Display a calendar or date picker.

Requirements:

- Disable dates in the past.
- Respect business operating days.
- Respect booking advance limits.
- Support timezone-aware date handling.
- Show unavailable dates when availability data supports it.
- Refresh availability when the date changes.

Do not assume that a business is available simply because the date is within its operating schedule.

Actual availability depends on staff schedules, time off, existing bookings, service duration, location, and other business rules.

---

## 13. Step 7: Load Available Time Slots

After selecting the required booking details, request availability from the backend.

Example:

```http
GET /api/v1/availability/slots/
```

Example query parameters:

```text
business_id
service_id
staff_id
date
location_type
```

Additional location or branch parameters may be required.

Example response:

```json
{
  "date": "2026-12-20",
  "timezone": "Asia/Kolkata",
  "slots": [
    {
      "start_at": "2026-12-20T09:00:00+05:30",
      "end_at": "2026-12-20T10:00:00+05:30",
      "available": true
    },
    {
      "start_at": "2026-12-20T10:00:00+05:30",
      "end_at": "2026-12-20T11:00:00+05:30",
      "available": true
    }
  ]
}
```

The response is illustrative. The actual API contract must define the final structure.

### Frontend Responsibilities

- Show loading indicators.
- Display available slots.
- Disable unavailable slots.
- Handle empty availability.
- Refresh results when selection changes.
- Prevent selection of stale results.

### Important

Availability shown in the frontend is informational.

The backend must always revalidate availability when creating a booking.

---

## 14. Step 8: Select Time Slot

When a customer selects a slot:

1. Store the start time.
2. Store the end time.
3. Store the selected date.
4. Update the booking summary.
5. Allow navigation to the review step.

If the customer changes the date, service, staff, or location, clear the selected slot.

The selected slot must be submitted to the backend in the format defined by the API contract.

---

## 15. Step 9: Review Booking

Before submission, display a complete booking summary.

Include:

- Business name.
- Service name.
- Staff member, if selected.
- Booking location.
- Address, where applicable.
- Date.
- Start time.
- End time.
- Service duration.
- Price.
- Additional charges.
- Total amount.
- Cancellation policy.

Provide actions to edit previous selections.

### Price Validation

The frontend may display estimated pricing, but the backend must calculate and validate the final booking amount.

Never trust a price submitted by the browser.

---

## 16. Step 10: Submit Booking

Example endpoint:

```http
POST /api/v1/bookings/
```

Illustrative request:

```json
{
  "business_id": "business-uuid",
  "service_id": "service-uuid",
  "staff_id": "staff-uuid",
  "location_type": "at_provider",
  "scheduled_start": "2026-12-20T09:00:00+05:30"
}
```

The exact request fields depend on the backend API contract.

### Submission Process

1. Validate required frontend fields.
2. Disable repeated submission.
3. Generate an idempotency key if supported.
4. Send the booking request.
5. Wait for the backend response.
6. Display the booking confirmation.
7. Navigate to the booking details page.

### Important Backend Responsibilities

The backend must:

- Validate authentication.
- Validate business and service relationships.
- Validate staff eligibility.
- Validate location support.
- Recalculate pricing.
- Recheck availability.
- Prevent overlapping bookings.
- Create the booking transactionally.
- Record booking status history.
- Trigger appropriate notifications.

The frontend must not independently confirm a booking.

---

## 17. Booking Submission States

Handle the following UI states:

| State | UI Behavior |
|---|---|
| Idle | Show submit button |
| Submitting | Disable button and show progress |
| Success | Navigate to confirmation |
| Validation Error | Show field or booking errors |
| Slot Unavailable | Ask customer to choose another slot |
| Unauthorized | Request authentication |
| Network Error | Show retry option |
| Server Error | Show a friendly error message |

Avoid submitting the same booking multiple times because of repeated clicks or network retries.

Use backend-supported idempotency for reliable retry behavior.

---

## 18. Booking Confirmation

After successful creation, navigate to:

```text
/book/confirmation/:bookingId
```

Display:

- Booking reference.
- Business name.
- Service.
- Staff member.
- Location.
- Scheduled date and time.
- Booking status.
- Price summary.
- Next steps.

Provide actions:

- View booking details.
- Return to home.
- View all bookings.

Do not show a successful confirmation until the backend confirms that the booking was created.

---

## 19. Customer Booking Management

Customer routes:

```text
/customer/bookings
/customer/bookings/:bookingId
```

### Booking List

Display:

- Upcoming bookings.
- Past bookings.
- Cancelled bookings.
- Booking status.
- Date and time.
- Business information.

### Booking Details

Display complete booking information and permitted actions.

Possible actions:

- Cancel booking.
- Reschedule booking.
- Contact provider.
- View booking history.

The backend determines whether an action is permitted.

---

## 20. Booking Cancellation

Example endpoint:

```http
POST /api/v1/bookings/{bookingId}/cancel/
```

Frontend process:

1. Customer selects Cancel.
2. Display confirmation dialog.
3. Explain applicable cancellation policy.
4. Submit cancellation request.
5. Refresh booking details.
6. Display updated status.

Do not assume every booking can be cancelled.

The backend must enforce cancellation deadlines, permissions, fees, and status transitions.

---

## 21. Booking Rescheduling

Rescheduling may be implemented as a dedicated operation or as a backend-supported update workflow.

Suggested endpoint:

```http
POST /api/v1/bookings/{bookingId}/reschedule/
```

Frontend process:

1. Load the existing booking.
2. Request new availability.
3. Select a new date and time.
4. Review the changes.
5. Submit the reschedule request.
6. Display the updated booking.

The backend must validate the new slot and update the booking safely.

---

## 22. Timezone Handling

Pellora should store booking timestamps in UTC in the database.

The frontend should display dates and times using the business timezone.

Example:

```typescript
const displayTime = new Intl.DateTimeFormat('en-IN', {
  dateStyle: 'medium',
  timeStyle: 'short',
  timeZone: 'Asia/Kolkata'
}).format(new Date(booking.startAt));
```

Important rules:

- Keep API timestamps timezone-aware.
- Do not manually add or subtract UTC offsets.
- Use the business timezone for booking schedules.
- Display the timezone where ambiguity is possible.
- Avoid treating a local date as a UTC timestamp.
- Ensure date selection and time-slot selection use consistent timezone rules.

---

## 23. Error Handling

Common booking errors:

| Error | Frontend Response |
|---|---|
| Service unavailable | Ask customer to select another service |
| Staff unavailable | Refresh staff options |
| Slot unavailable | Reload availability |
| Invalid address | Show address validation |
| Booking conflict | Ask customer to choose another slot |
| Cancellation not allowed | Display backend message |
| Session expired | Request login |
| Network failure | Offer retry |

Follow the centralized frontend error-handling strategy.

See:

`technical/frontend/error-handling.md`

---

## 24. Security Considerations

- Require authentication where booking rules demand it.
- Do not trust client-side prices.
- Do not trust client-side availability.
- Do not expose other customers' booking details.
- Validate booking ownership through the backend.
- Avoid storing sensitive address information unnecessarily.
- Do not expose internal API errors.
- Prevent duplicate submissions.
- Protect booking operations against unauthorized access.

The backend remains the authority for all booking decisions.

---

## 25. Booking Workflow Testing

### Search and Selection

- Search businesses.
- Filter services.
- Select a business.
- Select a service.
- Select staff.
- Select location.

### Availability

- Load available dates.
- Load available time slots.
- Handle no availability.
- Change dates.
- Change staff.
- Handle stale slots.

### Booking Creation

- Submit valid booking.
- Submit invalid booking.
- Handle unavailable slots.
- Handle duplicate submission.
- Handle expired authentication.
- Handle network failure.

### Booking Management

- View booking list.
- View booking details.
- Cancel booking.
- Reschedule booking.
- Handle forbidden operations.

### Timezone

- Display business-local time.
- Handle UTC timestamps.
- Handle date boundaries.
- Handle daylight-saving time for supported business regions.

Use Angular unit tests for components and services, and Playwright for end-to-end booking scenarios.

Backend integration and concurrency tests must verify that simultaneous booking attempts cannot create overlapping active bookings.

---

## 26. Implementation Order

Recommended development sequence:

1. Create booking feature structure.
2. Define booking models.
3. Implement booking API services.
4. Implement booking state service.
5. Build business selection.
6. Build service selection.
7. Build staff selection.
8. Build location selection.
9. Build date selection.
10. Integrate availability API.
11. Build time-slot selection.
12. Build booking review.
13. Implement booking submission.
14. Build confirmation page.
15. Build customer booking list.
16. Build booking details.
17. Implement cancellation.
18. Implement rescheduling.
19. Add error handling.
20. Add automated tests.

---

## 27. Completion Checklist

- [ ] Booking routes configured.
- [ ] Booking feature structure created.
- [ ] TypeScript models defined.
- [ ] Booking draft state implemented.
- [ ] Business selection implemented.
- [ ] Service selection implemented.
- [ ] Staff selection implemented.
- [ ] Location selection implemented.
- [ ] Date selection implemented.
- [ ] Availability API integrated.
- [ ] Time-slot selection implemented.
- [ ] Booking review implemented.
- [ ] Booking submission implemented.
- [ ] Confirmation page implemented.
- [ ] Customer booking list implemented.
- [ ] Booking details implemented.
- [ ] Cancellation implemented.
- [ ] Rescheduling implemented.
- [ ] Timezone handling verified.
- [ ] Error handling integrated.
- [ ] Security requirements reviewed.
- [ ] Unit and end-to-end tests completed.

---

## 28. Related Documentation

- `technical/backend/booking-and-availability-logic.md`
- `technical/backend/api-standards.md`
- `technical/backend/authentication-and-authorization.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/state-management.md`
- `technical/frontend/forms-and-validation.md`
- `technical/frontend/error-handling.md`
- `technical/frontend/testing-strategy.md`
- `technical/frontend/ui-and-design-system.md`