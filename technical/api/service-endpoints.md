# Service Endpoints

## 1. Purpose

This document describes the REST API endpoints for managing services offered by Pellora providers.

Providers use services to define the beauty, grooming, and wellness treatments customers can book.

Service management includes:

- Creating services.
- Retrieving service information.
- Updating service details.
- Managing prices and durations.
- Assigning services to staff.
- Managing service availability.
- Activating and deactivating services.
- Discovering services through the customer application.

The backend is responsible for service ownership, validation, pricing rules, duration, eligibility, and booking-related business logic.

## 2. Service API architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Service API"]
    B --> C["JWT Authentication"]
    C --> D["Permissions and Ownership"]
    D --> E["Service Serializer"]
    E --> F["Service Business Logic"]
    F --> G["Django ORM"]
    G --> H["PostgreSQL"]
```

Services belong to providers.

The backend must ensure that providers can only manage their own services.

Customers can retrieve publicly available services but cannot modify provider service information.

## 3. Service resource model

A service represents an individual offering provided by a Pellora provider.

Example services:

- Haircut.
- Hair styling.
- Facial treatment.
- Bridal makeup.
- Manicure.
- Pedicure.
- Massage.
- Grooming consultation.

A service may contain:

| Field | Description |
|---|---|
| ID | Unique service identifier |
| Provider | Provider offering the service |
| Category | Service category |
| Name | Service name |
| Description | Service description |
| Duration | Expected service duration |
| Price | Service price |
| Currency | Currency code |
| Image | Optional service image |
| Location options | Supported booking locations |
| Status | Active or inactive |
| Created at | Creation timestamp |
| Updated at | Last modification timestamp |

The actual database schema may contain additional fields.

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
| POST | `/providers/me/services/` | Create service | Provider authorization |
| GET | `/providers/me/services/` | List provider services | Provider authorization |
| GET | `/providers/me/services/{id}/` | Retrieve provider service | Provider authorization |
| PATCH | `/providers/me/services/{id}/` | Update service | Provider authorization |
| DELETE | `/providers/me/services/{id}/` | Remove service | Provider authorization |
| POST | `/providers/me/services/{id}/activate/` | Activate service | Provider authorization |
| POST | `/providers/me/services/{id}/deactivate/` | Deactivate service | Provider authorization |
| GET | `/services/` | Discover public services | Public or authenticated |
| GET | `/services/{id}/` | Retrieve public service | Public or authenticated |
| GET | `/service-categories/` | List service categories | Public or authenticated |

## 6. Create service

### Endpoint

```http
POST /api/v1/providers/me/services/
```

### Purpose

Creates a new service under the authenticated provider.

### Example request

```json
{
  "name": "Premium Hair Styling",
  "description": "Professional hair styling service.",
  "category_id": 10,
  "duration_minutes": 60,
  "price": "1200.00",
  "currency": "INR",
  "supported_locations": [
    "at_provider",
    "at_customer_home"
  ]
}
```

### Example response

```json
{
  "success": true,
  "message": "Service created successfully.",
  "data": {
    "id": 501,
    "name": "Premium Hair Styling",
    "description": "Professional hair styling service.",
    "duration_minutes": 60,
    "price": "1200.00",
    "currency": "INR",
    "status": "active"
  }
}
```

### Validation requirements

- Require provider authorization.
- Associate the service with the authenticated provider.
- Validate the service name.
- Validate description length.
- Validate category selection.
- Ensure duration is positive.
- Ensure price is valid and non-negative according to pricing policy.
- Validate currency.
- Validate supported booking locations.
- Prevent client-supplied provider ownership assignment.

Money must be handled using decimal-safe types rather than floating-point arithmetic.

## 7. List provider services

### Endpoint

```http
GET /api/v1/providers/me/services/
```

### Purpose

Returns services belonging to the authenticated provider.

### Example request

```http
GET /api/v1/providers/me/services/?status=active&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 501,
      "name": "Premium Hair Styling",
      "duration_minutes": 60,
      "price": "1200.00",
      "currency": "INR",
      "status": "active"
    },
    {
      "id": 502,
      "name": "Hair Coloring",
      "duration_minutes": 120,
      "price": "2500.00",
      "currency": "INR",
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
| `search` | Search service name |
| `category` | Filter by category |
| `status` | Filter by service status |
| `min_price` | Minimum price |
| `max_price` | Maximum price |
| `page` | Page number |
| `page_size` | Results per page |

The backend must validate filters and use approved sorting fields.

## 8. Retrieve provider service

### Endpoint

```http
GET /api/v1/providers/me/services/{id}/
```

### Purpose

Returns detailed information about a service belonging to the authenticated provider.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 501,
    "name": "Premium Hair Styling",
    "description": "Professional hair styling service.",
    "category": {
      "id": 10,
      "name": "Hair Care"
    },
    "duration_minutes": 60,
    "price": "1200.00",
    "currency": "INR",
    "supported_locations": [
      "at_provider",
      "at_customer_home"
    ],
    "status": "active",
    "created_at": "2026-12-01T10:30:00Z"
  }
}
```

### Requirements

- Require provider authorization.
- Verify service ownership.
- Return only permitted service information.
- Reject access to services belonging to other providers.

## 9. Update service

### Endpoint

```http
PATCH /api/v1/providers/me/services/{id}/
```

### Purpose

Updates editable service information.

### Example request

```json
{
  "name": "Premium Hair Styling and Finish",
  "description": "Professional styling and finishing service.",
  "duration_minutes": 75,
  "price": "1500.00"
}
```

### Example response

```json
{
  "success": true,
  "message": "Service updated successfully.",
  "data": {
    "id": 501,
    "name": "Premium Hair Styling and Finish",
    "duration_minutes": 75,
    "price": "1500.00",
    "currency": "INR"
  }
}
```

### Validation requirements

- Validate all updated fields.
- Prevent changing service ownership.
- Validate category references.
- Ensure price and duration are valid.
- Reject unsupported fields.
- Preserve historical booking information.
- Define how changes affect existing bookings.

### Important booking consideration

Changing a service price or duration must not silently modify already confirmed bookings.

A booking should preserve the relevant service details agreed upon when the booking was created or confirmed.

## 10. Delete service

### Endpoint

```http
DELETE /api/v1/providers/me/services/{id}/
```

### Purpose

Removes a service from active provider operations.

A soft-delete or deactivation approach is generally preferable when historical bookings reference the service.

### Example response

```json
{
  "success": true,
  "message": "Service removed successfully."
}
```

### Requirements

- Verify provider ownership.
- Check existing and upcoming bookings.
- Prevent new bookings for removed services.
- Preserve historical booking records.
- Avoid breaking foreign-key relationships.
- Record the removal event.

A service with historical bookings should not be permanently deleted if doing so would compromise business records.

## 11. Activate service

### Endpoint

```http
POST /api/v1/providers/me/services/{id}/activate/
```

### Purpose

Makes a service eligible for provider operations and public discovery, subject to provider status and other business rules.

### Example response

```json
{
  "success": true,
  "message": "Service activated successfully.",
  "data": {
    "id": 501,
    "status": "active"
  }
}
```

### Requirements

- Verify provider ownership.
- Validate service information.
- Confirm provider eligibility.
- Check required service configuration.
- Record the status transition.

Activating a service must not bypass provider verification or account restrictions.

## 12. Deactivate service

### Endpoint

```http
POST /api/v1/providers/me/services/{id}/deactivate/
```

### Purpose

Prevents customers from creating new bookings for the service.

### Example response

```json
{
  "success": true,
  "message": "Service deactivated successfully."
}
```

### Requirements

- Verify provider ownership.
- Prevent new bookings.
- Preserve existing confirmed bookings.
- Handle pending booking requests according to policy.
- Record the status transition.
- Update public discovery results.

Deactivation must not silently cancel existing appointments.

## 13. Public service discovery

### Endpoint

```http
GET /api/v1/services/
```

### Purpose

Allows customers to discover services offered by eligible Pellora providers.

### Example request

```http
GET /api/v1/services/?category=10&city=Surat&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 501,
      "name": "Premium Hair Styling",
      "duration_minutes": 60,
      "price": "1200.00",
      "currency": "INR",
      "provider": {
        "id": 201,
        "business_name": "Glow Beauty Studio"
      }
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
| `search` | Search service names and descriptions |
| `category` | Filter by service category |
| `provider` | Filter by provider |
| `city` | Filter by provider location |
| `min_price` | Minimum service price |
| `max_price` | Maximum service price |
| `duration_min` | Minimum duration |
| `duration_max` | Maximum duration |
| `location_type` | Filter by supported booking location |
| `page` | Page number |
| `page_size` | Results per page |

### Requirements

- Return only publicly available services.
- Exclude inactive or restricted services.
- Exclude services belonging to ineligible providers.
- Validate all filters.
- Apply pagination.
- Avoid unrestricted database queries.
- Apply rate limits.

## 14. Retrieve public service details

### Endpoint

```http
GET /api/v1/services/{id}/
```

### Purpose

Returns publicly available details for an individual service.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 501,
    "name": "Premium Hair Styling",
    "description": "Professional hair styling service.",
    "duration_minutes": 60,
    "price": "1200.00",
    "currency": "INR",
    "supported_locations": [
      "at_provider",
      "at_customer_home"
    ],
    "provider": {
      "id": 201,
      "business_name": "Glow Beauty Studio",
      "is_verified": true
    }
  }
}
```

### Requirements

- Return only publicly visible services.
- Avoid exposing provider-private information.
- Return accurate service pricing and duration.
- Respect provider and service visibility.
- Avoid implying that a service is available at a specific time without checking availability.

Service discovery and availability confirmation are separate operations.

## 15. Service categories

### Endpoint

```http
GET /api/v1/service-categories/
```

### Purpose

Returns the categories used to organize services.

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": 10,
      "name": "Hair Care",
      "slug": "hair-care"
    },
    {
      "id": 11,
      "name": "Skin Care",
      "slug": "skin-care"
    },
    {
      "id": 12,
      "name": "Makeup",
      "slug": "makeup"
    }
  ]
}
```

### Requirements

- Return active categories.
- Use stable identifiers.
- Avoid duplicate category records.
- Keep category management under authorized administrative control.
- Support pagination if the category list becomes large.

## 16. Service and staff assignments

Services may be assigned to one or more staff members.

The assignment determines which staff members are eligible to perform a service.

The backend should validate:

- Staff belongs to the service provider.
- Staff is active.
- Service belongs to the same provider.
- Assignment is valid.
- Availability exists for the requested appointment.
- Existing bookings are not invalidated by assignment changes.

Refer to `staff-endpoints.md` for staff assignment operations.

## 17. Service and booking relationship

When a customer creates a booking, the backend must validate the selected service.

The booking should capture the relevant commercial details, including:

- Service reference.
- Service name or historical snapshot.
- Duration.
- Agreed price.
- Currency.
- Provider reference.
- Assigned staff, where applicable.
- Booking location.

Changes to a service must not silently rewrite the historical details of an existing booking.

The booking API is responsible for final validation and booking creation.

## 18. Pricing and duration rules

### Pricing

- Use decimal-safe values.
- Store currency explicitly.
- Validate non-negative amounts according to pricing policy.
- Do not trust prices submitted by customers.
- Calculate final booking amounts on the backend.
- Preserve agreed booking prices.

Example:

```json
{
  "price": "1200.00",
  "currency": "INR"
}
```

### Duration

- Store duration in a consistent unit, such as minutes.
- Require a positive duration.
- Apply supported duration limits.
- Use backend duration when calculating appointment end times.
- Consider service-specific preparation or buffer time if introduced.

The client must not determine authoritative booking duration.

## 19. Supported booking locations

Pellora supports these booking location types:

| Location type | Description |
|---|---|
| `at_provider` | Customer visits provider location |
| `at_customer_home` | Provider visits customer home |
| `at_event_venue` | Service takes place at an event venue |

A service may support one or more location types.

The backend must validate that the requested location is supported by the service and provider.

Additional requirements may include:

- Provider service area.
- Travel availability.
- Location-specific pricing.
- Address validation.
- Travel buffer.

These rules should be implemented centrally rather than independently in clients.

## 20. Validation rules

| Field | Validation |
|---|---|
| Name | Required and length validated |
| Description | Maximum length |
| Category | Must reference an allowed category |
| Duration | Positive integer |
| Price | Decimal-safe, valid range |
| Currency | Supported currency code |
| Supported locations | Valid location choices |
| Provider | Derived from authorized provider context |
| Status | Backend-controlled transitions |
| Image | Validated media reference |

Django REST Framework serializers should perform request validation.

Complex pricing and booking eligibility rules should use dedicated backend business services where appropriate.

## 21. Error handling

Example validation response:

```json
{
  "success": false,
  "error": {
    "code": "validation_error",
    "message": "Service information is invalid.",
    "details": {
      "duration_minutes": [
        "Duration must be greater than zero."
      ]
    }
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `service_not_found` | Service does not exist or is inaccessible |
| `service_access_denied` | User cannot manage this service |
| `service_already_exists` | Duplicate service under applicable policy |
| `service_not_active` | Service is inactive |
| `invalid_service_category` | Category is invalid |
| `invalid_service_price` | Price is invalid |
| `invalid_service_duration` | Duration is invalid |
| `invalid_location_type` | Unsupported booking location |
| `service_has_upcoming_bookings` | Operation requires booking handling |
| `validation_error` | Submitted data is invalid |

Public endpoints must not reveal private provider information through error responses.

## 22. Security requirements

Service endpoints must enforce:

- JWT authentication for protected operations.
- Provider ownership checks.
- Role-based authorization.
- Server-side pricing validation.
- Input validation.
- Output field filtering.
- Rate limiting.
- Safe image and media handling.
- Audit logging for sensitive changes.
- HTTPS outside local development.

Customer applications must never be trusted to supply authoritative service prices or booking durations.

## 23. Testing checklist

### Service management

- [ ] Providers can create services.
- [ ] Services are associated with the correct provider.
- [ ] Providers cannot access other providers' services.
- [ ] Valid service updates succeed.
- [ ] Invalid prices are rejected.
- [ ] Invalid durations are rejected.
- [ ] Protected fields cannot be modified.

### Public discovery

- [ ] Active services are discoverable.
- [ ] Inactive services are excluded.
- [ ] Ineligible providers' services are excluded.
- [ ] Search and filters work correctly.
- [ ] Pagination works correctly.

### Assignments

- [ ] Staff can be assigned to valid services.
- [ ] Cross-provider assignments are rejected.
- [ ] Inactive staff follow assignment policy.
- [ ] Assignment changes preserve existing bookings.

### Booking integration

- [ ] Booking uses authoritative service pricing.
- [ ] Booking uses authoritative service duration.
- [ ] Unsupported locations are rejected.
- [ ] Historical booking details remain unchanged after service updates.

### Security

- [ ] Provider ownership is enforced.
- [ ] Unauthorized service updates are rejected.
- [ ] Customer requests cannot modify provider data.
- [ ] Public responses exclude private fields.
- [ ] Rate limits are enforced.

## 24. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Provider Endpoints](provider-endpoints.md)
- [Staff Endpoints](staff-endpoints.md)
- [Availability Endpoints](availability-endpoints.md)
- [Booking Endpoints](booking-endpoints.md)
- [Media Endpoints](media-endpoints.md)
- [Backend Models and Relationships](../backend/models-and-relationships.md)
- [Booking and Availability Logic](../backend/booking-and-availability-logic.md)
- [Database Schema](../database/database-schema.md)

---

**Document status:** Service API specification.

**Important:** Endpoint paths, fields, category structure, pricing rules, service lifecycle, and assignment behavior are proposed contracts. Finalize them against the implemented service model and booking business rules.