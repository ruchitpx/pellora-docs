# Mobile Error Handling

## 1. Purpose

This document defines the error-handling strategy for the Pellora Flutter mobile application.

A consistent error-handling system improves reliability, usability, debugging, and customer experience.

The application must handle errors from:

- Network requests.
- Backend API responses.
- Authentication.
- Booking operations.
- Local storage.
- Firebase notifications.
- Application permissions.
- Device resources.
- Unexpected application failures.

The backend remains responsible for business-rule validation and authoritative error responses.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

---

## 2. Error Handling Architecture

```mermaid
flowchart TD
    A["Flutter UI"] --> B["Presentation Layer"]
    B --> C["Riverpod Providers"]
    C --> D["Repository Layer"]
    D --> E["Data Sources"]
    E --> F["Dio HTTP Client"]
    F --> G["Django REST API"]

    G --> H["API Error Response"]
    H --> F
    F --> E
    E --> D
    D --> C
    C --> B
    B --> I["Customer-Friendly Error"]
```

### Responsibilities

| Layer | Responsibility |
|---|---|
| Presentation | Display understandable error messages |
| Riverpod | Manage loading, success, and error states |
| Repository | Convert data-source failures into domain failures |
| Data source | Handle API and serialization errors |
| Dio | Handle HTTP and network exceptions |
| Backend | Return consistent API error responses |

Errors should be handled at the appropriate architectural layer.

Avoid duplicating error-handling logic across screens.

---

## 3. Error Categories

Pellora should classify errors into meaningful categories.

| Category | Examples |
|---|---|
| Network errors | No internet, timeout |
| Authentication errors | Expired token, invalid credentials |
| Authorization errors | Insufficient permissions |
| Validation errors | Missing or invalid fields |
| Business-rule errors | Booking unavailable |
| Not-found errors | Missing service or booking |
| Server errors | Internal server failure |
| Storage errors | Secure storage failure |
| Serialization errors | Invalid API response |
| Permission errors | Notification permission denied |
| Unknown errors | Unexpected application failure |

Each category should have an appropriate recovery strategy.

---

## 4. Dio Exception Handling

Pellora uses Dio for HTTP communication.

Dio exceptions should be converted into application-level failures.

Common Dio exception types:

| Dio Exception | Description |
|---|---|
| `connectionTimeout` | Connection timeout |
| `sendTimeout` | Request sending timeout |
| `receiveTimeout` | Response timeout |
| `connectionError` | Network connection failure |
| `badResponse` | Unsuccessful HTTP response |
| `cancel` | Request cancelled |
| `badCertificate` | Certificate validation failure |
| `unknown` | Unclassified error |

Example:

```dart
import 'package:dio/dio.dart';

String getNetworkErrorMessage(DioException error) {
  switch (error.type) {
    case DioExceptionType.connectionTimeout:
    case DioExceptionType.sendTimeout:
    case DioExceptionType.receiveTimeout:
      return 'The request timed out. Please try again.';

    case DioExceptionType.connectionError:
      return 'Unable to connect. Check your internet connection.';

    case DioExceptionType.badResponse:
      return 'The server could not process your request.';

    case DioExceptionType.cancel:
      return 'The request was cancelled.';

    case DioExceptionType.badCertificate:
      return 'A secure connection could not be established.';

    case DioExceptionType.unknown:
      return 'Something went wrong. Please try again.';
  }
}
```

Do not expose raw exception messages to customers.

---

## 5. HTTP Status Code Handling

The application should interpret HTTP status codes consistently.

| Status Code | Meaning | Expected Behavior |
|---|---|---|
| `200` | Successful request | Display response |
| `201` | Resource created | Display success |
| `204` | No content | Complete operation |
| `400` | Bad request | Display validation or request error |
| `401` | Unauthorized | Attempt permitted token refresh or reauthentication |
| `403` | Forbidden | Display permission error |
| `404` | Not found | Display missing-resource message |
| `409` | Conflict | Refresh affected data |
| `422` | Validation error, if used by API | Display field errors |
| `429` | Too many requests | Apply retry guidance |
| `500` | Internal server error | Display generic server error |
| `502` | Bad gateway | Offer retry |
| `503` | Service unavailable | Offer retry |
| `504` | Gateway timeout | Offer retry |

The backend API contract determines which status codes are actually used.

Do not assume that every backend validation failure uses `422`.

---

## 6. Application Failure Model

Create a reusable failure model.

Recommended structure:

```text
lib/core/errors/
├── app_exception.dart
├── app_failure.dart
├── error_mapper.dart
└── error_messages.dart
```

Example:

```dart
sealed class AppFailure {
  const AppFailure(this.message);

  final String message;
}

class NetworkFailure extends AppFailure {
  const NetworkFailure(super.message);
}

class AuthenticationFailure extends AppFailure {
  const AuthenticationFailure(super.message);
}

class AuthorizationFailure extends AppFailure {
  const AuthorizationFailure(super.message);
}

class ValidationFailure extends AppFailure {
  const ValidationFailure(super.message);
}

class NotFoundFailure extends AppFailure {
  const NotFoundFailure(super.message);
}

class ServerFailure extends AppFailure {
  const ServerFailure(super.message);
}

class UnknownFailure extends AppFailure {
  const UnknownFailure(super.message);
}
```

This model provides a consistent way to represent errors throughout the application.

---

## 7. Error Mapping

Convert infrastructure exceptions into application failures.

Example:

```dart
import 'package:dio/dio.dart';

AppFailure mapDioException(DioException error) {
  switch (error.type) {
    case DioExceptionType.connectionTimeout:
    case DioExceptionType.sendTimeout:
    case DioExceptionType.receiveTimeout:
    case DioExceptionType.connectionError:
      return const NetworkFailure(
        'Unable to connect. Please check your internet connection.',
      );

    case DioExceptionType.badResponse:
      final statusCode = error.response?.statusCode;

      switch (statusCode) {
        case 401:
          return const AuthenticationFailure(
            'Your session has expired. Please sign in again.',
          );

        case 403:
          return const AuthorizationFailure(
            'You do not have permission to perform this action.',
          );

        case 404:
          return const NotFoundFailure(
            'The requested information could not be found.',
          );

        case 409:
          return const ValidationFailure(
            'The requested operation conflicts with existing information.',
          );

        case 500:
        case 502:
        case 503:
        case 504:
          return const ServerFailure(
            'The server is temporarily unavailable. Please try again.',
          );

        default:
          return const UnknownFailure(
            'Something went wrong. Please try again.',
          );
      }

    case DioExceptionType.cancel:
      return const UnknownFailure('The request was cancelled.');

    case DioExceptionType.badCertificate:
    case DioExceptionType.unknown:
      return const UnknownFailure(
        'An unexpected error occurred.',
      );
  }
}
```

This is a starting example. Production error mapping should also parse the backend's documented error response structure.

---

## 8. Backend Error Response Integration

The mobile application should follow the backend's standardized error format.

Illustrative response:

```json
{
  "success": false,
  "error": {
    "code": "BOOKING_SLOT_UNAVAILABLE",
    "message": "The selected time slot is no longer available.",
    "details": {}
  }
}
```

Recommended error fields:

| Field | Purpose |
|---|---|
| `success` | Indicates operation result |
| `code` | Machine-readable error identifier |
| `message` | Human-readable message |
| `details` | Additional validation information |

The actual structure must match the backend API contract.

Use machine-readable error codes for application behavior rather than comparing message strings.

---

## 9. Validation Errors

Validation errors should be displayed near the relevant form fields.

Examples:

- Invalid email address.
- Required field missing.
- Invalid phone number.
- Invalid booking date.
- Missing address.
- Unsupported booking location.

The application should:

1. Parse backend validation details.
2. Associate errors with the correct fields.
3. Preserve valid form information.
4. Highlight invalid fields.
5. Allow customers to correct their input.

Do not discard the entire form because one field is invalid.

---

## 10. Authentication Errors

Authentication errors require special handling.

Possible scenarios:

- Invalid credentials.
- Expired access token.
- Expired refresh token.
- Invalid refresh token.
- Revoked session.
- Missing authentication credentials.

Recommended behavior:

1. Detect an authentication failure.
2. Follow the backend's token refresh contract.
3. Attempt refresh only when appropriate.
4. Retry the original request at most once after successful refresh.
5. If refresh fails, clear authentication state.
6. Redirect the customer to sign-in.

Avoid infinite refresh loops.

Do not refresh tokens after every `403 Forbidden` response.

A `403` generally indicates insufficient permission, not an expired session.

---

## 11. Booking Errors

Booking operations require clear and specific error messages.

| Scenario | Customer Message |
|---|---|
| Selected slot unavailable | This time slot is no longer available. |
| Provider unavailable | This provider is currently unavailable. |
| Service unavailable | This service is currently unavailable. |
| Invalid appointment date | Please select a valid appointment date. |
| Booking validation failure | Please review your booking details. |
| Booking conflict | This appointment conflicts with another booking. |
| Cancellation rejected | This booking cannot be cancelled. |
| Network failure | Unable to submit your booking. Please try again. |

### Booking Conflict Recovery

When the backend reports a booking conflict:

1. Preserve the customer's other selections.
2. Display an understandable message.
3. Refresh available slots.
4. Remove unavailable slots.
5. Allow the customer to select another time.

Never automatically confirm a booking after a failed request.

---

## 12. Loading, Success, and Error States

Every API-driven screen should support three basic states.

```mermaid
flowchart TD
    A["Start Request"] --> B["Loading"]
    B --> C{"Request Result"}

    C -->|Success| D["Success State"]
    C -->|Failure| E["Error State"]

    E --> F["Retry"]
    F --> B
```

Recommended state behavior:

| State | UI Behavior |
|---|---|
| Loading | Show progress indicator |
| Success | Display requested content |
| Empty | Display empty-state message |
| Error | Display appropriate error |
| Retrying | Show progress and prevent duplicate actions |

Avoid showing a blank screen when an API request fails.

---

## 13. Riverpod Error State Management

Use Riverpod's asynchronous state handling.

Example:

```dart
final bookingsProvider =
    FutureProvider.autoDispose<List<Booking>>((ref) async {
  final repository = ref.watch(bookingRepositoryProvider);

  return repository.getBookings();
});
```

UI example:

```dart
final bookingsAsync = ref.watch(bookingsProvider);

return bookingsAsync.when(
  loading: () => const Center(
    child: CircularProgressIndicator(),
  ),
  error: (error, stackTrace) => ErrorView(
    message: 'Unable to load bookings.',
    onRetry: () => ref.invalidate(bookingsProvider),
  ),
  data: (bookings) {
    if (bookings.isEmpty) {
      return const EmptyBookingsView();
    }

    return BookingList(bookings: bookings);
  },
);
```

Avoid exposing internal exceptions or stack traces in the UI.

---

## 14. Retry Strategy

Retry should be used selectively.

Appropriate retry candidates:

- Temporary network failures.
- Connection timeouts.
- Temporary server errors.
- Rate-limit responses, when permitted by server guidance.

Do not automatically retry:

- Invalid credentials.
- Validation errors.
- Authorization failures.
- Booking conflicts.
- Invalid request data.

### Retry Rules

1. Use a limited retry count.
2. Apply exponential backoff where appropriate.
3. Respect server retry instructions such as `Retry-After`.
4. Prevent duplicate user actions.
5. Avoid retrying non-idempotent operations blindly.

For booking creation, use a backend-supported idempotency mechanism if reliable retry after uncertain network outcomes is required.

---

## 15. Logging and Monitoring

Errors should be logged for debugging and monitoring.

Log:

- Error category.
- API endpoint.
- HTTP status code.
- Request correlation identifier, if available.
- Application version.
- Platform.
- Non-sensitive diagnostic information.

Do not log:

- Passwords.
- Access tokens.
- Refresh tokens.
- Payment credentials.
- Sensitive personal information.
- Complete private API responses.

Use a centralized logging abstraction.

Example structure:

```text
lib/core/logging/
├── app_logger.dart
└── error_reporter.dart
```

Crash-reporting services may be integrated later, subject to privacy requirements.

---

## 16. Global Error Handling

Implement centralized handling for unexpected application errors.

The application should handle:

- Uncaught Flutter framework errors.
- Uncaught asynchronous errors.
- Unexpected API failures.
- Background notification processing failures.

Global handlers should record diagnostic information without exposing technical details to customers.

Global handling is a fallback, not a replacement for handling expected failures at the appropriate layer.

---

## 17. Error UI Components

Create reusable UI components.

Recommended structure:

```text
lib/core/widgets/
├── error_view.dart
├── empty_state_view.dart
├── network_error_view.dart
├── retry_button.dart
└── inline_error_message.dart
```

Examples:

| Component | Purpose |
|---|---|
| ErrorView | General screen error |
| EmptyStateView | No available data |
| NetworkErrorView | Network connectivity failure |
| RetryButton | Retry an operation |
| InlineErrorMessage | Form or field-level error |

Keep messages concise, helpful, and understandable.

---

## 18. Testing Strategy

### Unit Tests

Test:

- Dio exception mapping.
- HTTP status handling.
- Backend error parsing.
- Failure classification.
- Retry decisions.
- Validation error mapping.

### Widget Tests

Test:

- Loading state.
- Error state.
- Empty state.
- Retry action.
- Form validation messages.
- Booking conflict message.

### Integration Tests

Test:

- API unavailable.
- Invalid authentication.
- Expired token.
- Booking conflict.
- Booking submission timeout.
- Server failure.
- Recovery after network restoration.

### Security Tests

Verify:

- Tokens are not logged.
- Sensitive responses are not displayed.
- Error messages do not expose internal implementation details.

---

## 19. Development Checklist

- [ ] Define application failure types.
- [ ] Implement centralized error mapping.
- [ ] Configure Dio exception handling.
- [ ] Integrate backend error response format.
- [ ] Handle authentication failures.
- [ ] Handle validation errors.
- [ ] Implement booking conflict recovery.
- [ ] Add loading, empty, and error states.
- [ ] Implement safe retry behavior.
- [ ] Add centralized logging.
- [ ] Add reusable error widgets.
- [ ] Write unit tests.
- [ ] Write widget tests.
- [ ] Write integration tests.

---

## 20. Related Documentation

- `technical/backend/error-handling-and-logging.md`
- `technical/backend/api-standards.md`
- `technical/backend/security.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/local-storage-and-caching.md`
- `technical/mobile/testing-strategy.md`