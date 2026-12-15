# Pellora Security Checklist

## 1. Purpose

This document provides a practical security checklist for developing, deploying, operating, and maintaining Pellora.

It consolidates important security requirements across:

- Backend (Django and Django REST Framework).
- Frontend (Angular).
- Mobile (Flutter).
- REST API.
- PostgreSQL database.
- Authentication and authorization.
- File storage.
- Infrastructure.
- CI/CD pipelines.
- External integrations.
- Monitoring and incident response.

The checklist should be used during development, code reviews, release preparation, security assessments, and periodic security reviews.

---

## 2. Security Principles

Pellora follows these security principles:

1. Security must be considered throughout the software development lifecycle.
2. The backend is the authoritative enforcement point for business rules and permissions.
3. Users must access only resources they are authorized to access.
4. Sensitive information must be protected in transit and at rest.
5. Secrets must never be committed to source control.
6. Production environments must use secure configurations.
7. Security vulnerabilities must be tracked and remediated.
8. Security events must be logged and monitored appropriately.
9. Backups and recovery procedures must be tested.
10. Security incidents must follow a documented response process.

---

## 3. Project-Level Security Checklist

### Architecture

- [ ] Backend, frontend, and mobile responsibilities are clearly separated.
- [ ] Security enforcement is centralized in the backend where appropriate.
- [ ] Authorization boundaries are documented.
- [ ] Sensitive operations require appropriate permissions.
- [ ] External integrations use controlled interfaces.
- [ ] Development, staging, and production environments are separated.
- [ ] Database access is restricted to trusted services.
- [ ] Security requirements are reviewed during architecture changes.

### Repository Security

- [ ] All repositories use appropriate access permissions.
- [ ] Branch protection is enabled for important branches.
- [ ] Pull requests receive code review.
- [ ] Secrets are excluded from Git.
- [ ] `.env` files are excluded where they contain secrets.
- [ ] Dependency scanning is enabled.
- [ ] Secret scanning is enabled.
- [ ] CI/CD permissions follow least privilege.
- [ ] Repository access is reviewed periodically.

---

## 4. Backend Security Checklist

### Django Configuration

- [ ] `DEBUG=False` in production.
- [ ] `SECRET_KEY` is securely managed.
- [ ] `ALLOWED_HOSTS` contains only approved hosts.
- [ ] Production configuration is separated from development.
- [ ] Secure cookies are enabled where applicable.
- [ ] HTTPS is enforced.
- [ ] Security-related Django settings are reviewed.
- [ ] Error pages do not expose internal details.
- [ ] Administrative interfaces are appropriately restricted.

### Django REST Framework

- [ ] Authentication is configured for protected endpoints.
- [ ] Permissions are explicitly defined.
- [ ] Object-level authorization is implemented.
- [ ] Request data is validated through serializers.
- [ ] Sensitive fields are excluded from API responses.
- [ ] Unexpected fields cannot modify protected attributes.
- [ ] Rate limiting is configured for sensitive endpoints.
- [ ] Error responses do not expose stack traces.
- [ ] API versioning is managed consistently.
- [ ] API documentation does not expose private implementation details.

### Application Security

- [ ] Database queries use safe ORM operations or parameterized SQL.
- [ ] User input is validated.
- [ ] Business rules are enforced by the backend.
- [ ] Booking ownership is verified.
- [ ] Provider and staff permissions are enforced.
- [ ] Booking status transitions are validated.
- [ ] Availability conflicts are prevented.
- [ ] Sensitive operations are audited.
- [ ] Idempotency is considered for important operations.
- [ ] Background tasks validate their inputs and permissions.

---

## 5. Authentication and Authorization Checklist

### Authentication

- [ ] Passwords are securely hashed.
- [ ] Password reset flows are protected.
- [ ] Login errors do not unnecessarily reveal account existence.
- [ ] Access tokens expire appropriately.
- [ ] Refresh token handling is secure.
- [ ] Refresh token rotation is configured where supported.
- [ ] Token revocation is supported where required.
- [ ] Logout clears relevant authentication state.
- [ ] Authentication endpoints have appropriate abuse protections.
- [ ] Administrative accounts receive additional protection where appropriate.

### Authorization

- [ ] Customer permissions are enforced.
- [ ] Provider permissions are enforced.
- [ ] Staff permissions are enforced.
- [ ] Administrator permissions are restricted.
- [ ] Resource ownership is checked.
- [ ] Cross-account access is prevented.
- [ ] Unauthorized booking changes are rejected.
- [ ] Sensitive administrative actions are audited.
- [ ] Frontend route guards are not treated as security boundaries.

### JWT Security

- [ ] Signing keys are securely managed.
- [ ] Token signatures are verified.
- [ ] Expiration is checked.
- [ ] Accepted signing algorithms are restricted.
- [ ] Refresh token reuse is handled appropriately.
- [ ] Tokens are not written to application logs.
- [ ] Token storage follows the selected client authentication architecture.

---

## 6. API Security Checklist

### Transport Security

- [ ] HTTPS is enforced.
- [ ] TLS certificates are valid.
- [ ] HTTP requests are redirected or rejected appropriately.
- [ ] Sensitive information is not transmitted over insecure channels.

### Request Validation

- [ ] Request bodies are validated.
- [ ] Query parameters are validated.
- [ ] Path parameters are validated.
- [ ] Request sizes are restricted.
- [ ] Unsupported HTTP methods are rejected.
- [ ] File upload endpoints have additional validation.
- [ ] Unexpected fields are rejected or safely ignored.

### API Access Control

- [ ] Protected endpoints require authentication.
- [ ] Object-level permissions are enforced.
- [ ] Function-level permissions are enforced.
- [ ] Administrative endpoints are restricted.
- [ ] Sensitive endpoints have appropriate throttling.
- [ ] CORS allows only approved origins.
- [ ] CSRF protections are enabled where cookie-based authentication requires them.

### API Responses

- [ ] Responses do not expose passwords or tokens.
- [ ] Private information is returned only to authorized users.
- [ ] Internal errors do not reveal implementation details.
- [ ] Response schemas are consistent.
- [ ] Sensitive identifiers are not treated as authorization mechanisms.

---

## 7. Booking Security Checklist

Booking functionality is one of Pellora's most important business workflows.

### Booking Creation

- [ ] Customer identity is derived from authenticated context.
- [ ] Provider and service relationships are validated.
- [ ] Availability is checked by the backend.
- [ ] Client-supplied prices cannot override authoritative pricing rules.
- [ ] Booking ownership is assigned correctly.
- [ ] Invalid booking locations are rejected.
- [ ] Duplicate requests are handled appropriately.
- [ ] Concurrent booking conflicts are prevented.

### Booking Management

- [ ] Customers can access only their permitted bookings.
- [ ] Providers can access only their authorized bookings.
- [ ] Staff access is limited by assigned permissions.
- [ ] Booking status transitions are validated.
- [ ] Cancellation permissions are enforced.
- [ ] Completed bookings cannot be modified without authorization.
- [ ] Booking changes are audited.

### Booking Values

Supported statuses:

- [ ] `requested`
- [ ] `confirmed`
- [ ] `completed`
- [ ] `cancelled`
- [ ] `no_show`

Supported locations:

- [ ] `at_provider`
- [ ] `at_customer_home`
- [ ] `at_event_venue`

The backend must validate these values and their permitted transitions.

---

## 8. Database Security Checklist

### PostgreSQL

- [ ] Database credentials are securely managed.
- [ ] Database is not publicly accessible unless explicitly required and protected.
- [ ] Application database user has limited permissions.
- [ ] Administrative database access is restricted.
- [ ] Connections use TLS where required by the deployment architecture.
- [ ] Database backups are protected.
- [ ] Backup restoration is tested.
- [ ] Database migrations are reviewed.
- [ ] Important integrity constraints are implemented.
- [ ] Sensitive queries are reviewed.

### Data Integrity

- [ ] Foreign key relationships are enforced.
- [ ] Unique constraints are applied where necessary.
- [ ] Booking overlap constraints are implemented where required.
- [ ] Transactions protect multi-step operations.
- [ ] Unauthorized database changes are prevented.
- [ ] Audit records are protected from ordinary application modification.

### Data Protection

- [ ] Sensitive data is identified.
- [ ] Data collection is limited to business requirements.
- [ ] Retention policies are documented.
- [ ] Deletion workflows are defined.
- [ ] Sensitive exports are restricted.
- [ ] Production data is not unnecessarily copied into development environments.

---

## 9. Frontend Security Checklist

### Angular

- [ ] Angular's built-in security protections are used.
- [ ] Untrusted HTML is not rendered unsafely.
- [ ] Dynamic content is handled safely.
- [ ] Authentication state is handled securely.
- [ ] Sensitive information is not unnecessarily stored in browser storage.
- [ ] Route guards are implemented for navigation.
- [ ] Backend authorization remains authoritative.
- [ ] API errors do not expose sensitive information.
- [ ] Production builds do not expose unnecessary debug information.
- [ ] Dependencies are regularly scanned.

### Browser Security

- [ ] Content Security Policy is configured.
- [ ] HTTPS is enforced.
- [ ] Security headers are configured.
- [ ] CORS is restricted appropriately.
- [ ] CSRF protection is enabled when required.
- [ ] Authentication cookies use appropriate security attributes.
- [ ] Third-party scripts are reviewed.
- [ ] Sensitive information is not exposed in URLs.

---

## 10. Mobile Security Checklist

### Flutter

- [ ] Authentication tokens use secure storage.
- [ ] Sensitive data is not stored in plain-text preferences.
- [ ] HTTPS is used for API communication.
- [ ] Certificate validation is not bypassed.
- [ ] Sensitive information is excluded from logs.
- [ ] Platform permissions are limited to required functionality.
- [ ] Deep links are validated.
- [ ] Local cached data is protected appropriately.
- [ ] Logout clears relevant authentication state.
- [ ] Production builds do not include unnecessary debugging functionality.

### Android and iOS

- [ ] Android signing credentials are protected.
- [ ] iOS signing credentials are protected.
- [ ] Release configurations are reviewed.
- [ ] Platform permissions are documented.
- [ ] App transport security settings are reviewed.
- [ ] Push notification content does not expose unnecessary personal information.
- [ ] Third-party SDKs are reviewed.
- [ ] Dependency vulnerabilities are tracked.

---

## 11. File Upload and Storage Checklist

- [ ] Allowed file types are explicitly defined.
- [ ] File extensions are validated.
- [ ] MIME types are checked.
- [ ] File content is validated.
- [ ] File size limits are enforced.
- [ ] Filenames are safely generated or normalized.
- [ ] Path traversal is prevented.
- [ ] Uploaded content is stored securely.
- [ ] Private files are not publicly accessible.
- [ ] Download authorization is enforced.
- [ ] Image metadata is removed where appropriate.
- [ ] Malware scanning is considered for relevant upload types.
- [ ] Upload and download activity is monitored.
- [ ] Storage credentials are securely managed.

---

## 12. Infrastructure Security Checklist

### Network

- [ ] Firewall rules are configured.
- [ ] Only required ports are exposed.
- [ ] PostgreSQL is restricted to trusted network access.
- [ ] Administrative access is restricted.
- [ ] Internal services are not unnecessarily exposed.
- [ ] HTTPS is enforced.

### Server

- [ ] Operating systems receive security updates.
- [ ] Unnecessary services are disabled.
- [ ] Administrative accounts are restricted.
- [ ] SSH access is appropriately protected where used.
- [ ] Server permissions follow least privilege.
- [ ] Security monitoring is enabled.

### Docker

- [ ] Base images are maintained and scanned.
- [ ] Image versions are controlled.
- [ ] Containers run with minimal privileges.
- [ ] Secrets are not embedded in images.
- [ ] Unnecessary packages are removed.
- [ ] Container network access is restricted where appropriate.
- [ ] Docker daemon access is restricted.

### Deployment

- [ ] Production deployments use approved workflows.
- [ ] Deployment credentials are protected.
- [ ] Production configuration is reviewed.
- [ ] Rollback procedures are documented.
- [ ] Health checks are configured.
- [ ] Security updates are applied.

---

## 13. Secrets and Credentials Checklist

- [ ] Secrets are not committed to Git.
- [ ] `.env` files containing secrets are excluded.
- [ ] Production secrets are stored securely.
- [ ] Different environments use separate credentials.
- [ ] Database credentials are restricted.
- [ ] API keys have limited permissions.
- [ ] Exposed credentials can be revoked.
- [ ] Credential rotation procedures exist.
- [ ] CI/CD secrets are protected.
- [ ] Secrets are not printed in logs.
- [ ] Third-party integration credentials are reviewed.
- [ ] Unused credentials are removed.

---

## 14. Logging and Auditing Checklist

- [ ] Application logs use structured formats.
- [ ] Timestamps use UTC.
- [ ] Request identifiers are available.
- [ ] Authentication events are recorded appropriately.
- [ ] Authorization failures are monitored.
- [ ] Important booking changes are audited.
- [ ] Administrative actions are audited.
- [ ] Logs do not contain passwords or tokens.
- [ ] Sensitive personal information is minimized.
- [ ] Log access is restricted.
- [ ] Log retention is documented.
- [ ] Security alerts are reviewed.
- [ ] Audit records are protected against unauthorized modification.

---

## 15. External Integration Security Checklist

### Email

- [ ] Email provider credentials are protected.
- [ ] Email templates do not expose unnecessary sensitive information.
- [ ] Sending permissions are restricted.
- [ ] Delivery failures are monitored.

### Push Notifications

- [ ] Push credentials are securely managed.
- [ ] Sensitive information is not unnecessarily included in payloads.
- [ ] Device tokens are handled securely.
- [ ] Notification authorization is verified.

### WhatsApp

- [ ] Integration credentials are protected.
- [ ] Message content is reviewed for privacy.
- [ ] User consent and communication preferences are respected.
- [ ] External links are validated where applicable.

### Future Integrations

- [ ] Maps integration credentials are restricted.
- [ ] Location information is minimized.
- [ ] Payment integrations use approved security mechanisms.
- [ ] Payment-sensitive data is not unnecessarily stored by Pellora.

---

## 16. Dependency and Supply Chain Security Checklist

- [ ] Python dependencies are reviewed.
- [ ] npm dependencies are reviewed.
- [ ] Flutter and Dart dependencies are reviewed.
- [ ] Vulnerable packages are identified.
- [ ] Dependency updates are reviewed before merging.
- [ ] Unused dependencies are removed.
- [ ] Lockfiles are committed.
- [ ] Container images are scanned.
- [ ] GitHub Actions dependencies are reviewed.
- [ ] Third-party integrations are assessed.

---

## 17. CI/CD Security Checklist

- [ ] Pull requests require review.
- [ ] Branch protection is configured.
- [ ] Automated tests run before merging.
- [ ] Dependency scanning runs automatically.
- [ ] Secret scanning runs automatically.
- [ ] Static security analysis is included where practical.
- [ ] Deployment permissions are restricted.
- [ ] Production deployment requires appropriate approval.
- [ ] Workflow permissions follow least privilege.
- [ ] Third-party workflow actions are reviewed.
- [ ] Deployment secrets are not exposed to untrusted code.
- [ ] Release artifacts are verified.
- [ ] Deployment and rollback activities are logged.

---

## 18. Security Testing Checklist

### Automated Testing

- [ ] Backend security tests are included.
- [ ] Frontend security tests are included.
- [ ] Mobile security tests are included.
- [ ] API authorization tests are included.
- [ ] Dependency scanning is enabled.
- [ ] Secret scanning is enabled.
- [ ] Container scanning is enabled where applicable.

### Manual Testing

- [ ] Authentication flows are reviewed.
- [ ] Authorization boundaries are tested.
- [ ] Object-level access is tested.
- [ ] Booking manipulation is tested.
- [ ] File upload security is tested.
- [ ] Sensitive data exposure is reviewed.
- [ ] Infrastructure configuration is assessed.
- [ ] Significant vulnerabilities receive remediation verification.

---

## 19. Vulnerability Management Checklist

- [ ] Vulnerability reports have a tracking process.
- [ ] Severity is assessed.
- [ ] Critical and high findings receive priority.
- [ ] Every finding has an owner.
- [ ] Remediation deadlines are assigned.
- [ ] Fixes are tested.
- [ ] Vulnerabilities are retested after remediation.
- [ ] Risk acceptance is documented.
- [ ] Accepted risks have an expiration or review date.
- [ ] Security reports are retained appropriately.

---

## 20. Incident Response Checklist

### Preparation

- [ ] Incident response roles are assigned.
- [ ] Reporting procedures are documented.
- [ ] Emergency contacts are available.
- [ ] Backup and recovery procedures are documented.
- [ ] Credential revocation procedures are available.

### Detection and Response

- [ ] Suspicious activity can be identified.
- [ ] Incidents can be classified.
- [ ] Compromised accounts can be restricted.
- [ ] Credentials can be revoked.
- [ ] Affected services can be isolated.
- [ ] Evidence can be preserved.
- [ ] Stakeholders can be notified appropriately.

### Recovery

- [ ] Root causes are addressed.
- [ ] Security validation is completed.
- [ ] Services are restored safely.
- [ ] Monitoring is active.
- [ ] Post-incident reviews are documented.
- [ ] Corrective actions are assigned.

---

## 21. Backup and Disaster Recovery Checklist

- [ ] Database backups are configured.
- [ ] Backup access is restricted.
- [ ] Backup storage is protected.
- [ ] Backup retention is documented.
- [ ] Backup integrity is verified.
- [ ] Restoration is tested periodically.
- [ ] Recovery objectives are documented.
- [ ] Application deployment artifacts are recoverable.
- [ ] Required media files can be recovered.
- [ ] Disaster recovery responsibilities are assigned.
- [ ] Recovery procedures are updated after infrastructure changes.

---

## 22. Privacy and Data Protection Checklist

- [ ] Personal information is identified.
- [ ] Only necessary information is collected.
- [ ] Data use is documented.
- [ ] Access to personal information is restricted.
- [ ] Data retention rules are documented.
- [ ] Deletion workflows are defined.
- [ ] User privacy requests have an appropriate handling process.
- [ ] External data sharing is reviewed.
- [ ] Privacy information is communicated transparently.
- [ ] Applicable legal obligations are reviewed with appropriate expertise.

---

## 23. Release Security Checklist

Complete this checklist before significant production releases.

### Application

- [ ] Production configuration is reviewed.
- [ ] Debug mode is disabled.
- [ ] Authentication and authorization tests pass.
- [ ] Booking security tests pass.
- [ ] API security checks pass.
- [ ] Frontend security checks pass.
- [ ] Mobile release security checks pass where applicable.
- [ ] Dependencies are reviewed.
- [ ] No unresolved critical security vulnerabilities remain.

### Infrastructure

- [ ] HTTPS is working.
- [ ] Firewall rules are reviewed.
- [ ] Database access is restricted.
- [ ] Secrets are configured securely.
- [ ] Backups are available.
- [ ] Monitoring is enabled.
- [ ] Recovery procedures are available.

### Approval

- [ ] Security review is completed.
- [ ] Known risks are documented.
- [ ] Required approvals are obtained.
- [ ] Deployment and rollback plans are available.

---

## 24. Security Review Frequency

The following is a suggested review schedule.

| Area | Suggested Frequency |
|---|---|
| Code and dependency security | Every pull request |
| Secret scanning | Every pull request |
| Authentication and authorization | Every significant security-related change |
| API security | Before major releases |
| Database security | Quarterly and after major changes |
| Infrastructure security | Quarterly and after major changes |
| Mobile security | Before major mobile releases |
| Backup and recovery | Periodically |
| Incident response readiness | Periodically |
| Complete security review | At least annually |

The actual frequency should reflect Pellora's size, operational maturity, and risk profile.

---

## 25. Security Review Record

Use this template when performing a security review.

```text
Review ID:

Review Date:

Reviewer:

Application Version:

Environment:

Review Scope:

Areas Reviewed:

Findings:

Critical Findings:

High Findings:

Medium Findings:

Low Findings:

Accepted Risks:

Remediation Actions:

Responsible Owners:

Target Completion Date:

Final Review Status:
```

Do not include credentials or unnecessary personal information in review records.

---

## 26. Security Readiness Status

Use the following status values when tracking checklist items.

| Status | Meaning |
|---|---|
| Not Started | Work has not started |
| In Progress | Implementation or review is ongoing |
| Implemented | Security control is implemented |
| Verified | Security control has been tested |
| Not Applicable | Requirement does not apply |
| Risk Accepted | Risk has been formally reviewed and accepted |

A security control should not be considered fully verified merely because its implementation exists.

Where appropriate, record evidence of testing.

---

## 27. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Database Security](database-security.md)
- [Frontend Security](frontend-security.md)
- [Mobile Security](mobile-security.md)
- [File Upload Security](file-upload-security.md)
- [Infrastructure Security](infrastructure-security.md)
- [Logging and Auditing](logging-and-auditing.md)
- [Vulnerability Management](vulnerability-management.md)
- [Security Testing](security-testing.md)
- [Incident Response](incident-response.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Frontend Testing Strategy](../frontend/testing-strategy.md)
- [Mobile Testing Strategy](../mobile/testing-strategy.md)
- [DevOps CI/CD Pipeline](../devops/ci-cd-pipeline.md)
- [DevOps Backup and Recovery](../devops/backup-and-recovery.md)
- [DevOps Disaster Recovery](../devops/disaster-recovery.md)

---

## 28. Maintenance

Review this checklist:

- Before major production releases.
- During periodic security reviews.
- After significant architecture changes.
- After introducing new integrations.
- After security incidents.
- When security requirements or applicable regulations change.

This checklist is a living document. Update it as Pellora's architecture, functionality, infrastructure, and security maturity evolve.