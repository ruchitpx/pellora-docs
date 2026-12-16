# Service Catalog

## 1. Purpose

This document defines the service catalog domain within Pellora.

The service catalog represents the beauty, grooming, and wellness services offered by providers through the platform.

Customers use the catalog to discover services, compare offerings, view pricing and duration, and select services for booking.

Providers use service management functionality to create and maintain their offerings.

This document covers:

- Service definitions.
- Provider-service relationships.
- Service categories.
- Service descriptions and images.
- Pricing and duration references.
- Supported booking locations.
- Staff-service assignments.
- Service availability.
- Service activation and deactivation.
- Service discovery and booking eligibility.

## 2. Service Catalog Overview

A service represents a bookable offering provided by a business or independent professional.

Examples include:

- Haircut.
- Hair coloring.
- Hair styling.
- Facial.
- Makeup.
- Manicure.
- Pedicure.
- Massage.
- Grooming.
- Spa treatment.

The catalog connects providers, services, categories, staff, pricing, and availability.

```mermaid
flowchart TD
    A["Provider"] --> B["Service Catalog"]
    B --> C["Service Categories"]
    B --> D["Services"]
    D --> E["Pricing and Duration"]
    D --> F["Supported Locations"]
    D --> G["Staff Assignments"]
    D --> H["Service Images"]
    D --> I["Service Availability"]
    I --> J["Customer Booking"]
```

## 3. Service Ownership

Every provider-managed service must belong to a provider.

The provider owns the service configuration and is responsible for maintaining its information.

The backend must enforce service ownership for all provider management operations.

A provider must not be able to:

- Modify another provider's service.
- Change another provider's service price.
- Assign staff belonging to another provider.
- Activate or deactivate another provider's service.
- Access private service management information without authorization.

Platform administrators may have separate permissions for managing service categories and moderation.

## 4. Service Information

A service may contain the following information:

| Field | Description |
|---|---|
| Service ID | Unique service identifier |
| Provider ID | Provider offering the service |
| Category ID | Associated service category |
| Name | Service name |
| Description | Detailed service information |
| Price | Customer-facing service price |
| Duration | Expected appointment duration |
| Images | Associated service images |
| Supported locations | Permitted booking location types |
| Status | Service operational status |
| Created at | Creation timestamp |
| Updated at | Last modification timestamp |

The final schema should reflect actual implementation requirements.

## 5. Service Creation

Providers should be able to create services through their management interface.

A typical workflow is:

1. Provider opens service management.
2. Provider selects create service.
3. Provider enters service information.
4. Provider selects a category.
5. Provider configures price and duration.
6. Provider selects supported booking locations.
7. Provider optionally assigns eligible staff.
8. Backend validates the service.
9. Service is saved.
10. Provider activates the service when eligible.

The backend must validate all submitted information.

## 6. Service Categories

Categories organize services into meaningful groups.

Examples include:

- Hair.
- Skin care.
- Makeup.
- Nails.
- Massage.
- Grooming.
- Wellness.

Categories help customers browse and discover relevant offerings.

### 6.1 Category Information

A category may contain:

| Field | Description |
|---|---|
| Category ID | Unique identifier |
| Name | Category display name |
| Description | Optional category description |
| Parent category | Optional parent category |
| Image | Optional category image |
| Display order | Ordering preference |
| Status | Active or inactive |

### 6.2 Category Hierarchy

Pellora may support hierarchical categories.

For example:

```text
Beauty
├── Hair
│   ├── Haircut
│   ├── Hair Coloring
│   └── Hair Styling
├── Skin Care
│   ├── Facial
│   └── Skin Treatment
└── Makeup
    ├── Party Makeup
    └── Bridal Makeup

Wellness
├── Massage
└── Spa Treatments
```

The exact category hierarchy should be defined as the catalog evolves.

### 6.3 Category Management

Platform administrators may manage categories through authorized administrative functionality.

Potential operations include:

- Create category.
- Update category.
- Activate category.
- Deactivate category.
- Reorder categories.
- Manage parent-child relationships.

Deactivating a category should not silently delete services or historical booking references associated with it.

## 7. Service Description and Images

Providers should be able to explain what customers receive when booking a service.

Service descriptions may include:

- Service overview.
- Included activities.
- Expected results.
- Preparation instructions.
- Important restrictions.
- Additional information.

### 7.1 Service Images

Services may have associated images.

Images should:

- Represent the actual offering.
- Follow supported file formats.
- Respect upload size limits.
- Pass file validation.
- Be stored through the configured storage integration.
- Follow the platform's image moderation and content policies.

Images should not be treated as proof of provider verification.

## 8. Pricing and Duration

Each service requires pricing and duration information sufficient for booking.

### 8.1 Pricing

The service price represents the provider's configured charge for the offering.

Potential pricing models include:

- Fixed price.
- Starting price.
- Price range.
- Custom quotation.

The initial implementation may support a simpler fixed-price model.

All monetary values must use decimal-safe representations.

Floating-point arithmetic must not be used for financial calculations.

### 8.2 Duration

Service duration represents the expected time required to perform the service.

Duration influences appointment scheduling and availability calculations.

The backend should validate that duration is positive and within supported limits.

### 8.3 Historical Price and Duration

Existing bookings should preserve the price and duration that applied when the booking was created.

Updating a service must not silently rewrite historical booking details.

See [Pricing and Duration](pricing-and-duration.md) for detailed business rules.

## 9. Supported Booking Locations

A service may be offered at one or more supported locations.

Pellora initially defines these booking location types:

| Value | Description |
|---|---|
| `at_provider` | Customer visits provider premises |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Provider visits an event venue |

A service's supported locations must be validated during booking creation.

For example, a provider may offer a facial service at their studio and at customer homes but not at event venues.

Location support may influence:

- Provider eligibility.
- Staff availability.
- Travel requirements.
- Customer address collection.
- Service pricing.
- Appointment scheduling.

The exact travel, distance, and location-based pricing policies remain to be defined.

## 10. Staff-Service Assignment

Providers may restrict services to selected staff members.

For example:

- A hair stylist may perform haircuts and styling.
- A makeup artist may perform makeup services.
- A massage therapist may perform massage services.

The service catalog must support staff eligibility where staff-specific assignment is enabled.

The backend must ensure that staff and service belong to the same provider.

Service assignment and staff availability are separate conditions. A staff member must satisfy both before being considered bookable.

## 11. Service Availability

A service may be active but not currently bookable.

Bookability depends on:

- Provider operational status.
- Service operational status.
- Supported booking location.
- Eligible staff.
- Staff working schedules.
- Provider operating hours.
- Existing active bookings.
- Unavailable periods.
- Service duration.
- Applicable scheduling rules.

A service should not be shown as available merely because its status is active.

The backend must calculate availability using the relevant scheduling data.

## 12. Service Status and Lifecycle

A service may have an operational lifecycle.

Potential statuses include:

| Status | Description |
|---|---|
| `draft` | Service is being configured |
| `active` | Service is eligible for discovery and booking, subject to other conditions |
| `inactive` | Service is not available for new bookings |
| `archived` | Service retained for historical reference |

These statuses are proposed and should be aligned with the final implementation.

### 12.1 Draft Service

A draft service is incomplete or not yet published.

It should not be publicly bookable.

### 12.2 Active Service

An active service may appear in customer discovery results if its provider and other eligibility conditions are satisfied.

### 12.3 Inactive Service

An inactive service should not accept new bookings.

Existing bookings must remain valid historical records.

### 12.4 Archived Service

Archived services should remain available for authorized historical reporting and booking references.

## 13. Service Updates

Providers may update service information over time.

Potential updates include:

- Name.
- Description.
- Category.
- Price.
- Duration.
- Images.
- Supported locations.
- Staff assignments.
- Operational status.

### 13.1 Impact on Existing Bookings

Service changes should generally apply to future bookings.

Existing bookings should retain their relevant historical information, including:

- Service name.
- Agreed price.
- Duration.
- Provider reference.
- Relevant booking location details.

A provider changing a service price must not automatically change the price of already confirmed appointments.

### 13.2 Sensitive Changes

Some changes may affect booking eligibility or scheduling.

Examples include:

- Duration changes.
- Location support changes.
- Staff assignment changes.
- Service deactivation.

The backend should validate such changes against existing appointments and provide appropriate feedback.

## 14. Service Discovery

Customers should be able to discover services through catalog browsing and search.

Potential discovery filters include:

- Service category.
- Service name.
- Provider.
- Location.
- Price range.
- Duration.
- Availability.
- Rating, when reviews are supported.

### 14.1 Public Visibility

Only eligible services should appear in public discovery results.

The backend should exclude services that are:

- Draft.
- Inactive.
- Archived.
- Associated with an ineligible provider.
- Not available for the requested booking context.

Exact visibility conditions must follow the finalized provider and service lifecycle policies.

### 14.2 Search Results

Service discovery results may include:

- Service name.
- Short description.
- Provider name.
- Price or starting price.
- Duration.
- Category.
- Images.
- Supported locations.
- Rating information, if available.

Private provider and staff information must not be exposed in public results.

## 15. Service Booking Validation

When a customer attempts to book a service, the backend must validate:

1. The service exists.
2. The service belongs to the selected provider.
3. The service is active.
4. The provider is eligible to receive bookings.
5. The requested location is supported.
6. The selected staff member is eligible, if staff selection is used.
7. The requested time is valid.
8. The service duration is valid.
9. Availability exists for the requested appointment.
10. No conflicting active booking prevents acceptance.

The backend must calculate authoritative booking values rather than trusting client-submitted price or duration.

Availability must be revalidated during booking creation.

## 16. Service Data Integrity

The service catalog should maintain consistent relationships.

Important integrity rules include:

- Every provider-managed service belongs to a valid provider.
- Every service category reference must be valid.
- Service price must be valid.
- Service duration must be positive.
- Supported locations must use recognized values.
- Staff assignments must reference staff belonging to the same provider.
- Historical booking references must remain valid.
- Service status transitions must follow defined rules.

Database constraints and backend validation should work together to maintain data integrity.

## 17. Service Domain Events

Potential service-related events include:

| Event | Description |
|---|---|
| `service.created` | Service created |
| `service.updated` | Service information updated |
| `service.activated` | Service activated |
| `service.deactivated` | Service deactivated |
| `service.archived` | Service archived |
| `service.price_updated` | Service price changed |
| `service.duration_updated` | Service duration changed |
| `service.staff_assigned` | Staff member assigned |
| `service.staff_unassigned` | Staff member removed |
| `service.category_changed` | Service category changed |

These event names are illustrative and should follow Pellora's backend event conventions.

## 18. Service Catalog Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Provider creates a service | Service associated with provider |
| Provider updates own service | Update permitted |
| Provider updates another provider's service | Access denied |
| Provider creates service with invalid price | Validation error |
| Provider creates service with invalid duration | Validation error |
| Provider selects invalid category | Validation error |
| Provider assigns staff from another provider | Assignment rejected |
| Provider deactivates a service | New bookings prevented |
| Customer discovers active service | Eligible service displayed |
| Customer discovers inactive service | Service excluded |
| Customer books unsupported location | Booking rejected |
| Customer submits manipulated price | Backend uses authoritative price |
| Service duration changes | Existing booking history preserved |
| Category is deactivated | Historical service references preserved |
| Two customers request conflicting staff availability | Conflict prevented |

## 19. Related Documentation

- [Domain Overview](domain-overview.md)
- [Business Model](business-model.md)
- [Provider Domain](provider-domain.md)
- [Provider Onboarding](provider-onboarding.md)
- [Staff Management](staff-management.md)
- [Service Categories](service-categories.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Business Rules](business-rules.md)
- [Service Endpoints](../api/service-endpoints.md)
- [Availability Endpoints](../api/availability-endpoints.md)
- [Database Schema](../database/database-schema.md)
- [File Storage Integration](../integrations/file-storage-integration.md)

---

**Document status:** Initial service catalog domain definition.

**Important:** The service catalog establishes provider-owned bookable offerings and their relationship with categories, pricing, duration, staff, and booking locations. Advanced pricing models, category hierarchy, and detailed service discovery rules remain subject to product decisions.