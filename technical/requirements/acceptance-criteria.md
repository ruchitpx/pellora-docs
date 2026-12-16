# Acceptance Criteria

## 1. Purpose

This document defines the acceptance criteria standards and verification approach for Pellora.

Acceptance criteria describe the conditions that must be satisfied before a requirement, feature, workflow, or release can be considered complete.

They provide a shared understanding between product stakeholders, developers, testers, and reviewers about expected system behavior.

Acceptance criteria help ensure that:

- Requirements are implemented correctly.
- Business rules are respected.
- User workflows behave as expected.
- Security and authorization are verified.
- Integrations behave safely.
- Quality expectations are measurable.
- Releases meet agreed acceptance conditions.

## 2. Scope

Acceptance criteria apply to:

- Business requirements.
- Functional requirements.
- Non-functional requirements.
- Customer workflows.
- Provider workflows.
- Staff workflows.
- Administrative workflows.
- Backend APIs.
- Angular frontend.
- Flutter mobile application.
- Database behavior.
- External integrations.
- Security.
- Accessibility.
- Performance.
- Testing and release readiness.

## 3. Acceptance Criteria Principles

### 3.1 Clear and Unambiguous

Every acceptance criterion must describe one understandable expected result.

Avoid vague statements such as:

- The application should work properly.
- The booking flow should be fast.
- The interface should be user-friendly.
- The API should be secure.

Prefer verifiable statements describing the expected behavior and conditions.

### 3.2 Testable

Acceptance criteria must be verifiable through one or more methods:

- Automated unit tests.
- Integration tests.
- API tests.
- End-to-end tests.
- Manual testing.
- Security testing.
- Performance testing.
- Accessibility testing.
- User acceptance testing.
- Operational verification.

### 3.3 Business-Aligned

Acceptance criteria must reflect approved business rules.

Technical implementation details should not override approved product behavior.

### 3.4 Consistent

Related requirements must use consistent terminology, statuses, permissions, and business rules.

For example, booking requirements must use the same booking lifecycle definitions throughout the platform.

### 3.5 Evidence-Based

Acceptance must be supported by test results, review records, or other appropriate evidence.

A feature should not be marked accepted solely because code has been written.

## 4. Acceptance Criteria Format

Each requirement should have one or more acceptance criteria.

Recommended structure:

```markdown
### Requirement ID: FR-BOOK-001

**Requirement:** Customer can create a booking.

**Priority:** Must Have

**Status:** Proposed

#### Acceptance Criteria

- Given an authenticated customer,
  when the customer submits a valid booking request,
  then the backend validates the selected service and availability.

- Given an unavailable appointment slot,
  when the customer submits a booking request,
  then the backend rejects the request without creating an invalid booking.

- Given a successfully created booking,
  when the customer views booking details,
  then the booking status and appointment information are displayed.

#### Verification

- Backend unit test.
- API integration test.
- Booking workflow end-to-end test.
```

This format may be adapted for different requirement categories.

## 5. Acceptance Criteria Types

### 5.1 Functional Acceptance Criteria

Verify that a feature behaves according to its functional requirements.

Examples:

- Customers can create bookings.
- Providers can manage services.
- Staff can view authorized appointments.
- Administrators can review provider applications.
- Users can view relevant notifications.

### 5.2 Business Rule Acceptance Criteria

Verify that business rules are correctly enforced.

Examples:

- Booking status transitions follow the approved lifecycle.
- Booking prices are calculated by the backend.
- Ineligible staff cannot be assigned to a service.
- Unauthorized users cannot access another provider's data.
- Overlapping active bookings are prevented for the same staff member.

### 5.3 Security Acceptance Criteria

Verify that access and data protection controls work.

Examples:

- Protected APIs require authentication.
- Users cannot access unauthorized resources.
- Provider ownership is checked by the backend.
- Sensitive credentials are not exposed to clients.
- Invalid webhook signatures are rejected where webhook integrations are implemented.

### 5.4 Performance Acceptance Criteria

Verify that performance requirements are met.

Examples:

- Important API requests meet approved response-time targets.
- Availability queries operate within approved limits.
- Large reports do not unnecessarily block booking operations.
- Application startup and navigation meet agreed performance expectations.

Performance targets must be approved and measured rather than assumed.

### 5.5 Accessibility Acceptance Criteria

Verify that users can interact with Pellora using supported accessibility features.

Examples:

- Web workflows support keyboard navigation.
- Form controls expose accessible labels.
- Booking status is not communicated only through color.
- Mobile screens support platform screen readers.
- Text scaling does not make essential controls unusable.

### 5.6 Integration Acceptance Criteria

Verify that external integrations work safely.

Examples:

- Failed email requests are recorded.
- Invalid push tokens are handled appropriately.
- WhatsApp click-to-chat opens the expected destination.
- Storage failures do not create misleading successful upload records.
- Duplicate webhook events do not repeat non-idempotent actions.

## 6. Core Pellora Workflow Acceptance Criteria

The following criteria provide an initial product-level acceptance baseline.

They should be linked to detailed requirement IDs as implementation progresses.

## 7. Authentication and Account Management

### AC-AUTH-001 — Customer Registration

**Priority:** Must Have

Acceptance criteria:

- A user can submit valid registration information.
- Required fields are validated by the backend.
- Duplicate account identifiers are handled according to the approved account policy.
- Invalid input produces understandable errors.
- Account creation does not expose sensitive information.

### AC-AUTH-002 — User Login

**Priority:** Must Have

Acceptance criteria:

- A valid user can authenticate.
- Invalid credentials are rejected.
- Authentication responses follow the approved token or session design.
- Protected endpoints reject unauthenticated requests.
- Authentication errors do not reveal unnecessary account information.

### AC-AUTH-003 — Role-Based Access

**Priority:** Must Have

Acceptance criteria:

- Users can access only permitted functionality.
- Provider resources are restricted to authorized provider accounts.
- Staff access follows the approved staff permission model.
- Administrative operations require appropriate permissions.
- Authorization is enforced by the backend.

## 8. Provider and Service Management

### AC-PROV-001 — Provider Profile Management

**Priority:** Must Have

Acceptance criteria:

- Authorized providers can create or update their profile.
- Required fields are validated.
- Providers cannot modify another provider's profile.
- Profile changes are reflected in permitted customer-facing views.
- Relevant historical booking information remains unchanged.

### AC-SERVICE-001 — Service Creation

**Priority:** Must Have

Acceptance criteria:

- Authorized providers can create services.
- Required service fields are validated.
- Price and duration use approved data formats.
- Service location options follow the approved service rules.
- Invalid service information is rejected.

### AC-SERVICE-002 — Service Updates

**Priority:** Must Have

Acceptance criteria:

- Providers can update services they own.
- Unauthorized updates are rejected.
- Existing bookings preserve their historical service information.
- Inactive services are not offered for new bookings where prohibited.
- Service updates are validated by the backend.

## 9. Staff Management

### AC-STAFF-001 — Staff Creation

**Priority:** Should Have

Acceptance criteria:

- Authorized providers can create staff records.
- Staff records are associated with the correct provider.
- Required fields are validated.
- Staff cannot access another provider's staff records.
- Staff status is represented consistently.

### AC-STAFF-002 — Staff Service Assignment

**Priority:** Should Have

Acceptance criteria:

- Authorized providers can assign eligible services to staff.
- Invalid service assignments are rejected.
- Availability calculations respect staff-service eligibility.
- Existing bookings are not silently invalidated by assignment changes.
- Changes are recorded where auditability is required.

## 10. Availability and Scheduling

### AC-AVAIL-001 — Provider Availability

**Priority:** Must Have

Acceptance criteria:

- Providers can configure approved operating hours.
- Invalid schedule ranges are rejected.
- Schedule changes are validated.
- Provider availability is considered during slot generation.
- Timezone behavior is consistent.

### AC-AVAIL-002 — Staff Availability

**Priority:** Must Have

Acceptance criteria:

- Staff availability follows the approved schedule.
- Unavailable periods are respected.
- Assigned services are considered.
- Existing active bookings are considered.
- Overlapping active bookings are prevented.

### AC-AVAIL-003 — Available Slot Discovery

**Priority:** Must Have

Acceptance criteria:

- Customers can request available appointment slots.
- Results respect service duration.
- Results respect staff eligibility.
- Results respect provider and staff schedules.
- Results account for active bookings.
- The backend revalidates availability during booking creation.

## 11. Booking Workflow

### AC-BOOK-001 — Booking Creation

**Priority:** Must Have

Acceptance criteria:

- An authenticated customer can submit a valid booking request.
- The selected provider and service are validated.
- The selected appointment time is revalidated.
- The backend determines authoritative price and duration.
- The booking is associated with the correct customer and provider.
- A successful booking receives a unique identifier.
- Duplicate submissions are handled according to the idempotency design.

### AC-BOOK-002 — Booking Status

**Priority:** Must Have

Acceptance criteria:

- Booking statuses use the approved values:
  - `requested`
  - `confirmed`
  - `completed`
  - `cancelled`
  - `no_show`
- Invalid status transitions are rejected.
- Status changes are authorized.
- Relevant changes are recorded in booking history.
- Booking status is independent of payment status.

### AC-BOOK-003 — Booking Locations

**Priority:** Must Have

Acceptance criteria:

- Supported booking locations are validated:
  - `at_provider`
  - `at_customer_home`
  - `at_event_venue`
- The selected service supports the requested location.
- Required location information is validated.
- Sensitive address information is protected.
- Booking location details remain historically meaningful.

### AC-BOOK-004 — Booking Concurrency

**Priority:** Must Have

Acceptance criteria:

- Concurrent booking requests cannot create overlapping active bookings for the same staff member.
- Availability is checked within the booking transaction.
- PostgreSQL integrity constraints protect against conflicting active intervals.
- Conflict responses are understandable.
- Failed booking attempts do not leave invalid partial records.

### AC-BOOK-005 — Booking Cancellation

**Priority:** Must Have

Acceptance criteria:

- Only authorized users can cancel eligible bookings.
- Cancellation rules are enforced by the backend.
- Booking history is preserved.
- Cancelled appointments no longer reserve the relevant staff interval.
- Related notifications are initiated according to the approved policy.

Exact cancellation windows, fees, and eligibility policies require business approval.

### AC-BOOK-006 — Booking Rescheduling

**Priority:** Should Have

Acceptance criteria:

- Rescheduling follows the approved booking policy.
- Replacement availability is validated.
- The booking update is transactional.
- The original appointment remains intact if replacement validation fails.
- Relevant history is preserved.
- Notifications are initiated according to the approved policy.

## 12. Notification Workflow

### AC-NOTIF-001 — Booking Notifications

**Priority:** Should Have

Acceptance criteria:

- Relevant booking events can trigger notifications.
- Notifications are associated with the correct recipients.
- Duplicate processing does not unnecessarily create duplicate notifications.
- Notification failures do not invalidate successful bookings.
- Sensitive information is not unnecessarily included in notification payloads.

### AC-NOTIF-002 — Push Notification Registration

**Priority:** Should Have

Acceptance criteria:

- Authenticated mobile users can register device tokens.
- Device ownership is validated.
- Token refresh is supported.
- Invalid tokens can be removed.
- Push notifications follow platform permission settings.

FCM is the planned push notification service.

### AC-NOTIF-003 — WhatsApp Click-to-Chat

**Priority:** Should Have

Acceptance criteria:

- Eligible provider contact details can be retrieved.
- The application opens the appropriate WhatsApp conversation link.
- The user controls whether to send a message.
- Pellora does not claim to track message delivery or reading.
- Unsupported environments have a reasonable fallback.

## 13. Administrative Workflow

### AC-ADMIN-001 — Provider Administration

**Priority:** Should Have

Acceptance criteria:

- Authorized administrators can review provider records.
- Provider status changes require appropriate permissions.
- Provider changes are recorded.
- Unauthorized administrators cannot perform restricted actions.
- Provider suspension does not silently delete historical bookings.

### AC-ADMIN-002 — Booking Administration

**Priority:** Should Have

Acceptance criteria:

- Authorized administrators can review platform bookings.
- Sensitive customer details are restricted.
- Administrative corrections follow approved rules.
- Changes preserve booking history.
- Important administrative actions are auditable.

## 14. Payment Acceptance Criteria

Payment functionality is deferred.

These criteria apply when payment capabilities are approved and implemented.

### AC-PAY-001 — Payment Verification

**Priority:** Could Have  
**Status:** Deferred

Acceptance criteria:

- Payment amounts are determined by the backend.
- Gateway responses are verified.
- Client-side success screens are not accepted as payment proof.
- Duplicate payment processing is prevented.
- Payment attempts are recorded.

### AC-PAY-002 — Refund Processing

**Priority:** Could Have  
**Status:** Deferred

Acceptance criteria:

- Refund requests are authorized.
- Refund amounts are validated.
- Refund records are maintained separately.
- Gateway outcomes are verified.
- Refund failures can be reconciled.

## 15. Security Acceptance Criteria

### AC-SEC-001 — API Authorization

**Priority:** Must Have

Acceptance criteria:

- Protected endpoints enforce authentication.
- Object-level ownership is validated.
- Unauthorized requests are rejected.
- Sensitive responses do not expose unnecessary information.
- Administrative privileges are checked independently.

### AC-SEC-002 — Sensitive Data Protection

**Priority:** Must Have

Acceptance criteria:

- Secrets are not committed to source control.
- Credentials are not exposed to frontend or mobile clients.
- Sensitive logs are redacted.
- Private media requires authorization.
- Production communication uses HTTPS.

### AC-SEC-003 — Input Validation

**Priority:** Must Have

Acceptance criteria:

- API inputs are validated.
- Invalid values are rejected.
- Unexpected fields are handled safely.
- Database operations use safe ORM or parameterized query practices.
- Error responses do not expose internal stack traces.

## 16. Accessibility Acceptance Criteria

### AC-ACCESS-001 — Web Accessibility

**Priority:** Must Have

Acceptance criteria:

- Important workflows support keyboard navigation.
- Interactive controls have accessible names.
- Focus indicators are visible.
- Form errors are associated with relevant fields.
- Text contrast meets applicable accessibility targets.

### AC-ACCESS-002 — Mobile Accessibility

**Priority:** Must Have

Acceptance criteria:

- Important controls expose meaningful semantics.
- Screen reader navigation is tested.
- Text scaling is supported.
- Touch targets are usable.
- Essential functionality does not depend only on gestures.

The proposed accessibility baseline is WCAG 2.2 Level AA for web, subject to validation and applicable legal review.

## 17. Performance Acceptance Criteria

### AC-PERF-001 — API Performance

**Priority:** Should Have

Acceptance criteria:

- Important API endpoints are measured under representative workloads.
- Approved latency targets are met.
- Database query inefficiencies are investigated.
- Large responses are paginated.
- Performance regressions are monitored.

### AC-PERF-002 — Booking Performance

**Priority:** Must Have

Acceptance criteria:

- Booking creation completes within approved performance targets.
- Availability checks are efficient.
- Concurrent booking attempts preserve data integrity.
- External integrations do not unnecessarily block booking completion.
- Booking performance is monitored.

### AC-PERF-003 — Frontend and Mobile Performance

**Priority:** Should Have

Acceptance criteria:

- Initial application loading is measured.
- Important navigation interactions are responsive.
- Unnecessary network requests are minimized.
- Large images and assets are optimized.
- Performance is evaluated on representative devices and networks.

## 18. Integration Acceptance Criteria

### AC-INT-001 — External Service Failure

**Priority:** Must Have

Acceptance criteria:

- External service timeouts are handled.
- Failures are logged appropriately.
- Retry behavior is bounded.
- Core application behavior remains available where possible.
- Operators can identify repeated failures.

### AC-INT-002 — Webhook Validation

**Priority:** Should Have

Acceptance criteria:

- Webhook signatures are verified where supported.
- Invalid requests are rejected.
- Duplicate events are handled safely.
- Event processing is observable.
- Sensitive payloads are protected.

### AC-INT-003 — Storage Operations

**Priority:** Should Have

Acceptance criteria:

- Uploads are validated.
- Unauthorized access is rejected.
- Partial failures are handled.
- Orphaned objects can be identified.
- File operations are observable.

## 19. Test Evidence Requirements

Acceptance must be supported by appropriate evidence.

| Verification Type | Expected Evidence |
|---|---|
| Unit testing | Test results for individual components |
| Integration testing | Evidence of component interactions |
| API testing | Request, response, and authorization test results |
| End-to-end testing | Completed user workflow results |
| Security testing | Security test findings and resolutions |
| Performance testing | Measurements against approved targets |
| Accessibility testing | Automated and manual test results |
| User acceptance testing | Stakeholder review and approval |
| Release verification | Deployment and smoke-test results |

Evidence should be stored in the approved project testing or release records.

## 20. Acceptance Decision Process

A requirement may be considered accepted when:

1. Its scope and expected behavior are approved.
2. Implementation is complete.
3. Relevant acceptance criteria are satisfied.
4. Required tests have passed.
5. Security and privacy requirements are verified.
6. Known defects are reviewed.
7. Required documentation is updated.
8. The designated reviewer approves the result.

A requirement must not be marked accepted when a critical acceptance criterion remains unmet.

### 20.1 Defect Handling

If an acceptance criterion fails:

- Record the defect.
- Link it to the affected requirement.
- Assign severity and priority.
- Identify the responsible team.
- Correct the implementation or revise the requirement through change management.
- Repeat relevant tests.
- Record the final result.

### 20.2 Conditional Acceptance

Conditional acceptance may be used only when:

- The remaining issue is understood.
- Risk is documented.
- An owner is assigned.
- A resolution date or review condition is defined.
- Required stakeholders approve the exception.

Security-critical or data-integrity failures must not be casually waived.

## 21. Requirement Status and Acceptance Status

Requirement implementation status and acceptance status should be tracked separately where useful.

Suggested implementation statuses:

- Proposed.
- Under Review.
- Approved.
- In Progress.
- Implemented.
- Deferred.
- Rejected.

Suggested acceptance statuses:

- Not Tested.
- Testing.
- Passed.
- Failed.
- Conditionally Accepted.
- Accepted.

A requirement marked `Implemented` is not automatically `Accepted`.

## 22. Open Acceptance Decisions

| Decision | Current Status |
|---|---|
| Final acceptance authority | Requires project agreement |
| Required evidence storage location | Not finalized |
| Conditional acceptance policy | Requires approval |
| Performance acceptance targets | Not finalized |
| Accessibility conformance process | Not finalized |
| Supported browser and device matrix | Defined separately |
| Security review requirements by release | Requires approval |
| UAT participant selection | Not finalized |
| Release sign-off responsibilities | Requires agreement |
| Defect severity and priority definitions | Defined separately |

## 23. Related Documentation

- `technical/requirements/README.md`
- `technical/requirements/requirements-overview.md`
- `technical/requirements/functional-requirements.md`
- `technical/requirements/non-functional-requirements.md`
- `technical/requirements/business-requirements.md`
- `technical/requirements/security-requirements.md`
- `technical/requirements/performance-requirements.md`
- `technical/requirements/accessibility-requirements.md`
- `technical/requirements/integration-requirements.md`
- `technical/testing/testing-strategy.md`
- `technical/testing/testing-standards.md`
- `technical/testing/end-to-end-testing.md`
- `technical/testing/user-acceptance-testing.md`
- `technical/testing/release-quality-assurance.md`
- `technical/security/security-checklist.md`

## 24. Final Notes

Acceptance criteria provide the measurable connection between requirements and implementation quality.

Pellora should maintain traceable acceptance evidence for important functionality, particularly authentication, authorization, availability, booking creation, booking lifecycle, and data integrity.

Acceptance must be based on verified behavior rather than implementation completion alone.