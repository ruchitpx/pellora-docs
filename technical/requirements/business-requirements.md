# Pellora Business Requirements

## 1. Purpose

This document defines the business requirements for Pellora, an online booking platform for beauty, grooming, and wellness services.

Business requirements describe the outcomes the platform must achieve to support its business model, customers, service providers, and platform operations.

They establish the business context for:

- Product scope and priorities.
- Customer and provider workflows.
- Service discovery and booking.
- Provider business management.
- Appointment scheduling.
- Platform administration.
- Future monetization and integrations.

This document focuses on business expectations rather than detailed technical implementation.

## 2. Business Overview

Pellora is designed to connect customers with service providers offering beauty, grooming, and wellness services.

The platform enables customers to discover services and request appointments while allowing providers to manage their business information, service offerings, staff, availability, and bookings.

Pellora acts as a shared platform between customers and providers.

The initial product direction is to establish a reliable online booking experience through the web application, followed by the Flutter mobile application.

## 3. Business Objectives

The primary business objectives are:

### BR-OBJ-001 — Simplify Service Booking

**Priority:** Must Have

Pellora shall provide customers with a convenient way to discover services and request appointments.

Expected outcomes:

- Customers can browse eligible services.
- Customers can compare relevant provider information.
- Customers can view available appointment slots.
- Customers can submit booking requests.
- Customers can manage eligible bookings.

### BR-OBJ-002 — Support Provider Business Operations

**Priority:** Must Have

Pellora shall help service providers manage their business information and appointment operations.

Expected outcomes:

- Providers can manage business profiles.
- Providers can maintain service catalogs.
- Providers can manage staff.
- Providers can configure availability.
- Providers can review and manage bookings.

### BR-OBJ-003 — Improve Scheduling Reliability

**Priority:** Must Have

Pellora shall reduce appointment conflicts and improve scheduling consistency.

Expected outcomes:

- Availability reflects relevant business and staff schedules.
- Existing active appointments are considered.
- Booking requests are validated before confirmation.
- Concurrent booking conflicts are prevented.
- Booking history remains consistent.

### BR-OBJ-004 — Support Multiple Appointment Locations

**Priority:** Must Have

Pellora shall support eligible services at different appointment locations.

Expected outcomes:

- Customers can select a provider location where supported.
- Customers can request services at their home where supported.
- Customers can request services at an event venue where supported.
- Providers can define supported location types.

### BR-OBJ-005 — Improve Communication

**Priority:** Should Have

Pellora should provide relevant updates to customers and providers.

Expected outcomes:

- Important booking events can trigger notifications.
- Users can review relevant notification information.
- Notification failures can be monitored.
- Communication channels can be extended over time.

### BR-OBJ-006 — Establish a Scalable Platform

**Priority:** Should Have

Pellora should establish an architecture that can support additional providers, customers, bookings, and capabilities.

Expected outcomes:

- Shared backend business logic.
- Consistent web and mobile API behavior.
- Maintainable application components.
- Extensible integration architecture.
- Reliable database operations.

## 4. Business Stakeholders

| Stakeholder | Business interest |
|---|---|
| Customers | Discover and book services |
| Service providers | Manage business and appointments |
| Staff members | Deliver assigned services |
| Platform administrators | Maintain platform operations |
| Product stakeholders | Define product scope and priorities |
| Technical team | Deliver and maintain the platform |
| External service providers | Support communication and future integrations |

Stakeholder responsibilities and approval authority should be formally established as the project progresses.

## 5. Business Model Requirements

### BR-MODEL-001 — Provider-Based Service Offering

**Priority:** Must Have

Pellora shall support providers offering services through the platform.

Business rules:

- Each service belongs to an identifiable provider.
- Providers manage their own eligible service offerings.
- Customers can discover services from eligible providers.
- Service information must remain associated with its owning business.

### BR-MODEL-002 — Customer-to-Provider Booking

**Priority:** Must Have

Pellora shall support appointment bookings between customers and providers.

Business rules:

- A booking identifies the customer.
- A booking identifies the provider.
- A booking references an eligible service.
- A booking contains appointment date and time information.
- A booking follows the defined lifecycle.

### BR-MODEL-003 — Provider Staff Support

**Priority:** Must Have

Pellora shall allow providers to manage staff associated with their business.

Business rules:

- Staff belong to a provider.
- Staff may be assigned to eligible services.
- Staff schedules contribute to appointment availability.
- Staff access is restricted according to permissions.

### BR-MODEL-004 — Multiple Service Locations

**Priority:** Must Have

Pellora shall support multiple appointment location types.

Defined location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Business rules:

- A service must support the selected location.
- Provider eligibility must be checked.
- Required location information must be captured.
- Location-related scheduling restrictions must be considered where configured.

### BR-MODEL-005 — Future Monetization Support

**Priority:** Deferred

The platform architecture should allow future business models involving payments and provider monetization.

Potential future capabilities include:

- Online payment collection.
- Provider commissions.
- Subscription plans.
- Refund management.
- Provider settlements.

These capabilities are not finalized business commitments.

## 6. Customer Business Requirements

### BR-CUST-001 — Customer Account Ownership

**Priority:** Must Have

Each customer shall have an account or identity that allows the platform to associate bookings and personal information with the correct person.

### BR-CUST-002 — Service Discovery

**Priority:** Must Have

Customers shall be able to discover services offered by eligible providers.

### BR-CUST-003 — Transparent Service Information

**Priority:** Must Have

Customers shall be able to review relevant service information before submitting a booking.

Information may include:

- Service name.
- Description.
- Price.
- Duration.
- Provider.
- Supported appointment locations.

### BR-CUST-004 — Booking Visibility

**Priority:** Must Have

Customers shall be able to review the status and details of their own bookings.

### BR-CUST-005 — Booking Control

**Priority:** Must Have

Customers shall be able to perform permitted booking operations, including cancellation and, when supported, rescheduling.

### BR-CUST-006 — Privacy Protection

**Priority:** Must Have

Customer personal information and appointment details shall only be available to authorized users and services.

## 7. Provider Business Requirements

### BR-PROV-001 — Provider Identity

**Priority:** Must Have

Each provider shall have an identifiable business profile associated with the appropriate account.

### BR-PROV-002 — Provider Business Management

**Priority:** Must Have

Providers shall be able to maintain their business information and public-facing profile.

### BR-PROV-003 — Service Ownership

**Priority:** Must Have

Providers shall control the services associated with their own business, subject to platform rules.

### BR-PROV-004 — Pricing Management

**Priority:** Must Have

Providers shall be able to configure permitted service prices.

Business rules:

- Prices must be valid monetary values.
- The backend determines authoritative booking prices.
- Historical booking prices should remain preserved.
- Currency and rounding conventions must be consistent.

### BR-PROV-005 — Service Duration Management

**Priority:** Must Have

Providers shall be able to define service durations.

Business rules:

- Duration must be valid and positive.
- Appointment end times are derived using trusted service duration and applicable scheduling rules.
- Service duration changes should not silently alter existing bookings.

### BR-PROV-006 — Staff Management

**Priority:** Must Have

Providers shall be able to manage staff associated with their business.

### BR-PROV-007 — Business Schedule Management

**Priority:** Must Have

Providers shall be able to configure operating hours and staff schedules.

### BR-PROV-008 — Booking Oversight

**Priority:** Must Have

Providers shall be able to review and manage bookings associated with their business according to their permissions.

## 8. Booking Business Requirements

### BR-BOOK-001 — Valid Booking

**Priority:** Must Have

Every accepted booking shall reference valid customer, provider, service, and appointment information.

### BR-BOOK-002 — Booking Lifecycle

**Priority:** Must Have

Bookings shall follow a controlled lifecycle.

Defined statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Invalid transitions shall be rejected.

### BR-BOOK-003 — Booking Availability

**Priority:** Must Have

A booking shall only be accepted when the selected appointment is eligible and available under the applicable scheduling rules.

### BR-BOOK-004 — Conflict Prevention

**Priority:** Must Have

The platform shall prevent overlapping active bookings for the same staff member.

The intended database protection uses a PostgreSQL exclusion constraint with `btree_gist`.

### BR-BOOK-005 — Booking History

**Priority:** Must Have

Important booking changes shall remain traceable.

Booking records shall not be silently deleted merely because an appointment is cancelled or a provider changes service information.

### BR-BOOK-006 — Historical Price Preservation

**Priority:** Must Have

The price associated with an accepted booking shall be preserved as historical booking information.

A later change to the provider's current service price must not silently rewrite the historical booking price.

### BR-BOOK-007 — Appointment Time Consistency

**Priority:** Must Have

Booking dates and times shall be handled consistently across the platform.

Business rules:

- Appointment timestamps are stored in UTC.
- Appointment times are displayed in the relevant business timezone.
- Asia/Kolkata is the default business timezone.
- Timezone conversions must preserve the intended appointment instant.

## 9. Availability and Scheduling Business Requirements

### BR-AVAIL-001 — Business Operating Hours

**Priority:** Must Have

Provider availability shall respect configured business operating hours.

### BR-AVAIL-002 — Staff Working Hours

**Priority:** Must Have

Staff availability shall respect individual working schedules.

### BR-AVAIL-003 — Existing Appointment Restrictions

**Priority:** Must Have

Existing active appointments shall block conflicting staff availability.

The statuses `requested` and `confirmed` generally block appointment intervals.

### BR-AVAIL-004 — Unavailable Periods

**Priority:** Must Have

Providers shall be able to record unavailable periods for relevant business or staff schedules.

### BR-AVAIL-005 — Service Eligibility

**Priority:** Must Have

A staff member shall only be considered eligible for a service when the applicable assignment and business rules permit it.

### BR-AVAIL-006 — Location Eligibility

**Priority:** Must Have

Availability calculations shall consider supported appointment locations and applicable provider restrictions.

### BR-AVAIL-007 — Availability Revalidation

**Priority:** Must Have

Availability must be revalidated when a booking is created or rescheduled.

Displaying a slot as available must not guarantee that it remains available until a booking is submitted.

## 10. Provider Onboarding Business Requirements

### BR-ONBOARD-001 — Provider Registration

**Priority:** Must Have

Eligible users shall be able to submit provider registration information.

### BR-ONBOARD-002 — Provider Information Validation

**Priority:** Must Have

Provider information shall be validated before it is used for relevant platform operations.

### BR-ONBOARD-003 — Provider Approval

**Priority:** Should Have

The platform should support an approval process if provider verification is required.

The final approval workflow and eligibility criteria require product approval.

### BR-ONBOARD-004 — Provider Eligibility

**Priority:** Must Have

Only providers eligible under platform policy should appear as available for new bookings.

## 11. Notification Business Requirements

### BR-NOTIFY-001 — Booking Event Communication

**Priority:** Must Have

Relevant booking lifecycle events should generate appropriate communication for affected participants.

### BR-NOTIFY-002 — Notification Channel Support

**Priority:** Should Have

The platform should support multiple notification channels over time.

Current direction:

| Channel | Business status |
|---|---|
| In-app notifications | Core notification direction |
| Push notifications | FCM planned |
| Email | Provider not selected |
| WhatsApp | Click-to-chat initially |

### BR-NOTIFY-003 — Accurate Delivery Information

**Priority:** Must Have

The platform shall distinguish notification processing from confirmed delivery.

For example:

- Accepting a push request does not prove the device displayed it.
- Creating an email request does not prove the recipient received it.
- Opening a WhatsApp link does not prove a message was sent.

### BR-NOTIFY-004 — Notification Preferences

**Priority:** Should Have

The platform should support user notification preferences where applicable.

Mandatory operational or security messages may require different handling from optional promotional messages.

## 12. Reviews and Reputation Business Requirements

### BR-REVIEW-001 — Review Eligibility

**Priority:** Could Have

The platform may allow customers to review eligible completed bookings.

### BR-REVIEW-002 — Authentic Reviews

**Priority:** Could Have

Reviews should be associated with legitimate customer and booking records.

### BR-REVIEW-003 — Review Moderation

**Priority:** Could Have

Authorized administrators should be able to manage inappropriate or policy-violating reviews.

### BR-REVIEW-004 — Provider Reputation

**Priority:** Could Have

The platform may display aggregated ratings based on eligible published reviews.

The rating scale, editing rules, moderation process, and publication policy require approval.

## 13. Payment and Refund Business Requirements

Payment capabilities are future scope.

### BR-PAY-001 — Payment Gateway Support

**Priority:** Deferred

The platform should be capable of integrating an approved payment gateway in a future release.

### BR-PAY-002 — Payment Verification

**Priority:** Deferred

Payment success shall be determined through trusted backend verification rather than relying solely on client-side confirmation.

### BR-PAY-003 — Refund Management

**Priority:** Deferred

The platform may support eligible full or partial refunds according to an approved refund policy.

### BR-PAY-004 — Separate Booking and Payment Status

**Priority:** Deferred

Booking status and payment status shall be maintained as separate business concepts.

For example, a booking may be cancelled while its refund remains pending.

### BR-PAY-005 — Financial Record Integrity

**Priority:** Deferred

Payment and refund records shall preserve transaction history and prevent unauthorized modification.

Payment timing, gateway selection, commissions, settlements, and refund eligibility remain undecided.

## 14. Administrative Business Requirements

### BR-ADMIN-001 — Platform Governance

**Priority:** Must Have

The platform shall provide authorized administrative capabilities for operational governance.

### BR-ADMIN-002 — Account Oversight

**Priority:** Should Have

Administrators should be able to review and manage eligible customer and provider accounts.

### BR-ADMIN-003 — Service Category Governance

**Priority:** Should Have

Administrators should be able to manage platform-level service categories.

### BR-ADMIN-004 — Booking Oversight

**Priority:** Should Have

Administrators should be able to review booking activity for support and operational purposes.

### BR-ADMIN-005 — Auditability

**Priority:** Must Have

Important administrative and business actions shall be traceable through appropriate audit records.

### BR-ADMIN-006 — Least-Privilege Administration

**Priority:** Must Have

Administrative capabilities shall be restricted according to approved roles and responsibilities.

## 15. Business Data and Reporting Requirements

### BR-DATA-001 — Consistent Business Records

**Priority:** Must Have

Business records shall maintain valid relationships between customers, providers, staff, services, and bookings.

### BR-DATA-002 — Historical Record Preservation

**Priority:** Must Have

Important historical information shall remain available according to approved retention policies.

### BR-DATA-003 — Operational Reporting

**Priority:** Should Have

The platform should support reporting on important operational activities.

Potential reporting areas:

- Total bookings.
- Booking status distribution.
- Provider activity.
- Service popularity.
- Customer activity.
- Cancellation patterns.
- No-show patterns.
- Notification processing.

### BR-DATA-004 — Privacy-Aware Reporting

**Priority:** Must Have

Reports shall avoid unnecessary exposure of personal information.

Aggregated reporting should be preferred when individual-level information is not required.

## 16. Business Rules and Policy Dependencies

Several business requirements depend on decisions that have not yet been finalized.

| Policy area | Decisions required |
|---|---|
| Customer accounts | Registration, verification, account recovery |
| Provider onboarding | Required information, verification, approval |
| Staff operations | Login model, permissions, assignment |
| Service catalog | Categories, eligibility, publication |
| Pricing | Currency, discounts, additional charges |
| Scheduling | Buffers, staff assignment, travel time |
| Booking | Confirmation, expiration, booking limits |
| Cancellation | Deadlines, fees, cancellation authority |
| Rescheduling | Eligibility, price adjustments, history |
| No-show | Definition, recording authority, consequences |
| Notifications | Channels, preferences, reminder timing |
| Reviews | Eligibility, scale, moderation |
| Payments | Gateway, payment timing, methods |
| Refunds | Eligibility, partial refunds, processing |
| Monetization | Commission, subscription, settlement |
| Administration | Roles, approval authority, support procedures |

These policies should be approved by the appropriate product stakeholders before dependent functionality is finalized.

## 17. Business Scope by Release

### 17.1 Initial Web Pilot

The initial web pilot should focus on establishing the core service-booking model.

Indicative scope:

- Customer account access.
- Provider registration and profile management.
- Provider discovery.
- Service catalog management.
- Staff management.
- Availability management.
- Booking creation.
- Booking lifecycle operations.
- Basic notification capabilities.
- Administrative oversight.

The final pilot scope requires approval.

### 17.2 Mobile Application

The Flutter mobile application follows the initial web pilot.

Its business objective is to extend the agreed customer and provider workflows to mobile users while using the shared backend.

### 17.3 Future Business Capabilities

Future business capabilities may include:

- Online payment collection.
- Refund processing.
- Provider commission management.
- Provider settlement.
- Maps and location services.
- Advanced analytics.
- Additional communication integrations.
- Subscription-based provider offerings.

These are opportunities for future product development, not confirmed initial release commitments.

## 18. Business Success Indicators

Pellora should evaluate business progress using measurable indicators.

Potential indicators include:

| Business area | Example indicator |
|---|---|
| Customer acquisition | Registered customers |
| Provider acquisition | Active providers |
| Service discovery | Service detail views |
| Booking conversion | Successful bookings relative to booking attempts |
| Booking reliability | Booking conflict and failure rates |
| Provider engagement | Active provider usage |
| Customer engagement | Returning customers |
| Appointment operations | Completed and cancelled bookings |
| Communication | Notification processing outcomes |
| Service quality | Eligible customer ratings |

Metrics should have documented definitions, calculation methods, and reporting periods before being used for business decisions.

## 19. Business Constraints and Assumptions

### 19.1 Constraints

- Pellora uses a centralized Django REST API.
- Angular and Flutter clients share backend business logic.
- PostgreSQL is the primary database.
- The initial release prioritizes the web application.
- Mobile follows the initial web pilot.
- Booking operations must preserve scheduling integrity.
- External integrations require secure and maintainable interfaces.

### 19.2 Assumptions

- Customers book services offered by providers.
- Providers manage their own business information and service offerings.
- Providers may manage multiple staff members.
- Services have defined prices and durations.
- Appointments may use different supported location types.
- The backend remains authoritative for booking and availability rules.
- Appointment timestamps are stored in UTC and displayed using the relevant business timezone.

## 20. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/functional-requirements.md`
- `technical/requirements/user-requirements.md`
- `technical/domain/business-model.md`
- `technical/domain/business-rules.md`
- `technical/domain/booking-domain.md`
- `technical/domain/booking-lifecycle.md`
- `technical/domain/availability-and-scheduling.md`
- `technical/domain/pricing-and-duration.md`
- `technical/domain/payments-and-refunds.md`
- `technical/api/`
- `technical/database/`

## 21. Maintenance

Business requirements should be reviewed whenever:

- The business model changes.
- A new provider or customer capability is introduced.
- Booking policies are revised.
- Monetization decisions are approved.
- A new integration changes business operations.
- Release scope changes.
- Stakeholders approve new business objectives.

Changes should be reflected in functional requirements, domain documentation, technical specifications, and acceptance criteria.

## 22. Baseline Principle

Business requirements define the outcomes Pellora must support to operate as a service-booking platform.

They should guide technical and product decisions without prematurely fixing unresolved business policies.

Every approved business requirement should be traceable to:

1. A business objective.
2. One or more user needs.
3. Functional requirements.
4. Relevant domain rules.
5. Implementation and acceptance evidence.