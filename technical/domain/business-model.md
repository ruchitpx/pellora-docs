# Business Model

## 1. Purpose

This document describes Pellora's business model from a product and operational perspective.

Pellora is an online booking marketplace for beauty, grooming, and wellness services. It connects customers looking for services with providers who offer those services.

The platform provides a centralized experience for service discovery, appointment scheduling, booking management, and customer-provider coordination.

This document explains the marketplace participants, value propositions, business relationships, service delivery models, and potential revenue opportunities.

## 2. Business Model Overview

Pellora follows a service marketplace model.

The platform brings together three primary groups:

1. Customers who want to book services.
2. Providers who offer services.
3. Platform administrators who manage marketplace operations.

Providers publish their service offerings and manage their availability. Customers discover those offerings and submit booking requests.

Pellora coordinates the booking process and provides the digital infrastructure required to manage appointments.

```mermaid
flowchart TD
    A["Pellora Marketplace"]

    B["Customers"]
    C["Service Providers"]
    D["Platform Administration"]

    B -->|"Discover and book"| A
    C -->|"Publish services and availability"| A
    A -->|"Booking coordination"| B
    A -->|"Booking management tools"| C
    D -->|"Platform oversight"| A
```

## 3. Marketplace Participants

### 3.1 Customers

Customers are individuals who use Pellora to discover and book beauty, grooming, or wellness services.

Their primary activities include:

- Creating an account.
- Discovering providers.
- Browsing services.
- Comparing service information and pricing.
- Checking availability.
- Selecting an appointment location.
- Submitting booking requests.
- Tracking appointment status.
- Managing bookings.
- Providing feedback where supported.

Customers benefit from having service information and appointment scheduling available through a centralized platform.

### 3.2 Service Providers

Providers are businesses or independent professionals who offer services through Pellora.

Examples include:

- Salons.
- Beauty professionals.
- Makeup artists.
- Grooming professionals.
- Wellness service providers.
- Independent service specialists.

Providers use Pellora to manage their digital presence and appointment operations.

Their primary activities include:

- Creating a provider profile.
- Managing business information.
- Publishing services.
- Setting prices and durations.
- Managing staff.
- Configuring availability.
- Receiving booking requests.
- Managing appointments.
- Communicating relevant booking updates.

Providers benefit from improved online visibility and centralized booking management.

### 3.3 Staff Members

Staff members work with providers and perform services.

A provider may operate independently or manage multiple staff members.

Staff members may be associated with:

- Specific services.
- Working schedules.
- Unavailable periods.
- Appointment assignments.

Staff management helps providers coordinate service delivery and appointment availability.

### 3.4 Platform Administration

Platform administrators oversee Pellora's marketplace operations.

Their responsibilities may include:

- User account management.
- Provider onboarding.
- Provider verification or approval.
- Service category management.
- Operational support.
- Content moderation.
- Marketplace reporting.
- Issue investigation.

Administrative capabilities must be controlled through explicit permissions.

## 4. Value Proposition

Pellora creates value by reducing friction between customers and service providers.

### 4.1 Customer Value

Pellora aims to provide customers with:

- Convenient service discovery.
- Access to multiple providers.
- Clear service descriptions.
- Transparent pricing information.
- Availability visibility.
- Simplified appointment booking.
- Multiple service location options.
- Booking history and status tracking.
- Appointment notifications.

### 4.2 Provider Value

Pellora aims to provide providers with:

- An online business presence.
- Service catalog management.
- Centralized booking management.
- Staff and schedule management.
- Better appointment visibility.
- Reduced manual coordination.
- Customer booking records.
- Potential access to new customers.

### 4.3 Platform Value

Pellora provides the shared infrastructure connecting customers and providers.

Its value comes from:

- Marketplace coordination.
- Standardized service information.
- Booking workflows.
- Availability management.
- Consistent booking records.
- Communication support.
- Operational oversight.

## 5. Service Discovery Model

Customers discover services through provider and service information published on Pellora.

The discovery experience may include:

- Provider name.
- Business description.
- Provider location.
- Service categories.
- Service descriptions.
- Prices.
- Durations.
- Available staff.
- Supported appointment locations.
- Availability information.

The discovery process should help customers identify services that match their requirements.

Search, filtering, ranking, recommendations, and location-based discovery can be expanded as the marketplace evolves.

The platform should not display inactive or otherwise ineligible offerings as bookable services.

## 6. Service Offering Model

Providers create service offerings that customers can book.

Each service belongs to a provider.

A service may define:

| Attribute | Description |
|---|---|
| Service name | Name displayed to customers |
| Description | Details of the offering |
| Category | Classification |
| Price | Advertised service price |
| Duration | Expected service duration |
| Supported locations | Where the service can be performed |
| Eligible staff | Staff members who can perform it |
| Status | Whether the service is available |

Providers are responsible for maintaining accurate service information.

The backend validates service eligibility and pricing during booking creation.

The price and duration used by a booking should be preserved as historical booking information so later service updates do not silently change existing appointments.

## 7. Service Delivery Models

Pellora supports multiple ways of delivering a service.

### 7.1 Provider Location

The customer visits the provider's studio, salon, or business location.

Examples:

- Salon appointment.
- Beauty studio appointment.
- Grooming appointment at a provider's premises.

Booking location type:

`at_provider`

### 7.2 Customer Home

The provider or assigned staff member travels to the customer's home.

Examples:

- Home makeup service.
- Home grooming appointment.
- Home beauty treatment.

Booking location type:

`at_customer_home`

The booking may require a customer address and any additional service-location details.

### 7.3 Event Venue

The provider delivers the service at an event venue.

Examples:

- Wedding makeup.
- Event grooming.
- Group beauty services.
- Special occasion preparation.

Booking location type:

`at_event_venue`

The booking may require venue details and additional coordination information.

### 7.4 Location Model Summary

| Delivery model | Customer destination | Booking location |
|---|---|---|
| Provider location | Provider's premises | `at_provider` |
| Customer home | Customer's residence | `at_customer_home` |
| Event venue | Specified event location | `at_event_venue` |

Additional travel fees, distance restrictions, and service-area policies require separate product decisions.

## 8. Booking Business Model

Booking is the central transaction in Pellora's marketplace.

A booking represents a customer's request for a provider to deliver a selected service at a particular time and location.

The booking connects:

- Customer.
- Provider.
- Service.
- Staff member, where applicable.
- Appointment time.
- Appointment location.
- Price and duration information.
- Booking status.

### 8.1 Booking Process

```mermaid
flowchart TD
    A["Customer discovers service"] --> B["Selects provider"]
    B --> C["Selects service"]
    C --> D["Chooses service location"]
    D --> E["Checks availability"]
    E --> F["Selects appointment slot"]
    F --> G["Submits booking request"]
    G --> H["Provider receives request"]
    H --> I["Provider confirms or declines according to policy"]
    I --> J["Appointment is managed"]
    J --> K["Service completed or booking closed"]
```

The exact confirmation and rejection workflow must be finalized as part of the booking policy.

### 8.2 Booking Statuses

The initial booking statuses are:

| Status | Meaning |
|---|---|
| `requested` | Customer has submitted a booking request |
| `confirmed` | Provider has confirmed the appointment |
| `completed` | Service has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend |

The backend controls permitted status transitions.

### 8.3 Availability and Booking Reliability

The platform must prevent conflicting appointments.

Availability calculations should account for:

- Provider schedules.
- Staff schedules.
- Existing bookings.
- Unavailable periods.
- Service duration.
- Location-related constraints.

A displayed slot is not guaranteed until the booking is successfully created.

The backend must revalidate availability during booking creation and enforce concurrency-safe scheduling rules.

## 9. Provider Operating Models

Pellora should support different provider business structures.

### 9.1 Independent Provider

An independent provider operates without additional staff.

The provider manages their own:

- Services.
- Prices.
- Availability.
- Bookings.

### 9.2 Multi-Staff Provider

A provider manages a team of staff members.

The provider may assign:

- Services to staff.
- Working schedules.
- Appointment responsibilities.
- Unavailable periods.

The platform uses these assignments when calculating staff-specific availability.

### 9.3 Flexible Staff Assignment

Some providers may prefer not to expose staff selection to customers.

In such cases, staff assignment may be handled by the provider or backend scheduling policy.

The booking model should support staff assignment where applicable without assuming every booking requires a customer-selected staff member.

## 10. Provider Onboarding Model

Providers need a way to establish their presence on Pellora.

A potential onboarding process includes:

1. Provider registration.
2. Account verification.
3. Business profile creation.
4. Business location configuration.
5. Service category selection.
6. Service creation.
7. Pricing configuration.
8. Staff setup, where applicable.
9. Availability configuration.
10. Profile review and activation, if required.

Provider verification and approval requirements are not finalized.

The actual onboarding workflow should reflect the platform's operational and trust requirements.

## 11. Revenue Opportunities

Pellora may support different revenue models as the marketplace grows.

These are potential business models rather than confirmed commercial policies.

### 11.1 Commission-Based Revenue

Pellora may charge providers a commission on eligible completed bookings.

A commission model would require clear definitions for:

- Commission percentage or amount.
- Commission calculation basis.
- Eligible booking statuses.
- Cancellation handling.
- Refund handling.
- Tax treatment.
- Settlement timing.

No commission percentage has been finalized.

### 11.2 Provider Subscription

Pellora may offer subscription plans to providers.

Potential subscription features include:

- Enhanced provider profiles.
- Additional staff management.
- Advanced scheduling.
- Business analytics.
- Promotional features.
- Additional operational tools.

Subscription plans and pricing remain undecided.

### 11.3 Featured Listings

Pellora may offer paid promotional visibility.

Potential features include:

- Featured providers.
- Sponsored service listings.
- Promotional placements.
- Campaign-based visibility.

Sponsored placements should be distinguishable from ordinary organic results.

### 11.4 Booking Fees

Pellora may introduce customer-facing or provider-facing booking fees.

If introduced, the platform should clearly disclose applicable fees before a booking is submitted.

### 11.5 Revenue Model Status

| Revenue model | Status |
|---|---|
| Commission | Potential |
| Provider subscription | Potential |
| Featured listings | Potential |
| Booking fees | Potential |
| Payment processing fees | Depends on future payment model |

The initial platform should avoid embedding assumptions about a specific revenue model into core booking logic.

## 12. Payment and Settlement Model

Payment functionality may be introduced in a future phase.

Potential payment capabilities include:

- Online payments.
- Payment confirmation.
- Payment status tracking.
- Refund processing.
- Provider settlement.
- Transaction reporting.

The payment gateway and payment collection model have not been selected.

Booking and payment must remain separate concepts.

For example:

- A booking can exist without an online payment.
- A payment can fail while the booking request remains recorded.
- A refund does not automatically imply that a booking was cancelled.
- Payment confirmation must be based on verified backend information.

Any future settlement or commission model will require additional financial workflows.

## 13. Communication Model

Pellora supports communication related to important marketplace events.

Potential channels include:

| Channel | Purpose |
|---|---|
| In-app notifications | Updates inside Pellora |
| Push notifications | Mobile appointment updates |
| Email | Transactional communication |
| WhatsApp click-to-chat | User-initiated communication |

Communication may be triggered by events such as:

- Booking request creation.
- Booking confirmation.
- Booking cancellation.
- Appointment reminders.
- Booking completion.

Notification delivery should not determine booking status.

The platform must preserve booking records even when an external communication provider is unavailable.

## 14. Marketplace Trust and Quality

Trust is important for both customers and providers.

Potential trust mechanisms include:

- Account verification.
- Provider profile review.
- Business information validation.
- Service information standards.
- Customer reviews.
- Provider ratings.
- Complaint handling.
- Administrative moderation.

Provider verification rules and review policies must be defined before implementation.

The platform should distinguish between verified information, user-submitted information, and promotional content.

## 15. Business Policies Requiring Definition

Several commercial and operational policies remain open.

| Policy | Decision required |
|---|---|
| Provider commission | Whether commission applies and how it is calculated |
| Subscription plans | Whether providers pay recurring fees |
| Customer booking fees | Whether customers pay additional fees |
| Payment collection | Whether payment is online, offline, or both |
| Provider verification | Required documents and approval process |
| Cancellation policy | Permitted cancellation conditions and fees |
| Rescheduling policy | Allowed changes and time restrictions |
| Refund policy | Eligibility, calculation, and processing |
| Travel charges | Fees for home and event services |
| Service areas | Geographic restrictions for providers |
| Staff assignment | Customer-selected or provider-assigned |
| Reviews | Eligibility, moderation, and visibility |
| Dispute handling | Process for resolving booking disagreements |

These policies should be documented separately and reflected in backend business rules once finalized.

## 16. Business Model Principles

The following principles guide Pellora's business model.

### Customer experience

- Make service discovery straightforward.
- Display clear service information.
- Present accurate pricing and availability.
- Explain appointment locations.
- Communicate booking status clearly.

### Provider operations

- Allow providers to manage their own business information.
- Support independent and multi-staff providers.
- Keep service and scheduling management understandable.
- Preserve historical booking information.

### Marketplace consistency

- Apply consistent booking rules.
- Enforce provider ownership.
- Validate appointment availability.
- Prevent conflicting bookings.
- Maintain accurate booking status.

### Commercial flexibility

- Keep potential revenue models separate from core booking behavior.
- Avoid hardcoding commission assumptions.
- Keep payment functionality independent of booking lifecycle.
- Support future marketplace capabilities without unnecessarily coupling existing domains.

## 17. Related Documentation

- [Domain Overview](domain-overview.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Provider Onboarding](provider-onboarding.md)
- [Staff Management](staff-management.md)
- [Service Catalog](service-catalog.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Payments and Refunds](payments-and-refunds.md)
- [Business Rules](business-rules.md)

---

**Document status:** Initial business model definition.

**Important:** Pellora's marketplace structure and core booking model are established. Commercial policies, revenue mechanisms, payment collection, provider verification, and settlement rules remain subject to product and business decisions.