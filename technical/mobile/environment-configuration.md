# Mobile Environment Configuration

## 1. Purpose

This document defines how environments and configuration values are managed in the Pellora Flutter mobile application.

Different environments are required for development, testing, staging, and production.

Environment configuration allows the application to use different:

- Backend API URLs.
- Application identifiers.
- Firebase configurations.
- Logging settings.
- Feature flags.
- Third-party service configurations.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

---

## 2. Supported Environments

Pellora should maintain the following environments.

| Environment | Purpose |
|---|---|
| Development | Local development |
| Testing | Automated and manual testing |
| Staging | Pre-production verification |
| Production | Live customer application |

### Environment Architecture

```mermaid
flowchart TD
    A["Flutter Application"] --> B{"Environment"}

    B --> C["Development"]
    B --> D["Testing"]
    B --> E["Staging"]
    B --> F["Production"]

    C --> G["Local Django API"]
    D --> H["Test API"]
    E --> I["Staging API"]
    F --> J["Production API"]
```

Each environment should use its own configuration.

---

## 3. API Base URLs

The mobile application communicates with the Django REST API.

Recommended configuration:

| Environment | API Base URL |
|---|---|
| Development - Android Emulator | `http://10.0.2.2:8000/api/v1` |
| Development - iOS Simulator | `http://localhost:8000/api/v1` |
| Testing | Test API URL |
| Staging | `https://api-staging.pellora.example/api/v1` |
| Production | `https://api.pellora.example/api/v1` |

The `.example` domains are placeholders and must be replaced with actual deployment domains.

### Important Development Notes

- Android emulators use `10.0.2.2` to access the host machine's localhost.
- iOS simulators can generally access the host machine through `localhost`.
- Physical devices should use the development machine's reachable LAN address or a development tunnel.
- Configure HTTPS for staging and production.
- Avoid exposing development servers publicly without appropriate protection.

---

## 4. Flutter Environment Configuration

Use Dart compile-time environment declarations.

Flutter supports `--dart-define` for passing configuration values during builds.

Example:

```dart
class AppConfig {
  static const String environment = String.fromEnvironment(
    'APP_ENV',
    defaultValue: 'development',
  );

  static const String apiBaseUrl = String.fromEnvironment(
    'API_BASE_URL',
    defaultValue: 'http://10.0.2.2:8000/api/v1',
  );

  static const bool enableLogging = bool.fromEnvironment(
    'ENABLE_LOGGING',
    defaultValue: true,
  );

  static bool get isProduction => environment == 'production';

  static bool get isDevelopment => environment == 'development';
}
```

This provides a centralized configuration source.

Do not scatter environment checks and API URLs throughout application code.

---

## 5. Build Commands

### Development - Android Emulator

```bash
flutter run \
  --dart-define=APP_ENV=development \
  --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1 \
  --dart-define=ENABLE_LOGGING=true
```

### Development - iOS Simulator

```bash
flutter run \
  --dart-define=APP_ENV=development \
  --dart-define=API_BASE_URL=http://localhost:8000/api/v1 \
  --dart-define=ENABLE_LOGGING=true
```

### Testing

```bash
flutter test \
  --dart-define=APP_ENV=testing \
  --dart-define=API_BASE_URL=https://api-test.pellora.example/api/v1
```

### Staging

```bash
flutter build apk \
  --release \
  --dart-define=APP_ENV=staging \
  --dart-define=API_BASE_URL=https://api-staging.pellora.example/api/v1 \
  --dart-define=ENABLE_LOGGING=false
```

### Production

```bash
flutter build appbundle \
  --release \
  --dart-define=APP_ENV=production \
  --dart-define=API_BASE_URL=https://api.pellora.example/api/v1 \
  --dart-define=ENABLE_LOGGING=false
```

Use the corresponding Flutter build command for iOS when producing an iOS release.

---

## 6. Environment-Specific Configuration Files

For larger projects, configuration files can be maintained separately.

Recommended structure:

```text
lib/
└── core/
    └── config/
        ├── app_config.dart
        ├── development_config.dart
        ├── testing_config.dart
        ├── staging_config.dart
        └── production_config.dart
```

Responsibilities:

| File | Responsibility |
|---|---|
| `app_config.dart` | Shared configuration interface |
| `development_config.dart` | Development values |
| `testing_config.dart` | Testing values |
| `staging_config.dart` | Staging values |
| `production_config.dart` | Production values |

Do not commit real credentials or private secrets into these files.

---

## 7. Firebase Environment Configuration

Firebase should be configured separately for development, staging, and production where practical.

Recommended structure:

```text
Firebase Projects
├── Pellora Development
├── Pellora Staging
└── Pellora Production
```

Each environment may have:

- Separate Android application registrations.
- Separate iOS application registrations.
- Different Firebase project identifiers.
- Different FCM configuration.
- Separate analytics configuration.

Use FlutterFire CLI to generate environment-specific Firebase configuration.

Firebase configuration files identify the Firebase application but must not be treated as a place to store backend secrets.

Production Firebase Admin credentials must remain on the backend.

---

## 8. Application Identifiers

Use distinct application identifiers where separate installations are required.

Example:

| Environment | Android Application ID |
|---|---|
| Development | `com.pellora.app.dev` |
| Staging | `com.pellora.app.staging` |
| Production | `com.pellora.app` |

Corresponding iOS bundle identifiers should follow the same convention.

Separate identifiers allow development and production builds to coexist on the same device.

Configure these identifiers through Android product flavors and Xcode build configurations.

---

## 9. Environment Variables and Secrets

Environment variables may contain configuration values, but compile-time Dart defines are not secure secret storage.

Never embed the following in the mobile application:

- Django secret key.
- Database credentials.
- Firebase Admin private keys.
- Payment provider secret keys.
- Private API credentials.
- Internal infrastructure credentials.

Mobile application binaries can be inspected.

Use the backend for operations requiring private credentials.

### Configuration Classification

| Configuration | Safe to Include in App? |
|---|---|
| API base URL | Yes |
| Environment name | Yes |
| Public Firebase application configuration | Yes |
| Feature flags | Yes, if non-sensitive |
| Logging enabled flag | Yes |
| JWT access token | Only in secure runtime storage |
| JWT refresh token | Only in secure runtime storage |
| Django secret key | No |
| Database password | No |
| Payment secret key | No |
| Firebase Admin credentials | No |

---

## 10. Feature Flags

Feature flags allow features to be enabled or disabled without changing the application's overall architecture.

Potential flags:

- Provider booking.
- Promotional campaigns.
- In-app notifications.
- New booking interface.
- Experimental features.

Example:

```dart
class FeatureFlags {
  static const bool enablePromotions = bool.fromEnvironment(
    'ENABLE_PROMOTIONS',
    defaultValue: false,
  );

  static const bool enableProviderFeatures = bool.fromEnvironment(
    'ENABLE_PROVIDER_FEATURES',
    defaultValue: false,
  );
}
```

For remotely controlled features, use a backend-controlled configuration or a suitable feature-flag service.

Never use client-side feature flags as authorization controls.

The backend must enforce permissions independently.

---

## 11. Logging Configuration

Logging should differ by environment.

| Environment | Logging |
|---|---|
| Development | Detailed diagnostic logging |
| Testing | Controlled test logging |
| Staging | Restricted diagnostic logging |
| Production | Minimal operational logging |

Production logs must not expose:

- Authentication tokens.
- Passwords.
- Personal information.
- Sensitive API payloads.
- Private configuration values.

Use a centralized logging service and ensure that sensitive data is redacted.

---

## 12. Environment Validation

Validate configuration during application startup.

Check:

- Environment name is recognized.
- API base URL is configured.
- API URL uses HTTPS in staging and production.
- Required Firebase configuration exists.
- Logging configuration is appropriate.
- Production builds do not use development endpoints.

Fail early when essential configuration is invalid.

Avoid silently falling back to a development API in production.

---

## 13. CI/CD Environment Configuration

GitHub Actions should build the application using environment-specific configuration.

Recommended workflow:

```text
GitHub Repository
       |
       v
GitHub Actions
       |
       v
Select Environment
       |
       v
Load Configuration
       |
       v
Flutter Analyze and Test
       |
       v
Build Application
       |
       v
Publish Artifact
       |
       v
Deploy or Distribute
```

Use GitHub Actions environments for staging and production deployments.

Recommended environments:

- `development`
- `staging`
- `production`

Protect production releases with appropriate approval requirements.

Configuration values can be supplied through GitHub Actions variables.

Sensitive CI credentials should use GitHub Actions secrets.

Remember that values embedded in a mobile binary are visible to application users even if supplied through CI secrets.

---

## 14. Environment Configuration Testing

Verify configuration for each environment.

### Development

- [ ] Correct local API URL.
- [ ] Development Firebase project.
- [ ] Diagnostic logging enabled.
- [ ] Emulator connectivity verified.
- [ ] Physical-device connectivity verified.

### Testing

- [ ] Test API URL configured.
- [ ] Test Firebase configuration.
- [ ] Test logging configured.
- [ ] Automated tests run successfully.

### Staging

- [ ] Staging API URL configured.
- [ ] Staging Firebase project configured.
- [ ] HTTPS enabled.
- [ ] Production credentials excluded.
- [ ] Staging build tested.

### Production

- [ ] Production API URL configured.
- [ ] Production Firebase project configured.
- [ ] HTTPS enforced.
- [ ] Debug logging disabled.
- [ ] Development endpoints excluded.
- [ ] Release signing configured.
- [ ] Production build verified.

---

## 15. Recommended Configuration Strategy

For the initial Pellora mobile release:

1. Use `--dart-define` for environment-specific configuration.
2. Maintain one centralized `AppConfig` class.
3. Use separate Firebase configurations where practical.
4. Use Android product flavors and iOS build configurations for application identifiers.
5. Keep all private credentials on the backend.
6. Use GitHub Actions for repeatable builds.
7. Validate configuration before release.
8. Maintain separate staging and production builds.

Avoid introducing a complex configuration framework before it is needed.

---

## 16. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/flutter-setup.md`
- `technical/mobile/project-structure.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/notifications.md`
- `technical/mobile/local-storage-and-caching.md`
- `technical/mobile/build-and-release.md`
- `technical/backend/environment-variables.md`
- `technical/backend/deployment.md`