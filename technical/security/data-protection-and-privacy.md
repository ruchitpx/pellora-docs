# Pellora Data Protection and Privacy

## 1. Purpose

This document defines data protection and privacy requirements for the Pellora platform.

Pellora collects and processes information from customers, providers, staff members, and platform administrators.

The objective is to ensure that personal and business information is collected, stored, accessed, processed, and deleted securely and responsibly.

This document establishes guidelines for:

- Personal information collection.
- Data classification.
- Data minimization.
- Data storage and protection.
- Access control.
- Data retention.
- Data deletion.
- Data sharing.
- User privacy rights.
- Data breach management.

Privacy requirements must be considered throughout the application lifecycle.

---

## 2. Privacy Principles

Pellora should follow these principles when processing personal information.

### 2.1 Lawfulness and Transparency

Users should understand what information Pellora collects, why it is collected, and how it is used.

Privacy notices should explain relevant data-processing activities.

### 2.2 Purpose Limitation

Information should be collected for specific and legitimate business purposes.

Data collected for booking management should not automatically be reused for unrelated purposes.

### 2.3 Data Minimization

Collect only information necessary for the intended functionality.

For example:

- A booking may require a customer identifier.
- A service may require a provider identifier.
- A home appointment may require a service address.
- A notification may require an appropriate contact channel.

Avoid collecting unrelated personal information.

### 2.4 Accuracy

Maintain accurate information where it is important for platform operations.

Users should have appropriate mechanisms to correct their profile information.

### 2.5 Storage Limitation

Personal information should not be retained indefinitely without a legitimate reason.

Define retention periods according to business, legal, and operational requirements.

### 2.6 Integrity and Confidentiality

Protect information against:

- Unauthorized access.
- Accidental disclosure.
- Unauthorized modification.
- Loss.
- Destruction.
- Security breaches.

### 2.7 Accountability

Pellora should maintain appropriate records of privacy-related decisions, access controls, and operational procedures.

---

## 3. Data Categories

Pellora may process several categories of information.

| Category | Examples | Sensitivity |
|---|---|---|
| Account information | Name, email, phone number | Personal |
| Authentication information | Password hashes, session identifiers | Highly sensitive |
| Customer information | Profile and contact details | Personal |
| Provider information | Business name, address, contact details | Business and personal |
| Booking information | Service, provider, date, time | Personal and business |
| Location information | Customer address, event venue | Sensitive personal |
| Staff information | Name, contact details, assignments | Personal |
| Uploaded files | Profile images, business documents | Depends on content |
| Payment information | Transaction references and payment status | Financial |
| Operational information | Logs, audit records, device information | Depends on content |

Sensitivity classifications should be reviewed as the platform evolves.

---

## 4. Data Classification

Pellora should classify information according to its sensitivity.

### 4.1 Public Data

Information intended for public visibility.

Examples:

- Public provider profiles.
- Published services.
- Public business descriptions.
- Public service prices.

Public visibility must be explicitly configured.

### 4.2 Internal Data

Information intended for authorized internal operations.

Examples:

- Internal configuration.
- Operational documentation.
- Non-sensitive application metrics.

### 4.3 Confidential Data

Information that should only be accessible to authorized users.

Examples:

- Customer booking history.
- Provider business records.
- Staff assignments.
- Private contact information.

### 4.4 Restricted Data

Highly sensitive information requiring additional protection.

Examples:

- Authentication credentials.
- Password reset tokens.
- API secrets.
- Private identity documents.
- Sensitive payment-related information.

Restricted data should have tightly controlled access.

---

## 5. Data Collection

### 5.1 Customer Information

Pellora may collect:

- Name.
- Email address.
- Phone number.
- Profile information.
- Booking history.
- Appointment preferences.
- Service location information when required.

### 5.2 Provider Information

Pellora may collect:

- Business name.
- Business address.
- Contact information.
- Service information.
- Pricing.
- Availability.
- Staff information.
- Business images and documents.

### 5.3 Booking Information

A booking may contain:

- Customer reference.
- Provider reference.
- Service reference.
- Staff assignment.
- Booking date and time.
- Booking location.
- Booking status.
- Relevant operational notes.

### 5.4 Collection Requirements

- Explain why information is required.
- Avoid unnecessary mandatory fields.
- Validate submitted information.
- Restrict access to collected data.
- Avoid collecting sensitive information without a defined purpose.
- Document new categories of personal information.

---

## 6. Data Minimization

Pellora should avoid collecting information that is not necessary for its operations.

Examples:

| Functionality | Necessary Information |
|---|---|
| Customer registration | Required account details |
| Provider registration | Account and business information |
| Service discovery | Service and provider information |
| Booking creation | Customer, provider, service, time and location |
| Notifications | Appropriate delivery destination |
| Authentication | Credentials and session information |

Do not collect additional personal information simply because it may be useful in the future.

Optional information should be clearly identified as optional.

---

## 7. Data Storage Architecture

Pellora uses PostgreSQL as its primary database.

Uploaded files may be stored separately using an appropriate storage service.

### 7.1 Storage Responsibilities

| Information | Storage |
|---|---|
| User accounts | PostgreSQL |
| Customer profiles | PostgreSQL |
| Provider profiles | PostgreSQL |
| Bookings | PostgreSQL |
| Services and pricing | PostgreSQL |
| Availability | PostgreSQL |
| Authentication metadata | PostgreSQL or approved authentication storage |
| Uploaded images | Media storage |
| Private documents | Restricted media storage |
| Operational logs | Approved logging infrastructure |

### 7.2 Storage Requirements

- Restrict database access.
- Protect storage credentials.
- Use secure communication.
- Apply appropriate encryption.
- Separate production and non-production data.
- Protect backups.
- Avoid storing sensitive data unnecessarily.

### 7.3 Data Separation

Customer, provider, and administrative data should be logically separated through appropriate database relationships and authorization rules.

Logical separation does not replace access-control enforcement.

---

## 8. Data Protection in Transit

All production communication involving personal or confidential information must use HTTPS.

### Requirements

- Use valid TLS certificates.
- Avoid sending passwords over unencrypted connections.
- Protect authentication tokens.
- Avoid transmitting unnecessary personal information.
- Secure communication with external integrations.
- Verify webhook authenticity where supported.

The backend should reject insecure production communication according to the deployment configuration.

---

## 9. Data Protection at Rest

Sensitive information should be protected while stored.

### 9.1 Encryption

Use appropriate encryption mechanisms for:

- Database storage.
- Backup storage.
- Private uploaded files.
- Sensitive configuration.
- Infrastructure storage volumes.

Encryption at rest should be implemented through the selected infrastructure and storage technologies.

### 9.2 Password Protection

Passwords must never be stored in plaintext.

Use Django's password hashing framework with an appropriate supported password hasher.

### 9.3 Sensitive Fields

Where specific sensitive fields require application-level encryption:

- Use established cryptographic libraries.
- Protect encryption keys separately.
- Define key rotation procedures.
- Avoid implementing custom cryptography.
- Document recovery implications.

Not every database field requires application-level encryption. Apply controls according to data sensitivity and operational requirements.

---

## 10. Access Control and Data Privacy

Access to personal information must be limited to authorized users.

### 10.1 Customer Access

Customers should access:

- Their own profile.
- Their own bookings.
- Their own relevant booking information.
- Their own account settings.

### 10.2 Provider Access

Providers should access information necessary to operate their businesses.

This may include:

- Business profile information.
- Services.
- Availability.
- Relevant customer booking details.
- Staff assignments.

Providers must not access unrelated businesses' private information.

### 10.3 Staff Access

Staff members should access only information required for assigned responsibilities.

### 10.4 Administrative Access

Administrative access must be restricted and monitored.

Administrative access does not automatically justify unrestricted access to all personal information.

---

## 11. Location Data Privacy

Location information is particularly important for Pellora because appointments may take place at customer homes or event venues.

### 11.1 Location Types

Pellora supports:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### 11.2 Customer Home Addresses

Customer home addresses should be treated as confidential personal information.

Requirements:

- Collect addresses only when necessary.
- Restrict access to authorized booking participants.
- Avoid exposing addresses in public provider listings.
- Avoid including full addresses in application logs.
- Avoid unnecessary address retention.
- Protect address information in API responses.

### 11.3 Event Venue Information

Event venue details may contain sensitive location information.

Access should be restricted to users involved in the relevant booking or authorized operations.

### 11.4 Location Sharing

Do not expose precise customer locations to unrelated users.

Location-sharing functionality, if introduced, should have an explicitly defined business purpose and access policy.

---

## 12. Data Sharing

Pellora may share limited information with external service providers.

Examples:

- Email delivery services.
- WhatsApp messaging integrations.
- Push notification services.
- Payment providers.
- Maps services.
- Cloud storage providers.

### 12.1 Sharing Requirements

Before sharing information:

1. Identify the purpose.
2. Identify the information required.
3. Verify the recipient.
4. Evaluate the provider's security practices.
5. Restrict the shared information.
6. Document relevant data flows.
7. Review applicable contractual and legal requirements.

### 12.2 Data Sharing Restrictions

- Do not share passwords.
- Do not share authentication tokens unnecessarily.
- Do not send complete customer records when limited information is sufficient.
- Do not expose customer addresses to unrelated integrations.
- Do not include unnecessary personal information in notification payloads.

---

## 13. Notification Privacy

Pellora may send notifications through email, push notifications, or WhatsApp.

Notifications should avoid exposing sensitive information.

### 13.1 Email

Email notifications should contain only information necessary for the notification purpose.

### 13.2 Push Notifications

Push notifications may appear on a device's lock screen.

Avoid including sensitive customer addresses or other confidential information in notification previews.

### 13.3 WhatsApp

WhatsApp messages should contain only information required for the relevant communication.

Avoid sending sensitive personal or business information unnecessarily.

### 13.4 Notification Preferences

Users should be able to manage supported notification preferences.

Preference management must not interfere with essential operational or legally required communications where those have a separate valid basis.

---

## 14. Data Retention

Pellora should define retention periods for each category of information.

### 14.1 Retention Categories

| Data Category | Retention Consideration |
|---|---|
| Active account information | While the account remains active and as otherwise required |
| Customer profile | Account lifecycle and applicable obligations |
| Provider information | Business relationship and applicable obligations |
| Booking records | Operational, dispute, and legal requirements |
| Authentication records | Security and session requirements |
| Audit logs | Security and accountability requirements |
| Uploaded files | Business purpose and applicable retention policy |
| Backups | Backup and recovery policy |
| Temporary verification data | Short validity period |

Exact retention periods must be determined through legal and business review.

### 14.2 Retention Implementation

Retention policies should be implemented through:

- Scheduled cleanup tasks.
- Explicit archival procedures.
- Data lifecycle rules.
- Backup expiration policies.
- Documented deletion workflows.

Do not delete records automatically without evaluating business, legal, and audit requirements.

---

## 15. Data Deletion

Users should have an appropriate process for requesting account deletion or erasure where applicable.

### 15.1 Deletion Request Workflow

1. Receive the request.
2. Verify the user's identity.
3. Identify associated personal information.
4. Determine applicable retention obligations.
5. Identify records eligible for deletion.
6. Delete or anonymize eligible information.
7. Handle associated files.
8. Record completion.
9. Communicate the result.

### 15.2 Related Data

Deletion analysis should consider:

- User profile.
- Contact information.
- Authentication credentials.
- Uploaded files.
- Notification preferences.
- Personal information in operational records.
- Associated external service records.

### 15.3 Booking Records

Booking records may need to be retained for operational, accounting, dispute, or legal purposes.

Where deletion is not appropriate, evaluate whether personal fields can be anonymized or access can be restricted.

### 15.4 Backups

Deletion from active systems may not immediately remove information from existing backups.

Backup expiration and restoration procedures must account for deletion requests.

A restored backup must not unintentionally reintroduce information that should remain deleted.

---

## 16. Data Anonymization and Pseudonymization

Where possible, use anonymization or pseudonymization to reduce exposure.

### 16.1 Anonymization

Anonymization removes identifying information so that individuals cannot reasonably be identified from the resulting data.

Possible uses:

- Aggregate analytics.
- Statistical reporting.
- Historical platform analysis.

### 16.2 Pseudonymization

Pseudonymization replaces direct identifiers with alternative references.

Possible uses:

- Internal analytics.
- Testing.
- Controlled operational reporting.

Pseudonymized information may still be personal information if it can be re-associated with an individual.

### 16.3 Non-Production Environments

Avoid copying real production personal information into development or testing environments.

Prefer synthetic or appropriately anonymized test data.

---

## 17. User Privacy Rights

Pellora should provide appropriate mechanisms for users to exercise applicable privacy rights.

Depending on the relevant jurisdiction and circumstances, these may include:

- Access to personal information.
- Correction of inaccurate information.
- Deletion or erasure.
- Withdrawal of consent where consent is the applicable legal basis.
- Objection to certain processing.
- Data portability where applicable.
- Information about data-sharing practices.

### 17.1 Privacy Request Handling

Privacy requests should be:

- Recorded.
- Identity-verified.
- Reviewed by authorized personnel.
- Processed within applicable legal deadlines.
- Documented.
- Communicated appropriately.

The exact rights, exceptions, and response periods depend on applicable law.

---

## 18. Privacy Notices and Consent

Pellora should provide clear privacy information to customers and providers.

### 18.1 Privacy Notice

The privacy notice should explain:

- What information is collected.
- Why information is collected.
- How information is used.
- Who information may be shared with.
- How long information is retained.
- How users can exercise applicable rights.
- How users can contact Pellora regarding privacy.

### 18.2 Consent Management

Where consent is the appropriate legal basis:

- Obtain consent through a clear affirmative action.
- Explain the purpose.
- Record relevant consent details.
- Allow withdrawal where applicable.
- Avoid treating unrelated purposes as covered by one broad consent.

### 18.3 Marketing Communications

Marketing communications should be managed separately from essential booking communications.

Users should receive appropriate controls over marketing preferences.

---

## 19. Children's Data

Pellora should define an appropriate minimum-age and account eligibility policy.

If the platform may process information about children:

- Evaluate applicable legal requirements.
- Establish appropriate age-related controls.
- Obtain required parental or guardian authorization where applicable.
- Minimize collected information.
- Restrict access.
- Review marketing and profiling practices.

Do not assume that ordinary adult account procedures are sufficient for children's information.

---

## 20. Data Breach Management

A personal data breach may involve unauthorized access, disclosure, modification, loss, or destruction of personal information.

### 20.1 Possible Incidents

- Exposed customer database.
- Unauthorized booking access.
- Leaked customer addresses.
- Compromised provider accounts.
- Exposed authentication credentials.
- Lost storage media.
- Unauthorized file access.

### 20.2 Response Process

1. Identify the suspected breach.
2. Contain the incident.
3. Preserve relevant evidence.
4. Determine the affected data.
5. Assess the potential impact.
6. Notify responsible personnel.
7. Determine applicable legal notification obligations.
8. Take corrective action.
9. Document the incident.
10. Review preventive measures.

### 20.3 Notification

Whether affected individuals or regulators must be notified depends on applicable legal requirements and the nature of the incident.

Notification decisions should be handled by the designated responsible person with appropriate legal guidance.

---

## 21. Privacy in Application Development

Privacy requirements must be considered during development.

### 21.1 Backend

- Enforce ownership checks.
- Restrict sensitive serializer fields.
- Avoid unnecessary data collection.
- Apply retention policies.
- Avoid logging personal information unnecessarily.

### 21.2 Frontend

- Display only authorized information.
- Avoid exposing sensitive information in browser storage.
- Clear sensitive local state on logout.
- Avoid displaying private details in unnecessary locations.

### 21.3 Mobile

- Store sensitive information securely.
- Avoid unnecessary local persistence.
- Clear sensitive cached data when appropriate.
- Avoid logging personal information.
- Protect notification previews.

---

## 22. Analytics and Tracking

If Pellora introduces analytics or tracking:

- Define the purpose.
- Collect only required information.
- Avoid collecting sensitive information unnecessarily.
- Review third-party analytics providers.
- Apply appropriate consent and disclosure requirements.
- Establish retention policies.
- Restrict access to analytics data.

Analytics must not become a mechanism for unnecessary personal-data collection.

---

## 23. Privacy Testing

Privacy controls should be included in functional and security testing.

### 23.1 Access Testing

- Customer cannot access another customer's profile.
- Customer cannot access another customer's booking.
- Provider cannot access unrelated business information.
- Staff cannot access unauthorized customer information.
- Public API responses exclude private fields.

### 23.2 Data Lifecycle Testing

- Account deletion follows the documented workflow.
- Retention jobs process eligible records correctly.
- Anonymization removes intended identifiers.
- Backup restoration respects deletion requirements.
- Notification payloads avoid sensitive information.

### 23.3 Logging Testing

- Passwords are not logged.
- Tokens are not logged.
- Sensitive addresses are not unnecessarily logged.
- Error responses do not expose private information.

---

## 24. Privacy Compliance Considerations

Pellora's legal obligations depend on its operating locations, users, data-processing activities, and business structure.

For operations involving India, applicable requirements may include the Digital Personal Data Protection Act, 2023, and relevant rules, notifications, and other applicable laws.

Where users or services involve other jurisdictions, additional privacy laws may apply.

Privacy compliance should be reviewed by qualified legal professionals.

This document provides technical and operational guidance; it is not a legal compliance certification.

---

## 25. Data Protection Checklist

### Collection

- [ ] Data collection purposes are documented.
- [ ] Unnecessary fields are removed.
- [ ] Sensitive information is identified.
- [ ] Privacy notices are available.

### Storage

- [ ] Database access is restricted.
- [ ] Sensitive storage is protected.
- [ ] Backups are protected.
- [ ] Non-production environments avoid unnecessary production data.

### Access

- [ ] Customer ownership checks are implemented.
- [ ] Provider access is restricted to authorized businesses.
- [ ] Staff access is scoped appropriately.
- [ ] Administrative access is restricted.

### Processing

- [ ] External data sharing is documented.
- [ ] Notification payloads are reviewed.
- [ ] Location data is protected.
- [ ] Analytics collection is controlled.

### Retention and Deletion

- [ ] Retention periods are defined.
- [ ] Deletion workflows are documented.
- [ ] Backup retention is considered.
- [ ] Anonymization procedures are tested.

### Incident Management

- [ ] Data breach procedures are documented.
- [ ] Incident responsibilities are assigned.
- [ ] Evidence preservation procedures exist.
- [ ] Notification obligations are understood.

---

## 26. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Database Security](database-security.md)
- [File Upload Security](file-upload-security.md)
- [Logging and Auditing](logging-and-auditing.md)
- [Incident Response](incident-response.md)
- [Backend Security](../backend/security.md)
- [Backend Audit Logging](../backend/audit-logging.md)
- [Backend File Storage and Media](../backend/file-storage-and-media.md)
- [Backend Backup and Recovery](../backend/backup-and-recovery.md)

---

## 27. Maintenance

Review this document whenever:

- New personal information is collected.
- New user-facing features are introduced.
- External integrations are added.
- Data retention requirements change.
- Account deletion functionality changes.
- Privacy laws or applicable obligations change.
- A privacy incident identifies gaps.

Data protection and privacy must remain part of Pellora's ongoing product development and operational processes.