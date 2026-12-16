# Database Architecture

## 1. Purpose

This document describes the database architecture used by Pellora, including database responsibilities, application connectivity, logical data organization, transaction management, data integrity, and operational considerations.

Pellora uses PostgreSQL as its primary relational database, with Django ORM providing the application's database access layer.

The architecture is designed to support customer bookings, provider operations, service management, availability, notifications, and future payment functionality.

## 2. Architecture overview

Pellora follows a centralized database architecture.

All application clients communicate with the Django backend through the REST API. The backend validates requests, applies business rules, and accesses PostgreSQL through Django ORM.

```mermaid
flowchart TD
    subgraph Clients["Application Clients"]
        A["Angular Web Application"]
        B["Flutter Mobile Application"]
        C["Administrative Interface"]
    end

    subgraph Backend["Django Backend"]
        D["Django REST API"]
        E["Authentication and Authorization"]
        F["Business Services"]
        G["Django ORM"]
    end

    subgraph Database["PostgreSQL"]
        H["User and Profile Data"]
        I["Provider and Service Data"]
        J["Availability and Booking Data"]
        K["Notifications and Integrations"]
        L["Audit and Operational Data"]
    end

    A --> D
    B --> D
    C --> D

    D --> E
    E --> F
    F --> G

    G --> H
    G --> I
    G --> J
    G --> K
    G --> L
```

### 2.1 Core architectural decisions

| Area | Decision |
|---|---|
| Database | PostgreSQL |
| Backend | Django |
| ORM | Django ORM |
| Schema management | Django migrations |
| Primary database access | Backend only |
| Application clients | Angular and Flutter |
| Transaction management | PostgreSQL transactions |
| Time storage | UTC |
| Default business timezone | Asia/Kolkata |

The PostgreSQL version, production hosting platform, and connection-pooling implementation remain deployment decisions.

## 3. Database responsibilities

The database is responsible for persistent storage and relational consistency.

### 3.1 Account and identity data

Stores:

- User accounts.
- Authentication-related records.
- Customer profiles.
- Provider profiles.
- Staff records.
- Account status and relevant preferences.

Authentication and authorization decisions remain enforced by the backend.

### 3.2 Provider and service data

Stores:

- Provider business information.
- Provider locations.
- Staff members.
- Service categories.
- Service definitions.
- Provider-specific service availability.
- Prices and durations.
- Service configuration.

Provider-specific service data must be modeled separately from global service categories where appropriate.

### 3.3 Availability data

Stores information required to determine when services can be booked.

Examples:

- Staff working schedules.
- Availability rules.
- Breaks and blocked periods.
- Time-off records.
- Existing bookings.
- Provider operating hours.

Availability calculation is performed by backend business logic.

The database provides the persistent records and constraints needed to make availability decisions safely.

### 3.4 Booking data

Stores:

- Customer reference.
- Provider reference.
- Service reference.
- Staff assignment where applicable.
- Booking date and time.
- Booking duration.
- Booking location.
- Booking status.
- Price snapshots.
- Cancellation details.
- Audit timestamps.

Booking data must remain consistent even when external integrations fail.

### 3.5 Integration and notification data

May include:

- Notification records.
- Device registration tokens.
- Email operation records.
- Webhook event records.
- Integration operation records.
- Background task references.
- File metadata.

The exact division between application tables and external task-processing infrastructure depends on the final implementation.

### 3.6 Audit data

Stores security-sensitive and business-critical events where audit records are required.

Examples:

- Booking status changes.
- Provider configuration changes.
- Sensitive administrative actions.
- Account permission changes.
- Payment-related state changes when introduced.

Audit records should be separate from ordinary application logs.

## 4. Logical database organization

The database can be organized into logical application domains.

```mermaid
flowchart TD
    A["Identity Domain"] --> B["Customer Domain"]
    A --> C["Provider Domain"]
    C --> D["Staff and Service Domain"]
    D --> E["Availability Domain"]
    B --> F["Booking Domain"]
    C --> F
    D --> F
    E --> F
    F --> G["Notification Domain"]
    F --> H["Payment Domain (Future)"]
    A --> I["Audit Domain"]
    F --> I
```

These domains describe logical responsibilities, not necessarily separate PostgreSQL databases or schemas.

A single PostgreSQL database is the initial architecture.

## 5. Data ownership and access

### 5.1 Backend ownership

Django is the authoritative application layer for:

- Data validation.
- Permission checks.
- Booking rules.
- Availability rules.
- Booking state transitions.
- Price calculation.
- Integration coordination.
- Audit event generation.

### 5.2 Client access

Angular and Flutter must use authenticated REST API endpoints.

Clients must not:

- Connect directly to PostgreSQL.
- Execute database queries.
- Modify booking statuses without backend validation.
- Determine authoritative availability independently.
- Trust client-provided prices as final values.

### 5.3 Database access control

Database access should be restricted by role.

Suggested logical roles:

| Role | Responsibility |
|---|---|
| Application role | Normal backend database operations |
| Migration role | Schema changes |
| Read-only operational role | Approved diagnostic queries |
| Backup role | Backup and recovery operations |
| Administrative role | Controlled database administration |

The actual roles and privileges must be configured according to the deployment environment.

The application should not use a PostgreSQL superuser account for normal runtime operations.

## 6. Data modeling architecture

Pellora should use relational modeling with explicit entity relationships.

### 6.1 Primary keys

Every primary entity should have a stable unique identifier.

Django's default primary-key strategy may be used initially, or UUID fields may be selected where they provide clear benefits.

The identifier strategy should be consistent and documented.

### 6.2 Foreign keys

Use foreign keys to represent relationships such as:

- Customer to user.
- Provider profile to user or business account.
- Staff member to provider.
- Service to provider service configuration.
- Booking to customer.
- Booking to provider.
- Booking to service.
- Booking to staff member.

Foreign-key deletion behavior must be chosen carefully.

For important business records, prefer preserving historical information rather than cascading deletion indiscriminately.

### 6.3 Historical snapshots

Some booking values should be stored as snapshots rather than relying entirely on current related records.

Examples:

- Service name at booking time.
- Agreed price.
- Booked duration.
- Relevant location details.

This protects historical booking information when providers later modify their service configuration.

## 7. Booking data architecture

Booking is a critical transactional domain.

### 7.1 Booking status

Supported statuses:

| Status | Description |
|---|---|
| `requested` | Customer submitted a booking request |
| `confirmed` | Provider accepted the booking |
| `completed` | Service was completed |
| `cancelled` | Booking was cancelled |
| `no_show` | Customer did not attend or receive the service as agreed |

Valid transitions must be controlled by backend business logic.

### 7.2 Booking location

Supported values:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

The associated address and location fields should be validated according to the selected type.

### 7.3 Time representation

Store timestamps in UTC.

Use timezone-aware Django datetime values and PostgreSQL timestamp handling.

Convert timestamps into the relevant business timezone for display and scheduling.

The default business timezone is `Asia/Kolkata`.

### 7.4 Booking overlap prevention

The database must help prevent conflicting active bookings.

For staff-assigned bookings, PostgreSQL exclusion constraints can prevent overlapping time ranges.

A conceptual example:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings_booking
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING GIST (
    staff_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (
    staff_id IS NOT NULL
    AND status IN ('requested', 'confirmed')
);
```

This is an illustrative SQL design. The final implementation must match the actual Django table names, fields, status rules, and migration strategy.

Using the half-open interval `[)` allows one booking to end at the exact time another booking begins.

The application must still perform availability validation before attempting booking creation.

## 8. Transaction management

Transactions protect operations involving multiple related database changes.

### 8.1 Booking creation

A booking creation transaction may involve:

1. Validating customer and provider references.
2. Validating service configuration.
3. Checking staff availability.
4. Calculating the booking duration and price.
5. Creating the booking.
6. Creating related records or audit events.
7. Recording an outbox event where required.
8. Committing the transaction.

If any required database operation fails, the transaction should roll back.

### 8.2 Booking status changes

Status changes should be performed within controlled transactions when multiple records must remain consistent.

For example, confirmation may update:

- Booking status.
- Confirmation timestamp.
- Audit history.
- Notification outbox event.

External notification delivery should generally happen after the transaction commits, rather than while holding database locks.

### 8.3 Concurrency

Concurrent booking attempts must be handled safely.

Use:

- Database constraints.
- Appropriate transaction isolation.
- Row-level locking where appropriate.
- Unique constraints.
- Idempotency.
- Conflict handling.

Do not rely exclusively on a preliminary availability query to prevent booking conflicts.

## 9. Indexing architecture

Indexes should support common application queries.

Important query patterns include:

- User lookup by email or configured identity field.
- Provider lookup by location and status.
- Services by provider.
- Staff by provider.
- Availability by staff and date.
- Bookings by customer.
- Bookings by provider.
- Bookings by staff and time.
- Notifications by recipient and status.
- Pending integration operations by retry time.

Use indexes based on actual query patterns and query plans.

Avoid unnecessary indexes because they increase storage requirements and write overhead.

Detailed indexing decisions are documented in `indexing-strategy.md`.

## 10. Database migrations

Django migrations are the standard mechanism for changing the database schema.

Requirements:

- Model changes must be accompanied by migrations.
- Migration files must be committed to Git.
- Migrations must be reviewed.
- Destructive operations must receive additional scrutiny.
- Production migrations must follow the release process.
- Migration rollback behavior must be understood.
- Large data changes should be planned carefully.

For changes involving application and database compatibility, prefer an expand-and-contract strategy.

## 11. Connection management

Database connections should be configured for the backend workload.

Consider:

- Connection limits.
- Connection reuse.
- Connection lifetime.
- Connection pooling where appropriate.
- Worker concurrency.
- Database server capacity.
- Long-running transactions.

The final connection strategy depends on the deployment environment.

Monitor connection saturation and avoid allowing workers or application processes to exceed available database capacity.

## 12. Data integrity

Use multiple layers of protection.

### Application layer

Django validates:

- Required values.
- Business rules.
- User permissions.
- Allowed state transitions.
- Domain-specific conditions.

### Database layer

PostgreSQL enforces:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Exclusion constraints.
- Not-null constraints.

Application validation and database constraints should work together.

## 13. Database security architecture

Protect the database through:

- Private network access.
- Strong authentication.
- Least-privilege roles.
- Secure connection configuration.
- Credential management.
- Backup encryption.
- Administrative access controls.
- Database activity monitoring.
- Regular security updates.

Production database access should not be publicly exposed unless there is an explicitly reviewed and secured requirement.

Sensitive information should be protected through appropriate application and storage controls.

## 14. Backup and recovery architecture

The database backup strategy must support the required recovery objectives.

Possible mechanisms include:

- Periodic logical backups.
- PostgreSQL physical backups.
- Write-ahead log archiving.
- Point-in-time recovery where configured.
- Encrypted backup storage.
- Off-site or separate failure-domain copies.

The actual backup mechanism depends on the selected infrastructure.

Backups must be tested through restoration exercises.

See `database-backup-and-recovery.md` for detailed procedures.

## 15. Database performance architecture

Performance optimization should focus on actual application workload.

Important areas:

- Query efficiency.
- Index design.
- Connection management.
- Transaction duration.
- Lock contention.
- Pagination.
- Bulk operations.
- Table growth.
- Database maintenance.
- Slow-query monitoring.

Django ORM operations should use appropriate tools such as:

- `select_related()`
- `prefetch_related()`
- `only()`
- `defer()`
- `bulk_create()`
- `bulk_update()`

Use these methods only when they improve the relevant query or workload.

## 16. Testing architecture

Database tests should run against PostgreSQL when they depend on PostgreSQL-specific functionality.

Test:

- Model relationships.
- Foreign-key behavior.
- Unique constraints.
- Check constraints.
- Booking exclusion constraints.
- Concurrent booking creation.
- Transaction rollback.
- Migration behavior.
- Query correctness.
- Data integrity.

SQLite may be useful for some isolated tests but must not replace PostgreSQL tests for database-specific constraints.

## 17. Scalability considerations

The initial architecture uses one primary PostgreSQL database.

Future scalability options may include:

- Read replicas.
- Connection pooling.
- Query optimization.
- Table partitioning.
- Archival of historical data.
- Caching frequently accessed information.
- Separating analytical workloads.
- Database resource scaling.

These should be introduced based on measured requirements rather than assumed future complexity.

Booking consistency must remain a priority when introducing replicas or distributed data access.

## 18. Implementation checklist

### Architecture

- [ ] PostgreSQL is configured as the primary database.
- [ ] Django ORM is the primary database access layer.
- [ ] Frontend clients access data only through the backend.
- [ ] Logical data domains are documented.
- [ ] Database ownership and access responsibilities are defined.

### Data modeling

- [ ] Primary keys are consistent.
- [ ] Foreign-key relationships are defined.
- [ ] Historical booking values are preserved where required.
- [ ] Booking statuses are represented consistently.
- [ ] Booking locations are represented consistently.
- [ ] UTC timestamp storage is configured.

### Integrity and transactions

- [ ] Critical constraints are implemented.
- [ ] Booking overlap prevention is implemented.
- [ ] Booking operations use appropriate transactions.
- [ ] Concurrent booking behavior is tested.
- [ ] Idempotency is implemented where required.

### Operations

- [ ] Database roles are configured.
- [ ] Connections are managed appropriately.
- [ ] Migrations are version-controlled.
- [ ] Backups are configured.
- [ ] Recovery procedures are tested.
- [ ] Database performance is monitored.
- [ ] Database security is reviewed.

## 19. Related documentation

- `database-design-principles.md`
- `entity-relationship-diagram.md`
- `database-schema.md`
- `data-types-and-conventions.md`
- `indexing-strategy.md`
- `constraints-and-integrity.md`
- `relationships-and-foreign-keys.md`
- `booking-data-model.md`
- `availability-data-model.md`
- `user-and-provider-data-model.md`
- `notification-data-model.md`
- `migration-strategy.md`
- `query-optimization.md`
- `database-security.md`
- `database-backup-and-recovery.md`
- `database-maintenance.md`
- `database-checklist.md`
- `technical/backend/database-configuration.md`
- `technical/backend/models-and-relationships.md`

## 20. Maintenance

This document must be updated when:

- Database technology or architecture changes.
- New application domains are introduced.
- Core entity relationships change.
- Booking consistency rules change.
- Database connection architecture changes.
- Backup and recovery architecture changes.
- Scalability requirements introduce new database components.

The backend team is responsible for keeping this architecture aligned with the actual PostgreSQL schema and Django implementation.
