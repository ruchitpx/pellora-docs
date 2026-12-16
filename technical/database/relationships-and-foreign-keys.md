# Relationships and Foreign Keys

## 1. Purpose

This document defines the relationship design and foreign-key conventions for Pellora's PostgreSQL database.

Pellora contains interconnected entities representing customers, providers, staff, services, availability, bookings, notifications, and other business operations.

A consistent relationship model helps ensure:

- Records reference valid entities.
- Business ownership is represented correctly.
- Historical records remain reliable.
- Related data can be retrieved efficiently.
- Accidental deletion does not destroy important business information.
- Backend operations maintain data consistency.

The examples in this document describe the intended database design. Exact models and relationships should be confirmed during implementation.

## 2. Relationship design principles

Follow these principles:

1. Every relationship must have a clearly defined business meaning.
2. Use foreign keys for relationships between relational entities.
3. Define explicit deletion behavior for every foreign key.
4. Use unique constraints to enforce one-to-one relationships where required.
5. Use intermediate models for many-to-many relationships that contain additional business data.
6. Validate business ownership in the backend.
7. Preserve important historical relationships.
8. Avoid duplicating data unnecessarily.
9. Use consistent related names in Django models.
10. Keep database relationships independent of frontend implementation details.

## 3. Relationship types

PostgreSQL and Django support several relationship patterns.

| Relationship | Description | Pellora example |
|---|---|---|
| One-to-one | One record relates to one other record | User and customer profile |
| One-to-many | One record relates to multiple records | Provider and staff |
| Many-to-many | Multiple records relate to multiple records | Provider and services |
| Self-referencing | Records relate to other records of the same model | Staff manager hierarchy, if required |

Django represents these relationships using:

- `OneToOneField`
- `ForeignKey`
- `ManyToManyField`

## 4. High-level entity relationships

The following diagram illustrates the main relationships.

```mermaid
erDiagram
    USER ||--o| CUSTOMER_PROFILE : has
    USER ||--o| PROVIDER_PROFILE : has

    PROVIDER ||--o{ STAFF : employs
    PROVIDER ||--o{ PROVIDER_SERVICE : offers
    SERVICE ||--o{ PROVIDER_SERVICE : included_in

    STAFF ||--o{ AVAILABILITY : has
    STAFF ||--o{ TIME_OFF : schedules

    USER ||--o{ BOOKING : creates
    PROVIDER ||--o{ BOOKING : receives
    STAFF ||--o{ BOOKING : assigned_to
    PROVIDER_SERVICE ||--o{ BOOKING : selected_for

    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ DEVICE : registers
    USER ||--o{ AUDIT_LOG : performs
```

This diagram is conceptual. The final schema may introduce additional entities or adjust relationships based on the implemented booking and provider workflows.

## 5. User and profile relationships

Pellora may support multiple user roles, including:

- Customer.
- Provider.
- Staff.
- Administrator.

The authentication identity should be separated conceptually from role-specific profile information.

A user may have one customer profile, one provider profile, or another supported role-specific profile depending on the account model.

### 5.1 One-to-one profile relationship

Example:

```python
class CustomerProfile(models.Model):
    user = models.OneToOneField(
        "accounts.User",
        on_delete=models.CASCADE,
        related_name="customer_profile",
    )

    display_name = models.CharField(max_length=150)
```

A one-to-one relationship is appropriate when each user can have at most one profile of that type.

The exact role and profile model design should be finalized according to whether Pellora allows users to hold multiple roles.

### 5.2 Relationship considerations

- The user account is the authentication identity.
- Profiles contain role-specific information.
- Profile ownership must be validated by the backend.
- Deleting a profile should not accidentally delete unrelated business records.
- Account deactivation may be preferable to physical deletion.

## 6. Provider and staff relationships

A provider may have multiple staff members.

This is a one-to-many relationship.

```python
class Staff(models.Model):
    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.PROTECT,
        related_name="staff_members",
    )

    display_name = models.CharField(max_length=150)
    is_active = models.BooleanField(default=True)
```

Relationship:

```text
Provider
  |
  | one-to-many
  |
Staff members
```

Important rules:

- Every staff member must belong to a valid provider.
- A staff member should not be assigned to another provider's booking.
- Staff availability must be associated with the correct provider context.
- Staff deactivation must not erase historical bookings.
- Provider access to staff records must be checked through backend authorization.

If staff members are also authenticated users, the model may include a relationship to the user account.

## 7. Provider and service relationships

A provider may offer multiple services, and a service may be offered by multiple providers.

This is a many-to-many relationship.

However, the relationship itself may contain business information such as:

- Provider-specific price.
- Service duration.
- Active state.
- Preparation time.
- Availability restrictions.
- Provider-specific service description.

Therefore, an explicit intermediate model is recommended.

### 7.1 ProviderService model

```python
class ProviderService(models.Model):
    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.CASCADE,
        related_name="provider_services",
    )

    service = models.ForeignKey(
        "services.Service",
        on_delete=models.PROTECT,
        related_name="provider_services",
    )

    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )

    duration_minutes = models.PositiveIntegerField()
    is_active = models.BooleanField(default=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["provider", "service"],
                name="unique_provider_service",
            ),
        ]
```

The intermediate model makes it possible to maintain provider-specific service details.

### 7.2 Why not use a simple ManyToManyField?

A simple many-to-many relationship is sufficient when the association contains no additional data.

Pellora's provider-service association may contain pricing, duration, and availability information. An explicit model provides better control over those attributes.

## 8. Provider and location relationships

A provider may operate from one or more locations depending on the product requirements.

If multiple locations are supported, use a separate location entity.

Conceptual relationship:

```text
Provider
  |
  | one-to-many
  |
ProviderLocation
```

Example:

```python
class ProviderLocation(models.Model):
    provider = models.ForeignKey(
        "providers.Provider",
        on_delete=models.PROTECT,
        related_name="locations",
    )

    name = models.CharField(max_length=150)
    address = models.TextField()
    is_active = models.BooleanField(default=True)
```

The actual location model may include:

- Structured address fields.
- Geographic coordinates.
- Business timezone.
- Contact details.
- Service-area information.
- Location-specific availability.

If the initial product supports only one provider location, the implementation may use a simpler design.

Booking location types remain:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

A booking's location details should preserve the relevant context at the time of booking when historical accuracy is required.

## 9. Staff and availability relationships

A staff member may have multiple availability records.

```python
class Availability(models.Model):
    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
        related_name="availability_slots",
    )

    weekday = models.PositiveSmallIntegerField()
    start_time = models.TimeField()
    end_time = models.TimeField()
```

This represents recurring availability.

The final design may also require:

- Effective start and end dates.
- Break periods.
- Temporary schedule changes.
- Location-specific schedules.
- Provider-level schedules.
- Exceptions for holidays.

Recurring schedules should be interpreted using the relevant business timezone.

Availability is not itself a booking. It represents when a staff member may be available for work.

## 10. Staff and time-off relationships

A staff member may have multiple time-off records.

```python
class TimeOff(models.Model):
    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
        related_name="time_off_records",
    )

    start_at = models.DateTimeField()
    end_at = models.DateTimeField()
    reason = models.CharField(max_length=255, blank=True)
```

A time-off record represents a period when the staff member is unavailable.

The backend should validate:

- End time is later than start time.
- The staff member belongs to the relevant provider.
- The period follows business scheduling rules.
- Existing bookings are handled appropriately.

A foreign key alone does not prevent time-off periods from conflicting with existing bookings.

## 11. Booking relationships

A booking connects the customer, provider, selected service, and optionally assigned staff member.

A conceptual relationship is:

```text
Customer
   |
   | creates
   |
Booking
   |
   +---- Provider
   |
   +---- ProviderService
   |
   +---- Staff (optional, depending on workflow)
```

Example:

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

    provider_service = models.ForeignKey(
        "providers.ProviderService",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.PROTECT,
        null=True,
        blank=True,
        related_name="bookings",
    )
```

The staff relationship is nullable only if the booking workflow supports unassigned bookings.

### 11.1 Relationship validation

The backend must verify that:

- The provider service belongs to the selected provider.
- The assigned staff member belongs to the selected provider.
- The customer is authorized to create the booking.
- The service is active and bookable.
- The selected location is supported.
- The requested time is valid.

These checks are necessary because separate foreign keys can each reference valid records while still forming an invalid business combination.

For example, a booking could reference a valid provider and a valid staff member who belongs to another provider. The database foreign keys alone do not prevent this.

### 11.2 Historical booking information

Booking history should remain understandable even when related provider or service information changes.

Consider storing booking-time snapshots where appropriate:

- Service name.
- Service duration.
- Agreed price.
- Currency.
- Provider display name.
- Location details.

The snapshot preserves the terms of the booking at the time it was created.

It should not replace the relational references needed for reporting and ownership validation.

## 12. Notification relationships

A user may receive multiple notifications.

```python
class Notification(models.Model):
    recipient = models.ForeignKey(
        "accounts.User",
        on_delete=models.PROTECT,
        related_name="notifications",
    )

    title = models.CharField(max_length=200)
    message = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
```

Notifications may also reference a booking.

```python
booking = models.ForeignKey(
    "bookings.Booking",
    on_delete=models.SET_NULL,
    null=True,
    blank=True,
    related_name="notifications",
)
```

This relationship allows a notification to remain available even if its associated booking reference is later removed under an approved retention policy.

The actual deletion policy must be finalized based on the required notification history.

## 13. User and device relationships

A user may register multiple devices.

```python
class Device(models.Model):
    user = models.ForeignKey(
        "accounts.User",
        on_delete=models.CASCADE,
        related_name="devices",
    )

    device_token = models.CharField(max_length=512)
    platform = models.CharField(max_length=20)
    is_active = models.BooleanField(default=True)
```

This supports push notifications through Firebase Cloud Messaging.

The relationship allows the backend to:

- Retrieve devices registered by a user.
- Manage device-token lifecycle.
- Remove invalid registrations.
- Target supported devices.

Device-token uniqueness rules depend on the final registration lifecycle. A token may need to move between users or become invalid after rotation.

## 14. Audit-log relationships

Audit records may reference an actor and an affected business entity.

An actor relationship can use a foreign key to the user model.

```python
class AuditLog(models.Model):
    actor = models.ForeignKey(
        "accounts.User",
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="audit_events",
    )

    action = models.CharField(max_length=100)
    entity_type = models.CharField(max_length=100)
    entity_id = models.CharField(max_length=100)
    created_at = models.DateTimeField(auto_now_add=True)
```

The affected entity may be represented using:

- Explicit foreign keys for important entity types.
- A generic relationship.
- A stored entity type and identifier.

A generic entity identifier does not provide ordinary foreign-key referential integrity.

Choose the approach according to audit requirements and expected entity types.

Audit history should not disappear merely because an actor account is deactivated or removed.

## 15. Foreign-key deletion policies

Django provides several deletion behaviors.

| Option | Description | Typical use |
|---|---|---|
| `CASCADE` | Deletes dependent records | Disposable dependent records |
| `PROTECT` | Prevents deletion while references exist | Important business entities |
| `RESTRICT` | Restricts deletion based on references | Controlled relationship deletion |
| `SET_NULL` | Clears the reference | Optional historical actor or association |
| `SET_DEFAULT` | Replaces the reference with a default | Explicitly designed fallback relationships |

Recommended considerations:

### User accounts

Avoid deleting accounts that are referenced by important business records without first applying a defined retention and anonymization policy.

### Providers

A provider with booking history should generally be deactivated or archived rather than physically deleted.

### Staff

Deactivating staff should preserve their historical bookings.

### Services

Services referenced by historical bookings should remain understandable. Provider-service records may be deactivated instead of deleted.

### Bookings

Bookings should normally be retained according to the platform's data-retention policy.

### Notifications

Notification retention should be defined separately from booking retention.

Deletion behavior is a business and privacy decision, not merely a database implementation detail.

## 16. Enforcing relationship consistency

Foreign keys ensure that referenced rows exist, but they do not enforce every business relationship.

Consider:

```text
Booking
  provider_id = 10
  staff_id = 25
```

Both referenced records may exist, but staff member 25 could belong to provider 20.

The backend must reject this relationship.

Example:

```python
def validate_booking_assignment(provider, staff):
    if staff is not None and staff.provider_id != provider.id:
        raise ValidationError(
            "Selected staff member does not belong to this provider."
        )
```

Perform this validation inside the backend service handling the booking operation.

For critical multi-record operations, validate and write within an appropriate transaction.

Where a business invariant must be enforced against all possible database writers, consider a schema design that can represent the invariant using database constraints, such as composite foreign keys. This requires deliberate Django migration and ORM design.

## 17. Many-to-many relationships

Use explicit intermediate models when the relationship includes additional attributes.

Examples:

| Relationship | Possible intermediate model |
|---|---|
| Provider and service | `ProviderService` |
| Staff and service | `StaffService` |
| User and role | `UserRole` |
| Booking and add-on | `BookingAddOn` |

Example:

```python
class StaffService(models.Model):
    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
    )

    provider_service = models.ForeignKey(
        "providers.ProviderService",
        on_delete=models.CASCADE,
    )

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["staff", "provider_service"],
                name="unique_staff_provider_service",
            ),
        ]
```

The backend must verify that the staff member and provider service belong to the same provider.

An intermediate model is also a natural place to store assignment metadata and lifecycle information.

## 18. Relationship loading and query efficiency

Correct relationships should be retrieved efficiently.

Django provides:

- `select_related()` for foreign-key and one-to-one relationships.
- `prefetch_related()` for reverse and many-to-many relationships.

Example:

```python
bookings = (
    Booking.objects
    .select_related(
        "customer",
        "provider",
        "provider_service",
        "staff",
    )
    .filter(provider_id=provider_id)
)
```

For collections:

```python
providers = Provider.objects.prefetch_related(
    "staff_members",
    "provider_services",
)
```

Use these methods to reduce unnecessary database queries.

Avoid loading large related collections when the API only needs a small subset of fields.

Relationship loading should be reviewed together with serializer behavior and pagination.

## 19. Relationship migration strategy

Changes to relationships should be handled through Django migrations.

Examples:

- Adding a foreign key.
- Changing a nullable relationship to required.
- Adding a unique constraint.
- Changing `on_delete` behavior.
- Introducing an intermediate model.
- Replacing a direct many-to-many relationship with an explicit model.

For existing data:

1. Identify records that do not satisfy the new relationship.
2. Decide how those records should be corrected.
3. Add the new field in a compatible state where appropriate.
4. Backfill or migrate existing relationships.
5. Validate the resulting data.
6. Add required constraints.
7. Update backend services and serializers.
8. Deploy in a safe order.

Do not make a field non-nullable before existing records have valid values.

## 20. Testing requirements

Relationship tests should cover:

### User and profile

- A profile references an existing user.
- One-to-one uniqueness is enforced.
- Role-specific access is validated.

### Provider and staff

- Staff belongs to the expected provider.
- Staff cannot be assigned to another provider's booking.
- Deactivation preserves historical records.

### Provider and services

- Provider-service associations are unique where required.
- Service ownership and provider availability are validated.
- Historical booking information remains consistent.

### Availability

- Availability records reference valid staff.
- Time-off records reference valid staff.
- Date and time rules are enforced.

### Bookings

- Booking references valid customer and provider records.
- Provider-service ownership is checked.
- Staff-provider consistency is checked.
- Historical references follow the defined deletion policy.

### Notifications and devices

- Notifications belong to valid recipients.
- Device registrations are associated with the correct user.
- Token lifecycle and uniqueness behavior are tested.

### Audit records

- Actor relationships follow the deletion policy.
- Audit records preserve required historical information.

## 21. Review checklist

### Relationship design

- [ ] Every relationship has a clear business meaning.
- [ ] One-to-one relationships use appropriate uniqueness.
- [ ] One-to-many relationships use foreign keys.
- [ ] Many-to-many relationships use intermediate models when necessary.
- [ ] Related names follow project conventions.
- [ ] Nullable relationships have a documented purpose.

### Referential integrity

- [ ] Foreign keys reference the correct entities.
- [ ] Deletion behavior is explicit.
- [ ] Historical business records are protected.
- [ ] Provider and staff ownership is validated.
- [ ] Booking relationships are checked by backend services.
- [ ] Unique relationship constraints are defined where required.

### Performance and operations

- [ ] Foreign-key indexes are reviewed.
- [ ] Related objects are loaded efficiently.
- [ ] Migrations account for existing data.
- [ ] Relationship changes are tested.
- [ ] Query behavior is checked for unnecessary database access.

## 22. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Entity Relationship Diagram](entity-relationship-diagram.md)
- [Database Schema](database-schema.md)
- [Data Types and Conventions](data-types-and-conventions.md)
- [Indexing Strategy](indexing-strategy.md)
- [Constraints and Integrity](constraints-and-integrity.md)
- [Booking Data Model](booking-data-model.md)
- [Availability Data Model](availability-data-model.md)
- [User and Provider Data Model](user-and-provider-data-model.md)
- [Notification Data Model](notification-data-model.md)
- [Backend Booking and Availability Logic](../backend/booking-and-availability-logic.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** The relationships and models shown here are illustrative. Final implementation must reflect Pellora's approved domain model, role structure, booking workflow, deletion policy, and actual Django schema.