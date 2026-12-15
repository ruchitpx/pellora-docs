# Mobile Application Architecture

## 1. Purpose

This document describes the architecture of the Pellora Flutter mobile application.

It defines:

- Application architecture.
- Architectural layers.
- Feature boundaries.
- State management.
- API communication.
- Authentication.
- Navigation.
- Data flow.
- Error handling.
- Security principles.

The objective is to build a scalable mobile application that communicates with the Pellora Django REST API.

**Repository:** `pellora-app`

**Technology:** Flutter and Dart.

---

## 2. Architecture Overview

Pellora follows a feature-first architecture with separation of presentation, domain, and data responsibilities.

The mobile application communicates with the same backend API used by the Angular web application.

```mermaid
flowchart TD
    U["Customer"] --> M["Flutter Mobile Application"]

    M --> P["Presentation Layer"]
    P --> D["Domain Layer"]
    P --> S["Riverpod State Management"]

    D --> R["Repository Contracts"]
    R --> A["Data Layer"]

    A --> N["Dio HTTP Client"]
    N --> API["Django REST API"]

    API --> DB["PostgreSQL"]
    API --> EXT["External Services"]
```

### Core Principles

1. Backend is the source of truth.
2. Business rules are enforced by the backend.
3. Features are organized independently.
4. UI and business logic remain separated.
5. API communication is centralized.
6. Sensitive information is stored securely.
7. Application state is predictable.
8. Important operations are testable.

---

## 3. Technology Stack

| Layer | Technology |
|---|---|
| Programming language | Dart |
| UI framework | Flutter |
| UI components | Material |
| State management | Riverpod |
| Navigation | GoRouter |
| HTTP client | Dio |
| Secure storage | Flutter Secure Storage |
| Preferences | SharedPreferences |
| JSON serialization | json_serializable |
| Push notifications | Firebase Cloud Messaging |
| Unit testing | Flutter Test |
| Integration testing | integration_test |

Dependencies should be added only when they provide a clear project benefit.

---

## 4. Architectural Layers

Pellora uses three primary architectural layers.

```mermaid
flowchart TD
    subgraph Presentation
        UI["Screens and Widgets"]
        STATE["Riverpod Providers"]
    end

    subgraph Domain
        ENTITY["Entities"]
        USE["Use Cases"]
        CONTRACT["Repository Contracts"]
    end

    subgraph Data
        MODEL["API Models"]
        REPO["Repository Implementations"]
        SOURCE["Remote Data Sources"]
    end

    UI --> STATE
    STATE --> USE
    USE --> CONTRACT
    REPO --> CONTRACT
    REPO --> SOURCE
    SOURCE --> MODEL
```

### 4.1 Presentation Layer

Responsible for displaying application interfaces and handling user interactions.

Contains:

- Screens.
- Widgets.
- State providers.
- UI-specific validation.
- Loading states.
- Error states.

Examples:

- Login screen.
- Service discovery screen.
- Provider details screen.
- Booking screen.
- Profile screen.

Presentation must not contain direct database or HTTP implementation details.

### 4.2 Domain Layer

Contains application business concepts and rules that are useful independently of the UI and API implementation.

Contains:

- Entities.
- Repository contracts.
- Use cases.

Examples:

- Booking.
- Service.
- Provider.
- Customer.
- Create booking.
- Cancel booking.
- Get available slots.

The domain layer should not depend on Flutter widgets, Dio, or API serialization libraries.

### 4.3 Data Layer

Responsible for retrieving and transforming data.

Contains:

- Remote data sources.
- API models.
- Repository implementations.
- Serialization.
- API response mapping.

The data layer communicates with the Django REST API.

---

## 5. Feature-First Architecture

Application functionality is divided into independent feature modules.

```text
lib/
├── app/
│   ├── router/
│   └── theme/
│
├── core/
│   ├── config/
│   ├── errors/
│   ├── network/
│   ├── storage/
│   └── widgets/
│
├── features/
│   ├── auth/
│   ├── home/
│   ├── discovery/
│   ├── services/
│   ├── providers/
│   ├── availability/
│   ├── bookings/
│   ├── notifications/
│   ├── profile/
│   └── reviews/
│
└── main.dart
```

Each feature should own its functionality and avoid unnecessary dependencies on other features.

For example, the booking feature should not directly access internal implementation details of the authentication feature.

Shared functionality should be exposed through appropriate abstractions.

---

## 6. Application Initialization

The application should initialize essential services before displaying the main interface.

Initialization responsibilities:

1. Initialize Flutter bindings.
2. Load environment configuration.
3. Initialize Firebase when configured.
4. Initialize secure storage services.
5. Configure the HTTP client.
6. Configure dependency providers.
7. Configure application routing.
8. Start the Flutter application.

Example:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  runApp(
    const ProviderScope(
      child: PelloraApp(),
    ),
  );
}

class PelloraApp extends StatelessWidget {
  const PelloraApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'Pellora',
      routerConfig: appRouter,
    );
  }
}
```

Application initialization should remain lightweight.

Long-running initialization should be handled asynchronously with an appropriate loading or startup state.

---

## 7. State Management Architecture

Pellora uses Riverpod for:

- Application state.
- Feature state.
- API data.
- Dependency injection.
- Authentication state.
- Loading and error states.

Recommended state categories:

| State Type | Examples |
|---|---|
| Local UI state | Selected tab, expanded section |
| Feature state | Selected service, selected provider |
| Remote state | Services, bookings, availability |
| Authentication state | Current user, login status |
| Application state | Theme, configuration |

Do not store all application data in a single global provider.

Each feature should manage its own state.

---

## 8. Navigation Architecture

Pellora uses GoRouter for declarative navigation.

Main navigation areas:

- Splash or startup.
- Authentication.
- Home.
- Discovery.
- Service details.
- Provider details.
- Availability.
- Booking.
- Booking history.
- Profile.

Example route structure:

```text
/
├── /login
├── /register
└── /home
    ├── /discover
    ├── /services/:serviceId
    ├── /providers/:providerId
    ├── /bookings
    ├── /bookings/:bookingId
    └── /profile
```

Navigation guards should consider authentication and authorization state.

The backend must independently enforce authorization for every protected API operation.

---

## 9. API Communication Architecture

The mobile application communicates with the backend using REST APIs over HTTPS.

```mermaid
flowchart LR
    UI["Flutter UI"] --> RP["Riverpod Provider"]
    RP --> REPO["Repository"]
    REPO --> DS["Remote Data Source"]
    DS --> DIO["Dio Client"]
    DIO --> API["Django REST API"]
    API --> DIO
    DIO --> DS
    DS --> REPO
    REPO --> RP
    RP --> UI
```

### Responsibilities

**Dio Client**
- HTTP requests.
- Base URL.
- Headers.
- Timeouts.
- Interceptors.

**Remote Data Source**
- API endpoint calls.
- Request parameters.
- Response parsing.

**Repository**
- Data transformation.
- Domain model mapping.
- Error translation.

**Riverpod Provider**
- Exposes application data.
- Manages asynchronous state.
- Connects UI with repository operations.

The Flutter application must not connect directly to PostgreSQL.

---

## 10. Authentication Architecture

Authentication is handled by the Django REST API.

Expected authentication capabilities:

- Registration.
- Login.
- Access token.
- Refresh token.
- Logout.
- Current user.
- Token expiration handling.

Recommended flow:

```mermaid
sequenceDiagram
    participant U as User
    participant M as Flutter App
    participant API as Django API
    participant S as Secure Storage

    U->>M: Login
    M->>API: Submit credentials
    API-->>M: Access and refresh tokens
    M->>S: Store tokens securely
    M-->>U: Authenticated interface

    M->>API: Protected API request
    API-->>M: Protected response
```

Security requirements:

- Use HTTPS.
- Store sensitive tokens in secure storage.
- Avoid storing passwords.
- Handle expired access tokens.
- Prevent multiple simultaneous refresh operations.
- Clear local authentication data on logout.
- Never expose tokens in logs.

Token rotation and revocation must follow the backend authentication design.

---

## 11. Booking Architecture

Booking functionality is one of the core features of Pellora.

The mobile application provides the booking interface, while the backend controls booking rules.

Booking flow:

```mermaid
flowchart TD
    A["Select Service"] --> B["Select Provider"]
    B --> C["Select Location"]
    C --> D["Select Date"]
    D --> E["Load Available Slots"]
    E --> F["Select Time"]
    F --> G["Review Booking"]
    G --> H["Submit Booking"]
    H --> I["Backend Validation"]
    I --> J["Booking Created"]
```

The application supports these booking locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

The backend validates:

- Provider availability.
- Staff availability.
- Service duration.
- Booking conflicts.
- Location eligibility.
- Booking permissions.
- Applicable cancellation rules.

The mobile application must never assume that a previously displayed time slot remains available.

If the backend rejects a booking because availability changed, the application should display a clear message and allow the customer to select another slot.

---

## 12. Date and Time Handling

Pellora must handle appointment dates and times consistently.

Rules:

1. Receive timestamps from the API in an agreed ISO 8601 format.
2. Interpret timezone information correctly.
3. Store and transmit appointment timestamps according to the API contract.
4. Display dates and times in the relevant provider's business timezone.
5. Avoid relying on the customer's device timezone for business scheduling.
6. Handle daylight-saving transitions where applicable.

The default business timezone is `Asia/Kolkata`.

The backend remains responsible for authoritative appointment-time validation.

---

## 13. Error Handling Architecture

Errors should be handled consistently across features.

Error categories:

| Error | Application Behavior |
|---|---|
| Network failure | Show connection message |
| Authentication failure | Request reauthentication |
| Permission denied | Show access message |
| Validation failure | Show field-level errors |
| Booking conflict | Request another time slot |
| Server error | Show retry option |
| Unexpected error | Show generic error message |

Recommended flow:

```mermaid
flowchart TD
    A["API Request"] --> B["Response or Exception"]
    B --> C["Error Mapping"]
    C --> D["Repository Result"]
    D --> E["Riverpod State"]
    E --> F["UI Feedback"]
```

Do not expose internal server exceptions or stack traces to customers.

---

## 14. Offline and Caching Strategy

The application may cache selected non-sensitive data.

Potential cached data:

- Service categories.
- Service information.
- Provider profiles.
- Customer preferences.
- Previously viewed information.

Booking availability should be refreshed before booking submission.

The application must not treat cached availability as authoritative.

Sensitive authentication information must use secure storage.

Offline functionality should be introduced incrementally.

---

## 15. Push Notification Architecture

Firebase Cloud Messaging is used for push notifications.

Expected notification events:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking reminder.
- Booking status updated.

Architecture:

```mermaid
flowchart LR
    API["Django Backend"] --> FCM["Firebase Cloud Messaging"]
    FCM --> APP["Flutter Application"]
    APP --> N["Notification Handler"]
    N --> UI["Relevant Screen"]
```

The backend determines when notifications should be sent.

The mobile application handles:

- Permission requests.
- Device registration.
- Token updates.
- Foreground notifications.
- Background notifications.
- Notification tap navigation.

Notification delivery must not be treated as guaranteed.

Important booking information should also be available through authenticated API requests.

---

## 16. Security Architecture

Security requirements:

- HTTPS for API communication.
- Secure token storage.
- No hardcoded secrets.
- Input validation.
- Safe error handling.
- Authentication-aware routing.
- Permission-aware UI.
- Dependency updates.
- Secure notification handling.

Never rely on mobile UI restrictions as the only authorization mechanism.

All sensitive business operations must be authorized by the backend.

---

## 17. Testing Architecture

Testing should cover all architectural layers.

| Layer | Testing Approach |
|---|---|
| Presentation | Widget tests |
| State management | Provider tests |
| Domain | Unit tests |
| Data | Repository and data source tests |
| API integration | Integration tests |
| Full workflows | End-to-end tests |

Important scenarios:

- Successful login.
- Failed login.
- Token expiration.
- Service discovery.
- Provider selection.
- Availability loading.
- Booking creation.
- Booking conflict.
- Booking cancellation.
- Push notification navigation.

Use mocked dependencies for isolated tests.

Use a dedicated test environment for backend integration tests.

---

## 18. Scalability and Maintainability

The architecture should support future functionality without requiring a complete redesign.

Potential future additions:

- Provider mobile dashboard.
- In-app payments.
- Maps and location services.
- Advanced search.
- Customer loyalty.
- Promotional offers.
- In-app messaging.
- Multiple languages.
- Offline improvements.

New functionality should be introduced as feature modules or extensions of existing modules.

Avoid introducing unnecessary architectural complexity before it is required.

---

## 19. Architecture Rules

1. Flutter communicates only with the backend API.
2. Django owns business rules.
3. PostgreSQL is accessed only through the backend.
4. Features maintain clear boundaries.
5. Presentation remains separate from data access.
6. Riverpod manages state and dependency injection.
7. GoRouter manages navigation.
8. Dio handles HTTP communication.
9. Secure storage handles sensitive local data.
10. Backend responses determine booking outcomes.
11. Tests accompany important functionality.
12. Shared code belongs in `core` only when genuinely reusable.

---

## 20. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/flutter-setup.md`
- `technical/mobile/project-structure.md`
- `technical/mobile/state-management.md`
- `technical/mobile/navigation-and-routing.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/notifications.md`
- `technical/mobile/testing-strategy.md`