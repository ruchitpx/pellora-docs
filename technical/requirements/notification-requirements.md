# Pellora Notification Requirements

## 1. Purpose

This document defines the functional requirements for notifications in Pellora.

The notification system communicates important platform events to customers, providers, staff, and administrators.

Notifications help users stay informed about booking activity, appointment changes, account events, and relevant platform updates.

The requirements cover:

- In-app notifications.
- Push notifications.
- Email notifications.
- WhatsApp click-to-chat.
- Booking event notifications.
- Appointment reminders.
- Notification preferences.
- Device registration.
- Notification delivery tracking.
- Notification history.
- Retry and failure handling.
- Notification security.

## 2. Scope

### 2.1 In Scope

The notification system shall support:

- Notification creation.
- Notification recipient identification.
- Booking-related notification events.
- In-app notification records.
- Push notification integration through Firebase Cloud Messaging (FCM).
- Email notification capability.
- WhatsApp click-to-chat integration.
- Notification read and unread states.
- Notification preferences where supported.
- Device token registration and management.
- Delivery attempt tracking.
- Retry handling.
- Notification history.
- Notification authorization.
- Notification monitoring.

### 2.2 Deferred or Conditional Scope

The following capabilities may be introduced later:

- Automated WhatsApp Business messaging.
- SMS notifications.
- Marketing campaigns.
- Advanced notification scheduling.
- Notification templates managed by administrators.
- Notification analytics.
- User-specific quiet hours.
- Multi-language notification templates.
- Notification digest emails.
- Advanced delivery optimization.

These capabilities require separate approval.

## 3. Notification Concepts

### 3.1 Notification

A notification is a platform-generated communication associated with a recipient and an event.

Examples:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Appointment rescheduled.
- Appointment reminder.
- Booking completed.

### 3.2 Notification Channel

A channel represents the mechanism used to communicate a notification.

Pellora's planned channels include:

| Channel | Description | Status |
|---|---|---|
| In-app | Notification displayed inside Pellora | Core capability |
| Push | Device notification through FCM | Planned |
| Email | Transactional email | Provider not selected |
| WhatsApp | User-initiated click-to-chat | Initial approach |
| SMS | Text message delivery | Deferred |

WhatsApp click-to-chat is not automated WhatsApp message delivery.

### 3.3 Notification Recipient

A recipient is the user or authorized account receiving a notification.

Potential recipients:

- Customer.
- Provider.
- Staff member.
- Administrator.

### 3.4 Notification Event

A notification event represents a business action that may trigger communication.

Examples:

- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Booking rescheduling.
- Appointment reminder.

### 3.5 Delivery Record

A delivery record tracks the attempt to deliver a notification through a particular channel.

A notification and its channel delivery records should be treated as separate concepts.

### 3.6 Read State

Read state represents whether a recipient has viewed an in-app notification.

Read state is independent of external delivery state.

## 4. Requirement Identification

Notification requirements use the following identifier format:

`FR-NOTIF-<NUMBER>`

Example:

`FR-NOTIF-001` — Create a notification.

### Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Required for the agreed release |
| Should Have | Important capability |
| Could Have | Optional enhancement |
| Won't Have Now | Deferred from current scope |

Requirements remain proposed until reviewed and approved.

## 5. Notification Creation

### FR-NOTIF-001 — Create Notification

**Priority:** Must Have

The system shall support creating notifications for relevant platform events.

Acceptance criteria:

- Notification event is identified.
- Recipient is resolved.
- Notification content is generated.
- Relevant business reference is associated where appropriate.
- Notification creation is recorded.
- Invalid recipients are rejected.

### FR-NOTIF-002 — Identify Notification Recipient

**Priority:** Must Have

The system shall identify the appropriate recipient for each notification event.

Acceptance criteria:

- Recipient identity is valid.
- Recipient is associated with the relevant business event.
- Notification is not sent to unrelated users.
- Recipient authorization is respected.

### FR-NOTIF-003 — Associate Notification with Business Event

**Priority:** Must Have

Notifications should reference the relevant business event where appropriate.

Examples:

- Booking identifier.
- Appointment identifier.
- Account event.
- Provider event.

Sensitive business information should not be unnecessarily duplicated in notification records.

### FR-NOTIF-004 — Generate Notification Content

**Priority:** Must Have

The system shall generate understandable notification content.

Acceptance criteria:

- Content accurately represents the event.
- Dynamic values are safely inserted.
- Invalid or missing values are handled.
- Sensitive information is excluded unless explicitly required and authorized.

### FR-NOTIF-005 — Prevent Duplicate Notifications

**Priority:** Must Have

The system shall prevent unintended duplicate notifications for the same event and recipient.

Acceptance criteria:

- Notification events have suitable deduplication identifiers.
- Repeated event processing is handled safely.
- Channel retries do not unnecessarily create duplicate notification records.
- Legitimate separate events remain distinguishable.

### FR-NOTIF-006 — Record Notification Creation Time

**Priority:** Must Have

The system shall record when a notification is created.

Timestamps shall be timezone-aware and stored consistently in UTC.

## 6. Booking Notifications

### FR-NOTIF-007 — Notify Customer of Booking Request

**Priority:** Must Have

The system shall notify the customer when a booking request is successfully created.

### FR-NOTIF-008 — Notify Provider of New Booking

**Priority:** Must Have

The system shall notify the relevant provider when a new booking request is received.

### FR-NOTIF-009 — Notify Customer of Booking Confirmation

**Priority:** Must Have

The system shall notify the customer when their booking is confirmed.

### FR-NOTIF-010 — Notify Customer of Booking Cancellation

**Priority:** Must Have

The system shall notify the customer when an eligible booking is cancelled.

### FR-NOTIF-011 — Notify Provider of Booking Cancellation

**Priority:** Must Have

The system shall notify the provider when a booking associated with their business is cancelled.

### FR-NOTIF-012 — Notify Relevant Users of Rescheduling

**Priority:** Should Have

The system should notify relevant users when an appointment is rescheduled.

### FR-NOTIF-013 — Notify Relevant Users of Completion

**Priority:** Could Have

The system may notify relevant users when an appointment is marked completed.

### FR-NOTIF-014 — Notify Relevant Users of No-Show

**Priority:** Should Have

The system should notify authorized relevant users when an appointment is marked as no-show.

### FR-NOTIF-015 — Notify Staff of Assigned Appointments

**Priority:** Should Have

The system should notify eligible staff members when appointments are assigned to them or materially changed.

Staff notification access must follow the approved staff account and permission model.

## 7. Appointment Reminders

### FR-NOTIF-016 — Schedule Appointment Reminders

**Priority:** Should Have

The system should support scheduling reminders before upcoming appointments.

### FR-NOTIF-017 — Configure Reminder Timing

**Priority:** Could Have

The system may support configurable reminder intervals.

Potential examples:

- One day before.
- Several hours before.
- A configurable period before the appointment.

Final reminder timing requires business approval.

### FR-NOTIF-018 — Prevent Reminders for Cancelled Bookings

**Priority:** Must Have

The system shall prevent ordinary appointment reminders from being sent for cancelled bookings.

### FR-NOTIF-019 — Update Reminders After Rescheduling

**Priority:** Must Have

The system shall update or replace scheduled reminders when an appointment is rescheduled.

### FR-NOTIF-020 — Prevent Duplicate Reminders

**Priority:** Must Have

The system shall prevent duplicate reminder delivery caused by repeated task execution or retry processing.

### FR-NOTIF-021 — Handle Past-Due Reminder Tasks

**Priority:** Must Have

The system shall handle reminder tasks that execute after their intended delivery time.

The system should avoid sending obsolete reminders when the appointment has already passed or changed.

## 8. In-App Notifications

### FR-NOTIF-022 — Store In-App Notifications

**Priority:** Must Have

The system shall store in-app notification records for authenticated recipients.

### FR-NOTIF-023 — View Notification List

**Priority:** Must Have

The system shall allow users to view their own notifications.

Acceptance criteria:

- Authentication is required.
- Only the recipient's notifications are returned.
- Notifications are ordered consistently.
- Results support pagination.

### FR-NOTIF-024 — View Notification Details

**Priority:** Should Have

The system should allow users to retrieve individual notification details.

### FR-NOTIF-025 — Mark Notification as Read

**Priority:** Must Have

The system shall allow a recipient to mark an in-app notification as read.

### FR-NOTIF-026 — Mark Notification as Unread

**Priority:** Should Have

The system should allow a recipient to mark an eligible notification as unread.

### FR-NOTIF-027 — Mark All Notifications as Read

**Priority:** Should Have

The system should allow users to mark all their eligible notifications as read.

### FR-NOTIF-028 — View Unread Notification Count

**Priority:** Should Have

The system should provide the recipient's unread notification count.

### FR-NOTIF-029 — Preserve Notification History

**Priority:** Must Have

The system shall preserve notification history according to approved retention policies.

### FR-NOTIF-030 — Handle Notification Navigation

**Priority:** Should Have

The system should allow notifications to navigate users to relevant application content.

Examples:

- Booking details.
- Appointment details.
- Provider profile.
- Account settings.

Navigation targets must be validated and authorized.

## 9. Push Notifications

### FR-NOTIF-031 — Integrate Firebase Cloud Messaging

**Priority:** Should Have

The system should support push notifications through Firebase Cloud Messaging.

The initial mobile push notification approach is based on FCM.

### FR-NOTIF-032 — Register Device Token

**Priority:** Should Have

The system should allow authenticated mobile applications to register device push tokens.

Acceptance criteria:

- Token is associated with the authenticated user.
- Platform and device metadata are recorded where necessary.
- Duplicate registrations are handled safely.
- Token ownership is verified.

### FR-NOTIF-033 — Update Device Token

**Priority:** Should Have

The system should allow device token updates when FCM issues a replacement token.

### FR-NOTIF-034 — Remove Device Token

**Priority:** Should Have

The system should support removing device registrations.

Removal may occur when:

- User logs out.
- User disables push notifications.
- Device registration becomes invalid.
- User removes a device.

### FR-NOTIF-035 — Support Multiple Devices

**Priority:** Could Have

The system may support multiple active device registrations for one user.

### FR-NOTIF-036 — Handle Push Permission

**Priority:** Must Have

The mobile application shall request notification permission according to platform requirements.

Acceptance criteria:

- Permission is requested at an appropriate point.
- Denied permission is handled gracefully.
- Users can continue using core application functionality without push permission.
- Permission status is reflected in the interface where appropriate.

### FR-NOTIF-037 — Handle Foreground Notifications

**Priority:** Should Have

The mobile application should handle notifications received while the application is active.

### FR-NOTIF-038 — Handle Background Notifications

**Priority:** Should Have

The mobile application should handle notifications received while running in the background, according to platform behavior.

### FR-NOTIF-039 — Handle Notification Tap

**Priority:** Should Have

The mobile application should navigate to the appropriate authorized destination when a user taps a notification.

### FR-NOTIF-040 — Handle Invalid Device Tokens

**Priority:** Should Have

The backend should identify and deactivate invalid device tokens when the provider indicates they are no longer usable.

### FR-NOTIF-041 — Protect Push Payloads

**Priority:** Must Have

Push notification payloads shall contain only the information required for notification display and navigation.

Sensitive personal information and full customer addresses should not be included unnecessarily.

### FR-NOTIF-042 — Avoid Exposing Backend Credentials

**Priority:** Must Have

Firebase administrative credentials shall remain on trusted backend infrastructure.

They must not be embedded in Angular or Flutter application code.

### FR-NOTIF-043 — Distinguish Push Acceptance from Delivery

**Priority:** Must Have

The system shall not treat successful FCM message acceptance as proof that the recipient received or viewed the notification.

## 10. Email Notifications

### FR-NOTIF-044 — Support Transactional Email

**Priority:** Should Have

The system should support transactional email notifications.

Potential events:

- Account-related events.
- Booking requests.
- Booking confirmation.
- Booking cancellation.
- Appointment reminders.

The email provider has not been selected.

### FR-NOTIF-045 — Use Approved Email Templates

**Priority:** Should Have

The system should use consistent templates for transactional emails.

Templates should support:

- Event-specific content.
- Recipient information.
- Relevant booking information.
- Appropriate application links.
- Clear sender identity.

### FR-NOTIF-046 — Validate Email Recipient

**Priority:** Must Have

The system shall validate email recipient information before attempting delivery.

### FR-NOTIF-047 — Track Email Delivery Attempts

**Priority:** Should Have

The system should track available email delivery events.

Potential states include:

- Pending.
- Accepted.
- Delivered, where confirmed by provider.
- Bounced.
- Failed.
- Suppressed.

The exact states depend on the selected email provider.

### FR-NOTIF-048 — Handle Email Provider Failures

**Priority:** Must Have

The system shall handle temporary email delivery failures without invalidating committed business operations.

### FR-NOTIF-049 — Handle Email Preferences

**Priority:** Should Have

The system should respect applicable email preferences and consent requirements.

Security-critical and essential transactional communications may require separate treatment from optional promotional messages.

## 11. WhatsApp Click-to-Chat

### FR-NOTIF-050 — Support WhatsApp Click-to-Chat

**Priority:** Should Have

The system should allow users to initiate WhatsApp conversations using an approved click-to-chat link.

The initial approach uses a user-initiated WhatsApp action.

### FR-NOTIF-051 — Generate Valid WhatsApp Link

**Priority:** Should Have

The application should generate a valid click-to-chat URL using an authorized phone number.

The official URL pattern is:

`https://wa.me/<international-phone-number>`

### FR-NOTIF-052 — Validate WhatsApp Contact Information

**Priority:** Must Have

The system shall validate the phone number and contact eligibility before exposing a WhatsApp contact action.

### FR-NOTIF-053 — Support Optional Message Prefill

**Priority:** Could Have

The system may provide a prefilled message for user review.

Acceptance criteria:

- Message content is safely encoded.
- Sensitive personal information is excluded.
- User can review and edit the message.
- User explicitly initiates sending through WhatsApp.

### FR-NOTIF-054 — Preserve User Control

**Priority:** Must Have

The system shall not claim that a WhatsApp message has been sent merely because a click-to-chat link was opened.

The initial integration does not provide automatic sending, reading, or delivery tracking.

## 12. Notification Preferences

### FR-NOTIF-055 — View Notification Preferences

**Priority:** Should Have

The system should allow users to view their available notification preferences.

### FR-NOTIF-056 — Update Notification Preferences

**Priority:** Should Have

The system should allow users to update supported notification preferences.

### FR-NOTIF-057 — Separate Channel Preferences

**Priority:** Could Have

The system may support preferences for individual channels.

Potential preferences:

- Push notifications.
- Email notifications.
- In-app notifications.
- Optional promotional messages.

### FR-NOTIF-058 — Respect Mandatory Notifications

**Priority:** Must Have

The system shall distinguish essential service communications from optional promotional notifications.

Preferences must not silently suppress security-critical or legally required communications.

### FR-NOTIF-059 — Preserve Preference Changes

**Priority:** Must Have

The system shall persist preference changes and apply them to subsequent notification processing.

### FR-NOTIF-060 — Handle Unavailable Channels

**Priority:** Must Have

The system shall handle unavailable or disabled channels without treating the entire notification operation as successful delivery.

## 13. Notification Delivery and Reliability

### FR-NOTIF-061 — Track Channel Delivery Status

**Priority:** Must Have

The system shall track delivery status separately for each notification channel where delivery tracking is supported.

### FR-NOTIF-062 — Record Delivery Attempts

**Priority:** Must Have

The system shall record relevant delivery attempts.

Potential fields include:

- Notification identifier.
- Channel.
- Attempt timestamp.
- Attempt number.
- Result.
- Provider reference.
- Failure category.

### FR-NOTIF-063 — Retry Temporary Failures

**Priority:** Must Have

The system shall support bounded retries for retryable delivery failures.

### FR-NOTIF-064 — Avoid Retrying Permanent Failures

**Priority:** Must Have

The system shall identify permanent delivery failures where possible and avoid unnecessary retries.

### FR-NOTIF-065 — Use Idempotent Delivery Processing

**Priority:** Must Have

Notification processing shall avoid duplicate business notifications when background tasks are retried.

### FR-NOTIF-066 — Process Notifications Asynchronously

**Priority:** Should Have

The system should process external notification delivery asynchronously where appropriate.

The queue and worker technology has not been selected.

### FR-NOTIF-067 — Preserve Notification Events During Outages

**Priority:** Must Have

Temporary external provider outages shall not cause notification events to be silently lost.

The system should retain enough information to retry or investigate failed delivery.

### FR-NOTIF-068 — Handle Provider Rate Limits

**Priority:** Must Have

The system shall respect external provider rate limits and applicable retry instructions.

### FR-NOTIF-069 — Support Controlled Recovery

**Priority:** Should Have

Authorized operators should be able to investigate and recover failed notification deliveries through controlled procedures.

### FR-NOTIF-070 — Separate Notification Processing from Booking Transactions

**Priority:** Must Have

External notification delivery shall not be required to complete the core booking database transaction.

A durable event or outbox-based approach may be used where appropriate.

## 14. Notification Security and Privacy

### FR-NOTIF-071 — Authenticate Notification Access

**Priority:** Must Have

Authenticated users shall be required to access private notification records.

### FR-NOTIF-072 — Enforce Notification Ownership

**Priority:** Must Have

Users shall only view or modify notification records belonging to them.

### FR-NOTIF-073 — Protect Notification Content

**Priority:** Must Have

Notification content shall not unnecessarily expose sensitive information.

### FR-NOTIF-074 — Protect Device Tokens

**Priority:** Must Have

Device tokens shall be handled as sensitive registration data.

Access shall be restricted to authorized backend processes.

### FR-NOTIF-075 — Protect External Credentials

**Priority:** Must Have

Email and Firebase credentials shall be stored in approved secret-management systems.

Credentials must not be committed to source control or embedded in client applications.

### FR-NOTIF-076 — Validate Notification Deep Links

**Priority:** Must Have

Notification navigation targets shall be validated.

A notification link must not bypass application authentication or authorization.

### FR-NOTIF-077 — Audit Notification Administration

**Priority:** Should Have

Sensitive administrative notification operations should be auditable.

## 15. Notification User Experience

### FR-NOTIF-078 — Display Notification Badge

**Priority:** Should Have

The application should display an unread notification indicator where supported.

### FR-NOTIF-079 — Display Notification Timestamp

**Priority:** Must Have

The application shall display notification timestamps in a clear local time format.

### FR-NOTIF-080 — Display Notification Type

**Priority:** Should Have

The application should distinguish notification categories using understandable labels or visual indicators.

### FR-NOTIF-081 — Provide Clear Delivery Feedback

**Priority:** Should Have

Where delivery information is available, the system should present accurate delivery feedback.

The application must not claim delivery or reading without supporting evidence.

### FR-NOTIF-082 — Support Accessible Notification Interfaces

**Priority:** Should Have

Notification interfaces should support readable text, accessible controls, and appropriate screen-reader labels.

## 16. Notification Requirement Dependencies

| Dependency | Affected requirements |
|---|---|
| Booking lifecycle | FR-NOTIF-007 to FR-NOTIF-021 |
| Notification data model | FR-NOTIF-001 to FR-NOTIF-006 |
| In-app notification interface | FR-NOTIF-022 to FR-NOTIF-030 |
| FCM integration | FR-NOTIF-031 to FR-NOTIF-043 |
| Email provider | FR-NOTIF-044 to FR-NOTIF-049 |
| WhatsApp click-to-chat | FR-NOTIF-050 to FR-NOTIF-054 |
| User preferences | FR-NOTIF-055 to FR-NOTIF-060 |
| Background processing | FR-NOTIF-061 to FR-NOTIF-070 |
| Security and privacy | FR-NOTIF-071 to FR-NOTIF-077 |
| Frontend and mobile UX | FR-NOTIF-078 to FR-NOTIF-082 |

## 17. Notification Requirement Verification

Notification requirements should be verified through:

- Backend unit tests.
- Notification service tests.
- Booking event integration tests.
- API tests.
- FCM integration tests.
- Email provider sandbox tests when selected.
- WhatsApp URL generation tests.
- Device registration tests.
- Notification preference tests.
- Retry and idempotency tests.
- Angular notification interface tests.
- Flutter notification integration tests.
- Security and privacy tests.
- Monitoring and failure-recovery tests.

Important scenarios include:

1. Booking creation triggers the correct notification event.
2. Booking confirmation notifies the appropriate recipients.
3. Cancellation triggers relevant notifications.
4. Rescheduling updates reminder scheduling.
5. Cancelled appointments do not receive ordinary reminders.
6. Duplicate event processing does not create duplicate notifications.
7. Users cannot access another user's notification records.
8. A recipient can mark a notification as read.
9. Device tokens are registered to the correct user.
10. Invalid FCM tokens are handled appropriately.
11. Push payloads do not expose sensitive customer data.
12. Email delivery failure does not invalidate booking creation.
13. WhatsApp links use valid international phone number formatting.
14. Click-to-chat does not falsely report successful message delivery.
15. Notification retries respect configured limits.
16. External provider outages do not silently discard pending notification events.

## 18. Open Decisions

The following notification decisions require approval:

| Decision | Consideration |
|---|---|
| Email provider | Provider selection and configuration |
| Push rollout | Initial release and supported platforms |
| Reminder timing | Notification intervals before appointments |
| Notification channels | Which events use which channels |
| Notification preferences | User-controlled channel settings |
| Mandatory notifications | Which communications cannot be disabled |
| Staff notifications | Supported staff access model |
| Notification retention | In-app and delivery record retention |
| Retry policy | Maximum attempts and backoff |
| Queue technology | Worker and task scheduling implementation |
| Template management | Code-managed or administrative templates |
| Localization | Supported languages |
| Marketing notifications | Consent and opt-out rules |
| Automated WhatsApp | Whether a future Business Platform integration is needed |
| SMS | Whether SMS is required |
| Delivery reporting | Provider callbacks and delivery evidence |

## 19. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/customer-requirements.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/booking-requirements.md`
- `technical/domain/notifications-domain.md`
- `technical/domain/booking-lifecycle.md`
- `technical/integrations/integration-architecture.md`
- `technical/integrations/push-notifications-integration.md`
- `technical/integrations/email-integration.md`
- `technical/integrations/whatsapp-integration.md`
- `technical/integrations/retry-and-failure-handling.md`
- `technical/api/notification-endpoints.md`
- `technical/backend/notifications-system.md`
- `technical/mobile/notifications.md`
- `technical/monitoring/external-integration-monitoring.md`
- `technical/security/data-protection-and-privacy.md`

## 20. Maintenance

Notification requirements should be reviewed when:

- New notification channels are introduced.
- Booking lifecycle events change.
- Reminder policies change.
- Provider integrations change.
- User preference capabilities expand.
- Staff notification access changes.
- Privacy or security requirements change.
- Notification delivery architecture changes.

Approved changes should be reflected in domain documentation, integration specifications, API contracts, backend implementation, frontend workflows, mobile workflows, and automated tests.

## 21. Baseline Principle

Pellora notifications must communicate accurate and relevant information to authorized recipients.

The notification system must follow these principles:

1. Business events determine notification content.
2. Recipients must be resolved and authorized.
3. Notification records and delivery records remain distinct.
4. Read state is independent of delivery state.
5. External delivery failures must not invalidate committed bookings.
6. Retries must be bounded and safe.
7. Sensitive information must not be unnecessarily exposed.
8. The system must distinguish provider acceptance from confirmed delivery.
9. WhatsApp click-to-chat must preserve user control.

The backend remains authoritative for notification event generation, recipient eligibility, and notification access permissions.