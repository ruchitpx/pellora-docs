# Pellora Service Catalog Requirements

## 1. Purpose

This document defines the functional requirements for the Pellora service catalog.

The service catalog represents the beauty, grooming, and wellness services offered by providers through the platform.

It enables providers to maintain their service offerings and allows customers to discover, evaluate, and select eligible services for appointments.

The requirements cover:

- Service creation and management.
- Service categories.
- Service descriptions and images.
- Pricing and duration.
- Service availability.
- Staff eligibility.
- Supported appointment locations.
- Service publication and visibility.
- Historical booking consistency.
- Service catalog administration.

## 2. Scope

### 2.1 In Scope

The service catalog shall support:

- Provider-owned service records.
- Service creation and editing.
- Service activation and deactivation.
- Service categorization.
- Service descriptions.
- Service pricing.
- Service duration.
- Supported appointment locations.
- Staff-service assignments.
- Customer-facing service discovery.
- Service eligibility validation.
- Historical service information preservation.

### 2.2 Deferred or Conditional Scope

The following capabilities may be introduced later:

- Service packages.
- Service bundles.
- Add-on services.
- Promotional pricing.
- Discounts and coupons.
- Dynamic pricing.
- Membership-based pricing.
- Advanced service recommendations.
- Service-specific customer reviews.
- Multiple pricing tiers.

These capabilities require separate product and business approval.

## 3. Service Catalog Concepts

### 3.1 Service

A service is an offering that a provider makes available to customers through Pellora.

Examples may include:

- Haircut.
- Hair styling.
- Facial.
- Makeup.
- Manicure.
- Pedicure.
- Grooming.
- Wellness treatment.

Each service belongs to a provider and contains information required for discovery, pricing, scheduling, and booking.

### 3.2 Service Category

A category groups related services to make discovery and navigation easier.

Examples:

- Hair.
- Skin care.
- Makeup.
- Nails.
- Grooming.
- Wellness.

The final category hierarchy is a product decision.

### 3.3 Service Provider

A service provider is the business or professional responsible for offering and delivering a service.

A service must be associated with the correct provider.

### 3.4 Staff Assignment

A service may be assigned to one or more eligible staff members belonging to the same provider.

Staff assignment contributes to availability and booking eligibility.

### 3.5 Service Location

A service may be offered at one or more supported appointment locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Location eligibility must be validated by the backend.

## 4. Requirement Identification

Service catalog requirements use the following identifier format:

`FR-SERVICE-<NUMBER>`

Example:

`FR-SERVICE-001` — Create a service.

### Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Required for the agreed release |
| Should Have | Important capability |
| Could Have | Optional enhancement |
| Won't Have Now | Deferred from current scope |

Requirements are proposed until reviewed and approved.

## 5. Service Creation

### FR-SERVICE-001 — Create Service

**Priority:** Must Have

The system shall allow authorized providers to create services belonging to their business.

Acceptance criteria:

- Provider authorization is verified.
- Required service information is provided.
- Service name is validated.
- Price is valid.
- Duration is valid.
- Category is valid where required.
- Supported appointment locations are specified.
- The service is associated with the correct provider.
- Invalid service submissions are rejected with understandable errors.

### FR-SERVICE-002 — Validate Service Name

**Priority:** Must Have

The system shall validate service names.

Acceptance criteria:

- Service names cannot be empty.
- Supported length limits are enforced.
- Unsupported or invalid input is rejected.
- Duplicate-name handling follows the approved provider policy.

### FR-SERVICE-003 — Add Service Description

**Priority:** Should Have

The system should allow providers to add descriptions for their services.

Acceptance criteria:

- Description length is validated.
- Content is safely rendered in customer-facing interfaces.
- Unsupported content is handled appropriately.
- Public visibility follows service publication rules.

### FR-SERVICE-004 — Associate Service with Provider

**Priority:** Must Have

Every service shall belong to an identifiable provider.

Acceptance criteria:

- Provider ownership is established during creation.
- Providers cannot assign services to unrelated businesses.
- Service retrieval verifies provider ownership.
- Customer discovery respects provider eligibility.

## 6. Service Information Management

### FR-SERVICE-005 — View Provider Services

**Priority:** Must Have

The system shall allow providers to view services belonging to their business.

### FR-SERVICE-006 — View Service Details

**Priority:** Must Have

The system shall allow authorized users to retrieve service details.

Provider-facing details may include:

- Service identifier.
- Service name.
- Description.
- Category.
- Price.
- Duration.
- Status.
- Supported locations.
- Staff assignments.
- Images, where supported.

Customer-facing details shall expose only information intended for public viewing.

### FR-SERVICE-007 — Update Service Information

**Priority:** Must Have

The system shall allow providers to update permitted service information.

Acceptance criteria:

- Provider ownership is verified.
- Updated fields are validated.
- Changes are persisted consistently.
- Historical booking information remains preserved.
- Changes affecting future booking eligibility are applied according to policy.

### FR-SERVICE-008 — Manage Service Images

**Priority:** Could Have

The system may allow providers to associate images with services.

Acceptance criteria:

- Supported formats are validated.
- File size restrictions are enforced.
- Images are associated with the correct service.
- Upload permissions are checked.
- Image access follows configured visibility rules.
- Unsafe files are rejected.

### FR-SERVICE-009 — Manage Service Instructions

**Priority:** Could Have

The system may allow providers to maintain service-specific instructions.

Potential instructions include:

- Preparation requirements.
- Service limitations.
- Customer guidance.
- Relevant delivery information.

Instructions must be presented clearly and should not expose internal provider-only information to customers.

## 7. Service Categories

### FR-SERVICE-010 — View Service Categories

**Priority:** Must Have

The system shall allow customers and providers to view available service categories where relevant.

### FR-SERVICE-011 — Assign Service Category

**Priority:** Must Have

The system shall allow providers to associate services with valid platform categories.

Acceptance criteria:

- Selected categories exist.
- Inactive categories cannot be used for new publication unless explicitly allowed.
- Category ownership and permissions are enforced.
- Service-category relationships remain consistent.

### FR-SERVICE-012 — Manage Platform Categories

**Priority:** Should Have

The system should provide authorized administrators with category-management capabilities.

Potential operations:

- Create category.
- Update category.
- Activate category.
- Deactivate category.
- Reorder categories.
- Manage category hierarchy.

Providers must not modify restricted platform-level categories.

### FR-SERVICE-013 — Browse Services by Category

**Priority:** Should Have

The system should allow customers to browse services within a selected category.

Acceptance criteria:

- Only eligible services are returned.
- Results reflect provider publication status.
- Inactive services are excluded from new booking options.
- Results can be paginated where necessary.

### FR-SERVICE-014 — Search Services

**Priority:** Should Have

The system should support searching for services by supported search criteria.

Potential criteria:

- Service name.
- Service description.
- Category.
- Provider name.

Search must respect publication and provider eligibility rules.

## 8. Pricing Requirements

### FR-SERVICE-015 — Configure Service Price

**Priority:** Must Have

The system shall allow providers to define the price of their services.

Acceptance criteria:

- Price is a valid monetary value.
- Negative prices are rejected.
- Precision and rounding follow currency rules.
- Currency is clearly represented.
- The backend stores and calculates monetary values safely.

### FR-SERVICE-016 — Display Service Price

**Priority:** Must Have

The system shall display applicable service prices to customers before booking submission.

Acceptance criteria:

- The displayed price reflects the current eligible service price.
- Currency is visible or unambiguously established.
- Additional charges, if supported, are communicated.
- The customer can review the price before submitting a booking.

### FR-SERVICE-017 — Update Service Price

**Priority:** Must Have

The system shall allow authorized providers to update service prices.

Acceptance criteria:

- Provider ownership is verified.
- The new price is validated.
- Future booking operations use the updated price according to effective-time rules.
- Existing bookings retain their historical price.

### FR-SERVICE-018 — Preserve Booking Price

**Priority:** Must Have

The system shall preserve the applicable service price as part of the booking record or booking snapshot.

Acceptance criteria:

- Historical bookings retain their original price.
- Later service price changes do not silently rewrite booking records.
- Booking price is determined by the backend.
- Financial values are not calculated using floating-point arithmetic.

### FR-SERVICE-019 — Support Additional Charges

**Priority:** Could Have

The system may support additional charges associated with a service.

Potential examples:

- Travel charges.
- Location-related charges.
- Optional extras.

Additional charges must be transparent and included in the authoritative booking price calculation.

The calculation model requires business approval.

## 9. Service Duration Requirements

### FR-SERVICE-020 — Configure Service Duration

**Priority:** Must Have

The system shall allow providers to define expected service duration.

Acceptance criteria:

- Duration is positive.
- Supported duration units are consistent.
- Invalid duration values are rejected.
- Duration is available to the scheduling system.

### FR-SERVICE-021 — Display Service Duration

**Priority:** Must Have

The system shall display expected service duration to customers.

### FR-SERVICE-022 — Update Service Duration

**Priority:** Must Have

The system shall allow authorized providers to update service duration.

Acceptance criteria:

- Provider ownership is verified.
- Updated duration is validated.
- Future availability calculations use the applicable duration.
- Existing bookings retain their original appointment duration.

### FR-SERVICE-023 — Calculate Appointment End Time

**Priority:** Must Have

The backend shall calculate appointment end time using authoritative service duration and applicable scheduling rules.

The client must not be trusted to determine the authoritative appointment duration.

### FR-SERVICE-024 — Support Scheduling Buffers

**Priority:** Could Have

The system may support buffers before or after services.

Potential use cases:

- Preparation time.
- Cleaning time.
- Travel time.
- Equipment setup.

Buffer configuration and whether it belongs to the service, staff schedule, or provider policy require approval.

## 10. Service Availability and Eligibility

### FR-SERVICE-025 — Activate Service

**Priority:** Must Have

The system shall allow authorized providers to activate eligible services.

Acceptance criteria:

- Provider is eligible to offer services.
- Required service information is valid.
- Category requirements are satisfied.
- Location configuration is valid.
- Staff eligibility rules are satisfied where applicable.

### FR-SERVICE-026 — Deactivate Service

**Priority:** Must Have

The system shall allow providers to deactivate services.

Acceptance criteria:

- Deactivated services are excluded from new booking options.
- Existing bookings remain preserved.
- Service history is retained.
- Deactivation does not silently cancel appointments.

### FR-SERVICE-027 — Control Service Publication

**Priority:** Must Have

The system shall control whether a service is visible to customers.

Acceptance criteria:

- Only eligible services are publicly discoverable.
- Provider eligibility is checked.
- Inactive services are excluded from normal discovery.
- Administrative restrictions are enforced.

### FR-SERVICE-028 — Validate Service Eligibility During Booking

**Priority:** Must Have

The backend shall validate service eligibility when a booking is submitted.

Validation includes:

- Service existence.
- Provider ownership.
- Service activation status.
- Provider eligibility.
- Supported appointment location.
- Staff assignment where required.
- Applicable scheduling restrictions.

### FR-SERVICE-029 — Handle Service Changes with Existing Bookings

**Priority:** Must Have

The system shall preserve existing booking information when service details change.

Examples:

- Price changes must not rewrite historical booking prices.
- Duration changes must not silently change existing appointment times.
- Service deactivation must not silently cancel existing appointments.
- Service category changes must not invalidate historical booking records.

## 11. Staff-Service Assignment

### FR-SERVICE-030 — Assign Staff to Service

**Priority:** Must Have

The system shall allow authorized providers to assign staff members to services.

Acceptance criteria:

- Staff belong to the same provider.
- Service belongs to the provider.
- Staff is eligible.
- Duplicate assignments are handled appropriately.
- Assignment changes are recorded where required.

### FR-SERVICE-031 — Remove Staff Assignment

**Priority:** Must Have

The system shall allow authorized providers to remove staff assignments.

Acceptance criteria:

- Provider ownership is verified.
- The assignment is removed or deactivated.
- Existing bookings preserve their historical staff assignment.
- Future booking eligibility reflects the change.

### FR-SERVICE-032 — View Eligible Staff for Service

**Priority:** Must Have

The system shall provide eligible staff information to the booking and availability workflows.

Eligibility must consider:

- Provider relationship.
- Staff status.
- Service assignment.
- Applicable staff schedule.
- Existing active bookings.

### FR-SERVICE-033 — Handle Services Without Explicit Staff Assignment

**Priority:** Pending Decision

The system must follow an approved policy for services that do not have an explicit staff assignment.

Possible approaches:

- Require a staff member for every bookable service.
- Allow provider-level capacity.
- Assign staff automatically.
- Allow manual assignment by the provider.

The chosen approach must be reflected in availability and booking validation.

## 12. Appointment Location Requirements

### FR-SERVICE-034 — Configure Supported Locations

**Priority:** Must Have

The system shall allow providers to configure supported appointment location types for their services.

Defined values:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### FR-SERVICE-035 — Validate Location Eligibility

**Priority:** Must Have

The backend shall validate that the selected service supports the requested appointment location.

### FR-SERVICE-036 — Display Supported Locations

**Priority:** Must Have

The system shall communicate supported appointment locations to customers before booking submission.

### FR-SERVICE-037 — Handle Location-Specific Restrictions

**Priority:** Should Have

The system should support location-specific eligibility restrictions.

Potential restrictions:

- Provider service area.
- Staff capabilities.
- Travel limitations.
- Venue requirements.
- Location-specific charges.

The final location policy and geographic model require approval.

## 13. Service Discovery and Customer Experience

### FR-SERVICE-038 — Browse Published Services

**Priority:** Must Have

The system shall allow customers to browse eligible published services.

Acceptance criteria:

- Only active services are included.
- Provider eligibility is considered.
- Relevant categories are displayed.
- Price and duration are available where configured.

### FR-SERVICE-039 — View Service Provider

**Priority:** Must Have

The system shall identify the provider offering a selected service.

### FR-SERVICE-040 — Compare Service Information

**Priority:** Could Have

The system may allow customers to compare relevant service information across providers.

Potential comparison fields:

- Price.
- Duration.
- Location options.
- Provider information.
- Ratings, when supported.

### FR-SERVICE-041 — Show Service Unavailability

**Priority:** Must Have

The system shall communicate when a service cannot currently be booked.

Potential reasons:

- Service inactive.
- Provider unavailable.
- No eligible staff.
- No available appointment slots.
- Location not supported.

Internal business details should not be unnecessarily exposed.

### FR-SERVICE-042 — Handle Service Removal from Discovery

**Priority:** Must Have

The system shall remove services from new booking discovery when they become ineligible.

Existing bookings must remain accessible according to authorization and retention rules.

## 14. Catalog Administration

### FR-SERVICE-043 — Review Service Listings

**Priority:** Should Have

The system should support authorized administrative review of service listings.

### FR-SERVICE-044 — Moderate Service Content

**Priority:** Could Have

The system may allow authorized administrators to moderate inappropriate or policy-violating service information.

### FR-SERVICE-045 — Restrict Administrative Actions

**Priority:** Must Have

Administrative service-management operations shall require explicit permissions.

### FR-SERVICE-046 — Audit Service Changes

**Priority:** Must Have

Important service changes shall be traceable.

Potential events:

- Service creation.
- Service update.
- Price change.
- Duration change.
- Activation.
- Deactivation.
- Category assignment.
- Staff assignment changes.

## 15. Data and Integrity Requirements

### FR-SERVICE-047 — Unique Service Identification

**Priority:** Must Have

Each service shall have a stable identifier.

### FR-SERVICE-048 — Maintain Provider-Service Relationship

**Priority:** Must Have

Every service shall maintain a valid relationship with its provider.

### FR-SERVICE-049 — Validate Service Relationships

**Priority:** Must Have

The system shall reject invalid relationships between services, providers, categories, and staff assignments.

### FR-SERVICE-050 — Preserve Historical Service Information

**Priority:** Must Have

The system shall preserve relevant service information associated with historical bookings.

A booking should retain an appropriate snapshot of:

- Service name.
- Price.
- Duration.
- Provider identity.
- Staff assignment, where applicable.
- Appointment location.

### FR-SERVICE-051 — Maintain Consistent Monetary Values

**Priority:** Must Have

Service prices shall use decimal-safe monetary representation.

The backend shall apply consistent currency and rounding rules.

### FR-SERVICE-052 — Maintain Consistent Time Values

**Priority:** Must Have

Service duration and appointment time calculations shall be consistent across the backend, web application, and mobile application.

Appointment timestamps are stored in UTC and displayed in the applicable business timezone, with Asia/Kolkata as the default.

## 16. Service Catalog Security

### FR-SERVICE-053 — Enforce Provider Ownership

**Priority:** Must Have

Providers shall only create, update, activate, or deactivate services belonging to their own business.

### FR-SERVICE-054 — Restrict Public Service Data

**Priority:** Must Have

Customer-facing service responses shall only include information approved for public visibility.

### FR-SERVICE-055 — Validate Uploaded Content

**Priority:** Must Have

Service images and uploaded content shall follow the platform's file upload security requirements.

### FR-SERVICE-056 — Prevent Unauthorized Price Modification

**Priority:** Must Have

Customers and unauthorized users shall not be able to modify authoritative service prices.

### FR-SERVICE-057 — Protect Historical Booking Records

**Priority:** Must Have

Service catalog changes shall not allow unauthorized modification of historical booking information.

## 17. Service Catalog User Experience

### FR-SERVICE-058 — Clear Service Information

**Priority:** Must Have

Service information shall be presented in a consistent and understandable format.

### FR-SERVICE-059 — Service Form Validation

**Priority:** Must Have

Provider service forms shall validate required fields and display understandable errors.

### FR-SERVICE-060 — Confirm Service Changes

**Priority:** Should Have

The system should communicate the result of service creation, update, activation, and deactivation operations.

### FR-SERVICE-061 — Responsive Catalog Interface

**Priority:** Must Have

Service catalog interfaces shall work across supported web screen sizes.

### FR-SERVICE-062 — Accessible Catalog Interface

**Priority:** Should Have

Customer and provider service catalog interfaces should support accessible navigation and readable content.

## 18. Service Catalog Requirement Dependencies

| Dependency | Affected requirements |
|---|---|
| Provider ownership model | FR-SERVICE-001 to FR-SERVICE-009 |
| Category model | FR-SERVICE-010 to FR-SERVICE-014 |
| Pricing policy | FR-SERVICE-015 to FR-SERVICE-019 |
| Duration and scheduling policy | FR-SERVICE-020 to FR-SERVICE-024 |
| Service publication policy | FR-SERVICE-025 to FR-SERVICE-029 |
| Staff assignment model | FR-SERVICE-030 to FR-SERVICE-033 |
| Location model | FR-SERVICE-034 to FR-SERVICE-037 |
| Customer discovery | FR-SERVICE-038 to FR-SERVICE-042 |
| Administrative permissions | FR-SERVICE-043 to FR-SERVICE-046 |
| Database model | FR-SERVICE-047 to FR-SERVICE-052 |
| Security and file storage | FR-SERVICE-053 to FR-SERVICE-057 |

## 19. Service Catalog Requirement Verification

Requirements should be verified through:

- Backend model and validation tests.
- Service API tests.
- Provider ownership tests.
- Category relationship tests.
- Price and duration validation tests.
- Staff assignment tests.
- Availability integration tests.
- Booking snapshot tests.
- Angular component tests.
- End-to-end service management tests.
- Security tests.
- User acceptance testing.

Important test scenarios include:

1. Creating a valid service.
2. Rejecting invalid service prices.
3. Rejecting invalid durations.
4. Assigning a valid category.
5. Preventing unauthorized service updates.
6. Updating service pricing without changing historical bookings.
7. Deactivating a service with existing appointments.
8. Assigning eligible staff.
9. Rejecting staff from another provider.
10. Rejecting unsupported appointment locations.
11. Excluding inactive services from customer discovery.
12. Preserving historical service information.

## 20. Open Decisions

The following service catalog decisions require approval:

| Decision | Consideration |
|---|---|
| Category hierarchy | Flat or nested categories |
| Category management | Platform-managed or provider-managed |
| Service publication | Immediate or approval-based |
| Price model | Fixed price or configurable pricing |
| Currency | Supported currencies and default |
| Duration | Allowed units and maximum duration |
| Buffers | Service-level or staff-level buffers |
| Add-ons | Whether services can include optional extras |
| Packages | Whether bundled services are supported |
| Staff assignment | Mandatory or optional |
| Location options | Provider, customer home, event venue |
| Service areas | Geographic eligibility and travel limits |
| Service images | Limits, formats, moderation |
| Service changes | Effective-time and existing-booking policy |
| Discounts | Whether promotional pricing is supported |

## 21. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/business-requirements.md`
- `technical/requirements/customer-requirements.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/availability-requirements.md`
- `technical/domain/service-catalog.md`
- `technical/domain/service-categories.md`
- `technical/domain/pricing-and-duration.md`
- `technical/domain/staff-management.md`
- `technical/domain/availability-and-scheduling.md`
- `technical/domain/booking-domain.md`
- `technical/api/service-endpoints.md`
- `technical/api/staff-endpoints.md`
- `technical/api/availability-endpoints.md`
- `technical/database/database-schema.md`
- `technical/security/file-upload-security.md`

## 22. Maintenance

Service catalog requirements should be reviewed when:

- New service types are introduced.
- Category structures change.
- Pricing rules change.
- Duration or scheduling rules change.
- Staff assignment policies change.
- Appointment location options expand.
- Service publication policies change.
- Service packages or add-ons are introduced.

Approved changes should be reflected in domain documentation, database design, API specifications, frontend workflows, and acceptance tests.

## 23. Baseline Principle

The service catalog must provide a consistent relationship between provider offerings, service information, pricing, duration, staff eligibility, and appointment locations.

Every approved service catalog requirement should have:

1. A clear business purpose.
2. Defined provider ownership.
3. Validated service information.
4. Explicit booking eligibility rules.
5. Historical data preservation.
6. Testable acceptance criteria.

The backend remains authoritative for service eligibility, pricing, duration, and booking validation.