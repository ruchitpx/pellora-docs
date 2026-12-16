# Pellora Staff Requirements

## 1. Purpose

This document defines the functional requirements for staff members associated with service providers on Pellora.

Staff members are individuals who deliver services on behalf of a provider. Their schedules, service assignments, availability, and appointment responsibilities contribute to the provider's booking operations.

Staff requirements cover:

- Staff profile management.
- Staff account access, where supported.
- Service assignments.
- Working schedules.
- Unavailable periods.
- Appointment visibility.
- Booking status operations.
- Customer information access.
- Notifications.
- Privacy and security.

The requirements describe expected staff-facing behavior without prescribing implementation details.

## 2. Scope

### 2.1 In Scope

Staff capabilities may include:

- Viewing their staff profile.
- Viewing assigned services.
- Viewing working schedules.
- Reviewing assigned appointments.
- Viewing relevant appointment details.
- Managing permitted booking statuses.
- Reviewing unavailable periods.
- Receiving appointment notifications.
- Managing permitted personal information.

### 2.2 Deferred or Conditional Scope

The following capabilities depend on product and account-model decisions:

- Independent staff login.
- Staff mobile application access.
- Staff self-service schedule management.
- Staff leave requests and approvals.
- Staff performance reporting.
- Staff attendance tracking.
- Staff commission or compensation management.
- Direct customer messaging.
- Staff-specific analytics.

## 3. Staff Role and Relationship

A staff member belongs to a provider and may be assigned to one or more services offered by that provider.

Staff responsibilities may include delivering appointments, reviewing schedules, and performing authorized booking operations.

The staff account model is not finalized.

Possible models include:

1. Staff records managed entirely by provider owners.
2. Staff members with individual login accounts.
3. Staff members with restricted access to provider-managed functionality.

The final model must define how staff profiles relate to user accounts and provider records.

Regardless of the model, staff must not gain access to provider or customer information beyond their authorized responsibilities.

## 4. Requirement Identification

Staff requirements use the following identifier format:

`FR-STAFF-<NUMBER>`

Example:

`FR-STAFF-001` — View staff profile.

### Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Required for the agreed release |
| Should Have | Important capability |
| Could Have | Optional enhancement |
| Won't Have Now | Deferred from current scope |

Requirements are proposed until reviewed and approved.

## 5. Staff Profile Management

### FR-STAFF-001 — View Staff Profile

**Priority:** Must Have

The system shall allow authorized users to view staff profile information.

Acceptance criteria:

- The staff record belongs to the correct provider.
- Only permitted profile information is displayed.
- Staff cannot view unrelated staff records without authorization.

### FR-STAFF-002 — Update Staff Profile

**Priority:** Should Have

The system should allow authorized users to update permitted staff information.

Acceptance criteria:

- Provider ownership or staff authorization is verified.
- Editable fields are validated.
- Restricted fields cannot be modified without permission.
- Changes are saved consistently.

### FR-STAFF-003 — View Staff Status

**Priority:** Must Have

The system shall display the current staff status.

Potential statuses include:

- Active.
- Inactive.
- Suspended.
- Archived.

These are proposed staff statuses and are separate from booking statuses.

### FR-STAFF-004 — Staff Activation

**Priority:** Must Have

The system shall enforce staff eligibility before allowing new appointment assignments.

Acceptance criteria:

- Active staff can be considered for eligible assignments.
- Inactive or suspended staff cannot receive new assignments.
- Existing booking records remain preserved.
- Status changes are authorized and auditable.

## 6. Staff Authentication and Access

### FR-STAFF-005 — Staff Login

**Priority:** Pending Decision

The system may allow staff members to authenticate using individual accounts.

Acceptance criteria, if enabled:

- Staff credentials are validated.
- Authentication is associated with the correct staff identity.
- Access is limited to permitted staff functionality.
- Authentication failures do not expose sensitive information.

The independent staff login model has not been approved.

### FR-STAFF-006 — Staff Logout

**Priority:** Conditional

If staff authentication is enabled, the system shall allow staff members to end their sessions.

### FR-STAFF-007 — Staff Access Restrictions

**Priority:** Must Have

The system shall enforce staff-specific access restrictions.

Acceptance criteria:

- Staff cannot manage unrelated providers.
- Staff cannot access unrelated customer bookings.
- Staff cannot modify provider-owned services without permission.
- Staff cannot modify other staff records without permission.
- Administrative operations require separate authorization.

### FR-STAFF-008 — Provider-Controlled Staff Permissions

**Priority:** Should Have

The system should support provider-controlled staff permissions where delegated access is introduced.

Potential permissions include:

- View assigned appointments.
- View assigned schedules.
- Update permitted appointment statuses.
- View relevant customer contact information.
- Manage personal availability.

The exact permission matrix requires approval.

## 7. Service Assignments

### FR-STAFF-009 — View Assigned Services

**Priority:** Must Have

The system shall allow authorized staff members or providers to view services assigned to a staff member.

Acceptance criteria:

- Services belong to the staff member's provider.
- Inactive services are identified.
- Only valid assignments are returned.

### FR-STAFF-010 — Service Eligibility

**Priority:** Must Have

The system shall ensure staff members are only considered for services to which they are eligible.

Acceptance criteria:

- Staff-provider association is valid.
- Service-provider association is valid.
- Staff assignment exists where required.
- Inactive staff or services are excluded from new assignments.

### FR-STAFF-011 — View Service Information

**Priority:** Must Have

The system shall allow staff to view relevant information about assigned services.

Information may include:

- Service name.
- Description.
- Duration.
- Operational instructions.
- Relevant appointment requirements.

Pricing and other business-sensitive information should only be exposed when required for staff responsibilities.

## 8. Staff Schedule Management

### FR-STAFF-012 — View Working Schedule

**Priority:** Must Have

The system shall allow authorized staff members to view their working schedule.

Acceptance criteria:

- Working days and hours are displayed.
- Schedule information reflects provider configuration.
- Timezone conversion is correct.
- Schedule changes are reflected appropriately.

### FR-STAFF-013 — View Unavailable Periods

**Priority:** Must Have

The system shall allow authorized staff members to view their unavailable periods.

Examples include:

- Approved leave.
- Breaks.
- Personal unavailability.
- Temporary schedule restrictions.

### FR-STAFF-014 — Request Unavailable Period

**Priority:** Could Have

The system may allow staff members to request unavailable periods.

Acceptance criteria:

- Requested dates and times are validated.
- The request is associated with the correct staff member.
- The provider can review the request.
- A request does not automatically become approved unless policy permits it.

### FR-STAFF-015 — Manage Personal Availability

**Priority:** Pending Decision

The system may allow staff members to manage their own availability.

If enabled:

- Only permitted schedule fields can be changed.
- Provider operating restrictions are respected.
- Existing bookings are protected.
- Changes requiring approval follow the provider's policy.

### FR-STAFF-016 — Prevent Schedule Conflicts

**Priority:** Must Have

The system shall prevent staff schedules from creating conflicting active appointments.

Acceptance criteria:

- Working schedules are considered.
- Unavailable periods are considered.
- Existing active appointments are considered.
- Concurrent booking attempts cannot create overlapping active bookings for the same staff member.

## 9. Appointment Management

### FR-STAFF-017 — View Assigned Appointments

**Priority:** Must Have

The system shall allow authorized staff members to view appointments assigned to them.

Acceptance criteria:

- Only permitted appointments are returned.
- Appointment dates and times are displayed.
- Booking status is visible.
- Relevant service information is available.
- Results are ordered meaningfully.

### FR-STAFF-018 — View Appointment Details

**Priority:** Must Have

The system shall allow authorized staff members to retrieve details of their assigned appointments.

Details may include:

- Booking reference.
- Service name.
- Appointment date.
- Appointment time.
- Appointment duration.
- Appointment location.
- Relevant customer information.
- Operational instructions.

Customer information must be limited to what staff need to deliver the service.

### FR-STAFF-019 — View Daily Schedule

**Priority:** Must Have

The system shall allow staff members to review their appointments for a selected day.

Acceptance criteria:

- Appointments are ordered by appointment time.
- Relevant booking statuses are displayed.
- Unavailable periods can be distinguished from appointments.
- Timezone handling is consistent.

### FR-STAFF-020 — View Upcoming Appointments

**Priority:** Must Have

The system shall allow staff members to view upcoming assigned appointments.

### FR-STAFF-021 — View Appointment History

**Priority:** Should Have

The system should allow authorized staff members to review relevant historical appointments.

Historical visibility should follow provider permissions and data-retention policies.

### FR-STAFF-022 — Filter Appointments

**Priority:** Could Have

The system may allow staff members to filter assigned appointments.

Potential filters include:

- Appointment date.
- Booking status.
- Service.
- Appointment location.

Filters must not expand staff access beyond their authorization.

## 10. Booking Status Operations

### FR-STAFF-023 — View Booking Status

**Priority:** Must Have

The system shall display the current status of each appointment.

Defined booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

### FR-STAFF-024 — Confirm Appointment

**Priority:** Pending Decision

The system may allow authorized staff members to confirm assigned bookings.

If enabled:

- Staff authorization is verified.
- The current booking status permits confirmation.
- Provider policies are respected.
- The transition is recorded.
- Relevant notifications are triggered where configured.

### FR-STAFF-025 — Mark Appointment as Completed

**Priority:** Should Have

The system should allow authorized staff members to mark eligible appointments as completed if provider policy grants this permission.

Acceptance criteria:

- Staff assignment is verified.
- Booking status permits completion.
- The action is recorded.
- The booking history is preserved.

### FR-STAFF-026 — Mark Appointment as No-Show

**Priority:** Could Have

The system may allow authorized staff members to mark an appointment as no-show.

Acceptance criteria:

- The booking is eligible for the transition.
- Staff authorization is verified.
- The operation is auditable.
- Applicable no-show policy is enforced.

### FR-STAFF-027 — Cancel Appointment

**Priority:** Pending Decision

The system may allow staff members to cancel eligible appointments if provider policy grants this permission.

Acceptance criteria, if enabled:

- Staff authorization is verified.
- The booking belongs to the relevant provider.
- The booking status permits cancellation.
- Cancellation policy is applied.
- Relevant participants are notified where configured.

### FR-STAFF-028 — Request Booking Changes

**Priority:** Could Have

The system may allow staff members to request appointment changes.

Acceptance criteria:

- Requests are associated with the correct booking.
- Staff cannot bypass provider approval requirements.
- Existing appointment information remains valid until an approved change is completed.

## 11. Appointment Location Information

### FR-STAFF-029 — View Appointment Location

**Priority:** Must Have

The system shall display the appointment location for authorized staff members.

Defined location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### FR-STAFF-030 — View Required Address Details

**Priority:** Must Have

The system shall provide relevant address information when staff must travel to deliver a service.

Acceptance criteria:

- Address access is limited to assigned appointments.
- Required location details are available to authorized staff.
- Sensitive location information is not exposed to unrelated staff.
- Historical booking addresses remain associated with the correct appointment.

### FR-STAFF-031 — View Location Instructions

**Priority:** Should Have

The system should allow staff members to view relevant appointment location instructions.

Examples:

- Venue information.
- Entry instructions.
- Customer-provided notes.
- Relevant service delivery instructions.

### FR-STAFF-032 — Open External Navigation

**Priority:** Could Have

The system may allow staff members to open an external navigation application using authorized appointment location information.

Acceptance criteria:

- The destination belongs to an assigned appointment.
- The customer address is not exposed to unauthorized parties.
- Location data is passed only when necessary.

## 12. Customer Information and Communication

### FR-STAFF-033 — View Relevant Customer Information

**Priority:** Must Have

The system shall allow authorized staff members to view customer information required to deliver assigned services.

Potential information:

- Customer name.
- Relevant contact information.
- Appointment instructions.
- Service-related notes.

### FR-STAFF-034 — Contact Customer

**Priority:** Could Have

The system may support approved communication between staff and customers.

Communication must follow platform privacy and contact policies.

### FR-STAFF-035 — Protect Customer Information

**Priority:** Must Have

Staff members shall not access customer information unrelated to their assigned responsibilities.

### FR-STAFF-036 — View Service Instructions

**Priority:** Should Have

The system should allow staff to review relevant service instructions associated with an appointment.

## 13. Staff Notifications

### FR-STAFF-037 — Receive Appointment Notifications

**Priority:** Must Have

The system shall support relevant notifications for staff appointment events.

Potential events:

- New appointment assignment.
- Appointment confirmation.
- Appointment cancellation.
- Appointment rescheduling.
- Appointment reminder.
- Assignment change.

### FR-STAFF-038 — View In-App Notifications

**Priority:** Should Have

The system should allow authorized staff members to view relevant in-app notifications.

### FR-STAFF-039 — Receive Push Notifications

**Priority:** Could Have

The system may support push notifications for staff through the Flutter application if staff mobile access is included in the approved scope.

### FR-STAFF-040 — Manage Notification Preferences

**Priority:** Could Have

The system may allow staff members to manage supported notification preferences.

Mandatory operational notifications should follow approved platform policy.

## 14. Staff Dashboard

### FR-STAFF-041 — View Staff Dashboard

**Priority:** Could Have

The system may provide a staff dashboard summarizing relevant work information.

Potential information:

- Today's appointments.
- Upcoming appointments.
- Assigned services.
- Working hours.
- Unavailable periods.
- Pending appointment actions.

### FR-STAFF-042 — View Appointment Summary

**Priority:** Could Have

The system may display a summary of staff appointment activity.

Potential indicators:

- Total assigned appointments.
- Completed appointments.
- Cancelled appointments.
- No-show appointments.

These indicators should not be interpreted as staff performance ratings without an approved measurement policy.

## 15. Staff Privacy and Security

### FR-STAFF-043 — Protect Staff Account Access

**Priority:** Must Have

Staff-specific functionality shall require appropriate authentication when independent staff accounts are supported.

### FR-STAFF-044 — Enforce Staff Ownership

**Priority:** Must Have

The backend shall verify staff-provider relationships before granting access to staff resources.

### FR-STAFF-045 — Enforce Appointment Authorization

**Priority:** Must Have

Staff members shall only access or modify appointments permitted by their provider assignment and permissions.

### FR-STAFF-046 — Protect Staff Personal Information

**Priority:** Must Have

Staff personal information shall only be accessible to authorized users.

### FR-STAFF-047 — Audit Staff Actions

**Priority:** Must Have

Important staff actions shall be traceable.

Potential audit events:

- Appointment status changes.
- Schedule changes.
- Unavailable-period requests.
- Staff activation or deactivation.
- Changes to service assignments.

## 16. Staff Experience and Accessibility

### FR-STAFF-048 — Staff Navigation

**Priority:** Should Have

If staff-facing access is introduced, the interface should provide clear navigation to schedules and assigned appointments.

### FR-STAFF-049 — Clear Appointment Information

**Priority:** Must Have

Appointment information shall be presented in an understandable format.

### FR-STAFF-050 — Validation Feedback

**Priority:** Must Have

The system shall communicate invalid operations and missing information clearly.

### FR-STAFF-051 — Schedule Loading Feedback

**Priority:** Should Have

The system should indicate when schedules and appointment information are loading.

### FR-STAFF-052 — Accessible Staff Interface

**Priority:** Should Have

Staff-facing interfaces should support accessible navigation, readable content, and appropriate form controls.

## 17. Staff Requirement Dependencies

| Dependency | Affected requirements |
|---|---|
| Staff account model | FR-STAFF-001 to FR-STAFF-008 |
| Provider ownership | FR-STAFF-001 to FR-STAFF-011 |
| Service assignment model | FR-STAFF-009 to FR-STAFF-011 |
| Availability model | FR-STAFF-012 to FR-STAFF-016 |
| Booking assignment model | FR-STAFF-017 to FR-STAFF-028 |
| Location and address policies | FR-STAFF-029 to FR-STAFF-032 |
| Customer privacy policy | FR-STAFF-033 to FR-STAFF-036 |
| Notification integrations | FR-STAFF-037 to FR-STAFF-040 |
| Staff dashboard scope | FR-STAFF-041 to FR-STAFF-042 |
| Authentication and authorization | FR-STAFF-043 to FR-STAFF-047 |

## 18. Staff Requirement Verification

Staff requirements should be verified through:

- Backend unit tests.
- API authentication and authorization tests.
- Provider ownership tests.
- Staff assignment tests.
- Scheduling and availability tests.
- Booking lifecycle tests.
- Angular workflow tests where staff web access is supported.
- Flutter widget and integration tests where staff mobile access is supported.
- Security and privacy tests.
- Staff user acceptance testing.

Important scenarios include:

1. Viewing the correct staff profile.
2. Preventing unauthorized staff profile access.
3. Viewing assigned services.
4. Rejecting ineligible service assignments.
5. Viewing working schedules.
6. Recording unavailable periods.
7. Viewing assigned appointments.
8. Preventing access to unrelated bookings.
9. Completing an authorized appointment.
10. Rejecting invalid booking status transitions.
11. Viewing appointment location information.
12. Preserving booking history after staff deactivation.

## 19. Open Decisions

The following decisions must be resolved before finalizing the staff experience.

| Decision | Consideration |
|---|---|
| Staff login | Independent login or provider-managed records |
| Staff account creation | Provider invitation or administrator creation |
| Staff permissions | Which booking operations staff can perform |
| Staff mobile access | Whether staff use the Flutter application |
| Schedule management | Provider-only or staff self-service |
| Leave management | Direct updates or approval workflow |
| Staff assignment | Manual assignment or automatic assignment |
| Appointment visibility | Assigned appointments only or broader provider calendar |
| Customer contact | Which customer details staff can access |
| Notifications | In-app, push, email, or other supported channels |
| Staff reporting | Whether performance and activity reporting is needed |

## 20. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/business-requirements.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/booking-requirements.md`
- `technical/requirements/availability-requirements.md`
- `technical/domain/staff-management.md`
- `technical/domain/provider-domain.md`
- `technical/domain/availability-and-scheduling.md`
- `technical/domain/booking-domain.md`
- `technical/domain/booking-lifecycle.md`
- `technical/api/staff-endpoints.md`
- `technical/api/availability-endpoints.md`
- `technical/api/booking-endpoints.md`
- `technical/security/authentication-and-authorization.md`
- `technical/testing/`

## 21. Maintenance

Staff requirements should be reviewed when:

- The staff account model is finalized.
- Staff permissions change.
- Provider staff-management workflows change.
- Scheduling rules are updated.
- Staff appointment responsibilities expand.
- Staff mobile access is introduced.
- Customer information access policies change.

Approved changes should be reflected in domain documentation, API specifications, application workflows, and acceptance tests.

## 22. Baseline Principle

Staff requirements must define the responsibilities and access boundaries of staff members within a provider's business.

Every approved staff requirement should have:

1. A clear staff responsibility.
2. A defined provider relationship.
3. Explicit authorization rules.
4. Expected system behavior.
5. Testable acceptance criteria.

Staff functionality must not be assumed to include independent login, mobile access, or unrestricted booking management until those capabilities are explicitly approved.