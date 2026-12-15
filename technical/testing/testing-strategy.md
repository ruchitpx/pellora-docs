# Pellora Testing Strategy

## 1. Purpose

This document defines the overall testing strategy for Pellora.

It establishes how testing is planned, designed, executed, automated, and evaluated across the platform.

Pellora consists of four primary repositories:

- `pellora-back` — Django backend.
- `pellora-front` — Angular frontend.
- `pellora-app` — Flutter mobile application.
- `pellora-docs` — Project documentation.

The testing strategy ensures that all components work correctly, independently and together.

The primary goals are to:

- Deliver reliable software.
- Prevent regressions.
- Validate business requirements.
- Protect customer and provider data.
- Maintain booking integrity.
- Detect defects early.
- Support continuous integration and deployment.
- Improve release confidence.

---

## 2. Testing Philosophy

Pellora follows a risk-based, automation-first testing approach.

### 2.1 Test Early

Testing begins during development rather than after implementation is complete.

Developers should write tests alongside application code.

### 2.2 Automate Repetitive Tests

Stable and repeatable test scenarios should be automated.

Manual testing should focus on exploratory testing, usability, and scenarios that require human judgment.

### 2.3 Prioritize Business-Critical Functionality

The most important testing areas include:

- Authentication.
- Authorization.
- Service discovery.
- Provider management.
- Booking creation.
- Availability calculation.
- Booking cancellation.
- Booking status transitions.
- Notifications.
- Data integrity.

### 2.4 Test Failure Scenarios

Tests must verify not only successful operations but also invalid requests, unauthorized access, concurrency conflicts, and unexpected failures.

### 2.5 Keep Tests Maintainable

Tests should be readable, isolated, deterministic, and easy to update.

---

## 3. Testing Scope

Testing covers all Pellora application layers.

| Layer | Scope |
|---|---|
| Backend | Django models, services, views, permissions |
| API | REST endpoints, serializers, authentication |
| Database | PostgreSQL schema, constraints, transactions |
| Frontend | Angular components, services, forms, routing |
| Mobile | Flutter widgets, state, navigation, repositories |
| Integrations | Email, push notifications, external services |
| Infrastructure | Docker, configuration, deployment |
| Security | Authentication, authorization, vulnerabilities |
| Performance | API response time, concurrency, resource usage |
| End-to-end | Complete customer and provider workflows |

---

## 4. Testing Pyramid

Pellora should use a balanced testing pyramid.

```mermaid
flowchart TD
    A["End-to-End Tests"] --> B["Integration Tests"]
    B --> C["Unit Tests"]

    A1["Complete User Journeys"] --- A
    B1["API and Database Interactions"] --- B
    C1["Functions and Components"] --- C
```

### 4.1 Unit Tests

Unit tests verify small, isolated units of application logic.

Examples:

- Booking price calculations.
- Date and time conversions.
- Permission decisions.
- Input validation.
- Angular component behavior.
- Flutter state transformations.

### 4.2 Integration Tests

Integration tests verify interactions between application components.

Examples:

- Django service and PostgreSQL interactions.
- DRF authentication and permissions.
- Angular API services and HTTP interceptors.
- Flutter repositories and API clients.
- Notification service integration.

### 4.3 End-to-End Tests

End-to-end tests validate complete workflows from the user's perspective.

Examples:

- Customer registration.
- Provider discovery.
- Booking creation.
- Provider confirmation.
- Booking cancellation.
- Booking completion.

The majority of automated tests should generally be unit and integration tests because they are faster and easier to diagnose.

---

## 5. Risk-Based Testing

Not every feature requires the same testing effort.

Testing priority should consider:

- Business impact.
- Security impact.
- Frequency of use.
- Complexity.
- Data sensitivity.
- Failure probability.
- External dependencies.

### Priority Classification

| Priority | Description | Testing Approach |
|---|---|---|
| Critical | Core booking, authentication, authorization | Extensive automated and manual testing |
| High | Provider services, availability, notifications | Strong unit and integration coverage |
| Medium | Profile management, preferences | Standard automated testing |
| Low | Static content and minor presentation behavior | Focused component and visual testing |

### Critical Pellora Features

The following areas require particularly strong coverage:

1. User authentication.
2. Role-based authorization.
3. Booking creation.
4. Availability validation.
5. Concurrent booking prevention.
6. Booking cancellation.
7. Booking status transitions.
8. Customer and provider data isolation.
9. Payment functionality when introduced.
10. Administrative operations.

---

## 6. Testing Tools and Frameworks

The testing stack should remain consistent with Pellora's application technologies.

| Component | Testing Tools |
|---|---|
| Backend | pytest |
| Django | pytest-django |
| API | DRF APIClient and Django test utilities |
| Frontend | Angular testing tools |
| Frontend E2E | Playwright |
| Mobile | Flutter Test |
| Mobile Integration | Flutter integration_test |
| Database | PostgreSQL test database |
| API Documentation | OpenAPI / Swagger |
| CI/CD | GitHub Actions |
| Containers | Docker |

Tool versions should be managed through the respective project dependency files and lockfiles.

---

## 7. Backend Testing Strategy

Backend testing focuses on business rules, data integrity, permissions, and API behavior.

### 7.1 Unit Tests

Test:

- Model methods.
- Service functions.
- Validators.
- Utility functions.
- Permission classes.
- Business calculations.

### 7.2 Integration Tests

Test:

- Database operations.
- API endpoints.
- Authentication.
- Authorization.
- Transactions.
- Background tasks.
- External integration adapters.

### 7.3 Database Tests

Verify:

- Foreign key relationships.
- Unique constraints.
- Required fields.
- Transaction rollback.
- Booking overlap prevention.
- Database migrations.

### 7.4 API Tests

Verify:

- HTTP methods.
- Request validation.
- Response schemas.
- Authentication.
- Permissions.
- Pagination.
- Filtering.
- Error responses.

### 7.5 Recommended Coverage

Critical backend business logic should have extensive test coverage.

Coverage targets should be established after measuring the initial codebase and should not replace behavioral testing.

---

## 8. Frontend Testing Strategy

Angular testing focuses on presentation behavior, user interactions, and API integration.

### 8.1 Component Tests

Test:

- Component rendering.
- Inputs and outputs.
- User interactions.
- Loading states.
- Error states.
- Conditional content.

### 8.2 Service Tests

Test:

- HTTP requests.
- Response mapping.
- Error handling.
- Authentication interceptors.
- State updates.

### 8.3 Form Tests

Test:

- Required fields.
- Validation rules.
- Invalid input.
- Submission behavior.
- Server-side validation errors.

### 8.4 Routing Tests

Test:

- Route configuration.
- Protected navigation.
- Unauthorized navigation.
- Lazy-loaded features.
- Navigation after authentication.

Frontend route guards are navigation controls, not security boundaries. The backend must independently enforce authorization.

---

## 9. Mobile Testing Strategy

Flutter testing covers application logic, widgets, navigation, and device integration.

### 9.1 Unit Tests

Test:

- Business-related client calculations.
- State management.
- Repository methods.
- Data mapping.
- Validators.
- Utility functions.

### 9.2 Widget Tests

Test:

- Screen rendering.
- Form interactions.
- Button actions.
- Loading indicators.
- Error messages.
- Empty states.
- Responsive layouts.

### 9.3 Integration Tests

Test:

- Authentication workflows.
- API communication.
- Booking journeys.
- Navigation.
- Notifications.
- Local storage.
- Platform-specific behavior.

Android and iOS should be validated separately where platform behavior differs.

---

## 10. API Testing Strategy

The Django REST API is shared by Angular and Flutter.

It must therefore be treated as a critical integration boundary.

### API Testing Requirements

- Verify endpoint availability.
- Validate HTTP methods.
- Verify request schemas.
- Validate response schemas.
- Test authentication.
- Test authorization.
- Test object ownership.
- Test pagination.
- Test filtering.
- Test error handling.
- Test rate limiting where configured.

### Contract Consistency

The OpenAPI specification should reflect the implemented API contract.

Frontend and mobile clients should not independently assume different request or response structures.

Breaking API changes should be identified before release.

---

## 11. Booking and Availability Testing Strategy

Booking is the core business capability of Pellora.

It requires testing across backend, API, database, frontend, and mobile layers.

### 11.1 Booking Creation

Verify:

- Valid customer identity.
- Valid provider.
- Valid service.
- Valid staff assignment where applicable.
- Valid booking location.
- Available time slot.
- Correct booking ownership.
- Correct authoritative price.
- Correct initial status.

### 11.2 Availability

Verify:

- Provider working hours.
- Staff schedules.
- Service duration.
- Existing bookings.
- Blocked time slots.
- Timezone conversions.
- Concurrent booking attempts.

### 11.3 Booking Status

Supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Test every permitted transition and reject invalid transitions.

### 11.4 Booking Location

Supported values:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Verify that each location type follows the appropriate business validation.

### 11.5 Concurrency

Simulate multiple customers attempting to reserve overlapping time slots.

Verify that the backend and PostgreSQL constraints prevent conflicting active bookings.

The database must remain the final integrity boundary rather than relying exclusively on frontend availability checks.

---

## 12. Security Testing Strategy

Security testing should be performed continuously.

Important areas include:

- Authentication.
- Authorization.
- Object-level permissions.
- SQL injection.
- XSS.
- CSRF where applicable.
- File upload security.
- Dependency vulnerabilities.
- Secret exposure.
- Infrastructure configuration.

Security tests should include both automated checks and manual validation.

Refer to `technical/security/security-testing.md`.

---

## 13. Performance Testing Strategy

Performance testing evaluates whether Pellora performs reliably under expected usage.

### Areas to Measure

- API response time.
- Database query performance.
- Concurrent booking operations.
- Availability calculations.
- Frontend loading time.
- Mobile responsiveness.
- Notification processing.
- File upload and download performance.

### Important Scenarios

- Many customers searching for services.
- Multiple providers updating availability.
- Concurrent booking creation.
- High volumes of booking history requests.
- Large numbers of notification tasks.

Performance targets should be based on actual requirements and measured baselines.

---

## 14. End-to-End Testing Strategy

End-to-end tests validate complete user journeys.

### Customer Journey

```mermaid
flowchart TD
    A["Open Pellora"] --> B["Register or Login"]
    B --> C["Explore Services"]
    C --> D["Select Provider"]
    D --> E["Select Service"]
    E --> F["Choose Location"]
    F --> G["Choose Date and Time"]
    G --> H["Submit Booking"]
    H --> I["View Booking"]
```

### Provider Journey

```mermaid
flowchart TD
    A["Provider Login"] --> B["Open Dashboard"]
    B --> C["View Booking Requests"]
    C --> D["Review Booking"]
    D --> E["Confirm or Reject"]
    E --> F["Manage Schedule"]
    F --> G["Complete Booking"]
```

### Important End-to-End Scenarios

- Successful registration.
- Successful login.
- Invalid login.
- Service discovery.
- Provider selection.
- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Booking history.
- Provider availability management.
- Unauthorized access attempts.

---

## 15. Test Data Strategy

Test data should be generated using fixtures, factories, or dedicated test setup utilities.

### Test Data Requirements

- Synthetic customer accounts.
- Synthetic provider accounts.
- Staff accounts.
- Sample services.
- Availability schedules.
- Booking records.
- Notification records.
- Test files.

### Data Isolation

- Tests should not share mutable data unnecessarily.
- Parallel tests should use isolated resources.
- Test databases should be separate from development and production databases.
- Temporary data should be cleaned up.
- Real customer data should not be used unless specifically authorized and appropriately protected.

---

## 16. Test Environment Strategy

| Environment | Testing Purpose |
|---|---|
| Local | Developer testing |
| CI | Automated validation |
| Development | Shared feature validation |
| Staging | Pre-production validation |
| Production | Controlled smoke checks and monitoring |

### Environment Guidelines

- Use separate environment variables.
- Do not reuse production secrets.
- Keep test data isolated.
- Reproduce production configuration where practical.
- Use approved test accounts.
- Restrict staging access when sensitive information is present.

---

## 17. Continuous Integration Strategy

GitHub Actions should run automated tests during development.

### Pull Request Checks

Recommended checks:

1. Code formatting.
2. Linting.
3. Dependency scanning.
4. Secret scanning.
5. Backend tests.
6. Frontend tests.
7. Mobile tests where practical.
8. Build validation.

### Deployment Checks

Before production deployment:

- Staging deployment succeeds.
- Database migrations are reviewed.
- Smoke tests pass.
- Critical regression tests pass.
- Security checks are reviewed.
- Required release approval is obtained.

The pipeline should be optimized so that fast, high-value tests run early.

---

## 18. Regression Testing Strategy

Regression tests protect previously working functionality.

Regression coverage should grow whenever:

- A production defect is discovered.
- A security issue is fixed.
- A business rule changes.
- A database migration changes behavior.
- An API contract changes.
- A booking workflow changes.

Critical regression scenarios should be automated and executed before significant releases.

---

## 19. Accessibility and Compatibility Testing

Pellora should target WCAG 2.2 Level AA for applicable web accessibility requirements.

### Accessibility Testing

Verify:

- Keyboard navigation.
- Screen reader compatibility.
- Color contrast.
- Focus management.
- Form labels.
- Accessible validation messages.
- Semantic HTML.
- Touch target sizes.

### Compatibility Testing

Validate supported:

- Desktop browsers.
- Mobile browsers.
- Android devices.
- iOS devices.
- Screen sizes.
- Network conditions.

---

## 20. Test Execution Strategy

Testing should follow a consistent sequence.

```mermaid
flowchart TD
    A["Understand Requirements"] --> B["Identify Risks"]
    B --> C["Design Test Cases"]
    C --> D["Prepare Test Data"]
    D --> E["Execute Unit Tests"]
    E --> F["Execute Integration Tests"]
    F --> G["Execute E2E Tests"]
    G --> H["Record Defects"]
    H --> I["Fix and Retest"]
    I --> J["Release Validation"]
```

Test execution should be recorded in CI reports or the team's chosen defect tracking system.

---

## 21. Test Coverage Strategy

Coverage should be evaluated at multiple levels.

| Coverage Area | Measurement |
|---|---|
| Code coverage | Executed source code |
| API coverage | Tested endpoints |
| Business rule coverage | Tested business decisions |
| Workflow coverage | Tested user journeys |
| Permission coverage | Tested access boundaries |
| Platform coverage | Tested devices and browsers |
| Regression coverage | Previously fixed defects covered by tests |

A high code coverage percentage does not guarantee correct behavior.

Testing effort should prioritize meaningful assertions and business-critical scenarios.

---

## 22. Defect Management

Defects should be recorded and prioritized.

### Defect Severity

| Severity | Description |
|---|---|
| Critical | System-wide failure or serious security/data integrity issue |
| High | Major feature failure |
| Medium | Partial functionality failure |
| Low | Minor issue or cosmetic defect |

### Defect Lifecycle

```mermaid
flowchart TD
    A["New"] --> B["Triaged"]
    B --> C["Assigned"]
    C --> D["In Progress"]
    D --> E["Fixed"]
    E --> F["Ready for Retest"]
    F --> G["Verified"]
    G --> H["Closed"]
    F --> I["Reopened"]
    I --> D
```

All critical defects must be resolved or explicitly approved before production release.

---

## 23. Release Quality Gates

A release should meet the applicable testing requirements.

### Required Conditions

- [ ] Critical unit tests pass.
- [ ] Required integration tests pass.
- [ ] Critical end-to-end tests pass.
- [ ] No unresolved release-blocking defects remain.
- [ ] Security checks are reviewed.
- [ ] Database migrations are validated.
- [ ] API compatibility is verified.
- [ ] Frontend build succeeds.
- [ ] Mobile build succeeds when applicable.
- [ ] Staging smoke tests pass.
- [ ] Release approval is obtained.

Exceptions must be documented with the associated risk and approval.

---

## 24. Testing Metrics

Pellora should monitor:

- Test pass rate.
- Test execution duration.
- Code coverage.
- API coverage.
- Defect discovery rate.
- Defect resolution time.
- Regression defect count.
- Production defect count.
- Flaky test count.
- Release-blocking defect count.

Metrics should help identify quality problems and improve engineering practices.

---

## 25. Testing Responsibilities

| Role | Responsibility |
|---|---|
| Backend Developer | Backend and API testing |
| Frontend Developer | Angular testing |
| Mobile Developer | Flutter testing |
| QA Engineer | Test planning and execution |
| Technical Lead | Testing standards and review |
| Security Reviewer | Security validation |
| Release Owner | Release quality approval |

Responsibilities may overlap in a small development team.

---

## 26. Related Documentation

### Shared Testing Documentation

- [Testing Overview](README.md)
- [Testing Standards](testing-standards.md)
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

### Component Testing Documentation

- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Frontend Testing Strategy](../frontend/testing-strategy.md)
- [Mobile Testing Strategy](../mobile/testing-strategy.md)

### Security Documentation

- [Security Testing](../security/security-testing.md)
- [Security Checklist](../security/security-checklist.md)

### DevOps Documentation

- [GitHub Actions](../devops/github-actions.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

## 27. Maintenance

Review this strategy:

- When new application modules are introduced.
- When testing frameworks change.
- When business workflows change.
- When API contracts change.
- When CI/CD pipelines are updated.
- When production defects reveal testing gaps.
- During periodic engineering reviews.

The testing strategy should evolve with Pellora's architecture, functionality, team size, and operational maturity.