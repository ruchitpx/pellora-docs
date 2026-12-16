# Push Notifications Integration

## 1. Purpose

This document defines the architecture, implementation approach, and operational requirements for integrating push notifications into Pellora.

Push notifications allow Pellora to deliver timely updates to users on supported mobile devices.

The initial push notification provider is **Firebase Cloud Messaging (FCM)**.

Push notifications will primarily support:

- Booking request updates.
- Booking confirmations.
- Booking cancellations.
- Booking rescheduling.
- Upcoming appointment reminders.
- Provider booking alerts.
- Important account notifications.

The backend remains responsible for deciding when notifications should be generated and which users are eligible to receive them.

## 2. Scope

This document covers:

- Firebase Cloud Messaging integration.
- Device registration and token management.
- Backend notification services.
- Notification payloads.
- Background delivery.
- Notification preferences.
- Security.
- Failure handling.
- Testing.
- Monitoring.

It does not define the complete notification product policy or the internal implementation of every booking notification.

## 3. Architectural overview

Push notification delivery follows a backend-controlled architecture.

```mermaid id="j29d8v"
flowchart TD
    A["Flutter Mobile App"] --> API["Django REST API"]
    API --> AUTH["Authentication and Authorization"]
    AUTH --> DEVICE["Device Registration Service"]

    API --> APP["Application Services"]
    APP --> DB["PostgreSQL"]
    APP --> EVENT["Notification Event / Outbox"]

    EVENT --> WORKER["Background Worker"]
    WORKER --> NS["Push Notification Service"]
    NS --> FCM["Firebase Cloud Messaging"]

    FCM --> DEVICE1["Android Device"]
    FCM --> DEVICE2["iOS Device"]

    DEVICE1 --> APP1["Flutter Application"]
    DEVICE2 --> APP2["Flutter Application"]
```

Angular may expose notification-related settings or registration workflows where supported by the chosen browser notification implementation. The initial mobile push implementation focuses on Flutter.

The backend must never trust a mobile client to decide whether a user is authorized to receive a particular booking notification.

## 4. Responsibilities

### 4.1 Django backend

The backend is responsible for:

- Registering device tokens.
- Associating tokens with authenticated users.
- Validating device registration requests.
- Managing active and inactive device records.
- Generating notification events.
- Applying notification preferences.
- Selecting recipients.
- Constructing notification payloads.
- Sending notifications through FCM.
- Handling provider responses.
- Recording delivery-related states.
- Removing invalid tokens.
- Monitoring notification operations.

### 4.2 Flutter application

The mobile application is responsible for:

- Requesting notification permissions.
- Initializing Firebase Messaging.
- Obtaining the device registration token.
- Registering the token with Pellora.
- Updating the backend when the token changes.
- Handling foreground notifications.
- Handling background notification events.
- Handling notification taps.
- Navigating to the appropriate application screen.
- Managing local notification presentation where required.

### 4.3 Firebase Cloud Messaging

FCM is responsible for:

- Accepting notification requests from the backend.
- Routing messages to registered devices.
- Delivering messages according to platform and provider capabilities.
- Returning submission results.
- Supporting token management and platform-specific delivery behavior.

FCM acceptance does not guarantee that a notification was displayed or read.

## 5. Firebase project configuration

Pellora should use a dedicated Firebase project for the relevant application environment.

Separate projects or appropriately isolated configurations should be considered for:

- Development.
- Staging.
- Production.

The Firebase project must be configured for:

- Android application.
- iOS application.
- Firebase Cloud Messaging.
- Required platform credentials.
- Appropriate application identifiers.

Firebase configuration files and credentials must be handled according to platform-specific security requirements.

The backend should use a secure server-side authentication mechanism for FCM, such as Firebase Admin SDK credentials or an approved workload identity approach where supported.

Never include backend service account private keys in Flutter application assets.

## 6. Flutter Firebase setup

The Flutter application should integrate Firebase using the official FlutterFire packages.

Typical dependencies include:

```yaml
dependencies:
  firebase_core:
  firebase_messaging:
```

Exact package versions should be selected and maintained through the Flutter dependency management process.

Initialize Firebase during application startup.

Illustrative initialization:

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/widgets.dart';

Future<void> initializeFirebase() async {
  WidgetsFlutterBinding.ensureInitialized();

  await Firebase.initializeApp();
}
```

The actual project should use the generated Firebase configuration for its registered platforms.

## 7. Notification permissions

The application must request notification permission where required by the operating system.

Permission handling should:

- Explain why notifications are useful.
- Avoid repeatedly prompting users.
- Respect denied permissions.
- Support users changing permissions in device settings.
- Avoid assuming permission is granted.
- Handle provisional authorization where supported.

On iOS, notification authorization must be requested according to Apple's platform requirements.

On Android, notification permission requirements depend on the operating system version.

The application should remain usable when notification permission is denied.

## 8. Device token registration

Each supported device may have an FCM registration token.

The Flutter application should register its token with the backend after authentication.

Illustrative API endpoint:

```http
POST /api/v1/devices/register/
Authorization: Bearer <access_token>
Content-Type: application/json
```

Example request:

```json
{
  "token": "FCM_REGISTRATION_TOKEN",
  "platform": "android",
  "device_name": "Example Android Device",
  "app_version": "1.0.0"
}
```

The actual endpoint and request schema must be finalized in the backend API specification.

The backend must:

- Authenticate the user.
- Validate the token and platform.
- Associate the token with the authenticated account.
- Avoid trusting a client-supplied user identifier.
- Handle token updates safely.
- Prevent unintended duplicate active registrations.
- Record registration timestamps.

FCM tokens should be treated as sensitive operational identifiers.

## 9. Device token lifecycle

FCM registration tokens can change.

The Flutter application should listen for token refresh events and update the backend.

Illustrative Dart code:

```dart
FirebaseMessaging.instance.onTokenRefresh.listen((token) {
  // Submit the refreshed token to the authenticated backend API.
});
```

The application should also register the current token when appropriate after authentication or application startup.

The backend should support:

- Initial registration.
- Token refresh.
- Token reassignment where valid.
- Device logout.
- Account deactivation.
- Invalid token cleanup.

A token must not remain associated with an account after an intentional device logout if that behavior is required by the account security policy.

## 10. Device data model

A suggested backend model is:

```text
Device
------
id
user_id
token
platform
device_name
app_version
is_active
last_registered_at
last_seen_at
created_at
updated_at
```

Recommended constraints:

- Store tokens using an appropriate uniqueness strategy.
- Avoid duplicate active registrations for the same token.
- Index user and active status fields.
- Restrict access to device records.
- Consider token rotation and reassignment behavior.

The exact model and uniqueness constraints should be determined by the final device registration lifecycle.

## 11. Device registration API

Recommended operations include:

| Operation | Purpose |
|---|---|
| Register device | Add or update a device token |
| Refresh token | Replace an existing token |
| Unregister device | Deactivate a device registration |
| List devices | Optional account device management |
| Remove device | Remove an authorized registration |

Illustrative endpoints:

```http
POST   /api/v1/devices/register/
POST   /api/v1/devices/unregister/
GET    /api/v1/devices/
DELETE /api/v1/devices/{device_id}/
```

These endpoint paths are suggestions, not confirmed implementation contracts.

Every operation must enforce authentication and ownership rules.

Users must not be able to remove or modify another user's device registration.

## 12. Backend notification service

The backend should expose a notification service independent of Firebase-specific implementation details.

Illustrative interface:

```python
from typing import Protocol


class PushNotificationProvider(Protocol):
    def send_to_token(
        self,
        token: str,
        title: str,
        body: str,
        data: dict[str, str],
    ) -> None:
        ...
```

A Firebase adapter should implement the internal contract.

The adapter is responsible for:

- Constructing FCM messages.
- Sending messages.
- Handling Firebase exceptions.
- Mapping provider responses.
- Identifying invalid registration tokens.
- Returning normalized results.

Business services should not call Firebase SDK methods directly.

## 13. Notification event model

Notifications should be triggered by backend business events.

Examples:

| Event | Recipient | Notification |
|---|---|---|
| Booking requested | Provider | New booking request |
| Booking confirmed | Customer | Booking confirmation |
| Booking cancelled | Relevant parties | Booking cancellation |
| Booking rescheduled | Relevant parties | Updated booking details |
| Reminder due | Customer and/or provider | Upcoming appointment |
| Account security event | Account owner | Security notification |

Notification generation must follow the actual booking state.

For example, a booking with status `requested` must not generate a notification claiming that the booking is confirmed.

## 14. Booking notification flow

A typical booking confirmation flow:

1. A customer requests a booking.
2. Django validates availability and booking rules.
3. The booking is committed to PostgreSQL.
4. A notification event is recorded or reliably scheduled.
5. A worker processes the event.
6. The notification service identifies eligible devices.
7. The Firebase adapter sends the notification.
8. The result is recorded.
9. The mobile application receives the notification when delivery is supported.

Notification processing must not change booking status.

The booking service remains the source of truth.

## 15. Notification payload standards

Payloads should be small and contain only information necessary for notification presentation and navigation.

Example:

```json
{
  "notification": {
    "title": "Booking confirmed",
    "body": "Your appointment has been confirmed."
  },
  "data": {
    "type": "booking_confirmed",
    "booking_id": "12345",
    "screen": "booking_details"
  }
}
```

The example is illustrative.

Payload requirements:

- Keep payloads within provider limits.
- Use stable event types.
- Avoid sensitive personal information.
- Avoid unnecessary customer or provider details.
- Include only identifiers needed for navigation.
- Validate all identifiers on the backend when data is requested.
- Do not treat payload data as authorization.

The Flutter application must fetch authoritative booking information through the authenticated API.

## 16. Notification navigation

When a user taps a notification:

1. Flutter receives the notification interaction.
2. The application identifies the notification type.
3. It validates the required navigation data.
4. It navigates to the relevant screen.
5. The screen retrieves current information from the backend.
6. Backend authorization determines whether the user can access the resource.

Examples:

| Notification type | Destination |
|---|---|
| `booking_requested` | Provider booking request |
| `booking_confirmed` | Customer booking details |
| `booking_cancelled` | Booking details |
| `booking_rescheduled` | Updated booking details |
| `booking_reminder` | Upcoming booking details |

Navigation should handle expired sessions, missing records, and unauthorized access gracefully.

## 17. Flutter notification handling

The Flutter application should handle different application states.

### 17.1 Foreground

When the application is open, incoming messages may be delivered through the foreground message stream.

The application should decide whether to:

- Display an in-app notification.
- Show a local notification.
- Update an existing screen.
- Refresh relevant application data.

Foreground notification presentation should avoid duplicate visual alerts.

### 17.2 Background

When the application is in the background, notification handling depends on the message type and platform behavior.

The application should use the appropriate Firebase Messaging callbacks.

### 17.3 Terminated

When a user opens the application by tapping a notification, the application should inspect the initial notification interaction and navigate accordingly.

The implementation must account for platform-specific behavior and initialization order.

## 18. Background message handling

Background message handlers should be registered according to FlutterFire requirements.

Illustrative structure:

```dart
@pragma('vm:entry-point')
Future<void> firebaseMessagingBackgroundHandler(
  RemoteMessage message,
) async {
  await Firebase.initializeApp();

  // Perform minimal background-safe processing.
}
```

Background handlers should:

- Perform only necessary work.
- Avoid relying on active UI state.
- Avoid long-running operations.
- Handle missing payload fields.
- Avoid assuming the user is authenticated.
- Respect platform execution constraints.

Important business operations must remain on the backend.

## 19. Notification preferences

Users should eventually be able to control supported notification categories.

Possible preferences:

- Booking confirmations.
- Booking changes.
- Appointment reminders.
- Provider activity updates.
- Promotional notifications, if introduced.

The backend should store authoritative preferences.

Notification preference checks should occur before dispatch.

Transactional and security-related notifications may require different policy treatment from optional promotional notifications.

Do not assume all notification categories can be disabled in the same way.

## 20. Notification records

Pellora may maintain notification operation records.

Suggested fields:

| Field | Description |
|---|---|
| `id` | Internal notification identifier |
| `user_id` | Intended recipient |
| `device_id` | Target device, where applicable |
| `event_type` | Business event type |
| `title` | Notification title |
| `body` | Notification body or safe summary |
| `status` | Processing state |
| `provider_reference` | FCM response reference, when available |
| `attempt_count` | Number of attempts |
| `created_at` | Creation timestamp |
| `sent_at` | Provider submission timestamp |

Avoid storing complete sensitive payloads unnecessarily.

Notification records should be access-controlled and subject to retention policies.

## 21. Delivery states

A suggested internal notification lifecycle:

| State | Meaning |
|---|---|
| `pending` | Waiting for processing |
| `processing` | Being processed |
| `accepted` | FCM accepted the message |
| `failed` | Sending failed |
| `retry_scheduled` | Waiting for another attempt |
| `invalid_token` | Registration token is no longer valid |
| `suppressed` | Notification was intentionally not sent |

FCM acceptance should not be interpreted as proof that a device displayed or read the notification.

The exact states should reflect the information available from FCM and the application.

## 22. Invalid token handling

FCM may indicate that a registration token is invalid or no longer registered.

When this happens:

1. Identify the affected device registration.
2. Mark the token inactive or remove it according to retention policy.
3. Record the outcome.
4. Avoid repeated sends to the invalid token.
5. Allow the application to register a new token later.

Do not deactivate tokens for unrelated transient failures.

## 23. Retry and failure handling

Potential retryable failures:

- Temporary network errors.
- FCM service unavailability.
- Rate limiting.
- Temporary provider server errors.

Potential permanent failures:

- Invalid registration token.
- Invalid message payload.
- Authentication failure.
- Authorization failure.
- Invalid project configuration.

Retry requirements:

- Use bounded attempts.
- Apply exponential backoff with jitter.
- Respect provider guidance.
- Record attempts.
- Avoid duplicate business effects.
- Expose permanently failed operations for investigation.

Push notification delivery should not block booking confirmation or cancellation.

## 24. Security requirements

Push notification integration must follow these requirements:

- Keep Firebase Admin credentials on the backend.
- Never include service account private keys in the mobile application.
- Authenticate device registration requests.
- Associate tokens with the authenticated user.
- Validate device ownership during unregister operations.
- Treat tokens as sensitive identifiers.
- Avoid exposing unnecessary personal information in payloads.
- Validate notification navigation requests through the API.
- Restrict access to notification records.
- Protect backend-to-FCM communication.
- Avoid logging complete sensitive payloads.

A notification payload is not an authorization mechanism.

## 25. Platform-specific considerations

### Android

Consider:

- Notification permission requirements on supported Android versions.
- Notification channels.
- Application notification icons.
- Foreground and background behavior.
- Battery optimization and delivery behavior.
- Firebase configuration.

### iOS

Consider:

- Notification authorization.
- APNs configuration.
- Firebase and Apple platform credentials.
- Foreground presentation behavior.
- Background execution restrictions.
- Notification categories and actions where required.

Delivery behavior may differ between platforms and operating system versions.

## 26. Testing strategy

### 26.1 Backend unit tests

Test:

- Device registration.
- Token updates.
- Token ownership.
- Notification recipient selection.
- Notification preference enforcement.
- Payload construction.
- Error translation.
- Invalid token cleanup.
- Retry classification.

### 26.2 Firebase adapter tests

Use mocked Firebase responses to test:

- Successful submission.
- Invalid token.
- Authentication failure.
- Rate limiting.
- Service unavailability.
- Invalid payload.
- Unexpected provider errors.

### 26.3 Flutter tests

Test:

- Firebase initialization.
- Permission handling.
- Token registration.
- Token refresh.
- Foreground notification handling.
- Background handling.
- Notification tap navigation.
- Missing or malformed payloads.
- Expired sessions.

### 26.4 End-to-end tests

Test a complete notification workflow:

1. Register a test device.
2. Create a booking event.
3. Schedule a notification.
4. Process the notification task.
5. Submit the message to the test Firebase environment.
6. Verify backend operation state.
7. Validate application navigation behavior where practical.

Automated tests should use dedicated test accounts and devices.

## 27. Monitoring and logging

Monitor:

- Notifications created.
- Notifications submitted.
- FCM acceptance rate.
- Sending failures.
- Invalid token count.
- Retry count.
- Pending notification operations.
- Queue processing delay.
- Provider response latency.

Structured logs should include:

- Notification operation ID.
- Event type.
- Device reference.
- Platform.
- Provider result.
- Error category.
- Correlation identifier.
- Duration.

Avoid logging complete registration tokens or sensitive notification payloads.

Alert on sustained failures, growing queues, and significant provider outages.

## 28. Development and production configuration

### Development

- Use a dedicated Firebase development project.
- Use test devices.
- Keep credentials separate from production.
- Avoid sending notifications to real customers.
- Test token registration and lifecycle behavior.

### Staging

- Use staging Firebase configuration.
- Validate Android and iOS behavior.
- Test foreground, background, and terminated states.
- Test invalid token handling.
- Verify notification navigation.

### Production

- Use production Firebase configuration.
- Protect server credentials.
- Monitor notification health.
- Apply notification preferences.
- Restrict device management operations.
- Monitor invalid tokens and delivery failures.

## 29. Implementation checklist

### Firebase configuration

- [ ] Firebase project is configured.
- [ ] Android application is registered.
- [ ] iOS application is registered.
- [ ] Platform credentials are configured.
- [ ] Backend Firebase authentication is configured securely.

### Backend

- [ ] Device registration API is implemented.
- [ ] Device token lifecycle is supported.
- [ ] Token ownership is enforced.
- [ ] Notification service interface is defined.
- [ ] Firebase adapter is implemented.
- [ ] Notification events are reliably scheduled.
- [ ] Duplicate processing is handled.
- [ ] Invalid tokens are deactivated.
- [ ] Notification preferences are enforced.

### Flutter

- [ ] Firebase is initialized.
- [ ] Notification permissions are handled.
- [ ] Device token registration works.
- [ ] Token refresh is handled.
- [ ] Foreground messages are handled.
- [ ] Background messages are handled.
- [ ] Notification tap navigation works.
- [ ] Missing or invalid payloads are handled.

### Security and operations

- [ ] Firebase Admin credentials are protected.
- [ ] Payloads contain minimal information.
- [ ] Device ownership is validated.
- [ ] Retry policies are configured.
- [ ] Monitoring is available.
- [ ] Automated tests cover important scenarios.
- [ ] Production alerts are configured.

## 30. Related documentation

- [Integrations overview](README.md)
- [Integration architecture](integration-architecture.md)
- [Integration standards](integration-standards.md)
- [Email integration](email-integration.md)
- [WhatsApp integration](whatsapp-integration.md)
- [File storage integration](file-storage-integration.md)
- [Webhook architecture](webhook-architecture.md)
- [External API security](external-api-security.md)
- [Retry and failure handling](retry-and-failure-handling.md)
- [Integration testing](integration-testing.md)
- [Integration monitoring](integration-monitoring.md)

---

**Document status:** Initial technical specification.

**Important:** Firebase Cloud Messaging is the planned push notification provider. Exact Firebase project configuration, platform credentials, notification policies, and delivery behavior must be validated during implementation.