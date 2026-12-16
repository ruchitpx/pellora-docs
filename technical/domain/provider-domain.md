# Provider Domain

## 1. Purpose

This document defines the provider domain within Pellora.

A provider is a business or independent professional that offers beauty, grooming, or wellness services through the platform.

Providers represent the supply side of Pellora's marketplace. They publish services, manage business information, configure availability, coordinate staff, and handle customer bookings.

This document describes provider responsibilities, profile management, service ownership, operational workflows, and provider-related business rules.

## 2. Provider Overview

A provider represents an entity that offers one or more bookable services.

Examples include:

- Beauty salons.
- Hair studios.
- Makeup artists.
- Grooming professionals.
- Wellness professionals.
- Independent beauty specialists.

A provider may operate independently or manage a team of staff members.

Providers use Pellora to establish an online presence and manage appointment operations.

## 3. Provider Lifecycle

A typical provider lifecycle includes:

```mermaid
flowchart TD
    A["Provider Registration"] --> B["Create Provider Profile"]
    B --> C["Complete Business Information"]
    C --> D["Configure Business Location"]
    D --> E["Create Services"]
    E --> F["Configure Pricing and Duration"]
    F --> G["Add Staff if Applicable"]
    G --> H["Configure Availability"]
    H --> I["Complete Onboarding Requirements"]
    I --> J["Become Eligible for Bookings"]
    J --> K["Manage Customer Bookings"]
```

The exact onboarding and activation process depends on Pellora's provider approval policy.

## 4. Provider Account and Profile

A provider profile represents the business or professional identity displayed on Pellora.

It is distinct from the underlying authenticated user account.

A user may manage a provider profile through an authorized relationship.

### 4.1 Provider Profile Information

A provider profile may contain:

| Attribute | Description |
|---|---|
| Provider ID | Unique provider identifier |
| Business name | Public provider name |
| Description | Business introduction |
| Profile image | Provider profile image |
| Contact email | Business contact email |
| Contact phone | Business contact number |
| Business address | Primary business address |
| Business timezone | Timezone used for scheduling |
| Categories | Types of services offered |
| Status | Provider operational status |
| Created at | Profile creation timestamp |
| Updated at | Last profile update timestamp |

The final profile schema should reflect actual product requirements.

### 4.2 Public and Private Information

Provider information should be classified according to its intended visibility.

**Public information may include:**

- Business name.
- Description.
- Public contact information.
- Business location.
- Services.
- Service prices.
- Public gallery images.
- Supported appointment locations.

**Private information may include:**

- Internal administrative notes.
- Verification documents.
- Sensitive account information.
- Internal operational records.
- Private business configuration.

Private information must not be exposed through public provider discovery endpoints.

## 5. Provider Business Models

Pellora should support different provider operating structures.

### 5.1 Independent Provider

An independent provider operates without additional staff.

The provider manages:

- Their own services.
- Their own pricing.
- Their own availability.
- Their own bookings.

The provider may also personally perform the services.

### 5.2 Multi-Staff Provider

A provider manages a team of staff members.

The provider may manage:

- Staff profiles.
- Staff service assignments.
- Individual working schedules.
- Unavailable periods.
- Appointment assignments.

A booking may be associated with a particular staff member.

### 5.3 Flexible Staff Assignment

Some providers may prefer to let customers select a staff member.

Others may prefer to assign staff after receiving a booking request.

Pellora should support the applicable assignment model without assuming that every provider requires customer-selected staff.

## 6. Provider Registration

Provider registration establishes the relationship between a user account and a provider profile.

The process may include:

1. User authentication or account registration.
2. Provider registration request.
3. Business name and contact information.
4. Business category selection.
5. Business address.
6. Service location preferences.
7. Additional verification information, if required.
8. Provider profile creation.

The provider registration workflow should prevent unauthorized users from creating or managing provider resources.

## 7. Provider Verification and Approval

Provider verification may be used to establish marketplace trust.

Potential verification requirements include:

- Identity information.
- Business details.
- Contact verification.
- Business address.
- Professional credentials, where relevant.
- Supporting documents.

Provider approval requirements have not been finalized.

If an approval workflow is introduced, provider statuses may include:

| Status | Description |
|---|---|
| `pending` | Awaiting review or activation |
| `active` | Eligible for permitted provider operations |
| `rejected` | Registration was not approved |
| `suspended` | Provider access is restricted |
| `inactive` | Provider is not currently operating |

These values are proposed and should be aligned with the implemented provider lifecycle.

The backend must determine whether a provider is eligible to receive new bookings.

## 8. Provider Service Management

Providers own and manage their service catalog.

A provider may create multiple services.

Each service belongs to one provider and contains information needed for customer discovery and booking.

### 8.1 Service Management Capabilities

Providers may be allowed to:

- Create services.
- Update service descriptions.
- Assign categories.
- Set prices.
- Configure durations.
- Define supported locations.
- Assign eligible staff.
- Activate services.
- Deactivate services.

### 8.2 Service Ownership

A provider can manage only services associated with their provider profile.

The backend must validate ownership for every service operation.

A provider must not be able to update another provider's service by changing a service identifier in the request.

### 8.3 Service Changes and Existing Bookings

Service updates should not silently modify existing bookings.

For example:

- Changing a service price should not automatically change an existing booking's price.
- Changing service duration should not silently alter an already-confirmed appointment.
- Deactivating a service should not automatically cancel existing bookings.

Bookings should preserve the relevant historical service information.

## 9. Provider Pricing Responsibilities

Providers are responsible for maintaining accurate service pricing.

A service may define:

- Base price.
- Service duration.
- Additional pricing information, if supported.
- Location-specific pricing, if introduced.
- Promotional pricing, if supported.

The backend must validate and calculate the price used by a booking.

Prices should use decimal-safe representations rather than floating-point arithmetic.

The pricing model should remain extensible without assuming that all providers use identical pricing structures.

## 10. Provider Location Management

A provider may maintain one or more business locations depending on the supported product model.

A location may include:

- Location name.
- Address.
- City.
- State.
- Postal code.
- Country.
- Geographic coordinates.
- Contact information.
- Operating hours.
- Location status.

Location management should support services delivered at provider premises.

It should also support the distinction between provider locations and customer or event locations.

### 10.1 Service Location Support

Providers may offer services at:

- Their own premises.
- Customer homes.
- Event venues.

The supported location types are:

| Value | Meaning |
|---|---|
| `at_provider` | Service delivered at provider location |
| `at_customer_home` | Service delivered at customer home |
| `at_event_venue` | Service delivered at an event venue |

A provider may support one or multiple location types.

### 10.2 Location Restrictions

Future product rules may include:

- Provider service areas.
- Maximum travel distance.
- Location-based availability.
- Travel charges.
- Geographic restrictions.

These rules must be explicitly defined before they affect booking eligibility.

## 11. Provider Staff Management

Providers may manage staff members who perform services.

A staff member belongs to a provider.

Providers may:

- Add staff.
- Update staff details.
- Activate or deactivate staff.
- Assign services.
- Configure staff availability.
- Review assigned bookings.

Staff permissions and operational responsibilities are described in:

`technical/domain/staff-management.md`

### 11.1 Staff-Service Assignments

A staff member may perform one or more services.

A service may be assigned to multiple staff members.

These relationships determine which staff members are eligible for a particular booking.

### 11.2 Staff Deactivation

When a staff member becomes inactive:

- They should not receive new eligible assignments.
- Existing bookings should remain available for operational review.
- The provider should be able to resolve affected appointments.
- Historical staff-booking relationships should be preserved.

Deactivating staff must not silently cancel existing customer bookings.

## 12. Provider Availability Management

Providers are responsible for maintaining scheduling information.

Availability may depend on:

- Provider operating hours.
- Staff working schedules.
- Service duration.
- Existing bookings.
- Unavailable periods.
- Appointment location.
- Scheduling restrictions.

A provider may configure general business hours, while staff members may have individual schedules.

The backend calculates bookable availability from these inputs.

### 12.1 Provider Operating Hours

Operating hours represent the normal periods during which a provider accepts appointments.

They may vary by:

- Day of the week.
- Business location.
- Staff member.
- Service.
- Date-specific exceptions.

### 12.2 Unavailable Periods

Providers may configure periods when appointments cannot be accepted.

Examples include:

- Holidays.
- Business closures.
- Maintenance periods.
- Staff leave.
- Special events.

Unavailable periods must be considered during availability calculation.

### 12.3 Timezone Handling

Provider scheduling should use the provider's configured business timezone.

The default business timezone is Asia/Kolkata.

Timestamps should be stored in UTC and converted appropriately for display and scheduling operations.

## 13. Provider Booking Management

Providers manage bookings associated with their own business.

Potential capabilities include:

- View booking requests.
- View upcoming appointments.
- Review booking details.
- Confirm eligible requests.
- Complete appointments.
- Mark eligible appointments as no-show.
- Cancel appointments according to policy.
- Review booking history.

### 13.1 Booking Ownership

Providers may access only bookings associated with their provider profile.

A provider must not access another provider's private customer bookings.

### 13.2 Booking Status Management

The initial booking statuses are:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Providers may perform only the status transitions permitted by the booking lifecycle.

The backend must validate the current status, provider ownership, permissions, and business rules.

### 13.3 Booking Details

Provider-facing booking information may include:

- Booking reference.
- Customer details required for service delivery.
- Selected service.
- Assigned staff.
- Appointment date and time.
- Appointment location.
- Price information.
- Customer notes, where supported.
- Current status.

Customer personal information should be limited to what the provider needs to fulfill the appointment.

## 14. Provider Notifications

Providers may receive notifications about operational events.

Examples include:

- New booking request.
- Booking confirmation.
- Booking cancellation.
- Rescheduling request.
- Upcoming appointment.
- Staff-related scheduling updates.

Potential channels include:

- In-app notifications.
- Push notifications.
- Email.
- WhatsApp click-to-chat.

Notification delivery is separate from booking state.

A failed notification must not silently reverse a valid booking operation.

## 15. Provider Business Performance

Provider dashboards may offer operational insights.

Potential metrics include:

- Total bookings.
- Upcoming bookings.
- Completed appointments.
- Cancelled appointments.
- No-show appointments.
- Popular services.
- Staff utilization.
- Booking trends.
- Customer activity.

Financial reporting may be introduced when the payment and revenue models are finalized.

Reports should use consistent booking definitions and should not expose unrelated provider information.

## 16. Provider Account and Profile Status

Provider account status and provider profile status should be treated as related but distinct concepts.

For example:

- The user account may be active while the provider profile is pending approval.
- A provider profile may be suspended while the underlying user account remains available for other permitted activities.
- A staff member may be inactive while the provider remains active.

The backend should evaluate all relevant statuses before permitting provider operations.

## 17. Provider Domain Business Rules

### Ownership

- Every provider-managed resource must have a valid provider relationship.
- Providers may manage only their own resources.
- Staff records must belong to the correct provider.
- Bookings must be associated with the correct provider.

### Service management

- Providers may manage only their own services.
- Service prices must be validated by the backend.
- Service duration must be valid.
- Inactive services must not be available for new bookings.
- Existing bookings must preserve historical service details.

### Staff management

- Staff must belong to a provider.
- Staff-service assignments must be valid.
- Inactive staff must not receive new eligible assignments.
- Existing bookings must be handled explicitly when staff availability changes.

### Availability

- Provider schedules must be considered during booking.
- Unavailable periods must block affected slots.
- Staff availability must be respected.
- Existing active bookings must prevent conflicting appointments.
- Availability must be revalidated when creating bookings.

### Booking management

- Providers may manage only their own bookings.
- Booking transitions must follow defined rules.
- Customer information must be access-controlled.
- Cancellation and rescheduling must follow the applicable policies.

## 18. Provider Domain Events

The provider domain may generate events consumed by other platform components.

| Event | Description |
|---|---|
| `provider.registered` | Provider registration created |
| `provider.profile_updated` | Provider profile changed |
| `provider.activated` | Provider became active |
| `provider.suspended` | Provider was suspended |
| `provider.location_updated` | Provider location changed |
| `provider.service_created` | Provider created a service |
| `provider.service_updated` | Provider updated a service |
| `provider.service_deactivated` | Provider deactivated a service |
| `provider.staff_added` | Staff member added |
| `provider.availability_updated` | Provider scheduling information changed |

These event names are illustrative.

Event payloads should contain only the information required by downstream consumers.

## 19. Provider Domain Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Provider creates a profile | Profile created |
| Provider updates own profile | Update allowed |
| Provider updates another provider's profile | Denied |
| Provider creates a service | Service created under own provider |
| Provider updates another provider's service | Denied |
| Provider deactivates a service | New bookings prevented |
| Provider adds staff | Staff associated with provider |
| Provider assigns eligible service to staff | Assignment allowed |
| Provider assigns unrelated staff to another provider | Denied |
| Provider updates working hours | Schedule updated |
| Provider creates an unavailable period | Affected availability blocked |
| Provider views own bookings | Allowed |
| Provider views another provider's bookings | Denied |
| Provider confirms eligible booking | Status updated |
| Provider confirms cancelled booking | Rejected |
| Provider becomes suspended | Restricted operations blocked |
| Provider deactivates staff with existing bookings | Existing bookings preserved for resolution |

Tests should cover authorization, business validation, scheduling, concurrent booking creation, and historical data consistency.

## 20. Related Documentation

- [Domain Overview](domain-overview.md)
- [Business Model](business-model.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Provider Onboarding](provider-onboarding.md)
- [Staff Management](staff-management.md)
- [Service Catalog](service-catalog.md)
- [Service Categories](service-categories.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Business Rules](business-rules.md)
- [Provider Endpoints](../api/provider-endpoints.md)
- [Staff Endpoints](../api/staff-endpoints.md)

---

**Document status:** Initial provider domain definition.

**Important:** This document describes the intended provider responsibilities and business relationships. Provider verification requirements, multi-location support, staff access policies, commercial arrangements, and detailed operational workflows remain subject to product decisions.