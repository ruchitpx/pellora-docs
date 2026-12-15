# Pellora User Acceptance Testing (UAT)

## 1. Purpose

This document defines the User Acceptance Testing (UAT) process for Pellora.

UAT verifies that Pellora satisfies business requirements and supports real-world customer, provider, staff, and administrator workflows before a release is approved.

Unlike unit, integration, and technical testing, UAT focuses on whether the application meets user expectations and business needs.

The objectives are to:

- Validate business requirements.
- Verify end-to-end user workflows.
- Confirm that booking processes match expected business behavior.
- Evaluate usability from customer and provider perspectives.
- Identify missing or confusing functionality.
- Validate business rules using realistic scenarios.
- Obtain stakeholder approval before release.
- Reduce the risk of releasing functionality that does not meet user needs.

---

## 2. UAT Scope

UAT covers the main business capabilities of Pellora.

| Area | Acceptance Focus |
|---|---|
| Customer registration | Customers can create accounts and access the platform |
| Authentication | Users can securely sign in and sign out |
| Service discovery | Customers can find relevant services |
| Provider discovery | Customers can browse available providers |
| Service details | Customers can understand service descriptions and pricing |
| Availability | Customers can select valid dates and times |
| Booking | Customers can submit valid booking requests |
| Booking management | Customers can view and manage bookings |
| Provider dashboard | Providers can manage their business information |
| Calendar | Providers can view and manage their schedules |
| Notifications | Relevant booking notifications are generated |
| Administration | Authorized administrators can perform permitted operations |

The exact scope should be adjusted according to the features included in each release.

---

## 3. UAT Participants

UAT should involve stakeholders who understand Pellora's intended business workflows.

### 3.1 Customers

Customer participants validate:

- Registration and login.
- Service discovery.
- Provider discovery.
- Service details.
- Booking location selection.
- Date and time selection.
- Booking submission.
- Booking history.
- Cancellation workflows.
- Notifications.

### 3.2 Providers

Provider participants validate:

- Provider account access.
- Business profile management.
- Service management.
- Pricing management.
- Availability management.
- Calendar visibility.
- Booking review.
- Booking confirmation or rejection, where supported.
- Booking status management.
- Notifications.

### 3.3 Staff

If staff accounts are supported, staff participants validate:

- Assigned booking visibility.
- Schedule access.
- Relevant booking operations.
- Permission restrictions.
- Staff-specific workflows.

### 3.4 Administrators

Administrator participants validate:

- Administrative access.
- User management.
- Provider management.
- Booking oversight.
- Operational controls.
- Audit visibility.
- Permission boundaries.

### 3.5 Product and QA Teams

The product team confirms that business requirements are satisfied.

The QA team coordinates test execution, records results, manages defects, and prepares the UAT summary.

---

## 4. UAT Principles

### 4.1 Business-Oriented Testing

Test scenarios should describe real business activities rather than implementation details.

### 4.2 Realistic User Behavior

Participants should interact with Pellora as they would in normal usage.

### 4.3 Requirement Traceability

Each acceptance scenario should map to a business requirement or feature.

### 4.4 Independent Validation

UAT should validate actual application behavior rather than assume that passing automated tests guarantees business acceptance.

### 4.5 Documented Results

Every executed scenario should have a recorded result and supporting evidence where appropriate.

### 4.6 Controlled Test Environment

UAT should run in an isolated environment using controlled test accounts and synthetic data.

---

## 5. UAT Environment

UAT should normally run in a staging environment configured to resemble production.

### 5.1 Environment Requirements

The environment should include:

- Backend API.
- Angular frontend.
- PostgreSQL database.
- Authentication configuration.
- Notification integration or controlled test delivery.
- File storage where required.
- Representative application configuration.

Flutter builds should also be provided when mobile functionality is included in the release.

### 5.2 Environment Separation

| Environment | Purpose |
|---|---|
| Local | Developer testing |
| CI | Automated validation |
| Development | Shared development validation |
| Staging/UAT | Stakeholder acceptance testing |
| Production | Live customer usage |

UAT participants should not use production customer accounts or real production booking data.

### 5.3 Environment Stability

Before UAT begins:

- Deploy the intended release candidate.
- Apply approved database migrations.
- Verify application health.
- Verify API connectivity.
- Configure test notifications.
- Confirm test account availability.
- Prepare test data.
- Record the application version.

Unexpected deployments during UAT should be avoided.

---

## 6. UAT Entry Criteria

UAT should begin only when the release candidate is sufficiently stable.

Recommended entry criteria:

- [ ] Planned UAT functionality is implemented.
- [ ] Development testing is complete.
- [ ] Relevant unit tests pass.
- [ ] Relevant integration tests pass.
- [ ] Critical end-to-end tests pass.
- [ ] No unresolved release-blocking defects remain.
- [ ] API documentation is available.
- [ ] Staging environment is operational.
- [ ] Test accounts are prepared.
- [ ] Test data is available.
- [ ] UAT scenarios are reviewed.
- [ ] Known limitations are documented.

The product owner or designated release authority should confirm readiness.

---

## 7. UAT Test Data

Test data should represent realistic Pellora business scenarios without exposing unnecessary personal information.

### 7.1 Customer Data

Prepare synthetic customer accounts with different states:

- Newly registered customer.
- Verified customer, if verification is implemented.
- Existing customer with booking history.
- Customer with upcoming bookings.
- Customer with cancelled bookings.

### 7.2 Provider Data

Prepare representative provider accounts:

- Active provider.
- Provider with multiple services.
- Provider with different pricing options.
- Provider with available and unavailable time slots.
- Provider with existing bookings.

### 7.3 Service Data

Include services with:

- Different categories.
- Different durations.
- Different prices.
- Different descriptions.
- Different booking requirements.

### 7.4 Booking Data

Prepare scenarios involving:

- Requested bookings.
- Confirmed bookings.
- Completed bookings.
- Cancelled bookings.
- No-show bookings.
- Conflicting booking attempts.
- Different booking locations.

Pellora supports these booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Supported booking locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Actual availability of individual workflows depends on the implemented release.

---

## 8. Customer UAT Scenarios

### 8.1 Registration

**Objective:** Verify that a new customer can register.

Steps:

1. Open Pellora.
2. Navigate to registration.
3. Enter valid registration information.
4. Submit the form.
5. Complete any required verification.
6. Sign in using the new account.

Expected results:

- Registration succeeds.
- Validation messages are understandable.
- Account information is stored correctly.
- The customer can access permitted features.

### 8.2 Login and Logout

**Objective:** Verify customer authentication.

Steps:

1. Open the login screen.
2. Enter valid credentials.
3. Sign in.
4. Navigate to an authenticated page.
5. Sign out.
6. Attempt to access a protected page.

Expected results:

- Valid credentials allow access.
- Invalid credentials are rejected.
- Protected pages require authentication.
- Logout ends the authenticated session.

### 8.3 Service Discovery

**Objective:** Verify that customers can discover services.

Steps:

1. Open the service discovery page.
2. Browse available categories.
3. Select a category.
4. View available services.
5. Open a service detail page.

Expected results:

- Relevant services are displayed.
- Service descriptions are readable.
- Prices and durations are presented correctly.
- Unavailable services are handled appropriately.

### 8.4 Provider Discovery

**Objective:** Verify provider discovery.

Steps:

1. Select a service.
2. Browse available providers.
3. Open a provider profile.
4. Review provider information.
5. Review available services.

Expected results:

- Relevant providers are displayed.
- Provider information is accurate.
- Provider services are associated correctly.
- Unavailable or inactive providers are handled appropriately.

### 8.5 Booking at Provider Location

**Objective:** Verify a booking at the provider's studio.

Steps:

1. Sign in as a customer.
2. Select a service.
3. Select a provider.
4. Select `at_provider`.
5. Choose an available date.
6. Select an available time.
7. Review booking details.
8. Submit the booking.

Expected results:

- Valid available slots can be selected.
- Booking details are correct.
- The booking is created successfully.
- The resulting booking status follows the configured backend workflow.

### 8.6 Booking at Customer Home

**Objective:** Verify a home-service booking.

Steps:

1. Select a service.
2. Select a provider that offers home services.
3. Choose `at_customer_home`.
4. Enter the required address information.
5. Select an available date and time.
6. Review the booking.
7. Submit the request.

Expected results:

- Home-service eligibility is enforced.
- Required address information is validated.
- Booking details are stored correctly.
- The provider receives the appropriate booking information.

### 8.7 Booking at Event Venue

**Objective:** Verify an event-venue booking.

Steps:

1. Select an eligible service.
2. Select a provider.
3. Choose `at_event_venue`.
4. Enter event location details.
5. Select a date and time.
6. Review the booking.
7. Submit the request.

Expected results:

- Event-venue eligibility is enforced.
- Required venue information is collected.
- Booking information is stored correctly.
- Any applicable business restrictions are enforced.

### 8.8 Booking Confirmation

**Objective:** Verify the booking confirmation workflow.

Steps:

1. Create a booking request.
2. Open the booking details.
3. Review the current status.
4. Complete any required provider action.
5. Refresh the booking details.

Expected results:

- Booking status reflects the backend workflow.
- Customers see the latest status.
- Unauthorized users cannot change booking status.
- Notifications are generated when configured.

Booking creation must not automatically imply confirmation unless that is the explicitly configured business workflow.

### 8.9 Booking Cancellation

**Objective:** Verify cancellation behavior.

Steps:

1. Sign in as a customer.
2. Open an eligible booking.
3. Select the cancellation action.
4. Confirm cancellation.
5. Refresh the booking details.

Expected results:

- Eligible bookings can be cancelled.
- Ineligible bookings cannot be cancelled.
- The status becomes `cancelled` when cancellation succeeds.
- The cancellation is reflected in relevant schedules.
- Appropriate notifications are generated.

---

## 9. Provider UAT Scenarios

### 9.1 Provider Login

**Objective:** Verify provider authentication.

Steps:

1. Open the provider login page.
2. Enter valid credentials.
3. Sign in.
4. Open the provider dashboard.

Expected results:

- Provider authentication succeeds.
- The correct provider account is displayed.
- Provider-only pages are accessible.
- Customer-only or administrator-only operations remain restricted.

### 9.2 Provider Profile Management

**Objective:** Verify provider profile management.

Steps:

1. Sign in as a provider.
2. Open profile settings.
3. Update permitted profile information.
4. Save changes.
5. Reopen the profile.

Expected results:

- Valid changes are saved.
- Invalid values are rejected.
- Updated information is displayed correctly.
- Providers cannot modify another provider's profile.

### 9.3 Service Management

**Objective:** Verify service management.

Steps:

1. Open the service management section.
2. Create a service, if supported.
3. Update its description or price.
4. Save changes.
5. Review the service.

Expected results:

- Permitted service changes are saved.
- Invalid values are rejected.
- Pricing and duration are displayed correctly.
- Unauthorized service modifications are blocked.

### 9.4 Availability Management

**Objective:** Verify provider availability management.

Steps:

1. Open the provider calendar.
2. Review existing availability.
3. Add or update availability.
4. Save changes.
5. Review available customer booking slots.

Expected results:

- Availability changes are saved.
- Existing bookings are respected.
- Invalid or conflicting availability is handled correctly.
- Customer-facing availability reflects backend data.

### 9.5 Booking Management

**Objective:** Verify provider booking management.

Steps:

1. Sign in as a provider.
2. Open the booking calendar.
3. Review incoming bookings.
4. Open a booking.
5. Perform a permitted booking action.
6. Review the updated status.

Expected results:

- Only authorized bookings are visible.
- Booking information is accurate.
- Permitted status transitions succeed.
- Invalid transitions are rejected.
- Changes are reflected in customer views.

---

## 10. Staff UAT Scenarios

If staff accounts are included in the release, validate:

- Staff login.
- Assigned booking visibility.
- Schedule access.
- Booking details.
- Permitted booking actions.
- Restrictions on unassigned bookings.
- Restrictions on provider administration.
- Staff-specific notifications.

Expected results:

- Staff can access only permitted resources.
- Provider and staff permissions are enforced by the backend.
- Unauthorized operations are rejected.

---

## 11. Administrator UAT Scenarios

If administration functionality is included in the release, validate:

### 11.1 User Management

- View permitted user information.
- Search users.
- Review account status.
- Perform authorized account operations.

### 11.2 Provider Management

- View provider information.
- Review provider status.
- Perform permitted administrative actions.

### 11.3 Booking Oversight

- Search bookings.
- Review booking details.
- Verify booking history.
- Perform authorized administrative operations.

### 11.4 Permission Validation

- Administrators can access authorized administrative features.
- Customers cannot access administrator functionality.
- Providers cannot perform unauthorized administrative operations.
- Administrative actions are auditable where required.

---

## 12. Booking Business Rule Acceptance

Booking behavior is one of Pellora's most important acceptance areas.

UAT should validate the following business rules.

### 12.1 Availability

- Only valid available slots can be booked.
- Existing bookings are respected.
- Provider working hours are respected.
- Service duration is considered.
- Invalid dates and times are rejected.

### 12.2 Booking Conflicts

Test two booking attempts for overlapping time slots.

Expected results:

- The backend prevents conflicting active bookings for the same staff member.
- Only valid booking operations succeed.
- The customer receives an understandable result when a slot becomes unavailable.

### 12.3 Booking Status

Verify supported status transitions.

| Current Status | Example Action | Expected Result |
|---|---|---|
| requested | Provider confirms | confirmed, if permitted |
| requested | Customer cancels | cancelled, if permitted |
| confirmed | Provider completes | completed, if permitted |
| confirmed | Authorized cancellation | cancelled, if permitted |
| confirmed | Mark no-show | no_show, if permitted |

This table illustrates possible transitions. The implemented backend transition rules are authoritative.

### 12.4 Booking Location

Verify that:

- `at_provider` is accepted for eligible services.
- `at_customer_home` is accepted only when supported.
- `at_event_venue` is accepted only when supported.
- Required location information is validated.
- Booking location is visible to authorized users.

### 12.5 Timezone

Verify that:

- Booking timestamps are stored in UTC.
- Customers see the intended booking time.
- Providers see the correct business-local time.
- Calendar views use the correct timezone.
- Date boundaries are handled correctly.

The default business timezone is `Asia/Kolkata`.

---

## 13. Notification Acceptance

UAT should validate notifications generated by important business events.

Examples:

| Event | Expected Notification |
|---|---|
| Booking requested | Relevant provider notification |
| Booking confirmed | Customer notification |
| Booking cancelled | Relevant participant notification |
| Booking reminder | Reminder notification |
| Booking status changed | Relevant participant notification |

The actual notification recipients and triggers must follow the implemented business rules.

Validate:

- Notification content.
- Recipient correctness.
- Delivery channel.
- Duplicate notification prevention.
- Failure handling.
- User notification preferences, where supported.

Email, push notifications, and WhatsApp-related workflows should be tested according to the integrations enabled for the release.

---

## 14. UAT Scenario Documentation

Every UAT scenario should be documented consistently.

Recommended format:

| Field | Description |
|---|---|
| Scenario ID | Unique scenario identifier |
| Feature | Feature being validated |
| Requirement ID | Related business requirement |
| User Role | Customer, provider, staff, administrator |
| Preconditions | Required starting state |
| Test Steps | Actions performed |
| Expected Result | Expected business outcome |
| Actual Result | Observed behavior |
| Status | Pass, fail, blocked, not run |
| Evidence | Screenshot, recording, or reference |
| Tester | Participant who executed the scenario |
| Defect ID | Related defect, if applicable |

### Example Scenario

| Field | Value |
|---|---|
| Scenario ID | UAT-BOOK-001 |
| Feature | Customer booking |
| User Role | Customer |
| Preconditions | Customer is authenticated and a valid slot is available |
| Test Steps | Select service, provider, location, date, and time; submit booking |
| Expected Result | Booking is created with the expected details and backend-defined initial status |
| Actual Result | Recorded during execution |
| Status | Not run |
| Evidence | Added during execution |

---

## 15. UAT Execution Process

Recommended execution process:

1. Review the release scope.
2. Confirm UAT entry criteria.
3. Prepare the staging environment.
4. Prepare test accounts and data.
5. Distribute UAT scenarios.
6. Explain the execution process to participants.
7. Execute assigned scenarios.
8. Record actual results.
9. Capture evidence for failures.
10. Report defects.
11. Retest corrected functionality.
12. Review outstanding issues.
13. Prepare the UAT summary.
14. Obtain acceptance or rejection.

UAT execution should be coordinated so that participants do not unintentionally interfere with each other's test data.

---

## 16. UAT Result Statuses

Use consistent result statuses.

| Status | Meaning |
|---|---|
| Not Run | Scenario has not been executed |
| Pass | Expected result was achieved |
| Fail | Actual result differs from expected behavior |
| Blocked | Scenario cannot be executed because of a dependency or environment issue |
| Not Applicable | Scenario is outside the release scope |

A blocked scenario should include the reason and the required action.

A failed scenario should have a defect record or documented explanation.

---

## 17. Defect Management During UAT

All defects discovered during UAT should be recorded and tracked.

A defect report should include:

- Defect ID.
- Title.
- Description.
- Environment.
- Application version.
- User role.
- Preconditions.
- Reproduction steps.
- Expected result.
- Actual result.
- Severity.
- Priority.
- Supporting evidence.
- Assigned owner.
- Current status.

### Defect Severity

| Severity | Description |
|---|---|
| Critical | Core functionality is unusable or a serious security/business issue exists |
| High | Important business workflow is broken |
| Medium | Functionality is partially affected |
| Low | Minor usability or presentation issue |

UAT participants should avoid modifying production data or attempting uncontrolled workarounds to bypass defects.

---

## 18. UAT Exit Criteria

UAT can be considered complete when:

- [ ] All planned scenarios have been executed or formally dispositioned.
- [ ] Critical business workflows pass.
- [ ] Critical defects are resolved.
- [ ] High-severity defects are resolved or formally accepted with documented mitigation.
- [ ] Remaining known issues are documented.
- [ ] Failed scenarios are reviewed.
- [ ] Retesting is complete for resolved defects.
- [ ] Business requirements are reviewed.
- [ ] UAT results are summarized.
- [ ] Required stakeholders provide acceptance.

A release should not be considered accepted merely because a large percentage of test scenarios passed. Critical business and security requirements must be evaluated separately.

---

## 19. UAT Sign-Off

The designated business owner or product owner should approve the UAT outcome.

Recommended sign-off record:

| Field | Value |
|---|---|
| Product | Pellora |
| Release Version | Recorded release candidate |
| UAT Environment | Staging |
| UAT Start Date | Recorded during execution |
| UAT Completion Date | Recorded during execution |
| Executed Scenarios | Recorded result |
| Passed Scenarios | Recorded result |
| Failed Scenarios | Recorded result |
| Blocked Scenarios | Recorded result |
| Outstanding Defects | Linked defect records |
| Acceptance Decision | Accepted / Rejected / Accepted with Conditions |
| Approved By | Authorized stakeholder |
| Approval Date | Recorded approval date |

### Acceptance Decisions

**Accepted**

The release satisfies the defined acceptance criteria.

**Rejected**

Important business requirements remain unsatisfied.

**Accepted with Conditions**

The release is accepted with explicitly documented limitations, owners, mitigation, and follow-up actions.

Conditional acceptance should not override mandatory security, data integrity, or critical business requirements.

---

## 20. UAT Metrics and Reporting

UAT reports should summarize:

- Total planned scenarios.
- Executed scenarios.
- Passed scenarios.
- Failed scenarios.
- Blocked scenarios.
- Not applicable scenarios.
- Open defects by severity.
- Defect resolution progress.
- Business workflow acceptance.
- Stakeholder feedback.

Example calculation:

```text
Execution Rate =
    Executed Scenarios / Planned Applicable Scenarios * 100

Pass Rate =
    Passed Scenarios / Executed Scenarios * 100
```

These metrics provide visibility but should not replace qualitative business acceptance.

---

## 21. UAT Automation

UAT is primarily a business validation activity and should not be replaced by automated testing.

However, automation can support repeatable workflows.

Useful automation includes:

- Customer registration.
- Login.
- Service discovery.
- Booking creation.
- Booking cancellation.
- Provider booking management.
- Booking status verification.
- Notification verification.

Recommended tools:

| Tool | Purpose |
|---|---|
| Playwright | Angular web workflow automation |
| Flutter integration_test | Mobile workflow automation |
| pytest | Backend business rule validation |
| API test utilities | API workflow validation |

Automated tests should support UAT execution rather than force business participants to understand technical test frameworks.

---

## 22. UAT Security and Data Protection

UAT should follow the same basic security principles as other non-production environments.

Requirements:

- Use synthetic test data.
- Do not expose unnecessary personal information.
- Restrict access to UAT accounts.
- Use appropriate authentication.
- Avoid sharing credentials in public channels.
- Restrict administrator accounts.
- Keep secrets outside source control.
- Avoid sending real customer notifications unintentionally.
- Clean up temporary test data according to the environment policy.

Any production-like data usage must be reviewed and approved under the applicable privacy and security requirements.

---

## 23. UAT Feedback Collection

In addition to pass/fail results, collect feedback about the user experience.

Examples:

- Was the booking process easy to understand?
- Were service details clear?
- Was pricing presented clearly?
- Was the provider selection process understandable?
- Were booking statuses easy to interpret?
- Were error messages helpful?
- Was the calendar easy to use?
- Were notifications understandable?

Feedback should be categorized into:

- Functional defects.
- Usability improvements.
- Missing requirements.
- Documentation issues.
- New feature requests.

New feature requests should be evaluated separately from release-blocking defects.

---

## 24. UAT Checklist

### Preparation

- [ ] Release scope is defined.
- [ ] UAT participants are identified.
- [ ] Entry criteria are satisfied.
- [ ] Staging environment is ready.
- [ ] Release candidate is deployed.
- [ ] Test accounts are prepared.
- [ ] Synthetic test data is prepared.
- [ ] UAT scenarios are reviewed.

### Customer Workflows

- [ ] Registration works.
- [ ] Login works.
- [ ] Service discovery works.
- [ ] Provider discovery works.
- [ ] Service details are correct.
- [ ] Booking at provider location works.
- [ ] Home-service booking works where supported.
- [ ] Event-venue booking works where supported.
- [ ] Booking history is correct.
- [ ] Cancellation works where permitted.

### Provider Workflows

- [ ] Provider login works.
- [ ] Profile management works.
- [ ] Service management works where supported.
- [ ] Pricing management works where supported.
- [ ] Availability management works.
- [ ] Calendar displays correct bookings.
- [ ] Booking management works.
- [ ] Permissions are enforced.

### Business Rules

- [ ] Availability is correct.
- [ ] Booking conflicts are prevented.
- [ ] Booking statuses are correct.
- [ ] Booking locations are correct.
- [ ] Timezone behavior is correct.
- [ ] Pricing is correct.
- [ ] Unauthorized operations are rejected.

### Notifications

- [ ] Booking notifications are generated.
- [ ] Recipients are correct.
- [ ] Notification content is correct.
- [ ] Duplicate notifications are avoided.
- [ ] Delivery failures are handled.

### Completion

- [ ] Results are recorded.
- [ ] Defects are reported.
- [ ] Resolved defects are retested.
- [ ] Outstanding issues are reviewed.
- [ ] UAT report is prepared.
- [ ] Acceptance decision is documented.
- [ ] Required stakeholders sign off.

---

## 25. Related Documentation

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
- [Bug Reporting and Defect Management](bug-reporting-and-defect-management.md)
- [Release Quality Assurance](release-quality-assurance.md)
- [Testing Checklist](testing-checklist.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Frontend Booking Workflow](../frontend/booking-workflow.md)
- [Mobile Booking Workflow](../mobile/booking-workflow.md)
- [Security Testing](../security/security-testing.md)

---

## 26. Maintenance

Review this document whenever:

- New business workflows are introduced.
- Booking rules change.
- User roles or permissions change.
- New booking locations are supported.
- Pricing or cancellation policies change.
- New notification channels are introduced.
- The release process changes.
- UAT feedback identifies gaps in acceptance criteria.

UAT should remain aligned with Pellora's actual business requirements and implemented functionality.