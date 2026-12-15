# Backend Backup and Recovery

## 1. Purpose

This document defines the backup, restoration, and disaster recovery strategy for Pellora's backend infrastructure.

The primary goal is to protect application data and ensure that Pellora can recover from:

- Accidental data deletion.
- Database corruption.
- Infrastructure failures.
- Deployment failures.
- Security incidents.
- Server or storage failures.
- Regional cloud outages.

PostgreSQL is the primary source of truth for Pellora's business data.

---

## 2. Backup Strategy

Pellora should use automated backups with periodic restoration testing.

### 2.1 Data to Back Up

| Data | Backup Required | Priority |
|---|---|---|
| PostgreSQL database | Yes | Critical |
| User records | Included in database | Critical |
| Business and provider records | Included in database | Critical |
| Services and pricing | Included in database | High |
| Bookings and booking history | Included in database | Critical |
| Reviews | Included in database | Medium |
| Notification records | Included in database | Medium |
| Uploaded images and documents | Yes | High |
| Application configuration | Yes, securely | High |
| Environment secrets | Secure secret backup | Critical |
| Application source code | Git repositories | High |

Do not store passwords, API keys, or other secrets in plain-text backup archives.

### 2.2 Backup Types

| Backup Type | Description | Purpose |
|---|---|---|
| Full backup | Complete database backup | Main recovery point |
| Incremental backup | Changes since the previous backup | Reduce backup size |
| Continuous archiving | PostgreSQL WAL archiving | Point-in-time recovery |
| Media backup | Uploaded files and images | Restore user uploads |
| Configuration backup | Infrastructure and deployment configuration | Rebuild environments |

The exact backup method depends on the hosting provider and PostgreSQL deployment architecture.

---

## 3. PostgreSQL Backup

### 3.1 Logical Backup

Use PostgreSQL `pg_dump` to create a logical database backup.

Example:

```bash
pg_dump \
  -h localhost \
  -U pellora_user \
  -d pellora_db \
  -F c \
  -f pellora_backup.dump
```

The custom format (`-F c`) supports flexible restoration with `pg_restore`.

### 3.2 Restore Logical Backup

Create the target database if it does not exist:

```bash
createdb -U pellora_user pellora_restore
```

Restore the backup:

```bash
pg_restore \
  -h localhost \
  -U pellora_user \
  -d pellora_restore \
  --no-owner \
  pellora_backup.dump
```

Use a separate database when testing restoration. Never experiment with production data.

### 3.3 Backup Scheduling

Recommended initial schedule:

| Backup | Frequency |
|---|---|
| Full database backup | Daily |
| WAL archiving | Continuous, when configured |
| Media backup | Daily |
| Configuration backup | On every infrastructure change |
| Restoration test | Monthly |

The schedule should be reviewed as booking volume and business requirements grow.

---

## 4. Point-in-Time Recovery

Point-in-time recovery (PITR) allows PostgreSQL to restore a database to a specific point in time using a base backup and archived WAL files.

PITR is useful when:

- A user accidentally deletes important data.
- An application bug modifies records incorrectly.
- A deployment introduces a database issue.
- Data corruption is discovered after the last full backup.

### 4.1 Requirements

PITR requires:

- PostgreSQL base backups.
- WAL archiving enabled.
- Secure storage for archived WAL files.
- A documented recovery procedure.
- Regular recovery testing.

### 4.2 Recovery Considerations

Before enabling PITR in production:

1. Configure PostgreSQL WAL archiving.
2. Store archived WAL files separately from the database server.
3. Monitor archiving failures.
4. Define the required recovery window.
5. Test recovery to a separate database or server.
6. Document the exact recovery procedure for the selected PostgreSQL version and hosting provider.

Do not assume that daily `pg_dump` backups provide point-in-time recovery.

---

## 5. Media and File Backups

Pellora may store:

- Business logos.
- Provider profile images.
- Service images.
- Portfolio images.
- Customer-uploaded documents.
- Other business-related media.

### 5.1 Development

Use local Django media storage.

```text
media/
├── businesses/
├── profiles/
├── services/
└── portfolio/
```

Local development media does not require production-grade backup infrastructure.

### 5.2 Production

Use object storage for uploaded files.

Recommended approach:

- Store files in a dedicated object storage bucket.
- Enable versioning where supported.
- Configure automated backups or replication.
- Restrict access using appropriate bucket policies.
- Keep private files separate from publicly accessible media.
- Test file restoration periodically.

### 5.3 Database and Media Consistency

Database records may reference uploaded files.

During recovery, ensure that:

- The database and media backups are compatible.
- Referenced files are available.
- Missing files are identified.
- File permissions and access policies are restored.

A database backup without its associated media backup may result in incomplete recovery.

---

## 6. Backup Storage and Security

Backups must be protected against unauthorized access, accidental deletion, and ransomware.

### 6.1 Storage Requirements

Store backups:

- Outside the production database server.
- In a separate storage location.
- In a different failure domain where possible.
- With restricted access.
- With encryption at rest.
- With encryption in transit.

### 6.2 Access Control

Only authorized administrators and automated backup services should access production backups.

Recommended practices:

- Use dedicated backup credentials.
- Apply least-privilege access.
- Enable multi-factor authentication for administrative access.
- Maintain access logs.
- Rotate credentials periodically.
- Avoid sharing backup credentials.

### 6.3 Encryption

Encrypt backup files before transferring them to external storage when required by the storage architecture.

Encryption keys must be stored separately from encrypted backups.

Losing the encryption keys can make backups unrecoverable.

---

## 7. Backup Retention Policy

Initial retention policy:

| Backup Type | Retention |
|---|---|
| Daily database backups | 7 days |
| Weekly database backups | 4 weeks |
| Monthly database backups | 12 months |
| WAL archives | Based on PITR recovery window |
| Media backups | 30 days minimum |
| Configuration backups | Retain version history |

These values are starting recommendations, not fixed business requirements.

Adjust retention based on:

- Storage cost.
- Business requirements.
- Legal and regulatory obligations.
- Recovery objectives.
- Data sensitivity.

Expired backups should be deleted securely according to the retention policy.

---

## 8. Recovery Objectives

Define two important disaster recovery targets.

### 8.1 Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss.

Example:

If the RPO is one hour, Pellora should be able to recover data with no more than one hour of data loss.

### 8.2 Recovery Time Objective (RTO)

RTO defines the maximum acceptable time required to restore service.

Example:

If the RTO is four hours, Pellora should aim to restore essential service within four hours of a major failure.

### 8.3 Initial Targets

| Environment | RPO Target | RTO Target |
|---|---|---|
| Development | 24 hours | 1 business day |
| Staging | 24 hours | 1 business day |
| Production | 1 hour | 4 hours |

These are proposed initial targets. Achieving the production targets requires appropriate backup frequency, WAL archiving, infrastructure, monitoring, and tested recovery procedures.

---

## 9. Disaster Recovery Procedure

Use the following process during a major production failure.

### Step 1: Identify the Incident

Determine:

- What failed?
- Is the database accessible?
- Are backups available?
- Is the issue related to infrastructure, application code, or data?
- Is there evidence of unauthorized access?

### Step 2: Contain the Incident

If a security incident is suspected:

- Restrict affected services.
- Revoke compromised credentials.
- Prevent further unauthorized changes.
- Preserve relevant logs and evidence.
- Notify responsible administrators.

### Step 3: Select a Recovery Point

Choose the most appropriate backup based on:

- Incident time.
- Data integrity.
- Available backup files.
- WAL archive availability.
- Required recovery point.

### Step 4: Prepare Recovery Infrastructure

Prepare a clean database server or recovery environment.

Verify:

- PostgreSQL version compatibility.
- Required extensions.
- Database roles.
- Storage availability.
- Network access.
- Required environment configuration.

### Step 5: Restore the Database

Restore the selected backup into the recovery environment.

If PITR is configured, follow the documented PostgreSQL recovery procedure to reach the selected recovery time.

### Step 6: Restore Media

Restore the corresponding media backup.

Verify that files referenced by database records are available.

### Step 7: Validate the Application

Check:

- Database connectivity.
- User authentication.
- Business and provider records.
- Service listings.
- Booking records.
- Booking status history.
- Availability calculations.
- Uploaded media.
- Notification configuration.
- API health endpoints.

### Step 8: Resume Service

After validation:

1. Update application configuration if required.
2. Redirect traffic to the recovered environment.
3. Monitor application and database logs.
4. Verify critical booking operations.
5. Inform relevant stakeholders.

### Step 9: Document the Incident

Record:

- Incident timeline.
- Root cause.
- Recovery point used.
- Data loss, if any.
- Recovery duration.
- Actions taken.
- Preventive improvements.

---

## 10. Database Restoration Testing

A backup is useful only if it can be restored successfully.

Run restoration tests regularly.

### 10.1 Test Procedure

1. Select a recent backup.
2. Create an isolated recovery environment.
3. Restore the database.
4. Restore associated media.
5. Run Django database checks.
6. Verify critical records.
7. Run selected automated tests.
8. Record restoration duration.
9. Document any failures.

### 10.2 Important Validation Queries

Verify important database records after restoration.

Examples:

```sql
SELECT COUNT(*) FROM accounts_user;

SELECT COUNT(*) FROM businesses_business;

SELECT COUNT(*) FROM bookings_booking;
```

The exact table names depend on the final Django application labels and model names.

Also verify:

- Booking relationships.
- Foreign key integrity.
- Booking status history.
- Business ownership.
- Staff assignments.
- File references.

Never use production restoration tests that overwrite the live database.

---

## 11. Django Application Recovery

The application should be recoverable independently of the database.

### 11.1 Source Code

Use Git repositories as the source of application code:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

Use tagged releases or commit hashes to identify deployed versions.

### 11.2 Configuration

Maintain version-controlled configuration templates without secrets.

Examples:

- Docker Compose configuration.
- Deployment scripts.
- Django settings templates.
- Reverse proxy configuration.
- Infrastructure definitions.

Restore actual secrets from the approved secret management system.

### 11.3 Dependencies

Keep dependency versions controlled.

Backend:

```bash
pip install -r requirements.txt
```

Frontend:

```bash
npm ci
```

Flutter:

```bash
flutter pub get
```

Use the dependency files committed to the corresponding repositories.

### 11.4 Database Migrations

After restoring the database, verify migration state:

```bash
python manage.py showmigrations
```

Do not blindly apply migrations during recovery.

Confirm the deployed application version and database schema are compatible before running migrations.

---

## 12. Monitoring and Alerts

Automated backup processes must report success or failure.

Monitor:

- Backup completion.
- Backup file size.
- Backup age.
- WAL archive status.
- Storage capacity.
- Media backup status.
- Restoration test results.
- Database availability.

Generate alerts when:

- A scheduled backup fails.
- No recent backup is available.
- WAL archiving stops.
- Backup storage approaches capacity.
- Backup files are unexpectedly small.
- Restoration tests fail.

Backup monitoring should be independent of the production application wherever possible.

---

## 13. Docker Development Backup

For local development, PostgreSQL backups can be created using Docker Compose.

Example:

```bash
docker compose exec db \
  pg_dump -U pellora_user -d pellora_db -F c \
  > pellora_local_backup.dump
```

Restore into a development database:

```bash
cat pellora_local_backup.dump | \
docker compose exec -T db \
pg_restore -U pellora_user -d pellora_db --clean --if-exists
```

Use these commands only with the intended development database.

Do not treat a developer's local Docker volume as a production backup.

---

## 14. Responsibilities

| Responsibility | Owner |
|---|---|
| Configure automated database backups | Backend / DevOps |
| Monitor backup jobs | DevOps |
| Manage backup storage | DevOps |
| Protect encryption keys | Infrastructure administrator |
| Test database restoration | Backend / DevOps |
| Validate application recovery | Backend team |
| Validate frontend and mobile connectivity | Frontend / Mobile teams |
| Review disaster recovery procedure | Project administrator |

Responsibilities may be adjusted as the team grows.

---

## 15. Implementation Roadmap

### Phase 1: Development

- Use PostgreSQL logical backups.
- Document manual restore commands.
- Keep database migrations in Git.
- Avoid committing backup files or secrets.

### Phase 2: Staging

- Configure automated database backups.
- Configure media backups.
- Test restoration.
- Monitor backup job results.

### Phase 3: Production

- Configure automated backups.
- Use separate backup storage.
- Enable encryption.
- Configure retention.
- Configure WAL archiving if PITR is required.
- Define RPO and RTO.
- Configure alerts.

### Phase 4: Operational Maturity

- Automate restoration testing.
- Review disaster recovery procedures.
- Test infrastructure recovery.
- Review backup access permissions.
- Perform periodic disaster recovery exercises.

---

## 16. Production Readiness Checklist

### Database

- [ ] Automated PostgreSQL backups configured.
- [ ] Backup storage is separate from production.
- [ ] Backup encryption enabled.
- [ ] Backup retention configured.
- [ ] WAL archiving configured if required.
- [ ] Database restoration tested.
- [ ] Recovery procedure documented.

### Media

- [ ] Production media uses object storage.
- [ ] Media backup or replication configured.
- [ ] File access permissions documented.
- [ ] Media restoration tested.

### Security

- [ ] Backup access restricted.
- [ ] Backup credentials secured.
- [ ] Encryption keys stored separately.
- [ ] Backup access logs enabled.
- [ ] Retention and deletion policies documented.

### Operations

- [ ] RPO defined.
- [ ] RTO defined.
- [ ] Backup monitoring configured.
- [ ] Failure alerts configured.
- [ ] Recovery responsibilities assigned.
- [ ] Disaster recovery procedure tested.

---

## 17. Related Documentation

- `technical/backend/database-configuration.md`
- `technical/backend/environment-variables.md`
- `technical/backend/deployment.md`
- `technical/backend/security.md`
- `technical/backend/management-commands-and-tasks.md`
- `technical/infrastructure/` (future infrastructure documentation)
- `technical/architecture/infrastructure-architecture.md`