# Backend Audit Logging

## 1. Overview

This document defines the audit logging strategy for the Pellora backend (`pellora-back`).

Audit logging records important activities performed by users, providers, staff members, and administrators.

Its purpose is to:

- Track important business operations.
- Identify who performed an action.
- Record when an action occurred.
- Maintain accountability.
- Support security investigations.
- Track changes to important records.
- Help resolve booking disputes.
- Support operational monitoring.

Audit logs are different from ordinary application logs. They provide a structured history of important business and security events.

---

## 2. Technology Stack

| Area | Technology |
|---|---|
| Backend | Django |
| Database | PostgreSQL |
| ORM | Django ORM |
| Application Logging | Python logging |
| Audit Storage | PostgreSQL |
| Background Processing | Celery (when required) |
| Monitoring | Production monitoring platform |

For the initial release, PostgreSQL can store audit records. A separate audit infrastructure can be introduced if scale or compliance requirements justify it.

---

## 3. Audit Logging Architecture

```mermaid
flowchart TD
    A["User Action"] --> B["Django REST API"]
    B --> C["Authentication and Authorization"]
    C --> D["Business Service"]
    D --> E["Database Transaction"]
    E --> F["Business Data Updated"]
    E --> G["Audit Record Created"]
    F --> H["Transaction Committed"]
    G --> H
    H --> I["Audit History"]
    H --> J["Application Logs"]
```

Important business changes should generate audit records as part of the same database transaction whenever possible.

This ensures that the audit record and business change are committed or rolled back together.

---

## 4. Audit Events

Record important events across the application.

### Authentication Events

- User registration.
- Successful login.
- Failed login attempts.
- Logout.
- Password change.
- Password reset.
- Account activation.
- Account deactivation.
- Permission changes.

### Business Events

- Business created.
- Business profile updated.
- Business location updated.
- Staff member added.
- Staff member removed.
- Service created.
- Service price changed.
- Working hours updated.

### Booking Events

- Booking created.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.
- Booking marked as no-show.
- Booking assignment changed.
- Booking details modified.

### Administrative Events

- User account suspended.
- User account activated.
- Business status changed.
- Administrative permissions changed.
- Important records modified.

---

## 5. Audit Log Data Model

Recommended Django model:

```python
import uuid

from django.conf import settings
from django.db import models


class AuditLog(models.Model):

    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    actor = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="audit_logs",
    )

    business_id = models.UUIDField(
        null=True,
        blank=True,
        db_index=True,
    )

    action = models.CharField(max_length=100)

    resource_type = models.CharField(max_length=100)

    resource_id = models.CharField(max_length=100)

    old_values = models.JSONField(
        null=True,
        blank=True,
    )

    new_values = models.JSONField(
        null=True,
        blank=True,
    )

    metadata = models.JSONField(
        default=dict,
        blank=True,
    )

    ip_address = models.GenericIPAddressField(
        null=True,
        blank=True,
    )

    user_agent = models.TextField(
        blank=True,
    )

    created_at = models.DateTimeField(
        auto_now_add=True,
        db_index=True,
    )

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(
                fields=["resource_type", "resource_id"],
            ),
            models.Index(
                fields=["actor", "created_at"],
            ),
            models.Index(
                fields=["action", "created_at"],
            ),
        ]
```

This is a starting model. The final implementation should consider audit retention, business tenancy, data sensitivity, and query requirements.

For high-volume audit data, additional indexing and partitioning may be necessary.

---

## 6. Audit Event Structure

Each audit record should capture:

| Field | Description |
|---|---|
| ID | Unique audit record identifier |
| Actor | User who performed the action |
| Business ID | Related business, where applicable |
| Action | Event name |
| Resource Type | Type of affected resource |
| Resource ID | Identifier of affected resource |
| Old Values | Previous relevant values |
| New Values | Updated relevant values |
| Metadata | Additional event context |
| IP Address | Request IP, where appropriate |
| User Agent | Client information, where appropriate |
| Created At | Event timestamp |

Use consistent event names.

Examples:

```text
booking.created
booking.confirmed
booking.cancelled
booking.rescheduled

service.created
service.updated
service.price_changed

business.profile_updated
staff.member_added

account.login_failed
account.password_changed
admin.user_suspended
```

---

## 7. Creating Audit Records

Audit records should be created through a centralized service.

Recommended structure:

```text
common/
└── audit/
    ├── __init__.py
    ├── models.py
    ├── services.py
    ├── constants.py
    └── tests/
```

Example service:

```python
from apps.audit.models import AuditLog


def create_audit_log(
    *,
    actor=None,
    action,
    resource_type,
    resource_id,
    business_id=None,
    old_values=None,
    new_values=None,
    metadata=None,
):
    return AuditLog.objects.create(
        actor=actor,
        action=action,
        resource_type=resource_type,
        resource_id=str(resource_id),
        business_id=business_id,
        old_values=old_values,
        new_values=new_values,
        metadata=metadata or {},
    )
```

Adapt the import path to the final application structure.

Avoid creating audit records independently in every API view.

---

## 8. Transactional Audit Logging

For important business operations, write the audit record inside the same database transaction as the business change.

Example:

```python
from django.db import transaction

from common.audit.services import create_audit_log


@transaction.atomic
def update_booking_status(
    booking,
    new_status,
    actor,
):
    old_status = booking.status

    booking.status = new_status
    booking.save(update_fields=["status"])

    create_audit_log(
        actor=actor,
        action="booking.status_changed",
        resource_type="booking",
        resource_id=booking.id,
        business_id=booking.business_id,
        old_values={
            "status": old_status,
        },
        new_values={
            "status": new_status,
        },
    )

    return booking
```

If the audit record cannot be written, the transaction should fail for operations where an audit record is mandatory.

---

## 9. What Should Not Be Logged?

Never store sensitive information unnecessarily.

Do not record:

- Passwords.
- Password hashes.
- JWT access tokens.
- JWT refresh tokens.
- API keys.
- Payment card numbers.
- CVV values.
- Authentication secrets.
- Full identity documents.
- Unnecessary personal information.

Avoid storing complete request bodies.

Record only the fields required to understand the event.

For example, when a customer updates a profile, record that the email or phone number changed without unnecessarily duplicating sensitive personal data.

---

## 10. Booking Audit History

Booking history is particularly important for Pellora.

A booking should maintain a clear history of important status changes.

Recommended booking status history model:

```python
import uuid

from django.conf import settings
from django.db import models


class BookingStatusHistory(models.Model):

    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    booking = models.ForeignKey(
        "bookings.Booking",
        on_delete=models.PROTECT,
        related_name="status_history",
    )

    changed_by = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
    )

    previous_status = models.CharField(
        max_length=30,
        null=True,
        blank=True,
    )

    new_status = models.CharField(
        max_length=30,
    )

    reason = models.TextField(
        blank=True,
    )

    created_at = models.DateTimeField(
        auto_now_add=True,
    )

    class Meta:
        ordering = ["created_at"]
```

This model complements the general audit log.

The booking status history is optimized for displaying the booking lifecycle, while the general audit log records broader application activity.

---

## 11. Audit Log Access Control

Audit records must be protected from unauthorized access.

Recommended access:

| Role | Access |
|---|---|
| Customer | Own permitted booking history |
| Provider | Audit events for authorized business resources |
| Staff | Limited events related to assigned work |
| Admin | Authorized platform-level audit access |

Rules:

- Customers must not see internal administrative events.
- Providers must not access another business's audit records.
- Staff access must follow business permissions.
- Administrative access should be restricted and monitored.
- Audit records must not be editable through ordinary API endpoints.

Use explicit queryset filtering and object-level permissions.

---

## 12. Audit Log API

Recommended administrative endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/admin/audit-logs/` | List authorized audit records |
| GET | `/api/v1/admin/audit-logs/{id}/` | Retrieve an audit record |
| GET | `/api/v1/bookings/{id}/history/` | Retrieve permitted booking history |

Possible filters:

- Actor.
- Action.
- Resource type.
- Resource ID.
- Business.
- Date range.

Audit endpoints should be read-only.

Do not provide general-purpose audit log creation, update, or deletion endpoints to normal application users.

---

## 13. Application Logging vs Audit Logging

These systems serve different purposes.

| Feature | Application Logs | Audit Logs |
|---|---|---|
| Purpose | Troubleshooting | Accountability |
| Examples | Exceptions, timeouts | Booking cancellation |
| Audience | Engineering and operations | Authorized business and admin users |
| Storage | Log platform or files | Database or dedicated audit storage |
| Structure | Operational events | Business events |
| Retention | Operational policy | Audit retention policy |
| Modification | Managed by logging infrastructure | Restricted and preferably immutable |

Both systems should be implemented.

Do not use application logs as a replacement for business audit history.

---

## 14. Retention and Archiving

Define retention based on:

- Applicable privacy requirements.
- Business requirements.
- Legal obligations.
- Security requirements.
- Storage costs.

Recommended practices:

- Keep audit records for a documented retention period.
- Archive older records when necessary.
- Restrict access to archived data.
- Protect audit exports.
- Avoid deleting records without an approved retention process.

The retention period must be decided before production launch.

---

## 15. Audit Log Integrity

Audit records should be difficult to modify or delete without authorization.

Recommended controls:

- Restrict database write access.
- Do not expose update or delete operations through APIs.
- Record administrative access to audit data.
- Use database permissions appropriately.
- Back up audit records.
- Consider append-only storage or tamper-evident mechanisms for stronger requirements.

For stronger integrity guarantees, consider storing cryptographic hashes or exporting records to a separately controlled immutable storage system.

A hash chain alone does not guarantee integrity if an attacker can rewrite both records and hashes.

---

## 16. Testing Audit Logging

Test:

- Audit record creation.
- Correct actor identification.
- Correct business association.
- Old and new values.
- Booking status history.
- Transaction rollback.
- Permission restrictions.
- Sensitive field exclusion.
- Audit record immutability through application APIs.
- Retention and archival behavior.

Important scenario:

When a booking update fails and the database transaction rolls back, its corresponding audit record must also roll back.

---

## 17. Implementation Roadmap

### Phase 1: Initial Development

- Create audit logging application.
- Define audit log model.
- Implement centralized audit service.
- Record booking lifecycle events.
- Record important business changes.
- Add audit tests.

### Phase 2: Administrative Features

- Add audit log listing API.
- Add filtering and pagination.
- Implement role-based access.
- Add administrative event tracking.

### Phase 3: Advanced Audit Features

- Add archival.
- Define retention automation.
- Add tamper-evident storage if required.
- Integrate with security monitoring.
- Add audit reporting.

---

## 18. Audit Logging Checklist

- [ ] Audit model implemented.
- [ ] Centralized audit service implemented.
- [ ] Important business events identified.
- [ ] Booking status history implemented.
- [ ] Transactional audit logging implemented.
- [ ] Sensitive data excluded.
- [ ] Business-level access restrictions enforced.
- [ ] Administrative access restricted.
- [ ] Audit API is read-only.
- [ ] Retention policy defined.
- [ ] Audit tests implemented.
- [ ] Backup and recovery strategy documented.

---

## 19. Final Guidelines

- Record important business and security events.
- Use a centralized audit service.
- Associate events with actors and affected resources.
- Keep important audit writes transactional.
- Never log passwords, tokens, or payment secrets.
- Protect audit records from unauthorized modification.
- Separate audit logs from application logs.
- Maintain booking lifecycle history.
- Define retention and archival policies.
- Review audit access regularly.