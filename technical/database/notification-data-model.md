# Notification Data Model

## 1. Purpose

This document defines the proposed database model for notifications in Pellora.

Notifications keep customers, providers, and staff informed about important platform events, including:

- Booking requests.
- Booking confirmations.
- Booking cancellations.
- Booking reminders.
- Booking completion.
- Provider updates.
- Account and security events.

Pellora may deliver notifications through multiple channels:

- Email.
- Push notifications through Firebase Cloud Messaging (FCM).
- WhatsApp click-to-chat links initiated by users.

The Django backend manages notification generation, recipient selection, delivery tracking, and business rules.

## 2. Design principles

Follow these principles:

1. Store notification records independently of delivery providers.
2. Associate notifications with their recipients.
3. Support multiple delivery channels.
4. Separate notification content from delivery attempts.
5. Track delivery lifecycle states accurately.
6. Avoid creating duplicate notifications for the same business event.
7. Do not send notifications before the related database transaction commits.
8. Keep sensitive information out of notification payloads.
9. Support retry and failure tracking.
10. Keep notification preferences separate from notification history.

## 3. Notification domain overview

The notification domain may contain these entities:

| Entity | Purpose |
|---|---|
| Notification | Represents a notification intended for a recipient |
| NotificationDelivery | Tracks delivery through a particular channel |
| NotificationPreference | Stores recipient notification preferences |
| NotificationTemplate | Defines reusable notification content |
| NotificationEvent | Optional record of the business event that triggered notifications |

The exact model boundaries depend on the implementation.

For an initial implementation, `Notification`, `NotificationDelivery`, and `NotificationPreference` provide a useful foundation.

## 4. Entity relationships

```mermaid
erDiagram
    USER ||--o{ NOTIFICATION : receives
    NOTIFICATION ||--o{ NOTIFICATION_DELIVERY : has
    USER ||--o{ NOTIFICATION_PREFERENCE : configures
    BOOKING o|--o{ NOTIFICATION : relates_to
    NOTIFICATION_TEMPLATE o|--o{ NOTIFICATION : generates
```

A notification represents the logical message.

A delivery represents an attempt to send that message through a specific channel.

This distinction allows one notification to have multiple delivery records.

## 5. Notification model

The notification record stores the logical message intended for a user.

### 5.1 Suggested fields

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Notification identifier |
| recipient | Foreign key | User receiving the notification |
| title | String | Notification title |
| body | Text | Notification content |
| notification_type | String | Business event category |
| related_booking | Foreign key, optional | Related booking |
| data | JSON | Limited structured metadata |
| is_read | Boolean | Read state |
| read_at | DateTime, optional | Read timestamp |
| created_at | DateTime | Creation timestamp |

### 5.2 Django model

```python
import uuid

from django.conf import settings
from django.db import models


class Notification(models.Model):
    class Type(models.TextChoices):
        BOOKING_REQUESTED = "booking_requested", "Booking requested"
        BOOKING_CONFIRMED = "booking_confirmed", "Booking confirmed"
        BOOKING_CANCELLED = "booking_cancelled", "Booking cancelled"
        BOOKING_REMINDER = "booking_reminder", "Booking reminder"
        BOOKING_COMPLETED = "booking_completed", "Booking completed"
        GENERAL = "general", "General"

    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    recipient = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="notifications",
    )

    title = models.CharField(max_length=200)
    body = models.TextField()

    notification_type = models.CharField(
        max_length=50,
        choices=Type.choices,
    )

    related_booking = models.ForeignKey(
        "bookings.Booking",
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="notifications",
    )

    data = models.JSONField(default=dict, blank=True)

    is_read = models.BooleanField(default=False)
    read_at = models.DateTimeField(null=True, blank=True)

    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-created_at"]

        indexes = [
            models.Index(
                fields=["recipient", "is_read", "-created_at"],
                name="notification_recipient_read_idx",
            ),
        ]
```

The JSON field should contain only controlled metadata, such as a notification category or navigation reference.

Do not use it as a replacement for core relational fields.

## 6. Notification types

Notification types should represent business events rather than provider-specific delivery methods.

Example:

| Type | Trigger |
|---|---|
| `booking_requested` | Customer submits a booking request |
| `booking_confirmed` | Provider confirms a booking |
| `booking_cancelled` | Booking is cancelled |
| `booking_reminder` | Reminder becomes due |
| `booking_completed` | Booking is marked completed |
| `general` | General platform communication |

The notification type list may grow as Pellora introduces additional features.

Keep notification type identifiers stable because clients may use them for rendering and navigation.

## 7. Notification delivery model

A notification may be delivered through email, push, or another supported channel.

The delivery model records channel-specific delivery information.

### 7.1 Suggested fields

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Delivery identifier |
| notification | Foreign key | Parent notification |
| channel | Choice | Delivery channel |
| status | Choice | Delivery state |
| provider_message_id | String, optional | External provider identifier |
| attempt_count | Integer | Number of attempts |
| last_attempt_at | DateTime, optional | Latest attempt |
| delivered_at | DateTime, optional | Confirmed delivery time |
| failed_at | DateTime, optional | Failure timestamp |
| error_code | String, optional | Provider error code |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

### 7.2 Django model

```python
class NotificationDelivery(models.Model):
    class Channel(models.TextChoices):
        EMAIL = "email", "Email"
        PUSH = "push", "Push"
        WHATSAPP = "whatsapp", "WhatsApp"

    class Status(models.TextChoices):
        PENDING = "pending", "Pending"
        PROCESSING = "processing", "Processing"
        ACCEPTED = "accepted", "Accepted by provider"
        DELIVERED = "delivered", "Delivered"
        FAILED = "failed", "Failed"
        SKIPPED = "skipped", "Skipped"

    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    notification = models.ForeignKey(
        Notification,
        on_delete=models.CASCADE,
        related_name="deliveries",
    )

    channel = models.CharField(
        max_length=20,
        choices=Channel.choices,
    )

    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.PENDING,
    )

    provider_message_id = models.CharField(
        max_length=255,
        blank=True,
    )

    attempt_count = models.PositiveIntegerField(default=0)

    last_attempt_at = models.DateTimeField(
        null=True,
        blank=True,
    )

    delivered_at = models.DateTimeField(
        null=True,
        blank=True,
    )

    failed_at = models.DateTimeField(
        null=True,
        blank=True,
    )

    error_code = models.CharField(
        max_length=100,
        blank=True,
    )

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["notification", "channel"],
                name="unique_notification_delivery_channel",
            ),
        ]

        indexes = [
            models.Index(
                fields=["channel", "status"],
                name="delivery_channel_status_idx",
            ),
        ]
```

The uniqueness constraint assumes one logical delivery record per notification and channel.

If the product needs multiple recipients or independently tracked attempts within a channel, the model should be extended accordingly.

## 8. Delivery status lifecycle

A delivery can move through several states.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Processing --> Accepted
    Processing --> Failed
    Processing --> Skipped
    Accepted --> Delivered
    Accepted --> Failed
    Failed --> Pending
```

The states have different meanings:

| Status | Meaning |
|---|---|
| `pending` | Delivery is waiting to be processed |
| `processing` | A worker is attempting delivery |
| `accepted` | External provider accepted the request |
| `delivered` | Delivery was confirmed by provider feedback |
| `failed` | Delivery failed |
| `skipped` | Delivery was intentionally not attempted |

Provider acceptance does not necessarily mean the recipient received or read the message.

Not all channels provide delivery confirmation.

For example, WhatsApp click-to-chat does not provide automatic message delivery tracking through the `wa.me` approach.

## 9. Notification preferences

Users may want to control which notification channels they receive.

Preferences should be stored separately from notification history.

### 9.1 Suggested preference fields

| Field | Type | Purpose |
|---|---|---|
| user | Foreign key | Preference owner |
| notification_type | String | Notification category |
| channel | Choice | Delivery channel |
| is_enabled | Boolean | Whether channel is enabled |
| updated_at | DateTime | Last preference update |

### 9.2 Django model

```python
class NotificationPreference(models.Model):
    class Channel(models.TextChoices):
        EMAIL = "email", "Email"
        PUSH = "push", "Push"
        WHATSAPP = "whatsapp", "WhatsApp"

    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="notification_preferences",
    )

    notification_type = models.CharField(max_length=50)

    channel = models.CharField(
        max_length=20,
        choices=Channel.choices,
    )

    is_enabled = models.BooleanField(default=True)

    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["user", "notification_type", "channel"],
                name="unique_user_notification_preference",
            ),
        ]
```

### 9.3 Preference behavior

The backend should distinguish between:

- Mandatory account and security communications.
- Booking-related transactional notifications.
- Optional promotional communications.

User preferences should not disable legally or operationally required communications where they must be sent.

The actual preference rules must be defined by product policy and applicable requirements.

## 10. Notification templates

Templates allow consistent notification content across channels.

A template may contain:

- Template identifier.
- Notification type.
- Channel.
- Locale.
- Subject.
- Title.
- Body.
- Active status.
- Version information.

Illustrative model:

```python
class NotificationTemplate(models.Model):
    notification_type = models.CharField(max_length=50)

    channel = models.CharField(max_length=20)
    locale = models.CharField(max_length=10, default="en")

    subject = models.CharField(
        max_length=255,
        blank=True,
    )

    title = models.CharField(max_length=200, blank=True)
    body_template = models.TextField()

    is_active = models.BooleanField(default=True)

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=[
                    "notification_type",
                    "channel",
                    "locale",
                ],
                name="unique_notification_template",
            ),
        ]
```

Templates should use controlled variables.

For example:

```text
Hello {{ customer_name }},

Your appointment with {{ provider_name }} has been confirmed.

Appointment date: {{ appointment_date }}
```

Never allow arbitrary user input to become executable template code.

Template rendering should escape untrusted values and avoid exposing sensitive information.

## 11. Notification generation workflow

Notifications should be generated from meaningful business events.

Example booking confirmation workflow:

```mermaid
flowchart TD
    A["Booking confirmation requested"] --> B["Validate booking transition"]
    B --> C["Save booking status"]
    C --> D["Commit database transaction"]
    D --> E["Create notification records"]
    E --> F["Check recipient preferences"]
    F --> G["Create delivery records"]
    G --> H["Process delivery asynchronously"]
    H --> I["Update delivery status"]
```

The exact transaction and event-publishing design should ensure that a committed booking transition cannot permanently lose its required notification event.

For workflows where reliable event publication is important, consider a transactional outbox.

## 12. Idempotency and duplicate prevention

Duplicate notifications can occur when:

- A background task retries.
- A webhook is delivered more than once.
- A worker crashes after sending a message.
- A booking event is processed repeatedly.
- A user performs the same action multiple times.

Use a stable business event identifier or idempotency key.

An optional field may be added:

```python
event_key = models.CharField(
    max_length=255,
    unique=True,
)
```

The key should identify the logical notification event, not an individual delivery attempt.

For example:

```text
booking-confirmed:<booking-id>:<event-version>
```

The exact key format should be standardized.

Database uniqueness constraints should prevent duplicate logical notification creation when concurrent workers process the same event.

## 13. Retry and failure handling

Delivery failures should be handled according to channel-specific rules.

Examples:

- Temporary network errors may be retried.
- Provider rate limits may require delayed retries.
- Invalid email addresses may require permanent failure handling.
- Invalid push tokens may require token cleanup.
- Authentication errors may require operational intervention.

Track retry attempts and the latest failure information.

For more complex delivery workflows, introduce a dedicated attempt history model:

```python
class NotificationDeliveryAttempt(models.Model):
    delivery = models.ForeignKey(
        NotificationDelivery,
        on_delete=models.CASCADE,
        related_name="attempts",
    )

    attempt_number = models.PositiveIntegerField()

    status = models.CharField(max_length=20)

    attempted_at = models.DateTimeField(auto_now_add=True)

    provider_response_code = models.CharField(
        max_length=100,
        blank=True,
    )

    error_message = models.TextField(blank=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["delivery", "attempt_number"],
                name="unique_delivery_attempt_number",
            ),
        ]
```

Do not store full provider responses if they contain unnecessary personal information or credentials.

## 14. Push notification device tokens

FCM push delivery requires device registration information.

Device tokens should be stored separately from notification records.

A possible model:

```python
class PushDevice(models.Model):
    class Platform(models.TextChoices):
        ANDROID = "android", "Android"
        IOS = "ios", "iOS"

    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="push_devices",
    )

    token = models.TextField(unique=True)

    platform = models.CharField(
        max_length=10,
        choices=Platform.choices,
    )

    is_active = models.BooleanField(default=True)

    last_seen_at = models.DateTimeField(
        null=True,
        blank=True,
    )

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

Device token lifecycle considerations:

- Tokens may change.
- Users may log out.
- Apps may be reinstalled.
- Devices may become inactive.
- Invalid tokens should be deactivated.
- A user may have multiple registered devices.

Push tokens must be treated as sensitive identifiers and must not be exposed through public APIs or logs.

## 15. WhatsApp notification considerations

Pellora initially supports WhatsApp click-to-chat.

This differs from automated WhatsApp messaging.

With click-to-chat:

1. Pellora prepares a WhatsApp URL.
2. The user opens WhatsApp.
3. The user reviews the message.
4. The user manually sends it.

Pellora cannot reliably track whether the message was sent, delivered, or read through this flow.

Therefore, a WhatsApp click-to-chat action should not automatically create a delivery record marked as delivered.

If automated WhatsApp Business messaging is introduced later, its delivery events and provider identifiers should be modeled separately.

## 16. Notification retention

Notification retention should follow product and privacy requirements.

Consider:

- How long users can access notification history.
- Whether read notifications are archived.
- Whether old notifications are deleted.
- Whether delivery attempts are retained for operational troubleshooting.
- How notifications behave when an account is deactivated or deleted.
- Whether notification records are subject to audit or legal retention requirements.

Avoid retaining unnecessary personal information in notification bodies indefinitely.

## 17. Query examples

### Retrieve recent notifications

```python
Notification.objects.filter(
    recipient=user,
).order_by("-created_at")[:50]
```

### Retrieve unread notifications

```python
Notification.objects.filter(
    recipient=user,
    is_read=False,
)
```

### Mark a notification as read

```python
from django.utils import timezone

Notification.objects.filter(
    id=notification_id,
    recipient=user,
    is_read=False,
).update(
    is_read=True,
    read_at=timezone.now(),
)
```

The recipient filter is essential. A user must not be able to mark another user's notification as read.

### Retrieve pending deliveries

```python
NotificationDelivery.objects.filter(
    status=NotificationDelivery.Status.PENDING,
).order_by("created_at")
```

Production workers should claim pending records safely to prevent multiple workers from processing the same delivery simultaneously.

## 18. Indexing strategy

Potential indexes include:

| Model | Fields | Purpose |
|---|---|---|
| Notification | recipient, is_read, created_at | User notification inbox |
| NotificationDelivery | channel, status | Delivery worker queries |
| NotificationDelivery | notification, channel | Delivery lookup |
| NotificationPreference | user, notification_type, channel | Preference lookup |
| PushDevice | user, is_active | Active device retrieval |
| NotificationDeliveryAttempt | delivery, attempt_number | Attempt history |

Unique constraints may already create indexes.

Review actual query plans before introducing additional indexes.

## 19. Security and privacy

Notification data may contain customer and provider information.

Apply these safeguards:

- Restrict notification access to the recipient.
- Validate ownership of related bookings.
- Avoid including full addresses or sensitive details in push payloads.
- Do not store authentication tokens in notification metadata.
- Protect push device tokens.
- Avoid logging message bodies unnecessarily.
- Escape template variables.
- Protect delivery administration endpoints.
- Validate provider webhook signatures when delivery callbacks are supported.
- Use environment-specific credentials.

A push notification should generally contain minimal information and direct the client to retrieve authorized details from the backend.

## 20. Testing requirements

### Notification creation

- Correct recipient is selected.
- Correct notification type is assigned.
- Related booking is linked correctly.
- Duplicate logical events do not create duplicate notifications.
- Notifications are not generated for failed database transactions.

### Delivery

- Correct channel is selected.
- Delivery status changes are recorded.
- Provider acceptance is distinguished from confirmed delivery.
- Retry behavior is bounded.
- Permanent failures are not retried indefinitely.
- Concurrent workers do not process the same delivery incorrectly.

### Preferences

- Enabled channels are respected.
- Disabled optional channels are skipped.
- Mandatory communications follow approved policy.
- Preference updates are scoped to the correct user.

### Push devices

- Device registration works.
- Tokens can be updated.
- Inactive tokens are excluded.
- Logout and token invalidation follow defined rules.
- Tokens are not exposed in logs or public APIs.

### Security

- Users cannot access another user's notifications.
- Users cannot modify another user's preferences.
- Notification payloads contain no unnecessary sensitive information.
- Webhook events are authenticated.
- Template variables are safely rendered.

## 21. Review checklist

### Database structure

- [ ] Notification records are modeled.
- [ ] Delivery records are separate from notifications.
- [ ] Notification preferences are modeled.
- [ ] Templates are modeled if database-managed templates are required.
- [ ] Push device registrations are modeled.
- [ ] Delivery attempt history is considered.

### Reliability

- [ ] Duplicate prevention is implemented.
- [ ] Notification generation follows successful business transactions.
- [ ] Delivery retries are bounded.
- [ ] Worker concurrency is handled.
- [ ] Delivery states accurately represent provider feedback.

### Security and privacy

- [ ] Notification access is recipient-scoped.
- [ ] Push tokens are protected.
- [ ] Sensitive information is excluded from payloads.
- [ ] Template variables are escaped.
- [ ] Provider webhooks are authenticated.
- [ ] Retention rules are documented.

## 22. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Schema](database-schema.md)
- [Booking Data Model](booking-data-model.md)
- [User and Provider Data Model](user-and-provider-data-model.md)
- [Backend Notifications System](../backend/notifications-system.md)
- [Push Notifications Integration](../integrations/push-notifications-integration.md)
- [Email Integration](../integrations/email-integration.md)
- [WhatsApp Integration](../integrations/whatsapp-integration.md)
- [Retry and Failure Handling](../integrations/retry-and-failure-handling.md)
- [Logging and Auditing](../monitoring/logging-strategy.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** The models and delivery states in this document are proposed design guidance. Final implementation should reflect the selected notification providers, delivery guarantees, user preference policy, background processing architecture, and retention requirements.