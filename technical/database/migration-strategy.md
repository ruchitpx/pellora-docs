# Database Migration Strategy

## 1. Purpose

This document defines the database migration strategy for Pellora.

Pellora uses PostgreSQL as its primary database and Django ORM for data access and schema management.

Django migrations provide a version-controlled way to evolve the database as application requirements change.

The migration strategy aims to ensure that:

- Database changes are reviewed and reproducible.
- Schema changes remain consistent across environments.
- Existing production data is protected.
- Application deployments remain compatible with database changes.
- Risky migrations are handled safely.
- Recovery procedures are understood before production changes.

## 2. Migration principles

Follow these principles:

1. Use Django migrations for schema changes.
2. Commit migration files to Git.
3. Never make undocumented manual production schema changes.
4. Review generated migrations before applying them.
5. Separate schema changes from complex data transformations when appropriate.
6. Prefer backward-compatible changes.
7. Back up important data before high-risk migrations.
8. Test migrations against realistic datasets.
9. Avoid long-running locks on critical production tables.
10. Treat database rollback and application rollback as separate operations.

## 3. Migration architecture

The migration workflow is:

```mermaid
flowchart TD
    A["Developer updates Django models"] --> B["Generate migration"]
    B --> C["Review migration file"]
    C --> D["Run migration locally"]
    D --> E["Run migration tests"]
    E --> F["Commit migration to Git"]
    F --> G["CI validation"]
    G --> H["Apply to staging"]
    H --> I["Verify application behavior"]
    I --> J["Production approval"]
    J --> K["Apply production migration"]
    K --> L["Verify database and application"]
```

Django migration files describe changes to database structure and, where necessary, data.

They should be treated as application source code.

## 4. Django migration structure

Django creates migration files inside each application's `migrations` directory.

Example:

```text
pellora-back/
└── apps/
    ├── accounts/
    │   └── migrations/
    │       ├── __init__.py
    │       ├── 0001_initial.py
    │       ├── 0002_add_phone_verification.py
    │       └── 0003_add_account_status.py
    │
    ├── bookings/
    │   └── migrations/
    │       ├── __init__.py
    │       ├── 0001_initial.py
    │       └── 0002_add_booking_reference.py
    │
    └── providers/
        └── migrations/
            ├── __init__.py
            └── 0001_initial.py
```

Migration numbering is managed by Django.

Do not manually rename or reorder migration files after they have been shared with other developers or environments unless there is a carefully coordinated migration repair plan.

## 5. Generating migrations

After modifying Django models, generate migration files:

```bash
python manage.py makemigrations
```

To generate migrations for a specific application:

```bash
python manage.py makemigrations bookings
```

Inspect migration status:

```bash
python manage.py showmigrations
```

Review generated SQL where useful:

```bash
python manage.py sqlmigrate bookings 0002
```

The generated migration must be reviewed before it is committed.

A successful `makemigrations` command does not guarantee that the resulting database operation is safe for production.

## 6. Applying migrations

Apply pending migrations:

```bash
python manage.py migrate
```

Apply migrations in a particular application:

```bash
python manage.py migrate bookings
```

Django applies migrations according to their dependencies.

The application should not be considered ready until required migrations have completed successfully.

For production deployments, migration execution should be a controlled deployment step rather than an uncontrolled action performed independently by every application process.

## 7. Migration review checklist

Before committing a migration, review:

- Does the migration modify or remove existing data?
- Does it introduce a non-null field without a safe default or backfill?
- Does it create an index on a large table?
- Does it add a constraint that existing rows may violate?
- Does it rename or remove a column used by the deployed application?
- Does it require a PostgreSQL extension?
- Could it acquire a long-running table lock?
- Is the migration reversible?
- Does it contain expensive data processing?
- Has it been tested against realistic data?

Review migration dependencies when multiple Django applications are involved.

## 8. Schema migrations and data migrations

There are two major migration categories.

### 8.1 Schema migrations

Schema migrations modify database structure.

Examples:

- Create a table.
- Add a column.
- Remove a column.
- Add an index.
- Add a foreign key.
- Add a unique constraint.
- Change a column type.

Example:

```python
from django.db import migrations, models


class Migration(migrations.Migration):

    dependencies = [
        ("bookings", "0001_initial"),
    ]

    operations = [
        migrations.AddField(
            model_name="booking",
            name="reference",
            field=models.CharField(
                max_length=30,
                null=True,
            ),
        ),
    ]
```

### 8.2 Data migrations

Data migrations modify existing records.

Examples:

- Populate a new field.
- Normalize existing values.
- Convert legacy status values.
- Populate a new relationship.
- Backfill derived data.

Data migrations should be designed carefully because they may affect a large number of production records.

## 9. Writing data migrations

Django provides `RunPython` for custom data migration logic.

Example:

```python
from django.db import migrations


def populate_reference(apps, schema_editor):
    Booking = apps.get_model("bookings", "Booking")

    for booking in Booking.objects.filter(reference__isnull=True).iterator(
        chunk_size=500
    ):
        booking.reference = f"PEL-{booking.pk}"
        booking.save(update_fields=["reference"])


class Migration(migrations.Migration):

    dependencies = [
        ("bookings", "0002_add_booking_reference"),
    ]

    operations = [
        migrations.RunPython(
            populate_reference,
            reverse_code=migrations.RunPython.noop,
        ),
    ]
```

This example is illustrative.

For production use:

- Use historical models from `apps.get_model()`.
- Avoid importing current application models.
- Process large datasets in batches.
- Avoid unnecessary per-row database operations.
- Consider transaction duration and locking.
- Define reverse behavior where possible.
- Validate the resulting data.

A no-op reverse operation does not restore the original data. Use it only when that limitation is acceptable.

## 10. Adding non-null fields safely

Adding a non-null field to an existing populated table can fail if existing records have no value.

A safer approach is to split the change into stages.

### Stage 1: Add a nullable field

```python
new_field = models.CharField(
    max_length=100,
    null=True,
    blank=True,
)
```

### Stage 2: Backfill existing records

Use a data migration or a controlled background operation to populate values.

### Stage 3: Enforce non-null behavior

After verifying that all required records contain valid values, alter the field to be non-null.

This approach reduces deployment risk and provides more control over large datasets.

## 11. Backward-compatible migrations

Production deployments may temporarily run old and new application versions simultaneously.

Database changes should account for this.

Prefer the expand-and-contract approach.

### 11.1 Expand phase

Introduce the new database structure without immediately removing the old structure.

Examples:

- Add a new nullable column.
- Add a new table.
- Add a new index.
- Introduce a new relationship.

### 11.2 Application transition phase

Deploy application code that supports both the old and new structures where required.

Possible steps:

- Write to both fields temporarily.
- Read from the new field with a fallback.
- Backfill existing records.
- Validate consistency.

### 11.3 Contract phase

After old application versions no longer depend on the previous structure:

- Remove obsolete fields.
- Remove obsolete indexes.
- Remove unused tables.
- Remove temporary compatibility code.

This approach reduces the chance that an application deployment will fail because of a schema change.

## 12. Renaming columns and tables

A column rename can break an older application version that still expects the original column.

For important production tables, consider a staged transition:

1. Add the new column.
2. Deploy code that supports both columns.
3. Backfill existing data.
4. Switch reads to the new column.
5. Switch writes according to the compatibility plan.
6. Verify consistency.
7. Remove the old column in a later deployment.

Django's `RenameField` operation is useful, but it should not automatically be assumed safe during rolling deployments.

The same principle applies to table renames.

## 13. Index migrations

Indexes improve query performance but can affect production availability during creation.

For large PostgreSQL tables, consider concurrent index creation.

Django supports PostgreSQL-specific concurrent index operations through its PostgreSQL migration operations.

Example:

```python
from django.contrib.postgres.operations import AddIndexConcurrently
from django.db import migrations, models


class Migration(migrations.Migration):
    atomic = False

    dependencies = [
        ("bookings", "0001_initial"),
    ]

    operations = [
        AddIndexConcurrently(
            model_name="booking",
            index=models.Index(
                fields=["staff", "start_at"],
                name="booking_staff_start_idx",
            ),
        ),
    ]
```

Important considerations:

- Concurrent index operations cannot run inside a normal atomic transaction.
- The migration must use an appropriate non-atomic configuration.
- Failed concurrent index creation may leave an invalid index that requires cleanup.
- Production query plans should be reviewed after the index is created.

Do not use concurrent index operations automatically for every index. Evaluate table size, traffic, and deployment requirements.

## 14. Constraint migrations

Constraints protect database integrity.

Pellora may require:

- Unique constraints.
- Check constraints.
- Foreign-key constraints.
- Booking overlap exclusion constraints.

Before adding a constraint:

1. Identify existing records that violate it.
2. Clean or correct invalid data.
3. Validate the intended business rule.
4. Consider lock and table-scan impact.
5. Apply the constraint using an appropriate deployment strategy.

For large PostgreSQL tables, some constraint types can be introduced with reduced validation impact using database-specific techniques such as adding a constraint as `NOT VALID` and validating it later.

Django may require custom SQL or specialized migration operations for advanced PostgreSQL workflows.

## 15. PostgreSQL extensions

Pellora may use PostgreSQL extensions such as `btree_gist` for booking overlap prevention.

Extension setup should be version-controlled where practical.

Example:

```python
from django.contrib.postgres.operations import BtreeGistExtension
from django.db import migrations


class Migration(migrations.Migration):
    operations = [
        BtreeGistExtension(),
    ]
```

Important considerations:

- Verify extension availability in the target PostgreSQL environment.
- Confirm deployment permissions.
- Test the migration in staging.
- Ensure extension dependencies are applied before dependent constraints.
- Document any platform-specific restrictions.

The extension must exist before the exclusion constraint that depends on it is created.

## 16. Booking migration considerations

Booking data is business-critical.

Schema changes affecting bookings require additional review.

Examples include:

- Changing booking statuses.
- Modifying appointment start or end fields.
- Adding staff relationships.
- Changing service duration storage.
- Modifying booking location fields.
- Introducing payment relationships.

Important rules:

- Preserve historical booking information.
- Do not silently change appointment times.
- Use UTC-aware timestamps.
- Preserve the approved booking status lifecycle.
- Maintain overlap prevention.
- Validate foreign-key relationships.
- Consider active bookings during data transformations.

The active booking statuses initially include:

- `requested`
- `confirmed`

The booking exclusion constraint must continue to protect against overlapping active appointments for the same staff member.

## 17. Migration testing

Every migration should be tested before production.

### 17.1 Development testing

Run:

```bash
python manage.py makemigrations --check --dry-run
python manage.py migrate
python manage.py showmigrations
```

These commands help detect model changes without migrations and verify migration application.

### 17.2 Test database validation

Test migrations against PostgreSQL.

Do not rely only on SQLite for migrations that use PostgreSQL-specific features.

### 17.3 Upgrade testing

Verify that the database can move from a representative previous schema version to the latest version.

Test with representative data, including:

- Existing users.
- Provider businesses.
- Staff records.
- Services.
- Bookings.
- Availability schedules.
- Notification records.

### 17.4 Data validation

After a data migration, verify:

- Expected record counts.
- Required fields are populated.
- Foreign-key relationships remain valid.
- Unique values remain unique.
- Business rules remain satisfied.
- Historical booking information is preserved.

## 18. Migration rollback

Django supports reversing migrations where operations are reversible.

Inspect migration history:

```bash
python manage.py showmigrations
```

Reverse to a previous migration:

```bash
python manage.py migrate bookings 0002
```

The command is illustrative; use the actual target migration in the environment.

### 18.1 Important limitations

Not every migration can be safely reversed.

Examples:

- Deleting a column may permanently remove its data.
- A data migration may not preserve the original values.
- External side effects cannot automatically be undone.
- A migration may depend on data that has since changed.

Before reversing a migration, determine whether it is reversible and whether the reverse operation preserves the required business data.

### 18.2 Application rollback versus database rollback

Application rollback and database rollback are different operations.

An older application version may be incompatible with a newer database schema.

Prefer forward-compatible migrations so that application rollback does not require immediate database rollback.

If a database change must be reversed, use a reviewed recovery procedure.

## 19. Production migration deployment

Production migrations should be part of the controlled deployment process.

Recommended sequence:

1. Review the migration.
2. Confirm the target release.
3. Check database health.
4. Confirm backup and recovery readiness where appropriate.
5. Apply the migration.
6. Verify migration completion.
7. Deploy or activate compatible application code.
8. Run health checks.
9. Verify critical application workflows.
10. Monitor database performance and application errors.

For a deployment involving multiple application instances, avoid having every instance independently run migrations at startup.

Use one controlled migration execution step.

## 20. Large data migrations

Large data migrations can affect database performance.

Potential risks include:

- Long-running transactions.
- High database load.
- Table locks.
- Replication lag, if replication is used.
- Increased storage consumption.
- Deployment timeouts.

For large transformations, consider:

- Batched updates.
- Background processing.
- A temporary compatibility schema.
- Progress tracking.
- Checkpointing.
- Resumable operations.
- Separate cleanup migrations.

A background backfill should be idempotent so it can safely resume after interruption.

Do not place an unbounded, expensive data transformation into an ordinary deployment migration without evaluating its operational impact.

## 21. Migration conflicts

Multiple developers may create migrations from the same previous migration state.

This can create parallel migration branches.

Django can detect conflicts:

```bash
python manage.py makemigrations --check
```

Inspect migration dependencies and the application's migration graph.

When necessary, create a merge migration:

```bash
python manage.py makemigrations --merge
```

Review the generated merge migration.

A merge migration resolves the dependency graph. It does not automatically resolve conflicting schema or business changes.

If the underlying changes conflict, coordinate with the relevant developers and produce a coherent migration sequence.

## 22. CI/CD migration validation

The CI pipeline should validate migration consistency.

Recommended checks:

```bash
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py migrate --noinput
python manage.py test
```

The pipeline should use PostgreSQL when validating PostgreSQL-specific migration behavior.

Additional checks may include:

- Migration graph validation.
- Fresh database installation.
- Upgrade from a previous schema.
- Data migration tests.
- Migration SQL review for high-risk changes.

Production migration execution should require the appropriate deployment permissions and approval process.

## 23. Operational monitoring

During and after migrations, monitor:

- Migration duration.
- Database CPU and memory.
- Active connections.
- Long-running queries.
- Lock waits.
- Deadlocks.
- Disk usage.
- Application error rates.
- API latency.
- Background task failures.

For critical migrations, define a clear stopping and recovery procedure before execution.

Do not terminate database operations blindly when a migration appears slow. Determine whether it is blocked, still progressing, or performing an expected table operation.

## 24. Migration documentation standards

Every significant migration should have a clear description.

For high-risk migrations, document:

- Purpose.
- Affected tables and columns.
- Expected data changes.
- Estimated execution characteristics.
- Compatibility requirements.
- Backup requirements.
- Rollback limitations.
- Validation queries.
- Deployment order.
- Recovery procedure.

This information may be maintained in the migration pull request, deployment plan, or a dedicated operational change record.

## 25. Review checklist

### Development

- [ ] Django models are updated correctly.
- [ ] Migration files are generated.
- [ ] Generated operations are reviewed.
- [ ] Migration dependencies are valid.
- [ ] Data migrations use historical models.
- [ ] Reversibility is understood.

### Data integrity

- [ ] Existing records are preserved.
- [ ] Required fields are populated safely.
- [ ] Constraints are validated.
- [ ] Foreign-key relationships remain valid.
- [ ] Booking history is protected.
- [ ] Timezone and timestamp behavior remains correct.

### Deployment

- [ ] PostgreSQL compatibility is verified.
- [ ] Migration runs successfully in staging.
- [ ] Production backup requirements are reviewed.
- [ ] Application compatibility is confirmed.
- [ ] Migration execution is controlled.
- [ ] Health checks are completed.

### Recovery

- [ ] Rollback limitations are understood.
- [ ] Database recovery procedures are available.
- [ ] Application rollback compatibility is reviewed.
- [ ] Post-migration validation is defined.
- [ ] Responsible owners are identified.

## 26. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Schema](database-schema.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Indexing Strategy](indexing-strategy.md)
- [Query Optimization](query-optimization.md)
- [Database Backup and Recovery](database-backup-and-recovery.md)
- [Database Operations](../devops/database-operations.md)
- [Release Management](../devops/release-management.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)
- [Disaster Recovery](../devops/disaster-recovery.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** Migration commands and examples are illustrative. Production migration procedures must be validated against the deployed PostgreSQL version, Django version, table sizes, application deployment model, and recovery requirements.