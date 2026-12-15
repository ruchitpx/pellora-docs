# Pellora – Product Roadmap

## 1. Overview

The Pellora product roadmap defines the planned development and business milestones.

The roadmap follows an incremental approach:

1. Project foundation.
2. MVP development.
3. Internal testing.
4. Pilot launch.
5. Product validation.
6. Commercial launch.
7. Product expansion.
8. Long-term growth.

The primary objective is to validate the core booking platform before investing in advanced features.

## 2. Product Development Strategy

Pellora will follow these principles:

- Build essential features first.
- Validate assumptions with real providers.
- Prioritize booking reliability.
- Avoid unnecessary complexity.
- Release features incrementally.
- Collect feedback after every major release.
- Expand only when the core product demonstrates value.

## 3. Development Phases

| Phase | Name | Primary Objective |
|---|---|---|
| Phase 0 | Foundation | Establish project and technical foundation |
| Phase 1 | MVP Development | Build core booking functionality |
| Phase 2 | Internal Testing | Validate functionality and reliability |
| Phase 3 | Pilot Launch | Test with selected providers |
| Phase 4 | Product Improvement | Improve usability and stability |
| Phase 5 | Commercial Launch | Introduce paid subscriptions |
| Phase 6 | Product Expansion | Introduce advanced features |
| Phase 7 | Growth | Expand providers and markets |

## 4. Phase 0 – Project Foundation

**Objective:** Prepare the project for development.

### Tasks

- Finalize product requirements.
- Complete project documentation.
- Finalize system architecture.
- Define database design.
- Establish GitHub repositories.
- Configure development environments.
- Establish coding standards.
- Define API conventions.
- Configure CI/CD foundations.
- Define security requirements.

### Repositories

| Repository | Responsibility |
|---|---|
| pellora-back | Django backend |
| pellora-front | Angular frontend |
| pellora-app | Flutter mobile application |
| pellora-docs | Project and technical documentation |

### Completion Criteria

- Repository structure is ready.
- Development environments are configured.
- Core architecture is documented.
- MVP requirements are agreed upon.
- Initial development tasks are defined.

**Priority:** Critical

## 5. Phase 1 – MVP Development

**Objective:** Build the first usable version of Pellora.

### 5.1 Backend Development

Repository: `pellora-back`

Tasks:

- Initialize Django project.
- Configure Django REST Framework.
- Configure PostgreSQL.
- Implement authentication.
- Implement user roles and permissions.
- Implement provider management.
- Implement service management.
- Implement staff management.
- Implement working schedules.
- Implement availability calculation.
- Implement booking management.
- Implement booking status transitions.
- Implement administrative APIs.
- Implement initial notification support.

### 5.2 Frontend Development

Repository: `pellora-front`

Tasks:

- Initialize Angular application.
- Configure application routing.
- Create authentication pages.
- Create customer booking pages.
- Create provider dashboard.
- Create service management screens.
- Create staff management screens.
- Create availability management screens.
- Create appointment management screens.
- Create administrative screens.
- Implement API integration.
- Implement responsive layouts.

### 5.3 Mobile Application Preparation

Repository: `pellora-app`

The Flutter application is not required for the first web MVP.

Initial tasks may include:

- Initialize Flutter project.
- Establish application structure.
- Define API integration conventions.
- Document mobile application requirements.

Full mobile development is deferred until the web MVP is validated.

### Completion Criteria

- Providers can register.
- Administrators can approve providers.
- Providers can configure services.
- Providers can manage staff.
- Providers can configure availability.
- Customers can book appointments.
- Providers can manage bookings.
- The system prevents double bookings.
- Users can access role-appropriate dashboards.

**Priority:** Critical

## 6. Phase 2 – Internal Testing

**Objective:** Validate the MVP before onboarding real providers.

### Testing Areas

#### Functional Testing
- Registration.
- Login.
- Provider approval.
- Service management.
- Staff management.
- Availability management.
- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Booking rescheduling.

#### Security Testing
- Authentication.
- Authorization.
- Role-based access.
- Unauthorized API requests.
- Input validation.
- Sensitive information protection.

#### Booking Reliability Testing
- Simultaneous booking attempts.
- Conflicting appointments.
- Staff availability.
- Break schedules.
- Time-off schedules.
- Rescheduling conflicts.

#### User Experience Testing
- Customer booking experience.
- Provider dashboard.
- Mobile browser responsiveness.
- Form validation.
- Error messages.

### Completion Criteria

- Critical defects are resolved.
- Booking workflows pass testing.
- Authorization rules work correctly.
- No known critical double-booking issue remains.
- Backup and recovery procedures are tested.
- The MVP is ready for controlled pilot usage.

**Priority:** Critical

## 7. Phase 3 – Pilot Launch

**Objective:** Validate Pellora with real businesses.

### Pilot Target

- 5 providers agree to participate.
- At least 3 providers are willing to consider paid plans.
- 3–5 providers actively use Pellora weekly.
- At least four consecutive weeks of active usage.

### Activities

- Identify local providers.
- Demonstrate Pellora.
- Register pilot providers.
- Help configure business profiles.
- Add services.
- Configure staff schedules.
- Activate booking pages.
- Observe real customer bookings.
- Collect provider feedback.
- Collect customer feedback.

### Pilot Evaluation

Evaluate:

- Provider onboarding experience.
- Booking conversion.
- Appointment reliability.
- Provider engagement.
- Customer satisfaction.
- Missing functionality.
- Willingness to pay.

### Completion Criteria

- Providers can use Pellora independently.
- Real customer bookings are processed.
- Booking workflows are reliable.
- Feedback is documented.
- Commercial interest is evaluated.

**Priority:** Critical

## 8. Phase 4 – Product Improvement

**Objective:** Improve the product based on pilot feedback.

### Planned Improvements

- Improve booking experience.
- Improve provider onboarding.
- Improve dashboard usability.
- Improve scheduling workflows.
- Improve notification delivery.
- Add customer booking history.
- Improve reporting.
- Add additional validation.
- Fix pilot-discovered defects.
- Improve application performance.

### Completion Criteria

- Critical pilot feedback is addressed.
- Provider experience improves.
- Customer booking experience improves.
- Platform stability is maintained.

**Priority:** High

## 9. Phase 5 – Commercial Launch

**Objective:** Introduce paid subscriptions.

### Planned Features

- Subscription plans.
- Starter plan.
- Pro plan.
- Subscription management.
- Billing history.
- Payment gateway integration.
- Subscription renewal.
- Plan upgrades and downgrades.
- Subscription cancellation.
- Invoice generation.

### Initial Pricing Hypotheses

| Plan | Proposed Price |
|---|---:|
| Starter | ₹499/month |
| Pro | ₹999/month |

These prices must be validated with providers.

### Business Activities

- Prepare pricing information.
- Define subscription terms.
- Establish support processes.
- Complete legal and tax reviews.
- Introduce paid provider onboarding.
- Monitor subscription conversion.

### Completion Criteria

- Providers can subscribe.
- Subscription status is managed correctly.
- Billing records are available.
- Payment failures are handled.
- Subscription support procedures are documented.

**Priority:** High

## 10. Phase 6 – Product Expansion

**Objective:** Introduce advanced capabilities.

### 10.1 Home-Service Management

Features:
- Service areas.
- Customer addresses.
- Travel-time buffers.
- Travel charges.
- Home-service availability.
- Location confirmation.

### 10.2 Bridal and Event Booking

Features:
- Event requests.
- Event dates.
- Venue information.
- Multiple service requirements.
- Package management.
- Quotations.
- Event scheduling.

### 10.3 Reviews and Ratings

Features:
- Customer ratings.
- Customer reviews.
- Review moderation.
- Provider responses.
- Review reporting.

### 10.4 Advanced Business Analytics

Features:
- Booking reports.
- Revenue reports.
- Staff performance.
- Popular services.
- Customer retention.
- Business trends.

### 10.5 Public Marketplace

Features:
- Provider discovery.
- Location-based search.
- Service filters.
- Provider comparison.
- Customer reviews.
- Public booking experience.

**Priority:** Medium

## 11. Phase 7 – Mobile Application

**Objective:** Extend Pellora to Android and iOS.

Repository: `pellora-app`

Technology:
- Flutter.
- Dart.

### Planned Customer Features

- Registration and login.
- Provider discovery.
- Service browsing.
- Appointment booking.
- Booking history.
- Cancellation and rescheduling.
- Notifications.

### Planned Provider Features

- Provider dashboard.
- Appointment management.
- Staff availability.
- Service management.
- Business reports.

### Completion Criteria

- Mobile application integrates with backend APIs.
- Authentication works securely.
- Booking workflows function correctly.
- Notifications work as expected.
- Android and iOS releases pass testing.

**Priority:** Medium

## 12. Phase 8 – Growth and Expansion

**Objective:** Expand Pellora's provider network and business capabilities.

### Planned Initiatives

- Expand to additional Indian cities.
- Increase provider acquisition.
- Improve customer discovery.
- Introduce referral programs.
- Expand language support.
- Introduce multi-location management.
- Improve analytics.
- Build strategic partnerships.
- Evaluate international expansion.

**Priority:** Long-term

## 13. Roadmap Summary

| Phase | Deliverable | Priority |
|---|---|---|
| 0 | Project foundation | Critical |
| 1 | Web MVP | Critical |
| 2 | Internal testing | Critical |
| 3 | Provider pilot | Critical |
| 4 | Product improvements | High |
| 5 | Paid subscriptions | High |
| 6 | Advanced features | Medium |
| 7 | Flutter mobile application | Medium |
| 8 | Business expansion | Long-term |

## 14. Release Strategy

Pellora should use incremental releases.

### Development Release

Used by the development team.

Purpose:
- Validate new features.
- Identify defects.
- Test integrations.

### Testing Release

Used for internal testing.

Purpose:
- Validate complete workflows.
- Test security.
- Test booking reliability.

### Pilot Release

Used by selected providers.

Purpose:
- Validate real business usage.
- Collect feedback.
- Identify product gaps.

### Production Release

Used by approved customers and providers.

Purpose:
- Operate the commercial platform.
- Support paying providers.
- Monitor performance and reliability.

## 15. Roadmap Prioritization Rules

New features should be evaluated based on:

1. Customer value.
2. Provider value.
3. Business impact.
4. Development effort.
5. Operational complexity.
6. Security and compliance requirements.
7. Dependencies.
8. Impact on the MVP release.

A feature should not be added simply because a competitor provides it.

## 16. Roadmap Dependencies

| Feature | Dependency |
|---|---|
| Customer booking | Provider, service and availability management |
| Staff scheduling | Staff management |
| Booking notifications | Booking event processing |
| Online payments | Payment gateway and billing design |
| Subscriptions | Subscription and billing management |
| Home services | Location and travel management |
| Event bookings | Event and package management |
| Marketplace | Provider profiles and discovery |
| Mobile application | Stable backend APIs |
| Advanced analytics | Reliable application data |

## 17. Roadmap Governance

The roadmap should be reviewed regularly.

Rules:

- Update progress after each development milestone.
- Record completed features.
- Document postponed features.
- Record changes to priorities.
- Identify blocked tasks.
- Review pilot feedback.
- Reassess assumptions.
- Avoid unnecessary scope expansion.

Roadmap dates should be assigned only after development estimates and available resources are understood.

## 18. Related Documentation

- [Project Introduction](01-introduction.md)
- [Features and Scope](06-features-and-scope.md)
- [Business Model](09-business-model.md)
- [Success Metrics](11-success-metrics.md)
- [Risks and Mitigation](13-risks-and-mitigation.md)
- [Assumptions and Decisions](15-assumptions-and-decisions.md)

---

**Project:** Pellora  
**Document:** Product Roadmap  
**Status:** Proposed  
**Version:** 1.0