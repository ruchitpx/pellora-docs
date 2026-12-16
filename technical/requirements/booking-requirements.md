# Pellora Booking Requirements

## 1. Purpose

This document defines the functional requirements for booking management in Pellora.

The booking system enables customers to schedule beauty, grooming, and wellness services with providers.

It coordinates customers, providers, staff, services, availability, appointment locations, and notifications while maintaining reliable booking records.

The requirements cover:

- Booking creation.
- Appointment selection.
- Booking validation.
- Booking confirmation.
- Booking status management.
- Booking details and history.
- Booking cancellation.
- Booking rescheduling.
- Staff assignment.
- Appointment locations.
- Booking notifications.
- Booking concurrency and data integrity.
- Booking permissions and security.

## 2. Scope

### 2.1 In Scope

The booking system shall support:

- Customer appointment requests.
- Service selection.
- Provider selection.
- Staff selection where applicable.
- Appointment date and time selection.
- Appointment location selection.
- Server-side price and duration calculation.
- Availability validation.
- Booking status management.
- Provider booking management.
- Authorized staff booking operations.
- Customer booking history.
- Booking cancellation.
- Booking rescheduling.
- Booking notifications.
- Booking audit history.
- Concurrent booking protection.

### 2.2 Deferred or Conditional Scope

The following capabilities may be introduced later:

- Online payment collection.
- Deposits and advance payments.
- Automatic staff assignment.
- Waitlists.
- Recurring appointments.
- Group bookings.
- Multi-service appointments.
- Appointment packages.
- Customer subscriptions.
- Provider commissions and settlements.
- Advanced calendar synchronization.

These capabilities require separate business and technical approval.

## 3. Booking Domain Concepts

### 3.1 Booking

A booking represents an appointment between a customer and a service provider for a selected service.

It may include:

- Customer.
- Provider.
- Service.
- Staff member, where applicable.
- Appointment start time.
- Appointment end time.
- Price snapshot.
- Duration snapshot.
- Appointment location.
- Booking status.
- Booking history.

### 3.2 Customer

The customer is the person requesting the appointment.

A customer may create bookings for eligible services offered through Pellora.

### 3.3 Provider

The provider is the business or professional responsible for delivering the selected service.

Providers manage incoming bookings and perform authorized booking operations.

### 3.4 Staff Member

A staff member is an individual associated with a provider who may deliver an assigned service.

Staff access and booking permissions depend on the approved staff account and authorization model.

### 3.5 Appointment Location

A booking must identify where the service will be delivered.

Defined location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### 3.6 Booking Status

The defined booking statuses are:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

These statuses describe booking lifecycle state, not payment or notification delivery state.

## 4. Requirement Identification

Booking requirements use the following identifier format:

`FR-BOOK-<NUMBER>`

Example:

`FR-BOOK-001` — Create a booking.

### Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Required for the agreed release |
| Should Have | Important capability |
| Could Have | Optional enhancement |
| Won't Have Now | Deferred from current scope |

Requirements are proposed until reviewed and approved.

## 5. Booking Discovery and Selection

### FR-BOOK-001 — Select Service

**Priority:** Must Have

The system shall allow customers to select an eligible service before creating a booking.

Acceptance criteria:

- Service exists.
- Service is active and bookable.
- Provider is eligible.
- Service supports the selected booking conditions.
- Service price and duration are retrieved from authoritative backend data.

### FR-BOOK-002 — Select Provider

**Priority:** Must Have

The system shall allow customers to select a provider offering the selected service.

Acceptance criteria:

- Provider is eligible for customer discovery.
- Provider offers the selected service.
- Provider is not suspended or otherwise restricted from new bookings.
- Provider-service relationship is validated by the backend.

### FR-BOOK-003 — Select Staff Member

**Priority:** Should Have

The system should allow customers to select an eligible staff member when staff selection is supported.

Acceptance criteria:

- Staff belongs to the selected provider.
- Staff is eligible to deliver the selected service.
- Staff is active.
- Staff is available for the selected appointment interval.

The product must define whether staff selection is customer-controlled, provider-controlled, or automatic.

### FR-BOOK-004 — Select Appointment Date

**Priority:** Must Have

The system shall allow customers to select an eligible appointment date.

Acceptance criteria:

- Past dates are rejected.
- Date is within the permitted booking horizon.
- Provider and staff schedules are considered.
- Available dates are presented clearly.

### FR-BOOK-005 — Select Appointment Time

**Priority:** Must Have

The system shall allow customers to select an available appointment time.

Acceptance criteria:

- Selected time is part of the available slot response or is otherwise validated.
- Service duration is considered.
- Staff schedule is considered where applicable.
- Existing active bookings are considered.
- The backend revalidates the time during booking creation.

### FR-BOOK-006 — Select Appointment Location

**Priority:** Must Have

The system shall allow customers to select an eligible appointment location.

Supported values:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Acceptance criteria:

- Selected location is supported by the service.
- Provider supports the location.
- Staff eligibility is considered where applicable.
- Required location information is validated.

### FR-BOOK-007 — Review Booking Information

**Priority:** Must Have

The system shall allow customers to review relevant appointment details before submission.

The review should include:

- Provider.
- Service.
- Staff member, where selected.
- Appointment date.
- Appointment time.
- Expected duration.
- Price.
- Currency.
- Appointment location.
- Applicable terms or policies.

## 6. Booking Creation

### FR-BOOK-008 — Create Booking

**Priority:** Must Have

The system shall allow an authenticated customer to create a booking for an eligible service.

Acceptance criteria:

- Customer identity is authenticated.
- Service and provider are valid.
- Appointment location is valid.
- Appointment time is valid.
- Availability is revalidated.
- Price and duration are determined by the backend.
- Booking is persisted successfully.
- Initial status is `requested`, unless an approved policy defines another initial state.

### FR-BOOK-009 — Generate Booking Identifier

**Priority:** Must Have

Every booking shall receive a unique identifier.

Acceptance criteria:

- Identifier is generated reliably.
- Duplicate identifiers are prevented.
- Identifier is stable throughout the booking lifecycle.
- Unauthorized users cannot use an identifier to bypass access control.

### FR-BOOK-010 — Record Booking Creation Time

**Priority:** Must Have

The system shall record when a booking is created.

Acceptance criteria:

- Creation timestamp is generated by the backend.
- Timestamp is timezone-aware.
- Timestamp is stored consistently in UTC.

### FR-BOOK-011 — Prevent Duplicate Booking Submission

**Priority:** Must Have

The system shall protect against accidental duplicate booking creation.

Acceptance criteria:

- Clients may use an idempotency key for supported booking creation requests.
- The backend recognizes repeated submissions using the same key and applicable request identity.
- A repeated request does not create another booking.
- Reuse of a key with conflicting request data is handled safely.

### FR-BOOK-012 — Validate Customer Eligibility

**Priority:** Must Have

The backend shall validate that the customer is permitted to create a booking.

Potential restrictions include:

- Account status.
- Required verification.
- Booking restrictions.
- Applicable provider or platform policies.

Exact eligibility policies require approval.

### FR-BOOK-013 — Validate Booking Data

**Priority:** Must Have

The backend shall validate all booking fields before persistence.

Invalid or unauthorized data must be rejected with understandable errors.

### FR-BOOK-014 — Preserve Booking Details

**Priority:** Must Have

The system shall preserve the relevant service and appointment information associated with the booking.

The booking should retain appropriate snapshots of:

- Service name.
- Service price.
- Currency.
- Service duration.
- Provider identity.
- Staff assignment, where applicable.
- Appointment location.
- Relevant customer and provider display information where required.

### FR-BOOK-015 — Return Booking Creation Result

**Priority:** Must Have

The system shall return the created booking information after successful creation.

The response shall include enough information for the customer interface to display the booking result.

## 7. Booking Status Management

### FR-BOOK-016 — Initial Booking Status

**Priority:** Must Have

A newly created booking shall receive an approved initial status.

The proposed default initial status is `requested`.

### FR-BOOK-017 — Confirm Booking

**Priority:** Must Have

The system shall allow an authorized provider to confirm an eligible requested booking.

Acceptance criteria:

- Booking belongs to the provider.
- Current status permits confirmation.
- Provider authorization is verified.
- Booking remains valid.
- Confirmation is recorded in booking history.

### FR-BOOK-018 — Complete Booking

**Priority:** Must Have

The system shall allow an authorized provider or permitted staff member to mark an eligible booking as completed.

Acceptance criteria:

- Current status is `confirmed`.
- User has permission to complete the booking.
- Completion timestamp is recorded.
- Booking history is updated.

### FR-BOOK-019 — Mark Booking as No-Show

**Priority:** Should Have

The system should allow an authorized user to mark an eligible booking as `no_show`.

Acceptance criteria:

- Booking is in a status that permits the transition.
- Authorization is verified.
- No-show timestamp and relevant history are recorded.
- Applicable no-show policy is respected.

### FR-BOOK-020 — Cancel Booking

**Priority:** Must Have

The system shall allow authorized users to cancel eligible bookings.

Acceptance criteria:

- Current status permits cancellation.
- User has permission.
- Cancellation reason is recorded where required.
- Booking status changes to `cancelled`.
- Relevant availability is released.
- Booking history is preserved.

### FR-BOOK-021 — Enforce Valid Status Transitions

**Priority:** Must Have

The backend shall enforce approved booking status transitions.

Proposed ordinary lifecycle:

| Current status | Allowed next status |
|---|---|
| New | `requested` |
| `requested` | `confirmed`, `cancelled` |
| `confirmed` | `completed`, `cancelled`, `no_show` |
| `completed` | No ordinary transition |
| `cancelled` | No ordinary transition |
| `no_show` | No ordinary transition |

Administrative corrections, if needed, must use a controlled and auditable process.

### FR-BOOK-022 — Record Status History

**Priority:** Must Have

The system shall maintain a history of important booking status changes.

History should identify:

- Previous status.
- New status.
- Change timestamp.
- Acting user or system process.
- Reason where applicable.

### FR-BOOK-023 — Separate Booking and Payment Status

**Priority:** Must Have

The system shall maintain booking status independently from payment and refund status.

A cancelled booking may have a refund pending, for example.

Payment state must not be inferred solely from booking status.

## 8. Customer Booking Management

### FR-BOOK-024 — View Customer Bookings

**Priority:** Must Have

The system shall allow customers to view their own bookings.

Acceptance criteria:

- Customer authentication is required.
- Only the customer's bookings are returned.
- Booking details are presented clearly.
- Results can be filtered or paginated.

### FR-BOOK-025 — View Booking Details

**Priority:** Must Have

The system shall allow customers to retrieve details of their own bookings.

### FR-BOOK-026 — View Upcoming Bookings

**Priority:** Must Have

The system shall allow customers to identify upcoming appointments.

### FR-BOOK-027 — View Past Bookings

**Priority:** Must Have

The system shall allow customers to view completed, cancelled, and other historical bookings they are authorized to access.

### FR-BOOK-028 — View Booking Status

**Priority:** Must Have

The system shall display the current booking status using understandable labels.

### FR-BOOK-029 — View Booking History

**Priority:** Should Have

The system should display relevant booking status and appointment changes.

## 9. Provider Booking Management

### FR-BOOK-030 — View Provider Bookings

**Priority:** Must Have

The system shall allow providers to view bookings associated with their business.

Acceptance criteria:

- Provider ownership is verified.
- Unrelated provider bookings are excluded.
- Booking records can be filtered.
- Results are paginated where necessary.

### FR-BOOK-031 — View Incoming Booking Requests

**Priority:** Must Have

The system shall allow providers to view incoming bookings requiring action.

### FR-BOOK-032 — View Provider Booking Details

**Priority:** Must Have

The system shall allow authorized providers to view relevant booking information.

### FR-BOOK-033 — Confirm or Reject Requests

**Priority:** Must Have

The system shall support provider handling of booking requests.

Confirmation is defined through the `confirmed` status.

A separate rejection state is not currently defined. If rejection is required, its relationship with `cancelled` and cancellation reasons must be approved.

### FR-BOOK-034 — Manage Provider Appointments

**Priority:** Must Have

The system shall allow authorized providers to manage eligible appointments.

Supported operations may include:

- Confirmation.
- Cancellation.
- Completion.
- No-show recording.
- Rescheduling.

### FR-BOOK-035 — View Booking Calendar

**Priority:** Should Have

The system should provide providers with a calendar-oriented view of their appointments.

### FR-BOOK-036 — Filter Provider Bookings

**Priority:** Should Have

The system should allow providers to filter bookings by:

- Appointment date.
- Booking status.
- Service.
- Staff member.
- Appointment location.

## 10. Staff Booking Management

### FR-BOOK-037 — View Assigned Bookings

**Priority:** Should Have

The system should allow authorized staff members to view appointments assigned to them.

### FR-BOOK-038 — View Relevant Booking Details

**Priority:** Should Have

Staff members should only access booking information necessary to perform their responsibilities.

### FR-BOOK-039 — Update Booking Status as Staff

**Priority:** Pending Decision

The system may allow staff to update booking status where the approved permission model permits it.

Potential operations:

- Confirm.
- Complete.
- Cancel.
- Mark no-show.

The exact staff permissions and account model are not finalized.

### FR-BOOK-040 — Prevent Unauthorized Staff Access

**Priority:** Must Have

Staff members shall not access bookings belonging to unrelated providers or unassigned appointments unless explicitly authorized.

## 11. Booking Location Requirements

### FR-BOOK-041 — Record Appointment Location Type

**Priority:** Must Have

Every booking shall record its appointment location type.

Supported values:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### FR-BOOK-042 — Record Provider Location Details

**Priority:** Must Have

For provider-location appointments, the booking shall preserve the relevant provider location information.

### FR-BOOK-043 — Record Customer Home Address

**Priority:** Should Have

For customer-home appointments, the system should capture the required service address.

Acceptance criteria:

- Address is validated.
- Address is accessible only to authorized users.
- Relevant address information is preserved with the booking.
- Address changes do not silently rewrite historical booking information.

### FR-BOOK-044 — Record Event Venue Details

**Priority:** Should Have

For event-venue appointments, the system should capture the relevant venue information.

### FR-BOOK-045 — Validate Location Eligibility

**Priority:** Must Have

The backend shall validate the provider, service, and staff eligibility for the selected location.

## 12. Cancellation Requirements

### FR-BOOK-046 — Customer Cancellation

**Priority:** Must Have

The system shall allow customers to cancel eligible bookings belonging to them.

Acceptance criteria:

- Customer owns the booking.
- Booking status permits cancellation.
- Applicable cancellation policy is evaluated.
- Cancellation is recorded.
- Relevant availability is released.

### FR-BOOK-047 — Provider Cancellation

**Priority:** Must Have

The system shall allow authorized providers to cancel eligible bookings belonging to their business.

### FR-BOOK-048 — Record Cancellation Reason

**Priority:** Should Have

The system should record a cancellation reason.

Reasons may be selected from an approved list or provided as controlled text.

### FR-BOOK-049 — Apply Cancellation Policy

**Priority:** Must Have

The backend shall enforce the approved cancellation policy.

Potential policy elements:

- Cancellation deadlines.
- Free cancellation periods.
- Provider cancellation restrictions.
- Customer cancellation restrictions.
- Cancellation charges.
- Refund eligibility.

Exact policy values are not finalized.

### FR-BOOK-050 — Preserve Cancelled Booking

**Priority:** Must Have

Cancellation shall not delete the booking record.

Historical booking information must remain available according to retention and access policies.

### FR-BOOK-051 — Release Cancelled Booking Availability

**Priority:** Must Have

The system shall release the staff appointment interval when a booking is validly cancelled.

## 13. Rescheduling Requirements

### FR-BOOK-052 — Request Rescheduling

**Priority:** Should Have

The system should allow an authorized customer or provider to request a booking time change.

### FR-BOOK-053 — Validate Replacement Slot

**Priority:** Must Have

The backend shall validate the replacement appointment slot before accepting a reschedule.

### FR-BOOK-054 — Preserve Original Booking on Failure

**Priority:** Must Have

If the replacement slot is unavailable or invalid, the original booking shall remain unchanged.

### FR-BOOK-055 — Apply Rescheduling Policy

**Priority:** Must Have

The system shall enforce approved rescheduling rules.

Potential rules:

- Allowed rescheduling window.
- Number of permitted changes.
- Advance notice.
- Provider approval.
- Price adjustments.
- Staff reassignment.

### FR-BOOK-056 — Record Rescheduling History

**Priority:** Must Have

The system shall preserve the previous and updated appointment information.

### FR-BOOK-057 — Handle Rescheduling Atomically

**Priority:** Must Have

The system shall ensure that rescheduling does not leave the booking in an inconsistent or partially updated state.

The original appointment must remain valid if the replacement appointment cannot be committed.

## 14. Booking Notifications

### FR-BOOK-058 — Notify Customer of Booking Creation

**Priority:** Must Have

The system shall trigger an appropriate customer notification after successful booking creation.

### FR-BOOK-059 — Notify Provider of New Booking

**Priority:** Must Have

The system shall trigger an appropriate provider notification when a booking is created.

### FR-BOOK-060 — Notify Customer of Confirmation

**Priority:** Must Have

The system shall trigger a customer notification when an eligible booking is confirmed.

### FR-BOOK-061 — Notify Relevant Users of Cancellation

**Priority:** Must Have

The system shall trigger appropriate notifications when a booking is cancelled.

### FR-BOOK-062 — Notify Relevant Users of Rescheduling

**Priority:** Should Have

The system should notify relevant users when appointment details change.

### FR-BOOK-063 — Notify Users of Appointment Completion

**Priority:** Could Have

The system may notify relevant users after an appointment is completed.

### FR-BOOK-064 — Support Appointment Reminders

**Priority:** Should Have

The system should support reminders before upcoming appointments.

Reminder timing and channels require approval.

### FR-BOOK-065 — Handle Notification Failures Independently

**Priority:** Must Have

A notification delivery failure shall not silently invalidate an otherwise successfully committed booking.

Notification processing should be independent of the booking transaction, using an appropriate asynchronous delivery design.

## 15. Booking Pricing and Duration

### FR-BOOK-066 — Calculate Booking Price on Backend

**Priority:** Must Have

The backend shall determine the authoritative booking price using the applicable service and approved pricing rules.

### FR-BOOK-067 — Calculate Booking Duration on Backend

**Priority:** Must Have

The backend shall determine appointment duration using authoritative service information and applicable scheduling rules.

### FR-BOOK-068 — Preserve Booking Price Snapshot

**Priority:** Must Have

The system shall preserve the price applicable when the booking is accepted.

### FR-BOOK-069 — Preserve Booking Duration Snapshot

**Priority:** Must Have

The system shall preserve the duration applicable when the booking is accepted.

### FR-BOOK-070 — Communicate Price Changes

**Priority:** Should Have

The system should clearly communicate applicable price changes before a customer confirms a new or modified appointment.

### FR-BOOK-071 — Handle Additional Charges

**Priority:** Could Have

The system may support approved additional booking charges, such as location-related or travel charges.

The backend must calculate and validate such charges.

## 16. Timezone and Appointment Date Requirements

### FR-BOOK-072 — Store Appointment Times in UTC

**Priority:** Must Have

The system shall persist appointment timestamps in UTC.

### FR-BOOK-073 — Display Appointment Time in Business Timezone

**Priority:** Must Have

The system shall display appointment times in the relevant provider or business timezone.

Asia/Kolkata is the default timezone.

### FR-BOOK-074 — Return Unambiguous Appointment Timestamps

**Priority:** Must Have

API responses shall use timezone-aware ISO 8601 timestamps.

### FR-BOOK-075 — Handle Date and Time Boundaries

**Priority:** Must Have

The system shall correctly handle timezone conversion and date-boundary conditions.

### FR-BOOK-076 — Validate Past Appointments

**Priority:** Must Have

The backend shall reject invalid appointment times that have already passed, subject to approved booking policies.

## 17. Booking Concurrency and Data Integrity

### FR-BOOK-077 — Prevent Overlapping Staff Bookings

**Priority:** Must Have

The system shall prevent overlapping active appointments assigned to the same staff member.

The proposed database implementation uses PostgreSQL `btree_gist` and an exclusion constraint.

### FR-BOOK-078 — Use Consistent Booking Intervals

**Priority:** Must Have

The system should represent appointment intervals using half-open ranges:

`[start_time, end_time)`

### FR-BOOK-079 — Handle Concurrent Booking Requests

**Priority:** Must Have

The system shall handle concurrent booking requests safely.

Acceptance criteria:

- Competing requests are validated against authoritative data.
- Only valid non-conflicting bookings are accepted.
- Database integrity constraints protect against race conditions.
- Conflicts return a clear response.
- Failed operations do not leave partial booking records.

### FR-BOOK-080 — Enforce Booking Relationships

**Priority:** Must Have

The system shall maintain valid relationships between:

- Customer.
- Provider.
- Service.
- Staff member, where applicable.
- Appointment location.
- Booking history.

### FR-BOOK-081 — Preserve Booking Records

**Priority:** Must Have

The system shall preserve booking records and their important historical information.

Ordinary cancellation and service changes must not delete or rewrite historical booking information.

### FR-BOOK-082 — Maintain Transactional Consistency

**Priority:** Must Have

Booking creation, confirmation, cancellation, and rescheduling shall maintain transactional consistency.

External notifications and integrations must not compromise the core booking transaction.

## 18. Booking Search and Filtering

### FR-BOOK-083 — Filter Customer Bookings

**Priority:** Should Have

Customers should be able to filter their bookings by relevant criteria.

Potential filters:

- Upcoming.
- Past.
- Status.
- Date range.

### FR-BOOK-084 — Search Provider Bookings

**Priority:** Should Have

Providers should be able to search bookings using permitted fields.

### FR-BOOK-085 — Filter Provider Appointments

**Priority:** Should Have

Providers should be able to filter appointments by:

- Date.
- Status.
- Service.
- Staff.
- Location.

### FR-BOOK-086 — Paginate Booking Results

**Priority:** Must Have

Booking lists shall support pagination or another controlled result-limiting strategy.

Authorization must be applied before returning paginated data.

## 19. Booking Security and Permissions

### FR-BOOK-087 — Authenticate Booking Operations

**Priority:** Must Have

Booking operations that require user identity shall require authentication.

### FR-BOOK-088 — Enforce Customer Ownership

**Priority:** Must Have

Customers shall only view or modify bookings belonging to them, subject to approved permissions.

### FR-BOOK-089 — Enforce Provider Ownership

**Priority:** Must Have

Providers shall only manage bookings associated with their business.

### FR-BOOK-090 — Enforce Staff Permissions

**Priority:** Must Have

Staff members shall only perform booking operations permitted by their role and provider relationship.

### FR-BOOK-091 — Enforce Administrative Permissions

**Priority:** Must Have

Administrative booking operations shall require explicit authorization.

### FR-BOOK-092 — Protect Customer Address Information

**Priority:** Must Have

Customer home and event venue address information shall only be accessible to authorized users with a legitimate operational need.

### FR-BOOK-093 — Prevent Client-Controlled Booking Values

**Priority:** Must Have

The backend shall not trust client-submitted values for authoritative:

- Price.
- Duration.
- Booking status.
- Provider ownership.
- Staff eligibility.
- Availability.
- Payment status.

### FR-BOOK-094 — Audit Sensitive Booking Actions

**Priority:** Must Have

Sensitive booking operations shall be auditable.

Potential events include:

- Creation.
- Confirmation.
- Cancellation.
- Rescheduling.
- Completion.
- No-show.
- Staff reassignment.
- Administrative correction.

## 20. Booking Performance and Reliability

### FR-BOOK-095 — Return Booking Results Efficiently

**Priority:** Must Have

The system shall process ordinary booking operations within approved performance targets.

Numerical latency targets require measurement and approval.

### FR-BOOK-096 — Handle Temporary Failures

**Priority:** Must Have

The system shall handle temporary API or database failures without creating inconsistent booking state.

### FR-BOOK-097 — Support Safe Booking Retries

**Priority:** Must Have

The system shall support safe retry behavior for booking creation where idempotency is implemented.

### FR-BOOK-098 — Monitor Booking Operations

**Priority:** Should Have

The system should monitor booking creation, confirmation, cancellation, rescheduling, and conflict failures.

### FR-BOOK-099 — Preserve Booking During Notification Outages

**Priority:** Must Have

Temporary notification service failures shall not cause committed bookings to be lost or rolled back.

### FR-BOOK-100 — Support Booking Recovery

**Priority:** Should Have

The system should provide controlled operational procedures for investigating and recovering failed or inconsistent booking operations.

## 21. Booking User Experience

### FR-BOOK-101 — Show Booking Progress

**Priority:** Must Have

The customer interface shall communicate progress during booking submission.

### FR-BOOK-102 — Show Booking Confirmation

**Priority:** Must Have

The system shall display the result of booking creation clearly.

### FR-BOOK-103 — Show Booking Status Labels

**Priority:** Must Have

The system shall display understandable labels for booking statuses.

### FR-BOOK-104 — Show Booking Conflict Errors

**Priority:** Must Have

The system shall communicate when a selected appointment is no longer available.

### FR-BOOK-105 — Confirm Important Booking Changes

**Priority:** Should Have

The system should request confirmation before important customer or provider booking changes.

### FR-BOOK-106 — Support Accessible Booking Workflows

**Priority:** Should Have

Booking interfaces should support accessible form controls, keyboard navigation, readable feedback, and clear validation messages.

## 22. Booking Requirement Dependencies

| Dependency | Affected requirements |
|---|---|
| Customer account and permissions | FR-BOOK-001 to FR-BOOK-015 |
| Service catalog | FR-BOOK-001, FR-BOOK-008, FR-BOOK-066 to FR-BOOK-071 |
| Availability and scheduling | FR-BOOK-004 to FR-BOOK-006, FR-BOOK-026 and related |
| Booking lifecycle | FR-BOOK-016 to FR-BOOK-023 |
| Provider management | FR-BOOK-030 to FR-BOOK-036 |
| Staff management | FR-BOOK-037 to FR-BOOK-040 |
| Location model | FR-BOOK-041 to FR-BOOK-045 |
| Cancellation policy | FR-BOOK-046 to FR-BOOK-051 |
| Rescheduling policy | FR-BOOK-052 to FR-BOOK-057 |
| Notification system | FR-BOOK-058 to FR-BOOK-065 |
| Pricing and duration | FR-BOOK-066 to FR-BOOK-071 |
| Timezone handling | FR-BOOK-072 to FR-BOOK-076 |
| Database constraints | FR-BOOK-077 to FR-BOOK-082 |
| API query capabilities | FR-BOOK-083 to FR-BOOK-086 |
| Security architecture | FR-BOOK-087 to FR-BOOK-094 |
| Monitoring and reliability | FR-BOOK-095 to FR-BOOK-100 |

## 23. Booking Requirement Verification

Booking requirements should be verified through:

- Backend unit tests.
- Backend integration tests.
- Django REST Framework API tests.
- PostgreSQL concurrency tests.
- Booking lifecycle tests.
- Availability integration tests.
- Authorization tests.
- Notification integration tests.
- Angular component tests.
- End-to-end booking workflow tests.
- Flutter tests when mobile booking is introduced.
- Performance and reliability tests.
- User acceptance testing.

Important scenarios include:

1. Customer creates a valid booking.
2. Customer attempts to book an inactive service.
3. Customer attempts to book an unavailable slot.
4. Customer attempts to modify authoritative pricing.
5. Provider confirms a requested booking.
6. Unauthorized provider attempts to access another provider's booking.
7. Customer views only their own bookings.
8. Authorized provider cancels a booking.
9. Customer cancellation follows the approved policy.
10. Cancelled booking releases availability.
11. Completed booking retains historical information.
12. No-show transition is validated.
13. Rescheduling to an unavailable slot fails without changing the original booking.
14. Two concurrent requests attempt to reserve overlapping staff intervals.
15. Repeated booking creation requests do not create duplicate bookings when idempotency is supported.
16. Notification failure does not invalidate a committed booking.
17. Customer home address is protected from unauthorized access.
18. Appointment timestamps display correctly in the business timezone.

## 24. Open Decisions

The following booking decisions require approval:

| Decision | Consideration |
|---|---|
| Initial status | Whether all bookings begin as `requested` |
| Confirmation policy | Manual provider confirmation or automatic confirmation |
| Request expiry | Whether unconfirmed requests expire |
| Staff selection | Customer-selected, provider-selected, or automatic |
| Staff requirement | Whether every booking requires an assigned staff member |
| Booking horizon | Maximum future booking period |
| Advance notice | Minimum time before an appointment |
| Cancellation policy | Deadlines, fees, and restrictions |
| Rescheduling policy | Allowed changes and approval process |
| No-show policy | Eligibility, recording, and consequences |
| Rejection workflow | Whether a separate rejected status is required |
| Customer booking limits | Restrictions on simultaneous or future bookings |
| Provider booking limits | Capacity and operational restrictions |
| Location information | Required address and venue fields |
| Price changes | Rules for modified appointments |
| Payment integration | Payment timing and booking relationship |
| Notification timing | Event triggers and reminder schedule |
| Booking retention | Historical record retention policy |
| Administrative correction | Permitted status corrections and audit requirements |

## 25. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/customer-requirements.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/staff-requirements.md`
- `technical/requirements/service-catalog-requirements.md`
- `technical/requirements/availability-requirements.md`
- `technical/requirements/notification-requirements.md`
- `technical/domain/booking-domain.md`
- `technical/domain/booking-lifecycle.md`
- `technical/domain/booking-locations.md`
- `technical/domain/cancellation-and-rescheduling.md`
- `technical/domain/pricing-and-duration.md`
- `technical/backend/booking-and-availability-logic.md`
- `technical/api/booking-endpoints.md`
- `technical/api/availability-endpoints.md`
- `technical/database/booking-data-model.md`
- `technical/database/constraints-and-integrity.md`
- `technical/testing/end-to-end-testing.md`

## 26. Maintenance

Booking requirements should be reviewed when:

- Booking lifecycle rules change.
- Cancellation or rescheduling policies change.
- Staff assignment rules change.
- Appointment locations expand.
- Pricing or duration rules change.
- Payment capabilities are introduced.
- Notification workflows change.
- Booking concurrency or performance requirements change.

Approved changes should be reflected in domain documentation, API contracts, database design, backend logic, frontend workflows, mobile workflows, and automated tests.

## 27. Baseline Principle

The booking system is a core Pellora business capability.

Every booking operation must preserve:

1. Customer and provider ownership.
2. Service and pricing consistency.
3. Appointment duration and location integrity.
4. Accurate availability validation.
5. Valid booking status transitions.
6. Historical booking information.
7. Secure access to booking details.
8. Protection against concurrent scheduling conflicts.

The backend is the authoritative source for booking creation, pricing, duration, availability, permissions, and lifecycle transitions.