# Staff Management

## 1. Purpose

This document defines the staff management domain within Pellora.

Staff members are individuals who perform beauty, grooming, and wellness services on behalf of a provider.

Providers may operate independently or manage multiple staff members. Pellora must support both operating models while maintaining clear ownership, scheduling, and booking relationships.

This document covers:

- Staff profiles.
- Staff creation and management.
- Provider-staff relationships.
- Staff-service assignments.
- Staff availability.
- Staff working schedules.
- Staff booking assignments.
- Staff account access.
- Staff activation and deactivation.
- Staff-related business rules.

## 2. Staff Management Overview

Staff management allows providers to organize the people responsible for delivering their services.

A provider may have one or more staff members.

Each staff member belongs to a provider and may be assigned one or more services.

Staff availability and service assignments influence which appointment slots can be offered to customers.

```mermaid id="v8m2qx"
flowchart TD
    A["Provider"] --> B["Staff Management"]
    B --> C["Staff Profiles"]
    B --> D["Service Assignments"]
    B --> E["Working Schedules"]
    B --> F["Unavailable Periods"]
    B --> G["Booking Assignments"]

    C --> H["Staff Member"]
    D --> H
    E --> H
    F --> H
    G --> H
```

## 3. Staff and Provider Relationship

A staff member belongs to a provider.

The provider is responsible for managing the staff member's operational relationship with the business.

The relationship determines:

- Which provider owns the staff record.
- Which services the staff member can perform.
- Which schedules apply.
- Which bookings can be assigned.
- Which provider resources the staff member can access.

A staff member must not be associated with unrelated provider resources without an explicit supported relationship.

### 3.1 Provider Ownership

Every staff record must have a valid provider relationship.

The backend must validate provider ownership whenever staff information is created, retrieved, updated, or deleted.

A provider may manage only staff records associated with their own provider profile.

## 4. Staff Profile

A staff profile represents a person working for a provider.

Potential staff profile fields include:

| Field | Description |
|---|---|
| Staff ID | Unique staff identifier |
| Provider ID | Associated provider |
| Full name | Staff member's name |
| Profile image | Optional photograph |
| Contact number | Contact information |
| Email | Optional email address |
| Description | Optional professional introduction |
| Status | Staff operational status |
| Created at | Record creation timestamp |
| Updated at | Last update timestamp |

The final fields should reflect the provider's operational requirements.

### 4.1 Public Staff Information

Depending on product settings, customers may see:

- Staff name.
- Profile image.
- Professional description.
- Assigned services.
- Availability.

### 4.2 Private Staff Information

Private information may include:

- Personal contact details.
- Internal notes.
- Employment-related information.
- Administrative records.
- Login and authentication information.

Private information must be accessible only to authorized users.

## 5. Staff Creation

An authorized provider may create a staff profile.

A typical creation process includes:

1. Provider opens staff management.
2. Provider enters staff information.
3. Backend validates the request.
4. Backend associates the staff record with the provider.
5. Staff profile is created.
6. Provider configures service assignments.
7. Provider configures working schedules.
8. Staff becomes eligible for applicable scheduling operations.

Staff creation should not automatically create a login account unless the product explicitly supports that workflow.

## 6. Staff-Service Assignments

A staff member may perform one or more services.

A service may be performed by multiple staff members.

This creates a many-to-many business relationship between staff and services.

```mermaid id="f8g3ds"
erDiagram
    PROVIDER ||--o{ STAFF : manages
    PROVIDER ||--o{ SERVICE : offers
    STAFF ||--o{ STAFF_SERVICE : assigned
    SERVICE ||--o{ STAFF_SERVICE : available_to
```

### 6.1 Assignment Capabilities

Providers may be allowed to:

- Assign services to staff.
- Remove service assignments.
- View assigned services.
- Change staff eligibility.
- Manage service-specific assignments.

### 6.2 Assignment Validation

The backend must verify:

- Staff belongs to the provider.
- Service belongs to the same provider.
- Both records are eligible for assignment.
- The assignment does not violate business rules.

A provider must not assign staff from another provider to an unrelated service.

### 6.3 Service Eligibility

Only staff members assigned to a service should be considered eligible to perform that service when staff-specific assignment is required.

Availability calculations should use these assignments.

## 7. Staff Working Schedules

Each staff member may have an individual working schedule.

The schedule defines the periods during which the staff member is available for appointments.

### 7.1 Schedule Information

A schedule may include:

- Day of the week.
- Start time.
- End time.
- Effective date.
- Optional end date.
- Break periods.
- Schedule status.

Example:

| Day | Start | End |
|---|---|---|
| Monday | 09:00 | 17:00 |
| Tuesday | 09:00 | 17:00 |
| Wednesday | 09:00 | 17:00 |
| Thursday | 09:00 | 17:00 |
| Friday | 09:00 | 17:00 |
| Saturday | 10:00 | 16:00 |
| Sunday | Unavailable | Unavailable |

These values are examples only.

### 7.2 Provider Operating Hours

Staff schedules should be consistent with the provider's operating model.

A staff member should not be considered available outside applicable provider operating hours unless an explicit business rule permits it.

### 7.3 Schedule Changes

Providers may update staff schedules.

Schedule changes must not silently modify existing bookings.

If a schedule change conflicts with an existing appointment, the provider should receive appropriate operational feedback and resolve the affected booking through an explicit workflow.

## 8. Staff Unavailable Periods

Staff members may be unavailable during otherwise scheduled working hours.

Examples include:

- Personal leave.
- Holidays.
- Training.
- Breaks.
- Temporary absence.
- Other operational restrictions.

### 8.1 Unavailable Period Information

An unavailable period may contain:

| Field | Description |
|---|---|
| Staff ID | Associated staff member |
| Start timestamp | Beginning of unavailable period |
| End timestamp | End of unavailable period |
| Reason | Optional explanation |
| Created by | Authorized user who created the record |
| Created at | Record creation timestamp |

### 8.2 Availability Impact

Unavailable periods must be excluded from staff availability calculations.

The backend must validate date ranges and prevent invalid or contradictory scheduling data.

### 8.3 Existing Bookings

Creating an unavailable period that overlaps an existing booking should not silently cancel the appointment.

The provider must resolve affected bookings through the appropriate booking-management process.

## 9. Staff Availability

Staff availability represents the time when a staff member can perform a particular service.

It depends on multiple inputs:

- Provider operating hours.
- Staff working schedules.
- Staff-service assignments.
- Staff unavailable periods.
- Existing active bookings.
- Service duration.
- Scheduling constraints.

A staff member may be working but unavailable for a particular service if they are not assigned to perform it.

### 9.1 Availability Calculation

A simplified availability model is:

```text
Staff Availability
    = Provider Operating Hours
    ∩ Staff Working Hours
    ∩ Service Eligibility
    - Unavailable Periods
    - Existing Active Bookings
```

Additional rules may apply for service duration, buffers, travel time, and appointment locations.

### 9.2 Booking Conflict Prevention

Pellora must prevent overlapping active bookings for the same staff member.

The backend should perform availability validation inside the booking creation process.

PostgreSQL exclusion constraints using `btree_gist` should enforce the relevant scheduling conflict rule at the database level.

The initial blocking statuses are:

- `requested`
- `confirmed`

The exact set of blocking statuses should follow the finalized booking policy.

## 10. Staff Booking Assignment

Bookings may be assigned to staff members.

Assignment may happen through different workflows.

### 10.1 Customer-Selected Staff

The customer selects an eligible staff member during booking.

The backend validates that the selected staff member:

- Belongs to the selected provider.
- Is assigned to the service.
- Is operationally eligible.
- Is available for the requested appointment.

### 10.2 Provider-Assigned Staff

The customer selects the provider and service without selecting a staff member.

The provider assigns an eligible staff member through the booking management workflow.

The backend must validate staff eligibility and availability before accepting the assignment.

### 10.3 Automatic Assignment

Automatic assignment may be introduced in a future phase.

Potential assignment criteria include:

- Service eligibility.
- Staff availability.
- Existing workload.
- Provider preferences.
- Scheduling rules.

The assignment algorithm and priority rules must be defined before implementation.

### 10.4 Unassigned Bookings

If a provider allows bookings without an initial staff assignment, Pellora must define how those bookings consume scheduling capacity.

The system must not accidentally allow unlimited overlapping appointments merely because no staff member has been assigned.

## 11. Staff Booking Access

If staff login functionality is supported, staff members may access authorized appointment information.

Potential capabilities include:

- View assigned bookings.
- View appointment schedules.
- View relevant customer information.
- View assigned service details.
- Update permitted appointment progress.
- Receive appointment notifications.

Staff should not automatically inherit all provider permissions.

### 11.1 Booking Privacy

Staff access to customer information should be limited to the information required to deliver the assigned service.

A staff member should not gain access to unrelated provider bookings merely because they belong to the same provider.

## 12. Staff Login and Account Management

Staff profiles and user accounts are separate concepts.

A provider may create staff records without giving staff members direct access to Pellora.

If staff login is introduced, the platform must define:

- Account invitation.
- Account activation.
- Identity verification.
- Authentication.
- Staff-provider association.
- Permission assignment.
- Account suspension.
- Access revocation.

A staff login account must be linked to the correct staff profile.

The staff member must not be able to change their provider association through ordinary profile updates.

## 13. Staff Status and Lifecycle

Staff operational status determines whether a staff member can receive new assignments.

Potential statuses include:

| Status | Description |
|---|---|
| `active` | Eligible for permitted staff operations |
| `inactive` | Not currently eligible for new assignments |
| `suspended` | Access or operational participation restricted |
| `archived` | Retained for historical reference |

These values are proposed and should match the final implementation.

### 13.1 Staff Activation

An active staff member may be considered for eligible bookings when all required scheduling conditions are satisfied.

### 13.2 Staff Deactivation

When a staff member becomes inactive:

- They should not receive new eligible bookings.
- Their future availability should be excluded.
- Existing bookings should remain recorded.
- The provider should review affected appointments.
- Historical booking assignments should be preserved.

### 13.3 Staff Archival

Archived staff records should remain available for authorized historical and reporting purposes.

Archival should not destroy booking history.

## 14. Staff Removal and Provider Changes

Removing a staff member from active operations requires careful handling.

Potential business behavior includes:

- Deactivating the staff member.
- Removing future service assignments.
- Updating future availability.
- Reviewing upcoming bookings.
- Preserving completed appointment history.

A staff member should not be physically deleted if doing so would break historical booking references.

If staff-provider relationships can ever change, the platform must explicitly define how historical records and existing bookings retain their original provider context.

## 15. Staff Notifications

Staff members may receive notifications about:

- New booking assignments.
- Booking changes.
- Booking cancellations.
- Upcoming appointments.
- Schedule changes.
- Unavailable-period updates.

Notifications may use in-app, push, or email channels depending on account access and supported integrations.

Notification payloads should contain only the information necessary for the recipient.

## 16. Staff Domain Business Rules

### Ownership

- Every staff member must belong to a valid provider.
- Providers may manage only their own staff.
- Staff-provider relationships must be validated by the backend.

### Service assignments

- Staff can be assigned only to services belonging to their provider.
- Staff eligibility must be checked during booking.
- Inactive staff must not receive new eligible bookings.

### Scheduling

- Staff working schedules must be valid.
- Unavailable periods must be respected.
- Provider operating hours must be considered.
- Existing active bookings must block conflicting appointments.
- Scheduling timestamps must be timezone-aware.

### Booking assignments

- Assigned staff must belong to the booking's provider.
- Assigned staff must be eligible for the selected service.
- Staff must be available for the appointment.
- Concurrent booking requests must not create overlapping active bookings.

### Historical data

- Staff deactivation must not silently cancel bookings.
- Staff removal must preserve historical appointment references.
- Existing bookings should retain relevant staff and provider information.

### Authorization

- Staff access must be restricted to authorized resources.
- Staff cannot automatically manage provider-level settings.
- Staff cannot change their own permissions.
- Administrative operations require explicit privileges.

## 17. Staff Domain Events

Potential staff-related events include:

| Event | Description |
|---|---|
| `staff.created` | Staff profile created |
| `staff.updated` | Staff profile updated |
| `staff.activated` | Staff became active |
| `staff.deactivated` | Staff became inactive |
| `staff.archived` | Staff record archived |
| `staff.service_assigned` | Service assigned to staff |
| `staff.service_unassigned` | Service assignment removed |
| `staff.schedule_updated` | Working schedule changed |
| `staff.unavailable_period_created` | Unavailable period added |
| `staff.booking_assigned` | Booking assigned to staff |
| `staff.booking_unassigned` | Booking assignment removed |

These event names are illustrative and should follow the backend event conventions.

## 18. Staff Management Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Provider creates staff member | Staff associated with provider |
| Provider accesses own staff | Allowed |
| Provider accesses another provider's staff | Denied |
| Provider assigns eligible service | Assignment created |
| Provider assigns service from another provider | Rejected |
| Provider changes staff schedule | Schedule updated |
| Provider creates unavailable period | Affected availability blocked |
| Staff is inactive | New assignments prevented |
| Staff views assigned booking | Allowed if authorized |
| Staff views unrelated booking | Denied |
| Staff is deactivated with upcoming bookings | Existing bookings preserved |
| Staff assignment conflicts with existing booking | Rejected |
| Two concurrent bookings target same staff member | Conflict prevented |
| Staff login is revoked | Protected staff access denied |
| Archived staff appears in historical booking | Historical reference preserved |

Concurrency tests should use PostgreSQL when validating database-level scheduling constraints.

## 19. Related Documentation

- [Domain Overview](domain-overview.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Provider Domain](provider-domain.md)
- [Provider Onboarding](provider-onboarding.md)
- [Service Catalog](service-catalog.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Business Rules](business-rules.md)
- [Staff Endpoints](../api/staff-endpoints.md)
- [Availability Endpoints](../api/availability-endpoints.md)
- [Database Constraints and Integrity](../database/constraints-and-integrity.md)
- [Security Architecture](../security/security-architecture.md)

---

**Document status:** Initial staff management domain definition.

**Important:** Staff profiles, provider ownership, service assignments, and scheduling relationships are foundational concepts. Staff login, automatic assignment, multiple-provider staff relationships, and detailed staff permissions remain subject to product decisions.