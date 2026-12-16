# Business Rules

## 1. Purpose

This document defines the business rules governing Pellora's booking platform.

Business rules describe how the platform should behave regardless of whether a customer uses the Angular web application, Flutter mobile application, or another supported client.

The backend is the authoritative enforcement layer for these rules.

This document covers:

- User accounts and roles.
- Provider and staff management.
- Service catalog and pricing.
- Availability and scheduling.
- Booking creation and lifecycle.
- Booking locations.
- Cancellation and rescheduling.
- Notifications.
- Reviews and ratings.
- Payments and refunds.
- Data integrity and operational requirements.

## 2. Rule Classification

Business rules are classified into three categories.

| Classification | Meaning |
|---|---|
| Defined | Established project behavior or requirement |
| Proposed | Recommended behavior that requires confirmation |
| Pending decision | Requires a product, business, legal, or operational decision |

A proposed rule must not automatically be treated as a finalized business policy.

## 3. General Platform Rules

| ID | Rule | Classification |
|---|---|---|
| BR-001 | Pellora supports online booking of beauty, grooming, and wellness services. | Defined |
| BR-002 | Customers can discover services and providers. | Defined |
| BR-003 | Customers can select a service, provider, location, date, and time. | Defined |
| BR-004 | Providers can manage services, pricing, schedules, and bookings. | Defined |
| BR-005 | The backend is the source of truth for business rules. | Defined |
| BR-006 | Web and mobile clients use the same backend API. | Defined |
| BR-007 | Clients must not independently determine authoritative booking availability. | Defined |
| BR-008 | Business operations should preserve relevant booking and financial history. | Proposed |
| BR-009 | Administrative operations should follow explicit permissions. | Defined |

## 4. User and Account Rules

### 4.1 User Registration

- A user must have a valid account before accessing authenticated functionality.
- Account registration must validate required information.
- Duplicate accounts must be handled according to the selected account identity rules.
- Authentication credentials must be protected.
- Account verification requirements must be configurable according to product policy.

**Pending decisions:**
- Email verification requirements.
- Phone verification requirements.
- Supported login methods.
- Social login support.
- Account deletion and deactivation policies.

### 4.2 User Roles

Pellora recognizes the following primary user categories:

| Role | Responsibilities |
|---|---|
| Customer | Discovers services and manages bookings |
| Provider | Manages a service business and bookings |
| Staff | Performs services and manages assigned work |
| Administrator | Manages platform operations |

A user may have additional role-specific capabilities depending on the account model.

The backend must enforce role permissions and resource ownership.

### 4.3 Authorization

- Customers can access only their own private account and booking information.
- Providers can manage only authorized business resources.
- Staff access must be limited to assigned or explicitly permitted resources.
- Administrators can access platform operations according to assigned permissions.
- Frontend route guards must not replace backend authorization.
- Sensitive administrative actions must be auditable.

## 5. Customer Rules

Customers should be able to:

- Register and authenticate.
- Manage their profile.
- Discover providers and services.
- View service information.
- Check available appointment slots.
- Create bookings.
- View their bookings.
- Cancel eligible bookings.
- Request rescheduling where supported.
- Receive booking notifications.
- Submit reviews when eligible under the review policy.

Customer-specific rules:

| ID | Rule | Classification |
|---|---|---|
| BR-010 | Customers must be authenticated to create a booking. | Defined |
| BR-011 | Customers may view their own booking details. | Defined |
| BR-012 | Customers must not modify server-calculated booking prices. | Defined |
| BR-013 | Customers may cancel bookings subject to applicable policy. | Defined |
| BR-014 | Customers may review completed bookings if the review policy is enabled. | Proposed |
| BR-015 | Customers may manage notification preferences. | Proposed |

## 6. Provider Rules

Providers manage the services and operational resources offered through Pellora.

A provider may manage:

- Business profile.
- Business contact information.
- Service catalog.
- Service prices.
- Service durations.
- Staff members.
- Staff service assignments.
- Working schedules.
- Unavailable periods.
- Booking requests.
- Booking confirmations.
- Booking completion.

Provider rules:

| ID | Rule | Classification |
|---|---|---|
| BR-020 | Providers can manage their own business information. | Defined |
| BR-021 | Providers can manage services offered by their business. | Defined |
| BR-022 | Providers can manage authorized staff records. | Defined |
| BR-023 | Providers can manage business availability. | Defined |
| BR-024 | Providers can access bookings associated with their business. | Defined |
| BR-025 | Providers cannot access another provider's private business information without permission. | Defined |
| BR-026 | Provider approval requirements must be enforced before restricted public operations. | Proposed |

### 6.1 Provider Onboarding

Provider onboarding may include:

1. Account registration.
2. Business information submission.
3. Contact verification.
4. Service configuration.
5. Staff configuration.
6. Schedule configuration.
7. Required document submission.
8. Administrative review.
9. Activation.

The exact onboarding stages, verification requirements, and approval policy remain pending decisions.

## 7. Staff Rules

Staff members represent people who perform services for a provider.

Rules:

- Staff records must belong to a provider.
- Staff members may be assigned to one or more services offered by that provider.
- Staff availability must be considered when assigning bookings.
- Staff access must be restricted according to permissions.
- Deactivating staff must not silently delete historical bookings.
- Existing bookings involving inactive staff require an explicit operational decision.
- Staff schedules must not permit overlapping active bookings.

The exact staff account and login model remains subject to product decisions.

## 8. Service Catalog Rules

A service represents an offering that customers can book.

Each service may contain:

- Service name.
- Description.
- Category.
- Duration.
- Price.
- Images.
- Location eligibility.
- Assigned staff.
- Active or inactive state.

Rules:

- A service must belong to a provider.
- A service must have valid pricing and duration information before it can be booked.
- Only eligible services should appear in public discovery.
- Customers must see accurate service information before booking.
- The backend must validate service availability and eligibility during booking creation.
- Service updates must not silently rewrite historical booking information.
- Staff assignments must reference valid staff belonging to the same provider.

### 8.1 Service Categories

Categories organize services for customer discovery.

Examples include:

- Hair.
- Makeup.
- Skincare.
- Grooming.
- Spa and wellness.
- Nails.
- Bridal services.

The final category hierarchy and administrative management process remain configurable.

## 9. Pricing and Duration Rules

### 9.1 Pricing

- The backend must determine the authoritative service price.
- Customers must not be able to submit arbitrary payable amounts.
- Monetary values must use decimal-safe representations.
- Booking records should preserve the agreed price at booking time.
- Price changes must not silently modify existing bookings.
- Additional charges must be explicit and validated.

Potential pricing components include:

- Base service price.
- Location-related charges.
- Travel fees.
- Event fees.
- Discounts.
- Taxes.
- Other approved charges.

The applicability and calculation of these components remain subject to business policy.

### 9.2 Duration

- Every bookable service must have a valid duration.
- The backend determines the appointment interval.
- The end time must be later than the start time.
- Availability calculations must account for service duration.
- Any preparation or cleanup buffer must be included in scheduling rules where applicable.

The exact buffer policy has not been finalized.

## 10. Availability and Scheduling Rules

Availability determines when a service can be booked.

It may depend on:

- Provider working hours.
- Staff working hours.
- Staff service assignments.
- Unavailable periods.
- Existing bookings.
- Service duration.
- Location eligibility.
- Travel time, where applicable.
- Business-specific scheduling rules.

### 10.1 Availability Validation

- Available slots must be calculated using backend data.
- Availability displayed to customers is not a guarantee that a slot remains available.
- Availability must be revalidated when a booking is submitted.
- The system must handle simultaneous booking attempts safely.
- Active bookings must not create prohibited staff schedule overlaps.

### 10.2 Booking Intervals

Use half-open intervals:

```text
[start_time, end_time)
```

This allows one appointment to end at the exact time another begins, provided no additional buffer applies.

### 10.3 Concurrency

PostgreSQL should enforce the required booking conflict protection.

The proposed implementation uses:

- PostgreSQL `btree_gist`.
- An exclusion constraint.
- Staff identifiers.
- Booking time ranges.
- Active booking statuses.

The intended protection applies to overlapping active bookings assigned to the same staff member.

The exact handling of unassigned staff and provider-level capacity requires a separate scheduling policy.

## 11. Booking Rules

A booking represents a customer's request or confirmed appointment for a service.

A booking should preserve:

- Customer.
- Provider.
- Service.
- Assigned staff, if applicable.
- Start and end time.
- Booking location.
- Agreed price.
- Booking status.
- Relevant historical snapshots.

### 11.1 Booking Creation

A booking request must satisfy the following conditions:

1. The customer is authenticated.
2. The selected provider is eligible.
3. The selected service belongs to that provider.
4. The service is active and bookable.
5. The requested location is supported.
6. The requested time is valid.
7. The selected staff member is eligible, if staff selection applies.
8. Availability is revalidated.
9. The payable amount is calculated by the backend.
10. The booking is persisted safely.

### 11.2 Booking Statuses

Pellora uses these booking statuses:

| Status | Description |
|---|---|
| `requested` | Booking request submitted |
| `confirmed` | Booking accepted |
| `completed` | Service completed |
| `cancelled` | Booking cancelled |
| `no_show` | Customer did not attend or receive the service as expected |

The exact operational definition of `no_show` may require additional policy decisions.

### 11.3 Booking Transitions

The ordinary proposed lifecycle is:

```mermaid id="b5gk9x"
stateDiagram-v2
    [*] --> Requested
    Requested --> Confirmed
    Requested --> Cancelled
    Confirmed --> Completed
    Confirmed --> Cancelled
    Confirmed --> NoShow
```

Completed, cancelled, and no-show bookings are ordinarily terminal.

Any exceptional administrative correction must be explicitly authorized and audited.

### 11.4 Active Booking Conflicts

The following statuses generally block the associated staff time:

- `requested`
- `confirmed`

The following statuses ordinarily release the time:

- `cancelled`
- `completed`
- `no_show`

The exact treatment of expired requests requires a request-expiration policy.

## 12. Booking Location Rules

Pellora supports three booking location types:

| Location | Value |
|---|---|
| Provider studio or business | `at_provider` |
| Customer's home | `at_customer_home` |
| Event venue | `at_event_venue` |

Rules:

- The selected service must support the requested location.
- The provider must be eligible to serve the selected location.
- Required address information must be validated.
- Staff capabilities and travel constraints must be considered.
- The booking must preserve its location information as a historical snapshot.
- Private customer addresses must not be exposed through public provider listings.
- Device geolocation should be optional when manual address entry is supported.

Service-area boundaries, travel fees, and distance calculations remain pending decisions.

## 13. Cancellation Rules

Cancellation must follow the applicable booking policy.

General rules:

- A booking cancellation changes booking status to `cancelled`.
- Cancellation must preserve booking history.
- Cancellation must not delete the booking record.
- Cancelled bookings ordinarily release their reserved time.
- Cancellation must be authorized.
- Cancellation reasons may be recorded.
- Related notifications should be generated where appropriate.

The following policies have not been finalized:

- Free cancellation window.
- Cancellation deadlines.
- Cancellation fees.
- Customer cancellation restrictions.
- Provider cancellation rules.
- Automatic cancellation of unconfirmed requests.
- No-show fees.

## 14. Rescheduling Rules

Rescheduling changes an existing appointment's scheduled time or other permitted booking details.

Rules:

- Rescheduling must be authorized.
- The replacement time must be available.
- Availability must be checked again during the update.
- The original booking information should remain traceable.
- Pricing differences must be calculated by the backend.
- Failed rescheduling must not leave the booking in an inconsistent state.
- Relevant participants should be notified.

The final rescheduling strategy—updating the existing booking or creating a replacement booking—remains subject to implementation decisions.

## 15. Notification Rules

Notifications communicate important platform events.

Potential recipients include:

- Customers.
- Providers.
- Staff.
- Administrators.

Potential notification events include:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.
- Booking marked as no-show.
- Payment succeeded or failed.
- Refund initiated or completed.
- Important account security events.

Supported and planned communication channels:

| Channel | Status |
|---|---|
| In-app notifications | Planned |
| Push notifications through FCM | Planned |
| Email | Provider not selected |
| WhatsApp click-to-chat | Supported interaction approach |
| Automated WhatsApp messaging | Not part of the initial approach |

Rules:

- Notifications should be generated from authoritative backend events.
- Notification delivery must not determine booking status.
- Repeated events should not create uncontrolled duplicate notifications.
- Sensitive information should not be exposed in notification payloads.
- Users should be able to manage applicable notification preferences.
- Essential service and security communications may have different preference rules from promotional messages.

## 16. Reviews and Ratings Rules

Reviews allow customers to share feedback about completed services.

Proposed rules:

- Only eligible completed bookings can be reviewed.
- A review must be associated with a valid booking.
- A customer can submit at most one review per booking.
- Ratings use a defined numeric scale, initially proposed as 1–5.
- Reviews may be moderated.
- Published reviews may contribute to provider rating aggregates.
- Providers may be allowed to respond to reviews.

The following decisions remain pending:

- Review editing window.
- Review deletion policy.
- Moderation workflow.
- Provider response permissions.
- Rating calculation and rounding.
- Service-level versus provider-level ratings.
- Review visibility rules.

## 17. Payment Rules

Payment status must remain separate from booking status.

Rules:

- The backend calculates the payable amount.
- The backend validates payment results.
- Client-side payment success screens are not authoritative.
- Payment records must be associated with relevant bookings.
- Duplicate payment operations must be prevented.
- Refund operations must be separately recorded.
- Financial history must be preserved.
- Payment credentials must be protected.
- Refund amounts must not exceed the refundable amount.

Payment gateway, supported payment methods, payment timing, provider settlement, commission, taxes, and refund policies are not finalized.

## 18. Refund Rules

Refunds may be full or partial.

General rules:

- Refunds must reference an original payment.
- Refund eligibility must be calculated by the backend.
- Refund amounts must be validated.
- Duplicate refund requests must be prevented.
- Refund status must be tracked independently.
- Failed refunds must remain visible for recovery.
- Refund history must not be deleted when a booking is cancelled.

Refund policy details must be finalized before enabling real payment collection.

## 19. Data Integrity Rules

The platform must maintain consistency across business records.

Important rules include:

- Every booking must reference a valid customer.
- Every booking must reference a valid provider.
- Every booking must reference an eligible service.
- Staff assignments must belong to the relevant provider.
- Booking end time must be later than start time.
- Booking price must preserve the agreed amount.
- Payment records must reference valid financial operations.
- Refund totals must not exceed the refundable payment amount.
- Historical records must not be silently overwritten.
- Sensitive records must be protected by authorization rules.

PostgreSQL constraints and backend transaction management should enforce critical integrity requirements.

## 20. Time and Timezone Rules

Pellora should use consistent time handling.

Rules:

- Store timestamps in UTC.
- Use timezone-aware datetime values in the backend.
- Display appointment times in the relevant provider or business timezone.
- Default timezone: `Asia/Kolkata`.
- Interpret customer-selected local times using the relevant business timezone.
- Validate local time input before converting it to UTC.
- Preserve enough timezone context to interpret the original appointment correctly.

The application must avoid comparing naive and timezone-aware datetime values.

## 21. Security and Privacy Rules

- Authentication is required for protected operations.
- Authorization must be enforced by the backend.
- Users must not access unrelated private records.
- Customer addresses must remain private.
- Payment credentials must not be exposed to clients.
- Secrets must not be committed to repositories.
- Sensitive values must not appear in application logs.
- Administrative operations must follow least-privilege access.
- File access must be validated.
- External webhook events must be authenticated.
- Personal data should be collected only when necessary for the relevant business operation.

Applicable privacy and payment obligations must be reviewed for the jurisdictions in which Pellora operates.

## 22. Administrative Rules

Administrators may perform platform operations according to assigned permissions.

Potential capabilities include:

- User management.
- Provider approval.
- Provider suspension.
- Service category management.
- Booking support.
- Review moderation.
- Notification management.
- Financial review.
- Audit log access.
- Reporting.

Rules:

- Administrative actions must be permission-controlled.
- Sensitive actions should record the acting administrator.
- Administrative changes must preserve relevant history.
- Provider suspension must not silently delete existing bookings.
- Financial corrections must be traceable.
- Ordinary administrators must not be able to modify audit history without explicit privileged procedures.

Exact administrative roles and capabilities remain subject to product decisions.

## 23. Business Rule Enforcement

Business rules should be enforced at the appropriate backend layers.

| Layer | Responsibility |
|---|---|
| API validation | Validate incoming request data |
| Permission layer | Validate user access |
| Domain/service layer | Apply business rules |
| Database constraints | Protect data integrity |
| Background workers | Process asynchronous operations |
| Audit system | Preserve important operational history |

Angular and Flutter may provide early validation for usability.

However, client validation must never replace backend validation.

## 24. Rule Change Management

Business rules may evolve as Pellora's product and operations mature.

Changes should follow a controlled process:

1. Identify the affected business rule.
2. Document the proposed change.
3. Identify affected user roles and workflows.
4. Review database and API implications.
5. Review historical data implications.
6. Assess security and financial impact.
7. Update relevant domain documentation.
8. Implement backend enforcement.
9. Update web and mobile behavior.
10. Add or update tests.
11. Communicate relevant changes.
12. Deploy through the release process.

Changes to booking, pricing, payment, cancellation, and refund policies require particular care because they can affect existing customer commitments.

## 25. Open Business Decisions

The following decisions must be finalized before the corresponding capabilities are considered complete.

| Area | Open decision |
|---|---|
| Registration | Email and phone verification requirements |
| Authentication | Supported login methods |
| Provider onboarding | Verification and approval requirements |
| Staff | Account and login model |
| Service catalog | Final category hierarchy |
| Pricing | Discounts, taxes, fees, and pricing rules |
| Scheduling | Buffers, slot generation, and staff assignment |
| Location | Service areas, travel fees, and distance rules |
| Booking | Request expiration and confirmation policy |
| Cancellation | Deadlines, fees, and permitted initiators |
| Rescheduling | Update versus replacement strategy |
| No-show | Definition and consequences |
| Notifications | Required channels and preferences |
| Reviews | Editing, moderation, and visibility |
| Payments | Gateway and supported methods |
| Payment timing | Before confirmation, after confirmation, or another model |
| Refunds | Eligibility, calculation, and processing rules |
| Settlements | Provider payout and commission model |
| Administration | Final roles and permissions |

These decisions should be tracked as product requirements rather than assumed implementation details.

## 26. Related Documentation

- [Domain Overview](domain-overview.md)
- [Business Model](business-model.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Provider Onboarding](provider-onboarding.md)
- [Staff Management](staff-management.md)
- [Service Catalog](service-catalog.md)
- [Service Categories](service-categories.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Notifications Domain](notifications-domain.md)
- [Reviews and Ratings](reviews-and-ratings.md)
- [Payments and Refunds](payments-and-refunds.md)

---

**Document status:** Initial consolidated business rules.

**Important:** Defined rules reflect established Pellora requirements. Proposed rules and pending decisions must be reviewed and approved before being treated as finalized product behavior.