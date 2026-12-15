# Mobile Application Documentation

## 1. Purpose

This document provides an overview of the Pellora mobile application.

The mobile application will allow customers and service providers to access Pellora through Android and iOS devices.

The application will be developed using:

- Flutter.
- Dart.
- Django REST Framework API.
- PostgreSQL (through the backend).
- Firebase Cloud Messaging for push notifications.

The mobile application will consume the same backend API used by the Angular web application.

Repository: `pellora-app`

---

## 2. Mobile Application Overview

Pellora is a beauty, grooming, and wellness service booking platform.

The mobile application will allow customers to:

- Discover beauty and wellness services.
- Browse service providers.
- View service details and prices.
- Select a service location.
- Check provider availability.
- Book appointments.
- Manage bookings.
- Receive notifications.
- Manage their profiles.
- Submit reviews.

Providers will be able to:

- Manage their business profiles.
- Manage services and pricing.
- Manage staff.
- Configure working hours.
- Manage availability.
- View and manage bookings.
- Receive booking notifications.

The initial web application should be prioritized. Mobile development can follow once the backend API and core booking workflows are stable.

---

## 3. Technology Stack

| Component | Technology |
|---|---|
| Framework | Flutter |
| Language | Dart |
| UI | Flutter Material |
| Architecture | Feature-based layered architecture |
| State Management | Riverpod |
| Navigation | GoRouter |
| API Communication | Dio |
| Local Storage | Flutter Secure Storage / SharedPreferences |
| JSON Serialization | json_serializable |
| Push Notifications | Firebase Cloud Messaging |
| Location | Geolocator (when required) |
| Image Handling | Cached Network Image |
| Unit Testing | Flutter Test |
| Mocking | Mockito or Mocktail |
| E2E Testing | Integration Test |
| Backend | Django REST Framework |
| Database | PostgreSQL |
| API Format | REST / JSON |

Dependencies should be selected based on project requirements and maintained compatibility.

---

## 4. Mobile Application Architecture

The mobile application communicates with the Pellora backend through HTTPS REST APIs.

```mermaid id="b8vq9a"
flowchart TD
    U["Mobile User"] --> APP["Flutter Application"]

    APP --> UI["Presentation Layer"]
    UI --> STATE["State Management"]
    STATE --> DOMAIN["Domain Layer"]
    DOMAIN --> DATA["Data Layer"]

    DATA --> API["Django REST API"]
    API --> DB["PostgreSQL"]

    API --> NOTIFY["Notification Services"]
    NOTIFY --> FCM["Firebase Cloud Messaging"]
    FCM --> APP
```

Responsibilities:

| Layer | Responsibility |
|---|---|
| Presentation | Screens and widgets |
| State Management | UI state and application state |
| Domain | Business rules and use cases |
| Data | Repositories and data sources |
| Backend | Authoritative business logic and data |

The backend remains the source of truth for bookings, availability, permissions, and business rules.

---

## 5. Repository Structure

Recommended repository structure:

```text id="iy5g5z"
pellora-app/
│
├── android/
├── ios/
│
├── assets/
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   └── animations/
│
├── lib/
│   ├── app/
│   │   ├── app.dart
│   │   ├── router/
│   │   └── theme/
│   │
│   ├── core/
│   │   ├── config/
│   │   ├── constants/
│   │   ├── errors/
│   │   ├── network/
│   │   ├── storage/
│   │   ├── utils/
│   │   └── widgets/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── home/
│   │   ├── discovery/
│   │   ├── services/
│   │   ├── providers/
│   │   ├── bookings/
│   │   ├── availability/
│   │   ├── notifications/
│   │   ├── profile/
│   │   └── reviews/
│   │
│   └── main.dart
│
├── test/
├── integration_test/
├── pubspec.yaml
├── analysis_options.yaml
└── README.md
```

Feature-specific files should remain inside their respective feature directories.

---

## 6. User Roles

The mobile application should support the following roles.

| Role | Access |
|---|---|
| Guest | Browse publicly available services |
| Customer | Book and manage appointments |
| Provider | Manage business and bookings |
| Staff | Access assigned operational functionality |
| Admin | Platform administration, if enabled |

The backend must enforce role and resource permissions.

Hiding a screen or button in Flutter does not provide security.

---

## 7. Core Mobile Features

### 7.1 Authentication

- Customer registration.
- Login.
- Logout.
- Token refresh.
- Password recovery.
- Profile management.
- Session management.

### 7.2 Service Discovery

- Browse service categories.
- Search services.
- Filter services.
- View service details.
- View pricing.
- Browse providers.

### 7.3 Provider Discovery

- View provider profiles.
- View business locations.
- View ratings and reviews.
- View available services.
- Select providers.

### 7.4 Booking

- Select service.
- Select provider.
- Select staff where applicable.
- Select service location.
- Select date.
- Select time.
- Review booking details.
- Submit booking.
- View booking status.

### 7.5 Customer Booking Management

- Upcoming bookings.
- Booking history.
- Booking details.
- Cancellation.
- Rescheduling, when supported.
- Booking notifications.

### 7.6 Provider Management

- Business profile.
- Service management.
- Staff management.
- Working hours.
- Availability.
- Booking management.

Provider functionality can be introduced after the customer booking experience is stable.

---

## 8. Booking Locations

Pellora supports three booking locations.

| Location | Description |
|---|---|
| `at_provider` | Customer visits the provider's studio |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Service is delivered at an event venue |

The mobile application must display the fields required for each location type.

Location validation and service-area rules must be enforced by the backend.

---

## 9. Booking Statuses

The mobile application should support the backend booking statuses.

| Status | Description |
|---|---|
| `requested` | Booking request submitted |
| `confirmed` | Booking accepted |
| `completed` | Service completed |
| `cancelled` | Booking cancelled |
| `no_show` | Customer did not attend |

Display understandable labels rather than exposing internal technical values directly.

---

## 10. API Integration

The mobile application communicates with Django REST Framework.

Base API structure:

```text id="b0g6jn"
https://api.pellora.example/api/v1/
```

Example endpoints:

```text id="bhsp4d"
POST   /auth/register/
POST   /auth/login/
POST   /auth/token/refresh/
GET    /services/
GET    /providers/
GET    /availability/
POST   /bookings/
GET    /bookings/
GET    /bookings/{id}/
POST   /bookings/{id}/cancel/
GET    /profile/
PATCH  /profile/
```

Actual endpoints must follow the backend API contract.

The mobile application must not independently implement authoritative booking or availability rules.

---

## 11. Authentication and Security

The application should use JWT authentication through the backend.

Security requirements:

- Store sensitive tokens securely.
- Use HTTPS.
- Refresh expired access tokens appropriately.
- Handle expired sessions.
- Avoid logging authentication tokens.
- Protect authenticated screens.
- Validate API responses.
- Enforce authorization on the backend.

Use Flutter Secure Storage for sensitive credentials where appropriate.

SharedPreferences must not be used for storing sensitive authentication secrets.

---

## 12. State Management

Riverpod is the recommended state-management solution.

It should manage:

- Authentication state.
- User profile state.
- Service discovery state.
- Provider data.
- Booking state.
- Availability state.
- Notification state.

Use local widget state for simple UI interactions.

Avoid introducing unnecessary global state.

---

## 13. Navigation

Use GoRouter for application navigation.

Suggested navigation structure:

```text id="6f3vdc"
/
├── home
├── discover
│   ├── categories
│   ├── services
│   └── providers
│
├── bookings
│   ├── list
│   └── details/:id
│
├── booking
│   ├── service
│   ├── provider
│   ├── location
│   ├── date-time
│   └── confirmation
│
├── notifications
├── profile
└── auth
    ├── login
    └── register
```

Authenticated routes should be protected through appropriate navigation logic.

Backend authorization remains mandatory.

---

## 14. Push Notifications

Firebase Cloud Messaging can be used for push notifications.

Potential notification events:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking reminder.
- Booking rescheduled.
- Provider updates.

The backend should control notification events and delivery.

The mobile application should register device tokens with the backend and handle token refresh.

---

## 15. Offline and Network Handling

The mobile application should handle:

- No internet connection.
- Slow network requests.
- API timeouts.
- Server errors.
- Expired authentication.
- Failed uploads.

Selected non-sensitive data may be cached for better usability.

However:

- Availability must be refreshed before booking.
- Booking submission must be validated by the backend.
- Cached booking data must not be treated as authoritative.
- Sensitive information must be stored securely.

---

## 16. UI and Design System

The Flutter application should follow the Pellora brand and design system.

Requirements:

- Consistent typography.
- Reusable widgets.
- Consistent colors.
- Responsive layouts.
- Clear booking steps.
- Accessible forms.
- Loading indicators.
- Empty states.
- Error states.

The web and mobile applications should provide a consistent brand experience while respecting platform-specific interaction patterns.

---

## 17. Testing Strategy

Recommended testing levels:

| Test Type | Purpose |
|---|---|
| Unit tests | Business logic and utilities |
| Widget tests | UI component behavior |
| Repository tests | Data and API operations |
| Integration tests | Complete user workflows |
| Platform tests | Android and iOS behavior |

Critical test scenarios:

- Registration and login.
- Token refresh.
- Service discovery.
- Provider selection.
- Availability loading.
- Booking creation.
- Booking cancellation.
- Network failure handling.
- Push notification handling.

---

## 18. Build and Release

The application should support:

- Android development builds.
- Android production builds.
- iOS development builds.
- iOS production builds.

Release requirements:

- Configure application identifiers.
- Configure signing credentials.
- Configure Firebase.
- Set production API endpoints.
- Run automated tests.
- Verify permissions.
- Test on physical devices.
- Generate release artifacts.
- Publish through the appropriate app distribution channels.

Build and release procedures will be documented separately.

---

## 19. Development Phases

### Phase 1: Foundation

- Flutter project setup.
- Application structure.
- Theme.
- Navigation.
- API client.
- Environment configuration.
- Secure storage.

### Phase 2: Authentication

- Registration.
- Login.
- Logout.
- Token refresh.
- Profile.

### Phase 3: Customer Experience

- Home screen.
- Service discovery.
- Provider discovery.
- Service details.
- Booking workflow.
- Booking history.

### Phase 4: Notifications

- Firebase integration.
- Device token registration.
- Push notification handling.
- Booking reminders.

### Phase 5: Provider Features

- Provider dashboard.
- Business profile.
- Services.
- Staff.
- Availability.
- Booking management.

### Phase 6: Release

- Testing.
- Performance optimization.
- Security review.
- Android release.
- iOS release.

---

## 20. Development Principles

1. Use Flutter and Dart exclusively for the mobile application.
2. Follow feature-based organization.
3. Separate presentation, domain, and data responsibilities.
4. Use Riverpod for application state.
5. Use Dio for HTTP communication.
6. Keep API models aligned with backend contracts.
7. Store sensitive data securely.
8. Follow accessibility guidelines.
9. Test important user workflows.
10. Keep business rules on the backend.
11. Avoid unnecessary dependencies.
12. Document significant architectural decisions.

---

## 21. Related Documentation

- `technical/mobile/flutter-setup.md`
- `technical/mobile/project-structure.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/notifications.md`
- `technical/mobile/testing-strategy.md`
- `technical/mobile/build-and-release.md`
- `technical/backend/README.md`
- `technical/architecture/system-architecture.md`