# Entity Relationship Diagram

## 1. Purpose

This document describes Pellora's logical database entities and their relationships.

The entity relationship diagram (ERD) provides a high-level view of how customer accounts, providers, staff, services, availability, bookings, notifications, and other platform data relate to one another.

Pellora uses PostgreSQL as its primary database and Django ORM for database access.

**Important:** The diagrams and relationships in this document represent the proposed logical data model. They are not a claim that every table or field has already been implemented. The final schema must be validated against the Django models and migrations in `pellora-back`.

## 2. ERD scope

The initial database model covers these domains:

| Domain | Purpose |
|---|---|
| Identity | Users and account profiles |
| Provider management | Provider businesses and staff |
| Service management | Categories and provider service offerings |
| Availability | Working hours, time off, and blocked periods |
| Booking | Customer reservations and service appointments |
| Notifications | Notification records and delivery tracking |
| Device management | Mobile push notification registrations |
| Audit | Business and administrative activity |
| Payments | Future payment and refund functionality |

## 3. High-level entity relationship diagram

```mermaid
erDiagram
    USER ||--o| CUSTOMER_PROFILE : has
    USER ||--o| PROVIDER_PROFILE : has

    PROVIDER_PROFILE ||--o{ STAFF_MEMBER : manages
    PROVIDER_PROFILE ||--o{ PROVIDER_SERVICE : offers
    SERVICE_CATEGORY ||--o{ SERVICE : groups
    SERVICE ||--o{ PROVIDER_SERVICE : configured_as

    STAFF_MEMBER ||--o{ STAFF_SERVICE : qualified_for
    PROVIDER_SERVICE ||--o{ STAFF_SERVICE : assigned_to

    STAFF_MEMBER ||--o{ STAFF_AVAILABILITY : has
    STAFF_MEMBER ||--o{ STAFF_TIME_OFF : schedules

    CUSTOMER_PROFILE ||--o{ BOOKING : creates
    PROVIDER_PROFILE ||--o{ BOOKING : receives
    PROVIDER_SERVICE ||--o{ BOOKING : selected_for
    STAFF_MEMBER o|--o{ BOOKING : assigned_to

    BOOKING ||--o{ NOTIFICATION : generates
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ DEVICE_TOKEN : registers

    USER ||--o{ AUDIT_LOG : performs
```

The diagram represents logical relationships. Some optionality and cardinality details may change as the actual Django model design is finalized.

## 4. Identity entities

### 4.1 User

Represents an authenticated Pellora account.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `email` | Account email, subject to uniqueness policy |
| `phone_number` | Contact number where supported |
| `password` | Securely stored password hash, if password authentication is used |
| `is_active` | Account activation state |
| `created_at` | Account creation timestamp |
| `updated_at` | Last update timestamp |

The actual authentication fields depend on the custom Django user model.

### 4.2 CustomerProfile

Stores customer-specific profile information.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `user_id` | Related user |
| `display_name` | Customer display name |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |

Relationship:

- One user may have one customer profile.
- One customer profile belongs to one user.

### 4.3 ProviderProfile

Stores provider or business information.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `user_id` | Related account or owner |
| `business_name` | Provider business name |
| `description` | Business description |
| `timezone` | Provider business timezone |
| `is_active` | Provider availability state |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |

A provider may manage multiple staff members and service offerings.

The exact ownership model may evolve to support multiple business owners or administrators.

## 5. Provider and staff entities

### 5.1 StaffMember

Represents an individual who performs services for a provider.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `provider_id` | Related provider |
| `user_id` | Optional linked account |
| `display_name` | Staff display name |
| `is_active` | Staff active state |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |

Relationship:

- One provider can have multiple staff members.
- Each staff member belongs to a provider.
- A staff member may optionally have a user account.

### 5.2 StaffService

Represents the services a staff member is qualified or permitted to perform.

This is an optional intermediary entity when staff-service assignments require their own attributes.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `staff_member_id` | Related staff member |
| `provider_service_id` | Related provider service |
| `is_active` | Assignment state |

A unique constraint should prevent duplicate active assignments for the same staff member and provider service where that is the intended business rule.

## 6. Service entities

### 6.1 ServiceCategory

Groups related services.

Examples:

- Hair.
- Makeup.
- Grooming.
- Skincare.
- Wellness.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `name` | Category name |
| `description` | Optional description |
| `is_active` | Category state |

### 6.2 Service

Represents a general service definition.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `category_id` | Related category |
| `name` | Service name |
| `description` | Service description |
| `is_active` | Service state |

### 6.3 ProviderService

Represents a service offered by a particular provider.

This entity separates the general service definition from provider-specific configuration.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `provider_id` | Provider offering the service |
| `service_id` | General service |
| `price` | Provider-specific price |
| `currency` | Currency code |
| `duration_minutes` | Service duration |
| `is_active` | Offering state |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |

A provider may offer multiple services, and a service may be offered by multiple providers.

The provider-service relationship should be unique according to the chosen service configuration model.

## 7. Availability entities

Availability data determines when staff members can accept bookings.

### 7.1 StaffAvailability

Represents recurring or scheduled working availability.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `staff_member_id` | Related staff member |
| `day_of_week` | Day of week |
| `start_time` | Local working start time |
| `end_time` | Local working end time |
| `effective_from` | Start date of the rule |
| `effective_until` | Optional end date |
| `is_active` | Availability rule state |

The final model may distinguish recurring schedules from date-specific availability.

### 7.2 StaffTimeOff

Represents periods when a staff member cannot accept bookings.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `staff_member_id` | Related staff member |
| `start_at` | Start timestamp |
| `end_at` | End timestamp |
| `reason` | Optional reason |
| `created_at` | Creation timestamp |

The backend must ensure that time-off intervals are valid and interpreted in the correct business timezone.

### 7.3 Availability relationships

- One staff member may have multiple availability rules.
- One staff member may have multiple time-off records.
- Existing bookings must be considered when calculating available slots.
- Availability is derived from schedules, time off, service duration, and existing bookings.

Availability should not be treated as a static list of independent free slots unless the implementation explicitly uses that model.

## 8. Booking entity

### 8.1 Booking

Represents a customer's reservation.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `customer_id` | Customer who created the booking |
| `provider_id` | Provider receiving the booking |
| `provider_service_id` | Selected provider service |
| `staff_member_id` | Assigned staff member, if applicable |
| `start_at` | Booking start timestamp |
| `end_at` | Booking end timestamp |
| `status` | Booking status |
| `location_type` | Service delivery location |
| `price_snapshot` | Agreed booking price |
| `currency` | Agreed currency |
| `service_name_snapshot` | Service name at booking time |
| `duration_minutes_snapshot` | Agreed duration |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |

Supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Supported location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

### 8.2 Booking relationships

A booking references:

- One customer.
- One provider.
- One provider service.
- An optional assigned staff member.

A customer can create multiple bookings.

A provider can receive multiple bookings.

A staff member can be assigned to multiple bookings over time, subject to availability and conflict prevention.

### 8.3 Booking location

Location information may be represented directly on the booking or through a separate `BookingLocation` entity.

A separate entity may be appropriate when location data includes multiple address components, coordinates, access instructions, or independent validation requirements.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `booking_id` | Related booking |
| `location_type` | Booking location type |
| `address_line_1` | Address |
| `address_line_2` | Optional address |
| `city` | City |
| `state` | State or region |
| `postal_code` | Postal code |
| `country_code` | Country code |
| `latitude` | Optional latitude |
| `longitude` | Optional longitude |

Avoid storing unnecessary precise location information.

## 9. Notification entities

### 9.1 Notification

Represents a notification intended for a user.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `recipient_id` | Target user |
| `booking_id` | Optional related booking |
| `channel` | Notification channel |
| `status` | Delivery operation status |
| `template_key` | Notification template identifier |
| `created_at` | Creation timestamp |
| `sent_at` | Optional send timestamp |

Possible channels include:

- Email.
- Push notification.
- Other supported communication channels.

A notification record should not automatically be interpreted as proof that the recipient received or read the message.

### 9.2 DeviceToken

Represents a registered mobile device notification token.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `user_id` | Related user |
| `token` | Push token |
| `platform` | Device platform |
| `is_active` | Registration state |
| `last_seen_at` | Last registration or refresh |
| `created_at` | Creation timestamp |

Device tokens must be treated as sensitive operational data.

## 10. Audit entity

### 10.1 AuditLog

Represents a business or security event.

Potential fields:

| Field | Description |
|---|---|
| `id` | Primary key |
| `actor_id` | User who performed the action, if applicable |
| `action` | Event type |
| `entity_type` | Affected entity type |
| `entity_id` | Affected entity identifier |
| `metadata` | Limited structured event details |
| `created_at` | Event timestamp |

Audit records should be protected against unauthorized modification.

Avoid storing passwords, tokens, or unnecessary personal information in audit metadata.

## 11. Future payment entities

Payment functionality is planned for a future phase.

Potential entities include:

- `Payment`
- `Refund`
- `PaymentWebhookEvent`

A payment may reference a booking and store:

- Amount.
- Currency.
- Payment provider reference.
- Payment status.
- Creation timestamp.
- Completion timestamp.

A refund may reference a payment and store its amount, status, reason, and provider reference.

Payment state must be independently modeled from booking state.

The final payment schema must be designed after a payment gateway and payment workflow have been selected.

## 12. Booking relationship detail

```mermaid
erDiagram
    CUSTOMER_PROFILE ||--o{ BOOKING : creates
    PROVIDER_PROFILE ||--o{ BOOKING : receives
    PROVIDER_SERVICE ||--o{ BOOKING : selected
    STAFF_MEMBER o|--o{ BOOKING : assigned

    PROVIDER_PROFILE ||--o{ PROVIDER_SERVICE : offers
    SERVICE ||--o{ PROVIDER_SERVICE : defines

    BOOKING ||--o| BOOKING_LOCATION : has
    BOOKING ||--o{ NOTIFICATION : generates
```

This diagram highlights the primary booking relationships.

The optional `BookingLocation` entity and notification cardinality should be aligned with the actual implementation.

## 13. Data integrity requirements

The database should enforce the following rules where applicable:

| Requirement | Integrity mechanism |
|---|---|
| Unique account identity | Unique constraint |
| Valid provider-service relationship | Foreign keys and backend validation |
| Positive service duration | Check constraint |
| Valid booking interval | Check constraint |
| Valid booking status | Application validation and database constraint where appropriate |
| Valid booking location type | Application validation and database constraint where appropriate |
| No duplicate provider-service configuration | Unique constraint |
| No overlapping active staff bookings | PostgreSQL exclusion constraint |
| Valid notification recipient | Foreign key |
| Valid device registration ownership | Foreign key and backend authorization |

The exact constraints must be implemented in Django models and migrations.

## 14. Booking overlap protection

PostgreSQL should prevent overlapping active bookings for the same assigned staff member.

The logical rule is:

- A staff member cannot have overlapping `requested` or `confirmed` bookings.
- Cancelled bookings do not block availability.
- Completed bookings remain historical records and do not block future time slots.
- Unassigned bookings require a separate availability and assignment strategy.

An exclusion constraint using PostgreSQL `btree_gist` is a suitable implementation approach.

Example:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings_booking
ADD CONSTRAINT prevent_staff_booking_overlap
EXCLUDE USING GIST (
    staff_member_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
WHERE (
    staff_member_id IS NOT NULL
    AND status IN ('requested', 'confirmed')
);
```

This is illustrative SQL. Actual table and field names must match the implemented schema.

## 15. Deletion and historical relationships

Deletion policies must preserve important business history.

Recommended considerations:

- Avoid deleting completed bookings through cascading user deletion.
- Preserve booking price and service snapshots.
- Prevent deletion of providers with important historical references unless a controlled archival process exists.
- Deactivate services that are no longer offered.
- Deactivate staff accounts or assignments when appropriate.
- Apply privacy and retention policies to personal information.
- Define separate policies for audit records and notification history.

The final `on_delete` behavior must be selected for each relationship.

## 16. Timezone and date relationships

All stored timestamps should use UTC.

The provider's configured timezone should determine how local working hours and availability rules are interpreted.

The default business timezone is `Asia/Kolkata`.

Recurring schedules should store local business-time rules together with sufficient timezone context to calculate actual UTC intervals correctly.

Booking timestamps should represent concrete instants in time.

## 17. ERD maintenance

Update the ERD whenever:

- A new database entity is introduced.
- A relationship changes.
- A foreign key is added or removed.
- Booking structure changes.
- Availability rules change.
- Payment functionality is introduced.
- Notification architecture changes.
- Audit requirements change.

The ERD should be reviewed alongside Django model and migration changes.

## 18. Related documentation

- `database-architecture.md`
- `database-design-principles.md`
- `database-schema.md`
- `data-types-and-conventions.md`
- `relationships-and-foreign-keys.md`
- `constraints-and-integrity.md`
- `booking-data-model.md`
- `availability-data-model.md`
- `user-and-provider-data-model.md`
- `notification-data-model.md`
- `migration-strategy.md`
- `technical/backend/models-and-relationships.md`
- `technical/backend/booking-and-availability-logic.md`

## 19. Implementation checklist

- [ ] Identity entities are modeled.
- [ ] Customer and provider profiles are related correctly.
- [ ] Provider and staff relationships are defined.
- [ ] Service categories and services are modeled.
- [ ] Provider-specific service configuration is represented.
- [ ] Staff-service assignments are modeled if required.
- [ ] Availability and time-off relationships are defined.
- [ ] Booking relationships are implemented.
- [ ] Booking location requirements are represented.
- [ ] Historical booking snapshots are preserved.
- [ ] Notification and device registration relationships are defined.
- [ ] Audit records are modeled where required.
- [ ] Future payment entities are kept separate from booking state.
- [ ] Database constraints protect critical relationships.
- [ ] ERD matches the actual Django models and migrations.
