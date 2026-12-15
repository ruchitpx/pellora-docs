# Pellora Infrastructure Security

## 1. Purpose

This document defines security requirements for the infrastructure that hosts, operates, and supports the Pellora platform.

Pellora infrastructure includes:

- Django backend services.
- Angular frontend hosting.
- PostgreSQL database.
- File and media storage.
- Background workers.
- Notification services.
- Networking and DNS.
- CI/CD pipelines.
- Monitoring and logging systems.
- Development, staging, and production environments.

The objective is to protect infrastructure against unauthorized access, data exposure, service disruption, configuration errors, and other security threats.

The final cloud provider, hosting platform, and infrastructure services have not yet been selected. This document therefore defines provider-independent security requirements.

---

## 2. Security Principles

Pellora infrastructure follows these principles.

### 2.1 Defense in Depth

Infrastructure security must use multiple independent security controls.

Examples include:

- Network restrictions.
- Authentication.
- Authorization.
- Encryption.
- Firewall rules.
- Secure configuration.
- Monitoring.
- Backup and recovery.

A single security control should not be the only protection for a critical resource.

### 2.2 Least Privilege

Users, services, applications, and automation systems should receive only the permissions required to perform their responsibilities.

### 2.3 Secure by Default

Infrastructure components should use secure configurations from the beginning.

Unnecessary services, ports, accounts, and permissions should remain disabled.

### 2.4 Environment Isolation

Development, staging, and production environments must be separated to reduce accidental access and cross-environment data exposure.

### 2.5 Continuous Monitoring

Infrastructure security must be monitored continuously, with appropriate alerts for suspicious activity and configuration changes.

---

## 3. Infrastructure Architecture

The following diagram represents a logical security architecture.

```mermaid
flowchart TB
    U["Customers, Providers and Administrators"]
    CDN["CDN / Web Security Layer"]
    FW["Firewall / Network Controls"]
    WEB["Angular Frontend"]
    API["Django REST API"]
    DB[("PostgreSQL")]
    STORAGE["Private / Public File Storage"]
    WORKER["Background Workers"]
    EXT["External Services"]
    MON["Monitoring and Logging"]

    U --> CDN
    CDN --> FW
    FW --> WEB
    FW --> API
    API --> DB
    API --> STORAGE
    API --> WORKER
    WORKER --> EXT
    API --> EXT

    WEB --> MON
    API --> MON
    DB --> MON
    WORKER --> MON
```

The architecture is logical rather than a commitment to a particular hosting provider or network topology.

### Security Boundaries

| Component | Security Requirement |
|---|---|
| Public frontend | HTTPS and secure response headers |
| Backend API | Authenticated and authorized access |
| Database | Private network access |
| File storage | Controlled public and private access |
| Background workers | Restricted service permissions |
| CI/CD | Protected credentials and deployment permissions |
| Monitoring | Restricted access to operational data |

---

## 4. Environment Isolation

Pellora should maintain separate environments.

| Environment | Purpose | Security Expectations |
|---|---|---|
| Development | Local development | Test credentials and data |
| Testing | Automated tests | Isolated test resources |
| Staging | Pre-production validation | Production-like security |
| Production | Live application | Strict access and monitoring |

### Requirements

- Use separate databases.
- Use separate storage locations.
- Use separate credentials.
- Separate deployment permissions.
- Avoid sharing production secrets with development.
- Restrict access to production systems.
- Prevent accidental production data usage in local development.

Production data should not be copied into development or testing environments unless an approved process protects or anonymizes it.

---

## 5. Network Security

Network security controls which systems can communicate with one another.

### 5.1 Public Network Exposure

Only services that must be publicly accessible should be exposed.

Typical public entry points:

- HTTPS frontend.
- HTTPS backend API.
- Necessary verification or integration endpoints.

The PostgreSQL database, internal workers, and administrative services should not be directly exposed to the public internet.

### 5.2 Firewall Rules

Firewall rules should follow a deny-by-default approach.

Allow only necessary inbound and outbound traffic.

Example logical policy:

| Source | Destination | Access |
|---|---|---|
| Internet | Frontend | HTTPS |
| Internet | Backend API | HTTPS |
| Backend | PostgreSQL | Database connection |
| Backend | File storage | Required storage operations |
| Worker | External services | Required outbound connections |
| Administrator | Infrastructure management | Restricted access |

The exact ports and network rules depend on the deployment architecture.

### 5.3 Internal Communication

- Prefer private networking for internal services.
- Encrypt sensitive communication.
- Restrict service-to-service access.
- Avoid unnecessary public endpoints.
- Validate external service destinations.

---

## 6. HTTPS and Transport Encryption

All production application traffic must use HTTPS.

### Requirements

- Obtain certificates from a trusted certificate authority.
- Automatically renew certificates where supported.
- Redirect HTTP traffic to HTTPS.
- Use modern TLS configurations.
- Disable obsolete protocol versions.
- Protect private keys.
- Monitor certificate expiration.

### HTTP Security Headers

The frontend and backend should configure appropriate security headers.

Examples:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

Additional headers, such as Content Security Policy and frame restrictions, should be configured according to application requirements.

HSTS settings should be introduced carefully, particularly when enabling `includeSubDomains` or preload behavior.

---

## 7. Server Security

Servers hosting Pellora services must use secure operating system configurations.

### Requirements

- Use supported operating system versions.
- Apply security updates regularly.
- Remove unnecessary software.
- Disable unused services.
- Restrict administrative accounts.
- Use secure authentication.
- Configure host firewalls.
- Monitor system activity.
- Protect system logs.

### Administrative Access

Administrative access should:

- Use individual accounts.
- Require strong authentication.
- Prefer SSH keys over password-based SSH access.
- Disable direct root login where applicable.
- Restrict access to trusted networks or approved access mechanisms.
- Be logged and reviewed.

Shared administrative accounts should be avoided.

---

## 8. SSH and Remote Access

If servers use SSH for administration:

- Disable password authentication where practical.
- Use approved SSH keys.
- Protect private keys.
- Restrict SSH access.
- Disable direct root login.
- Remove obsolete authorized keys.
- Review access periodically.

Administrative access should be granted only to authorized personnel.

For infrastructure platforms that provide managed access, prefer their approved secure access mechanisms rather than exposing SSH unnecessarily.

---

## 9. Database Infrastructure Security

PostgreSQL contains important Pellora application data.

It must be protected through network, authentication, authorization, and operational controls.

### Requirements

- Do not expose PostgreSQL publicly.
- Allow connections only from authorized services.
- Use separate database credentials for different environments.
- Apply least-privilege database permissions.
- Require encrypted connections where appropriate.
- Protect database credentials.
- Apply security updates.
- Enable appropriate database logging.
- Maintain protected backups.

### Database Accounts

Separate database roles should be used where appropriate for:

- Application runtime.
- Database migrations.
- Read-only reporting.
- Administrative operations.
- Backup and recovery.

The application runtime account should not have unrestricted database administration privileges.

Refer to `database-security.md` and `../backend/database-configuration.md` for additional requirements.

---

## 10. File Storage Infrastructure Security

Pellora may store profile images, service images, business documents, and other uploaded files.

### Requirements

- Separate public and private storage.
- Restrict access to private storage.
- Protect storage credentials.
- Encrypt sensitive stored data where supported.
- Avoid exposing storage administration interfaces.
- Apply lifecycle and retention policies.
- Monitor storage access.
- Maintain backups where required.

### Public Storage

Only explicitly approved public media should be accessible without authentication.

### Private Storage

Private documents must be accessed through an authorized backend workflow or an appropriately restricted short-lived signed URL.

Do not expose private storage containers or buckets through unrestricted public access.

Refer to `file-upload-security.md` for upload and download security.

---

## 11. Container Security

Pellora may use Docker and Docker Compose for local development and containerized deployment.

Containers introduce additional security considerations.

### Image Security

- Use trusted base images.
- Pin image versions.
- Avoid unnecessary packages.
- Scan images for known vulnerabilities.
- Rebuild images when security updates are available.
- Avoid using untrusted images.

### Runtime Security

- Run processes as non-root users where practical.
- Avoid privileged containers.
- Restrict Linux capabilities.
- Use read-only filesystems where appropriate.
- Limit CPU and memory resources.
- Avoid mounting sensitive host directories unnecessarily.

### Docker Secrets

Do not place production secrets directly inside Dockerfiles or image layers.

Use an appropriate secret injection mechanism supported by the deployment environment.

### Container Registry

If a container registry is used:

- Restrict repository access.
- Protect publishing credentials.
- Use immutable tags or digests where practical.
- Scan images.
- Remove unnecessary old images according to retention policy.

---

## 12. Reverse Proxy and Web Server Security

A reverse proxy or web server may handle public traffic before requests reach Pellora services.

### Requirements

- Terminate HTTPS securely.
- Forward requests only to intended services.
- Apply appropriate request size limits.
- Configure safe proxy headers.
- Restrict access to internal routes.
- Avoid exposing server version information.
- Apply reasonable connection and timeout limits.
- Configure security headers.

### Forwarded Headers

The backend must trust forwarded headers only from known and correctly configured proxy infrastructure.

Incorrect proxy trust configuration can create security problems involving client IP detection, HTTPS detection, and request handling.

---

## 13. DNS and Domain Security

Pellora's domains and DNS configuration must be protected.

### Requirements

- Use an account with strong authentication.
- Enable multi-factor authentication.
- Restrict DNS administration.
- Protect domain registrar access.
- Enable domain renewal notifications.
- Monitor unexpected DNS changes.
- Use HTTPS for all production domains.
- Review DNS records periodically.

### DNS Records

Maintain only required records.

Review:

- A and AAAA records.
- CNAME records.
- MX records.
- TXT verification records.
- SPF, DKIM, and DMARC records where email services are configured.

Avoid leaving obsolete records that point to decommissioned infrastructure.

---

## 14. Cloud Infrastructure Security

If Pellora uses a cloud provider, cloud resources must follow least-privilege and secure configuration principles.

### Requirements

- Enable multi-factor authentication for privileged accounts.
- Avoid using root or owner accounts for routine operations.
- Use dedicated service identities.
- Restrict resource permissions.
- Enable relevant security audit logs.
- Protect storage resources.
- Restrict network exposure.
- Review security configuration regularly.

### Cloud IAM

Use separate identities for:

- Backend runtime.
- Background workers.
- Deployment automation.
- Backup operations.
- Infrastructure administration.

Avoid sharing one highly privileged cloud credential across all services.

---

## 15. CI/CD Infrastructure Security

Pellora uses GitHub Actions for automation.

CI/CD systems can access source code, secrets, deployment targets, and production infrastructure.

They must be treated as sensitive infrastructure.

### Requirements

- Restrict workflow permissions.
- Protect production deployment environments.
- Require approval where appropriate.
- Protect repository secrets.
- Prefer short-lived credentials and OIDC where supported.
- Pin third-party actions to reviewed versions or commit SHAs.
- Avoid executing untrusted code with privileged secrets.
- Review workflow changes.
- Protect release branches and tags.

### Workflow Permissions

Use the minimum required GitHub Actions permissions.

Example:

```yaml
permissions:
  contents: read
```

Additional permissions should be granted only when required by a specific workflow.

### Deployment Protection

Production deployment should use:

- Authorized deployment identities.
- Protected environment configuration.
- Controlled approvals.
- Deployment logs.
- Health checks.
- Rollback procedures.

---

## 16. Background Worker Security

Pellora may use background workers for:

- Email notifications.
- Push notifications.
- Reminder processing.
- Image processing.
- Scheduled tasks.
- Other asynchronous operations.

### Requirements

- Use dedicated service credentials.
- Restrict database permissions.
- Restrict external service access.
- Validate task input.
- Prevent unauthorized task execution.
- Avoid logging sensitive payloads.
- Monitor worker failures.
- Protect message queues and brokers.

Workers should not automatically inherit every permission available to the main backend application.

---

## 17. Monitoring and Infrastructure Logging

Infrastructure events must be monitored.

Important events include:

- Failed authentication attempts.
- Privileged account changes.
- Firewall changes.
- Unexpected network exposure.
- Database connection failures.
- Storage access anomalies.
- Deployment failures.
- Container security alerts.
- Resource exhaustion.
- Backup failures.

### Logging Requirements

- Centralize relevant logs where practical.
- Restrict log access.
- Protect log integrity.
- Avoid storing passwords or access tokens.
- Avoid unnecessary personal information.
- Define log retention periods.
- Monitor unusual activity.

Security alerts should have clear ownership and escalation procedures.

---

## 18. Vulnerability and Patch Management

Infrastructure components must be maintained.

### Components to Monitor

- Operating systems.
- Docker images.
- Python dependencies.
- Django and DRF.
- PostgreSQL.
- Angular dependencies.
- Flutter dependencies.
- Reverse proxies.
- CI/CD actions.
- Third-party infrastructure services.

### Patch Management Process

1. Identify available security updates.
2. Assess severity and exposure.
3. Prioritize critical vulnerabilities.
4. Test updates in a non-production environment.
5. Deploy updates through a controlled process.
6. Verify service health.
7. Record completion.

Internet-facing and actively exploited vulnerabilities should receive priority.

---

## 19. Infrastructure Secrets

Infrastructure credentials must be protected.

Examples include:

- Database passwords.
- Cloud access credentials.
- SSH private keys.
- Storage credentials.
- Deployment tokens.
- Monitoring credentials.
- Third-party integration keys.

### Requirements

- Store secrets in an approved secret-management system.
- Never commit production secrets to Git.
- Avoid hardcoding secrets in container images.
- Restrict secret access.
- Rotate credentials when required.
- Revoke compromised credentials promptly.
- Avoid printing secrets in CI/CD logs.

Refer to `secrets-and-credentials.md` for detailed requirements.

---

## 20. Infrastructure Backup Security

Backups must be protected against unauthorized access, accidental deletion, and ransomware-related threats.

### Requirements

- Encrypt backups where supported.
- Restrict backup access.
- Separate backup credentials from application credentials.
- Maintain appropriate retention policies.
- Protect backup storage.
- Monitor backup completion.
- Test restoration procedures.
- Consider immutable or isolated backup copies.

Backups should be treated with the same sensitivity as the original data.

Refer to `../devops/backup-and-recovery.md` for operational procedures.

---

## 21. Availability and Infrastructure Resilience

Infrastructure security also includes protecting Pellora against service disruption.

### Recommended Controls

- Resource monitoring.
- Capacity planning.
- Rate limiting.
- Request size limits.
- Connection limits.
- Health checks.
- Automated restart policies where appropriate.
- Database backup and recovery.
- Controlled deployment procedures.

### Denial-of-Service Considerations

Apply appropriate protections at multiple layers:

- Network edge.
- Reverse proxy.
- API.
- Authentication endpoints.
- File upload endpoints.
- Background processing.

Rate limits and resource limits should reflect expected application usage.

---

## 22. Administrative Access Management

Infrastructure access must be reviewed throughout the employee or contractor lifecycle.

### Access Lifecycle

**Onboarding**
- Create individual accounts.
- Assign approved permissions.
- Enable strong authentication.
- Document access grants.

**Role Changes**
- Review existing permissions.
- Remove unnecessary access.
- Grant only required additional permissions.

**Offboarding**
- Disable accounts.
- Revoke access tokens.
- Remove SSH keys.
- Revoke deployment credentials.
- Review ownership of automated processes.

### Periodic Reviews

Review privileged access periodically and after significant organizational changes.

---

## 23. Infrastructure Security Testing

Infrastructure security should be tested regularly.

### Testing Areas

- Network exposure.
- Firewall configuration.
- TLS configuration.
- Database access restrictions.
- Storage permissions.
- Container image vulnerabilities.
- Server configuration.
- IAM permissions.
- CI/CD permissions.
- Backup accessibility.

### Testing Requirements

- Use authorized testing environments.
- Avoid disruptive production testing without approval.
- Document findings.
- Prioritize remediation.
- Retest resolved issues.

---

## 24. Infrastructure Security Checklist

### Network

- [ ] Only required services are publicly exposed.
- [ ] Database access is restricted.
- [ ] Internal services use appropriate private networking.
- [ ] Firewall rules follow least privilege.
- [ ] HTTPS is enabled.

### Servers

- [ ] Operating systems receive security updates.
- [ ] Unnecessary services are disabled.
- [ ] Administrative access is restricted.
- [ ] SSH is securely configured.
- [ ] System logs are protected.

### Database and Storage

- [ ] PostgreSQL is not publicly exposed.
- [ ] Database roles follow least privilege.
- [ ] Storage permissions are restricted.
- [ ] Private files are protected.
- [ ] Backups are encrypted and access-controlled.

### Containers

- [ ] Trusted images are used.
- [ ] Images are scanned.
- [ ] Containers avoid unnecessary privileges.
- [ ] Resource limits are configured.
- [ ] Secrets are not embedded in images.

### CI/CD

- [ ] Workflow permissions are restricted.
- [ ] Production deployments are protected.
- [ ] Secrets are securely managed.
- [ ] Third-party actions are reviewed.
- [ ] Deployment activity is auditable.

### Operations

- [ ] Infrastructure monitoring is enabled.
- [ ] Security alerts are configured.
- [ ] Vulnerabilities are tracked.
- [ ] Administrative access is reviewed.
- [ ] Recovery procedures are tested.

---

## 25. Related Documentation

- [Security Architecture](security-architecture.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Database Security](database-security.md)
- [File Upload Security](file-upload-security.md)
- [Logging and Auditing](logging-and-auditing.md)
- [Vulnerability Management](vulnerability-management.md)
- [Security Testing](security-testing.md)
- [Incident Response](incident-response.md)
- [DevOps Infrastructure Architecture](../devops/infrastructure-architecture.md)
- [DevOps Docker Setup](../devops/docker-setup.md)
- [DevOps Docker Compose](../devops/docker-compose.md)
- [DevOps CI/CD Pipeline](../devops/ci-cd-pipeline.md)
- [DevOps Backend Deployment](../devops/backend-deployment.md)
- [DevOps Frontend Deployment](../devops/frontend-deployment.md)
- [DevOps Backup and Recovery](../devops/backup-and-recovery.md)

---

## 26. Maintenance

Review this document whenever:

- Infrastructure architecture changes.
- A new hosting provider or cloud service is introduced.
- Network topology changes.
- New public endpoints are introduced.
- Container deployment practices change.
- Administrative access requirements change.
- A significant infrastructure vulnerability is discovered.
- A security incident occurs.

Infrastructure security must remain consistent across development, staging, and production environments.