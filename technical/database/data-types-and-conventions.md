# Database Data Types and Conventions

## 1. Purpose

This document defines the PostgreSQL data types, Django model field conventions, naming standards, and data representation rules used in Pellora.

Consistent data types and conventions help maintain:

- Data integrity.
- Application consistency.
- Database performance.
- API compatibility.
- Reliable migrations.
- Maintainable Django models.

These standards apply to database models implemented in `pellora-back`.

## 2. Technology standards

| Area | Technology or standard |
|---|---|
| Database | PostgreSQL |
| ORM | Django ORM |
| Backend language | Python |
| Database schema changes | Django migrations |
| Timestamp storage | UTC |
| Default business timezone | Asia/Kolkata |
| Monetary representation | Decimal |
| Structured flexible data | PostgreSQL JSONB through Django JSONField |
| Primary keys | Consistent integer or UUID strategy |

## 3. Primary keys

Every primary entity must have a primary key.

### 3.1 Integer primary keys

Django's `BigAutoField` is a suitable default for many application tables.

```python
id = models.BigAutoField(primary_key=True)
```

Advantages:

- Compact representation.
- Efficient indexing.
- Simple database relationships.
- Straightforward Django integration.

### 3.2 UUID primary keys

UUIDs may be used where globally unique identifiers are useful.

```python
import uuid

from django.db import models

id = models.UUIDField(
    primary_key=True,
    default=uuid.uuid4,
    editable=False,
)
```

Advantages:

- Globally unique identifiers.
- Useful for distributed record creation.
- Less predictable than sequential identifiers.

UUIDs are not a substitute for authorization.

### 3.3 Primary-key policy

Choose one primary-key strategy for the project or define clearly documented exceptions.

Avoid changing primary-key strategies after production data has been established without a migration plan.

## 4. String fields

Use Django `CharField` for bounded strings.

Examples:

| Data | Suggested maximum length |
|---|---:|
| First name | 100 |
| Last name | 100 |
| Business name | 200 |
| Service name | 150 |
| Email | 254 |
| Phone number | 30 |
| Currency code | 3 |
| Timezone identifier | 64 |
| Status | 30 |

These lengths are initial recommendations and should be reviewed against product requirements.

Example:

```python
business_name = models.CharField(max_length=200)
```

Use `TextField` for longer descriptions, notes, and other unbounded text.

Do not use excessively large `CharField` limits without a reason.

## 5. Email and phone numbers

### 5.1 Email

Use Django's `EmailField`.

```python
email = models.EmailField(max_length=254)
```

Define the account email uniqueness policy explicitly.

Consider:

- Case normalization.
- Verification status.
- Account recovery.
- Duplicate account handling.
- Whether inactive accounts retain their email uniqueness reservation.

### 5.2 Phone numbers

Phone numbers should be stored as strings, not integers.

```python
phone_number = models.CharField(
    max_length=30,
    blank=True,
)
```

Reasons:

- International prefixes.
- Leading zeros.
- Country codes.
- Formatting differences.

Use a consistent normalized representation for comparisons and verification.

## 6. Monetary fields

Use `DecimalField` for monetary values.

Never use floating-point fields for prices, payments, or refunds.

Example:

```python
price = models.DecimalField(
    max_digits=12,
    decimal_places=2,
)
```

### 6.1 Currency

Store a currency code alongside monetary values.

Example:

```python
currency = models.CharField(max_length=3)
```

Use standardized currency codes, such as `INR`, where supported.

### 6.2 Financial precision

Define:

- Supported currencies.
- Decimal precision.
- Rounding rules.
- Tax calculation rules.
- Discount calculation rules.
- Refund calculation rules.

Do not assume that every currency has two decimal places.

### 6.3 Booking price snapshots

Store the agreed booking amount independently of the provider's current service price.

This ensures historical booking records remain accurate when service pricing changes.

## 7. Integer fields

Use integer fields for counts, quantities, and whole-number measurements.

| Data | Suggested Django field |
|---|---|
| Duration in minutes | `PositiveIntegerField` |
| Number of staff | `PositiveIntegerField` |
| Retry count | `PositiveIntegerField` |
| Display order | `IntegerField` |
| Weekday number | `PositiveSmallIntegerField` |

Add constraints where the business rule requires stricter limits.

For example, a service duration must be greater than zero.

```python
models.CheckConstraint(
    condition=models.Q(duration_minutes__gt=0),
    name="service_duration_positive",
)
```

## 8. Boolean fields

Use `BooleanField` for true-or-false values.

Examples:

- `is_active`
- `is_verified`
- `is_available`
- `is_archived`

Example:

```python
is_active = models.BooleanField(default=True)
```

Avoid nullable booleans unless the third state, unknown, has a specific business meaning.

For larger workflows, use explicit status fields rather than multiple overlapping boolean flags.

## 9. Date and time fields

Pellora handles appointments and availability across business timezones.

Date and time fields must be selected carefully.

### 9.1 DateField

Use `DateField` for calendar dates.

Examples:

- Effective start date of a recurring schedule.
- Effective end date.
- Date of a holiday.

```python
effective_from = models.DateField()
```

### 9.2 TimeField

Use `TimeField` for recurring local business hours.

Examples:

- Daily opening time.
- Daily closing time.
- Recurring staff schedule start time.

```python
start_time = models.TimeField()
end_time = models.TimeField()
```

A `TimeField` does not contain timezone information. Interpret it using the provider's configured business timezone.

### 9.3 DateTimeField

Use `DateTimeField` for concrete moments in time.

Examples:

- Booking start.
- Booking end.
- Notification send time.
- Account creation.
- Cancellation time.

```python
start_at = models.DateTimeField()
end_at = models.DateTimeField()
```

### 9.4 UTC storage

Enable timezone support in Django:

```python
USE_TZ = True
```

Store timezone-aware timestamps in UTC.

Avoid manually converting values to local time before saving them.

### 9.5 Business timezone

The default business timezone is:

```text
Asia/Kolkata
```

Store the provider's timezone as an IANA timezone identifier where applicable.

Example:

```python
timezone = models.CharField(
    max_length=64,
    default="Asia/Kolkata",
)
```

Use timezone-aware conversion when calculating availability and presenting booking times.

### 9.6 Booking intervals

Treat booking intervals as half-open intervals:

```text
[start_at, end_at)
```

The start is included and the end is excluded.

This permits consecutive appointments without an artificial overlap at their shared boundary.

Always validate:

```text
end_at > start_at
```

## 10. JSON fields

Django `JSONField` can store structured data using PostgreSQL JSONB.

Example:

```python
metadata = models.JSONField(
    default=dict,
    blank=True,
)
```

Suitable uses may include:

- Integration metadata.
- Optional provider configuration.
- Structured audit details.
- External webhook metadata after appropriate validation.

Avoid using JSON fields for data that requires normal relational relationships, foreign keys, or frequent relational queries.

Do not store passwords, authentication tokens, or unnecessary personal information in arbitrary JSON metadata.

## 11. Enumerations and status fields

Use Django `TextChoices` for fixed business states.

### 11.1 Booking status

```python
class BookingStatus(models.TextChoices):
    REQUESTED = "requested", "Requested"
    CONFIRMED = "confirmed", "Confirmed"
    COMPLETED = "completed", "Completed"
    CANCELLED = "cancelled", "Cancelled"
    NO_SHOW = "no_show", "No Show"
```

### 11.2 Booking location

```python
class BookingLocationType(models.TextChoices):
    AT_PROVIDER = "at_provider", "At Provider"
    AT_CUSTOMER_HOME = "at_customer_home", "At Customer Home"
    AT_EVENT_VENUE = "at_event_venue", "At Event Venue"
```

### 11.3 Storage conventions

Store stable machine-readable values rather than display labels.

For example:

- Store `confirmed`.
- Display `Confirmed`.

Display labels may change without changing the underlying stored value.

### 11.4 Status validation

Django choices provide application-level validation conventions.

For critical invariants, add database check constraints where appropriate.

Status transitions must be controlled by backend business logic.

## 12. Foreign-key fields

Use Django relationship fields to represent entity associations.

### 12.1 ForeignKey

Use for many-to-one relationships.

```python
provider = models.ForeignKey(
    "providers.ProviderProfile",
    on_delete=models.PROTECT,
    related_name="services",
)
```

### 12.2 OneToOneField

Use for one-to-one relationships.

```python
user = models.OneToOneField(
    "accounts.User",
    on_delete=models.CASCADE,
    related_name="customer_profile",
)
```

The deletion policy must reflect actual historical and privacy requirements.

### 12.3 ManyToManyField

Use for many-to-many relationships.

When the relationship contains business attributes, prefer an explicit intermediary model.

For example, staff-service assignments may require their own active status and timestamps.

## 13. File and image fields

Use Django `FileField` or `ImageField` when the configured storage backend is appropriate.

Example:

```python
image = models.ImageField(
    upload_to="provider-images/",
    blank=True,
    null=True,
)
```

Database records should generally store file references and metadata rather than large binary content.

Define:

- Maximum upload size.
- Allowed formats.
- File validation.
- Storage access permissions.
- Replacement behavior.
- Deletion behavior.
- Retention rules.

Uploaded files must not be trusted solely because their extension indicates an allowed format.

## 14. Geographic data

Pellora may store provider and service location information.

For an initial implementation, separate address fields may include:

- Address line.
- City.
- State or region.
- Postal code.
- Country code.

Latitude and longitude can be represented using decimal fields.

Example:

```python
latitude = models.DecimalField(
    max_digits=9,
    decimal_places=6,
    null=True,
    blank=True,
)

longitude = models.DecimalField(
    max_digits=9,
    decimal_places=6,
    null=True,
    blank=True,
)
```

Validate latitude and longitude ranges.

If advanced geographic search becomes necessary, PostgreSQL spatial capabilities may be evaluated separately.

Do not introduce a spatial extension without a concrete requirement.

## 15. Null and blank conventions

Django distinguishes database nullability from form-level emptiness.

| Configuration | Meaning |
|---|---|
| `null=True` | Database may store NULL |
| `blank=True` | Django validation may accept an empty value |
| Both | Empty values may be accepted and stored as NULL |
| Neither | Field is generally required |

Use nullable fields intentionally.

For optional text fields, consider whether an empty string is sufficient instead of storing both NULL and empty strings.

Avoid inconsistent representations of missing values.

## 16. Default values

Use defaults only when they represent a genuine business or technical default.

Examples:

```python
is_active = models.BooleanField(default=True)
```

```python
status = models.CharField(
    max_length=20,
    choices=BookingStatus.choices,
    default=BookingStatus.REQUESTED,
)
```

For mutable Python values, use callable defaults:

```python
metadata = models.JSONField(default=dict)
```

Do not use a shared mutable dictionary or list as a direct default.

Avoid defaults that conceal missing required business information.

## 17. Naming conventions

Follow consistent naming across Django models and database columns.

| Element | Convention | Example |
|---|---|---|
| Python class | PascalCase | `CustomerProfile` |
| Model field | snake_case | `created_at` |
| Foreign key | Related entity name | `provider` |
| Boolean | `is_` / `has_` | `is_active` |
| Timestamp | `_at` | `confirmed_at` |
| Date | `_date` | `effective_date` |
| Time | `_time` | `opening_time` |
| Status | `status` | `booking_status` |

Avoid abbreviations that make business meaning unclear.

## 18. Django model example

The following example combines several conventions in a simplified provider-service model.

```python
from django.db import models


class ProviderService(models.Model):

    provider = models.ForeignKey(
        "providers.ProviderProfile",
        on_delete=models.PROTECT,
        related_name="services",
    )

    service = models.ForeignKey(
        "services.Service",
        on_delete=models.PROTECT,
        related_name="provider_offerings",
    )

    price = models.DecimalField(
        max_digits=12,
        decimal_places=2,
    )

    currency = models.CharField(max_length=3)

    duration_minutes = models.PositiveIntegerField()

    is_active = models.BooleanField(default=True)

    metadata = models.JSONField(
        default=dict,
        blank=True,
    )

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["provider", "service"],
                name="unique_provider_service",
            ),
            models.CheckConstraint(
                condition=models.Q(price__gte=0),
                name="provider_service_price_nonnegative",
            ),
            models.CheckConstraint(
                condition=models.Q(duration_minutes__gt=0),
                name="provider_service_duration_positive",
            ),
        ]
```

This is an illustrative model. Adapt constraints, currency handling, and uniqueness rules to actual business requirements.

## 19. PostgreSQL-specific considerations

Use PostgreSQL capabilities when they provide meaningful integrity or performance benefits.

Potential capabilities include:

- JSONB storage.
- Range types.
- GiST indexes.
- Partial indexes.
- Expression indexes.
- Exclusion constraints.
- Advanced transaction locking.

Pellora specifically requires evaluation of PostgreSQL range types and `btree_gist` for staff booking overlap prevention.

Avoid database-specific features when a simpler portable Django implementation is sufficient.

## 20. Data type review checklist

### Identifiers

- [ ] Primary-key strategy is consistent.
- [ ] UUIDs are used only where justified.
- [ ] Foreign keys use compatible identifier types.

### Text and contact data

- [ ] String lengths are appropriate.
- [ ] Email normalization and uniqueness are defined.
- [ ] Phone numbers are stored as strings.
- [ ] Long descriptions use text fields.

### Numeric and financial data

- [ ] Monetary values use decimal fields.
- [ ] Currency is represented explicitly.
- [ ] Durations and counts use appropriate integer fields.
- [ ] Numeric constraints are defined.

### Date and time

- [ ] Timezone support is enabled.
- [ ] Timestamps are stored in UTC.
- [ ] Recurring local schedules use time fields appropriately.
- [ ] Business timezone is represented.
- [ ] Booking interval validation is implemented.

### Structured and optional data

- [ ] JSON fields are justified.
- [ ] Nullability is intentional.
- [ ] Mutable defaults use callables.
- [ ] File references follow storage conventions.
- [ ] Geographic fields are validated.

### Consistency

- [ ] Naming conventions are followed.
- [ ] Status values are stable.
- [ ] Database constraints are implemented.
- [ ] Django migrations reflect model changes.

## 21. Related documentation

- `database-architecture.md`
- `database-design-principles.md`
- `entity-relationship-diagram.md`
- `database-schema.md`
- `indexing-strategy.md`
- `constraints-and-integrity.md`
- `relationships-and-foreign-keys.md`
- `booking-data-model.md`
- `availability-data-model.md`
- `migration-strategy.md`
- `technical/backend/database-configuration.md`
- `technical/backend/models-and-relationships.md`

## 22. Maintenance

Update this document whenever:

- New field types are introduced.
- Primary-key conventions change.
- Monetary representation changes.
- Timezone requirements change.
- New business statuses are introduced.
- PostgreSQL-specific capabilities are adopted.
- Naming or nullability standards change.

The backend team is responsible for keeping database models, migrations, and this document consistent.
