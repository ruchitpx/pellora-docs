# Pellora Test Organization

## 1. Purpose

This document defines how automated tests should be organized across Pellora repositories.

A consistent test structure makes it easier to:

- Locate relevant tests.
- Understand test coverage.
- Maintain test suites.
- Execute specific test categories.
- Run tests in CI/CD.
- Identify failures quickly.
- Support parallel development.

The structure should follow each framework's conventions while maintaining common principles across the project.

---

## 2. Testing Repositories

Pellora uses three application repositories with separate testing structures.

| Repository | Technology | Testing Framework |
|---|---|---|
| `pellora-back` | Django, Python | pytest, pytest-django |
| `pellora-front` | Angular, TypeScript | Angular testing tools |
| `pellora-app` | Flutter, Dart | Flutter Test |
| `pellora-docs` | Markdown | Documentation validation |

End-to-end browser testing can be maintained in the frontend repository or a dedicated testing repository, depending on project maturity.

---

## 3. General Organization Principles

### 3.1 Keep Tests Close to Their Components

Tests should be easy to associate with the code they validate.

### 3.2 Separate Test Categories

Organize unit, integration, and end-to-end tests so they can be executed independently.

### 3.3 Use Descriptive Names

Test filenames and directories should clearly indicate their purpose.

### 3.4 Avoid Duplicate Tests

Do not create multiple tests that verify identical behavior without a clear reason.

### 3.5 Support Independent Execution

Test suites should be executable individually and as part of the complete suite.

### 3.6 Keep Test Utilities Reusable

Shared fixtures, factories, mocks, and helpers should be stored in clearly defined locations.

---

## 4. Backend Test Organization

The backend uses Django and pytest.

### Recommended Directory Structure

```text
pellora-back/
├── config/
├── apps/
│   ├── accounts/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── services.py
│   │   └── tests/
│   │       ├── __init__.py
│   │       ├── test_models.py
│   │       ├── test_serializers.py
│   │       ├── test_services.py
│   │       ├── test_views.py
│   │       └── test_permissions.py
│   │
│   ├── providers/
│   │   └── tests/
│   │       ├── test_models.py
│   │       ├── test_services.py
│   │       └── test_views.py
│   │
│   ├── services/
│   │   └── tests/
│   │       ├── test_models.py
│   │       ├── test_serializers.py
│   │       └── test_views.py
│   │
│   ├── bookings/
│   │   └── tests/
│   │       ├── test_models.py
│   │       ├── test_serializers.py
│   │       ├── test_services.py
│   │       ├── test_views.py
│   │       ├── test_availability.py
│   │       ├── test_permissions.py
│   │       └── test_concurrency.py
│   │
│   └── notifications/
│       └── tests/
│           ├── test_services.py
│           └── test_tasks.py
│
├── tests/
│   ├── conftest.py
│   ├── factories/
│   ├── integration/
│   ├── api/
│   ├── security/
│   └── utils/
│
├── pytest.ini
└── pyproject.toml
```

This is a recommended structure. Actual Django app names and module boundaries should follow the implemented backend architecture.

### 4.1 App-Level Tests

Each Django application should contain tests for its own functionality.

Examples:

- `accounts/tests/` — authentication and account behavior.
- `providers/tests/` — provider management.
- `services/tests/` — service management.
- `bookings/tests/` — booking and availability.
- `notifications/tests/` — notification behavior.

### 4.2 Shared Tests

The root `tests/` directory should contain cross-application testing utilities and tests.

Examples:

- Shared fixtures.
- Integration scenarios.
- API contract tests.
- Security tests.
- Common factories.

Avoid placing every test in the root directory when it belongs clearly to a Django application.

---

## 5. Backend Test Naming

Use descriptive filenames beginning with `test_`.

Examples:

```text
test_models.py
test_services.py
test_serializers.py
test_views.py
test_permissions.py
test_availability.py
test_concurrency.py
```

Test functions should describe expected behavior.

```python
def test_customer_can_create_booking():
    pass


def test_customer_cannot_cancel_another_customers_booking():
    pass


def test_overlapping_active_booking_is_rejected():
    pass
```

Avoid generic test names such as `test_1` or `test_function`.

---

## 6. Backend Shared Fixtures

Shared pytest fixtures should be defined in `conftest.py`.

Example:

```python
import pytest


@pytest.fixture
def customer(db, django_user_model):
    return django_user_model.objects.create_user(
        email="customer@example.test",
        password="test-password",
    )


@pytest.fixture
def provider(db, django_user_model):
    return django_user_model.objects.create_user(
        email="provider@example.test",
        password="test-password",
    )
```

This example assumes an email-based user model and a compatible `create_user` method. Adapt it to the actual implementation.

### Fixture Guidelines

- Keep fixtures focused.
- Avoid overly complicated fixture chains.
- Use factories for complex object relationships.
- Avoid storing sensitive test credentials in shared production configuration.
- Prefer synthetic test data.
- Use function-scoped fixtures by default when isolation matters.

---

## 7. Frontend Test Organization

The Angular application should organize tests alongside their components and services.

### Recommended Directory Structure

```text
pellora-front/
└── src/
    └── app/
        ├── core/
        │   ├── auth/
        │   │   ├── auth.service.ts
        │   │   └── auth.service.spec.ts
        │   ├── interceptors/
        │   │   ├── auth.interceptor.ts
        │   │   └── auth.interceptor.spec.ts
        │   └── guards/
        │       ├── auth.guard.ts
        │       └── auth.guard.spec.ts
        │
        ├── shared/
        │   ├── components/
        │   └── pipes/
        │
        ├── features/
        │   ├── bookings/
        │   │   ├── components/
        │   │   │   ├── booking-form.component.ts
        │   │   │   └── booking-form.component.spec.ts
        │   │   ├── pages/
        │   │   │   ├── booking-list.page.ts
        │   │   │   └── booking-list.page.spec.ts
        │   │   └── services/
        │   │       ├── booking.service.ts
        │   │       └── booking.service.spec.ts
        │   │
        │   ├── providers/
        │   ├── services/
        │   └── profile/
        │
        └── app.component.spec.ts
```

The structure follows Angular's feature-based architecture.

### 7.1 Component Tests

Component tests should be located next to their corresponding component.

Example:

```text
booking-form.component.ts
booking-form.component.spec.ts
```

### 7.2 Service Tests

Service tests should be located next to the service implementation.

Example:

```text
booking.service.ts
booking.service.spec.ts
```

### 7.3 Shared Testing Utilities

Common test helpers may be maintained in a dedicated testing directory.

Example:

```text
src/
└── testing/
    ├── test-data.ts
    ├── test-helpers.ts
    └── mock-providers.ts
```

Only genuinely reusable utilities should be placed there.

---

## 8. Frontend Test Naming

Angular convention uses `.spec.ts` for test files.

Examples:

```text
booking-form.component.spec.ts
booking.service.spec.ts
auth.guard.spec.ts
auth.interceptor.spec.ts
provider-list.component.spec.ts
```

Test descriptions should communicate expected behavior.

```typescript
it('should display booking details', () => {
  // Test implementation
});

it('should show a validation error for an invalid date', () => {
  // Test implementation
});
```

---

## 9. Mobile Test Organization

Flutter tests should be maintained in the `test/` directory.

### Recommended Directory Structure

```text
pellora-app/
├── lib/
│   ├── core/
│   ├── features/
│   │   ├── authentication/
│   │   ├── bookings/
│   │   ├── providers/
│   │   └── profile/
│   └── main.dart
│
├── test/
│   ├── core/
│   │   ├── network/
│   │   └── storage/
│   │
│   ├── features/
│   │   ├── authentication/
│   │   │   ├── auth_repository_test.dart
│   │   │   └── login_screen_test.dart
│   │   │
│   │   ├── bookings/
│   │   │   ├── booking_repository_test.dart
│   │   │   ├── booking_provider_test.dart
│   │   │   └── booking_screen_test.dart
│   │   │
│   │   └── providers/
│   │
│   └── helpers/
│       ├── test_helpers.dart
│       └── mock_dependencies.dart
│
├── integration_test/
│   ├── authentication_flow_test.dart
│   └── booking_flow_test.dart
│
└── pubspec.yaml
```

### 9.1 Unit Tests

Test business logic, repositories, providers, and utilities.

### 9.2 Widget Tests

Test individual screens and widgets.

### 9.3 Integration Tests

Maintain complete device-level workflows in `integration_test/`.

---

## 10. Mobile Test Naming

Use descriptive filenames ending in `_test.dart`.

Examples:

```text
booking_repository_test.dart
booking_provider_test.dart
booking_screen_test.dart
login_screen_test.dart
authentication_flow_test.dart
booking_flow_test.dart
```

Test descriptions should use clear behavior-oriented language.

```dart
test('returns an error when booking data is invalid', () {
  // Test implementation
});
```

---

## 11. End-to-End Test Organization

Browser end-to-end tests should be organized by feature or user journey.

If Playwright is maintained in `pellora-front`, a recommended structure is:

```text
pellora-front/
└── e2e/
    ├── authentication/
    │   ├── registration.spec.ts
    │   └── login.spec.ts
    │
    ├── customer/
    │   ├── service-discovery.spec.ts
    │   ├── booking-creation.spec.ts
    │   └── booking-cancellation.spec.ts
    │
    ├── provider/
    │   ├── service-management.spec.ts
    │   ├── availability-management.spec.ts
    │   └── booking-management.spec.ts
    │
    └── fixtures/
        ├── test-accounts.ts
        └── test-data.ts
```

### E2E Guidelines

- Use dedicated test accounts.
- Avoid dependence on test execution order.
- Keep workflows independent where practical.
- Use stable selectors.
- Clean up created records.
- Capture screenshots and traces on failure where appropriate.

---

## 12. Test Configuration Files

Each repository should maintain its testing configuration close to its application configuration.

| Repository | Configuration |
|---|---|
| Backend | `pytest.ini` or `pyproject.toml` |
| Frontend | Angular workspace test configuration |
| Mobile | `pubspec.yaml` and Flutter test configuration |
| Playwright | `playwright.config.ts` |

Configuration should define:

- Test discovery.
- Environment variables.
- Test timeouts.
- Coverage settings.
- Reporting.
- Test execution options.

Avoid duplicating configuration unnecessarily.

---

## 13. Test Categories and Markers

Backend pytest tests may use markers to separate categories.

Example:

```python
import pytest


@pytest.mark.unit
def test_booking_price_calculation():
    pass


@pytest.mark.integration
def test_booking_creation_with_database():
    pass


@pytest.mark.security
def test_customer_cannot_access_another_customers_booking():
    pass


@pytest.mark.slow
def test_concurrent_booking_requests():
    pass
```

Register custom markers in the pytest configuration.

Example:

```ini
[pytest]
DJANGO_SETTINGS_MODULE = config.settings.test
python_files = test_*.py
addopts = -ra
markers =
    unit: Unit tests
    integration: Integration tests
    security: Security tests
    slow: Tests that take longer to execute
```

The actual Django settings module should match the backend project structure.

---

## 14. Shared Test Utilities

Shared test utilities should be maintained in clearly defined locations.

Examples include:

- Test factories.
- Common fixtures.
- Authentication helpers.
- API response assertions.
- Date and timezone helpers.
- Mock external services.
- Test database utilities.

### Guidelines

- Keep helpers small and focused.
- Use descriptive names.
- Avoid excessive abstraction.
- Do not hide important test behavior inside complex utilities.
- Document helpers when their behavior is not obvious.

---

## 15. Test Execution by Repository

### Backend

Run all tests:

```bash
pytest
```

Run one application:

```bash
pytest apps/bookings/tests/
```

Run one test file:

```bash
pytest apps/bookings/tests/test_services.py
```

Run a selected category:

```bash
pytest -m unit
```

### Frontend

Run Angular tests:

```bash
ng test
```

Run browser end-to-end tests:

```bash
npx playwright test
```

Run a specific Playwright test:

```bash
npx playwright test e2e/customer/booking-creation.spec.ts
```

### Mobile

Run all Flutter tests:

```bash
flutter test
```

Run one test file:

```bash
flutter test test/features/bookings/booking_repository_test.dart
```

Run integration tests:

```bash
flutter test integration_test
```

Commands should be adjusted to match the actual scripts and configuration of each repository.

---

## 16. CI/CD Test Organization

GitHub Actions workflows should execute tests according to repository ownership and dependencies.

Suggested organization:

| Workflow | Responsibility |
|---|---|
| Backend CI | Python linting and Django tests |
| Frontend CI | Angular linting, tests, and build |
| Mobile CI | Flutter analysis, tests, and build validation |
| E2E CI | Browser workflow validation |
| Security CI | Dependency and security checks |

Tests should be grouped so that failures can be traced to the responsible component.

Cross-repository tests should run only after required services and application versions are available.

---

## 17. Test Reports and Artifacts

CI should retain useful test reports.

Potential artifacts include:

- Test execution reports.
- Code coverage reports.
- Playwright screenshots.
- Playwright traces.
- Flutter test output.
- Build logs.
- Failure diagnostics.

### Retention Guidelines

- Avoid retaining sensitive test data.
- Restrict access to private reports.
- Define artifact retention periods.
- Remove unnecessary artifacts.
- Never publish secrets in test reports.

---

## 18. Recommended Test Organization Checklist

### Backend

- [ ] Django application tests are grouped by app.
- [ ] Test filenames follow pytest conventions.
- [ ] Shared fixtures are centralized appropriately.
- [ ] Factories are available for complex test data.
- [ ] Unit and integration tests can run separately.
- [ ] Security tests are organized clearly.
- [ ] PostgreSQL-specific tests use PostgreSQL.

### Frontend

- [ ] Component tests are next to components.
- [ ] Service tests are next to services.
- [ ] Shared test helpers are centralized.
- [ ] Feature tests follow feature boundaries.
- [ ] E2E tests are separated from unit tests.

### Mobile

- [ ] Tests mirror the feature structure.
- [ ] Unit and widget tests are organized clearly.
- [ ] Integration tests are separated.
- [ ] Shared test helpers are reusable.
- [ ] Platform-specific tests are identifiable.

### CI/CD

- [ ] Test workflows are separated appropriately.
- [ ] Test reports are generated.
- [ ] Failure artifacts are retained securely.
- [ ] Test commands are documented.
- [ ] Environment configuration is consistent.

---

## 19. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Testing Standards](testing-standards.md)
- [Test Data Management](test-data-management.md)
- [Test Automation](test-automation.md)
- [Regression Testing](regression-testing.md)
- [End-to-End Testing](end-to-end-testing.md)
- [API Testing](api-testing.md)
- [Performance Testing](performance-testing.md)
- [Accessibility Testing](accessibility-testing.md)
- [Compatibility Testing](compatibility-testing.md)
- [User Acceptance Testing](user-acceptance-testing.md)
- [Bug Reporting and Defect Management](bug-reporting-and-defect-management.md)
- [Release Quality Assurance](release-quality-assurance.md)
- [Testing Checklist](testing-checklist.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Frontend Testing Strategy](../frontend/testing-strategy.md)
- [Mobile Testing Strategy](../mobile/testing-strategy.md)

---

## 20. Maintenance

Review this document when:

- Repository structures change.
- New applications or modules are introduced.
- Testing frameworks change.
- Test suites become difficult to maintain.
- CI/CD workflows are reorganized.
- New testing categories are introduced.

The goal is to maintain a predictable test structure that supports Pellora's growth without introducing unnecessary complexity.