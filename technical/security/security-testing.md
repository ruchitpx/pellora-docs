# Pellora Security Testing

## 1. Purpose

This document defines the security testing strategy for the Pellora platform.

Security testing helps identify weaknesses in application code, authentication, authorization, data handling, infrastructure, and external integrations before they can be exploited.

Pellora security testing covers:

- Django backend.
- Angular frontend.
- Flutter mobile application.
- REST API.
- PostgreSQL database.
- File uploads and downloads.
- Authentication and authorization.
- Infrastructure and deployment.
- Third-party integrations.
- CI/CD pipelines.

The objective is to verify that security controls work as intended and that vulnerabilities are identified and addressed throughout the software development lifecycle.

---

## 2. Security Testing Principles

### 2.1 Test Security Continuously

Security testing should be integrated into development, code review, CI/CD, staging, and release processes.

### 2.2 Test at Multiple Layers

Security must be tested at:

- Application level.
- API level.
- Database level.
- Infrastructure level.
- Client application level.
- Integration level.

### 2.3 Backend Enforcement

The Django backend is the authoritative enforcement point for:

- Authentication.
- Authorization.
- Resource ownership.
- Booking permissions.
- Availability rules.
- Booking status transitions.
- Sensitive business operations.

Frontend and mobile restrictions must never be treated as sufficient security controls.

### 2.4 Test Negative Scenarios

Security testing must verify that unauthorized operations fail correctly.

Testing only successful user workflows is insufficient.

### 2.5 Avoid Production Risk

Security testing must use authorized environments and avoid disrupting live customer operations.

---

## 3. Security Testing Architecture

```mermaid
flowchart TD
    A["Developer Changes"] --> B["Code Review"]
    B --> C["Automated Security Checks"]
    C --> D["Backend / Frontend / Mobile Tests"]
    D --> E["API Security Tests"]
    E --> F["Staging Security Validation"]
    F --> G["Release Approval"]
    G --> H["Production Monitoring"]

    C --> I["Vulnerability Tracking"]
    D --> I
    E --> I
    F --> I
```

Security testing should complement ordinary functional and integration testing.

---

## 4. Types of Security Testing

Pellora should use several testing approaches.

| Testing Type | Purpose |
|---|---|
| SAST | Analyze source code for security weaknesses |
| DAST | Test a running application |
| SCA | Identify vulnerable dependencies |
| API security testing | Verify API security controls |
| Authentication testing | Verify identity and token handling |
| Authorization testing | Verify permission boundaries |
| Infrastructure testing | Identify insecure infrastructure configuration |
| Mobile security testing | Verify mobile-specific protections |
| Manual penetration testing | Identify complex security weaknesses |
| Configuration testing | Verify secure application settings |

The selected tools may change as the project evolves.

---

## 5. Authentication Security Testing

Authentication tests verify that only valid users can access protected functionality.

### Test Scenarios

- Unauthenticated users cannot access protected endpoints.
- Valid credentials allow authentication.
- Invalid credentials are rejected.
- Expired access tokens are rejected.
- Invalid tokens are rejected.
- Revoked or blacklisted refresh tokens cannot be reused where rotation and blacklisting are configured.
- Password reset flows do not expose account information unnecessarily.
- Repeated login failures trigger appropriate protections.
- Logout invalidates relevant sessions or refresh tokens according to the authentication design.

### JWT Testing

Verify:

- Token expiration.
- Signature validation.
- Signing algorithm restrictions.
- Refresh token rotation.
- Token revocation behavior.
- Secure token storage.
- Token leakage prevention.

Actual token lifetimes and rotation settings must match the deployed authentication configuration.

---

## 6. Authorization Security Testing

Authorization testing verifies that users can access only resources and actions permitted by their roles and relationships.

### Pellora User Categories

- Customer.
- Provider.
- Staff.
- Administrator.

The actual permission model should follow the implemented backend authorization rules.

### Test Scenarios

| Scenario | Expected Result |
|---|---|
| Customer accesses another customer's private booking | Denied |
| Provider modifies another provider's service | Denied |
| Staff accesses an unauthorized business resource | Denied |
| Customer modifies provider settings | Denied |
| Unauthorized user accesses private documents | Denied |
| Non-admin user performs administrative action | Denied |
| Authorized provider updates own service | Allowed |

### Object-Level Authorization

Test object ownership independently of URL identifiers.

Changing a booking ID, provider ID, staff ID, or file ID must not grant access to another user's resource.

This is particularly important for preventing Broken Object Level Authorization (BOLA).

---

## 7. API Security Testing

Pellora exposes a REST API through Django REST Framework.

All API endpoints must be assessed for common security weaknesses.

### Test Areas

- Authentication requirements.
- Authorization checks.
- Input validation.
- Output filtering.
- HTTP method restrictions.
- Request size restrictions.
- Rate limiting.
- Error handling.
- CORS configuration.
- CSRF protection where cookie-based authentication is used.
- Sensitive information exposure.

### Common API Security Risks

- Broken Object Level Authorization.
- Broken Authentication.
- Broken Function Level Authorization.
- Unrestricted resource consumption.
- Mass assignment.
- Security misconfiguration.
- Injection.
- Improper error handling.

### Test Scenarios

- Missing authentication is rejected.
- Invalid authorization is rejected.
- Unsupported HTTP methods are rejected.
- Invalid request data is rejected.
- Excessively large requests are rejected.
- Sensitive fields cannot be modified through unexpected payload fields.
- Internal errors do not expose stack traces.

---

## 8. Booking Security Testing

Booking operations are central to Pellora and require dedicated security tests.

### Booking Creation

Verify:

- Customers can create bookings only for permitted services.
- Providers cannot create bookings on behalf of unrelated users without authorization.
- Invalid provider identifiers are rejected.
- Invalid service identifiers are rejected.
- Booking ownership is assigned correctly.
- Client-supplied prices cannot override authoritative pricing rules.
- Availability is verified by the backend.
- Duplicate requests are handled according to the API's idempotency design.

### Booking Status Transitions

Supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Verify:

- Only authorized users can perform status transitions.
- Invalid transitions are rejected.
- Customers cannot perform provider-only actions.
- Staff permissions are enforced.
- Completed bookings cannot be changed through unauthorized operations.
- Audit records accurately reflect successful transitions.

Creating a booking does not automatically confirm it. The backend determines whether the initial status is `requested` or `confirmed`.

### Booking Location

Supported location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Verify that users cannot manipulate location-related permissions, addresses, or booking details through unauthorized API requests.

---

## 9. Availability and Concurrency Security Testing

Availability checks must be performed by the backend.

Security and integrity tests should verify that concurrent requests cannot create conflicting bookings.

### Test Scenarios

- Two customers attempt to reserve the same staff member's overlapping time.
- A provider modifies availability while a booking request is being processed.
- A booking is cancelled while another request attempts to reserve the same time.
- Concurrent requests attempt to create duplicate bookings.
- Invalid staff or provider relationships are submitted.

### Expected Behavior

- Conflicting active bookings are prevented.
- Database constraints remain effective.
- Transaction handling preserves data integrity.
- Unauthorized users cannot manipulate another provider's availability.

PostgreSQL exclusion constraints using `btree_gist` should provide database-level protection against overlapping active bookings where the data model supports this design.

---

## 10. Input Validation and Injection Testing

All user-controlled inputs must be validated.

### Areas to Test

- Query parameters.
- Request bodies.
- Path parameters.
- Search fields.
- Sorting and filtering.
- File metadata.
- Booking descriptions.
- Addresses.
- Provider and service information.

### Injection Testing

Verify resistance to:

- SQL injection.
- Cross-Site Scripting (XSS).
- Command injection.
- Template injection.
- Path traversal.
- Header injection.

### Expected Behavior

- Malicious input is rejected or safely handled.
- Database operations use safe query mechanisms.
- Output is encoded appropriately.
- User input cannot execute server-side commands.
- Error messages do not expose internal implementation details.

Perform these tests only against authorized testing environments.

---

## 11. File Upload Security Testing

File upload workflows require dedicated security validation.

### Test Scenarios

- Unsupported file extensions are rejected.
- MIME type mismatches are rejected.
- Oversized files are rejected.
- Malformed images are rejected.
- Unsafe filenames are handled safely.
- Path traversal attempts are rejected.
- Private files cannot be accessed publicly.
- Unauthorized users cannot replace or delete files.
- Unapproved files cannot be downloaded.
- Malware scanning failures are handled appropriately where scanning is required.

### Expected Behavior

Uploaded content must pass backend validation before becoming available.

Refer to `file-upload-security.md` for the complete upload security requirements.

---

## 12. Frontend Security Testing

The Angular application should be tested for browser-specific security risks.

### Test Areas

- XSS prevention.
- Safe template rendering.
- Authentication handling.
- Browser storage security.
- Route guard behavior.
- CSRF protection where applicable.
- CORS configuration.
- Content Security Policy.
- Dependency vulnerabilities.
- Sensitive information exposure.

### Test Scenarios

- Untrusted content cannot execute scripts.
- Authentication information is not exposed unnecessarily.
- Protected pages do not reveal sensitive data.
- Logout clears relevant client-side authentication state.
- Unauthorized API responses are handled safely.
- Debug information is not exposed in production builds.

Frontend route guards improve navigation behavior but do not replace backend authorization.

---

## 13. Mobile Security Testing

The Flutter application should be assessed for mobile-specific vulnerabilities.

### Test Areas

- Secure token storage.
- Network security.
- TLS validation.
- Deep links.
- Platform permissions.
- Local database security.
- Sensitive data exposure.
- App signing.
- Debug configuration.
- Third-party SDKs.

### Test Scenarios

- Authentication tokens are not stored in plain-text preferences.
- Invalid certificates are not silently accepted.
- Sensitive information is not exposed through logs.
- Protected screens require valid authentication.
- Logout removes relevant local authentication state.
- Deep links cannot bypass backend authorization.
- Release builds do not expose development-only functionality.

### Platform Testing

Test Android and iOS behavior separately.

Platform-specific security configuration may differ.

---

## 14. Database Security Testing

PostgreSQL security testing should verify that application and administrative access are properly restricted.

### Test Scenarios

- Unauthorized database connections are rejected.
- Application users have only required permissions.
- Migration credentials are appropriately restricted.
- Database credentials are not exposed in application logs.
- Sensitive data is not returned through unauthorized queries.
- Database constraints enforce important integrity rules.
- Backup access is restricted.

### Data Integrity

Test that unauthorized operations cannot:

- Modify another user's records.
- Change protected booking relationships.
- Bypass database constraints.
- Modify audit records through ordinary application permissions.

---

## 15. Infrastructure Security Testing

Infrastructure testing should cover the deployment environment.

### Test Areas

- Publicly exposed ports.
- Firewall rules.
- HTTPS configuration.
- TLS certificate validity.
- Security headers.
- Database network restrictions.
- Storage permissions.
- Container configuration.
- Server patch levels.
- Administrative access.

### Test Scenarios

- PostgreSQL is not publicly accessible.
- Internal services are not unintentionally exposed.
- HTTPS is enforced.
- Private storage cannot be accessed publicly.
- Unnecessary services are disabled.
- Containers do not run with unnecessary privileges.
- Administrative interfaces are restricted.

Production testing must be authorized and carefully planned.

---

## 16. Dependency and Supply Chain Security Testing

Dependencies may introduce vulnerabilities into Pellora.

### Backend

Test Python dependencies using tools such as:

- `pip-audit`.
- Dependabot.
- Software composition analysis tools.

### Frontend

Test npm dependencies using:

```bash
npm audit
```

### Mobile

Review Flutter and Dart dependency advisories.

```bash
flutter pub outdated
```

### Container Images

Scan Docker images for vulnerable operating system packages and application dependencies.

### CI/CD

Verify:

- Third-party GitHub Actions are reviewed.
- Action versions are controlled.
- Workflow permissions are restricted.
- Secrets are not exposed to untrusted pull requests.
- Deployment credentials are protected.

---

## 17. Security Testing in CI/CD

Security checks should be integrated into GitHub Actions.

### Suggested Pipeline

```mermaid id="j92r7w"
flowchart TD
    A["Pull Request"] --> B["Code Review"]
    B --> C["Dependency Scanning"]
    C --> D["Secret Scanning"]
    D --> E["Static Security Analysis"]
    E --> F["Automated Tests"]
    F --> G["Build"]
    G --> H["Staging Deployment"]
    H --> I["Security Validation"]
    I --> J["Release Approval"]
```

### Recommended CI Checks

- Dependency vulnerability scanning.
- Secret scanning.
- Static code analysis.
- Backend security tests.
- Frontend security tests.
- Mobile security tests where supported.
- Container image scanning.

### Failure Policy

Define which findings block a pull request or deployment.

A reasonable initial policy is:

- Critical findings block release.
- High findings require explicit review and approval.
- Medium and low findings are tracked for remediation.

Exceptions must be documented and approved.

---

## 18. Manual Penetration Testing

Automated tools cannot identify every security weakness.

Manual penetration testing should evaluate complex application behavior and security boundaries.

### Recommended Areas

- Authentication workflows.
- Authorization boundaries.
- Booking manipulation.
- Provider account isolation.
- Staff permission escalation.
- File access controls.
- API abuse.
- Sensitive information exposure.
- Administrative functionality.

### Testing Rules

- Obtain authorization before testing.
- Define testing scope.
- Use approved accounts.
- Avoid accessing unrelated real customer information.
- Avoid destructive operations.
- Document findings.
- Verify remediation.

External security assessments should be considered before major public launches and periodically afterward.

---

## 19. Test Data and Environment Safety

Security testing must not unnecessarily expose real customer information.

### Requirements

- Use synthetic test accounts.
- Use non-production data where practical.
- Avoid copying production secrets into testing environments.
- Protect test credentials.
- Reset test data when necessary.
- Restrict access to staging environments.

If production data is required for a specific test, use an approved process with appropriate privacy and security safeguards.

---

## 20. Security Test Reporting

Security findings should be documented consistently.

Each finding should include:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Title | Vulnerability or weakness |
| Component | Affected system |
| Severity | Critical, High, Medium, Low |
| Description | Technical details |
| Impact | Potential business impact |
| Evidence | Safe supporting information |
| Remediation | Recommended correction |
| Owner | Responsible person |
| Status | Current state |
| Verification | Evidence of successful remediation |

Avoid including passwords, access tokens, or unnecessary personal information in security reports.

---

## 21. Security Testing Schedule

The following schedule is a proposed starting point.

| Activity | Suggested Frequency |
|---|---|
| Dependency scanning | Every pull request and regularly |
| Secret scanning | Every pull request |
| Backend security tests | Every relevant pull request |
| Frontend security tests | Every relevant pull request |
| Mobile security tests | Every relevant pull request |
| Container scanning | During image builds |
| API security assessment | Before major releases |
| Infrastructure review | Quarterly and after major changes |
| Manual penetration testing | Before major launches and periodically |
| Security regression testing | After security fixes |

Testing frequency should evolve with Pellora's risk profile and release cadence.

---

## 22. Security Testing Responsibilities

| Responsibility | Owner |
|---|---|
| Backend security tests | Backend developers |
| Frontend security tests | Frontend developers |
| Mobile security tests | Mobile developers |
| Infrastructure security tests | Infrastructure owner |
| Dependency scanning | Repository maintainers |
| Security test review | Technical/security lead |
| Remediation verification | Reviewer or security owner |
| Release security approval | Authorized release owner |

A small team may assign multiple responsibilities to the same person, but sensitive changes should receive independent review where practical.

---

## 23. Security Testing Checklist

### Authentication

- [ ] Invalid credentials are rejected.
- [ ] Expired tokens are rejected.
- [ ] Refresh token behavior is verified.
- [ ] Logout and revocation behavior is tested.
- [ ] Authentication abuse protections are tested.

### Authorization

- [ ] Resource ownership is enforced.
- [ ] Role permissions are tested.
- [ ] Cross-account access is rejected.
- [ ] Administrative permissions are restricted.
- [ ] Object-level authorization is tested.

### API and Business Logic

- [ ] Input validation is tested.
- [ ] Injection resistance is tested.
- [ ] Sensitive fields cannot be modified unexpectedly.
- [ ] Booking status transitions are enforced.
- [ ] Availability conflicts are prevented.
- [ ] Rate limits are verified.

### File Security

- [ ] File type validation works.
- [ ] File size limits work.
- [ ] Private file access is restricted.
- [ ] Unsafe filenames are rejected or normalized.
- [ ] Unapproved files remain inaccessible.

### Client Applications

- [ ] Angular XSS protections are tested.
- [ ] Flutter secure storage is tested.
- [ ] Network security is verified.
- [ ] Sensitive information is not logged.
- [ ] Production builds are checked.

### Infrastructure

- [ ] Database exposure is restricted.
- [ ] Firewall rules are reviewed.
- [ ] HTTPS is enforced.
- [ ] Container images are scanned.
- [ ] Storage access is restricted.

### Reporting

- [ ] Findings are documented.
- [ ] Severity is assigned.
- [ ] Remediation owners are assigned.
- [ ] Fixes are verified.
- [ ] Accepted risks are approved.

---

## 24. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [File Upload Security](file-upload-security.md)
- [Infrastructure Security](infrastructure-security.md)
- [Logging and Auditing](logging-and-auditing.md)
- [Vulnerability Management](vulnerability-management.md)
- [Incident Response](incident-response.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Frontend Testing Strategy](../frontend/testing-strategy.md)
- [Mobile Testing Strategy](../mobile/testing-strategy.md)
- [DevOps GitHub Actions](../devops/github-actions.md)
- [DevOps CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

## 25. Maintenance

Review this document whenever:

- New application functionality is introduced.
- Authentication or authorization changes.
- API endpoints change.
- New external integrations are added.
- Infrastructure architecture changes.
- Security testing tools change.
- A vulnerability is discovered.
- A security incident occurs.

Security testing must remain part of Pellora's regular development, deployment, and maintenance processes.