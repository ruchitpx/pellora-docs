# API Changelog

## 1. Purpose

This document defines the API changelog and change-management standards for Pellora.

The API changelog records meaningful changes to the REST API so backend, frontend, mobile, QA, and other stakeholders can understand how the API evolves.

It helps:

- Track API changes over time.
- Communicate new endpoints and features.
- Identify breaking changes.
- Coordinate backend and client releases.
- Track deprecated functionality.
- Maintain API compatibility.
- Support debugging and release reviews.
- Provide historical records of API behavior.

The changelog should be maintained in the backend repository and made available to developers working on the Angular and Flutter applications.

## 2. Changelog location

Recommended location:

```text
pellora-back/
└── docs/
    └── api/
        └── CHANGELOG.md
```

Alternatively, the API changelog may be maintained in the central documentation repository:

```text
pellora-docs/
└── technical/
    └── api/
        └── api-changelog.md
```

The project should choose one authoritative location to avoid maintaining conflicting copies.

This document defines the changelog policy. The actual changelog entries should be maintained in the selected location.

## 3. Changelog principles

Pellora's API changelog should follow these principles:

1. Record meaningful API changes.
2. Use chronological entries.
3. Identify the affected API version.
4. Clearly distinguish breaking and non-breaking changes.
5. Include migration guidance where required.
6. Mention affected clients when known.
7. Record deprecation and removal timelines.
8. Link changes to relevant pull requests or releases where available.
9. Avoid documenting internal changes that do not affect API consumers.
10. Keep entries concise and understandable.

The changelog should describe externally observable API behavior rather than every internal code modification.

## 4. Changelog format

Use Markdown with a consistent structure.

Recommended format:

```markdown
# API Changelog

All notable API changes are documented here.

## [1.2.0] - YYYY-MM-DD

### Added
- Added a new provider discovery endpoint.

### Changed
- Updated availability response metadata.

### Deprecated
- Deprecated an older filtering parameter.

### Fixed
- Fixed booking validation for overlapping time slots.

### Security
- Improved authorization checks for provider resources.
```

The version and date should represent the actual release.

Do not create entries with placeholder dates in the published changelog.

## 5. Change categories

Use consistent categories to classify changes.

| Category | Description |
|---|---|
| Added | New API endpoints, fields, or capabilities |
| Changed | Changes to existing API behavior |
| Deprecated | Functionality scheduled for removal |
| Removed | Functionality removed from the API |
| Fixed | Bug fixes affecting API behavior |
| Security | Security-related changes |
| Performance | API performance improvements |

Not every release needs every category.

## 6. API versioning

Pellora uses URL-based API versioning.

Example:

```text
/api/v1/
```

The API version identifies the contract exposed to clients.

A changelog entry should identify the affected version.

Example:

```markdown
## [v1] - YYYY-MM-DD

### Added
- Added provider staff listing functionality.

### Fixed
- Fixed availability validation during booking creation.
```

The versioning policy should remain consistent with the actual API routing and release strategy.

## 7. Breaking changes

A breaking change may require modifications in Angular, Flutter, or other API consumers.

Examples:

- Removing an endpoint.
- Renaming an existing field.
- Changing a response field's data type.
- Changing a field from optional to required.
- Removing a supported enumeration value.
- Changing authentication requirements.
- Changing pagination behavior.
- Changing the meaning of an existing field.
- Removing a supported query parameter.
- Changing error response contracts in an incompatible way.

Breaking changes should be explicitly identified.

Example:

```markdown
### Breaking Changes

- The `start_date` query parameter has been replaced
  by `date_from` and `date_to`.
- Clients must update their availability requests.
```

Do not silently introduce breaking changes into an API version used by active clients.

## 8. Non-breaking changes

Examples of generally non-breaking changes include:

- Adding a new endpoint.
- Adding an optional request field.
- Adding a response field when clients tolerate unknown fields.
- Adding a new optional query parameter.
- Improving validation error messages without changing their structure.
- Improving performance without changing API semantics.

Compatibility must still be evaluated from the perspective of existing clients.

For example, adding a new enumeration value can break clients that use exhaustive enum handling.

## 9. Deprecation policy

Deprecation indicates that an API feature is still available but is planned for future removal.

A deprecation process should include:

1. Identify the functionality being deprecated.
2. Explain why the change is necessary.
3. Provide the replacement behavior.
4. Notify affected client developers.
5. Update API documentation.
6. Track client migration.
7. Announce the intended removal date when known.
8. Remove functionality through a controlled release.

Example:

```markdown
### Deprecated

- The `legacy_status` query parameter is deprecated.
- Use the `status` parameter instead.
- Existing functionality remains available during
  the announced migration period.
```

Deprecation timelines should be based on actual release planning rather than arbitrary dates.

## 10. API removal

Removing an endpoint or field requires additional coordination.

Before removal:

- Confirm that the functionality is no longer required.
- Identify Angular and Flutter dependencies.
- Review active application versions.
- Provide replacement functionality where appropriate.
- Update OpenAPI documentation.
- Communicate the removal.
- Add migration guidance.
- Verify that no supported client depends on the removed contract.

Where compatibility cannot be maintained, introduce a new API version or follow the project's approved migration strategy.

## 11. Security-related changes

Security changes should be documented when they affect API consumers or operational expectations.

Examples:

- Stronger authentication requirements.
- Changed token handling.
- New authorization restrictions.
- Rate-limit changes.
- Webhook signature requirements.
- Changes to file upload restrictions.
- Removal of insecure endpoints.
- Changes to sensitive response fields.

Do not publish sensitive vulnerability details before the issue is appropriately addressed.

Security changelog entries should describe the user-visible or developer-relevant impact without exposing exploit instructions or confidential information.

## 12. Booking API changes

Booking API changes require special attention because they affect customer commitments and provider schedules.

Important changes to document:

- Booking creation behavior.
- Booking status transitions.
- Booking cancellation.
- Booking rescheduling.
- Availability validation.
- Service duration calculation.
- Pricing behavior.
- Booking location types.
- Staff assignment rules.
- Concurrency protection.

Supported booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

Supported booking locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Any change to these values or their meaning should be evaluated for client compatibility and documented.

## 13. Authentication and permission changes

Authentication and authorization changes may require coordinated client updates.

Examples:

- Changes to login request fields.
- Changes to token refresh behavior.
- Changes to token expiration.
- New role-based permissions.
- Changes to provider ownership checks.
- New staff permissions.
- Additional administrative restrictions.

The changelog should describe:

- What changed.
- Which API version is affected.
- Whether client changes are required.
- Whether existing sessions are affected.
- Any migration or reauthentication steps.

Never include actual credentials or tokens in changelog entries.

## 14. Changelog entry example

The following is an illustrative example of a release entry.

```markdown
## [v1] - 2026-12-17

### Added
- Added provider staff listing support.
- Added notification unread-count endpoint.
- Added filtering by booking status.

### Changed
- Improved availability validation during booking creation.
- Updated booking error responses to use standardized codes.

### Fixed
- Fixed an issue involving overlapping staff bookings.
- Corrected timezone conversion for booking timestamps.

### Security
- Strengthened provider ownership validation.
- Improved authorization checks for private media access.
```

This example demonstrates formatting only. It does not claim these changes were implemented or released.

## 15. Pull request requirements

API-related pull requests should include changelog updates when they introduce meaningful changes to the external API contract.

Recommended pull request checklist:

- [ ] API change is described.
- [ ] Affected API version is identified.
- [ ] Breaking changes are identified.
- [ ] OpenAPI schema is updated.
- [ ] Backend tests are updated.
- [ ] Angular impact is reviewed.
- [ ] Flutter impact is reviewed.
- [ ] Migration guidance is included where necessary.
- [ ] Changelog entry is added.

Internal refactoring that does not change externally observable API behavior generally does not require a changelog entry.

## 16. Release coordination

API releases should be coordinated with dependent client applications.

Typical release sequence:

```mermaid
flowchart TD
    A["API Change Proposed"] --> B["Backend Implementation"]
    B --> C["API Tests"]
    C --> D["OpenAPI Validation"]
    D --> E["Changelog Update"]
    E --> F["Staging Deployment"]
    F --> G["Angular and Flutter Validation"]
    G --> H["Production Release"]
    H --> I["Release Verification"]
```

The sequence may vary depending on deployment requirements.

For backward-compatible changes, the backend may be deployed before clients begin using the new functionality.

For breaking changes, the backend and client migration must be coordinated.

## 17. Client compatibility

Pellora has multiple API consumers:

- Angular web application.
- Flutter mobile application.
- Administrative interfaces, where applicable.
- Authorized third-party consumers, if introduced in the future.

Changes should be reviewed against the supported client versions.

Consider:

- Existing mobile application versions.
- Users who have not updated their applications.
- Web deployments that may be released independently.
- Cached application assets.
- API response compatibility.
- Authentication lifecycle compatibility.

Do not assume all mobile users upgrade immediately after a release.

## 18. OpenAPI synchronization

The OpenAPI specification should reflect the released API contract.

When API changes are made:

1. Update the backend implementation.
2. Update serializers and schema annotations.
3. Generate the OpenAPI schema.
4. Validate the generated schema.
5. Review the schema diff.
6. Update relevant endpoint documentation.
7. Add a changelog entry when required.

Avoid maintaining an API changelog that describes functionality not present in the released API.

Refer to `openapi-and-swagger.md` for schema generation and validation standards.

## 19. Release references

Where available, changelog entries should link to relevant development records.

Useful references include:

- GitHub pull requests.
- GitHub issues.
- Backend releases.
- API schema changes.
- Deployment records.
- Client migration documentation.
- Security advisories.

Example:

```markdown
### Fixed
- Fixed availability validation for overlapping bookings.
  - Reference: PR #123
  - Affected API: v1
```

Use real references from the project repository.

Do not invent issue or pull request identifiers.

## 20. Changelog maintenance

The API changelog should be reviewed regularly.

Recommended responsibilities:

| Responsibility | Owner |
|---|---|
| Record API changes | Backend developer |
| Review breaking changes | Backend lead |
| Validate API documentation | Backend developer |
| Review client impact | Frontend and mobile developers |
| Coordinate release notes | Release owner |
| Approve security-related communication | Security owner |

These responsibilities may be assigned to the same person in a small development team.

## 21. API changelog checklist

### Change documentation

- [ ] Meaningful API changes are recorded.
- [ ] Entries use consistent categories.
- [ ] Dates and versions are accurate.
- [ ] Breaking changes are clearly identified.
- [ ] Migration instructions are provided where necessary.

### Compatibility

- [ ] Angular impact is reviewed.
- [ ] Flutter impact is reviewed.
- [ ] Supported client versions are considered.
- [ ] Deprecated functionality is tracked.
- [ ] Removal is coordinated.

### Documentation and release

- [ ] OpenAPI schema is updated.
- [ ] Endpoint documentation is synchronized.
- [ ] Pull request includes required changelog changes.
- [ ] Release notes are reviewed.
- [ ] Production release is verified.

## 22. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [API Versioning](api-versioning.md)
- [OpenAPI and Swagger](openapi-and-swagger.md)
- [API Testing](api-testing.md)
- [API Security](api-security.md)
- [Backend Development Workflow](../backend/backend-development-workflow.md)
- [Release Management](../devops/release-management.md)
- [CI/CD Pipeline](../devops/ci-cd-pipeline.md)

---

**Document status:** API changelog and change-management standards.

**Important:** This document defines how API changes should be recorded. Actual release history must be populated from verified backend changes and releases.