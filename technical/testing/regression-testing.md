# Pellora Regression Testing

## 1. Purpose

This document defines the regression testing strategy for Pellora.

Regression testing ensures that changes to existing functionality do not unintentionally break previously working features.

It is particularly important for Pellora because customer bookings, provider schedules, availability calculations, authentication, and notifications are interconnected.

The objectives are to:

- Detect defects introduced by code changes.
- Protect existing business workflows.
- Validate critical functionality after updates.
- Reduce release-related risks.
- Maintain compatibility between backend, web, and mobile applications.
- Ensure previously resolved defects do not reappear.

---

## 2. Scope

Regression testing applies to all Pellora repositories.

| Repository | Regression Testing Focus |
|---|---|
| `pellora-back` | APIs, business rules, database behavior, permissions |
| `pellora-front` | Customer and provider workflows, UI behavior, API integration |
| `pellora-app` | Mobile workflows, navigation, state, API integration |
| `pellora-docs` | Documentation consistency and broken references |

Regression testing should cover:

- Authentication and authorization.
- Customer and provider management.
- Service discovery.
- Booking creation and management.
- Availability and scheduling.
- Booking status transitions.
- Location handling.
- Notifications.
- API contracts.
- Data integrity.
- Security-sensitive behavior.
- Cross-platform compatibility.

---

## 3. Regression Testing Principles

### 3.1 Protect Critical Workflows

Prioritize features that directly affect customers, providers, and bookings.

### 3.2 Test Beyond the Changed Component

A change in one component may affect another.

For example, modifying booking duration calculation may affect:

- Availability results.
- Booking creation.
- Provider calendars.
- Booking confirmation.
- Customer booking details.

### 3.3 Reuse Existing Automated Tests

Existing unit, integration, API, and E2E tests should form the foundation of regression testing.

### 3.4 Include Previously Fixed Defects

Important resolved defects should have regression tests to prevent recurrence.

### 3.5 Match Testing Depth to Risk

A small visual change may require limited regression testing, while changes to booking conflict logic require broader validation.

---

## 4. Regression Testing Levels

Pellora uses multiple levels of regression testing.

| Level | Description | Example |
|---|---|---|
| Unit regression | Validate existing isolated logic | Pricing calculation |
| Integration regression | Validate interactions between components | Booking service and database |
| API regression | Validate existing API behavior | Booking creation response |
| UI regression | Validate existing frontend behavior | Booking form |
| Mobile regression | Validate existing Flutter behavior | Booking details screen |
| E2E regression | Validate complete user journeys | Customer creates a booking |
| Database regression | Validate data integrity | Booking constraints |
| Security regression | Validate previously protected behavior | Ownership checks |

Regression testing should combine these levels rather than relying on one test type.

---

## 5. Critical Pellora Regression Areas

### 5.1 Authentication

Validate that authentication continues to work after changes.

Scenarios:

- Customer login.
- Provider login.
- Logout.
- Invalid credentials.
- Expired access token.
- Refresh token behavior.
- Protected endpoint access.
- Session expiration.
- Unauthorized access rejection.

### 5.2 Authorization

Verify that users can access only permitted resources.

Scenarios:

- Customer viewing their own bookings.
- Customer attempting to access another customer's booking.
- Provider viewing their own bookings.
- Provider attempting to access another provider's data.
- Staff access according to assigned permissions.
- Administrator access according to administrative permissions.

Frontend route guards must not replace backend authorization checks.

### 5.3 Service Discovery

Validate:

- Service listing.
- Service details.
- Provider filtering.
- Search behavior.
- Active and inactive services.
- Service pricing.
- Service duration.
- Empty search results.
- Pagination and sorting, if supported.

### 5.4 Booking Creation

Booking creation is one of Pellora's highest-priority regression areas.

Validate:

- Service selection.
- Provider selection.
- Staff selection, where applicable.
- Location selection.
- Date selection.
- Time selection.
- Required customer information.
- Booking submission.
- Booking response.
- Booking persistence.

Verify that invalid requests are rejected by the backend.

### 5.5 Booking Status Transitions

Validate the supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Test permitted transitions and reject transitions that violate the implemented lifecycle rules.

### 5.6 Booking Locations

Validate all supported location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Verify that location-specific information is validated correctly.

### 5.7 Availability and Scheduling

Validate:

- Provider working hours.
- Staff working hours.
- Blocked periods.
- Existing appointments.
- Appointment duration.
- Timezone conversion.
- Booking conflicts.
- Back-to-back appointments.
- Concurrent booking requests.

PostgreSQL exclusion constraints should continue preventing overlapping active bookings where configured.

### 5.8 Notifications

Validate:

- Booking request notifications.
- Booking confirmation notifications.
- Cancellation notifications.
- Reminder generation.
- Notification preferences.
- Failed delivery handling.
- Duplicate notification prevention where required.

The exact notification triggers must follow the implemented business workflow.

---

## 6. Regression Testing by Change Type

Different changes require different regression scopes.

| Change Type | Recommended Regression |
|---|---|
| Authentication changes | Authentication, permissions, API, E2E |
| Booking model changes | Database, API, booking workflows, E2E |
| Availability changes | Scheduling, concurrency, booking workflows |
| Pricing changes | Service, pricing, booking calculations |
| Notification changes | Notification services and booking integration |
| API contract changes | Backend API, Angular, Flutter |
| UI changes | Component tests and relevant browser workflows |
| Navigation changes | Routing and E2E |
| Database migrations | Migration tests, integrity, critical API workflows |
| Dependency upgrades | Relevant unit, integration, build, and security tests |
| Infrastructure changes | Deployment, health checks, integration tests |

The regression scope should be adjusted based on the actual impact of each change.

---

## 7. Change Impact Analysis

Before selecting regression tests, identify the affected components.

### Recommended Process

1. Review the code changes.
2. Identify modified modules.
3. Identify dependent modules.
4. Identify affected APIs.
5. Identify affected database models.
6. Identify affected business workflows.
7. Select relevant regression tests.
8. Execute broader tests where risk requires them.

### Example: Booking Duration Change

Suppose the service duration calculation changes.

Potentially affected components:

```text
Service Duration
      |
      v
Booking Calculation
      |
      v
Availability Engine
      |
      v
Booking Creation
      |
      v
Provider Calendar
      |
      v
Customer Booking Details
```

The regression suite should validate each affected component.

---

## 8. Regression Test Suite Organization

Maintain regression tests using the existing test structures.

Suggested logical grouping:

```text
tests/
├── regression/
│   ├── authentication/
│   ├── authorization/
│   ├── service-discovery/
│   ├── bookings/
│   ├── availability/
│   ├── notifications/
│   ├── api-contracts/
│   └── security/
```

This is an optional logical grouping. Regression tests may also remain alongside feature-level tests and be selected using test markers or tags.

### Naming Convention

Use descriptive test names.

Examples:

```python
def test_customer_can_view_existing_booking():
    pass


def test_cancelled_booking_does_not_block_availability():
    pass


def test_provider_cannot_access_another_providers_booking():
    pass
```

For Angular:

```typescript
it('should retain the booking details after navigation', () => {
  // Test implementation
});
```

For Flutter:

```dart
test('preserves booking status when loading booking details', () {
  // Test implementation
});
```

---

## 9. Automated Regression Testing

Automated regression testing should run throughout the development lifecycle.

### 9.1 Local Development

Developers should run relevant tests before committing changes.

Examples:

- Booking service tests after modifying booking logic.
- Authentication tests after modifying JWT handling.
- Component tests after changing Angular components.
- Widget tests after changing Flutter screens.

### 9.2 Pull Requests

Pull requests should execute:

- Linting.
- Unit tests.
- Relevant integration tests.
- Build validation.
- Security checks where configured.

Critical checks should be required before merging.

### 9.3 Main Branch

The main branch should receive broader regression validation.

### 9.4 Staging

Staging should validate integrated behavior across:

- Backend.
- Angular frontend.
- Flutter application where applicable.
- Database.
- Notification integrations.
- Other enabled external services.

### 9.5 Before Production Release

Execute the release regression suite according to the risk of the release.

---

## 10. Regression Testing with GitHub Actions

GitHub Actions can run regression tests automatically.

Example backend workflow:

```yaml
name: Backend Regression Tests

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  regression:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run regression tests
        run: pytest -m regression
```

This assumes the backend has registered a `regression` marker and appropriate database configuration. The example must be adapted to the actual project.

Pin GitHub Actions to reviewed commit SHAs in production workflows.

---

## 11. Database Regression Testing

Database changes can affect existing application behavior.

Validate:

- Existing records remain accessible.
- Model relationships remain correct.
- Database constraints remain active.
- Migrations apply successfully.
- Required indexes exist.
- Unique constraints remain valid.
- Booking conflict prevention remains functional.
- Data transformations preserve expected values.

### Migration Testing

For important migrations:

1. Prepare a representative test database.
2. Apply the previous migration state.
3. Populate representative synthetic records.
4. Execute the migration.
5. Verify transformed data.
6. Validate constraints and relationships.
7. Run relevant application tests.

Test rollback behavior where supported and safe.

Do not assume that rolling back an application release automatically reverses database migrations.

---

## 12. API Contract Regression Testing

API changes can break both Angular and Flutter clients.

Validate:

- Endpoint paths.
- HTTP methods.
- Request field names.
- Response field names.
- Data types.
- Validation behavior.
- Authentication requirements.
- Error response structure.
- Pagination.
- Filtering.
- Status codes.

### Compatibility Guidelines

Prefer backward-compatible API changes where practical.

For breaking changes:

1. Identify affected clients.
2. Update API documentation.
3. Coordinate backend and client releases.
4. Test supported client versions.
5. Communicate required changes.
6. Introduce API versioning when appropriate.

The actual OpenAPI specification and backend implementation are authoritative.

---

## 13. Visual Regression Testing

Visual regression testing can detect unintended UI changes.

Potential areas:

- Login and registration screens.
- Service listing.
- Provider profile.
- Booking form.
- Booking confirmation.
- Customer dashboard.
- Provider dashboard.
- Mobile screens.

Tools such as Playwright screenshot assertions may be used.

### Guidelines

- Use consistent viewport sizes.
- Use deterministic test data.
- Control animations where practical.
- Avoid unstable dynamic content.
- Review screenshot differences before accepting updates.
- Maintain separate expectations for supported devices and layouts.

Visual comparisons should complement functional tests, not replace them.

---

## 14. Regression Testing for Mobile Devices

Mobile regression testing should consider:

- Supported Android versions.
- Supported iOS versions.
- Screen sizes.
- Orientation behavior.
- Network conditions.
- Application lifecycle.
- Notification permissions.
- Secure storage behavior.
- Deep links, if supported.
- Platform-specific UI behavior.

Automated tests should cover common supported configurations.

Manual testing may still be necessary for device-specific behavior that is difficult to automate reliably.

---

## 15. Security Regression Testing

Security behavior must remain intact after application changes.

Important scenarios include:

- Authentication bypass attempts.
- Unauthorized API access.
- Cross-customer data access.
- Cross-provider data access.
- Insecure object references.
- Invalid token handling.
- Input validation.
- File upload restrictions.
- Sensitive information exposure.
- Rate-limiting behavior.

Previously discovered security defects should have corresponding regression tests whenever practical.

---

## 16. Defect-Based Regression Testing

Every significant resolved defect should be evaluated for regression coverage.

### Process

1. Record the original defect.
2. Identify the root cause.
3. Add a test reproducing the defect.
4. Confirm the test fails before the fix, where practical.
5. Implement the fix.
6. Confirm the test passes.
7. Include it in the appropriate regression suite.

### Example

Defect: Two customers could create overlapping bookings for the same staff member.

Regression coverage should validate:

- The original conflict scenario.
- Application-level availability checks.
- Database-level conflict prevention.
- Concurrent request behavior.
- Correct API error handling.

---

## 17. Regression Test Prioritization

Not every regression test has equal business importance.

Suggested priority levels:

| Priority | Description | Example |
|---|---|---|
| Critical | Core functionality or serious security risk | Booking conflict prevention |
| High | Important customer or provider workflow | Booking cancellation |
| Medium | Supporting functionality | Service filtering |
| Low | Minor or rarely used behavior | Nonessential visual details |

Priority should consider:

- Business impact.
- Frequency of use.
- Likelihood of failure.
- Security implications.
- Data integrity.
- User experience.

---

## 18. Regression Test Results

Record regression test outcomes.

Recommended information:

- Release or commit identifier.
- Test suite executed.
- Test environment.
- Execution date.
- Passed tests.
- Failed tests.
- Skipped tests.
- Known issues.
- Failure artifacts.
- Approval status, where applicable.

Failed tests should be investigated before release approval.

A skipped test must have a documented reason when it affects release confidence.

---

## 19. Regression Testing Checklist

### Functional

- [ ] Authentication works.
- [ ] Authorization remains correct.
- [ ] Service discovery works.
- [ ] Booking creation works.
- [ ] Booking cancellation works.
- [ ] Booking status transitions are valid.
- [ ] Location validation works.
- [ ] Provider management works.

### Scheduling

- [ ] Availability calculations are correct.
- [ ] Working hours are respected.
- [ ] Blocked periods are respected.
- [ ] Booking conflicts are prevented.
- [ ] Timezone conversion works.
- [ ] Concurrent booking behavior is validated.

### Technical

- [ ] API contracts remain compatible.
- [ ] Database migrations are validated.
- [ ] Existing data remains consistent.
- [ ] Frontend builds successfully.
- [ ] Mobile builds successfully.
- [ ] Automated tests pass.

### Security

- [ ] Authentication protections remain active.
- [ ] Ownership checks remain enforced.
- [ ] Sensitive information is not exposed.
- [ ] File upload restrictions remain active.
- [ ] Security regression tests pass.

### Release

- [ ] Critical regression suite passes.
- [ ] High-priority failures are resolved.
- [ ] Known issues are documented.
- [ ] Test reports are available.
- [ ] Release approval requirements are satisfied.

---

## 20. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Testing Standards](testing-standards.md)
- [Test Organization](test-organization.md)
- [Test Data Management](test-data-management.md)
- [Test Automation](test-automation.md)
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
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)
- [Release Management](../devops/release-management.md)
- [Security Testing](../security/security-testing.md)

---

## 21. Maintenance

Review this document whenever major application features, business rules, APIs, database structures, or release workflows change.

Regression testing should evolve alongside Pellora to ensure that new development does not compromise existing functionality.