# Mobile Application Security

## 1. Purpose

This document defines the security requirements and best practices for the Pellora Flutter mobile application.

The objective is to protect:

- Customer accounts.
- Authentication credentials.
- Personal information.
- Booking information.
- Provider information.
- API communication.
- Local application data.
- Push notification data.

Security must be considered throughout application development, testing, deployment, and maintenance.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

---

## 2. Security Principles

Pellora follows these security principles:

1. Never trust client-side validation alone.
2. Use HTTPS for production communication.
3. Store sensitive information securely.
4. Apply authentication to protected operations.
5. Enforce authorization on the backend.
6. Minimize sensitive information stored locally.
7. Avoid exposing secrets in application binaries.
8. Validate API responses and requests.
9. Keep dependencies updated.
10. Follow Android and iOS security recommendations.

The backend is the authoritative security boundary for business operations.

---

## 3. Security Architecture

```mermaid
flowchart TD
    A["Flutter Mobile Application"] --> B["Secure Authentication"]
    B --> C["HTTPS Communication"]
    C --> D["Django REST API"]

    D --> E["Authentication"]
    D --> F["Authorization"]
    D --> G["Input Validation"]

    E --> H["Protected Backend Resources"]
    F --> H
    G --> H

    H --> I["PostgreSQL Database"]

    A --> J["Secure Local Storage"]
    A --> K["Application Permissions"]
    A --> L["Safe Error Handling"]
```

---

## 4. Authentication Security

Pellora uses JWT-based authentication through Django REST Framework and Simple JWT.

The mobile application must follow the authentication contract implemented by the backend.

### Requirements

- Authenticate users through the backend.
- Use access tokens for protected API requests.
- Use refresh tokens according to backend configuration.
- Handle expired or invalid tokens.
- Clear local authentication state during logout.
- Prevent unauthorized access to protected screens.
- Avoid logging authentication credentials.

### Authentication Lifecycle

```mermaid
flowchart TD
    A["Customer Login"] --> B["Backend Authentication"]
    B --> C["Receive Tokens"]
    C --> D["Secure Token Storage"]
    D --> E["Authenticated API Requests"]

    E --> F{"Access Token Valid?"}
    F -->|Yes| G["Continue Request"]
    F -->|No| H["Refresh When Supported"]

    H --> I{"Refresh Successful?"}
    I -->|Yes| E
    I -->|No| J["Clear Session"]
```

The application must not assume a particular refresh-token rotation or revocation behavior unless the backend contract explicitly supports it.

---

## 5. Secure Token Storage

Authentication tokens must never be stored in ordinary application preferences.

Use Flutter Secure Storage.

Recommended package:

`flutter_secure_storage`

Example:

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class TokenStorage {
  final FlutterSecureStorage _storage =
      const FlutterSecureStorage();

  Future<void> saveAccessToken(String token) async {
    await _storage.write(
      key: 'access_token',
      value: token,
    );
  }

  Future<String?> getAccessToken() {
    return _storage.read(
      key: 'access_token',
    );
  }

  Future<void> clearTokens() async {
    await _storage.delete(
      key: 'access_token',
    );

    await _storage.delete(
      key: 'refresh_token',
    );
  }
}
```

Additional requirements:

- Use platform-supported secure storage mechanisms.
- Avoid exposing tokens through application logs.
- Clear credentials during logout.
- Handle secure storage failures safely.
- Review backup and device migration behavior.
- Do not store tokens in screenshots or diagnostic reports.

The exact storage configuration should be reviewed for both Android and iOS.

---

## 6. API Communication Security

All production API communication must use HTTPS.

Example:

```text
https://api.pellora.example/api/v1/
```

Requirements:

- Never transmit authentication tokens over unencrypted HTTP.
- Use valid TLS certificates.
- Validate server certificates through the platform's normal TLS verification.
- Avoid disabling certificate validation.
- Configure appropriate connection and receive timeouts.
- Avoid exposing sensitive request information in logs.

### Authorization Header

Example:

```http
Authorization: Bearer <access_token>
```

The access token must be attached only to requests requiring authentication and sent only to trusted API hosts.

Do not forward authentication headers to arbitrary external URLs.

---

## 7. Environment Security

Pellora supports development, staging, and production environments.

| Environment | Security Requirements |
|---|---|
| Development | Local testing configuration |
| Staging | Protected test environment |
| Production | HTTPS and production credentials |

Rules:

1. Keep environment configurations separate.
2. Never commit private credentials.
3. Never use production credentials in development.
4. Restrict staging access.
5. Validate production API configuration before release.
6. Do not rely on client-side environment variables to protect secrets.

Important:

Dart defines and compiled application configuration are accessible to users who inspect the application.

They must not contain private API keys, database credentials, signing passwords, or other secrets.

---

## 8. Input Validation

Validate user input before submitting requests.

Examples:

- Email format.
- Phone number format.
- Required fields.
- Text length.
- Booking date.
- Booking time selection.
- Address information.

However, client-side validation is not a security boundary.

The backend must independently validate all incoming data.

Never trust values supplied by the mobile application for:

- Service prices.
- Provider permissions.
- Booking ownership.
- Booking status.
- Availability.
- Discounts.
- Payment amounts.
- Administrative privileges.

The backend must calculate or verify these values.

---

## 9. Authorization Security

The mobile application must not make authorization decisions independently.

The backend must verify that the authenticated user has permission to access or modify a resource.

Examples:

| Operation | Backend Requirement |
|---|---|
| View own profile | Authenticated customer |
| Update own profile | Profile ownership |
| View own bookings | Booking ownership |
| Cancel booking | Ownership and cancellation rules |
| View provider dashboard data | Provider authorization |
| Manage provider services | Provider permissions |
| Administrative operations | Administrative permissions |

Never rely on hidden buttons or disabled UI controls as authorization protection.

---

## 10. Booking Security

Booking operations require special security attention.

The mobile application must:

- Submit booking requests through authenticated APIs.
- Avoid trusting client-calculated prices.
- Avoid trusting cached availability.
- Prevent accidental duplicate submissions.
- Display backend booking status.
- Verify booking ownership before displaying sensitive details.
- Handle booking conflicts safely.

The backend must validate:

- Customer identity.
- Provider eligibility.
- Service availability.
- Staff availability.
- Booking location.
- Service duration.
- Pricing.
- Booking ownership.
- Allowed status transitions.

The backend remains responsible for preventing overlapping bookings.

---

## 11. Local Data Security

Store only the information necessary for application functionality.

| Data | Storage Recommendation |
|---|---|
| Access token | Flutter Secure Storage |
| Refresh token | Flutter Secure Storage |
| Theme preference | SharedPreferences |
| Language preference | SharedPreferences |
| Temporary UI state | In-memory state |
| Cached public services | Appropriate local cache |
| Sensitive customer information | Minimize local persistence |

### Logout Cleanup

When a customer logs out:

1. Clear authentication tokens.
2. Clear authenticated user state.
3. Remove user-specific cached information.
4. Clear sensitive temporary data.
5. Reset navigation to the unauthenticated area.

Do not allow one customer's cached information to appear in another customer's session.

Refer to:

`technical/mobile/local-storage-and-caching.md`

---

## 12. Application Permissions

Request only permissions required for actual application functionality.

Possible permissions include:

| Permission | Purpose |
|---|---|
| Notifications | Booking reminders and updates |
| Location | Location-based functionality, if introduced |
| Camera | Profile or service image capture, if introduced |
| Photo Library | Selecting profile or other images |

### Permission Best Practices

- Explain why permission is needed.
- Request permission at the relevant point in the workflow.
- Avoid requesting unnecessary permissions at startup.
- Handle denied permissions gracefully.
- Support restricted or permanently denied permissions.
- Do not assume permission is always granted.

The application should remain usable when optional permissions are denied.

---

## 13. Push Notification Security

Pellora may use Firebase Cloud Messaging.

Security requirements:

- Treat notification payloads as untrusted input.
- Do not include authentication tokens in notifications.
- Avoid exposing sensitive customer information.
- Validate notification identifiers.
- Fetch protected booking details from the backend after navigation.
- Handle invalid or unexpected payloads safely.
- Associate device tokens with authenticated accounts through the backend.
- Remove or invalidate device registration according to the backend contract during logout.

A notification must never be treated as proof that a user is authorized to access a booking.

---

## 14. Sensitive Information and Logging

Never log:

- Passwords.
- Access tokens.
- Refresh tokens.
- Private API credentials.
- Full payment information.
- Sensitive personal information.
- Confidential booking details.

Production logging should use safe diagnostic information.

Example:

```dart
logger.error(
  'Booking request failed',
  error: sanitizedError,
);
```

Avoid printing complete request headers or sensitive response bodies.

Error messages displayed to customers should not expose internal implementation details.

---

## 15. Application Integrity

The application should follow secure release practices.

Recommended protections:

- Use signed production builds.
- Protect Android signing keys.
- Protect iOS certificates and provisioning profiles.
- Avoid including debugging tools in production.
- Review third-party dependencies.
- Keep Flutter and Dart updated.
- Review application permissions.
- Protect CI/CD secrets.
- Restrict production release access.

Obfuscation may make reverse engineering more difficult, but it does not make client-side secrets safe.

---

## 16. Network Security

Network communication must follow platform security standards.

Recommended practices:

- Use HTTPS.
- Keep TLS certificate verification enabled.
- Avoid accepting invalid certificates.
- Avoid unnecessary cleartext traffic.
- Use secure WebView configuration if WebViews are introduced.
- Validate external navigation destinations.
- Restrict authentication credentials to trusted API hosts.

Certificate pinning should only be introduced after evaluating certificate rotation, backup pins, operational recovery, and failure scenarios.

Incorrect certificate pinning can prevent legitimate users from accessing the application.

---

## 17. Third-Party Dependency Security

The application may depend on:

- Flutter packages.
- Firebase SDKs.
- Networking libraries.
- Image libraries.
- Authentication libraries.
- State management packages.

Dependency security practices:

1. Use trusted package publishers.
2. Review package maintenance.
3. Avoid unnecessary dependencies.
4. Update vulnerable dependencies.
5. Review package permissions.
6. Commit the dependency lockfile.
7. Test updates before production.
8. Monitor security advisories.

Useful commands:

```bash
flutter pub get
flutter pub outdated
flutter analyze
```

Review dependency changes before accepting updates.

---

## 18. Account and Session Security

The application should protect authenticated sessions.

Requirements:

- Clear sessions after confirmed logout.
- Handle invalid refresh credentials.
- Prevent protected screens from being displayed after logout.
- Handle account deletion or deactivation responses.
- Avoid retaining sensitive user information in navigation state.
- Prevent accidental token exposure through application sharing or screenshots.

If account deletion is introduced, the mobile application must follow the backend's account deletion workflow and applicable store requirements.

---

## 19. Security Testing

Security testing should cover authentication, authorization, storage, and API behavior.

### Authentication

- [ ] Invalid credentials are rejected.
- [ ] Expired tokens are handled.
- [ ] Invalid refresh tokens are handled.
- [ ] Logout clears local authentication state.
- [ ] Protected screens require authentication.

### Authorization

- [ ] Customers cannot access another customer's bookings.
- [ ] Customers cannot modify provider-only resources.
- [ ] Unauthorized operations are rejected by the backend.
- [ ] Hidden UI elements are not treated as authorization.

### Storage

- [ ] Tokens use secure storage.
- [ ] Sensitive data is not stored in ordinary preferences.
- [ ] User-specific caches are cleared on logout.
- [ ] Storage failures are handled safely.

### Network

- [ ] Production uses HTTPS.
- [ ] Invalid certificates are rejected.
- [ ] Tokens are not sent to untrusted hosts.
- [ ] Sensitive information is not logged.

### Booking

- [ ] Prices are validated by the backend.
- [ ] Availability is validated by the backend.
- [ ] Duplicate submissions are handled safely.
- [ ] Booking ownership is verified.
- [ ] Unauthorized status changes are rejected.

### Notifications

- [ ] Payloads are validated.
- [ ] Sensitive information is not exposed.
- [ ] Protected booking details require authentication.

---

## 20. Security Incident Response

If a security issue is discovered:

1. Identify the affected functionality.
2. Assess potential exposure.
3. Determine whether backend or mobile changes are required.
4. Revoke or rotate compromised credentials where applicable.
5. Disable affected functionality if necessary.
6. Prepare a security fix.
7. Test the fix.
8. Release the corrected application.
9. Monitor for further issues.
10. Document the incident and corrective actions.

If an API credential or signing key is exposed, replacing the affected credential is more important than simply removing it from source code.

Security incidents involving customer information must follow applicable legal and organizational notification requirements.

---

## 21. Security Best Practices

1. Use secure token storage.
2. Use HTTPS for production APIs.
3. Keep backend authorization authoritative.
4. Never trust client-side prices or availability.
5. Minimize local sensitive data.
6. Protect authentication credentials.
7. Validate notification payloads.
8. Avoid sensitive logging.
9. Keep dependencies updated.
10. Secure signing credentials.
11. Review permissions regularly.
12. Test security-sensitive workflows before release.

---

## 22. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/environment-configuration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/notifications.md`
- `technical/mobile/local-storage-and-caching.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/testing-strategy.md`
- `technical/mobile/build-and-release.md`
- `technical/backend/security.md`
- `technical/backend/authentication-and-authorization.md`