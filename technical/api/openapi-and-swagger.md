# OpenAPI and Swagger

## 1. Purpose

This document defines the standards for generating, maintaining, and publishing Pellora's API documentation using OpenAPI and Swagger UI.

API documentation helps:

- Frontend developers understand available endpoints.
- Flutter developers integrate mobile functionality.
- Backend developers maintain consistent API contracts.
- QA engineers prepare API test cases.
- Developers inspect request and response structures.
- Teams identify breaking API changes.
- New contributors understand backend capabilities.

Pellora uses Django REST Framework with `drf-spectacular` as the proposed OpenAPI schema-generation solution.

## 2. Documentation architecture

Pellora has one centralized backend API consumed by multiple clients.

```mermaid id="w3v9kc"
flowchart TD
    A["Django REST Framework"] --> B["API Views and Serializers"]
    B --> C["drf-spectacular"]
    C --> D["OpenAPI Schema"]
    D --> E["Swagger UI"]
    D --> F["ReDoc"]
    D --> G["Angular API Integration"]
    D --> H["Flutter API Integration"]
    D --> I["API Testing"]
```

The OpenAPI specification describes the API contract.

Swagger UI provides an interactive interface for exploring and testing documented endpoints.

ReDoc is another possible documentation interface for the same OpenAPI schema.

## 3. Technology stack

| Technology | Purpose |
|---|---|
| Django | Backend framework |
| Django REST Framework | REST API implementation |
| drf-spectacular | OpenAPI schema generation |
| OpenAPI | Machine-readable API specification |
| Swagger UI | Interactive API documentation |
| ReDoc | Alternative API documentation interface |
| pytest | Backend API tests |

The specific documentation UI configuration should be maintained centrally in the backend repository.

## 4. OpenAPI overview

OpenAPI is a standard format for describing HTTP APIs.

An OpenAPI document describes:

- API metadata.
- Available endpoints.
- HTTP methods.
- Path parameters.
- Query parameters.
- Request bodies.
- Response schemas.
- HTTP status codes.
- Authentication requirements.
- Reusable data models.
- Error responses.

Example:

```yaml
openapi: 3.0.3

info:
  title: Pellora API
  version: 1.0.0
  description: REST API for the Pellora platform.

paths:
  /api/v1/services/:
    get:
      summary: List services
      responses:
        "200":
          description: Services retrieved successfully.
```

This is a simplified example. The generated schema should reflect the actual Django REST Framework implementation.

## 5. API metadata

The OpenAPI document should contain meaningful project metadata.

Recommended metadata:

| Field | Value |
|---|---|
| Title | Pellora API |
| Description | REST API for beauty, grooming, and wellness bookings |
| Version | Current API version |
| Contact | Maintained project contact |
| License | Configured according to project licensing |
| Servers | Local, staging, and production environments |

Illustrative server configuration:

```yaml
servers:
  - url: http://localhost:8000
    description: Local development

  - url: https://staging-api.example.com
    description: Staging

  - url: https://api.example.com
    description: Production
```

The staging and production hostnames are placeholders until deployment infrastructure is finalized.

## 6. Installing drf-spectacular

Install the package in the backend repository:

```bash
pip install drf-spectacular
```

Add it to the project's dependency management configuration so development and deployment environments use consistent versions.

For example:

```text
drf-spectacular
```

The actual version should be pinned according to the project's dependency-management policy.

## 7. Django configuration

Add `drf_spectacular` to `INSTALLED_APPS`.

```python
INSTALLED_APPS = [
    # Django applications
    "rest_framework",
    "drf_spectacular",
]
```

Configure the schema class:

```python
REST_FRAMEWORK = {
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
}
```

Configure API metadata:

```python
SPECTACULAR_SETTINGS = {
    "TITLE": "Pellora API",
    "DESCRIPTION": (
        "REST API for the Pellora beauty, grooming, "
        "and wellness booking platform."
    ),
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
}
```

The version shown here is an example. It should be aligned with the actual published API version.

## 8. URL configuration

The backend should expose schema and documentation endpoints through Django URL configuration.

Illustrative configuration:

```python
from django.urls import path
from drf_spectacular.views import (
    SpectacularAPIView,
    SpectacularSwaggerView,
    SpectacularRedocView,
)

urlpatterns = [
    path(
        "api/schema/",
        SpectacularAPIView.as_view(),
        name="schema",
    ),
    path(
        "api/docs/",
        SpectacularSwaggerView.as_view(url_name="schema"),
        name="swagger-ui",
    ),
    path(
        "api/redoc/",
        SpectacularRedocView.as_view(url_name="schema"),
        name="redoc",
    ),
]
```

Resulting local URLs:

```text
http://localhost:8000/api/schema/
http://localhost:8000/api/docs/
http://localhost:8000/api/redoc/
```

The exact routes may differ depending on the project's URL organization.

## 9. Swagger UI

Swagger UI provides an interactive interface for exploring API endpoints.

It allows developers to:

- Browse API resources.
- Inspect request parameters.
- View request schemas.
- Inspect response schemas.
- Review HTTP status codes.
- Understand authentication requirements.
- Execute requests against configured environments.

Example documentation sections:

```text
Pellora API
├── Authentication
├── Users
├── Providers
├── Staff
├── Services
├── Availability
├── Bookings
├── Notifications
├── Media
└── Administration
```

Endpoints should be grouped logically using tags.

Swagger UI should be treated as a development and integration tool, not as an administrative interface.

## 10. API endpoint documentation

Every endpoint should have meaningful documentation.

Recommended information:

| Field | Description |
|---|---|
| Summary | Short endpoint description |
| Description | Detailed behavior |
| Tag | Resource group |
| HTTP method | GET, POST, PATCH, DELETE, etc. |
| Path | Endpoint URL |
| Authentication | Required or optional |
| Permissions | Allowed user roles or ownership rules |
| Parameters | Path and query parameters |
| Request body | Expected input schema |
| Responses | Successful response schemas |
| Error responses | Possible failures |
| Examples | Representative requests and responses |

Documentation should describe actual endpoint behavior rather than intended future functionality.

## 11. Endpoint tags

Use consistent tags for API resource groups.

Recommended tags:

| Tag | Description |
|---|---|
| Authentication | Login, registration, token management |
| Users | Customer and account management |
| Providers | Provider profiles and business settings |
| Staff | Staff management |
| Services | Service catalog and pricing |
| Availability | Schedules and available slots |
| Bookings | Booking lifecycle operations |
| Notifications | Notification history and preferences |
| Media | File and image management |
| Administration | Platform administration |

Tags should remain stable to make the documentation easy to navigate.

## 12. Request schema documentation

Request schemas should clearly describe expected input.

Example:

```yaml
BookingCreateRequest:
  type: object
  required:
    - provider_id
    - service_id
    - start_time
    - location_type

  properties:
    provider_id:
      type: integer
      example: 100

    service_id:
      type: integer
      example: 501

    start_time:
      type: string
      format: date-time
      example: "2026-12-17T03:30:00Z"

    location_type:
      type: string
      enum:
        - at_provider
        - at_customer_home
        - at_event_venue
```

The actual schema should match the implemented serializer.

### Requirements

- Document required fields.
- Document optional fields.
- Include correct data types.
- Define supported enumeration values.
- Include field constraints.
- Explain nullable fields.
- Include representative examples.
- Avoid exposing server-managed fields as client input.

For booking creation, the backend should calculate authoritative price and duration rather than trusting client-submitted values.

## 13. Response schema documentation

Successful response schemas should describe the actual API response.

Example:

```yaml
BookingResponse:
  type: object
  properties:
    id:
      type: integer

    status:
      type: string
      enum:
        - requested
        - confirmed
        - completed
        - cancelled
        - no_show

    location_type:
      type: string
      enum:
        - at_provider
        - at_customer_home
        - at_event_venue

    start_time:
      type: string
      format: date-time

    price:
      type: string
      example: "1200.00"

    currency:
      type: string
      example: INR
```

Schemas should document:

- Field names.
- Data types.
- Required fields.
- Nullable fields.
- Enumeration values.
- Formats.
- Relationships.
- Response examples.

## 14. Error response documentation

Error responses should follow Pellora's standard error structure.

Example:

```json
{
  "success": false,
  "error": {
    "code": "slot_unavailable",
    "message": "The selected time slot is no longer available."
  }
}
```

Document relevant status codes for each endpoint.

Common errors include:

- `400` — Invalid request.
- `401` — Authentication required.
- `403` — Permission denied.
- `404` — Resource not found.
- `409` — Resource or business conflict.
- `413` — Upload too large.
- `415` — Unsupported media type.
- `429` — Rate limit exceeded.
- `500` — Internal server error.
- `503` — Service unavailable.

Not every endpoint needs every possible error response.

Only document errors that can reasonably occur for that endpoint.

## 15. Authentication documentation

Pellora uses JWT authentication through Django REST Framework and Simple JWT.

OpenAPI should document the authentication scheme.

Illustrative OpenAPI configuration:

```yaml
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

An endpoint requiring authentication can reference the scheme.

Example:

```yaml
security:
  - BearerAuth: []
```

Public endpoints should explicitly document when authentication is not required.

Swagger UI should allow developers to supply test credentials in a controlled environment.

Never include real access tokens, refresh tokens, or credentials in the published specification.

## 16. Documenting permissions

Authentication and authorization are different.

An endpoint may require a valid token but still restrict access according to role, ownership, or business context.

Documentation should describe relevant permission requirements.

Examples:

| Resource | Access description |
|---|---|
| Customer bookings | Customer can access their own bookings |
| Provider bookings | Provider can access bookings belonging to their business |
| Staff records | Provider can manage authorized staff records |
| Platform administration | Restricted administrative roles |
| Public provider discovery | Public access to eligible provider information |

OpenAPI descriptions should explain important authorization rules.

The backend remains responsible for enforcing them.

## 17. Documenting query parameters

Collection endpoints should document supported pagination, filtering, searching, and ordering parameters.

Example:

```yaml
parameters:
  - name: page
    in: query
    required: false
    schema:
      type: integer
      minimum: 1

  - name: page_size
    in: query
    required: false
    schema:
      type: integer
      minimum: 1
      maximum: 100

  - name: status
    in: query
    required: false
    schema:
      type: string
      enum:
        - requested
        - confirmed
        - completed
        - cancelled
        - no_show
```

Document parameter defaults and restrictions.

The maximum page size in this example is illustrative and should match the configured API.

## 18. Documenting file uploads

Media endpoints should document multipart request schemas.

Example:

```yaml
requestBody:
  required: true
  content:
    multipart/form-data:
      schema:
        type: object
        properties:
          file:
            type: string
            format: binary
```

Documentation should specify:

- Accepted file formats.
- Maximum file size.
- Required metadata.
- Authentication requirements.
- Access permissions.
- Possible validation errors.

The actual accepted formats and limits must match backend validation.

## 19. Generating the OpenAPI schema

The schema should be generated from the current backend implementation.

A typical command is:

```bash
python manage.py spectacular \
  --file schema.yml \
  --validate
```

This generates an OpenAPI schema file and performs schema validation.

The generated file should be reviewed for:

- Missing endpoint documentation.
- Incorrect serializers.
- Missing response definitions.
- Incorrect authentication configuration.
- Inconsistent enumeration values.
- Duplicate operation identifiers.
- Invalid schema references.

Schema generation should be repeatable in local development and CI.

## 20. Schema validation in CI

OpenAPI validation should be included in the backend quality pipeline.

Recommended CI sequence:

1. Install backend dependencies.
2. Configure test settings.
3. Run Django system checks.
4. Run backend tests.
5. Generate the OpenAPI schema.
6. Validate the schema.
7. Fail the pipeline when validation errors occur.

Illustrative GitHub Actions command:

```yaml
- name: Validate OpenAPI schema
  run: |
    python manage.py spectacular \
      --file schema.yml \
      --validate
```

The pipeline should use the same relevant configuration as the application.

Schema validation does not replace endpoint integration tests.

## 21. API documentation environments

API documentation may be exposed differently across environments.

| Environment | Suggested behavior |
|---|---|
| Local development | Fully accessible to developers |
| Development | Available to authorized team members |
| Staging | Available for integration and QA |
| Production | Restricted or selectively published |

Production documentation should not unnecessarily expose internal administrative endpoints, sensitive implementation details, or unpublished functionality.

If the API specification is publicly published, it must contain only information intended for public consumption.

## 22. Keeping documentation synchronized

The OpenAPI schema must remain synchronized with the actual backend implementation.

Recommended practices:

- Generate schemas from current serializers and views.
- Document new endpoints during implementation.
- Update schemas when request or response contracts change.
- Review API documentation during pull requests.
- Validate schema changes in CI.
- Remove documentation for deleted endpoints.
- Document deprecated endpoints.
- Maintain accurate authentication and permission descriptions.

Avoid manually maintaining a separate API reference that can drift from the implementation.

## 23. Breaking changes and versioning

OpenAPI changes should be reviewed for compatibility.

Potential breaking changes:

- Removing an endpoint.
- Renaming a response field.
- Changing a field's data type.
- Making an optional field required.
- Removing an accepted enumeration value.
- Changing authentication requirements.
- Changing pagination behavior.
- Altering error response structure.

Compatible changes may include:

- Adding optional response fields.
- Adding new endpoints.
- Adding optional query parameters.
- Adding documented optional request fields.

Changes should follow Pellora's API versioning policy.

When necessary, introduce a new API version rather than silently breaking existing clients.

## 24. Angular and Flutter integration

The OpenAPI document can serve as a shared reference for both clients.

### Angular

Angular developers should use the specification to:

- Define TypeScript interfaces.
- Verify request payloads.
- Check response structures.
- Understand authentication.
- Implement error handling.
- Validate pagination and filters.

Generated TypeScript clients may be considered later if they improve maintainability.

### Flutter

Flutter developers should use the specification to:

- Define Dart models.
- Verify request payloads.
- Understand response types.
- Implement API service methods.
- Validate authentication requirements.
- Handle errors consistently.

Generated Dart clients may be considered if they fit the project's architecture.

Regardless of code generation, the backend remains the source of truth for API behavior.

## 25. Testing checklist

### Schema generation

- [ ] drf-spectacular is configured.
- [ ] OpenAPI schema generates successfully.
- [ ] Schema validation passes.
- [ ] API metadata is accurate.
- [ ] Server environments are documented.
- [ ] API version matches the implementation.

### Endpoint documentation

- [ ] All implemented endpoints are documented.
- [ ] Tags are consistent.
- [ ] HTTP methods are correct.
- [ ] Request schemas match serializers.
- [ ] Response schemas match actual responses.
- [ ] Query parameters are documented.
- [ ] Error responses are documented.
- [ ] Authentication requirements are accurate.
- [ ] Permissions are explained.

### Security

- [ ] No credentials appear in examples.
- [ ] Sensitive internal endpoints are appropriately restricted.
- [ ] Production documentation access is reviewed.
- [ ] Private implementation details are not unnecessarily exposed.
- [ ] Public schemas contain only intended information.

### CI and maintenance

- [ ] Schema validation runs in CI.
- [ ] Schema changes are reviewed.
- [ ] Breaking changes are identified.
- [ ] Deprecated endpoints are documented.
- [ ] Angular and Flutter contracts remain aligned.

## 26. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [API Versioning](api-versioning.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [Authentication Endpoints](authentication-endpoints.md)
- [Backend API Documentation](../backend/api-documentation.md)
- [Backend API Standards](../backend/api-standards.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

**Document status:** OpenAPI and Swagger documentation standards.

**Important:** `drf-spectacular`, Swagger UI, ReDoc, schema routes, and CI validation are the proposed API documentation approach. Final configuration must match the installed backend dependencies, actual endpoints, security policy, and deployment environments.