# Database Checklist

## 1. Purpose

This document provides a consolidated checklist for reviewing Pellora's PostgreSQL database implementation.

It helps ensure that database design, development, security, performance, backup, and operational requirements are addressed throughout the project lifecycle.

Use this checklist during:

- Initial database setup.
- Feature development.
- Database schema reviews.
- Code reviews.
- Pre-release validation.
- Production deployment.
- Database maintenance.
- Security reviews.
- Disaster recovery exercises.

## 2. Database architecture

### Architecture and configuration

- [ ] PostgreSQL is used as the primary relational database.
- [ ] Django is the only application layer directly accessing the database.
- [ ] Angular and Flutter communicate through the backend API.
- [ ] Database connections are configured through environment variables.
- [ ] Development, staging, and production databases are isolated.
- [ ] Database credentials are not committed to source control.
- [ ] Database configuration is documented.
- [ ] PostgreSQL version is documented.
- [ ] Required PostgreSQL extensions are documented.
- [ ] Database connectivity is monitored.

### Environment configuration

- [ ] Development database is configured.
- [ ] Test database is configured.
- [ ] Staging database is configured.
- [ ] Production database is configured.
- [ ] Each environment has appropriate credentials.
- [ ] Production data is not copied into development without approval and protection.
- [ ] Database connection settings are validated.
- [ ] Environment-specific settings are documented.

## 3. Database design

### Schema design

- [ ] Tables represent clearly defined business entities.
- [ ] Table names follow consistent conventions.
- [ ] Column names follow consistent conventions.
- [ ] Primary keys are defined.
- [ ] Foreign keys are defined.
- [ ] Nullability is intentional.
- [ ] Default values are appropriate.
- [ ] Database relationships are documented.
- [ ] Entity relationships are reviewed.
- [ ] Redundant data is minimized.
- [ ] JSON fields are used only where appropriate.
- [ ] Database schema changes are reviewed.

### Data types

- [ ] Primary keys use appropriate data types.
- [ ] Monetary values use decimal types.
- [ ] Phone numbers use string types.
- [ ] Timestamps use timezone-aware handling.
- [ ] Booking timestamps are stored in UTC.
- [ ] Timezone conversion is handled correctly.
- [ ] Boolean fields represent clear states.
- [ ] Text fields have appropriate length and validation.
- [ ] Numeric precision is appropriate.
- [ ] Sensitive data types are reviewed.

## 4. User and provider data

- [ ] User accounts have unique identifiers.
- [ ] Email uniqueness rules are defined.
- [ ] Phone uniqueness rules are defined where required.
- [ ] User profile relationships are valid.
- [ ] Provider profiles are linked to the correct accounts.
- [ ] Staff relationships are defined.
- [ ] Provider ownership is enforced by backend authorization.
- [ ] Account status is represented consistently.
- [ ] User and provider data access is restricted.
- [ ] Sensitive profile information is protected.

## 5. Booking data

- [ ] Booking records reference valid customers.
- [ ] Booking records reference valid providers.
- [ ] Staff assignment is represented where applicable.
- [ ] Service information is linked correctly.
- [ ] Booking start and end timestamps are stored consistently.
- [ ] Booking timezone display requirements are defined.
- [ ] Booking location is represented.
- [ ] Booking price is stored using an appropriate decimal type.
- [ ] Booking status values are controlled.
- [ ] Booking creation is transactional.
- [ ] Booking updates preserve data integrity.
- [ ] Booking cancellation rules are enforced by the backend.
- [ ] Booking completion rules are enforced by the backend.
- [ ] Booking history is retained appropriately.

### Booking statuses

Supported status values:

- [ ] `requested`
- [ ] `confirmed`
- [ ] `completed`
- [ ] `cancelled`
- [ ] `no_show`

Status transitions should be validated by backend business rules.

### Booking locations

Supported location types:

- [ ] `at_provider`
- [ ] `at_customer_home`
- [ ] `at_event_venue`

Location-specific information should be stored only when relevant.

### Booking concurrency

- [ ] Concurrent booking creation is tested.
- [ ] Active booking overlap prevention is implemented.
- [ ] Staff scheduling conflicts are prevented.
- [ ] PostgreSQL exclusion constraints are considered.
- [ ] The `btree_gist` extension is available where required.
- [ ] Relevant booking status conditions are included in conflict prevention.
- [ ] Booking concurrency tests use PostgreSQL.
- [ ] Failed booking attempts return appropriate API errors.

## 6. Availability data

- [ ] Provider availability is represented.
- [ ] Staff availability is represented where applicable.
- [ ] Recurring schedules are supported where required.
- [ ] Availability exceptions are represented.
- [ ] Time-off records are supported.
- [ ] Provider closures are handled.
- [ ] Service duration is considered.
- [ ] Booking buffers are considered where applicable.
- [ ] Timezone conversion is consistent.
- [ ] Availability calculations use backend business rules.
- [ ] Availability is revalidated during booking creation.
- [ ] Concurrent booking conflicts are handled safely.

## 7. Constraints and relationships

- [ ] Primary key constraints are defined.
- [ ] Foreign key constraints are defined.
- [ ] Unique constraints are defined.
- [ ] Check constraints are defined where appropriate.
- [ ] Not-null constraints are reviewed.
- [ ] Referential actions are intentional.
- [ ] Cascade deletion is used carefully.
- [ ] Booking integrity constraints are tested.
- [ ] Database constraints align with Django model definitions.
- [ ] Invalid data cannot bypass critical database constraints.

## 8. Indexing and performance

- [ ] Frequently queried columns are identified.
- [ ] Foreign-key columns are reviewed for indexing.
- [ ] Booking lookup indexes are reviewed.
- [ ] Provider lookup indexes are reviewed.
- [ ] Staff availability indexes are reviewed.
- [ ] Composite indexes match common query patterns.
- [ ] Unique constraints provide required uniqueness.
- [ ] Indexes are not added without justification.
- [ ] Duplicate indexes are avoided.
- [ ] Index storage is monitored.
- [ ] Slow queries are investigated.
- [ ] Query plans are reviewed where necessary.
- [ ] Database statistics are maintained.
- [ ] Connection usage is monitored.
- [ ] Long-running transactions are investigated.

## 9. Database migrations

- [ ] Django migrations are used for schema changes.
- [ ] Migration files are committed to source control.
- [ ] Migration names are meaningful.
- [ ] Migration dependencies are reviewed.
- [ ] Data migrations are tested.
- [ ] Destructive migrations are reviewed carefully.
- [ ] Large migrations are evaluated for locking impact.
- [ ] Backups are considered before high-risk migrations.
- [ ] Staging migrations are tested.
- [ ] Production migration execution is controlled.
- [ ] Migration status is verified after deployment.
- [ ] Rollback limitations are documented.
- [ ] Expand-and-contract migration patterns are used where appropriate.

## 10. Database security

### Access control

- [ ] Production database is not publicly accessible without a justified and protected access path.
- [ ] Database roles follow least privilege.
- [ ] Application credentials have limited permissions.
- [ ] Migration credentials are controlled separately where practical.
- [ ] Administrative access is restricted.
- [ ] Read-only access is used where appropriate.
- [ ] Database credentials are rotated according to policy.
- [ ] Database access is auditable.

### Data protection

- [ ] Database connections use TLS where appropriate.
- [ ] Backup files are encrypted.
- [ ] Storage encryption is enabled where supported.
- [ ] Sensitive data is classified.
- [ ] Sensitive values are not unnecessarily logged.
- [ ] Database access follows application authorization rules.
- [ ] SQL injection protections are in place.
- [ ] ORM and parameterized queries are used.
- [ ] Database errors do not expose sensitive information.
- [ ] Production access follows approved procedures.

## 11. Backup and recovery

### Backup configuration

- [ ] Database backup strategy is documented.
- [ ] Backup frequency is defined.
- [ ] Backup retention is defined.
- [ ] Backup storage is separate from primary infrastructure where practical.
- [ ] Backup files are encrypted.
- [ ] Backup credentials are protected.
- [ ] Backup execution is monitored.
- [ ] Backup failures generate alerts.
- [ ] WAL archiving is configured if PITR is required.
- [ ] External media storage is backed up separately.

### Recovery readiness

- [ ] Database restoration procedures are documented.
- [ ] Logical backup restoration is tested.
- [ ] Physical backup restoration is tested if used.
- [ ] Point-in-time recovery is tested if configured.
- [ ] Recovery objectives are documented.
- [ ] Recovery credentials are available to authorized operators.
- [ ] Database extensions are included in recovery planning.
- [ ] Restored data is validated.
- [ ] Application connectivity is tested after restoration.
- [ ] Recovery exercises are documented.

## 12. Database maintenance

- [ ] Autovacuum is enabled.
- [ ] Autovacuum health is monitored.
- [ ] Database statistics are maintained.
- [ ] Table growth is monitored.
- [ ] Index growth is monitored.
- [ ] Storage capacity is monitored.
- [ ] Connection utilization is reviewed.
- [ ] Long-running transactions are investigated.
- [ ] Lock contention is monitored.
- [ ] PostgreSQL configuration is reviewed periodically.
- [ ] Cleanup jobs follow documented retention policies.
- [ ] High-risk maintenance operations are tested.
- [ ] Maintenance activities are documented.

## 13. Django integration

- [ ] Django database settings use environment variables.
- [ ] Database connection failures are handled safely.
- [ ] Django models match the intended schema.
- [ ] Model relationships are defined correctly.
- [ ] Model constraints are configured where appropriate.
- [ ] Database transactions are used for critical operations.
- [ ] Querysets are optimized.
- [ ] N+1 query problems are investigated.
- [ ] Migrations are reviewed.
- [ ] Database exceptions are handled.
- [ ] Application connection management is reviewed.
- [ ] Backend tests use an appropriate database engine.

## 14. Database testing

- [ ] Model tests are implemented.
- [ ] Constraint tests are implemented.
- [ ] Relationship tests are implemented.
- [ ] Migration tests are performed.
- [ ] Query behavior is tested.
- [ ] Booking concurrency is tested.
- [ ] Availability behavior is tested.
- [ ] Timezone behavior is tested.
- [ ] Backup restoration is tested.
- [ ] Security controls are tested.
- [ ] Performance-sensitive queries are tested.
- [ ] Tests use isolated data.
- [ ] Production data is not unnecessarily used in tests.

## 15. Monitoring and observability

- [ ] Database availability is monitored.
- [ ] Database connections are monitored.
- [ ] Query performance is monitored.
- [ ] Slow queries are logged appropriately.
- [ ] Storage usage is monitored.
- [ ] Transaction health is monitored.
- [ ] Lock contention is monitored.
- [ ] Vacuum activity is monitored.
- [ ] WAL activity is monitored where applicable.
- [ ] Backup status is monitored.
- [ ] Database errors are recorded.
- [ ] Alerts have defined owners.
- [ ] Monitoring avoids exposing sensitive data.

## 16. Production readiness

Before production deployment, verify:

- [ ] PostgreSQL version is selected and supported.
- [ ] Production database infrastructure is provisioned.
- [ ] Network access is restricted.
- [ ] Database credentials are securely configured.
- [ ] Required extensions are installed.
- [ ] Database migrations are reviewed.
- [ ] Initial schema is deployed.
- [ ] Database backups are operational.
- [ ] Recovery procedures are documented.
- [ ] Monitoring and alerting are enabled.
- [ ] Connection capacity is reviewed.
- [ ] Storage capacity is sufficient.
- [ ] Security configuration is reviewed.
- [ ] Booking concurrency protections are verified.
- [ ] Application database connectivity is tested.
- [ ] Production recovery ownership is assigned.

## 17. Maintenance review

Use the following review table to track database maintenance activities.

| Activity | Owner | Frequency | Status |
|---|---|---|---|
| Backup verification | Operations | Scheduled | Pending |
| Restore testing | Operations | Periodic | Pending |
| Database health review | Backend/Operations | Regular | Pending |
| Slow query review | Backend | Regular | Pending |
| Index review | Backend | Periodic | Pending |
| Storage review | Operations | Regular | Pending |
| Security review | Security/Backend | Periodic | Pending |
| PostgreSQL version review | Backend/Operations | Periodic | Pending |

The responsible team should replace example owners and frequencies with actual operational assignments.

## 18. Completion criteria

The database implementation can be considered operationally ready when:

1. Database architecture is documented.
2. Schema and relationships are reviewed.
3. Critical business constraints are enforced.
4. Booking concurrency is protected.
5. Migrations are controlled.
6. Database security is implemented.
7. Backups are operational.
8. Restoration has been tested.
9. Monitoring is available.
10. Maintenance ownership is defined.
11. Production readiness checks are complete.

## 19. Related documentation

### Database

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Entity Relationship Diagram](entity-relationship-diagram.md)
- [Database Schema](database-schema.md)
- [Data Types and Conventions](data-types-and-conventions.md)
- [Indexing Strategy](indexing-strategy.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Relationships and Foreign Keys](relationships-and-foreign-keys.md)
- [Booking Data Model](booking-data-model.md)
- [Availability Data Model](availability-data-model.md)
- [Migration Strategy](migration-strategy.md)
- [Query Optimization](query-optimization.md)
- [Database Security](database-security.md)
- [Database Backup and Recovery](database-backup-and-recovery.md)
- [Database Maintenance](database-maintenance.md)

### Related technical sections

- [Backend Documentation](../backend/README.md)
- [DevOps Documentation](../devops/README.md)
- [Security Documentation](../security/README.md)
- [Testing Documentation](../testing/README.md)
- [Monitoring Documentation](../monitoring/README.md)

---

**Document status:** Database implementation and operational readiness checklist.

**Important:** Checklist items should be marked complete only after implementation or verification. Proposed infrastructure and operational practices must be confirmed against Pellora's actual deployment configuration.