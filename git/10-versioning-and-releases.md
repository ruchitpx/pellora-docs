# Versioning and Releases

## 1. Purpose

This document defines the versioning and release management strategy for Pellora.

It establishes standards for:

- Version numbering.
- Git tags.
- Release branches.
- Release notes.
- Production releases.
- Hotfix releases.
- Cross-repository release coordination.
- Version compatibility.

The objective is to maintain traceable, predictable, and reliable releases across all Pellora repositories.

---

## 2. Pellora Repositories

Pellora maintains four independent repositories.

| Repository | Technology | Release Responsibility |
|---|---|---|
| `pellora-back` | Python, Django, DRF | Backend and API releases |
| `pellora-front` | Angular, TypeScript | Web application releases |
| `pellora-app` | Flutter, Dart | Mobile application releases |
| `pellora-docs` | Markdown | Documentation releases |

Each repository has its own versioning and release history.

**Important:** All repositories do not need to use the same version number.

For example:

```text
pellora-back   v1.2.0
pellora-front  v1.1.0
pellora-app    v1.0.0
pellora-docs   v1.3.0
```

These versions are independent and represent the release state of each repository.

---

## 3. Versioning Strategy

Pellora follows Semantic Versioning (SemVer) for repositories where versioned releases are applicable.

Format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
1.4.2
```

Where:

| Component | Meaning |
|---|---|
| MAJOR | Incompatible changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible fixes |

### 3.1 MAJOR Version

Increase the major version when introducing incompatible changes.

Examples:

- Breaking API changes.
- Removal of supported functionality.
- Incompatible configuration changes.
- Major architectural changes that require migration.

Example:

```text
1.4.2 -> 2.0.0
```

### 3.2 MINOR Version

Increase the minor version when adding backward-compatible functionality.

Examples:

- New API endpoints.
- New application features.
- New supported integrations.
- Additional optional configuration.

Example:

```text
1.4.2 -> 1.5.0
```

Reset PATCH to zero when increasing MINOR.

### 3.3 PATCH Version

Increase the patch version when delivering backward-compatible fixes.

Examples:

- Bug fixes.
- Security patches that preserve compatibility.
- Small performance improvements.
- Dependency updates without breaking behavior.

Example:

```text
1.4.2 -> 1.4.3
```

### 3.4 Pre-release Versions

Use pre-release identifiers when a version is not yet considered stable.

Examples:

```text
1.0.0-alpha.1
1.0.0-beta.1
1.0.0-rc.1
```

Common stages:

| Identifier | Meaning |
|---|---|
| `alpha` | Early development release |
| `beta` | Feature-complete testing release |
| `rc` | Release candidate |

A stable release removes the pre-release identifier.

Example:

```text
1.0.0-rc.1 -> 1.0.0
```

---

## 4. Initial Versioning Policy

During initial development, Pellora may use:

```text
0.x.y
```

Version `0.x.y` indicates that the project is still under initial development and its public interfaces may change.

Recommended initial progression:

```text
0.1.0
0.2.0
0.2.1
0.3.0
1.0.0
```

The first stable `1.0.0` release should be created when the relevant repository is ready for its first stable release.

For the backend, this should include a sufficiently stable API contract.

For the web and mobile applications, it should include a usable and tested application release.

---

## 5. Repository-Specific Versioning

### 5.1 Backend — `pellora-back`

The backend version represents the released backend application and API implementation.

Version changes may be required for:

- API additions.
- API behavior changes.
- Database migration changes.
- Authentication changes.
- Business logic updates.
- Security fixes.

Maintain the version in an appropriate project metadata location, such as package metadata or a dedicated version file, according to the final backend packaging structure.

### 5.2 Frontend — `pellora-front`

The frontend version represents the released Angular application.

Version changes may be required for:

- New web features.
- UI changes.
- API integration changes.
- Bug fixes.
- Build and configuration changes.

Use the Angular project's package metadata as the source of the application version where appropriate.

### 5.3 Mobile — `pellora-app`

The mobile application version should follow SemVer for its product release.

Flutter also distinguishes between:

- Build name: User-facing application version.
- Build number: Internal build identifier.

Example in `pubspec.yaml`:

```yaml
version: 1.2.0+15
```

Here:

- `1.2.0` is the application version.
- `15` is the build number.

The build number should increase according to the distribution platform's requirements.

### 5.4 Documentation — `pellora-docs`

Documentation may use Git tags to identify published documentation snapshots.

A documentation version can be useful when documentation needs to correspond to a particular product release.

Example:

```text
v0.1.0
v0.2.0
v1.0.0
```

Documentation updates do not always require a formal release. Use tags when a stable documentation snapshot needs to be identified.

---

## 6. Git Tagging Convention

Use Git tags to identify repository releases.

Recommended format:

```text
vMAJOR.MINOR.PATCH
```

Examples:

```text
v0.1.0
v0.2.0
v1.0.0
v1.1.0
v1.1.1
```

Use annotated tags for releases because they contain release metadata.

### Create a Release Tag

First, ensure the release commit is merged into `main`.

```bash
git checkout main
git pull origin main
```

Create an annotated tag:

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
```

Push the tag:

```bash
git push origin v1.0.0
```

### List Tags

```bash
git tag
```

### View Tag Information

```bash
git show v1.0.0
```

### Delete a Local Tag

Only do this when a tag was created incorrectly and has not become an established release reference.

```bash
git tag -d v1.0.0
```

### Delete a Remote Tag

Remote tag deletion should be restricted to exceptional cases.

```bash
git push origin --delete v1.0.0
```

Do not casually delete or move published release tags.

---

## 7. Release Branch Strategy

Pellora uses a simplified GitHub Flow.

The `main` branch is the stable integration branch.

For normal releases, a separate release branch is not required.

Recommended workflow:

```text
feature/*
    |
    v
Pull Request
    |
    v
main
    |
    v
Release Tag
    |
    v
Deployment
```

### When to Use a Release Branch

A temporary release branch may be useful when:

- Multiple release candidates need testing.
- A production release must be stabilized while new development continues.
- Several changes need coordinated validation.
- A maintenance release requires a separate stabilization period.

Example:

```text
release/1.0.0
```

Release branches should be temporary and merged or otherwise reconciled with `main` after release work is complete.

Do not introduce permanent release branches unless the project develops a clear need for them.

---

## 8. Release Preparation Checklist

Before creating a release, verify the following.

### Code Quality

- [ ] All intended changes are merged into `main`.
- [ ] No unresolved release-blocking issue remains.
- [ ] Code review is complete.
- [ ] Automated tests pass.
- [ ] Security checks pass where configured.
- [ ] Build completes successfully.

### Compatibility

- [ ] API compatibility is verified.
- [ ] Database migrations are reviewed.
- [ ] Required environment variables are documented.
- [ ] Frontend and mobile compatibility is considered.
- [ ] Breaking changes are documented.

### Documentation

- [ ] README is current.
- [ ] Relevant technical documentation is updated.
- [ ] API documentation is current.
- [ ] Release notes are prepared.
- [ ] Migration instructions are available if required.

### Release Metadata

- [ ] Version number is selected.
- [ ] Git tag is prepared.
- [ ] Release title is prepared.
- [ ] Release notes are reviewed.

---

## 9. Release Notes

Every formal release should have release notes.

Release notes explain what changed between versions.

Recommended sections:

```markdown
# Pellora Backend v1.0.0

## Release Date

YYYY-MM-DD

## Highlights

Summary of important changes.

## Added

- New functionality.

## Changed

- Updated behavior.

## Fixed

- Resolved bugs.

## Security

- Security-related improvements.

## Breaking Changes

- Incompatible changes, if any.

## Migration Notes

- Required migration or configuration steps.

## Contributors

- Contributors involved in the release.
```

Only include sections that apply to the release.

### Release Note Guidelines

- Write concise and understandable descriptions.
- Highlight user-facing changes.
- Identify breaking changes clearly.
- Mention database migrations when relevant.
- Reference related issues and pull requests.
- Avoid including sensitive information.

GitHub Releases can be used to publish release notes associated with Git tags.

---

## 10. GitHub Release Workflow

Recommended release process:

1. Complete implementation.
2. Merge approved pull requests into `main`.
3. Run final tests.
4. Verify version number.
5. Create an annotated Git tag.
6. Push the tag.
7. Create a GitHub Release using that tag.
8. Add release notes.
9. Attach release artifacts where applicable.
10. Deploy the release.
11. Verify the deployed application.

Example GitHub Release:

```text
Tag: v1.0.0

Title: Pellora Backend v1.0.0

Description:
Initial stable backend release.

Includes:
- Authentication APIs
- User management
- Core business APIs
- PostgreSQL integration
```

The example describes an illustrative release, not a claim that these features are already implemented.

---

## 11. Cross-Repository Release Coordination

A Pellora feature may require releases from multiple repositories.

Example:

| Repository | Example Version |
|---|---|
| `pellora-back` | `v1.0.0` |
| `pellora-front` | `v1.0.0` |
| `pellora-app` | `v1.0.0` |
| `pellora-docs` | `v1.0.0` |

These versions are examples only. Actual versions should be selected independently.

### Coordinated Release Process

1. Identify all repositories involved.
2. Confirm required changes are merged.
3. Verify API compatibility.
4. Complete integration testing.
5. Determine release order.
6. Create tags in the relevant repositories.
7. Publish release notes.
8. Deploy or distribute compatible releases.
9. Verify the complete feature.

### Example Release Matrix

| Component | Version | Release Status |
|---|---|---|
| Backend | `v1.0.0` | Ready |
| Frontend | `v1.0.0` | Ready |
| Mobile | `v0.9.0` | Not included |
| Documentation | `v1.0.0` | Ready |

A release matrix helps identify which component versions are compatible and included in a particular product delivery.

---

## 12. Hotfix Releases

A hotfix is an urgent correction to a released version.

Examples:

- Critical production bug.
- Authentication failure.
- Security vulnerability.
- Data integrity issue.
- Application startup failure.

### Hotfix Workflow

1. Create a hotfix issue.
2. Identify the affected repository.
3. Create a hotfix branch.
4. Implement the correction.
5. Add or update tests.
6. Create a pull request.
7. Review and merge into `main`.
8. Increment the patch version.
9. Create a new release tag.
10. Deploy and verify the fix.

Example:

```text
Current release: v1.2.0

Hotfix release: v1.2.1
```

Branch example:

```bash
git checkout main
git pull origin main

git checkout -b hotfix/245-fix-login-failure
```

The hotfix must also be reflected in the relevant repository's release history.

---

## 13. Database Migration Considerations

Backend releases may include database migrations.

Before releasing backend changes:

- Review generated migrations.
- Confirm migration dependencies.
- Test migrations against a representative database.
- Back up production data according to operational policy.
- Document required migration commands.
- Plan rollback or recovery procedures.
- Verify compatibility between the deployed application and database schema.

Django migration commands:

```bash
python manage.py makemigrations
python manage.py migrate
```

`makemigrations` is normally part of development. Production deployment should apply reviewed migrations using the deployment process.

Do not assume that rolling back application code automatically reverses database changes.

Database recovery and rollback must be planned separately.

---

## 14. Release and Deployment Separation

A GitHub Release and a production deployment are different activities.

| Activity | Meaning |
|---|---|
| Git tag | Identifies a specific commit |
| GitHub Release | Publishes release metadata and notes |
| Build | Produces deployable software |
| Deployment | Installs or publishes software in an environment |
| Verification | Confirms the release works as expected |

A release can be published without being deployed immediately.

Similarly, deployment automation may be triggered by tags or other workflows depending on the CI/CD configuration.

Do not assume that pushing a Git tag automatically deploys an application unless the relevant automation is explicitly configured.

---

## 15. Rollback Strategy

If a release causes serious problems, follow the repository's incident and rollback procedure.

General process:

1. Identify the affected release.
2. Assess the impact.
3. Determine whether rollback is safe.
4. Restore the previous known-good application version if appropriate.
5. Verify database compatibility.
6. Confirm the application is functioning.
7. Create an issue to track the problem.
8. Prepare a corrective release.

### Important Database Rule

Application rollback and database rollback are separate concerns.

A database migration may be irreversible or unsafe to reverse after production data has changed.

Prefer forward fixes when reversing a migration could cause data loss.

---

## 16. Version Compatibility Tracking

For coordinated releases, maintain a compatibility record.

Example:

| Product Delivery | Backend | Frontend | Mobile |
|---|---|---|---|
| MVP | `v0.1.0` | `v0.1.0` | Not released |
| Beta | `v0.5.0` | `v0.5.0` | `v0.1.0` |
| Stable | `v1.0.0` | `v1.0.0` | `v1.0.0` |

This table is illustrative.

Maintain actual compatibility information in the project documentation or release records.

The backend should document supported API versions and relevant client compatibility requirements.

---

## 17. Release Naming Convention

Use consistent release names.

Recommended format:

```text
Pellora <Component> v<MAJOR.MINOR.PATCH>
```

Examples:

```text
Pellora Backend v1.0.0
Pellora Web v1.0.0
Pellora Mobile v1.0.0
Pellora Documentation v1.0.0
```

For pre-release builds:

```text
Pellora Backend v1.0.0-beta.1
Pellora Web v1.0.0-rc.1
```

Keep Git tags consistent with the version number.

---

## 18. Release Management Responsibilities

Assign clear responsibility for release activities.

| Activity | Responsibility |
|---|---|
| Version selection | Maintainer or release owner |
| Release preparation | Repository maintainers |
| Code review | Assigned reviewers |
| Test verification | Development team |
| Release notes | Contributors and release owner |
| Git tagging | Authorized maintainer |
| Deployment | Authorized deployment owner |
| Post-release verification | Development and operations |

In a small team, one person may perform multiple responsibilities.

Release actions should still be documented and reviewed appropriately.

---

## 19. Final Release Checklist

### Before Release

- [ ] Release scope is confirmed.
- [ ] All required changes are merged.
- [ ] Tests pass.
- [ ] Compatibility is verified.
- [ ] Database migrations are reviewed.
- [ ] Documentation is updated.
- [ ] Version number is selected.

### During Release

- [ ] Annotated Git tag is created.
- [ ] Tag is pushed to GitHub.
- [ ] GitHub Release is published.
- [ ] Release notes are included.
- [ ] Required build artifacts are prepared.
- [ ] Deployment is performed through the approved process.

### After Release

- [ ] Deployment is verified.
- [ ] Application health is checked.
- [ ] API functionality is verified.
- [ ] Known issues are documented.
- [ ] Related issues are updated.
- [ ] Release compatibility information is updated.

---

## 20. Final Guidelines

Pellora follows these release management principles:

1. Use Semantic Versioning for versioned software releases.
2. Maintain independent version numbers for each repository.
3. Use annotated Git tags for formal releases.
4. Keep `main` as the stable integration branch.
5. Use temporary release branches only when necessary.
6. Publish clear release notes.
7. Coordinate releases when repositories depend on each other.
8. Treat API compatibility as a cross-repository responsibility.
9. Review database migrations before backend releases.
10. Keep release and deployment activities distinct.
11. Maintain a documented rollback and recovery process.
12. Preserve a traceable history of every release.

These practices provide Pellora with a consistent and maintainable release process as the project grows.