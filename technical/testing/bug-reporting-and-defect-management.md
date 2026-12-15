# Pellora Bug Reporting and Defect Management

## 1. Purpose

This document defines the process for reporting, tracking, prioritizing, resolving, and verifying software defects in Pellora.

Defect management ensures that problems discovered during development, testing, UAT, staging, or production are handled consistently.

The objectives are to:

- Establish a standard bug-reporting format.
- Make defects reproducible and understandable.
- Prioritize issues based on business and technical impact.
- Assign clear ownership.
- Track defects through their lifecycle.
- Verify fixes before closing defects.
- Prevent previously resolved defects from recurring.
- Improve product quality through defect analysis.

This process applies to all Pellora repositories:

| Repository | Responsibility |
|---|---|
| `pellora-back` | Django backend and REST API |
| `pellora-front` | Angular web application |
| `pellora-app` | Flutter mobile application |
| `pellora-docs` | Project and technical documentation |

---

## 2. What Is a Defect?

A defect is an implementation or system behavior that does not meet an expected requirement, acceptance criterion, or documented contract.

Examples include:

- A customer cannot complete registration.
- A provider sees another provider's bookings.
- An unavailable time slot can be booked.
- Booking cancellation does not update the booking status.
- A mobile application crashes when opening a booking.
- An API returns an incorrect response.
- A notification is sent to the wrong recipient.
- A page layout breaks in a supported browser.
- An unauthorized user can access restricted information.

Not every product improvement is a defect.

Distinguish between:

| Category | Description |
|---|---|
| Bug | Existing functionality behaves incorrectly |
| Feature Request | New functionality is requested |
| Enhancement | Existing functionality should be improved |
| Technical Debt | Implementation quality or maintainability needs improvement |
| Security Vulnerability | A weakness that may compromise confidentiality, integrity, or availability |
| Documentation Issue | Documentation is missing, incorrect, or unclear |

Security vulnerabilities should follow the security incident and vulnerability-management processes where appropriate.

---

## 3. Defect Management Principles

### 3.1 Reproducibility

A defect report should contain enough information for another person to reproduce the issue.

### 3.2 Clear Expected Behavior

Every defect should explain what should have happened and what actually happened.

### 3.3 Impact-Based Prioritization

Priorities should reflect business impact, user impact, security risk, and technical consequences.

### 3.4 Ownership

Every active defect should have a responsible owner or team.

### 3.5 Verification

A defect should not be closed merely because a code change was submitted.

The fix must be tested.

### 3.6 Traceability

Defects should be linked to relevant requirements, test cases, pull requests, commits, and releases where possible.

---

## 4. Defect Lifecycle

Recommended defect lifecycle:

```mermaid
flowchart TD
    A["New"] --> B["Triaged"]
    B --> C["Assigned"]
    C --> D["In Progress"]
    D --> E["Fixed"]
    E --> F["Ready for Testing"]
    F --> G["Verified"]
    G --> H["Closed"]

    F --> I["Reopened"]
    I --> D

    B --> J["Rejected"]
    B --> K["Duplicate"]
    B --> L["Deferred"]

    E --> M["Fix Failed"]
    M --> D
```

### 4.1 New

A defect has been reported but has not yet been reviewed.

### 4.2 Triaged

The defect has been reviewed and evaluated.

The team determines:

- Whether it is a valid defect.
- Its severity.
- Its priority.
- Its affected component.
- Whether it is a duplicate.
- Whether it should be fixed immediately or deferred.

### 4.3 Assigned

The defect has been assigned to a responsible developer or team.

### 4.4 In Progress

Investigation or implementation of the fix has started.

### 4.5 Fixed

A code or configuration change has been implemented.

This status does not mean the defect is verified.

### 4.6 Ready for Testing

The fix is available in an environment where QA can validate it.

### 4.7 Verified

QA has confirmed that the reported behavior is corrected.

### 4.8 Closed

The defect is considered resolved and no further action is required.

### 4.9 Reopened

The issue still exists or the fix introduced a regression.

### 4.10 Rejected

The report is not a valid defect, is expected behavior, or cannot be accepted as reported.

The reason should be documented.

### 4.11 Duplicate

The issue has already been reported elsewhere.

Link the duplicate report to the original defect.

### 4.12 Deferred

The defect is valid but has been postponed to a future release or planned maintenance cycle.

The reason and intended review point should be recorded.

---

## 5. Bug Report Structure

Every defect should use a consistent reporting format.

Recommended fields:

| Field | Description |
|---|---|
| Defect ID | Unique identifier |
| Title | Short description of the problem |
| Description | Detailed explanation |
| Component | Backend, frontend, mobile, infrastructure, or documentation |
| Environment | Local, development, staging, or production |
| Application Version | Version or release identifier |
| Severity | Impact of the defect |
| Priority | Urgency of fixing it |
| Status | Current lifecycle state |
| Reporter | Person who reported the issue |
| Assignee | Responsible owner |
| Preconditions | Required starting conditions |
| Steps to Reproduce | Exact reproduction steps |
| Expected Result | Correct expected behavior |
| Actual Result | Observed behavior |
| Reproducibility | Always, intermittent, or once |
| Evidence | Screenshot, logs, or recording |
| Related Requirement | Requirement or feature reference |
| Related Test Case | Test case reference |
| Related PR | Pull request reference |
| Target Release | Planned release, if known |

Do not include passwords, access tokens, private customer information, or other secrets in defect reports.

---

## 6. Bug Report Template

Use the following Markdown template when creating a defect report.

```markdown
# Bug: <Short descriptive title>

## 1. Summary

Describe the issue briefly.

## 2. Component

- Repository:
- Module:
- Feature:

## 3. Environment

- Environment:
- Application version:
- Browser or device:
- Operating system:
- API version, if applicable:

## 4. Severity and Priority

- Severity:
- Priority:

## 5. Preconditions

Describe the required starting state.

## 6. Steps to Reproduce

1. Step one.
2. Step two.
3. Step three.

## 7. Expected Result

Describe the correct behavior.

## 8. Actual Result

Describe the observed behavior.

## 9. Reproducibility

- Always
- Intermittent
- Once

## 10. Evidence

Attach relevant screenshots, logs, or recordings.

## 11. Additional Information

Include relevant request IDs, test data references,
and related requirements.

Do not include secrets or unnecessary personal data.
```

---

## 7. Writing Good Bug Titles

A defect title should describe the affected feature and incorrect behavior.

Good examples:

- `[Booking] Customer can submit a booking for an unavailable slot`
- `[Auth] Expired access token does not trigger expected session handling`
- `[Provider Calendar] Cancelled booking remains visible as active`
- `[Mobile] Booking details screen crashes on supported Android device`
- `[API] Invalid booking location is accepted by the booking endpoint`

Avoid vague titles:

- Something is broken.
- Application issue.
- Booking not working.
- API error.
- Please fix.

A clear title makes defects easier to search and prioritize.

---

## 8. Defect Severity

Severity describes how seriously the defect affects the system or its users.

### 8.1 Critical

A critical defect causes severe business disruption, major data-integrity failure, or a serious security problem.

Examples:

- Unauthorized access to another customer's private information.
- Booking data is corrupted or lost.
- The production application is unavailable.
- Customers can create conflicting active bookings in a way that breaks essential scheduling.
- A serious vulnerability exposes protected information.

Critical security issues should also follow the security incident response process.

### 8.2 High

A high-severity defect breaks an important business workflow.

Examples:

- Customers cannot complete booking.
- Providers cannot access their booking calendar.
- Authentication fails for a significant group of users.
- Booking cancellation does not work.
- An important API endpoint consistently fails.

### 8.3 Medium

A medium-severity defect affects functionality but has a reasonable workaround.

Examples:

- A filter returns incomplete results.
- Some booking details are displayed incorrectly.
- A notification is delayed.
- A provider profile cannot save a nonessential field.

### 8.4 Low

A low-severity defect has limited impact.

Examples:

- Minor spacing issue.
- Typographical error.
- Small visual inconsistency.
- Nonessential animation problem.

Severity should describe actual impact, not how difficult the issue is to fix.

---

## 9. Defect Priority

Priority describes how urgently a defect should be addressed.

Recommended priorities:

| Priority | Meaning |
|---|---|
| P0 | Immediate attention required |
| P1 | Fix as soon as possible |
| P2 | Fix in a planned development cycle |
| P3 | Fix when appropriate |

### P0 — Immediate

Examples:

- Active production outage.
- Serious security incident.
- Critical data-integrity issue.
- Widespread failure of essential booking functionality.

### P1 — Urgent

Examples:

- Important customer workflow is broken.
- Provider booking management is unavailable.
- A release-blocking defect affects a major supported platform.

### P2 — Normal

Examples:

- A noncritical feature behaves incorrectly.
- A workflow has a manageable workaround.
- A moderate usability problem exists.

### P3 — Low

Examples:

- Minor visual defect.
- Small wording improvement.
- Low-impact edge case.

Severity and priority are related but not identical.

For example, a serious defect affecting a rarely used feature may have high severity but a different release priority depending on exposure and business context.

Security vulnerabilities should be prioritized according to risk and the security response policy.

---

## 10. Defect Triage

Triage is the process of reviewing newly reported defects.

Recommended triage activities:

1. Read the report.
2. Check whether the issue can be reproduced.
3. Confirm the expected behavior.
4. Identify the affected component.
5. Determine severity.
6. Determine priority.
7. Check for duplicate reports.
8. Identify dependencies.
9. Assign ownership.
10. Decide the target release or review date.

### 10.1 Triage Participants

Depending on the defect, participants may include:

- QA engineer.
- Backend developer.
- Frontend developer.
- Mobile developer.
- Product owner.
- Security representative.
- DevOps engineer.

### 10.2 Triage Outcomes

Every reviewed defect should receive a clear outcome:

- Accepted.
- Rejected.
- Duplicate.
- Deferred.
- Needs more information.

---

## 11. Component-Based Defect Classification

Classify defects according to the affected Pellora component.

| Component | Examples |
|---|---|
| Backend | Django models, services, business logic |
| API | Request validation, response format, permissions |
| Frontend | Angular components, forms, routing |
| Mobile | Flutter screens, navigation, platform behavior |
| Database | Constraints, queries, migrations |
| Authentication | JWT, session handling, permissions |
| Booking | Availability, conflicts, status transitions |
| Notifications | Email, push, WhatsApp integration |
| Infrastructure | Docker, deployment, networking |
| Security | Authorization, data exposure, vulnerabilities |
| Documentation | Incorrect or missing project instructions |

A defect may affect multiple components.

For example, a booking failure may involve the Angular frontend, Django API, and PostgreSQL database.

---

## 12. Pellora-Specific Defect Categories

### 12.1 Authentication Defects

Examples:

- Login fails with valid credentials.
- Refresh token handling fails.
- Logout does not invalidate the session as intended.
- Unauthorized API access succeeds.
- User role restrictions are not enforced.

### 12.2 Booking Defects

Examples:

- Invalid booking requests are accepted.
- Booking details are incorrect.
- A cancelled booking remains active.
- Booking creation creates duplicate records.
- Booking status changes incorrectly.

### 12.3 Availability Defects

Examples:

- Unavailable slots are displayed.
- Overlapping bookings are accepted.
- Provider working hours are ignored.
- Service duration is not considered.
- Calendar data is inconsistent.

### 12.4 Pricing Defects

Examples:

- Incorrect service price is displayed.
- Price calculations are incorrect.
- Updated prices are not reflected.
- Unauthorized users can modify pricing.

### 12.5 Timezone Defects

Examples:

- Booking time is displayed incorrectly.
- UTC conversion is incorrect.
- Calendar date changes unexpectedly.
- Bookings appear on the wrong day.

### 12.6 Notification Defects

Examples:

- Notification is not generated.
- Notification goes to the wrong recipient.
- Duplicate notifications are sent.
- Notification content contains incorrect booking details.

### 12.7 Authorization Defects

Examples:

- Customers access provider-only data.
- Providers modify another provider's records.
- Staff access unassigned bookings.
- Non-administrators access administrative operations.

Authorization defects should receive careful security review.

---

## 13. Reproducing and Investigating Defects

A developer or QA engineer should reproduce a defect before deciding how to resolve it.

Recommended investigation steps:

1. Review the reproduction steps.
2. Confirm the environment and application version.
3. Check the relevant test account and data.
4. Reproduce the issue.
5. Review browser or mobile logs.
6. Review backend logs.
7. Inspect relevant API requests and responses.
8. Check database state when appropriate.
9. Identify the root cause.
10. Record investigation findings.

### 13.1 Backend Investigation

For Django defects, inspect:

- Application logs.
- Request IDs.
- API validation.
- Permission checks.
- Database queries.
- Model constraints.
- Transaction behavior.
- Background task failures.

### 13.2 Angular Investigation

Inspect:

- Browser console.
- Network requests.
- Component state.
- Reactive forms.
- Routing.
- API error handling.
- Browser-specific behavior.

### 13.3 Flutter Investigation

Inspect:

- Flutter logs.
- Widget state.
- Navigation.
- API requests.
- Platform permissions.
- Application lifecycle.
- Device-specific behavior.

### 13.4 Database Investigation

Inspect:

- Record consistency.
- Foreign-key relationships.
- Unique constraints.
- Exclusion constraints.
- Transaction behavior.
- Migration history.

Do not make uncontrolled production database changes while investigating a defect.

---

## 14. Fix Implementation Workflow

A defect fix should follow the normal development workflow.

Recommended process:

1. Review the defect.
2. Confirm the root cause.
3. Create a dedicated branch.
4. Implement the fix.
5. Add or update automated tests.
6. Run relevant tests.
7. Review code changes.
8. Create a pull request.
9. Complete code review.
10. Merge the approved change.
11. Deploy to the appropriate test environment.
12. Move the defect to Ready for Testing.

Example branch names:

```text
bugfix/booking-conflict-validation
bugfix/provider-calendar-status
bugfix/mobile-booking-crash
```

Use the project's established branch naming convention if one is adopted.

---

## 15. Fix Verification

QA should verify the fix using the original reproduction steps.

Verification should include:

- Repeating the original test.
- Checking the expected result.
- Testing related scenarios.
- Checking affected user roles.
- Testing relevant browser or mobile environments.
- Reviewing error handling.
- Running regression tests.

A defect should be closed only after successful verification or an explicitly documented alternative resolution.

### 15.1 Failed Verification

If the problem still exists:

1. Record the new findings.
2. Attach updated evidence.
3. Reopen the defect.
4. Return it to the responsible owner.
5. Continue investigation.

### 15.2 Regression Caused by a Fix

If the fix introduces another problem:

- Record the regression.
- Link it to the original defect.
- Evaluate its severity.
- Update the implementation.
- Repeat verification.

---

## 16. Regression Testing for Defect Fixes

Every significant defect fix should have corresponding regression coverage.

Examples:

| Defect | Regression Coverage |
|---|---|
| Booking conflict | Concurrent booking attempts |
| Authentication failure | Login, refresh, logout |
| Calendar issue | Availability and booking display |
| Cancellation issue | Booking status and availability |
| Pricing issue | Service price and booking summary |
| Notification issue | Trigger, recipient, and duplicate handling |
| Permission issue | Access across user roles |

Where practical, add automated tests that reproduce the original failure.

This reduces the chance of the same defect returning.

---

## 17. Defect Tracking with GitHub Issues

GitHub Issues can be used to track defects across Pellora repositories.

Recommended issue labels:

| Label | Purpose |
|---|---|
| `bug` | Confirmed or reported defect |
| `critical` | Critical impact |
| `high-priority` | Urgent work |
| `backend` | Backend-related |
| `frontend` | Angular-related |
| `mobile` | Flutter-related |
| `api` | API-related |
| `database` | Database-related |
| `security` | Security-related |
| `regression` | Previously working behavior has broken |
| `needs-reproduction` | More investigation is needed |
| `needs-information` | Reporter must provide more details |

Labels should be kept consistent across repositories if issues are managed separately.

### 17.1 Linking Pull Requests

Pull requests should reference the related defect.

Example:

```text
Fixes #123
```

When the pull request is merged into the repository's default branch, GitHub can automatically close the referenced issue according to repository settings.

For defects that require QA verification, ensure that issue closure does not incorrectly imply that testing has already passed.

### 17.2 Issue Templates

A GitHub bug-report template can help collect consistent information.

Example file:

`.github/ISSUE_TEMPLATE/bug_report.md`

```markdown
---
name: Bug Report
about: Report a problem in Pellora
title: "[Bug] "
labels: bug
assignees: ""
---

## Summary

Describe the problem.

## Component

- [ ] Backend
- [ ] Frontend
- [ ] Mobile
- [ ] API
- [ ] Database
- [ ] Infrastructure
- [ ] Other

## Environment

Describe the environment and application version.

## Steps to Reproduce

1.
2.
3.

## Expected Result

Describe the expected behavior.

## Actual Result

Describe the observed behavior.

## Severity

- [ ] Critical
- [ ] High
- [ ] Medium
- [ ] Low

## Evidence

Attach screenshots, logs, or recordings.

## Additional Context

Add relevant details without exposing secrets
or unnecessary personal information.
```

---

## 18. Defect Metrics and Reporting

Defect metrics help identify quality trends.

Recommended metrics:

### 18.1 Open Defect Count

Number of defects that are not closed or otherwise resolved.

### 18.2 Defect Distribution

Breakdown by:

- Severity.
- Priority.
- Component.
- Release.
- Environment.
- Status.

### 18.3 Defect Resolution Time

Time between defect creation and resolution.

```text
Resolution Time = Resolved Date - Reported Date
```

### 18.4 Defect Reopen Rate

```text
Reopen Rate =
    Reopened Defects / Resolved Defects * 100
```

### 18.5 Defect Escape Rate

Track defects discovered after release compared with those found before release.

Use consistent definitions when calculating metrics.

### 18.6 Reporting Frequency

Defect reports may be prepared:

- During development.
- During UAT.
- Before release approval.
- After production releases.
- During quality reviews.

Metrics should support improvement rather than encourage teams to minimize reported defects.

---

## 19. Production Defect Handling

Production defects require additional care because they may affect real users and business operations.

Recommended process:

1. Record the production issue.
2. Assess business and security impact.
3. Determine affected users and functionality.
4. Apply incident-management procedures when necessary.
5. Preserve relevant evidence.
6. Identify a mitigation or rollback strategy.
7. Implement and review the fix.
8. Test the fix.
9. Deploy through the approved release process.
10. Verify production behavior.
11. Communicate relevant updates.
12. Document root cause and preventive actions.

### 19.1 Emergency Fixes

Emergency fixes should still receive appropriate:

- Code review.
- Security review where relevant.
- Testing.
- Deployment approval.
- Monitoring.
- Post-release verification.

The process may be accelerated during an incident, but essential safety controls should not be silently bypassed.

### 19.2 Data Integrity Defects

If a defect has caused incorrect booking or account data:

- Stop further damage where possible.
- Identify affected records.
- Preserve evidence.
- Determine whether data repair is necessary.
- Validate the proposed correction.
- Record the repair.
- Verify database consistency.

Data repair should be controlled and auditable.

---

## 20. Root Cause Analysis

For critical, repeated, or significant defects, perform root cause analysis.

The objective is to understand why the defect occurred and how to prevent similar problems.

Possible root causes:

- Missing requirements.
- Incorrect business logic.
- Missing validation.
- Inadequate authorization checks.
- Database constraint gaps.
- Concurrency problems.
- Incorrect timezone handling.
- API contract mismatch.
- Insufficient test coverage.
- Dependency changes.
- Configuration errors.
- Deployment mistakes.

Recommended root cause report:

| Field | Description |
|---|---|
| Incident or Defect | Related issue |
| Summary | What happened |
| Impact | Users and functionality affected |
| Root Cause | Why it happened |
| Contributing Factors | Additional causes |
| Detection Gap | Why testing did not catch it |
| Corrective Action | Immediate fix |
| Preventive Action | Long-term improvement |
| Owner | Responsible person |
| Due Date | Planned completion |

Focus on improving the system and process rather than assigning personal blame.

---

## 21. Defect Management Standards

All Pellora contributors should follow these standards:

1. Report defects with clear reproduction steps.
2. Include expected and actual results.
3. Use consistent severity and priority definitions.
4. Assign ownership to active defects.
5. Link defects to relevant requirements and pull requests.
6. Add regression tests for significant fixes.
7. Verify fixes before closure.
8. Document deferred defects.
9. Protect sensitive information in reports.
10. Follow incident procedures for production and security issues.
11. Review recurring defect patterns.
12. Keep defect records updated.

---

## 22. Defect Management Checklist

### Reporting

- [ ] Title clearly describes the problem.
- [ ] Description is understandable.
- [ ] Component is identified.
- [ ] Environment is recorded.
- [ ] Reproduction steps are included.
- [ ] Expected result is documented.
- [ ] Actual result is documented.
- [ ] Evidence is attached where useful.
- [ ] No secrets or unnecessary personal data are included.

### Triage

- [ ] Defect validity is reviewed.
- [ ] Duplicate reports are checked.
- [ ] Severity is assigned.
- [ ] Priority is assigned.
- [ ] Component ownership is identified.
- [ ] Target release or review date is recorded.

### Resolution

- [ ] Root cause is investigated.
- [ ] Fix is implemented.
- [ ] Automated tests are added or updated.
- [ ] Code review is completed.
- [ ] Fix is deployed to a test environment.
- [ ] QA verification is completed.
- [ ] Regression testing is completed.

### Closure

- [ ] Expected behavior is verified.
- [ ] Evidence is recorded.
- [ ] Related pull request is linked.
- [ ] Defect status is updated.
- [ ] Documentation is updated if necessary.
- [ ] Preventive actions are recorded for significant defects.

---

## 23. Related Documentation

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
- [Release Quality Assurance](release-quality-assurance.md)
- [Testing Checklist](testing-checklist.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Frontend Testing Strategy](../frontend/testing-strategy.md)
- [Mobile Testing Strategy](../mobile/testing-strategy.md)
- [Security Testing](../security/security-testing.md)
- [Incident Response](../security/incident-response.md)
- [Release Management](../devops/release-management.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

## 24. Maintenance

Review this document whenever:

- The defect lifecycle changes.
- GitHub issue conventions change.
- New repositories or components are introduced.
- Severity or priority definitions change.
- Release procedures change.
- Production incident processes change.
- Quality metrics are updated.

Consistent defect management helps Pellora improve reliability, maintainability, security, and user experience.