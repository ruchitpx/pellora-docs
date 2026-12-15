# Pellora Mobile Security

## 1. Purpose

This document defines security requirements for the Pellora Flutter mobile application.

The mobile application provides customers and, in later development phases, providers and staff members with access to Pellora services.

Because mobile applications run on user-controlled devices, they must be designed to protect authentication credentials, personal information, API communication, and locally stored data.

Mobile security applies to:

- Customer registration and authentication.
- Booking and appointment management.
- Customer profile management.
- Provider and staff functionality.
- API communication.
- Local data storage.
- Push notifications.
- File uploads and downloads.
- Application builds and releases.

The Django backend remains the source of truth for authentication, authorization, booking rules, availability, and business operations.

---

## 2. Security Principles

Pellora mobile security follows these principles.

### 2.1 Never Trust the Client

The Flutter application must not be treated as a trusted security boundary.

The backend must independently validate:

- User identity.
- User permissions.
- Resource ownership.
- Booking availability.
- Booking status transitions.
- Provider access.
- Staff assignments.
- Submitted data.

### 2.2 Least Privilege

The application should request and use only the permissions necessary for its functionality.

### 2.3 Secure Storage

Authentication credentials and sensitive local information must be stored using appropriate platform security mechanisms.

### 2.4 Secure Communication

All production communication with the Pellora backend must use HTTPS.

### 2.5 Defense in Depth

Mobile security should combine:

- Secure authentication.
- Protected local storage.
- Network security.
- Input validation.
- Dependency management.
- Platform security controls.
- Secure application releases.

---

## 3. Mobile Security Architecture

Pellora uses Flutter and Dart for mobile development.

```mermaid
flowchart TB
    A["Android / iOS Device"] --> B["Flutter Application"]
    B --> C["Authentication Layer"]
    B --> D["Feature Modules"]
    B --> E["Secure Storage"]
    B --> F["API Client - Dio"]
    F --> G["HTTPS"]
    G --> H["Django REST API"]
    H --> I["Backend Authentication and Authorization"]
    I --> J["PostgreSQL"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Flutter application | User interface and client-side functionality |
| Authentication layer | Manage login and session state |
| Secure storage | Store sensitive local credentials |
| API client | Communicate with backend securely |
| Django backend | Enforce authentication and authorization |
| PostgreSQL | Maintain persistent application data |

The mobile application must never connect directly to PostgreSQL.

---

## 4. Authentication Security

Pellora uses JWT-based authentication through the Django REST API.

The mobile application must protect access and refresh credentials.

### Requirements

- Authenticate through approved backend endpoints.
- Use HTTPS.
- Avoid storing passwords locally.
- Protect authentication tokens.
- Handle token expiration.
- Support logout.
- Clear sensitive local state when appropriate.
- Avoid logging credentials.

### 4.1 Login

The login workflow should:

1. Collect the user's credentials.
2. Submit them securely to the backend.
3. Receive the authentication response.
4. Store tokens securely.
5. Update authentication state.
6. Navigate to the appropriate application area.

### 4.2 Token Refresh

When an access token expires:

1. Detect the authentication failure.
2. Attempt refresh if supported.
3. Retry the original request safely.
4. Clear credentials if refresh fails.
5. Return the user to authentication.

Avoid infinite refresh loops.

### 4.3 Logout

Logout should:

- Call the backend logout or token-revocation endpoint where supported.
- Remove stored authentication credentials.
- Clear sensitive cached information.
- Reset authentication state.
- Navigate to the public application area.

---

## 5. Secure Local Storage

Mobile applications may need to persist authentication tokens and user preferences.

Sensitive information must not be stored in ordinary unprotected storage.

### 5.1 Recommended Storage

Use:

- `flutter_secure_storage` for sensitive credentials.
- `shared_preferences` for non-sensitive preferences.

### 5.2 Secure Storage Examples

Appropriate uses for secure storage:

- Access tokens.
- Refresh tokens.
- Sensitive session-related values.

Appropriate uses for SharedPreferences:

- Theme preference.
- Language preference.
- Non-sensitive UI settings.
- Onboarding completion state.

### 5.3 Avoid Storing

Do not store unnecessarily:

- Passwords.
- Private API keys.
- Database credentials.
- Django secret keys.
- Administrative credentials.
- Sensitive customer records.

### 5.4 Storage Cleanup

Clear sensitive values when:

- The user logs out.
- Authentication expires and cannot be refreshed.
- The account is removed from the device.
- A security-related reset is required.

---

## 6. Device Security

Pellora should rely on platform security mechanisms provided by Android and iOS.

### Requirements

- Use supported operating system versions.
- Apply secure storage APIs.
- Avoid unnecessary permissions.
- Protect sensitive application state.
- Avoid exposing private information in logs.
- Handle application lifecycle events safely.

### 6.1 Rooted and Jailbroken Devices

Rooted or jailbroken devices may have reduced security protections.

Pellora may introduce device-integrity checks if justified by its threat model.

Such checks should not be treated as complete protection because device compromise detection can be bypassed.

Any enforcement decision should consider legitimate users and accessibility.

### 6.2 Application Backgrounding

When the application moves to the background, consider:

- Hiding sensitive screens from application previews.
- Clearing temporary sensitive UI state.
- Avoiding unnecessary persistence.
- Requiring reauthentication for particularly sensitive operations where appropriate.

---

## 7. Network Security

All production communication must use HTTPS.

### Requirements

- Use valid TLS certificates.
- Reject invalid certificate chains.
- Avoid cleartext HTTP.
- Do not send credentials in URLs.
- Protect authentication headers.
- Avoid logging sensitive request data.
- Use appropriate network timeouts.

### 7.1 Dio Configuration

Illustrative Dio configuration:

```dart
import 'package:dio/dio.dart';

final dio = Dio(
  BaseOptions(
    baseUrl: const String.fromEnvironment('API_BASE_URL'),
    connectTimeout: const Duration(seconds: 15),
    receiveTimeout: const Duration(seconds: 30),
    sendTimeout: const Duration(seconds: 30),
    headers: {
      'Accept': 'application/json',
    },
  ),
);
```

Authentication interceptors should attach credentials securely according to the backend authentication contract.

### 7.2 Certificate Validation

Do not disable TLS certificate validation in production.

Avoid custom certificate callbacks that accept every certificate.

Certificate pinning may be considered for specific threat models, but it introduces certificate rotation and availability considerations. It should only be implemented with a documented maintenance strategy.

---

## 8. API Authorization

The mobile application may display functionality based on the user's role.

However, role-based UI restrictions are not security enforcement.

### Requirements

- Backend verifies the authenticated user.
- Backend checks resource ownership.
- Backend validates provider and staff access.
- Backend validates booking state transitions.
- Backend rejects unauthorized requests.
- Backend does not trust client-supplied role values.

A user must not gain additional privileges by modifying local application state or API requests.

---

## 9. Booking Security

Booking functionality is a critical part of Pellora.

The mobile application must submit booking requests without bypassing backend business rules.

### Requirements

- Validate submitted service identifiers.
- Validate provider identifiers.
- Submit the requested date and time.
- Submit the selected booking location.
- Avoid assuming availability based on cached information.
- Handle booking conflicts returned by the backend.
- Display the authoritative booking status returned by the backend.

### Booking Statuses

Pellora supports:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

The mobile application must not independently assign authoritative booking statuses.

Booking creation does not automatically mean confirmation. The backend determines the appropriate initial status.

### Booking Locations

Pellora supports:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Sensitive location information must be protected during submission, storage, and display.

---

## 10. Input Validation

Client-side validation improves user experience but does not replace backend validation.

Validate:

- Email addresses.
- Phone numbers.
- Required fields.
- Date and time selections.
- Booking location.
- Address fields.
- Uploaded files.
- User-entered text.

### Requirements

- Reject invalid local input where possible.
- Avoid trusting client-generated identifiers.
- Avoid assuming that hidden fields are protected.
- Submit data through approved API contracts.
- Handle backend validation errors safely.

---

## 11. Sensitive Information Protection

Pellora may process sensitive customer and provider information.

Examples:

- Customer contact information.
- Customer home addresses.
- Booking history.
- Provider business information.
- Staff information.
- Private documents.

### Requirements

- Display only information required by the current workflow.
- Avoid unnecessary local persistence.
- Clear sensitive state when appropriate.
- Avoid exposing information in notifications.
- Avoid placing private information in URLs.
- Prevent sensitive information from appearing in logs.

Customer home addresses must only be accessible to authorized booking participants and operational personnel with a legitimate need.

---

## 12. Push Notification Security

Pellora may use Firebase Cloud Messaging for push notifications.

Push notifications should not expose sensitive information.

### Requirements

- Use backend-controlled notification generation.
- Validate notification ownership and recipients.
- Avoid placing authentication credentials in payloads.
- Avoid exposing complete customer addresses.
- Keep notification content minimal.
- Handle notification taps securely.
- Verify authorization again when loading the destination screen.

### Example

A notification may say:

```text
Your booking has been updated.
Open Pellora to view the details.
```

The application should retrieve the actual booking details through an authenticated API request.

### Device Tokens

Push notification tokens should be associated with the appropriate user and device through backend-controlled operations.

Provide a mechanism to unregister tokens when necessary.

---

## 13. File Upload and Download Security

The mobile application may support uploading:

- Profile images.
- Provider images.
- Service images.
- Supporting documents.

### Requirements

- Enforce file size limits.
- Restrict allowed file categories.
- Avoid trusting file extensions alone.
- Use HTTPS.
- Protect private download links.
- Avoid storing unnecessary sensitive files locally.
- Clear temporary files when appropriate.

The backend must independently validate uploaded file content and authorization.

Private documents must not be accessible through unrestricted public URLs.

---

## 14. Application Permissions

Request device permissions only when required.

Possible permissions include:

| Permission | Possible Purpose |
|---|---|
| Camera | Capture profile or business images |
| Photo library | Select images |
| Location | Location-related functionality, if introduced |
| Notifications | Booking reminders and updates |

### Requirements

- Explain why a permission is needed.
- Request it at the appropriate time.
- Avoid requesting unrelated permissions.
- Handle denied permissions gracefully.
- Avoid treating permission grants as permanent.

Pellora should not request location access merely because a booking includes a service address.

Manual address entry may be sufficient for many booking workflows.

---

## 15. Android Security

Android-specific security requirements include:

- Use supported Android SDK versions.
- Avoid cleartext network traffic.
- Protect sensitive activities.
- Use Android Keystore-backed storage through appropriate Flutter plugins.
- Avoid unnecessary exported components.
- Review manifest permissions.
- Keep dependencies updated.
- Protect release signing credentials.

### Android Manifest

Production application configuration should avoid enabling cleartext traffic.

Illustrative configuration:

```xml
<application
    android:usesCleartextTraffic="false">
</application>
```

The final manifest must be reviewed alongside any network security configuration required by the application.

---

## 16. iOS Security

iOS-specific security requirements include:

- Use supported iOS versions.
- Use Keychain-backed secure storage.
- Avoid unnecessary application permissions.
- Configure appropriate App Transport Security settings.
- Protect signing certificates.
- Review privacy permission descriptions.
- Keep dependencies updated.

### App Transport Security

Do not introduce broad exceptions that allow insecure network communication.

Any required exception must have a documented justification and limited scope.

---

## 17. Application Configuration

Mobile configuration must distinguish public values from private secrets.

### Public Configuration

Examples:

- API base URL.
- Public feature flags.
- Non-sensitive application identifiers.

### Private Information

Never embed:

- Database credentials.
- Django secret keys.
- Private backend API keys.
- Cloud administrative credentials.
- Payment provider secret keys.

### Environment Configuration

Pellora may use Dart compile-time configuration.

Example:

```bash
flutter run \
  --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

Example environments:

| Environment | API Base URL |
|---|---|
| Local Android emulator | `http://10.0.2.2:8000/api/v1` |
| Local iOS simulator | `http://localhost:8000/api/v1` |
| Staging | `https://staging-api.example.com/api/v1` |
| Production | `https://api.example.com/api/v1` |

Local HTTP endpoints should only be used in controlled development configurations.

Production must use HTTPS.

The `.example` domains are placeholders and must be replaced with actual deployment domains.

---

## 18. Logging and Diagnostics

Mobile logs must not expose sensitive information.

Avoid logging:

- Passwords.
- Access tokens.
- Refresh tokens.
- API credentials.
- Full customer addresses.
- Private documents.
- Sensitive request or response bodies.

### Requirements

- Disable verbose debug logging in production.
- Redact sensitive fields.
- Avoid logging authentication headers.
- Use appropriate crash reporting controls.
- Review third-party diagnostic services.
- Avoid collecting unnecessary personal information.

Production crash reports should contain enough information to diagnose problems without exposing private user data.

---

## 19. Application Lifecycle and Session Management

Authentication state should be handled safely throughout the application lifecycle.

### Requirements

- Restore sessions through secure stored credentials.
- Validate token expiration.
- Handle backend session invalidation.
- Clear credentials after failed refresh.
- Avoid exposing protected screens during logout.
- Handle network interruptions.
- Avoid repeated unauthorized requests.

For particularly sensitive actions, the backend may require additional verification or recent authentication.

---

## 20. Dependency Security

Flutter applications depend on external Dart and native packages.

Dependencies must be reviewed and maintained.

### Requirements

- Prefer maintained packages.
- Review package ownership and reputation.
- Monitor security advisories.
- Remove unused dependencies.
- Update vulnerable packages.
- Review native Android and iOS dependencies.
- Commit dependency lockfiles.
- Avoid unnecessary permissions introduced by dependencies.

Useful commands:

```bash
flutter pub outdated
flutter pub deps
flutter analyze
```

Review package updates before applying them to production builds.

---

## 21. Application Build and Release Security

Mobile release artifacts must be protected.

### Requirements

- Use release build configurations.
- Protect signing credentials.
- Avoid committing keystores or private certificates.
- Restrict access to release workflows.
- Review production configuration.
- Verify API endpoints.
- Avoid including debug credentials.
- Test release artifacts before distribution.

### Android

Protect:

- Keystore files.
- Signing passwords.
- Key aliases.
- Release configuration.

### iOS

Protect:

- Signing certificates.
- Provisioning profiles.
- App Store Connect credentials.
- Distribution-related private keys.

Signing credentials must be stored in approved secure locations.

---

## 22. Obfuscation and Reverse Engineering

Flutter applications can be inspected and analyzed.

Obfuscation may make reverse engineering more difficult, but it does not make embedded secrets secure.

### Requirements

- Never rely on obfuscation to protect backend secrets.
- Keep sensitive business rules on the backend.
- Avoid embedding private credentials.
- Protect signing keys.
- Review release artifacts for accidental information exposure.

Flutter supports obfuscated release builds where appropriate.

Example:

```bash
flutter build appbundle \
  --release \
  --obfuscate \
  --split-debug-info=build/symbols
```

Store symbol files securely because they may be needed to analyze production crashes.

---

## 23. Mobile Security Testing

Mobile security testing should cover authentication, storage, network communication, authorization, and platform-specific behavior.

### Authentication

- Invalid credentials are rejected.
- Expired access tokens are handled.
- Refresh failure clears authentication state.
- Logout removes sensitive credentials.

### Storage

- Tokens are not stored in ordinary preferences.
- Sensitive data is not unnecessarily persisted.
- Local data is cleared when appropriate.

### Network

- Production communication uses HTTPS.
- Invalid certificates are rejected.
- Authentication credentials are not sent in URLs.
- Sensitive information is not logged.

### Authorization

- Unauthorized API requests are rejected.
- Users cannot access unrelated bookings.
- Provider and staff permissions are enforced by the backend.

### Notifications

- Notification payloads do not expose sensitive data.
- Notification destinations require authentication.
- Unauthorized users cannot retrieve referenced booking information.

### Platform

- Android manifest permissions are reviewed.
- iOS privacy descriptions are accurate.
- Release signing is protected.
- Debug settings are disabled in production.

Use Flutter Test and `integration_test` for automated application tests. Supplement them with appropriate platform-level security assessments.

---

## 24. Mobile Security Checklist

### Authentication

- [ ] JWT credentials are protected.
- [ ] Tokens use secure local storage.
- [ ] Token refresh is handled safely.
- [ ] Logout clears sensitive information.
- [ ] Passwords are not stored locally.

### Network

- [ ] Production API communication uses HTTPS.
- [ ] Invalid certificates are rejected.
- [ ] Cleartext production traffic is disabled.
- [ ] Sensitive request data is not logged.

### Storage

- [ ] Secure storage is used for credentials.
- [ ] SharedPreferences contains only appropriate non-sensitive data.
- [ ] Sensitive cached information is minimized.
- [ ] Logout cleanup is implemented.

### Application

- [ ] Device permissions are minimized.
- [ ] Backend authorization is enforced.
- [ ] Input validation is implemented.
- [ ] File uploads are handled securely.
- [ ] Push notification payloads avoid sensitive data.

### Build and Release

- [ ] Release credentials are protected.
- [ ] Private keys are excluded from Git.
- [ ] Production configuration is reviewed.
- [ ] Debug logging is disabled.
- [ ] Dependencies are reviewed.
- [ ] Release artifacts are tested.

---

## 25. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [File Upload Security](file-upload-security.md)
- [Vulnerability Management](vulnerability-management.md)
- [Security Testing](security-testing.md)
- [Mobile Authentication](../mobile/authentication.md)
- [Mobile API Integration](../mobile/api-integration.md)
- [Mobile Local Storage and Caching](../mobile/local-storage-and-caching.md)
- [Mobile Notifications](../mobile/notifications.md)
- [Mobile Security](../mobile/security.md)
- [Mobile Build and Release](../mobile/build-and-release.md)

---

## 26. Maintenance

Review this document whenever:

- Flutter or Dart is upgraded.
- Android or iOS platform requirements change.
- Authentication architecture changes.
- New device permissions are introduced.
- New integrations are added.
- Local storage behavior changes.
- A mobile security vulnerability is identified.

Mobile security must be reviewed throughout development, testing, release, and ongoing maintenance.