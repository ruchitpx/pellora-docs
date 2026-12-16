# Notifications Domain

## 1. Purpose

This document defines how notifications work within Pellora.

Notifications keep customers, providers, and staff informed about important activities, especially booking-related events.

Examples include:

- Booking requests.
- Booking confirmations.
- Booking cancellations.
- Appointment reminders.
- Booking rescheduling.
- Appointment completion.
- Account-related updates.
- Operational announcements.

The notification domain defines what should be communicated, who should receive it, and how notification delivery is managed.

Actual delivery is handled through the backend notification system and external integrations.

## 2. Notification Principles

Pellora notifications should follow these principles:

1. **Relevant:** Send information that matters to the recipient.
2. **Timely:** Deliver notifications at appropriate times.
3. **Reliable:** Track delivery attempts and failures.
4. **Secure:** Avoid exposing sensitive information.
5. **Consistent:** Use the same notification rules across web and mobile.
6. **User-controlled:** Respect notification preferences and applicable consent.
7. **Auditable:** Preserve important notification and delivery history.
8. **Independent:** Notification failures must not invalidate successful booking operations.

The backend is the source of truth for notification creation and business-event triggers.

## 3. Notification Recipients

Pellora has several user categories.

| User category | Notification examples |
|---|---|
| Customer | Booking updates, reminders, account notifications |
| Provider | New booking requests, cancellations, schedule updates |
| Staff | Assigned appointments and schedule changes |
| Administrator | Operational and platform-related alerts |

A user may have multiple roles depending on the account model.

Notification targeting must use actual user permissions and relationships.

For example, a provider should receive notifications only for bookings associated with their business.

## 4. Notification Categories

Notifications may be grouped into the following categories.

### 4.1 Booking Notifications

Examples:

- Booking request received.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.
- Booking marked no-show.

These notifications are central to Pellora's booking workflow.

### 4.2 Appointment Reminders

Examples:

- Upcoming appointment reminder.
- Appointment preparation instructions.
- Provider arrival reminder.
- Event appointment reminder.

Reminder timing should be configurable according to product policy.

### 4.3 Provider Notifications

Examples:

- New customer booking.
- Customer cancellation.
- Upcoming appointment.
- Staff assignment change.
- Schedule update.

### 4.4 Account Notifications

Examples:

- Account registration confirmation.
- Password reset.
- Security-related account activity.
- Important account changes.

Authentication and security notifications may have different delivery and preference rules from promotional messages.

### 4.5 Platform Notifications

Examples:

- Service announcements.
- Maintenance notifications.
- Important policy changes.
- Operational updates.

Platform announcements should not be mixed with transactional booking messages.

## 5. Notification Channels

Pellora may support multiple notification channels.

| Channel | Purpose | Initial approach |
|---|---|---|
| In-app | Display updates inside Pellora | Supported domain capability |
| Push | Notify mobile users | Firebase Cloud Messaging |
| Email | Transactional and account messages | Provider not finalized |
| WhatsApp | User-initiated communication | Click-to-chat |

### 5.1 In-App Notifications

In-app notifications appear inside the Pellora web or mobile application.

They may include:

- Notification title.
- Notification message.
- Notification category.
- Related booking reference.
- Creation timestamp.
- Read status.
- Navigation destination.

In-app notifications should remain available even when push delivery fails.

### 5.2 Push Notifications

Push notifications are intended primarily for Flutter mobile users.

Firebase Cloud Messaging is the planned delivery service.

Push notifications may inform users about:

- Booking confirmations.
- Booking cancellations.
- Appointment reminders.
- Provider booking requests.
- Schedule changes.

Push delivery is not guaranteed merely because FCM accepts a message.

The application should retrieve authoritative booking information from the backend when needed.

### 5.3 Email Notifications

Email may be used for:

- Account verification.
- Password reset.
- Booking confirmations.
- Booking cancellations.
- Appointment reminders.
- Important account updates.

The email provider has not been selected.

Email delivery should be asynchronous where appropriate.

### 5.4 WhatsApp

The initial WhatsApp integration uses click-to-chat.

Users can open a WhatsApp conversation with a provider through an official click-to-chat link.

This does not provide automated message delivery, read receipts, or delivery tracking.

WhatsApp click-to-chat should not be represented as a transactional notification channel.

## 6. Notification Lifecycle

A notification may move through the following conceptual lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Queued
    Queued --> Processing
    Processing --> Sent
    Processing --> Failed
    Failed --> Queued
    Sent --> [*]
```

For in-app notifications, creation and availability in the user's notification list may be sufficient.

For external channels, delivery attempts should be tracked separately.

The lifecycle values are conceptual and may differ between the notification record and individual channel-delivery records.

## 7. Booking Notification Events

The booking lifecycle can trigger notifications.

| Event | Potential recipient | Example message |
|---|---|---|
| Booking requested | Provider | New booking request received |
| Booking confirmed | Customer | Your booking has been confirmed |
| Booking cancelled | Customer and provider | Booking cancellation update |
| Booking rescheduled | Customer and provider | Your appointment details have changed |
| Booking completed | Customer | Your appointment is complete |
| Booking marked no-show | Relevant participants | Appointment status update |

Notifications should be generated from validated backend events.

The frontend must not independently decide that a booking was confirmed or cancelled.

## 8. Notification Creation

A typical notification creation workflow is:

```mermaid
flowchart TD
    A[Business Event] --> B[Validate Event]
    B --> C[Identify Recipients]
    C --> D[Evaluate Notification Rules]
    D --> E[Check Preferences and Consent]
    E --> F[Create Notification]
    F --> G[Create Channel Delivery Jobs]
    G --> H[Process Delivery]
    H --> I[Record Delivery Result]
    I --> J[Update Notification State]
```

The notification system should be separated from the core booking business logic.

A booking service should request a notification through an internal notification interface or event mechanism.

It should not contain provider-specific email or push implementation details.

## 9. Notification Data Model

A notification record may contain:

| Field | Description |
|---|---|
| Notification ID | Unique identifier |
| Recipient ID | User receiving the notification |
| Category | Booking, account, reminder, platform |
| Title | Notification title |
| Message | Display message |
| Related object type | Optional associated object type |
| Related object ID | Optional associated object ID |
| Created at | Creation timestamp |
| Read at | Read timestamp, if applicable |
| Expires at | Optional expiration timestamp |
| Metadata | Controlled additional information |

The exact schema is not finalized.

Notification content should be generated from trusted backend data.

## 10. Channel Delivery Records

One notification may be delivered through multiple channels.

A separate delivery record should track each channel attempt.

A delivery record may contain:

| Field | Description |
|---|---|
| Delivery ID | Unique identifier |
| Notification ID | Parent notification |
| Channel | Email, push, or other supported channel |
| Status | Delivery state |
| Provider reference | External provider identifier, if available |
| Attempt count | Number of attempts |
| Last attempted at | Last delivery attempt |
| Delivered at | Confirmed delivery timestamp, if available |
| Error code | Provider or internal error |
| Error message | Sanitized failure information |

This separation makes it possible to track channel-specific failures independently.

For example, an in-app notification may be available even if email delivery fails.

## 11. Read and Unread Notifications

In-app notifications should support read and unread states.

Typical operations include:

- List notifications.
- Retrieve notification details.
- Mark one notification as read.
- Mark all notifications as read.
- Retrieve unread notification count.

The backend must verify recipient ownership before allowing read-state changes.

Read status is distinct from external message delivery status.

A notification being marked read does not mean an email or push notification was delivered.

## 12. Notification Preferences

Users should be able to manage supported notification preferences.

Possible preference categories include:

- Booking updates.
- Appointment reminders.
- Account notifications.
- Promotional messages.
- Platform announcements.

Preferences may vary by channel.

An illustrative preference model:

| Category | In-app | Push | Email |
|---|---|---|---|
| Booking updates | Enabled | Configurable | Configurable |
| Reminders | Enabled | Configurable | Configurable |
| Account security | Enabled | Policy-controlled | Policy-controlled |
| Promotions | Configurable | Configurable | Configurable |

Transactional and security-related notifications may have different requirements from optional promotional notifications.

Applicable consent and legal obligations must be reviewed before implementing preference controls.

## 13. Appointment Reminders

Appointment reminders help reduce missed appointments.

Potential reminder schedules include:

- One day before appointment.
- A few hours before appointment.
- Shortly before appointment.

These are examples, not finalized reminder timings.

### 13.1 Reminder Eligibility

Before sending a reminder, the system should verify:

- Booking still exists.
- Booking is in an eligible status.
- Appointment has not been cancelled.
- Reminder has not already been sent for the same event and schedule.
- Recipient and channel are valid.
- Applicable preferences and policies are satisfied.

### 13.2 Timezone Handling

Booking times are stored in UTC.

Reminder scheduling should use the correct provider or business timezone.

The default Pellora business timezone is `Asia/Kolkata`.

Displayed reminder times should be understandable to the recipient.

## 14. Push Device Registration

Flutter applications may register device tokens with the backend.

A device registration record may include:

| Field | Description |
|---|---|
| Device ID | Unique record identifier |
| User ID | Associated account |
| Push token | FCM device token |
| Platform | Android or iOS |
| App version | Application version |
| Device status | Active or inactive |
| Last registered at | Registration timestamp |
| Last seen at | Last activity timestamp |

The backend should:

- Associate tokens with authenticated users.
- Validate token registration requests.
- Support token refresh.
- Remove invalid tokens.
- Handle logout and account changes.
- Prevent users from modifying other users' device registrations.

Push tokens should be treated as sensitive identifiers.

## 15. Notification Content and Privacy

Notification content should provide useful information without exposing unnecessary personal information.

Avoid including:

- Full customer home addresses.
- Sensitive event venue details.
- Authentication tokens.
- Passwords.
- Payment credentials.
- Unnecessary personal information.

Push payloads should generally contain minimal information and a reference that allows the application to retrieve authorized details.

The backend must still enforce authorization when the application opens a related booking.

## 16. Notification Reliability

Notification delivery may fail because of:

- Network problems.
- Provider downtime.
- Invalid recipient addresses.
- Expired push tokens.
- Rate limits.
- Authentication errors.
- Temporary service failures.

The system should support:

- Bounded retries.
- Exponential backoff with jitter.
- Idempotent processing.
- Failure classification.
- Delivery attempt history.
- Manual retry where appropriate.
- Monitoring and alerting.

Permanent failures should not be retried indefinitely.

## 17. Duplicate Notification Prevention

Duplicate notifications can occur when:

- Booking events are processed more than once.
- Background jobs are retried.
- External providers send duplicate webhook events.
- A client repeats an operation.

Pellora should use stable event identifiers or deduplication keys where appropriate.

A notification should not be generated repeatedly for the same logical event unless a deliberate resend is requested.

## 18. Notification Scheduling and Background Processing

Notifications may be sent immediately or scheduled for later.

Examples:

| Notification | Processing approach |
|---|---|
| Booking confirmation | Asynchronous delivery after booking transaction |
| Booking cancellation | Asynchronous delivery after cancellation |
| Appointment reminder | Scheduled background task |
| Account verification | Asynchronous delivery |
| Password reset | Time-sensitive delivery workflow |

Background processing technology has not been finalized.

The system should ensure that notification jobs are durable and observable.

## 19. Notification APIs

Potential API operations include:

| Operation | Description |
|---|---|
| List notifications | Retrieve recipient's notifications |
| Retrieve notification | Get notification details |
| Mark as read | Update one notification |
| Mark all as read | Update all eligible notifications |
| Unread count | Retrieve unread count |
| Get preferences | Retrieve notification preferences |
| Update preferences | Modify supported preferences |
| Register device | Register FCM token |
| Update device token | Refresh registration |
| Remove device | Deactivate registration |

These operations are conceptual.

Exact endpoint paths and request/response structures are documented separately in the API section.

## 20. Security and Authorization

Notification operations must enforce:

- Recipient ownership.
- Provider and staff scope.
- Device registration ownership.
- Preference ownership.
- Safe message rendering.
- Controlled access to notification metadata.
- Secure external provider credentials.

Users must not be able to retrieve another user's notification history by changing identifiers.

Administrative access should follow least-privilege principles.

## 21. Monitoring and Reporting

Useful notification metrics include:

- Notifications created.
- Notifications queued.
- Delivery attempts.
- Successful provider submissions.
- Confirmed deliveries, where available.
- Delivery failures.
- Retry counts.
- Queue waiting time.
- Invalid push tokens.
- Reminder execution delays.

Provider acceptance must not be treated as proof that the recipient viewed the notification.

Notification monitoring should avoid collecting unnecessary personal message content.

## 22. Testing Scenarios

### In-App Notifications

- Notification is created for the correct recipient.
- Unauthorized users cannot access it.
- Read state is updated correctly.
- Unread count is accurate.
- Duplicate events do not create duplicate notifications.

### Push Notifications

- Device token registration succeeds.
- Token refresh is handled.
- Invalid tokens are deactivated.
- Notifications target the correct user.
- Push payload contains minimal information.
- Logout and account switching are handled.
- FCM failures do not affect booking state.

### Email Notifications

- Correct recipient is selected.
- Templates render correctly.
- Provider errors are handled.
- Retry behavior is bounded.
- Sensitive information is not exposed.
- Duplicate sends are prevented where possible.

### Reminder Notifications

- Eligible bookings receive reminders.
- Cancelled bookings do not receive reminders.
- Timezone conversion is correct.
- Duplicate reminders are prevented.
- Delayed background jobs are observable.

### Preferences

- User preferences are respected.
- Transactional notifications follow their defined policy.
- Promotional messages respect applicable consent.
- Users cannot change another user's preferences.

## 23. Related Documentation

- [Domain Overview](domain-overview.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Business Rules](business-rules.md)
- [Notifications System](../backend/notifications-system.md)
- [Push Notifications Integration](../integrations/push-notifications-integration.md)
- [Email Integration](../integrations/email-integration.md)
- [WhatsApp Integration](../integrations/whatsapp-integration.md)
- [Notification Endpoints](../api/notification-endpoints.md)
- [Notification Data Model](../database/notification-data-model.md)
- [Monitoring Architecture](../monitoring/monitoring-architecture.md)

---

**Document status:** Initial notification domain definition.

**Important:** FCM is the planned push notification service. The email provider, notification preference defaults, reminder schedules, retention rules, and exact delivery architecture remain subject to implementation and product decisions.