# Domain Overview

## 1. Purpose

This document provides a business-level overview of Pellora's domain.

Pellora is an online booking platform for beauty, grooming, and wellness services. It connects customers with service providers and enables customers to discover services, review provider offerings, check availability, and schedule appointments.

The platform supports providers in managing their businesses, services, staff, schedules, and customer bookings.

This document establishes the foundational business concepts used throughout Pellora's domain documentation.

## 2. Product overview

Pellora aims to simplify the process of discovering and booking beauty, grooming, and wellness services.

Traditionally, customers may need to contact providers individually to:

- Discover available services.
- Understand pricing.
- Check appointment availability.
- Coordinate appointment times.
- Confirm service locations.
- Manage appointment changes.

Pellora brings these activities into a centralized digital booking experience.

Customers can discover participating providers, select a service, choose an available appointment time, and submit a booking request.

Providers can manage their business information and appointment schedules through the platform.

## 3. Business objectives

Pellora's primary business objectives include:

### 3.1 Improve service discovery

Help customers discover relevant beauty, grooming, and wellness services.

Customers should be able to understand provider offerings and make informed booking decisions.

### 3.2 Simplify appointment booking

Reduce manual coordination between customers and providers.

The booking process should make it easy to select:

- Provider.
- Service.
- Appointment date.
- Available time.
- Staff member, where applicable.
- Appointment location.

### 3.3 Support provider operations

Give providers tools to manage:

- Business profiles.
- Services.
- Pricing.
- Staff.
- Working schedules.
- Unavailable periods.
- Customer bookings.

### 3.4 Improve scheduling reliability

Prevent conflicting appointments and provide accurate availability information.

The platform should maintain consistent booking and availability information across all clients.

### 3.5 Support multiple appointment locations

Pellora supports different service delivery arrangements, allowing appointments to take place at a provider's location, a customer's home, or an event venue.

## 4. Domain boundaries

Pellora's domain can be organized into the following major areas:

```mermaid
flowchart TD
    A["Pellora Platform"]

    A --> B["Identity and Accounts"]
    A --> C["Customer Management"]
    A --> D["Provider Management"]
    A --> E["Service Catalog"]
    A --> F["Staff Management"]
    A --> G["Availability and Scheduling"]
    A --> H["Booking Management"]
    A --> I["Notifications"]
    A --> J["Reviews and Ratings"]
    A --> K["Payments and Refunds"]
    A --> L["Platform Administration"]
```

Each domain area has its own responsibilities but interacts with other areas through defined business relationships.

Some areas, such as payments and reviews, may be introduced in later product phases.

## 5. Primary actors

Pellora has four primary user categories.

### 5.1 Customer

A customer uses Pellora to discover and book services.

Typical responsibilities:

- Register an account.
- Manage a profile.
- Browse providers.
- Explore service offerings.
- View appointment availability.
- Create booking requests.
- Track booking status.
- Cancel or reschedule appointments according to applicable policies.
- Receive notifications.
- Submit reviews where supported.

### 5.2 Provider

A provider represents a business or independent professional offering services through Pellora.

Typical responsibilities:

- Register as a provider.
- Manage business information.
- Configure service offerings.
- Set service pricing and duration.
- Manage staff.
- Configure schedules.
- Review booking requests.
- Confirm or manage appointments.
- Maintain operational information.

### 5.3 Staff member

A staff member performs services on behalf of a provider.

Typical responsibilities:

- View assigned appointments.
- Review relevant booking information.
- Manage permitted operational activities.
- Follow assigned working schedules.
- Update appointment progress where authorized.

The exact staff capabilities depend on the implemented role and permission model.

### 5.4 Platform administrator

A platform administrator manages Pellora at the platform level.

Typical responsibilities:

- Manage user accounts.
- Review provider registrations.
- Manage service categories.
- Handle operational issues.
- Review platform activity.
- Manage administrative access.
- Investigate reported problems.

Administrative access should follow least-privilege principles.

## 6. Core domain entities

The following entities form the foundation of Pellora's business domain.

| Entity | Description |
|---|---|
| User | An account associated with a platform identity |
| Customer | A user acting as a service customer |
| Provider | A business or professional offering services |
| Staff | A person working with a provider |
| Service | An offering available for booking |
| Service Category | A classification for services |
| Staff Service Assignment | A relationship between staff and services they can perform |
| Working Schedule | Defines regular working periods |
| Unavailable Period | Represents time when appointments cannot be accepted |
| Availability Slot | A calculated appointment opportunity |
| Booking | Represents a scheduled service appointment |
| Notification | Represents a communication generated by a platform event |
| Review | Represents customer feedback about a completed service, where supported |
| Payment | Represents a financial transaction, when payment functionality is introduced |

The exact database structure may differ from these business-level entities.

## 7. Customer domain

Customers are the demand side of the Pellora marketplace.

The customer experience begins with discovering services and providers.

A typical customer journey:

```mermaid
flowchart TD
    A["Open Pellora"] --> B["Register or Log In"]
    B --> C["Discover Providers"]
    C --> D["Explore Services"]
    D --> E["Select Service"]
    E --> F["Choose Appointment Location"]
    F --> G["View Available Slots"]
    G --> H["Select Date and Time"]
    H --> I["Submit Booking Request"]
    I --> J["Track Booking"]
```

The customer should receive clear information about the selected service, provider, price, duration, appointment time, and location.

## 8. Provider domain

Providers are the supply side of the Pellora marketplace.

A provider manages the information and resources needed to offer services.

A provider may manage:

- Business profile.
- Business address.
- Service locations.
- Service catalog.
- Service pricing.
- Staff members.
- Staff service assignments.
- Working schedules.
- Unavailable periods.
- Booking requests.
- Appointment history.

A provider may represent a business with multiple staff members or an independent professional.

The platform should support the relevant provider operating model without assuming every provider has a separate staff team.

## 9. Service domain

A service represents an offering that a customer can book.

Examples may include:

- Haircut.
- Hair styling.
- Makeup.
- Facial treatment.
- Manicure.
- Pedicure.
- Grooming.
- Massage or wellness treatments.

A service may contain:

| Attribute | Description |
|---|---|
| Name | Service display name |
| Description | Details about the service |
| Category | Service classification |
| Price | Current advertised price |
| Duration | Expected appointment duration |
| Provider | Provider offering the service |
| Eligible staff | Staff members who can perform it |
| Supported locations | Locations where the service can be delivered |
| Status | Whether the service is available for booking |

Service categories and supported offerings should be managed according to Pellora's product requirements.

## 10. Staff domain

Staff members represent the people who perform services.

A provider may have multiple staff members.

Each staff member may have:

- A profile.
- Contact information.
- An active or inactive status.
- Assigned services.
- Working schedules.
- Unavailable periods.
- Assigned bookings.

Staff-service assignments determine which services a staff member is qualified or authorized to perform.

A booking assigned to a staff member should use that staff member's availability.

Staff profiles and staff login accounts are separate domain concepts. A staff member does not necessarily need an independent platform login unless the product supports staff access.

## 11. Availability and scheduling domain

Availability determines when services can be booked.

It may depend on:

- Provider working hours.
- Staff working hours.
- Staff service assignments.
- Existing bookings.
- Unavailable periods.
- Service duration.
- Scheduling rules.
- Appointment location constraints.
- Configured buffers between appointments.

The platform should calculate availability dynamically using the relevant scheduling information.

Availability displayed to customers is not a permanent reservation. The backend must validate the selected slot again when a booking is created.

### 11.1 Timezone handling

Pellora stores timestamps in UTC.

Appointment times should be displayed using the relevant provider or business timezone.

The default business timezone is Asia/Kolkata unless configured otherwise.

## 12. Booking domain

A booking connects the customer, provider, service, appointment time, location, and relevant staff assignment.

A booking may include:

- Customer.
- Provider.
- Service.
- Assigned staff member, where applicable.
- Start and end timestamps.
- Booking location.
- Price snapshot.
- Booking status.
- Customer notes, where supported.
- Operational notes, where authorized.
- Creation and update timestamps.

### 12.1 Booking statuses

Pellora's initial booking statuses are:

| Status | Description |
|---|---|
| `requested` | Booking has been requested |
| `confirmed` | Provider has confirmed the booking |
| `completed` | Appointment has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend |

Allowed status transitions should be controlled by explicit business rules and permissions.

### 12.2 Booking locations

Pellora supports three booking location types:

| Location type | Description |
|---|---|
| `at_provider` | Customer visits the provider's location |
| `at_customer_home` | Provider or assigned staff visits the customer's home |
| `at_event_venue` | Service is delivered at an event venue |

The location type influences the information required during booking creation.

## 13. Booking lifecycle overview

A typical booking lifecycle:

```mermaid
stateDiagram-v2
    [*] --> requested
    requested --> confirmed
    requested --> cancelled
    confirmed --> completed
    confirmed --> cancelled
    confirmed --> no_show
```

This is an illustrative initial lifecycle.

The final transition rules should account for:

- Who is authorized to change a booking.
- Cancellation policies.
- Rescheduling rules.
- Provider confirmation requirements.
- Operational exceptions.
- Whether a booking can be restored after cancellation.

The lifecycle should not be changed through arbitrary client-submitted status values.

## 14. Notification domain

Notifications communicate important platform events.

Examples:

- Booking request received.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Appointment reminder.
- Booking completed.

Potential notification channels include:

- In-app notifications.
- Push notifications through Firebase Cloud Messaging.
- Email.
- WhatsApp click-to-chat.

WhatsApp click-to-chat is an initial communication approach in which the user opens a prepared WhatsApp conversation and manually sends the message.

It does not imply automatic message delivery or read tracking.

Notification delivery should be treated separately from the underlying business event.

## 15. Reviews and ratings

Reviews and ratings may help customers share feedback about service experiences.

Potential capabilities include:

- Customer review submission.
- Provider ratings.
- Review visibility.
- Review moderation.
- Reporting inappropriate reviews.
- Provider responses, if supported.

Review eligibility should be connected to a valid customer booking.

The detailed review model and policies remain subject to product requirements.

## 16. Payments and refunds

Payment functionality is a potential future domain capability.

A payment domain may eventually support:

- Payment initiation.
- Payment confirmation.
- Payment status tracking.
- Refund requests.
- Refund status tracking.
- Transaction history.
- Payment reconciliation.

The payment gateway has not been finalized.

Payment records should remain conceptually separate from bookings because a booking and its associated financial transaction have different lifecycles.

The platform must not assume that a booking is paid merely because it exists.

## 17. Platform administration

Platform administration supports overall platform operations.

Potential administrative responsibilities include:

- User management.
- Provider onboarding review.
- Provider approval or suspension.
- Service category management.
- Booking investigation.
- Content moderation.
- Operational reporting.
- Audit log review.

Administrative actions should be permission-controlled and recorded appropriately.

## 18. Cross-domain relationships

Pellora's main business relationships can be summarized as follows:

```mermaid
erDiagram
    USER ||--o| CUSTOMER : acts_as
    USER ||--o| PROVIDER : acts_as
    PROVIDER ||--o{ STAFF : manages
    PROVIDER ||--o{ SERVICE : offers
    STAFF ||--o{ STAFF_SERVICE : assigned
    SERVICE ||--o{ STAFF_SERVICE : performed_by
    PROVIDER ||--o{ BOOKING : receives
    CUSTOMER ||--o{ BOOKING : creates
    SERVICE ||--o{ BOOKING : selected_for
    STAFF ||--o{ BOOKING : assigned_to
    BOOKING ||--o{ NOTIFICATION : generates
```

This diagram represents conceptual relationships, not a finalized database schema.

The actual implementation may use different cardinalities and separate account or profile models.

## 19. Core business constraints

The following constraints guide Pellora's domain behavior.

### Customer and provider

- A booking must be associated with a valid customer.
- A booking must reference an eligible provider.
- Providers can manage only their own business resources.
- Customers should access only their own private booking information.

### Services

- A service must belong to a provider.
- Service pricing must be validated by the backend.
- Service duration must be valid.
- Inactive services should not be offered for new bookings.
- Existing bookings should retain appropriate historical service information.

### Staff

- Staff assignments must belong to the relevant provider.
- Assigned staff must be eligible to perform the selected service.
- Inactive staff should not receive new eligible bookings.

### Availability

- Availability must account for working schedules and unavailable periods.
- Existing active bookings must block conflicting time slots.
- Availability must be revalidated during booking creation.
- Concurrent booking requests must not create conflicting appointments for the same staff member.

### Bookings

- Booking status transitions must be controlled.
- Booking price and duration must be determined by trusted backend logic.
- Booking timestamps must be timezone-aware.
- Appointment location must match the supported location types.

## 20. Product scope and future capabilities

The platform should distinguish initial capabilities from potential future expansion.

| Capability | Domain status |
|---|---|
| Customer accounts | Core platform capability |
| Provider profiles | Core platform capability |
| Service catalog | Core platform capability |
| Staff management | Core platform capability |
| Availability management | Core platform capability |
| Booking management | Core platform capability |
| Provider studio appointments | Core platform capability |
| Customer home appointments | Core platform capability |
| Event venue appointments | Core platform capability |
| Email notifications | Planned integration |
| Push notifications | Planned integration |
| WhatsApp click-to-chat | Initial communication approach |
| Reviews and ratings | Product capability to define |
| Online payments | Future integration |
| Maps and location services | Future integration |

This classification is a planning reference and should be updated as implementation decisions are finalized.

## 21. Domain terminology

| Term | Meaning |
|---|---|
| Customer | Person booking a service |
| Provider | Business or professional offering services |
| Staff | Person performing services for a provider |
| Service | Bookable offering |
| Service category | Classification of a service |
| Availability | Time when an appointment may be accepted |
| Availability slot | A calculated appointment opportunity |
| Booking | Scheduled service appointment |
| Booking status | Current state of a booking |
| Appointment location | Place where the service is delivered |
| Provider studio | Provider's business location |
| Unavailable period | Time excluded from scheduling |
| Service assignment | Relationship between staff and services |
| Notification | Communication generated by a platform event |

## 22. Related documentation

- [Domain Documentation Overview](README.md)
- [Business Model](business-model.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Staff Management](staff-management.md)
- [Service Catalog](service-catalog.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Business Rules](business-rules.md)
- [Database Schema](../database/database-schema.md)
- [System Architecture](../architecture/system-architecture.md)

---

**Document status:** Pellora business domain overview.

**Important:** This document describes the initial conceptual domain. Detailed product policies, entity cardinalities, role permissions, review workflows, and payment behavior must be confirmed before being treated as finalized.