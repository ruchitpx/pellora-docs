# Pellora – Risks and Mitigation

## 1. Overview

Pellora may face risks during product development, provider onboarding, customer adoption, business operations and future expansion.

This document identifies important risks and defines strategies to reduce their impact.

The objective is to:

- Identify risks early.
- Reduce business uncertainty.
- Protect customer and provider information.
- Maintain platform reliability.
- Prevent operational failures.
- Support sustainable business growth.

## 2. Risk Assessment Method

Each risk is evaluated using two dimensions.

### Probability

| Level | Description |
|---|---|
| Low | Unlikely to happen |
| Medium | Could happen |
| High | Likely to happen |

### Impact

| Level | Description |
|---|---|
| Low | Limited operational impact |
| Medium | Noticeable business or technical impact |
| High | Significant business, financial or security impact |
| Critical | Could seriously affect the platform or its users |

### Risk Priority

Risk priority should consider both probability and impact.

Critical and high-priority risks should receive attention before launch.

## 3. Business Risks

### 3.1 Low Provider Adoption

**Description:** Providers may not be interested in using Pellora.

**Possible Causes:**
- Existing booking methods are sufficient.
- Providers do not understand the benefits.
- Onboarding is complicated.
- Providers are uncomfortable with technology.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Interview providers before development.
- Demonstrate the product.
- Keep onboarding simple.
- Provide personal onboarding assistance.
- Offer a limited pilot period.
- Collect feedback regularly.

### 3.2 Low Customer Adoption

**Description:** Customers may continue booking through phone calls or messaging applications.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Create simple booking pages.
- Minimize booking steps.
- Support mobile browsers.
- Make booking information clear.
- Allow providers to share booking links.
- Avoid forcing customers to install an application.

### 3.3 Providers Unwilling to Pay

**Description:** Providers may use the free version but refuse paid subscriptions.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Validate pricing during the pilot.
- Understand provider budgets.
- Demonstrate measurable business value.
- Offer clearly differentiated plans.
- Avoid building expensive features without demand.

### 3.4 Strong Competition

**Description:** Existing booking platforms may offer similar or more advanced functionality.

**Impact:** High

**Probability:** High

**Mitigation:**
- Focus on smaller businesses.
- Provide localized onboarding.
- Support relevant regional languages.
- Understand local provider requirements.
- Differentiate through simplicity and service quality.

### 3.5 Unclear Product Positioning

**Description:** Customers and providers may not understand what Pellora offers.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Maintain clear product messaging.
- Focus initially on provider booking management.
- Explain the benefits using real examples.
- Avoid marketing too many future features.

## 4. Technical Risks

### 4.1 Double Booking

**Description:** Two customers may receive the same appointment slot.

**Impact:** Critical

**Probability:** Medium

**Mitigation:**
- Validate availability on the backend.
- Use database transactions.
- Apply appropriate database constraints and locking strategies.
- Recheck availability during booking creation.
- Test simultaneous booking requests.
- Never rely only on frontend availability checks.

### 4.2 Application Downtime

**Description:** Pellora may become unavailable because of server or infrastructure failures.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Use reliable hosting.
- Configure application monitoring.
- Maintain backups.
- Implement health checks.
- Document recovery procedures.
- Monitor server resources.

### 4.3 Data Loss

**Description:** Customer, provider or booking information may be lost.

**Impact:** Critical

**Probability:** Low

**Mitigation:**
- Schedule PostgreSQL backups.
- Test backup restoration.
- Restrict database access.
- Monitor database health.
- Maintain secure backup storage.
- Define recovery objectives.

### 4.4 Poor Performance

**Description:** Pages and APIs may become slow as usage increases.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Optimize database queries.
- Add appropriate indexes.
- Implement pagination.
- Monitor API response times.
- Use caching where appropriate.
- Perform load testing.

### 4.5 API Integration Failures

**Description:** Angular or Flutter applications may fail to communicate correctly with backend services.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Maintain consistent API contracts.
- Use standard error responses.
- Document API endpoints.
- Implement integration tests.
- Handle network failures gracefully.
- Version APIs when necessary.

### 4.6 Third-Party Service Failure

**Description:** Email, SMS, hosting or payment providers may experience outages.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Monitor third-party dependencies.
- Implement retry mechanisms where appropriate.
- Maintain notification delivery status.
- Avoid making booking creation dependent on immediate notification delivery.
- Define fallback procedures.

## 5. Security and Privacy Risks

### 5.1 Unauthorized Access

**Description:** Users may access information or functionality outside their permissions.

**Impact:** Critical

**Probability:** Medium

**Mitigation:**
- Implement role-based permissions.
- Validate ownership of requested resources.
- Enforce authorization on the backend.
- Protect administrative endpoints.
- Test cross-role access restrictions.

### 5.2 Personal Data Exposure

**Description:** Customer or provider information may be exposed to unauthorized parties.

**Impact:** Critical

**Probability:** Medium

**Mitigation:**
- Collect only necessary information.
- Apply access restrictions.
- Encrypt data in transit.
- Protect sensitive information at rest.
- Secure logs and backups.
- Establish incident response procedures.

### 5.3 Account Compromise

**Description:** An unauthorized person may gain access to an account.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Use secure authentication.
- Apply password security controls.
- Implement appropriate session management.
- Provide secure password recovery.
- Introduce multi-factor authentication where appropriate.
- Monitor suspicious login activity.

### 5.4 Spam and Fake Bookings

**Description:** Users may create fake appointments or abuse booking functionality.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Apply rate limiting.
- Introduce appropriate verification.
- Monitor unusual booking patterns.
- Allow providers to report suspicious activity.
- Implement cancellation and abuse controls.

### 5.5 Security Vulnerabilities

**Description:** Application vulnerabilities may allow attacks against the platform.

**Impact:** Critical

**Probability:** Medium

**Mitigation:**
- Follow secure coding practices.
- Validate user input.
- Keep dependencies updated.
- Protect secrets and credentials.
- Perform security testing.
- Review permissions regularly.
- Maintain vulnerability remediation procedures.

## 6. Operational Risks

### 6.1 Provider Onboarding Difficulties

**Description:** Providers may struggle to configure profiles, services and staff schedules.

**Impact:** Medium

**Probability:** High

**Mitigation:**
- Provide onboarding guidance.
- Use simple forms.
- Offer assisted setup.
- Provide clear instructions.
- Collect onboarding feedback.

### 6.2 Incorrect Availability Configuration

**Description:** Providers may configure incorrect working hours, breaks or staff schedules.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Validate schedules.
- Display clear availability information.
- Provide schedule previews.
- Allow providers to manage time off.
- Explain scheduling conflicts.

### 6.3 Notification Delivery Failure

**Description:** Customers or providers may not receive booking notifications.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Track notification status.
- Retry temporary failures.
- Maintain notification logs.
- Provide in-app booking status.
- Avoid treating notification delivery as booking confirmation.

### 6.4 Customer and Provider Disputes

**Description:** Customers and providers may disagree about appointments, cancellations or service expectations.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Define cancellation policies.
- Display booking details clearly.
- Maintain booking history.
- Record status changes.
- Provide complaint reporting.
- Establish support procedures.

## 7. Home-Service and Event Risks

Home-service and event bookings introduce additional operational complexity.

### 7.1 Provider Travel Problems

**Description:** Providers may face delays while travelling to customer locations.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Define service areas.
- Add travel buffers.
- Support travel charges.
- Confirm customer addresses.
- Allow providers to manage travel availability.

### 7.2 Incorrect Customer Location

**Description:** Customers may provide incomplete or incorrect addresses.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Validate address information.
- Request additional location details.
- Allow address confirmation.
- Provide location-sharing capabilities where appropriate.

### 7.3 Personal Safety

**Description:** Home visits may create safety risks for customers or providers.

**Impact:** Critical

**Probability:** Medium

**Mitigation:**
- Verify provider identity where appropriate.
- Maintain booking records.
- Provide reporting and complaint mechanisms.
- Define emergency support procedures.
- Establish provider and customer safety guidelines.

Home services should not be expanded without appropriate operational and safety controls.

## 8. Legal and Compliance Risks

### 8.1 Privacy Law Non-Compliance

**Description:** Pellora may fail to meet applicable data protection requirements.

**Impact:** Critical

**Probability:** Medium

**Mitigation:**
- Review applicable Indian data protection requirements.
- Publish a privacy policy.
- Define data collection purposes.
- Establish retention and deletion policies.
- Implement appropriate consent and user-rights processes.
- Review third-party data processing arrangements.
- Obtain qualified legal guidance.

### 8.2 Tax and Invoicing Issues

**Description:** Subscription billing may not meet applicable tax and invoicing requirements.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Review GST obligations.
- Define invoicing requirements.
- Maintain accurate billing records.
- Consult a qualified tax professional.

### 8.3 Payment Compliance

**Description:** Payment processing may introduce regulatory or security requirements.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Use an appropriate licensed payment gateway.
- Avoid storing raw card information.
- Follow payment provider requirements.
- Review applicable regulatory obligations.

### 8.4 Intellectual Property Conflicts

**Description:** The Pellora name, logo or other assets may conflict with existing intellectual property.

**Impact:** High

**Probability:** Low

**Mitigation:**
- Conduct trademark searches.
- Review domain availability.
- Verify social media handles.
- Maintain ownership records for original assets.
- Obtain legal advice before commercial launch.

## 9. Financial Risks

### 9.1 Higher Development Costs

**Description:** Development may require more resources than expected.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Maintain a focused MVP.
- Prioritize essential features.
- Track development effort.
- Avoid unnecessary scope expansion.
- Review infrastructure costs regularly.

### 9.2 Low Revenue

**Description:** Subscription revenue may not cover operating expenses.

**Impact:** High

**Probability:** Medium

**Mitigation:**
- Validate willingness to pay.
- Monitor subscription conversion.
- Track monthly recurring revenue.
- Control infrastructure costs.
- Review pricing periodically.

### 9.3 Unexpected Infrastructure Expenses

**Description:** Hosting, storage, notifications and monitoring costs may increase.

**Impact:** Medium

**Probability:** Medium

**Mitigation:**
- Set infrastructure budgets.
- Monitor usage.
- Configure cost alerts.
- Optimize database and storage usage.
- Review service providers.

## 10. Risk Register

| ID | Risk | Category | Probability | Impact | Priority |
|---|---|---|---|---|---|
| R01 | Low provider adoption | Business | Medium | High | High |
| R02 | Low customer adoption | Business | Medium | High | High |
| R03 | Providers unwilling to pay | Business | Medium | High | High |
| R04 | Strong competition | Business | High | High | High |
| R05 | Double booking | Technical | Medium | Critical | Critical |
| R06 | Application downtime | Technical | Medium | High | High |
| R07 | Data loss | Technical | Low | Critical | High |
| R08 | Poor performance | Technical | Medium | Medium | Medium |
| R09 | Unauthorized access | Security | Medium | Critical | Critical |
| R10 | Personal data exposure | Privacy | Medium | Critical | Critical |
| R11 | Account compromise | Security | Medium | High | High |
| R12 | Fake bookings | Operational | Medium | Medium | Medium |
| R13 | Incorrect schedules | Operational | Medium | High | High |
| R14 | Notification failures | Operational | Medium | Medium | Medium |
| R15 | Home-service safety issues | Operational | Medium | Critical | Critical |
| R16 | Privacy non-compliance | Legal | Medium | Critical | Critical |
| R17 | Tax and invoicing issues | Legal | Medium | High | High |
| R18 | Development cost overruns | Financial | Medium | High | High |
| R19 | Low subscription revenue | Financial | Medium | High | High |

Risk ratings are initial estimates and must be reviewed as the product develops.

## 11. Incident Response

Pellora should maintain an incident response process.

### Step 1: Detection

Identify the incident through:

- User reports.
- Monitoring alerts.
- Application logs.
- Security alerts.
- Provider complaints.

### Step 2: Assessment

Determine:

- What happened?
- Which services are affected?
- Which users are affected?
- Is personal data involved?
- How severe is the incident?

### Step 3: Containment

Take appropriate action to limit further impact.

Examples:
- Disable affected functionality.
- Restrict compromised accounts.
- Revoke exposed credentials.
- Isolate affected infrastructure.

### Step 4: Resolution

- Fix the underlying problem.
- Restore affected services.
- Validate system integrity.
- Confirm normal operation.

### Step 5: Communication

Notify affected parties and relevant authorities where required by applicable law.

### Step 6: Review

- Document the incident.
- Identify the root cause.
- Record corrective actions.
- Improve preventive controls.

## 12. Risk Monitoring

Risks should be reviewed regularly.

Suggested review schedule:

| Stage | Review Frequency |
|---|---|
| Development | During major development milestones |
| Internal testing | Weekly |
| Pilot | Weekly |
| Commercial launch | Monthly |
| Stable operations | Quarterly |
| Major security incident | Immediately |

## 13. Risk Ownership

Suggested responsibility allocation:

| Risk Area | Responsible Role |
|---|---|
| Business adoption | Product owner |
| Product scope | Product owner |
| Technical architecture | Technical lead |
| Application reliability | Backend and infrastructure team |
| Frontend quality | Frontend team |
| Mobile application quality | Mobile team |
| Security | Technical lead and security owner |
| Privacy and compliance | Business owner with qualified advisors |
| Provider operations | Operations team |
| Customer support | Support team |

In the initial development stage, one person may perform multiple responsibilities.

## 14. Risk Management Principles

- Prioritize user safety.
- Protect customer and provider information.
- Prevent booking conflicts.
- Keep the MVP manageable.
- Validate business assumptions early.
- Monitor operational reliability.
- Address critical vulnerabilities before release.
- Maintain backup and recovery procedures.
- Document incidents and corrective actions.
- Review risks as the product evolves.

## 15. Related Documentation

- [Project Introduction](01-introduction.md)
- [Features and Scope](06-features-and-scope.md)
- [Trust and Safety](10-trust-and-safety.md)
- [Success Metrics](11-success-metrics.md)
- [Product Roadmap](12-product-roadmap.md)
- [Legal and Compliance](14-legal-and-compliance.md)
- [Assumptions and Decisions](15-assumptions-and-decisions.md)

---

**Project:** Pellora  
**Document:** Risks and Mitigation  
**Status:** Proposed  
**Version:** 1.0