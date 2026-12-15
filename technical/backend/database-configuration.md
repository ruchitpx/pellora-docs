# Database Configuration

## 1. Overview

Pellora uses **PostgreSQL** as its primary relational database.

Django ORM manages database access, models, relationships, and schema migrations.

The database stores information related to:

- Users and authentication.
- Businesses and providers.
- Staff and business locations.
- Services and pricing.
- Availability and schedules.
- Customer bookings.
- Notifications.
- Reviews.
- Future payment transactions.

The database must maintain data consistency, protect booking integrity, and support future platform growth.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| PostgreSQL | Primary relational database |
| Django ORM | Database access and object mapping |
| Django Migrations | Database schema management |
| psycopg | PostgreSQL database driver |
| PostgreSQL Extensions | Additional database functionality |
| pgAdmin | Optional database administration |
| Docker | Local database environment |

---

## 3. Database Naming

Recommended database details:

| Property | Value |
|---|---|
| Database name | `pellora` |
| Development database | `pellora` |
| Testing database | `test_pellora` |
| Production database | `pellora` |
| Database engine | PostgreSQL |
| Character encoding | UTF-8 |
| Default application timezone | UTC |

The application uses `Asia/Kolkata` as its initial business timezone default, but timestamps should be stored consistently in UTC.

---

## 4. Database Architecture

Pellora uses a relational database architecture.

```text
                    PostgreSQL
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
    Accounts          Businesses        Catalog
       |                 |                 |
       |                 |                 |
       +-----------------+-----------------+
                         |
                         v
                    Availability
                         |
                         v
                      Bookings
                         |
             +-----------+-----------+
             |                       |
             v                       v
        Notifications             Reviews
             |
             v
       External Services
```

The Django backend is the only application responsible for direct database access.

Angular and Flutter communicate with PostgreSQL through the backend REST API.

---

## 5. PostgreSQL Installation

Install PostgreSQL on the development machine or run it through Docker.

Verify installation:

```bash
psql --version
```

Connect to PostgreSQL:

```bash
psql -U postgres
```

Create the database:

```sql
CREATE DATABASE pellora;
```

Create a dedicated application user:

```sql
CREATE USER pellora_user
WITH PASSWORD 'your-secure-password';
```

Grant database access:

```sql
GRANT ALL PRIVILEGES
ON DATABASE pellora
TO pellora_user;
```

For PostgreSQL versions that use database-level schema privileges, also grant the required schema privileges after connecting to the database.

Example:

```sql
\c pellora

GRANT USAGE, CREATE
ON SCHEMA public
TO pellora_user;
```

Use a stronger password in real environments.

---

## 6. Environment Configuration

Add database variables to `.env`:

```env
DB_NAME=pellora
DB_USER=pellora_user
DB_PASSWORD=your-secure-password
DB_HOST=localhost
DB_PORT=5432
```

Add corresponding placeholders to `.env.example`.

Never commit actual credentials.

---

## 7. Django Database Configuration

Configure PostgreSQL in:

```text
config/settings/base.py
```

Example:

```python
from decouple import config

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": config("DB_NAME"),
        "USER": config("DB_USER"),
        "PASSWORD": config("DB_PASSWORD"),
        "HOST": config("DB_HOST", default="localhost"),
        "PORT": config("DB_PORT", default="5432"),
        "CONN_MAX_AGE": 60,
    }
}
```

For production, review connection pooling, connection limits, and database hosting configuration.

---

## 8. Database Applications and Entities

The database schema should follow the business domains.

### 8.1 Accounts

Application:

```text
apps/accounts/
```

Main entities:

| Entity | Purpose |
|---|---|
| User | Authentication and identity |
| UserProfile | Additional user information |

Potential fields:

**User**

- id
- email
- password
- first_name
- last_name
- phone_number
- is_active
- is_staff
- date_joined

Use a custom Django user model with email-based authentication if that is the selected account policy.

### 8.2 Businesses

Application:

```text
apps/businesses/
```

Main entities:

| Entity | Purpose |
|---|---|
| Business | Provider business profile |
| BusinessLocation | Physical business location |
| Staff | Employees or service providers |
| BusinessMember | User membership and business role |

Potential fields:

**Business**

- id
- owner
- name
- description
- business_type
- phone_number
- email
- timezone
- status
- created_at
- updated_at

**BusinessLocation**

- id
- business
- address
- city
- state
- postal_code
- country
- latitude
- longitude

### 8.3 Catalog

Application:

```text
apps/catalog/
```

Main entities:

| Entity | Purpose |
|---|---|
| ServiceCategory | Service classification |
| Service | Service offered by a provider |
| StaffService | Staff-to-service relationship |

Potential service fields:

- id
- business
- category
- name
- description
- duration_minutes
- price
- is_active
- created_at
- updated_at

Use decimal fields for monetary values.

### 8.4 Availability

Application:

```text
apps/availability/
```

Main entities:

| Entity | Purpose |
|---|---|
| WorkingHours | Regular business or staff schedule |
| StaffAvailability | Staff-specific availability |
| TimeOff | Leave and unavailable periods |
| ScheduleException | Special schedule changes |

Availability must support:

- Weekly working schedules.
- Break periods.
- Holidays.
- Staff leave.
- Special business hours.
- Existing bookings.

### 8.5 Bookings

Application:

```text
apps/bookings/
```

Main entities:

| Entity | Purpose |
|---|---|
| Booking | Customer booking |
| BookingStatusHistory | Booking status changes |

Potential booking fields:

- id
- customer
- business
- staff
- service
- booking_date
- start_time
- end_time
- location_type
- service_address
- price_snapshot
- status
- created_at
- updated_at

The booking should preserve the agreed service duration and price at the time of booking.

Use appropriate date and timezone-aware datetime fields when implementing the final booking model.

### 8.6 Notifications

Application:

```text
apps/notifications/
```

Main entities:

| Entity | Purpose |
|---|---|
| Notification | Notification records |
| NotificationTemplate | Reusable notification content |

### 8.7 Reviews

Application:

```text
apps/reviews/
```

Main entities:

| Entity | Purpose |
|---|---|
| Review | Customer feedback |

### 8.8 Payments

Application:

```text
apps/payments/
```

Future entities:

| Entity | Purpose |
|---|---|
| Payment | Payment records |
| Refund | Refund records |
| PaymentWebhookEvent | Payment provider event tracking |

---

## 9. Database Relationships

Recommended relationships:

```text
User
 |
 +---- Business
 |       |
 |       +---- BusinessLocation
 |       |
 |       +---- Staff
 |       |      |
 |       |      +---- StaffService
 |       |
 |       +---- Service
 |       |
 |       +---- Booking
 |
 +---- Customer Booking
 |
 +---- Review
```

Important relationship rules:

1. A user may own or manage a business.
2. A business may have multiple locations.
3. A business may have multiple staff members.
4. A business may offer multiple services.
5. A staff member may provide multiple services.
6. A customer may create multiple bookings.
7. A booking belongs to a customer and business.
8. A booking may be assigned to a staff member.
9. A review should reference an eligible completed booking.

Use foreign keys and appropriate deletion policies to preserve historical records.

---

## 10. Database Design Principles

### 10.1 Primary Keys

Use consistent primary key conventions.

UUID primary keys are recommended for major business entities when suitable.

Example:

```python
import uuid

from django.db import models


class Example(models.Model):
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )
```

Choose the primary key strategy before creating substantial migrations.

### 10.2 Foreign Keys

Use Django foreign keys to represent relationships.

Example:

```python
business = models.ForeignKey(
    "businesses.Business",
    on_delete=models.PROTECT,
    related_name="services",
)
```

Use `PROTECT`, `CASCADE`, or `SET_NULL` according to the business lifecycle.

### 10.3 Monetary Values

Use `DecimalField` for prices.

Example:

```python
price = models.DecimalField(
    max_digits=10,
    decimal_places=2,
)
```

Never use floating-point fields for monetary calculations.

Store the currency explicitly when multiple currencies are supported.

### 10.4 Timestamps

Use:

```python
created_at = models.DateTimeField(auto_now_add=True)

updated_at = models.DateTimeField(auto_now=True)
```

Use timezone-aware datetime values.

### 10.5 Historical Records

Avoid deleting important business records when historical information must be preserved.

For example:

- Completed bookings.
- Payment transactions.
- Booking status history.
- Refund records.

Use appropriate archival or status fields.

---

## 11. Booking Conflict Prevention

Booking integrity is a critical database requirement.

Two active bookings must not overlap for the same staff member.

Application-level availability checks alone are insufficient because simultaneous requests may pass validation before either request is committed.

Use PostgreSQL exclusion constraints for additional protection.

### Recommended Approach

1. Validate the requested time slot.
2. Start a database transaction.
3. Create the booking.
4. Let the database enforce the overlap constraint.
5. Commit the transaction.
6. Return a suitable conflict response if the constraint is violated.

### PostgreSQL Extension

The `btree_gist` extension supports combining equality and range comparisons in exclusion constraints.

Enable it through a Django migration:

```python
from django.contrib.postgres.operations import BtreeGistExtension
from django.db import migrations


class Migration(migrations.Migration):

    dependencies = []

    operations = [
        BtreeGistExtension(),
    ]
```

The actual migration must include the correct dependencies for the bookings application.

### Constraint Design

Use a timestamp range representing the booking interval.

Conceptually:

```sql
EXCLUDE USING gist (
    staff_id WITH =,
    booking_period WITH &&
)
WHERE (
    status IN ('requested', 'confirmed')
);
```

The implementation must account for nullable staff assignments, booking status transitions, and the final booking model design.

The exclusion constraint should apply only to booking states that reserve the staff member's time.

The exact constraint must be implemented and tested through Django migrations.

---

## 12. Database Indexing

Indexes improve query performance.

Recommended indexing areas:

| Table | Indexed Fields |
|---|---|
| User | email |
| Business | owner, status |
| BusinessLocation | business |
| Service | business, category, is_active |
| Staff | business, user |
| Booking | customer, business, staff |
| Booking | start and end datetime fields |
| Notification | user, created_at |
| Review | business, customer |

Example:

```python
class Meta:
    indexes = [
        models.Index(
            fields=["business", "is_active"],
        ),
    ]
```

Do not add indexes indiscriminately.

Evaluate query patterns and use PostgreSQL query plans to identify performance bottlenecks.

---

## 13. Database Migrations

Django migrations manage schema changes.

Create migrations:

```bash
python manage.py makemigrations
```

Apply migrations:

```bash
python manage.py migrate
```

View migration status:

```bash
python manage.py showmigrations
```

Generate SQL for a migration:

```bash
python manage.py sqlmigrate bookings 0001
```

### Migration Guidelines

- Commit migration files to Git.
- Never edit migrations already applied in shared environments without a deliberate migration plan.
- Review generated SQL for important schema changes.
- Test migrations before production deployment.
- Back up production data before risky migrations.
- Keep migrations small and understandable.

---

## 14. Database Transactions

Use database transactions for operations that must succeed or fail together.

Example:

```python
from django.db import transaction


@transaction.atomic
def create_booking():
    # Validate booking data.
    # Create booking.
    # Create booking status history.
    # Perform other required database operations.
    pass
```

Use transactions for:

- Booking creation.
- Booking cancellation.
- Payment state updates.
- Booking status transitions.
- Other operations involving multiple related records.

Do not keep database transactions open while waiting for slow external API calls.

Schedule notifications after successful database commits using `transaction.on_commit()` or a background task system.

---

## 15. Database Backup and Recovery

Production database backups are essential.

Recommended practices:

- Automated daily backups.
- More frequent backups according to recovery requirements.
- Secure backup storage.
- Backup encryption.
- Regular restoration testing.
- Documented recovery procedures.
- Defined recovery point objective (RPO).
- Defined recovery time objective (RTO).

Example PostgreSQL backup:

```bash
pg_dump -U pellora_user -h localhost -d pellora > pellora_backup.sql
```

Restore example:

```bash
psql -U pellora_user -h localhost -d pellora < pellora_backup.sql
```

Production backup and restore procedures should be tested in a separate environment.

---

## 16. Database Security

Follow these security practices:

1. Use dedicated database users.
2. Apply least-privilege permissions.
3. Do not expose PostgreSQL publicly without a secure access design.
4. Use strong credentials.
5. Use encrypted database connections where required.
6. Keep credentials in environment variables or a secrets manager.
7. Restrict database network access.
8. Back up sensitive data securely.
9. Avoid logging personal or payment information unnecessarily.
10. Apply database migrations through controlled deployment processes.

---

## 17. Local Development with Docker

A PostgreSQL service can be started through Docker Compose.

Example:

```yaml
services:
  db:
    image: postgres:16
    container_name: pellora-db
    restart: unless-stopped

    environment:
      POSTGRES_DB: pellora
      POSTGRES_USER: pellora_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}

    ports:
      - "5432:5432"

    volumes:
      - pellora_postgres_data:/var/lib/postgresql/data

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U pellora_user -d pellora
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  pellora_postgres_data:
```

Store `DB_PASSWORD` in a local environment file.

Do not commit real database passwords.

Start the database:

```bash
docker compose up -d db
```

Stop the database:

```bash
docker compose down
```

Stopping the service does not remove the named database volume.

Avoid using `docker compose down -v` unless intentionally deleting local database data.

---

## 18. Database Testing

Use a separate test database.

Test important scenarios:

- User creation.
- Business creation.
- Service creation.
- Staff assignment.
- Availability calculation.
- Booking creation.
- Overlapping booking prevention.
- Booking cancellation.
- Booking status changes.
- Foreign key constraints.
- Database transactions.

Run tests:

```bash
pytest
```

Use PostgreSQL for tests involving PostgreSQL-specific constraints and features.

SQLite is not a substitute for testing PostgreSQL exclusion constraints.

---

## 19. Database Performance

Monitor database performance as the platform grows.

Important areas:

- Slow queries.
- Missing indexes.
- Connection usage.
- Table growth.
- Lock contention.
- Query execution plans.
- Database storage.
- Backup duration.

Use:

```sql
EXPLAIN ANALYZE
SELECT *
FROM bookings_booking;
```

Review query performance before introducing complex caching or database scaling strategies.

---

## 20. Database Configuration Checklist

- [ ] Install PostgreSQL.
- [ ] Create the Pellora database.
- [ ] Create a dedicated database user.
- [ ] Configure database environment variables.
- [ ] Configure Django PostgreSQL connection.
- [ ] Define the custom user model.
- [ ] Design business entities.
- [ ] Define foreign key relationships.
- [ ] Configure timestamps and timezone handling.
- [ ] Define monetary fields.
- [ ] Configure indexes.
- [ ] Plan booking conflict constraints.
- [ ] Configure database migrations.
- [ ] Implement transactional booking operations.
- [ ] Configure backup procedures.
- [ ] Test database restoration.
- [ ] Verify database security.

---

## 21. Final Guidelines

- PostgreSQL is the primary database for Pellora.
- Django ORM is the standard database access layer.
- Use migrations to manage schema changes.
- Use UUIDs where appropriate for business entities.
- Use decimal values for monetary fields.
- Store timestamps consistently in UTC.
- Protect booking integrity using database constraints.
- Use transactions for critical business operations.
- Preserve important historical records.
- Monitor database performance and growth.
- Test PostgreSQL-specific functionality against PostgreSQL itself.