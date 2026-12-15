# Mobile Development Workflow

## 1. Purpose

This document defines the standard development workflow for the Pellora Flutter mobile application.

It establishes how developers should:

- Set up the development environment.
- Organize application code.
- Implement features.
- Integrate backend APIs.
- Manage application state.
- Write tests.
- Use Git and GitHub.
- Review code.
- Prepare changes for release.

The goal is to maintain consistent code quality, predictable development practices, and reliable collaboration.

**Mobile repository:** `pellora-app`

---

## 2. Technology Stack

| Area | Technology |
|---|---|
| Programming language | Dart |
| Mobile framework | Flutter |
| UI | Material Design |
| State management | Riverpod |
| Navigation | GoRouter |
| HTTP client | Dio |
| Secure storage | Flutter Secure Storage |
| Local preferences | SharedPreferences |
| API format | REST / JSON |
| Authentication | JWT |
| Push notifications | Firebase Cloud Messaging |
| Testing | Flutter Test |
| Integration testing | integration_test |
| Code generation | build_runner |
| Version control | Git |
| Repository hosting | GitHub |
| CI/CD | GitHub Actions |

---

## 3. Development Principles

All mobile development should follow these principles:

1. Keep features modular.
2. Separate UI from business-independent application logic.
3. Use repositories for data access.
4. Use Riverpod for application state.
5. Keep API communication centralized.
6. Follow Dart and Flutter conventions.
7. Write tests for important functionality.
8. Handle loading, success, empty, and error states.
9. Reuse shared UI components.
10. Keep the backend as the source of truth for business rules.

---

## 4. Development Architecture

Pellora follows a feature-based architecture with presentation, domain, and data responsibilities.

```mermaid id="v8m1pa"
flowchart TD
    A["Feature Development"] --> B["Presentation Layer"]
    A --> C["Domain Layer"]
    A --> D["Data Layer"]

    B --> E["Screens and Widgets"]
    C --> F["Application Logic"]
    D --> G["Repositories and API"]

    G --> H["Django REST API"]
    H --> I["PostgreSQL"]

    E --> J["Riverpod"]
    F --> J
    G --> J
```

### Presentation Layer

Responsible for:

- Screens.
- Widgets.
- User interactions.
- Form validation.
- UI state presentation.

### Domain Layer

Responsible for:

- Application-specific models.
- Business-independent logic.
- Repository contracts where useful.
- Use cases where complexity justifies them.

### Data Layer

Responsible for:

- API communication.
- Repository implementations.
- JSON serialization.
- Local storage.
- Data mapping.

---

## 5. Repository Structure

Recommended repository structure:

```text
pellora-app/
│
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
│   │   ├── router.dart
│   │   └── theme/
│   │
│   ├── core/
│   │   ├── config/
│   │   ├── constants/
│   │   ├── errors/
│   │   ├── network/
│   │   ├── storage/
│   │   ├── utils/
│   │   └── widgets/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── home/
│   │   ├── services/
│   │   ├── providers/
│   │   ├── bookings/
│   │   ├── profile/
│   │   └── notifications/
│   │
│   └── main.dart
│
├── test/
├── integration_test/
├── pubspec.yaml
├── analysis_options.yaml
├── README.md
└── .gitignore
```

Feature folders should contain their own presentation, domain, and data responsibilities where appropriate.

---

## 6. Development Environment Setup

Install the required development tools:

- Flutter SDK.
- Dart SDK through Flutter.
- Android Studio.
- Android SDK.
- Xcode for iOS development on macOS.
- Visual Studio Code or Android Studio.
- Git.

Verify installation:

```bash
flutter doctor
```

Clone the repository:

```bash
git clone <repository-url>
```

Enter the project:

```bash
cd pellora-app
```

Install dependencies:

```bash
flutter pub get
```

Verify the project:

```bash
flutter analyze
flutter test
```

Refer to:

`technical/mobile/flutter-setup.md`

---

## 7. Feature Development Workflow

Every feature should follow a consistent implementation process.

### Step 1: Understand Requirements

Before development:

- Understand the feature requirements.
- Identify customer workflows.
- Review related backend APIs.
- Identify required screens.
- Identify validation rules.
- Identify error scenarios.
- Identify permissions and security requirements.

### Step 2: Review Backend API

Check the backend API contract before implementing API integration.

Confirm:

- Endpoint.
- HTTP method.
- Request fields.
- Response fields.
- Authentication requirements.
- Permission requirements.
- Error responses.
- Pagination behavior.

Do not invent API endpoints or response formats.

The backend API documentation is authoritative.

### Step 3: Plan Feature Structure

Identify:

- Screens.
- Widgets.
- Models.
- Repositories.
- Providers.
- Routes.
- API services.
- Tests.

Avoid introducing unnecessary architectural complexity.

### Step 4: Implement Data Layer

Create:

- API integration.
- Data models.
- Repository implementation.
- JSON serialization.
- Error mapping.

### Step 5: Implement State Management

Create Riverpod providers for:

- Loading state.
- Data state.
- Error state.
- User interactions.
- Refresh operations.

### Step 6: Implement UI

Build:

- Screens.
- Reusable widgets.
- Forms.
- Loading indicators.
- Empty states.
- Error states.

### Step 7: Add Navigation

Register the required routes using GoRouter.

Protect authenticated routes according to authentication state.

### Step 8: Add Tests

Write relevant:

- Unit tests.
- Widget tests.
- Provider tests.
- Integration tests.

### Step 9: Verify Feature

Run analysis and tests.

Test the feature manually on an emulator or physical device.

### Step 10: Commit Changes

Create a meaningful Git commit and open a pull request.

---

## 8. API Integration Workflow

All API communication should use the centralized Dio configuration.

Recommended structure:

```text
lib/
├── core/
│   └── network/
│       ├── dio_client.dart
│       ├── api_interceptors.dart
│       └── api_exceptions.dart
│
└── features/
    └── services/
        └── data/
            ├── models/
            ├── services/
            └── repositories/
```

Rules:

1. Do not create independent Dio clients unnecessarily.
2. Centralize authentication headers.
3. Centralize error handling.
4. Use environment-specific API URLs.
5. Keep API calls out of UI widgets.
6. Parse responses through models.
7. Handle network failures.
8. Follow backend API contracts.

---

## 9. State Management Workflow

Use Riverpod for application state.

Recommended state patterns:

- `Provider` for dependencies.
- `FutureProvider` for asynchronous read operations.
- `StreamProvider` for stream-based data.
- `NotifierProvider` or `AsyncNotifierProvider` for mutable application state.

Keep providers focused on individual responsibilities.

Example:

```dart
final servicesProvider =
    FutureProvider((ref) async {
  final repository = ref.watch(
    serviceRepositoryProvider,
  );

  return repository.getServices();
});
```

Widgets should consume state rather than directly managing API communication.

---

## 10. UI Development Standards

Follow a consistent UI structure.

### Guidelines

- Use reusable widgets.
- Follow the Pellora design system.
- Use consistent spacing.
- Use centralized colors and typography.
- Support different screen sizes.
- Support text scaling.
- Follow accessibility requirements.
- Avoid oversized widget files.
- Use meaningful widget names.

### Shared Components

Examples:

- PrimaryButton.
- SecondaryButton.
- AppTextField.
- LoadingIndicator.
- ErrorView.
- EmptyStateView.
- ServiceCard.
- ProviderCard.
- BookingCard.
- ConfirmationDialog.

Reusable components should be introduced when they provide meaningful consistency or reduce duplication.

---

## 11. Booking Feature Development Standards

Booking is one of Pellora's most important features.

The mobile application should support:

1. Service selection.
2. Provider selection.
3. Location selection.
4. Date selection.
5. Availability retrieval.
6. Time slot selection.
7. Booking submission.
8. Booking confirmation.
9. Booking history.
10. Booking cancellation where permitted.

### Important Rules

- The backend determines final availability.
- The backend calculates or validates prices.
- The backend enforces booking conflicts.
- The backend controls booking status transitions.
- The mobile application displays backend-confirmed information.

Booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Booking locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Do not duplicate backend business rules in Flutter.

---

## 12. Date and Time Handling

Pellora must handle dates and times consistently.

Rules:

1. Use UTC for API timestamps where the API contract specifies UTC.
2. Convert timestamps to the appropriate business timezone for display.
3. Use the provider's configured timezone where applicable.
4. Use `Asia/Kolkata` as the initial default business timezone.
5. Avoid manually adding or subtracting timezone offsets.
6. Follow the backend's date and time format.
7. Display appointment times clearly to customers.

Never treat a local device timestamp as the authoritative booking time.

---

## 13. Error Handling Standards

All features should handle:

- Network failures.
- Request timeouts.
- Authentication failures.
- Permission errors.
- Validation errors.
- Booking conflicts.
- Empty responses.
- Unexpected server errors.

Show customer-friendly messages.

Avoid displaying:

- Stack traces.
- Database errors.
- Internal server details.
- Authentication tokens.
- Private API information.

Use centralized error handling wherever practical.

---

## 14. Testing Workflow

Before completing a feature:

### Formatting

```bash
dart format .
```

### Static Analysis

```bash
flutter analyze
```

### Unit and Widget Tests

```bash
flutter test
```

### Integration Tests

```bash
flutter test integration_test/
```

Integration tests require a configured device or simulator.

Test important user workflows manually as well.

Refer to:

`technical/mobile/testing-strategy.md`

---

## 15. Git Workflow

Use the following branch strategy:

| Branch | Purpose |
|---|---|
| `main` | Stable production-ready code |
| `develop` | Integration branch |
| `feature/*` | New features |
| `bugfix/*` | Bug fixes |
| `hotfix/*` | Urgent production fixes |

Example:

```bash
git checkout develop

git pull origin develop

git checkout -b feature/customer-booking
```

After implementation:

```bash
git add .

git commit -m "feat: implement customer booking"

git push -u origin feature/customer-booking
```

Open a pull request against `develop`.

Use the repository's agreed branching policy if it differs from this example.

---

## 16. Commit Message Convention

Use conventional commit messages.

| Type | Purpose |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructuring |
| `test` | Test changes |
| `docs` | Documentation |
| `style` | Formatting and styling |
| `perf` | Performance improvement |
| `chore` | Maintenance |

Examples:

```text
feat: add provider selection screen
fix: handle expired access token
refactor: simplify booking repository
test: add booking provider tests
docs: update mobile setup guide
perf: optimize service list rendering
```

---

## 17. Pull Request Guidelines

Every pull request should include:

- Clear title.
- Description of changes.
- Related issue or task.
- Screenshots for UI changes where useful.
- API changes, if applicable.
- Testing information.
- Known limitations.

### Review Checklist

- [ ] Code follows project architecture.
- [ ] No unnecessary dependencies added.
- [ ] No secrets committed.
- [ ] API integration follows backend contracts.
- [ ] Loading and error states are handled.
- [ ] Accessibility is considered.
- [ ] Tests are included.
- [ ] Flutter analysis passes.
- [ ] Formatting passes.
- [ ] No unrelated changes are included.

---

## 18. Code Quality Standards

### Dart

- Follow Dart style conventions.
- Use meaningful names.
- Prefer immutable data where appropriate.
- Use null safety correctly.
- Avoid unnecessary dynamic types.
- Handle exceptions explicitly.
- Avoid deeply nested logic.

### Flutter

- Prefer small reusable widgets.
- Use `const` where appropriate.
- Avoid unnecessary rebuilds.
- Dispose resources.
- Keep UI and data access separate.
- Follow accessibility guidelines.

### Architecture

- Keep API calls in the data layer.
- Use repositories for data access.
- Use Riverpod for state management.
- Keep navigation centralized.
- Avoid duplicated business-independent logic.

---

## 19. Security Standards

All mobile development must follow:

- Secure token storage.
- HTTPS communication.
- Backend authorization.
- Input validation.
- Safe error handling.
- Secure notification handling.
- Dependency security.
- Protected signing credentials.

Never commit:

- API secrets.
- Signing keys.
- Keystore files.
- Passwords.
- Production credentials.

Refer to:

`technical/mobile/security.md`

---

## 20. Development Completion Checklist

A feature is complete when:

- [ ] Requirements are understood.
- [ ] Backend API contract is reviewed.
- [ ] Feature structure is implemented.
- [ ] Data layer is implemented.
- [ ] State management is implemented.
- [ ] UI is implemented.
- [ ] Navigation is configured.
- [ ] Loading states are handled.
- [ ] Error states are handled.
- [ ] Tests are added.
- [ ] Flutter analysis passes.
- [ ] Formatting passes.
- [ ] Security requirements are met.
- [ ] Manual verification is complete.
- [ ] Pull request is reviewed.
- [ ] Changes are merged.

---

## 21. Recommended Development Order

For initial Pellora mobile development, use this implementation order:

1. Flutter project setup.
2. Application configuration.
3. Theme and shared UI components.
4. API client.
5. Secure storage.
6. Authentication.
7. Customer profile.
8. Home screen.
9. Service browsing.
10. Provider discovery.
11. Booking location selection.
12. Availability selection.
13. Booking creation.
14. Booking history.
15. Booking details.
16. Booking cancellation.
17. Push notifications.
18. Testing and optimization.
19. Production build configuration.
20. Store release.

This sequence provides a practical foundation for the customer-facing mobile application.

---

## 22. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/flutter-setup.md`
- `technical/mobile/project-structure.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/navigation-and-routing.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/testing-strategy.md`
- `technical/mobile/performance-and-optimization.md`
- `technical/mobile/build-and-release.md`
- `technical/mobile/security.md`
- `technical/backend/backend-development-workflow.md`
- `technical/backend/api-standards.md`