# Pellora Test Data Management

## 1. Purpose

This document defines how test data should be created, maintained, isolated, and cleaned up across Pellora's applications.

Reliable test data is essential for:

- Reproducible test results.
- Accurate business rule validation.
- Independent test execution.
- Database integrity.
- Booking and availability testing.
- Security and permission testing.
- CI/CD reliability.
- Protecting real customer information.

Test data must be synthetic by default and must never unnecessarily expose production customer information.

---

## 2. Scope

This document applies to all Pellora repositories and testing environments.

| Repository | Test Data |
|---|---|
| `pellora-back` | Django models, database fixtures, factories, API payloads |
| `pellora-front` | Mock API responses, component data, browser test fixtures |
| `pellora-app` | Mock repositories, model objects, widget test data |
| `pellora-docs` | Documentation examples and sample datasets |

It covers:

- Test data creation.
- Test data organization.
- Test data isolation.
- Synthetic data generation.
- Database fixtures.
- Booking scenarios.
- User and provider scenarios.
- Timezone-related data.
- External service test data.
- Cleanup and retention.
- Production data protection.

---

## 3. Core Principles

### 3.1 Synthetic Data by Default

Use artificially generated data for automated tests.

Examples:

- `customer@example.test`
- `provider@example.test`
- `staff@example.test`
- `test-booking-001`

Avoid using real customer names, phone numbers, email addresses, addresses, or booking information.

### 3.2 Test Independence

Each test should create or receive the data it needs.

A test must not depend on another test having run first.

### 3.3 Data Isolation

Test data should be isolated between:

- Individual tests.
- Test suites.
- Developers.
- CI jobs.
- Testing environments.

### 3.4 Reproducibility

Tests should use predictable data and controlled conditions.

Avoid relying on random values without a fixed seed or explicit assertions.

### 3.5 Cleanup

Temporary test data should be cleaned up when the test or test environment no longer needs it.

### 3.6 Backend Authority

The backend remains the source of truth for:

- Booking status.
- Availability.
- Booking conflicts.
- Pricing rules.
- Permissions.
- Booking location validation.

Frontend and mobile test data should reflect backend API contracts rather than independently defining business rules.

---

## 4. Test Data Categories

Pellora requires several categories of test data.

| Category | Examples | Purpose |
|---|---|---|
| User data | Customers, providers, staff | Authentication and authorization |
| Service data | Haircut, facial, grooming | Service discovery and booking |
| Availability data | Working hours, blocked slots | Scheduling tests |
| Booking data | Requested, confirmed, completed | Booking lifecycle tests |
| Location data | Studio, customer home, event venue | Location validation |
| Pricing data | Service prices, additional charges | Pricing tests |
| Notification data | Email and push payloads | Notification tests |
| File data | Profile images, service images | Upload and download tests |
| Time data | Dates, timezones, durations | Scheduling and date validation |
| Permission data | Roles and ownership relationships | Access control tests |

---

## 5. User Test Data

### 5.1 User Roles

Create synthetic users representing the supported application roles.

| Role | Example |
|---|---|
| Customer | customer@example.test |
| Provider | provider@example.test |
| Staff | staff@example.test |
| Administrator | admin@example.test |

The actual role model must follow the implemented authentication and authorization architecture.

### 5.2 User Scenarios

Test data should cover:

- Newly registered customer.
- Verified customer.
- Unverified customer.
- Active provider.
- Inactive provider.
- Provider with multiple staff members.
- Staff member with restricted permissions.
- Administrator.
- Suspended or disabled account.
- User without required profile information.

### 5.3 Ownership Relationships

Create relationships between customers, providers, and bookings.

For example:

```text
Provider A
├── Staff Member A1
├── Staff Member A2
├── Service A
├── Service B
└── Bookings
    ├── Booking A
    └── Booking B

Provider B
├── Staff Member B1
├── Service C
└── Booking C
```

These relationships support tests for:

- Provider ownership.
- Staff permissions.
- Customer booking access.
- Cross-provider data isolation.
- Unauthorized modification attempts.

---

## 6. Service Test Data

Create services representing different beauty, grooming, and wellness categories.

Example:

| Service | Duration | Example Price |
|---|---:|---:|
| Haircut | 30 minutes | ₹300 |
| Facial | 60 minutes | ₹800 |
| Hair Styling | 45 minutes | ₹500 |
| Grooming Package | 90 minutes | ₹1,200 |

These are illustrative test values, not actual Pellora pricing.

Test scenarios should include:

- Active service.
- Inactive service.
- Service with missing optional information.
- Service with different durations.
- Service with different prices.
- Service available at a provider studio.
- Service supporting customer-home appointments.
- Service supporting event-venue appointments.
- Service unavailable for a selected staff member.

Avoid assuming every provider offers every location type.

---

## 7. Booking Test Data

Booking data is particularly important because Pellora depends on accurate scheduling.

### 7.1 Booking Statuses

Test data should cover all supported statuses:

| Status | Test Purpose |
|---|---|
| `requested` | Booking awaiting provider action |
| `confirmed` | Confirmed appointment |
| `completed` | Finished appointment |
| `cancelled` | Cancelled appointment |
| `no_show` | Customer did not attend |

### 7.2 Booking Locations

Test all supported booking locations:

| Location | Description |
|---|---|
| `at_provider` | Appointment at provider's location |
| `at_customer_home` | Appointment at customer's home |
| `at_event_venue` | Appointment at an event venue |

### 7.3 Booking Scenarios

Prepare data for:

- New booking request.
- Confirmed booking.
- Booking awaiting provider response.
- Customer cancellation.
- Provider cancellation.
- Completed booking.
- No-show booking.
- Booking with multiple services, if supported.
- Booking with multiple staff members, if supported.
- Booking with additional location information.
- Booking with an unavailable time slot.
- Booking with an overlapping appointment.
- Booking in the past.
- Booking close to the current time.
- Booking across midnight.
- Booking near daylight-saving transitions where relevant.

The exact supported booking combinations must follow the backend implementation.

---

## 8. Availability Test Data

Availability testing requires carefully controlled scheduling data.

### 8.1 Working Hours

Create providers and staff with different working schedules.

Examples:

- Monday to Friday availability.
- Weekend availability.
- Different opening and closing times.
- Split working shifts.
- Staff-specific schedules.
- Providers with no availability configured.

### 8.2 Blocked Time

Create scenarios involving:

- Lunch breaks.
- Personal leave.
- Holidays.
- Temporary unavailability.
- Full-day closures.
- Part-day closures.
- Existing appointments.

### 8.3 Conflict Scenarios

Prepare test data for:

- Two bookings at the same time for one staff member.
- Two bookings with partially overlapping durations.
- Back-to-back bookings.
- Bookings with buffer time, if supported.
- Different staff members with simultaneous bookings.
- Bookings belonging to different providers.
- Cancelled bookings that should no longer block availability.
- Active bookings that must prevent overlapping appointments.

The backend must enforce booking conflict rules. Frontend and mobile test data should verify the resulting API behavior.

### 8.4 Database Constraint Testing

When testing PostgreSQL exclusion constraints, use PostgreSQL rather than relying exclusively on SQLite or mocked database behavior.

Test both:

- Application-level availability validation.
- Database-level protection against concurrent conflicting writes.

---

## 9. Date and Time Test Data

Pellora stores timestamps in UTC and displays appointment times in the relevant business timezone.

The default business timezone is `Asia/Kolkata`.

### 9.1 Timezone Scenarios

Include:

- Booking in the default business timezone.
- Customer and provider in different timezones.
- UTC-to-local conversion.
- Local-to-UTC conversion.
- Date changes after timezone conversion.
- Daylight-saving transitions for supported international regions.
- Invalid timezone identifiers.
- Missing timezone configuration.

### 9.2 Fixed Time

Avoid relying on the real current time in automated tests.

Use controlled dates and times.

Example:

```python
from datetime import datetime, timezone

FIXED_NOW = datetime(
    2026,
    12,
    16,
    10,
    0,
    tzinfo=timezone.utc,
)
```

Use an appropriate clock abstraction or time-freezing utility when testing time-dependent backend behavior.

### 9.3 Boundary Conditions

Test:

- Appointment starting at opening time.
- Appointment ending at closing time.
- Appointment starting immediately after another booking.
- Appointment extending beyond closing time.
- Appointment crossing midnight.
- Booking in the past.
- Booking at the earliest permitted advance-booking time.
- Booking at the latest permitted advance-booking time.

Boundary expectations must match the actual business rules.

---

## 10. Backend Test Data Factories

Factories should create valid model objects with minimal setup.

A factory library such as `factory_boy` may be used for Django tests.

Illustrative example:

```python
import factory


class CustomerFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = "accounts.User"

    email = factory.Sequence(
        lambda n: f"customer-{n}@example.test"
    )
    is_active = True
```

A booking factory may provide default relationships and values:

```python
class BookingFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = "bookings.Booking"

    customer = factory.SubFactory(CustomerFactory)
    status = "requested"
```

These examples must be adapted to the actual model fields, required relationships, and factory configuration.

### Factory Guidelines

- Generate unique values where necessary.
- Use valid default relationships.
- Keep defaults minimal.
- Allow important fields to be overridden.
- Avoid creating unnecessary related objects.
- Use traits or dedicated factories for specialized scenarios.
- Avoid embedding complex business behavior inside factories.

Factories should create test data, not replace the application's business logic.

---

## 11. Database Fixtures

Fixtures should provide reusable test data when factories are not sufficient.

Possible fixture categories:

```text
tests/
├── fixtures/
│   ├── users.json
│   ├── services.json
│   ├── providers.json
│   └── bookings.json
│
├── factories/
│   ├── customer_factory.py
│   ├── provider_factory.py
│   └── booking_factory.py
│
└── conftest.py
```

### Fixture Guidelines

- Keep fixture files small.
- Avoid unnecessary duplication.
- Version-control safe synthetic fixtures.
- Do not store production database exports.
- Ensure fixtures match current model requirements.
- Prefer factories for data that changes frequently.

---

## 12. Frontend Test Data

Angular tests should use predictable mock API responses.

Example:

```typescript
export const mockBooking = {
  id: 'booking-test-001',
  status: 'requested',
  location_type: 'at_provider',
  starts_at: '2026-12-20T10:00:00Z',
  ends_at: '2026-12-20T10:30:00Z',
};
```

This example assumes the API uses these field names. The actual backend response contract is authoritative.

### Frontend Test Data Guidelines

- Keep shared mock data in a dedicated testing directory.
- Use synthetic customer and provider information.
- Mock API responses rather than depending on production services.
- Include success and error responses.
- Include empty and loading states.
- Include invalid and incomplete form data.
- Keep mock data aligned with OpenAPI schemas and backend serializers.

Avoid using mock data to validate backend business rules independently.

---

## 13. Mobile Test Data

Flutter tests should use predictable model objects and mock repositories.

Example:

```dart
final mockBooking = Booking(
  id: 'booking-test-001',
  status: 'requested',
);
```

The example assumes a model with these fields. Adapt it to the actual model constructors.

### Mobile Test Data Guidelines

- Use synthetic data.
- Keep model fixtures reusable.
- Mock API repositories for unit and widget tests.
- Use controlled network responses.
- Test empty, loading, success, and error states.
- Avoid depending on real customer accounts.
- Keep test model serialization consistent with backend API responses.

---

## 14. End-to-End Test Data

End-to-end tests require data that can be accessed by the browser and backend.

Use dedicated test accounts and controlled records.

Example scenario:

```text
Test Customer
    |
    v
Select Provider
    |
    v
Select Service
    |
    v
Select Available Date and Time
    |
    v
Create Booking
    |
    v
Verify Booking Details
```

### E2E Data Requirements

- Test accounts must be isolated from real accounts.
- Required providers and services must exist.
- Availability must be predictable.
- Booking creation should use valid data.
- Tests should clean up temporary records.
- Test execution should not depend on a specific previous run.

For shared staging environments, use unique test identifiers and controlled cleanup procedures.

---

## 15. External Integration Test Data

Pellora may integrate with email, push notifications, WhatsApp, maps, and payment services as features are introduced.

### Email

Use:

- Synthetic recipient addresses.
- Mock email responses.
- Controlled delivery failures.
- Invalid recipient scenarios.

### Push Notifications

Use:

- Synthetic device tokens.
- Mock notification payloads.
- Expired token scenarios.
- Delivery failure responses.

### WhatsApp

Test click-to-chat link generation and message formatting without sending messages to real customers during ordinary automated tests.

### Maps and Payments

When introduced, use provider-supported sandbox environments and test credentials.

Never use live payment credentials or charge real payment methods in routine automated tests.

---

## 16. Test Data Isolation

Test data must not leak between tests or environments.

### 16.1 Backend

Use transactional database test isolation where appropriate.

Each test should create its own data or use explicitly controlled shared fixtures.

### 16.2 Frontend

Use isolated mock providers and reset mock state between tests.

### 16.3 Mobile

Create fresh repository mocks and state containers when needed.

### 16.4 End-to-End

Use unique test accounts or unique records per test execution.

Avoid multiple test workers modifying the same records unless concurrency is the explicit purpose of the test.

---

## 17. Test Data Cleanup

Temporary data should be removed after use.

Examples:

- Temporary bookings.
- Test users.
- Uploaded test files.
- Generated notification records.
- Temporary external integration records.

### Cleanup Strategies

- Database rollback or test transaction cleanup.
- Factory-created object cleanup.
- Dedicated cleanup fixtures.
- Test environment reset procedures.
- Scheduled cleanup for temporary staging records.

Cleanup operations should be scoped carefully.

Never run broad cleanup commands against production data.

---

## 18. Production Data Protection

Production customer data must not be copied into development or automated test environments by default.

If production-derived data is genuinely necessary for a controlled investigation or migration rehearsal:

1. Obtain appropriate authorization.
2. Confirm the purpose and minimum required data.
3. Remove or anonymize direct identifiers.
4. Assess whether indirect identification remains possible.
5. Restrict access.
6. Encrypt storage and transfer.
7. Define retention and deletion periods.
8. Record the approved handling process.

Anonymization and masking must be evaluated carefully. Replacing names alone does not necessarily make a dataset anonymous.

---

## 19. Test Data Security

Follow these requirements:

- Never commit production credentials.
- Never include real customer passwords.
- Avoid real phone numbers and personal addresses.
- Use reserved example domains.
- Keep test secrets separate from production secrets.
- Restrict access to shared test environments.
- Do not expose sensitive data in test reports.
- Avoid retaining uploaded personal documents unnecessarily.
- Use synthetic payment and notification data.

Test environments should follow the same fundamental security principles as other non-production environments.

---

## 20. Test Data in CI/CD

CI jobs should create and manage their own test data.

Recommended flow:

```text
Start CI Job
    |
    v
Prepare Test Environment
    |
    v
Initialize Test Database
    |
    v
Create Synthetic Test Data
    |
    v
Execute Test Suites
    |
    v
Generate Test Reports
    |
    v
Clean Up Temporary Resources
    |
    v
Finish CI Job
```

### CI Requirements

- Use isolated databases or schemas where appropriate.
- Avoid shared mutable data between parallel jobs.
- Apply database migrations before tests.
- Use deterministic fixtures.
- Avoid production credentials.
- Clean up temporary resources.
- Preserve useful failure artifacts without exposing sensitive information.

---

## 21. Test Data Maintenance

Review test data when:

- Database models change.
- API response schemas change.
- Booking rules change.
- New service categories are introduced.
- New user roles are added.
- Location options change.
- Timezone behavior changes.
- External integrations are introduced.
- Tests become difficult to maintain.

Remove obsolete fixtures and update dependent tests when business requirements change.

---

## 22. Test Data Management Checklist

### Data Creation

- [ ] Synthetic data is used by default.
- [ ] User roles are represented.
- [ ] Provider and staff relationships are covered.
- [ ] Service scenarios are represented.
- [ ] Booking statuses are covered.
- [ ] Booking locations are covered.
- [ ] Availability scenarios are represented.
- [ ] Date and timezone scenarios are included.

### Data Quality

- [ ] Test records satisfy model constraints.
- [ ] Factories create valid relationships.
- [ ] Fixtures are reusable.
- [ ] Mock API responses match backend contracts.
- [ ] Test data is deterministic.
- [ ] Edge cases are represented.

### Isolation and Cleanup

- [ ] Tests do not depend on execution order.
- [ ] Test data is isolated.
- [ ] Temporary records are cleaned up.
- [ ] Parallel execution is considered.
- [ ] Shared environments have cleanup procedures.

### Security

- [ ] Production data is not used unnecessarily.
- [ ] Test credentials are separate.
- [ ] Personal information is synthetic.
- [ ] Test reports do not expose secrets.
- [ ] Temporary data has appropriate retention.

---

## 23. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Testing Standards](testing-standards.md)
- [Test Organization](test-organization.md)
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
- [Backend Models and Relationships](../backend/models-and-relationships.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)

---

## 24. Maintenance

Test data management should evolve alongside Pellora's data model and business workflows.

The objective is to maintain safe, deterministic, realistic, and reusable test data that supports reliable testing across backend, web, mobile, and end-to-end workflows.