# Database Documentation

## 1. Overview

This section contains the database architecture, design standards, data modeling conventions, operational procedures, and maintenance guidelines for Pellora.

Pellora uses PostgreSQL as its primary relational database.

The database stores and manages information required by the platform, including:

- User accounts and authentication-related records.
- Customer profiles.
- Provider profiles and business information.
- Staff members and provider teams.
- Services and service categories.
- Service pricing and duration.
- Provider availability and working schedules.
- Bookings and booking locations.
- Notifications and communication records.
- Payments and refunds when payment functionality is introduced.
- Uploaded file metadata.
- Audit records.
- Integration and background operation records.

The Django backend accesses the database and enforces application-level business rules.

Angular and Flutter applications must access application data through the backend REST API rather than connecting directly to PostgreSQL.

## 2. Database technology

| Component | Technology |
|---|---|
| Primary database | PostgreSQL |
| Backend integration | Django ORM |
| Database migrations | Django migrations |
| Database access | Django Database API |
| Development database | PostgreSQL |
| Automated testing | PostgreSQL test database |
| Production database | PostgreSQL |
| Schema management | Version-controlled migrations |

PostgreSQL is selected because it provides relational integrity, transactional operations, indexing, concurrency control, and advanced constraints.

The exact PostgreSQL version and production hosting platform should be documented in deployment configuration when finalized.

## 3. Database architecture

Pellora follows a centralized database access architecture.

```mermaid
flowchart TD
    A["Angular Web Application"] --> B["Django REST API"]
    C["Flutter Mobile Application"] --> B
    D["Admin Interface"] --> B
    B --> E["Django ORM"]
    E --> F["PostgreSQL Database"]
    F --> G["Database Tables"]
    F --> H["Indexes and Constraints"]
    F --> I["Transactions"]
    F --> J["Backup and Recovery"]
```

### 3.1 Database access rules

- Django is the primary application layer that accesses PostgreSQL.
- Frontend applications must not connect directly to the database.
- Business rules must be enforced by the backend.
- Database constraints must protect critical data integrity requirements.
- Database migrations must be version-controlled.
- Production database access must be restricted.
- Database credentials must be managed securely.

## 4. Database documentation structure

The database documentation is organized into the following files:

```text
technical/
└── database/
    ├── README.md
    ├── database-architecture.md
    ├── database-design-principles.md
    ├── entity-relationship-diagram.md
    ├── database-schema.md
    ├── data-types-and-conventions.md
    ├── indexing-strategy.md
    ├── constraints-and-integrity.md
    ├── relationships-and-foreign-keys.md
    ├── booking-data-model.md
    ├── availability-data-model.md
    ├── user-and-provider-data-model.md
    ├── notification-data-model.md
    ├── migration-strategy.md
    ├── query-optimization.md
    ├── database-security.md
    ├── database-backup-and-recovery.md
    ├── database-maintenance.md
    └── database-checklist.md
```

## 5. Database design principles

Pellora database design should follow these principles:

### 5.1 Relational consistency

Use relational tables and foreign keys to represent relationships between application entities.

Avoid unnecessary duplication of business data.

### 5.2 Data integrity

Use appropriate:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Not-null constraints.
- Exclusion constraints where required.

Application validation should complement database constraints rather than replace them.

### 5.3 Normalization

Use normalization to reduce unnecessary duplication and update anomalies.

Denormalization may be introduced when there is a clear performance or reporting justification.

### 5.4 Transaction safety

Use database transactions for operations that require multiple related changes to succeed or fail together.

Booking creation, booking state changes, and payment-related updates require careful transaction design.

### 5.5 Scalability

Design tables, indexes, and queries with expected data growth in mind.

Avoid premature complexity while ensuring that critical workflows can scale.

### 5.6 Maintainability

Database schema changes must be implemented through Django migrations and reviewed before deployment.

## 6. Core business entities

The database is expected to support the following logical entities.

| Entity | Purpose |
|---|---|
| User | Authentication and account identity |
| CustomerProfile | Customer-specific information |
| ProviderProfile | Provider business information |
| StaffMember | Provider team members |
| ServiceCategory | Service classification |
| Service | Bookable service |
| ProviderService | Provider-specific service configuration |
| Availability | Provider or staff availability |
| Booking | Customer booking |
| BookingLocation | Service delivery location information |
| Notification | Notification records |
| DeviceToken | Mobile device registration |
| Payment | Payment records when introduced |
| Refund | Refund records when introduced |
| MediaFile | Uploaded file metadata |
| AuditLog | Security and business audit history |

The actual schema may introduce additional entities as implementation requirements evolve.

## 7. Booking-related database requirements

Booking is one of Pellora's most important database domains.

The database must support:

- Customer-to-provider relationships.
- Provider service selection.
- Staff assignment.
- Booking date and time.
- Service duration.
- Booking location.
- Booking status.
- Price snapshots.
- Cancellation information.
- Creation and update timestamps.

### 7.1 Booking statuses

The supported booking statuses are:

| Status | Meaning |
|---|---|
| `requested` | Booking has been submitted and awaits confirmation |
| `confirmed` | Booking has been accepted |
| `completed` | Service has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend or receive the service as agreed |

Valid status transitions must be enforced by backend business logic.

### 7.2 Booking locations

The supported booking location types are:

| Location | Meaning |
|---|---|
| `at_provider` | Service takes place at the provider's location |
| `at_customer_home` | Service takes place at the customer's home |
| `at_event_venue` | Service takes place at an event venue |

Location-specific fields should be validated according to the selected location type.

### 7.3 Timezone handling

- Store booking timestamps in UTC.
- Display booking times in the relevant business timezone.
- Use `Asia/Kolkata` as the default business timezone.
- Handle daylight-saving transitions for businesses operating in other regions.
- Avoid relying on the database server's local timezone.

### 7.4 Booking overlap prevention

PostgreSQL should enforce protection against overlapping active bookings for the same staff member.

A suitable implementation can use:

- The `btree_gist` extension.
- A timestamp range for booking intervals.
- An exclusion constraint.
- Appropriate status filtering.

Application-level availability checks must be combined with database-level concurrency protection.

## 8. Database development workflow

Database changes should follow a controlled development process.

1. Identify the schema change.
2. Update the Django model.
3. Generate a migration.
4. Review the migration.
5. Apply it locally.
6. Run relevant automated tests.
7. Verify database constraints.
8. Commit the model and migration together.
9. Deploy through the approved release process.
10. Verify the production database state.

Example commands:

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py showmigrations
python manage.py sqlmigrate app_name migration_name
```

Do not manually modify production tables without an approved and documented procedure.

## 9. Database security

Database security must include:

- Restricted network access.
- Strong authentication.
- Least-privilege database roles.
- Secure credential storage.
- Encrypted connections where supported.
- Protected backups.
- Controlled administrative access.
- Auditing of sensitive operations.
- Regular patching.
- Monitoring of unusual database activity.

Production database credentials must never be exposed to frontend or mobile applications.

## 10. Backup and recovery

Database backup procedures must support recovery from:

- Accidental deletion.
- Data corruption.
- Infrastructure failure.
- Deployment-related issues.
- Security incidents.

Backup documentation should define:

- Backup frequency.
- Retention period.
- Storage location.
- Encryption requirements.
- Restore procedures.
- Recovery objectives.
- Backup verification.
- Periodic recovery testing.

Backup success must be verified through monitoring and restore exercises.

## 11. Database performance

Database performance should be monitored and optimized through:

- Appropriate indexes.
- Efficient ORM queries.
- Query plan analysis.
- Connection management.
- Pagination.
- Avoidance of N+1 queries.
- Appropriate transaction boundaries.
- Database statistics maintenance.
- Monitoring slow queries and lock contention.

Do not add indexes without considering their effect on write performance and storage.

## 12. Testing requirements

Database changes must be covered by automated tests.

Tests should verify:

- Model creation and validation.
- Foreign-key relationships.
- Unique constraints.
- Check constraints.
- Exclusion constraints.
- Transaction behavior.
- Migration correctness.
- Query behavior.
- Concurrent booking operations.
- Backup and recovery procedures where applicable.

Use PostgreSQL for tests that depend on PostgreSQL-specific features.

SQLite should not be treated as a substitute for PostgreSQL when testing exclusion constraints or other database-specific behavior.

## 13. Documentation standards

Each database documentation file should explain:

- Purpose and scope.
- Relevant entities and relationships.
- Data integrity requirements.
- Django implementation considerations.
- Query and indexing considerations.
- Security implications.
- Migration requirements.
- Testing expectations.
- Operational considerations.

Examples should remain consistent with the actual Pellora technology stack.

## 14. Related documentation

This section works alongside:

- `technical/backend/database-configuration.md`
- `technical/backend/models-and-relationships.md`
- `technical/backend/backup-and-recovery.md`
- `technical/backend/data-import-and-export.md`
- `technical/backend/performance-and-optimization.md`
- `technical/security/database-security.md`
- `technical/devops/database-operations.md`
- `technical/testing/test-data-management.md`

## 15. Maintenance

Database documentation must be updated whenever:

- A database entity is introduced or removed.
- A relationship changes.
- A migration strategy changes.
- New database constraints are introduced.
- Indexing requirements change.
- Booking data requirements change.
- Security or retention requirements change.
- Backup and recovery procedures change.

The backend team is responsible for ensuring that database documentation remains consistent with the actual Django models and PostgreSQL schema.
