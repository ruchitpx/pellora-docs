# Mobile State Management

## 1. Purpose

This document defines the state management strategy for the Pellora Flutter mobile application.

Pellora uses **Riverpod** to manage application state, feature state, asynchronous API operations, and dependency injection.

The objective is to maintain predictable, testable, and scalable application state.

**Repository:** `pellora-app`

**Technology:** Flutter, Dart, Riverpod.

---

## 2. Why Riverpod?

Riverpod provides a structured approach to managing application state.

Benefits:

- Dependency injection.
- Reactive state updates.
- Asynchronous state management.
- Testability.
- Separation of UI and business logic.
- Provider lifecycle management.
- Dependency overrides for testing.

Riverpod should be used consistently across the application.

Avoid introducing multiple state management libraries without a clear requirement.

---

## 3. State Management Architecture

The application follows this data flow:

```mermaid
flowchart TD
    UI["Flutter UI"] --> P["Riverpod Provider"]
    P --> R["Repository"]
    R --> API["Django REST API"]
    API --> R
    R --> P
    P --> UI
```

Responsibilities:

| Component | Responsibility |
|---|---|
| UI | Displays state and receives user interactions |
| Provider | Manages state and application operations |
| Repository | Retrieves and transforms data |
| API client | Communicates with backend |
| Backend | Enforces business rules and persists data |

Widgets should not directly execute HTTP requests.

---

## 4. Types of Application State

Pellora separates state into the following categories.

### 4.1 Local UI State

State used by individual widgets.

Examples:

- Password visibility.
- Selected tab.
- Expanded sections.
- Temporary search input.
- Dialog visibility.

Use Flutter's `StatefulWidget` or local widget state where appropriate.

Do not create global providers for simple local UI state.

### 4.2 Feature State

State shared within a feature.

Examples:

- Selected service.
- Selected provider.
- Selected booking location.
- Selected date.
- Selected time slot.

Use Riverpod providers.

### 4.3 Remote State

Data retrieved from the backend.

Examples:

- Services.
- Categories.
- Provider profiles.
- Availability.
- Bookings.
- Reviews.

Use asynchronous Riverpod providers.

### 4.4 Authentication State

Application-wide authentication information.

Examples:

- Current user.
- Authentication status.
- Token refresh status.
- Session expiration.

Authentication state should be managed centrally.

### 4.5 Application State

State shared across the application.

Examples:

- Theme preference.
- Language preference.
- Application configuration.

Use global providers only when multiple features need the state.

---

## 5. Provider Organization

Providers should be located inside their corresponding feature.

Example:

```text
lib/features/
├── auth/
│   └── presentation/
│       └── providers/
│           └── auth_providers.dart
│
├── discovery/
│   └── presentation/
│       └── providers/
│           └── discovery_providers.dart
│
├── bookings/
│   └── presentation/
│       └── providers/
│           └── booking_providers.dart
│
└── profile/
    └── presentation/
        └── providers/
            └── profile_providers.dart
```

Shared infrastructure providers should be placed in the appropriate `core` directory.

---

## 6. Provider Types

Use Riverpod provider types according to their responsibilities.

| Provider Type | Use Case |
|---|---|
| Provider | Dependencies and synchronous values |
| FutureProvider | Asynchronous read operations |
| StreamProvider | Stream-based data |
| NotifierProvider | Synchronous mutable state |
| AsyncNotifierProvider | Asynchronous state and operations |

Prefer modern Riverpod APIs and code generation when it improves consistency.

Avoid mixing outdated provider patterns with newer Riverpod APIs.

---

## 7. Dependency Injection

Riverpod should provide dependencies to application features.

Example:

```dart
final apiClientProvider = Provider<ApiClient>((ref) {
  return ApiClient();
});
```

Repository provider:

```dart
final bookingRepositoryProvider =
    Provider<BookingRepository>((ref) {
  final apiClient = ref.watch(apiClientProvider);

  return BookingRepositoryImpl(
    apiClient: apiClient,
  );
});
```

Feature providers should depend on repository abstractions where practical.

This makes it easier to replace implementations during testing.

---

## 8. Asynchronous State Management

API operations are asynchronous.

Use `AsyncValue` to represent:

- Loading.
- Data.
- Error.

Example:

```dart
final bookingsProvider =
    FutureProvider<List<Booking>>((ref) async {
  final repository = ref.watch(bookingRepositoryProvider);

  return repository.getBookings();
});
```

UI example:

```dart
class BookingListScreen extends ConsumerWidget {
  const BookingListScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final bookings = ref.watch(bookingsProvider);

    return bookings.when(
      loading: () => const CircularProgressIndicator(),
      error: (error, stackTrace) {
        return const Text('Unable to load bookings.');
      },
      data: (items) {
        return ListView.builder(
          itemCount: items.length,
          itemBuilder: (context, index) {
            return Text(items[index].id);
          },
        );
      },
    );
  }
}
```

The UI should provide suitable feedback for all three states.

---

## 9. Authentication State

Authentication state is shared across the application.

Recommended states:

- Initializing.
- Unauthenticated.
- Authenticated.
- Session expired.

Example conceptual model:

```dart
sealed class AuthState {
  const AuthState();
}

class AuthInitial extends AuthState {
  const AuthInitial();
}

class Authenticated extends AuthState {
  final User user;

  const Authenticated(this.user);
}

class Unauthenticated extends AuthState {
  const Unauthenticated();
}
```

Authentication responsibilities:

- Load stored session information.
- Authenticate users.
- Refresh tokens.
- Load current user.
- Handle logout.
- Clear session information.

Do not store passwords in application state.

Sensitive tokens should be managed through secure storage.

---

## 10. Booking State

Booking state should be managed within the booking feature.

Possible state:

```dart
class BookingFormState {
  final String? serviceId;
  final String? providerId;
  final String? locationType;
  final DateTime? selectedDate;
  final String? selectedTimeSlotId;

  const BookingFormState({
    this.serviceId,
    this.providerId,
    this.locationType,
    this.selectedDate,
    this.selectedTimeSlotId,
  });
}
```

Booking state responsibilities:

- Selected service.
- Selected provider.
- Selected location.
- Selected date.
- Selected time slot.
- Booking submission status.
- Booking result.

When a user changes the provider or service, dependent selections should be reset when they are no longer valid.

Availability should be refreshed when relevant booking inputs change.

---

## 11. State Invalidation and Refresh

Remote data can become outdated.

Use provider invalidation or refresh when an operation changes relevant backend data.

Examples:

| Operation | State to Refresh |
|---|---|
| Create booking | Booking list and relevant availability |
| Cancel booking | Booking list and relevant availability |
| Update profile | Current user profile |
| Add review | Provider reviews |
| Update service | Relevant service information |

Example:

```dart
ref.invalidate(bookingsProvider);
```

Avoid refreshing unrelated application data.

---

## 12. State Persistence

Only persist state that needs to survive application restarts.

Recommended storage:

| Data | Storage |
|---|---|
| Access token | Secure storage |
| Refresh token | Secure storage |
| Theme preference | SharedPreferences |
| Language preference | SharedPreferences |
| Temporary booking form | In-memory state |
| Booking history | Backend API |
| User profile | Backend API |

Do not persist sensitive information in ordinary preferences.

Avoid persisting temporary UI state without a clear requirement.

---

## 13. Error State Management

Errors should be translated into user-friendly application states.

Examples:

| Error | UI Response |
|---|---|
| Network unavailable | Connection error |
| Invalid credentials | Login error |
| Session expired | Reauthentication |
| Booking conflict | Select another time |
| Validation failure | Field-level message |
| Server error | Retry option |

Technical exception details should remain available for controlled logging and debugging.

Do not expose internal stack traces to customers.

---

## 14. State Management Testing

Riverpod providers should be independently testable.

Testing should cover:

- Initial state.
- Successful data loading.
- Loading state.
- Error state.
- State updates.
- Provider invalidation.
- Authentication changes.
- Booking submission.
- Dependency overrides.

Example:

```dart
test('booking provider returns bookings', () async {
  final container = ProviderContainer(
    overrides: [
      bookingRepositoryProvider.overrideWithValue(
        FakeBookingRepository(),
      ),
    ],
  );

  addTearDown(container.dispose);

  final result = await container.read(
    bookingsProvider.future,
  );

  expect(result, isNotEmpty);
});
```

Use fake repositories or mocks instead of depending on production APIs.

---

## 15. Performance Considerations

Follow these practices:

1. Avoid unnecessary global state.
2. Keep providers focused.
3. Use `select` when only part of a state is needed.
4. Avoid unnecessary provider invalidation.
5. Dispose temporary resources correctly.
6. Avoid expensive calculations inside widget builds.
7. Use pagination for large datasets.
8. Cache suitable remote data.
9. Avoid unnecessary state persistence.
10. Keep asynchronous operations manageable.

Example:

```dart
final userName = ref.watch(
  authProvider.select(
    (state) => state.user?.name,
  ),
);
```

This helps widgets listen only to relevant state changes.

---

## 16. State Management Rules

1. Use Riverpod consistently.
2. Keep feature providers inside their feature.
3. Keep simple widget state local.
4. Use asynchronous providers for remote operations.
5. Keep HTTP calls inside data sources.
6. Keep repository responsibilities separate.
7. Do not store passwords.
8. Store sensitive tokens securely.
9. Invalidate affected data after mutations.
10. Test important providers.
11. Avoid unnecessary global state.
12. Keep backend data authoritative.

---

## 17. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/project-structure.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/navigation-and-routing.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/testing-strategy.md`