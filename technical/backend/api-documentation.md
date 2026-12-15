# Backend API Documentation

## 1. Overview

This document defines how Pellora backend APIs are documented, published, maintained, and consumed by client applications.

Pellora provides a centralized REST API used by:

- Angular web application (`pellora-front`).
- Flutter mobile application (`pellora-app`).
- Administrative interfaces.
- Authorized third-party integrations.

The backend API is developed using Django REST Framework (DRF).

API documentation is generated using OpenAPI and drf-spectacular.

---

## 2. Technology Stack

| Area | Technology |
|---|---|
| Backend | Django |
| API Framework | Django REST Framework |
| API Schema | OpenAPI 3 |
| Documentation Generator | drf-spectacular |
| Interactive Documentation | Swagger UI |
| Alternative Documentation | ReDoc |
| Authentication | JWT / Simple JWT |
| API Format | JSON |
| API Versioning | URL-based versioning |

---

## 3. API Base URL

Use a versioned API structure.

### Development

```text
http://localhost:8000/api/v1/
```

### Staging

```text
https://api-staging.pellora.com/api/v1/
```

### Production

```text
https://api.pellora.com/api/v1/
```

The actual domains may change depending on deployment configuration.

---

## 4. API Documentation Endpoints

Recommended endpoints:

| Endpoint | Purpose |
|---|---|
| `/api/schema/` | OpenAPI schema |
| `/api/docs/` | Swagger UI |
| `/api/redoc/` | ReDoc documentation |

Example Django configuration:

```python
from django.urls import include, path
from drf_spectacular.views import (
    SpectacularAPIView,
    SpectacularRedocView,
    SpectacularSwaggerView,
)

urlpatterns = [
    path(
        "api/schema/",
        SpectacularAPIView.as_view(),
        name="schema",
    ),
    path(
        "api/docs/",
        SpectacularSwaggerView.as_view(
            url_name="schema"
        ),
        name="swagger-ui",
    ),
    path(
        "api/redoc/",
        SpectacularRedocView.as_view(
            url_name="schema"
        ),
        name="redoc",
    ),
    path("api/v1/", include("config.api_urls")),
]
```

In production, restrict interactive documentation access if required by the deployment security policy.

---

## 5. API Documentation Standards

Every endpoint should document:

1. Endpoint name.
2. HTTP method.
3. URL path.
4. Description.
5. Authentication requirements.
6. Required permissions.
7. Path parameters.
8. Query parameters.
9. Request body.
10. Response structure.
11. HTTP status codes.
12. Validation errors.
13. Business rules.

Example:

| Property | Value |
|---|---|
| Name | Create Booking |
| Method | POST |
| Endpoint | `/api/v1/bookings/` |
| Authentication | Required |
| Permission | Customer |
| Description | Creates a new booking |

---

## 6. API Module Organization

Organize API endpoints by business domain.

| Module | Responsibility |
|---|---|
| Authentication | Registration, login, token management |
| Accounts | Customer and user profiles |
| Businesses | Provider and business management |
| Catalog | Categories and services |
| Staff | Staff profiles and assignments |
| Availability | Working hours and available slots |
| Bookings | Booking lifecycle |
| Notifications | User notifications |
| Reviews | Customer feedback |
| Admin | Administrative operations |

Keep endpoint naming consistent across modules.

---

## 7. Authentication Documentation

Protected endpoints use JWT authentication.

Example header:

```http
Authorization: Bearer <access_token>
```

Document:

- Whether authentication is required.
- Which user roles can access the endpoint.
- Required business membership or ownership.
- Object-level access restrictions.
- Token expiration behavior.

Never include real access tokens or refresh tokens in API examples.

---

## 8. Request Documentation

Document request parameters and their validation rules.

Example booking request:

```json
{
  "service_id": "service-uuid",
  "staff_id": "staff-uuid",
  "booking_date": "2026-12-20",
  "start_time": "10:00:00",
  "location_type": "at_provider",
  "customer_notes": "Please confirm the appointment."
}
```

The exact fields should match the implemented serializer.

Document:

- Required fields.
- Optional fields.
- Data types.
- Allowed values.
- Field constraints.
- Conditional requirements.

For example, a home appointment may require a customer address, while a provider-location appointment may require a business location.

---

## 9. Response Documentation

Document successful responses using the response conventions defined in:

`technical/backend/api-standards.md`

Example:

```json
{
  "success": true,
  "message": "Booking created successfully.",
  "data": {
    "id": "booking-uuid",
    "status": "requested",
    "booking_date": "2026-12-20",
    "start_time": "10:00:00"
  }
}
```

The actual response must match the implemented API response format.

Document each response field and its data type.

---

## 10. Error Documentation

Document expected errors for every endpoint.

Common HTTP status codes:

| Status | Meaning |
|---|---|
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 409 | Business conflict |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

Example:

```json
{
  "success": false,
  "message": "The selected time slot is unavailable.",
  "errors": {
    "booking": [
      "The selected staff member already has a booking."
    ]
  }
}
```

Document validation errors and business-rule errors separately where practical.

---

## 11. Booking API Documentation

Booking APIs require detailed documentation because they implement critical business workflows.

Recommended endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/bookings/` | List authorized bookings |
| POST | `/bookings/` | Create booking |
| GET | `/bookings/{id}/` | Retrieve booking |
| PATCH | `/bookings/{id}/` | Update permitted booking fields |
| POST | `/bookings/{id}/confirm/` | Confirm booking |
| POST | `/bookings/{id}/cancel/` | Cancel booking |
| POST | `/bookings/{id}/reschedule/` | Reschedule booking |
| POST | `/bookings/{id}/complete/` | Mark booking completed |

Document the allowed roles and status transitions for every action.

Do not expose unrestricted status updates if they could bypass booking business rules.

---

## 12. Availability API Documentation

Recommended endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/availability/` | Retrieve available slots |
| GET | `/availability/staff/` | Retrieve staff availability |
| GET | `/availability/calendar/` | Retrieve calendar data |
| GET | `/availability/working-hours/` | Retrieve working hours |

Document query parameters such as:

- Business ID.
- Service ID.
- Staff ID.
- Date.
- Date range.
- Business location.

Explain how service duration, working hours, existing bookings, time off, and timezone affect available slots.

---

## 13. API Versioning

Use URL-based versioning.

Example:

```text
/api/v1/bookings/
/api/v2/bookings/
```

Rules:

- Avoid breaking existing client applications.
- Introduce a new version for significant incompatible changes.
- Document deprecated endpoints.
- Communicate migration timelines.
- Remove deprecated versions only after the agreed support period.

The initial Pellora release should use `v1`.

---

## 14. OpenAPI Schema Generation

Use drf-spectacular annotations to improve API documentation.

Example:

```python
from drf_spectacular.utils import extend_schema
from rest_framework.views import APIView
from rest_framework.response import Response


class BookingListView(APIView):

    @extend_schema(
        summary="List bookings",
        description=(
            "Returns bookings accessible "
            "to the authenticated user."
        ),
        responses={200: dict},
    )
    def get(self, request):
        return Response({})
```

Use appropriate serializers for request and response schemas rather than generic response definitions in production code.

Generate the schema:

```bash
python manage.py spectacular \
    --file schema.yml
```

Validate the schema:

```bash
python manage.py spectacular \
    --file schema.yml \
    --validate
```

Review schema changes when API contracts change.

---

## 15. Frontend and Mobile API Consumption

Both client applications consume the same backend API.

### Angular

Repository: `pellora-front`

Recommended API integration:

- Centralized HTTP services.
- Angular HttpClient.
- Authentication interceptor.
- Centralized error handling.
- Typed request and response models.
- Environment-specific API base URLs.

### Flutter

Repository: `pellora-app`

Recommended API integration:

- Centralized API client.
- Dio or another HTTP client.
- JWT authentication handling.
- Centralized error handling.
- Typed request and response models.
- Environment-specific API base URLs.

Client applications should follow the published API contract rather than duplicating backend business rules.

---

## 16. API Contract Management

Treat the OpenAPI schema as the API contract.

When changing an endpoint:

1. Update the backend implementation.
2. Update serializers and validation.
3. Update OpenAPI documentation.
4. Generate the schema.
5. Review schema differences.
6. Run API tests.
7. Communicate breaking changes.
8. Update Angular and Flutter integration where necessary.

Do not silently change response fields or data types used by existing clients.

---

## 17. API Documentation Security

Follow these rules:

- Never expose credentials in examples.
- Never publish real customer information.
- Never include production tokens.
- Restrict sensitive administrative endpoint documentation where appropriate.
- Use HTTPS outside local development.
- Avoid exposing internal implementation details.
- Apply authentication to protected schema or documentation endpoints when necessary.

Public API documentation should describe only functionality intended for external consumption.

---

## 18. API Documentation Maintenance

Update documentation whenever:

- An endpoint is added.
- An endpoint is removed.
- A request field changes.
- A response field changes.
- A permission changes.
- A business rule changes.
- A validation rule changes.
- An API version changes.

The API schema should be reviewed as part of the pull request process.

---

## 19. API Documentation Checklist

### Endpoint Documentation

- [ ] Endpoint name is clear.
- [ ] HTTP method is correct.
- [ ] URL path is documented.
- [ ] Authentication is specified.
- [ ] Permissions are specified.
- [ ] Request fields are documented.
- [ ] Response fields are documented.
- [ ] Error responses are documented.
- [ ] Business rules are explained.

### Schema Validation

- [ ] OpenAPI schema generates successfully.
- [ ] Schema validation passes.
- [ ] Request and response schemas are accurate.
- [ ] Authentication scheme is documented.
- [ ] Deprecated endpoints are identified.

### Client Integration

- [ ] Angular API integration is updated.
- [ ] Flutter API integration is updated when applicable.
- [ ] Client models match the API contract.
- [ ] Breaking changes are communicated.

---

## 20. Final Guidelines

- Use OpenAPI as the API contract.
- Generate documentation with drf-spectacular.
- Document every public endpoint.
- Keep request and response schemas accurate.
- Explain authentication and permissions.
- Document booking and availability business rules.
- Maintain API version compatibility.
- Review schema changes in pull requests.
- Keep Angular and Flutter API integrations synchronized.