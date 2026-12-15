# Git Branching Strategy

## 1. Introduction

This document defines the Git branching strategy for all Pellora repositories.

The objective is to maintain a clean, predictable development workflow while allowing features, bug fixes, improvements, and releases to be developed safely.

This strategy applies to:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

All repositories follow the same branching conventions.

---

## 2. Branching Model

Pellora follows a simplified **GitHub Flow** branching model.

The primary branches are:

| Branch | Purpose |
|---|---|
| `main` | Stable and production-ready code |
| `feature/*` | New feature development |
| `fix/*` | Bug fixes |
| `hotfix/*` | Urgent production fixes |
| `refactor/*` | Code restructuring without intended behavior changes |
| `docs/*` | Documentation changes |
| `chore/*` | Maintenance and configuration tasks |

The `main` branch is the default branch in every repository.

Short-lived development branches are created from `main` and merged back through Pull Requests.

---

## 3. Main Branch Rules

The `main` branch represents the stable integration branch.

Rules:

1. Do not commit directly to `main`.
2. All changes must be submitted through Pull Requests.
3. Pull Requests must be reviewed before merging when another reviewer is available.
4. Automated checks should pass before merging.
5. Resolve all merge conflicts before merging.
6. Keep `main` deployable and stable.
7. Delete merged feature branches when they are no longer needed.

For a solo developer, a Pull Request can still be used to review changes and verify automated checks before merging.

---

## 4. Branch Naming Convention

Use lowercase letters and hyphens.

Branch names should clearly describe the task.

### Feature Branches

Format:

```text
feature/<feature-name>
```

Examples:

```text
feature/user-authentication
feature/user-profile
feature/payment-integration
feature/dashboard
```

Use feature branches when implementing new functionality.

### Bug Fix Branches

Format:

```text
fix/<bug-description>
```

Examples:

```text
fix/login-validation
fix/api-response-error
fix/profile-image-upload
```

Use fix branches for normal bugs that can be addressed through the regular development process.

### Hotfix Branches

Format:

```text
hotfix/<issue-description>
```

Examples:

```text
hotfix/payment-failure
hotfix/auth-token-expiry
hotfix/production-api-error
```

Use hotfix branches for urgent issues affecting production functionality.

### Refactoring Branches

Format:

```text
refactor/<component-or-module>
```

Examples:

```text
refactor/authentication-service
refactor/api-structure
refactor/database-models
```

Use refactor branches for internal code improvements that should not intentionally change external behavior.

### Documentation Branches

Format:

```text
docs/<documentation-topic>
```

Examples:

```text
docs/api-documentation
docs/system-architecture
docs/git-guidelines
```

Use documentation branches for README files, technical documentation, architecture documents, and other project documentation.

### Chore Branches

Format:

```text
chore/<task-description>
```

Examples:

```text
chore/update-dependencies
chore/configure-ci
chore/update-gitignore
```

Use chore branches for maintenance and repository configuration tasks.

---

## 5. Creating a New Branch

Always start by switching to `main` and pulling the latest changes.

```bash
git checkout main
git pull origin main
```

Create a feature branch:

```bash
git checkout -b feature/user-authentication
```

Push the new branch to GitHub:

```bash
git push -u origin feature/user-authentication
```

The `-u` option sets the upstream branch so future pushes can use:

```bash
git push
```

---

## 6. Working on a Feature Branch

Once the branch is created, perform development work normally.

Check the current branch:

```bash
git branch
```

Check working tree changes:

```bash
git status
```

Stage changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "feat(auth): add user authentication"
```

Push changes:

```bash
git push
```

Keep commits focused and meaningful.

Avoid combining unrelated features or fixes in a single commit.

---

## 7. Keeping Feature Branches Updated

If `main` receives new changes while a feature branch is being developed, update the feature branch.

First, fetch the latest remote changes:

```bash
git fetch origin
```

Switch to your feature branch:

```bash
git checkout feature/user-authentication
```

Merge the latest `main` into your branch:

```bash
git merge origin/main
```

Resolve any merge conflicts, test the changes, and push the updated branch:

```bash
git push
```

For this project, merging `main` into a feature branch is the recommended default. It avoids rewriting shared branch history.

---

## 8. Pull Request Workflow

When development is complete:

1. Push the feature branch to GitHub.
2. Open the repository on GitHub.
3. Create a Pull Request.
4. Set the base branch to `main`.
5. Set the compare branch to your feature branch.
6. Provide a meaningful title and description.
7. Link the related issue when applicable.
8. Review the code changes.
9. Run required checks.
10. Resolve review comments and merge conflicts.
11. Merge the Pull Request after approval and successful checks.

Recommended merge strategy:

**Squash and merge**

This keeps the `main` branch history clean by combining the feature branch commits into one commit.

Delete the feature branch after merging.

---

## 9. Hotfix Workflow

Hotfixes are used for urgent production problems.

Workflow:

1. Create a hotfix branch from the latest `main`.
2. Implement the smallest safe correction.
3. Add or update tests where applicable.
4. Run the relevant test suite.
5. Open a Pull Request against `main`.
6. Review and merge the Pull Request.
7. Deploy the fix through the normal release process.
8. Verify the production issue is resolved.

Example:

```bash
git checkout main
git pull origin main

git checkout -b hotfix/payment-failure

# Make the required changes

git add .
git commit -m "fix(payment): resolve payment processing failure"

git push -u origin hotfix/payment-failure
```

Hotfixes should not be used for normal feature development.

---

## 10. Working Across Multiple Repositories

Pellora uses separate repositories for backend, frontend, mobile, and documentation.

A feature may require changes in multiple repositories.

Example: User Authentication

| Repository | Possible changes |
|---|---|
| `pellora-back` | Authentication APIs, serializers, permissions, database models |
| `pellora-front` | Login screens, authentication services, route guards |
| `pellora-app` | Flutter login screens, authentication integration |
| `pellora-docs` | API specifications and authentication documentation |

Create separate branches in each affected repository.

Example:

```text
pellora-back:
feature/user-authentication

pellora-front:
feature/user-authentication

pellora-app:
feature/user-authentication

pellora-docs:
docs/user-authentication
```

Each repository must have its own commits and Pull Requests.

Do not attempt to use a single Git branch across multiple repositories.

---

## 11. Branch Lifecycle

Every development branch should follow this lifecycle:

```text
main
  |
  | Create branch
  v
feature/<feature-name>
  |
  | Development
  v
Commits and pushes
  |
  | Open Pull Request
  v
Code review and checks
  |
  | Merge
  v
main
  |
  | Delete branch
  v
Completed
```

Branches should remain short-lived whenever possible.

Avoid keeping unfinished feature branches for long periods without updates.

---

## 12. Switching Between Branches

To switch to `main`:

```bash
git checkout main
```

To switch to a feature branch:

```bash
git checkout feature/user-authentication
```

To list local branches:

```bash
git branch
```

To list remote branches:

```bash
git branch -r
```

To list all branches:

```bash
git branch -a
```

Before switching branches, commit or safely stash your uncommitted work.

---

## 13. Deleting Branches

After a Pull Request is merged, delete the local branch:

```bash
git branch -d feature/user-authentication
```

Delete the remote branch if it was not automatically deleted through GitHub:

```bash
git push origin --delete feature/user-authentication
```

Do not delete `main`.

---

## 14. Branch Protection Recommendations

Configure branch protection for `main` in each repository.

Recommended settings:

- Require Pull Requests before merging.
- Require at least one approval when another reviewer is available.
- Require successful CI checks before merging.
- Require branches to be up to date before merging, where practical.
- Block force pushes.
- Prevent deletion of `main`.

For a solo-maintained repository, configure these settings according to GitHub plan capabilities and team size. Avoid requiring an approval that nobody else can provide.

See `07-branch-protection.md` for detailed configuration.

---

## 15. Branch Naming Quick Reference

| Work Type | Prefix | Example |
|---|---|---|
| New feature | `feature/` | `feature/user-profile` |
| Bug fix | `fix/` | `fix/login-validation` |
| Urgent production fix | `hotfix/` | `hotfix/payment-error` |
| Refactoring | `refactor/` | `refactor/auth-service` |
| Documentation | `docs/` | `docs/api-reference` |
| Maintenance | `chore/` | `chore/update-dependencies` |

---

## 16. Important Rules

1. Always create development branches from the latest `main`.
2. Never directly commit to `main`.
3. Use descriptive branch names.
4. Keep branches focused on one logical task.
5. Do not mix unrelated changes in one branch.
6. Commit regularly.
7. Push work to GitHub regularly.
8. Use Pull Requests to merge changes.
9. Prefer squash merging for feature branches.
10. Delete branches after successful merging.
11. Use separate branches for each affected repository.
12. Never force-push to `main`.

---

## 17. Next Documentation

Continue with:

[`04-commit-message-convention.md`](04-commit-message-convention.md)

This document defines the commit message format, commit types, scopes, examples, and rules for maintaining a consistent Git history across Pellora.