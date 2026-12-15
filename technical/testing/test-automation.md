# Pellora Test Automation

## 1. Purpose

This document defines the strategy, standards, tools, and workflows for automating tests across Pellora.

Test automation helps ensure that application changes do not introduce unexpected defects and that important business workflows continue to function correctly.

The objectives are to:

- Automate repetitive testing activities.
- Detect defects early in development.
- Validate business rules consistently.
- Reduce manual regression effort.
- Improve CI/CD reliability.
- Support independent testing across repositories.
- Provide fast and actionable feedback to developers.

---

## 2. Scope

Test automation applies to all Pellora application repositories.

| Repository | Technology | Automation Tools |
|---|---|---|
| `pellora-back` | Django, Python | pytest, pytest-django |
| `pellora-front` | Angular, TypeScript | Angular testing tools, Playwright |
| `pellora-app` | Flutter, Dart | Flutter Test, integration_test |
| `pellora-docs` | Markdown | Markdown and link validation tools |

GitHub Actions is the primary CI automation platform.

The automation architecture should remain independent of any particular hosting provider.

---

## 3. Automation Principles

### 3.1 Automate High-Value Tests First

Prioritize workflows that are business-critical, frequently used, or likely to break.

Examples:

- Authentication.
- Booking creation.
- Availability validation.
- Booking cancellation.
- Provider booking management.
- Permission enforcement.
- API validation.

### 3.2 Keep Tests Deterministic

Automated tests should produce predictable results.

Avoid:

- Dependence on real external services.
- Uncontrolled system time.
- Shared mutable test data.
- Random test execution dependencies.
- Unnecessary network calls.

### 3.3 Prefer the Appropriate Test Level

Use unit tests for isolated logic, integration tests for component interactions, and end-to-end tests for complete user journeys.

Do not automate every scenario through expensive browser or device tests.

### 3.4 Maintain Test Independence

Tests should execute independently and should not depend on execution order.

### 3.5 Make Failures Actionable

Automation should provide enough information to identify:

- Which test failed.
- What behavior was expected.
- What actually happened.
- Which application component was involved.
- Relevant logs or failure artifacts.

---

## 4. Automation Architecture

Pellora uses a distributed testing architecture.

Each application repository owns its component-level tests, while cross-application workflows validate the complete system.

```mermaid
flowchart TD
    A["Developer Commit / Pull Request"] --> B["GitHub Actions"]

    B --> C["Backend Tests"]
    B --> D["Frontend Tests"]
    B --> E["Mobile Tests"]
    B --> F["Code Quality Checks"]

    C --> G["Integration Validation"]
    D --> G
    E --> G

    G --> H["End-to-End Tests"]
    H --> I["Test Reports"]
    I --> J["Pull Request Feedback"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Backend automation | Validate API, models, services, permissions, and business rules |
| Frontend automation | Validate Angular components, services, forms, and browser behavior |
| Mobile automation | Validate Flutter logic, widgets, and device workflows |
| E2E automation | Validate complete customer and provider journeys |
| CI automation | Execute tests and report results |
| Documentation automation | Validate documentation structure and links |

---

## 5. Backend Test Automation

The backend uses pytest and pytest-django.

### 5.1 Automated Test Categories

| Category | Purpose |
|---|---|
| Unit | Validate individual functions and services |
| Model | Validate model behavior and constraints |
| Serializer | Validate input and output serialization |
| API | Validate REST endpoints |
| Permission | Validate access control |
| Integration | Validate interactions between backend components |
| Database | Validate PostgreSQL behavior |
| Concurrency | Validate simultaneous booking operations |
| Security | Validate security-related behavior |

### 5.2 Execution Commands

Run all backend tests:

```bash
pytest
```

Run a specific application:

```bash
pytest apps/bookings/tests/
```

Run tests by category:

```bash
pytest -m unit
```

Run tests with coverage:

```bash
pytest --cov=apps --cov-report=term-missing
```

Coverage configuration should exclude generated code and other files that do not represent meaningful application behavior.

### 5.3 Backend Automation Requirements

Automated backend tests should validate:

- Authentication and authorization.
- Customer and provider ownership.
- Booking lifecycle transitions.
- Availability calculations.
- Overlapping booking prevention.
- Pricing calculations.
- Location validation.
- API response contracts.
- Notification triggering.
- Database integrity.

Concurrency tests involving PostgreSQL exclusion constraints must execute against PostgreSQL.

SQLite or mocked database tests cannot replace this validation.

---

## 6. Frontend Test Automation

The Angular frontend uses its configured Angular testing framework and Playwright for browser-level tests.

### 6.1 Automated Test Categories

| Category | Purpose |
|---|---|
| Component | Validate UI components |
| Service | Validate API and application services |
| Form | Validate form behavior |
| Routing | Validate navigation and route configuration |
| State | Validate state transitions |
| Integration | Validate interactions between frontend components |
| E2E | Validate complete browser workflows |

### 6.2 Execution Commands

Run Angular tests:

```bash
ng test
```

Run a production build:

```bash
ng build
```

Run Playwright tests:

```bash
npx playwright test
```

Run a specific browser test:

```bash
npx playwright test e2e/customer/booking-creation.spec.ts
```

### 6.3 Frontend Automation Requirements

Automated tests should validate:

- Login and logout.
- Registration and account verification.
- Service discovery.
- Provider selection.
- Availability display.
- Booking form validation.
- Booking creation.
- Booking cancellation.
- Provider booking management.
- API error handling.
- Loading and empty states.
- Protected navigation.

The frontend must not independently determine whether a booking is valid or available. The backend remains authoritative.

---

## 7. Mobile Test Automation

The Flutter application uses Flutter Test and `integration_test`.

### 7.1 Automated Test Categories

| Category | Purpose |
|---|---|
| Unit | Validate application logic |
| Widget | Validate individual widgets and screens |
| Repository | Validate data access behavior |
| State management | Validate Riverpod providers |
| Integration | Validate complete application workflows |
| Platform | Validate platform-specific behavior where necessary |

### 7.2 Execution Commands

Run static analysis:

```bash
flutter analyze
```

Run all tests:

```bash
flutter test
```

Run a specific test:

```bash
flutter test test/features/bookings/booking_repository_test.dart
```

Run integration tests:

```bash
flutter test integration_test
```

### 7.3 Mobile Automation Requirements

Automated tests should validate:

- Authentication.
- Token storage and session behavior.
- Service discovery.
- Provider selection.
- Booking creation.
- Booking details.
- Booking cancellation.
- Notification handling.
- Network failure handling.
- Offline and recovery behavior.
- Navigation and screen state.

Device-specific tests should be selected based on supported platforms and actual application requirements.

---

## 8. End-to-End Automation

End-to-end automation validates complete workflows across the application.

Playwright should be used for automated browser workflows.

### 8.1 Customer Booking Workflow

```mermaid
flowchart TD
    A["Open Pellora"] --> B["Log In"]
    B --> C["Browse Services"]
    C --> D["Select Provider"]
    D --> E["Choose Location"]
    E --> F["Select Date"]
    F --> G["Select Available Time"]
    G --> H["Submit Booking"]
    H --> I["Verify Booking Details"]
```

### 8.2 Provider Management Workflow

```mermaid
flowchart TD
    A["Provider Login"] --> B["Open Dashboard"]
    B --> C["View Booking Requests"]
    C --> D["Open Booking"]
    D --> E["Confirm or Reject"]
    E --> F["Verify Updated Status"]
```

The actual provider workflow must follow the implemented booking lifecycle and supported status transitions.

### 8.3 E2E Automation Requirements

- Use dedicated test accounts.
- Use controlled test data.
- Avoid production environments.
- Verify important API-backed state changes.
- Capture useful failure diagnostics.
- Clean up temporary records.
- Avoid brittle selectors.
- Keep tests independent.

---

## 9. API Test Automation

API tests should validate the backend REST interface independently of the frontend and mobile clients.

### 9.1 Important API Scenarios

- Successful authentication.
- Invalid authentication.
- Expired token.
- Missing required fields.
- Invalid field values.
- Unauthorized resource access.
- Booking creation.
- Booking cancellation.
- Availability conflicts.
- Invalid status transitions.
- Pagination and filtering.
- Error response structure.

### 9.2 Contract Validation

API responses should remain consistent with the documented OpenAPI specification.

When API contracts change:

1. Update backend serializers and views.
2. Update OpenAPI documentation.
3. Update frontend and mobile API models.
4. Update automated tests.
5. Verify compatibility with existing clients.

---

## 10. Automation of Booking Business Rules

Booking is a critical Pellora workflow and deserves dedicated automated coverage.

### 10.1 Booking Statuses

Automate validation for:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Test valid and invalid transitions according to the implemented state-transition rules.

### 10.2 Booking Locations

Automate validation for:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Verify that required location information is present for each supported location type.

### 10.3 Availability

Automate scenarios involving:

- Provider working hours.
- Staff schedules.
- Blocked periods.
- Existing appointments.
- Appointment duration.
- Timezone conversion.
- Overlapping bookings.
- Concurrent booking requests.

The backend must enforce all booking rules.

---

## 11. Mocking External Dependencies

Automated tests should not depend unnecessarily on live external services.

Mock or isolate:

- Email delivery.
- Push notification delivery.
- WhatsApp integrations.
- Maps services.
- Payment services when introduced.
- External HTTP APIs.

### Mocking Guidelines

- Mock external boundaries, not core business logic.
- Verify that the correct request or notification is generated.
- Test success and failure responses.
- Keep mock behavior realistic.
- Use sandbox environments for integration tests that require real provider behavior.

Do not rely exclusively on mocks to validate external integration compatibility.

---

## 12. Test Automation in GitHub Actions

GitHub Actions should execute automated tests when code is pushed or a pull request is opened or updated.

### 12.1 Backend Workflow Example

```yaml
name: Backend CI

on:
  push:
    branches:
      - main
      - develop
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: pellora_test
          POSTGRES_USER: pellora
          POSTGRES_PASSWORD: test-password
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U pellora"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt

      - name: Run tests
        env:
          DATABASE_URL: postgresql://pellora:test-password@localhost:5432/pellora_test
          DJANGO_SETTINGS_MODULE: config.settings.test
        run: |
          pytest
```

This is an illustrative workflow. Pin actions to reviewed commit SHAs in production workflows, and align Python, PostgreSQL, dependency installation, and settings with the actual backend configuration.

### 12.2 Frontend Workflow Example

```yaml
name: Frontend CI

on:
  push:
    branches:
      - main
      - develop
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test -- --watch=false

      - name: Build application
        run: npm run build
```

Adapt the test and build scripts to the actual Angular workspace configuration.

### 12.3 Mobile Workflow Example

```yaml
name: Mobile CI

on:
  push:
    branches:
      - main
      - develop
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Install dependencies
        run: flutter pub get

      - name: Analyze
        run: flutter analyze

      - name: Run tests
        run: flutter test
```

Pin actions to reviewed commit SHAs and select a Flutter version compatible with the project.

---

## 13. Test Execution Strategy

Not every test needs to run at the same stage.

A recommended execution strategy is:

| Stage | Tests |
|---|---|
| Local development | Relevant unit and component tests |
| Commit validation | Linting and focused tests |
| Pull request | Relevant unit and integration suites |
| Main branch | Complete repository test suites |
| Staging | Cross-application integration and E2E tests |
| Release validation | Regression, security, and release checks |

The exact execution sequence should balance feedback speed, reliability, and infrastructure cost.

---

## 14. Parallel Test Execution

Parallel execution can reduce overall testing time.

However, tests must be designed to avoid shared mutable state.

### Requirements

- Use isolated test databases or schemas.
- Avoid shared mutable test accounts.
- Generate unique test records.
- Avoid fixed resource names across parallel workers.
- Ensure cleanup does not affect other workers.
- Account for database connection limits.

Concurrency tests should deliberately coordinate competing requests rather than relying on accidental parallel execution.

---

## 15. Flaky Test Management

A flaky test produces inconsistent results without a relevant application change.

Common causes include:

- Timing assumptions.
- Shared test data.
- Race conditions.
- Unstable external services.
- Incomplete cleanup.
- Environment differences.
- Uncontrolled system time.

### Resolution Process

1. Identify the unstable test.
2. Collect execution logs and failure artifacts.
3. Reproduce the failure.
4. Identify the underlying cause.
5. Fix the test or application behavior.
6. Execute the test repeatedly.
7. Confirm stable results.
8. Document any remaining known limitations.

Do not permanently ignore failing tests by adding broad retry behavior.

Retries may help diagnose transient infrastructure failures, but should not hide real defects.

---

## 16. Test Reports and Notifications

Automation should produce useful reports.

Recommended information includes:

- Total tests executed.
- Passed tests.
- Failed tests.
- Skipped tests.
- Execution duration.
- Coverage information.
- Failure details.
- Relevant screenshots and traces.

CI failures should be visible through pull request checks.

Avoid exposing credentials, access tokens, personal information, or sensitive test payloads in reports.

---

## 17. Code Coverage

Coverage reports help identify untested code.

They should be used as diagnostic information rather than the sole measure of quality.

Important areas for Pellora include:

- Booking services.
- Availability calculations.
- Permission checks.
- Authentication.
- API validation.
- Pricing logic.
- Timezone conversion.
- Error handling.

Critical business rules deserve meaningful tests even when overall coverage is already high.

Coverage targets should be established from actual project maturity and risk.

---

## 18. Automation Maintenance

Automated tests are part of the application codebase and require ongoing maintenance.

Review automation when:

- Business rules change.
- API contracts change.
- Database models change.
- Angular components change.
- Flutter screens change.
- Dependencies are upgraded.
- CI workflows change.
- External integrations are introduced.

Remove obsolete tests and update affected fixtures when functionality is replaced.

---

## 19. Automation Checklist

### Backend

- [ ] pytest is configured.
- [ ] Django tests execute independently.
- [ ] API tests cover important endpoints.
- [ ] Permission tests cover ownership.
- [ ] Booking lifecycle tests are present.
- [ ] Availability tests are present.
- [ ] PostgreSQL concurrency tests are present.
- [ ] External dependencies are appropriately isolated.

### Frontend

- [ ] Angular tests execute in CI.
- [ ] Component tests cover important UI behavior.
- [ ] Service tests cover API interactions.
- [ ] Form validation is tested.
- [ ] Authentication behavior is tested.
- [ ] Playwright E2E tests cover critical journeys.

### Mobile

- [ ] Flutter analysis executes in CI.
- [ ] Unit tests are present.
- [ ] Widget tests cover important screens.
- [ ] Repository behavior is tested.
- [ ] Integration tests cover critical workflows.
- [ ] Platform-specific behavior is tested where necessary.

### CI/CD

- [ ] Tests run on pull requests.
- [ ] Failed tests block required checks.
- [ ] Test reports are available.
- [ ] Test data is isolated.
- [ ] Secrets are protected.
- [ ] Flaky tests are tracked.
- [ ] Automation dependencies are maintained.

---

## 20. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Testing Standards](testing-standards.md)
- [Test Organization](test-organization.md)
- [Test Data Management](test-data-management.md)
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
- [GitHub Actions](../devops/github-actions.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Frontend Testing Strategy](../frontend/testing-strategy.md)
- [Mobile Testing Strategy](../mobile/testing-strategy.md)

---

## 21. Maintenance

Review this document whenever testing frameworks, application architecture, or CI/CD workflows change.

The goal is to maintain reliable, maintainable, and efficient automation that protects Pellora's critical business workflows across backend, web, and mobile applications.