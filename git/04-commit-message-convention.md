# Commit Message Convention

## 1. Introduction

This document defines the commit message convention for all Pellora repositories.

Consistent commit messages make the Git history easier to understand, review, search, and maintain.

This convention applies to:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

All repositories must follow the same commit message format.

---

## 2. Commit Message Format

Pellora follows the Conventional Commits format.

The standard format is:

```text
<type>(<scope>): <short description>
```

Example:

```text
feat(auth): add user login API
```

Components:

| Component | Description |
|---|---|
| `type` | Category of change |
| `scope` | Module or feature affected |
| `description` | Short explanation of the change |

The scope is recommended but optional for changes that affect the entire repository.

---

## 3. Commit Types

Use the following commit types.

| Type | Purpose | Example |
|---|---|---|
| `feat` | Add a new feature | `feat(auth): add login API` |
| `fix` | Fix a bug | `fix(auth): resolve token validation issue` |
| `docs` | Documentation changes | `docs(api): update authentication guide` |
| `style` | Formatting changes without logic changes | `style(frontend): format login component` |
| `refactor` | Restructure code without changing intended behavior | `refactor(auth): simplify token service` |
| `test` | Add or update tests | `test(auth): add login API tests` |
| `chore` | Maintenance tasks | `chore(deps): update dependencies` |
| `perf` | Performance improvements | `perf(api): optimize user query` |
| `build` | Build system or dependency configuration | `build(frontend): update Angular configuration` |
| `ci` | CI/CD pipeline changes | `ci(github): add backend test workflow` |
| `revert` | Revert a previous commit | `revert(auth): revert login API changes` |

Choose the type that best describes the primary purpose of the commit.

---

## 4. Scope Convention

The scope identifies the module, component, or area affected by the change.

Use short, meaningful, lowercase names.

### Backend Scopes

Repository: `pellora-back`

Examples:

- `auth`
- `users`
- `accounts`
- `api`
- `database`
- `models`
- `serializers`
- `permissions`
- `payments`
- `notifications`
- `config`

Example commits:

```text
feat(auth): add JWT authentication
fix(users): correct user profile validation
refactor(api): simplify response handling
test(payments): add payment service tests
```

### Frontend Scopes

Repository: `pellora-front`

Examples:

- `auth`
- `dashboard`
- `users`
- `profile`
- `routing`
- `services`
- `components`
- `guards`
- `layout`
- `config`

Example commits:

```text
feat(auth): add login page
fix(routing): resolve protected route issue
refactor(services): centralize API requests
style(dashboard): improve responsive layout
```

### Mobile Application Scopes

Repository: `pellora-app`

Examples:

- `auth`
- `home`
- `profile`
- `navigation`
- `api`
- `storage`
- `widgets`
- `screens`
- `services`
- `config`

Example commits:

```text
feat(auth): add login screen
fix(navigation): resolve back button issue
refactor(api): improve API service structure
test(auth): add authentication tests
```

### Documentation Scopes

Repository: `pellora-docs`

Examples:

- `architecture`
- `api`
- `system-design`
- `roadmap`
- `git`
- `backend`
- `frontend`
- `mobile`
- `setup`

Example commits:

```text
docs(architecture): add system architecture overview
docs(api): document authentication endpoints
docs(git): add branching strategy
```

---

## 5. Description Guidelines

The commit description should explain what the commit does.

Follow these rules:

1. Keep the description concise.
2. Use imperative language.
3. Start the description with a lowercase letter.
4. Do not end the description with a period.
5. Avoid vague descriptions.
6. Mention the affected functionality when useful.
7. Avoid unnecessary technical details.

Recommended:

```text
feat(auth): add password reset functionality
```

Avoid:

```text
updated some files
```

```text
fix
```

```text
changes in authentication module
```

```text
made some improvements
```

---

## 6. Commit Message Examples

### Backend Examples

```text
feat(auth): add JWT authentication
feat(users): add user registration API
fix(api): handle invalid request payload
fix(database): resolve migration dependency issue
refactor(serializers): simplify user serialization
test(auth): add token refresh tests
chore(deps): update Django dependencies
```

### Frontend Examples

```text
feat(auth): implement login form
feat(dashboard): add dashboard overview
fix(auth): display validation errors
fix(routing): correct authentication redirect
refactor(services): centralize HTTP error handling
style(profile): improve profile page layout
test(auth): add login component tests
```

### Mobile Examples

```text
feat(auth): implement login screen
feat(profile): add profile editing
fix(api): handle network timeout
fix(navigation): resolve screen transition issue
refactor(storage): improve token storage
test(auth): add login validation tests
```

### Documentation Examples

```text
docs(readme): update project introduction
docs(git): add commit conventions
docs(architecture): document backend architecture
docs(api): add user endpoint documentation
chore(docs): reorganize documentation folders
```

---

## 7. Commit Body

For simple changes, a subject line is sufficient.

For complex changes, include a body explaining:

- Why the change was required.
- What was changed.
- Important implementation decisions.
- Any known limitations.

Example:

```text
feat(auth): implement JWT authentication

- Add access and refresh token support
- Add token refresh endpoint
- Configure authentication permissions
- Add authentication tests
```

Separate the subject from the body with a blank line.

---

## 8. Breaking Changes

If a commit introduces a breaking change, indicate it using `!` after the type or scope.

Example:

```text
feat(api)!: change authentication response format
```

Alternatively, include a `BREAKING CHANGE:` footer:

```text
feat(api): update user response structure

BREAKING CHANGE: The user API response now returns
profile details inside a nested profile object.
```

Breaking changes should be documented and communicated before integration.

---

## 9. Issue References

When a commit relates to a GitHub issue, include its reference in the commit body or footer.

Example:

```text
fix(auth): resolve login validation issue

Closes #24
```

Other supported references include:

```text
Refs #18
Related to #32
```

Use `Closes #<issue-number>` when the commit or associated Pull Request completes the issue.

---

## 10. Making Commits

Check the current working tree:

```bash
git status
```

Review changes:

```bash
git diff
```

Stage specific files:

```bash
git add path/to/file
```

Or stage all intended changes:

```bash
git add .
```

Commit:

```bash
git commit -m "feat(auth): add user login API"
```

Push:

```bash
git push
```

For a commit with a body:

```bash
git commit
```

Your configured editor will open so you can enter the subject and body.

---

## 11. Amending a Commit

If you need to correct the most recent commit before sharing it:

```bash
git commit --amend
```

To update only the commit message:

```bash
git commit --amend -m "feat(auth): improve login validation"
```

**Important:** Avoid amending commits that have already been pushed and shared with others unless the team explicitly agrees to rewrite the branch history.

---

## 12. Reverting a Commit

If a previously committed change needs to be undone, use:

```bash
git revert <commit-hash>
```

This creates a new commit that reverses the selected commit.

Example:

```bash
git revert a1b2c3d
```

Use `git revert` instead of rewriting shared history with `git reset`.

---

## 13. Commit Best Practices

1. Make small, focused commits.
2. Commit one logical change at a time.
3. Use the correct commit type.
4. Include a meaningful scope.
5. Write clear descriptions.
6. Avoid committing generated files unless required.
7. Never commit secrets, passwords, or API keys.
8. Do not commit unfinished or broken changes to shared branches.
9. Include relevant issue references.
10. Review staged changes before committing.
11. Keep commits relevant to the branch's purpose.
12. Use consistent conventions across all repositories.

---

## 14. Commit Message Quick Reference

```text
feat(auth): add user login API
fix(auth): resolve token validation issue
docs(api): update API documentation
style(frontend): format login component
refactor(users): simplify user service
test(auth): add authentication tests
chore(deps): update project dependencies
perf(api): optimize database queries
build(frontend): update Angular build configuration
ci(github): add automated test workflow
revert(auth): revert login API changes
```

---

## 15. Next Documentation

Continue with:

[`05-daily-development-workflow.md`](05-daily-development-workflow.md)

This document explains the standard daily development process, including synchronizing repositories, creating branches, making changes, committing, pushing, opening Pull Requests, and merging work.