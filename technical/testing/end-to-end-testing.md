# Pellora End-to-End Testing

## 1. Purpose

This document defines the end-to-end (E2E) testing strategy for Pellora.

End-to-end testing validates complete application workflows from the user's perspective. It verifies that different application components work together correctly, including:

- Angular frontend.
- Django REST backend.
- PostgreSQL database.
- Authentication and authorization.
- External integrations.
- Flutter mobile application, where applicable.

The primary objective is to ensure that customers and providers can complete important business workflows reliably.

---

## 2. Scope

E2E testing covers complete workflows across Pellora.

| Application | E2E Testing Focus |
|---|---|
| Web frontend | Browser-based customer and provider workflows |
| Backend | API and database integration |
| Mobile application | Complete Flutter application workflows |
| External integrations | Email, push notifications, and other enabled services |
| Cross-application | Backend integration with web and mobile clients |

Playwright is the primary tool for browser-based E2E testing.

Flutter's `integration_test` package is used for mobile application integration workflows.

Backend API integration tests complement these tools.

---

## 3. E2E Testing Architecture

Pellora's E2E tests should validate the complete application flow.

```mermaid
flowchart TD
    A["E2E Test Runner"] --> B["Angular or Flutter Client"]
    B --> C["Django REST API"]
    C --> D["Business Logic"]
    D --> E["PostgreSQL"]

    C --> F["Notification Services"]
    F --> G["Mock or Sandbox Integrations"]

    E --> H["Verify Persisted Data"]
    G --> I["Verify Integration Events"]
```

The E2E environment should use:

- A dedicated test database.
- Test-specific configuration.
- Synthetic user accounts.
- Controlled provider and service records.
- Mocked or sandbox external integrations.
- HTTPS where required by the test environment.

Avoid executing ordinary automated E2E tests against production.

---

## 4. E2E Testing Principles

### 4.1 Test Real User Journeys

E2E tests should represent workflows that actual customers and providers perform.

### 4.2 Validate Observable Behavior

Tests should verify visible application behavior and important persisted state.

### 4.3 Use Independent Test Data

Each test should create or receive its own required data.

### 4.4 Avoid Implementation Dependencies

Tests should not depend unnecessarily on internal implementation details.

For example, browser tests should generally interact with the application through visible UI elements and stable selectors rather than private component internals.

### 4.5 Keep E2E Tests Focused

E2E tests are slower and more expensive than unit tests.

Automate critical user journeys instead of duplicating every unit-level scenario.

---

## 5. Customer E2E Workflows

Customer workflows are a primary testing priority.

### 5.1 Customer Registration

Validate:

1. Open the registration page.
2. Enter required information.
3. Submit the registration form.
4. Verify successful account creation.
5. Verify the expected verification flow.
6. Confirm appropriate error handling for invalid information.

Test additional scenarios:

- Existing email address.
- Invalid email.
- Missing required fields.
- Weak password.
- Password mismatch.
- Verification failure.

The exact registration and verification steps must follow the implemented authentication workflow.

### 5.2 Customer Login

Validate:

1. Open the login page.
2. Enter valid credentials.
3. Submit the form.
4. Verify successful authentication.
5. Confirm navigation to the expected page.
6. Verify authenticated content is displayed.

Also test invalid credentials and expired sessions.

### 5.3 Service Discovery

Validate:

1. Open the service discovery page.
2. Browse available services.
3. Apply supported filters.
4. Open a service.
5. Verify service information.
6. Navigate to available providers.

Test:

- Empty results.
- Inactive services.
- Missing images.
- Search failures.
- Pagination, if supported.

### 5.4 Provider Selection

Validate:

1. Select a service.
2. View eligible providers.
3. Open a provider profile.
4. Review available services and locations.
5. Select the desired provider.

Verify that the selected provider is eligible for the selected service.

### 5.5 Booking Creation

Booking creation is one of Pellora's most important E2E workflows.

```mermaid
flowchart TD
    A["Customer Login"] --> B["Select Service"]
    B --> C["Select Provider"]
    C --> D["Select Booking Location"]
    D --> E["Select Date"]
    E --> F["Select Available Time"]
    F --> G["Review Booking"]
    G --> H["Submit Booking"]
    H --> I["Verify Booking Details"]
```

Validate:

- Service selection.
- Provider selection.
- Location selection.
- Date selection.
- Available time selection.
- Required information.
- Booking submission.
- Booking confirmation or request state.
- Booking details.

The booking may initially have `requested` or `confirmed` status depending on the configured business workflow.

Do not assume that every booking is automatically confirmed.

### 5.6 Booking Cancellation

Validate:

1. Customer opens their bookings.
2. Selects an eligible booking.
3. Requests cancellation.
4. Confirms the cancellation where required.
5. Receives the updated booking status.
6. Sees the correct booking details.

Verify that the backend applies the configured cancellation rules.

### 5.7 Booking History

Validate:

- Current bookings.
- Past bookings.
- Cancelled bookings.
- Completed bookings.
- No-show bookings.
- Booking detail navigation.

Verify that customers cannot access another customer's booking information.

---

## 6. Provider E2E Workflows

Provider workflows should validate the management of services, availability, and bookings.

### 6.1 Provider Login

Validate provider authentication and dashboard access.

Verify that customer-only screens or unauthorized resources are not exposed through provider access.

### 6.2 Provider Profile Management

Validate:

- Opening the provider profile.
- Viewing profile information.
- Editing supported fields.
- Saving changes.
- Verifying updated information.

### 6.3 Service Management

Validate:

- Creating a service.
- Updating service details.
- Updating price.
- Updating duration.
- Activating or deactivating a service.
- Viewing the service in the provider dashboard.

The exact available operations depend on implemented provider permissions.

### 6.4 Availability Management

Validate:

- Configuring working hours.
- Updating staff availability.
- Creating blocked periods.
- Updating existing availability.
- Viewing the resulting schedule.

Verify that customer-facing availability reflects backend changes.

### 6.5 Booking Management

Validate:

1. Provider opens the dashboard.
2. Provider views booking requests.
3. Provider opens a booking.
4. Provider performs an allowed action.
5. Booking status is updated.
6. Customer-facing booking information reflects the update.

Test supported transitions involving:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

### 6.6 Staff Management

If staff management is implemented, validate:

- Creating staff records.
- Updating staff information.
- Assigning supported permissions.
- Configuring availability.
- Viewing staff schedules.
- Restricting unauthorized operations.

---

## 7. Booking Location E2E Testing

Pellora supports three booking location types.

| Location | E2E Validation |
|---|---|
| `at_provider` | Provider location information |
| `at_customer_home` | Customer address information |
| `at_event_venue` | Event venue information |

Tests should verify:

- Correct location selection.
- Required location details.
- Location-specific validation.
- Correct booking summary.
- Correct API payload.
- Correct persisted booking information.

Do not assume that every provider supports all three location types.

---

## 8. Availability and Scheduling E2E Testing

Scheduling behavior must be tested across the complete booking workflow.

Important scenarios include:

- Available appointment selection.
- Unavailable appointment rejection.
- Provider working hours.
- Staff working hours.
- Blocked time periods.
- Existing bookings.
- Appointment duration.
- Back-to-back appointments.
- Timezone conversion.
- Booking conflict handling.

### Concurrent Booking Scenario

A critical scenario involves two customers attempting to reserve the same staff member and overlapping time.

Expected behavior:

1. Both customers may initially see the same available slot.
2. Both submit booking requests.
3. The backend processes both requests.
4. Only a request that satisfies the booking conflict rules succeeds.
5. The conflicting request receives an appropriate response.
6. The database remains consistent.

This scenario should be coordinated using backend integration tests and PostgreSQL. A browser test alone is not sufficient to establish database-level concurrency guarantees.

---

## 9. Authentication and Authorization E2E Testing

Validate complete access-control workflows.

### Customer

- Customer can access their own bookings.
- Customer cannot access another customer's bookings.
- Customer cannot access provider-only functionality.

### Provider

- Provider can access permitted provider resources.
- Provider cannot modify another provider's resources.
- Provider actions respect staff and role permissions.

### Staff

- Staff access follows assigned permissions.
- Restricted operations are rejected.

### Administrator

- Administrative access follows configured administrative permissions.

Authorization must be enforced by the backend.

Angular route guards and Flutter navigation restrictions are user-experience controls, not security boundaries.

---

## 10. API Integration E2E Testing

Browser and mobile tests should validate important interactions with the real backend API.

Examples:

- Login API integration.
- Service discovery API.
- Provider profile API.
- Availability API.
- Booking creation API.
- Booking cancellation API.
- Booking status API.

Validate:

- Correct request payloads.
- Correct response data.
- Correct error handling.
- Correct authentication behavior.
- Correct persisted state.

Use the actual OpenAPI contract and backend implementation as the source of truth.

---

## 11. Notification E2E Testing

Notifications may be generated during important booking events.

Potential scenarios:

- Booking request notification.
- Booking confirmation notification.
- Booking cancellation notification.
- Appointment reminder.
- Provider notification.
- Customer notification.

### Testing Approach

Avoid depending on real email or push delivery for every E2E test.

Instead:

1. Execute the user workflow.
2. Verify the expected notification event was generated.
3. Verify the recipient and relevant payload.
4. Verify the notification state.
5. Use sandbox or controlled integration tests for actual delivery behavior.

The expected notification behavior must follow configured notification preferences and business rules.

---

## 12. Browser E2E Testing with Playwright

Playwright is the recommended browser automation framework.

### 12.1 Recommended Directory Structure

```text
pellora-front/
├── e2e/
│   ├── authentication/
│   │   ├── registration.spec.ts
│   │   └── login.spec.ts
│   │
│   ├── customer/
│   │   ├── service-discovery.spec.ts
│   │   ├── provider-selection.spec.ts
│   │   ├── booking-creation.spec.ts
│   │   ├── booking-cancellation.spec.ts
│   │   └── booking-history.spec.ts
│   │
│   ├── provider/
│   │   ├── provider-dashboard.spec.ts
│   │   ├── service-management.spec.ts
│   │   └── booking-management.spec.ts
│   │
│   ├── security/
│   │   └── access-control.spec.ts
│   │
│   └── fixtures/
│       └── test-fixtures.ts
│
└── playwright.config.ts
```

### 12.2 Playwright Configuration

Example:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',

  fullyParallel: true,

  forbidOnly: !!process.env.CI,

  retries: process.env.CI ? 1 : 0,

  reporter: process.env.CI
    ? 'github'
    : 'list',

  use: {
    baseURL:
      process.env.E2E_BASE_URL ??
      'http://localhost:4200',

    trace: 'retain-on-failure',

    screenshot: 'only-on-failure',

    video: 'retain-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
});
```

This is a starter configuration. Browser coverage, retry policies, and parallel execution should be adjusted to actual CI resources and application requirements.

### 12.3 Example Booking Test

```typescript
import { test, expect } from '@playwright/test';

test('customer can create a booking', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill(
    'customer@example.test'
  );

  await page.getByLabel('Password').fill(
    process.env.E2E_TEST_PASSWORD ?? ''
  );

  await page.getByRole('button', {
    name: 'Log in',
  }).click();

  await page.goto('/services');

  await expect(
    page.getByRole('heading', {
      name: 'Services',
    })
  ).toBeVisible();

  // Continue with service selection,
  // provider selection, and booking submission.
});
```

The example demonstrates the structure only. Actual selectors, routes, authentication behavior, and test-account setup must match the implemented application.

Never hardcode real credentials in test files.

### 12.4 Selector Guidelines

Prefer:

- Accessible roles.
- Labels.
- Visible text.
- Stable test IDs when necessary.

Avoid:

- Fragile CSS selectors.
- Deep DOM traversal.
- Generated element IDs.
- Timing-dependent selectors.

---

## 13. Mobile E2E Testing with Flutter

Flutter uses `integration_test` for application-level workflows.

### 13.1 Recommended Directory Structure

```text
pellora-app/
├── integration_test/
│   ├── authentication_flow_test.dart
│   ├── service_discovery_test.dart
│   ├── booking_creation_test.dart
│   ├── booking_cancellation_test.dart
│   ├── provider_workflow_test.dart
│   └── helpers/
│       └── integration_test_helpers.dart
│
└── pubspec.yaml
```

### 13.2 Example Integration Test

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

import 'package:pellora_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('application opens successfully', (tester) async {
    app.main();

    await tester.pumpAndSettle();

    expect(find.text('Pellora'), findsOneWidget);
  });
}
```

The example assumes the application displays the text `Pellora` on its initial screen. Adapt assertions to the actual application.

### 13.3 Mobile Testing Requirements

- Use dedicated test accounts.
- Configure the backend API endpoint for the test environment.
- Avoid production services.
- Control device permissions.
- Validate network failure handling.
- Verify navigation and state.
- Clean up test records.
- Run tests on supported platforms.

---

## 14. E2E Test Data Management

E2E tests require controlled backend records.

Recommended test entities:

- Test customers.
- Test providers.
- Test staff members.
- Test services.
- Test availability schedules.
- Test bookings.

### Requirements

- Use synthetic data.
- Create unique records when tests run in parallel.
- Avoid shared mutable records.
- Use controlled test passwords.
- Clean up temporary records.
- Avoid production data.
- Keep test data compatible with backend validation.

Refer to [Test Data Management](test-data-management.md) for detailed requirements.

---

## 15. E2E Test Environment

Maintain a dedicated environment for E2E testing.

Recommended configuration:

| Component | Configuration |
|---|---|
| Angular | Test frontend build or development server |
| Django | Test backend configuration |
| PostgreSQL | Dedicated test database |
| Authentication | Test credentials and tokens |
| Email | Mock or sandbox delivery |
| Push notifications | Mock or test integration |
| Storage | Test storage location |
| External APIs | Mock or sandbox services |

The environment should be reproducible and isolated from production.

---

## 16. E2E Testing in CI/CD

E2E tests should execute after required application services are available.

Suggested pipeline:

```mermaid
flowchart TD
    A["Pull Request"] --> B["Backend Tests"]
    A --> C["Frontend Tests"]

    B --> D["Build Applications"]
    C --> D

    D --> E["Start Test Environment"]
    E --> F["Initialize Test Data"]
    F --> G["Run E2E Tests"]

    G --> H["Collect Reports"]
    H --> I["Clean Up Environment"]
    I --> J["Publish Results"]
```

### CI Requirements

- Start backend and frontend services.
- Wait for health checks.
- Initialize the test database.
- Apply database migrations.
- Create synthetic test data.
- Execute E2E tests.
- Capture failure artifacts.
- Clean up temporary resources.

### Execution Frequency

| Stage | E2E Testing |
|---|---|
| Local development | Selected workflows |
| Pull request | Critical smoke workflows where practical |
| Main branch | Broader E2E suite |
| Staging | Full critical user journeys |
| Production | Health checks and carefully controlled smoke validation |

Production smoke checks must not create or modify real customer bookings.

---

## 17. E2E Failure Handling

When an E2E test fails:

1. Identify the failed workflow.
2. Review the test report.
3. Inspect screenshots and traces.
4. Check frontend logs.
5. Check backend logs.
6. Inspect relevant API responses.
7. Verify database state where appropriate.
8. Identify whether the failure is caused by application code, test data, or environment configuration.
9. Fix the root cause.
10. Re-run the affected workflow.

Do not automatically classify every E2E failure as an application defect.

---

## 18. E2E Test Prioritization

Prioritize tests based on business impact.

| Priority | Workflow |
|---|---|
| Critical | Customer authentication |
| Critical | Booking creation |
| Critical | Availability conflict prevention |
| Critical | Booking authorization |
| High | Booking cancellation |
| High | Provider booking management |
| High | Service discovery |
| Medium | Provider profile updates |
| Medium | Booking history |
| Medium | Notification event generation |
| Low | Nonessential visual details |

Priority should be reviewed as the product evolves.

---

## 19. E2E Testing Checklist

### Customer Workflows

- [ ] Registration works.
- [ ] Login works.
- [ ] Service discovery works.
- [ ] Provider selection works.
- [ ] Booking location selection works.
- [ ] Date and time selection works.
- [ ] Booking creation works.
- [ ] Booking details are displayed correctly.
- [ ] Booking cancellation works.
- [ ] Booking history works.

### Provider Workflows

- [ ] Provider login works.
- [ ] Provider dashboard loads.
- [ ] Service management works.
- [ ] Availability management works.
- [ ] Booking requests are displayed.
- [ ] Supported booking actions work.
- [ ] Provider ownership restrictions are enforced.

### Technical Validation

- [ ] Backend APIs respond correctly.
- [ ] Database records are persisted correctly.
- [ ] Timezone behavior is correct.
- [ ] Booking conflicts are prevented.
- [ ] Notifications are generated correctly.
- [ ] Authentication is enforced.
- [ ] Authorization is enforced.

### Automation

- [ ] Playwright is configured.
- [ ] Flutter integration tests are configured.
- [ ] Test data is isolated.
- [ ] CI workflows execute required tests.
- [ ] Failure artifacts are available.
- [ ] Cleanup procedures are implemented.
- [ ] Tests avoid production data.

---

## 20. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Testing Standards](testing-standards.md)
- [Test Organization](test-organization.md)
- [Test Data Management](test-data-management.md)
- [Test Automation](test-automation.md)
- [Regression Testing](regression-testing.md)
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
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Authentication and Authorization](../security/authentication-and-authorization.md)

---

## 21. Maintenance

Review this document when:

- New customer workflows are introduced.
- Provider functionality changes.
- Booking rules change.
- API contracts change.
- Mobile application workflows expand.
- New external integrations are introduced.
- Test environments or automation tools change.

E2E testing should focus on protecting the complete customer and provider experience while remaining reliable, maintainable, and efficient.