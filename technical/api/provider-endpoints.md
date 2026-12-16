# Provider Endpoints

## 1. Purpose

This document describes the REST API endpoints for managing service providers on Pellora.

Providers are individuals or businesses offering beauty, grooming, and wellness services through the platform.

Provider endpoints allow authorized users to:

- Create and manage provider profiles.
- Update business information.
- Manage business contact details.
- Configure service locations.
- Manage business operating information.
- Retrieve provider details.
- Control provider profile visibility.
- Access provider-specific account information.

The backend is responsible for authentication, authorization, validation, provider ownership, and persistence.

## 2. Provider API architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Provider API"]
    B --> C["JWT Authentication"]
    C --> D["Provider Permissions"]
    D --> E["Provider Serializer"]
    E --> F["Provider Business Logic"]
    F --> G["Django ORM"]
    G --> H["PostgreSQL"]
```

Provider-related business rules must remain in the backend.

The frontend must not independently determine whether a provider is verified, active, eligible for bookings, or publicly visible.

## 3. Provider resource model

A provider profile represents the business or individual offering services.

A provider may have relationships with:

- An owner account.
- Staff members.
- Services.
- Service locations.
- Availability schedules.
- Bookings.
- Reviews and ratings, if implemented.

Illustrative relationship:

```mermaid
erDiagram
    USER ||--o| PROVIDER : owns
    PROVIDER ||--o{ STAFF : manages
    PROVIDER ||--o{ SERVICE : offers
    PROVIDER ||--o{ LOCATION : operates
    PROVIDER ||--o{ BOOKING : receives
    PROVIDER ||--o{ AVAILABILITY : configures
```

The actual Django models and relationships may differ.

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
| POST | `/providers/` | Create provider profile | Required |
| GET | `/providers/me/` | Retrieve own provider profile | Required |
| PATCH | `/providers/me/` | Update own provider profile | Required |
| GET | `/providers/{id}/` | Retrieve public provider profile | Public or authenticated |
| GET | `/providers/` | List and search providers | Public or authenticated |
| POST | `/providers/me/submit-for-review/` | Submit profile for review | Required |
| POST | `/providers/me/activate/` | Request provider activation | Required |
| POST | `/providers/me/deactivate/` | Request provider deactivation | Required |
| GET | `/providers/me/status/` | Retrieve provider account status | Required |

Additional endpoints may be introduced as provider features evolve.

## 6. Create provider profile

### Endpoint

```http
POST /api/v1/providers/
```

### Purpose

Creates a provider profile associated with the authenticated user.

A user may need to complete provider onboarding before offering services.

### Example request

```json
{
  "business_name": "Glow Beauty Studio",
  "description": "Professional beauty and grooming services.",
  "business_email": "contact@example.com",
  "business_phone": "+919876543210",
  "business_type": "individual"
}
```

### Example response

```json
{
  "success": true,
  "message": "Provider profile created successfully.",
  "data": {
    "id": 201,
    "business_name": "Glow Beauty Studio",
    "description": "Professional beauty and grooming services.",
    "business_type": "individual",
    "status": "draft",
    "is_verified": false
  }
}
```

### Requirements

- Require authentication.
- Associate the profile with the authenticated user.
- Validate business information.
- Prevent unauthorized ownership assignment.
- Enforce applicable provider account limits.
- Initialize the profile using an appropriate onboarding status.
- Prevent users from assigning themselves verification or administrative privileges.

A user must not be able to create a provider profile on behalf of another account without explicit authorization.

## 7. Retrieve own provider profile

### Endpoint

```http
GET /api/v1/providers/me/
```

### Purpose

Returns the provider profile associated with the authenticated user.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 201,
    "business_name": "Glow Beauty Studio",
    "description": "Professional beauty and grooming services.",
    "business_email": "contact@example.com",
    "business_phone": "+919876543210",
    "business_type": "individual",
    "status": "active",
    "is_verified": true
  }
}
```

### Requirements

- Require authentication.
- Verify provider ownership or authorized provider access.
- Return only permitted provider information.
- Handle users without provider profiles.
- Avoid exposing internal administrative information.

## 8. Update provider profile

### Endpoint

```http
PATCH /api/v1/providers/me/
```

### Purpose

Updates editable provider profile information.

### Example request

```json
{
  "business_name": "Glow Beauty and Wellness Studio",
  "description": "Beauty, skincare, and grooming services.",
  "business_email": "hello@example.com",
  "business_phone": "+919876543210"
}
```

### Example response

```json
{
  "success": true,
  "message": "Provider profile updated successfully.",
  "data": {
    "id": 201,
    "business_name": "Glow Beauty and Wellness Studio",
    "description": "Beauty, skincare, and grooming services.",
    "business_email": "hello@example.com",
    "business_phone": "+919876543210"
  }
}
```

### Validation requirements

- Validate business name.
- Validate description length.
- Validate email format.
- Validate phone number format.
- Validate supported business types.
- Reject unknown or protected fields.
- Apply verification requirements when sensitive business information changes.

### Protected fields

Provider owners must not directly modify:

- Provider ID.
- Owner account ID.
- Verification status.
- Administrative approval status.
- Internal moderation notes.
- Privileged permissions.
- Audit metadata.

Changes to protected fields must use authorized administrative workflows.

## 9. Retrieve public provider profile

### Endpoint

```http
GET /api/v1/providers/{id}/
```

### Purpose

Returns publicly available information about a provider.

This endpoint supports provider discovery and booking journeys.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 201,
    "business_name": "Glow Beauty Studio",
    "description": "Professional beauty and grooming services.",
    "profile_image": null,
    "business_type": "individual",
    "is_verified": true,
    "rating": null,
    "service_count": 8,
    "locations": [
      {
        "id": 301,
        "name": "Main Studio",
        "city": "Surat",
        "state": "Gujarat"
      }
    ]
  }
}
```

The example rating and service count are illustrative.

### Requirements

- Return only publicly visible provider profiles.
- Hide draft, suspended, or unpublished profiles from public discovery.
- Exclude private contact and administrative information.
- Include only active and bookable information where appropriate.
- Respect provider visibility settings.
- Avoid exposing customer or staff personal information.

The public provider profile should not automatically expose every stored provider field.

## 10. List and search providers

### Endpoint

```http
GET /api/v1/providers/
```

### Purpose

Returns providers available for discovery.

### Example request

```http
GET /api/v1/providers/?city=Surat&business_type=individual&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 201,
      "business_name": "Glow Beauty Studio",
      "city": "Surat",
      "is_verified": true
    },
    {
      "id": 202,
      "business_name": "Elegant Grooming",
      "city": "Surat",
      "is_verified": true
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
| `search` | Search provider or business name |
| `city` | Filter by city |
| `state` | Filter by state |
| `business_type` | Filter by provider type |
| `is_verified` | Filter by verification status, if publicly supported |
| `service` | Filter by offered service |
| `page` | Page number |
| `page_size` | Number of results |

The available filters should match actual discovery requirements.

### Requirements

- Return only providers eligible for public discovery.
- Validate filter parameters.
- Apply pagination.
- Avoid unrestricted database queries.
- Use approved sorting fields.
- Consider indexing frequently queried fields.
- Apply rate limits to public discovery endpoints.

## 11. Provider submission for review

### Endpoint

```http
POST /api/v1/providers/me/submit-for-review/
```

### Purpose

Submits a provider profile for administrative review.

### Example request

```json
{
  "confirmation": true
}
```

### Example response

```json
{
  "success": true,
  "message": "Provider profile submitted for review.",
  "data": {
    "id": 201,
    "status": "pending_review"
  }
}
```

### Requirements

- Require provider ownership.
- Validate required onboarding information.
- Confirm required documents or details are available.
- Record submission time.
- Prevent duplicate submissions where inappropriate.
- Record relevant audit events.
- Notify the appropriate administrative workflow.

Submission does not automatically imply approval or verification.

## 12. Provider activation

### Endpoint

```http
POST /api/v1/providers/me/activate/
```

### Purpose

Requests activation of a provider profile.

Activation may depend on verification, administrative approval, onboarding completion, or other business requirements.

### Example response

```json
{
  "success": true,
  "message": "Provider activation request processed.",
  "data": {
    "id": 201,
    "status": "active"
  }
}
```

### Requirements

- Require provider ownership.
- Validate activation eligibility.
- Enforce required onboarding conditions.
- Apply approval requirements.
- Prevent activation of suspended or restricted profiles.
- Record the status transition.
- Ensure public visibility follows the resulting status.

The endpoint must not allow providers to bypass administrative verification.

## 13. Provider deactivation

### Endpoint

```http
POST /api/v1/providers/me/deactivate/
```

### Purpose

Allows a provider to request deactivation of their profile.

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
  "message": "Provider deactivation request processed."
}
```

### Requirements

- Require provider ownership.
- Validate the requested transition.
- Define how future bookings are handled.
- Prevent new bookings when the provider is not bookable.
- Preserve existing booking records.
- Apply appropriate notification workflows.
- Record the status transition.

Deactivation must not silently delete services, bookings, or historical business records.

## 14. Provider status

### Endpoint

```http
GET /api/v1/providers/me/status/
```

### Purpose

Returns the provider's current account and onboarding status.

### Example response

```json
{
  "success": true,
  "data": {
    "provider_id": 201,
    "status": "pending_review",
    "is_verified": false,
    "onboarding_completed": true,
    "can_receive_bookings": false
  }
}
```

The `can_receive_bookings` value must be calculated by the backend based on applicable business rules.

### Possible provider statuses

The following are illustrative lifecycle states:

| Status | Meaning |
|---|---|
| `draft` | Profile is being created |
| `pending_review` | Awaiting review |
| `active` | Eligible for normal provider operations |
| `inactive` | Provider is not currently active |
| `suspended` | Provider access or operations are restricted |
| `rejected` | Provider application was rejected |

The final status model must be defined in the backend.

## 15. Provider locations

Providers may offer services at different locations.

Pellora supports these booking location types:

- `at_provider` — Customer visits the provider's location.
- `at_customer_home` — Provider travels to the customer's home.
- `at_event_venue` — Service takes place at an event venue.

Provider location management may be implemented through dedicated location endpoints rather than embedding all location operations in the provider resource.

Location information may include:

- Location name.
- Address.
- City.
- State.
- Postal code.
- Country.
- Latitude and longitude, where supported.
- Location type.
- Active status.

Private residential or contact information must not be exposed publicly without authorization.

Refer to the availability and maps integration documentation for location-related business rules.

## 16. Provider business rules

The backend should enforce the following rules:

1. A provider profile belongs to an authorized owner account.
2. Only authorized users can update provider information.
3. Provider verification is controlled by the approved workflow.
4. Inactive or suspended providers cannot accept new bookings.
5. Public discovery returns eligible profiles only.
6. Provider services must belong to the appropriate provider.
7. Provider availability must be validated before booking confirmation.
8. Existing booking history must be preserved during deactivation.
9. Provider status changes must be auditable.
10. Provider permissions must not be inferred solely from frontend state.

## 17. Validation and data handling

| Field | Validation |
|---|---|
| Business name | Required, length and format checks |
| Description | Maximum length and content validation |
| Business email | Valid email format |
| Business phone | Accepted phone number format |
| Business type | Controlled choices |
| Profile image | Validated media reference |
| Provider status | Backend-controlled transition |
| Verification status | Administrative workflow |
| Location | Valid structured address and supported location values |

Django REST Framework serializers should validate request data.

Complex provider lifecycle operations should use dedicated business services where appropriate.

## 18. Error handling

Example validation error:

```json
{
  "success": false,
  "error": {
    "code": "validation_error",
    "message": "Provider information is invalid.",
    "details": {
      "business_name": [
        "Business name is required."
      ]
    }
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `provider_not_found` | Provider does not exist or is not accessible |
| `provider_already_exists` | A provider profile already exists |
| `provider_not_active` | Provider is not active |
| `provider_not_verified` | Verification is incomplete |
| `provider_access_denied` | User lacks provider permissions |
| `invalid_provider_status` | Requested status transition is not allowed |
| `provider_onboarding_incomplete` | Required onboarding steps are incomplete |
| `validation_error` | Submitted data is invalid |

Public endpoints should avoid revealing private provider account information through error messages.

## 19. Security requirements

Provider endpoints must enforce:

- JWT authentication for protected operations.
- Provider ownership checks.
- Role-based authorization.
- Server-side status validation.
- Input validation.
- Output field filtering.
- Rate limiting.
- Secure media handling.
- Audit logging for sensitive changes.
- Protection against unauthorized status modification.
- HTTPS outside local development.

Administrative verification and suspension operations must use separate permissions and controlled workflows.

## 20. Testing checklist

### Provider profile

- [ ] Authorized users can create provider profiles.
- [ ] Duplicate provider creation is handled.
- [ ] Users cannot create profiles for other accounts.
- [ ] Valid profile updates succeed.
- [ ] Invalid information is rejected.
- [ ] Protected fields cannot be modified.

### Provider discovery

- [ ] Public profiles can be retrieved.
- [ ] Private profiles are not exposed.
- [ ] Inactive providers are excluded where required.
- [ ] Search and filters work correctly.
- [ ] Pagination is consistent.

### Provider lifecycle

- [ ] Submission validates onboarding requirements.
- [ ] Verification cannot be self-assigned.
- [ ] Activation follows business rules.
- [ ] Deactivation handles existing bookings.
- [ ] Suspended providers cannot receive new bookings.
- [ ] Status changes are audited.

### Security

- [ ] Provider ownership is enforced.
- [ ] Unauthorized access is rejected.
- [ ] Administrative operations require appropriate permissions.
- [ ] Private provider data is protected.
- [ ] Rate limits are enforced.

## 21. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [User Endpoints](user-endpoints.md)
- [Staff Endpoints](staff-endpoints.md)
- [Service Endpoints](service-endpoints.md)
- [Availability Endpoints](availability-endpoints.md)
- [Booking Endpoints](booking-endpoints.md)
- [Media Endpoints](media-endpoints.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Maps and Location Integration](../integrations/maps-and-location-integration.md)

---

**Document status:** Provider API specification.

**Important:** Endpoint paths, provider fields, lifecycle states, verification requirements, and response structures are proposed contracts. Finalize them against the implemented provider model and business workflows.