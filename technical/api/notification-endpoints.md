# Notification Endpoints

## 1. Purpose

This document describes the REST API endpoints responsible for managing notifications in Pellora.

Notifications keep customers and providers informed about important booking and account events.

The notification API supports:

- Retrieving notifications.
- Viewing notification details.
- Marking notifications as read.
- Marking all notifications as read.
- Managing notification preferences.
- Registering mobile devices for push notifications.
- Removing device registrations.
- Retrieving notification unread counts.
- Supporting notification delivery workflows.

Pellora uses a centralized backend notification system.

Angular and Flutter applications communicate with the Django REST API rather than sending transactional notifications directly through external providers.

## 2. Notification architecture

```mermaid
flowchart TD
    A["Booking / Account Event"] --> B["Django Backend"]
    B --> C["Notification Service"]
    C --> D["Notification Record"]
    C --> E["Delivery Processing"]
    E --> F["Email Provider"]
    E --> G["Firebase Cloud Messaging"]
    E --> H["WhatsApp Click-to-Chat"]
    D --> I["Notification API"]
    I --> J["Angular Application"]
    I --> K["Flutter Application"]
```

The notification service should separate notification creation from external delivery.

A booking should not be considered failed merely because an email or push notification provider is temporarily unavailable.

## 3. Notification channels

Pellora may support the following notification channels:

| Channel | Purpose | Status |
|---|---|---|
| In-app | Notifications displayed inside Pellora | Core capability |
| Push | Mobile device notifications | Planned through FCM |
| Email | Transactional email notifications | Provider to be selected |
| WhatsApp | User-initiated communication | Click-to-chat approach |

WhatsApp click-to-chat is not equivalent to automated WhatsApp message delivery.

The initial approach allows users to open WhatsApp with a prepared message and manually send it.

## 4. Notification resource model

A notification represents an event or message associated with a Pellora user.

A notification may contain:

| Field | Description |
|---|---|
| ID | Unique notification identifier |
| User | Notification recipient |
| Type | Notification category |
| Title | Notification heading |
| Message | Notification content |
| Data | Optional structured metadata |
| Related booking | Optional booking reference |
| Read status | Whether notification has been read |
| Read at | Timestamp when read |
| Created at | Notification creation timestamp |
| Updated at | Last modification timestamp |

Delivery information may be stored separately for each notification channel.

### Example notification

```json
{
  "id": 1001,
  "type": "booking_confirmed",
  "title": "Booking confirmed",
  "message": "Your appointment has been confirmed.",
  "is_read": false,
  "created_at": "2026-12-17T03:30:00Z"
}
```

The actual database structure may use separate notification and delivery records.

## 5. Notification categories

Possible notification categories include:

| Category | Example |
|---|---|
| Booking requested | New booking request received |
| Booking confirmed | Appointment confirmed |
| Booking cancelled | Appointment cancelled |
| Booking rescheduled | Appointment time changed |
| Booking reminder | Upcoming appointment reminder |
| Booking completed | Appointment completed |
| Booking no-show | Appointment marked as no-show |
| Account | Account-related information |
| Provider update | Provider profile or operational update |
| System | Important platform announcements |

The notification type should be represented by a stable identifier rather than relying on display text.

## 6. Base URL

Local development:

```text
http://localhost:8000/api/v1/
```

Illustrative production structure:

```text
https://api.example.com/api/v1/
```

## 7. Endpoint overview

The following endpoint paths are proposed API contracts.

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| GET | `/notifications/` | List notifications | Authenticated |
| GET | `/notifications/{id}/` | Retrieve notification | Authenticated |
| PATCH | `/notifications/{id}/read/` | Mark notification as read | Authenticated |
| POST | `/notifications/mark-all-read/` | Mark all notifications as read | Authenticated |
| GET | `/notifications/unread-count/` | Retrieve unread count | Authenticated |
| DELETE | `/notifications/{id}/` | Delete notification | Authenticated |
| GET | `/notification-preferences/` | Retrieve preferences | Authenticated |
| PATCH | `/notification-preferences/` | Update preferences | Authenticated |
| POST | `/devices/register/` | Register push device | Authenticated |
| DELETE | `/devices/{id}/` | Remove push device | Authenticated |
| GET | `/devices/` | List registered devices | Authenticated |

Provider-specific notification administration and delivery monitoring should use separately authorized endpoints if required.

## 8. List notifications

### Endpoint

```http
GET /api/v1/notifications/
```

### Purpose

Returns notifications belonging to the authenticated user.

### Example request

```http
GET /api/v1/notifications/?is_read=false&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 1001,
      "type": "booking_confirmed",
      "title": "Booking confirmed",
      "message": "Your appointment has been confirmed.",
      "related_booking_id": 9001,
      "is_read": false,
      "created_at": "2026-12-17T03:30:00Z"
    },
    {
      "id": 1002,
      "type": "booking_reminder",
      "title": "Appointment reminder",
      "message": "You have an upcoming appointment.",
      "related_booking_id": 9002,
      "is_read": false,
      "created_at": "2026-12-17T04:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 2,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `is_read` | Filter read or unread notifications |
| `type` | Filter by notification type |
| `date_from` | Starting creation date |
| `date_to` | Ending creation date |
| `page` | Page number |
| `page_size` | Results per page |
| `ordering` | Approved ordering field |

### Requirements

- Return only notifications belonging to the authenticated user.
- Apply pagination.
- Validate filter values.
- Use efficient database queries.
- Return consistent timestamps.
- Avoid exposing internal delivery credentials or provider responses.

## 9. Retrieve notification details

### Endpoint

```http
GET /api/v1/notifications/{id}/
```

### Purpose

Returns detailed information about a notification.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 1001,
    "type": "booking_confirmed",
    "title": "Booking confirmed",
    "message": "Your appointment has been confirmed.",
    "related_booking": {
      "id": 9001,
      "status": "confirmed"
    },
    "is_read": false,
    "read_at": null,
    "created_at": "2026-12-17T03:30:00Z"
  }
}
```

### Requirements

- Verify notification ownership.
- Do not expose another user's notification.
- Include only permitted related resource information.
- Avoid returning internal delivery metadata.
- Apply consistent response formatting.

## 10. Mark notification as read

### Endpoint

```http
PATCH /api/v1/notifications/{id}/read/
```

### Purpose

Marks an individual notification as read.

### Example response

```json
{
  "success": true,
  "message": "Notification marked as read.",
  "data": {
    "id": 1001,
    "is_read": true,
    "read_at": "2026-12-17T05:00:00Z"
  }
}
```

### Requirements

- Verify notification ownership.
- Set read status to true.
- Record the read timestamp in UTC.
- Make repeated requests safe.
- Do not modify notification content.

Reading a notification must not change its associated booking status.

## 11. Mark all notifications as read

### Endpoint

```http
POST /api/v1/notifications/mark-all-read/
```

### Purpose

Marks all unread notifications belonging to the authenticated user as read.

### Example response

```json
{
  "success": true,
  "message": "All notifications marked as read.",
  "data": {
    "updated_count": 8
  }
}
```

### Requirements

- Apply the operation only to the authenticated user's notifications.
- Update unread records only.
- Record read timestamps.
- Avoid affecting notifications belonging to other users.
- Keep the operation safe when no unread notifications exist.

## 12. Retrieve unread notification count

### Endpoint

```http
GET /api/v1/notifications/unread-count/
```

### Purpose

Returns the number of unread notifications for the authenticated user.

### Example response

```json
{
  "success": true,
  "data": {
    "unread_count": 8
  }
}
```

### Requirements

- Count only the authenticated user's unread notifications.
- Use an efficient database query.
- Avoid returning notification content.
- Ensure the count reflects the persisted read state.

This endpoint can support notification badges in Angular and Flutter.

## 13. Delete notification

### Endpoint

```http
DELETE /api/v1/notifications/{id}/
```

### Purpose

Removes a notification from the user's notification history.

### Example response

```json
{
  "success": true,
  "message": "Notification deleted successfully."
}
```

### Requirements

- Verify notification ownership.
- Prevent deletion of another user's notification.
- Preserve required audit and delivery records.
- Define whether deletion is soft or permanent.
- Avoid deleting important business records associated with the notification.

Deleting a notification must not delete its related booking.

## 14. Retrieve notification preferences

### Endpoint

```http
GET /api/v1/notification-preferences/
```

### Purpose

Returns the authenticated user's notification preferences.

### Example response

```json
{
  "success": true,
  "data": {
    "booking_updates": {
      "in_app": true,
      "push": true,
      "email": true
    },
    "booking_reminders": {
      "in_app": true,
      "push": true,
      "email": true
    },
    "marketing": {
      "in_app": false,
      "push": false,
      "email": false
    }
  }
}
```

### Requirements

- Return preferences belonging to the authenticated user.
- Apply default preferences when no explicit configuration exists.
- Distinguish transactional and marketing notifications.
- Respect applicable consent and communication rules.
- Avoid assuming that every channel is available.

Security-related and essential account communications may require separate policy handling from optional marketing preferences.

## 15. Update notification preferences

### Endpoint

```http
PATCH /api/v1/notification-preferences/
```

### Purpose

Updates the user's notification preferences.

### Example request

```json
{
  "booking_updates": {
    "push": true,
    "email": false
  },
  "booking_reminders": {
    "push": true,
    "email": true
  }
}
```

### Example response

```json
{
  "success": true,
  "message": "Notification preferences updated successfully.",
  "data": {
    "booking_updates": {
      "in_app": true,
      "push": true,
      "email": false
    },
    "booking_reminders": {
      "in_app": true,
      "push": true,
      "email": true
    }
  }
}
```

### Requirements

- Validate supported preference keys.
- Validate channel availability.
- Prevent unauthorized preference updates.
- Preserve unspecified settings during partial updates.
- Record relevant preference changes.
- Apply consent and communication policies.

## 16. Register mobile device

### Endpoint

```http
POST /api/v1/devices/register/
```

### Purpose

Registers a mobile device for push notifications.

Pellora plans to use Firebase Cloud Messaging (FCM) for push delivery.

### Example request

```json
{
  "device_token": "example-fcm-device-token",
  "platform": "android",
  "device_name": "Android Device",
  "app_version": "1.0.0"
}
```

### Example response

```json
{
  "success": true,
  "message": "Device registered successfully.",
  "data": {
    "id": 501,
    "platform": "android",
    "is_active": true
  }
}
```

### Requirements

- Require authentication.
- Associate the device with the authenticated user.
- Validate device platform.
- Validate token format and length.
- Support token refresh.
- Avoid duplicate active registrations.
- Record app and platform metadata where useful.
- Protect device tokens as sensitive credentials.

The client must request notification permission using the relevant platform APIs.

A device registration does not guarantee that push notifications will be delivered.

## 17. List registered devices

### Endpoint

```http
GET /api/v1/devices/
```

### Purpose

Returns devices associated with the authenticated user.

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 501,
      "platform": "android",
      "device_name": "Android Device",
      "is_active": true,
      "created_at": "2026-12-01T10:00:00Z"
    }
  ]
}
```

### Requirements

- Return only the authenticated user's devices.
- Do not expose complete push tokens.
- Support active and inactive registration states.
- Avoid exposing unnecessary device information.

## 18. Remove mobile device

### Endpoint

```http
DELETE /api/v1/devices/{id}/
```

### Purpose

Removes or deactivates a device registration.

This operation is useful when:

- A user logs out.
- A user disables push notifications.
- A device is no longer used.
- A push token becomes invalid.

### Example response

```json
{
  "success": true,
  "message": "Device registration removed successfully."
}
```

### Requirements

- Verify device ownership.
- Deactivate or remove the registration.
- Prevent future push delivery to the registration.
- Preserve necessary audit information.
- Make repeated requests safe.

## 19. Push notification delivery

Push notifications are delivered through the backend integration layer.

The expected flow is:

1. Flutter obtains an FCM registration token.
2. Flutter sends the token to Pellora.
3. Django associates the token with the authenticated user.
4. A business event creates a notification.
5. Notification processing selects eligible devices.
6. The backend sends the push request through FCM.
7. Delivery results are recorded where available.
8. Invalid tokens are deactivated.

### Push payload example

```json
{
  "notification": {
    "title": "Booking confirmed",
    "body": "Your appointment has been confirmed."
  },
  "data": {
    "notification_id": "1001",
    "type": "booking_confirmed",
    "booking_id": "9001"
  }
}
```

Push payloads should contain minimal information.

The mobile application should retrieve sensitive booking details through the authenticated API rather than trusting push payload contents.

### Important considerations

- FCM acceptance does not guarantee device delivery.
- Tokens can expire or become invalid.
- Devices can disable notifications.
- Push notifications may arrive late or out of order.
- Users may be logged out when a push arrives.
- Notification preferences must be respected.
- The backend remains authoritative for booking status.

## 20. Notification processing and delivery states

Notification creation and channel delivery should be tracked separately.

Possible delivery states include:

| State | Description |
|---|---|
| `pending` | Delivery has not started |
| `processing` | Delivery is being attempted |
| `sent` | Provider accepted the request |
| `delivered` | Delivery confirmation received, where supported |
| `failed` | Delivery failed |
| `retrying` | Delivery will be attempted again |

These are proposed internal delivery states, not necessarily public notification statuses.

The system should distinguish:

- Notification created.
- Delivery attempted.
- Provider accepted request.
- Delivery confirmed.
- Delivery failed.

A notification may remain available in the in-app notification center even when an external channel fails.

## 21. Notification preferences and consent

Notification preferences should be applied consistently across delivery channels.

The backend should distinguish:

- Essential account communications.
- Transactional booking updates.
- Booking reminders.
- Optional marketing messages.

Requirements:

- Respect user preferences.
- Record relevant consent.
- Avoid sending marketing messages without required permission.
- Provide suitable preference controls.
- Keep consent records auditable.
- Avoid assuming that disabling push also disables in-app notifications.

## 22. Error handling

Example response:

```json
{
  "success": false,
  "error": {
    "code": "notification_not_found",
    "message": "The requested notification was not found."
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `notification_not_found` | Notification does not exist or is inaccessible |
| `notification_access_denied` | User cannot access notification |
| `device_not_found` | Device registration does not exist |
| `device_access_denied` | User cannot manage device |
| `invalid_device_token` | Push token is invalid |
| `unsupported_platform` | Device platform is unsupported |
| `invalid_preference` | Notification preference is invalid |
| `validation_error` | Submitted data is invalid |

Responses must not expose push tokens, provider credentials, or internal delivery details.

## 23. Security requirements

Notification endpoints must enforce:

- JWT authentication.
- Notification ownership checks.
- Device ownership checks.
- Input validation.
- Rate limiting.
- Secure device token handling.
- Preference authorization.
- Minimal push payloads.
- HTTPS outside local development.
- Audit logging for relevant operations.

Push payloads must not be treated as proof of identity, authorization, booking ownership, or booking status.

## 24. Testing checklist

### Notification management

- [ ] Authenticated users can retrieve their notifications.
- [ ] Users cannot access other users' notifications.
- [ ] Notifications can be marked as read.
- [ ] Repeated read requests are safe.
- [ ] Mark-all-read updates only the current user's notifications.
- [ ] Unread count is accurate.
- [ ] Notification deletion follows retention policy.

### Preferences

- [ ] Default preferences are applied.
- [ ] Valid preference changes succeed.
- [ ] Invalid preference keys are rejected.
- [ ] Partial updates preserve unspecified preferences.
- [ ] Consent rules are enforced.

### Device registration

- [ ] Authenticated users can register devices.
- [ ] Device ownership is enforced.
- [ ] Invalid tokens are rejected.
- [ ] Token refresh works.
- [ ] Duplicate registrations are handled.
- [ ] Users can remove their registrations.
- [ ] Tokens are not exposed in API responses.

### Push delivery

- [ ] FCM integration handles successful requests.
- [ ] Invalid tokens are deactivated.
- [ ] Temporary provider failures are retried appropriately.
- [ ] Duplicate delivery events are handled safely.
- [ ] Push payloads contain minimal data.
- [ ] Delivery failures do not corrupt booking records.

### Security and reliability

- [ ] Notification endpoints enforce authentication.
- [ ] Object-level permissions are tested.
- [ ] Rate limits are enforced.
- [ ] Sensitive data is excluded from logs.
- [ ] Notification processing is observable.
- [ ] Asynchronous processing failures can be recovered.

## 25. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [Booking Endpoints](booking-endpoints.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [Backend Notifications System](../backend/notifications-system.md)
- [Push Notifications Integration](../integrations/push-notifications-integration.md)
- [Email Integration](../integrations/email-integration.md)
- [WhatsApp Integration](../integrations/whatsapp-integration.md)
- [External API Security](../integrations/external-api-security.md)
- [Retry and Failure Handling](../integrations/retry-and-failure-handling.md)
- [Mobile Notifications](../mobile/notifications.md)

---

**Document status:** Notification API specification.

**Important:** Endpoint paths, notification categories, preference structure, device registration fields, delivery states, and retention policies are proposed contracts. Finalize them against the implemented notification model and integration architecture.