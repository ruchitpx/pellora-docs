# Database Design Principles

## 1. Purpose

This document defines the principles and conventions used when designing and maintaining the Pellora database.

The goal is to keep the database:

- Consistent and reliable.
- Easy to understand and maintain.
- Secure.
- Efficient under expected workloads.
- Compatible with Django ORM and PostgreSQL.
- Capable of supporting future platform features.

Pellora uses PostgreSQL as its primary database and Django ORM as its application data-access layer.

These principles apply to all database models, relationships, constraints, migrations, and queries in `pellora-back`.

## 2. Core design principles

### 2.1 Data integrity first

The database must protect critical information from invalid or inconsistent states.

Use database-level constraints for rules that must remain true regardless of which application code performs a write.

Examples include:

- Unique account identifiers.
- Required relationships.
- Valid numeric values.
- Valid date and time ranges.
- Valid booking references.
- Prevention of overlapping active staff bookings.

Django validation should provide useful application errors, while PostgreSQL constraints provide the final integrity boundary.

### 2.2 Clear ownership

Every piece of business data should have a clear owner.

For example:

- A customer profile belongs to a customer account.
- A staff member belongs to a provider or business.
- A provider service belongs to a provider.
- A booking references the customer, provider, and selected service.
- A notification belongs to its intended recipient or related operation.

Ownership must be reflected in model relationships and backend authorization checks.

### 2.3 Consistent modeling

Similar concepts should be represented consistently throughout the database.

Examples:

- Use consistent timestamp fields.
- Use consistent status representation.
- Use consistent foreign-key naming.
- Use consistent primary-key strategy.
- Use consistent deletion behavior.
- Use consistent decimal precision for monetary values.

Avoid creating different representations of the same business concept without a clear reason.

### 2.4 Simplicity

Prefer straightforward relational models over unnecessary abstraction.

Do not introduce:

- Unnecessary tables.
- Excessive generic relationships.
- Premature database partitioning.
- Multiple databases without a clear requirement.
- Redundant copies of the same data.
- Complex triggers when application services and constraints are sufficient.

Introduce complexity only when it solves a demonstrated requirement.

## 3. Relational modeling

### 3.1 Entity design

Each major business concept should have a clear representation.

Potential Pellora entities include:

| Entity | Responsibility |
|---|---|
| User | Account identity |
| CustomerProfile | Customer-specific details |
| ProviderProfile | Provider business details |
| StaffMember | Provider team member |
| ServiceCategory | Service classification |
| Service | General service definition |
| ProviderService | Provider-specific service offering |
| Availability | Scheduling information |
| Booking | Customer booking |
| Notification | Notification history |
| Payment | Payment record when introduced |
| AuditLog | Business and security audit history |

This is a logical entity list, not a finalized database schema.

### 3.2 Single responsibility

A model should represent a coherent business concept.

For example:

- `Booking` manages booking information.
- `ProviderProfile` manages provider business information.
- `StaffMember` represents a member of a provider's team.
- `Notification` represents a communication operation or record.

Avoid placing unrelated information into one large model.

### 3.3 Avoid unnecessary duplication

Do not store the same mutable information in multiple places unless there is a clear business reason.

For example, a provider's current business address should normally have one authoritative representation.

However, historical snapshots may be necessary when the original value must remain available.

## 4. Primary-key strategy

Every database entity must have a stable primary key.

Django supports automatic primary keys and UUID-based primary keys.

Example using Django's default automatic primary key:

```python
from django.db import models


class Service(models.Model):
    name = models.CharField(max_length=150)
```

Example using UUID:

```python
import uuid

from django.db import models


class Service(models.Model):
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )
    name = models.CharField(max_length=150)
```

Choose a strategy consistently.

Consider:

- Database index size.
- Identifier exposure in public APIs.
- Data migration requirements.
- Distributed data creation needs.
- Compatibility with existing models.

A UUID is not an authorization mechanism. Object access must still be validated by the backend.

## 5. Relationship design

Use explicit relationships between related entities.

### 5.1 One-to-one relationships

Use `OneToOneField` when an entity has exactly one associated record.

Example:

```python
class CustomerProfile(models.Model):
    user = models.OneToOneField(
        "accounts.User",
        on_delete=models.CASCADE,
        related_name="customer_profile",
    )
```

Whether profile records should cascade with user deletion must be decided according to account-retention and historical-data requirements.

### 5.2 One-to-many relationships

Use `ForeignKey` when one record can be associated with multiple related records.

Example:

```python
class StaffMember(models.Model):
    provider = models.ForeignKey(
        "providers.ProviderProfile",
        on_delete=models.PROTECT,
        related_name="staff_members",
    )
```

### 5.3 Many-to-many relationships

Use `ManyToManyField` when records can have multiple associations on both sides.

Use an explicit intermediary model when the relationship itself has business data.

Example:

```python
class ProviderService(models.Model):
    provider = models.ForeignKey(
        "providers.ProviderProfile",
        on_delete=models.PROTECT,
    )
    service = models.ForeignKey(
        "services.Service",
        on_delete=models.PROTECT,
    )
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )
    duration_minutes = models.PositiveIntegerField()
```

This allows the provider-specific offering to have its own price and duration.

## 6. Foreign-key deletion policies

Deletion behavior must reflect business and historical requirements.

Common Django options include:

| Option | Behavior | Typical consideration |
|---|---|---|
| `CASCADE` | Deletes dependent records | Appropriate only when dependent data should not survive |
| `PROTECT` | Prevents deletion while references exist | Useful for important historical relationships |
| `RESTRICT` | Restricts deletion when references exist | Useful for preserving referenced records |
| `SET_NULL` | Sets the foreign key to null | Requires a nullable field |
| `SET_DEFAULT` | Sets a configured default | Requires a meaningful default |

For Pellora:

- Historical bookings should not disappear because a provider changes a profile.
- Completed booking records should remain available according to retention policy.
- Referenced services may need to be deactivated instead of deleted.
- Account deletion must consider privacy obligations and historical business records.

Do not use `CASCADE` indiscriminately.

## 7. Naming conventions

Use clear and predictable names.

### 7.1 Model names

Use singular PascalCase names.

Examples:

- `CustomerProfile`
- `ProviderProfile`
- `StaffMember`
- `ProviderService`
- `Booking`
- `Notification`

### 7.2 Field names

Use snake_case.

Examples:

- `first_name`
- `created_at`
- `updated_at`
- `start_at`
- `end_at`
- `booking_status`

### 7.3 Relationship fields

Use names that identify the related entity.

Examples:

- `customer`
- `provider`
- `staff_member`
- `service`
- `booking`

### 7.4 Database table names

Django's default table naming convention may be used unless explicit names are needed.

If `db_table` is configured, use a consistent and documented convention.

Avoid renaming tables unnecessarily after production data exists.

## 8. Field-type conventions

Select field types according to the meaning and expected range of the data.

| Data | Recommended representation |
|---|---|
| Names and short labels | `CharField` |
| Long descriptions | `TextField` |
| Monetary values | `DecimalField` |
| Boolean flags | `BooleanField` |
| Dates | `DateField` |
| Timestamps | `DateTimeField` |
| Unique identifiers | `UUIDField` or consistent integer strategy |
| Counts | Integer field |
| Structured metadata | `JSONField` only when justified |
| Uploaded files | File reference and metadata |
| Coordinates | Appropriate numeric fields or spatial type if later required |

Avoid floating-point fields for financial amounts.

## 9. Monetary data

Money must be represented using decimal precision rather than floating-point values.

Example:

```python
price = models.DecimalField(
    max_digits=10,
    decimal_places=2,
)
```

The application should define:

- Supported currencies.
- Currency code representation.
- Rounding rules.
- Tax treatment.
- Discount calculations.
- Refund calculations.
- Price snapshot behavior.

A booking should preserve the agreed price at the time of booking rather than relying exclusively on the provider's current service price.

Do not assume every provider will always use the same currency.

## 10. Date and time conventions

Pellora must handle time consistently.

### 10.1 UTC storage

- Store timestamps in UTC.
- Use timezone-aware Django datetime values.
- Enable Django timezone support.
- Avoid naive datetime values.
- Do not rely on the database server's local timezone.

### 10.2 Business timezone

The default business timezone is `Asia/Kolkata`.

A provider's configured timezone should determine how local business hours and booking times are interpreted.

### 10.3 Booking intervals

Use a consistent start and end representation.

A booking interval should normally be treated as half-open:

```text
[start_at, end_at)
```

This allows adjacent bookings without treating the shared boundary as an overlap.

Validate that the end time is later than the start time.

## 11. Status and enumeration design

Use explicit and documented values for business states.

Pellora booking statuses are:

```text
requested
confirmed
completed
cancelled
no_show
```

Booking location types are:

```text
at_provider
at_customer_home
at_event_venue
```

Django `TextChoices` can be used for fixed sets of application values.

Example:

```python
class BookingStatus(models.TextChoices):
    REQUESTED = "requested", "Requested"
    CONFIRMED = "confirmed", "Confirmed"
    COMPLETED = "completed", "Completed"
    CANCELLED = "cancelled", "Cancelled"
    NO_SHOW = "no_show", "No Show"
```

Status transitions must be enforced by backend business logic.

Do not assume that defining Django choices alone creates a complete database integrity constraint. Add explicit database constraints where required.

## 12. Historical data and snapshots

Historical business records must remain understandable even when related information changes.

For bookings, consider preserving:

- Service name.
- Service duration.
- Agreed price.
- Currency.
- Provider display information where required.
- Booking location details.
- Relevant cancellation information.

Snapshots should be limited to information required for historical accuracy.

Avoid duplicating entire related records unnecessarily.

## 13. Soft deletion and archival

Soft deletion may be appropriate when records must be hidden from normal application views but retained for operational or legal reasons.

Possible approaches include:

- An `is_active` field.
- An `archived_at` timestamp.
- A dedicated archival state.
- A separate archival process.

Soft deletion must not silently bypass uniqueness, authorization, or data-retention requirements.

For example, if an email address must remain unique across inactive accounts, the uniqueness strategy must account for that requirement.

Define separate policies for:

- User accounts.
- Provider profiles.
- Services.
- Bookings.
- Notifications.
- Audit records.
- Uploaded files.

## 14. Constraints and validation

Use database constraints for critical invariants.

Examples include:

### Unique provider service

```python
class Meta:
    constraints = [
        models.UniqueConstraint(
            fields=["provider", "service"],
            name="unique_provider_service",
        ),
    ]
```

### Positive service duration

```python
class Meta:
    constraints = [
        models.CheckConstraint(
            condition=models.Q(duration_minutes__gt=0),
            name="service_duration_positive",
        ),
    ]
```

### Valid booking time range

```python
class Meta:
    constraints = [
        models.CheckConstraint(
            condition=models.Q(end_at__gt=models.F("start_at")),
            name="booking_end_after_start",
        ),
    ]
```

These examples are illustrative. Adapt field names and constraints to the actual models and supported Django version.

Booking overlap protection requires additional PostgreSQL-specific constraint design.

## 15. Indexing principles

Indexes should be introduced based on actual query patterns.

Common candidates include:

- User lookup fields.
- Provider identifiers and status.
- Staff-to-provider relationships.
- Provider service relationships.
- Booking customer references.
- Booking provider references.
- Booking staff and time fields.
- Notification recipient and status fields.

Before adding an index:

1. Identify the query it supports.
2. Review the query plan.
3. Consider table size.
4. Consider write overhead.
5. Check whether an existing index already covers the query.
6. Measure the result where practical.

Do not index every field automatically.

## 16. JSON fields

PostgreSQL JSON support can be useful for flexible metadata.

Use `JSONField` for data that is genuinely variable or does not justify a dedicated relational model.

Good candidates may include:

- Non-critical integration metadata.
- Provider-specific optional configuration.
- Structured event metadata.

Avoid using JSON fields as a substitute for relational modeling when the data requires:

- Foreign-key relationships.
- Independent lifecycle management.
- Strong constraints.
- Frequent filtering or joining.
- Independent permissions.

Frequently queried JSON attributes may require appropriate PostgreSQL indexes.

## 17. Auditability

Important business operations should produce traceable audit events.

Examples:

- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Booking completion.
- Provider configuration changes.
- Permission changes.
- Administrative actions.

Audit records should capture relevant actor, action, timestamp, and target information.

Do not store passwords, authentication tokens, or unnecessary sensitive data in audit records.

## 18. Migration principles

All schema changes must use Django migrations.

Follow these rules:

- Generate migrations from model changes.
- Review generated SQL for important changes.
- Test migrations against PostgreSQL.
- Avoid unnecessary destructive migrations.
- Consider existing production data.
- Use backward-compatible changes where possible.
- Separate large data migrations from schema changes when appropriate.
- Never assume application rollback automatically reverses database changes.

For production deployments, use an expand-and-contract approach when application versions must coexist during rollout.

## 19. Security and privacy principles

Database design must support privacy and security.

Requirements:

- Store only necessary personal information.
- Restrict access to sensitive records.
- Avoid unnecessary duplication of personal data.
- Protect authentication-related information.
- Define data retention and deletion policies.
- Encrypt backups.
- Restrict database administrative access.
- Avoid exposing internal database identifiers as authorization controls.
- Record appropriate audit events.

Retention and deletion policies must be reviewed against applicable legal and business requirements.

## 20. Performance and scalability principles

Optimize database design based on measured workload.

Consider:

- Efficient relationships.
- Appropriate indexes.
- Query pagination.
- Bulk operations.
- Connection management.
- Short transactions.
- Avoiding N+1 queries.
- Archival of old data where justified.
- Monitoring table growth.
- Monitoring lock contention.

Keep booking consistency as a priority when introducing caching, replicas, or other performance optimizations.

## 21. Design review checklist

Before introducing a new model or changing an existing one, review:

### Model design

- [ ] Does the model represent a clear business concept?
- [ ] Are its responsibilities well-defined?
- [ ] Are fields appropriately typed?
- [ ] Are names consistent?
- [ ] Is the primary-key strategy consistent?

### Relationships

- [ ] Are relationships correctly represented?
- [ ] Is deletion behavior intentional?
- [ ] Are ownership rules clear?
- [ ] Are historical records protected?

### Integrity

- [ ] Are required fields non-null?
- [ ] Are unique values protected?
- [ ] Are numeric and date constraints defined?
- [ ] Are critical business invariants enforced in PostgreSQL?

### Performance

- [ ] Are expected queries understood?
- [ ] Are indexes justified?
- [ ] Are unnecessary joins avoided?
- [ ] Is query behavior tested?

### Operations and security

- [ ] Is the migration safe?
- [ ] Are sensitive fields protected?
- [ ] Are retention requirements considered?
- [ ] Are audit requirements considered?
- [ ] Are tests included?

## 22. Related documentation

- `database-architecture.md`
- `entity-relationship-diagram.md`
- `database-schema.md`
- `data-types-and-conventions.md`
- `indexing-strategy.md`
- `constraints-and-integrity.md`
- `relationships-and-foreign-keys.md`
- `booking-data-model.md`
- `availability-data-model.md`
- `migration-strategy.md`
- `database-security.md`
- `database-maintenance.md`
- `technical/backend/models-and-relationships.md`
- `technical/backend/booking-and-availability-logic.md`

## 23. Maintenance

Update this document whenever:

- New database modeling conventions are introduced.
- Primary-key or relationship strategies change.
- New business entities are added.
- Data-retention requirements change.
- New integrity constraints are adopted.
- Database performance requirements introduce new design patterns.

The backend team is responsible for ensuring that implemented models and migrations follow these principles.
