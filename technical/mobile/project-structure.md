# Mobile Project Structure

## 1. Purpose

This document defines the directory structure, file organization, naming conventions, and architectural boundaries for the Pellora Flutter mobile application.

The goal is to maintain a codebase that is:

- Scalable.
- Maintainable.
- Testable.
- Reusable.
- Easy to navigate.
- Consistent across development teams.

Repository: `pellora-app`

Technology: Flutter and Dart.

---

## 2. Architecture Approach

Pellora uses a feature-first project structure combined with layered architecture.

Each feature owns its presentation, domain, and data-related code.

The application also contains a shared `core` layer for infrastructure and reusable functionality.

```mermaid id="5f3x2a"
flowchart TD
    A["Flutter Application"] --> B["App Layer"]
    A --> C["Core Layer"]
    A --> D["Feature Modules"]

    B --> E["Router and Theme"]
    C --> F["Network, Storage, Errors"]
    D --> G["Auth"]
    D --> H["Discovery"]
    D --> I["Bookings"]
    D --> J["Providers"]
    D --> K["Profile"]
```

---

## 3. Root Directory Structure

Recommended structure:

```text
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
│   ├── core/
│   ├── features/
│   └── main.dart
│
├── test/
│   ├── core/
│   ├── features/
│   └── helpers/
│
├── integration_test/
│
├── .gitignore
├── analysis_options.yaml
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

### Root Directory Responsibilities

| Directory/File | Responsibility |
|---|---|
| `android/` | Android native configuration |
| `ios/` | iOS native configuration |
| `assets/` | Application assets |
| `lib/` | Main Dart source code |
| `test/` | Unit and widget tests |
| `integration_test/` | End-to-end application tests |
| `pubspec.yaml` | Dependencies and asset configuration |
| `analysis_options.yaml` | Dart analyzer rules |
| `README.md` | Project documentation |

---

## 4. Application Layer

The `app` directory contains application-level configuration.

Structure:

```text
lib/app/
├── app.dart
├── router/
│   ├── app_router.dart
│   ├── route_names.dart
│   └── route_guards.dart
│
└── theme/
    ├── app_theme.dart
    ├── app_colors.dart
    ├── app_text_styles.dart
    └── app_dimensions.dart
```

Responsibilities:

- Application initialization.
- Root widget.
- Navigation configuration.
- Global theme.
- Application-wide visual settings.

Do not place feature-specific business logic here.

---

## 5. Core Layer

The `core` directory contains functionality shared across multiple features.

Structure:

```text
lib/core/
├── config/
│   ├── app_config.dart
│   └── environment.dart
│
├── constants/
│   ├── api_constants.dart
│   └── app_constants.dart
│
├── errors/
│   ├── app_exception.dart
│   ├── app_failure.dart
│   └── error_handler.dart
│
├── network/
│   ├── api_client.dart
│   ├── api_interceptors.dart
│   └── network_info.dart
│
├── storage/
│   ├── secure_storage_service.dart
│   └── preferences_service.dart
│
├── utils/
│   ├── date_utils.dart
│   ├── validators.dart
│   └── formatters.dart
│
└── widgets/
    ├── app_button.dart
    ├── app_text_field.dart
    ├── app_loader.dart
    └── app_error_view.dart
```

### Core Responsibilities

| Module | Responsibility |
|---|---|
| Config | Environment configuration |
| Constants | Shared constants |
| Errors | Error handling |
| Network | HTTP client and interceptors |
| Storage | Secure and non-sensitive local storage |
| Utils | Shared utilities |
| Widgets | Reusable UI components |

Only functionality genuinely shared across features should be placed in `core`.

---

## 6. Feature-Based Structure

The `features` directory contains Pellora business modules.

Recommended features:

```text
lib/features/
├── auth/
├── home/
├── discovery/
├── services/
├── providers/
├── availability/
├── bookings/
├── notifications/
├── profile/
└── reviews/
```

Each feature should be independently organized.

---

## 7. Feature Module Structure

Recommended structure:

```text
features/bookings/
├── data/
│   ├── datasources/
│   │   └── booking_remote_datasource.dart
│   │
│   ├── models/
│   │   └── booking_model.dart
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
│       └── cancel_booking.dart
│
└── presentation/
    ├── providers/
    │   └── booking_providers.dart
    │
    ├── screens/
    │   ├── booking_list_screen.dart
    │   ├── booking_details_screen.dart
    │   └── create_booking_screen.dart
    │
    └── widgets/
        ├── booking_card.dart
        └── booking_status_badge.dart
```

Not every feature requires every directory.

Use this structure where it provides meaningful separation rather than creating empty layers unnecessarily.

---

## 8. Authentication Feature

Structure:

```text
features/auth/
├── data/
│   ├── datasources/
│   │   └── auth_remote_datasource.dart
│   ├── models/
│   │   └── user_model.dart
│   └── repositories/
│       └── auth_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   └── user.dart
│   ├── repositories/
│   │   └── auth_repository.dart
│   └── usecases/
│       ├── login.dart
│       ├── register.dart
│       └── logout.dart
│
└── presentation/
    ├── providers/
    ├── screens/
    │   ├── login_screen.dart
    │   └── register_screen.dart
    └── widgets/
```

Responsibilities:

- Registration.
- Login.
- Logout.
- Token refresh.
- Current user.
- Authentication state.

---

## 9. Discovery Feature

Structure:

```text
features/discovery/
├── data/
│   ├── datasources/
│   ├── models/
│   └── repositories/
│
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
│
└── presentation/
    ├── providers/
    ├── screens/
    │   ├── discovery_screen.dart
    │   ├── category_screen.dart
    │   └── search_screen.dart
    └── widgets/
        ├── category_card.dart
        ├── service_card.dart
        └── provider_card.dart
```

Responsibilities:

- Service discovery.
- Category browsing.
- Provider discovery.
- Search.
- Filtering.

---

## 10. Booking Feature

Structure:

```text
features/bookings/
├── data/
│   ├── datasources/
│   ├── models/
│   └── repositories/
│
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
│
└── presentation/
    ├── providers/
    ├── screens/
    │   ├── booking_list_screen.dart
    │   ├── booking_details_screen.dart
    │   └── booking_confirmation_screen.dart
    └── widgets/
        ├── booking_card.dart
        ├── booking_status_badge.dart
        └── booking_summary.dart
```

Responsibilities:

- Booking creation.
- Booking details.
- Booking history.
- Cancellation.
- Rescheduling where supported.

---

## 11. Availability Feature

Structure:

```text
features/availability/
├── data/
│   ├── datasources/
│   ├── models/
│   └── repositories/
│
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
│
└── presentation/
    ├── providers/
    ├── screens/
    │   └── availability_screen.dart
    └── widgets/
        ├── calendar_widget.dart
        └── time_slot_selector.dart
```

Responsibilities:

- Load available dates.
- Load available time slots.
- Display unavailable slots.
- Select appointment times.

The backend must validate availability again during booking creation.

---

## 12. Naming Conventions

Follow Dart naming conventions.

| Element | Convention | Example |
|---|---|---|
| Files | snake_case | `booking_screen.dart` |
| Classes | UpperCamelCase | `BookingScreen` |
| Variables | lowerCamelCase | `bookingId` |
| Methods | lowerCamelCase | `createBooking()` |
| Constants | lowerCamelCase | `defaultTimeout` |
| Enums | UpperCamelCase | `BookingStatus` |
| Providers | lowerCamelCase | `bookingProvider` |

Avoid unclear abbreviations.

Use descriptive names that communicate responsibility.

---

## 13. Dependency Rules

Maintain clear architectural boundaries.

Recommended dependency direction:

```mermaid id="x7f4jm"
flowchart TD
    P["Presentation Layer"] --> D["Domain Layer"]
    A["Data Layer"] --> D
    P --> A["Data Layer through Providers / DI"]
```

More specifically:

- Presentation depends on domain abstractions.
- Data implements domain repository contracts.
- Domain should not depend on Flutter UI or Dio.
- Core provides shared infrastructure.
- Features should avoid depending directly on unrelated feature internals.

Use dependency injection through Riverpod providers.

Avoid circular dependencies.

---

## 14. Models and Entities

Keep API models separate from domain entities when the application requires meaningful transformation or isolation from API-specific structures.

Example:

```dart
class Booking {
  final String id;
  final String serviceId;
  final String providerId;
  final DateTime startAt;
  final DateTime endAt;
  final String status;

  const Booking({
    required this.id,
    required this.serviceId,
    required this.providerId,
    required this.startAt,
    required this.endAt,
    required this.status,
  });
}
```

API serialization should be handled by data models.

Do not expose database implementation details to the presentation layer.

---

## 15. Testing Structure

Tests should mirror the application structure.

Example:

```text
test/
├── core/
│   ├── network/
│   └── utils/
│
├── features/
│   ├── auth/
│   │   ├── auth_repository_test.dart
│   │   └── login_screen_test.dart
│   │
│   ├── bookings/
│   │   ├── booking_repository_test.dart
│   │   ├── booking_provider_test.dart
│   │   └── booking_screen_test.dart
│   │
│   └── discovery/
│
└── helpers/
    ├── test_helpers.dart
    └── mock_data.dart
```

Integration tests:

```text
integration_test/
├── auth_flow_test.dart
├── booking_flow_test.dart
└── navigation_test.dart
```

Tests should cover important business and user interactions.

---

## 16. Asset Organization

Keep assets organized by type.

```text
assets/
├── images/
│   ├── logo/
│   ├── onboarding/
│   ├── categories/
│   └── placeholders/
│
├── icons/
├── fonts/
└── animations/
```

Declare assets and fonts in `pubspec.yaml`.

Avoid unnecessarily large image assets.

Use optimized image formats where supported.

---

## 17. Code Organization Rules

1. Keep feature-specific code inside its feature.
2. Keep shared infrastructure inside `core`.
3. Keep application configuration inside `app`.
4. Avoid oversized files.
5. Separate API models from domain entities where useful.
6. Keep UI widgets focused.
7. Use Riverpod for dependency injection and state management.
8. Avoid circular dependencies.
9. Add tests alongside new functionality.
10. Remove unused files and dependencies.

---

## 18. Implementation Order

Recommended implementation order:

1. Root project setup.
2. Application configuration.
3. Theme and shared widgets.
4. Network infrastructure.
5. Secure storage.
6. Routing.
7. Authentication feature.
8. Home feature.
9. Discovery feature.
10. Provider feature.
11. Availability feature.
12. Booking feature.
13. Notifications.
14. Profile.
15. Reviews.
16. Provider management.

---

## 19. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/flutter-setup.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/testing-strategy.md`