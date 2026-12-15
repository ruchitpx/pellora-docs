# Mobile Navigation and Routing

## 1. Purpose

This document defines the navigation and routing architecture for the Pellora Flutter mobile application.

Pellora uses **GoRouter** for declarative navigation and route management.

It covers:

- Route organization.
- Navigation structure.
- Authentication guards.
- Deep linking.
- Route parameters.
- Nested navigation.
- Error handling.
- Navigation testing.

**Repository:** `pellora-app`

**Technology:** Flutter, Dart, GoRouter.

---

## 2. Navigation Architecture

Pellora uses centralized routing through GoRouter.

All application routes should be defined in a central router configuration rather than scattered throughout individual screens.

```mermaid
flowchart TD
    A["Flutter Application"] --> B["GoRouter"]
    B --> C["Public Routes"]
    B --> D["Protected Routes"]
    B --> E["Nested Routes"]

    C --> F["Login / Register"]
    D --> G["Home / Discovery"]
    D --> H["Bookings"]
    D --> I["Profile"]
    E --> J["Booking Details"]
    E --> K["Provider Details"]
```

### Navigation Principles

1. Use centralized route configuration.
2. Keep route names consistent.
3. Protect authenticated routes.
4. Support deep linking where required.
5. Pass identifiers instead of large objects through routes.
6. Keep navigation logic separate from business logic.
7. Handle invalid routes gracefully.

---

## 3. GoRouter Setup

Add GoRouter to the project dependencies.

Example:

```yaml
dependencies:
  go_router: ^latest
```

Use a compatible stable version when implementing the project.

Recommended structure:

```text
lib/app/router/
├── app_router.dart
├── route_names.dart
└── route_guards.dart
```

Responsibilities:

| File | Responsibility |
|---|---|
| `app_router.dart` | Central route configuration |
| `route_names.dart` | Named route definitions |
| `route_guards.dart` | Authentication and access checks |

---

## 4. Route Structure

Recommended Pellora route structure:

```text
/
├── /splash
├── /login
├── /register
├── /forgot-password
│
└── /home
    ├── /discover
    ├── /categories
    ├── /services/:serviceId
    ├── /providers/:providerId
    ├── /availability
    ├── /bookings
    ├── /bookings/:bookingId
    ├── /notifications
    └── /profile
```

Routes should reflect the application's navigation hierarchy.

Avoid excessively deep route structures.

---

## 5. Route Names

Define route names centrally.

Example:

```dart
abstract final class RouteNames {
  static const splash = 'splash';
  static const login = 'login';
  static const register = 'register';
  static const home = 'home';
  static const discovery = 'discovery';
  static const services = 'services';
  static const providers = 'providers';
  static const bookings = 'bookings';
  static const bookingDetails = 'booking-details';
  static const profile = 'profile';
}
```

Using centralized names reduces spelling errors and makes route references easier to maintain.

---

## 6. Router Configuration

Example:

```dart
final appRouter = GoRouter(
  initialLocation: '/splash',
  routes: [
    GoRoute(
      path: '/login',
      name: RouteNames.login,
      builder: (context, state) {
        return const LoginScreen();
      },
    ),
    GoRoute(
      path: '/home',
      name: RouteNames.home,
      builder: (context, state) {
        return const HomeScreen();
      },
    ),
    GoRoute(
      path: '/bookings/:bookingId',
      name: RouteNames.bookingDetails,
      builder: (context, state) {
        final bookingId = state.pathParameters['bookingId']!;

        return BookingDetailsScreen(
          bookingId: bookingId,
        );
      },
    ),
  ],
);
```

This is a simplified example. The complete router should include authentication redirects and all required application routes.

---

## 7. Authentication Guards

Certain routes should only be accessible to authenticated users.

Public routes:

- Login.
- Registration.
- Forgot password.
- Public service discovery, if enabled.

Protected routes:

- Customer profile.
- Booking creation.
- Booking history.
- Notifications.
- Account settings.

Authentication guards should use the application's centralized authentication state.

Example conceptual redirect:

```dart
redirect: (context, state) {
  final isAuthenticated = authState.isAuthenticated;
  final isLoginRoute = state.matchedLocation == '/login';

  if (!isAuthenticated && !isLoginRoute) {
    return '/login';
  }

  if (isAuthenticated && isLoginRoute) {
    return '/home';
  }

  return null;
},
```

Production implementation must also account for:

- Authentication initialization.
- Token refresh.
- Session expiration.
- Registration redirects.
- Deep-link destinations.
- Loading states.

Avoid redirect loops.

The backend remains responsible for API authorization.

---

## 8. Nested Navigation

Pellora may use bottom navigation for its primary application sections.

Recommended sections:

1. Home.
2. Discover.
3. Bookings.
4. Profile.

Each section can maintain its own navigation stack using GoRouter's `StatefulShellRoute`.

Conceptual structure:

```text
Home
 ├── Home Screen
 └── Featured Services

Discover
 ├── Discover Screen
 ├── Search
 ├── Service Details
 └── Provider Details

Bookings
 ├── Booking List
 └── Booking Details

Profile
 ├── Profile Screen
 └── Account Settings
```

Nested navigation helps preserve navigation history when users switch between sections.

---

## 9. Navigation Methods

Use appropriate GoRouter navigation methods.

### 9.1 Push

Use `push` when opening a new screen while retaining the current route.

```dart
context.push('/providers/provider-123');
```

### 9.2 Go

Use `go` when navigating to a destination route.

```dart
context.go('/home');
```

### 9.3 Named Navigation

Prefer named routes when centralized route names are available.

```dart
context.pushNamed(
  RouteNames.bookingDetails,
  pathParameters: {
    'bookingId': bookingId,
  },
);
```

### 9.4 Pop

Return to the previous screen.

```dart
context.pop();
```

Check whether the route can be popped before relying on back navigation.

---

## 10. Route Parameters

Use path parameters for resource identifiers.

Example:

```text
/providers/:providerId
/services/:serviceId
/bookings/:bookingId
```

Navigation:

```dart
context.push(
  '/bookings/$bookingId',
);
```

Route parameters should contain identifiers rather than entire model objects.

Load the required resource through the relevant feature provider.

This ensures that the latest backend data is displayed.

---

## 11. Query Parameters

Use query parameters for optional filters and search values.

Examples:

```text
/discover?category=hair
/discover?location=surat
/discover?sort=rating
```

Example:

```dart
final category = state.uri.queryParameters['category'];
```

Avoid putting sensitive information in URLs.

---

## 12. Booking Navigation Flow

The booking workflow should guide customers through the required selection steps.

```mermaid
flowchart TD
    A["Service Details"] --> B["Select Provider"]
    B --> C["Select Location"]
    C --> D["Select Date"]
    D --> E["Select Time"]
    E --> F["Review Booking"]
    F --> G["Submit Booking"]
    G --> H["Booking Confirmation"]
```

Navigation requirements:

- Preserve valid selections during the booking flow.
- Reset dependent selections when upstream selections change.
- Prevent submission when required information is missing.
- Handle backend booking conflicts.
- Avoid duplicate booking submissions.
- Provide a clear path back to edit selections.

Booking state should be managed separately through Riverpod.

Do not depend exclusively on navigation history to preserve booking information.

---

## 13. Deep Linking

Deep linking allows users to open specific application screens through external links.

Potential deep links:

```text
https://pellora.example/providers/provider-123

https://pellora.example/services/service-123

https://pellora.example/bookings/booking-123
```

Potential use cases:

- Sharing provider profiles.
- Sharing service pages.
- Opening booking details from notifications.
- Opening promotional pages.

Requirements:

1. Configure Android App Links.
2. Configure iOS Universal Links.
3. Associate supported domains with the mobile application.
4. Configure GoRouter deep-link handling.
5. Validate incoming identifiers.
6. Handle unauthenticated users.
7. Provide web fallback behavior.

Deep links must not bypass authentication or authorization.

For example, opening a booking link while unauthenticated should redirect the customer to login and preserve the intended destination.

---

## 14. Push Notification Navigation

Push notifications may contain navigation information.

Example:

```json
{
  "type": "booking_confirmed",
  "booking_id": "booking-123"
}
```

Navigation flow:

```mermaid
flowchart TD
    A["Push Notification"] --> B["Notification Handler"]
    B --> C["Validate Payload"]
    C --> D["Check Authentication"]
    D --> E["Navigate to Booking Details"]
    E --> F["Fetch Booking from API"]
```

Requirements:

- Validate notification payloads.
- Avoid trusting arbitrary external route values.
- Handle notifications received in foreground.
- Handle notification taps from background.
- Handle notification taps when the application is terminated.
- Wait for authentication initialization when necessary.
- Fetch current booking details from the backend.

Notification payloads should contain identifiers and event information, not sensitive customer data.

---

## 15. Navigation Error Handling

The application should handle invalid navigation requests.

Examples:

| Scenario | Expected Behavior |
|---|---|
| Unknown route | Display not-found screen |
| Invalid provider ID | Show provider unavailable |
| Invalid booking ID | Show booking unavailable |
| Unauthenticated access | Redirect to login |
| Expired session | Request reauthentication |
| Invalid deep link | Open safe fallback |
| Deleted resource | Show unavailable message |

Do not display raw exceptions to users.

---

## 16. Back Navigation

Back navigation should behave consistently.

Requirements:

- Return to the previous screen when appropriate.
- Preserve tab navigation state.
- Avoid leaving incomplete operations unexpectedly.
- Confirm before discarding important unsaved changes.
- Handle Android system back navigation.
- Support iOS navigation gestures.

For booking forms, provide confirmation before discarding meaningful unsaved selections when appropriate.

---

## 17. Navigation Security

Security requirements:

1. Protect authenticated routes.
2. Validate deep-link parameters.
3. Never place access tokens in route URLs.
4. Do not expose private customer information in route parameters.
5. Verify permissions through backend APIs.
6. Handle expired sessions.
7. Prevent unauthorized resource access.

Hiding a route from navigation does not replace backend authorization.

---

## 18. Navigation Testing

Navigation tests should cover:

- Public routes.
- Protected routes.
- Login redirects.
- Logout redirects.
- Route parameters.
- Query parameters.
- Nested navigation.
- Back navigation.
- Deep links.
- Push notification navigation.
- Invalid routes.
- Session expiration.

Use GoRouter test configuration and Flutter widget tests.

Test important user journeys from beginning to end.

---

## 19. Navigation Rules

1. Use GoRouter.
2. Keep routes centralized.
3. Use named routes consistently.
4. Use path parameters for resource identifiers.
5. Use query parameters for optional filters.
6. Keep feature state outside route configuration.
7. Protect authenticated destinations.
8. Support deep links where needed.
9. Handle push notification navigation safely.
10. Test critical navigation flows.

---

## 20. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/project-structure.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/notifications.md`
- `technical/mobile/testing-strategy.md`