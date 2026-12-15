# Mobile Notifications

## 1. Purpose

This document defines the push notification system for the Pellora Flutter mobile application.

Notifications help customers and providers stay informed about important booking events, reminders, and account activities.

The mobile application uses Firebase Cloud Messaging (FCM) to receive push notifications.

The Django backend is responsible for generating notification events and sending push notifications.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

---

## 2. Notification Architecture

```mermaid
flowchart TD
    A["Booking or Account Event"] --> B["Django Backend"]
    B --> C["Notification Service"]
    C --> D["Firebase Cloud Messaging"]
    D --> E["Flutter Application"]
    E --> F["Notification Handler"]
    F --> G["Display Notification"]
    F --> H["Navigate to Relevant Screen"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Django backend | Generate notification events |
| Notification service | Prepare and send notifications |
| Firebase Cloud Messaging | Deliver push notifications |
| Flutter application | Receive and display notifications |
| Riverpod | Manage notification-related application state |
| GoRouter | Navigate to relevant screens |

The backend remains the source of truth for notification content and booking status.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application |
| Dart | Programming language |
| Firebase Cloud Messaging | Push notification delivery |
| `firebase_core` | Firebase initialization |
| `firebase_messaging` | FCM integration |
| `flutter_local_notifications` | Local notification display |
| Riverpod | Notification state management |
| GoRouter | Notification navigation |

Install the required packages:

```bash
flutter pub add firebase_core
flutter pub add firebase_messaging
flutter pub add flutter_local_notifications
```

---

## 4. Notification Categories

Pellora supports the following notification categories.

### 4.1 Booking Notifications

| Event | Description |
|---|---|
| Booking requested | A booking request has been submitted |
| Booking confirmed | Provider confirms the booking |
| Booking cancelled | Booking has been cancelled |
| Booking completed | Service has been completed |
| Booking reminder | Appointment is approaching |
| Booking status changed | Booking status has changed |

### 4.2 Account Notifications

Examples:

- Welcome notification.
- Account verification.
- Important account updates.
- Security-related alerts.

### 4.3 Promotional Notifications

Examples:

- Special offers.
- Discounts.
- Seasonal campaigns.
- New service announcements.

Promotional notifications should respect customer preferences and applicable consent requirements.

---

## 5. Firebase Project Setup

Create or configure a Firebase project for Pellora.

Recommended project configuration:

```text
Firebase Project
└── Pellora
    ├── Android Application
    └── iOS Application
```

Each mobile application should use the correct Firebase application identifier.

### Android Setup

1. Register the Android application in Firebase.
2. Use the correct Android application ID.
3. Download `google-services.json`.
4. Place it in the Android application module.
5. Configure the Google Services Gradle plugin.
6. Verify Firebase initialization.

Typical location:

```text
android/app/google-services.json
```

### iOS Setup

1. Register the iOS application in Firebase.
2. Use the correct bundle identifier.
3. Download `GoogleService-Info.plist`.
4. Add it to the iOS Runner target.
5. Configure push notification capabilities.
6. Configure APNs integration in Firebase.
7. Verify Firebase initialization.

Typical location:

```text
ios/Runner/GoogleService-Info.plist
```

Never commit production credentials or private service-account keys to Git.

---

## 6. Firebase Initialization

Initialize Firebase before starting the application.

Example:

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/widgets.dart';

Future<void> initializeFirebase() async {
  await Firebase.initializeApp();
}
```

If using FlutterFire CLI, generate and use the Firebase configuration file.

Example application initialization:

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await initializeFirebase();

  runApp(const PelloraApp());
}
```

The actual initialization should also include error handling and notification service setup.

---

## 7. Notification Permission

The application must request notification permission when appropriate.

Do not request permission immediately without explaining its purpose.

Recommended approach:

1. Explain the value of notifications.
2. Request permission.
3. Check the permission result.
4. Register the device if permission is granted.
5. Provide an appropriate settings path if permission is denied.

Example:

```dart
import 'package:firebase_messaging/firebase_messaging.dart';

Future<NotificationSettings> requestNotificationPermission() {
  return FirebaseMessaging.instance.requestPermission(
    alert: true,
    badge: true,
    sound: true,
  );
}
```

The application must continue to function when notification permission is denied.

---

## 8. FCM Device Token

Firebase Cloud Messaging provides a device token used to deliver notifications.

Retrieve the token:

```dart
final messaging = FirebaseMessaging.instance;

final token = await messaging.getToken();
```

The token should be registered with the Pellora backend.

### Device Registration

Example API:

```http
POST /api/v1/devices/
```

Illustrative request:

```json
{
  "token": "firebase-device-token",
  "platform": "android",
  "device_name": "Customer Android Device"
}
```

The actual endpoint and fields must match the backend API contract.

The backend should associate the device token with the authenticated user.

### Token Refresh

FCM tokens can change.

Listen for token updates:

```dart
FirebaseMessaging.instance.onTokenRefresh.listen((token) {
  // Register the updated token with the backend.
});
```

When a token changes:

1. Receive the new token.
2. Check the authenticated user.
3. Register the new token with the backend.
4. Update or deactivate the previous device registration as appropriate.

### Logout Handling

When a user logs out:

- Follow the backend device-registration contract.
- Unregister or deactivate the current device token where appropriate.
- Clear user-specific notification state.
- Prevent notifications from exposing another user's information.

Do not assume that deleting the local FCM token automatically removes the backend registration.

---

## 9. Notification Service

Keep notification logic separate from UI screens.

Recommended structure:

```text
lib/core/notifications/
├── notification_service.dart
├── notification_handler.dart
├── notification_payload.dart
└── notification_navigation.dart
```

Responsibilities:

| File | Responsibility |
|---|---|
| `notification_service.dart` | Initialize Firebase Messaging |
| `notification_handler.dart` | Handle notification events |
| `notification_payload.dart` | Parse notification data |
| `notification_navigation.dart` | Navigate to relevant screens |

---

## 10. Foreground Notifications

When the application is open, Firebase Messaging can deliver messages through foreground streams.

Example:

```dart
FirebaseMessaging.onMessage.listen((RemoteMessage message) {
  // Process the foreground notification.
});
```

Depending on platform behavior and notification configuration, foreground messages may not automatically appear as visible notifications.

Use `flutter_local_notifications` when an in-app or system notification should be displayed while the application is active.

Avoid displaying duplicate notifications.

---

## 11. Background Notifications

Register a top-level background handler.

Example:

```dart
import 'package:firebase_messaging/firebase_messaging.dart';

@pragma('vm:entry-point')
Future<void> firebaseMessagingBackgroundHandler(
  RemoteMessage message,
) async {
  // Process background message data.
}
```

Register it before application startup:

```dart
FirebaseMessaging.onBackgroundMessage(
  firebaseMessagingBackgroundHandler,
);
```

Background handlers should:

- Be top-level functions.
- Avoid direct UI operations.
- Perform only necessary background processing.
- Avoid depending on unavailable application state.

Platform restrictions apply to background execution.

---

## 12. Notification Interaction

Customers may tap a notification to open the related screen.

Examples:

| Notification | Destination |
|---|---|
| Booking requested | Booking details |
| Booking confirmed | Booking details |
| Booking cancelled | Booking details |
| Booking reminder | Booking details |
| Promotional notification | Relevant campaign or offer |

Handle notifications that open the application from a terminated state:

```dart
final initialMessage =
    await FirebaseMessaging.instance.getInitialMessage();

if (initialMessage != null) {
  // Process the notification after application initialization.
}
```

Handle notifications that open the application from the background:

```dart
FirebaseMessaging.onMessageOpenedApp.listen((message) {
  // Navigate to the relevant screen.
});
```

Navigation should wait until authentication and application initialization are complete.

If the customer is not authenticated, preserve the intended destination safely and navigate after successful authentication.

---

## 13. Notification Payload Structure

Use structured data payloads.

Example:

```json
{
  "type": "booking_confirmed",
  "booking_id": "booking-123",
  "title": "Booking Confirmed",
  "body": "Your appointment has been confirmed."
}
```

Recommended payload fields:

| Field | Description |
|---|---|
| `type` | Notification event type |
| `booking_id` | Related booking identifier |
| `title` | Notification title |
| `body` | Notification message |

Payloads should not contain passwords, access tokens, sensitive personal information, or unnecessary customer data.

The application should validate identifiers before navigation.

---

## 14. Notification Preferences

Customers should be able to manage notification preferences.

Possible settings:

- Booking updates.
- Booking reminders.
- Promotional notifications.
- General announcements.

Example:

```text
Notification Settings

Booking Updates       ON
Booking Reminders     ON
Promotional Offers    OFF
General Announcements ON
```

Preferences should be stored and enforced according to the backend notification system.

Critical transactional and security notifications may follow separate rules from optional promotional notifications.

---

## 15. Notification Navigation

Use GoRouter for notification navigation.

Example:

```dart
void openBookingDetails(
  String bookingId,
  GoRouter router,
) {
  router.push('/bookings/$bookingId');
}
```

The destination route should:

1. Validate the booking identifier.
2. Ensure the user is authenticated.
3. Retrieve the latest booking details.
4. Handle missing or inaccessible bookings.
5. Display the correct booking state.

Never rely only on notification payload data to display authoritative booking information.

---

## 16. Notification Security

Follow these rules:

1. Never include authentication tokens in notification payloads.
2. Do not expose sensitive customer information.
3. Associate device tokens with authenticated users.
4. Deactivate device registrations when appropriate.
5. Validate access to booking details through the backend.
6. Avoid logging complete sensitive payloads.
7. Keep Firebase service-account credentials on the backend.
8. Use secure HTTPS communication.
9. Respect notification permissions and preferences.
10. Handle invalid and expired device tokens.

The mobile application must not contain Firebase Admin SDK credentials.

---

## 17. Notification Error Handling

| Scenario | Expected Behavior |
|---|---|
| Permission denied | Continue without push notifications |
| Token unavailable | Retry registration when appropriate |
| Token refresh | Register updated token |
| Backend registration failure | Retry safely |
| Invalid notification payload | Ignore safely and log a non-sensitive error |
| Unknown notification type | Open a safe default screen or ignore |
| Booking no longer accessible | Display an appropriate message |
| Navigation before initialization | Queue navigation until ready |

Notification failures should not prevent customers from using booking functionality.

---

## 18. Testing Strategy

### Unit Tests

Test:

- Notification payload parsing.
- Notification type handling.
- Device registration logic.
- Notification preference handling.
- Navigation destination resolution.

### Widget Tests

Test:

- Notification settings screen.
- Permission explanation screen.
- In-app notification display.
- Notification-related navigation states.

### Integration Tests

Test:

- Firebase initialization.
- Permission request flow.
- Device token registration.
- Foreground notification handling.
- Background notification handling.
- Notification tap navigation.
- Logout and device registration cleanup.

Real push delivery should also be verified on physical Android and iOS devices.

---

## 19. Development Checklist

### Firebase Configuration

- [ ] Firebase project configured.
- [ ] Android application registered.
- [ ] iOS application registered.
- [ ] Firebase configuration files added.
- [ ] APNs configured for iOS.
- [ ] Firebase initialization implemented.

### Notification Integration

- [ ] Notification permission flow implemented.
- [ ] FCM token retrieval implemented.
- [ ] Device registration API integrated.
- [ ] Token refresh handled.
- [ ] Foreground messages handled.
- [ ] Background messages handled.
- [ ] Notification tap navigation implemented.
- [ ] Logout cleanup implemented.

### Security and Testing

- [ ] Sensitive information excluded from payloads.
- [ ] Device registration protected by authentication.
- [ ] Notification preferences integrated.
- [ ] Unit tests added.
- [ ] Integration tests added.
- [ ] Physical-device testing completed.

---

## 20. Related Documentation

- `technical/backend/notifications-system.md`
- `technical/backend/third-party-integrations.md`
- `technical/backend/authentication-and-authorization.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/environment-configuration.md`