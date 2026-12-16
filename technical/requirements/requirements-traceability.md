# Requirements Traceability

## 1. Purpose

This document defines the requirements traceability approach for Pellora.

Requirements traceability ensures that every approved requirement can be followed throughout the software development lifecycle.

It connects:

- Business objectives.
- Stakeholder needs.
- Product requirements.
- Domain rules.
- Technical architecture.
- API and database design.
- Implementation tasks.
- Test cases.
- Acceptance evidence.
- Release records.

The purpose is to prevent requirements from becoming disconnected from implementation and testing.

## 2. Scope

Traceability applies to:

- Business requirements.
- Functional requirements.
- Non-functional requirements.
- User requirements.
- Security requirements.
- Performance requirements.
- Accessibility requirements.
- Integration requirements.
- Acceptance criteria.
- Technical documentation.
- Development tasks.
- Test cases.
- Defects.
- Releases and deployment records.

## 3. Traceability Principles

### 3.1 Bidirectional Traceability

Requirements should be traceable in both directions.

**Forward traceability:**

A business objective can be followed through requirements, design, implementation, and testing.

**Backward traceability:**

A technical implementation or test can be traced back to the requirement or business objective that justifies it.

This helps identify:

- Requirements without implementation.
- Implementations without approved requirements.
- Requirements without tests.
- Tests without clear requirement coverage.
- Unnecessary or undocumented functionality.

### 3.2 Unique Identification

Every requirement must have a stable unique identifier.

Identifiers should remain unchanged when requirement wording is updated.

If a requirement is removed, its identifier should not be reused for an unrelated requirement.

### 3.3 Explicit Relationships

Related requirements should reference one another.

For example, a booking requirement may depend on:

- Authentication.
- Provider eligibility.
- Service availability.
- Staff assignment.
- Booking location.
- Database integrity.
- Notification behavior.

### 3.4 Change Awareness

Changes to requirements must trigger an impact review.

A requirement change may affect:

- Business rules.
- API contracts.
- Database schema.
- Angular workflows.
- Flutter workflows.
- Integrations.
- Security controls.
- Test cases.
- Existing documentation.

### 3.5 Evidence-Based Verification

A requirement should not be considered verified merely because an implementation task is marked complete.

Verification requires appropriate test results or review evidence.

## 4. Requirement Identifier Standards

Pellora uses category-based identifiers.

| Category | Identifier Prefix | Example |
|---|---|---|
| Business requirements | `BR` | `BR-BOOK-001` |
| Functional requirements | `FR` | `FR-BOOK-001` |
| Non-functional requirements | `NFR` | `NFR-PERF-001` |
| User requirements | `UR` | `UR-CUST-001` |
| Security requirements | `SEC` | `SEC-AUTH-001` |
| Performance requirements | `PERF` | `PERF-API-001` |
| Accessibility requirements | `ACC` | `ACC-WEB-001` |
| Integration requirements | `INT` | `INT-EMAIL-001` |
| Acceptance criteria | `AC` | `AC-BOOK-001` |

Additional prefixes may be introduced when new requirement categories are approved.

### 4.1 Identifier Rules

- Use uppercase letters.
- Use meaningful category abbreviations.
- Use sequential numeric identifiers.
- Avoid embedding changing implementation details.
- Do not reuse retired identifiers.
- Maintain identifiers consistently across documents.

## 5. Traceability Lifecycle

The recommended traceability lifecycle is:

```text
Business Objective
       |
       v
Stakeholder Need
       |
       v
User Requirement
       |
       v
Business / Functional / Quality Requirement
       |
       v
Domain Rule
       |
       v
Architecture and Technical Design
       |
       v
Implementation Task
       |
       v
Test Case
       |
       v
Acceptance Evidence
       |
       v
Release
```

Not every requirement follows exactly the same path.

For example, an infrastructure security requirement may connect directly to technical architecture, implementation, security testing, and release verification.

## 6. Traceability Matrix

A traceability matrix records relationships between requirements and their implementation and verification artifacts.

Recommended fields:

| Field | Description |
|---|---|
| Requirement ID | Unique requirement identifier |
| Requirement Name | Short description |
| Category | Business, functional, security, etc. |
| Priority | Must Have, Should Have, Could Have, Won't Have Now |
| Status | Current implementation status |
| Related Requirements | Dependencies and related requirements |
| Domain Reference | Relevant domain documentation |
| Technical Reference | Architecture, API, database, or component documentation |
| Implementation Reference | Repository, module, issue, or pull request |
| Test Reference | Relevant automated or manual tests |
| Acceptance Status | Verification result |
| Release Reference | Release containing the implementation |
| Owner | Responsible person or team |

The matrix may be maintained as Markdown, a spreadsheet, or a project management artifact.

The final storage format has not been selected.

## 7. Example Traceability Records

The following examples demonstrate the recommended format. They are illustrative relationships, not confirmation that the corresponding features have been implemented.

### 7.1 Booking Creation

| Traceability Layer | Reference |
|---|---|
| Business requirement | `BR-BOOK-001` |
| User requirement | `UR-CUST-004` |
| Functional requirement | `FR-BOOK-001` |
| Domain documentation | `technical/domain/booking-domain.md` |
| Lifecycle rules | `technical/domain/booking-lifecycle.md` |
| Availability design | `technical/backend/booking-and-availability-logic.md` |
| API design | `technical/api/booking-endpoints.md` |
| Database design | `technical/database/booking-data-model.md` |
| Acceptance criterion | `AC-BOOK-001` |
| Testing | Backend API and booking workflow tests |

Expected verification:

- Customer can submit a valid booking.
- Backend validates service and availability.
- Server determines authoritative price and duration.
- Booking is persisted with the correct relationships.
- Duplicate submissions are handled according to the idempotency design.

### 7.2 Booking Concurrency

| Traceability Layer | Reference |
|---|---|
| Functional requirement | `FR-AVAIL-001` |
| Functional requirement | `FR-BOOK-004` |
| Non-functional requirement | Relevant data-integrity requirement |
| Domain documentation | `technical/domain/availability-and-scheduling.md` |
| Database documentation | `technical/database/constraints-and-integrity.md` |
| Backend documentation | `technical/backend/booking-and-availability-logic.md` |
| Acceptance criterion | `AC-BOOK-004` |
| Testing | PostgreSQL concurrency integration tests |

Expected verification:

- Concurrent booking attempts cannot create overlapping active appointments for the same staff member.
- The backend revalidates availability within the transaction.
- Database constraints protect against conflicting intervals.

### 7.3 Push Notifications

| Traceability Layer | Reference |
|---|---|
| Functional requirement | `FR-NOTIF-001` |
| Integration requirement | `INT-PUSH-001` |
| Domain documentation | `technical/domain/notifications-domain.md` |
| Integration documentation | `technical/integrations/push-notifications-integration.md` |
| API documentation | `technical/api/notification-endpoints.md` |
| Mobile documentation | `technical/mobile/notifications.md` |
| Acceptance criterion | `AC-NOTIF-002` |
| Testing | Backend integration and Flutter notification tests |

Expected verification:

- Device tokens are registered securely.
- Push requests are initiated by the backend.
- Invalid tokens are handled.
- Push delivery failures do not invalidate committed bookings.

### 7.4 Accessibility

| Traceability Layer | Reference |
|---|---|
| Non-functional requirement | Relevant accessibility requirement |
| Accessibility requirement | `ACC-WEB-001` |
| Accessibility requirement | `ACC-MOBILE-001` |
| Technical documentation | `technical/frontend/accessibility.md` |
| Mobile documentation | `technical/mobile/accessibility.md` |
| Acceptance criterion | `AC-ACCESS-001` |
| Testing | Keyboard and screen reader testing |

Expected verification:

- Web workflows support keyboard interaction.
- Important controls expose accessible names.
- Mobile screens support platform screen readers.
- Accessibility findings are reviewed before release.

## 8. Repository and Implementation Traceability

Pellora has four repositories:

| Repository | Responsibility |
|---|---|
| `pellora-back` | Django backend and API |
| `pellora-front` | Angular web application |
| `pellora-app` | Flutter mobile application |
| `pellora-docs` | Project documentation |

Implementation references should identify the relevant repository and code location.

Examples:

```text
Requirement: FR-BOOK-001

Repository: pellora-back
Component: Booking API and booking service

Repository: pellora-front
Component: Customer booking workflow

Repository: pellora-app
Component: Mobile booking workflow

Repository: pellora-docs
Documentation: technical/requirements/booking-requirements.md
```

Code locations may change over time. Stable requirement identifiers should be used as the primary reference.

## 9. Test Traceability

Every approved requirement that needs verification should have corresponding test coverage or an explicitly documented alternative verification method.

### 9.1 Test Case Identification

A consistent test identifier format is recommended:

`TC-<CATEGORY>-<NUMBER>`

Examples:

- `TC-AUTH-001`
- `TC-BOOK-001`
- `TC-AVAIL-001`
- `TC-NOTIF-001`
- `TC-SEC-001`

### 9.2 Test Case Mapping

A test case should reference:

- Test case ID.
- Requirement ID.
- Test description.
- Preconditions.
- Test data.
- Execution steps.
- Expected result.
- Actual result.
- Execution status.
- Evidence reference.

### 9.3 Test Coverage Expectations

| Requirement Category | Verification Approach |
|---|---|
| Authentication | Backend and API tests |
| Authorization | Role and ownership tests |
| Booking | Unit, integration, and end-to-end tests |
| Availability | Scheduling and concurrency tests |
| Database integrity | PostgreSQL integration tests |
| Notifications | Integration and delivery handling tests |
| Frontend | Angular component and end-to-end tests |
| Mobile | Flutter widget and integration tests |
| Security | Automated and manual security testing |
| Performance | Load and performance tests |
| Accessibility | Automated and manual accessibility testing |
| Integrations | Mock, sandbox, and failure scenario tests |

## 10. Requirement Dependency Traceability

Some requirements depend on other requirements.

Dependencies should be recorded explicitly.

Example:

| Requirement | Depends On |
|---|---|
| Booking creation | Authentication, service catalog, availability |
| Availability discovery | Provider schedule, staff schedule, service duration |
| Provider booking management | Provider ownership and booking lifecycle |
| Staff appointment access | Staff identity, provider relationship, permissions |
| Push notifications | Notification domain, device registration, FCM |
| Payment processing | Booking association, payment domain, gateway integration |
| Financial reports | Payment records, refund records, financial policies |
| Provider reports | Booking records, service records, staff relationships |

Dependency relationships should be reviewed when requirements change.

## 11. Requirement Status Traceability

Implementation and verification statuses must be tracked clearly.

### 11.1 Implementation Status

Recommended values:

| Status | Meaning |
|---|---|
| Proposed | Requirement has been drafted |
| Under Review | Stakeholders are reviewing it |
| Approved | Requirement is accepted for implementation |
| In Progress | Work has started |
| Implemented | Implementation is complete |
| Verified | Implementation has passed required verification |
| Deferred | Work is postponed |
| Rejected | Requirement is not accepted |

### 11.2 Acceptance Status

Recommended values:

| Status | Meaning |
|---|---|
| Not Tested | Verification has not started |
| Testing | Verification is in progress |
| Passed | Required checks have passed |
| Failed | One or more required checks failed |
| Conditionally Accepted | Approved with documented conditions |
| Accepted | Formal acceptance is complete |

Implementation and acceptance statuses should not be treated as interchangeable.

## 12. Traceability Coverage Metrics

Pellora may use traceability metrics to identify gaps.

Potential metrics include:

### 12.1 Requirement Design Coverage

Percentage of approved requirements with linked technical or domain design references.

### 12.2 Implementation Coverage

Percentage of approved requirements with implementation references.

### 12.3 Test Coverage

Percentage of approved, testable requirements with linked test cases.

### 12.4 Verification Coverage

Percentage of implemented requirements with completed verification evidence.

### 12.5 Release Traceability

Percentage of released changes linked to approved requirements or documented maintenance work.

Metric formulas and reporting rules should be documented before using them for project performance decisions.

A requirement count alone does not measure implementation quality.

## 13. Change Impact Analysis

When a requirement changes, its traceability relationships must be reviewed.

### 13.1 Impact Analysis Process

1. Identify the changed requirement.
2. Review related business and user requirements.
3. Review dependent domain rules.
4. Identify affected architecture and technical documents.
5. Identify affected backend, frontend, and mobile components.
6. Review database and API implications.
7. Identify affected integrations.
8. Identify affected test cases.
9. Review acceptance criteria.
10. Determine release and migration implications.
11. Record approvals and update traceability references.

### 13.2 Example: Booking Duration Change

If Pellora changes how service duration is calculated, impact analysis may include:

- Service catalog requirements.
- Pricing and duration domain rules.
- Availability calculations.
- Booking creation.
- Booking snapshots.
- PostgreSQL conflict constraints.
- Backend API validation.
- Angular booking screens.
- Flutter booking screens.
- Existing test cases.
- Reporting calculations.

This prevents a change in one component from producing inconsistent behavior elsewhere.

## 14. Traceability Maintenance

Traceability records should be maintained throughout development.

Recommended practices:

- Add requirement identifiers to implementation issues.
- Reference requirement IDs in pull requests where appropriate.
- Link tests to requirement IDs.
- Update documentation when requirements change.
- Review traceability during release planning.
- Identify unlinked implementation work.
- Record deferred requirements.
- Preserve historical decisions.

Traceability should be practical and proportionate to project size.

## 15. Traceability Review Checklist

Before closing a requirement, verify:

- [ ] Requirement has a unique identifier.
- [ ] Requirement has an approved description.
- [ ] Priority and status are recorded.
- [ ] Related business requirements are identified.
- [ ] Relevant domain rules are linked.
- [ ] Technical design references are available.
- [ ] Implementation references are recorded.
- [ ] Dependencies are documented.
- [ ] Acceptance criteria are linked.
- [ ] Test cases are identified.
- [ ] Verification evidence is available.
- [ ] Defects are resolved or formally accepted.
- [ ] Release references are recorded where applicable.
- [ ] Documentation is updated.

## 16. Open Traceability Decisions

| Decision | Current Status |
|---|---|
| Traceability matrix storage | Not finalized |
| Issue tracking platform | Not finalized |
| Test management platform | Not finalized |
| Automated requirement-to-test mapping | Future consideration |
| Requirement owner assignment process | Requires agreement |
| Traceability review frequency | Not finalized |
| Evidence retention policy | Not finalized |
| Release traceability format | Not finalized |
| Coverage reporting process | Not finalized |

## 17. Related Documentation

- `technical/requirements/README.md`
- `technical/requirements/requirements-overview.md`
- `technical/requirements/functional-requirements.md`
- `technical/requirements/non-functional-requirements.md`
- `technical/requirements/business-requirements.md`
- `technical/requirements/user-requirements.md`
- `technical/requirements/acceptance-criteria.md`
- `technical/requirements/requirements-change-management.md`
- `technical/domain/README.md`
- `technical/architecture/README.md`
- `technical/testing/README.md`
- `technical/testing/testing-strategy.md`
- `technical/testing/test-organization.md`
- `technical/testing/regression-testing.md`
- `technical/testing/release-quality-assurance.md`

## 18. Final Notes

Requirements traceability provides a reliable connection between Pellora's business goals and delivered software.

Every important requirement should be traceable to its design, implementation, and verification evidence.

The traceability process should remain lightweight enough to maintain consistently while providing sufficient visibility for project reviews, testing, and release decisions.