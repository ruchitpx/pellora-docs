# User and Provider Data Model

## 1. Purpose

This document defines the proposed database model for users, customer profiles, provider businesses, and staff members in Pellora.

Pellora supports multiple types of users:

- Customers who discover and book services.
- Providers who manage businesses and services.
- Staff members who perform services.
- Administrators who manage and support the platform.

The user and provider data model establishes identity, ownership, business relationships, and access boundaries across the platform.

The Django backend is the authoritative source for account information, permissions, and business ownership.

## 2. Design principles

Follow these principles:

1. Use one central authentication identity model.
2. Keep authentication credentials separate from business profile information.
3. Support users who may have more than one platform role.
4. Represent provider businesses independently from individual user accounts.
5. Allow provider businesses to have multiple staff members.
6. Enforce ownership and access permissions in the backend.
7. Store phone numbers as strings, not numeric values.
8. Use normalized relational models for core business data.
9. Preserve relevant historical information where business records depend on it.
10. Avoid exposing private account information through public provider APIs.

## 3. User domain overview

The user domain contains the following conceptual entities:

| Entity | Purpose |
|---|---|
| User | Authentication identity |
| CustomerProfile | Customer-specific information |
| Provider | Business or service provider |
| ProviderMembership | User's relationship with a provider |
| Staff | Person performing services |
| StaffService | Services a staff member is qualified to perform |
| ProviderLocation | Business operating location |
| ProviderCategory | Business classification |
| Address | Structured address information, where shared modeling is appropriate |

Not every entity must be introduced in the first implementation. The final model should match the required workflows.

## 4. High-level relationships

```mermaid
erDiagram
    USER ||--o| CUSTOMER_PROFILE : has
    USER ||--o{ PROVIDER_MEMBERSHIP : participates_in
    PROVIDER ||--o{ PROVIDER_MEMBERSHIP : has
    PROVIDER ||--o{ STAFF : employs
    USER o|--o| STAFF : linked_to
    PROVIDER ||--o{ PROVIDER_LOCATION : operates
    STAFF ||--o{ STAFF_SERVICE : qualified_for
    PROVIDER_SERVICE ||--o{ STAFF_SERVICE : assigned_to
```

A provider business is not the same thing as the user who owns it.

This distinction allows a business to continue operating when its owner changes or when multiple users manage the business.

## 5. User authentication model

Pellora should use a central Django user model.

A custom user model is recommended when starting a new Django project because changing the user model after migrations and production data exist can be difficult.

### 5.1 Example user model

```python
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    email = models.EmailField(unique=True)

    phone_number = models.CharField(
        max_length=20,
        blank=True,
    )

    is_email_verified = models.BooleanField(default=False)
    is_phone_verified = models.BooleanField(default=False)

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

This is an illustrative starting point.

The final authentication model should define:

- Username or email login behavior.
- Email uniqueness and normalization.
- Phone number verification.
- Account activation.
- Password reset.
- Account suspension.
- Authentication token lifecycle.

If email is the primary login identifier, configure Django's authentication behavior accordingly rather than assuming that a unique email field automatically changes the login mechanism.

## 6. User roles and permissions

Pellora has different user responsibilities.

| Role | Responsibilities |
|---|---|
| Customer | Discover services and manage own bookings |
| Provider owner | Manage a provider business |
| Provider manager | Manage permitted business operations |
| Staff | View assigned work and relevant schedules |
| Administrator | Manage platform-level operations |

A user may have more than one role.

For example, a provider owner may also book services as a customer.

Avoid implementing roles as a single mutually exclusive field if the product needs multiple simultaneous responsibilities.

### 6.1 Role modeling

Possible approaches include:

- Django groups and permissions.
- A dedicated role assignment model.
- Provider-specific membership roles.
- A combination of platform permissions and business membership roles.

Provider membership roles should be scoped to a particular provider.

For example, a user can be an owner of one business and a staff member of another.

The backend must validate permissions against the relevant provider and object.

## 7. Customer profile

The customer profile stores information associated with customer activity.

Example fields:

| Field | Type | Purpose |
|---|---|---|
| user | One-to-one relationship | Account reference |
| display_name | String | Customer display name |
| date_of_birth | Date, optional | Only if required by product workflows |
| profile_image | File reference, optional | Profile picture |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

### 7.1 Django model

```python
class CustomerProfile(models.Model):
    user = models.OneToOneField(
        "accounts.User",
        on_delete=models.CASCADE,
        related_name="customer_profile",
    )

    display_name = models.CharField(max_length=150)

    profile_image = models.ImageField(
        upload_to="customers/profiles/",
        null=True,
        blank=True,
    )

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

Avoid collecting unnecessary personal information.

A customer's date of birth, gender, or other personal attributes should only be stored when there is a clear product requirement and an appropriate privacy basis.

## 8. Provider business model

A provider represents a business offering services through Pellora.

Examples include:

- Beauty salons.
- Barbershops.
- Makeup artists.
- Wellness studios.
- Independent service professionals.

A provider can have multiple users associated with it.

### 8.1 Suggested fields

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Provider identifier |
| name | String | Business name |
| slug | String | Public URL identifier |
| description | Text | Business description |
| email | Email | Business contact email |
| phone_number | String | Business contact number |
| timezone | String | IANA timezone |
| status | Choice | Business lifecycle state |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

### 8.2 Django model

```python
import uuid

from django.db import models


class Provider(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "Draft"
        PENDING = "pending", "Pending review"
        ACTIVE = "active", "Active"
        SUSPENDED = "suspended", "Suspended"
        INACTIVE = "inactive", "Inactive"

    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    name = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)

    description = models.TextField(blank=True)

    email = models.EmailField(blank=True)
    phone_number = models.CharField(
        max_length=20,
        blank=True,
    )

    timezone = models.CharField(
        max_length=64,
        default="Asia/Kolkata",
    )

    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.DRAFT,
    )

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

The status values are proposed lifecycle examples and should be aligned with provider onboarding and administration requirements.

## 9. Provider membership

Provider membership connects users to provider businesses.

It supports multiple users managing the same provider.

### 9.1 Membership roles

Possible roles:

- Owner.
- Manager.
- Staff administrator.
- Other limited business roles.

The final role list should reflect actual permission requirements.

### 9.2 Django model

```python
class ProviderMembership(models.Model):
    class Role(models.TextChoices):
        OWNER = "owner", "Owner"
        MANAGER = "manager", "Manager"
        STAFF_ADMIN = "staff_admin", "Staff administrator"

    user = models.ForeignKey(
        "accounts.User",
        on_delete=models.CASCADE,
        related_name="provider_memberships",
    )

    provider = models.ForeignKey(
        Provider,
        on_delete=models.CASCADE,
        related_name="memberships",
    )

    role = models.CharField(
        max_length=30,
        choices=Role.choices,
    )

    is_active = models.BooleanField(default=True)

    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["user", "provider"],
                name="unique_provider_user_membership",
            ),
        ]
```

If a user needs multiple roles within one provider, use a separate role-assignment structure rather than duplicating memberships.

### 9.3 Membership validation

The backend should validate:

- The membership is active.
- The requested operation is permitted for the membership role.
- The target resource belongs to the same provider.
- Suspended providers cannot perform restricted business operations.
- Ownership transfer follows an approved workflow.

Removing a membership should not automatically delete the user account.

## 10. Staff model

A staff record represents an individual who performs services for a provider.

A staff member may have a linked user account or may initially exist only as a business record.

This supports providers who want to manage employees before those employees create Pellora accounts.

### 10.1 Suggested fields

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Staff identifier |
| provider | Foreign key | Employing provider |
| user | Foreign key, optional | Linked platform account |
| display_name | String | Staff name |
| email | Email, optional | Contact information |
| phone_number | String, optional | Contact information |
| is_active | Boolean | Employment or availability state |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

### 10.2 Django model

```python
class Staff(models.Model):
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    provider = models.ForeignKey(
        Provider,
        on_delete=models.CASCADE,
        related_name="staff_members",
    )

    user = models.ForeignKey(
        "accounts.User",
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="staff_profiles",
    )

    display_name = models.CharField(max_length=150)

    email = models.EmailField(blank=True)
    phone_number = models.CharField(
        max_length=20,
        blank=True,
    )

    is_active = models.BooleanField(default=True)

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

The optional user relationship allows staff members to be linked to platform accounts when required.

If each user can have only one staff profile, add a uniqueness constraint on the user field. If users can work for multiple providers, the relationship must support that explicitly.

## 11. Staff service assignments

Not every staff member necessarily performs every service offered by a provider.

A staff-service relationship can represent qualification or assignment.

Example:

```text
Provider:
  Pellora Beauty Studio

Services:
  Haircut
  Hair Coloring
  Makeup

Staff:
  Staff A -> Haircut, Hair Coloring
  Staff B -> Makeup
```

### 11.1 Django model

```python
class StaffService(models.Model):
    staff = models.ForeignKey(
        "providers.Staff",
        on_delete=models.CASCADE,
        related_name="service_assignments",
    )

    provider_service = models.ForeignKey(
        "services.ProviderService",
        on_delete=models.CASCADE,
        related_name="staff_assignments",
    )

    is_active = models.BooleanField(default=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["staff", "provider_service"],
                name="unique_staff_provider_service",
            ),
        ]
```

The backend must verify that the staff member and provider service belong to the same provider.

A simple foreign-key relationship does not guarantee this cross-table business rule.

## 12. Provider locations

A provider may operate from one or more locations.

A location may represent:

- A salon or studio.
- A branch.
- A business operating address.
- A location used for customer appointments.

### 12.1 Suggested fields

| Field | Type | Purpose |
|---|---|---|
| id | UUID | Location identifier |
| provider | Foreign key | Owning provider |
| name | String | Location name |
| address_line_1 | String | Address |
| address_line_2 | String, optional | Additional address |
| city | String | City |
| state | String | State or region |
| postal_code | String | Postal code |
| country_code | String | Country code |
| latitude | Decimal, optional | Coordinates |
| longitude | Decimal, optional | Coordinates |
| is_active | Boolean | Location state |

### 12.2 Django model

```python
class ProviderLocation(models.Model):
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    provider = models.ForeignKey(
        Provider,
        on_delete=models.CASCADE,
        related_name="locations",
    )

    name = models.CharField(max_length=150)

    address_line_1 = models.CharField(max_length=255)
    address_line_2 = models.CharField(
        max_length=255,
        blank=True,
    )

    city = models.CharField(max_length=100)
    state = models.CharField(max_length=100)
    postal_code = models.CharField(max_length=20)
    country_code = models.CharField(max_length=2)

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

    is_active = models.BooleanField(default=True)
```

Location fields are illustrative.

If address reuse becomes important, introduce a shared address model. Avoid creating an abstraction before the product requires it.

## 13. Provider categories

Provider categories help customers discover relevant businesses.

Examples:

- Beauty.
- Hair and grooming.
- Makeup.
- Wellness.
- Spa services.

A provider may belong to more than one category.

A normalized category model may be used:

```python
class ProviderCategory(models.Model):
    name = models.CharField(
        max_length=100,
        unique=True,
    )

    slug = models.SlugField(unique=True)

    is_active = models.BooleanField(default=True)


class ProviderCategoryAssignment(models.Model):
    provider = models.ForeignKey(
        Provider,
        on_delete=models.CASCADE,
        related_name="category_assignments",
    )

    category = models.ForeignKey(
        ProviderCategory,
        on_delete=models.CASCADE,
        related_name="provider_assignments",
    )

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["provider", "category"],
                name="unique_provider_category",
            ),
        ]
```

This structure supports category management without duplicating category names across providers.

## 14. Account and provider lifecycle

User accounts and provider businesses have independent lifecycles.

For example:

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Suspended
    Suspended --> Active
    Active --> Deactivated
    Deactivated --> Active
```

Provider lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending
    Pending --> Active
    Pending --> Rejected
    Active --> Suspended
    Suspended --> Active
    Active --> Inactive
```

These diagrams illustrate possible transitions.

The backend should validate allowed transitions and record important administrative actions.

Do not use account deletion as a substitute for suspension or deactivation.

## 15. Ownership and access control

Provider data must be scoped to the correct provider.

Examples:

- A provider owner can manage their business.
- A manager can access only permitted operations.
- Staff members can access their assigned work.
- Customers can access their own profile and bookings.
- Administrators can access platform operations according to administrative permissions.

Every protected backend operation must validate authorization.

Illustrative query:

```python
provider = Provider.objects.filter(
    id=provider_id,
    memberships__user=request.user,
    memberships__is_active=True,
).first()
```

This query identifies a provider associated with an active membership. It does not replace role-specific authorization checks.

For staff-specific operations, also validate that the linked staff record belongs to the provider and that the user's permissions allow the requested action.

## 16. Data integrity considerations

Recommended integrity rules:

| Rule | Enforcement |
|---|---|
| User email uniqueness | Database constraint |
| Provider slug uniqueness | Database constraint |
| One membership per user and provider | Unique constraint |
| One staff-service assignment per pair | Unique constraint |
| One provider-category assignment per pair | Unique constraint |
| Provider membership role validity | Model choices and validation |
| Staff-provider relationship consistency | Backend validation or stronger schema design |
| Staff-service-provider consistency | Backend validation or stronger schema design |
| Valid geographic coordinates | Check constraints and validation |
| Active provider restrictions | Backend business rules |

Cross-table consistency should be enforced through well-defined service-layer operations and database constraints where practical.

## 17. Privacy and sensitive information

User and provider data may contain personal and business information.

Apply these practices:

- Collect only necessary information.
- Restrict access to private profile fields.
- Do not expose customer phone numbers through public provider endpoints without a valid business requirement.
- Protect staff contact information.
- Avoid returning internal account identifiers unnecessarily.
- Use secure file storage for private profile images where appropriate.
- Record sensitive administrative actions.
- Define account deactivation and deletion policies.
- Avoid placing personal information in application logs.

Retention and deletion behavior should be reviewed against applicable legal and business requirements.

## 18. Indexing strategy

Potential indexes include:

```python
models.Index(
    fields=["status"],
    name="provider_status_idx",
)
```

```python
models.Index(
    fields=["provider", "is_active"],
    name="staff_provider_active_idx",
)
```

```python
models.Index(
    fields=["user", "is_active"],
    name="membership_user_active_idx",
)
```

Other candidate indexes may include:

- Provider slug.
- Provider category assignments.
- Provider location relationships.
- Staff-service assignments.
- User verification status, if frequently queried.

Unique fields and foreign keys may already have indexes created by Django or PostgreSQL.

Review generated migrations and actual query plans before adding duplicate indexes.

## 19. API-facing considerations

The database model should support distinct API representations for:

### Customer

- Public display name.
- Profile image.
- Customer-editable profile information.
- Private account settings through protected endpoints.

### Provider

- Business name.
- Description.
- Public contact information.
- Categories.
- Public locations.
- Services.
- Public availability information.

### Staff

- Display name.
- Profile image, if supported.
- Public service qualifications where appropriate.
- Availability information exposed according to provider settings.

Never serialize entire Django model instances without explicitly controlling which fields are exposed.

Use DRF serializers and permission checks to enforce field-level and object-level access.

## 20. Testing requirements

### User accounts

- Email uniqueness is enforced.
- Account verification state is handled correctly.
- Authentication uses the configured identity fields.
- Suspended accounts cannot perform restricted operations.
- Profile access is limited to authorized users.

### Provider businesses

- Provider creation uses valid ownership.
- Provider slugs are unique.
- Provider status transitions follow business rules.
- Suspended providers cannot perform restricted operations.
- Provider information is isolated between businesses.

### Memberships

- Users can belong to multiple providers if supported.
- Membership roles are scoped to a provider.
- Inactive memberships do not grant access.
- Ownership transfer follows the approved process.
- Removing membership does not unexpectedly delete a user.

### Staff

- Staff records belong to the correct provider.
- Linked accounts follow the intended relationship rules.
- Staff-service assignments belong to the same provider.
- Inactive staff cannot receive new bookings.
- Staff permissions are correctly scoped.

### Locations and categories

- Locations belong to the correct provider.
- Invalid coordinates are rejected.
- Duplicate category assignments are prevented.
- Public provider information does not expose private data.

## 21. Review checklist

### User model

- [ ] Custom Django user model is configured.
- [ ] Authentication identifiers are defined.
- [ ] Email and phone verification behavior is defined.
- [ ] Customer profile data is separated from authentication.
- [ ] Account lifecycle rules are documented.

### Provider model

- [ ] Provider is independent of its owner account.
- [ ] Multiple provider memberships are supported.
- [ ] Provider roles and permissions are defined.
- [ ] Provider status lifecycle is documented.
- [ ] Provider timezone is stored.

### Staff model

- [ ] Staff belongs to a provider.
- [ ] Staff account linking is defined.
- [ ] Staff-service assignments are supported if required.
- [ ] Staff access is scoped to the correct provider.
- [ ] Staff deactivation behavior is documented.

### Data integrity and privacy

- [ ] Unique constraints are defined.
- [ ] Cross-provider relationships are validated.
- [ ] Private fields are protected.
- [ ] Public serializers expose only approved fields.
- [ ] Data retention and account deletion policies are documented.
- [ ] Important administrative changes are auditable.

## 22. Related documentation

- [Database Architecture](database-architecture.md)
- [Database Design Principles](database-design-principles.md)
- [Database Schema](database-schema.md)
- [Relationships and Foreign Keys](relationships-and-foreign-keys.md)
- [Booking Data Model](booking-data-model.md)
- [Availability Data Model](availability-data-model.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Security Architecture](../security/security-architecture.md)
- [Data Protection and Privacy](../security/data-protection-and-privacy.md)

---

**Document status:** Technical standard and implementation guidance.

**Important:** The models and relationships in this document are proposed design guidance. Final implementation should be aligned with the actual account, provider onboarding, membership, staff management, and authorization workflows.