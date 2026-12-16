# Database Security

## 1. Purpose

This document defines the database security standards for Pellora.

Pellora uses PostgreSQL as its primary database and Django ORM for database access.

The database stores important business and user information, including:

- User account information.
- Customer profiles.
- Provider and staff records.
- Service information.
- Booking records.
- Availability schedules.
- Notification records.
- Payment-related records, if introduced.
- Audit information.

Database security protects this information against unauthorized access, accidental modification, data exposure, and destructive operations.

## 2. Security principles

Follow these principles:

1. Apply least-privilege access.
2. Keep the database inaccessible from the public internet unless explicitly required and securely controlled.
3. Use strong authentication for database connections.
4. Encrypt database connections.
5. Store credentials outside source code.
6. Separate database roles by responsibility.
7. Use Django ORM and parameterized queries.
8. Restrict access to production data.
9. Maintain reliable backups.
10. Monitor and audit sensitive database operations.

## 3. Database security architecture

Pellora follows a backend-mediated database access architecture.

```mermaid
flowchart TD
    A["Angular Web Client"] --> B["Django REST API"]
    C["Flutter Mobile Client"] --> B
    D["Authorized Operations"] --> B
    B --> E["Django ORM"]
    E --> F["PostgreSQL"]
    F --> G["Encrypted Backups"]
    F --> H["Monitoring and Audit"]
```

Security boundaries:

- Angular and Flutter must never connect directly to PostgreSQL.
- Database credentials must exist only in trusted backend environments.
- Administrative database access must be restricted.
- Production database access must be controlled and auditable.
- External integrations must not receive direct database credentials.

## 4. Database network security

PostgreSQL should operate on a private network.

Recommended controls:

- Do not expose PostgreSQL port `5432` publicly.
- Allow connections only from authorized backend services.
- Restrict administrative access to approved networks or secure access mechanisms.
- Use firewall rules and network policies.
- Separate development, staging, and production databases.
- Restrict unnecessary outbound network access.
- Review network access rules periodically.

Example PostgreSQL configuration:

```ini
listen_addresses = 'localhost'
```

This example is appropriate only when PostgreSQL and Django run on the same host.

For containerized or distributed environments, configure PostgreSQL to listen on the required private interface and restrict access through network controls and authentication.

Never use unrestricted network access as a deployment shortcut.

## 5. Database authentication

Use strong authentication for database connections.

Recommended practices:

- Use unique database credentials for each environment.
- Avoid shared credentials across applications.
- Rotate credentials according to the security policy.
- Remove credentials when access is no longer required.
- Prefer certificate-based or managed identity authentication where supported.
- Restrict database authentication methods to approved options.

PostgreSQL authentication should be configured through `pg_hba.conf` or the corresponding managed database access controls.

Example:

```text
hostssl pellora_db pellora_app 10.0.0.0/24 scram-sha-256
```

This is an illustrative rule. The network range and authentication configuration must match the actual deployment environment.

Avoid broad rules that grant access to all hosts.

## 6. Database roles and permissions

Do not use the PostgreSQL superuser account for normal application operations.

Create separate roles for different responsibilities.

| Role | Responsibility |
|---|---|
| Database administrator | Database administration |
| Application role | Runtime application access |
| Migration role | Approved schema changes |
| Read-only role | Controlled reporting and inspection |
| Backup role | Backup operations |

### 6.1 Example role creation

```sql
CREATE ROLE pellora_app
LOGIN
PASSWORD 'REPLACE_WITH_SECRET';
```

Grant database access:

```sql
GRANT CONNECT ON DATABASE pellora_db
TO pellora_app;
```

Example schema permissions:

```sql
GRANT USAGE ON SCHEMA public
TO pellora_app;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO pellora_app;
```

The exact permissions should be limited to what the application requires.

For stronger separation, use a dedicated migration role and ensure the runtime role cannot perform unnecessary schema modifications.

### 6.2 Default privileges

PostgreSQL default privileges can control access to future objects.

Example:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES TO pellora_app;
```

Default privileges apply to objects created by the relevant database role. Configure them for the actual migration owner and review sequence permissions separately.

## 7. Environment separation

Pellora should maintain separate database environments.

| Environment | Purpose |
|---|---|
| Development | Local development |
| Testing | Automated tests |
| Staging | Pre-production validation |
| Production | Live application data |

Security requirements:

- Use different credentials for each environment.
- Do not reuse production credentials locally.
- Do not connect development tools to production by default.
- Avoid copying production data into development.
- Apply appropriate network restrictions.
- Restrict production access to authorized personnel.

Production data must not be treated as ordinary development test data.

## 8. Secure Django database configuration

Database configuration should use environment variables or an approved secret-management mechanism.

Example:

```python
import os

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": os.environ["DB_HOST"],
        "PORT": os.environ.get("DB_PORT", "5432"),
        "CONN_MAX_AGE": 60,
        "CONN_HEALTH_CHECKS": True,
        "OPTIONS": {
            "sslmode": os.environ.get(
                "DB_SSLMODE",
                "require",
            ),
        },
    }
}
```

The SSL mode must match the database provider and certificate configuration.

For environments requiring certificate verification, configure certificate validation rather than relying only on encrypted transport.

Never commit actual database credentials to Git.

## 9. Encryption in transit

Database connections should use TLS when traffic crosses a network.

Requirements:

- Enable TLS on PostgreSQL connections.
- Use trusted certificates.
- Validate server identity where supported.
- Avoid plaintext database traffic over untrusted networks.
- Monitor certificate expiration.
- Restrict insecure connection methods.

For PostgreSQL clients, certificate verification can be configured using options such as `sslmode=verify-full` with the appropriate trusted certificate authority configuration.

Encryption in transit protects database credentials and query traffic against network interception.

## 10. Encryption at rest

Database storage and backups may contain sensitive information.

Where supported, enable encryption at rest for:

- Database storage volumes.
- Database snapshots.
- Automated backups.
- Export files.
- Persistent storage containing database-related data.

Encryption keys must be managed separately from encrypted data.

Access to encryption keys should be restricted and audited.

Encryption at rest does not replace database access control or application-level authorization.

## 11. SQL injection prevention

SQL injection occurs when untrusted input is incorporated into SQL statements without safe parameterization.

Pellora should primarily use Django ORM for database operations.

### 11.1 Safe ORM example

```python
Booking.objects.filter(
    provider_id=provider_id,
    status=booking_status,
)
```

Django ORM parameterizes query values.

### 11.2 Unsafe raw SQL example

```python
query = (
    "SELECT * FROM bookings_booking "
    f"WHERE status = '{booking_status}'"
)
```

This is unsafe because untrusted input is inserted directly into the SQL string.

### 11.3 Safe raw SQL example

```python
from django.db import connection

with connection.cursor() as cursor:
    cursor.execute(
        """
        SELECT id, status
        FROM bookings_booking
        WHERE status = %s
        """,
        [booking_status],
    )
```

Important rules:

- Use parameterized queries.
- Never concatenate untrusted values into SQL.
- Validate sorting and column names against allowlists.
- Review raw SQL carefully.
- Restrict dynamic SQL construction.
- Avoid unnecessary database-level privileges.

## 12. Database access authorization

Database access and application authorization are different security layers.

PostgreSQL controls which database roles can access database objects.

Django controls which authenticated users can access business resources.

For example, a provider manager should only access records belonging to the authorized provider.

Illustrative backend query:

```python
bookings = Booking.objects.filter(
    provider_id=authorized_provider.id,
)
```

The `authorized_provider` must first be resolved using authenticated user membership and permission checks.

Do not trust provider IDs supplied by clients without authorization validation.

The backend must enforce tenant and ownership boundaries for:

- Providers.
- Staff.
- Customers.
- Bookings.
- Services.
- Availability.
- Notifications.

## 13. Sensitive data protection

Pellora should classify data before deciding how it is stored and accessed.

| Data category | Security consideration |
|---|---|
| Authentication credentials | Strong password hashing and restricted access |
| Email addresses | Personal information |
| Phone numbers | Personal information |
| Customer profiles | Restricted access |
| Booking details | Business and personal information |
| Provider information | Public and private fields must be separated |
| Push tokens | Sensitive device identifiers |
| Payment references | Restricted financial metadata |
| Audit records | Controlled access and retention |

Avoid storing information that is not required by the product.

Passwords must never be stored in plaintext.

Use Django's authentication framework and approved password hashers.

If application-level encryption is required for selected fields, define key management, rotation, access, and recovery procedures before implementation.

## 14. Database migrations security

Database migrations can modify or delete large amounts of information.

Protect migration operations through:

- Reviewed migration files.
- Restricted migration permissions.
- Controlled deployment execution.
- Backup readiness for high-risk changes.
- Staging validation.
- Migration history tracking.
- Post-migration verification.

Do not allow ordinary application runtime credentials to perform arbitrary schema modifications unless explicitly required by the deployment architecture.

## 15. Backup security

Database backups must receive security protection equivalent to the original database.

Requirements:

- Encrypt backup files.
- Restrict backup access.
- Store backups separately from the primary database where appropriate.
- Protect backup credentials.
- Monitor backup completion.
- Test restoration.
- Define retention periods.
- Secure exported database files.
- Audit backup access and deletion.

A backup that cannot be restored is not a reliable recovery mechanism.

Never assume that encryption alone makes a backup secure.

## 16. Audit logging

Important database and business operations should be auditable.

Examples:

- User account changes.
- Provider ownership changes.
- Provider suspension.
- Staff membership changes.
- Booking status transitions.
- Permission changes.
- Sensitive administrative operations.
- Database role changes.
- Schema migrations.

Audit records should capture relevant information such as:

- Actor.
- Action.
- Affected resource.
- Timestamp.
- Result.
- Request or correlation identifier where appropriate.

Avoid storing passwords, authentication tokens, or unnecessary personal data in audit records.

Application-level business auditing and PostgreSQL-level administrative auditing serve different purposes and may both be necessary.

## 17. Database monitoring and suspicious activity

Monitor database behavior for unusual activity.

Potential signals include:

- Repeated failed authentication.
- Unexpected database connections.
- Unusual query volume.
- Privilege escalation.
- Unexpected schema modifications.
- Large data exports.
- Excessive connection usage.
- Unexpected changes to critical records.
- Unusual access outside normal operational patterns.

Alerts should be prioritized according to impact and confidence.

Monitoring should avoid exposing sensitive query parameters or personal information.

## 18. Production database access

Production database access should be restricted.

Recommended practices:

- Require authorization before access.
- Use individual accounts rather than shared accounts.
- Prefer read-only access for inspection.
- Use secure administrative access paths.
- Record privileged operations.
- Avoid manual changes when an application migration is appropriate.
- Revoke temporary permissions after use.
- Review access periodically.

Direct production database changes should have an approved reason, documented procedure, and validation plan.

## 19. Database security incident response

If database compromise or unauthorized access is suspected:

1. Activate the incident response process.
2. Assess the scope and severity.
3. Restrict affected access paths.
4. Preserve relevant logs and evidence.
5. Rotate compromised credentials where appropriate.
6. Investigate affected accounts and database roles.
7. Determine whether data was accessed, changed, or exported.
8. Restore trusted database state if required.
9. Validate application functionality.
10. Document findings and corrective actions.

Avoid destructive cleanup before preserving the evidence needed for investigation.

Follow the organization's security incident communication and escalation procedures.

## 20. Security testing requirements

Database security should be tested regularly.

Recommended tests include:

### Authentication and access

- Unauthorized database connections are rejected.
- Application roles cannot perform administrative operations.
- Read-only roles cannot modify records.
- Revoked credentials no longer work.
- Production access is appropriately restricted.

### Application security

- SQL injection attempts do not execute arbitrary SQL.
- Object ownership is validated.
- Cross-provider access is blocked.
- Sensitive fields are not exposed through serializers.
- Database errors do not reveal credentials or internal details.

### Infrastructure security

- TLS is configured correctly.
- Database ports are not publicly exposed.
- Backup encryption is verified.
- Privileged access is audited.
- Database software and dependencies are patched.

### Recovery

- Encrypted backups can be restored.
- Backup access permissions are correct.
- Recovery procedures are documented and tested.

## 21. Database security checklist

### Network and authentication

- [ ] PostgreSQL is not publicly exposed.
- [ ] Network access is restricted.
- [ ] Strong authentication is configured.
- [ ] TLS is enabled for network connections.
- [ ] Database credentials are unique per environment.

### Permissions

- [ ] Application does not use a superuser account.
- [ ] Database roles follow least privilege.
- [ ] Migration permissions are controlled.
- [ ] Read-only access is available where appropriate.
- [ ] Unused credentials are revoked.

### Application security

- [ ] Django ORM is used for ordinary queries.
- [ ] Raw SQL uses parameterized queries.
- [ ] Tenant and ownership checks are enforced.
- [ ] Sensitive fields are protected.
- [ ] Database errors do not expose secrets.

### Data protection

- [ ] Encryption at rest is enabled where supported.
- [ ] Backups are encrypted.
- [ ] Backup access is restricted.
- [ ] Retention policies are documented.
- [ ] Sensitive data collection is minimized.

### Monitoring and recovery

- [ ] Database access is monitored.
- [ ] Privileged operations are auditable.
- [ ] Suspicious activity alerts are configured.
- [ ] Security incident procedures are documented.
- [ ] Backup restoration is tested.
- [ ] Database patches are applied through a controlled process.

## 22. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Database Schema](database-schema.md)
- [Database Migration Strategy](migration-strategy.md)
- [Database Backup and Recovery](database-backup-and-recovery.md)
- [Database Maintenance](database-maintenance.md)
- [Backend Security](../backend/security.md)
- [Security Architecture](../security/security-architecture.md)
- [Secrets and Credentials](../security/secrets-and-credentials.md)
- [Infrastructure Security](../security/infrastructure-security.md)
- [Logging and Auditing](../security/logging-and-auditing.md)
- [Incident Response](../security/incident-response.md)

---

**Document status:** Technical standard and security implementation guidance.

**Important:** Security examples are illustrative. Final database security controls must be validated against the selected PostgreSQL version, Django configuration, deployment infrastructure, access model, and applicable privacy requirements.