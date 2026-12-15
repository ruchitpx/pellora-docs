# Pellora – Success Metrics and KPIs

## 1. Overview

Success metrics help Pellora measure whether the product is solving real problems for providers and customers.

The initial focus is not rapid growth. It is validating that providers find Pellora useful enough to use regularly and eventually pay for it.

This document defines the key performance indicators (KPIs), measurement methods and initial success targets.

## 2. Business Objectives

Pellora's initial business objectives are:

1. Validate the need for a digital appointment management platform.
2. Acquire the first group of providers.
3. Successfully onboard providers.
4. Generate real customer bookings.
5. Prevent appointment conflicts.
6. Improve provider appointment management.
7. Validate willingness to pay.
8. Establish a foundation for recurring revenue.

## 3. North Star Metric

### Weekly Active Providers with Booking Activity

The initial North Star Metric will be:

**Number of providers who actively use Pellora and manage at least one booking during a week.**

This metric indicates whether providers are receiving practical value from the platform.

A provider should be considered active when they perform a meaningful business action, such as:

- Managing an appointment.
- Confirming a booking.
- Updating availability.
- Managing services.
- Reviewing customer bookings.

For the North Star Metric, at least one booking-related action should be recorded during the measurement week.

## 4. MVP Success Criteria

The initial pilot should aim to achieve the following:

| Metric | Initial Target |
|---|---:|
| Providers agreeing to participate | 5 |
| Providers willing to consider paid plans | 3 or more |
| Weekly active providers | 3–5 |
| Active usage duration | 4 consecutive weeks |
| Booking activity | Real customer bookings |
| Double-booking incidents | 0 |
| Provider feedback | Collected regularly |
| Customer feedback | Collected during pilot |

These are initial validation targets, not guaranteed business outcomes.

## 5. Provider Acquisition Metrics

These metrics measure the effectiveness of provider acquisition.

| Metric | Description |
|---|---|
| Providers contacted | Total businesses approached |
| Provider demonstrations | Number of product demonstrations |
| Provider registrations | Number of registered providers |
| Approved providers | Number of approved providers |
| Onboarded providers | Providers who complete setup |
| Pilot providers | Providers participating in testing |

### Provider Conversion Rate

```text
Provider Conversion Rate
=
Number of Registered Providers
/
Number of Providers Contacted
× 100
```

### Provider Onboarding Completion Rate

```text
Onboarding Completion Rate
=
Number of Fully Onboarded Providers
/
Number of Registered Providers
× 100
```

## 6. Provider Activation Metrics

Provider registration alone does not indicate product adoption.

A provider is considered activated when they:

1. Complete their business profile.
2. Add at least one active service.
3. Configure working hours.
4. Configure staff availability where applicable.
5. Publish or activate their booking page.
6. Become ready to accept bookings.

### Activation Rate

```text
Provider Activation Rate
=
Number of Activated Providers
/
Number of Approved Providers
× 100
```

## 7. Provider Engagement Metrics

These metrics measure how frequently providers use Pellora.

| Metric | Description |
|---|---|
| Daily Active Providers | Providers active during a day |
| Weekly Active Providers | Providers active during a week |
| Monthly Active Providers | Providers active during a month |
| Bookings per Provider | Average booking volume |
| Service Updates | Number of service changes |
| Schedule Updates | Number of availability changes |
| Appointment Actions | Number of booking-related actions |

### Weekly Active Provider Rate

```text
Weekly Active Provider Rate
=
Weekly Active Providers
/
Total Activated Providers
× 100
```

## 8. Customer Booking Metrics

These metrics measure the effectiveness of the customer booking experience.

| Metric | Description |
|---|---|
| Booking Page Visits | Total booking page visits |
| Booking Initiations | Customers who start booking |
| Booking Requests | Submitted booking requests |
| Confirmed Bookings | Accepted appointments |
| Completed Bookings | Successfully completed appointments |
| Cancelled Bookings | Cancelled appointments |
| Rejected Bookings | Rejected requests |
| No-show Bookings | Customers who did not attend |

### Booking Conversion Rate

```text
Booking Conversion Rate
=
Number of Submitted Bookings
/
Number of Unique Booking Page Visitors
× 100
```

### Booking Completion Rate

```text
Booking Completion Rate
=
Completed Bookings
/
Confirmed Bookings
× 100
```

### Cancellation Rate

```text
Cancellation Rate
=
Cancelled Bookings
/
Total Created Bookings
× 100
```

Metrics should use consistent date ranges and clearly defined booking statuses.

## 9. Booking Reliability Metrics

Booking reliability is critical to Pellora.

The system must prevent customers from receiving conflicting confirmed appointments.

### Key Metrics

| Metric | Target |
|---|---:|
| Double-booking incidents | 0 |
| Successful booking operations | At least 99% |
| Availability calculation failures | As low as possible |
| Booking status update failures | As low as possible |
| Booking data consistency | 100% for validated records |

### Booking Success Rate

```text
Booking Success Rate
=
Successful Booking Operations
/
Total Valid Booking Attempts
× 100
```

Invalid booking attempts should be tracked separately from technical failures.

## 10. Customer Experience Metrics

Pellora should measure how customers experience the booking process.

### Metrics

- Booking page usability.
- Booking completion time.
- Booking abandonment rate.
- Customer support requests.
- Customer satisfaction.
- Repeat booking rate.
- Cancellation experience.

### Customer Satisfaction Score

Customers may be asked to rate their booking experience.

Example scale:

| Rating | Meaning |
|---|---|
| 1 | Very dissatisfied |
| 2 | Dissatisfied |
| 3 | Neutral |
| 4 | Satisfied |
| 5 | Very satisfied |

### Repeat Booking Rate

```text
Repeat Booking Rate
=
Customers with More Than One Completed Booking
/
Customers with at Least One Completed Booking
× 100
```

## 11. Provider Satisfaction Metrics

Provider satisfaction is important because providers are the primary paying customers.

### Measurement Areas

- Ease of onboarding.
- Ease of managing services.
- Staff scheduling experience.
- Booking management experience.
- Time saved.
- Customer booking quality.
- Notification usefulness.
- Pricing satisfaction.

Providers should be interviewed during and after the pilot.

### Provider Satisfaction Survey

Use a consistent rating scale from 1 to 5.

Collect feedback about:
- Overall experience.
- Ease of use.
- Reliability.
- Missing features.
- Willingness to continue using Pellora.

## 12. Revenue Metrics

Revenue metrics become important when paid subscriptions are introduced.

### Monthly Recurring Revenue (MRR)

```text
MRR
=
Sum of Active Monthly Subscription Revenue
```

### Annual Recurring Revenue (ARR)

```text
ARR
=
MRR × 12
```

### Average Revenue Per Provider (ARPP)

```text
ARPP
=
Total Subscription Revenue
/
Number of Paying Providers
```

### Paid Conversion Rate

```text
Paid Conversion Rate
=
Number of Paying Providers
/
Number of Eligible Trial Providers
× 100
```

### Revenue Metrics Dashboard

| Metric | Purpose |
|---|---|
| MRR | Measure recurring revenue |
| ARR | Estimate annual recurring revenue |
| ARPP | Measure average provider revenue |
| Paid Providers | Count active subscribers |
| Trial-to-Paid Conversion | Measure commercial conversion |
| Subscription Churn | Measure lost subscribers |
| Renewal Rate | Measure subscription retention |

## 13. Retention Metrics

Retention indicates whether providers continue receiving value from Pellora.

### Provider Retention Rate

```text
Provider Retention Rate
=
Providers Remaining at End of Period
/
Providers at Start of Period
× 100
```

For accurate cohort retention, new providers acquired during the measurement period should be accounted for separately.

### Provider Churn Rate

```text
Provider Churn Rate
=
Providers Lost During Period
/
Providers at Start of Period
× 100
```

### Retention Measurement

Measure provider activity after:

- First week.
- First month.
- Second month.
- Third month.
- Six months.

## 14. Operational Metrics

These metrics help monitor platform operations.

| Metric | Description |
|---|---|
| Application Uptime | Platform availability |
| API Response Time | Backend response performance |
| Error Rate | Failed application requests |
| Notification Delivery Rate | Successfully delivered notifications |
| Support Response Time | Time taken to respond to users |
| Backup Success Rate | Successful backup operations |
| Security Incidents | Number of recorded incidents |

Technical performance targets will be defined in the technical documentation.

## 15. Pilot Measurement Plan

### Before Pilot

Measure:
- Number of providers interviewed.
- Number of providers interested.
- Existing booking processes.
- Provider willingness to pay.
- Required MVP features.

### During Pilot

Measure:
- Provider activation.
- Weekly active providers.
- Number of customer bookings.
- Booking reliability.
- Provider feedback.
- Customer feedback.
- Support requests.

### After Pilot

Measure:
- Provider retention.
- Willingness to pay.
- Trial-to-paid conversion.
- Most frequently used features.
- Unused features.
- Product improvement requirements.

## 16. Initial KPI Dashboard

The first internal dashboard should display:

| Category | KPI |
|---|---|
| Providers | Total registered providers |
| Providers | Approved providers |
| Providers | Activated providers |
| Providers | Weekly active providers |
| Bookings | Total bookings |
| Bookings | Confirmed bookings |
| Bookings | Completed bookings |
| Bookings | Cancelled bookings |
| Bookings | Rejected bookings |
| Reliability | Double-booking incidents |
| Customers | Unique booking page visitors |
| Customers | Repeat customers |
| Revenue | Paying providers |
| Revenue | Monthly recurring revenue |

## 17. Measurement Frequency

| Metric Category | Measurement Frequency |
|---|---|
| Provider registrations | Daily |
| Provider activation | Weekly |
| Provider engagement | Weekly |
| Booking activity | Daily |
| Booking reliability | Continuous |
| Customer satisfaction | Monthly |
| Provider satisfaction | Monthly |
| Revenue | Monthly |
| Retention | Monthly |
| Platform performance | Continuous |

## 18. Success Evaluation

Pellora should evaluate success in stages.

### Stage 1: Problem Validation

Success means:
- Providers confirm that appointment management is a real problem.
- Existing workflows have identifiable limitations.
- Providers show interest in trying Pellora.

### Stage 2: Product Validation

Success means:
- Providers complete onboarding.
- Providers actively manage bookings.
- Customers successfully book appointments.
- The platform operates reliably.

### Stage 3: Commercial Validation

Success means:
- Providers are willing to pay.
- Providers continue using the product.
- Subscription revenue begins.
- Acquisition and operating costs can be understood.

### Stage 4: Growth Validation

Success means:
- Provider acquisition becomes repeatable.
- Provider retention improves.
- Customer booking activity increases.
- Revenue grows sustainably.

## 19. Important Measurement Principles

- Define each KPI consistently.
- Use actual application data wherever possible.
- Avoid counting test bookings as real bookings.
- Separate technical failures from invalid user actions.
- Track providers by activation and engagement.
- Measure retention using consistent cohorts.
- Review metrics regularly.
- Do not optimize for registrations alone.
- Use qualitative feedback alongside numerical metrics.

## 20. Related Documentation

- [Project Introduction](01-introduction.md)
- [Problem and Solution](03-problem-and-solution.md)
- [Business Model](09-business-model.md)
- [Trust and Safety](10-trust-and-safety.md)
- [Product Roadmap](12-product-roadmap.md)
- [Risks and Mitigation](13-risks-and-mitigation.md)

---

**Project:** Pellora  
**Document:** Success Metrics and KPIs  
**Status:** Proposed  
**Version:** 1.0