# Flutter Setup Guide

## 1. Purpose

This document explains how to set up the Pellora Flutter mobile application development environment.

It covers:

- Flutter installation.
- Dart configuration.
- Android development setup.
- iOS development setup.
- Flutter project initialization.
- Required dependencies.
- Environment configuration.
- API connectivity.
- Running the application.
- Testing and code quality.

Repository: `pellora-app`

---

## 2. Technology Requirements

| Component | Technology |
|---|---|
| Framework | Flutter |
| Language | Dart |
| IDE | VS Code or Android Studio |
| Package Manager | Dart Pub |
| State Management | Riverpod |
| Navigation | GoRouter |
| HTTP Client | Dio |
| Secure Storage | Flutter Secure Storage |
| JSON Serialization | json_serializable |
| Push Notifications | Firebase Cloud Messaging |
| Unit Testing | Flutter Test |
| Integration Testing | Integration Test |

Use stable Flutter and Dart releases.

Record the selected Flutter version in the repository to maintain consistency across development machines and CI environments.

---

## 3. Prerequisites

Install the following tools:

1. Flutter SDK.
2. Dart SDK (included with Flutter).
3. Git.
4. Visual Studio Code or Android Studio.
5. Android Studio SDK tools.
6. Android Emulator.
7. Xcode (macOS only, for iOS development).

Verify Git:

```bash
git --version
```

Verify Flutter:

```bash
flutter --version
```

Check the development environment:

```bash
flutter doctor
```

Resolve the required issues reported by Flutter Doctor before starting development.

---

## 4. Flutter Installation

Download Flutter from the official Flutter installation documentation.

Official documentation:

https://docs.flutter.dev/get-started/install

After installation, add Flutter to the system PATH.

Verify:

```bash
flutter doctor -v
```

Confirm that the Flutter SDK and Dart SDK are available.

---

## 5. Android Development Setup

Install Android Studio and configure:

- Android SDK.
- Android SDK Platform Tools.
- Android SDK Command-line Tools.
- Android Emulator.
- Required Android SDK platform.

Accept Android licenses:

```bash
flutter doctor --android-licenses
```

Verify:

```bash
flutter doctor
```

Create an Android Virtual Device through Android Studio Device Manager.

Check available devices:

```bash
flutter devices
```

Run the application on an Android emulator:

```bash
flutter run
```

---

## 6. iOS Development Setup

iOS development requires macOS.

Install:

- Xcode.
- Xcode Command Line Tools.
- iOS Simulator.
- CocoaPods, if required by the selected Flutter setup.

Verify:

```bash
flutter doctor
```

List available simulators:

```bash
flutter emulators
```

Run the application:

```bash
flutter run
```

For physical iOS devices, configure Apple development signing and provisioning profiles.

---

## 7. IDE Setup

Recommended editors:

- Visual Studio Code.
- Android Studio.

For VS Code, install:

- Flutter extension.
- Dart extension.

Recommended development features:

- Dart formatting.
- Flutter debugging.
- Widget inspection.
- Code completion.
- Test runner.
- Integrated terminal.

Use the same formatter and analyzer rules across the team.

---

## 8. Clone Repository

Clone the Pellora mobile repository:

```bash
git clone <PELLORA_APP_REPOSITORY_URL>
```

Navigate into the repository:

```bash
cd pellora-app
```

Check the current branch:

```bash
git branch
```

If the repository already contains a Flutter project, do not initialize another project inside it.

---

## 9. Initialize Flutter Project

If the repository is empty, initialize the Flutter application:

```bash
flutter create .
```

Alternatively, create the project using:

```bash
flutter create pellora_app
```

Then move into the generated project directory if needed.

Recommended project requirements:

- Android support.
- iOS support.
- Null safety.
- Material Design support.
- Standard Flutter project structure.

Verify:

```bash
flutter pub get
```

---

## 10. Recommended Dependencies

Add the following packages based on implementation requirements.

| Package | Purpose |
|---|---|
| flutter_riverpod | State management |
| riverpod_annotation | Riverpod code generation |
| go_router | Navigation |
| dio | HTTP communication |
| flutter_secure_storage | Secure token storage |
| shared_preferences | Non-sensitive preferences |
| json_annotation | JSON serialization |
| json_serializable | JSON code generation |
| freezed_annotation | Immutable models |
| freezed | Model code generation |
| build_runner | Code generation |
| cached_network_image | Image caching |
| firebase_core | Firebase initialization |
| firebase_messaging | Push notifications |
| intl | Date and number formatting |

Install dependencies:

```bash
flutter pub add flutter_riverpod
flutter pub add go_router
flutter pub add dio
flutter pub add flutter_secure_storage
flutter pub add shared_preferences
flutter pub add json_annotation
flutter pub add cached_network_image
flutter pub add intl
```

Add development dependencies:

```bash
flutter pub add --dev build_runner
flutter pub add --dev json_serializable
flutter pub add --dev freezed
flutter pub add --dev freezed_annotation
flutter pub add --dev mocktail
```

Add Firebase dependencies when push notification integration begins:

```bash
flutter pub add firebase_core
flutter pub add firebase_messaging
```

Keep `pubspec.lock` committed for this application.

---

## 11. Recommended Project Structure

```text
pellora-app/
├── android/
├── ios/
├── assets/
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   └── animations/
│
├── lib/
│   ├── app/
│   │   ├── app.dart
│   │   ├── router/
│   │   └── theme/
│   │
│   ├── core/
│   │   ├── config/
│   │   ├── constants/
│   │   ├── errors/
│   │   ├── network/
│   │   ├── storage/
│   │   └── utils/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── home/
│   │   ├── discovery/
│   │   ├── services/
│   │   ├── providers/
│   │   ├── bookings/
│   │   ├── availability/
│   │   ├── notifications/
│   │   ├── profile/
│   │   └── reviews/
│   │
│   └── main.dart
│
├── test/
├── integration_test/
├── pubspec.yaml
└── analysis_options.yaml
```

---

## 12. Environment Configuration

The mobile application must support separate environments.

| Environment | API URL |
|---|---|
| Development | `http://10.0.2.2:8000/api/v1` |
| iOS Simulator | `http://localhost:8000/api/v1` |
| Staging | `https://api-staging.pellora.example/api/v1` |
| Production | `https://api.pellora.example/api/v1` |

Important:

- Android emulators use `10.0.2.2` to access the host machine's localhost.
- Physical devices need an accessible development server address.
- iOS simulators can generally access the host through `localhost`.
- Production must use HTTPS.
- Local HTTP access may require platform-specific development configuration.

Use Dart compile-time configuration for environment-specific values.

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
}
```

Run the application with:

```bash
flutter run \
  --dart-define=APP_ENV=development \
  --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

Do not store private credentials or secrets in Dart compile-time variables. Values included in a mobile application can be extracted.

---

## 13. API Connectivity

Pellora mobile communicates with the Django REST API.

Example:

```text
Flutter Application
        |
        | HTTPS / JSON
        |
Django REST Framework
        |
        |
PostgreSQL
```

Initial connectivity requirements:

1. Backend server is running.
2. API base URL is correct.
3. Network access is available.
4. Backend allows the required requests.
5. Authentication endpoints are accessible.

Test the API independently before implementing complex mobile features.

---

## 14. Main Application Entry Point

Example `lib/main.dart`:

```dart
import 'package:flutter/material.dart';

import 'app/app.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();

  runApp(const PelloraApp());
}
```

Firebase and other asynchronous services should be initialized before `runApp` when those integrations are introduced.

---

## 15. Run the Application

Get dependencies:

```bash
flutter pub get
```

Check connected devices:

```bash
flutter devices
```

Run:

```bash
flutter run
```

Run on a specific device:

```bash
flutter run -d <DEVICE_ID>
```

Run with development environment configuration:

```bash
flutter run \
  --dart-define=APP_ENV=development \
  --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

---

## 16. Code Generation

Pellora may use generated code for JSON serialization and immutable models.

Run:

```bash
dart run build_runner build --delete-conflicting-outputs
```

During development:

```bash
dart run build_runner watch --delete-conflicting-outputs
```

Commit generated files when required by the project's selected code-generation workflow.

Do not manually edit generated files.

---

## 17. Code Quality

Format Dart files:

```bash
dart format .
```

Analyze the project:

```bash
flutter analyze
```

Run unit and widget tests:

```bash
flutter test
```

Run integration tests:

```bash
flutter test integration_test
```

All important checks should pass before submitting a pull request.

---

## 18. Testing the Initial Setup

Verify the following:

- [ ] Flutter SDK installed.
- [ ] Dart SDK available.
- [ ] Flutter Doctor checked.
- [ ] Android SDK configured.
- [ ] iOS environment configured where applicable.
- [ ] Repository cloned.
- [ ] Flutter project initialized.
- [ ] Dependencies installed.
- [ ] Application starts.
- [ ] Emulator works.
- [ ] API connectivity verified.
- [ ] Formatting works.
- [ ] Static analysis passes.
- [ ] Tests execute successfully.

---

## 19. Common Issues

### Flutter Command Not Found

Check the Flutter SDK installation and system PATH.

### Android Emulator Cannot Reach Backend

Use:

```text
http://10.0.2.2:8000
```

instead of `localhost` from the Android emulator.

### Dependency Resolution Failure

Try:

```bash
flutter pub get
flutter pub upgrade
```

Review dependency compatibility before upgrading packages.

### iOS Build Failure

Check:

- Xcode version.
- Signing configuration.
- CocoaPods dependencies.
- Deployment target compatibility.

### API Connection Failure

Check:

- Backend availability.
- API base URL.
- Device network connectivity.
- Firewall settings.
- HTTP/HTTPS configuration.

---

## 20. Development Standards

1. Use stable Flutter releases.
2. Use Dart null safety.
3. Follow the official Dart formatter.
4. Enable static analysis.
5. Keep dependencies updated.
6. Use feature-based organization.
7. Avoid unnecessary package dependencies.
8. Never commit secrets.
9. Keep API contracts synchronized with the backend.
10. Test on Android and iOS.
11. Document environment-specific setup.
12. Keep the application compatible with the supported Flutter version.

---

## 21. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/project-structure.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/testing-strategy.md`
- `technical/mobile/build-and-release.md`
- `technical/backend/environment-variables.md`