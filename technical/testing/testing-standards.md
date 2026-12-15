# Pellora Testing Standards

## 1. Purpose

This document defines common testing standards for all Pellora repositories.

It establishes consistent conventions for writing, organizing, executing, reviewing, and maintaining automated and manual tests.

These standards apply to:

- `pellora-back` — Django and Python.
- `pellora-front` — Angular and TypeScript.
- `pellora-app` — Flutter and Dart.
- `pellora-docs` — Testing documentation.

The objective is to make tests reliable, readable, maintainable, repeatable, and useful.

---

## 2. General Testing Principles

All tests should follow these principles.

### 2.1 Readability

Tests should clearly communicate:

- What is being tested.
- Which conditions are being evaluated.
- What result is expected.

A developer should understand a test without needing to inspect unrelated implementation details.

### 2.2 Isolation

Tests should not depend unnecessarily on:

- Other test cases.
- Execution order.
- Shared mutable data.
- External services.
- Developer-specific machine configuration.

### 2.3 Repeatability

Running the same test under the same conditions should produce consistent results.

Tests should avoid dependence on unpredictable external conditions.

### 2.4 Meaningful Assertions

Every test should verify an observable result.

Avoid tests that execute code without checking whether the expected behavior occurred.

### 2.5 Maintainability

Tests should be updated when requirements change.

Avoid unnecessary duplication and overly complex test setup.

### 2.6 Risk-Based Coverage

Critical business logic and security boundaries require stronger testing than simple presentation behavior.

---

## 3. Test Naming Conventions

Test names should describe the behavior being verified.

### General Format

Use descriptive names that communicate:

- The operation.
- The condition.
- The expected result.

Examples:

```text
test_customer_can_create_booking
test_customer_cannot_access_another_customers_booking
test_overlapping_booking_is_rejected
test_expired_access_token_is_rejected
```

Avoid vague names:

```text
test_booking
test_api
test_case_1
test_function
```

### Naming by Technology

| Component | Convention |
|---|---|
| Python | `test_<behavior>` |
| Angular | `<component-or-service>.spec.ts` |
| Flutter | `<feature>_test.dart` |
| Playwright | Descriptive test titles |
| Integration tests | Descriptive workflow names |

---

## 4. Arrange, Act, Assert Pattern

Tests should generally follow the Arrange, Act, Assert (AAA) pattern.

### Arrange

Prepare the required data and conditions.

### Act

Execute the operation being tested.

### Assert

Verify the expected result.

### Example

```python
def test_customer_can_create_booking(api_client, customer, service):
    # Arrange
    api_client.force_authenticate(user=customer)

    payload = {
        "service_id": service.id,
        "location_type": "at_provider",
    }

    # Act
    response = api_client.post(
        "/api/v1/bookings/",
        payload,
        format="json",
    )

    # Assert
    assert response.status_code == 201
```

This example is illustrative. The actual endpoint, required payload, and expected response must follow Pellora's implemented API contract.

---

## 5. Test Independence

Each test should be independently executable.

### Requirements

- Tests should prepare their own required data.
- Tests should not rely on another test running first.
- Tests should not modify shared fixtures unexpectedly.
- Tests should clean up temporary resources.
- Tests should use isolated database state where appropriate.

### Avoid

- Shared mutable global test objects.
- Hard-coded database identifiers.
- Dependencies on test execution order.
- Reusing expired authentication tokens.
- Depending on external services being available.

---

## 6. Test Data Standards

Test data should be realistic enough to validate business behavior without using unnecessary production information.

### Requirements

- Use synthetic customer accounts.
- Use synthetic provider accounts.
- Use predictable service records.
- Use explicit dates and times.
- Use valid relationships between records.
- Use isolated test databases.
- Avoid real customer personal information.

### Pellora Test Entities

Common test entities include:

| Entity | Example |
|---|---|
| Customer | Test customer account |
| Provider | Test salon or wellness provider |
| Staff | Test provider employee |
| Service | Haircut or grooming service |
| Availability | Provider working schedule |
| Booking | Test customer appointment |
| Notification | Booking confirmation notification |

### Booking Test Data

Test different booking conditions:

- Available time slots.
- Unavailable time slots.
- Overlapping bookings.
- Cancelled bookings.
- Confirmed bookings.
- Completed bookings.
- Different service durations.
- Different booking locations.
- Different business timezones.

---

## 7. Unit Testing Standards

Unit tests should validate one logical unit of behavior.

### Requirements

- Test one primary behavior per test.
- Mock external dependencies when appropriate.
- Avoid unnecessary database access.
- Verify return values and side effects.
- Include failure scenarios.
- Test boundary conditions.

### Examples

- Valid booking data is accepted.
- Invalid booking data is rejected.
- Price calculation returns the expected value.
- Unauthorized permission checks fail.
- Date conversion produces the correct business-local time.

Unit tests should remain fast and focused.

---

## 8. Integration Testing Standards

Integration tests verify communication between application components.

### Requirements

- Use realistic component interactions.
- Use isolated test databases.
- Verify transaction behavior.
- Test authentication and authorization.
- Validate response structures.
- Test external service adapters separately from live external services.

### Pellora Examples

- Django API and PostgreSQL.
- Django authentication and permission classes.
- Booking services and database constraints.
- Angular API services and HTTP interceptors.
- Flutter repositories and API clients.

Integration tests should verify important boundaries where independent components communicate.

---

## 9. API Testing Standards

API tests must verify both successful and unsuccessful requests.

### Required Test Categories

| Category | Examples |
|---|---|
| HTTP behavior | Correct methods and status codes |
| Validation | Missing or invalid fields |
| Authentication | Missing or invalid tokens |
| Authorization | Unauthorized resource access |
| Response | Expected response structure |
| Pagination | Correct page boundaries |
| Filtering | Correct result filtering |
| Error handling | Consistent error responses |
| Data integrity | Correct database changes |

### Authorization Testing

For protected endpoints, test at least:

1. Unauthenticated request.
2. Authenticated but unauthorized request.
3. Authenticated and authorized request.
4. Request targeting another user's resource.

The backend must enforce authorization independently of client behavior.

---

## 10. Database Testing Standards

Database tests should verify both application behavior and database-level integrity.

### Required Checks

- Foreign key relationships.
- Unique constraints.
- Required fields.
- Check constraints.
- Transaction behavior.
- Rollback behavior.
- Concurrent operations.
- Migration correctness.

### Booking Integrity

Test that overlapping active bookings are prevented by the backend and database.

Where implemented, PostgreSQL exclusion constraints using `btree_gist` should be included in integration testing.

Tests should verify actual database behavior rather than relying only on mocked repository responses.

---

## 11. Frontend Testing Standards

Angular tests should follow the framework's established testing patterns.

### Component Tests

Verify:

- Component rendering.
- Inputs and outputs.
- User interactions.
- Conditional rendering.
- Loading states.
- Error states.

### Service Tests

Verify:

- HTTP request construction.
- Response handling.
- Error handling.
- Interceptor behavior.
- State updates.

### Form Tests

Verify:

- Required fields.
- Validation messages.
- Invalid values.
- Successful submission.
- Server-side validation errors.

### Standards

- Use descriptive test names.
- Avoid unnecessary component complexity.
- Mock HTTP dependencies appropriately.
- Verify visible behavior.
- Avoid testing private implementation details without a strong reason.

---

## 12. Mobile Testing Standards

Flutter tests should use the appropriate testing level.

### Unit Tests

Test:

- Business-related calculations.
- Validators.
- Repositories.
- State management.
- Data mapping.

### Widget Tests

Test:

- Widget rendering.
- User interactions.
- Form validation.
- Loading indicators.
- Error states.
- Navigation behavior where appropriate.

### Integration Tests

Test:

- Authentication workflows.
- Booking workflows.
- API communication.
- Local storage.
- Notifications.
- Platform-specific behavior.

### Standards

- Use deterministic test data.
- Avoid depending on real external services.
- Verify important UI states.
- Test Android and iOS differences where relevant.
- Keep widget tests focused.

---

## 13. End-to-End Testing Standards

End-to-end tests should validate complete user workflows.

### Requirements

- Use dedicated test accounts.
- Use isolated test data.
- Verify important user-visible outcomes.
- Avoid unnecessary dependencies between workflows.
- Clean up created records when appropriate.
- Capture useful diagnostic information on failure.

### Critical Pellora Workflows

Customer:

- Registration.
- Login.
- Service discovery.
- Provider selection.
- Booking creation.
- Booking history.
- Booking cancellation.

Provider:

- Login.
- Service management.
- Availability management.
- Booking review.
- Booking confirmation.
- Booking completion.

Administrative:

- User management.
- Provider management.
- Permission enforcement.

---

## 14. Security Testing Standards

Security-related tests must verify that access boundaries and sensitive operations are protected.

### Required Areas

- Authentication.
- Authorization.
- Object ownership.
- Input validation.
- Injection prevention.
- File upload restrictions.
- Sensitive data exposure.
- Token handling.
- Dependency vulnerabilities.

### Important Rule

A test that confirms a button is hidden is not sufficient to verify authorization.

The corresponding backend endpoint must also reject unauthorized requests.

Refer to `../security/security-testing.md`.

---

## 15. Timezone and Date Testing Standards

Pellora stores timestamps in UTC and displays them using the relevant business timezone.

The default business timezone is `Asia/Kolkata`.

### Required Test Scenarios

- UTC to business-local conversion.
- Business-local to UTC conversion.
- Date boundary changes.
- Midnight transitions.
- Daylight-saving transitions where applicable.
- Booking duration calculations.
- Availability across timezone boundaries.
- Invalid timezone values.

### Standards

- Use timezone-aware datetime values.
- Avoid relying on the developer machine's local timezone.
- Use explicit timezone settings in tests.
- Verify stored UTC values and displayed local values separately.

---

## 16. Concurrency Testing Standards

Concurrent operations are important for booking integrity.

### Required Scenarios

- Two customers booking the same staff member simultaneously.
- Concurrent booking cancellation and creation.
- Concurrent availability updates.
- Duplicate booking submissions.
- Multiple requests modifying the same booking.

### Expected Behavior

- Conflicting active bookings are prevented.
- Transactions preserve database consistency.
- Failed operations do not leave partial records.
- Idempotency behavior follows the API contract.

Concurrency tests should use real database transactions and PostgreSQL where the behavior depends on PostgreSQL-specific constraints.

---

## 17. Mocking and External Dependencies

External services should generally be isolated during automated testing.

### Potential External Dependencies

- Email providers.
- Push notification services.
- WhatsApp integrations.
- Maps services.
- Payment services when introduced.
- File storage providers.

### Standards

- Mock external network calls in ordinary unit tests.
- Use controlled test adapters for integration tests.
- Avoid sending real customer notifications during testing.
- Never expose production integration credentials.
- Use provider sandboxes where available and authorized.

Do not mock the business logic that the test is intended to verify.

---

## 18. Assertions and Error Testing

Assertions should be specific and meaningful.

### Good Assertions

```python
assert response.status_code == 201
assert response.data["status"] == "requested"
assert Booking.objects.filter(customer=customer).count() == 1
```

### Weak Assertions

```python
assert response is not None
assert result
```

Weak assertions may be appropriate in limited situations, but they should not replace verification of the actual requirement.

### Error Scenarios

Tests should verify:

- Correct HTTP status codes.
- Consistent error structures.
- Appropriate validation messages.
- No sensitive information leakage.
- No unexpected database modifications.

---

## 19. Flaky Test Prevention

Flaky tests produce inconsistent results without relevant code changes.

### Common Causes

- Uncontrolled asynchronous behavior.
- Shared test data.
- Network dependency.
- Timing assumptions.
- Unstable selectors.
- Execution-order dependencies.
- Concurrency issues.

### Prevention

- Use deterministic fixtures.
- Wait for observable conditions.
- Mock unpredictable dependencies.
- Use stable UI selectors.
- Avoid arbitrary sleep calls.
- Isolate parallel tests.
- Investigate repeated failures.

Flaky tests should be corrected rather than routinely ignored or retried without investigation.

---

## 20. Test Code Review Standards

Test code must receive the same review attention as application code.

### Review Checklist

- [ ] Test name describes the expected behavior.
- [ ] Test verifies a meaningful requirement.
- [ ] Arrange, Act, Assert structure is clear.
- [ ] Test data is isolated.
- [ ] Assertions are sufficiently specific.
- [ ] Failure scenarios are covered.
- [ ] No production credentials are used.
- [ ] External services are controlled.
- [ ] Test cleanup is handled.
- [ ] No unnecessary implementation details are tested.

---

## 21. Test Execution Standards

Tests should be executable consistently across developer machines and CI.

### Backend

```bash
pytest
```

### Frontend

```bash
ng test
```

### Mobile

```bash
flutter test
```

### Mobile Integration

```bash
flutter test integration_test
```

### End-to-End

```bash
npx playwright test
```

These commands are illustrative. Actual commands should follow each repository's scripts and configuration.

---

## 22. Test Failure Handling

When a test fails:

1. Identify the failing test.
2. Review the failure message.
3. Determine whether the failure is caused by application code, test code, or environment configuration.
4. Reproduce the failure.
5. Fix the underlying issue.
6. Rerun the relevant test.
7. Run related regression tests.
8. Record the defect if required.

Do not modify expected results merely to make a failing test pass.

Expected behavior must be derived from approved requirements and the implemented API contract.

---

## 23. Coverage Standards

Code coverage should be monitored as an indicator of test completeness.

### Coverage Areas

- Backend business logic.
- API endpoints.
- Angular components and services.
- Flutter state management and widgets.
- Critical workflows.
- Authorization boundaries.
- Error handling.

Coverage targets should be established based on the project's baseline and risk profile.

A high coverage percentage does not guarantee meaningful tests.

Prioritize testing critical business rules and failure scenarios.

---

## 24. Documentation Standards

Tests should be documented when their purpose or setup is not immediately obvious.

Documentation should explain:

- What is tested.
- Required environment configuration.
- Required services.
- Test data setup.
- Execution commands.
- Known limitations.

Avoid duplicating information already available in repository-level testing documentation.

---

## 25. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Test Organization](test-organization.md)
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
- [Security Testing](../security/security-testing.md)

---

## 26. Maintenance

Review these standards:

- When testing frameworks change.
- When new application components are introduced.
- When test automation practices evolve.
- When recurring test reliability issues appear.
- When new security or business requirements are introduced.

All Pellora repositories should follow these standards while respecting the conventions of their respective frameworks.