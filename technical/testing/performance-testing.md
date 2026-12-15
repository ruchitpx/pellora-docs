# Pellora API Testing

## 1. Purpose

This document defines the API testing strategy for Pellora.

API testing verifies that the Django REST Framework backend exposes reliable, secure, consistent, and predictable interfaces to the Angular web frontend and Flutter mobile application.

The primary objectives are to:

- Verify API endpoint behavior.
- Validate request and response structures.
- Test authentication and authorization.
- Verify business rules.
- Validate database interactions.
- Test error handling.
- Detect API contract regressions.
- Verify booking and availability behavior.
- Ensure compatibility between frontend, mobile, and backend applications.

The backend API is the single source of truth for business rules, booking availability, permissions, and booking status transitions.

---

## 2. API Testing Scope

API testing covers the following areas:

| Area | Testing Focus |
|---|---|
| Authentication | Registration, login, token refresh, logout |
| Authorization | Role permissions and resource ownership |
| Customer APIs | Customer profiles and bookings |
| Provider APIs | Provider profiles and management |
| Service APIs | Service discovery and management |
| Availability APIs | Working hours, schedules, available slots |
| Booking APIs | Creation, updates, cancellation, status transitions |
| Notification APIs | Notification preferences and records |
| File APIs | Uploads, validation, and downloads |
| Error handling | HTTP status codes and error responses |
| Performance | Response times and concurrent requests |
| Security | Input validation, access control, and abuse prevention |

Only test endpoints that are implemented or explicitly planned for the current development phase.

---

## 3. API Testing Architecture

```mermaid
flowchart TD
    A["API Test Suite"] --> B["HTTP Request"]
    B --> C["Django REST Framework"]
    C --> D["Authentication"]
    D --> E["Authorization"]
    E --> F["Business Logic"]
    F --> G["PostgreSQL"]

    G --> H["API Response"]
    H --> I["Response Assertions"]

    F --> J["External Integration"]
    J --> K["Mock or Sandbox"]
```

API tests should exercise the actual backend request-processing pipeline.

The test environment should use:

- Django test settings.
- A dedicated test database.
- Synthetic test records.
- Controlled authentication credentials.
- Mocked external services where appropriate.
- Isolated test configuration.

---

## 4. API Testing Tools

Recommended tools:

| Tool | Purpose |
|---|---|
| pytest | Backend test execution |
| pytest-django | Django integration |
| Django REST Framework APIClient | API request testing |
| Django test utilities | Request and response validation |
| PostgreSQL | Database integration testing |
| drf-spectacular | OpenAPI schema generation |
| Swagger UI | Interactive API exploration |
| Playwright | Browser-level API workflow validation |
| GitHub Actions | Automated test execution |

The backend testing strategy remains documented in:

`technical/backend/testing-strategy.md`

---

## 5. API Testing Levels

### 5.1 Endpoint Testing

Tests an individual API endpoint.

Examples:

- Retrieve services.
- Retrieve provider details.
- Create a booking.
- Retrieve customer bookings.
- Cancel a booking.

### 5.2 Integration Testing

Tests interactions between multiple backend components.

Examples:

- Booking creation and database persistence.
- Authentication and permissions.
- Booking cancellation and availability updates.
- Notification event generation.

### 5.3 Contract Testing

Verifies that actual API behavior matches the documented API contract.

Validate:

- Endpoint paths.
- HTTP methods.
- Request fields.
- Response fields.
- Data types.
- Required fields.
- Error formats.
- Authentication requirements.

### 5.4 Security Testing

Validates that API resources and operations are protected against unauthorized access and invalid requests.

---

## 6. API Testing Standards

All API tests should follow consistent standards.

### 6.1 HTTP Methods

Use HTTP methods according to their intended semantics.

| Method | Typical Usage |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or execute supported actions |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource when permitted |

Actual endpoint methods must follow the implemented API contract.

### 6.2 HTTP Status Codes

Common expected status codes:

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 202 | Request accepted for processing |
| 204 | Successful request without response body |
| 400 | Invalid request |
| 401 | Authentication required or invalid |
| 403 | Permission denied |
| 404 | Resource not found |
| 409 | Resource conflict |
| 415 | Unsupported media type |
| 422 | Semantic validation failure, if used |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

Use status codes consistently with the actual API design.

Do not introduce a new status-code convention solely for tests.

### 6.3 Response Format

API responses should follow a consistent structure.

Illustrative success response:

```json
{
  "id": "booking-id",
  "status": "requested",
  "service_name": "Hair Styling",
  "booking_date": "2026-12-20",
  "start_time": "10:00:00"
}
```

Illustrative error response:

```json
{
  "detail": "The selected time slot is no longer available."
}
```

The actual response structure must match the backend serializers and OpenAPI contract.

---

## 7. Backend API Test Organization

Recommended directory structure:

```text
pellora-back/
├── apps/
│   ├── bookings/
│   │   └── tests/
│   │       ├── test_api.py
│   │       ├── test_permissions.py
│   │       └── test_availability_api.py
│   │
│   ├── accounts/
│   │   └── tests/
│   │       ├── test_auth_api.py
│   │       └── test_profile_api.py
│   │
│   ├── providers/
│   │   └── tests/
│   │       └── test_provider_api.py
│   │
│   └── services/
│       └── tests/
│           └── test_service_api.py
│
└── tests/
    ├── api/
    │   ├── test_api_contracts.py
    │   └── test_error_responses.py
    │
    └── conftest.py
```

This is a recommended organization. Adapt it to the actual Django application structure.

---

## 8. Authentication API Testing

Authentication tests verify that only appropriately authenticated users can access protected endpoints.

### 8.1 Registration

Validate:

- Valid registration.
- Missing required fields.
- Invalid email.
- Existing account.
- Password validation.
- Invalid input types.

### 8.2 Login

Validate:

- Valid credentials.
- Invalid credentials.
- Inactive account.
- Missing credentials.
- Invalid request format.

### 8.3 Token Refresh

Validate:

- Valid refresh token.
- Expired refresh token.
- Invalid refresh token.
- Revoked or blacklisted refresh token, where configured.
- Refresh-token rotation, where enabled.

### 8.4 Protected Endpoints

Verify:

- Unauthenticated requests are rejected.
- Valid access tokens are accepted.
- Expired access tokens are rejected.
- Malformed tokens are rejected.
- Revoked credentials cannot be used where revocation is supported.

---

## 9. Authorization API Testing

Authentication confirms identity. Authorization determines what that identity can do.

Pellora has different user categories:

- Customer.
- Provider.
- Staff.
- Administrator.

Test permissions independently for each applicable role.

### 9.1 Customer Permissions

Verify that customers can:

- Access their own profile.
- View their own bookings.
- Create permitted bookings.
- Cancel eligible bookings.
- Access public service information.

Verify that customers cannot:

- Access another customer's private information.
- Modify provider-only resources.
- Perform administrative operations.

### 9.2 Provider Permissions

Verify that providers can:

- Access their own provider resources.
- Manage permitted services.
- Manage availability.
- View applicable bookings.
- Perform permitted booking actions.

Verify that providers cannot modify resources belonging to unrelated providers.

### 9.3 Staff Permissions

Verify that staff operations follow assigned permissions and organizational relationships.

### 9.4 Administrator Permissions

Verify that administrative endpoints require the appropriate administrative role.

### 9.5 Object-Level Authorization

Object-level permission testing is essential.

Example:

```python
def test_customer_cannot_access_another_customer_booking(
    api_client,
    customer,
    another_customer_booking,
):
    api_client.force_authenticate(user=customer)

    response = api_client.get(
        f"/api/v1/bookings/{another_customer_booking.id}/"
    )

    assert response.status_code in (403, 404)
```

The expected status code depends on the application's resource-disclosure policy.

---

## 10. Service API Testing

Service API tests validate service discovery and provider service management.

### Public or Customer-Facing Operations

Test:

- Service listing.
- Service detail retrieval.
- Category filtering.
- Provider-specific services.
- Pagination.
- Search.
- Inactive service handling.

### Provider Operations

Test:

- Service creation.
- Service updates.
- Price updates.
- Duration updates.
- Service activation.
- Service deactivation.
- Ownership restrictions.

Verify that inactive services cannot be selected for new bookings when the business rules prohibit them.

---

## 11. Provider API Testing

Provider API tests should cover:

- Provider listing.
- Provider profile retrieval.
- Provider detail updates.
- Provider service relationships.
- Provider location information.
- Provider availability.
- Provider ownership permissions.

Validate that customer-facing provider data does not expose private information.

---

## 12. Availability API Testing

Availability is a critical part of Pellora.

The API must return slots that satisfy backend scheduling rules.

### Test Scenarios

- Provider working hours.
- Staff working hours.
- Service duration.
- Existing bookings.
- Blocked periods.
- Provider holidays.
- Staff unavailability.
- Location restrictions.
- Timezone conversion.
- Date boundaries.

### Example Test

```python
def test_availability_endpoint_returns_available_slots(
    api_client,
    provider,
):
    response = api_client.get(
        f"/api/v1/providers/{provider.id}/availability/",
        {
            "date": "2026-12-20",
        },
    )

    assert response.status_code == 200

    assert isinstance(response.data, (list, dict))
```

This is illustrative. Adapt the endpoint, query parameters, and response assertions to the actual API contract.

### Important Validation

The frontend must not be treated as the authority for availability.

Even if the frontend displays a slot as available, the backend must revalidate it when processing a booking request.

---

## 13. Booking API Testing

Booking APIs require extensive validation because they represent Pellora's primary business workflow.

### 13.1 Booking Creation

Test:

- Valid booking request.
- Missing service.
- Invalid provider.
- Invalid staff member.
- Invalid date.
- Invalid time.
- Unsupported booking location.
- Inactive service.
- Unavailable time slot.
- Invalid duration.
- Unauthorized booking request.

Verify that successful requests create the expected database record.

### 13.2 Booking Status

Supported booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Test allowed and disallowed transitions.

For example:

- `requested` to `confirmed`.
- `requested` to `cancelled`.
- `confirmed` to `completed`.
- `confirmed` to `cancelled`.
- `confirmed` to `no_show`.

These are illustrative transitions. The backend's implemented state machine is authoritative.

Verify that unauthorized users cannot perform restricted transitions.

### 13.3 Booking Cancellation

Test:

- Valid cancellation.
- Cancellation of an already cancelled booking.
- Cancellation of a completed booking.
- Cancellation by an unrelated customer.
- Cancellation by an unauthorized provider.
- Cancellation outside configured policy.

Expected behavior must follow implemented cancellation rules.

### 13.4 Booking Location

Supported booking locations:

| Value | Meaning |
|---|---|
| `at_provider` | Provider's location |
| `at_customer_home` | Customer's home |
| `at_event_venue` | Event venue |

Test required location-specific fields and reject unsupported values.

### 13.5 Booking Persistence

After creating a booking, verify:

- Correct customer.
- Correct provider.
- Correct staff member, where applicable.
- Correct service.
- Correct date and time.
- Correct location.
- Correct initial status.
- Correct duration and pricing information.

---

## 14. Booking Conflict and Concurrency Testing

Pellora must prevent overlapping active bookings for the same staff member.

API tests should validate conflict handling.

### 14.1 Sequential Conflict Test

1. Create a booking for a staff member.
2. Submit another booking for an overlapping time.
3. Verify that the second booking is rejected or handled according to the configured workflow.

### 14.2 Concurrent Conflict Test

Two independent requests attempt to reserve overlapping time for the same staff member.

Expected result:

- The database remains consistent.
- Conflicting active bookings are not both committed.
- The losing request receives an appropriate response.
- The failure is handled without exposing internal database errors.

### 14.3 Database Requirements

Use PostgreSQL for tests that depend on PostgreSQL-specific constraints.

If Pellora uses a PostgreSQL exclusion constraint with `btree_gist`, verify that the constraint is active and correctly prevents overlapping ranges.

Do not rely only on SQLite for these tests.

---

## 15. Timezone API Testing

Pellora stores timestamps in UTC and displays them in the relevant business timezone.

The default business timezone is `Asia/Kolkata`.

Test:

- UTC timestamp persistence.
- Local-time conversion.
- Date boundaries.
- Midnight transitions.
- Daylight-saving behavior for supported non-Indian business timezones.
- Booking retrieval.
- Availability queries.
- Invalid timezone inputs.

Example:

```python
def test_booking_datetime_is_timezone_aware(booking):
    assert booking.start_datetime.tzinfo is not None
```

Use timezone-aware values throughout the application.

Avoid tests that depend on the machine's local timezone.

---

## 16. Notification API Testing

Notification-related API tests should validate:

- Notification creation.
- Recipient association.
- Notification type.
- Booking association.
- Read/unread status.
- Notification preferences.
- Authorization.
- Duplicate event prevention where required.

External delivery should be tested separately using mocks or sandbox services.

A successful API response does not necessarily mean that an external email or push notification has been delivered.

---

## 17. File Upload API Testing

If file uploads are enabled, test:

- Valid file upload.
- Unsupported file type.
- Oversized file.
- Invalid MIME type.
- Empty file.
- Malformed image.
- Unauthorized upload.
- Unauthorized download.
- Filename handling.
- Storage failure.

Verify that uploaded files follow configured validation and storage rules.

Do not trust client-provided filenames or MIME types without server-side validation.

---

## 18. API Error Handling Testing

Every endpoint should return predictable error responses.

Test:

- Missing required fields.
- Invalid field values.
- Invalid identifiers.
- Missing authentication.
- Insufficient permissions.
- Resource not found.
- Booking conflicts.
- Rate limiting.
- Unexpected internal errors.

### Error Response Requirements

Responses should:

- Use appropriate HTTP status codes.
- Provide safe, useful error messages.
- Avoid exposing stack traces.
- Avoid exposing SQL statements.
- Avoid revealing credentials.
- Avoid returning unnecessary personal information.

---

## 19. API Security Testing

Security testing should include:

### Input Validation

- Invalid data types.
- Excessively long values.
- Unexpected nested fields.
- Invalid identifiers.
- Malformed JSON.
- Invalid query parameters.

### Access Control

- Missing authentication.
- Invalid authentication.
- Role restrictions.
- Object ownership.
- Cross-provider access.
- Cross-customer access.

### Abuse Prevention

- Repeated login attempts.
- Excessive booking requests.
- Rate-limit enforcement.
- Oversized requests.
- Repeated resource creation.

### Injection and Data Exposure

- SQL injection attempts.
- Unsafe filtering inputs.
- Sensitive field exposure.
- Error-message information leakage.

Security tests should validate that the backend safely handles malicious input without exposing internal implementation details.

---

## 20. API Contract Testing

API contract testing ensures consistency between the backend API and its consumers.

Pellora uses OpenAPI documentation generated through `drf-spectacular`.

Validate:

- Endpoint paths.
- HTTP methods.
- Request schemas.
- Response schemas.
- Required properties.
- Field types.
- Authentication requirements.
- Error response schemas.
- Pagination structure.

### Schema Validation

Generate the OpenAPI schema as part of CI.

Example:

```bash
python manage.py spectacular \
  --file schema.yml \
  --validate
```

Review schema changes when API behavior changes.

Avoid silently removing or renaming fields used by Angular or Flutter.

### Backward Compatibility

Before introducing breaking API changes:

1. Identify affected frontend and mobile consumers.
2. Review current API usage.
3. Assess migration requirements.
4. Update documentation.
5. Coordinate application releases.
6. Remove deprecated behavior only after the compatibility plan permits it.

---

## 21. Example API Tests with DRF

### 21.1 Successful API Request

```python
import pytest
from rest_framework.test import APIClient


@pytest.mark.django_db
def test_service_list_returns_success():
    client = APIClient()

    response = client.get("/api/v1/services/")

    assert response.status_code == 200
```

### 21.2 Unauthenticated Request

```python
@pytest.mark.django_db
def test_protected_endpoint_requires_authentication():
    client = APIClient()

    response = client.get("/api/v1/bookings/")

    assert response.status_code == 401
```

The exact expected status depends on the configured authentication and permission behavior.

### 21.3 Authenticated Request

```python
@pytest.mark.django_db
def test_customer_can_access_own_bookings(
    customer,
    booking,
):
    client = APIClient()

    client.force_authenticate(user=customer)

    response = client.get("/api/v1/bookings/")

    assert response.status_code == 200
```

### 21.4 Invalid Booking Request

```python
@pytest.mark.django_db
def test_booking_rejects_invalid_payload(api_client, customer):
    api_client.force_authenticate(user=customer)

    response = api_client.post(
        "/api/v1/bookings/",
        {
            "service": None,
            "booking_date": "invalid-date",
        },
        format="json",
    )

    assert response.status_code == 400
```

These examples are starting points. Actual fixtures, endpoints, authentication behavior, and serializers must match the implemented backend.

---

## 22. API Test Data Management

API tests should use predictable and isolated data.

Recommended entities:

- Customers.
- Providers.
- Staff members.
- Services.
- Availability schedules.
- Bookings.
- Notifications.

Use pytest fixtures or factories to create required records.

Guidelines:

- Avoid depending on execution order.
- Avoid shared mutable records.
- Use unique identifiers.
- Clean up test data.
- Avoid production data.
- Test invalid and boundary values.
- Use realistic relationships.

Refer to [Test Data Management](test-data-management.md).

---

## 23. API Performance Testing

API performance tests should evaluate important backend endpoints.

Prioritize:

- Service discovery.
- Provider listing.
- Availability lookup.
- Booking creation.
- Booking retrieval.
- Provider dashboard queries.
- Authentication.

Measure:

- Response time.
- Throughput.
- Error rate.
- Database query count.
- Resource utilization.
- Behavior under concurrent requests.

Use dedicated performance tests rather than making ordinary functional API tests dependent on strict timing thresholds.

Performance targets should be established using expected traffic and deployment capacity.

---

## 24. API Testing in CI/CD

API tests should execute automatically during backend validation.

Suggested workflow:

```mermaid
flowchart TD
    A["Code Push or Pull Request"] --> B["Install Dependencies"]
    B --> C["Start PostgreSQL"]
    C --> D["Apply Migrations"]
    D --> E["Run Linting"]
    E --> F["Run Unit Tests"]
    F --> G["Run API Tests"]
    G --> H["Validate OpenAPI Schema"]
    H --> I["Publish Test Results"]
```

CI should:

- Use a dedicated database.
- Apply migrations.
- Run authentication tests.
- Run permission tests.
- Run booking tests.
- Run API contract validation.
- Report failures.
- Prevent deployment when required checks fail.

Concurrency tests should run against PostgreSQL with suitable database isolation and independent connections.

---

## 25. API Test Reporting

API test reports should include:

- Test name.
- Endpoint.
- HTTP method.
- Expected result.
- Actual result.
- Execution status.
- Failure details.
- Relevant request identifier.
- Environment information.

Never include:

- Passwords.
- Access tokens.
- Refresh tokens.
- Secret keys.
- Sensitive customer information.

Failure reports should contain enough context to reproduce issues without exposing confidential data.

---

## 26. API Testing Checklist

### Authentication

- [ ] Registration is validated.
- [ ] Login is validated.
- [ ] Token refresh is validated.
- [ ] Invalid credentials are rejected.
- [ ] Protected endpoints require authentication.

### Authorization

- [ ] Customer permissions are tested.
- [ ] Provider permissions are tested.
- [ ] Staff permissions are tested.
- [ ] Administrator permissions are tested.
- [ ] Object-level ownership is enforced.

### Business Logic

- [ ] Service APIs are tested.
- [ ] Provider APIs are tested.
- [ ] Availability APIs are tested.
- [ ] Booking creation is tested.
- [ ] Booking cancellation is tested.
- [ ] Booking status transitions are tested.
- [ ] Booking conflicts are tested.
- [ ] Timezone behavior is tested.

### API Quality

- [ ] Request validation works.
- [ ] Response structures are consistent.
- [ ] Error responses are safe.
- [ ] Pagination is validated where applicable.
- [ ] OpenAPI documentation is validated.
- [ ] Backward compatibility is reviewed.

### Security and Reliability

- [ ] Invalid input is rejected.
- [ ] Sensitive information is protected.
- [ ] Rate limiting is tested.
- [ ] File uploads are validated.
- [ ] Database constraints are tested.
- [ ] Concurrency behavior is tested.

### Automation

- [ ] API tests run locally.
- [ ] API tests run in CI.
- [ ] Test data is isolated.
- [ ] Test reports are generated.
- [ ] Failures are reproducible.

---

## 27. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Testing Standards](testing-standards.md)
- [Test Organization](test-organization.md)
- [Test Data Management](test-data-management.md)
- [Test Automation](test-automation.md)
- [Regression Testing](regression-testing.md)
- [End-to-End Testing](end-to-end-testing.md)
- [Performance Testing](performance-testing.md)
- [Accessibility Testing](accessibility-testing.md)
- [Compatibility Testing](compatibility-testing.md)
- [User Acceptance Testing](user-acceptance-testing.md)
- [Bug Reporting and Defect Management](bug-reporting-and-defect-management.md)
- [Release Quality Assurance](release-quality-assurance.md)
- [Testing Checklist](testing-checklist.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [API Standards](../backend/api-standards.md)
- [API Documentation](../backend/api-documentation.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Security Architecture](../security/security-architecture.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

## 28. Maintenance

Review this document whenever:

- API endpoints are introduced or removed.
- Request or response schemas change.
- Authentication behavior changes.
- Authorization rules change.
- Booking business rules change.
- Database constraints change.
- External integrations are introduced.
- API performance requirements change.

API testing must protect the reliability and compatibility of the Pellora backend for every supported application client.