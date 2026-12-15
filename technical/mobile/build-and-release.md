# Mobile Build and Release

## 1. Purpose

This document defines the build, signing, release, and distribution process for the Pellora Flutter mobile application.

It covers:

- Development builds.
- Staging builds.
- Production builds.
- Android application builds.
- iOS application builds.
- Application signing.
- Version management.
- Release testing.
- Store distribution.
- Rollback and hotfix procedures.

**Mobile repository:** `pellora-app`

---

## 2. Release Objectives

The release process should ensure:

1. Stable application builds.
2. Secure application signing.
3. Correct environment configuration.
4. Consistent Android and iOS releases.
5. Successful testing before publication.
6. Reliable application updates.
7. Traceable release versions.
8. Secure management of signing credentials.

---

## 3. Build Environments

Pellora should support three environments.

| Environment | Purpose | API |
|---|---|---|
| Development | Local development and testing | Local backend |
| Staging | QA and pre-production testing | Staging backend |
| Production | Public application release | Production backend |

Example API configuration:

| Environment | Android Emulator | iOS Simulator |
|---|---|---|
| Development | `http://10.0.2.2:8000/api/v1` | `http://localhost:8000/api/v1` |
| Staging | Staging API domain | Staging API domain |
| Production | Production API domain | Production API domain |

Replace all example domains with actual deployment domains.

Production applications must use HTTPS.

---

## 4. Build Architecture

```mermaid id="p8z2ka"
flowchart TD
    A["Flutter Source Code"] --> B["Environment Configuration"]
    B --> C["Flutter Build"]

    C --> D["Development Build"]
    C --> E["Staging Build"]
    C --> F["Production Build"]

    F --> G["Android App Bundle"]
    F --> H["iOS IPA"]

    G --> I["Google Play Console"]
    H --> J["App Store Connect"]

    I --> K["Android Release"]
    J --> L["iOS Release"]
```

---

## 5. Application Identification

Android and iOS applications must use stable application identifiers.

Example:

| Environment | Android Application ID | iOS Bundle ID |
|---|---|---|
| Development | `com.pellora.app.dev` | `com.pellora.app.dev` |
| Staging | `com.pellora.app.staging` | `com.pellora.app.staging` |
| Production | `com.pellora.app` | `com.pellora.app` |

These are proposed identifiers and should be finalized before publishing.

Once an application is published, changing its identifier generally means creating a separate application listing.

---

## 6. Version Management

Flutter uses the version defined in `pubspec.yaml`.

Example:

```yaml
name: pellora_app
description: Pellora mobile application

version: 1.0.0+1
```

Format:

```text
MAJOR.MINOR.PATCH+BUILD_NUMBER
```

Example:

```text
1.2.3+15
```

| Component | Meaning |
|---|---|
| 1 | Major version |
| 2 | Minor version |
| 3 | Patch version |
| 15 | Build number |

### Versioning Guidelines

- Major: Significant application changes.
- Minor: New features and backward-compatible improvements.
- Patch: Bug fixes and small improvements.
- Build number: Increment for every distributed build.

Android uses the build number as its version code.

iOS uses the build number as its build version.

The build number must increase for each uploaded release build.

---

## 7. Development Builds

Development builds are used by developers during implementation.

Run:

```bash
flutter run \
  --dart-define=APP_ENV=development \
  --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

For iOS Simulator:

```bash
flutter run \
  --dart-define=APP_ENV=development \
  --dart-define=API_BASE_URL=http://localhost:8000/api/v1
```

Development builds may use:

- Debug logging.
- Local backend APIs.
- Test accounts.
- Development Firebase configuration.

Never include production secrets in development source code.

---

## 8. Staging Builds

Staging builds are used for QA and pre-production verification.

### Android APK

```bash
flutter build apk \
  --release \
  --dart-define=APP_ENV=staging \
  --dart-define=API_BASE_URL=https://staging-api.pellora.example/api/v1
```

### Android App Bundle

```bash
flutter build appbundle \
  --release \
  --dart-define=APP_ENV=staging \
  --dart-define=API_BASE_URL=https://staging-api.pellora.example/api/v1
```

### iOS IPA

```bash
flutter build ipa \
  --release \
  --dart-define=APP_ENV=staging \
  --dart-define=API_BASE_URL=https://staging-api.pellora.example/api/v1
```

Staging builds should be distributed to authorized testers.

---

## 9. Android Build

### Development APK

```bash
flutter build apk --debug
```

### Release APK

```bash
flutter build apk --release
```

### Production App Bundle

```bash
flutter build appbundle --release
```

The Android App Bundle is the preferred format for Google Play distribution.

Expected output:

```text
build/app/outputs/bundle/release/app-release.aab
```

### Android Release Requirements

- Correct application ID.
- Correct version code.
- Release signing configured.
- Production API configured.
- App permissions reviewed.
- Network security configuration reviewed.
- Notification configuration verified.
- Release build tested.

---

## 10. Android Application Signing

Android production releases must be signed using a secure release key.

### Requirements

- Generate an upload key.
- Configure the signing credentials.
- Store the keystore securely.
- Keep passwords outside source control.
- Configure signing through protected CI secrets.
- Maintain a secure backup of signing credentials.

Example signing configuration should use environment variables or protected CI secrets.

Do not commit:

- Keystore files.
- Keystore passwords.
- Signing key passwords.
- Private signing credentials.

Google Play App Signing should be configured when publishing through Google Play.

---

## 11. iOS Build

iOS production builds require macOS and Xcode.

### Development Build

```bash
flutter run
```

### Release Build

```bash
flutter build ios --release
```

### IPA Build

```bash
flutter build ipa --release
```

Expected output:

```text
build/ios/ipa/
```

### iOS Release Requirements

- Correct bundle identifier.
- Valid Apple Developer account.
- Distribution certificate.
- Provisioning profile.
- Signing configuration.
- Production API configuration.
- Push notification capabilities.
- App icons and launch assets.
- Privacy permissions.
- App Store metadata.

Use Xcode signing and provisioning settings appropriate to the selected distribution method.

---

## 12. iOS Signing and Certificates

iOS distribution requires valid signing credentials.

Important components:

| Component | Purpose |
|---|---|
| Apple Developer Account | Application distribution access |
| Signing Certificate | Identifies the application publisher |
| Provisioning Profile | Authorizes application signing and capabilities |
| Bundle Identifier | Identifies the application |
| App Store Connect | Manages application distribution |

Signing credentials must be stored securely.

Use protected CI secrets or a secure certificate-management solution.

Never commit private certificates or provisioning credentials to Git.

---

## 13. Firebase Configuration

Pellora may use Firebase Cloud Messaging for push notifications.

Separate Firebase application registrations should be maintained for development, staging, and production where practical.

Required configuration includes:

- Android Firebase configuration.
- iOS Firebase configuration.
- Correct package or bundle identifiers.
- APNs configuration for iOS.
- Notification permissions.
- FCM token registration with the backend.

Verify that each build environment uses the correct Firebase project.

Do not distribute development Firebase configuration as production configuration accidentally.

---

## 14. Build Commands

### Clean Build

```bash
flutter clean
flutter pub get
```

### Analyze

```bash
flutter analyze
```

### Format

```bash
dart format .
```

### Run Tests

```bash
flutter test
```

### Android Release

```bash
flutter build appbundle --release
```

### iOS Release

```bash
flutter build ipa --release
```

Run validation before creating production builds.

---

## 15. Build Configuration

Use Dart environment declarations for non-secret build configuration.

Example:

```bash
flutter build appbundle \
  --release \
  --dart-define=APP_ENV=production \
  --dart-define=API_BASE_URL=https://api.pellora.example/api/v1
```

The application should validate required configuration during startup.

Important rules:

- Do not hardcode environment-specific URLs throughout the application.
- Do not place private API keys in Dart defines.
- Do not assume compiled client-side values are secret.
- Keep environment configuration consistent.
- Verify production configuration before publishing.

---

## 16. CI/CD Pipeline

GitHub Actions should automate validation and build generation.

Recommended pipeline:

```mermaid id="h2n4as"
flowchart TD
    A["Push or Pull Request"] --> B["Checkout Repository"]
    B --> C["Install Flutter"]
    C --> D["Install Dependencies"]
    D --> E["Format Check"]
    E --> F["Static Analysis"]
    F --> G["Run Tests"]
    G --> H["Build Android"]
    H --> I["Build iOS"]
    I --> J["Artifact Verification"]
    J --> K["Release Approval"]
    K --> L["Store Distribution"]
```

### CI Responsibilities

- Check formatting.
- Run static analysis.
- Execute automated tests.
- Build Android artifacts.
- Build iOS artifacts on macOS runners.
- Preserve build artifacts.
- Prevent failed checks from reaching release stages.

Production publishing should require an explicit release approval or a protected release workflow.

---

## 17. Distribution Channels

### Android

Recommended distribution:

- Google Play internal testing.
- Google Play closed testing.
- Google Play production.

### iOS

Recommended distribution:

- Xcode development installation.
- TestFlight internal testing.
- TestFlight external testing.
- App Store production.

Release candidates should be tested before public distribution.

---

## 18. Release Process

Follow this sequence for production releases.

### Step 1: Prepare Release

- Confirm release scope.
- Review completed issues.
- Update application version.
- Review release notes.
- Verify backend compatibility.

### Step 2: Validate

- Run Flutter analysis.
- Run unit tests.
- Run widget tests.
- Run integration tests.
- Verify Android behavior.
- Verify iOS behavior.

### Step 3: Build

- Configure production environment.
- Generate Android App Bundle.
- Generate iOS IPA.
- Verify signing.
- Verify application identifiers.

### Step 4: Internal Testing

- Distribute Android build.
- Distribute iOS build through TestFlight.
- Test authentication.
- Test booking workflows.
- Test notifications.
- Check crash reports.

### Step 5: Approval

- Review test results.
- Confirm no critical defects.
- Approve production distribution.

### Step 6: Publish

- Upload Android build to Google Play.
- Submit iOS build through App Store Connect.
- Complete required store review steps.
- Publish using the approved rollout strategy.

### Step 7: Monitor

- Monitor crashes.
- Monitor API failures.
- Monitor authentication problems.
- Monitor booking failures.
- Review customer feedback.

---

## 19. Store Listing Requirements

Prepare the following before publishing.

### Google Play

- Application name.
- Short description.
- Full description.
- Application icon.
- Screenshots.
- Feature graphic.
- Privacy policy.
- Data safety information.
- Content rating.
- App category.

### Apple App Store

- Application name.
- Subtitle.
- Description.
- Keywords.
- App icon.
- Screenshots.
- Privacy policy.
- App privacy information.
- Age rating.
- Support information.

Store requirements may change and should be reviewed before each release.

---

## 20. Release Checklist

### Application

- [ ] Application version updated.
- [ ] Build number incremented.
- [ ] Production API configured.
- [ ] Environment configuration verified.
- [ ] Debug-only behavior disabled.
- [ ] Application identifiers verified.

### Security

- [ ] Android release signing verified.
- [ ] iOS signing verified.
- [ ] No private credentials committed.
- [ ] Permissions reviewed.
- [ ] Privacy requirements checked.

### Testing

- [ ] Unit tests pass.
- [ ] Widget tests pass.
- [ ] Integration tests pass.
- [ ] Android release build tested.
- [ ] iOS release build tested.
- [ ] Booking workflow verified.
- [ ] Push notifications verified.

### Publishing

- [ ] Store listing complete.
- [ ] Privacy policy available.
- [ ] Release notes prepared.
- [ ] Internal testing completed.
- [ ] Production approval obtained.
- [ ] Release monitoring enabled.

---

## 21. Rollback and Hotfix Strategy

Mobile releases cannot always be rolled back in the same way as backend deployments.

Recommended approach:

1. Identify the affected application version.
2. Assess the severity of the problem.
3. Stop or reduce staged rollout where supported.
4. Revert the problematic backend or configuration change if safe.
5. Prepare a corrected mobile build.
6. Increment the build number.
7. Test the hotfix.
8. Submit the corrected build.
9. Monitor the updated release.

For urgent issues, consider backend-controlled feature flags when the affected functionality can safely be disabled without requiring an application update.

Do not assume that publishing a new version immediately updates every installed device.

---

## 22. Release Notes

Each release should include clear release notes.

Example:

```text
Pellora 1.0.0

New Features:
- Browse beauty and wellness services.
- Discover service providers.
- Book appointments.
- View booking history.

Improvements:
- Improved booking experience.
- Better loading and error handling.

Bug Fixes:
- Fixed minor UI issues.
- Improved application stability.
```

Release notes should describe actual changes in the released version.

---

## 23. Release Best Practices

1. Use separate development, staging, and production environments.
2. Keep application identifiers stable.
3. Increment build numbers for every distributed build.
4. Secure signing credentials.
5. Automate validation through GitHub Actions.
6. Test release builds on physical devices.
7. Use internal testing before production.
8. Keep backend and mobile API contracts compatible.
9. Monitor application health after release.
10. Maintain a documented hotfix process.

---

## 24. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/flutter-setup.md`
- `technical/mobile/environment-configuration.md`
- `technical/mobile/testing-strategy.md`
- `technical/mobile/performance-and-optimization.md`
- `technical/mobile/security.md`
- `technical/mobile/mobile-development-workflow.md`
- `technical/backend/deployment.md`
- `technical/backend/environment-variables.md`
- `technical/backend/api-standards.md`