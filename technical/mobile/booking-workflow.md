# Mobile Booking Workflow

## 1. Purpose

This document defines the customer booking workflow in the Pellora Flutter mobile application.

Booking is one of the core functionalities of Pellora.

Customers should be able to:

- Discover services.
- Select a provider.
- Choose a booking location.
- Select an appointment date.
- View available time slots.
- Submit a booking.
- View booking details.
- Cancel a booking when permitted.
- Track booking status.

The mobile application provides the booking interface, while the Django backend controls booking rules, availability, validation, and persistence.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

---

## 2. Booking Architecture

```mermaid id="v5q9md"
flowchart TD
    U["Customer"] --> APP["Flutter Application"]

    APP --> S["Service Selection"]
    S --> P["Provider Selection"]
    P --> L["Location Selection"]
    L --> D["Date Selection"]
    D --> T["Time Slot Selection"]
    T --> R["Booking Review"]
    R --> API["Django REST API"]

    API --> V["Booking Validation"]
    V --> DB["PostgreSQL"]
    DB --> API
    API --> APP
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Flutter UI | Booking screens and interactions |
| Riverpod | Booking form and remote state |
| Repository | Booking operations |
| Dio | API communication |
| Django API | Availability and booking validation |
| PostgreSQL | Booking persistence |

The backend is the authoritative source for booking information.

---

## 3. Booking Feature Structure

Recommended directory:

```text
lib/features/bookings/
├── data/
│   ├── datasources/
│   │   └── booking_remote_datasource.dart
│   │
│   ├── models/
│   │   ├── booking_model.dart
│   │   ├── booking_request_model.dart
│   │   └── availability_model.dart
│   │
│   └── repositories/
│       └── booking_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   └── booking.dart
│   │
│   ├── repositories/
│   │   └── booking_repository.dart
│   │
│   └── usecases/
│       ├── get_bookings.dart
│       ├── create_booking.dart
│       ├── get_booking_details.dart
│       └── cancel_booking.dart
│
└── presentation/
    ├── providers/
    │   └── booking_providers.dart
    │
    ├── screens/
    │   ├── booking_list_screen.dart
    │   ├── booking_details_screen.dart
    │   ├── create_booking_screen.dart
    │   └── booking_confirmation_screen.dart
    │
    └── widgets/
        ├── booking_card.dart
        ├── booking_status_badge.dart
        ├── booking_summary.dart
        ├── date_selector.dart
        └── time_slot_selector.dart
```

---

## 4. Booking Locations

Pellora supports three booking locations.

| Location Type | Description |
|---|---|
| `at_provider` | Customer visits the provider's studio |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Service takes place at an event venue |

The application should display only location options supported by the selected provider and service.

Location-specific information may include:

- Provider address.
- Customer address.
- Event venue address.
- Location instructions.
- Travel-related information, where applicable.

The backend validates location eligibility.

---

## 5. Booking Statuses

Pellora uses the following booking statuses.

| Status | Description |
|---|---|
| `requested` | Booking has been requested |
| `confirmed` | Booking has been confirmed |
| `completed` | Service has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend or fulfil the appointment |

The backend controls status transitions.

The mobile application should display status information without independently changing booking status.

---

## 6. Booking Flow

The customer booking process follows these steps:

```mermaid id="w2ap8f"
flowchart TD
    A["Open Service"] --> B["Select Provider"]
    B --> C["Choose Location"]
    C --> D["Select Date"]
    D --> E["Load Availability"]
    E --> F["Select Time"]
    F --> G["Review Booking"]
    G --> H["Submit Booking"]
    H --> I{"Backend Validation"}

    I -->|Success| J["Booking Confirmation"]
    I -->|Conflict| K["Refresh Availability"]
    I -->|Validation Error| L["Display Error"]

    K --> E
```

---

## 7. Step 1: Service Selection

Customers browse available services.

Display information such as:

- Service name.
- Description.
- Category.
- Price.
- Duration.
- Service images.

When a customer selects a service, retain its identifier in booking state.

The backend remains responsible for validating the selected service and its current pricing.

---

## 8. Step 2: Provider Selection

Customers select a provider offering the selected service.

Display:

- Provider name.
- Profile image.
- Rating.
- Location.
- Available services.
- Relevant service price.

Provider availability and service eligibility should be obtained from the backend.

Do not assume every provider offers every service.

---

## 9. Step 3: Location Selection

Customers select where the service will take place.

Options:

- Provider studio.
- Customer home.
- Event venue.

Additional fields may be required depending on the location type.

Example:

```dart
enum BookingLocationType {
  atProvider,
  atCustomerHome,
  atEventVenue,
}
```

API values:

```dart
String get bookingLocationApiValue {
  switch (this) {
    case BookingLocationType.atProvider:
      return 'at_provider';
    case BookingLocationType.atCustomerHome:
      return 'at_customer_home';
    case BookingLocationType.atEventVenue:
      return 'at_event_venue';
  }
}
```

The backend determines whether the selected location is supported.

---

## 10. Step 4: Date Selection

Display a calendar for selecting an appointment date.

Requirements:

- Prevent selection of past dates.
- Display available and unavailable dates.
- Respect provider working hours.
- Respect provider holidays.
- Respect business timezone.
- Refresh availability when the date changes.

Availability should be retrieved from the backend.

Do not calculate authoritative availability entirely on the mobile device.

---

## 11. Step 5: Time Slot Selection

After selecting a date, retrieve available time slots.

Example API request:

```http
GET /api/v1/availability/?provider_id=provider-123&service_id=service-123&date=2026-12-20
```

Example response:

```json
{
  "date": "2026-12-20",
  "timezone": "Asia/Kolkata",
  "slots": [
    {
      "id": "slot-1",
      "start_at": "2026-12-20T10:00:00+05:30",
      "end_at": "2026-12-20T11:00:00+05:30",
      "available": true
    },
    {
      "id": "slot-2",
      "start_at": "2026-12-20T11:00:00+05:30",
      "end_at": "2026-12-20T12:00:00+05:30",
      "available": false
    }
  ]
}
```

The response is illustrative. Actual fields must match the backend API contract.

Requirements:

- Display available slots.
- Disable unavailable slots.
- Show times in the provider's business timezone.
- Refresh when the date or relevant selection changes.
- Handle empty availability.
- Handle API errors.

Availability information can become outdated at any time.

---

## 12. Step 6: Booking Review

Before submission, show a booking summary.

Recommended information:

| Information | Description |
|---|---|
| Service | Selected service |
| Provider | Selected provider |
| Location | Selected booking location |
| Date | Appointment date |
| Time | Appointment time |
| Duration | Service duration |
| Price | Current quoted price |
| Address | Relevant service location |

Customers should be able to return and modify their selections.

The final amount must be calculated and validated by the backend.

---

## 13. Step 7: Submit Booking

When the customer confirms the booking, submit a request to the backend.

Example:

```http
POST /api/v1/bookings/
```

Illustrative request:

```json
{
  "service_id": "service-123",
  "provider_id": "provider-123",
  "location_type": "at_provider",
  "start_at": "2026-12-20T10:00:00Z"
}
```

The actual request must include all fields required by the backend contract.

Submission requirements:

1. Validate required form information.
2. Prevent duplicate taps.
3. Show a loading state.
4. Submit the booking request.
5. Wait for the backend response.
6. Display the booking result.
7. Refresh affected booking and availability state.

Do not create a local confirmed booking before receiving successful backend confirmation.

---

## 14. Backend Booking Validation

The backend must validate:

- Customer authentication.
- Service existence.
- Provider existence.
- Provider-service relationship.
- Booking location eligibility.
- Staff availability.
- Working hours.
- Service duration.
- Existing booking conflicts.
- Applicable booking rules.
- Current pricing.

The backend must perform final availability validation during booking creation.

A previously displayed slot may have been booked by another customer.

---

## 15. Booking Conflict Handling

Two customers may attempt to book the same appointment time.

The backend must prevent overlapping active bookings using database-level protection where applicable.

If a conflict occurs:

1. Receive the backend conflict response.
2. Display a clear message.
3. Refresh availability.
4. Remove the unavailable slot.
5. Allow the customer to select another time.

Example message:

> This time slot is no longer available. Please select another time.

The mobile application must not retry the same conflicting booking automatically.

---

## 16. Booking Confirmation

After successful booking creation, display a confirmation screen.

Show:

- Booking reference.
- Service.
- Provider.
- Location.
- Appointment date.
- Appointment time.
- Booking status.
- Price, if returned by the API.

Example:

```text
Booking Successful

Service: Hair Styling
Provider: Example Studio
Date: 20 December 2026
Time: 10:00 AM
Status: Requested

Booking Reference: booking-123
```

The displayed status must match the backend response.

---

## 17. Booking History

Customers should be able to view their bookings.

Recommended sections:

- Upcoming.
- Past.
- Cancelled.

Example API:

```http
GET /api/v1/bookings/
```

Use pagination for large booking histories.

Booking cards should display:

- Service.
- Provider.
- Appointment date.
- Appointment time.
- Booking status.
- Relevant actions.

---

## 18. Booking Details

The booking details screen should retrieve the latest information from the backend.

Example:

```http
GET /api/v1/bookings/{booking_id}/
```

Display:

- Booking reference.
- Service details.
- Provider details.
- Appointment date and time.
- Location.
- Price.
- Booking status.
- Cancellation information.

Do not rely exclusively on cached booking information.

---

## 19. Booking Cancellation

Customers may cancel bookings when permitted by backend rules.

Example:

```http
POST /api/v1/bookings/{booking_id}/cancel/
```

The endpoint is illustrative and must match the finalized backend API.

Cancellation flow:

```mermaid id="0v7b9d"
flowchart TD
    A["Open Booking Details"] --> B["Select Cancel"]
    B --> C["Show Cancellation Information"]
    C --> D["Confirm Cancellation"]
    D --> E["Send Cancellation Request"]
    E --> F{"Backend Response"}
    F -->|Success| G["Display Cancelled Status"]
    F -->|Rejected| H["Display Cancellation Error"]
```

The backend determines:

- Whether cancellation is permitted.
- Cancellation deadlines.
- Applicable fees.
- Refund eligibility.
- Final booking status.

The application must not independently calculate or authorize cancellation.

---

## 20. Booking State Management

Use Riverpod to manage booking state.

Recommended state:

```dart
class BookingFormState {
  final String? serviceId;
  final String? providerId;
  final String? locationType;
  final DateTime? selectedDate;
  final String? selectedTimeSlotId;
  final bool isSubmitting;

  const BookingFormState({
    this.serviceId,
    this.providerId,
    this.locationType,
    this.selectedDate,
    this.selectedTimeSlotId,
    this.isSubmitting = false,
  });
}
```

State responsibilities:

- Preserve customer selections.
- Manage availability loading.
- Manage selected time slot.
- Prevent duplicate submission.
- Track submission status.
- Handle backend errors.
- Reset completed booking forms.

When a service or provider changes, invalidate dependent availability and time selections.

---

## 21. Date and Time Handling

Pellora uses UTC for timestamp storage and transmission.

The provider's business timezone is used for displaying appointment times.

Default business timezone:

`Asia/Kolkata`

Requirements:

1. Parse ISO 8601 timestamps.
2. Respect timezone offsets.
3. Convert timestamps consistently.
4. Display the correct business timezone.
5. Avoid assuming the device timezone is authoritative.
6. Handle daylight-saving transitions where applicable.

The backend is responsible for final appointment-time validation.

---

## 22. Booking Notifications

Customers may receive notifications for:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking reminders.
- Booking status changes.

The backend controls notification events.

The mobile application handles notification display and navigation.

See:

`technical/mobile/notifications.md`

---

## 23. Booking Error Handling

| Scenario | Expected Behavior |
|---|---|
| Service unavailable | Display unavailable service |
| Provider unavailable | Request another provider |
| No available slots | Display alternative dates |
| Booking conflict | Refresh availability |
| Invalid booking data | Display validation errors |
| Unauthorized request | Reauthenticate |
| Network failure | Offer retry |
| Server error | Display generic error |
| Cancellation rejected | Explain that cancellation is unavailable |

All messages should be customer-friendly.

---

## 24. Booking Testing

Important test scenarios:

### Service and Provider Selection
- Load services.
- Select service.
- Load providers.
- Select provider.
- Handle unavailable provider.

### Availability
- Load available dates.
- Load time slots.
- Handle unavailable dates.
- Handle empty results.
- Refresh availability.

### Booking Creation
- Successful submission.
- Invalid form.
- Duplicate submission prevention.
- Booking conflict.
- Network failure.
- Backend validation error.

### Booking Management
- View booking history.
- View booking details.
- Cancel booking.
- Handle rejected cancellation.
- Refresh booking state.

### Time Handling
- UTC conversion.
- Business timezone display.
- Date boundary handling.

---

## 25. Implementation Order

Recommended implementation sequence:

1. Define booking domain entities.
2. Define booking API contracts.
3. Implement booking API models.
4. Implement remote data sources.
5. Implement repository interfaces.
6. Implement repository implementations.
7. Implement service selection.
8. Implement provider selection.
9. Implement location selection.
10. Implement date selection.
11. Implement availability retrieval.
12. Implement time slot selection.
13. Implement booking review.
14. Implement booking submission.
15. Implement confirmation screen.
16. Implement booking history.
17. Implement booking details.
18. Implement cancellation.
19. Integrate notifications.
20. Add automated tests.

---

## 26. Booking Rules

1. Backend owns booking business logic.
2. Backend validates availability.
3. Backend prevents conflicting bookings.
4. Flutter displays available slots from the API.
5. Flutter never assumes a slot is still available.
6. Booking submission must prevent duplicate taps.
7. Booking status comes from the backend.
8. Booking prices must be validated by the backend.
9. Appointment timestamps follow the API timezone contract.
10. Booking changes must refresh affected application state.

---

## 27. Related Documentation

- `technical/backend/booking-and-availability-logic.md`
- `technical/backend/models-and-relationships.md`
- `technical/backend/api-standards.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/notifications.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/testing-strategy.md`