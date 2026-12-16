# WhatsApp Integration

## 1. Purpose

This document defines the architecture, implementation approach, and operational requirements for WhatsApp-related functionality in Pellora.

The initial WhatsApp integration will use **WhatsApp click-to-chat**.

Click-to-chat allows customers and providers to open a WhatsApp conversation using a predefined phone number and optional message text.

The initial implementation does not require Pellora to send or receive automated WhatsApp messages through the WhatsApp Business Platform API.

Potential use cases include:

- Customers contacting providers.
- Providers sharing contact information.
- Customers asking service-related questions.
- Customers coordinating appointment details.
- Support contact through WhatsApp.

Automated WhatsApp messaging may be evaluated separately in a future phase.

## 2. Scope

This document covers:

- WhatsApp click-to-chat functionality.
- Phone number management.
- Message generation.
- Frontend and mobile integration.
- Backend validation.
- Privacy and security.
- User experience.
- Testing.
- Future integration considerations.

It does not define a fully automated WhatsApp messaging system.

## 3. Integration approach

Pellora will initially use WhatsApp's click-to-chat capability.

The application creates a WhatsApp URL that opens a conversation with a specified phone number.

General URL format:

```text
https://wa.me/<phone_number>?text=<encoded_message>
```

The phone number must use international format without spaces, brackets, or the leading plus sign.

Example:

```text
https://wa.me/919876543210?text=Hello%2C%20I%20would%20like%20to%20know%20more%20about%20your%20service.
```

The example number is illustrative and must not be used as an actual provider contact.

The user must review and send the message through WhatsApp.

Pellora does not directly send the message using this approach.

## 4. Architectural overview

```mermaid id="j3h9pr"
flowchart TD
    CUSTOMER["Customer"] --> WEB["Angular Frontend"]
    CUSTOMER --> MOBILE["Flutter Mobile App"]

    WEB --> API["Django REST API"]
    MOBILE --> API

    API --> PROVIDER["Provider Profile and Contact Data"]
    API --> MESSAGE["Optional Message Generation"]

    WEB --> URL["WhatsApp Click-to-Chat URL"]
    MOBILE --> URL

    URL --> APP["WhatsApp Application or Web"]
    APP --> CHAT["Conversation with Provider"]
    CHAT --> MANUAL["User Reviews and Sends Message"]
```

The backend provides authorized provider contact information.

The frontend or mobile application opens the WhatsApp conversation.

The message is sent by the user through WhatsApp, not by Pellora.

## 5. Responsibilities

### 5.1 Django backend

The backend is responsible for:

- Managing provider contact information.
- Validating phone number data.
- Applying provider visibility rules.
- Determining whether WhatsApp contact is enabled.
- Returning authorized contact details.
- Applying any booking-related access restrictions.
- Protecting private provider information.

The backend should not expose contact details that the requesting user is not authorized to access.

### 5.2 Angular frontend

The Angular application is responsible for:

- Displaying WhatsApp contact actions.
- Constructing or consuming approved click-to-chat URLs.
- Encoding optional message text.
- Opening WhatsApp through the browser.
- Handling cases where WhatsApp is unavailable.

### 5.3 Flutter mobile application

The Flutter application is responsible for:

- Displaying WhatsApp contact actions.
- Opening WhatsApp when installed.
- Supporting browser-based fallback where appropriate.
- Handling unavailable applications.
- Providing clear user feedback.

### 5.4 WhatsApp

WhatsApp is responsible for:

- Opening the target conversation.
- Displaying the optional prefilled message.
- Allowing the user to review and send the message.

WhatsApp controls message transmission and its own delivery behavior.

## 6. Provider contact information

Provider contact details should be managed through the provider profile model or an appropriate contact-information model.

Suggested fields:

| Field | Description |
|---|---|
| `whatsapp_number` | Provider WhatsApp number |
| `whatsapp_enabled` | Whether WhatsApp contact is available |
| `country_code` | Country calling code, if stored separately |
| `updated_at` | Last update timestamp |

The final data model should avoid storing duplicate or conflicting phone number values.

### Validation requirements

Phone numbers should:

- Use international numbering conventions.
- Include a valid country calling code.
- Exclude formatting characters in the normalized stored value.
- Be validated using an appropriate phone number validation library.
- Be updated only by authorized users.
- Be visible according to provider privacy settings.

Do not assume that every provider's ordinary phone number is also their WhatsApp number.

## 7. Click-to-chat URL generation

The application should generate WhatsApp URLs using validated provider contact information.

Illustrative TypeScript helper:

```typescript
export function buildWhatsAppUrl(
  phoneNumber: string,
  message?: string
): string {
  const normalizedNumber = phoneNumber.replace(/\D/g, '');

  const baseUrl = `https://wa.me/${normalizedNumber}`;

  if (!message) {
    return baseUrl;
  }

  return `${baseUrl}?text=${encodeURIComponent(message)}`;
}
```

Before generating the URL, validate the number using the application's phone number validation rules.

Do not treat simple character removal as sufficient phone number validation.

Illustrative Dart helper:

```dart
String buildWhatsAppUrl(
  String phoneNumber, {
  String? message,
}) {
  final normalizedNumber =
      phoneNumber.replaceAll(RegExp(r'\D'), '');

  final baseUrl = 'https://wa.me/$normalizedNumber';

  if (message == null || message.isEmpty) {
    return baseUrl;
  }

  final encodedMessage = Uri.encodeComponent(message);

  return '$baseUrl?text=$encodedMessage';
}
```

The same normalization and validation rules should be applied across clients.

## 8. Message templates

Pellora may provide optional prefilled messages to reduce typing.

Examples:

### 8.1 General service inquiry

```text
Hello, I found your service on Pellora and would like to know more about it.
```

### 8.2 Booking inquiry

```text
Hello, I am interested in booking a service through Pellora.

Service: [Service Name]
Preferred date: [Date]
Preferred time: [Time]

Could you please share more details?
```

### 8.3 Booking coordination

```text
Hello, I would like to discuss the details of my booking.

Booking reference: [Booking Reference]
Service: [Service Name]

Please let me know when you are available.
```

Templates should avoid including sensitive information.

Booking references and other identifiers should be included only when appropriate and should not expose private data.

## 9. Booking-related contact behavior

WhatsApp contact actions may be displayed in relevant booking contexts.

Examples:

- Customer contacting a provider about a booking.
- Provider contacting a customer where the product policy permits it.
- Customer asking a provider about service details.

The backend must determine whether contact information may be shared.

Contact actions should not bypass booking permissions or reveal information belonging to another user.

The initial implementation should clearly distinguish between:

- Contacting a provider.
- Contacting Pellora support.
- Contacting a customer.

Each use case may require different authorization and privacy rules.

## 10. Angular implementation

The Angular frontend can use a standard external link or a controlled browser navigation action.

Illustrative template:

```html
<a
  [href]="whatsappUrl"
  target="_blank"
  rel="noopener noreferrer"
  aria-label="Contact provider on WhatsApp"
>
  Contact on WhatsApp
</a>
```

Implementation requirements:

- Use validated phone numbers.
- Encode message text.
- Use safe external navigation.
- Provide an accessible link label.
- Avoid constructing links from untrusted arbitrary URLs.
- Handle missing contact information.
- Display the action only when WhatsApp contact is enabled.

## 11. Flutter implementation

The Flutter application can open WhatsApp using an approved URL-launching package.

Example dependency:

```yaml
dependencies:
  url_launcher:
```

Illustrative Dart code:

```dart
import 'package:url_launcher/url_launcher.dart';

Future<bool> openWhatsApp(String url) async {
  final uri = Uri.parse(url);

  if (!await canLaunchUrl(uri)) {
    return false;
  }

  return launchUrl(
    uri,
    mode: LaunchMode.externalApplication,
  );
}
```

The implementation should handle:

- WhatsApp installed.
- WhatsApp unavailable.
- Browser fallback.
- Invalid URLs.
- Launch failures.
- Platform-specific behavior.

The exact launch mode should be tested on supported Android and iOS versions.

## 12. Backend API considerations

The backend may return WhatsApp contact information as part of an authorized provider profile response.

Illustrative response:

```json
{
  "id": "provider-123",
  "display_name": "Example Provider",
  "whatsapp_contact": {
    "enabled": true,
    "phone_number": "919876543210"
  }
}
```

This response is illustrative and not a confirmed API contract.

The backend should:

- Return contact information only when allowed.
- Avoid exposing internal account data.
- Validate provider ownership during updates.
- Apply profile visibility rules.
- Keep API responses consistent.
- Avoid accepting arbitrary WhatsApp URLs from clients.

## 13. Privacy requirements

Phone numbers are personal or business contact information and must be handled appropriately.

Requirements:

- Obtain and record appropriate consent before publishing contact details.
- Allow providers to control WhatsApp contact availability.
- Display contact details only according to visibility rules.
- Avoid exposing numbers in public APIs when disabled.
- Avoid unnecessary storage of generated messages.
- Do not include sensitive customer information in prefilled text.
- Avoid logging complete contact numbers unnecessarily.
- Provide a process for correcting or removing outdated contact details.

The application should clearly explain when a user is leaving Pellora to contact someone through WhatsApp.

## 14. Security requirements

Click-to-chat URLs are external navigation targets.

Security requirements:

- Use the official `https://wa.me/` domain.
- Validate phone numbers before generating links.
- Encode message parameters.
- Do not accept arbitrary external URLs from users.
- Avoid placing authentication tokens in URLs.
- Avoid including passwords or private account information.
- Apply backend authorization before exposing contact details.
- Use safe external navigation in Angular and Flutter.

Prefilled messages must be treated as user-visible content, not as trusted instructions or verified business records.

## 15. Limitations of click-to-chat

The initial integration has important limitations.

| Capability | Click-to-chat support |
|---|---|
| Open WhatsApp conversation | Yes |
| Prefill message text | Yes |
| User manually sends message | Yes |
| Automatically send messages | No |
| Read incoming messages | No |
| Track message delivery | No |
| Receive message status webhooks | No |
| Manage automated message templates | No |
| Programmatically manage conversations | No |

These capabilities require a separate integration with the appropriate WhatsApp Business Platform APIs and associated approvals.

Pellora should not represent click-to-chat as automated WhatsApp messaging.

## 16. Future WhatsApp Business Platform integration

Automated WhatsApp messaging may be considered in a future phase.

A future implementation would require evaluation of:

- WhatsApp Business Platform availability.
- Business account setup.
- Phone number registration.
- Business verification requirements.
- Access tokens and permissions.
- Approved message templates.
- User opt-in requirements.
- Webhook subscriptions.
- Message status events.
- Provider pricing and messaging policies.
- Rate limits and quality controls.

A future automated messaging architecture could look like:

```mermaid id="7v3gcf"
flowchart TD
    APP["Pellora Application Services"] --> EVENT["Notification Event"]
    EVENT --> WORKER["Background Worker"]
    WORKER --> WA["WhatsApp Integration Service"]
    WA --> API["WhatsApp Business Platform API"]
    API --> USER["WhatsApp User"]

    API --> WEBHOOK["WhatsApp Webhooks"]
    WEBHOOK --> VERIFY["Signature Verification"]
    VERIFY --> PROCESS["Webhook Event Processing"]
    PROCESS --> DB["PostgreSQL"]
```

This architecture is a future direction only. It is not part of the initial click-to-chat implementation.

## 17. Testing strategy

### 17.1 Backend tests

Test:

- Phone number validation.
- Provider contact visibility.
- Provider ownership rules.
- WhatsApp enablement.
- API response behavior.
- Unauthorized access.
- Missing contact information.

### 17.2 Angular tests

Test:

- WhatsApp link generation.
- Message encoding.
- Disabled contact actions.
- Invalid phone numbers.
- Safe external link attributes.
- Accessible link labels.

### 17.3 Flutter tests

Test:

- URL generation.
- Message encoding.
- URL launching.
- WhatsApp unavailable behavior.
- Browser fallback.
- Invalid contact information.

### 17.4 Manual testing

Verify on supported devices:

- Android with WhatsApp installed.
- Android without WhatsApp installed.
- iOS with WhatsApp installed.
- iOS without WhatsApp installed.
- Browser-based WhatsApp access.

Confirm that the intended number and prefilled message are displayed before the user sends anything.

## 18. Monitoring and logging

For click-to-chat, Pellora cannot observe whether a message was successfully delivered or read.

It may monitor application-level events such as:

- WhatsApp contact action displayed.
- Contact link selected.
- External application launch attempted.
- External launch failure.

These events should be collected only where justified and consistent with privacy requirements.

Do not claim message delivery based on a user clicking the contact link.

## 19. Development and production behavior

### Development

- Use test provider profiles.
- Use non-sensitive contact numbers.
- Validate URL generation.
- Test message encoding.
- Verify external application launching.

### Staging

- Test with approved test accounts.
- Verify profile visibility rules.
- Test Android and iOS behavior.
- Validate fallback behavior.

### Production

- Show contact details only when enabled.
- Enforce provider privacy settings.
- Use validated international phone numbers.
- Use safe external links.
- Avoid exposing unnecessary booking information.
- Provide clear user-facing contact labels.

## 20. Implementation checklist

### Backend

- [ ] Provider WhatsApp number is supported.
- [ ] Phone number validation is implemented.
- [ ] Provider ownership is enforced.
- [ ] Contact visibility is configurable.
- [ ] API responses expose only authorized contact information.
- [ ] Privacy requirements are documented.

### Angular

- [ ] Click-to-chat URL generation is implemented.
- [ ] Message text is encoded.
- [ ] External links use safe attributes.
- [ ] Missing contact details are handled.
- [ ] Accessible labels are provided.

### Flutter

- [ ] WhatsApp URL generation is implemented.
- [ ] External application launching is supported.
- [ ] Browser fallback is considered.
- [ ] Launch failures are handled.
- [ ] Android and iOS behavior is tested.

### Security and privacy

- [ ] Official WhatsApp URL format is used.
- [ ] Phone numbers are validated.
- [ ] Arbitrary external URLs are rejected.
- [ ] Sensitive information is excluded from messages.
- [ ] Contact visibility follows consent and authorization rules.
- [ ] No authentication credentials are included in URLs.

### Testing and operations

- [ ] Backend validation tests exist.
- [ ] Frontend URL tests exist.
- [ ] Mobile launch tests exist.
- [ ] Device compatibility is verified.
- [ ] User-facing behavior is documented.
- [ ] Limitations of click-to-chat are clearly communicated.

## 21. Related documentation

- [Integrations overview](README.md)
- [Integration architecture](integration-architecture.md)
- [Integration standards](integration-standards.md)
- [Email integration](email-integration.md)
- [Push notifications integration](push-notifications-integration.md)
- [File storage integration](file-storage-integration.md)
- [External API security](external-api-security.md)
- [Integration testing](integration-testing.md)
- [Integration monitoring](integration-monitoring.md)

---

**Document status:** Initial technical specification.

**Important:** The initial WhatsApp implementation uses click-to-chat only. Automated WhatsApp messaging, incoming message processing, delivery tracking, and WhatsApp Business Platform API integration are future capabilities requiring separate evaluation and approval.