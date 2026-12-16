# Admin Endpoints

## 1. Purpose

This document describes the REST API endpoints used by authorized Pellora administrators.

The administrative API supports platform-level management and operational oversight.

Administrators may need to:

- View platform users.
- Manage customer accounts.
- Review provider registrations.
- Approve or suspend providers.
- Manage service categories.
- Review bookings.
- Investigate reported issues.
- Monitor notification and integration activity.
- Access administrative statistics.
- Manage platform configuration where permitted.
- Review audit history.

Administrative operations must be protected by strict authentication and authorization.

The existence of an administrative interface does not grant every staff member or provider access to platform-wide operations.

## 2. Administrative architecture

```mermaid id="x8cz7p"
flowchart TD
    A["Angular Admin Interface"] --> B["Admin API"]
    B --> C["JWT Authentication"]
    C --> D["Administrator Permissions"]
    D --> E["Admin Views / ViewSets"]
    E --> F["Serializers"]
    F --> G["Administrative Services"]
    G --> H["Users"]
    G --> I["Providers"]
    G --> J["Services"]
    G --> K["Bookings"]
    G --> L["Categories"]
    G --> M["Audit Records"]
    H --> N["PostgreSQL"]
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N
```

Administrative operations should use the same backend business services as customer and provider operations wherever possible.

The admin API must not bypass booking validation, database integrity, or security controls.

## 3. Administrative roles

Pellora may introduce multiple administrative roles.

Possible roles include:

| Role | Description |
|---|---|
| Platform administrator | Manages platform-wide operations |
| Operations administrator | Handles provider and booking operations |
| Support administrator | Handles customer support activities |
| Content administrator | Manages service categories and platform content |
| Read-only administrator | Views approved operational information |

These roles are proposed examples.

The actual permission model should be based on implemented operational responsibilities.

### 3.1 Least privilege

Administrative access must follow least-privilege principles.

For example:

- Support administrators should not automatically manage platform configuration.
- Content administrators should not automatically modify customer accounts.
- Read-only administrators should not perform write operations.
- Provider staff should not receive platform administrator permissions.
- Administrative privileges should be granted explicitly.

## 4. Base URL

Local development:

```text
http://localhost:8000/api/v1/
```

Illustrative production structure:

```text
https://api.example.com/api/v1/
```

## 5. Endpoint overview

The following endpoint paths are proposed API contracts.

| Method | Endpoint | Purpose | Permission |
|---|---|---|---|
| GET | `/admin/dashboard/` | Administrative dashboard | Dashboard access |
| GET | `/admin/users/` | List users | User read |
| GET | `/admin/users/{id}/` | Retrieve user | User read |
| PATCH | `/admin/users/{id}/` | Update permitted user fields | User manage |
| POST | `/admin/users/{id}/suspend/` | Suspend user | User manage |
| POST | `/admin/users/{id}/activate/` | Activate user | User manage |
| GET | `/admin/providers/` | List providers | Provider read |
| GET | `/admin/providers/{id}/` | Retrieve provider | Provider read |
| POST | `/admin/providers/{id}/approve/` | Approve provider | Provider manage |
| POST | `/admin/providers/{id}/reject/` | Reject provider | Provider manage |
| POST | `/admin/providers/{id}/suspend/` | Suspend provider | Provider manage |
| GET | `/admin/bookings/` | List platform bookings | Booking read |
| GET | `/admin/bookings/{id}/` | Retrieve booking | Booking read |
| GET | `/admin/categories/` | List service categories | Category read |
| POST | `/admin/categories/` | Create category | Category manage |
| PATCH | `/admin/categories/{id}/` | Update category | Category manage |
| DELETE | `/admin/categories/{id}/` | Deactivate or delete category | Category manage |
| GET | `/admin/audit-logs/` | View audit records | Audit read |
| GET | `/admin/reports/` | Retrieve operational reports | Reports access |

The final endpoint design should reflect the implemented administrative roles and permission structure.

## 6. Administrative dashboard

### Endpoint

```http
GET /api/v1/admin/dashboard/
```

### Purpose

Returns aggregated information for the administrative dashboard.

### Example response

```json
{
  "success": true,
  "data": {
    "users": {
      "total": 1200,
      "customers": 950,
      "providers": 250
    },
    "providers": {
      "pending_approval": 12,
      "approved": 220,
      "suspended": 3
    },
    "bookings": {
      "total": 5400,
      "requested": 25,
      "confirmed": 120,
      "completed": 4800,
      "cancelled": 400,
      "no_show": 55
    }
  }
}
```

Values are illustrative.

### Requirements

- Require dashboard permissions.
- Return aggregated information.
- Avoid unnecessary personal data.
- Use efficient database aggregation.
- Support appropriate date ranges where required.
- Avoid exposing information beyond the administrator's role.

Dashboard statistics should be derived from authoritative database records.

## 7. List users

### Endpoint

```http
GET /api/v1/admin/users/
```

### Purpose

Returns users accessible to the requesting administrator.

### Example request

```http
GET /api/v1/admin/users/?role=customer&status=active&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 301,
      "display_name": "Customer",
      "email": "customer@example.com",
      "role": "customer",
      "status": "active",
      "created_at": "2026-12-01T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `role` | Filter by user role |
| `status` | Filter by account status |
| `search` | Search approved user fields |
| `date_from` | Account creation start date |
| `date_to` | Account creation end date |
| `page` | Page number |
| `page_size` | Results per page |

### Requirements

- Require user read permission.
- Apply field-level visibility.
- Avoid exposing password hashes or authentication tokens.
- Validate filters.
- Apply pagination.
- Avoid returning unnecessary personal information.

## 8. Retrieve user details

### Endpoint

```http
GET /api/v1/admin/users/{id}/
```

### Purpose

Returns administrative details for a specific user.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 301,
    "display_name": "Customer",
    "email": "customer@example.com",
    "role": "customer",
    "status": "active",
    "created_at": "2026-12-01T10:00:00Z",
    "updated_at": "2026-12-10T08:00:00Z"
  }
}
```

### Requirements

- Require user read permission.
- Apply sensitive-field restrictions.
- Do not expose password hashes, refresh tokens, or secrets.
- Record sensitive administrative access where appropriate.

## 9. Update user

### Endpoint

```http
PATCH /api/v1/admin/users/{id}/
```

### Purpose

Updates permitted administrative user fields.

### Example request

```json
{
  "display_name": "Updated Display Name"
}
```

### Example response

```json
{
  "success": true,
  "message": "User updated successfully.",
  "data": {
    "id": 301,
    "display_name": "Updated Display Name"
  }
}
```

### Requirements

- Require explicit user management permission.
- Validate editable fields.
- Prevent arbitrary role escalation.
- Protect account ownership and identity information.
- Record administrative changes.
- Avoid silently modifying related business records.

Changes to authentication credentials and role assignments should use dedicated workflows with appropriate verification.

## 10. Suspend user

### Endpoint

```http
POST /api/v1/admin/users/{id}/suspend/
```

### Purpose

Suspends a user account.

### Example request

```json
{
  "reason": "Account suspended following policy review."
}
```

### Example response

```json
{
  "success": true,
  "message": "User suspended successfully.",
  "data": {
    "id": 301,
    "status": "suspended"
  }
}
```

### Requirements

- Require user management permission.
- Validate the target account.
- Prevent unauthorized self-suspension or privileged-account suspension where prohibited.
- Record the reason and administrator.
- Apply the account access policy.
- Preserve historical records.
- Notify affected users where appropriate.

Suspending an account must not automatically delete bookings or financial records.

## 11. Activate user

### Endpoint

```http
POST /api/v1/admin/users/{id}/activate/
```

### Purpose

Reactivates an eligible suspended account.

### Example response

```json
{
  "success": true,
  "message": "User activated successfully.",
  "data": {
    "id": 301,
    "status": "active"
  }
}
```

### Requirements

- Require user management permission.
- Validate current account status.
- Apply account reactivation rules.
- Record the administrator and timestamp.
- Preserve previous suspension history.

Reactivation should not bypass identity verification or other required onboarding checks.

## 12. List providers

### Endpoint

```http
GET /api/v1/admin/providers/
```

### Purpose

Returns providers accessible to the requesting administrator.

### Example request

```http
GET /api/v1/admin/providers/?status=pending_approval&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 201,
      "business_name": "Glow Beauty Studio",
      "owner_id": 301,
      "status": "pending_approval",
      "created_at": "2026-12-10T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `status` | Provider approval or account status |
| `search` | Search provider business information |
| `date_from` | Registration start date |
| `date_to` | Registration end date |
| `page` | Page number |
| `page_size` | Results per page |

### Requirements

- Require provider read permission.
- Apply administrator role restrictions.
- Avoid exposing unnecessary owner information.
- Support efficient filtering and pagination.

## 13. Retrieve provider details

### Endpoint

```http
GET /api/v1/admin/providers/{id}/
```

### Purpose

Returns administrative details for a provider.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 201,
    "business_name": "Glow Beauty Studio",
    "owner_id": 301,
    "status": "pending_approval",
    "created_at": "2026-12-10T10:00:00Z",
    "updated_at": "2026-12-12T09:00:00Z"
  }
}
```

### Requirements

- Require provider read permission.
- Return only permitted provider information.
- Protect verification documents and sensitive details.
- Record sensitive administrative access where appropriate.

## 14. Approve provider

### Endpoint

```http
POST /api/v1/admin/providers/{id}/approve/
```

### Purpose

Approves a provider registration after required review.

### Example response

```json
{
  "success": true,
  "message": "Provider approved successfully.",
  "data": {
    "id": 201,
    "status": "approved"
  }
}
```

### Requirements

- Require provider management permission.
- Validate the current provider status.
- Verify required onboarding information.
- Verify required documents where applicable.
- Record the approving administrator.
- Record approval timestamp.
- Trigger relevant notification processing.
- Make approval transitions auditable.

Provider approval should not automatically guarantee that every service or staff profile is ready for public booking.

## 15. Reject provider

### Endpoint

```http
POST /api/v1/admin/providers/{id}/reject/
```

### Purpose

Rejects a provider registration.

### Example request

```json
{
  "reason": "Required business information is incomplete."
}
```

### Example response

```json
{
  "success": true,
  "message": "Provider registration rejected.",
  "data": {
    "id": 201,
    "status": "rejected"
  }
}
```

### Requirements

- Require provider management permission.
- Validate the current provider status.
- Record the rejection reason.
- Record the administrator and timestamp.
- Preserve the registration history.
- Notify the provider where appropriate.
- Support resubmission if the business workflow permits it.

## 16. Suspend provider

### Endpoint

```http
POST /api/v1/admin/providers/{id}/suspend/
```

### Purpose

Suspends a provider from applicable platform operations.

### Example request

```json
{
  "reason": "Provider account requires further review."
}
```

### Example response

```json
{
  "success": true,
  "message": "Provider suspended successfully.",
  "data": {
    "id": 201,
    "status": "suspended"
  }
}
```

### Requirements

- Require provider management permission.
- Validate provider status.
- Record reason and administrator.
- Prevent new bookings where required.
- Apply an explicit policy to existing bookings.
- Preserve historical bookings.
- Trigger relevant notifications.
- Record the operation in the audit history.

Suspending a provider must not silently cancel existing appointments.

Existing bookings may require manual review or a defined customer communication workflow.

## 17. List platform bookings

### Endpoint

```http
GET /api/v1/admin/bookings/
```

### Purpose

Returns platform bookings accessible to the requesting administrator.

### Example request

```http
GET /api/v1/admin/bookings/?status=confirmed&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 9001,
      "customer_id": 301,
      "provider_id": 201,
      "service_id": 501,
      "status": "confirmed",
      "start_time": "2026-12-17T03:30:00Z",
      "end_time": "2026-12-17T04:30:00Z",
      "timezone": "Asia/Kolkata"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `status` | Booking status |
| `provider` | Provider identifier |
| `customer` | Customer identifier |
| `service` | Service identifier |
| `date_from` | Starting date |
| `date_to` | Ending date |
| `page` | Page number |
| `page_size` | Results per page |

### Requirements

- Require booking read permission.
- Apply administrator scope.
- Support pagination.
- Use efficient database queries.
- Respect sensitive-field restrictions.
- Interpret local date filters using the appropriate business timezone.

## 18. Retrieve booking details

### Endpoint

```http
GET /api/v1/admin/bookings/{id}/
```

### Purpose

Returns administrative information about a booking.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 9001,
    "status": "confirmed",
    "customer_id": 301,
    "provider_id": 201,
    "service_id": 501,
    "staff_id": 401,
    "start_time": "2026-12-17T03:30:00Z",
    "end_time": "2026-12-17T04:30:00Z",
    "timezone": "Asia/Kolkata",
    "location_type": "at_provider",
    "price": "1200.00",
    "currency": "INR"
  }
}
```

### Requirements

- Require booking read permission.
- Return only authorized administrative fields.
- Preserve booking history.
- Avoid exposing unnecessary customer personal information.
- Do not expose internal security or payment credentials.

Administrative booking access must not automatically allow arbitrary booking modification.

## 19. Service category management

Service categories organize services for discovery and navigation.

### List categories

```http
GET /api/v1/admin/categories/
```

### Create category

```http
POST /api/v1/admin/categories/
```

Example request:

```json
{
  "name": "Hair Styling",
  "slug": "hair-styling",
  "description": "Hair styling and grooming services.",
  "is_active": true
}
```

### Update category

```http
PATCH /api/v1/admin/categories/{id}/
```

### Delete or deactivate category

```http
DELETE /api/v1/admin/categories/{id}/
```

### Requirements

- Require category management permission.
- Validate category names and slugs.
- Prevent duplicate slugs.
- Preserve historical service associations.
- Avoid deleting categories that are still referenced without an explicit migration or reassignment strategy.
- Prefer deactivation when historical references must remain valid.

## 20. Administrative audit logs

### Endpoint

```http
GET /api/v1/admin/audit-logs/
```

### Purpose

Allows authorized administrators to inspect important administrative and business operations.

### Example request

```http
GET /api/v1/admin/audit-logs/?action=provider_approved&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 8001,
      "actor_id": 101,
      "action": "provider_approved",
      "resource_type": "provider",
      "resource_id": 201,
      "created_at": "2026-12-17T03:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

### Requirements

- Require audit read permission.
- Prevent unauthorized access to audit records.
- Do not expose secrets, tokens, or unnecessary personal information.
- Support controlled filtering.
- Preserve audit integrity.
- Record sensitive administrative operations.

Ordinary administrators must not be allowed to rewrite or delete audit history.

## 21. Administrative reports

### Endpoint

```http
GET /api/v1/admin/reports/
```

### Purpose

Provides aggregated operational reporting.

Possible reports include:

- User registration trends.
- Provider registration trends.
- Provider approval statistics.
- Booking volume.
- Booking status distribution.
- Cancellation trends.
- No-show trends.
- Service popularity.
- Notification delivery statistics.

### Example request

```http
GET /api/v1/admin/reports/?type=booking_summary&date_from=2026-12-01&date_to=2026-12-31
```

### Example response

```json
{
  "success": true,
  "data": {
    "type": "booking_summary",
    "period": {
      "date_from": "2026-12-01",
      "date_to": "2026-12-31"
    },
    "summary": {
      "total": 500,
      "requested": 20,
      "confirmed": 80,
      "completed": 350,
      "cancelled": 40,
      "no_show": 10
    }
  }
}
```

### Requirements

- Require reports permission.
- Validate date ranges and report types.
- Return aggregated information.
- Avoid unnecessary personal data.
- Use efficient database queries.
- Apply appropriate access restrictions.

Report definitions must use consistent booking and financial business rules.

## 22. Administrative security requirements

Administrative endpoints require stronger protection than ordinary customer-facing operations.

Requirements include:

- JWT authentication.
- Explicit administrative permissions.
- Object-level authorization.
- Role separation.
- Least privilege.
- Input validation.
- Rate limiting.
- HTTPS.
- Audit logging.
- Sensitive-field restrictions.
- Secure administrative session handling.
- Monitoring of privileged operations.

Additional recommendations:

- Consider multi-factor authentication for privileged accounts.
- Require stronger verification for high-impact operations.
- Prevent privilege escalation through editable user fields.
- Review administrative permissions periodically.
- Restrict administrative access where operationally appropriate.
- Consider approval workflows for particularly sensitive actions.

Administrative access must never be granted solely because a user knows an endpoint URL.

## 23. Administrative error handling

Example response:

```json
{
  "success": false,
  "error": {
    "code": "admin_permission_denied",
    "message": "You do not have permission to perform this operation."
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `admin_permission_denied` | Administrator lacks required permission |
| `user_not_found` | User does not exist or is inaccessible |
| `provider_not_found` | Provider does not exist or is inaccessible |
| `booking_not_found` | Booking does not exist or is inaccessible |
| `invalid_status_transition` | Requested administrative transition is invalid |
| `category_not_found` | Category does not exist |
| `category_in_use` | Category cannot be removed while referenced |
| `invalid_report_type` | Unsupported report type |
| `validation_error` | Submitted data is invalid |

Error responses should not disclose internal implementation details or sensitive records.

## 24. Testing checklist

### Authentication and permissions

- [ ] Unauthenticated users cannot access admin endpoints.
- [ ] Customers cannot access admin endpoints.
- [ ] Providers cannot access admin endpoints.
- [ ] Administrative roles receive only their permitted operations.
- [ ] Read-only administrators cannot perform write operations.
- [ ] Privilege escalation attempts are rejected.

### User management

- [ ] Administrators can list permitted users.
- [ ] Sensitive fields are excluded.
- [ ] Valid user updates succeed.
- [ ] Invalid updates are rejected.
- [ ] Suspension and activation follow account policies.
- [ ] All important changes are audited.

### Provider management

- [ ] Providers can be listed and filtered.
- [ ] Provider details respect field permissions.
- [ ] Approval requires the correct permission.
- [ ] Rejection reasons are recorded.
- [ ] Suspension follows booking policies.
- [ ] Historical provider information is preserved.

### Booking management

- [ ] Administrators can view permitted bookings.
- [ ] Booking filters work correctly.
- [ ] Booking history remains consistent.
- [ ] Administrative access is audited.
- [ ] Invalid status transitions are rejected.

### Categories and reports

- [ ] Category creation validates input.
- [ ] Duplicate slugs are rejected.
- [ ] Referenced categories are protected.
- [ ] Reports use correct aggregation rules.
- [ ] Sensitive information is excluded from reports.

### Audit and security

- [ ] Audit logs cannot be modified by ordinary administrators.
- [ ] Privileged actions are recorded.
- [ ] Sensitive data is not logged.
- [ ] Rate limits are applied.
- [ ] Administrative errors do not leak private information.

## 25. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Security](api-security.md)
- [Authentication and Authorization](../security/authentication-and-authorization.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [User Endpoints](user-endpoints.md)
- [Provider Endpoints](provider-endpoints.md)
- [Service Endpoints](service-endpoints.md)
- [Booking Endpoints](booking-endpoints.md)
- [Notification Endpoints](notification-endpoints.md)
- [Database Schema](../database/database-schema.md)
- [Audit Logging](../backend/audit-logging.md)
- [Security Checklist](../security/security-checklist.md)

---

**Document status:** Administrative API specification.

**Important:** Endpoint paths, administrative roles, permission names, provider approval workflow, reporting definitions, and account status transitions are proposed contracts. Finalize them against Pellora's implemented role model and operational policies.