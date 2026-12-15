# Backend Testing Strategy

## 1. Overview

This document defines the testing strategy for the Pellora backend (`pellora-back`).

The objective is to ensure that backend functionality is reliable, secure, maintainable, and behaves correctly under normal and exceptional conditions.

Testing must cover:

- Business logic.
- REST API endpoints.
- Authentication and authorization.
- Database models and relationships.
- Booking and availability rules.
- Database transactions and constraints.
- Background tasks.
- Third-party integrations.
- Performance and security.

---

## 2. Testing Technology Stack

| Area | Technology |
|---|---|
| Testing framework | pytest |
| Django integration | pytest-django |
| API testing | Django REST Framework APIClient |
| Mocking | pytest-mock / unittest.mock |
| Coverage | pytest-cov |
| Database | PostgreSQL |
| Code quality | Ruff |
| CI/CD | GitHub Actions |

Use PostgreSQL for integration tests that depend on PostgreSQL-specific behavior, including booking exclusion constraints.

SQLite should not replace PostgreSQL for tests that rely on PostgreSQL features.

---

## 3. Testing Principles

Follow these principles:

1. Test business behavior, not implementation details.
2. Keep tests independent.
3. Use realistic test data.
4. Test both successful and unsuccessful scenarios.
5. Test permission boundaries.
6. Test important database constraints.
7. Avoid unnecessary external network requests.
8. Make tests deterministic.
9. Run tests automatically through CI.
10. Add regression tests for fixed bugs.

---

## 4. Test Directory Structure

Recommended structure:

```text
pellora-back/
├── apps/
│   ├── accounts/
│   │   └── tests/
│   │       ├── test_models.py
│   │       ├── test_services.py
│   │       ├── test_serializers.py
│   │       ├── test_views.py
│   │       └── test_permissions.py
│   ├── bookings/
│   │   └── tests/
│   │       ├── test_models.py
│   │       ├── test_services.py
│   │       ├── test_api.py
│   │       └── test_conflicts.py
│   └── availability/
│       └── tests/
│           ├── test_services.py
│           └── test_api.py
├── tests/
│   ├── conftest.py
│   ├── factories/
│   ├── integration/
│   └── e2e/
├── pytest.ini
└── pyproject.toml
```

Keep tests close to their respective Django applications.

Use the root `tests/` directory for shared fixtures and cross-application integration tests.

---

## 5. Test Categories

### 5.1 Unit Tests

Unit tests verify individual functions, classes, and business rules.

Examples:

- Booking price calculation.
- Booking duration calculation.
- Cancellation eligibility.
- Availability calculations.
- Notification message formatting.
- Permission decision helpers.

Unit tests should avoid unnecessary database access.

### 5.2 Model Tests

Verify:

- Model creation.
- Field validation.
- Relationships.
- Default values.
- Unique constraints.
- Database constraints.
- Custom model methods.
- Deletion behavior.

### 5.3 Serializer Tests

Verify:

- Required fields.
- Optional fields.
- Data types.
- Invalid input.
- Business validation.
- Read-only fields.
- Nested representations.
- Unauthorized field modification.

### 5.4 API Tests

Verify:

- HTTP methods.
- Response status codes.
- Response structure.
- Authentication requirements.
- Permission enforcement.
- Request validation.
- Pagination.
- Filtering.
- Error responses.

### 5.5 Integration Tests

Verify multiple components working together.

Examples:

- Customer creates a booking.
- Provider confirms a booking.
- Booking creation updates relevant records.
- Booking cancellation triggers notification scheduling.
- Availability reflects existing bookings.

### 5.6 Regression Tests

Whenever a bug is fixed, add a test that reproduces the original problem.

This prevents the same issue from returning in future changes.

---

## 6. Test Configuration

Install development dependencies:

```bash
pip install pytest pytest-django pytest-cov pytest-mock
```

Configure pytest in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings.testing"
python_files = ["test_*.py", "*_test.py"]
testpaths = ["apps", "tests"]
addopts = "-ra --strict-markers"
```

Use a dedicated testing settings module.

The testing configuration should:

- Use a dedicated test database.
- Never connect to production data.
- Disable real external notifications.
- Use deterministic application settings.
- Configure fast password hashing where appropriate.
- Preserve PostgreSQL behavior for database-specific tests.

---

## 7. Shared Fixtures

Use `conftest.py` for shared fixtures.

Example:

```python
import pytest

from apps.accounts.models import User


@pytest.fixture
def customer(db):
    return User.objects.create_user(
        email="customer@example.com",
        password="TestPassword123!",
    )


@pytest.fixture
def provider(db):
    return User.objects.create_user(
        email="provider@example.com",
        password="TestPassword123!",
    )
```

Adapt user creation to the actual custom user model and required fields.

For more complex entities, use factories to create consistent test data.

Recommended factory coverage:

- User.
- Business.
- Business member.
- Staff.
- Service.
- Working hours.
- Booking.

Avoid creating large amounts of unrelated test data.

---

## 8. Authentication Testing

Test the authentication lifecycle.

### Registration

- Valid registration.
- Duplicate email.
- Invalid email.
- Weak password.
- Missing required fields.
- Unverified account behavior.

### Login

- Valid credentials.
- Incorrect password.
- Unknown account.
- Inactive account.
- Unverified account restrictions, if applicable.

### JWT

- Access token issuance.
- Refresh token issuance.
- Expired token.
- Invalid token.
- Refresh token rotation.
- Revoked or blacklisted refresh token, if configured.

### Password Management

- Password reset request.
- Invalid reset token.
- Expired reset token.
- Successful password reset.
- Old password no longer works.

---

## 9. Authorization Testing

Test all important roles and access boundaries.

| Role | Example Access |
|---|---|
| Customer | Manage own profile and bookings |
| Provider | Manage authorized business resources |
| Staff | Access permitted staff and booking information |
| Admin | Access authorized administrative functionality |

Verify:

- Unauthenticated users cannot access protected endpoints.
- Customers cannot access other customers' private data.
- Providers cannot modify unrelated businesses.
- Staff cannot perform unauthorized provider actions.
- Business managers can access only their permitted resources.
- Object-level permissions are enforced.
- Changing an object ID cannot bypass authorization.

Never rely only on frontend access restrictions.

---

## 10. Booking Testing

Booking is a critical Pellora feature and requires extensive testing.

### Booking Creation

Test:

- Valid booking creation.
- Invalid service.
- Invalid staff member.
- Invalid business.
- Invalid booking date.
- Invalid booking duration.
- Missing required location information.
- Unavailable time slot.
- Customer authorization.
- Provider restrictions.

### Booking Status

Test valid transitions:

```text
requested
    |
    v
confirmed
    |
    v
completed
```

Also test cancellation and no-show transitions according to the defined business rules.

Verify that invalid transitions are rejected.

### Booking Cancellation

Test:

- Customer cancellation.
- Provider cancellation.
- Cancellation deadline.
- Already cancelled booking.
- Completed booking cancellation.
- Cancellation reason.
- Notification scheduling.

### Booking Rescheduling

Test:

- Rescheduling to an available slot.
- Rescheduling to an unavailable slot.
- Invalid date or time.
- Rescheduling by unauthorized users.
- Rescheduling an ineligible booking.
- Preservation of booking history.

---

## 11. Availability Testing

Availability calculations must account for:

- Provider working hours.
- Staff working hours.
- Staff time off.
- Schedule exceptions.
- Existing bookings.
- Service duration.
- Preparation and cleanup buffers.
- Booking location.
- Business timezone.

Test cases:

| Scenario | Expected Result |
|---|---|
| Available working period | Slot returned |
| Outside working hours | Slot excluded |
| Staff time off | Slot excluded |
| Existing booking overlap | Slot excluded |
| Schedule exception | Exception applied |
| Insufficient remaining time | Slot excluded |
| Invalid service duration | Request rejected |
| Different timezone | Correct local display |

Test daylight-saving transitions for supported business timezones where applicable.

Store booking timestamps in UTC and verify that availability is calculated using the business's configured timezone.

---

## 12. Double-Booking and Concurrency Testing

Preventing overlapping bookings is a critical requirement.

Test:

1. Two bookings for the same staff member and overlapping time.
2. Two bookings for the same staff member and adjacent time.
3. Two bookings for different staff members.
4. Two simultaneous requests for the same slot.
5. Booking cancellation followed by booking the released slot.
6. Rescheduling into an occupied slot.

Use PostgreSQL integration tests to verify the exclusion constraint.

The application should also use transactions and appropriate locking where required.

Concurrency tests should use separate database connections or transactions so they genuinely exercise concurrent requests.

Expected behavior:

- Only one conflicting booking succeeds.
- The other request receives a controlled conflict response.
- No partial booking records remain.
- Database integrity is preserved.

---

## 13. Database Testing

Verify:

- Foreign-key relationships.
- Unique constraints.
- Check constraints.
- Exclusion constraints.
- Required fields.
- Decimal precision for monetary values.
- Transaction rollback.
- Cascade and protected deletion behavior.
- Migration correctness.

Use PostgreSQL in CI for tests that require PostgreSQL-specific functionality.

---

## 14. Notification Testing

Test notification behavior without sending real messages.

Verify:

- Notification creation.
- Correct recipient.
- Correct template.
- Correct booking details.
- User notification preferences.
- Reminder scheduling.
- Retry behavior.
- Failure logging.
- Duplicate notification prevention.

Mock external email, SMS, WhatsApp, and push notification providers.

Verify that a notification failure does not incorrectly roll back a successfully created booking.

---

## 15. Third-Party Integration Testing

External integrations should be isolated behind service classes or adapters.

Test:

- Successful response.
- Failed response.
- Timeout.
- Invalid response.
- Authentication failure.
- Retry behavior.
- Rate limiting.
- Webhook signature validation.

Use mocked responses for normal automated tests.

Use dedicated sandbox environments for integration tests when a provider supports them.

Never use production payment credentials or send real customer notifications during automated testing.

---

## 16. API Error Testing

Verify consistent error responses.

Test:

- Validation errors.
- Authentication errors.
- Permission errors.
- Not-found errors.
- Booking conflicts.
- Rate-limit errors.
- Unexpected server errors.

Ensure that production responses do not expose:

- Stack traces.
- Database credentials.
- Internal file paths.
- Secret values.
- Sensitive customer information.

---

## 17. Performance Testing

Test important endpoints under realistic data volumes.

Priority endpoints:

- Service search.
- Provider search.
- Availability lookup.
- Booking creation.
- Customer booking history.
- Provider calendar.

Check:

- Query count.
- N+1 query problems.
- Response time.
- Database indexes.
- Pagination.
- Concurrent booking requests.

Use tools such as Locust or k6 for dedicated load testing when needed.

Performance tests should be separate from the fast unit-test suite.

---

## 18. Test Coverage

Use pytest-cov.

Run:

```bash
pytest --cov=apps --cov-report=term-missing
```

Generate an HTML report:

```bash
pytest --cov=apps --cov-report=html
```

Coverage is a useful indicator, not proof of correctness.

Prioritize meaningful tests for critical business logic over achieving a high percentage through superficial assertions.

Suggested initial targets:

| Area | Suggested Coverage |
|---|---:|
| Booking business logic | 90%+ |
| Availability logic | 90%+ |
| Authentication and permissions | 85%+ |
| Core API functionality | 80%+ |
| Other application code | 75%+ |

These are project targets, not absolute release guarantees.

---

## 19. Running Tests

Run the complete test suite:

```bash
pytest
```

Run a specific Django app:

```bash
pytest apps/bookings/tests/
```

Run a single test file:

```bash
pytest apps/bookings/tests/test_services.py
```

Run a specific test:

```bash
pytest apps/bookings/tests/test_services.py::test_create_booking
```

Run tests with coverage:

```bash
pytest --cov=apps --cov-report=term-missing
```

Run tests with verbose output:

```bash
pytest -v
```

---

## 20. Continuous Integration

GitHub Actions should run automated checks for every pull request.

Recommended workflow:

```text
Pull Request
     |
     v
Install Python Dependencies
     |
     v
Start PostgreSQL Service
     |
     v
Run Ruff
     |
     v
Run Django System Checks
     |
     v
Run Database Migrations
     |
     v
Run pytest
     |
     v
Generate Coverage Report
     |
     v
Pass / Fail
```

CI requirements:

- Use a dedicated test database.
- Use environment variables for configuration.
- Never expose production secrets.
- Fail the workflow when required checks fail.
- Use a supported Python version.
- Keep dependency installation reproducible.

---

## 21. Pull Request Testing Checklist

Before submitting a pull request:

- [ ] Unit tests added.
- [ ] API tests added where required.
- [ ] Authentication tested.
- [ ] Authorization tested.
- [ ] Validation tested.
- [ ] Database changes tested.
- [ ] Booking conflicts tested when relevant.
- [ ] External integrations mocked.
- [ ] Regression tests added for bug fixes.
- [ ] Ruff checks pass.
- [ ] Django checks pass.
- [ ] Full test suite passes.

---

## 22. Testing Priorities

Testing effort should reflect business risk.

### Critical

- Authentication.
- Authorization.
- Booking creation.
- Availability calculations.
- Double-booking prevention.
- Booking cancellation.
- Customer data isolation.

### High

- Provider management.
- Staff management.
- Service management.
- Notifications.
- Booking history.

### Normal

- Administrative reports.
- Non-critical integrations.
- Cosmetic response formatting.

---

## 23. Final Guidelines

- Write tests alongside implementation.
- Use PostgreSQL for PostgreSQL-specific behavior.
- Test permissions at the API and object levels.
- Protect booking integrity with database constraints.
- Mock external services.
- Add regression tests for every important bug fix.
- Run automated checks before merging.
- Keep tests maintainable and deterministic.
- Prioritize critical business workflows.