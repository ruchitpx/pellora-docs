# Database Operations

## 1. Purpose

This document defines the operational procedures and best practices for managing the Pellora PostgreSQL database.

PostgreSQL is the primary relational database used by Pellora. It stores application data shared by the Django backend, Angular frontend, and Flutter mobile application through the backend API.

This document covers:

- Database architecture.
- Database environment management.
- Database access and permissions.
- Schema and migration management.
- Database maintenance.
- Backup and recovery.
- Performance monitoring.
- Connection management.
- Data integrity.
- Security.
- Troubleshooting.
- Operational checklists.

The backend is responsible for accessing and modifying application data. Frontend and mobile clients must never connect directly to PostgreSQL.

---

## 2. Database Technology

Pellora uses:

| Component | Technology |
|---|---|
| Database | PostgreSQL |
| Backend ORM | Django ORM |
| Database migrations | Django Migrations |
| Database driver | psycopg |
| Local database | PostgreSQL or Docker |
| Production database | PostgreSQL |
| Optional cache | Redis |

The PostgreSQL version must be compatible with the selected Django version and project dependencies.

Use a consistent PostgreSQL major version across environments where practical.

---

## 3. Database Architecture

The database is accessed exclusively through the Django backend.

```mermaid
flowchart TB
    subgraph CLIENTS["Client Applications"]
        WEB["Angular Frontend"]
        MOBILE["Flutter Mobile"]
    end

    API["Django REST API"]

    subgraph DATABASE["Database Infrastructure"]
        DB[("PostgreSQL")]
        BACKUP["Backup Storage"]
        MONITOR["Database Monitoring"]
    end

    WEB --> API
    MOBILE --> API

    API --> DB

    DB --> BACKUP
    DB --> MONITOR
```

### 3.1 Database Responsibilities

PostgreSQL stores:

- User accounts.
- Customer profiles.
- Provider profiles.
- Staff members.
- Services.
- Service categories.
- Service pricing.
- Provider availability.
- Bookings.
- Booking locations.
- Notification records.
- Reviews and ratings.
- Payment records when payment processing is introduced.
- Audit records.

### 3.2 Data Ownership

The Django backend owns:

- Database access.
- Data validation.
- Business rules.
- Authorization.
- Transaction management.
- Booking conflict prevention.
- Schema migrations.

The Angular and Flutter applications communicate through REST APIs.

They must not bypass backend validation.

---

## 4. Database Environments

Each environment must use an appropriate database.

| Environment | Database | Purpose |
|---|---|---|
| Local | Local PostgreSQL | Developer work |
| Development | Development PostgreSQL | Shared integration |
| Testing | Isolated test database | Automated tests |
| Staging | Staging PostgreSQL | Release validation |
| Production | Production PostgreSQL | Live application |

### 4.1 Environment Separation Rules

- Never use production credentials locally.
- Never connect local development to production by default.
- Keep staging and production databases separate.
- Use isolated test databases.
- Do not use real customer information in development unnecessarily.
- Store database credentials securely.
- Restrict database network access.

### 4.2 Database Naming

Example database names:

```text
pellora_local
pellora_development
pellora_test
pellora_staging
pellora_production
```

Actual database names may differ according to the deployment environment.

---

## 5. Database Configuration

Django connects to PostgreSQL using environment-specific configuration.

### 5.1 Environment Variables

Example:

```env
DATABASE_NAME=pellora
DATABASE_USER=pellora
DATABASE_PASSWORD=<secure-password>
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

Production configuration should use a private database hostname or managed database endpoint.

### 5.2 Django Database Configuration

Example:

```python
import os

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["DATABASE_NAME"],
        "USER": os.environ["DATABASE_USER"],
        "PASSWORD": os.environ["DATABASE_PASSWORD"],
        "HOST": os.environ["DATABASE_HOST"],
        "PORT": os.environ.get("DATABASE_PORT", "5432"),
        "CONN_MAX_AGE": 60,
    }
}
```

This is an illustrative configuration.

Additional options may be required for:

- SSL connections.
- Connection pooling.
- Connection timeouts.
- Statement timeouts.
- Managed database services.

Never hardcode production database credentials.

---

## 6. Database Access and Permissions

Database access must follow the principle of least privilege.

### 6.1 Recommended Database Roles

| Role | Responsibility |
|---|---|
| Application user | Runtime application operations |
| Migration user | Schema changes and migrations |
| Read-only user | Reporting and controlled inspection |
| Database administrator | Database administration |

For smaller initial deployments, some roles may share credentials temporarily. Separate runtime and migration privileges where practical.

### 6.2 Application User

The application database user should have only the permissions required for normal application operations.

It should not have unnecessary administrative privileges.

### 6.3 Migration User

The migration process requires permissions to create and modify database structures.

Keep these privileges restricted to deployment operations.

### 6.4 Administrative Access

Database administrators should:

- Use individual accounts.
- Use secure authentication.
- Restrict network access.
- Avoid shared credentials.
- Record important administrative operations.
- Review permissions periodically.

---

## 7. Database Schema Management

Pellora uses Django models and migrations to manage database structures.

### 7.1 Schema Ownership

The Django backend repository is the source of truth for application schema definitions.

Schema changes must be implemented through Django migrations.

Do not make undocumented production schema changes manually.

### 7.2 Migration Workflow

The standard workflow is:

1. Update Django models.
2. Generate migration files.
3. Review generated migration operations.
4. Test migrations locally.
5. Commit migration files.
6. Validate migrations in CI.
7. Apply migrations in staging.
8. Verify application behavior.
9. Apply migrations in production through the approved release process.

### 7.3 Migration Commands

Generate migrations:

```bash
python manage.py makemigrations
```

Review migration status:

```bash
python manage.py showmigrations
```

Apply migrations:

```bash
python manage.py migrate
```

Generate SQL for a migration:

```bash
python manage.py sqlmigrate app_name migration_name
```

### 7.4 Migration Rules

- Commit migration files to Git.
- Never edit an already-applied migration without a controlled correction plan.
- Review destructive operations carefully.
- Test data migrations against representative data.
- Avoid unnecessary migrations.
- Keep migration dependencies correct.
- Test migrations on staging before production.

---

## 8. Database Transactions

Transactions protect data consistency when multiple database operations must succeed together.

Pellora should use transactions for operations that modify related records.

Examples:

- Creating a booking and its associated records.
- Updating booking status and related audit information.
- Processing payment state changes when payments are introduced.
- Updating related provider or staff availability records.

### 8.1 Django Transaction Example

```python
from django.db import transaction

@transaction.atomic
def create_booking():
    # Validate booking details.
    # Create booking.
    # Create related records.
    # Persist required changes.
    pass
```

The example illustrates transaction usage. Actual business logic belongs in the appropriate service layer.

### 8.2 Transaction Rules

- Keep transactions as short as practical.
- Avoid external network calls inside long-running transactions.
- Handle database exceptions appropriately.
- Use appropriate locking when necessary.
- Ensure failed operations do not leave partial data.
- Consider retry behavior for transient database errors.

---

## 9. Booking Data Integrity

Booking consistency is a critical database responsibility.

The backend must prevent conflicting bookings.

### 9.1 Booking Statuses

Pellora uses these booking statuses:

| Status | Meaning |
|---|---|
| `requested` | Booking request submitted |
| `confirmed` | Booking accepted |
| `completed` | Service completed |
| `cancelled` | Booking cancelled |
| `no_show` | Customer did not attend |

Only the appropriate active statuses should participate in booking conflict prevention.

The exact database constraint predicate must match the booking lifecycle rules.

### 9.2 Booking Locations

Supported booking locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### 9.3 Overlap Prevention

PostgreSQL exclusion constraints should be used to prevent overlapping active bookings for the same staff member where applicable.

The `btree_gist` extension can support a combined staff identifier and time-range exclusion constraint.

Conceptual SQL:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
```

An illustrative constraint:

```sql
ALTER TABLE bookings_booking
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING GIST (
    staff_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (
    status IN ('requested', 'confirmed')
);
```

This example assumes:

- The table name is `bookings_booking`.
- The fields are `staff_id`, `start_at`, `end_at`, and `status`.
- Booking intervals use half-open boundaries.
- The active statuses are `requested` and `confirmed`.

The actual constraint must match the implemented Django models and booking rules.

### 9.4 Booking Integrity Rules

- Validate booking intervals.
- Prevent invalid start and end times.
- Use database transactions.
- Enforce overlap prevention at the database level.
- Handle constraint violations gracefully.
- Never rely only on frontend availability checks.

A booking creation request must not automatically imply confirmation. The backend controls the appropriate initial status.

---

## 10. Database Timezone Management

Pellora stores timestamps in UTC.

The application displays times according to the relevant provider or business timezone.

Default project timezone:

```text
Asia/Kolkata
```

### 10.1 Rules

- Enable Django timezone support.
- Store timestamps as timezone-aware values.
- Use UTC for persisted timestamps.
- Convert timestamps for display.
- Use the appropriate business timezone when calculating local booking schedules.
- Handle daylight-saving transitions for supported regions.

### 10.2 Django Configuration

```python
USE_TZ = True

TIME_ZONE = "Asia/Kolkata"
```

The default timezone does not mean all providers must operate in that timezone. Provider-specific timezone configuration should be used when the platform supports multiple regions.

---

## 11. Database Indexing

Indexes improve query performance when selected appropriately.

Potentially important indexed fields include:

- User identifiers.
- Provider identifiers.
- Staff identifiers.
- Service identifiers.
- Booking status.
- Booking start time.
- Booking end time.
- Foreign keys.
- Frequently queried timestamps.

### 11.1 Booking Query Examples

Common queries include:

- Find bookings for a provider.
- Find bookings for a staff member.
- Find bookings by customer.
- Find upcoming bookings.
- Find bookings by status.
- Find bookings within a date range.

### 11.2 Indexing Rules

- Add indexes based on query patterns.
- Avoid creating unnecessary indexes.
- Review query execution plans.
- Consider composite indexes for frequent combined filters.
- Measure performance before adding indexes.
- Review index usage periodically.

Indexes improve read performance but introduce additional storage and write overhead.

---

## 12. Database Performance Monitoring

Database performance must be monitored continuously in production.

### 12.1 Important Metrics

| Metric | Purpose |
|---|---|
| CPU usage | Database processing load |
| Memory usage | Resource consumption |
| Storage usage | Database growth |
| Active connections | Connection utilization |
| Query duration | Slow query detection |
| Transaction rate | Database activity |
| Lock waits | Contention detection |
| Deadlocks | Transaction conflicts |
| Cache hit ratio | Buffer cache effectiveness |
| Replication lag | Replica synchronization, if used |

### 12.2 Slow Query Analysis

Use PostgreSQL query analysis tools to investigate slow queries.

Example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM bookings_booking
WHERE provider_id = 1;
```

Use representative data when evaluating performance.

`EXPLAIN ANALYZE` executes the query, so be careful when using it with statements that modify data.

### 12.3 Query Optimization

Common improvements:

- Add appropriate indexes.
- Use Django `select_related()`.
- Use Django `prefetch_related()`.
- Avoid unnecessary database queries.
- Paginate large result sets.
- Retrieve only required fields.
- Avoid unnecessary full-table scans.

---

## 13. Connection Management

The backend must manage database connections efficiently.

### 13.1 Connection Considerations

Important settings include:

- Maximum connections.
- Connection lifetime.
- Connection timeout.
- Idle connection handling.
- Application instance count.
- Worker count.

### 13.2 Connection Capacity

Total connection usage includes:

- Django application instances.
- Background workers.
- Scheduled tasks.
- Administrative sessions.
- Reporting processes.

Ensure that the combined connection demand remains within PostgreSQL capacity.

### 13.3 Connection Pooling

Connection pooling may be introduced when connection management becomes a performance or capacity concern.

A pooling solution must be compatible with the Django deployment configuration and transaction behavior.

---

## 14. Database Maintenance

Regular maintenance keeps PostgreSQL healthy.

### 14.1 Vacuum

PostgreSQL uses vacuum processes to reclaim reusable storage and maintain visibility information.

Monitor autovacuum activity.

Manual vacuum operations should be performed only when needed.

### 14.2 Analyze

`ANALYZE` updates table statistics used by the query planner.

Example:

```sql
ANALYZE;
```

PostgreSQL also performs automatic analysis through autovacuum.

### 14.3 Reindex

Indexes may require rebuilding in specific situations.

Example:

```sql
REINDEX DATABASE pellora;
```

Reindexing can consume resources and may require operational planning.

Do not run it routinely without a reason.

### 14.4 Maintenance Rules

- Monitor autovacuum.
- Monitor database storage.
- Review slow queries.
- Review unused indexes.
- Monitor long-running transactions.
- Avoid unnecessary maintenance operations during peak usage.
- Schedule disruptive operations appropriately.

---

## 15. Backup and Recovery

Database backups are essential for production operations.

### 15.1 Backup Types

Potential backup approaches:

- Logical backups.
- Physical backups.
- Managed database snapshots.
- Point-in-time recovery.

The selected approach depends on the database hosting platform and recovery requirements.

### 15.2 Logical Backup Example

Using PostgreSQL `pg_dump`:

```bash
pg_dump \
  -h localhost \
  -U pellora \
  -d pellora \
  -F c \
  -f pellora_backup.dump
```

### 15.3 Restore Example

Using `pg_restore`:

```bash
pg_restore \
  -h localhost \
  -U pellora \
  -d pellora_restore \
  --clean \
  --if-exists \
  pellora_backup.dump
```

Run restoration in an appropriate recovery environment.

The target database must be prepared and validated before restoration.

### 15.4 Backup Requirements

- Schedule automated backups.
- Store backups separately from the primary database.
- Protect backup credentials.
- Encrypt backups where appropriate.
- Apply retention policies.
- Monitor backup failures.
- Test restoration regularly.

A successful backup job does not prove that the backup is recoverable.

---

## 16. Database Security

Database security protects Pellora customer and business data.

### 16.1 Access Security

- Use individual administrative accounts.
- Restrict application database permissions.
- Avoid public database exposure.
- Use secure authentication.
- Review database users periodically.
- Revoke unnecessary privileges.

### 16.2 Network Security

- Keep production PostgreSQL in a private network.
- Allow only required application connections.
- Use TLS where supported and required.
- Restrict administrative access.
- Avoid exposing port `5432` publicly.

### 16.3 Data Security

- Protect personal information.
- Encrypt backups where appropriate.
- Avoid sensitive information in logs.
- Apply appropriate data retention policies.
- Restrict access to production data.
- Use anonymized or synthetic data in testing.

### 16.4 Credential Security

Database passwords must be stored in secure configuration or a secrets manager.

Never commit production database credentials to Git.

---

## 17. Database Monitoring and Alerts

Monitoring should identify problems before they cause application failures.

Recommended alerts:

| Condition | Alert |
|---|---|
| Database unavailable | Critical |
| Storage nearly full | Warning or critical |
| Connection limit nearly reached | Warning |
| High query latency | Warning |
| Long-running transactions | Warning |
| Repeated deadlocks | Warning |
| Backup failure | Critical |
| Unexpected database restart | Critical |

Alert thresholds should be defined according to actual infrastructure capacity and operational requirements.

---

## 18. Database Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection refused | Database unavailable or incorrect host | Check database service and network |
| Authentication failed | Incorrect credentials | Verify database user and password |
| Too many connections | Connection exhaustion | Review application and worker connections |
| Slow queries | Missing indexes or inefficient queries | Inspect execution plans |
| Deadlock detected | Conflicting transaction locks | Review transaction ordering |
| Migration failure | Schema or dependency conflict | Review migration history |
| Disk full | Database growth or insufficient storage | Investigate storage usage |
| Booking conflict | Overlapping active booking | Check constraint and booking logic |
| Backup failure | Storage or permission issue | Inspect backup job logs |

Do not resolve production database issues by making undocumented schema changes.

---

## 19. Database Change Management

All significant database changes should follow a review process.

### 19.1 Change Types

Examples:

- Adding a model.
- Adding a field.
- Modifying a field.
- Adding an index.
- Adding a constraint.
- Changing a relationship.
- Removing obsolete fields.
- Migrating existing data.

### 19.2 Review Requirements

Before applying a production change, review:

- Expected data impact.
- Migration duration.
- Locking behavior.
- Application compatibility.
- Backup availability.
- Rollback or recovery strategy.
- Potential downtime.

### 19.3 Expand-and-Contract Strategy

For risky schema changes:

1. Add the new schema structure.
2. Deploy compatible application code.
3. Backfill existing data.
4. Verify data consistency.
5. Switch application usage.
6. Remove obsolete structures in a later release.

This reduces the risk of application and schema incompatibility.

---

## 20. Database Scaling Strategy

Pellora should scale PostgreSQL based on measured requirements.

### Initial Stage

- One PostgreSQL primary.
- Appropriate storage capacity.
- Automated backups.
- Query monitoring.
- Proper indexing.
- Connection management.

### Growth Stage

- Increase database resources when necessary.
- Introduce connection pooling.
- Optimize slow queries.
- Evaluate read replicas.
- Improve backup and recovery capabilities.

### Larger Scale

- Evaluate partitioning for suitable large tables.
- Consider workload separation.
- Review archival strategies.
- Evaluate high-availability configurations.
- Perform database load testing.

Scaling decisions should be based on actual workload measurements.

---

## 21. Operational Procedures

### Daily Checks

- [ ] Database is available.
- [ ] Application can connect.
- [ ] No critical database errors.
- [ ] Storage capacity is healthy.
- [ ] Backup jobs completed successfully.

### Weekly Checks

- [ ] Review slow queries.
- [ ] Review database connections.
- [ ] Review unusual storage growth.
- [ ] Review failed transactions and deadlocks.
- [ ] Review database monitoring alerts.

### Monthly Checks

- [ ] Review database permissions.
- [ ] Review backup retention.
- [ ] Perform or verify restoration testing.
- [ ] Review database growth.
- [ ] Review indexes and query performance.
- [ ] Review database maintenance status.

These are baseline operational practices. Frequency should be adjusted to the production service's requirements.

---

## 22. Database Operations Checklist

### Configuration

- [ ] PostgreSQL version is supported.
- [ ] Database credentials are secure.
- [ ] Environment separation is implemented.
- [ ] Database access is restricted.
- [ ] Connection settings are reviewed.

### Schema

- [ ] Django migrations are committed.
- [ ] Migration changes are reviewed.
- [ ] Constraints are implemented.
- [ ] Required indexes exist.
- [ ] Booking overlap prevention is configured.

### Security

- [ ] Database is not publicly exposed.
- [ ] Application permissions follow least privilege.
- [ ] Administrative access is restricted.
- [ ] Backups are protected.
- [ ] Sensitive data is not unnecessarily logged.

### Reliability

- [ ] Automated backups are configured.
- [ ] Restoration procedures are documented.
- [ ] Backup restoration is tested.
- [ ] Monitoring is enabled.
- [ ] Critical alerts are configured.

### Performance

- [ ] Slow queries are monitored.
- [ ] Database connections are monitored.
- [ ] Indexes are reviewed.
- [ ] Autovacuum is functioning.
- [ ] Storage growth is monitored.

---

## 23. Related Documentation

- [Infrastructure Architecture](infrastructure-architecture.md)
- [Environment Management](environment-management.md)
- [Backend Deployment](backend-deployment.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Secrets Management](secrets-management.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Backup and Recovery](backup-and-recovery.md)
- [Disaster Recovery](disaster-recovery.md)
- [Backend Database Configuration](../backend/database-configuration.md)
- [Backend Models and Relationships](../backend/models-and-relationships.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Backend Performance and Optimization](../backend/performance-and-optimization.md)