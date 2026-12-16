# API Versioning

## 1. Purpose

This document defines the API versioning strategy for Pellora.

API versioning allows the backend to evolve without unexpectedly breaking existing client applications.

Pellora has multiple API consumers:

- Angular web application.
- Flutter mobile application.
- Provider dashboard.
- Administrative interface.

These clients may not always be upgraded simultaneously.

A consistent versioning strategy helps maintain compatibility during backend and client releases.

## 2. Versioning principles

Pellora follows these principles:

1. Use explicit API versions.
2. Prefer backward-compatible changes.
3. Avoid unnecessary breaking changes.
4. Document changes between versions.
5. Support older clients for a defined period when required.
6. Coordinate API and client releases.
7. Deprecate endpoints through a controlled process.
8. Test supported versions.
9. Keep API contracts documented.
10. Remove old versions only after an approved migration.

## 3. Versioning strategy

Pellora uses URL-based API versioning.

Example:

```text
/api/v1/
```

A complete API URL may look like:

```text
https://api.example.com/api/v1/bookings/
```

When a breaking API change is introduced, a new version may be created:

```text
/api/v2/bookings/
```

The actual production hostname is environment-specific.

## 4. What requires a new API version?

A new major API version should be considered when a change breaks existing client expectations.

Examples include:

- Removing an existing field.
- Renaming a response field.
- Changing a field's data type.
- Changing required request fields.
- Changing authentication behavior incompatibly.
- Changing response structure incompatibly.
- Removing an endpoint.
- Changing business semantics in a way that existing clients cannot safely handle.

Example of a breaking change:

Version 1:

```json
{
  "id": 123,
  "status": "confirmed"
}
```

Version 2:

```json
{
  "booking_id": "123",
  "booking_status": {
    "code": "confirmed",
    "label": "Confirmed"
  }
}
```

Existing clients expecting `id` and a string-valued `status` would need changes.

## 5. Changes that normally do not require a new version

Backward-compatible changes may be introduced within an existing version.

Examples:

- Adding an optional response field.
- Adding a new independent endpoint.
- Adding an optional query parameter.
- Adding a new resource that does not change existing contracts.
- Improving internal performance without changing behavior.
- Fixing an implementation defect while preserving documented behavior.

However, adding new enumeration values can break clients that assume a fixed set of values.

For example, introducing a new booking status may require coordination even if the JSON structure remains unchanged.

Compatibility must be evaluated from the perspective of all supported clients.

## 6. API compatibility requirements

Pellora should maintain a clear compatibility contract.

### Request compatibility

Avoid changing:

- Required fields.
- Field names.
- Accepted data types.
- Authentication requirements.
- Validation semantics.

### Response compatibility

Avoid changing:

- Existing field names.
- Existing field types.
- Established status-code behavior.
- Pagination structures.
- Error response structures.
- Enumeration meanings.

### Business compatibility

Avoid silently changing the meaning of an operation.

For example, changing a booking cancellation operation so that it performs permanent deletion instead of a status transition would be a significant behavioral change.

## 7. Version management in Django REST Framework

Django REST Framework supports several API versioning approaches.

Pellora uses URL-path versioning as its intended approach.

Illustrative configuration:

```python
REST_FRAMEWORK = {
    "DEFAULT_VERSIONING_CLASS": (
        "rest_framework.versioning.URLPathVersioning"
    ),
    "DEFAULT_VERSION": "v1",
    "ALLOWED_VERSIONS": ["v1"],
    "VERSION_PARAM": "version",
}
```

Illustrative URL configuration:

```python
from django.urls import include, path

urlpatterns = [
    path(
        "api/<str:version>/",
        include("config.api_urls"),
    ),
]
```

A more explicit implementation may use separate URL configurations for each API version.

The final implementation should ensure that unsupported versions are rejected consistently.

## 8. API version organization

A versioned API may be organized as follows:

```text
pellora-back/
└── apps/
    └── api/
        ├── v1/
        │   ├── urls.py
        │   ├── serializers/
        │   ├── views/
        │   └── permissions/
        │
        └── v2/
            ├── urls.py
            ├── serializers/
            ├── views/
            └── permissions/
```

This is an illustrative structure.

Version-specific code should be introduced only when needed.

Avoid duplicating the entire business layer simply because a new API version exists.

Shared business logic should remain reusable where behavior is compatible.

## 9. API version lifecycle

Each API version should follow a defined lifecycle.

### 9.1 Development

The version is under active development.

Activities:

- Design API contracts.
- Implement endpoints.
- Create serializers.
- Add permissions.
- Write tests.
- Generate OpenAPI documentation.

### 9.2 Active

The version is available to supported clients.

Activities:

- Monitor usage.
- Fix defects.
- Maintain compatibility.
- Document changes.
- Support client integration.

### 9.3 Deprecated

The version is scheduled for retirement.

Activities:

- Announce the deprecation.
- Document replacement endpoints.
- Provide migration guidance.
- Notify affected client owners.
- Monitor remaining usage.
- Establish a retirement date.

### 9.4 Retired

The version is no longer supported.

Requests to retired endpoints should receive a predictable response, such as `410 Gone`, where appropriate.

The API retirement policy must be communicated before the change takes effect.

## 10. Deprecation policy

Before deprecating an endpoint or version:

1. Identify affected clients.
2. Confirm the replacement API.
3. Publish migration instructions.
4. Notify affected stakeholders.
5. Add deprecation information to documentation.
6. Monitor usage of the old version.
7. Confirm client migration.
8. Obtain approval for retirement.
9. Remove the old implementation.
10. Update API documentation and release notes.

The deprecation period should reflect client release cycles and operational requirements.

Flutter applications may remain installed on devices after a newer version becomes available, so mobile compatibility requires particular attention.

## 11. Deprecation response headers

HTTP response headers may communicate deprecation information.

Illustrative response:

```http
Deprecation: true
Sunset: Wed, 30 Jun 2027 00:00:00 GMT
Link: <https://docs.example.com/api/migrations/v1-to-v2>; rel="deprecation"
```

The dates and documentation URL are examples only.

Use consistent and standards-compatible header values in the actual implementation.

## 12. Angular client version compatibility

Angular applications are generally deployed centrally.

This allows Pellora to coordinate frontend releases with backend changes.

Guidelines:

- Update API services when contracts change.
- Validate response models.
- Coordinate breaking changes with backend deployment.
- Test staging against the intended API version.
- Avoid deploying incompatible frontend and backend versions.
- Keep environment configuration consistent.

The Angular application should use the configured API base URL and version.

## 13. Flutter client version compatibility

Flutter applications may remain installed on user devices for extended periods.

Therefore, the backend should consider older supported mobile application versions.

Guidelines:

- Maintain backward-compatible API behavior where practical.
- Document minimum supported application versions.
- Coordinate mobile releases with API changes.
- Avoid removing fields used by installed clients without a migration plan.
- Consider a controlled client upgrade requirement for critical security changes.
- Monitor older client versions where appropriate.

The API version and mobile application version are separate concepts.

For example:

```text
API version: v1
Mobile application version: 1.4.0
```

Changing the mobile application version does not automatically require changing the API version.

## 14. API version compatibility testing

Version compatibility must be tested before release.

Test scenarios should include:

- Existing client requests.
- New client requests.
- Older supported Flutter application versions.
- Angular application integration.
- Authentication behavior.
- Authorization behavior.
- Request validation.
- Response schemas.
- Error responses.
- Pagination.
- Booking workflows.
- Availability calculations.

OpenAPI schemas can be compared between releases to identify potential breaking changes.

Automated schema-diff checks may be added to CI.

## 15. API changelog

Maintain a changelog for API changes.

Each entry should include:

- Version.
- Release date.
- Change type.
- Affected endpoints.
- Description.
- Breaking changes.
- Migration instructions.
- Deprecation notices.

Example:

```markdown
## API v1 - Initial Release

### Added
- Authentication endpoints.
- User profile endpoints.
- Provider endpoints.
- Service endpoints.
- Availability endpoints.
- Booking endpoints.

### Notes
- Initial API contract.
- JWT authentication.
- JSON request and response format.
```

The changelog should be updated during API development and release preparation.

## 16. API version release checklist

### Planning

- [ ] API changes are reviewed.
- [ ] Breaking changes are identified.
- [ ] A versioning decision is documented.
- [ ] Affected clients are identified.
- [ ] Migration requirements are defined.

### Implementation

- [ ] Version routing is configured.
- [ ] Version-specific serializers are implemented where required.
- [ ] Permissions are validated.
- [ ] Shared business logic is reused appropriately.
- [ ] OpenAPI documentation is updated.
- [ ] Tests cover the new version.

### Client compatibility

- [ ] Angular compatibility is verified.
- [ ] Flutter compatibility is verified.
- [ ] Older supported clients are considered.
- [ ] Staging integration tests pass.
- [ ] Deployment order is documented.

### Deprecation and retirement

- [ ] Deprecation is communicated.
- [ ] Replacement endpoints are documented.
- [ ] Client migration is monitored.
- [ ] Retirement approval is obtained.
- [ ] Old version removal is tested.

## 17. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [OpenAPI and Swagger](openapi-and-swagger.md)
- [API Changelog](api-changelog.md)
- [Backend API Standards](../backend/api-standards.md)
- [Frontend API Integration](../frontend/api-integration.md)
- [Mobile API Integration](../mobile/api-integration.md)
- [Release Management](../devops/release-management.md)

---

**Document status:** API versioning and compatibility standard.

**Important:** URL-based versioning is the intended Pellora strategy. Actual supported versions, compatibility periods, deprecation dates, and retirement procedures must be established as the API evolves.