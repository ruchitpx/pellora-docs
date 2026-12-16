# User Endpoints

## 1. Purpose

This document describes the REST API endpoints for managing user accounts and profiles in Pellora.

User endpoints allow authenticated users to retrieve and update their own account information.

The backend is responsible for validating user data, enforcing ownership, applying permissions, and persisting changes.

The same API is consumed by:

- Angular web application.
- Flutter mobile application.
- Provider dashboard.
- Administrative interface, where authorized.

The endpoint paths and payloads in this document are proposed API contracts. They should be finalized against the implemented Django REST Framework serializers, views, permissions, and OpenAPI schema.

## 2. User management architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["User API"]
    B --> C["JWT Authentication"]
    C --> D["User Permissions"]
    D --> E["User Serializer"]
    E --> F["User Service"]
    F --> G["Django ORM"]
    G --> H["PostgreSQL"]
```

The user API should:

- Return only authorized user information.
- Allow users to manage their own profiles.
- Prevent unauthorized access to other users' information.
- Validate submitted data.
- Avoid exposing internal account fields.
- Maintain consistent responses across clients.

## 3. Base URL

Local development:

```text
http://localhost:8000/api/v1/
```

Illustrative production structure:

```text
https://api.example.com/api/v1/
```

## 4. Endpoint overview

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| GET | `/users/me/` | Retrieve current user profile | Required |
| PATCH | `/users/me/` | Update current user profile | Required |
| GET | `/users/me/preferences/` | Retrieve user preferences | Required |
| PATCH | `/users/me/preferences/` | Update user preferences | Required |
| GET | `/users/me/account/` | Retrieve account information | Required |
| POST | `/users/me/deactivate/` | Request account deactivation | Required |
| POST | `/users/me/reactivate/` | Request account reactivation | Required, subject to policy |
| DELETE | `/users/me/` | Request account deletion | Required |

These endpoints represent a suggested resource structure. The final implementation may combine or separate operations.

## 5. Retrieve current user profile

### Endpoint

```http
GET /api/v1/users/me/
```

### Purpose

Returns the profile of the currently authenticated user.

The backend derives the user identity from the authentication context rather than accepting a user ID from the client.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 101,
    "full_name": "Aarav Sharma",
    "email": "aarav@example.com",
    "phone_number": "+919876543210",
    "account_type": "customer",
    "profile_image": null,
    "is_email_verified": true,
    "is_phone_verified": false,
    "created_at": "2026-12-01T10:30:00Z"
  }
}
```

### Requirements

- Require authentication.
- Return only fields permitted for the current user.
- Do not expose password hashes or authentication secrets.
- Use consistent date and time formats.
- Handle missing optional profile information.
- Avoid returning internal administrative metadata.

### Possible status codes

- `200 OK` — Profile retrieved.
- `401 Unauthorized` — Authentication required.
- `403 Forbidden` — Account access restricted.

## 6. Update current user profile

### Endpoint

```http
PATCH /api/v1/users/me/
```

### Purpose

Updates editable profile information for the authenticated user.

PATCH is preferred for partial updates.

### Example request

```json
{
  "full_name": "Aarav Kumar Sharma",
  "phone_number": "+919876543210",
  "profile_image": null
}
```

### Example response

```json
{
  "success": true,
  "message": "Profile updated successfully.",
  "data": {
    "id": 101,
    "full_name": "Aarav Kumar Sharma",
    "email": "aarav@example.com",
    "phone_number": "+919876543210",
    "account_type": "customer"
  }
}
```

### Validation requirements

- Validate full name length and format.
- Validate phone number format.
- Validate uploaded profile image references.
- Reject unsupported fields.
- Prevent changes to privileged fields.
- Enforce uniqueness where required.
- Apply verification workflows when sensitive identifiers change.

### Protected fields

The following fields must not be freely editable through a general profile update:

- User ID.
- Account type or privileged role.
- Account active status.
- Email verification status.
- Phone verification status.
- Password hash.
- Security and administrative metadata.

Email and phone number changes should use dedicated verification workflows if supported.

## 7. User preferences

User preferences represent configurable choices that improve the experience of using Pellora.

Examples include:

- Preferred language.
- Preferred display settings.
- Notification preferences.
- Marketing communication preferences.

The exact preference fields should be finalized during implementation.

### Retrieve preferences

```http
GET /api/v1/users/me/preferences/
```

Example response:

```json
{
  "success": true,
  "data": {
    "language": "en",
    "email_notifications": true,
    "push_notifications": true,
    "marketing_notifications": false
  }
}
```

### Update preferences

```http
PATCH /api/v1/users/me/preferences/
```

Example request:

```json
{
  "email_notifications": true,
  "push_notifications": false,
  "marketing_notifications": false
}
```

Example response:

```json
{
  "success": true,
  "message": "Preferences updated successfully.",
  "data": {
    "email_notifications": true,
    "push_notifications": false,
    "marketing_notifications": false
  }
}
```

### Requirements

- Require authentication.
- Validate preference values.
- Allow only supported fields.
- Apply changes to the authenticated user's preferences.
- Respect consent requirements for optional communications.
- Keep notification preferences separate from essential service communications where necessary.

A user's marketing preference should not automatically disable essential booking-related notifications.

## 8. Account information

### Endpoint

```http
GET /api/v1/users/me/account/
```

### Purpose

Returns account-level information that the user is permitted to view.

Example response:

```json
{
  "success": true,
  "data": {
    "id": 101,
    "account_type": "customer",
    "is_active": true,
    "is_email_verified": true,
    "is_phone_verified": false,
    "created_at": "2026-12-01T10:30:00Z"
  }
}
```

### Requirements

- Require authentication.
- Return only appropriate account metadata.
- Do not expose internal security fields.
- Do not expose administrative notes.
- Avoid disclosing sensitive operational information.

## 9. Account deactivation

### Endpoint

```http
POST /api/v1/users/me/deactivate/
```

### Purpose

Allows a user to request account deactivation.

Deactivation should be treated as a controlled account lifecycle operation rather than immediate deletion of the user record.

### Example request

```json
{
  "reason": "I no longer need the service."
}
```

The reason field is optional and should be collected only when necessary.

### Example response

```json
{
  "success": true,
  "message": "Account deactivation request processed."
}
```

### Requirements

- Require authentication.
- Verify the user's identity.
- Apply any required confirmation process.
- Prevent unauthorized deactivation.
- Define how existing bookings are handled.
- Define whether pending provider operations must be resolved.
- Preserve records required for legitimate operational purposes.
- Record the account lifecycle event.

Deactivation must not silently cancel bookings or erase financial and operational history.

## 10. Account reactivation

### Endpoint

```http
POST /api/v1/users/me/reactivate/
```

### Purpose

Requests reactivation of a previously deactivated account.

Whether self-service reactivation is allowed depends on the account policy.

### Example response

```json
{
  "success": true,
  "message": "Account reactivation request received."
}
```

### Requirements

- Verify account ownership.
- Confirm that the account is eligible for reactivation.
- Apply additional verification where required.
- Preserve existing account history.
- Restore only the permissions appropriate to the account's status.
- Require administrative review where policy demands it.

Provider accounts may require additional checks before becoming bookable again.

## 11. Account deletion request

### Endpoint

```http
DELETE /api/v1/users/me/
```

### Purpose

Allows a user to request account deletion.

Deletion must follow a documented data-retention and account-lifecycle policy.

It should not be implemented as an unconditional database delete.

### Example response

```json
{
  "success": true,
  "message": "Account deletion request received."
}
```

### Requirements

- Require authentication.
- Verify account ownership.
- Require confirmation where appropriate.
- Check pending bookings and operational dependencies.
- Apply the approved retention policy.
- Handle personal data deletion or anonymization where appropriate.
- Preserve records that must legitimately remain available.
- Record the deletion request and processing status.
- Revoke relevant authentication sessions.

The exact deletion behavior must be reviewed against applicable legal and business requirements.

## 12. User ownership and authorization

User endpoints must enforce ownership on the backend.

For self-service endpoints, the current user should be derived from the authenticated request.

Example:

```python
def get_queryset(self):
    return User.objects.filter(
        id=self.request.user.id
    )
```

This is illustrative. The final implementation should use the appropriate Django model and view architecture.

Never trust a client-supplied user ID as proof of ownership.

Administrative access to another user's information must be separately authorized and audited.

## 13. Profile image handling

Profile images should use the Pellora media API or configured storage integration.

The user API should not accept arbitrary external file paths or unrestricted storage URLs.

Requirements:

- Validate uploaded image content.
- Enforce file size limits.
- Validate permitted image formats.
- Generate safe storage names.
- Apply image processing where required.
- Control access to stored media.
- Remove obsolete files according to retention policy.
- Avoid exposing private storage credentials.

Refer to the media endpoint and file-storage documentation for the complete upload workflow.

## 14. Data validation

User input must be validated by the backend.

| Field | Validation |
|---|---|
| Full name | Required or optional according to account policy; length and format checks |
| Email | Valid email format and uniqueness policy |
| Phone number | Accepted phone number format |
| Profile image | File type and size restrictions |
| Language | Supported language code |
| Notification preferences | Boolean values |
| Account type | Controlled server-side assignment |

Validation should be implemented through Django REST Framework serializers and appropriate business services.

## 15. Response format

Successful responses should follow Pellora's shared response conventions.

Example:

```json
{
  "success": true,
  "message": "Profile retrieved successfully.",
  "data": {
    "id": 101,
    "full_name": "Aarav Sharma"
  }
}
```

Error responses should follow the shared error response format.

Example:

```json
{
  "success": false,
  "error": {
    "code": "validation_error",
    "message": "The submitted profile information is invalid.",
    "details": {
      "phone_number": [
        "Enter a valid phone number."
      ]
    }
  }
}
```

## 16. Security requirements

User endpoints handle personal information and require appropriate protection.

Required safeguards include:

- JWT authentication for protected endpoints.
- Backend ownership checks.
- Role-based administrative permissions.
- Input validation and output filtering.
- Rate limiting for sensitive operations.
- Secure account lifecycle workflows.
- Protection against mass assignment.
- Safe file upload handling.
- Audit logging for sensitive account changes.
- HTTPS in non-local environments.
- No unnecessary personal information in application logs.

The API must not expose information belonging to another user without explicit authorization.

## 17. Testing checklist

### Profile retrieval

- [ ] Authenticated users can retrieve their own profile.
- [ ] Unauthenticated requests are rejected.
- [ ] Sensitive fields are not exposed.
- [ ] Missing optional fields are handled.

### Profile updates

- [ ] Valid updates succeed.
- [ ] Invalid values are rejected.
- [ ] Protected fields cannot be modified.
- [ ] Email and phone changes follow verification rules.
- [ ] Users cannot modify another user's profile.

### Preferences

- [ ] Existing preferences can be retrieved.
- [ ] Valid preference updates succeed.
- [ ] Invalid values are rejected.
- [ ] Marketing preferences are handled independently.

### Account lifecycle

- [ ] Deactivation follows account policy.
- [ ] Reactivation checks account eligibility.
- [ ] Deletion requests follow retention policy.
- [ ] Existing bookings are handled correctly.
- [ ] Relevant sessions are revoked where required.

### Security

- [ ] Ownership checks are enforced.
- [ ] Administrative access is restricted.
- [ ] Sensitive operations are audited.
- [ ] Rate limits work.
- [ ] Profile image validation is enforced.

## 18. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [Provider Endpoints](provider-endpoints.md)
- [Media Endpoints](media-endpoints.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [API Security](api-security.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Data Protection and Privacy](../security/data-protection-and-privacy.md)
- [File Storage Integration](../integrations/file-storage-integration.md)

---

**Document status:** User API specification.

**Important:** Endpoint paths, profile fields, preference fields, and account lifecycle behavior are proposed contracts. Finalize them against the implemented user model, business rules, and OpenAPI schema.