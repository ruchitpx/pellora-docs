# GitHub Issues, Labels, and Milestones

## 1. Purpose

GitHub Issues are used to plan, track, discuss, and manage development work across Pellora repositories.

This document establishes a consistent approach for:

- Creating and managing issues.
- Categorizing issues with labels.
- Organizing work using milestones.
- Tracking progress through GitHub Projects.
- Linking issues with branches, commits, and pull requests.
- Coordinating work across multiple repositories.

The objective is to keep development work transparent, organized, and traceable.

---

## 2. Pellora Repositories

Pellora maintains four separate repositories:

| Repository | Responsibility |
|---|---|
| `pellora-back` | Backend APIs, business logic, authentication, database |
| `pellora-front` | Angular web application |
| `pellora-app` | Flutter mobile application |
| `pellora-docs` | Project, technical, architecture, and development documentation |

Issues should normally be created in the repository where the work will be implemented.

### Repository ownership examples

| Work Item | Repository |
|---|---|
| Create a Django REST API | `pellora-back` |
| Implement database models | `pellora-back` |
| Build an Angular dashboard | `pellora-front` |
| Implement mobile login screen | `pellora-app` |
| Update system architecture documentation | `pellora-docs` |

For work affecting multiple repositories, create separate related issues in the relevant repositories and link them together.

---

## 3. When to Create an Issue

Create a GitHub Issue whenever work needs to be tracked, discussed, assigned, or reviewed.

Typical reasons include:

- New feature development.
- Bug reports.
- Technical improvements.
- Refactoring.
- Database changes.
- API changes.
- UI/UX improvements.
- Security improvements.
- Documentation updates.
- Infrastructure and deployment tasks.
- Technical research and investigation.

Avoid creating issues for very small changes that are naturally part of an already tracked task.

---

## 4. Issue Types

Use the following issue categories.

### 4.1 Feature

Used when introducing new functionality.

Examples:

- Implement user registration.
- Add role-based access control.
- Create dashboard analytics.
- Implement mobile push notifications.

Suggested title format:

`[FEATURE] Implement user registration API`

### 4.2 Bug

Used when existing functionality does not work as expected.

Examples:

- Login API returns an incorrect response.
- Dashboard data does not refresh.
- Mobile application crashes after login.

Suggested title format:

`[BUG] Fix incorrect login API response`

### 4.3 Task

Used for implementation work that does not represent a complete user-facing feature.

Examples:

- Configure environment variables.
- Add database indexes.
- Configure CI pipeline.
- Update dependencies.

Suggested title format:

`[TASK] Configure backend CI pipeline`

### 4.4 Refactoring

Used to improve existing code without intentionally changing external behavior.

Examples:

- Refactor authentication services.
- Improve Angular component structure.
- Simplify Flutter state management.

Suggested title format:

`[REFACTOR] Improve authentication service structure`

### 4.5 Documentation

Used for documentation-related work.

Examples:

- Document authentication APIs.
- Update deployment instructions.
- Document database architecture.

Suggested title format:

`[DOCS] Document authentication endpoints`

### 4.6 Research

Used for technical investigation before implementation.

Examples:

- Evaluate authentication strategies.
- Investigate caching solutions.
- Compare Flutter state management approaches.

Suggested title format:

`[RESEARCH] Evaluate caching strategies`

---

## 5. Issue Creation Template

Every issue should contain enough information for another developer to understand and work on it.

Use the following structure.

### Feature Issue Template

```markdown
## Summary

Describe the feature and its purpose.

## Objective

Explain what needs to be achieved.

## Requirements

- Requirement 1
- Requirement 2
- Requirement 3

## Technical Notes

Mention relevant technical considerations.

## Acceptance Criteria

- [ ] Requirement 1 is implemented.
- [ ] Requirement 2 is implemented.
- [ ] Relevant tests are added.
- [ ] Documentation is updated if required.

## Dependencies

Mention related issues or external dependencies.

## Related Repositories

List other Pellora repositories involved, if applicable.
```

### Bug Issue Template

```markdown
## Bug Summary

Describe the problem.

## Environment

- Repository:
- Environment:
- Version:
- Browser / Device:

## Steps to Reproduce

1. Step one
2. Step two
3. Step three

## Expected Behavior

Describe what should happen.

## Actual Behavior

Describe what currently happens.

## Screenshots / Logs

Attach relevant screenshots or logs.

## Acceptance Criteria

- [ ] Root cause is identified.
- [ ] Bug is fixed.
- [ ] Regression tests are added where appropriate.
- [ ] Fix is verified.
```

### Task Issue Template

```markdown
## Task Summary

Describe the work.

## Objective

Explain why the task is required.

## Implementation Details

Describe the expected implementation.

## Acceptance Criteria

- [ ] Task is completed.
- [ ] Relevant tests pass.
- [ ] Documentation is updated if required.

## Dependencies

List related issues or tasks.
```

---

## 6. Labeling Strategy

Labels help identify the nature, priority, ownership, and status of an issue.

Use consistent labels across all Pellora repositories.

### 6.1 Type Labels

| Label | Meaning |
|---|---|
| `type: feature` | New functionality |
| `type: bug` | Defect or unexpected behavior |
| `type: task` | General development task |
| `type: refactor` | Code restructuring |
| `type: documentation` | Documentation work |
| `type: research` | Investigation or technical research |
| `type: security` | Security-related work |

### 6.2 Priority Labels

| Label | Meaning |
|---|---|
| `priority: critical` | Immediate attention required |
| `priority: high` | Important work that should be addressed soon |
| `priority: medium` | Normal development priority |
| `priority: low` | Can be scheduled later |

Priority guidelines:

- Critical: Serious security issue, production outage, or major system failure.
- High: Important functionality blocked or significantly affected.
- Medium: Normal feature or bug work.
- Low: Minor improvements or non-urgent enhancements.

### 6.3 Status Labels

| Label | Meaning |
|---|---|
| `status: triage` | Awaiting review and classification |
| `status: ready` | Requirements are clear and work can begin |
| `status: in-progress` | Work has started |
| `status: blocked` | Work cannot proceed |
| `status: review` | Waiting for review |
| `status: on-hold` | Temporarily paused |

Use GitHub Projects status fields when available. Avoid maintaining conflicting status information in both labels and project fields.

### 6.4 Area Labels

Area labels identify the affected technical area.

| Label | Repository / Area |
|---|---|
| `area: backend` | Backend functionality |
| `area: frontend` | Web application |
| `area: mobile` | Flutter application |
| `area: database` | Database and data modeling |
| `area: api` | API contracts and endpoints |
| `area: authentication` | Authentication and authorization |
| `area: infrastructure` | Hosting, CI/CD, deployment |
| `area: ui-ux` | User interface and experience |
| `area: testing` | Testing and quality assurance |
| `area: documentation` | Project documentation |

Apply only the labels relevant to an issue.

### 6.5 Special Labels

| Label | Meaning |
|---|---|
| `good first issue` | Suitable for a new contributor |
| `help wanted` | Additional assistance is needed |
| `breaking change` | May break existing integrations |
| `dependencies` | Dependency-related work |
| `duplicate` | Duplicate issue |
| `wontfix` | Intentionally not being addressed |
| `needs information` | More information is required |

---

## 7. Label Naming Rules

Follow these rules:

1. Use lowercase labels.
2. Use consistent prefixes such as `type:`, `priority:`, `status:`, and `area:`.
3. Avoid creating multiple labels with the same meaning.
4. Apply only relevant labels.
5. Do not use labels as substitutes for detailed issue descriptions.
6. Review and remove obsolete labels periodically.

A single issue may have multiple labels.

Example:

```text
[FEATURE] Implement user registration API

type: feature
priority: high
area: backend
area: api
status: ready
```

---

## 8. Milestone Strategy

Milestones group related issues into a planned delivery target.

Use milestones to track releases, development phases, and major project objectives.

### 8.1 Suggested Initial Milestones

The following milestone names are examples. Final dates and scope should be decided during project planning.

| Milestone | Objective |
|---|---|
| `MVP - Foundation` | Initial project setup and core infrastructure |
| `MVP - Authentication` | Authentication and authorization |
| `MVP - Core Backend` | Essential backend APIs and business logic |
| `MVP - Web Application` | Initial Angular application |
| `MVP - Integration` | Backend and frontend integration |
| `MVP - Testing` | Functional testing and bug fixing |
| `MVP - Release` | MVP stabilization and release preparation |

### 8.2 Milestone Guidelines

Each milestone should have:

- A clear objective.
- A defined scope.
- A target completion date where practical.
- Related issues.
- A measurable completion condition.

Do not create milestones for every small task.

### 8.3 Milestones Across Repositories

GitHub milestones belong to individual repositories.

For example, if authentication requires backend and frontend work:

**`pellora-back`**
- Create authentication APIs.
- Implement token validation.
- Add permission handling.

**`pellora-front`**
- Create login page.
- Integrate authentication APIs.
- Handle session state.

Both repositories can have corresponding milestones with consistent names.

Use a GitHub Project to track the overall cross-repository milestone.

---

## 9. GitHub Projects

Use GitHub Projects for high-level planning and tracking across Pellora repositories.

A single project board can include issues from:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

This provides a unified view of development progress.

### 9.1 Recommended Board Columns

| Status | Description |
|---|---|
| Backlog | Work identified but not scheduled |
| Ready | Requirements are clear |
| In Progress | Development is active |
| In Review | Pull request is awaiting review |
| Testing | Implementation is being verified |
| Blocked | Work is waiting on a dependency |
| Done | Work is completed and merged |

### 9.2 Recommended Project Fields

| Field | Type | Purpose |
|---|---|---|
| Status | Single select | Current work status |
| Priority | Single select | Work priority |
| Repository | Single select | Relevant repository |
| Type | Single select | Feature, bug, task, etc. |
| Sprint | Iteration | Planned development cycle |
| Target Date | Date | Expected completion date |

### 9.3 Project Views

Recommended views:

**Board View**
- Track work through development stages.

**Table View**
- Review all issues and their metadata.

**Roadmap View**
- Visualize milestones and planned delivery dates.

**Sprint View**
- Track work planned for a development cycle.

Start with a simple board and introduce additional views as the project grows.

---

## 10. Issue Assignment

Assign issues to the developer responsible for completing them.

Guidelines:

- Assign an issue when someone actively owns the work.
- Avoid assigning every backlog issue immediately.
- Reassign issues when ownership changes.
- Mention dependencies before starting implementation.
- Keep issue status updated.

An issue should have one clearly accountable owner whenever possible.

---

## 11. Linking Issues with Branches and Commits

Every implementation branch should reference its related issue whenever possible.

Branch examples:

```text
feature/123-user-registration
fix/145-login-validation
docs/160-authentication-api
```

Commit examples:

```text
feat(auth): add user registration endpoint (#123)

fix(auth): validate login credentials correctly (#145)

docs(api): document authentication endpoints (#160)
```

Replace the example issue numbers with actual GitHub issue numbers.

---

## 12. Linking Issues with Pull Requests

Pull requests should reference the issues they implement.

Example:

```markdown
## Summary

Implement user registration API.

## Related Issues

Closes #123

## Changes

- Added registration endpoint.
- Added input validation.
- Added serializer tests.
- Updated API documentation.

## Testing

- [x] Unit tests pass.
- [x] API tests pass.
```

GitHub closing keywords include:

- `Closes #123`
- `Fixes #123`
- `Resolves #123`

When the pull request is merged into the repository's default branch, GitHub automatically closes the referenced issue.

For cross-repository work, link related issues explicitly. Do not assume a closing keyword in one repository will automatically close an issue in another repository.

---

## 13. Cross-Repository Issue Management

Some Pellora features require coordinated work across multiple repositories.

Example: User Authentication.

**Backend issue — `pellora-back`**

```text
[FEATURE] Implement authentication APIs
```

Responsibilities:
- Registration endpoint.
- Login endpoint.
- Token generation and validation.
- Authentication permissions.
- API tests.

**Frontend issue — `pellora-front`**

```text
[FEATURE] Implement web authentication flow
```

Responsibilities:
- Login interface.
- Registration interface.
- API integration.
- Authentication state handling.
- Route protection.

**Mobile issue — `pellora-app`**

```text
[FEATURE] Implement mobile authentication flow
```

Responsibilities:
- Login and registration screens.
- Backend API integration.
- Secure token storage.
- Authentication state handling.

**Documentation issue — `pellora-docs`**

```text
[DOCS] Document authentication architecture
```

Responsibilities:
- Authentication flow.
- API documentation.
- Security considerations.
- Integration guidance.

Link all related issues in their descriptions.

Example:

```markdown
## Related Pellora Issues

- Backend: <link-to-backend-issue>
- Frontend: <link-to-frontend-issue>
- Mobile: <link-to-mobile-issue>
- Documentation: <link-to-docs-issue>
```

Each repository maintains its own issue, branch, commit, and pull request history.

---

## 14. Issue Lifecycle

Follow this general lifecycle:

```text
Created
   |
   v
Triage
   |
   v
Ready
   |
   v
In Progress
   |
   v
Pull Request
   |
   v
Review
   |
   v
Testing
   |
   v
Merged
   |
   v
Closed
```

If work cannot proceed:

```text
In Progress
   |
   v
Blocked
   |
   v
Dependency Resolved
   |
   v
In Progress
```

Issues may also be closed without implementation when they are duplicates, invalid, or intentionally rejected. Explain the reason before closing them.

---

## 15. Issue Maintenance Guidelines

Keep issues useful and current.

- Write clear and descriptive titles.
- Include acceptance criteria.
- Add relevant labels.
- Assign milestones when appropriate.
- Link related issues.
- Update status when work progresses.
- Add relevant implementation details.
- Record important decisions in issue comments.
- Close completed issues through merged pull requests where possible.
- Close outdated or duplicate issues with an explanation.

Avoid leaving active issues without updates for extended periods.

---

## 16. Recommended GitHub Setup

Configure the following in each repository:

### Issues

- Enable GitHub Issues.
- Create feature, bug, and task issue templates.
- Define a consistent label set.
- Use milestones for repository-specific delivery tracking.

### Projects

- Create a Pellora-wide GitHub Project.
- Add all four repositories.
- Configure status and priority fields.
- Create board and table views.

### Pull Requests

- Use a pull request template.
- Require issue references where applicable.
- Use closing keywords for same-repository issues.
- Keep pull requests focused on their associated issues.

---

## 17. Definition of Ready

An issue is ready for development when:

- [ ] The objective is clear.
- [ ] Requirements are documented.
- [ ] Acceptance criteria are defined.
- [ ] Relevant repository is identified.
- [ ] Dependencies are identified.
- [ ] Priority is assigned.
- [ ] Required designs or API references are available.
- [ ] The task is sufficiently scoped.

Not every research or exploratory issue needs all these items.

---

## 18. Definition of Done

An issue can be considered complete when:

- [ ] Implementation is finished.
- [ ] Acceptance criteria are satisfied.
- [ ] Relevant tests pass.
- [ ] Code has been reviewed.
- [ ] Pull request is merged.
- [ ] Documentation is updated where necessary.
- [ ] Related issues are updated.
- [ ] No unresolved blocking issue remains.

For documentation-only issues, implementation and testing requirements should be adjusted accordingly.

---

## 19. Final Guidelines

For Pellora, follow these principles:

1. Create issues in the repository responsible for the implementation.
2. Use consistent issue templates and labels.
3. Keep titles descriptive and actionable.
4. Define acceptance criteria before development.
5. Use milestones to organize delivery.
6. Use GitHub Projects for cross-repository visibility.
7. Link issues, branches, commits, and pull requests.
8. Maintain separate issue histories for each repository.
9. Keep issue status accurate.
10. Close issues only when their work is complete or their closure reason is documented.

A well-maintained issue tracking system helps Pellora scale development without losing visibility, accountability, or technical traceability.