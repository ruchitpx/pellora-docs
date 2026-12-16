# Database Backup and Recovery

## 1. Purpose

This document defines the backup and recovery strategy for Pellora's PostgreSQL database.

The database contains critical business information, including:

- User accounts and profiles.
- Provider and staff information.
- Services and pricing.
- Customer bookings.
- Availability schedules.
- Notifications.
- Payment references, if introduced.
- Audit records.

Database backups protect Pellora against:

- Accidental data deletion.
- Database corruption.
- Failed migrations.
- Application defects that modify incorrect records.
- Infrastructure failures.
- Security incidents.
- Database server failures.
- Regional infrastructure outages.

The objective is to maintain recoverable database copies and establish a predictable restoration process.

## 2. Backup principles

Follow these principles:

1. Back up production data regularly.
2. Store backups separately from the primary database.
3. Encrypt backup files and storage.
4. Restrict backup access.
5. Define retention periods.
6. Monitor backup execution.
7. Test restoration regularly.
8. Document recovery procedures.
9. Protect backup credentials.
10. Verify backup integrity before relying on a backup.

A successful backup job does not guarantee successful recovery. Restoration testing is mandatory.

## 3. Backup architecture

Pellora's database backup architecture follows this general flow:

```mermaid
flowchart TD
    A["Production PostgreSQL"] --> B["Backup Process"]
    B --> C["Encrypted Database Backup"]
    C --> D["Separate Backup Storage"]
    B --> E["Backup Metadata and Logs"]
    D --> F["Retention and Lifecycle Management"]
    D --> G["Restore Process"]
    G --> H["Recovery PostgreSQL"]
    H --> I["Data Validation"]
    I --> J["Application Verification"]
```

The backup storage location should be independent of the primary database infrastructure where practical.

A failure affecting the primary database should not automatically destroy all available backups.

## 4. Backup types

Pellora may use several PostgreSQL backup approaches.

### 4.1 Logical backups

Logical backups export database objects and data into a portable representation.

PostgreSQL provides `pg_dump` and `pg_dumpall`.

Example:

```bash
pg_dump \
  -h "$DB_HOST" \
  -U "$DB_USER" \
  -d "$DB_NAME" \
  -F c \
  -f pellora_backup.dump
```

The custom archive format supports selective restoration using `pg_restore`.

Logical backups are useful for:

- Database migrations.
- Selective data recovery.
- Database cloning.
- Development and staging environments.
- Portable backup archives.

For larger databases, consider the time and resource cost of logical backups.

### 4.2 Physical backups

Physical backups copy PostgreSQL database files using PostgreSQL-supported backup mechanisms.

They are useful for:

- Full database recovery.
- Large production databases.
- Point-in-time recovery.
- Recovery of an entire PostgreSQL cluster.

Physical backup procedures must account for PostgreSQL version compatibility and the complete database cluster configuration.

### 4.3 Write-ahead log archiving

PostgreSQL uses write-ahead logging (WAL) to record database changes.

Archiving WAL files alongside a suitable base backup can support point-in-time recovery.

This can allow restoration to a specific recovery point rather than only to the time of the latest full backup.

PITR requires a correctly configured and tested backup and WAL retention process.

## 5. Backup strategy

A production backup strategy should combine appropriate backup methods.

| Backup type | Purpose | Frequency |
|---|---|---|
| Logical backup | Portable database export | Scheduled |
| Physical base backup | Full database recovery | According to recovery requirements |
| WAL archiving | Point-in-time recovery | Continuous or near-continuous |
| Pre-migration backup | Protection before high-risk changes | Before qualifying migrations |
| Manual backup | Controlled operational recovery | When required |

Exact backup frequency depends on:

- Database size.
- Booking activity.
- Acceptable data loss.
- Recovery objectives.
- Storage capacity.
- Infrastructure capabilities.

The production backup schedule must be finalized before launch.

## 6. Backup retention policy

Backup retention defines how long database backups remain available.

An illustrative policy:

| Backup category | Example retention |
|---|---|
| Daily backups | 14 days |
| Weekly backups | 8 weeks |
| Monthly backups | 12 months |
| Pre-migration backups | Until the migration is validated and retention requirements are met |
| WAL archives | According to PITR recovery window |

These values are starting points, not finalized production commitments.

Retention should consider:

- Recovery requirements.
- Storage costs.
- Legal and privacy obligations.
- Data deletion requirements.
- Security policies.
- Backup consistency.

Expired backups should be deleted through controlled lifecycle policies.

## 7. Backup storage security

Backup files may contain the same sensitive information as the production database.

Apply appropriate security controls.

### 7.1 Encryption

Encrypt backups before or during storage.

Encryption should cover:

- Database dump files.
- Physical backup files.
- WAL archives.
- Backup snapshots.
- Temporary backup artifacts.

Use approved encryption mechanisms and protect encryption keys separately.

### 7.2 Access control

Restrict backup access to authorized roles.

Recommended controls:

- Dedicated backup credentials.
- Least-privilege storage permissions.
- Restricted download access.
- Auditing of backup access.
- Controlled deletion permissions.
- Separate administrative access.

### 7.3 Storage separation

Prefer backup storage that is independent of the primary database infrastructure.

Where supported, consider immutable or protected backup storage to reduce the impact of ransomware and accidental deletion.

### 7.4 Credential protection

Never store backup passwords or storage credentials in source code.

Use environment-specific secret management.

## 8. Logical backup procedure

The following example creates a PostgreSQL custom-format backup.

```bash
#!/usr/bin/env bash

set -euo pipefail

BACKUP_FILE="pellora_$(date -u +%Y%m%d_%H%M%S).dump"

pg_dump \
  -h "$DB_HOST" \
  -U "$DB_USER" \
  -d "$DB_NAME" \
  -F c \
  -f "$BACKUP_FILE"

pg_restore --list "$BACKUP_FILE" > /dev/null

echo "Backup created: $BACKUP_FILE"
```

This is an illustrative procedure.

Production scripts should additionally:

- Validate environment configuration.
- Protect temporary files.
- Upload the backup to approved storage.
- Record backup metadata.
- Apply encryption.
- Verify upload completion.
- Report failures.
- Enforce retention.
- Avoid exposing credentials in process logs.

The `pg_restore --list` command checks archive readability and metadata. It does not prove that the backup can be fully restored.

## 9. Database backup before migrations

High-risk database migrations should have an appropriate recovery plan.

Examples include:

- Removing columns.
- Changing critical field types.
- Rebuilding large tables.
- Changing booking relationships.
- Performing large data transformations.
- Introducing important integrity constraints.

Before such operations:

1. Review the migration.
2. Identify affected data.
3. Confirm backup availability.
4. Verify backup integrity.
5. Document rollback limitations.
6. Define post-migration validation.
7. Obtain required deployment approval.

A backup does not replace backward-compatible migration design.

## 10. Restoring a logical backup

PostgreSQL custom-format backups can be restored using `pg_restore`.

Example:

```bash
createdb \
  -h "$RECOVERY_DB_HOST" \
  -U "$RECOVERY_DB_USER" \
  pellora_recovery
```

Restore:

```bash
pg_restore \
  -h "$RECOVERY_DB_HOST" \
  -U "$RECOVERY_DB_USER" \
  -d pellora_recovery \
  --no-owner \
  pellora_backup.dump
```

The `--no-owner` option is useful when restoring into an environment with different database roles.

Additional considerations:

- Use a compatible PostgreSQL version.
- Ensure required extensions are available.
- Prepare the required database roles.
- Validate schema and data.
- Review ownership and permissions.
- Keep the original production database unchanged during recovery testing.

Do not restore an old backup over the live production database without an approved recovery plan.

## 11. Point-in-time recovery

Point-in-time recovery allows PostgreSQL to recover to a selected timestamp using a base backup and the required WAL archive sequence.

It can be useful when:

- Records were accidentally deleted.
- A defective application operation modified data.
- A migration caused unexpected changes.
- Database corruption occurred.

A typical PITR process:

1. Select a valid base backup.
2. Retrieve the required WAL archives.
3. Prepare an isolated recovery environment.
4. Configure the PostgreSQL recovery target.
5. Start PostgreSQL recovery.
6. Wait for the selected recovery point.
7. Validate database consistency.
8. Verify important business records.
9. Approve the recovered database for use.

The recovery target must be selected carefully.

For example, restoring to a time immediately before an accidental deletion may be preferable to restoring to the latest available backup.

PITR procedures depend on the PostgreSQL version and backup architecture.

## 12. Recovery objectives

Pellora should define two recovery objectives.

### 12.1 Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

An RPO of 15 minutes means the recovery process should aim to lose no more than 15 minutes of committed data.

### 12.2 Recovery Time Objective (RTO)

RTO defines the target time within which the service should be restored.

For example:

An RTO of 4 hours means the recovery process should aim to restore the service within four hours.

Illustrative planning targets:

| Metric | Example target |
|---|---|
| RPO | 15 minutes |
| RTO | 4 hours |

These are proposed planning values, not guaranteed capabilities.

Actual objectives must be validated through infrastructure design, backup frequency, restoration testing, and operational readiness.

## 13. Recovery scenarios

### 13.1 Accidental record deletion

Procedure:

1. Identify the affected records.
2. Determine when the deletion occurred.
3. Check audit records and application logs.
4. Restore an appropriate backup to an isolated database.
5. Recover the required records.
6. Validate relationships and constraints.
7. Apply an approved repair process.
8. Verify the production application.

Avoid replacing the entire production database when only a small number of records need recovery.

### 13.2 Failed migration

Procedure:

1. Stop further deployment activity.
2. Determine whether the migration completed.
3. Review migration state and database logs.
4. Identify affected tables and records.
5. Determine whether a forward fix or restoration is safer.
6. Execute the approved recovery procedure.
7. Verify schema and data consistency.
8. Resume deployment only after validation.

Do not assume that reversing a Django migration restores deleted data.

### 13.3 Database corruption

Procedure:

1. Isolate the affected database if necessary.
2. Preserve logs and diagnostic information.
3. Determine the scope of corruption.
4. Select a valid backup.
5. Restore into a recovery environment.
6. Validate the restored database.
7. Switch application traffic after approval.
8. Monitor database and application health.

### 13.4 Infrastructure failure

Procedure:

1. Confirm the database infrastructure failure.
2. Determine whether the primary database can be recovered.
3. Identify the latest valid backup.
4. Prepare replacement infrastructure.
5. Restore the database.
6. Verify database extensions and permissions.
7. Configure backend connectivity.
8. Run application health checks.
9. Restore normal service.

## 14. Backup restoration testing

Restoration tests should be performed regularly.

A successful test should verify:

- Backup archive integrity.
- PostgreSQL compatibility.
- Required extensions.
- Database schema.
- Record counts.
- Important relationships.
- Database constraints.
- Application connectivity.
- Critical booking workflows.

Example validation queries:

```sql
SELECT COUNT(*) FROM auth_user;

SELECT COUNT(*) FROM bookings_booking;

SELECT COUNT(*) FROM providers_provider;
```

These table names are illustrative and must match the actual Django schema.

Additional validation should include:

- Booking status distributions.
- Foreign-key consistency.
- Provider and staff relationships.
- Availability records.
- Recent audit events.

Restoration testing should occur in an isolated environment.

## 15. Data consistency after recovery

Database restoration is not complete until business data is validated.

For Pellora, validate:

### Users and providers

- User accounts are present.
- Provider ownership relationships are correct.
- Staff memberships remain valid.
- Account statuses are consistent.

### Bookings

- Booking records are present.
- Customer relationships are valid.
- Provider and staff relationships are valid.
- Booking statuses are valid.
- Appointment timestamps remain correct.
- Active booking overlap constraints are intact.

### Availability

- Recurring schedules are present.
- Schedule exceptions are present.
- Time-off records are present.
- Provider closures are present where implemented.

### Notifications

- Notification records are consistent.
- Pending notification tasks are reviewed.
- Duplicate delivery risks are considered.

### Payments

If payments are introduced, compare restored payment records with the payment provider's authoritative transaction history.

Do not assume that restoring the database reverses transactions performed by external services.

## 16. External integration considerations

Pellora integrates with or plans to integrate with external services.

Database recovery does not automatically restore external system state.

Consider the following:

| Integration | Recovery consideration |
|---|---|
| Email | Avoid unintentionally resending historical messages |
| Firebase Cloud Messaging | Device tokens may need reconciliation |
| WhatsApp click-to-chat | User-initiated conversations remain external |
| File storage | Restore metadata and reconcile stored objects |
| Maps | Revalidate cached geographic information if required |
| Payment gateway | Reconcile payment and refund records with the provider |

Background jobs should be reviewed after recovery to avoid duplicate processing.

Use idempotency keys and durable operation records where appropriate.

## 17. Backup monitoring and alerting

Monitor backup operations continuously.

Recommended metrics:

- Last successful backup timestamp.
- Backup duration.
- Backup file size.
- Backup storage usage.
- Backup upload status.
- WAL archive status.
- Backup verification result.
- Backup retention status.
- Restoration test result.

Alert on:

- Failed backups.
- Missing scheduled backups.
- WAL archival failures.
- Unexpected backup size changes.
- Storage capacity problems.
- Encryption failures.
- Backup upload failures.
- Retention policy failures.

Backup monitoring should be independent enough to detect failures even when the primary database is unavailable.

## 18. Recovery access and responsibilities

Define who can perform recovery operations.

Potential responsibilities:

| Responsibility | Role |
|---|---|
| Approve production recovery | Authorized technical owner |
| Execute database restoration | Database administrator or authorized operator |
| Validate business records | Backend engineering team |
| Verify application behavior | Engineering and QA |
| Coordinate incident response | Incident owner |
| Approve service restoration | Authorized release or operations owner |

Production recovery credentials should be protected and accessible only to authorized personnel.

## 19. Disaster recovery documentation

Maintain a recovery runbook containing:

- Database architecture.
- PostgreSQL version.
- Backup locations.
- Backup schedule.
- Retention configuration.
- Encryption key recovery procedure.
- Database connection details through approved secret management.
- Required PostgreSQL extensions.
- Restore commands.
- WAL recovery instructions.
- Application configuration requirements.
- Validation queries.
- Escalation contacts.
- Recovery approval procedure.

Do not place passwords, private keys, or secret values directly in the runbook.

## 20. Database backup checklist

### Backup configuration

- [ ] Production database backup schedule is configured.
- [ ] Backup type matches recovery requirements.
- [ ] Backup storage is separate from primary infrastructure.
- [ ] Backups are encrypted.
- [ ] Backup credentials are protected.
- [ ] Retention policy is defined.

### Backup execution

- [ ] Scheduled backups complete successfully.
- [ ] Backup integrity checks run.
- [ ] WAL archiving works where PITR is required.
- [ ] Backup failures generate alerts.
- [ ] Storage capacity is monitored.

### Recovery readiness

- [ ] Restoration procedures are documented.
- [ ] Restoration tests are performed.
- [ ] PostgreSQL compatibility is verified.
- [ ] Required extensions are available.
- [ ] Data validation procedures exist.
- [ ] RPO and RTO targets are documented.

### Production recovery

- [ ] Recovery authorization is defined.
- [ ] Recovery credentials are protected.
- [ ] External integrations are considered.
- [ ] Background task duplication risks are reviewed.
- [ ] Application health checks are completed.
- [ ] Recovery activities are documented.

## 21. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Schema](database-schema.md)
- [Database Migration Strategy](migration-strategy.md)
- [Database Security](database-security.md)
- [Database Maintenance](database-maintenance.md)
- [Backup and Recovery](../backend/backup-and-recovery.md)
- [Database Operations](../devops/database-operations.md)
- [Disaster Recovery](../devops/disaster-recovery.md)
- [Monitoring Architecture](../monitoring/monitoring-architecture.md)
- [Incident Response](../security/incident-response.md)

---

**Document status:** Technical standard and operational recovery guidance.

**Important:** Backup schedules, retention periods, RPO, and RTO values are proposed examples. Final production policies must be based on the selected infrastructure, database size, business requirements, recovery testing, and applicable data-retention obligations.