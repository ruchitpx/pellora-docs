# Constraints and Data Integrity

## 1. Purpose

This document defines the database constraints and integrity rules for Pellora.

Database constraints ensure that stored data remains valid even when:

- Multiple users submit requests simultaneously.
- Application-level validation is bypassed.
- Background tasks update records.
- Data is imported or modified through administrative operations.
- Multiple backend processes access the same records concurrently.

Pellora uses PostgreSQL as its primary database and Django ORM for database access.

Important business rules must be enforced at the appropriate layers. Application validation provides useful user feedback, while database constraints provide the final protection for rules that can be represented at the database level.

## 2. Data integrity principles

Follow these principles:

1. Keep stored data valid and internally consistent.
2. Enforce critical invariants in PostgreSQL wherever possible.
3. Use Django model validation for understandable application-level errors.
4. Never rely exclusively on frontend validation.
5. Use transactions for operations that modify related records.
6. Protect concurrent operations using database constraints and appropriate locking.
7. Define explicit deletion behavior for relationships.
8. Avoid silently discarding important business records.
9. Make migrations reviewable and reversible where practical.
10. Keep database constraints consistent with backend business rules.

## 3. Types of database constraints

PostgreSQL provides several constraint types.

| Constraint | Purpose | Pellora examples |
|---|---|---|
| Primary key | Uniquely identifies a row | User, provider, booking |
| Foreign key | Ensures referenced records exist | Booking customer, provider, staff |
| Unique | Prevents duplicate values or combinations | Provider-service association |
| Check | Validates a row's values | Positive duration, valid amount |
| Exclusion | Prevents conflicting values across rows | Overlapping active staff bookings |
| Not null | Requires a value | Booking start time |
| Default | Supplies a value when omitted | Default status |

Constraints should be chosen according to the actual business invariant.

## 4. Primary-key constraints

Every application table should have a primary key.

Django example:

```python
class Booking(models.Model):
    id = models.BigAutoField(primary_key=True)
```

Alternatively, UUID primary keys may be used where appropriate.

The project should choose a consistent primary-key strategy and use it across related models unless a documented exception is justified.

Primary keys must:

- Be unique.
- Never be reused.
- Remain stable after creation.
- Be referenced through proper foreign keys.
- Avoid exposing sensitive information.

A primary key is an identifier, not an authorization mechanism.

## 5. Foreign-key constraints

Foreign keys preserve relationships between records.

Examples:

- A booking belongs to a customer.
- A booking belongs to a provider.
- A booking may reference an assigned staff member.
- A provider service belongs to a provider.
- An availability schedule belongs to staff or a provider, according to the selected model.

Django example:

```python
class Booking(models.Model):
    customer = models.ForeignKey(
        "accounts.User",
        on_delete=models.PROTECT,
        related_name="customer_bookings",
    )

    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.PROTECT,
        related_name="bookings",
    )
```

PostgreSQL enforces that referenced records exist.

Application services must additionally verify that relationships make business sense. For example, an assigned staff member must belong to the provider associated with the booking.

A valid foreign key alone does not guarantee that two related records belong to the same business.

## 6. Unique constraints

Unique constraints prevent duplicate records.

Potential Pellora use cases include:

- Unique account email, depending on identity policy.
- Unique provider-service associations.
- Unique provider-specific staff identifiers.
- Unique device registrations where the device model requires it.
- Unique external webhook event identifiers within a provider integration.

Django example:

```python
class ProviderService(models.Model):
    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.CASCADE,
    )
    service = models.ForeignKey(
        "services.Service",
        on_delete=models.PROTECT,
    )

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["provider", "service"],
                name="unique_provider_service",
            ),
        ]
```

### 6.1 Conditional uniqueness

Some records should be unique only while active.

For example, if the business permits historical inactive provider-service associations but only one active association per provider and service, a conditional unique constraint may be appropriate.

```python
from django.db import models
from django.db.models import Q

class Meta:
    constraints = [
        models.UniqueConstraint(
            fields=["provider", "service"],
            condition=Q(is_active=True),
            name="unique_active_provider_service",
        ),
    ]
```

Use conditional uniqueness only when it matches the intended lifecycle.

## 7. Check constraints

Check constraints validate individual row values.

They are useful for rules such as:

- Duration must be positive.
- Prices cannot be negative.
- End time must be after start time.
- Coordinates must fall within valid ranges.
- A numeric quantity must be greater than zero.

### 7.1 Booking time validation

```python
from django.db import models
from django.db.models import F, Q

class Booking(models.Model):
    start_at = models.DateTimeField()
    end_at = models.DateTimeField()

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=Q(end_at__gt=F("start_at")),
                name="booking_end_after_start",
            ),
        ]
```

This prevents zero-length and negative-length bookings.

### 7.2 Monetary validation

```python
class ProviderService(models.Model):
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=Q(price__gte=0),
                name="provider_service_price_nonnegative",
            ),
        ]
```

Use `DecimalField` for financial values rather than floating-point types.

### 7.3 Check-constraint limitations

A check constraint normally validates values within the same row.

It should not be used as a substitute for cross-row or cross-table business validation.

For example, verifying that a staff member belongs to the provider associated with a booking requires additional application logic or a more specialized database design.

## 8. Booking integrity rules

Bookings are among Pellora's most important records.

The database and backend must protect booking consistency.

### 8.1 Valid booking statuses

Pellora uses the following booking statuses:

| Status | Meaning |
|---|---|
| `requested` | Customer has submitted a booking request |
| `confirmed` | Booking has been accepted |
| `completed` | Service has been completed |
| `cancelled` | Booking has been cancelled |
| `no_show` | Customer did not attend |

Use Django `TextChoices` to define supported values.

```python
class Booking(models.Model):
    class Status(models.TextChoices):
        REQUESTED = "requested", "Requested"
        CONFIRMED = "confirmed", "Confirmed"
        COMPLETED = "completed", "Completed"
        CANCELLED = "cancelled", "Cancelled"
        NO_SHOW = "no_show", "No show"

    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.REQUESTED,
    )
```

Django choices provide application-level validation and metadata. They do not automatically guarantee that arbitrary SQL writes use only the declared choices.

If strict database enforcement is required, add a check constraint:

```python
class Meta:
    constraints = [
        models.CheckConstraint(
            condition=Q(
                status__in=[
                    "requested",
                    "confirmed",
                    "completed",
                    "cancelled",
                    "no_show",
                ]
            ),
            name="booking_status_valid",
        ),
    ]
```

### 8.2 Valid booking locations

Pellora supports these booking location types:

| Value | Meaning |
|---|---|
| `at_provider` | Customer visits the provider's location |
| `at_customer_home` | Provider visits the customer's home |
| `at_event_venue` | Service takes place at an event venue |

These values should be represented using Django choices and, where appropriate, a database check constraint.

The location details should also be validated according to the selected location type.

### 8.3 Booking time integrity

Booking records must satisfy:

- Start time is present.
- End time is present.
- End time is later than start time.
- Timestamps are timezone-aware.
- Values are stored consistently in UTC.
- Display and business rules use the relevant provider timezone.

Use half-open intervals:

```text
[start_at, end_at)
```

This allows one booking to end at the exact moment another begins without treating the two as overlapping.

### 8.4 Booking ownership integrity

The backend must verify:

- Customer is allowed to create or access the booking.
- Provider is valid and active according to business rules.
- Assigned staff belongs to the provider.
- Selected service is offered by the provider.
- Staff is eligible to perform the service.
- Booking location is supported by the provider.
- Requested time is within permitted availability.

These are business-level relationship rules and should be enforced by backend services in addition to relevant database constraints.

## 9. Preventing overlapping bookings

Pellora must prevent overlapping active bookings for the same staff member.

An application-level availability check is not sufficient because two requests may pass the check simultaneously.

PostgreSQL exclusion constraints provide a database-level solution.

### 9.1 Required extension

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
```

This extension allows GiST indexes to support equality comparisons for compatible scalar types.

### 9.2 Exclusion constraint

Illustrative SQL:

```sql
ALTER TABLE bookings_booking
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING gist (
    staff_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (status IN ('requested', 'confirmed'));
```

This prevents two active bookings from overlapping for the same staff member.

The final implementation must verify:

- Actual table and column names.
- Actual staff assignment model.
- Supported PostgreSQL types.
- Status values considered active.
- Treatment of unassigned staff.
- Migration and extension availability.

The constraint should be aligned with the application's booking lifecycle.

### 9.3 Why application checks are insufficient

Consider two requests:

1. Request A checks availability.
2. Request B checks availability.
3. Both observe the same available slot.
4. Both attempt to create a booking.

Without database-level protection, both may be stored.

The exclusion constraint ensures that PostgreSQL rejects the conflicting write, even when requests execute concurrently.

The backend should catch the resulting integrity error and return a meaningful booking-conflict response.

## 10. Transaction integrity

Operations involving multiple related records should use database transactions.

Examples:

- Creating a booking and its initial audit event.
- Confirming a booking and recording its status change.
- Cancelling a booking and scheduling related notifications.
- Recording a payment result and updating payment state.
- Processing an external webhook event.

Django example:

```python
from django.db import transaction

@transaction.atomic
def create_booking(validated_data):
    booking = Booking.objects.create(**validated_data)

    BookingAudit.objects.create(
        booking=booking,
        event_type="booking_requested",
    )

    return booking
```

If an operation fails inside the transaction, its database changes are rolled back.

External network calls should generally not be performed inside long-running database transactions.

For reliable external side effects, consider an outbox pattern or `transaction.on_commit()` where appropriate.

## 11. Booking state-transition integrity

Valid status values do not automatically guarantee valid status transitions.

For example, a completed booking should not normally return to `requested`.

Define allowed transitions in backend business logic.

Illustrative transition table:

| Current status | Allowed next status |
|---|---|
| `requested` | `confirmed`, `cancelled` |
| `confirmed` | `completed`, `cancelled`, `no_show` |
| `completed` | No ordinary transition |
| `cancelled` | No ordinary transition |
| `no_show` | No ordinary transition |

These transitions are proposed defaults and should be finalized with product requirements.

The backend should:

1. Load the current booking state.
2. Verify the requesting user's permission.
3. Validate the requested transition.
4. Apply the state change transactionally.
5. Record an audit event.
6. Trigger appropriate post-commit actions.

If stricter protection against concurrent state updates is needed, use row-level locking or optimistic concurrency controls.

## 12. Null and required-value constraints

Use `null=False` for fields that must always have a value.

Examples:

```python
class Booking(models.Model):
    start_at = models.DateTimeField(null=False)
    end_at = models.DateTimeField(null=False)
    status = models.CharField(max_length=20, null=False)
```

Use nullable fields only when absence has a meaningful business interpretation.

For example, an unassigned staff member may be represented as nullable if the booking workflow supports provider assignment after customer submission.

Avoid using empty strings and `NULL` interchangeably without a defined convention.

Remember that SQL check constraints can have three-valued logic when nullable columns are involved. If a field must be present, use `NOT NULL` in addition to its check constraint.

## 13. Deletion and referential behavior

Choose deletion behavior carefully for records with business history.

Django supports several `on_delete` behaviors:

| Option | Behavior | Typical consideration |
|---|---|---|
| `CASCADE` | Deletes dependent records | Appropriate for some disposable dependent data |
| `PROTECT` | Prevents deletion while references exist | Useful for important business records |
| `RESTRICT` | Restricts deletion based on references | Useful for controlled deletion policies |
| `SET_NULL` | Clears the relationship | Requires a nullable foreign key |
| `SET_DEFAULT` | Replaces the relationship with a default | Requires a valid default |

Examples:

- Historical bookings should generally remain available.
- A provider with booking history should not be physically deleted without a retention and archival decision.
- A service referenced by historical bookings should not be removed in a way that destroys booking history.
- Disposable device registrations may be deleted when no longer needed.

Consider soft deletion or deactivation for business records that must retain historical context.

Django's `on_delete` behavior should be reviewed in the context of the generated database constraints and migrations.

## 14. Financial data integrity

If Pellora introduces payments, financial records will require additional integrity rules.

Potential constraints include:

- Amounts must be non-negative.
- Currency must use a supported representation.
- Payment identifiers must be unique within the appropriate provider scope.
- Refund amounts must not exceed refundable amounts.
- Payment state transitions must be validated.
- Payment references must be linked to the correct booking.

Use decimal database fields for monetary amounts.

Do not assume that a successful frontend redirect proves that payment succeeded. The backend must verify the payment through trusted gateway responses or verified webhooks.

Financial integrity requirements should be expanded when the payment model and gateway are finalized.

## 15. Idempotency and duplicate requests

Some operations may be submitted more than once because of:

- Network retries.
- Double-clicks.
- Mobile connectivity interruptions.
- Background job retries.
- External webhook redelivery.

For operations that must not create duplicate results, use idempotency keys or unique external event identifiers.

Illustrative model:

```python
class IdempotencyRecord(models.Model):
    key = models.CharField(max_length=255)
    operation = models.CharField(max_length=100)
    response_data = models.JSONField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["key", "operation"],
                name="unique_idempotency_operation",
            ),
        ]
```

The implementation must also handle request ownership, key expiration, payload consistency, and concurrent requests.

A unique key alone does not implement the complete idempotency workflow.

## 16. Constraint naming conventions

Use clear and consistent names.

Recommended formats:

```text
unique_<table>_<purpose>
<entity>_<field>_valid
<entity>_<condition>_check
prevent_<entity>_<conflict>
```

Examples:

```text
unique_provider_service
booking_end_after_start
booking_status_valid
provider_service_price_nonnegative
prevent_staff_booking_overlap
```

Names should remain within PostgreSQL identifier limits.

## 17. Implementing constraints through Django migrations

Define supported constraints in Django model metadata.

Generate and review migrations:

```bash
python manage.py makemigrations
python manage.py sqlmigrate bookings 0006
python manage.py migrate
```

Before adding a constraint to an existing table:

1. Identify existing invalid records.
2. Define a data cleanup or correction plan.
3. Review migration locking and runtime implications.
4. Confirm the constraint matches current application behavior.
5. Test on representative data.
6. Apply in staging before production.
7. Verify the constraint after deployment.

Some PostgreSQL constraint changes can be performed using staged validation techniques to reduce disruption. Select the appropriate migration approach based on the PostgreSQL version and constraint type.

Do not assume that every migration can be applied without operational impact.

## 18. Handling integrity errors

Database constraints may reject invalid operations.

The backend should translate known integrity failures into useful API responses.

Examples:

| Database failure | Suggested API behavior |
|---|---|
| Booking overlap | Return a booking conflict response |
| Duplicate provider-service record | Return a validation conflict |
| Invalid booking duration | Return a field validation error |
| Missing referenced record | Return a not-found or validation response |
| Invalid status value | Return a validation error |

Django example:

```python
from django.db import IntegrityError, transaction

try:
    with transaction.atomic():
        booking = Booking.objects.create(**validated_data)

except IntegrityError:
    # Translate only recognized integrity failures.
    # Avoid exposing raw database details to clients.
    raise BookingConflictError()
```

The example is illustrative. In production, identify the actual PostgreSQL constraint or SQLSTATE so unrelated integrity failures are not incorrectly reported as booking conflicts.

Never expose raw SQL, table names, database credentials, or internal exception details through public API responses.

## 19. Testing requirements

Database integrity tests should cover:

### Primary keys and relationships

- Duplicate primary keys are rejected.
- Invalid foreign-key references are rejected.
- Provider, staff, and booking relationships are consistent.
- Deletion behavior matches the intended policy.

### Unique constraints

- Duplicate provider-service associations are rejected.
- Duplicate identifiers are rejected where uniqueness is required.
- Conditional uniqueness behaves correctly.

### Check constraints

- Booking end time must be later than start time.
- Invalid booking statuses are rejected.
- Negative prices are rejected.
- Other domain-specific invalid values are rejected.

### Booking concurrency

- Overlapping active bookings for the same staff member cannot both be committed.
- Non-overlapping bookings can coexist.
- Cancelled bookings no longer block availability when the business rules permit it.
- Concurrent requests are tested using PostgreSQL.

SQLite-based tests are not sufficient for validating PostgreSQL-specific exclusion constraints.

### Transactions and idempotency

- Failed transactions roll back all related database changes.
- Duplicate idempotent requests do not duplicate operations.
- Concurrent requests are handled safely.
- Webhook redelivery does not duplicate processing.

## 20. Operational considerations

Database constraints protect data, but they also affect migrations and application behavior.

Monitor:

- Constraint violations.
- Booking conflict frequency.
- Failed migrations.
- Transaction rollback rates.
- Deadlocks and lock waits.
- Unexpected duplicate records.
- Integrity errors from background tasks and integrations.

Constraint failures should be logged with useful diagnostic context while avoiding sensitive customer information.

Review recurring failures to determine whether they indicate:

- Expected customer behavior.
- A race condition.
- Incorrect application validation.
- A faulty integration.
- A data migration issue.
- A genuine data integrity defect.

## 21. Review checklist

### Core constraints

- [ ] Every table has a primary key.
- [ ] Required foreign keys are defined.
- [ ] Unique constraints reflect actual business rules.
- [ ] Check constraints protect important row-level invariants.
- [ ] Required fields use appropriate non-null constraints.
- [ ] Constraint names follow project conventions.

### Booking integrity

- [ ] Booking statuses are restricted to supported values.
- [ ] Booking locations are restricted to supported values.
- [ ] End time is later than start time.
- [ ] Staff and provider relationships are validated.
- [ ] Active booking overlap is prevented by PostgreSQL.
- [ ] Booking state transitions are validated by the backend.
- [ ] Booking creation and related records use appropriate transactions.

### Reliability

- [ ] Duplicate requests are handled safely.
- [ ] External webhook events are deduplicated.
- [ ] Integrity errors are translated into safe API responses.
- [ ] Historical records are protected from accidental deletion.
- [ ] Migrations are tested against existing data.
- [ ] PostgreSQL-specific constraints are tested on PostgreSQL.

## 22. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Database Schema](database-schema.md)
- [Data Types and Conventions](data-types-and-conventions.md)
- [Indexing Strategy](indexing-strategy.md)
- [Relationships and Foreign Keys](relationships-and-foreign-keys.md)
- [Booking Data Model](booking-data-model.md)
- [Migration Strategy](migration-strategy.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Integration Webhook Architecture](../integrations/webhook-architecture.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** Constraint examples are illustrative. Final constraints must match Pellora's implemented schema, booking lifecycle, product rules, and PostgreSQL version. Critical invariants must be tested against the actual PostgreSQL database.