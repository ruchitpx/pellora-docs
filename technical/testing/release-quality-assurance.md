# Pellora Release Quality Assurance

## 1. Purpose

This document defines the quality assurance (QA) process for preparing, validating, approving, and releasing Pellora software.

Release QA ensures that every release meets the required functional, technical, security, performance, and business acceptance criteria before reaching users.

The objectives are to:

- Establish consistent release quality standards.
- Verify release readiness.
- Validate critical customer and provider workflows.
- Ensure application stability.
- Confirm database and API compatibility.
- Verify security and access controls.
- Coordinate testing across backend, web, and mobile applications.
- Identify release-blocking defects.
- Obtain appropriate release approval.
- Reduce the risk of production incidents.

This process applies to all Pellora repositories:

| Repository | Release Responsibility |
|---|---|
| `pellora-back` | Django backend and REST API |
| `pellora-front` | Angular web application |
| `pellora-app` | Flutter mobile application |
| `pellora-docs` | Technical and project documentation |

---

## 2. Release QA Scope

Release QA covers the complete application ecosystem.

| Area | QA Responsibility |
|---|---|
| Backend | API behavior, business logic, database operations |
| Frontend | Angular functionality and browser compatibility |
| Mobile | Flutter functionality and platform compatibility |
| Database | Migrations, constraints, integrity, backup readiness |
| Authentication | Login, logout, token handling, permissions |
| Booking | Availability, booking creation, cancellation, status transitions |
| Notifications | Email and push notification behavior |
| Security | Authentication, authorization, data protection |
| Performance | Response times, resource usage, critical workflows |
| Infrastructure | Deployment configuration and service health |
| Documentation | Release notes and operational instructions |

The release scope should determine which tests are required.

---

## 3. Release QA Principles

### 3.1 Quality Before Deployment

A release must satisfy defined quality criteria before production deployment.

### 3.2 Risk-Based Testing

Prioritize testing according to business impact, security risk, complexity, and likelihood of failure.

### 3.3 Backend as Source of Truth

The Django backend remains authoritative for:

- Booking availability.
- Booking creation.
- Booking status transitions.
- Pricing rules.
- User permissions.
- Business validation.

Frontend and mobile applications must not independently override backend business rules.

### 3.4 Repeatable Validation

Release testing should use documented procedures and repeatable test cases.

### 3.5 Traceability

Release candidates should be traceable to:

- Source code commits.
- Pull requests.
- Database migrations.
- Test results.
- Defect records.
- Build artifacts.
- Deployment records.

### 3.6 Controlled Production Changes

Production deployment should follow an approved release process with monitoring and recovery procedures.

---

## 4. Release Types

Pellora may use different release categories.

| Release Type | Description |
|---|---|
| Major | Significant product functionality or architectural changes |
| Minor | New features and improvements |
| Patch | Bug fixes and small improvements |
| Hotfix | Urgent production correction |
| Mobile Release | New Android or iOS application version |
| Infrastructure Release | Deployment or infrastructure changes |

The exact versioning policy should be established by the project.

### 4.1 Major Releases

Require broader validation because they may introduce:

- New workflows.
- API changes.
- Database schema changes.
- Authentication changes.
- Architectural changes.

### 4.2 Minor Releases

Require validation of:

- New functionality.
- Affected existing workflows.
- API compatibility.
- Regression coverage.

### 4.3 Patch Releases

Require focused testing of:

- Fixed defects.
- Related workflows.
- Existing critical functionality.
- Build and deployment behavior.

### 4.4 Hotfix Releases

Require rapid but controlled validation.

Security, data integrity, authentication, and booking-related hotfixes require particular attention.

---

## 5. Release QA Lifecycle

```mermaid
flowchart TD
    A["Release Scope Defined"] --> B["Code Freeze"]
    B --> C["Build Release Candidate"]
    C --> D["Automated Tests"]
    D --> E["Manual QA"]
    E --> F["Regression Testing"]
    F --> G["UAT"]
    G --> H["Security and Performance Review"]
    H --> I["Release Readiness Review"]
    I --> J["Approval"]
    J --> K["Production Deployment"]
    K --> L["Post-Release Verification"]
    L --> M["Release Complete"]

    D --> N["Defects Found"]
    E --> N
    F --> N
    G --> N
    H --> N
    N --> O["Fix and Rebuild"]
    O --> C
```

A release may return to an earlier stage when defects or unexpected changes are discovered.

---

## 6. Release Planning

Release QA should begin during release planning rather than after implementation is complete.

### 6.1 Define Release Scope

Identify:

- Features included.
- Bug fixes included.
- Repositories affected.
- API changes.
- Database changes.
- Infrastructure changes.
- Mobile application changes.
- Known limitations.
- Deferred functionality.

### 6.2 Identify Risks

Evaluate:

- Business impact.
- Security implications.
- Database migration complexity.
- API compatibility.
- External integration dependencies.
- Mobile platform behavior.
- Deployment complexity.
- Rollback requirements.

### 6.3 Prepare Test Coverage

Identify relevant:

- Unit tests.
- Integration tests.
- API tests.
- End-to-end tests.
- Regression tests.
- Compatibility tests.
- Accessibility tests.
- Performance tests.
- Security tests.
- UAT scenarios.

### 6.4 Assign Responsibilities

Recommended responsibilities:

| Role | Responsibility |
|---|---|
| Developer | Implementation and developer testing |
| QA Engineer | Test planning, execution, and defect verification |
| Backend Developer | API and database validation |
| Frontend Developer | Web application validation |
| Mobile Developer | Flutter application validation |
| DevOps Engineer | Deployment and infrastructure validation |
| Product Owner | Business acceptance and release approval |
| Security Representative | Security review where required |

One person may perform multiple roles in a small team.

---

## 7. Code Freeze and Release Candidate

A release candidate is a specific build intended for final validation.

### 7.1 Code Freeze

Before final release testing:

- Complete planned implementation.
- Merge approved pull requests.
- Review outstanding defects.
- Identify any remaining code changes.
- Record the source commit identifiers.

Only approved changes should be included after code freeze.

### 7.2 Release Candidate Identification

Record:

- Release version.
- Backend commit.
- Frontend commit.
- Mobile commit, if applicable.
- Build identifier.
- Database migration state.
- Build date.
- Environment configuration reference.

### 7.3 Changes After Candidate Creation

If a code change is required:

1. Review the change.
2. Assess its impact.
3. Implement the fix.
4. Run relevant automated tests.
5. Build a new release candidate.
6. Repeat affected QA checks.

Do not assume that test results from an earlier candidate automatically apply to a modified build.

---

## 8. Automated Release Validation

Automated tests should run before manual release testing.

### 8.1 Backend Validation

For `pellora-back`:

- Django system checks.
- Ruff linting.
- Unit tests.
- Integration tests.
- API tests.
- Database tests.
- Migration checks.
- Permission tests.
- Booking concurrency tests.

Example commands:

```bash
python manage.py check

python manage.py makemigrations --check --dry-run

pytest

ruff check .
```

Run migration checks against the intended database configuration.

Booking concurrency tests that depend on PostgreSQL-specific constraints should use PostgreSQL rather than relying exclusively on SQLite.

### 8.2 Frontend Validation

For `pellora-front`:

- TypeScript compilation.
- Angular build.
- Unit tests.
- Component tests.
- API integration tests.
- Playwright end-to-end tests.

Example commands:

```bash
npm ci

npm run build

npm test
```

Use the scripts actually defined in the Angular repository.

### 8.3 Mobile Validation

For `pellora-app`:

- Flutter static analysis.
- Unit tests.
- Widget tests.
- Integration tests.
- Android build validation.
- iOS build validation where applicable.

Example commands:

```bash
flutter pub get

flutter analyze

flutter test

flutter build apk --release
```

iOS release builds require macOS and the appropriate Apple development tooling.

### 8.4 Documentation Validation

For `pellora-docs`:

- Check internal Markdown links.
- Validate code examples where practical.
- Verify environment names and repository references.
- Review release notes.
- Confirm operational instructions are current.

---

## 9. Functional Release Testing

Functional QA verifies that included functionality works correctly.

### 9.1 Customer Workflows

Validate:

- Registration.
- Login and logout.
- Service discovery.
- Provider discovery.
- Service details.
- Booking location selection.
- Date and time selection.
- Booking creation.
- Booking history.
- Booking cancellation.

### 9.2 Provider Workflows

Validate:

- Provider authentication.
- Profile management.
- Service management.
- Pricing management.
- Availability management.
- Calendar.
- Booking review.
- Booking status management.

### 9.3 Staff Workflows

Where supported, validate:

- Staff authentication.
- Assigned booking visibility.
- Schedule access.
- Permitted booking operations.
- Permission restrictions.

### 9.4 Administrator Workflows

Where supported, validate:

- Administrative authentication.
- User management.
- Provider management.
- Booking oversight.
- Administrative permissions.
- Audit visibility.

Only workflows included in the release scope need to be accepted as release features, but existing critical functionality must still receive appropriate regression coverage.

---

## 10. Booking Release Validation

Booking functionality is a critical Pellora business capability.

Every release affecting booking behavior should validate:

### 10.1 Availability

- Provider working hours.
- Service duration.
- Existing bookings.
- Unavailable time slots.
- Timezone conversion.
- Calendar display.

### 10.2 Booking Creation

- Valid booking requests.
- Invalid booking requests.
- Required customer information.
- Provider eligibility.
- Booking location validation.
- Correct pricing.
- Correct initial status.

### 10.3 Booking Conflicts

Test concurrent attempts to reserve overlapping slots.

Expected behavior:

- The backend prevents conflicting active bookings for the same staff member.
- Database constraints enforce the intended conflict protection.
- Customers receive understandable conflict responses.

### 10.4 Booking Status

Verify supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Confirm that only permitted transitions succeed.

### 10.5 Booking Locations

Validate supported values:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Confirm that service eligibility and required location information are enforced.

### 10.6 Timezone

Validate:

- UTC storage.
- Business timezone display.
- Calendar consistency.
- Date boundaries.
- Time selection.
- Correct display across web and mobile.

The default business timezone is `Asia/Kolkata`.

---

## 11. API and Integration Release Testing

Validate the API contract shared by Angular and Flutter.

Check:

- HTTP methods.
- Endpoint paths.
- Request validation.
- Response schemas.
- Authentication.
- Authorization.
- Error handling.
- Pagination.
- Filtering.
- Rate limiting.
- API documentation.

### 11.1 API Backward Compatibility

When an API change is introduced, determine whether existing clients continue to work.

Consider:

- Angular application versions.
- Flutter application versions.
- Previously deployed mobile clients.
- External integrations.
- Deprecated fields.
- Changed response structures.

Mobile applications may not update at the same time as the backend.

Prefer backward-compatible API changes when practical.

### 11.2 Third-Party Integrations

Validate enabled integrations such as:

- Email.
- Firebase Cloud Messaging.
- WhatsApp-related workflows.
- File storage.

Future integrations such as payments and maps should be tested when introduced.

External service failures should not silently corrupt booking data.

---

## 12. Database and Migration QA

Database changes require careful validation.

Before release:

- Review migration files.
- Verify migration dependencies.
- Test migrations against a representative database.
- Check constraints and indexes.
- Check data transformation logic.
- Verify rollback or recovery procedures.
- Confirm backup readiness where required.

### 12.1 Migration Safety

Prefer backward-compatible migration strategies.

For potentially disruptive changes, use an expand-and-contract approach:

1. Introduce new schema elements.
2. Deploy code that supports the transition.
3. Migrate existing data.
4. Verify application behavior.
5. Remove obsolete schema elements in a later controlled release.

Do not assume that rolling back application code automatically reverses database migrations safely.

### 12.2 Data Integrity

Validate:

- Foreign-key relationships.
- Unique constraints.
- Booking exclusion constraints.
- Required fields.
- Referential integrity.
- Transaction behavior.

---

## 13. Security Release QA

Security validation should be included in release readiness.

Verify:

- Authentication works correctly.
- Authorization is enforced by the backend.
- Object-level permissions are checked.
- Sensitive information is not exposed.
- HTTPS is configured.
- Secrets are not included in application builds.
- Input validation is effective.
- File uploads are validated.
- Dependencies have been reviewed.
- Security-related tests pass.

### 13.1 Role-Based Access

Test relevant roles:

- Customer.
- Provider.
- Staff.
- Administrator.

Verify that each role can access only permitted resources and operations.

### 13.2 Security Defects

Unresolved critical security vulnerabilities should block release.

High-risk security findings require explicit review and documented approval before release.

Follow the security incident response process for active production vulnerabilities.

---

## 14. Performance Release QA

Validate that the release does not introduce unacceptable performance regressions.

Review:

- API response times.
- Database query performance.
- Booking availability queries.
- Booking creation.
- Angular loading behavior.
- Flutter rendering performance.
- Memory usage.
- Background task processing.
- External integration timeouts.

Run performance tests for high-risk changes.

Compare results with established baselines where available.

Do not treat illustrative performance targets as guaranteed production capacity.

---

## 15. Compatibility and Accessibility QA

### 15.1 Compatibility

Validate supported:

- Browsers.
- Operating systems.
- Mobile devices.
- Screen sizes.
- Network conditions.

Verify important workflows on representative environments.

### 15.2 Accessibility

Check:

- Keyboard navigation.
- Screen reader behavior.
- Focus management.
- Color contrast.
- Form labels.
- Error messages.
- Touch target sizes.
- Semantic structure.

Target WCAG 2.2 Level AA for applicable web experiences.

Mobile accessibility should also be tested using platform accessibility tools.

---

## 16. User Acceptance Testing

UAT validates whether the release meets business expectations.

Before production approval:

- Complete planned UAT scenarios.
- Verify customer workflows.
- Verify provider workflows.
- Review booking behavior.
- Review pricing and location handling.
- Review notifications.
- Record stakeholder feedback.
- Resolve release-blocking defects.
- Obtain required acceptance.

Refer to:

`technical/testing/user-acceptance-testing.md`

UAT approval should be documented.

---

## 17. Defect Review and Release Blocking Criteria

Review all open defects before release.

### 17.1 Release-Blocking Defects

Examples include:

- Critical security vulnerabilities.
- Serious data corruption.
- Broken authentication.
- Unauthorized access.
- Unreliable booking conflict prevention.
- Complete failure of essential booking workflows.
- Major production deployment failures.

### 17.2 Non-Blocking Defects

Some low-impact defects may be accepted for a release when:

- A reasonable workaround exists.
- Business impact is understood.
- An owner is assigned.
- The issue is documented.
- The product owner or authorized release authority approves the decision.

### 17.3 Defect Review Table

| Defect ID | Severity | Description | Status | Release Impact |
|---|---|---|---|---|
| BUG-001 | Critical | Example security defect | Open | Block |
| BUG-002 | High | Example booking issue | Fixed | Verify |
| BUG-003 | Medium | Example display issue | Deferred | Review |
| BUG-004 | Low | Example spacing issue | Open | Usually non-blocking |

The entries above are illustrative.

---

## 18. Release Readiness Review

Before production deployment, conduct a release readiness review.

### 18.1 Technical Readiness

- [ ] Backend build succeeds.
- [ ] Frontend build succeeds.
- [ ] Mobile build succeeds where applicable.
- [ ] Automated tests pass.
- [ ] Database migrations are reviewed.
- [ ] API compatibility is reviewed.
- [ ] Required integrations are operational.
- [ ] Configuration is verified.

### 18.2 Functional Readiness

- [ ] Critical customer workflows pass.
- [ ] Critical provider workflows pass.
- [ ] Booking workflows pass.
- [ ] Availability behavior is correct.
- [ ] Booking conflict protection works.
- [ ] Booking status transitions are correct.
- [ ] Notifications are validated.

### 18.3 Security Readiness

- [ ] Authentication is validated.
- [ ] Authorization is validated.
- [ ] Security checks pass.
- [ ] No unresolved release-blocking vulnerabilities remain.
- [ ] Secrets are configured securely.
- [ ] HTTPS is configured for production.

### 18.4 Operational Readiness

- [ ] Deployment instructions are ready.
- [ ] Database backup strategy is available.
- [ ] Rollback or recovery strategy is documented.
- [ ] Monitoring is available.
- [ ] Logs are accessible to authorized operators.
- [ ] Support responsibilities are assigned.
- [ ] Incident response procedures are available.

### 18.5 Business Readiness

- [ ] UAT is completed.
- [ ] Stakeholder approval is recorded.
- [ ] Release notes are prepared.
- [ ] Known issues are documented.
- [ ] User-facing changes are communicated where required.

---

## 19. Release Approval

A release should be approved by the designated release authority.

Recommended approval record:

| Field | Description |
|---|---|
| Release Version | Release identifier |
| Release Candidate | Candidate build identifier |
| Backend Commit | Backend source revision |
| Frontend Commit | Frontend source revision |
| Mobile Commit | Mobile source revision, if applicable |
| QA Status | Pass, conditional, or fail |
| UAT Status | Accepted, conditional, or rejected |
| Security Status | Review outcome |
| Open Critical Defects | Count and details |
| Open High Defects | Count and details |
| Database Changes | Migration summary |
| Deployment Plan | Deployment reference |
| Recovery Plan | Rollback or recovery reference |
| Approved By | Authorized stakeholder |
| Approval Date | Date of approval |

Approval should be explicit and traceable.

---

## 20. Production Deployment QA

Production deployment should follow the approved deployment process.

Recommended sequence:

1. Confirm release approval.
2. Confirm production configuration.
3. Confirm backup readiness.
4. Verify deployment artifacts.
5. Apply approved database migrations in the planned order.
6. Deploy the backend.
7. Verify backend health.
8. Deploy the Angular frontend.
9. Verify frontend health.
10. Publish mobile releases where applicable.
11. Run production smoke tests.
12. Monitor application behavior.
13. Record deployment results.

The exact order may vary depending on API and database compatibility requirements.

Avoid deployments that create incompatible combinations of application and database versions.

---

## 21. Post-Release Verification

After deployment, verify that the application operates correctly.

### 21.1 Backend

Check:

- API health.
- Authentication.
- Database connectivity.
- Error rates.
- Background tasks.
- External integrations.

### 21.2 Frontend

Check:

- Application availability.
- Login.
- Navigation.
- Service discovery.
- API connectivity.
- Booking entry points.

### 21.3 Mobile

Check:

- Release availability.
- Installation.
- Application startup.
- Authentication.
- API connectivity.
- Essential workflows.

### 21.4 Business Operations

Where appropriate, verify:

- Service visibility.
- Provider visibility.
- Availability retrieval.
- Booking creation.
- Booking history.
- Notification generation.

Production smoke tests should use controlled accounts and carefully selected test data to avoid unintended real bookings or customer notifications.

---

## 22. Rollback and Recovery Readiness

Every production release should have a documented recovery strategy.

Consider:

- Previous backend artifact.
- Previous frontend artifact.
- Database migration compatibility.
- Configuration changes.
- Secret rotation.
- External integration changes.
- Mobile application distribution.

### 22.1 Application Rollback

Application rollback may be possible when previous artifacts remain compatible with the current database schema.

### 22.2 Database Recovery

Database restoration may be required for serious data corruption.

A database restore can cause data loss after the backup point and should not be treated as a routine application rollback.

### 22.3 Mobile Releases

Mobile application rollback may be constrained by app-store distribution and installed client versions.

Prefer forward-compatible backend changes and corrective mobile releases where appropriate.

Refer to:

- `technical/devops/backup-and-recovery.md`
- `technical/devops/disaster-recovery.md`
- `technical/devops/release-management.md`

---

## 23. Release Notes

Every release should include concise release notes.

Recommended sections:

```markdown
# Pellora Release Notes

## Release Version

Version: <version>

## Release Date

<date>

## New Features

- Feature descriptions.

## Improvements

- Improvement descriptions.

## Bug Fixes

- Fixed defect descriptions.

## Database Changes

- Migration summary.

## API Changes

- Endpoint or contract changes.

## Mobile Changes

- Android and iOS changes, if applicable.

## Known Issues

- Known limitations.

## Deployment Notes

- Important deployment instructions.
```

Release notes should describe user-visible changes and relevant operational changes.

Do not expose internal secrets, private infrastructure details, or sensitive security information.

---

## 24. Release QA Metrics

Track quality trends over time.

Recommended metrics:

| Metric | Purpose |
|---|---|
| Test Pass Rate | Understand test execution results |
| Open Defect Count | Track unresolved issues |
| Defect Reopen Rate | Evaluate fix quality |
| Production Defect Count | Monitor escaped defects |
| Release Failure Rate | Track unsuccessful releases |
| Deployment Success Rate | Monitor deployment reliability |
| Mean Time to Recovery | Evaluate incident recovery |
| UAT Acceptance | Measure business acceptance |

Metrics should be interpreted in context.

A high test pass rate does not guarantee release quality if critical workflows have insufficient coverage.

---

## 25. Release QA Checklist

### Planning

- [ ] Release scope is defined.
- [ ] Affected repositories are identified.
- [ ] Risks are assessed.
- [ ] Test coverage is planned.
- [ ] Responsibilities are assigned.

### Build and Automation

- [ ] Release candidate is created.
- [ ] Source commits are recorded.
- [ ] Backend tests pass.
- [ ] Frontend tests pass.
- [ ] Mobile tests pass where applicable.
- [ ] Documentation checks pass.

### Functional QA

- [ ] Customer workflows pass.
- [ ] Provider workflows pass.
- [ ] Staff workflows pass where supported.
- [ ] Administrator workflows pass where supported.
- [ ] Booking workflows pass.
- [ ] Availability behavior is correct.
- [ ] Booking conflicts are prevented.
- [ ] Pricing is correct.
- [ ] Notifications are validated.

### Technical QA

- [ ] API compatibility is verified.
- [ ] Database migrations are reviewed.
- [ ] Security checks pass.
- [ ] Performance is reviewed.
- [ ] Browser compatibility is checked.
- [ ] Mobile compatibility is checked.
- [ ] Accessibility is checked.

### Business QA

- [ ] UAT is completed.
- [ ] Critical defects are resolved.
- [ ] Outstanding defects are reviewed.
- [ ] Stakeholder acceptance is recorded.

### Deployment

- [ ] Production configuration is verified.
- [ ] Backup readiness is confirmed.
- [ ] Recovery plan is available.
- [ ] Deployment is approved.
- [ ] Production smoke tests pass.
- [ ] Monitoring is reviewed.
- [ ] Release notes are published.

---

## 26. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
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
- [Testing Checklist](testing-checklist.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)
- [Release Management](../devops/release-management.md)
- [Backend Deployment](../devops/backend-deployment.md)
- [Frontend Deployment](../devops/frontend-deployment.md)
- [Database Operations](../devops/database-operations.md)
- [Backup and Recovery](../devops/backup-and-recovery.md)
- [Disaster Recovery](../devops/disaster-recovery.md)
- [Security Testing](../security/security-testing.md)
- [Incident Response](../security/incident-response.md)

---

## 27. Maintenance

Review this document whenever:

- Release procedures change.
- New application components are introduced.
- Testing tools change.
- Deployment architecture changes.
- API compatibility requirements change.
- Security requirements change.
- New release types are introduced.
- Production incidents reveal gaps in release validation.

Release QA should remain a repeatable, documented process that protects Pellora's functionality, data integrity, security, and user experience.