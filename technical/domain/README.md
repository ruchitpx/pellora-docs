# Domain Documentation

## 1. Purpose

This section documents Pellora's business domain, core concepts, operational workflows, and business rules.

Pellora is an online booking platform for beauty, grooming, and wellness services. It connects customers with service providers and enables customers to discover services, check availability, and schedule appointments.

Domain documentation explains what the platform does and how its business processes work, independently of the technologies used to implement them.

It serves as a shared reference for:

- Product development.
- Backend engineering.
- Frontend engineering.
- Mobile development.
- Quality assurance.
- Business analysis.
- Product planning.
- Future team members.

## 2. Scope

The domain documentation covers the following areas:

| Area | Description |
|---|---|
| Platform overview | Pellora's business model and core capabilities |
| User roles | Customers, providers, staff, and administrators |
| Provider management | Provider registration, onboarding, and business profiles |
| Service catalog | Service categories, descriptions, pricing, and duration |
| Staff management | Staff profiles, assignments, and permissions |
| Availability | Working hours, schedules, and unavailable periods |
| Booking management | Booking creation and lifecycle |
| Booking locations | Provider studio, customer home, and event venue |
| Notifications | Customer and provider communication |
| Reviews and ratings | Customer feedback and provider reputation |
| Payments | Future payment and refund workflows |
| Business rules | Platform-wide rules and constraints |

Some capabilities may be introduced in later product phases. Documentation should distinguish implemented functionality from planned functionality.

## 3. Directory structure

Recommended structure:

```text
technical/
└── domain/
    ├── README.md
    ├── domain-overview.md
    ├── business-model.md
    ├── user-roles-and-permissions.md
    ├── customer-domain.md
    ├── provider-domain.md
    ├── provider-onboarding.md
    ├── staff-management.md
    ├── service-catalog.md
    ├── service-categories.md
    ├── pricing-and-duration.md
    ├── availability-and-scheduling.md
    ├── booking-domain.md
    ├── booking-lifecycle.md
    ├── booking-locations.md
    ├── cancellation-and-rescheduling.md
    ├── notifications-domain.md
    ├── reviews-and-ratings.md
    ├── payments-and-refunds.md
    ├── business-rules.md
    └── domain-glossary.md
```

## 4. Document descriptions

### 4.1 Platform foundations

| Document | Description |
|---|---|
| `domain-overview.md` | Explains Pellora's business domain, users, and major capabilities |
| `business-model.md` | Describes the marketplace model and relationships between customers and providers |
| `user-roles-and-permissions.md` | Defines user categories, responsibilities, and domain-level access |
| `domain-glossary.md` | Defines important business terminology |

### 4.2 Customer and provider management

| Document | Description |
|---|---|
| `customer-domain.md` | Describes customer accounts, profiles, and customer activities |
| `provider-domain.md` | Describes provider businesses, profiles, and operating models |
| `provider-onboarding.md` | Describes provider registration, verification, and onboarding |
| `staff-management.md` | Describes staff profiles, assignments, and operational responsibilities |

### 4.3 Service management

| Document | Description |
|---|---|
| `service-catalog.md` | Describes service listings and catalog management |
| `service-categories.md` | Defines service categories and classification |
| `pricing-and-duration.md` | Describes service pricing, duration, and related rules |

### 4.4 Scheduling and booking

| Document | Description |
|---|---|
| `availability-and-scheduling.md` | Describes provider schedules, staff availability, and time slots |
| `booking-domain.md` | Defines the booking domain and its relationships |
| `booking-lifecycle.md` | Documents booking statuses and state transitions |
| `booking-locations.md` | Describes supported appointment locations |
| `cancellation-and-rescheduling.md` | Defines cancellation and rescheduling behavior |

### 4.5 Customer experience and business operations

| Document | Description |
|---|---|
| `notifications-domain.md` | Describes business events and notification requirements |
| `reviews-and-ratings.md` | Defines customer feedback and provider reputation concepts |
| `payments-and-refunds.md` | Documents planned payment and refund workflows |
| `business-rules.md` | Consolidates important cross-domain business rules |

## 5. Domain modeling principles

Domain documentation should follow these principles.

### 5.1 Business-first terminology

Use terms that describe the actual business concepts.

For example:

- Customer.
- Provider.
- Staff member.
- Service.
- Availability.
- Booking.
- Appointment location.
- Notification.

Avoid unnecessarily exposing framework-specific terminology in business descriptions.

### 5.2 Clear entity responsibilities

Every domain entity should have a clearly defined responsibility.

For example:

- A customer discovers services and creates bookings.
- A provider manages a business and offers services.
- A staff member performs assigned services.
- A service defines what a provider offers.
- Availability represents when a provider or staff member can accept appointments.
- A booking represents a scheduled service appointment.

### 5.3 Consistent business rules

Rules should be documented consistently across related documents.

For example, booking status definitions should not differ between the booking lifecycle, API, and database documentation.

### 5.4 Separate business rules from implementation

Describe what must happen before describing how the system implements it.

For example:

**Business requirement:** Two active bookings must not overlap for the same staff member.

**Technical implementation:** PostgreSQL exclusion constraints and transactional backend validation can enforce this rule.

### 5.5 Identify future capabilities

Do not present planned functionality as implemented functionality.

Use clear labels such as:

- Implemented.
- Planned.
- Under consideration.
- Not yet finalized.

## 6. Core Pellora domain concepts

The following concepts form the initial domain foundation.

### Customer

A customer is a person who uses Pellora to discover and book beauty, grooming, or wellness services.

### Provider

A provider is a business or independent professional offering services through Pellora.

A provider may manage business information, services, staff, schedules, and bookings.

### Staff member

A staff member performs services on behalf of a provider.

Staff members may have individual working schedules and service assignments.

### Service

A service represents an offering provided by a provider.

It may include:

- Name.
- Description.
- Category.
- Price.
- Duration.
- Supported appointment locations.
- Assigned staff members.

### Availability

Availability represents the time periods during which a provider or staff member can accept appointments.

Availability must account for working schedules, unavailable periods, existing bookings, and service duration.

### Booking

A booking represents a customer's scheduled appointment with a provider.

It connects the customer, provider, service, appointment time, location, and relevant staff assignment.

## 7. Core booking concepts

Pellora initially supports the following booking statuses:

| Status | Description |
|---|---|
| `requested` | Booking has been requested |
| `confirmed` | Booking has been confirmed |
| `completed` | Service appointment has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend the appointment |

Supported booking locations:

| Location | Description |
|---|---|
| `at_provider` | Appointment takes place at the provider's location |
| `at_customer_home` | Appointment takes place at the customer's home |
| `at_event_venue` | Appointment takes place at an event venue |

Detailed transition rules, cancellation policies, and scheduling constraints are documented separately.

## 8. Relationship with technical documentation

Domain documentation complements the existing technical documentation.

| Domain documentation | Related technical documentation |
|---|---|
| User roles and permissions | Security and authentication |
| Provider domain | Provider API and database models |
| Staff management | Staff API and database models |
| Service catalog | Service API and database schema |
| Availability and scheduling | Availability API and booking logic |
| Booking lifecycle | Booking API and booking data model |
| Notifications domain | Notifications API and integration architecture |
| Payments and refunds | Payment integration and future payment APIs |

Domain documentation describes business requirements. Technical documentation explains their implementation.

## 9. Documentation standards

Every domain document should:

- Have a clear purpose.
- Define relevant business terminology.
- Describe entities and their responsibilities.
- Explain important relationships.
- Document business rules.
- Include examples where useful.
- Identify assumptions and unresolved decisions.
- Link to related domain documents.
- Distinguish current behavior from future plans.

Business rules should be written in language understandable to both technical and non-technical readers.

## 10. Maintenance

Domain documentation should be updated when:

- A business rule changes.
- A new user role is introduced.
- A new service capability is added.
- Booking behavior changes.
- Provider operations change.
- A new appointment location is supported.
- Payment or notification workflows evolve.
- Product requirements are revised.

Changes to important business rules should be reviewed for their impact on the backend, frontend, mobile application, database, and API documentation.

## 11. Recommended documentation order

Create the domain documents in this order:

1. Domain overview.
2. Business model.
3. User roles and permissions.
4. Customer domain.
5. Provider domain.
6. Provider onboarding.
7. Staff management.
8. Service catalog.
9. Service categories.
10. Pricing and duration.
11. Availability and scheduling.
12. Booking domain.
13. Booking lifecycle.
14. Booking locations.
15. Cancellation and rescheduling.
16. Notifications domain.
17. Reviews and ratings.
18. Payments and refunds.
19. Business rules.
20. Domain glossary.

This order establishes the platform's foundational concepts before describing detailed workflows and business policies.

---

**Document status:** Domain documentation structure and standards.

**Important:** This directory defines the planned documentation scope. Individual business rules and product capabilities should be confirmed against Pellora's actual requirements before being treated as finalized.