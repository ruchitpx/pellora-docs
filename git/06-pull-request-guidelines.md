# Pull Request Guidelines

## 1. Introduction

This document defines the Pull Request (PR) process for all Pellora repositories.

Pull Requests provide a structured way to review, validate, and merge code changes into the `main` branch.

The guidelines apply to:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

Every change intended for `main` should be submitted through a Pull Request.

---

## 2. Purpose of Pull Requests

Pull Requests help Pellora maintain:

- Code quality and consistency.
- Stable application functionality.
- Clear development history.
- Proper testing and validation.
- Better collaboration.
- Controlled integration of changes.
- Documentation consistency.

A Pull Request should represent one logical task or a closely related set of changes.

---

## 3. When to Create a Pull Request

Create a Pull Request when:

- A new feature is ready for integration.
- A bug fix has been implemented.
- A refactoring task is complete.
- Documentation has been updated.
- Dependencies or configurations have changed.
- A production hotfix is ready.
- A CI/CD or build configuration has been modified.

Do not wait until multiple unrelated tasks are completed before creating Pull Requests.

For larger features, use smaller, logically connected Pull Requests where practical.

---

## 4. Branch Requirements

Every Pull Request must use an appropriate development branch.

Examples:

```text
feature/user-authentication
fix/login-validation
hotfix/payment-failure
refactor/auth-service
docs/api-documentation
chore/update-dependencies
```

The Pull Request must target:

```text
main
```

Do not submit development changes directly from one feature branch to another unless a temporary integration workflow has been explicitly agreed upon.

---

## 5. Pull Request Title Convention

Use the following format:

```text
<type>(<scope>): <short description>
```

Examples:

```text
feat(auth): implement user authentication
fix(api): resolve invalid response handling
refactor(users): simplify user service
docs(api): update authentication documentation
chore(deps): update project dependencies
test(auth): add login API tests
```

Use the same commit message convention defined in:

[`04-commit-message-convention.md`](04-commit-message-convention.md)

---

## 6. Pull Request Description Template

Every Pull Request should contain a clear description.

Use the following template:

```markdown
## Summary

Briefly explain what this Pull Request implements.

## Changes Made

- Change 1
- Change 2
- Change 3

## Repository

- [ ] pellora-back
- [ ] pellora-front
- [ ] pellora-app
- [ ] pellora-docs

## Testing

- [ ] Tests added or updated
- [ ] Existing tests passed
- [ ] Build or quality checks passed
- [ ] Manual testing completed where applicable

## Related Issue

Closes #ISSUE_NUMBER

## Screenshots / API Examples

Add screenshots, API examples, or other evidence when relevant.

## Breaking Changes

Mention any breaking changes, or write "None".

## Additional Notes

Add implementation details, dependencies, limitations, or deployment considerations.
```

Remove irrelevant sections or checklist items when they do not apply.

---

## 7. Pull Request Creation Process

### Step 1: Verify the Current Branch

```bash
git branch
```

Ensure that you are on the correct feature branch.

### Step 2: Review Changes

```bash
git status
git diff
git diff --cached
```

Check all modified files.

### Step 3: Run Tests

Execute the relevant test and build commands for the repository.

### Step 4: Push the Branch

```bash
git push
```

If it is the first push:

```bash
git push -u origin feature/user-authentication
```

### Step 5: Open GitHub

Navigate to the appropriate Pellora repository.

Select **Pull requests → New pull request**.

### Step 6: Select Branches

Set:

```text
Base: main
Compare: feature/user-authentication
```

### Step 7: Add PR Information

Provide:

- A descriptive title.
- A meaningful summary.
- Changes made.
- Testing details.
- Related issue references.
- Screenshots or API examples when relevant.

### Step 8: Create the Pull Request

Review the selected branches and description, then create the Pull Request.

---

## 8. Pull Request Review Guidelines

Reviewers should check the following areas.

### Code Quality

- Is the implementation understandable?
- Does the code follow existing project conventions?
- Is the code unnecessarily duplicated?
- Are functions and classes appropriately structured?
- Are naming conventions consistent?

### Functionality

- Does the implementation meet the requirement?
- Are edge cases handled?
- Is error handling appropriate?
- Could existing functionality be affected?

### Security

- Are authentication and authorization handled correctly?
- Are sensitive values protected?
- Are inputs validated?
- Are permissions enforced?
- Is sensitive information excluded from logs?

### Performance

- Are database queries efficient?
- Are unnecessary API calls avoided?
- Are expensive operations handled appropriately?
- Are resources properly managed?

### Testing

- Are relevant tests included?
- Do existing tests pass?
- Are important edge cases covered?
- Are regression risks addressed?

### Documentation

- Is documentation updated where necessary?
- Are API changes documented?
- Are configuration changes explained?
- Are breaking changes clearly identified?

---

## 9. Repository-Specific Review Checklist

### Backend: `pellora-back`

Review:

- Django model changes.
- Database migrations.
- DRF serializers and validation.
- API views and endpoints.
- Authentication and permissions.
- Business logic.
- Error handling.
- Query performance.
- Unit and integration tests.
- API documentation.

### Frontend: `pellora-front`

Review:

- Angular component structure.
- TypeScript quality.
- Angular services.
- Routing and route guards.
- Form validation.
- API integration.
- Error handling.
- Responsive layout.
- Accessibility.
- Frontend tests.

### Mobile: `pellora-app`

Review:

- Flutter widget structure.
- Dart code quality.
- Navigation.
- API integration.
- Authentication handling.
- State management.
- Local storage.
- Platform-specific behavior.
- Responsive layouts.
- Flutter tests.

### Documentation: `pellora-docs`

Review:

- Markdown formatting.
- Document structure.
- Internal links.
- Technical accuracy.
- Consistent terminology.
- Updated architecture diagrams.
- Correct code examples.
- No sensitive information.

---

## 10. Approval Requirements

Recommended approval policy:

| Situation | Requirement |
|---|---|
| Solo development | Self-review and successful checks |
| Team development | At least one approval |
| Security-sensitive changes | Additional review where possible |
| Database migrations | Review migration safety |
| Production hotfix | Prioritize review and validation |

For team development, configure GitHub to require at least one approval before merging.

For solo development, do not enable a mandatory approval rule that prevents the repository owner from merging their own Pull Requests.

---

## 11. Automated Checks

Pull Requests should run automated checks where CI/CD workflows are configured.

Recommended checks:

### Backend

- Python syntax and import checks.
- Django system checks.
- Unit tests.
- Integration tests.
- Linting.
- Migration checks.

### Frontend

- TypeScript compilation.
- Angular build.
- Unit tests.
- Linting.
- Formatting checks.

### Mobile

- Flutter analysis.
- Dart formatting checks.
- Flutter tests.
- Build validation.

### Documentation

- Markdown linting.
- Broken-link checks.
- Documentation build checks, if configured.

A Pull Request should not be merged while required checks are failing.

---

## 12. Merge Strategy

Pellora recommends **Squash and Merge** for regular feature and bug-fix Pull Requests.

### Squash and Merge

Combines all commits from a Pull Request into a single commit on `main`.

Advantages:

- Clean commit history.
- Easier tracking of completed tasks.
- Reduced unnecessary intermediate commits.
- Consistent history across repositories.

Example:

```text
Before:

feat(auth): add login API
fix(auth): correct token validation
test(auth): add login tests

After Squash:

feat(auth): implement user authentication
```

### Other Merge Strategies

| Strategy | Usage |
|---|---|
| Squash and merge | Recommended for normal Pull Requests |
| Merge commit | When preserving individual branch commits is important |
| Rebase and merge | When linear history is required and commit history is already clean |

Use one consistent merge strategy across repositories.

---

## 13. Handling Review Comments

When reviewers request changes:

1. Read the comments carefully.
2. Understand the requested correction.
3. Make the necessary changes in the same branch.
4. Add tests if required.
5. Commit the updates.
6. Push the branch.
7. Respond to the review comments.
8. Request another review if necessary.

Example:

```bash
git add .
git commit -m "fix(auth): address login review feedback"
git push
```

The existing Pull Request will automatically include the new commits.

---

## 14. Handling Merge Conflicts

If GitHub reports merge conflicts:

1. Fetch the latest remote changes.
2. Switch to the feature branch.
3. Merge the latest `main`.
4. Resolve conflicts.
5. Run tests.
6. Push the updated branch.

Example:

```bash
git fetch origin

git checkout feature/user-authentication

git merge origin/main
```

After resolving conflicts:

```bash
git add .
git commit
git push
```

Verify that the Pull Request is mergeable before proceeding.

---

## 15. Pull Requests Across Multiple Repositories

Some features require changes in multiple Pellora repositories.

Example: User Authentication.

| Repository | Pull Request Changes |
|---|---|
| `pellora-back` | Authentication APIs and backend logic |
| `pellora-front` | Angular login and registration |
| `pellora-app` | Flutter authentication screens |
| `pellora-docs` | Authentication and API documentation |

Each repository must have its own Pull Request.

### Recommended Integration Order

When repositories depend on each other:

1. Agree on API contracts and data structures.
2. Implement and validate backend changes.
3. Merge backend changes when ready.
4. Integrate frontend changes.
5. Integrate mobile changes when applicable.
6. Update documentation.
7. Validate end-to-end functionality.

The actual merge order should follow dependency requirements. Independent changes can be developed in parallel.

Reference the related Pull Requests in their descriptions so the work can be tracked as one feature.

---

## 16. Closing GitHub Issues

If a Pull Request resolves a GitHub issue, include:

```text
Closes #24
```

GitHub will automatically close the referenced issue when the Pull Request is merged into the repository's default branch.

Other supported keywords include:

```text
Fixes #24
Resolves #24
```

Use issue references consistently.

---

## 17. Pull Request Size Guidelines

Keep Pull Requests focused and reasonably sized.

Recommended:

- One feature or bug fix per Pull Request.
- Separate unrelated refactoring from feature implementation.
- Avoid unnecessary formatting changes across unrelated files.
- Split large features into smaller integration steps when practical.
- Explain unusually large changes in the description.

There is no fixed line-count limit. The objective is to make changes easy to understand and review.

---

## 18. Post-Merge Process

After a Pull Request is successfully merged:

1. Verify the Pull Request is merged.
2. Delete the remote feature branch.
3. Switch to local `main`.
4. Pull the latest changes.
5. Delete the local feature branch.
6. Verify the repository status.
7. Update related GitHub issues.
8. Continue with the next development task.

Commands:

```bash
git checkout main
git pull origin main

git branch -d feature/user-authentication

git status
```

---

## 19. Pull Request Checklist

### Before Creating

- [ ] Correct development branch selected.
- [ ] Changes are limited to the intended task.
- [ ] Code follows project conventions.
- [ ] Tests are added or updated.
- [ ] Relevant tests pass.
- [ ] Build and quality checks pass.
- [ ] No secrets or credentials are included.
- [ ] Documentation is updated where necessary.
- [ ] Commit messages follow Pellora conventions.

### Before Merging

- [ ] PR title is meaningful.
- [ ] PR description is complete.
- [ ] Correct base branch is selected.
- [ ] Related issues are linked.
- [ ] Review comments are resolved.
- [ ] Required approvals are obtained.
- [ ] Automated checks pass.
- [ ] Merge conflicts are resolved.
- [ ] Breaking changes are documented.

### After Merging

- [ ] PR is successfully merged.
- [ ] Feature branch is deleted.
- [ ] Local `main` is updated.
- [ ] Related issues are closed or updated.
- [ ] Deployment is performed if required.
- [ ] Production functionality is verified when applicable.

---

## 20. Important Rules

1. Never merge unreviewed or unvalidated changes into `main`.
2. Every Pull Request must have a meaningful title.
3. Keep Pull Requests focused on one logical task.
4. Include testing information.
5. Resolve review comments before merging.
6. Do not ignore failing automated checks.
7. Document breaking changes.
8. Use squash merging by default.
9. Delete merged branches.
10. Maintain consistent Pull Request practices across all Pellora repositories.

---

## 21. Next Documentation

Continue with:

[`07-branch-protection.md`](07-branch-protection.md)

This document explains how to protect the `main` branch, configure GitHub repository rules, enforce Pull Request requirements, and prevent accidental changes to stable code.