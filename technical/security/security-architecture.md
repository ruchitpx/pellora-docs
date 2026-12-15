# Pellora Security Architecture

## 1. Purpose

This document describes the security architecture of the Pellora platform.

It explains how security controls are distributed across the frontend, mobile application, backend, database, infrastructure, and external integrations.

The objective is to establish a consistent security architecture that protects user accounts, business information, booking data, and application infrastructure.

---

## 2. Security Architecture Overview

Pellora follows a layered security architecture.

The Django backend is the central security enforcement point. Angular and Flutter applications provide user interfaces but must not be trusted to enforce business permissions independently.

```mermaid
flowchart TB
    C["Customer"]
    P["Provider"]
    A["Administrator"]

    subgraph CLIENT["Client Applications"]
        WEB["Angular Frontend"]
        MOBILE["Flutter Mobile App"]
    end

    subgraph SECURITY["Security Boundary"]
        HTTPS["HTTPS / TLS"]
        API["Django REST API"]
        AUTH["Authentication"]
        AUTHZ["Authorization"]
        VALIDATION["Input Validation"]
        BUSINESS["Business Rules"]
    end

    subgraph DATA["Data Layer"]
        DB[("PostgreSQL")]
        STORAGE["Private File Storage"]
    end

    subgraph OPERATIONS["Operational Security"]
        LOGS["Security Logs"]
        MONITOR["Monitoring"]
        SECRETS["Secrets Management"]
    end

    C --> WEB
    P --> WEB
    A --> WEB

    C --> MOBILE
    P --> MOBILE

    WEB --> HTTPS
    MOBILE --> HTTPS

    HTTPS --> API
    API --> AUTH
    AUTH --> AUTHZ
    AUTHZ --> VALIDATION
    VALIDATION --> BUSINESS

    BUSINESS --> DB
    BUSINESS --> STORAGE

    API --> LOGS
    LOGS --> MONITOR
    API --> SECRETS
```

---

## 3. Security Architecture Principles

### 3.1 Defense in Depth

Pellora should use multiple security layers rather than depending on a single control.

Examples:

- HTTPS protects data in transit.
- JWT authentication identifies users.
- Backend permissions control access.
- Database permissions restrict data access.
- Input validation reduces unsafe operations.
- Logging helps detect suspicious activity.
- Backups support recovery.

### 3.2 Least Privilege

Every user and system component should have only the permissions required for its responsibilities.

Examples:

- Customers access their own bookings.
- Providers access authorized business resources.
- Staff members access assigned operational resources.
- Administrators receive only the administrative permissions required by their role.
- Application services use restricted database credentials.

### 3.3 Zero Trust Approach

Pellora should not automatically trust a request because it originates from an authenticated session or an internal network.

Every protected request must be evaluated according to:

- User identity.
- Account status.
- Role and permissions.
- Resource ownership.
- Business context.
- Requested operation.

### 3.4 Secure by Default

New functionality should deny access unless the required permissions are explicitly granted.

---

## 4. Application Security Boundaries

Pellora contains several security boundaries.

### 4.1 Client Boundary

Angular and Flutter applications operate in environments that users can inspect or manipulate.

Therefore:

- Never trust client-submitted prices.
- Never trust client-submitted user roles.
- Never trust client-submitted booking ownership.
- Never trust client-submitted availability.
- Never store permanent secrets in frontend or mobile source code.
- Validate all client input on the backend.

### 4.2 API Boundary

The Django REST API is the primary application security boundary.

It must enforce:

- Authentication.
- Authorization.
- Request validation.
- Rate limiting where appropriate.
- Resource ownership.
- Business rules.
- Secure response serialization.

### 4.3 Database Boundary

The PostgreSQL database should not be directly accessible from public client applications.

Only authorized backend services and approved operational tools should access it.

### 4.4 Infrastructure Boundary

Production infrastructure should be protected through:

- Restricted administrative access.
- Network controls.
- Secure deployment credentials.
- Secret management.
- Monitoring.
- Backup protection.

---

## 5. Authentication Architecture

Pellora uses JWT-based authentication through Django REST Framework and Simple JWT.

### 5.1 Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Angular / Flutter
    participant B as Django API
    participant DB as PostgreSQL

    U->>C: Enter credentials
    C->>B: Login request
    B->>DB: Verify account
    DB-->>B: Account information
    B-->>C: Access and refresh tokens
    C-->>U: Authenticated session

    C->>B: Protected API request
    Note over C,B: Authorization header with access token
    B->>B: Validate token
    B->>B: Check permissions
    B-->>C: API response
```

### 5.2 Authentication Requirements

- Passwords must be stored using secure password hashing.
- Access tokens must have limited lifetimes.
- Refresh tokens must be handled securely.
- Token refresh must follow backend validation rules.
- Logout must invalidate or revoke tokens where the configured strategy supports it.
- Authentication failures must not reveal whether a particular account exists.

### 5.3 Token Storage

**Angular**

Use an appropriate browser token-storage strategy.

Prefer secure, HttpOnly, Secure, SameSite cookies when the authentication architecture supports them. If tokens are stored in browser-accessible storage, apply additional protections against XSS and token theft.

**Flutter**

Use secure platform-backed storage for sensitive tokens, such as Flutter Secure Storage.

Avoid storing access tokens in ordinary preferences or unencrypted files.

---

## 6. Authorization Architecture

Authentication confirms identity.

Authorization determines what an authenticated identity is permitted to do.

### 6.1 User Categories

Pellora may support the following user categories:

| User Category | Responsibility |
|---|---|
| Customer | Discover services and manage personal bookings |
| Provider | Manage business profile, services, and bookings |
| Staff | Perform assigned business operations |
| Administrator | Manage authorized platform operations |

The final role model should be implemented consistently in the backend.

### 6.2 Authorization Layers

Authorization should be enforced at multiple levels.

**Role-based permissions**

Determine which categories of operations a user can perform.

**Object-level permissions**

Determine whether a user can access a specific resource.

**Business-level permissions**

Determine whether an operation is valid under the relevant business rules.

### 6.3 Example

A customer requests a booking belonging to another customer.

The backend must reject the request even if the customer changes the booking ID in the URL.

Hiding the booking in the Angular interface is insufficient.

---

## 7. API Security Architecture

All client communication should use the Django REST API.

### 7.1 API Security Requirements

- Use HTTPS.
- Authenticate protected endpoints.
- Enforce object-level permissions.
- Validate request payloads.
- Restrict allowed HTTP methods.
- Apply appropriate throttling.
- Use secure response serializers.
- Avoid exposing internal exception details.
- Configure CORS with explicit allowed origins.
- Protect sensitive administrative endpoints.

### 7.2 Request Processing

A typical protected request follows this sequence:

1. Receive the request.
2. Validate transport and request metadata.
3. Authenticate the user.
4. Check account status.
5. Evaluate permissions.
6. Validate request data.
7. Apply business rules.
8. Access or modify database records.
9. Return a safe response.
10. Record relevant security events.

---

## 8. Data Protection Architecture

Pellora handles personal and business information.

Data protection should be applied throughout the information lifecycle.

### 8.1 Data Categories

| Category | Examples | Protection |
|---|---|---|
| Account data | Email, phone, password hash | Access restrictions |
| Customer data | Profile information | Ownership permissions |
| Provider data | Business details | Role-based permissions |
| Booking data | Service, time, location | Object-level authorization |
| Authentication data | Tokens and credentials | Secure storage |
| Uploaded files | Images and documents | File validation and access controls |
| Operational data | Logs and audit records | Restricted access |

### 8.2 Data Protection Requirements

- Collect only necessary information.
- Restrict access to sensitive fields.
- Avoid exposing personal information in API responses.
- Protect database backups.
- Encrypt sensitive data where appropriate.
- Use secure communication channels.
- Establish retention and deletion policies.
- Avoid including sensitive information in application logs.

### 8.3 Time and Location Data

Booking timestamps should be stored in UTC and presented using the relevant business timezone.

Location information should only be accessible to users with a legitimate business need.

---

## 9. Database Security Architecture

PostgreSQL is the primary database.

### 9.1 Security Requirements

- Database access must not be publicly exposed.
- Use dedicated database credentials.
- Apply least-privilege database permissions.
- Protect database connection credentials.
- Restrict administrative access.
- Enable secure backups.
- Monitor database access.
- Use encrypted connections where required by the infrastructure.

### 9.2 Application Access

The Django backend should be the normal access path for application data.

Direct database access should be limited to authorized administrative and operational activities.

### 9.3 Data Integrity

Use database constraints and backend validation together.

For example, overlapping active bookings should be prevented through appropriate database constraints in addition to backend availability checks.

---

## 10. File and Media Security

Pellora may support profile images, service images, and business documents.

### 10.1 File Security Controls

- Validate file extensions.
- Validate actual file content and MIME types.
- Enforce file-size limits.
- Generate safe storage names.
- Prevent path traversal.
- Restrict access to private documents.
- Scan uploaded files where appropriate.
- Avoid executing uploaded files.
- Use separate storage permissions.

### 10.2 Public and Private Files

Public images may be delivered through controlled public storage or a CDN.

Sensitive documents must use private storage and authorized access mechanisms.

---

## 11. Frontend Security Architecture

The Angular application must protect browser-based user interactions.

### 11.1 Security Controls

- Use Angular's standard template escaping.
- Avoid unsafe direct DOM manipulation.
- Avoid unnecessary use of `innerHTML`.
- Sanitize untrusted HTML when rendering is necessary.
- Use secure authentication handling.
- Apply an appropriate Content Security Policy.
- Restrict API communication to trusted origins.
- Avoid embedding secrets in frontend environment files.

### 11.2 Route Guards

Angular route guards may improve navigation and user experience.

They must not replace backend authorization.

A user can bypass browser-side route restrictions and directly call API endpoints.

---

## 12. Mobile Security Architecture

The Flutter application must protect locally stored information and communication with the backend.

### 12.1 Security Controls

- Use HTTPS for API requests.
- Store sensitive tokens securely.
- Avoid logging credentials or tokens.
- Validate untrusted deep links.
- Protect sensitive local information.
- Avoid embedding permanent API secrets.
- Use appropriate platform security capabilities.
- Keep dependencies updated.

### 12.2 Device Security

The mobile application must not assume that the device is fully trusted.

Backend authorization remains mandatory regardless of device-level protections.

---

## 13. Secrets Management Architecture

Sensitive credentials must be stored outside application source code.

Examples include:

- Django secret key.
- Database passwords.
- JWT signing configuration.
- Email service credentials.
- Storage credentials.
- Third-party API keys.
- Deployment credentials.

### 13.1 Requirements

- Never commit secrets to Git.
- Use environment-specific configuration.
- Restrict secret access.
- Rotate exposed credentials.
- Avoid logging secret values.
- Use dedicated production credentials.
- Prefer managed secret storage where available.

---

## 14. Infrastructure Security Architecture

Production infrastructure must be protected from unauthorized access.

### 14.1 Security Controls

- Restrict administrative access.
- Use strong authentication for infrastructure accounts.
- Enforce HTTPS.
- Apply network restrictions.
- Protect production secrets.
- Separate production and development environments.
- Keep operating systems and dependencies updated.
- Monitor infrastructure events.
- Maintain protected backups.

### 14.2 Environment Separation

Pellora should maintain separate environments:

| Environment | Purpose |
|---|---|
| Development | Local development |
| Testing | Automated and manual testing |
| Staging | Pre-production validation |
| Production | Live customer and provider operations |

Production data and credentials must not be casually copied into development environments.

---

## 15. Logging and Monitoring Architecture

Security monitoring helps detect suspicious activity and investigate incidents.

### 15.1 Important Events

- Failed authentication attempts.
- Account permission changes.
- Administrative actions.
- Suspicious API activity.
- Repeated authorization failures.
- Sensitive account changes.
- Unusual infrastructure access.
- Unexpected database activity.

### 15.2 Logging Requirements

Logs should include useful context without unnecessarily storing sensitive data.

Never log:

- Passwords.
- Full authentication tokens.
- Secret keys.
- Database credentials.
- Unnecessary personal information.

Security logs should have appropriate access controls and retention policies.

---

## 16. External Integration Security

Pellora may connect to email, messaging, payment, maps, and storage services.

### 16.1 Integration Requirements

- Use trusted providers.
- Protect integration credentials.
- Validate webhook signatures where supported.
- Verify incoming requests.
- Apply request timeouts.
- Handle failures safely.
- Avoid exposing provider credentials to clients.
- Monitor integration activity.

External service failures must not bypass backend authorization or corrupt booking state.

---

## 17. Security Threat Model

The following table identifies representative threats.

| Threat | Potential Impact | Primary Mitigation |
|---|---|---|
| Account takeover | Unauthorized account access | Secure authentication and recovery |
| Broken access control | Unauthorized data access | Backend object-level permissions |
| SQL injection | Database compromise | ORM and parameterized queries |
| Cross-site scripting | Browser session compromise | Safe rendering and CSP |
| CSRF | Unauthorized browser actions | Appropriate CSRF protections |
| Token theft | Session compromise | Secure token storage and short lifetimes |
| Brute-force attacks | Account compromise | Throttling and monitoring |
| Malicious uploads | Application or storage compromise | File validation and isolation |
| Credential leakage | Unauthorized infrastructure access | Secrets management |
| Data exposure | Privacy and business impact | Data minimization and access restrictions |

This is an initial threat inventory, not a complete security assessment.

---

## 18. Security Architecture Review

Review the security architecture when:

- New authentication methods are introduced.
- New user roles are added.
- New sensitive information is collected.
- New API endpoints are created.
- Payment functionality is introduced.
- File upload capabilities change.
- External integrations are added.
- Infrastructure architecture changes.

Security reviews should verify that the controls remain consistent across all application layers.

---

## 19. Related Documentation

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
- [Security Checklist](security-checklist.md)

---

## 20. Maintenance

This document should be updated whenever Pellora's security architecture changes.

Security architecture reviews should be performed periodically and after significant incidents or changes to critical application components.