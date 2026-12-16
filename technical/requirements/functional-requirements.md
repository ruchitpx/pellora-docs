# Pellora Functional Requirements

## 1. Purpose

This document defines the functional requirements for Pellora, an online booking platform for beauty, grooming, and wellness services.

Functional requirements describe what the platform must do, how users interact with it, and how the system should respond to user actions and business events.

These requirements provide a baseline for:

- Backend API development.
- Angular web application development.
- Flutter mobile application development.
- Database design.
- Integration development.
- Functional and acceptance testing.

Detailed business policies and unresolved product decisions must be approved before the corresponding requirements are treated as final.

## 2. Requirement Identification

Each functional requirement uses the following identifier format:

`FR-<DOMAIN>-<NUMBER>`

Examples:

- `FR-AUTH-001` — Account registration.
- `FR-BOOK-001` — Booking creation.
- `FR-SERVICE-001` — Service management.

### 2.1 Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Essential for the agreed product release |
| Should Have | Important but can be deferred if necessary |
| Could Have | Useful enhancement |
| Won't Have Now | Excluded from the current scope |

### 2.2 Requirement Status

Requirements may use these statuses:

- Proposed
- Under Review
- Approved
- In Progress
- Implemented
- Verified
- Deferred
- Rejected

Unless explicitly approved, requirements in this document should initially be considered proposed baseline requirements.

## 3. Actors

The primary actors are:

| Actor | Description |
|---|---|
| Customer | A user who discovers and books services |
| Provider | A business or individual offering services |
| Staff | A person associated with a provider |
| Administrator | An authorized platform operator |
| External Service | An integrated system such as email or FCM |

An individual may have multiple roles if the approved account and permission model supports it.

## 4. Authentication and Account Management

### FR-AUTH-001 — Customer Registration

**Priority:** Must Have

The system shall allow a customer to create an account by submitting the required registration information.

Acceptance criteria:

- Required fields are validated.
- Duplicate accounts are handled according to the approved identity policy.
- Invalid registration requests are rejected.
- Successful registration creates an account with the appropriate role.
- Sensitive authentication information is not exposed in API responses.

### FR-AUTH-002 — User Login

**Priority:** Must Have

The system shall authenticate registered users using the supported authentication method.

Acceptance criteria:

- Valid credentials allow authentication.
- Invalid credentials are rejected.
- Authentication failures return safe error responses.
- Successful authentication provides the appropriate session or token information.
- Account status is checked before access is granted.

### FR-AUTH-003 — Token Management

**Priority:** Must Have

The system shall manage authentication tokens or sessions securely.

Acceptance criteria:

- Protected operations require valid authentication.
- Expired or invalid tokens cannot authorize protected operations.
- Refresh operations follow the configured token policy.
- Logout invalidates the applicable session or refresh credentials.

### FR-AUTH-004 — Password Management

**Priority:** Must Have

The system shall provide supported password management operations.

Acceptance criteria:

- Users can change their password through an authenticated process.
- Password reset follows a secure verification process.
- Passwords are never stored in plaintext.
- Password reset responses do not unnecessarily reveal whether an account exists.

### FR-AUTH-005 — Role-Based Access

**Priority:** Must Have

The system shall restrict functionality according to the authenticated user's permissions.

Acceptance criteria:

- Customer operations are restricted to authorized customer accounts.
- Provider operations are restricted to the appropriate provider.
- Staff operations are restricted according to staff permissions.
- Administrative operations require appropriate administrative authorization.
- Object ownership is validated by the backend.

## 5. Customer Management

### FR-CUSTOMER-001 — View Customer Profile

**Priority:** Must Have

Customers shall be able to retrieve their own profile information.

Acceptance criteria:

- Authenticated customers can retrieve their profile.
- Customers cannot retrieve another customer's private profile through an unauthorized request.
- Responses contain only permitted information.

### FR-CUSTOMER-002 — Update Customer Profile

**Priority:** Must Have

Customers shall be able to update permitted profile information.

Acceptance criteria:

- Editable fields are validated.
- Protected account fields cannot be modified through unauthorized profile operations.
- Successful changes are persisted.
- Invalid changes return meaningful validation errors.

### FR-CUSTOMER-003 — View Booking History

**Priority:** Must Have

Customers shall be able to view their own previous and current bookings.

Acceptance criteria:

- Only bookings belonging to the authenticated customer are returned.
- Booking information includes relevant service, provider, appointment, location, and status details.
- Results support pagination where appropriate.

### FR-CUSTOMER-004 — Manage Contact Information

**Priority:** Should Have

Customers shall be able to manage permitted contact information.

Acceptance criteria:

- Supported contact fields are validated.
- Verification is required when the approved account policy specifies it.
- Private contact information is not exposed to unauthorized users.

## 6. Provider Management

### FR-PROVIDER-001 — Provider Registration

**Priority:** Must Have

The system shall allow eligible users to submit provider registration information.

Acceptance criteria:

- Required business information is validated.
- A provider profile is associated with the appropriate account.
- The registration status is recorded.
- Provider approval rules are enforced where applicable.

### FR-PROVIDER-002 — Manage Provider Profile

**Priority:** Must Have

Providers shall be able to view and update their permitted business information.

Acceptance criteria:

- Providers can access their own profile.
- Providers cannot modify another provider's profile.
- Profile fields follow validation rules.
- Changes are persisted and reflected in applicable public views.

### FR-PROVIDER-003 — View Provider Details

**Priority:** Must Have

Customers shall be able to view eligible provider information.

Acceptance criteria:

- Only providers eligible for public discovery are displayed.
- Public information excludes private account and operational data.
- Provider details include relevant service and business information.

### FR-PROVIDER-004 — Manage Provider Availability

**Priority:** Must Have

Providers shall be able to configure their business operating schedule.

Acceptance criteria:

- Valid operating hours can be recorded.
- Invalid or contradictory schedule values are rejected.
- Schedule changes are reflected in availability calculations.
- Existing bookings are not silently cancelled by schedule changes.

### FR-PROVIDER-005 — Provider Account Status

**Priority:** Should Have

The system shall support provider account status management.

Acceptance criteria:

- Authorized users can perform permitted status changes.
- Inactive or suspended providers are excluded from applicable discovery and booking operations.
- Existing bookings are handled according to approved operational policy.
- Status changes are auditable.

## 7. Staff Management

### FR-STAFF-001 — Create Staff Profile

**Priority:** Must Have

Providers shall be able to create staff profiles associated with their business.

Acceptance criteria:

- Staff profiles are associated with the correct provider.
- Required staff information is validated.
- Providers cannot create staff under another provider's account.
- Staff records can be retrieved by authorized provider users.

### FR-STAFF-002 — Update Staff Profile

**Priority:** Must Have

Providers shall be able to update permitted staff information.

Acceptance criteria:

- Only authorized provider users can update the staff profile.
- Invalid information is rejected.
- Existing booking history remains available after profile changes.

### FR-STAFF-003 — Assign Services to Staff

**Priority:** Must Have

Providers shall be able to assign eligible services to staff members.

Acceptance criteria:

- Assignments reference services belonging to the provider.
- Ineligible assignments are rejected.
- Availability calculations consider applicable staff-service assignments.

### FR-STAFF-004 — Manage Staff Availability

**Priority:** Must Have

Providers shall be able to configure staff working schedules and unavailable periods.

Acceptance criteria:

- Working schedules can be created and updated.
- Unavailable periods can be recorded.
- Existing bookings are considered before schedule changes are applied.
- Conflicting active appointments cannot be created.

### FR-STAFF-005 — Manage Staff Status

**Priority:** Should Have

Providers shall be able to activate or deactivate staff profiles.

Acceptance criteria:

- Only authorized provider users can change staff status.
- Inactive staff are excluded from new eligible assignments.
- Existing appointments are not silently deleted or cancelled.
- Historical booking records remain intact.

## 8. Service Catalog

### FR-SERVICE-001 — Create Service

**Priority:** Must Have

Providers shall be able to create services offered by their business.

Acceptance criteria:

- Service name and required information are validated.
- Price and duration follow configured validation rules.
- The service is associated with its owning provider.
- Unsupported location options are rejected.
- Service creation does not allow unauthorized provider ownership changes.

### FR-SERVICE-002 — Update Service

**Priority:** Must Have

Providers shall be able to update permitted service information.

Acceptance criteria:

- Only the owning provider or an authorized administrator can update the service.
- Invalid prices and durations are rejected.
- Existing bookings retain the relevant historical service and price information.
- Updates affect future bookings according to the approved policy.

### FR-SERVICE-003 — Deactivate Service

**Priority:** Must Have

Providers shall be able to deactivate services that are no longer offered.

Acceptance criteria:

- Deactivated services are excluded from new booking operations.
- Existing bookings retain their historical service information.
- Deactivation does not silently cancel appointments.

### FR-SERVICE-004 — Browse Services

**Priority:** Must Have

Customers shall be able to browse eligible services.

Acceptance criteria:

- Only active and eligible services are displayed.
- Service information includes relevant descriptions, prices, and durations.
- Results can be filtered according to supported discovery criteria.

### FR-SERVICE-005 — Manage Service Categories

**Priority:** Should Have

Authorized administrators shall be able to manage service categories.

Acceptance criteria:

- Authorized administrators can create and update categories.
- Category values are validated.
- Services can be associated with applicable categories.
- Inactive categories are handled consistently in discovery.

### FR-SERVICE-006 — Assign Service Locations

**Priority:** Must Have

Providers shall be able to configure the appointment locations supported by a service.

Acceptance criteria:

- Supported locations are explicitly recorded.
- Only permitted location types are accepted.
- Booking creation validates the selected location against service eligibility.

## 9. Availability and Scheduling

### FR-AVAIL-001 — Calculate Available Slots

**Priority:** Must Have

The system shall calculate available appointment slots using applicable provider schedules, staff schedules, service duration, and existing bookings.

Acceptance criteria:

- Unavailable periods are excluded.
- Existing active appointments are considered.
- Staff-service eligibility is respected.
- Location-related restrictions are considered where configured.
- Returned slots use the relevant business timezone for display.

### FR-AVAIL-002 — View Availability

**Priority:** Must Have

Customers shall be able to view available appointment slots for eligible services and providers.

Acceptance criteria:

- Availability is returned for the requested service and date.
- Invalid dates and unsupported requests are rejected.
- Only eligible slots are displayed.
- Availability responses do not expose private staff or customer information.

### FR-AVAIL-003 — Manage Unavailable Periods

**Priority:** Must Have

Authorized providers shall be able to record unavailable periods for their business or staff.

Acceptance criteria:

- Unavailable periods require valid start and end times.
- Overlapping or contradictory schedule entries are handled consistently.
- Existing bookings are preserved.
- New booking requests respect applicable unavailable periods.

### FR-AVAIL-004 — Revalidate Availability

**Priority:** Must Have

The system shall revalidate availability when a booking is created or rescheduled.

Acceptance criteria:

- Previously displayed availability is not treated as a reservation.
- Current availability is checked during the booking operation.
- Concurrent requests cannot create overlapping active bookings for the same staff member.
- Conflicts return an appropriate error response.

### FR-AVAIL-005 — Timezone Handling

**Priority:** Must Have

The system shall handle appointment dates and times consistently across supported timezones.

Acceptance criteria:

- Persisted appointment timestamps use UTC.
- Local appointment times are displayed using the applicable business timezone.
- The default business timezone is Asia/Kolkata.
- Timezone conversions preserve the intended appointment instant.

## 10. Booking Management

### FR-BOOK-001 — Create Booking

**Priority:** Must Have

Customers shall be able to create a booking for an eligible service.

Acceptance criteria:

- The customer is authenticated.
- The provider and service are eligible.
- The selected date and time are valid.
- The selected location is supported.
- Availability is revalidated by the backend.
- Price and duration are derived from trusted server-side data.
- The booking is persisted with an initial valid status.
- Conflicting active appointments are rejected.

### FR-BOOK-002 — View Booking Details

**Priority:** Must Have

Authorized users shall be able to retrieve booking details.

Acceptance criteria:

- Customers can retrieve their own bookings.
- Providers can retrieve bookings belonging to their business.
- Staff can retrieve bookings only when authorized.
- Administrators can access bookings according to their permissions.
- Private information is restricted according to role.

### FR-BOOK-003 — List Bookings

**Priority:** Must Have

Authorized users shall be able to list bookings relevant to their account or responsibilities.

Acceptance criteria:

- Results are restricted by authorization.
- Supported filters can include status and appointment date.
- Results support pagination.
- Ordering is stable and predictable.

### FR-BOOK-004 — Confirm Booking

**Priority:** Must Have

Authorized providers or users shall be able to confirm eligible requested bookings.

Acceptance criteria:

- Only permitted actors can confirm a booking.
- Only valid state transitions are accepted.
- Booking availability and relevant constraints remain valid.
- The transition is recorded.
- Applicable notifications are triggered.

### FR-BOOK-005 — Cancel Booking

**Priority:** Must Have

Authorized users shall be able to cancel eligible bookings.

Acceptance criteria:

- The requesting user is authorized.
- The booking is in a cancellable state.
- Applicable cancellation rules are enforced.
- Cancellation history is retained.
- The appointment no longer blocks availability when cancellation is effective.
- Applicable notifications are triggered.

### FR-BOOK-006 — Reschedule Booking

**Priority:** Should Have

Authorized users shall be able to request or perform an eligible booking reschedule.

Acceptance criteria:

- The existing booking is eligible for rescheduling.
- The replacement slot is validated.
- The operation is performed safely and transactionally.
- If the replacement slot is unavailable, the original appointment remains unchanged.
- Relevant booking history is retained.
- Applicable notifications are triggered.

### FR-BOOK-007 — Complete Booking

**Priority:** Must Have

Authorized providers or staff shall be able to mark eligible bookings as completed.

Acceptance criteria:

- Only eligible confirmed bookings can be completed under the ordinary lifecycle.
- The actor has the required permission.
- The completion event is recorded.
- Relevant notifications or follow-up actions may be triggered.

### FR-BOOK-008 — Record No-Show

**Priority:** Should Have

Authorized users shall be able to record an eligible booking as a no-show.

Acceptance criteria:

- The booking is eligible for a no-show transition.
- The actor has the required permission.
- The transition is recorded.
- Historical booking information remains available.

### FR-BOOK-009 — Booking Status History

**Priority:** Must Have

The system shall retain relevant booking lifecycle history.

Acceptance criteria:

- Status changes are recorded.
- Each recorded transition identifies the relevant event and timestamp.
- History is not silently overwritten.
- Access to history is restricted appropriately.

### FR-BOOK-010 — Prevent Booking Conflicts

**Priority:** Must Have

The system shall prevent overlapping active bookings for the same staff member.

Acceptance criteria:

- Conflict validation occurs during booking operations.
- Database-level protection is used where applicable.
- Concurrent requests cannot bypass the conflict protection.
- Failed booking attempts do not leave partially created appointments.

The intended PostgreSQL approach uses an exclusion constraint with `btree_gist` for applicable active booking intervals.

## 11. Booking Locations

### FR-LOCATION-001 — Select Booking Location

**Priority:** Must Have

Customers shall be able to select an eligible appointment location.

Supported location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Acceptance criteria:

- The selected location is supported by the service and provider.
- Required location information is validated.
- Unsupported location types are rejected.

### FR-LOCATION-002 — Capture Appointment Address

**Priority:** Must Have

The system shall capture the address information required for appointments outside the provider's location.

Acceptance criteria:

- Required address fields are validated.
- Address information is associated with the relevant booking.
- Address details are visible only to authorized users.
- Sensitive address information is excluded from public discovery responses.

### FR-LOCATION-003 — Preserve Booking Location History

**Priority:** Should Have

The system should preserve the relevant location information associated with a booking.

Acceptance criteria:

- Changes to provider profile information do not silently rewrite historical booking location information.
- Booking location details remain accessible according to authorization.
- Location changes follow the approved rescheduling and booking update policy.

## 12. Notifications

### FR-NOTIFY-001 — Generate Booking Notifications

**Priority:** Must Have

The system shall generate relevant notification events for important booking lifecycle changes.

Events may include:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.
- Booking marked as no-show.

Acceptance criteria:

- Relevant recipients are identified.
- Notification events reference the associated booking.
- Duplicate event processing is handled safely.
- Notification processing does not compromise booking persistence.

### FR-NOTIFY-002 — View Notifications

**Priority:** Should Have

Authenticated users should be able to view their notifications.

Acceptance criteria:

- Users can view only their own notifications.
- Notifications contain relevant information.
- Results support appropriate pagination.

### FR-NOTIFY-003 — Mark Notification as Read

**Priority:** Should Have

Users should be able to mark their notifications as read.

Acceptance criteria:

- Only the notification owner can update its read state.
- Read state is persisted.
- Repeated read operations are handled safely.

### FR-NOTIFY-004 — Push Notifications

**Priority:** Should Have

The platform should support push notifications through Firebase Cloud Messaging when the integration is implemented.

Acceptance criteria:

- Device tokens are associated with the correct user.
- Invalid or expired tokens can be handled.
- Push payloads avoid unnecessary sensitive information.
- Push delivery failures are recorded where observable.
- The backend remains the source of truth for booking state.

### FR-NOTIFY-005 — Transactional Email

**Priority:** Should Have

The platform should support transactional email notifications through an approved email provider.

Acceptance criteria:

- Email content uses approved templates.
- Delivery attempts are recorded.
- Provider failures are handled safely.
- Email credentials are protected.
- Sensitive information is not unnecessarily included in messages.

### FR-NOTIFY-006 — WhatsApp Click-to-Chat

**Priority:** Could Have

The platform may provide WhatsApp click-to-chat links where appropriate.

Acceptance criteria:

- The destination number is validated.
- The link uses the official WhatsApp click-to-chat format.
- The user can review the message before sending.
- The platform does not claim that a message was delivered or read.
- Sensitive information is not included in prefilled messages.

## 13. Reviews and Ratings

### FR-REVIEW-001 — Submit Review

**Priority:** Could Have

Eligible customers may submit a review for a completed booking.

Acceptance criteria:

- The customer is associated with the booking.
- The booking meets the approved review eligibility policy.
- Rating values follow the configured scale.
- Duplicate reviews are handled according to the approved policy.

### FR-REVIEW-002 — View Reviews

**Priority:** Could Have

Customers may view eligible public reviews for providers or services.

Acceptance criteria:

- Only reviews approved for public display are returned.
- Private customer information is not exposed.
- Review results support appropriate pagination.

### FR-REVIEW-003 — Moderate Reviews

**Priority:** Could Have

Authorized administrators may moderate submitted reviews.

Acceptance criteria:

- Only authorized administrators can moderate reviews.
- Moderation actions are recorded.
- Hidden or rejected reviews are excluded from public views according to policy.

## 14. Payments and Refunds

The payment domain is planned for a future release. The following requirements describe expected capabilities, not a confirmed initial release commitment.

### FR-PAY-001 — Initiate Payment

**Priority:** Deferred

The system may allow an eligible customer to initiate payment for a booking.

Acceptance criteria:

- Payment amount is calculated by the backend.
- Payment records reference the relevant booking.
- Payment initiation uses an approved gateway.
- Client-side payment success is not treated as authoritative proof of payment.

### FR-PAY-002 — Verify Payment

**Priority:** Deferred

The system shall verify payment outcomes using trusted gateway responses or validated webhooks.

Acceptance criteria:

- Payment status is updated using verified information.
- Duplicate payment events are handled safely.
- Invalid webhook requests are rejected.
- Payment history is retained.

### FR-PAY-003 — Process Refund

**Priority:** Deferred

The system may support eligible full or partial refunds.

Acceptance criteria:

- Refund eligibility is validated by the backend.
- Refund amounts cannot exceed the refundable amount.
- Refund attempts and outcomes are recorded.
- Refund status is managed separately from booking status.

## 15. Administration

### FR-ADMIN-001 — Manage User Accounts

**Priority:** Should Have

Authorized administrators shall be able to review and manage user accounts.

Acceptance criteria:

- Administrative access is permission-controlled.
- Account status changes are recorded.
- Sensitive account operations require appropriate authorization.

### FR-ADMIN-002 — Manage Providers

**Priority:** Should Have

Authorized administrators shall be able to review and manage provider accounts.

Acceptance criteria:

- Provider information can be reviewed.
- Supported approval and status actions are permission-controlled.
- Actions are recorded in audit history.

### FR-ADMIN-003 — Manage Service Categories

**Priority:** Should Have

Authorized administrators shall be able to manage platform service categories.

Acceptance criteria:

- Categories can be created and updated.
- Invalid category changes are rejected.
- Existing service relationships are preserved or handled according to policy.

### FR-ADMIN-004 — Monitor Bookings

**Priority:** Should Have

Authorized administrators shall be able to review booking information for operational purposes.

Acceptance criteria:

- Booking information is accessible according to administrative permissions.
- Search and filtering are supported where appropriate.
- Administrative actions are auditable.

### FR-ADMIN-005 — View Audit History

**Priority:** Should Have

Authorized administrators shall be able to review relevant audit records.

Acceptance criteria:

- Access is permission-controlled.
- Audit records identify relevant actors and events.
- Ordinary administrative operations cannot silently rewrite historical audit records.

## 16. Search and Discovery

### FR-SEARCH-001 — Browse Providers

**Priority:** Must Have

Customers shall be able to discover eligible providers.

Acceptance criteria:

- Only providers eligible for public discovery are displayed.
- Relevant public business information is available.
- Results support appropriate pagination.

### FR-SEARCH-002 — Search Services

**Priority:** Must Have

Customers shall be able to search or browse available services.

Acceptance criteria:

- Only eligible services are displayed.
- Search terms are validated.
- Results follow supported filtering and ordering rules.

### FR-SEARCH-003 — Filter Discovery Results

**Priority:** Should Have

Customers should be able to filter discovery results using supported criteria.

Potential criteria include:

- Service category.
- Provider.
- Location.
- Service type.
- Availability.

The final filter set depends on approved product scope.

## 17. File and Media Management

### FR-MEDIA-001 — Upload Media

**Priority:** Should Have

Authorized users should be able to upload supported media files.

Acceptance criteria:

- Upload permissions are checked.
- File type and size are validated.
- Unsafe file content is rejected.
- Uploaded files are associated with the correct owner or resource.

### FR-MEDIA-002 — Retrieve Media

**Priority:** Should Have

Authorized users should be able to retrieve permitted media files.

Acceptance criteria:

- Access permissions are checked.
- Private files are not exposed through unrestricted public URLs.
- Deleted or unavailable media is handled safely.

### FR-MEDIA-003 — Delete Media

**Priority:** Could Have

Authorized users may delete media associated with resources they control.

Acceptance criteria:

- Ownership or administrative permission is verified.
- Related metadata is updated.
- Failed storage operations are handled safely.
- Historical references are handled according to retention policy.

## 18. Cross-Cutting Functional Requirements

### FR-CROSS-001 — Input Validation

**Priority:** Must Have

The backend shall validate all incoming data before processing business operations.

### FR-CROSS-002 — Authorization Enforcement

**Priority:** Must Have

The backend shall enforce authorization for every protected operation, including object ownership and role permissions.

### FR-CROSS-003 — Data Integrity

**Priority:** Must Have

The system shall preserve relationships and consistency across related business records.

### FR-CROSS-004 — Error Responses

**Priority:** Must Have

The API shall return consistent, structured error responses for validation, authentication, authorization, conflict, and server failures.

### FR-CROSS-005 — Auditability

**Priority:** Should Have

Important business and administrative operations shall produce appropriate audit records.

### FR-CROSS-006 — Timezone Consistency

**Priority:** Must Have

The system shall use consistent timezone handling for appointment creation, storage, display, and scheduling.

### FR-CROSS-007 — Idempotent Operations

**Priority:** Should Have

Operations that may be retried, particularly booking creation and payment-related operations, should support appropriate idempotency controls.

## 19. General Acceptance Conditions

A functional requirement should be considered verified only when:

1. Its expected behavior is implemented.
2. Required authorization rules are enforced.
3. Input validation works correctly.
4. Relevant success and failure cases are tested.
5. Related database changes preserve integrity.
6. API behavior is documented where applicable.
7. User-facing behavior is tested in the relevant client.
8. Applicable security requirements are satisfied.
9. Acceptance criteria are demonstrated with test evidence.

## 20. Implementation and Scope Notes

The following points must remain explicit during implementation:

- This document describes functional expectations, not a finalized API contract.
- Endpoint names and database fields must be defined in their respective technical specifications.
- Requirements marked Deferred or Could Have are not automatic initial-release commitments.
- Booking cancellation, rescheduling, expiration, and payment policies require explicit business approval.
- Staff login and permission boundaries require further definition.
- Email and file storage providers have not been selected.
- FCM is planned rather than assumed to be fully operational.
- Maps and payment capabilities remain future scope.
- The backend must remain authoritative for business rules and booking operations.

## 21. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/non-functional-requirements.md`
- `technical/requirements/user-requirements.md`
- `technical/domain/`
- `technical/api/`
- `technical/backend/`
- `technical/frontend/`
- `technical/mobile/`
- `technical/database/`
- `technical/security/`
- `technical/testing/`
- `technical/integrations/`

## 22. Maintenance

Functional requirements should be reviewed whenever:

- A new product capability is proposed.
- Existing behavior changes.
- Business rules are revised.
- A release introduces or removes functionality.
- Acceptance criteria change.
- Implementation reveals an invalid or incomplete requirement.

Every approved change should be reflected in the relevant technical documents and traceability records.