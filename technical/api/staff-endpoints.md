# Staff Endpoints

## 1. Purpose

This document describes the REST API endpoints for managing staff members associated with Pellora providers.

Providers may have multiple staff members who perform services and handle customer bookings.

Staff management allows authorized providers to:

- Add staff members.
- Retrieve staff information.
- Update staff profiles.
- Assign staff members to services.
- Manage staff availability-related information.
- Activate or deactivate staff members.
- Control staff access to provider operations.

The backend is responsible for staff ownership, authorization, validation, assignments, and persistence.

## 2. Staff management architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Staff API"]
    B --> C["JWT Authentication"]
    C --> D["Provider Ownership Check"]
    D --> E["Staff Permissions"]
    E --> F["Staff Business Logic"]
    F --> G["Django ORM"]
    G --> H["PostgreSQL"]
```

Staff operations must be scoped to the appropriate provider.

A provider must not be able to manage staff members belonging to another provider.

## 3. Staff resource model

A staff member represents an individual who performs services for a provider.

A staff member may have relationships with:

- A provider.
- A user account, if staff login is supported.
- Assigned services.
- Availability schedules.
- Bookings.
- Notifications.
- Operational permissions.

Illustrative relationship:

```mermaid
erDiagram
    PROVIDER ||--o{ STAFF : manages
    USER o|--o| STAFF : represents
    STAFF }o--o{ SERVICE : performs
    STAFF ||--o{ BOOKING : handles
    STAFF ||--o{ AVAILABILITY : has
```

The actual database relationships depend on the implemented staff model.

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

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| POST | `/providers/me/staff/` | Create staff member | Provider authorization |
| GET | `/providers/me/staff/` | List provider staff | Provider authorization |
| GET | `/providers/me/staff/{id}/` | Retrieve staff member | Provider authorization |
| PATCH | `/providers/me/staff/{id}/` | Update staff member | Provider authorization |
| DELETE | `/providers/me/staff/{id}/` | Remove staff member | Provider authorization |
| POST | `/providers/me/staff/{id}/activate/` | Activate staff member | Provider authorization |
| POST | `/providers/me/staff/{id}/deactivate/` | Deactivate staff member | Provider authorization |
| GET | `/providers/me/staff/{id}/services/` | Retrieve assigned services | Provider authorization |
| PUT | `/providers/me/staff/{id}/services/` | Replace service assignments | Provider authorization |

All protected endpoints require authentication and the appropriate provider-level permission.

## 6. Create staff member

### Endpoint

```http
POST /api/v1/providers/me/staff/
```

### Purpose

Creates a staff profile associated with the authenticated provider.

### Example request

```json
{
  "full_name": "Priya Patel",
  "email": "priya@example.com",
  "phone_number": "+919876543210",
  "designation": "Senior Beautician",
  "bio": "Experienced beauty professional."
}
```

### Example response

```json
{
  "success": true,
  "message": "Staff member created successfully.",
  "data": {
    "id": 401,
    "full_name": "Priya Patel",
    "email": "priya@example.com",
    "phone_number": "+919876543210",
    "designation": "Senior Beautician",
    "status": "active"
  }
}
```

### Requirements

- Require authentication.
- Verify provider ownership.
- Associate staff with the authenticated provider.
- Validate contact information.
- Prevent unauthorized provider assignment.
- Apply staff account creation rules.
- Initialize the staff status according to provider policy.

If staff login is supported, linking a staff profile to a user account must follow a separate secure account-association workflow.

## 7. List provider staff

### Endpoint

```http
GET /api/v1/providers/me/staff/
```

### Purpose

Returns staff members associated with the authenticated provider.

### Example request

```http
GET /api/v1/providers/me/staff/?status=active&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 401,
      "full_name": "Priya Patel",
      "designation": "Senior Beautician",
      "status": "active"
    },
    {
      "id": 402,
      "full_name": "Neha Shah",
      "designation": "Hair Stylist",
      "status": "active"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 2,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `search` | Search staff name |
| `status` | Filter by staff status |
| `service` | Filter by assigned service |
| `page` | Page number |
| `page_size` | Number of results |

### Requirements

- Return staff belonging to the authenticated provider.
- Apply pagination.
- Validate filters.
- Avoid exposing private staff information unnecessarily.
- Use approved sorting fields.

## 8. Retrieve staff member

### Endpoint

```http
GET /api/v1/providers/me/staff/{id}/
```

### Purpose

Retrieves a specific staff profile belonging to the authenticated provider.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 401,
    "full_name": "Priya Patel",
    "email": "priya@example.com",
    "phone_number": "+919876543210",
    "designation": "Senior Beautician",
    "bio": "Experienced beauty professional.",
    "status": "active",
    "assigned_services": [
      {
        "id": 501,
        "name": "Hair Styling"
      }
    ]
  }
}
```

### Requirements

- Require authentication.
- Verify provider ownership.
- Return only permitted fields.
- Reject access to staff belonging to other providers.
- Avoid exposing internal account or security information.

## 9. Update staff member

### Endpoint

```http
PATCH /api/v1/providers/me/staff/{id}/
```

### Purpose

Updates editable staff profile information.

### Example request

```json
{
  "full_name": "Priya R. Patel",
  "designation": "Lead Beautician",
  "bio": "Specializes in professional beauty treatments."
}
```

### Example response

```json
{
  "success": true,
  "message": "Staff profile updated successfully.",
  "data": {
    "id": 401,
    "full_name": "Priya R. Patel",
    "designation": "Lead Beautician",
    "status": "active"
  }
}
```

### Validation requirements

- Validate staff name.
- Validate email and phone number when editable.
- Validate designation length.
- Validate bio length.
- Reject unsupported fields.
- Protect provider ownership.
- Apply verification requirements to contact changes where necessary.

The provider must not be able to change protected staff account permissions through a general profile update.

## 10. Delete staff member

### Endpoint

```http
DELETE /api/v1/providers/me/staff/{id}/
```

### Purpose

Removes a staff member from active provider operations.

A soft-deletion or deactivation approach is generally preferable when historical bookings reference the staff member.

### Example response

```json
{
  "success": true,
  "message": "Staff member removed successfully."
}
```

### Requirements

- Verify provider ownership.
- Check existing and upcoming bookings.
- Prevent accidental loss of booking history.
- Define reassignment or cancellation behavior for future bookings.
- Preserve required historical references.
- Record the removal event.

A staff member with historical bookings should not be permanently deleted if doing so would compromise business records.

## 11. Activate staff member

### Endpoint

```http
POST /api/v1/providers/me/staff/{id}/activate/
```

### Purpose

Activates a staff member for provider operations.

### Example response

```json
{
  "success": true,
  "message": "Staff member activated successfully.",
  "data": {
    "id": 401,
    "status": "active"
  }
}
```

### Requirements

- Verify provider ownership.
- Validate the current staff status.
- Ensure required account information exists.
- Apply staff eligibility rules.
- Record the status transition.

Activation must not automatically create availability or assign services unless explicitly defined by business rules.

## 12. Deactivate staff member

### Endpoint

```http
POST /api/v1/providers/me/staff/{id}/deactivate/
```

### Purpose

Temporarily prevents a staff member from receiving new assignments or bookings.

### Example request

```json
{
  "reason": "Temporarily unavailable."
}
```

### Example response

```json
{
  "success": true,
  "message": "Staff member deactivated successfully."
}
```

### Requirements

- Verify provider ownership.
- Prevent new bookings for the staff member.
- Preserve existing bookings.
- Define handling for upcoming appointments.
- Update relevant availability.
- Record the status transition.
- Trigger necessary notifications where appropriate.

Deactivation must not silently cancel existing bookings.

## 13. Staff service assignments

### Purpose

Providers may assign one or more services to individual staff members.

Assignments determine which staff members are eligible to perform particular services.

### Retrieve assigned services

```http
GET /api/v1/providers/me/staff/{id}/services/
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": 501,
      "name": "Hair Styling",
      "is_active": true
    },
    {
      "id": 502,
      "name": "Hair Coloring",
      "is_active": true
    }
  ]
}
```

### Replace service assignments

```http
PUT /api/v1/providers/me/staff/{id}/services/
```

Example request:

```json
{
  "service_ids": [501, 502]
}
```

Example response:

```json
{
  "success": true,
  "message": "Staff service assignments updated successfully.",
  "data": {
    "staff_id": 401,
    "service_ids": [501, 502]
  }
}
```

### Requirements

- Verify staff ownership.
- Verify that services belong to the same provider.
- Reject inactive or unavailable services where appropriate.
- Prevent duplicate assignments.
- Validate all submitted service IDs.
- Preserve existing bookings when assignments change.

The backend must determine whether a staff member is eligible to perform a requested service.

## 14. Staff availability relationship

Staff availability is managed through the availability API.

Staff endpoints may expose summary information, but availability rules should remain centralized in the availability domain.

Important rules:

- Staff must belong to the relevant provider.
- Staff must be active and eligible.
- Availability must respect assigned services.
- Existing bookings must block overlapping time slots.
- Provider operating hours and staff schedules must be considered.
- All time comparisons must use consistent timezone-aware logic.

Pellora stores timestamps in UTC and displays scheduling information in the relevant business timezone, defaulting to Asia/Kolkata.

Refer to `availability-endpoints.md` for the availability API contract.

## 15. Staff account access

Staff profile management and staff login are separate concerns.

A staff record does not automatically imply that the individual has an authenticated user account.

If staff login is introduced, the implementation should define:

- Account invitation.
- Email or phone verification.
- Account activation.
- Password management.
- Staff-specific permissions.
- Provider association.
- Account suspension.
- Access revocation.

Staff permissions should follow least-privilege principles.

A staff member must not automatically inherit full provider-owner permissions.

## 16. Staff status model

The following statuses are illustrative:

| Status | Meaning |
|---|---|
| `active` | Available for eligible provider operations |
| `inactive` | Temporarily unavailable |
| `suspended` | Access or operations restricted |
| `archived` | Removed from active operations while historical records remain |

The backend should control valid state transitions.

The final status model must be consistent across staff, availability, and booking workflows.

## 17. Validation rules

| Field | Validation |
|---|---|
| Full name | Required and length validated |
| Email | Valid email format |
| Phone number | Accepted phone number format |
| Designation | Maximum length and supported format |
| Bio | Maximum length |
| Provider ID | Derived from authorized provider context |
| Staff status | Backend-controlled transitions |
| Service assignments | Must belong to the same provider |

Django REST Framework serializers should handle request validation.

Complex staff lifecycle operations should use dedicated business services where appropriate.

## 18. Error handling

Example validation error:

```json
{
  "success": false,
  "error": {
    "code": "validation_error",
    "message": "Staff information is invalid.",
    "details": {
      "full_name": [
        "Staff name is required."
      ]
    }
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `staff_not_found` | Staff member does not exist or is inaccessible |
| `staff_access_denied` | User cannot manage this staff member |
| `staff_already_exists` | Duplicate staff record under applicable policy |
| `staff_not_active` | Staff member is inactive |
| `invalid_staff_status` | Requested transition is not allowed |
| `invalid_service_assignment` | Service cannot be assigned |
| `staff_has_upcoming_bookings` | Operation requires booking handling |
| `validation_error` | Submitted information is invalid |

Responses must not reveal information about staff members belonging to other providers.

## 19. Security requirements

Staff endpoints must enforce:

- JWT authentication.
- Provider ownership checks.
- Role-based authorization.
- Server-side status validation.
- Service assignment ownership validation.
- Input validation.
- Output field filtering.
- Rate limiting.
- Audit logging for sensitive changes.
- Secure handling of staff contact information.
- HTTPS outside local development.

Never rely on frontend visibility or disabled controls to protect staff operations.

## 20. Testing checklist

### Staff creation and retrieval

- [ ] Authorized providers can create staff profiles.
- [ ] Staff are associated with the correct provider.
- [ ] Providers cannot access another provider's staff.
- [ ] Staff listing supports pagination.
- [ ] Invalid staff information is rejected.

### Profile management

- [ ] Valid updates succeed.
- [ ] Protected fields cannot be modified.
- [ ] Contact information is validated.
- [ ] Staff removal preserves required history.

### Service assignments

- [ ] Valid services can be assigned.
- [ ] Services from another provider are rejected.
- [ ] Duplicate assignments are prevented.
- [ ] Inactive services follow assignment policy.

### Lifecycle

- [ ] Staff activation follows business rules.
- [ ] Deactivation prevents new bookings.
- [ ] Existing bookings are preserved.
- [ ] Status transitions are audited.

### Security

- [ ] Provider ownership is enforced.
- [ ] Unauthorized access is rejected.
- [ ] Staff permissions are restricted appropriately.
- [ ] Sensitive staff information is protected.

## 21. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Provider Endpoints](provider-endpoints.md)
- [Service Endpoints](service-endpoints.md)
- [Availability Endpoints](availability-endpoints.md)
- [Booking Endpoints](booking-endpoints.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Database Relationships and Foreign Keys](../database/relationships-and-foreign-keys.md)

---

**Document status:** Staff API specification.

**Important:** Endpoint paths, staff fields, status values, service assignment behavior, and staff login capabilities are proposed contracts. Finalize them against the implemented staff model and provider workflows.