# Mobile Testing Strategy

## 1. Purpose

This document defines the testing strategy for the Pellora Flutter mobile application.

Testing ensures that the application works correctly, handles failures gracefully, and provides a reliable customer experience.

The testing strategy covers:

- Unit testing.
- Widget testing.
- Integration testing.
- API integration testing.
- Authentication testing.
- Booking workflow testing.
- Notification testing.
- Accessibility testing.
- Performance testing.
- Release verification.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

---

## 2. Testing Objectives

The primary objectives are:

1. Verify application functionality.
2. Detect bugs early.
3. Validate API integration.
4. Prevent booking workflow regressions.
5. Verify authentication and authorization behavior.
6. Ensure consistent Android and iOS behavior.
7. Validate error handling.
8. Verify accessibility.
9. Maintain application performance.
10. Reduce production defects.

Testing should be part of normal development, not only a pre-release activity.

---

## 3. Testing Architecture

```mermaid id="w6v7qy"
flowchart TD
    A["Flutter Application"] --> B["Testing Strategy"]

    B --> C["Unit Tests"]
    B --> D["Widget Tests"]
    B --> E["Integration Tests"]
    B --> F["API Tests"]
    B --> G["Manual Tests"]

    C --> H["Dart Logic"]
    D --> I["Flutter UI"]
    E --> J["Complete User Workflows"]
    F --> K["Backend Integration"]
    G --> L["Real Device Verification"]
```

---

## 4. Testing Tools

| Tool | Purpose |
|---|---|
| Flutter Test | Unit and widget testing |
| Integration Test | End-to-end mobile testing |
| Mockito or Mocktail | Mock dependencies |
| Flutter Driver | Legacy integration testing; avoid for new tests |
| GitHub Actions | Automated CI |
| Android Emulator | Android testing |
| iOS Simulator | iOS testing |
| Physical devices | Real-device verification |

Recommended packages:

```bash
flutter pub add --dev mocktail
flutter pub add --dev integration_test
```

Use the Flutter SDK's built-in `flutter_test` package for unit and widget tests.

---

## 5. Unit Testing

Unit tests verify individual functions, classes, and business-independent application logic.

Recommended targets:

- Data models.
- JSON serialization.
- Repository implementations.
- Error mapping.
- Date and time formatting.
- Validators.
- Cache services.
- Secure storage wrappers.
- Notification payload parsing.
- Booking state logic.

### Example

```dart
int calculateTotalPrice(
  int servicePrice,
  int additionalCharge,
) {
  return servicePrice + additionalCharge;
}
```

Test:

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('calculateTotalPrice', () {
    test('adds service price and additional charge', () {
      final result = calculateTotalPrice(500, 100);

      expect(result, 600);
    });
  });
}
```

Unit tests should be fast and independent of external services.

---

## 6. Widget Testing

Widget tests verify the behavior and appearance of Flutter UI components.

Recommended targets:

- Login screen.
- Registration screen.
- Service cards.
- Provider cards.
- Booking forms.
- Date selector.
- Time slot selector.
- Booking summary.
- Booking confirmation.
- Booking history.
- Error screens.
- Notification settings.

### Example

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('displays booking button', (tester) async {
    await tester.pumpWidget(
      const MaterialApp(
        home: Scaffold(
          body: ElevatedButton(
            onPressed: null,
            child: Text('Book Now'),
          ),
        ),
      ),
    );

    expect(find.text('Book Now'), findsOneWidget);
  });
}
```

Widget tests should verify:

- Expected content.
- User interactions.
- Loading states.
- Error states.
- Validation messages.
- Navigation behavior.
- Accessibility semantics.

---

## 7. Integration Testing

Integration tests verify complete application workflows.

Use Flutter's `integration_test` package.

Important workflows include:

### Authentication

- Customer registration.
- Customer login.
- Invalid credentials.
- Token refresh.
- Logout.

### Booking

- Browse services.
- Select provider.
- Select booking location.
- Select appointment date.
- Load available slots.
- Select a time slot.
- Submit booking.
- View confirmation.
- View booking history.
- Cancel booking when permitted.

### Notifications

- Request notification permission.
- Register device token.
- Receive notification.
- Open relevant booking screen.

### Profile

- View customer profile.
- Update profile.
- Handle validation errors.

Integration tests should verify the application as a complete system.

---

## 8. Backend API Integration Testing

Pellora's mobile application communicates with the Django REST API.

Verify:

- API base URL configuration.
- Request headers.
- JWT authentication.
- Token refresh behavior.
- Request serialization.
- Response parsing.
- Pagination.
- Error response handling.
- Network timeouts.
- Unauthorized responses.

Use a dedicated test backend environment where practical.

Do not run destructive integration tests against production data.

The backend API contract is the authoritative reference for request and response formats.

---

## 9. Authentication Testing

Authentication tests should cover:

| Scenario | Expected Result |
|---|---|
| Valid login | Customer authenticated |
| Invalid password | Error displayed |
| Invalid email | Validation error |
| Missing token | Protected request rejected |
| Expired access token | Refresh attempted when supported |
| Invalid refresh token | Session cleared |
| Successful logout | Local authentication state cleared |
| Unauthorized API request | Authentication flow handled |
| Forbidden API request | Permission error displayed |

Verify that tokens are stored using secure storage.

---

## 10. Booking Workflow Testing

Booking is a critical Pellora feature and requires comprehensive testing.

### Service Selection

- Load service categories.
- Load services.
- Select service.
- Handle unavailable service.

### Provider Selection

- Load eligible providers.
- Select provider.
- Handle unavailable provider.

### Location Selection

- Select provider studio.
- Select customer home.
- Select event venue.
- Handle unsupported location.

### Availability

- Load available dates.
- Load time slots.
- Handle empty availability.
- Handle unavailable slots.
- Refresh availability.

### Booking Creation

- Submit valid booking.
- Handle validation failure.
- Handle booking conflict.
- Prevent duplicate submissions.
- Handle network timeout.
- Display backend booking status.

### Booking Management

- View booking history.
- View booking details.
- Cancel eligible booking.
- Handle rejected cancellation.
- Refresh booking information.

The backend must perform final availability and booking validation.

---

## 11. State Management Testing

Riverpod providers should be tested independently where possible.

Test:

- Initial state.
- Loading state.
- Successful data retrieval.
- Error state.
- State refresh.
- State invalidation.
- Dependency overrides.
- Authentication state changes.
- Booking form reset.

Use provider overrides to inject mock repositories.

This avoids requiring real API requests for most provider tests.

---

## 12. Local Storage Testing

Test all local storage services.

### Secure Storage

- Save access token.
- Retrieve access token.
- Delete access token.
- Clear authentication data.

### Preferences

- Save theme preference.
- Retrieve theme preference.
- Handle missing preference.

### Cache

- Save cached data.
- Retrieve cached data.
- Remove cache entries.
- Expire cached data.
- Invalidate booking-related cache.

### Logout

- Clear authentication state.
- Clear user-specific cached information.
- Prevent previous-user data from appearing.

---

## 13. Error Handling Testing

Verify that the application handles expected failures.

| Scenario | Expected Result |
|---|---|
| No internet | Network error displayed |
| Request timeout | Retry option available |
| HTTP 400 | Validation or request error |
| HTTP 401 | Authentication handled |
| HTTP 403 | Permission error |
| HTTP 404 | Resource not found |
| HTTP 409 | Conflict handled |
| HTTP 500 | Generic server error |
| Invalid JSON | Safe parsing failure |
| Unexpected exception | Fallback error state |

Verify that sensitive technical information is never displayed to customers.

---

## 14. Notification Testing

Test:

- Firebase initialization.
- Notification permission.
- FCM token retrieval.
- Device registration.
- Token refresh.
- Foreground notification handling.
- Background notification handling.
- Notification tap navigation.
- Invalid payload handling.
- Logout device cleanup.

Test push notifications on physical Android and iOS devices.

Simulator behavior may not fully represent real push notification delivery.

---

## 15. Accessibility Testing

Accessibility testing should include:

- TalkBack.
- VoiceOver.
- Text scaling.
- Touch target sizes.
- Semantic labels.
- Focus order.
- Color contrast.
- Accessible form validation.
- Booking workflow navigation.

Run Flutter accessibility guideline tests for applicable widgets.

Refer to:

`technical/mobile/accessibility.md`

---

## 16. Performance Testing

Test application performance under realistic conditions.

Measure:

- Application startup time.
- Screen rendering.
- API response handling.
- Scrolling performance.
- Image loading.
- Memory usage.
- Battery usage.
- Large list performance.

Test with both fast and slow network connections.

Use Flutter DevTools for performance analysis.

Refer to:

`technical/mobile/performance-and-optimization.md`

---

## 17. Device and Platform Testing

Pellora should be tested on Android and iOS.

### Android

Test:

- Minimum supported Android version.
- Current supported Android version.
- Different screen sizes.
- Different screen densities.
- Permission behavior.
- Notification behavior.
- Back navigation.

### iOS

Test:

- Minimum supported iOS version.
- Current supported iOS version.
- Different screen sizes.
- Safe areas.
- Permission behavior.
- Notification behavior.
- Navigation gestures.

### Physical Devices

At least one representative physical Android device and one physical iPhone should be used before production release.

---

## 18. Test Directory Structure

Recommended structure:

```text
test/
├── core/
│   ├── errors/
│   ├── storage/
│   └── network/
│
├── features/
│   ├── auth/
│   ├── services/
│   ├── providers/
│   ├── bookings/
│   ├── profile/
│   └── notifications/
│
└── helpers/
    ├── test_data.dart
    ├── mock_repositories.dart
    └── test_app.dart

integration_test/
├── auth_test.dart
├── booking_workflow_test.dart
├── booking_history_test.dart
└── notification_test.dart
```

Organize tests according to application features.

---

## 19. Running Tests

### Run All Tests

```bash
flutter test
```

### Run Specific Test File

```bash
flutter test test/features/bookings/booking_test.dart
```

### Run Integration Tests

```bash
flutter test integration_test/booking_workflow_test.dart
```

Integration tests must be executed on a configured emulator, simulator, or physical device.

### Static Analysis

```bash
flutter analyze
```

### Formatting

```bash
dart format .
```

---

## 20. GitHub Actions CI

Run automated checks whenever code is pushed or a pull request is opened.

Example workflow:

```yaml
name: Flutter CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Install dependencies
        run: flutter pub get

      - name: Check formatting
        run: dart format --output=none --set-exit-if-changed .

      - name: Analyze
        run: flutter analyze

      - name: Run tests
        run: flutter test
```

Pin GitHub Actions to reviewed versions or commit SHAs according to the repository's CI security policy.

Additional jobs can be introduced for:

- Android builds.
- iOS builds on macOS runners.
- Integration tests.
- Release verification.

---

## 21. Test Data Management

Use controlled test data.

Recommended data:

- Test customers.
- Test providers.
- Test services.
- Test booking records.
- Test availability schedules.
- Test notification payloads.

Rules:

1. Do not use real customer information.
2. Keep test data separate from production.
3. Make tests repeatable.
4. Clean up generated test records.
5. Avoid tests depending on execution order.
6. Use predictable test fixtures.

---

## 22. Testing Best Practices

1. Write tests alongside new features.
2. Test business-independent logic separately.
3. Mock external dependencies where appropriate.
4. Avoid unnecessary network calls in unit tests.
5. Test error and empty states.
6. Test important booking workflows end to end.
7. Keep test data isolated.
8. Run static analysis before committing.
9. Run relevant tests before opening a pull request.
10. Fix flaky tests rather than ignoring them.

---

## 23. Definition of Done

A mobile feature is considered ready when:

- [ ] Implementation is complete.
- [ ] Unit tests are added.
- [ ] Widget tests are added where applicable.
- [ ] Integration tests cover critical workflows.
- [ ] Error states are handled.
- [ ] API integration is verified.
- [ ] Accessibility requirements are checked.
- [ ] Flutter analysis passes.
- [ ] Formatting checks pass.
- [ ] Relevant tests pass.
- [ ] Android behavior is verified.
- [ ] iOS behavior is verified where applicable.
- [ ] Code review is completed.

---

## 24. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/notifications.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/accessibility.md`
- `technical/mobile/performance-and-optimization.md`
- `technical/mobile/build-and-release.md`
- `technical/backend/testing-strategy.md`