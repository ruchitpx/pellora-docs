# Release Management

## 1. Purpose

This document defines the release management process for Pellora.

Release management ensures that application changes are planned, tested, reviewed, deployed, and verified in a controlled and repeatable manner.

Pellora consists of four repositories:

- `pellora-back` — Django backend.
- `pellora-front` — Angular frontend.
- `pellora-app` — Flutter mobile application.
- `pellora-docs` — Project documentation.

Each repository may have its own release lifecycle, but releases must remain compatible with the overall platform architecture.

This document covers:

- Release strategy.
- Versioning.
- Release planning.
- Branch management.
- Release preparation.
- Build and testing requirements.
- Database migration coordination.
- Deployment.
- Release verification.
- Rollback.
- Hotfixes.
- Release communication.
- Release checklists.

---

## 2. Release Management Objectives

The release process should ensure:

1. Changes are reviewed before release.
2. Automated tests pass.
3. Application versions are traceable.
4. Backend and frontend changes remain compatible.
5. Database migrations are applied safely.
6. Production deployments are controlled.
7. Releases can be verified after deployment.
8. Failed releases can be recovered.
9. Release history is maintained.
10. Mobile releases follow platform-specific requirements.

---

## 3. Release Types

Pellora may use several release types.

| Release Type | Description | Example |
|---|---|---|
| Major | Significant functionality or breaking changes | `2.0.0` |
| Minor | Backward-compatible functionality | `1.3.0` |
| Patch | Backward-compatible fixes | `1.2.1` |
| Hotfix | Urgent production correction | `1.2.2` |
| Pre-release | Testing release | `1.3.0-rc.1` |

The project should use Semantic Versioning where applicable.

---

## 4. Semantic Versioning

Use the following version format:

```text
MAJOR.MINOR.PATCH
```

### 4.1 Major Version

Increment the major version when introducing incompatible changes.

Example:

```text
1.5.2 → 2.0.0
```

Possible reasons:

- Breaking API changes.
- Major architectural changes.
- Incompatible configuration changes.
- Removal of deprecated functionality.

### 4.2 Minor Version

Increment the minor version when adding backward-compatible functionality.

Example:

```text
1.5.2 → 1.6.0
```

Possible reasons:

- New booking features.
- New provider dashboard capabilities.
- Additional API endpoints.
- New integrations.

### 4.3 Patch Version

Increment the patch version for backward-compatible fixes.

Example:

```text
1.5.2 → 1.5.3
```

Possible reasons:

- Bug fixes.
- Security fixes.
- Performance improvements.
- Minor internal corrections.

### 4.4 Pre-release Versions

Examples:

```text
1.4.0-alpha.1
1.4.0-beta.1
1.4.0-rc.1
```

These versions identify builds intended for development, testing, or release validation.

---

## 5. Repository Release Strategy

Each repository should maintain its own version information.

| Repository | Release Artifact |
|---|---|
| `pellora-back` | Backend application release |
| `pellora-front` | Angular web release |
| `pellora-app` | Android/iOS application release |
| `pellora-docs` | Documentation revision or release |

### 5.1 Independent Releases

The backend, frontend, and mobile application do not always need to be released together.

For example:

- A documentation update may not require an application deployment.
- An Angular UI correction may not require a backend release.
- A backend bug fix may not require a new mobile application version if the API contract remains compatible.

### 5.2 Coordinated Releases

Coordinated releases are necessary when multiple applications depend on related changes.

Examples:

- A new API endpoint required by the frontend.
- A new booking response field required by mobile.
- An authentication contract change.
- A database schema change affecting multiple services.

Compatibility must be verified before deployment.

---

## 6. Release Environments

Pellora uses separate environments for development, testing, staging, and production.

| Environment | Purpose |
|---|---|
| Local | Individual development |
| Development | Shared integration |
| Testing | Automated verification |
| Staging | Release validation |
| Production | Live application |

### 6.1 Development

Developers implement and test changes locally.

### 6.2 Testing

Automated tests validate application behavior.

### 6.3 Staging

Staging should closely resemble production configuration and deployment behavior.

Use staging to validate:

- Application builds.
- Database migrations.
- API integration.
- Authentication.
- Booking workflows.
- Notifications.
- Deployment configuration.

### 6.4 Production

Production releases should be deployed only after the required approval and verification steps.

---

## 7. Branching Strategy

Pellora should use a simple Git branching strategy.

Recommended branches:

```text
main
develop
feature/*
bugfix/*
release/*
hotfix/*
```

### 7.1 Main Branch

`main` contains production-ready code.

Rules:

- Protect the branch.
- Require pull request reviews where appropriate.
- Require CI checks.
- Do not commit unfinished work directly.

### 7.2 Develop Branch

`develop` contains changes intended for the next release.

It is the integration branch when this branching strategy is adopted.

### 7.3 Feature Branches

Naming examples:

```text
feature/customer-booking
feature/provider-dashboard
feature/booking-reminders
```

### 7.4 Bugfix Branches

Naming examples:

```text
bugfix/booking-validation
bugfix/login-error
bugfix/availability-calculation
```

### 7.5 Release Branches

Naming examples:

```text
release/1.2.0
release/1.3.0
```

Release branches are used for final testing and release preparation.

### 7.6 Hotfix Branches

Naming examples:

```text
hotfix/booking-creation-failure
hotfix/authentication-security-fix
```

Hotfixes address urgent production issues.

The branching strategy may be simplified for a small team, but branch protection and review requirements should remain appropriate to the project's risk.

---

## 8. Release Planning

Each release should have a defined scope.

### 8.1 Release Scope

Identify:

- New features.
- Bug fixes.
- Security improvements.
- Database changes.
- API changes.
- Configuration changes.
- Infrastructure changes.
- Documentation updates.

### 8.2 Release Planning Checklist

- [ ] Release objectives are defined.
- [ ] Included issues are identified.
- [ ] Dependencies are reviewed.
- [ ] Breaking changes are identified.
- [ ] Database migration impact is reviewed.
- [ ] Testing requirements are defined.
- [ ] Deployment requirements are identified.
- [ ] Rollback or recovery strategy is documented.

### 8.3 Release Freeze

For important releases, temporarily restrict unrelated changes.

This reduces the risk of introducing untested changes during final validation.

---

## 9. Release Preparation

Before creating a release, verify that the implementation is complete.

### 9.1 Code Review

Review:

- Business logic.
- API compatibility.
- Database changes.
- Authentication and authorization.
- Error handling.
- Performance.
- Security.
- Logging.
- Documentation.

### 9.2 Testing

Required tests depend on the changes included.

Typical checks include:

**Backend**
- Django tests.
- pytest tests.
- API tests.
- Database constraint tests.
- Permission tests.

**Frontend**
- Angular unit tests.
- Component tests.
- Build verification.
- Playwright end-to-end tests.

**Mobile**
- Flutter unit tests.
- Widget tests.
- Integration tests.
- Android build verification.
- iOS build verification where applicable.

### 9.3 Quality Checks

- [ ] Linting passes.
- [ ] Formatting checks pass.
- [ ] Automated tests pass.
- [ ] Security checks pass.
- [ ] Production build succeeds.
- [ ] Dependencies are reviewed.
- [ ] No unintended debug configuration remains.

---

## 10. Release Versioning

Release versions should be consistent across release artifacts.

### 10.1 Backend

Maintain a backend version identifier.

Example:

```text
1.2.0
```

The version may be exposed through a controlled API endpoint or application metadata.

### 10.2 Angular Frontend

Maintain the frontend version through the project's package and build configuration.

Example:

```json
{
  "version": "1.2.0"
}
```

### 10.3 Flutter Mobile

Flutter uses version information in `pubspec.yaml`.

Example:

```yaml
version: 1.2.0+10
```

Where:

- `1.2.0` is the user-facing version.
- `10` is the build number.

Android and iOS have platform-specific versioning requirements.

### 10.4 Release Metadata

Record:

- Application version.
- Build number.
- Git commit.
- Release date.
- Environment.
- Deployment status.

This information helps identify which code is running in each environment.

---

## 11. Release Tags

Git tags identify specific source code versions.

Example:

```bash
git tag -a v1.2.0 -m "Pellora release 1.2.0"
```

Push the tag:

```bash
git push origin v1.2.0
```

### 11.1 Tagging Rules

- Use annotated tags for releases.
- Use consistent version formats.
- Tag the correct commit.
- Do not reuse released version tags.
- Protect release tags where supported.
- Maintain release history.

Each repository may maintain its own release tags.

---

## 12. Build and Artifact Management

A release should use identifiable build artifacts.

### 12.1 Backend Artifact

Possible artifacts:

- Container image.
- Application package.
- Deployment bundle.

### 12.2 Frontend Artifact

The Angular production build produces static application assets.

These assets should be associated with the release version and commit.

### 12.3 Mobile Artifact

Mobile release artifacts include:

- Android App Bundle (`.aab`).
- Android APK when needed for testing.
- iOS application archive (`.ipa`).

### 12.4 Artifact Rules

- Associate artifacts with Git commits.
- Use reproducible build processes where practical.
- Keep release artifacts protected.
- Avoid manually modifying built artifacts.
- Record artifact identifiers.
- Retain artifacts according to the release policy.

---

## 13. Database Migration Coordination

Database migrations require special release planning.

The backend owns the database schema through Django migrations.

### 13.1 Migration Review

Before deployment, review:

- Schema changes.
- Data migration logic.
- Table locking behavior.
- Index creation.
- Data transformation requirements.
- Expected migration duration.
- Application compatibility.

### 13.2 Deployment Order

For backward-compatible changes, a typical sequence is:

1. Apply an additive database migration.
2. Deploy compatible backend code.
3. Deploy dependent frontend or mobile changes.
4. Validate functionality.
5. Remove obsolete schema elements in a later release.

The exact order depends on the API and schema dependencies.

### 13.3 Migration Safety

- Test migrations in staging.
- Back up data when appropriate.
- Prefer expand-and-contract changes.
- Avoid destructive migrations during active usage without planning.
- Do not assume application rollback reverses database migrations.

Refer to the database operations documentation for detailed procedures.

---

## 14. API Compatibility

Pellora uses one Django REST API for Angular and Flutter.

API compatibility must be considered before every release.

### 14.1 Backward-Compatible Changes

Examples:

- Adding optional response fields.
- Adding new endpoints.
- Adding optional request parameters.
- Adding new functionality without changing existing behavior.

### 14.2 Breaking Changes

Examples:

- Removing response fields.
- Renaming API properties.
- Changing authentication requirements.
- Changing request formats.
- Changing existing endpoint behavior.

### 14.3 Compatibility Rules

- Avoid unnecessary breaking changes.
- Communicate API changes.
- Update OpenAPI documentation.
- Test Angular and Flutter integrations.
- Use versioned APIs when required.
- Provide a migration period for incompatible changes.

The backend remains the source of truth for booking rules, availability, authorization, and status transitions.

---

## 15. Standard Release Workflow

The following process represents the recommended release lifecycle.

```mermaid
flowchart TD
    A["Release Planning"] --> B["Code Complete"]
    B --> C["Code Review"]
    C --> D["Automated Tests"]
    D --> E{"Checks Passed?"}
    E -->|No| F["Fix Issues"]
    F --> C
    E -->|Yes| G["Create Release Candidate"]
    G --> H["Deploy to Staging"]
    H --> I["Staging Validation"]
    I --> J{"Approved?"}
    J -->|No| F
    J -->|Yes| K["Production Approval"]
    K --> L["Production Deployment"]
    L --> M["Post-Deployment Verification"]
    M --> N{"Healthy?"}
    N -->|No| O["Rollback or Recovery"]
    N -->|Yes| P["Publish Release"]
```

### 15.1 Step 1: Planning

Define release scope and dependencies.

### 15.2 Step 2: Development Completion

Complete implementation and code review.

### 15.3 Step 3: Automated Validation

Run all required CI checks.

### 15.4 Step 4: Release Candidate

Create a candidate build and identify its commit.

### 15.5 Step 5: Staging Deployment

Deploy the candidate to staging.

### 15.6 Step 6: Staging Validation

Verify important workflows and integrations.

### 15.7 Step 7: Production Approval

Obtain the required approval.

### 15.8 Step 8: Production Deployment

Deploy using the approved CI/CD process.

### 15.9 Step 9: Verification

Check application health, error rates, and critical workflows.

### 15.10 Step 10: Release Publication

Record the final version and publish release notes.

---

## 16. Production Deployment Strategy

Production deployment should minimize service disruption.

The deployment approach depends on the selected hosting platform.

Possible strategies include:

| Strategy | Description |
|---|---|
| Rolling deployment | Gradually replaces running instances |
| Blue-green deployment | Switches traffic between two environments |
| Canary deployment | Releases to a limited portion of traffic |
| Standard deployment | Replaces the current application version |

Not every strategy is necessary during the initial Pellora launch.

Choose a deployment strategy according to infrastructure complexity and operational requirements.

### 16.1 Deployment Requirements

- Verified build artifacts.
- Approved release version.
- Reviewed configuration.
- Required database migrations.
- Backup availability where appropriate.
- Health checks.
- Monitoring access.
- Recovery plan.

---

## 17. Post-Deployment Verification

A successful deployment command does not guarantee that the application works correctly.

Verify the deployed release.

### 17.1 Backend

- [ ] Backend process is running.
- [ ] Health endpoint responds.
- [ ] Database connection works.
- [ ] Required migrations are applied.
- [ ] Authentication works.
- [ ] API requests succeed.
- [ ] No critical exceptions appear in logs.

### 17.2 Frontend

- [ ] Application loads.
- [ ] Static assets load successfully.
- [ ] Routing works.
- [ ] API integration works.
- [ ] Authentication works.
- [ ] Important pages render correctly.

### 17.3 Mobile

For a mobile release:

- [ ] Release artifact is generated.
- [ ] Application installs successfully.
- [ ] Application starts.
- [ ] Authentication works.
- [ ] API integration works.
- [ ] Booking workflows work.
- [ ] Push notifications work where configured.

### 17.4 Business Workflows

Validate critical Pellora operations:

- Customer authentication.
- Provider discovery.
- Service selection.
- Availability lookup.
- Booking creation.
- Booking confirmation.
- Booking cancellation.
- Provider booking management.

Verify that booking status transitions follow backend business rules.

---

## 18. Rollback Strategy

Rollback restores a previously working application release when a new release causes serious problems.

### 18.1 Rollback Triggers

Consider rollback when:

- Production application is unavailable.
- Critical booking workflows fail.
- Authentication is broken.
- Error rates increase significantly.
- Performance becomes unacceptable.
- A serious security issue is introduced.

### 18.2 Application Rollback

Typical rollback process:

1. Identify the affected release.
2. Identify the last known good release.
3. Verify compatibility with the current database schema.
4. Redeploy the previous application artifact.
5. Run health checks.
6. Validate critical workflows.
7. Monitor the recovered service.

### 18.3 Database Considerations

Application rollback does not automatically reverse database migrations.

Prefer backward-compatible migrations.

If a migration caused data corruption or irreversible changes, follow the database recovery procedure.

Do not automatically restore an entire database for every failed deployment.

### 18.4 Rollback Documentation

Record:

- Failed release version.
- Previous working version.
- Reason for rollback.
- Actions performed.
- Database impact.
- Verification results.

---

## 19. Hotfix Management

Hotfixes address urgent production issues.

Examples:

- Booking creation failure.
- Authentication vulnerability.
- Incorrect booking availability.
- Critical payment workflow failure.
- Production application crash.

### 19.1 Hotfix Workflow

1. Identify the production issue.
2. Create a hotfix branch from the affected production release.
3. Implement the smallest safe correction.
4. Add or update tests.
5. Review the change.
6. Run CI checks.
7. Deploy to staging where practical.
8. Approve production deployment.
9. Deploy the hotfix.
10. Verify the fix.
11. Merge the change back into active development branches.

### 19.2 Hotfix Rules

- Keep the scope limited.
- Do not bypass essential security checks.
- Include regression tests.
- Record the production issue.
- Verify related application workflows.
- Communicate the deployment.

---

## 20. Release Notes

Every production release should have release notes.

Release notes should explain what changed.

### 20.1 Release Note Structure

```markdown
# Pellora Release 1.2.0

Release date: YYYY-MM-DD

## New Features
- Added customer booking history.

## Improvements
- Improved provider availability search.

## Bug Fixes
- Fixed booking validation issue.

## Security
- Updated authentication handling.

## Technical Changes
- Added database index for booking queries.

## Known Issues
- None currently identified.
```

### 20.2 Release Note Guidelines

- Use clear language.
- Mention important user-facing changes.
- Document breaking changes.
- Mention important configuration changes.
- Identify known issues.
- Avoid exposing sensitive implementation details.

---

## 21. Release Communication

Release information should be communicated to relevant stakeholders.

Potential audiences:

- Development team.
- Product team.
- Operations team.
- Providers.
- Customers.

### 21.1 Internal Communication

Include:

- Release version.
- Deployment date.
- Changes included.
- Known issues.
- Deployment status.
- Rollback status if applicable.

### 21.2 Customer Communication

Customer-facing communication should focus on meaningful improvements.

Do not expose internal infrastructure details unnecessarily.

---

## 22. Mobile Release Management

Flutter mobile releases have additional requirements.

### 22.1 Android Releases

Android distribution may use Google Play.

Release preparation includes:

- Application version.
- Build number.
- Signing configuration.
- Release App Bundle.
- App permissions review.
- Device compatibility checks.
- Store listing updates when necessary.

### 22.2 iOS Releases

iOS distribution may use Apple's App Store distribution process.

Requirements include:

- Application version.
- Build number.
- Signing certificates.
- Provisioning profiles.
- Release archive.
- App permissions review.
- Device compatibility checks.
- App Store submission requirements.

iOS release builds require macOS and Xcode.

### 22.3 Mobile Rollout

Where supported, use staged or phased rollout.

Monitor:

- Crash reports.
- Application startup failures.
- API compatibility.
- User feedback.
- Version adoption.

Mobile releases cannot always be rolled back as quickly as backend deployments. Maintain backend compatibility with supported application versions.

---

## 23. Release Records

Maintain a release history for each repository.

Recommended information:

| Field | Description |
|---|---|
| Version | Release version |
| Repository | Released application |
| Git commit | Source code identifier |
| Release date | Publication date |
| Environment | Target environment |
| Artifact | Build identifier |
| Deployment status | Success or failure |
| Migration | Database changes |
| Notes | Important release information |

Release records improve traceability and incident investigation.

---

## 24. Release Management Checklist

### Planning

- [ ] Release scope is approved.
- [ ] Dependencies are identified.
- [ ] API compatibility is reviewed.
- [ ] Database changes are reviewed.
- [ ] Release version is selected.

### Preparation

- [ ] Code review is complete.
- [ ] Automated tests pass.
- [ ] Linting and formatting checks pass.
- [ ] Security checks pass.
- [ ] Production builds succeed.
- [ ] Release notes are prepared.

### Staging

- [ ] Candidate deployed successfully.
- [ ] Database migrations validated.
- [ ] Authentication verified.
- [ ] Booking workflows tested.
- [ ] Integrations verified.
- [ ] Monitoring checked.

### Production

- [ ] Production approval obtained.
- [ ] Required backups are available.
- [ ] Deployment completed.
- [ ] Health checks pass.
- [ ] Critical workflows verified.
- [ ] Error rates reviewed.
- [ ] Release record updated.

### Recovery

- [ ] Previous release artifact is available.
- [ ] Rollback procedure is documented.
- [ ] Database compatibility is reviewed.
- [ ] Recovery responsibilities are clear.

---

## 25. Related Documentation

- [GitHub Actions](github-actions.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Backend Deployment](backend-deployment.md)
- [Frontend Deployment](frontend-deployment.md)
- [Database Operations](database-operations.md)
- [Secrets Management](secrets-management.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Backup and Recovery](backup-and-recovery.md)
- [Disaster Recovery](disaster-recovery.md)
- [Backend Development Workflow](../backend/backend-development-workflow.md)
- [Frontend Development Workflow](../frontend/frontend-development-workflow.md)
- [Mobile Development Workflow](../mobile/mobile-development-workflow.md)