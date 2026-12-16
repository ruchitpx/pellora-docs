# Pellora Requirements Overview

## 1. Purpose

This document provides a high-level overview of the requirements for Pellora, an online booking platform for beauty, grooming, and wellness services.

It establishes:

- The product scope and objectives.
- Stakeholders and user groups.
- Major functional requirement areas.
- Non-functional expectations.
- Initial release scope and deferred capabilities.
- Assumptions, constraints, and dependencies.
- Relationships between requirements and technical documentation.

This document acts as a starting point for detailed functional, non-functional, business, and user requirements.

## 2. Product Overview

Pellora connects customers with service providers offering beauty, grooming, and wellness services.

Customers should be able to discover services, review provider information, check availability, and request appointments.

Providers should be able to manage their business profiles, services, staff, schedules, and bookings.

The platform consists of:

- An Angular web application.
- A Flutter mobile application.
- A centralized Django REST API.
- A PostgreSQL database.

Both client applications use the same backend API so that business rules, permissions, booking operations, and data validation remain consistent.

## 3. Product Objectives

Pellora aims to:

1. Simplify the process of discovering and booking personal care services.
2. Help providers manage appointments and business operations.
3. Allow providers to manage services, pricing, staff, and availability.
4. Reduce scheduling conflicts and invalid bookings.
5. Provide customers and providers with timely booking updates.
6. Support multiple appointment locations.
7. Establish a platform architecture that can support future integrations and additional capabilities.

## 4. Stakeholders and User Groups

### 4.1 Customers

Customers use Pellora to:

- Create and manage their accounts.
- Discover providers and services.
- Review service details and prices.
- Check available appointment slots.
- Select appointment dates, times, and locations.
- Create and manage bookings.
- Receive booking notifications.
- Review completed services, subject to the final review policy.

### 4.2 Service Providers

Providers use Pellora to:

- Register and manage their business profiles.
- Maintain business information.
- Configure service offerings.
- Manage service prices and durations.
- Add and manage staff.
- Configure availability.
- Review and manage bookings.
- Receive booking-related notifications.

### 4.3 Staff Members

Staff members may be associated with a provider and assigned to services or appointments.

Potential capabilities include:

- Viewing assigned appointments.
- Reviewing relevant booking information.
- Managing permitted appointment operations.
- Accessing schedules relevant to their responsibilities.

The exact staff account model and permissions require further definition.

### 4.4 Platform Administrators

Administrators manage platform operations.

Potential responsibilities include:

- Managing customer accounts.
- Reviewing provider information.
- Managing service categories.
- Monitoring bookings.
- Handling support and operational issues.
- Reviewing audit records.
- Managing platform-level configuration.

Administrative roles and permission boundaries must be finalized before implementation.

## 5. Platform and Technical Scope

Pellora is organized into four repositories.

| Repository | Responsibility | Technology |
|---|---|---|
| `pellora-back` | Backend API and business logic | Python, Django, DRF |
| `pellora-front` | Web application | Angular, TypeScript |
| `pellora-app` | Mobile application | Flutter, Dart |
| `pellora-docs` | Project documentation | Markdown |

### 5.1 Backend

The backend is responsible for:

- Authentication and authorization.
- Business rule enforcement.
- Customer and provider management.
- Staff and service management.
- Availability calculations.
- Booking creation and lifecycle operations.
- Notification coordination.
- Database persistence.
- External service integrations.

### 5.2 Web Application

The Angular application provides browser-based access to Pellora.

It should support the primary customer, provider, and administrative workflows according to their permissions.

### 5.3 Mobile Application

The Flutter application provides mobile access to Pellora.

The mobile application should use the same backend API and business rules as the web application.

### 5.4 Database

PostgreSQL is the primary database.

It stores application data such as:

- Accounts and profiles.
- Provider and staff information.
- Services and pricing.
- Availability and schedules.
- Bookings and booking history.
- Notification records.
- Reviews and related records, when implemented.

The database must preserve important relationships and enforce appropriate integrity constraints.

## 6. High-Level Functional Requirement Areas

The detailed requirements are organized into the following functional areas.

### 6.1 Account and Authentication Management

The platform should support account registration, authentication, profile management, and controlled access to protected functionality.

Detailed requirements should define:

- Registration and login.
- Account verification.
- Password management.
- Session and token handling.
- Account status management.
- Role-based permissions.

Verification methods and account policies remain subject to approval.

### 6.2 Customer Management

The platform should allow customers to maintain their account information and manage their booking activity.

Customer requirements should cover:

- Customer profile management.
- Contact information.
- Booking history.
- Upcoming appointments.
- Cancellation and rescheduling.
- Notification preferences.

### 6.3 Provider Management

The platform should allow providers to establish and maintain their business presence.

Provider requirements should cover:

- Provider registration.
- Business profile management.
- Business location information.
- Provider onboarding and approval.
- Business availability.
- Service and staff management.
- Booking management.

### 6.4 Staff Management

Providers should be able to manage staff associated with their business.

Requirements should cover:

- Staff creation and profile management.
- Staff-to-service assignments.
- Staff availability.
- Staff appointment schedules.
- Permission boundaries.
- Staff activation and deactivation.

### 6.5 Service Catalog

The platform should support the creation and discovery of services.

Requirements should cover:

- Service names and descriptions.
- Service categories.
- Pricing.
- Duration.
- Provider ownership.
- Staff eligibility.
- Supported appointment locations.
- Service activation and deactivation.

### 6.6 Availability and Scheduling

The platform should provide appointment availability based on provider and staff schedules.

Requirements should cover:

- Business operating hours.
- Staff working schedules.
- Unavailable periods.
- Existing appointments.
- Service duration.
- Scheduling conflicts.
- Timezone handling.
- Location-related scheduling restrictions.

Availability displayed to a customer must be revalidated when a booking is submitted.

### 6.7 Booking Management

Booking management is a core Pellora capability.

The platform should support:

- Selecting a service.
- Selecting an eligible provider.
- Selecting a staff member where applicable.
- Selecting an appointment date and time.
- Selecting an appointment location.
- Creating a booking.
- Viewing booking details.
- Confirming eligible bookings.
- Cancelling bookings.
- Rescheduling bookings.
- Completing bookings.
- Recording no-show outcomes.

The defined booking statuses are:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

The defined booking location types are:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

The backend must enforce valid state transitions and prevent conflicting active appointments.

### 6.8 Notification Management

The platform should communicate important booking events to relevant users.

Potential notification channels include:

- In-app notifications.
- Push notifications through Firebase Cloud Messaging.
- Transactional email.
- WhatsApp click-to-chat.

FCM is planned. The email provider has not been selected. WhatsApp initially supports click-to-chat rather than automated message delivery.

### 6.9 Reviews and Ratings

The platform may allow customers to submit reviews and ratings for completed services.

Requirements should define:

- Review eligibility.
- Rating scale.
- Review submission.
- Review editing.
- Review visibility.
- Moderation.
- Provider responses.
- Rating calculations.

The final review policy requires approval.

### 6.10 Payments and Refunds

Payment processing is a future capability.

Requirements should eventually cover:

- Payment initiation.
- Payment verification.
- Payment status.
- Refund requests.
- Refund processing.
- Payment reconciliation.
- Transaction history.
- Payment-related notifications.

The payment gateway, supported methods, and payment timing policy have not been selected.

### 6.11 Administration

The platform should provide authorized administrators with tools to manage and monitor platform operations.

Requirements should cover:

- Account management.
- Provider management.
- Service category management.
- Booking oversight.
- Support operations.
- Audit history.
- Operational reporting.
- Administrative permissions.

## 7. Non-Functional Requirement Areas

Non-functional requirements define the quality and operational expectations of Pellora.

### 7.1 Security

The platform must protect accounts, application data, and business operations.

Security requirements should cover:

- Authentication and authorization.
- Object-level access control.
- Secure API communication.
- Input validation.
- Data protection.
- Secret management.
- Secure file handling.
- Audit logging.
- Vulnerability management.

### 7.2 Performance

The platform should provide responsive user experiences and efficient backend operations.

Performance requirements should address:

- API response times.
- Database query efficiency.
- Availability calculation performance.
- Booking submission performance.
- Frontend loading performance.
- Mobile application responsiveness.
- Background task execution.

Quantitative targets must be established using expected traffic and workload assumptions.

### 7.3 Reliability and Availability

The platform should handle operational failures without silently corrupting booking data.

Requirements should address:

- Database integrity.
- Booking concurrency.
- External integration failures.
- Retry behavior.
- Background task reliability.
- Backup and recovery.
- Health checks.
- Failure monitoring.

### 7.4 Scalability

The architecture should support growth in:

- Customers.
- Providers.
- Staff members.
- Service listings.
- Bookings.
- API requests.
- Notification volume.

Scaling decisions should be based on observed usage and performance requirements.

### 7.5 Usability

The platform should provide clear and understandable workflows for customers, providers, staff, and administrators.

Important workflows should minimize unnecessary steps and provide useful feedback when an operation succeeds or fails.

### 7.6 Accessibility

The web and mobile applications should support users with different accessibility needs.

Requirements should address:

- Screen reader compatibility.
- Keyboard navigation on web.
- Text readability.
- Color contrast.
- Touch target sizes.
- Form labels and error messages.
- Accessible navigation.

### 7.7 Maintainability

The codebase should remain understandable, testable, and maintainable.

Requirements should cover:

- Consistent coding standards.
- Modular architecture.
- Automated testing.
- API documentation.
- Version control.
- Dependency management.
- Technical documentation.

### 7.8 Compatibility

The platform should support agreed browser, operating system, and device versions.

The supported compatibility matrix must be established before release.

## 8. Initial Release Scope

The initial delivery approach prioritizes the web application.

### 8.1 Initial Web Pilot

The initial web pilot is expected to focus on the essential booking experience.

Indicative capabilities include:

- Customer account access.
- Provider discovery.
- Service discovery.
- Provider profile management.
- Service management.
- Staff management.
- Availability management.
- Booking creation and management.
- Basic booking notifications.
- Administrative oversight.

The exact pilot scope and acceptance criteria must be approved before release.

### 8.2 Mobile Application

The Flutter application follows the initial web pilot.

It should provide the agreed customer and provider workflows through the shared backend API.

The mobile release scope will be refined based on the web pilot and product priorities.

### 8.3 Future Capabilities

The following capabilities are planned for future consideration:

- Payment gateway integration.
- Maps and location services.
- Advanced provider analytics.
- Additional automated communication channels.
- Expanded reporting.
- More advanced scheduling and business management features.

These items should not be treated as committed release features until approved.

## 9. Integration Scope and Status

| Integration | Current direction | Status |
|---|---|---|
| Email | Transactional email notifications | Provider not selected |
| Push notifications | Firebase Cloud Messaging | Planned |
| WhatsApp | Click-to-chat using official WhatsApp links | Initial approach |
| File storage | External or managed storage abstraction | Provider not selected |
| Maps and location | Address and location support | Future |
| Payments | External payment gateway | Future |

Integration requirements must define security, configuration, failure handling, monitoring, and testing expectations.

## 10. Out of Scope for the Initial Baseline

The following capabilities are not established as initial release commitments:

- Automated WhatsApp message delivery.
- Payment gateway processing.
- Automated refunds.
- Advanced route optimization.
- Complex travel-time scheduling.
- Provider settlement and commission management.
- Advanced marketing automation.
- Enterprise-level multi-organization administration.
- Advanced analytics and forecasting.

These capabilities may be introduced through approved future requirements.

## 11. Assumptions

The initial requirements baseline uses the following assumptions:

1. Pellora is a service-booking platform rather than a general e-commerce marketplace.
2. Customers book services offered by providers.
3. Providers control their service offerings and business schedules.
4. Providers may manage multiple staff members.
5. A booking may take place at a provider location, customer home, or event venue.
6. The backend is the authoritative source for business rules and booking validation.
7. Angular and Flutter use a shared backend API.
8. PostgreSQL is the primary relational database.
9. Booking timestamps are stored in UTC.
10. Appointment times are displayed using the relevant business timezone, with Asia/Kolkata as the default.
11. External integrations must not compromise core booking data integrity.

These assumptions should be reviewed as product and implementation decisions become more specific.

## 12. Constraints

The initial technical and product constraints include:

- Backend development uses Django and Django REST Framework.
- Web development uses Angular and TypeScript.
- Mobile development uses Flutter and Dart.
- PostgreSQL is the primary database.
- API communication follows documented REST conventions.
- Authentication and authorization are enforced by the backend.
- Booking conflicts must be prevented through reliable transactional and database-level controls.
- External integrations require secure, environment-specific configuration.
- The initial web pilot precedes the mobile application release.

Hosting providers, production infrastructure, email services, file storage providers, and payment gateways remain undecided.

## 13. Dependencies

Requirements and implementation may depend on:

| Dependency | Related requirements |
|---|---|
| Authentication architecture | Accounts, roles, permissions |
| Provider onboarding policy | Provider registration and discovery |
| Service catalog structure | Service discovery and booking |
| Staff assignment model | Availability and scheduling |
| Scheduling policies | Availability and booking |
| Cancellation policy | Booking lifecycle and refunds |
| Notification providers | Customer and provider communication |
| File storage provider | Profile and service media |
| Maps provider | Address and location capabilities |
| Payment gateway | Payments and refunds |
| Hosting infrastructure | Availability, performance, deployment |

A dependency should be considered unresolved until the relevant decision is documented and approved.

## 14. Requirement Priority and Status

Requirements should use the priority and status conventions defined in `README.md`.

### 14.1 Priority

| Priority | Meaning |
|---|---|
| Must Have | Essential for the agreed release or capability |
| Should Have | Important but not essential for the initial release |
| Could Have | Valuable enhancement that may be deferred |
| Won't Have Now | Explicitly excluded from the current scope |

### 14.2 Status

| Status | Meaning |
|---|---|
| Proposed | Identified but not approved |
| Under Review | Being evaluated |
| Approved | Accepted as a requirement |
| In Progress | Implementation has started |
| Implemented | Development is complete |
| Verified | Acceptance criteria have been tested |
| Deferred | Postponed to a future release |
| Rejected | Not accepted |

A requirement should not be marked implemented or verified merely because it appears in a design document.

## 15. Traceability

Requirements should connect to the relevant product and technical documentation.

| Requirement area | Related documentation |
|---|---|
| Product and business model | `technical/domain/` |
| User roles and permissions | `technical/security/` and `technical/domain/` |
| Booking and scheduling | `technical/domain/booking-domain.md`, `technical/api/booking-endpoints.md` |
| Services and providers | `technical/domain/service-catalog.md`, `technical/api/service-endpoints.md` |
| Availability | `technical/domain/availability-and-scheduling.md`, `technical/api/availability-endpoints.md` |
| API behavior | `technical/api/` |
| Backend implementation | `technical/backend/` |
| Web application | `technical/frontend/` |
| Mobile application | `technical/mobile/` |
| Database design | `technical/database/` |
| External integrations | `technical/integrations/` |
| Security | `technical/security/` |
| Testing and verification | `technical/testing/` |
| Deployment and operations | `technical/devops/`, `technical/monitoring/` |

Each approved requirement should have a unique identifier and, where applicable, linked implementation tasks and test cases.

## 16. Open Decisions

The following decisions require further clarification or approval:

- Customer registration and verification methods.
- Provider onboarding and approval rules.
- Staff login and account permissions.
- Provider and staff scheduling policies.
- Service category ownership and management.
- Service pricing and duration rules.
- Appointment buffers and travel-time calculations.
- Booking expiration and automatic confirmation policies.
- Cancellation deadlines and applicable fees.
- No-show handling.
- Notification preferences and reminder schedules.
- Review eligibility and moderation rules.
- Payment gateway and payment timing.
- Refund policies.
- Provider commission and settlement models.
- Administrative roles and permission boundaries.
- Production hosting and infrastructure.
- External service providers.

These decisions should be tracked rather than silently assumed during development.

## 17. Review and Maintenance

This document should be reviewed when:

- Product scope changes.
- New user roles are introduced.
- A major feature is added or removed.
- Business policies change.
- Technical constraints affect product behavior.
- Release scope changes.
- An unresolved assumption becomes an approved decision.

Changes should be reflected in the detailed requirement documents and relevant technical documentation.

## 18. Baseline Principle

This document represents an initial requirements baseline, not a declaration that every described capability has been implemented.

Confirmed product context, proposed functionality, and unresolved decisions must remain distinguishable.

Only approved requirements should become binding implementation and acceptance commitments.