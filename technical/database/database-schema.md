# Database Schema

## 1. Purpose

This document describes the proposed logical PostgreSQL schema for Pellora.

It identifies the major tables, their responsibilities, important fields, relationships, and integrity requirements.

The schema is intended to guide implementation in `pellora-back` using Django models and migrations.

**Important:** The table names and fields in this document are proposed design examples, not a representation of an already deployed database. Final names, field types, indexes, and relationships must match the implemented Django models.

## 2. Database overview

Pellora uses PostgreSQL as its primary database.

The schema supports these application domains:

1. Identity and accounts.
2. Customer profiles.
3. Provider management.
4. Staff management.
5. Service catalog.
6. Provider service offerings.
7. Staff availability.
8. Bookings.
9. Notifications.
10. Device registrations.
11. Audit records.
12. Future payment operations.

Django ORM manages database access and Django migrations manage schema changes.

## 3. Naming conventions

Use consistent naming across the schema.

| Element | Convention | Example |
|---|---|---|
| Table | Django default or documented snake_case | `booking` |
| Column | snake_case | `created_at` |
| Primary key | `id` | `id` |
| Foreign key | Related entity plus `_id` | `provider_id` |
| Boolean | `is_` or `has_` prefix | `is_active` |
| Timestamp | `_at` suffix | `updated_at` |
| Date | `_date` suffix | `effective_date` |
| Time | `_time` suffix | `start_time` |
| Status | `status` | `status` |

Django may generate table names using the application label and model name. Explicit `db_table` values should be used only when there is a clear reason.

## 4. Common field conventions

### 4.1 Primary keys

Use a consistent primary-key strategy.

Possible choices include:

- Django-generated integer or big integer primary keys.
- UUID primary keys.

The final choice should be documented and applied consistently.

### 4.2 Timestamps

Models that require lifecycle tracking should generally include:

```python
created_at = models.DateTimeField(auto_now_add=True)
updated_at = models.DateTimeField(auto_now=True)
```

Use timezone-aware timestamps.

Store timestamps in UTC and display them using the relevant business timezone.

### 4.3 Monetary values

Use `DecimalField` rather than floating-point fields.

Example:

```python
price = models.DecimalField(
    max_digits=10,
    decimal_places=2,
)
```

Store the associated currency code where amounts may use different currencies.

### 4.4 Text fields

Use:

- `CharField` for bounded names, labels, codes, and statuses.
- `TextField` for longer descriptions and notes.

### 4.5 Optional values

Use `null=True` only when a database value genuinely may be absent.

Use `blank=True` when Django form or serializer validation should allow an empty value.

Do not make every field nullable by default.

## 5. Identity schema

### 5.1 User table

Proposed table: `accounts_user`

Purpose: Stores authenticated account identity.

| Field | Suggested type | Description |
|---|---|---|
| `id` | Big integer or UUID | Primary key |
| `email` | Email-compatible string | Account email |
| `phone_number` | String | Optional contact number |
| `password` | String | Password hash managed by Django |
| `is_active` | Boolean | Account activation state |
| `is_staff` | Boolean | Django staff permission flag |
| `is_superuser` | Boolean | Django superuser flag |
| `last_login` | Timestamp | Last login |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

The actual user table must follow the custom Django user model and authentication requirements.

Email uniqueness, phone verification, and login identifier policies must be explicitly defined.

Do not use `is_staff` or `is_superuser` as a substitute for the application's provider and customer role model.

### 5.2 Customer profile table

Proposed table: `accounts_customerprofile`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Record identifier |
| `user_id` | Foreign key | Related user |
| `display_name` | String | Customer name |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

Relationship: One user may have one customer profile.

### 5.3 Provider profile table

Proposed table: `providers_providerprofile`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Record identifier |
| `user_id` | Foreign key | Account owner or related account |
| `business_name` | String | Business name |
| `description` | Text | Business description |
| `timezone` | String | Business timezone |
| `is_active` | Boolean | Provider activation state |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

The model may evolve to support multiple owners, administrators, or business locations.

## 6. Provider and staff schema

### 6.1 Staff member table

Proposed table: `providers_staffmember`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Staff identifier |
| `provider_id` | Foreign key | Related provider |
| `user_id` | Nullable foreign key | Optional linked account |
| `display_name` | String | Staff display name |
| `is_active` | Boolean | Staff status |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

A provider may have multiple staff members.

A staff member belongs to one provider in the initial logical model.

### 6.2 Provider membership

If providers need multiple owners, administrators, or staff accounts with different permissions, introduce an explicit membership model.

Possible table: `providers_membership`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Membership identifier |
| `provider_id` | Foreign key | Related provider |
| `user_id` | Foreign key | Related account |
| `role` | String or controlled choice | Provider-level role |
| `is_active` | Boolean | Membership state |
| `created_at` | Timestamp | Creation time |

A unique constraint should prevent duplicate active memberships for the same user and provider, according to the selected membership policy.

Do not introduce both this table and another overlapping role model without a clear distinction.

## 7. Service catalog schema

### 7.1 Service category table

Proposed table: `services_servicecategory`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Category identifier |
| `name` | String | Category name |
| `description` | Text | Optional description |
| `is_active` | Boolean | Category state |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

### 7.2 Service table

Proposed table: `services_service`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Service identifier |
| `category_id` | Foreign key | Related category |
| `name` | String | Service name |
| `description` | Text | Service description |
| `is_active` | Boolean | Service state |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

### 7.3 Provider service table

Proposed table: `services_providerservice`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Offering identifier |
| `provider_id` | Foreign key | Provider |
| `service_id` | Foreign key | General service |
| `price` | Decimal | Provider-specific price |
| `currency` | String | Currency code |
| `duration_minutes` | Positive integer | Service duration |
| `is_active` | Boolean | Offering state |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

Recommended integrity rules:

- Price must not be negative.
- Duration must be positive.
- Provider and service references must exist.
- Duplicate provider-service configurations should be prevented when only one configuration is allowed.

## 8. Staff-service assignment schema

If staff qualifications and service assignments need independent management, use an intermediary table.

Proposed table: `services_staffservice`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Assignment identifier |
| `staff_member_id` | Foreign key | Staff member |
| `provider_service_id` | Foreign key | Provider service |
| `is_active` | Boolean | Assignment state |
| `created_at` | Timestamp | Creation time |

A unique constraint should prevent duplicate staff-service assignments where appropriate.

This table is optional if the initial product does not require staff-specific service assignment.

## 9. Availability schema

### 9.1 Staff availability table

Proposed table: `availability_staffavailability`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Availability identifier |
| `staff_member_id` | Foreign key | Staff member |
| `day_of_week` | Small integer | Weekday |
| `start_time` | Time | Local start time |
| `end_time` | Time | Local end time |
| `effective_from` | Date | Rule start date |
| `effective_until` | Nullable date | Optional rule end |
| `is_active` | Boolean | Rule state |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

The implementation must define weekday numbering consistently.

Recurring schedule rules should be interpreted in the provider's configured timezone.

### 9.2 Staff time-off table

Proposed table: `availability_stafftimeoff`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Time-off identifier |
| `staff_member_id` | Foreign key | Staff member |
| `start_at` | Timestamp | Time-off start |
| `end_at` | Timestamp | Time-off end |
| `reason` | String or text | Optional reason |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

The end timestamp must be later than the start timestamp.

### 9.3 Provider-level availability

If provider operating hours differ from staff schedules, a separate provider availability model may be introduced.

Avoid duplicating provider-level schedules on every staff record unless there is a clear operational need.

## 10. Booking schema

### 10.1 Booking table

Proposed table: `bookings_booking`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Booking identifier |
| `customer_id` | Foreign key | Customer |
| `provider_id` | Foreign key | Provider |
| `provider_service_id` | Foreign key | Selected offering |
| `staff_member_id` | Nullable foreign key | Assigned staff member |
| `start_at` | Timestamp | Booking start |
| `end_at` | Timestamp | Booking end |
| `status` | String or controlled choice | Booking status |
| `location_type` | String or controlled choice | Service location |
| `price_snapshot` | Decimal | Agreed price |
| `currency` | String | Agreed currency |
| `service_name_snapshot` | String | Service name at booking time |
| `duration_minutes_snapshot` | Positive integer | Agreed duration |
| `customer_notes` | Text | Optional customer notes |
| `cancellation_reason` | Text | Optional cancellation reason |
| `cancelled_at` | Nullable timestamp | Cancellation time |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

Supported statuses:

```text
requested
confirmed
completed
cancelled
no_show
```

Supported location types:

```text
at_provider
at_customer_home
at_event_venue
```

### 10.2 Booking location table

If location details are kept separate, use a proposed table such as `bookings_bookinglocation`.

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Location identifier |
| `booking_id` | One-to-one foreign key | Related booking |
| `location_type` | String | Location type |
| `address_line_1` | String | Address |
| `address_line_2` | Nullable string | Additional address |
| `city` | String | City |
| `state` | String | State or region |
| `postal_code` | String | Postal code |
| `country_code` | String | Country code |
| `latitude` | Nullable decimal | Latitude |
| `longitude` | Nullable decimal | Longitude |

Choose either direct booking location fields or a separate location entity according to the actual model. Avoid maintaining duplicate authoritative location values.

### 10.3 Booking status history

A dedicated status history table may be introduced when a complete transition history is required.

Proposed table: `bookings_bookingstatushistory`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | History identifier |
| `booking_id` | Foreign key | Related booking |
| `old_status` | String | Previous status |
| `new_status` | String | New status |
| `changed_by_id` | Nullable foreign key | Actor |
| `reason` | Nullable text | Optional reason |
| `created_at` | Timestamp | Change timestamp |

This is preferable to relying solely on the current booking status when a detailed status timeline is required.

## 11. Notification schema

### 11.1 Notification table

Proposed table: `notifications_notification`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Notification identifier |
| `recipient_id` | Foreign key | Target user |
| `booking_id` | Nullable foreign key | Related booking |
| `channel` | String | Delivery channel |
| `template_key` | String | Template identifier |
| `status` | String | Notification operation status |
| `created_at` | Timestamp | Creation time |
| `sent_at` | Nullable timestamp | Send time |
| `failure_reason` | Nullable text | Safe failure information |

Possible channels include email and push notifications.

Notification status must distinguish between queued, attempted, accepted by a provider, failed, and other states supported by the implementation.

Provider acceptance must not be treated as proof of final delivery.

### 11.2 Device token table

Proposed table: `notifications_devicetoken`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Device record |
| `user_id` | Foreign key | Account owner |
| `token` | Text | Push notification token |
| `platform` | String | Platform identifier |
| `is_active` | Boolean | Token state |
| `last_seen_at` | Nullable timestamp | Last refresh |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

Device tokens must be protected as sensitive operational data.

The model should support token refresh, invalidation, and account ownership checks.

## 12. Audit schema

Proposed table: `audit_auditlog`

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Audit identifier |
| `actor_id` | Nullable foreign key | User performing action |
| `action` | String | Event type |
| `entity_type` | String | Affected entity type |
| `entity_id` | String | Affected entity identifier |
| `metadata` | JSON | Limited structured details |
| `created_at` | Timestamp | Event timestamp |

Audit records should capture important business and security events.

Avoid storing secrets, passwords, access tokens, or unnecessary personal information.

## 13. Future payment schema

Payment functionality is planned for a future phase.

Potential tables include:

### 13.1 Payment

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Payment identifier |
| `booking_id` | Foreign key | Related booking |
| `amount` | Decimal | Payment amount |
| `currency` | String | Currency code |
| `provider_reference` | String | External payment reference |
| `status` | String | Payment state |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

### 13.2 Refund

| Field | Suggested type | Description |
|---|---|---|
| `id` | Primary key | Refund identifier |
| `payment_id` | Foreign key | Related payment |
| `amount` | Decimal | Refund amount |
| `status` | String | Refund state |
| `provider_reference` | String | External reference |
| `created_at` | Timestamp | Creation time |
| `updated_at` | Timestamp | Last update |

The final schema must be designed after the payment provider and payment lifecycle have been selected.

Never store raw payment card details in Pellora's database.

## 14. Important database constraints

The following constraints should be evaluated during implementation.

| Table | Constraint | Purpose |
|---|---|---|
| User | Unique identity field | Prevent duplicate account identities |
| Customer profile | Unique user reference | One customer profile per account |
| Provider service | Unique provider and service | Prevent duplicate offerings |
| Provider service | Positive duration | Reject invalid service duration |
| Provider service | Non-negative price | Reject invalid price |
| Staff service | Unique staff and provider service | Prevent duplicate assignments |
| Staff availability | Valid time range | Reject invalid working periods |
| Staff time off | End after start | Reject invalid time-off periods |
| Booking | End after start | Reject invalid booking intervals |
| Booking | Valid status | Restrict unsupported statuses |
| Booking | Valid location type | Restrict unsupported locations |
| Booking | No overlapping active staff intervals | Prevent scheduling conflicts |

The overlap constraint should use PostgreSQL range operations and the `btree_gist` extension when the final model supports staff assignment.

## 15. Indexing considerations

Indexes should support the most common access patterns.

Potential index candidates:

| Table | Candidate columns |
|---|---|
| User | Email or configured login identifier |
| Customer profile | `user_id` |
| Provider profile | `user_id`, `is_active` |
| Staff member | `provider_id`, `is_active` |
| Provider service | `provider_id`, `service_id`, `is_active` |
| Staff availability | `staff_member_id`, `day_of_week` |
| Staff time off | `staff_member_id`, `start_at`, `end_at` |
| Booking | `customer_id`, `start_at` |
| Booking | `provider_id`, `start_at` |
| Booking | `staff_member_id`, `start_at`, `end_at` |
| Notification | `recipient_id`, `status`, `created_at` |
| Device token | `user_id`, token uniqueness as required |

These are candidates, not a mandatory index list. Review query plans and workload before adding indexes.

## 16. Data retention considerations

The schema must support controlled retention and archival.

Consider separate retention policies for:

- User account data.
- Customer contact information.
- Provider information.
- Booking history.
- Notification records.
- Device tokens.
- Audit records.
- Payment and refund records.
- Uploaded file metadata.

Do not delete historical booking data merely because a service or provider becomes inactive.

Personal information should be handled according to applicable privacy and legal requirements.

## 17. Migration requirements

Every schema change must be managed through Django migrations.

Before deployment:

1. Review model changes.
2. Generate migrations.
3. Inspect generated SQL for important changes.
4. Test migrations against PostgreSQL.
5. Test constraints and relationships.
6. Consider existing production data.
7. Plan any backfill or data transformation.
8. Confirm rollback and recovery implications.

Use backward-compatible changes where possible.

Large data migrations should be planned separately from ordinary schema changes when appropriate.

## 18. Example Django model

The following example demonstrates a simplified booking model.

It is illustrative and should be adapted to the actual application structure.

```python
from django.db import models


class Booking(models.Model):

    class Status(models.TextChoices):
        REQUESTED = "requested", "Requested"
        CONFIRMED = "confirmed", "Confirmed"
        COMPLETED = "completed", "Completed"
        CANCELLED = "cancelled", "Cancelled"
        NO_SHOW = "no_show", "No Show"

    class LocationType(models.TextChoices):
        AT_PROVIDER = "at_provider", "At Provider"
        AT_CUSTOMER_HOME = "at_customer_home", "At Customer Home"
        AT_EVENT_VENUE = "at_event_venue", "At Event Venue"

    customer = models.ForeignKey(
        "accounts.CustomerProfile",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    provider = models.ForeignKey(
        "providers.ProviderProfile",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    provider_service = models.ForeignKey(
        "services.ProviderService",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    staff_member = models.ForeignKey(
        "providers.StaffMember",
        on_delete=models.PROTECT,
        null=True,
        blank=True,
        related_name="bookings",
    )

    start_at = models.DateTimeField()
    end_at = models.DateTimeField()

    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.REQUESTED,
    )

    location_type = models.CharField(
        max_length=30,
        choices=LocationType.choices,
    )

    price_snapshot = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )

    currency = models.CharField(max_length=3)

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=models.Q(end_at__gt=models.F("start_at")),
                name="booking_end_after_start",
            ),
        ]
```

Additional constraints, historical snapshots, validation, and booking overlap prevention should be added according to the final requirements.

## 19. Schema review checklist

### Identity

- [ ] User authentication fields are defined.
- [ ] Account uniqueness policy is documented.
- [ ] Customer profile relationship is defined.
- [ ] Provider profile relationship is defined.
- [ ] Provider membership requirements are evaluated.

### Provider and services

- [ ] Staff ownership is defined.
- [ ] Service categories are modeled.
- [ ] General services are modeled.
- [ ] Provider-specific service offerings are modeled.
- [ ] Staff-service assignment requirements are evaluated.

### Availability and booking

- [ ] Recurring availability is modeled.
- [ ] Staff time off is modeled.
- [ ] Booking relationships are defined.
- [ ] Booking location is represented.
- [ ] Historical booking values are preserved.
- [ ] Booking statuses and location types are consistent.
- [ ] Overlap prevention is implemented where applicable.

### Notifications and audit

- [ ] Notification recipient relationships are defined.
- [ ] Delivery operation status is represented.
- [ ] Device token ownership is defined.
- [ ] Important audit events are represented.

### Database quality

- [ ] Primary keys are consistent.
- [ ] Foreign keys are correct.
- [ ] Constraints are defined.
- [ ] Indexes are justified.
- [ ] Migrations are version-controlled.
- [ ] PostgreSQL-specific behavior is tested.
- [ ] Retention and deletion requirements are documented.

## 20. Related documentation

- `database-architecture.md`
- `database-design-principles.md`
- `entity-relationship-diagram.md`
- `data-types-and-conventions.md`
- `indexing-strategy.md`
- `constraints-and-integrity.md`
- `relationships-and-foreign-keys.md`
- `booking-data-model.md`
- `availability-data-model.md`
- `user-and-provider-data-model.md`
- `notification-data-model.md`
- `migration-strategy.md`
- `technical/backend/models-and-relationships.md`
- `technical/backend/booking-and-availability-logic.md`

## 21. Maintenance

Update this document whenever:

- Database tables are introduced or removed.
- Fields or relationships change.
- Database constraints change.
- Booking or availability requirements change.
- Notification or integration data structures change.
- Payment functionality is introduced.
- Retention or archival policies change.

The backend team must ensure that this documentation remains consistent with the actual PostgreSQL schema and Django migrations.
