# Pellora Database Security

## 1. Purpose

This document defines database security requirements for the Pellora platform.

Pellora uses PostgreSQL as its primary database. The database stores information required for customer accounts, provider businesses, services, availability, bookings, authentication, and platform operations.

Database security must protect this information against:

- Unauthorized access.
- Data leakage.
- Unauthorized modification.
- Accidental deletion.
- SQL injection.
- Privilege escalation.
- Data corruption.
- Availability failures.

The Django backend is the primary application component authorized to access the database.

---

## 2. Security Principles

Pellora database security follows these principles:

### 2.1 Least Privilege

Every database user must receive only the permissions required for its responsibilities.

### 2.2 Defense in Depth

Database security must not depend on a single control.

Use multiple layers, including:

- Network restrictions.
- Database authentication.
- Role-based permissions.
- Application authorization.
- Encryption.
- Auditing.
- Backups.
- Monitoring.

### 2.3 Secure Defaults

Database configuration must prioritize security.

Production databases must not be publicly accessible without an explicitly approved and protected access architecture.

### 2.4 Data Integrity

Important business rules must be enforced through appropriate database constraints and transactions.

### 2.5 Environment Isolation

Development, testing, staging, and production databases should be isolated.

---

## 3. Database Architecture

Pellora uses PostgreSQL as its primary relational database.

```mermaid
flowchart TB
    A["Angular Frontend"] --> B["Django REST API"]
    C["Flutter Application"] --> B
    B --> D["Database Connection Layer"]
    D --> E["PostgreSQL"]
    E --> F["Encrypted Backups"]
    E --> G["Monitoring and Audit Records"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Angular | Communicates with backend APIs |
| Flutter | Communicates with backend APIs |
| Django | Validates requests and enforces business rules |
| PostgreSQL | Stores persistent application data |
| Backup system | Protects against data loss |
| Monitoring | Detects database failures and suspicious activity |

Frontend and mobile clients must never connect directly to PostgreSQL.

---

## 4. Database Network Security

Database network access must be restricted.

### Requirements

- Do not expose PostgreSQL directly to the public internet.
- Allow access only from approved application services and administrative networks.
- Use private networking where supported.
- Restrict inbound firewall rules.
- Avoid unrestricted database ports.
- Use encrypted database connections where supported and required.

### Development Environment

For local development, PostgreSQL may be exposed through a local Docker port.

Example:

```yaml
services:
  db:
    image: postgres:16
    ports:
      - "127.0.0.1:5432:5432"
```

Binding to localhost prevents the port from being exposed on all network interfaces.

Production networking must follow the selected hosting architecture.

---

## 5. Database Authentication

PostgreSQL must require authentication for application and administrative connections.

### Requirements

- Use strong database passwords or an approved alternative authentication mechanism.
- Never use default credentials in production.
- Do not share administrative credentials with application services.
- Rotate credentials when required.
- Restrict authentication to approved users and networks.
- Protect authentication configuration.

### Password Storage

Database passwords must be stored in approved secret management systems.

They must never be committed to Git or included in application source code.

---

## 6. Database Roles and Permissions

Use separate PostgreSQL roles for different responsibilities.

Suggested roles:

| Role | Responsibility |
|---|---|
| `pellora_app` | Normal application operations |
| `pellora_migrator` | Schema migrations |
| `pellora_readonly` | Approved read-only reporting |
| `pellora_backup` | Backup operations |
| `pellora_admin` | Restricted database administration |

These are suggested role names. Actual roles should be created according to the deployment architecture.

### 6.1 Application Role

The application role should have only the permissions needed to:

- Read application data.
- Insert records.
- Update records.
- Delete records where required by application workflows.
- Execute approved database operations.

It should not have unnecessary administrative privileges.

### 6.2 Migration Role

Schema changes should use a controlled migration process.

The migration role may require additional permissions to:

- Create tables.
- Modify columns.
- Create indexes.
- Add constraints.
- Apply schema migrations.

Do not use a PostgreSQL superuser for routine application migrations.

### 6.3 Read-Only Role

Reporting and support tools should use read-only access wherever possible.

### 6.4 Administrative Role

Administrative database access should be limited to authorized personnel.

Administrative credentials should not be shared with application containers.

---

## 7. Database Permissions Example

Illustrative PostgreSQL role configuration:

```sql
CREATE ROLE pellora_app
WITH LOGIN PASSWORD 'replace-with-secure-secret';

GRANT CONNECT ON DATABASE pellora
TO pellora_app;

GRANT USAGE ON SCHEMA public
TO pellora_app;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO pellora_app;

GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public
TO pellora_app;
```

Default privileges should also be configured for newly created objects where required.

The example is a starting point, not a complete production permission model.

Avoid granting permissions that the application does not need.

---

## 8. SQL Injection Prevention

SQL injection occurs when untrusted input is interpreted as part of a SQL statement.

Pellora must use parameterized database operations.

### 8.1 Django ORM

Prefer Django ORM queries.

```python
bookings = Booking.objects.filter(
    customer=request.user
)
```

The ORM handles query parameterization for normal query operations.

### 8.2 Raw SQL

When raw SQL is necessary, use parameterized queries.

```python
from django.db import connection

with connection.cursor() as cursor:
    cursor.execute(
        """
        SELECT id, status
        FROM bookings
        WHERE customer_id = %s
        """,
        [customer_id],
    )
```

Never construct SQL by directly concatenating untrusted input.

### 8.3 Dynamic Identifiers

Database identifiers such as table and column names cannot generally be passed as ordinary query parameters.

Avoid accepting arbitrary identifiers from users.

Use strict allowlists when dynamic identifiers are required.

---

## 9. Database Constraints and Integrity

Database constraints protect data integrity even when application-level validation fails.

Pellora should use appropriate:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Not-null constraints.
- Exclusion constraints.

### 9.1 Booking Integrity

Booking records must reference valid customers, providers, services, and other required entities.

### 9.2 Booking Conflict Prevention

Pellora must prevent overlapping active bookings for the same staff member.

PostgreSQL can enforce this using an exclusion constraint with the `btree_gist` extension.

Illustrative SQL:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING gist (
    staff_id WITH =,
    booking_period WITH &&
)
WHERE (
    status IN ('requested', 'confirmed')
);
```

The actual implementation must match Pellora's database schema and booking-time representation.

The constraint must be designed carefully for:

- Nullable staff assignments.
- Booking duration.
- Time zones.
- Status transitions.
- Rescheduling.
- Concurrent booking requests.

Application validation should provide helpful error messages, while the database constraint provides the final integrity guarantee.

### 9.3 Transactions

Operations that modify related records should use database transactions.

For example, booking creation may require:

1. Validating the requested service.
2. Checking availability.
3. Creating the booking.
4. Recording related information.

Use transactions to prevent partially completed operations.

---

## 10. Database Connection Security

Database connections must be configured securely.

### Requirements

- Use protected connection credentials.
- Use TLS for remote database connections where supported.
- Configure connection timeouts.
- Avoid unnecessary persistent connections.
- Monitor connection usage.
- Avoid exposing connection strings in logs.

### Django Configuration

Illustrative configuration:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": os.environ["DB_HOST"],
        "PORT": os.environ.get("DB_PORT", "5432"),
        "CONN_MAX_AGE": 60,
        "OPTIONS": {
            "sslmode": "require",
        },
    }
}
```

Use the appropriate TLS mode for the selected database environment.

For stronger server identity verification, configure certificate validation where supported.

---

## 11. Sensitive Data Protection

Pellora stores personal and business information.

Sensitive information must be protected through appropriate controls.

Examples include:

- Customer contact details.
- Customer home addresses.
- Provider business information.
- Staff information.
- Authentication-related records.
- Private uploaded document references.

### Requirements

- Restrict database access.
- Avoid unnecessary sensitive fields.
- Apply encryption where appropriate.
- Limit API exposure.
- Protect backups.
- Avoid logging sensitive values.

Password hashes must use Django's supported password hashing mechanisms.

Never store plaintext passwords.

---

## 12. Database Encryption

### 12.1 Encryption at Rest

Production database storage should use encryption at rest where supported by the hosting infrastructure.

### 12.2 Encryption in Transit

Remote database connections should use TLS.

### 12.3 Application-Level Encryption

Consider application-level encryption for selected highly sensitive fields where infrastructure-level encryption is insufficient for the threat model.

Encryption keys must be stored separately from encrypted data.

Use established cryptographic libraries and documented key-management procedures.

---

## 13. Database Migration Security

Django migrations modify the database schema.

Migrations must be reviewed before production execution.

### Requirements

- Review generated migration files.
- Avoid destructive changes without an approved plan.
- Test migrations in a non-production environment.
- Back up data when necessary.
- Use backward-compatible changes where practical.
- Restrict migration permissions.
- Record migration execution.
- Monitor migration results.

### Expand-and-Contract Strategy

For risky schema changes:

1. Add the new schema structure.
2. Deploy code compatible with old and new structures.
3. Migrate existing data.
4. Verify application behavior.
5. Remove obsolete structures in a later release.

Do not assume rolling back application code automatically reverses database migrations safely.

---

## 14. Database Backup Security

Database backups contain copies of application data and must be treated as sensitive.

### Requirements

- Encrypt backups.
- Restrict backup access.
- Store backups separately from the primary database.
- Define retention periods.
- Monitor backup jobs.
- Test restoration.
- Protect backup credentials.
- Record backup operations.

### Backup Protection

Backup files must not be committed to application repositories.

Do not distribute production database dumps through unsecured communication channels.

See the DevOps backup and recovery documentation for operational procedures.

---

## 15. Database Auditing

Database and application operations should provide sufficient accountability.

Pellora should record important security-sensitive events.

Examples:

- Administrative account changes.
- Permission changes.
- Provider ownership changes.
- Sensitive booking modifications.
- Data export operations.
- Database configuration changes.

### Audit Requirements

- Record actor identity where available.
- Record operation type.
- Record timestamp.
- Record relevant object identifiers.
- Protect audit records against unauthorized modification.
- Restrict access to audit information.
- Avoid storing unnecessary sensitive values.

Application-level audit logging should be the primary mechanism for tracking business operations.

Database-level auditing may be added where required by the threat model or operational environment.

---

## 16. Database Logging

Database logs can help identify operational failures and suspicious activity.

However, logs must not expose sensitive information unnecessarily.

### Avoid Logging

- Passwords.
- Authentication tokens.
- Full connection strings.
- Sensitive customer addresses.
- Unnecessary personal information.
- Private application secrets.

### Recommended Monitoring

Monitor:

- Failed authentication attempts.
- Unexpected connection patterns.
- Long-running queries.
- Deadlocks.
- Connection exhaustion.
- Database availability.
- Storage capacity.
- Replication health, if applicable.

---

## 17. Database Access in Development and Testing

Non-production environments must also follow security practices.

### Requirements

- Use separate databases.
- Use test-specific credentials.
- Avoid production secrets.
- Use synthetic test data where possible.
- Restrict local database access.
- Avoid exposing database ports unnecessarily.
- Reset test data safely.

Automated tests should not connect to the production database.

---

## 18. Database Access from Support and Reporting Tools

Support and reporting tools may require access to application data.

Use controlled access mechanisms.

Preferred approaches include:

- Authorized backend APIs.
- Restricted read-only database roles.
- Approved reporting interfaces.
- Audited administrative tools.

Do not give support personnel unrestricted database access by default.

Direct database modifications should be exceptional, authorized, and documented.

---

## 19. Database Security Monitoring

Database monitoring should identify security and operational problems.

Important indicators include:

| Indicator | Purpose |
|---|---|
| Failed logins | Detect authentication problems |
| Unexpected connections | Identify unusual access |
| Privilege changes | Detect permission modifications |
| Query failures | Identify application or database issues |
| Long-running queries | Detect performance problems |
| Storage usage | Prevent capacity exhaustion |
| Backup failures | Detect recovery risks |
| Replication lag | Monitor replicated environments |

Monitoring thresholds should be established according to actual workload and infrastructure capacity.

---

## 20. Database Security Testing

Security testing should verify both application and database controls.

### Authentication

- Unauthorized users cannot connect.
- Invalid credentials are rejected.
- Database access is limited to approved networks.

### Authorization

- Application users cannot access database administration.
- Read-only users cannot modify data.
- Application roles do not have unnecessary privileges.

### Query Security

- SQL injection attempts are handled safely.
- Raw SQL uses parameters.
- User-controlled sorting and filtering are validated.

### Integrity

- Foreign-key constraints work correctly.
- Unique constraints prevent duplicate records.
- Booking overlap constraints prevent conflicts.
- Transactions protect related operations.

### Recovery

- Backups can be restored.
- Restored databases pass integrity checks.
- Recovery procedures are documented.

---

## 21. Database Incident Response

If database compromise or unauthorized access is suspected:

1. Notify the responsible security or operations personnel.
2. Assess the scope of the incident.
3. Restrict suspicious access.
4. Preserve database and infrastructure logs.
5. Rotate affected credentials.
6. Investigate unauthorized modifications.
7. Verify data integrity.
8. Restore from trusted backups if required.
9. Assess personal-data exposure.
10. Follow the incident response and notification procedures.
11. Document the incident and corrective actions.

Do not destroy relevant evidence during incident containment.

---

## 22. Database Security Checklist

### Infrastructure

- [ ] Production database is not publicly exposed.
- [ ] Network access is restricted.
- [ ] Remote connections use TLS.
- [ ] Database storage is protected.

### Authentication and Authorization

- [ ] Strong database authentication is enabled.
- [ ] Application and administrative roles are separated.
- [ ] Application permissions follow least privilege.
- [ ] Read-only roles are used where appropriate.
- [ ] Credentials are stored securely.

### Application Security

- [ ] Django ORM is preferred.
- [ ] Raw SQL uses parameterized queries.
- [ ] Input validation is implemented.
- [ ] Ownership checks are enforced.
- [ ] Database constraints protect important business rules.
- [ ] Critical operations use transactions.

### Operations

- [ ] Migrations are reviewed.
- [ ] Backups are encrypted.
- [ ] Restore procedures are tested.
- [ ] Database monitoring is configured.
- [ ] Sensitive data is excluded from unnecessary logs.
- [ ] Database access is audited appropriately.

### Testing

- [ ] SQL injection tests are performed.
- [ ] Permission tests are performed.
- [ ] Booking conflict prevention is tested.
- [ ] Backup restoration is tested.
- [ ] Production credentials are not used in automated tests.

---

## 23. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Logging and Auditing](logging-and-auditing.md)
- [Vulnerability Management](vulnerability-management.md)
- [Security Testing](security-testing.md)
- [Backend Database Configuration](../backend/database-configuration.md)
- [Backend Models and Relationships](../backend/models-and-relationships.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Backend Backup and Recovery](../backend/backup-and-recovery.md)
- [DevOps Database Operations](../devops/database-operations.md)

---

## 24. Maintenance

Review this document whenever:

- Database architecture changes.
- New data categories are introduced.
- Database roles or permissions change.
- New integrations require database access.
- Migration procedures change.
- A database security incident occurs.
- Hosting infrastructure changes.

Database security is an ongoing responsibility shared by backend development, infrastructure operations, and security management.