# Backup and Recovery

## 1. Purpose

This document defines the backup, restoration, and data recovery strategy for Pellora.

Backups protect Pellora against:

- Accidental data deletion.
- Database corruption.
- Application failures.
- Infrastructure failures.
- Deployment mistakes.
- Security incidents.
- Human errors.
- Storage failures.
- Unexpected service interruptions.

The objective is to ensure that critical application data can be recovered within acceptable timeframes while minimizing data loss and service disruption.

This document covers:

- Backup architecture.
- Database backups.
- Media and file backups.
- Configuration backups.
- Backup scheduling.
- Backup retention.
- Backup security.
- Restoration procedures.
- Disaster recovery.
- Recovery objectives.
- Backup verification.
- Operational checklists.

---

## 2. Backup Strategy Overview

Pellora uses PostgreSQL as its primary relational database.

Other important application data may exist in:

- Uploaded media files.
- Provider profile images.
- Service images.
- Documents.
- Application configuration.
- Deployment configuration.
- Infrastructure definitions.

Backups must cover all data required to restore the platform.

### 2.1 Backup Categories

| Category | Examples | Priority |
|---|---|---|
| Database | PostgreSQL records | Critical |
| Media files | Images and documents | High |
| Configuration | Deployment configuration | High |
| Infrastructure | Infrastructure definitions | High |
| Application source | Git repositories | High |
| Secrets | Securely managed credentials | Critical |

Secrets should be protected through a secure secrets-management process rather than ordinary application backups.

### 2.2 Backup Architecture

```mermaid
flowchart TB
    APP["Pellora Application"]
    DB[("PostgreSQL")]
    MEDIA["Media Storage"]
    CONFIG["Deployment Configuration"]

    BACKUP["Backup Process"]

    subgraph STORAGE["Protected Backup Storage"]
        DB_BACKUP["Database Backups"]
        MEDIA_BACKUP["Media Backups"]
        CONFIG_BACKUP["Configuration Backups"]
    end

    RESTORE["Recovery Process"]

    APP --> DB
    APP --> MEDIA

    DB --> BACKUP
    MEDIA --> BACKUP
    CONFIG --> BACKUP

    BACKUP --> DB_BACKUP
    BACKUP --> MEDIA_BACKUP
    BACKUP --> CONFIG_BACKUP

    DB_BACKUP --> RESTORE
    MEDIA_BACKUP --> RESTORE
    CONFIG_BACKUP --> RESTORE
```

Backup storage should be independent of the primary application infrastructure wherever practical.

---

## 3. Recovery Objectives

Pellora should define recovery objectives according to business requirements.

Two important concepts are:

### 3.1 Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

An RPO of one hour means the recovery process should aim to restore data to a point no more than one hour before the incident.

### 3.2 Recovery Time Objective (RTO)

RTO defines the maximum acceptable time required to restore service after an incident.

For example:

An RTO of four hours means the platform should aim to become operational within four hours.

### 3.3 Initial Target Matrix

The following values are proposed planning targets, not guaranteed infrastructure capabilities.

| Component | Proposed RPO | Proposed RTO |
|---|---:|---:|
| Production database | 1 hour | 4 hours |
| Media storage | 24 hours | 8 hours |
| Application source | Based on Git backup policy | 4 hours |
| Deployment configuration | 24 hours | 4 hours |
| Monitoring configuration | 24 hours | 8 hours |

Actual objectives must be approved based on:

- Business impact.
- Hosting capabilities.
- Backup frequency.
- Recovery infrastructure.
- Storage cost.
- Operational capacity.

---

## 4. Database Backup Strategy

PostgreSQL contains Pellora's primary business data.

Database backups must be automated and regularly verified.

### 4.1 Backup Types

Possible backup approaches include:

| Backup Type | Description |
|---|---|
| Logical backup | Exports database objects and data |
| Physical backup | Copies PostgreSQL database files |
| Full backup | Captures a complete backup |
| Incremental backup | Captures changes since an earlier backup |
| Continuous archiving | Preserves transaction logs for point-in-time recovery |
| Managed snapshot | Uses hosting-provider database snapshots |

The selected strategy depends on the PostgreSQL hosting model.

### 4.2 Logical Backups

PostgreSQL provides `pg_dump` for logical backups.

Example:

```bash
pg_dump \
  -h localhost \
  -U pellora \
  -d pellora \
  -F c \
  -f pellora_backup.dump
```

The custom format is useful because it supports selective restoration through `pg_restore`.

### 4.3 Backup Verification

After generating a backup, verify that the file exists and is readable.

Example:

```bash
pg_restore --list pellora_backup.dump
```

This checks the backup archive structure but does not prove that a complete restoration will succeed.

A restoration test is also required.

### 4.4 Physical Backups

Physical backups copy PostgreSQL data files and associated recovery information.

They are useful for larger databases and point-in-time recovery strategies.

Use PostgreSQL-supported backup mechanisms rather than copying a running database directory without a consistent backup procedure.

---

## 5. Backup Scheduling

Production backups should run automatically.

### 5.1 Example Backup Schedule

An initial scheduling proposal:

| Backup Type | Frequency |
|---|---|
| Database logical backup | Daily |
| Database snapshots | According to hosting capability |
| Continuous WAL archiving | If point-in-time recovery is required |
| Media backup | Daily or based on change frequency |
| Configuration backup | After significant changes |
| Recovery verification | Monthly |

The actual frequency should be aligned with the approved RPO.

A daily backup alone cannot satisfy a one-hour RPO.

### 5.2 Scheduling Rules

- Automate production backup jobs.
- Run backups outside peak activity where appropriate.
- Monitor backup completion.
- Record backup timestamps.
- Alert on failures.
- Avoid overlapping backup jobs.
- Ensure sufficient backup storage.

### 5.3 Backup Job Status

Every automated backup process should report:

- Backup identifier.
- Backup type.
- Start time.
- Completion time.
- Backup size.
- Success or failure.
- Storage destination.

Never include passwords or secret values in backup logs.

---

## 6. Backup Retention Policy

Backups should be retained according to operational and business requirements.

### 6.1 Example Retention Policy

| Backup Type | Example Retention |
|---|---|
| Daily backups | 7 days |
| Weekly backups | 4 weeks |
| Monthly backups | 12 months |
| Long-term archives | According to policy |

These values are initial examples and must be reviewed against applicable legal requirements, storage costs, and recovery objectives.

### 6.2 Retention Rules

- Keep backups for the approved retention period.
- Remove expired backups securely.
- Protect retained backups from unauthorized deletion.
- Preserve required recovery points.
- Review retention policies periodically.

### 6.3 Backup Lifecycle

```mermaid
flowchart LR
    CREATE["Create Backup"]
    VERIFY["Verify Backup"]
    STORE["Store Securely"]
    RETAIN["Retention Period"]
    EXPIRE["Expiration"]
    DELETE["Secure Deletion"]

    CREATE --> VERIFY
    VERIFY --> STORE
    STORE --> RETAIN
    RETAIN --> EXPIRE
    EXPIRE --> DELETE
```

---

## 7. Backup Storage

Backup storage should be separate from the primary database infrastructure.

### 7.1 Storage Requirements

Backup storage should provide:

- Appropriate capacity.
- Access restrictions.
- Encryption support.
- Retention controls.
- Monitoring.
- Recovery access.
- Protection against accidental deletion.

### 7.2 Storage Separation

Avoid storing the only production backup:

- On the production database server.
- In the same storage volume as the database.
- In a developer's local machine.
- In an unrestricted shared directory.

### 7.3 Geographic Separation

Where supported and justified, maintain backups in a separate failure domain or geographic region.

This helps protect against larger infrastructure incidents.

The location must comply with applicable data residency and privacy requirements.

---

## 8. Media and File Backups

Pellora may store uploaded files such as:

- Provider profile images.
- Service images.
- Customer-uploaded images, if supported.
- Business documents.
- Other application media.

Media files must be backed up independently of the PostgreSQL database when stored outside it.

### 8.1 Media Backup Requirements

- Identify the actual media storage location.
- Back up uploaded files.
- Preserve file relationships and identifiers.
- Maintain appropriate permissions.
- Verify file integrity.
- Protect personal information.
- Test file restoration.

### 8.2 Database and Media Consistency

The database may contain references to media files.

Restoring the database without corresponding media can result in broken file references.

Restoration procedures should coordinate database and media recovery.

### 8.3 File Integrity

Where practical, calculate checksums for backup files to detect unexpected changes or corruption.

Example:

```bash
sha256sum pellora_backup.dump
```

Store checksum information separately from the backup file.

---

## 9. Configuration Backups

Configuration is required to restore the application environment.

Examples include:

- Docker Compose configuration.
- Dockerfiles.
- Nginx configuration.
- CI/CD workflow definitions.
- Infrastructure-as-code files.
- Database configuration templates.
- Application deployment scripts.

Most non-secret configuration should be maintained in Git.

### 9.1 Configuration Rules

- Commit approved configuration changes.
- Maintain deployment documentation.
- Keep production-specific values outside public repositories when sensitive.
- Protect infrastructure state files.
- Back up critical infrastructure state where applicable.
- Document manual configuration changes.

### 9.2 Secrets

Do not include plaintext secrets in ordinary backups.

Secrets should be recoverable through the approved secrets-management process.

---

## 10. Application Source Code Recovery

Pellora source code is maintained in separate Git repositories.

```text
pellora-back
pellora-front
pellora-app
pellora-docs
```

### 10.1 Source Code Protection

Use:

- Remote Git repositories.
- Protected branches.
- Pull request reviews.
- Release tags.
- Repository access controls.
- Appropriate repository backup or mirroring policies.

### 10.2 Recovery Procedure

If a local development repository is lost:

1. Clone the repository again.
2. Check out the required branch or release tag.
3. Install dependencies.
4. Configure environment variables.
5. Run tests.
6. Verify the development environment.

### 10.3 Release Recovery

For production recovery, identify:

- Backend release version.
- Frontend release version.
- Mobile application version.
- Database migration state.
- Configuration version.

Use compatible application and database versions.

---

## 11. Backup Security

Backups often contain complete application data and must be treated as sensitive resources.

### 11.1 Encryption

Encrypt backups:

- During transfer.
- At rest.
- Before external storage when required.

Use approved encryption mechanisms and protect encryption keys separately.

### 11.2 Access Control

Restrict access to:

- Backup creation.
- Backup downloads.
- Backup deletion.
- Backup restoration.
- Encryption keys.

Production backup access should be limited to authorized personnel and service accounts.

### 11.3 Protection Against Deletion

Where supported, use:

- Object versioning.
- Immutable backup storage.
- Retention locks.
- Separate administrative permissions.
- Multi-factor authentication.

These controls help protect against accidental deletion and destructive security incidents.

### 11.4 Backup Credentials

Backup credentials must not be stored in:

- Git repositories.
- Public CI logs.
- Application source files.
- Unprotected scripts.
- Plaintext documentation.

Use secure runtime configuration or a secrets manager.

---

## 12. Database Restoration

Database restoration must follow a documented process.

### 12.1 Restoration Preparation

Before restoring:

1. Identify the incident.
2. Determine the required recovery point.
3. Select a valid backup.
4. Verify backup integrity.
5. Prepare the target database.
6. Review the expected data loss.
7. Identify application compatibility requirements.
8. Obtain the required operational approval.

### 12.2 Restore Using pg_restore

Example:

```bash
createdb \
  -h localhost \
  -U pellora \
  pellora_restore
```

Restore:

```bash
pg_restore \
  -h localhost \
  -U pellora \
  -d pellora_restore \
  pellora_backup.dump
```

The restored database should be validated before being used by the application.

The example assumes a compatible PostgreSQL environment and the required database permissions.

### 12.3 Restoration Validation

Verify:

- Database connection.
- Required tables.
- Database schema.
- Migration state.
- Important records.
- Foreign key relationships.
- Database constraints.
- Booking data consistency.
- Application API behavior.

### 12.4 Production Restoration

Production restoration should be coordinated carefully.

Depending on the incident:

- Stop or restrict writes.
- Restore to an isolated database.
- Validate restored data.
- Confirm application compatibility.
- Switch application connections.
- Monitor service health.

Do not overwrite a production database without an approved recovery plan.

---

## 13. Point-in-Time Recovery

Point-in-time recovery (PITR) allows PostgreSQL to be restored to a selected time using a base backup and archived write-ahead logs.

It is useful when:

- Data is accidentally deleted.
- An incorrect migration damages records.
- An application bug modifies data incorrectly.
- A database operation causes unintended changes.

### 13.1 Requirements

PITR generally requires:

- A valid base backup.
- Continuous WAL archiving.
- Appropriate archive retention.
- Recovery configuration.
- A compatible PostgreSQL environment.

### 13.2 Recovery Considerations

Before selecting a recovery point:

- Identify when the incident occurred.
- Determine when the unwanted operation happened.
- Select a point before the damaging operation.
- Restore into an isolated environment.
- Validate application data.
- Confirm the intended recovery point.

PITR capabilities depend on the selected PostgreSQL deployment and backup infrastructure.

---

## 14. Media Restoration

Media restoration should be coordinated with database recovery.

### 14.1 Procedure

1. Identify the affected media storage.
2. Select the correct backup.
3. Restore files to the appropriate storage location.
4. Verify file permissions.
5. Check file integrity.
6. Validate database references.
7. Test application access to restored files.

### 14.2 Validation

Verify:

- Provider profile images.
- Service images.
- Uploaded documents.
- File paths.
- Storage permissions.
- Public and private access behavior.

Do not make private documents publicly accessible during restoration.

---

## 15. Recovery Testing

Backups must be tested regularly.

A backup that has never been restored should not be considered fully verified.

### 15.1 Recovery Test Types

| Test | Purpose |
|---|---|
| Backup integrity check | Verify backup readability |
| Database restore test | Verify database restoration |
| Media restore test | Verify file recovery |
| Configuration restore test | Verify deployment configuration |
| Full recovery simulation | Validate the complete recovery process |

### 15.2 Testing Frequency

Recommended initial schedule:

- Automated backup validation: after each backup.
- Database restoration test: monthly.
- Media restoration test: periodically.
- Full recovery simulation: periodically according to business risk.

### 15.3 Recovery Test Documentation

Record:

- Test date.
- Backup identifier.
- Recovery environment.
- Restoration duration.
- Validation results.
- Issues discovered.
- Corrective actions.

Never perform destructive recovery testing against the production database.

---

## 16. Disaster Recovery Scenarios

### 16.1 Database Failure

Possible causes:

- Database corruption.
- Infrastructure failure.
- Storage failure.
- Accidental data modification.

Recovery approach:

1. Identify the failure.
2. Preserve available database evidence.
3. Determine the required recovery point.
4. Restore from backup or use PITR.
5. Validate the restored database.
6. Reconnect the application.
7. Monitor database health.

### 16.2 Application Server Failure

Recovery approach:

1. Identify the affected server or deployment.
2. Provision or restore the application environment.
3. Deploy the approved application version.
4. Restore required configuration.
5. Connect to the database.
6. Verify health endpoints.
7. Restore traffic.

### 16.3 Media Storage Failure

Recovery approach:

1. Identify affected storage.
2. Provision replacement storage if necessary.
3. Restore media backups.
4. Verify file permissions.
5. Validate database references.
6. Test file access.

### 16.4 Accidental Data Deletion

Recovery approach:

1. Identify the affected records.
2. Determine the deletion time.
3. Evaluate whether selective recovery is possible.
4. Restore a backup to an isolated environment.
5. Extract and validate required data.
6. Apply controlled recovery operations.
7. Verify application consistency.

Avoid restoring the entire production database when only a small amount of data needs recovery unless necessary.

### 16.5 Security Incident

Recovery approach:

1. Contain the incident.
2. Restrict compromised access.
3. Preserve required forensic evidence.
4. Determine whether database data was modified.
5. Identify a trusted recovery point.
6. Restore affected resources.
7. Rotate compromised credentials.
8. Validate application integrity.
9. Monitor for recurring suspicious activity.

---

## 17. Recovery Priorities

During a major outage, restore services in a controlled order.

Suggested priority:

1. Database availability.
2. Backend API.
3. Essential authentication.
4. Booking and availability operations.
5. Frontend application.
6. Media access.
7. Background notifications.
8. Non-critical integrations.
9. Reporting and analytics.

Actual recovery order may change depending on the incident.

For example, if the database is healthy but only the frontend is unavailable, restoring the frontend should take priority.

---

## 18. Backup Monitoring and Alerts

Monitor all backup processes.

### 18.1 Important Metrics

- Last successful backup time.
- Backup completion status.
- Backup duration.
- Backup size.
- Storage usage.
- Backup verification status.
- WAL archive status, if used.
- Retention cleanup status.

### 18.2 Recommended Alerts

| Condition | Severity |
|---|---|
| Production backup failed | Critical |
| Backup overdue | High |
| Backup verification failed | High |
| Backup storage nearly full | High |
| WAL archiving stopped | Critical if PITR depends on it |
| Retention cleanup failed | Medium |
| Restoration test failed | High |

### 18.3 Alert Handling

When a backup alert occurs:

1. Identify the affected backup job.
2. Review job logs.
3. Check storage availability.
4. Check permissions and credentials.
5. Resolve the failure.
6. Run the backup again when safe.
7. Verify successful completion.

---

## 19. Recovery Documentation

Maintain an operational recovery record.

It should include:

- Database hosting details.
- Backup locations.
- Backup schedules.
- Retention policies.
- Restoration instructions.
- Application deployment instructions.
- Media storage information.
- Required infrastructure dependencies.
- Recovery objectives.
- Responsible operational roles.

Do not store plaintext secrets in recovery documentation.

Sensitive access information should refer to the approved secrets-management process.

---

## 20. Backup and Recovery Checklist

### Backup Configuration

- [ ] Production database backups are automated.
- [ ] Backup scheduling meets the approved RPO.
- [ ] Backup storage is separate from primary infrastructure.
- [ ] Media files are backed up.
- [ ] Configuration is version-controlled or backed up.
- [ ] Backup retention is defined.
- [ ] Backup jobs report their status.

### Security

- [ ] Backups are encrypted where required.
- [ ] Backup access is restricted.
- [ ] Backup credentials are protected.
- [ ] Backup deletion is controlled.
- [ ] Encryption keys are managed securely.
- [ ] Sensitive information is not exposed in backup logs.

### Recovery

- [ ] Database restoration procedure is documented.
- [ ] Media restoration procedure is documented.
- [ ] Application recovery procedure is documented.
- [ ] Recovery objectives are approved.
- [ ] Restoration is tested regularly.
- [ ] Recovery test results are recorded.

### Monitoring

- [ ] Backup failures generate alerts.
- [ ] Backup age is monitored.
- [ ] Backup storage capacity is monitored.
- [ ] Backup verification is performed.
- [ ] PITR monitoring is configured where applicable.

---

## 21. Related Documentation

- [Infrastructure Architecture](infrastructure-architecture.md)
- [Database Operations](database-operations.md)
- [Secrets Management](secrets-management.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Release Management](release-management.md)
- [Disaster Recovery](disaster-recovery.md)
- [Backend Database Configuration](../backend/database-configuration.md)
- [Backend Backup and Recovery](../backend/backup-and-recovery.md)
- [Backend File Storage and Media](../backend/file-storage-and-media.md)
- [Backend Deployment](../backend/deployment.md)