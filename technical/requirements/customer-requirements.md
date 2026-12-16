# Pellora Customer Requirements

## 1. Purpose

This document defines the functional requirements for customers using Pellora.

Pellora enables customers to discover beauty, grooming, and wellness services and book appointments with eligible providers.

Customer requirements cover:

- Account registration and authentication.
- Customer profile management.
- Provider discovery.
- Service browsing and selection.
- Appointment availability.
- Booking creation and management.
- Appointment location selection.
- Notifications and communication.
- Reviews and feedback.
- Privacy and account security.

These requirements describe expected customer-facing behavior. Technical implementation details are documented separately.

## 2. Scope

### 2.1 In Scope

The customer experience includes:

- Creating and accessing a customer account.
- Managing personal profile information.
- Discovering providers.
- Browsing service offerings.
- Viewing service prices and durations.
- Selecting eligible providers and staff where supported.
- Viewing available appointment slots.
- Selecting supported appointment locations.
- Creating bookings.
- Viewing booking details and history.
- Cancelling eligible bookings.
- Rescheduling eligible bookings when supported.
- Receiving relevant booking notifications.
- Reviewing completed services when the review feature is enabled.

### 2.2 Deferred or Conditional Scope

The following capabilities depend on future product decisions:

- Online payments.
- Refund requests and tracking.
- Advanced maps and location services.
- Promotional campaigns.
- Loyalty and rewards.
- Advanced review and rating features.
- Automated WhatsApp messaging.

WhatsApp click-to-chat may be supported initially. It does not mean Pellora automatically sends messages on behalf of customers.

## 3. Customer Roles and Access

A customer is an authenticated or otherwise identifiable user who discovers services and creates bookings.

Customers should be able to:

- Manage their own account.
- View publicly available provider and service information.
- Create bookings where eligible.
- View their own bookings.
- Manage eligible appointments.
- Access relevant notifications.

Customers must not be able to:

- Access another customer's private profile.
- View another customer's booking history.
- Modify provider-owned services.
- Change provider availability.
- Perform provider or administrative operations without authorization.

All permissions must be enforced by the backend.

## 4. Requirement Identification

Customer requirements use the following identifier format:

`FR-CUST-<NUMBER>`

Example:

`FR-CUST-001` — Customer registration.

### Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Required for the agreed release |
| Should Have | Important capability |
| Could Have | Optional enhancement |
| Won't Have Now | Deferred from current scope |

Unless explicitly approved, requirements in this document should be treated as proposed.

## 5. Customer Registration and Authentication

### FR-CUST-001 — Customer Registration

**Priority:** Must Have

The system shall allow a new customer to register an account.

Acceptance criteria:

- The customer can access the registration interface.
- Required registration fields are clearly identified.
- Submitted information is validated.
- Duplicate account registration is handled appropriately.
- Passwords are securely processed if password authentication is used.
- Successful registration creates a customer account.
- Registration errors are communicated clearly.

The exact registration fields and verification method require approval.

### FR-CUST-002 — Customer Login

**Priority:** Must Have

The system shall allow registered customers to authenticate.

Acceptance criteria:

- Customers can submit supported login credentials.
- Invalid credentials are rejected.
- Successful authentication provides access to protected customer functionality.
- Authentication failures do not expose sensitive account information.
- Session or token expiration follows the authentication policy.

### FR-CUST-003 — Customer Logout

**Priority:** Must Have

The system shall allow customers to end their authenticated session.

Acceptance criteria:

- Customers can initiate logout.
- Local authentication state is cleared appropriately.
- Refresh credentials are revoked or invalidated according to the authentication design.
- Protected screens cannot be accessed through an expired session.

### FR-CUST-004 — Password Recovery

**Priority:** Should Have

The system should support account recovery for customers using password authentication.

Acceptance criteria:

- Customers can request account recovery.
- Recovery instructions are delivered through the approved channel.
- Recovery tokens or links are protected.
- Expired or invalid recovery requests are rejected.
- Successful recovery allows the customer to authenticate again.

### FR-CUST-005 — Account Verification

**Priority:** Should Have

The system should support customer identity or contact verification where required by product policy.

Potential verification methods include:

- Email verification.
- Phone verification.
- One-time passwords.

The required verification method and enforcement points are pending approval.

## 6. Customer Profile Management

### FR-CUST-006 — View Customer Profile

**Priority:** Must Have

The system shall allow customers to view their own profile information.

Acceptance criteria:

- The authenticated customer can retrieve their profile.
- Only permitted profile fields are returned.
- Other customers' private information is not accessible.

### FR-CUST-007 — Update Customer Profile

**Priority:** Must Have

The system shall allow customers to update permitted profile information.

Acceptance criteria:

- Editable fields are clearly identified.
- Submitted values are validated.
- Unauthorized fields cannot be modified.
- Successful changes are persisted.
- Customers receive confirmation of successful updates.

### FR-CUST-008 — Manage Contact Information

**Priority:** Should Have

The system should allow customers to maintain supported contact information.

Acceptance criteria:

- Contact information follows the approved format.
- Verification requirements are enforced where applicable.
- Changes to verified contact information follow the approved verification policy.

### FR-CUST-009 — Account Deactivation or Deletion

**Priority:** Should Have

The system should support customer account deactivation or deletion requests according to the approved data-retention policy.

Acceptance criteria:

- The customer can initiate a supported account request.
- Identity and authorization are verified.
- Booking and financial history requirements are considered.
- Related personal information is handled according to approved retention and deletion rules.
- The result is communicated to the customer.

## 7. Provider Discovery

### FR-CUST-010 — Browse Providers

**Priority:** Must Have

The system shall allow customers to browse eligible service providers.

Acceptance criteria:

- Provider listings contain public information.
- Only eligible providers are presented as available for new bookings.
- Provider information is associated with the correct business.
- Private provider information is excluded.

### FR-CUST-011 — Search Providers

**Priority:** Should Have

The system should allow customers to search for providers using supported search criteria.

Potential search criteria:

- Provider or business name.
- Service name.
- Service category.
- Location.

Search behavior and available fields require product approval.

### FR-CUST-012 — Filter Providers

**Priority:** Could Have

The system may allow customers to filter provider results.

Potential filters:

- Service category.
- Appointment location.
- Service availability.
- Provider location.
- Rating, when reviews are supported.

Filters must not expose private provider or customer information.

### FR-CUST-013 — View Provider Details

**Priority:** Must Have

The system shall allow customers to view public provider information.

Acceptance criteria:

- Business name and description can be displayed where available.
- Relevant service offerings are visible.
- Public business location information is presented appropriately.
- Supported appointment locations are identifiable.
- Provider eligibility is reflected accurately.

### FR-CUST-014 — View Provider Services

**Priority:** Must Have

The system shall allow customers to view services offered by a selected provider.

Acceptance criteria:

- Services belong to the selected provider.
- Active and bookable services are displayed.
- Price and duration are shown where configured.
- Supported appointment locations are communicated.
- Inactive services are excluded from new booking options.

## 8. Service Discovery and Selection

### FR-CUST-015 — Browse Service Categories

**Priority:** Should Have

The system should allow customers to browse services organized by category.

Acceptance criteria:

- Available categories are displayed.
- Category names are understandable.
- Services are associated with appropriate categories.
- Inactive categories are handled according to publication rules.

### FR-CUST-016 — View Service Details

**Priority:** Must Have

The system shall allow customers to view detailed information about a service.

Information may include:

- Service name.
- Description.
- Price.
- Duration.
- Provider.
- Supported appointment locations.
- Relevant service images, where supported.

### FR-CUST-017 — Select a Service

**Priority:** Must Have

The system shall allow customers to select an eligible service for booking.

Acceptance criteria:

- The selected service is active.
- The service belongs to the selected provider.
- The customer can review price and duration.
- The backend validates service eligibility during booking creation.

### FR-CUST-018 — View Service Price

**Priority:** Must Have

The system shall display the applicable service price before booking submission.

Acceptance criteria:

- The displayed price reflects the current eligible service price.
- Monetary values use consistent currency formatting.
- The backend determines the authoritative booking price.
- Any additional charges, if supported, are communicated before confirmation.

### FR-CUST-019 — View Service Duration

**Priority:** Must Have

The system shall display the expected service duration.

Acceptance criteria:

- Duration is displayed in an understandable format.
- Appointment end time is calculated using authoritative service and scheduling rules.
- Client-submitted duration is not trusted by the backend.

## 9. Provider and Staff Selection

### FR-CUST-020 — Select a Provider

**Priority:** Must Have

The system shall allow customers to select an eligible provider for a service.

Acceptance criteria:

- The provider offers the selected service.
- Provider eligibility is validated.
- Inactive or unavailable providers cannot receive new bookings.
- The booking references the correct provider.

### FR-CUST-021 — View Eligible Staff

**Priority:** Should Have

The system should display eligible staff members when staff selection is part of the customer booking experience.

Acceptance criteria:

- Only staff assigned to the selected service are considered.
- Inactive staff are excluded.
- Staff availability is considered.
- Private staff information is not unnecessarily exposed.

### FR-CUST-022 — Select Staff Member

**Priority:** Could Have

The system may allow customers to select a preferred eligible staff member.

Acceptance criteria:

- Only eligible staff can be selected.
- Staff availability is revalidated during booking submission.
- The backend remains authoritative for staff assignment.

If staff selection is not supported, the system may assign staff according to the approved provider scheduling policy.

## 10. Availability and Appointment Selection

### FR-CUST-023 — Select Appointment Date

**Priority:** Must Have

The system shall allow customers to select an appointment date within the supported booking range.

Acceptance criteria:

- Invalid dates are rejected.
- Dates outside applicable booking rules are unavailable.
- Provider and staff schedules are considered.
- Past appointment times cannot be booked.

### FR-CUST-024 — View Available Time Slots

**Priority:** Must Have

The system shall provide available appointment slots for the selected booking context.

Acceptance criteria:

- Availability considers provider operating hours.
- Availability considers staff schedules.
- Existing active bookings are considered.
- Service duration is considered.
- Location eligibility is considered where applicable.
- Slots are displayed in the relevant business timezone.

### FR-CUST-025 — Refresh Availability

**Priority:** Must Have

The system shall allow availability information to be refreshed when necessary.

Acceptance criteria:

- Availability can be retrieved again.
- Previously displayed slots may become unavailable.
- The customer is informed when a selected slot is no longer available.
- Cached availability does not override backend validation.

### FR-CUST-026 — Validate Selected Appointment

**Priority:** Must Have

The backend shall validate the selected appointment before accepting a booking.

Acceptance criteria:

- Provider eligibility is checked.
- Service eligibility is checked.
- Staff eligibility is checked where applicable.
- Schedule restrictions are checked.
- Conflicting active bookings are rejected.
- The operation preserves database consistency.

### FR-CUST-027 — Display Appointment Timezone

**Priority:** Must Have

The system shall display appointment times using the relevant business timezone.

Acceptance criteria:

- Appointment timestamps are stored in UTC.
- Displayed times use the provider's applicable timezone.
- Asia/Kolkata is the default timezone.
- Timezone conversion is consistent between web, mobile, and backend.

## 11. Appointment Location

### FR-CUST-028 — View Supported Appointment Locations

**Priority:** Must Have

The system shall display appointment locations supported by the selected service and provider.

Defined location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### FR-CUST-029 — Select Appointment Location

**Priority:** Must Have

The system shall allow customers to select an eligible appointment location.

Acceptance criteria:

- Only supported location types are selectable.
- Provider location eligibility is validated.
- Home-service eligibility is validated.
- Event-venue eligibility is validated.
- Invalid combinations are rejected.

### FR-CUST-030 — Provide Appointment Address

**Priority:** Must Have

The system shall collect address information when the selected location requires it.

Acceptance criteria:

- Required address fields are identified.
- Address information is validated to the extent supported.
- The address is associated with the correct booking.
- Address information is not exposed publicly.

### FR-CUST-031 — Provide Event Venue Details

**Priority:** Should Have

The system should allow customers to provide event venue information when booking at an event location.

Potential information includes:

- Venue name.
- Address.
- Relevant instructions.

Exact fields require product approval.

### FR-CUST-032 — Use Device Location

**Priority:** Could Have

The system may support device location to assist with address selection or service-area validation.

Acceptance criteria:

- Location permission is requested only when needed.
- Customers can decline location access.
- Manual address entry remains available where supported.
- Location data is not collected unnecessarily.

## 12. Booking Creation

### FR-CUST-033 — Review Booking Details

**Priority:** Must Have

The system shall allow customers to review booking information before submission.

The summary should include, where applicable:

- Provider.
- Service.
- Staff member.
- Appointment date.
- Appointment time.
- Appointment location.
- Service duration.
- Applicable price.

### FR-CUST-034 — Submit Booking Request

**Priority:** Must Have

The system shall allow customers to submit a booking request.

Acceptance criteria:

- Required booking information is provided.
- The backend validates all relevant business rules.
- Availability is rechecked.
- Price and duration are determined by trusted backend data.
- Booking persistence is transactional.
- The customer receives the resulting booking information.

### FR-CUST-035 — Prevent Duplicate Booking Submission

**Priority:** Must Have

The system shall prevent accidental duplicate booking creation.

Acceptance criteria:

- Repeated submission is controlled.
- Appropriate idempotency mechanisms are used where supported.
- The customer can identify the result of the original operation.
- A retry does not unintentionally create another booking.

### FR-CUST-036 — Display Booking Result

**Priority:** Must Have

The system shall communicate the result of a booking submission.

Acceptance criteria:

- Successful booking creation is acknowledged.
- The booking reference is available.
- The initial booking status is displayed.
- Availability conflicts are communicated clearly.
- Unexpected errors do not expose internal system details.

### FR-CUST-037 — Display Booking Status

**Priority:** Must Have

The system shall display the current status of a customer's booking.

Defined statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Status descriptions should be understandable to customers.

## 13. Booking Management

### FR-CUST-038 — View Upcoming Bookings

**Priority:** Must Have

The system shall allow customers to view their upcoming bookings.

Acceptance criteria:

- Only the authenticated customer's bookings are returned.
- Booking information is ordered meaningfully.
- Status and appointment time are displayed.
- Results support pagination where necessary.

### FR-CUST-039 — View Booking Details

**Priority:** Must Have

The system shall allow customers to retrieve details of an individual booking they are authorized to access.

### FR-CUST-040 — View Booking History

**Priority:** Must Have

The system shall allow customers to view historical bookings.

Acceptance criteria:

- Completed bookings are included.
- Cancelled bookings are included.
- Other relevant historical statuses are displayed.
- Historical details follow approved retention rules.

### FR-CUST-041 — Cancel Eligible Booking

**Priority:** Must Have

The system shall allow customers to cancel bookings permitted by the cancellation policy.

Acceptance criteria:

- Booking ownership is verified.
- Current booking status is checked.
- Cancellation policy is applied.
- The cancellation reason may be captured where supported.
- Booking status is updated consistently.
- Relevant participants are notified where configured.

The exact cancellation deadline, fees, and restrictions require business approval.

### FR-CUST-042 — Reschedule Eligible Booking

**Priority:** Should Have

The system should allow customers to reschedule eligible bookings.

Acceptance criteria:

- Booking ownership is verified.
- Rescheduling eligibility is checked.
- Replacement availability is validated.
- The operation is transactionally consistent.
- The original appointment remains unchanged if the replacement cannot be secured.
- Relevant participants receive applicable updates.

### FR-CUST-043 — View Booking Change History

**Priority:** Could Have

The system may allow customers to view relevant booking changes.

Potential history includes:

- Initial booking request.
- Confirmation.
- Rescheduling.
- Cancellation.
- Completion.

Only information appropriate for customer visibility should be exposed.

## 14. Customer Notifications

### FR-CUST-044 — Receive Booking Notifications

**Priority:** Must Have

The system shall support relevant customer notifications for booking events.

Potential events:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.
- Appointment reminder.

### FR-CUST-045 — View In-App Notifications

**Priority:** Should Have

The system should allow customers to view their notifications inside Pellora.

Acceptance criteria:

- Notifications belong to the authenticated customer.
- Read and unread states are distinguishable.
- Customers cannot access other users' notifications.
- Notification content avoids unnecessary sensitive information.

### FR-CUST-046 — Receive Push Notifications

**Priority:** Should Have

The Flutter application should support push notifications through Firebase Cloud Messaging when the integration is enabled.

Acceptance criteria:

- Device registration is associated with the correct account.
- Notification permission is respected.
- Invalid device tokens can be handled.
- Push payloads contain minimal information.
- The backend remains authoritative for booking details.

### FR-CUST-047 — Manage Notification Preferences

**Priority:** Could Have

The system may allow customers to manage supported notification preferences.

Acceptance criteria:

- Available channels are clearly identified.
- Preference changes are saved.
- Mandatory operational or security communications are handled separately where necessary.

### FR-CUST-048 — Receive Email Notifications

**Priority:** Should Have

The system should support transactional email notifications when an email provider is selected and configured.

The provider and delivery guarantees are not finalized.

### FR-CUST-049 — Open WhatsApp Contact Link

**Priority:** Could Have

The system may allow customers to open a provider's WhatsApp click-to-chat link.

Acceptance criteria:

- The provider contact number is validated.
- The link opens through a supported WhatsApp URL.
- The customer can review and send the message manually.
- Pellora does not claim that the message was automatically sent or delivered.

## 15. Reviews and Feedback

### FR-CUST-050 — Submit Service Review

**Priority:** Could Have

The system may allow customers to submit reviews for eligible completed bookings.

Acceptance criteria:

- Booking eligibility is verified.
- The customer owns the booking.
- Rating values follow the approved scale.
- Duplicate reviews are handled according to policy.
- Review content is validated.

### FR-CUST-051 — View Submitted Reviews

**Priority:** Could Have

The system may allow customers to view reviews they have submitted.

### FR-CUST-052 — Edit or Delete Review

**Priority:** Could Have

The system may support review editing or deletion according to approved policy.

The allowed editing period and moderation rules require approval.

## 16. Payment-Related Customer Requirements

Payment functionality is deferred until a gateway and payment policy are approved.

### FR-CUST-053 — View Payment Information

**Priority:** Deferred

Customers may be able to view payment requirements and applicable charges when online payments are introduced.

### FR-CUST-054 — Complete Online Payment

**Priority:** Deferred

Customers may be able to complete payment through an approved payment gateway.

Acceptance criteria for future implementation:

- The amount is calculated by the backend.
- The payment flow uses an approved provider.
- Payment status is verified by trusted backend mechanisms.
- Failed or interrupted payments are handled safely.
- Duplicate payment processing is prevented where supported.

### FR-CUST-055 — View Refund Status

**Priority:** Deferred

Customers may be able to view the status of eligible refunds.

Booking cancellation and refund processing must remain separate concepts.

## 17. Customer Search and Navigation

### FR-CUST-056 — Navigate Customer Features

**Priority:** Must Have

The system shall provide clear navigation to customer-facing features.

Acceptance criteria:

- Customers can access discovery, bookings, profile, and relevant notifications.
- Navigation reflects authentication state.
- Unavailable features are not presented as active capabilities.

### FR-CUST-057 — Search Services

**Priority:** Should Have

The system should allow customers to search service offerings.

Acceptance criteria:

- Search results reflect eligible services.
- Search input is validated.
- Results can be filtered or paginated where appropriate.
- Search does not expose private provider information.

### FR-CUST-058 — Preserve Search Context

**Priority:** Could Have

The system may preserve useful search and selection context while customers navigate through the booking process.

This should not preserve stale availability as authoritative.

## 18. Customer Security and Privacy

### FR-CUST-059 — Protect Customer Booking Access

**Priority:** Must Have

Customers shall only access their own private booking records.

### FR-CUST-060 — Protect Customer Address Information

**Priority:** Must Have

Customer home and event venue addresses shall be accessible only to authorized parties with a legitimate booking-related need.

### FR-CUST-061 — Protect Authentication Information

**Priority:** Must Have

Customer authentication credentials and tokens shall be protected against unauthorized access.

### FR-CUST-062 — Handle Personal Data Safely

**Priority:** Must Have

Customer personal information shall be collected, processed, and retained according to approved privacy policies.

## 19. Customer Experience and Accessibility

### FR-CUST-063 — Clear Booking Workflow

**Priority:** Must Have

The customer booking workflow shall present the steps in an understandable sequence.

### FR-CUST-064 — Validation Feedback

**Priority:** Must Have

The system shall identify invalid or missing customer input.

### FR-CUST-065 — Loading and Submission Feedback

**Priority:** Must Have

The interface shall show when booking information is loading or being submitted.

### FR-CUST-066 — Responsive Customer Experience

**Priority:** Must Have

The customer web experience shall work across supported desktop and mobile browser sizes.

### FR-CUST-067 — Accessible Customer Interaction

**Priority:** Should Have

Customer-facing controls should support keyboard navigation, screen readers, and appropriate visual accessibility.

## 20. Customer Requirement Dependencies

| Dependency | Affected requirements |
|---|---|
| Authentication method | FR-CUST-001 to FR-CUST-005 |
| Account verification policy | FR-CUST-005, FR-CUST-008 |
| Provider approval policy | FR-CUST-010 to FR-CUST-014 |
| Service catalog | FR-CUST-015 to FR-CUST-019 |
| Staff assignment policy | FR-CUST-020 to FR-CUST-022 |
| Availability model | FR-CUST-023 to FR-CUST-027 |
| Location eligibility | FR-CUST-028 to FR-CUST-032 |
| Booking lifecycle | FR-CUST-033 to FR-CUST-043 |
| Notification integrations | FR-CUST-044 to FR-CUST-049 |
| Review policy | FR-CUST-050 to FR-CUST-052 |
| Payment gateway | FR-CUST-053 to FR-CUST-055 |
| Privacy and retention policy | FR-CUST-059 to FR-CUST-062 |

## 21. Customer Requirement Verification

Customer requirements should be verified through:

- Backend unit and integration tests.
- API authentication and authorization tests.
- Angular component and workflow tests.
- Flutter widget and integration tests.
- End-to-end booking tests.
- Accessibility tests.
- Security and privacy tests.
- User acceptance testing.

Important booking scenarios should include:

1. Successful booking creation.
2. Invalid service selection.
3. Ineligible provider selection.
4. Unavailable appointment selection.
5. Concurrent booking attempts.
6. Invalid appointment location.
7. Unauthorized booking access.
8. Successful cancellation.
9. Failed rescheduling with original appointment preserved.
10. Notification processing failure without corrupting booking state.

## 22. Related Documentation

- `technical/requirements/user-requirements.md`
- `technical/requirements/functional-requirements.md`
- `technical/requirements/booking-requirements.md`
- `technical/requirements/availability-requirements.md`
- `technical/domain/customer-domain.md`
- `technical/domain/service-catalog.md`
- `technical/domain/availability-and-scheduling.md`
- `technical/domain/booking-domain.md`
- `technical/domain/booking-lifecycle.md`
- `technical/domain/booking-locations.md`
- `technical/api/booking-endpoints.md`
- `technical/frontend/`
- `technical/mobile/`
- `technical/testing/`

## 23. Maintenance

Customer requirements should be reviewed when:

- Customer workflows change.
- New discovery or booking features are introduced.
- Authentication or verification policies change.
- Booking policies are approved or revised.
- Notification channels are introduced.
- Payment capabilities become part of the release scope.
- User acceptance testing identifies missing behavior.

Changes should be reflected in the functional requirements, API documentation, interface designs, and acceptance tests.

## 24. Baseline Principle

Customer requirements must describe observable behavior that customers can understand and verify.

Every approved customer requirement should have:

1. A clear customer goal.
2. Defined expected behavior.
3. Explicit acceptance criteria.
4. Appropriate authorization and privacy rules.
5. A verification method.

Deferred capabilities must not be presented as available customer functionality until they are implemented and approved for release.