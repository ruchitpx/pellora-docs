# Pellora – Trust and Safety

## 1. Overview

Trust and safety are essential to Pellora because the platform connects customers with independent service providers and businesses.

Pellora must establish a safe and reliable environment for:

- Customers booking services.
- Providers managing their businesses.
- Staff members handling appointments.
- Administrators managing the platform.

This document defines the initial trust, safety, privacy and operational policies.

## 2. Trust and Safety Objectives

Pellora aims to:

1. Protect customer and provider information.
2. Verify provider business information.
3. Prevent unauthorized account access.
4. Reduce fraudulent activity.
5. Maintain accurate booking records.
6. Protect customers from misleading business information.
7. Provide transparent cancellation policies.
8. Handle complaints appropriately.
9. Maintain platform reliability.
10. Establish clear responsibilities between Pellora and service providers.

## 3. Provider Verification

Pellora should introduce a provider verification process before allowing businesses to become publicly bookable.

### 3.1 Provider Information

Providers may be required to submit:

- Owner's full name.
- Business name.
- Business address.
- Contact number.
- Email address.
- Business category.
- Business description.
- Applicable business registration details.
- Identity or business verification documents, where necessary.

The information required should be proportionate to the verification purpose.

### 3.2 Verification Process

```text
Provider Registration
        |
        v
Submit Business Information
        |
        v
Submit Required Documents
        |
        v
Administrator Review
        |
        +----> Approved
        |
        +----> Rejected
        |
        +----> More Information Required
```

### 3.3 Provider Verification Status

| Status | Description |
|---|---|
| Draft | Registration not submitted |
| Pending | Waiting for review |
| Under Review | Administrator is reviewing |
| Approved | Provider is verified |
| Rejected | Application was rejected |
| Suspended | Provider access is restricted |

### 3.4 Verification Rules

- Only authorized administrators can approve providers.
- Verification decisions must be recorded.
- Rejected providers should receive an appropriate explanation.
- Providers should be able to submit corrected information.
- Verification documents must be accessible only to authorized users.
- Verification status must not be misrepresented.

Provider verification does not guarantee the quality or safety of every service.

## 4. Customer Safety

Pellora should provide customers with sufficient information to make informed booking decisions.

### 4.1 Provider Information

Customers should be able to view:

- Business name.
- Provider description.
- Service details.
- Service prices.
- Service duration.
- Business location.
- Booking policies.
- Available contact information.
- Provider verification status, where applicable.

### 4.2 Transparent Service Information

Providers should be responsible for maintaining accurate:

- Service descriptions.
- Service prices.
- Service durations.
- Location information.
- Additional charges.
- Cancellation policies.

Changes to important booking information should be communicated clearly.

### 4.3 Customer Protection

Pellora should provide mechanisms to:

- Report inappropriate provider behaviour.
- Report misleading service information.
- Submit complaints.
- Request support.
- Report suspicious accounts.
- Request account closure.

## 5. Provider Safety

Providers should also be protected from misuse of the platform.

### Protection Measures

- Customer contact verification where appropriate.
- Booking request validation.
- Protection against spam bookings.
- Ability to cancel suspicious requests.
- Customer account restrictions where justified.
- Booking history.
- Complaint reporting.
- Access to relevant appointment information.

Providers should be able to report customers who repeatedly misuse the booking system.

## 6. Staff Safety and Access

Staff members should only access information necessary for their assigned responsibilities.

### Rules

- Staff accounts must be associated with a provider business.
- Staff permissions must be controlled by the provider owner.
- Staff should only access permitted appointments.
- Inactive staff accounts must lose access.
- Staff account changes should be recorded.
- Staff should not access unrelated customer or provider information.

## 7. Booking Safety

Booking operations must be reliable and transparent.

### 7.1 Double-Booking Prevention

The platform must prevent conflicting confirmed appointments.

The system should:

- Validate availability before booking.
- Revalidate availability when submitting a booking.
- Handle simultaneous booking attempts safely.
- Reserve the appropriate time interval.
- Release availability after eligible cancellations.
- Validate availability during rescheduling.

### 7.2 Booking Confirmation

Customers should receive clear information about:

- Selected service.
- Provider.
- Staff member, where applicable.
- Appointment date.
- Appointment time.
- Service location.
- Booking status.
- Applicable cancellation policy.

### 7.3 Booking Status History

Important booking changes should be recorded.

Examples:

- Booking created.
- Booking confirmed.
- Booking rejected.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.

The history should identify the actor and timestamp of each change.

## 8. Cancellation and Refund Policies

Pellora should provide transparent cancellation rules.

### 8.1 Cancellation Policy

Providers may define:

- Cancellation deadlines.
- Late cancellation rules.
- No-show policies.
- Rescheduling conditions.

The applicable policy should be displayed before booking confirmation.

### 8.2 Refund Policy

Online payments are outside the initial MVP.

When payment functionality is introduced, Pellora must define:

- Refund eligibility.
- Refund processing.
- Cancellation charges.
- Advance deposit handling.
- Payment disputes.
- Refund status tracking.

Payment and refund handling must follow applicable laws and payment gateway requirements.

## 9. Privacy and Data Protection

Pellora will collect personal and business information to operate its services.

Personal data must be collected and processed responsibly.

### 9.1 Potentially Collected Information

Customer information:
- Name.
- Email address.
- Mobile number.
- Booking history.
- Appointment preferences.
- Service address, when required.

Provider information:
- Owner information.
- Business details.
- Contact information.
- Business address.
- Verification documents.
- Service and staff information.

Staff information:
- Name.
- Contact information.
- Employment-related profile information.
- Assigned services.
- Working schedule.

### 9.2 Data Collection Principles

Pellora should follow these principles:

1. Collect only necessary information.
2. Explain why information is collected.
3. Obtain consent where legally required.
4. Restrict access to authorized users.
5. Protect stored information.
6. Define retention periods.
7. Provide appropriate data correction mechanisms.
8. Provide applicable data deletion mechanisms.
9. Handle data breaches appropriately.

### 9.3 Data Access

| User Role | Permitted Access |
|---|---|
| Customer | Own profile and bookings |
| Provider Owner | Relevant business, staff and customer booking information |
| Staff | Assigned business information and permitted appointments |
| Administrator | Information required for authorized platform operations |

Access must be enforced by the backend, not only by hiding frontend screens.

## 10. Account Security

Pellora must implement appropriate account security controls.

### Security Requirements

- Secure authentication.
- Password hashing.
- Authorization checks.
- Session management.
- Account recovery.
- Rate limiting.
- Login attempt monitoring.
- Secure logout.
- Protection against common web vulnerabilities.
- Secure handling of authentication tokens.

### Additional Security Measures

Future enhancements may include:

- Multi-factor authentication.
- Suspicious login detection.
- Device and session management.
- Additional provider verification.

## 11. Platform Abuse Prevention

Pellora should monitor and respond to misuse.

### Potential Abuse Scenarios

- Fake provider registrations.
- Misleading business information.
- Spam booking requests.
- Repeated appointment cancellations.
- Harassment through booking communication.
- Unauthorized account access.
- Fake reviews.
- Impersonation.
- Fraudulent payment activity in future releases.

### Prevention Measures

- Provider verification.
- Contact verification.
- Rate limiting.
- Account restrictions.
- Complaint reporting.
- Review moderation.
- Activity monitoring.
- Administrative investigation.

## 12. Reviews and Ratings Safety

Reviews and ratings will be introduced after the MVP.

### Planned Rules

- Only eligible customers can submit booking-related reviews.
- Reviews must relate to genuine service experiences.
- Users must not impersonate others.
- Abusive or misleading content may be moderated.
- Providers may report inappropriate reviews.
- Review moderation actions must be recorded.

Pellora should avoid presenting unverified reviews as confirmed customer experiences.

## 13. Home-Service Safety

Home-service bookings introduce additional operational and personal safety considerations.

Before expanding home-service functionality, Pellora should evaluate:

- Provider identity verification.
- Customer address privacy.
- Service-area restrictions.
- Appointment location confirmation.
- Travel and scheduling requirements.
- Emergency contact procedures where appropriate.
- Provider and customer reporting mechanisms.

Customer addresses should only be visible to authorized users when needed to fulfil a booking.

## 14. Complaint and Dispute Management

Pellora should provide a structured complaint process.

### Complaint Categories

- Provider-related complaint.
- Customer-related complaint.
- Booking dispute.
- Service quality complaint.
- Incorrect business information.
- Harassment or inappropriate behaviour.
- Privacy complaint.
- Payment dispute in future releases.

### Complaint Lifecycle

```text
Complaint Submitted
        |
        v
Complaint Registered
        |
        v
Administrator Review
        |
        v
Information Collection
        |
        v
Investigation
        |
        +----> Resolved
        |
        +----> Rejected
        |
        +----> Escalated
```

Complaint records should include:

- Complaint reference.
- Related user.
- Related provider.
- Related booking, if applicable.
- Complaint category.
- Description.
- Supporting evidence, where appropriate.
- Status.
- Resolution notes.
- Created and updated timestamps.

## 15. Account Suspension and Termination

Pellora should have a documented account restriction process.

### Possible Reasons

- Fraudulent activity.
- Repeated policy violations.
- Misleading business information.
- Harassment.
- Unauthorized platform use.
- Security threats.
- Legal or regulatory requirements.

### Suspension Process

1. Identify the issue.
2. Review relevant information.
3. Determine appropriate action.
4. Record the decision.
5. Notify the affected user where appropriate.
6. Restrict account access.
7. Provide an appeal or review process where appropriate.

Suspension should be proportionate to the seriousness of the issue.

## 16. Data Security and Backup

Pellora must protect platform information against unauthorized access, accidental loss and service disruption.

### Requirements

- Encrypted communication.
- Appropriate database access controls.
- Secure storage of sensitive documents.
- Regular backups.
- Backup restoration testing.
- Monitoring of important system events.
- Controlled administrative access.
- Incident response procedures.

Specific backup frequency and recovery objectives will be defined in the technical documentation.

## 17. Security Incident Management

Pellora should establish a process for handling security incidents.

### Incident Lifecycle

```text
Incident Detected
       |
       v
Incident Recorded
       |
       v
Impact Assessment
       |
       v
Containment
       |
       v
Investigation
       |
       v
Recovery
       |
       v
Notification as Required
       |
       v
Post-Incident Review
```

Potential incidents include:

- Unauthorized account access.
- Personal data exposure.
- Database compromise.
- Service disruption.
- Malware or malicious activity.
- Unauthorized administrative actions.

## 18. Trust and Safety Responsibilities

Pellora and providers have different responsibilities.

| Area | Pellora Responsibility | Provider Responsibility |
|---|---|---|
| Platform security | Protect platform infrastructure | Protect account credentials |
| Business information | Provide management controls | Maintain accurate information |
| Service information | Provide service configuration | Provide truthful descriptions and prices |
| Bookings | Maintain booking records | Honour accepted appointments |
| Customer privacy | Protect platform data | Use customer information appropriately |
| Complaints | Provide reporting and review mechanisms | Cooperate with investigations |
| Staff access | Provide permission controls | Manage staff permissions responsibly |
| Service delivery | Provide booking infrastructure | Deliver the agreed service |

Pellora's terms and provider agreements should clearly describe these responsibilities.

## 19. Trust and Safety MVP Requirements

The following requirements should be addressed before the initial pilot.

| Requirement | Priority |
|---|---|
| Provider approval workflow | Critical |
| Secure authentication | Critical |
| Role-based access control | Critical |
| Booking validation | Critical |
| Double-booking prevention | Critical |
| Booking status history | High |
| Customer data access restrictions | Critical |
| Secure password storage | Critical |
| Basic complaint reporting | High |
| Account suspension controls | High |
| Database backups | Critical |
| Administrative activity logging | High |
| Privacy policy | Critical |
| Terms of service | Critical |

## 20. Related Documentation

- [Project Introduction](01-introduction.md)
- [Target Users and Roles](04-target-users-and-roles.md)
- [Features and Scope](06-features-and-scope.md)
- [User Flows](07-user-flows.md)
- [Success Metrics](11-success-metrics.md)
- [Risks and Mitigation](13-risks-and-mitigation.md)
- [Legal and Compliance](14-legal-and-compliance.md)

---

**Project:** Pellora  
**Document:** Trust and Safety  
**Status:** Proposed  
**Version:** 1.0