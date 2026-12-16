# API Testing

## 1. Purpose

This document defines the API testing strategy for Pellora's Django REST Framework backend.

API testing verifies that backend endpoints behave correctly and consistently for Angular, Flutter, and other authorized API consumers.

Testing should validate:

- Endpoint availability and behavior.
- Request and response contracts.
- Authentication and authorization.
- Input validation.
- Business rules.
- Booking and availability workflows.
- Database integrity.
- Error handling.
- Rate limiting.
- External integration behavior.
- API security.
- Backward compatibility.

The backend is the source of truth for business logic, permissions, booking status, and availability. API tests must verify these responsibilities independently of frontend and mobile implementations.

## 2. Testing objectives

The main objectives are:

1. Verify every implemented API endpoint.
2. Ensure correct HTTP status codes.
3. Validate request and response structures.
4. Prevent unauthorized resource access.
5. Verify business rules at the API boundary.
6. Detect regressions before deployment.
7. Test concurrent booking operations.
8. Verify consistent behavior across clients.
9. Validate external integration failure handling.
10. Maintain reliable API documentation.

## 3. API testing architecture

```mermaid
flowchart TD
    A["API Test Suite"] --> B["Authentication Tests"]
    A --> C["Authorization Tests"]
    A --> D["Request Validation Tests"]
    A --> E["Business Logic Tests"]
    A --> F["Database Integration Tests"]
    A --> G["Security Tests"]
    A --> H["External Integration Tests"]

    B --> I["Django REST Framework API"]
    C --> I
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J["PostgreSQL"]
    I --> K["Mocked or Sandbox Services"]
```

API tests should exercise the backend through HTTP-level interfaces where practical.

Direct service or model tests remain useful for testing internal business logic.

## 4. Technology stack

| Technology | Purpose |
|---|---|
| Python | Backend test language |
| pytest | Test runner |
| pytest-django | Django integration |
| Django REST Framework APIClient | API request testing |
| PostgreSQL | Database integration testing |
| Factory Boy or fixtures | Test data creation |
| unittest.mock | Mocking external dependencies |
| drf-spectacular | OpenAPI schema generation |
| GitHub Actions | Automated test execution |

The exact test-data factory library can be selected during implementation.

## 5. Test organization

API tests should be organized by resource or application.

Example backend structure:

```text
pellora-back/
├── apps/
│   ├── accounts/
│   │   ├── tests/
│   │   │   ├── test_auth_api.py
│   │   │   ├── test_user_api.py
│   │   │   └── test_permissions.py
│   │
│   ├── providers/
│   │   └── tests/
│   │       ├── test_provider_api.py
│   │       └── test_staff_api.py
│   │
│   ├── services/
│   │   └── tests/
│   │       └── test_service_api.py
│   │
│   ├── availability/
│   │   └── tests/
│   │       └── test_availability_api.py
│   │
│   ├── bookings/
│   │   └── tests/
│   │       ├── test_booking_api.py
│   │       └── test_booking_permissions.py
│   │
│   └── notifications/
│       └── tests/
│           └── test_notification_api.py
│
└── tests/
    ├── api/
    ├── integration/
    └── security/
```

This is a suggested organization. Test placement should remain consistent with the actual Django application structure.

## 6. API test categories

### 6.1 Endpoint tests

Verify:

- Correct URL routing.
- Supported HTTP methods.
- Expected status codes.
- Response content.
- Response structure.
- Pagination behavior.
- Filtering and sorting.
- Authentication requirements.

### 6.2 Validation tests

Verify that invalid input is rejected.

Examples:

- Missing required fields.
- Invalid identifiers.
- Invalid date formats.
- Unsupported enumeration values.
- Negative prices where prohibited.
- Invalid durations.
- Invalid file uploads.
- Excessively long strings.

### 6.3 Authorization tests

Verify that users can access only permitted resources.

Examples:

- Customers cannot retrieve another customer's booking.
- Providers cannot edit another provider's services.
- Staff cannot access unauthorized provider records.
- Regular users cannot access administrative endpoints.

### 6.4 Business-rule tests

Verify domain behavior through API operations.

Examples:

- Booking creation requires an eligible service.
- Booking duration is calculated by the backend.
- Booking prices are authoritative on the server.
- Unavailable time slots cannot be reserved.
- Invalid booking transitions are rejected.

### 6.5 Integration tests

Verify interactions between the API and:

- PostgreSQL.
- Background tasks.
- Email services.
- Firebase Cloud Messaging.
- File storage.
- Future maps and payment integrations.

External systems should generally be mocked or accessed through dedicated sandbox environments.

## 7. Using DRF APIClient

Django REST Framework provides `APIClient` for API testing.

Example:

```python
import pytest
from rest_framework.test import APIClient


@pytest.mark.django_db
def test_public_service_list():
    client = APIClient()

    response = client.get("/api/v1/services/")

    assert response.status_code == 200
```

The example assumes that the service-list endpoint is publicly accessible and returns HTTP 200.

Tests must use the actual configured endpoint and expected response behavior.

## 8. Authentication testing

Authentication tests should cover the complete authentication lifecycle.

Test scenarios:

| Scenario | Expected behavior |
|---|---|
| Valid credentials | Authentication succeeds |
| Invalid password | Authentication fails |
| Unknown account | Authentication fails safely |
| Missing credentials | Authentication rejected |
| Invalid token | Protected request rejected |
| Expired access token | Request rejected |
| Valid refresh token | New access token issued |
| Revoked refresh token | Refresh rejected |
| Logged-out session | Revoked credentials cannot be reused where supported |

Example:

```python
@pytest.mark.django_db
def test_protected_endpoint_requires_authentication():
    client = APIClient()

    response = client.get("/api/v1/bookings/")

    assert response.status_code == 401
```

The actual status code should match the configured authentication behavior.

### Authentication test checklist

- [ ] Login succeeds with valid credentials.
- [ ] Invalid credentials are rejected.
- [ ] Missing credentials are rejected.
- [ ] Invalid JWTs are rejected.
- [ ] Expired tokens are handled correctly.
- [ ] Refresh-token behavior is verified.
- [ ] Logout or token revocation works.
- [ ] Sensitive authentication data is not exposed.

## 9. Authorization testing

Authorization tests must verify both role permissions and resource ownership.

Create separate test users for:

- Customer.
- Provider.
- Staff.
- Administrator.

The actual user model and role structure should determine the test fixtures.

Example:

```python
@pytest.mark.django_db
def test_customer_cannot_access_another_customer_booking(
    customer_a,
    customer_b,
    booking_for_customer_b,
):
    client = APIClient()
    client.force_authenticate(user=customer_a)

    response = client.get(
        f"/api/v1/bookings/{booking_for_customer_b.id}/"
    )

    assert response.status_code in (403, 404)
```

Returning either 403 or 404 may be appropriate depending on the resource-disclosure policy.

Tests should confirm that unauthorized users cannot obtain sensitive resource details.

## 10. User API testing

Test account-related operations.

Scenarios:

- User registration.
- Profile retrieval.
- Profile updates.
- Contact information changes.
- Account status changes.
- Password reset.
- Account deactivation.
- Unauthorized profile access.

Verify that users cannot modify protected fields such as administrative roles or account ownership through ordinary profile updates.

## 11. Provider API testing

Provider API tests should cover:

- Provider profile creation.
- Profile retrieval.
- Profile updates.
- Business information.
- Service area configuration.
- Provider discovery.
- Provider activation and suspension.
- Provider ownership permissions.

Verify that private provider information is not exposed through public discovery endpoints.

## 12. Staff API testing

Test:

- Staff creation.
- Staff listing.
- Staff detail retrieval.
- Staff updates.
- Staff deactivation.
- Staff service assignments.
- Provider ownership.
- Staff permissions.

Important scenarios:

- A provider cannot manage another provider's staff.
- Inactive staff cannot receive new eligible bookings.
- Existing booking history remains accessible according to permissions.
- Staff deactivation does not silently cancel existing bookings.

## 13. Service API testing

Test service operations:

- Service creation.
- Service listing.
- Service detail retrieval.
- Service updates.
- Service deactivation.
- Price validation.
- Duration validation.
- Location compatibility.
- Staff assignment.
- Provider ownership.

Important business rules:

- Service price is validated on the backend.
- Duration must satisfy configured constraints.
- Inactive services are not offered for new bookings.
- Unauthorized providers cannot modify another provider's services.
- Existing bookings retain appropriate historical service and price information.

## 14. Availability API testing

Availability tests are important because they directly influence booking correctness.

Test scenarios:

- Provider working hours.
- Staff working hours.
- Staff availability.
- Unavailable periods.
- Existing bookings.
- Service duration.
- Buffer periods where configured.
- Timezone conversion.
- Invalid date ranges.
- Overlapping schedules.

Verify that the API does not expose unavailable slots as bookable.

### 14.1 Timezone testing

Pellora stores timestamps in UTC and displays them in the relevant provider or business timezone.

The default business timezone is Asia/Kolkata unless configured otherwise.

Test:

- UTC input and output.
- Local timezone conversion.
- Daylight-saving transitions for supported international timezones.
- Date boundaries.
- Midnight transitions.
- Invalid or ambiguous local times.
- Booking date filters.

Avoid comparing naive timestamps with timezone-aware timestamps.

## 15. Booking API testing

Booking API tests should cover the full booking lifecycle.

Supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Supported locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### 15.1 Booking creation

Test:

- Valid booking creation.
- Missing required fields.
- Invalid service.
- Invalid provider.
- Invalid staff assignment.
- Invalid booking location.
- Unavailable time slot.
- Invalid date or timestamp.
- Customer ownership.
- Server-calculated price and duration.

### 15.2 Booking state transitions

Test valid and invalid transitions.

Example:

| Current status | Requested status | Expected result |
|---|---|---|
| requested | confirmed | Allowed when authorized |
| confirmed | completed | Allowed when authorized |
| confirmed | cancelled | Subject to policy |
| confirmed | no_show | Allowed when authorized |
| completed | confirmed | Rejected |
| cancelled | confirmed | Rejected unless an explicit restoration policy exists |

The final transition matrix must match the implemented booking rules.

### 15.3 Booking cancellation

Test:

- Customer cancellation permissions.
- Provider cancellation permissions.
- Invalid booking identifiers.
- Cancellation policy enforcement.
- Repeated cancellation requests.
- Notification behavior.
- Audit history.

### 15.4 Booking rescheduling

Test:

- Valid rescheduling.
- Unavailable replacement slot.
- Invalid replacement time.
- Unauthorized rescheduling.
- Concurrent rescheduling.
- Original booking preservation when the operation fails.

### 15.5 Booking concurrency

Concurrent booking attempts must be tested against PostgreSQL.

Important cases:

- Two customers request the same staff member and time.
- Two requests attempt overlapping bookings.
- A booking is created while another request is rescheduling.
- A booking is created while availability is being changed.

The planned PostgreSQL exclusion constraint using `btree_gist` should prevent overlapping active bookings per staff member.

Tests should verify the actual database constraint rather than relying exclusively on mocked query results.

Use a PostgreSQL test database for these cases. SQLite does not reproduce PostgreSQL-specific exclusion-constraint behavior.

## 16. Notification API testing

Test:

- Notification listing.
- Notification detail retrieval.
- Read and unread status.
- Unread count.
- Notification preferences.
- Device token registration.
- Device token replacement.
- Device token removal.
- User ownership.

External notification delivery should be tested separately from notification record creation.

For example, successfully creating a notification record does not prove that a push notification reached the device.

FCM provider calls should normally be mocked in ordinary automated tests.

## 17. Media API testing

Test:

- Valid file upload.
- Unsupported file type.
- Incorrect MIME type.
- Invalid file content.
- File size limits.
- Unauthorized upload.
- Private media access.
- File replacement.
- File deletion.
- Metadata validation.
- Storage failure handling.

Verify that uploaded files cannot be accessed by unauthorized users.

Test storage adapter behavior independently from the selected storage provider.

## 18. Administration API testing

Administrative endpoints require strict permission testing.

Test:

- Administrative user listing.
- Provider approval.
- Provider rejection.
- Provider suspension.
- User activation and suspension.
- Booking administration.
- Audit log access.
- Administrative reporting.
- Role restrictions.

Verify that ordinary users cannot grant themselves administrative permissions.

Audit records should be created for sensitive administrative actions.

## 19. Request and response contract testing

API tests should verify consistency with the documented contract.

Validate:

- JSON structure.
- Field names.
- Field data types.
- Required fields.
- Nullable values.
- Enumeration values.
- Date and timestamp formats.
- Decimal-safe monetary values.
- Pagination metadata.
- Error response structure.

Example:

```python
def test_error_response_structure(response):
    assert response.status_code == 400

    assert response.data["success"] is False
    assert "error" in response.data
    assert "code" in response.data["error"]
    assert "message" in response.data["error"]
```

The example assumes Pellora adopts the proposed standardized error envelope.

## 20. Pagination, filtering, and sorting tests

Test collection endpoint behavior.

Scenarios:

- Default pagination.
- Custom page size.
- Maximum page size.
- Invalid page number.
- Empty results.
- Valid filters.
- Invalid filters.
- Search behavior.
- Ordering.
- Stable ordering between requests.
- Permission filtering before pagination.

Verify that pagination does not reveal records outside the user's authorization scope.

## 21. Rate limiting tests

Rate limiting should be tested against configured policies.

Scenarios:

- Repeated login attempts.
- Repeated password reset requests.
- Excessive booking creation.
- Excessive availability requests.
- Excessive uploads.
- Authenticated-user limits.
- Anonymous-user limits.
- HTTP 429 responses.
- `Retry-After` behavior where configured.

Test infrastructure-dependent throttling using the same type of shared cache or gateway configuration expected in the relevant environment.

Do not assume local in-memory test configuration reproduces production rate-limit behavior.

## 22. External integration testing

Pellora integrates with or plans to integrate with external services.

| Integration | Testing approach |
|---|---|
| Email | Mock provider and test sandbox |
| Firebase Cloud Messaging | Mock adapter and controlled test project |
| WhatsApp click-to-chat | Validate generated destination and message content |
| File storage | Mock adapter and isolated test storage |
| Maps | Sandbox or mocked provider |
| Payment gateway | Provider sandbox and verified webhook tests |

Maps and payment gateway integrations remain future capabilities.

Tests should verify:

- Successful operations.
- Provider timeouts.
- Invalid responses.
- Authentication failures.
- Rate limits.
- Retry behavior.
- Duplicate webhook events.
- Partial failures.
- Logging and error handling.

Never use live payment operations in ordinary automated tests.

## 23. Webhook testing

Webhook endpoints require dedicated security tests.

Test:

- Valid signatures.
- Invalid signatures.
- Missing signatures.
- Expired timestamps where applicable.
- Duplicate event identifiers.
- Malformed payloads.
- Unexpected event types.
- Repeated delivery.
- Out-of-order events.
- Processing failures.
- Controlled replay.

Verify that webhook processing is idempotent where required.

## 24. API security testing

Security tests should cover common API vulnerabilities.

Important categories:

- Broken object-level authorization.
- Broken authentication.
- Broken function-level authorization.
- Excessive data exposure.
- Mass assignment.
- Injection vulnerabilities.
- Rate-limit bypass.
- File upload abuse.
- Sensitive information leakage.
- Improper error handling.
- Webhook spoofing.
- Insecure direct object references.

Security testing should include automated checks and periodic manual review.

Refer to `../security/security-testing.md` for the broader security testing strategy.

## 25. OpenAPI schema testing

Pellora uses `drf-spectacular` for OpenAPI documentation.

Schema tests should verify:

- Schema generation succeeds.
- Schema validation passes.
- Implemented endpoints are represented.
- Authentication schemes are accurate.
- Request and response schemas are correct.
- Enumeration values are documented.
- Deprecated endpoints are identified appropriately.

Example command:

```bash
python manage.py spectacular \
  --file schema.yml \
  --validate
```

OpenAPI validation does not prove that endpoint behavior matches the schema. Contract and integration tests are still necessary.

## 26. Test data management

API tests should use isolated and reproducible data.

Recommended entities:

- Customers.
- Providers.
- Staff.
- Services.
- Availability schedules.
- Bookings.
- Notifications.
- Media records.

Requirements:

- Use synthetic data.
- Avoid unnecessary production data.
- Create isolated test records.
- Reset database state between tests where required.
- Avoid dependencies on test execution order.
- Use deterministic timestamps where practical.
- Keep test credentials separate from production credentials.

Test factories or fixtures should make setup reusable and readable.

## 27. Test environment

Recommended environments:

| Environment | Purpose |
|---|---|
| Local | Developer API testing |
| CI | Automated regression and integration tests |
| Development | Shared feature validation |
| Staging | Release candidate validation |
| Production | Controlled smoke tests |

Ordinary automated test suites must not run against production data.

Production smoke tests should be limited, authorized, and designed not to create unintended customer bookings or notifications.

## 28. CI automation

API tests should run automatically through GitHub Actions.

Recommended pipeline:

```mermaid id="o7xw13"
flowchart TD
    A["Pull Request"] --> B["Install Dependencies"]
    B --> C["Start PostgreSQL"]
    C --> D["Run Django Checks"]
    D --> E["Run API Tests"]
    E --> F["Run Security Checks"]
    F --> G["Validate OpenAPI Schema"]
    G --> H["Publish Test Results"]
```

Example command sequence:

```bash
python manage.py check

pytest apps/ --maxfail=1

python manage.py spectacular \
  --file schema.yml \
  --validate
```

The exact commands should match the repository's test organization and CI configuration.

Pull requests should not be merged when required API tests fail.

## 29. Test coverage

Coverage should be monitored as an indicator of test completeness.

Important coverage areas:

- Authentication.
- Authorization.
- Provider management.
- Staff management.
- Services.
- Availability.
- Booking lifecycle.
- Notifications.
- Media.
- Administration.
- Security-sensitive operations.
- Error handling.

High code coverage does not automatically indicate high test quality.

Tests should focus on meaningful behavior, edge cases, and failure scenarios.

## 30. Defect handling

When an API test identifies a defect:

1. Record the failing endpoint and environment.
2. Capture the request and response safely.
3. Identify expected versus actual behavior.
4. Check relevant logs and correlation IDs.
5. Determine the root cause.
6. Add or update a regression test.
7. Fix the defect.
8. Rerun related API tests.
9. Verify the fix in the appropriate environment.

Never include passwords, tokens, or unnecessary personal information in bug reports.

## 31. API testing checklist

### General

- [ ] All implemented endpoints have relevant tests.
- [ ] HTTP methods are validated.
- [ ] Status codes are correct.
- [ ] Request schemas are tested.
- [ ] Response schemas are tested.
- [ ] Error handling is tested.

### Authentication and authorization

- [ ] Authentication failures are tested.
- [ ] Token lifecycle is tested.
- [ ] Role permissions are tested.
- [ ] Object ownership is tested.
- [ ] Administrative access is restricted.

### Business workflows

- [ ] Provider operations are tested.
- [ ] Staff operations are tested.
- [ ] Service operations are tested.
- [ ] Availability rules are tested.
- [ ] Booking creation is tested.
- [ ] Booking transitions are tested.
- [ ] Cancellation and rescheduling are tested.
- [ ] Booking concurrency is tested against PostgreSQL.

### Integrations and security

- [ ] Notification behavior is tested.
- [ ] Media access is tested.
- [ ] External integration failures are tested.
- [ ] Webhook security is tested.
- [ ] Rate limiting is tested.
- [ ] Sensitive data exposure is checked.

### Automation and quality

- [ ] Tests run in CI.
- [ ] Test data is isolated.
- [ ] OpenAPI validation runs in CI.
- [ ] Regression tests are maintained.
- [ ] Test failures block required quality gates.

## 32. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [Booking Endpoints](booking-endpoints.md)
- [Availability Endpoints](availability-endpoints.md)
- [Rate Limiting](rate-limiting.md)
- [OpenAPI and Swagger](openapi-and-swagger.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Testing Strategy](../testing/testing-strategy.md)
- [Security Testing](../security/security-testing.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

**Document status:** API testing standards.

**Important:** Test cases and endpoint examples in this document are guidelines. Final tests must reflect implemented API routes, serializers, permissions, database constraints, and integration behavior.