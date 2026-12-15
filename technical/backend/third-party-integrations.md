# Third-Party Integrations

## 1. Overview

Pellora may integrate with external services to provide communication, storage, location, payment, and monitoring capabilities.

The Django REST backend is responsible for managing these integrations securely.

Third-party integrations should be modular so providers can be replaced without changing core business logic.

### Integration Objectives

- Send booking notifications.
- Support customer communication.
- Provide location-related functionality.
- Process payments in future releases.
- Store uploaded media.
- Monitor application health.
- Support reliable background processing.

---

## 2. Integration Architecture

```mermaid id="g7u1pn"
flowchart TD
    A["Angular / Flutter"] --> B["Django REST API"]

    B --> C["Integration Services"]

    C --> D["Email Provider"]
    C --> E["Push Notification Provider"]
    C --> F["WhatsApp"]
    C --> G["Maps Provider"]
    C --> H["Payment Gateway"]
    C --> I["Cloud Storage"]

    B --> J["PostgreSQL"]

    C --> K["Background Tasks"]
    K --> D
    K --> E
    K --> F
```

### Architecture Principles

- Keep integrations outside core business logic.
- Use service interfaces.
- Store credentials securely.
- Handle provider failures.
- Use timeouts and retries.
- Log integration events safely.
- Avoid unnecessary dependencies.
- Support replacing providers.

---

## 3. Integration Categories

| Category | Purpose | Priority |
|---|---|---|
| Email | Booking confirmations and reminders | High |
| Push notifications | Mobile notifications | Medium |
| WhatsApp | Customer communication | Medium |
| Maps and location | Address and location support | Future |
| Payment gateway | Online payments | Future |
| Cloud storage | Image and media storage | Medium |
| Monitoring | Application error reporting | High |
| Redis / Celery | Background processing | As required |

---

## 4. Integration Directory Structure

Recommended backend structure:

```text
pellora-back/
└── integrations/
    ├── __init__.py
    ├── email/
    │   ├── __init__.py
    │   └── service.py
    ├── push/
    │   ├── __init__.py
    │   └── service.py
    ├── whatsapp/
    │   ├── __init__.py
    │   └── service.py
    ├── maps/
    │   ├── __init__.py
    │   └── service.py
    ├── payments/
    │   ├── __init__.py
    │   └── service.py
    └── storage/
        ├── __init__.py
        └── service.py
```

Each integration should expose a clear interface to the rest of the application.

Only create provider modules when the corresponding integration is implemented.

---

## 5. Email Integration

Email is required for important customer and provider communications.

### Use Cases

- Account verification.
- Password reset.
- Booking confirmation.
- Booking cancellation.
- Booking reminders.
- Provider notifications.
- Administrative notifications.

### Architecture

```text
Booking Service
      |
      v
Notification Service
      |
      v
Email Integration
      |
      v
Email Provider
```

### Implementation

Use Django's email framework with a configured SMTP provider or transactional email service.

Example:

```python
from django.core.mail import send_mail


def send_booking_confirmation(
    recipient,
    subject,
    message,
):
    return send_mail(
        subject=subject,
        message=message,
        from_email=None,
        recipient_list=[recipient],
        fail_silently=False,
    )
```

For production, configure the sender address and email backend through environment variables.

### Guidelines

- Use HTML and plain-text templates.
- Avoid sending emails directly inside long-running API requests.
- Track delivery attempts.
- Retry temporary failures.
- Avoid duplicate messages.
- Do not log sensitive email content unnecessarily.

---

## 6. Push Notification Integration

Push notifications may be introduced for Flutter mobile applications.

A provider such as Firebase Cloud Messaging (FCM) can be evaluated.

### Use Cases

- Booking confirmation.
- Booking cancellation.
- Booking reminders.
- Provider booking requests.
- Booking status updates.

### Architecture

```text
Booking Event
     |
     v
Notification Service
     |
     v
Push Integration
     |
     v
Push Provider
     |
     v
Flutter Application
```

### Requirements

- Register device tokens.
- Associate tokens with authenticated users.
- Support multiple devices.
- Remove invalid tokens.
- Respect notification preferences.
- Handle provider failures.
- Avoid including sensitive information in notification payloads.

Push notification delivery should not be treated as guaranteed.

The mobile application should retrieve authoritative booking information from the backend.

---

## 7. WhatsApp Integration

WhatsApp may be used for customer communication.

Two approaches should be distinguished:

### 7.1 WhatsApp Click-to-Chat

Initial implementation may use WhatsApp click-to-chat links.

This allows users to open WhatsApp and communicate with a provider.

The user initiates the conversation.

This approach does not require a full WhatsApp Business API integration.

### 7.2 WhatsApp Business Platform

A later release may integrate the official WhatsApp Business Platform or an authorized provider.

Potential use cases:

- Booking confirmations.
- Booking reminders.
- Cancellation notifications.
- Provider communication.

### Requirements

- Obtain required customer consent.
- Follow applicable messaging policies.
- Use approved templates where required.
- Handle delivery status callbacks.
- Protect access tokens.
- Respect opt-out preferences.

WhatsApp messaging must be optional and must not replace the core booking system.

---

## 8. Maps and Location Integration

Location features may be introduced in a future phase.

Potential providers include Google Maps Platform or other suitable mapping services.

### Use Cases

- Business location display.
- Address search.
- Distance calculation.
- Customer location selection.
- Provider location discovery.

### Location Types in Pellora

| Location Type | Description |
|---|---|
| `at_provider` | Customer visits provider location |
| `at_customer_home` | Provider visits customer's home |
| `at_event_venue` | Service takes place at an event venue |

### Guidelines

- Validate addresses on the backend where required.
- Do not expose private customer addresses publicly.
- Restrict mapping API keys.
- Apply provider usage limits.
- Avoid unnecessary location tracking.
- Request location permissions only when needed.

---

## 9. Payment Gateway Integration

Online payments are planned for a future phase.

A payment gateway should be selected based on:

- Supported payment methods.
- Geographic availability.
- Transaction fees.
- Refund support.
- Webhook reliability.
- Security requirements.
- Developer documentation.

Potential providers may include Razorpay or Stripe, subject to business and geographic requirements.

### Payment Architecture

```text
Customer
   |
   v
Pellora Backend
   |
   v
Payment Service
   |
   v
Payment Gateway
   |
   v
Verified Webhook
   |
   v
Payment Record Update
```

### Payment Requirements

- Create payment orders on the backend.
- Verify payment signatures.
- Validate transaction amounts.
- Process trusted webhooks.
- Use idempotency.
- Record payment status changes.
- Support refunds where applicable.
- Prevent duplicate payment processing.

Never trust a payment success response received only from the frontend.

Pellora should not store raw card details or CVV values.

---

## 10. Cloud Storage Integration

Cloud storage may be used for production media.

Potential storage providers include:

- Amazon S3.
- Cloudflare R2.
- Other S3-compatible storage providers.

### Use Cases

- Business logos.
- Staff profile images.
- Service images.
- Other supported uploads.

### Requirements

- Restrict file types.
- Restrict file sizes.
- Generate safe filenames.
- Use private storage for private files.
- Use controlled access URLs.
- Configure backup and retention policies.
- Avoid embedding storage credentials in client applications.

Use Django's storage abstraction where practical to keep the provider replaceable.

---

## 11. Background Processing Integration

Some integrations should run asynchronously.

Celery and Redis may be introduced for this purpose.

### Potential Tasks

- Email delivery.
- Push notifications.
- WhatsApp notifications.
- Booking reminders.
- Retry processing.
- Image processing.

### Guidelines

- Keep critical database operations transactional.
- Make background tasks idempotent where possible.
- Use bounded retries.
- Track task failures.
- Monitor queue length.
- Avoid duplicate notifications.

A notification provider failure must not reverse a successfully created booking.

---

## 12. Integration Configuration

External credentials should be stored in environment variables or a secure secrets manager.

Example:

```env
# Email
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=

# Push notifications
FCM_PROJECT_ID=
FCM_CREDENTIALS_PATH=

# WhatsApp
WHATSAPP_API_TOKEN=
WHATSAPP_PHONE_NUMBER_ID=

# Maps
MAPS_API_KEY=

# Payment
PAYMENT_PROVIDER=
PAYMENT_PUBLIC_KEY=
PAYMENT_SECRET_KEY=
PAYMENT_WEBHOOK_SECRET=

# Storage
AWS_STORAGE_BUCKET_NAME=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
```

These are examples of possible configuration variables. Add only the variables required by implemented integrations.

Never commit actual credentials.

---

## 13. Error Handling and Reliability

Every integration should define its failure behavior.

| Failure | Expected Behavior |
|---|---|
| Email provider unavailable | Queue retry |
| Push token invalid | Remove or deactivate token |
| WhatsApp delivery failure | Record failure |
| Maps provider unavailable | Show fallback location information |
| Payment webhook invalid | Reject request |
| Storage unavailable | Return controlled upload error |
| Redis unavailable | Follow defined fallback or degraded-mode policy |

### Reliability Guidelines

- Configure request timeouts.
- Retry temporary failures.
- Avoid retrying permanent failures indefinitely.
- Record provider responses safely.
- Monitor integration health.
- Use idempotency for critical operations.

---

## 14. Webhook Security

External providers may send webhook requests to Pellora.

Webhook endpoints must:

- Verify provider signatures.
- Validate request payloads.
- Reject invalid signatures.
- Prevent replay or duplicate processing where supported.
- Use idempotent event handling.
- Record processing results.
- Avoid trusting unverified event data.

Webhook endpoints should use HTTPS.

---

## 15. Integration Testing

Each integration should have independent tests.

### Email

- Successful email submission.
- Provider failure.
- Retry behavior.
- Invalid recipient handling.

### Push

- Valid device token.
- Invalid device token.
- Multiple devices.
- Provider failure.

### WhatsApp

- Consent validation.
- Message submission.
- Delivery failure.
- Opt-out handling.

### Payments

- Order creation.
- Signature verification.
- Invalid webhook.
- Duplicate webhook.
- Refund handling.

### Storage

- Valid upload.
- Invalid file type.
- File size restriction.
- Storage provider failure.

Use mocks or provider sandbox environments during automated testing.

---

## 16. Integration Roadmap

| Phase | Integration | Priority |
|---|---|---|
| MVP | Email | Required |
| MVP | WhatsApp click-to-chat | Optional |
| MVP | Basic media storage | Required |
| Initial mobile release | Push notifications | High |
| Future | WhatsApp Business Platform | Medium |
| Future | Maps and geolocation | Medium |
| Future | Online payments | High |
| Future | Advanced analytics | Medium |

The exact integration schedule should follow product priorities and business requirements.

---

## 17. Implementation Checklist

- [ ] Create integration architecture.
- [ ] Implement email service.
- [ ] Configure email templates.
- [ ] Implement notification integration interfaces.
- [ ] Evaluate push notification provider.
- [ ] Implement WhatsApp click-to-chat where required.
- [ ] Evaluate cloud storage.
- [ ] Document payment integration requirements.
- [ ] Secure external credentials.
- [ ] Implement webhook verification where applicable.
- [ ] Add retries and failure tracking.
- [ ] Add integration tests.
- [ ] Configure monitoring.

---

## 18. Final Guidelines

- Keep third-party integrations modular.
- Keep business logic independent of providers.
- Store credentials securely.
- Use background processing for suitable operations.
- Verify webhooks.
- Handle provider failures gracefully.
- Respect customer consent and preferences.
- Monitor integration reliability.
- Introduce integrations according to the product roadmap.