# Multi-Repository Development Workflow

## 1. Purpose

Pellora uses multiple Git repositories to separate backend, frontend, mobile application, and documentation development.

Each repository has its own:

- Git history.
- Default branch.
- Feature and fix branches.
- Commits.
- Pull requests.
- Issues.
- Releases and versioning, where applicable.

This document defines how to coordinate development across these repositories without creating unnecessary dependencies or inconsistent changes.

---

## 2. Pellora Repository Structure

Pellora currently maintains four repositories.

| Repository | Technology | Responsibility |
|---|---|---|
| `pellora-back` | Python, Django, Django REST Framework | Backend APIs and business logic |
| `pellora-front` | Angular, TypeScript | Web application |
| `pellora-app` | Flutter, Dart | Mobile application |
| `pellora-docs` | Markdown | Project and technical documentation |

### Repository Responsibilities

**`pellora-back`**

Responsible for:
- REST APIs.
- Authentication and authorization.
- Business logic.
- Database models and migrations.
- API validation.
- Backend testing.
- Backend deployment configuration.

**`pellora-front`**

Responsible for:
- Angular application.
- Web user interface.
- Frontend routing.
- API integration.
- Client-side validation.
- State management.
- Frontend testing.

**`pellora-app`**

Responsible for:
- Flutter application.
- Mobile user interface.
- Mobile navigation.
- API integration.
- Secure local storage.
- Mobile-specific functionality.
- Mobile testing.

**`pellora-docs`**

Responsible for:
- Project documentation.
- Technical documentation.
- System architecture.
- API integration documentation.
- Git and GitHub guidelines.
- Development roadmap.
- Operational documentation.

---

## 3. Independent Repository Rules

Each repository must maintain an independent Git workflow.

For example:

```text
Pellora
|
|-- pellora-back
|   |-- main
|   |-- feature/*
|   |-- fix/*
|   |-- hotfix/*
|
|-- pellora-front
|   |-- main
|   |-- feature/*
|   |-- fix/*
|   |-- hotfix/*
|
|-- pellora-app
|   |-- main
|   |-- feature/*
|   |-- fix/*
|   |-- hotfix/*
|
|-- pellora-docs
    |-- main
    |-- feature/*
    |-- fix/*
    |-- docs/*
```

Important rules:

1. Never assume a branch exists across multiple repositories.
2. Create a separate branch in every repository that needs changes.
3. Commit changes only to their respective repositories.
4. Create separate pull requests for each repository.
5. Merge changes independently after their respective reviews.
6. Coordinate related pull requests using GitHub Issues.

---

## 4. Local Development Workspace

Keep all Pellora repositories under a common parent directory.

Example:

```text
pellora/
|
|-- pellora-back/
|
|-- pellora-front/
|
|-- pellora-app/
|
|-- pellora-docs/
```

Example setup:

```bash
mkdir pellora
cd pellora

git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-back.git
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-front.git
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-app.git
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-docs.git
```

Each repository remains a separate Git working directory.

Verify repository status independently:

```bash
cd pellora-back
git status

cd ../pellora-front
git status

cd ../pellora-app
git status

cd ../pellora-docs
git status
```

---

## 5. Cross-Repository Feature Development

A feature may require changes in multiple repositories.

For example, implementing user authentication may require:

| Repository | Required Work |
|---|---|
| `pellora-back` | Authentication APIs and token validation |
| `pellora-front` | Web login and registration |
| `pellora-app` | Mobile login and registration |
| `pellora-docs` | Authentication and API documentation |

Each repository should have its own issue.

Example issue structure:

```text
Authentication Feature
|
|-- Backend Issue
|   |-- Registration API
|   |-- Login API
|   |-- Token validation
|
|-- Frontend Issue
|   |-- Login screen
|   |-- Registration screen
|   |-- Authentication integration
|
|-- Mobile Issue
|   |-- Login screen
|   |-- Registration screen
|   |-- Secure token storage
|
|-- Documentation Issue
    |-- Authentication flow
    |-- API documentation
```

Link related issues using their GitHub URLs.

Do not use one issue as a substitute for tracking work in every repository.

---

## 6. Cross-Repository Branch Naming

Use the same feature identifier or issue reference across related repositories where practical.

Example: Authentication feature.

**Backend:**

```bash
cd pellora-back
git checkout -b feature/123-user-authentication
```

**Frontend:**

```bash
cd pellora-front
git checkout -b feature/124-user-authentication
```

**Mobile:**

```bash
cd pellora-app
git checkout -b feature/125-user-authentication
```

**Documentation:**

```bash
cd pellora-docs
git checkout -b docs/126-user-authentication
```

Each branch uses the issue number belonging to its own repository.

This makes it easier to identify related work.

---

## 7. Development Order and Dependencies

When a feature spans multiple repositories, define dependencies before implementation.

For an API-driven feature, a typical sequence is:

```text
Requirements
     |
     v
API Contract Definition
     |
     v
Backend Implementation
     |
     v
Backend API Testing
     |
     v
Frontend / Mobile Integration
     |
     v
End-to-End Testing
     |
     v
Documentation Update
     |
     v
Feature Completion
```

This is a recommended sequence, not a strict requirement.

Frontend and mobile developers can begin using agreed API contracts before the backend implementation is complete.

### API Contract Requirements

Before integrating a new API, document:

- Endpoint URL.
- HTTP method.
- Request parameters.
- Request body.
- Response structure.
- Authentication requirements.
- Validation rules.
- Error response format.
- HTTP status codes.

Use an agreed API specification, such as OpenAPI, when appropriate.

The backend should remain the authoritative source for API behavior.

---

## 8. Coordinating Pull Requests

Create one pull request per repository.

Example:

| Repository | Pull Request |
|---|---|
| `pellora-back` | Implement authentication APIs |
| `pellora-front` | Implement web authentication |
| `pellora-app` | Implement mobile authentication |
| `pellora-docs` | Document authentication architecture |

Each pull request should:

1. Reference its repository issue.
2. Explain the implementation.
3. Identify dependencies.
4. Include testing information.
5. Mention related pull requests.
6. Document breaking changes, if any.

### Related Pull Request References

Add links to related pull requests in the description.

Example:

```markdown
## Related Pull Requests

- Backend: <backend-pull-request-url>
- Frontend: <frontend-pull-request-url>
- Mobile: <mobile-pull-request-url>
- Documentation: <documentation-pull-request-url>
```

Do not assume that merging one pull request automatically merges or closes related pull requests in other repositories.

---

## 9. Recommended Merge Order

When repositories depend on one another, coordinate merge order.

For a typical API-driven feature:

1. Finalize the API contract.
2. Complete backend implementation.
3. Review and merge the backend pull request.
4. Verify the backend API in the integration environment.
5. Complete frontend and mobile integration.
6. Review and merge frontend and mobile pull requests.
7. Update and merge documentation.
8. Perform end-to-end testing.

This order can change depending on the feature.

For example, documentation or frontend work may be merged earlier when the API contract is stable.

### Important

Merging a pull request into `main` does not automatically mean that the feature is deployed or available in production.

Deployment and release coordination must be handled separately.

---

## 10. API Compatibility Management

Backend API changes can affect both web and mobile clients.

Follow these rules:

- Avoid changing existing API behavior without evaluating client impact.
- Prefer backward-compatible changes.
- Document breaking changes.
- Coordinate frontend and mobile updates before removing old API behavior.
- Keep API documentation synchronized with implementation.
- Use API versioning when required by the project's compatibility strategy.

### Example

Suppose the existing API response is:

```json
{
  "id": 101,
  "name": "User"
}
```

A backward-compatible addition might be:

```json
{
  "id": 101,
  "name": "User",
  "email": "user@example.com"
}
```

Existing clients can continue using `id` and `name`.

However, renaming `name` to `full_name` without preserving compatibility may break existing clients.

Treat API contract changes as cross-repository changes.

---

## 11. Environment Coordination

Different repositories may require different environment configurations.

### Backend

Example environment variables:

```env
DJANGO_SECRET_KEY=
DJANGO_DEBUG=
DATABASE_URL=
ALLOWED_HOSTS=
CORS_ALLOWED_ORIGINS=
```

### Frontend

Example configuration:

```env
API_BASE_URL=
```

Use the Angular environment configuration appropriate to the selected build setup. Do not assume every environment variable is automatically available in the browser.

### Mobile

Configure the backend API base URL using the application's environment or build configuration.

### Documentation

Document required configuration without publishing actual credentials or secrets.

### Environment Rules

1. Development, staging, and production configurations must be separated.
2. Never commit real credentials.
3. Keep environment variable names consistent where appropriate.
4. Document configuration changes.
5. Coordinate API URL changes across clients.

---

## 12. Testing Across Repositories

Testing should happen at both repository and integration levels.

| Test Type | Repository |
|---|---|
| Unit tests | Backend, frontend, mobile |
| API tests | Backend |
| Component tests | Frontend |
| Widget tests | Mobile |
| Integration tests | Relevant repositories |
| End-to-end tests | Integrated application |

### Integration Checklist

Before considering a cross-repository feature complete:

- [ ] Backend API works as documented.
- [ ] Frontend integration works.
- [ ] Mobile integration works when mobile is in scope.
- [ ] Authentication and authorization work correctly.
- [ ] Error handling is consistent.
- [ ] API response structures are compatible.
- [ ] Relevant integration tests pass.
- [ ] Documentation reflects the final implementation.

Testing requirements should match the actual scope of the feature.

---

## 13. Hotfix Coordination

A production issue may require changes in multiple repositories.

Example:

A backend authentication issue causes the web and mobile applications to fail.

Recommended process:

1. Create a high-priority backend issue.
2. Create related frontend or mobile issues if client changes are necessary.
3. Create separate hotfix branches.
4. Implement and test each repository's changes.
5. Review and merge pull requests.
6. Deploy compatible changes in a coordinated order.
7. Verify the affected functionality.
8. Document the incident and resolution.

Example branch names:

```text
pellora-back:
hotfix/201-authentication-error

pellora-front:
hotfix/202-authentication-error

pellora-app:
hotfix/203-authentication-error
```

Avoid introducing unrelated changes during hotfix work.

---

## 14. Release Coordination

Each repository can have an independent release lifecycle.

For example:

| Repository | Release Example |
|---|---|
| `pellora-back` | Backend API release |
| `pellora-front` | Web application release |
| `pellora-app` | Mobile application release |
| `pellora-docs` | Documentation update |

A feature spanning multiple repositories may require coordinated releases.

Before releasing:

- Confirm compatible versions.
- Verify API compatibility.
- Complete required integration testing.
- Confirm deployment order.
- Update release notes.
- Communicate known limitations.

Do not assume all repositories must use the same version number.

Detailed versioning and release practices are documented in `10-versioning-and-releases.md`.

---

## 15. Keeping Documentation Synchronized

Technical documentation should reflect actual implementation.

When changing functionality, evaluate whether the following need updates:

- System architecture.
- API documentation.
- Database documentation.
- Environment configuration.
- Deployment instructions.
- Development workflow.
- Integration instructions.

Documentation changes can be included in the same feature's documentation issue or tracked separately in `pellora-docs`.

Avoid documenting proposed behavior as if it were already implemented.

---

## 16. Common Multi-Repository Commands

### Check all repository statuses

Run these commands from the parent `pellora` directory:

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "Checking $repo"
    git -C "$repo" status
done
```

### Update all main branches

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "Updating $repo"

    git -C "$repo" checkout main
    git -C "$repo" pull origin main
done
```

Only run this when the repositories have no uncommitted work that could be disrupted by switching branches.

### Check current branches

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "Repository: $repo"
    git -C "$repo" branch --show-current
done
```

### Important

These commands operate on each repository independently.

Always verify the output before performing operations across multiple repositories.

---

## 17. Common Mistakes to Avoid

Avoid the following practices:

- Creating one Git branch intended to cover multiple repositories.
- Committing changes to the wrong repository.
- Assuming a commit in one repository updates another.
- Merging dependent changes without checking API compatibility.
- Updating backend API behavior without coordinating client applications.
- Keeping outdated API documentation.
- Using inconsistent environment configurations.
- Closing related issues without verifying their completion.
- Assuming a merged pull request means production deployment.
- Introducing unnecessary dependencies between repositories.

---

## 18. Multi-Repository Development Checklist

### Before Development

- [ ] Identify all affected repositories.
- [ ] Create separate issues where necessary.
- [ ] Define cross-repository dependencies.
- [ ] Agree on API contracts.
- [ ] Define acceptance criteria.
- [ ] Identify required testing.

### During Development

- [ ] Create independent branches.
- [ ] Keep changes within the correct repository.
- [ ] Follow commit message conventions.
- [ ] Update related issues.
- [ ] Communicate API changes.
- [ ] Keep documentation synchronized.

### Before Merging

- [ ] Create separate pull requests.
- [ ] Link related issues and pull requests.
- [ ] Complete code reviews.
- [ ] Run repository-specific tests.
- [ ] Verify compatibility.
- [ ] Follow the agreed merge order.

### Before Release

- [ ] Confirm all required changes are merged.
- [ ] Verify compatible API and client versions.
- [ ] Complete integration testing.
- [ ] Update release notes.
- [ ] Confirm deployment order.
- [ ] Verify the released functionality.

---

## 19. Final Guidelines

Pellora follows an independent-repository development model.

The key principles are:

1. Every repository has its own Git history and workflow.
2. Related work is coordinated through GitHub Issues and Projects.
3. API contracts are agreed upon before dependent integration.
4. Pull requests are created and reviewed independently.
5. Backend and client compatibility is maintained.
6. Cross-repository testing is performed before feature completion.
7. Releases are coordinated when dependencies require it.
8. Documentation is kept aligned with implementation.

This approach allows Pellora to develop backend, web, mobile, and documentation independently while maintaining a consistent overall product.