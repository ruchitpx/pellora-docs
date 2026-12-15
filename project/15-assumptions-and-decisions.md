# Pellora – Assumptions and Decisions

## 1. Overview

This document maintains a record of the assumptions and decisions that influence Pellora's product, business, technology and development strategy.

Its purpose is to:

- Record important project decisions.
- Separate confirmed decisions from assumptions.
- Track unresolved questions.
- Prevent repeated discussions.
- Maintain consistency across repositories.
- Provide context for future development.

This document should be updated whenever an important project decision changes.

## 2. Decision Status

Each item uses one of the following statuses:

| Status | Meaning |
|---|---|
| Confirmed | Decision has been agreed upon |
| Proposed | Suggested but not finalized |
| Assumption | Currently believed to be true but requires validation |
| Pending | Requires further discussion |
| Rejected | Considered and intentionally not selected |
| Superseded | Replaced by a newer decision |

## 3. Product Assumptions

| ID | Assumption | Status | Validation |
|---|---|---|---|
| PA-01 | Small beauty and grooming businesses need simple booking software | Assumption | Provider interviews |
| PA-02 | Providers prefer a subscription-based business model | Assumption | Pricing interviews |
| PA-03 | Customers prefer simple booking without mandatory app installation | Assumption | Customer testing |
| PA-04 | Providers can manage their schedules digitally | Assumption | Pilot testing |
| PA-05 | Regional language support improves adoption | Assumption | Pilot feedback |
| PA-06 | Providers will share booking links with customers | Assumption | Usage analytics |
| PA-07 | Initial demand can be validated in Surat and nearby areas | Assumption | Local market validation |
| PA-08 | A web application is sufficient for the first release | Assumption | Pilot feedback |

## 4. Business Assumptions

| ID | Assumption | Status | Validation |
|---|---|---|---|
| BA-01 | Pellora will initially operate as B2B SaaS | Confirmed | Product strategy |
| BA-02 | Providers will be the initial paying customers | Confirmed | Business model |
| BA-03 | Subscription revenue will be the primary initial revenue source | Confirmed | Business model |
| BA-04 | A free pilot can help acquire initial providers | Proposed | Pilot results |
| BA-05 | ₹499/month may be suitable for Starter | Assumption | Pricing validation |
| BA-06 | ₹999/month may be suitable for Pro | Assumption | Pricing validation |
| BA-07 | Initial operations will focus on India | Confirmed | Launch strategy |

## 5. Product Decisions

### PD-01: Initial Product Category

**Decision:** Pellora will focus on beauty, grooming and wellness appointment management.

**Status:** Confirmed

### PD-02: Initial Business Model

**Decision:** Pellora will initially operate as a provider-focused SaaS platform.

**Status:** Confirmed

### PD-03: Initial Market

**Decision:** Initial validation will focus on Surat, Gujarat and nearby areas.

**Status:** Confirmed

### PD-04: Initial Booking Location

**Decision:** Provider-location bookings will be prioritized for the MVP.

Home-service and event-venue bookings will receive more complete support in later phases.

**Status:** Confirmed

### PD-05: Public Marketplace

**Decision:** A large public provider-discovery marketplace is outside the initial MVP scope.

**Status:** Confirmed

### PD-06: Online Payments

**Decision:** Online customer payments are outside the initial MVP scope.

Provider subscription billing will be introduced when the commercial model is ready.

**Status:** Confirmed

### PD-07: Mobile Application

**Decision:** The Flutter application is planned, but the web MVP will be developed first.

**Status:** Confirmed

### PD-08: Languages

**Decision:** Initial language support should include:

- English.
- Hindi.
- Gujarati.

**Status:** Confirmed

## 6. Technology Decisions

### TD-01: Backend Framework

**Decision:** Python with Django and Django REST Framework.

**Status:** Confirmed

### TD-02: Database

**Decision:** PostgreSQL.

**Status:** Confirmed

### TD-03: Frontend Framework

**Decision:** Angular.

React was considered but Angular was selected.

**Status:** Confirmed

### TD-04: Mobile Framework

**Decision:** Flutter with Dart.

**Status:** Confirmed

### TD-05: Backend Architecture

**Decision:** Use Django REST Framework to expose APIs consumed by the Angular frontend and Flutter mobile application.

**Status:** Confirmed

### TD-06: Database Architecture

**Decision:** PostgreSQL will be the primary relational database.

**Status:** Confirmed

### TD-07: Repository Strategy

**Decision:** Maintain separate repositories for backend, frontend, mobile application and documentation.

**Status:** Confirmed

## 7. Repository Decisions

The following repositories have already been created.

| Repository | Responsibility | Status |
|---|---|---|
| pellora-back | Django backend | Created |
| pellora-front | Angular frontend | Created |
| pellora-app | Flutter mobile application | Created |
| pellora-docs | Project documentation | Created |

All repositories are initially intended to be private.

## 8. User Role Decisions

The initial platform will support the following roles:

| Role | Responsibility |
|---|---|
| Customer | Discover and book services through provider booking pages |
| Provider Owner | Manage business, services, staff and appointments |
| Staff | Manage permitted appointments and availability |
| Admin | Manage platform users, providers and operations |

**Status:** Confirmed

Additional permissions may be introduced as the platform evolves.

## 9. MVP Scope Decisions

### Included in MVP

- User authentication.
- Role-based access.
- Provider registration.
- Provider profile management.
- Provider approval.
- Service management.
- Staff management.
- Working hours.
- Staff availability.
- Booking management.
- Booking confirmation.
- Booking cancellation.
- Booking rescheduling.
- Provider dashboard.
- Basic administration.
- Responsive web interface.
- English, Hindi and Gujarati language foundations.

### Excluded from MVP

- Large public marketplace.
- Online customer payments.
- Full Flutter mobile application.
- Advanced analytics.
- Customer reviews and ratings.
- Advanced home-service travel management.
- Advanced event booking.
- Medical and clinical services.
- Product sales.

**Status:** Confirmed

## 10. Pricing Decisions

Initial pricing hypotheses:

| Plan | Proposed Price | Status |
|---|---:|---|
| Free Pilot | Limited trial period | Proposed |
| Starter | ₹499/month | Assumption |
| Pro | ₹999/month | Assumption |

These prices are not final.

Pricing must be validated through provider interviews and pilot usage.

## 11. Pending Business Decisions

| ID | Decision | Status | Next Action |
|---|---|---|---|
| PB-01 | Final legal business structure | Pending | Consult professional |
| PB-02 | Final subscription pricing | Pending | Validate with providers |
| PB-03 | Subscription billing frequency | Pending | Define pricing model |
| PB-04 | Free-plan availability | Pending | Evaluate business economics |
| PB-05 | Refund policy | Pending | Legal review |
| PB-06 | Provider verification requirements | Pending | Define verification policy |
| PB-07 | Provider onboarding process | Pending | Pilot validation |
| PB-08 | Customer support channels | Pending | Define operations |

## 12. Pending Technical Decisions

| ID | Decision | Status | Next Action |
|---|---|---|---|
| PT-01 | Hosting provider | Pending | Evaluate infrastructure |
| PT-02 | CI/CD platform | Pending | Define deployment strategy |
| PT-03 | Authentication implementation | Pending | Complete security design |
| PT-04 | Email provider | Pending | Evaluate service providers |
| PT-05 | SMS provider | Pending | Evaluate service providers |
| PT-06 | Background job processing | Pending | Define notification architecture |
| PT-07 | Caching strategy | Pending | Evaluate performance needs |
| PT-08 | File storage provider | Pending | Define storage requirements |
| PT-09 | Monitoring solution | Pending | Define observability stack |
| PT-10 | Payment gateway | Pending | Evaluate before payment launch |
| PT-11 | Flutter release strategy | Pending | Define after web MVP validation |

## 13. Open Product Questions

The following questions require further research or product decisions.

### Provider Management

- Can one provider manage multiple branches?
- Can staff work across multiple branches?
- Should providers be able to invite staff?
- What verification information should be mandatory?

### Booking Management

- Should customers book without creating accounts?
- How long should a booking remain pending?
- Should providers manually approve every booking?
- What should happen when a provider does not respond?
- How should cancellation fees work in future releases?

### Services

- Can a provider offer multiple service categories?
- Can services have different durations?
- Should staff have service-specific permissions?
- Should providers create packages?

### Notifications

- Which notifications should use email?
- Which notifications should use SMS?
- Should WhatsApp notifications be introduced?
- How should notification failures be handled?

### Business Model

- Should the free plan remain available permanently?
- Should pricing depend on staff count?
- Should pricing depend on branches?
- Should advanced reporting be a paid feature?

## 14. Assumption Validation Process

Every important assumption should eventually be validated.

Suggested process:

1. Record the assumption.
2. Identify why it matters.
3. Define how it can be tested.
4. Collect evidence.
5. Evaluate the result.
6. Confirm, revise or reject the assumption.
7. Update this document.

### Example

**Assumption:** Providers are willing to pay ₹499 per month.

**Validation Method:**
- Interview 10 providers.
- Demonstrate Pellora.
- Ask about willingness to pay.
- Offer the proposed plan.
- Measure actual paid conversions.

**Possible Outcomes:**
- Confirmed.
- Requires pricing adjustment.
- Rejected.

## 15. Decision Change Management

When a decision changes:

- Update the original decision.
- Record the previous value.
- Explain the reason for the change.
- Record the new decision date.
- Identify affected documentation.
- Update relevant technical specifications.
- Notify relevant contributors.

Do not silently overwrite important architectural or business decisions.

## 16. Decision History

| Date | Decision ID | Change | Reason |
|---|---|---|---|
| 2026-12-15 | TD-01 | Selected Python, Django and DRF | Backend technology selection |
| 2026-12-15 | TD-02 | Selected PostgreSQL | Database selection |
| 2026-12-15 | TD-03 | Selected Angular instead of React | Frontend technology selection |
| 2026-12-15 | TD-04 | Selected Flutter and Dart | Mobile technology selection |
| 2026-12-15 | PD-01 | Defined beauty, grooming and wellness focus | Product direction |
| 2026-12-15 | PD-02 | Selected provider-focused SaaS model | Business direction |
| 2026-12-15 | PD-04 | Prioritized provider-location bookings | MVP scope |
| 2026-12-15 | TD-07 | Created four separate repositories | Repository organization |

Future decisions should be appended to this table.

## 17. Related Documentation

- [Project Introduction](01-introduction.md)
- [Vision and Mission](02-vision-and-mission.md)
- [Features and Scope](06-features-and-scope.md)
- [Business Model](09-business-model.md)
- [Product Roadmap](12-product-roadmap.md)
- [Risks and Mitigation](13-risks-and-mitigation.md)
- [Legal and Compliance](14-legal-and-compliance.md)

---

**Project:** Pellora  
**Document:** Assumptions and Decisions  
**Status:** Living Document  
**Version:** 1.0