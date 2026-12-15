# Models and Database Relationships

## 1. Overview

Pellora uses Django ORM models to represent its business entities and PostgreSQL database relationships.

The database model design must support:

- Customer accounts.
- Provider and business management.
- Multiple business locations.
- Staff management.
- Service catalogs.
- Staff availability.
- Customer bookings.
- Booking history.
- Notifications.
- Customer reviews.
- Future payment processing.

This document defines the initial logical data model. Exact fields and constraints may evolve during implementation.

---

## 2. Model Architecture

The models are organized by Django application.

| Application | Main Models |
|---|---|
| Accounts | User, UserProfile |
| Businesses | Business, BusinessLocation, Staff, BusinessMember |
| Catalog | ServiceCategory, Service, StaffService |
| Availability | WorkingHours, StaffAvailability, TimeOff, ScheduleException |
| Bookings | Booking, BookingStatusHistory |
| Notifications | Notification, NotificationTemplate |
| Reviews | Review |
| Payments | Payment, Refund |

Each application owns its domain-specific models.

Cross-application relationships should use explicit model references.

---

## 3. Common Model Conventions

### 3.1 Primary Keys

Use UUID primary keys for major business entities.

```python
import uuid

from django.db import models


class BaseModel(models.Model):
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
```

Use this abstract base model where creation and update timestamps are appropriate.

Not every model needs both timestamps. Choose fields according to the entity's lifecycle.

### 3.2 Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Model | PascalCase | `BusinessLocation` |
| Field | snake_case | `created_at` |
| Foreign key | Singular | `business` |
| Many-to-many | Plural | `services` |
| Enum choices | Uppercase constant | `BOOKING_STATUS` |
| Database table | Django default or explicit | `bookings_booking` |

### 3.3 Monetary Values

Use `DecimalField` for prices.

```python
price = models.DecimalField(
    max_digits=10,
    decimal_places=2,
)
```

Avoid floating-point values for financial calculations.

### 3.4 Timestamps

Use timezone-aware datetime fields.

Django should have:

```python
USE_TZ = True
```

Store timestamps consistently and display them in the appropriate business timezone.

---

# 4. Accounts Models

Application:

```text
apps/accounts/
```

## 4.1 User Model

The User model represents platform users.

A user may act as:

- Customer.
- Business owner.
- Staff member.
- Platform administrator.

These roles should be managed through explicit business membership and permission relationships rather than assuming one user can have only one role.

### Recommended Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| email | Email | Unique login email |
| first_name | String | First name |
| last_name | String | Last name |
| phone_number | String | Contact number |
| is_active | Boolean | Account status |
| is_staff | Boolean | Django admin access |
| date_joined | DateTime | Registration time |

Use Django's `AbstractBaseUser` and `PermissionsMixin` when implementing a custom email-based user model.

### Example

```python
import uuid

from django.contrib.auth.models import (
    AbstractBaseUser,
    PermissionsMixin,
)
from django.db import models


class User(AbstractBaseUser, PermissionsMixin):

    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    email = models.EmailField(unique=True)

    first_name = models.CharField(max_length=100)

    last_name = models.CharField(max_length=100)

    phone_number = models.CharField(
        max_length=20,
        blank=True,
    )

    is_active = models.BooleanField(default=True)

    is_staff = models.BooleanField(default=False)

    date_joined = models.DateTimeField(auto_now_add=True)

    USERNAME_FIELD = "email"

    REQUIRED_FIELDS = ["first_name", "last_name"]
```

A complete implementation must also provide a custom user manager and any required model metadata.

## 4.2 UserProfile Model

Stores additional user information.

| Field | Type |
|---|---|
| id | UUID |
| user | One-to-one User |
| profile_image | Image |
| date_of_birth | Date, optional |
| created_at | DateTime |
| updated_at | DateTime |

A user profile should not duplicate authentication credentials.

---

# 5. Businesses Models

Application:

```text
apps/businesses/
```

## 5.1 Business Model

Represents a beauty, grooming, or wellness business.

### Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| owner | ForeignKey User | Business owner |
| name | String | Business name |
| description | Text | Business description |
| business_type | String | Business category |
| email | Email | Contact email |
| phone_number | String | Contact number |
| timezone | String | Business timezone |
| status | String | Business status |
| created_at | DateTime | Creation time |
| updated_at | DateTime | Update time |

A business may have multiple staff members, locations, and services.

## 5.2 BusinessLocation Model

Represents a physical business location.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| business | ForeignKey Business |
| name | String |
| address_line_1 | String |
| address_line_2 | String, optional |
| city | String |
| state | String |
| postal_code | String |
| country | String |
| latitude | Decimal, optional |
| longitude | Decimal, optional |
| is_primary | Boolean |
| is_active | Boolean |

A business may have multiple locations.

## 5.3 BusinessMember Model

Connects users to businesses with specific permissions.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| business | ForeignKey Business |
| user | ForeignKey User |
| role | String |
| status | String |
| joined_at | DateTime |

Possible roles:

- owner
- manager
- staff

Possible statuses:

- invited
- active
- suspended

A user may belong to multiple businesses.

Enforce uniqueness for the intended business-user membership relationship.

## 5.4 Staff Model

Represents an individual who provides services.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| business | ForeignKey Business |
| user | ForeignKey User, optional |
| display_name | String |
| description | Text |
| is_active | Boolean |
| created_at | DateTime |
| updated_at | DateTime |

A staff member may be associated with a platform user account or managed by the business without a separate login.

---

# 6. Catalog Models

Application:

```text
apps/catalog/
```

## 6.1 ServiceCategory Model

Represents a service category.

Examples:

- Hair.
- Makeup.
- Skincare.
- Massage.
- Nail care.
- Grooming.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| name | String |
| slug | Slug |
| description | Text |
| is_active | Boolean |

Categories may be global or business-specific depending on product requirements.

## 6.2 Service Model

Represents a service offered by a business.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| business | ForeignKey Business |
| category | ForeignKey ServiceCategory |
| name | String |
| description | Text |
| duration_minutes | Positive Integer |
| price | Decimal |
| currency | String |
| is_active | Boolean |
| created_at | DateTime |
| updated_at | DateTime |

Example:

```python
class Service(BaseModel):

    business = models.ForeignKey(
        "businesses.Business",
        on_delete=models.PROTECT,
        related_name="services",
    )

    category = models.ForeignKey(
        "catalog.ServiceCategory",
        on_delete=models.PROTECT,
        related_name="services",
    )

    name = models.CharField(max_length=200)

    description = models.TextField(blank=True)

    duration_minutes = models.PositiveIntegerField()

    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )

    currency = models.CharField(
        max_length=3,
        default="INR",
    )

    is_active = models.BooleanField(default=True)
```

The actual implementation should validate that duration and price are greater than zero.

## 6.3 StaffService Model

Defines which services a staff member can perform.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| staff | ForeignKey Staff |
| service | ForeignKey Service |
| is_active | Boolean |

Add a unique constraint for the staff-service combination.

This relationship allows different staff members to provide different services within the same business.

---

# 7. Availability Models

Application:

```text
apps/availability/
```

## 7.1 WorkingHours Model

Represents recurring business or staff working hours.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| business | ForeignKey Business |
| staff | ForeignKey Staff, optional |
| weekday | Integer |
| start_time | Time |
| end_time | Time |
| is_active | Boolean |

Use weekday values consistently, such as:

```text
0 = Monday
1 = Tuesday
2 = Wednesday
3 = Thursday
4 = Friday
5 = Saturday
6 = Sunday
```

A business may define default working hours, while staff may have individual schedules.

## 7.2 StaffAvailability Model

Stores specific availability periods when needed.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| staff | ForeignKey Staff |
| start_datetime | DateTime |
| end_datetime | DateTime |
| is_available | Boolean |

Use this model for explicit availability periods rather than duplicating recurring working-hour records.

## 7.3 TimeOff Model

Represents staff leave or unavailable periods.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| staff | ForeignKey Staff |
| start_datetime | DateTime |
| end_datetime | DateTime |
| reason | String, optional |
| status | String |

Validate that the end datetime is later than the start datetime.

## 7.4 ScheduleException Model

Represents special schedule changes.

Examples:

- Public holidays.
- Special opening hours.
- Temporary closures.
- Extended business hours.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| business | ForeignKey Business |
| staff | ForeignKey Staff, optional |
| date | Date |
| start_time | Time, optional |
| end_time | Time, optional |
| is_closed | Boolean |
| reason | String, optional |

Define clear precedence rules between recurring hours and schedule exceptions.

---

# 8. Booking Models

Application:

```text
apps/bookings/
```

## 8.1 Booking Model

Represents a customer's service reservation.

### Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| customer | ForeignKey User | Customer |
| business | ForeignKey Business | Service provider |
| staff | ForeignKey Staff | Assigned staff |
| service | ForeignKey Service | Booked service |
| location | ForeignKey BusinessLocation, optional | Provider location |
| start_datetime | DateTime | Booking start |
| end_datetime | DateTime | Booking end |
| location_type | String | Service location |
| service_address | Text, optional | Customer or venue address |
| price_snapshot | Decimal | Agreed booking price |
| currency | String | Booking currency |
| status | String | Booking status |
| created_at | DateTime | Creation time |
| updated_at | DateTime | Update time |

### Booking Statuses

```text
requested
confirmed
completed
cancelled
no_show
```

### Location Types

```text
at_provider
at_customer_home
at_event_venue
```

### Example

```python
class Booking(BaseModel):

    customer = models.ForeignKey(
        "accounts.User",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    business = models.ForeignKey(
        "businesses.Business",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    staff = models.ForeignKey(
        "businesses.Staff",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    service = models.ForeignKey(
        "catalog.Service",
        on_delete=models.PROTECT,
        related_name="bookings",
    )

    start_datetime = models.DateTimeField()

    end_datetime = models.DateTimeField()

    price_snapshot = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )

    currency = models.CharField(
        max_length=3,
        default="INR",
    )

    status = models.CharField(
        max_length=20,
        choices=[
            ("requested", "Requested"),
            ("confirmed", "Confirmed"),
            ("completed", "Completed"),
            ("cancelled", "Cancelled"),
            ("no_show", "No Show"),
        ],
        default="requested",
    )
```

The final model must also include the selected location fields and appropriate database constraints.

## 8.2 BookingStatusHistory Model

Records booking status transitions.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| booking | ForeignKey Booking |
| previous_status | String, optional |
| new_status | String |
| changed_by | ForeignKey User, optional |
| note | Text, optional |
| created_at | DateTime |

This model provides an audit trail of important booking changes.

---

# 9. Notifications Models

Application:

```text
apps/notifications/
```

## 9.1 Notification Model

Stores notifications sent to users.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| recipient | ForeignKey User |
| notification_type | String |
| channel | String |
| title | String |
| message | Text |
| status | String |
| sent_at | DateTime, optional |
| read_at | DateTime, optional |
| created_at | DateTime |

Possible channels:

- email
- push
- in_app

Possible statuses:

- pending
- sent
- failed
- read

## 9.2 NotificationTemplate Model

Stores reusable notification templates.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| name | String |
| channel | String |
| subject | String, optional |
| body | Text |
| is_active | Boolean |

Avoid storing sensitive information in notification messages.

---

# 10. Reviews Models

Application:

```text
apps/reviews/
```

## 10.1 Review Model

Represents customer feedback after a completed booking.

### Fields

| Field | Type |
|---|---|
| id | UUID |
| booking | One-to-one Booking |
| customer | ForeignKey User |
| business | ForeignKey Business |
| rating | Positive Integer |
| comment | Text, optional |
| is_visible | Boolean |
| created_at | DateTime |
| updated_at | DateTime |

Validation rules:

- Rating must be within the approved range, initially 1–5.
- Only eligible customers can submit reviews.
- The associated booking must be completed.
- A booking can have at most one review.
- Review visibility may be controlled through moderation.

---

# 11. Future Payment Models

Application:

```text
apps/payments/
```

These models are planned for future implementation.

## 11.1 Payment Model

Potential fields:

| Field | Type |
|---|---|
| id | UUID |
| booking | ForeignKey Booking |
| customer | ForeignKey User |
| amount | Decimal |
| currency | String |
| provider | String |
| provider_reference | String |
| status | String |
| created_at | DateTime |
| updated_at | DateTime |

## 11.2 Refund Model

Potential fields:

| Field | Type |
|---|---|
| id | UUID |
| payment | ForeignKey Payment |
| amount | Decimal |
| reason | Text |
| status | String |
| provider_reference | String |
| created_at | DateTime |

Payment models must be designed around the selected payment provider and its transaction lifecycle.

---

# 12. Entity Relationship Diagram

The following diagram shows the major logical relationships.

```text
                         USER
                          |
          +---------------+----------------+
          |               |                |
          v               v                v
       BUSINESS         BOOKING          PROFILE
          |
     +----+---------------------+
     |                          |
     v                          v
 BUSINESS_LOCATION            STAFF
                                |
                                v
                           STAFF_SERVICE
                                |
                                v
                             SERVICE
                                |
                                v
                         SERVICE_CATEGORY

USER ---------------------- BOOKING
                              |
                +-------------+-------------+
                |             |             |
                v             v             v
          BOOKING_STATUS   NOTIFICATION   REVIEW
             HISTORY

STAFF ---------------- AVAILABILITY
  |                         |
  |                         +-- WORKING_HOURS
  |                         +-- TIME_OFF
  |                         +-- SCHEDULE_EXCEPTION
  |
  +--------------------- BOOKING
```

This is a logical overview. Actual foreign key relationships and cardinalities are defined in the individual Django models.

---

# 13. Database Constraints

Use database constraints to protect data integrity.

Recommended constraints include:

| Model | Constraint |
|---|---|
| User | Unique email |
| BusinessMember | Unique business-user membership |
| StaffService | Unique staff-service combination |
| Booking | End datetime must be after start datetime |
| Booking | Valid booking status |
| Booking | No overlapping active bookings per staff |
| Review | One review per booking |
| Review | Rating within approved range |

Example:

```python
class Meta:
    constraints = [
        models.CheckConstraint(
            condition=models.Q(
                end_datetime__gt=models.F("start_datetime")
            ),
            name="booking_end_after_start",
        ),
    ]
```

Booking overlap prevention requires a PostgreSQL exclusion constraint, not just a normal check constraint.

Validate relationships between business, service, and staff in application services as well as through appropriate database design.

---

# 14. Deletion and Historical Data

Use deletion policies carefully.

Recommended approach:

- Protect users referenced by historical bookings.
- Protect businesses referenced by bookings.
- Protect services referenced by bookings.
- Preserve booking status history.
- Preserve payment transaction records.
- Use soft deletion or archival for important business entities where appropriate.

Do not cascade-delete historical booking and financial records simply because a provider removes a service or closes a business.

---

# 15. Model Implementation Guidelines

1. Keep each model in its responsible Django application.
2. Use UUID primary keys for major business entities.
3. Use explicit foreign key relationships.
4. Use descriptive `related_name` values.
5. Use `DecimalField` for monetary amounts.
6. Use timezone-aware datetime fields.
7. Add database constraints for critical business rules.
8. Use migrations to manage schema changes.
9. Avoid unnecessary duplicate data.
10. Preserve historical booking and payment information.
11. Validate cross-model business rules through service-layer operations.
12. Write tests for model validation and database constraints.

---

# 16. Model Implementation Order

Implement models in dependency order.

| Phase | Models |
|---|---|
| 1 | User, UserProfile |
| 2 | Business, BusinessLocation, BusinessMember |
| 3 | Staff |
| 4 | ServiceCategory, Service, StaffService |
| 5 | WorkingHours, StaffAvailability, TimeOff, ScheduleException |
| 6 | Booking, BookingStatusHistory |
| 7 | Notification, NotificationTemplate |
| 8 | Review |
| 9 | Payment, Refund |

Create the custom user model before the initial production database migrations.

---

# 17. Model Development Checklist

- [ ] Define custom User model.
- [ ] Define UserProfile.
- [ ] Define Business.
- [ ] Define BusinessLocation.
- [ ] Define BusinessMember.
- [ ] Define Staff.
- [ ] Define ServiceCategory.
- [ ] Define Service.
- [ ] Define StaffService.
- [ ] Define WorkingHours.
- [ ] Define StaffAvailability.
- [ ] Define TimeOff.
- [ ] Define ScheduleException.
- [ ] Define Booking.
- [ ] Define BookingStatusHistory.
- [ ] Define Notification.
- [ ] Define NotificationTemplate.
- [ ] Define Review.
- [ ] Plan future payment models.
- [ ] Add database constraints.
- [ ] Create and review migrations.
- [ ] Write model tests.

---

# 18. Final Guidelines

- Treat this document as the initial logical data model.
- Keep model ownership aligned with Django applications.
- Avoid unnecessary coupling between applications.
- Use database constraints for critical integrity rules.
- Preserve booking history and agreed booking prices.
- Keep availability and booking logic consistent.
- Review model changes before applying production migrations.
- Update this document whenever the approved database model changes.