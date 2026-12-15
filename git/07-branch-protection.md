# GitHub Branch Protection

## 1. Introduction

This document defines the branch protection rules for all Pellora GitHub repositories.

Branch protection helps prevent accidental changes, unauthorized modifications, and unreviewed code from being merged into stable branches.

This document applies to:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

The primary branch to protect in every repository is:

```text
main
```

---

## 2. Purpose of Branch Protection

Branch protection provides the following benefits:

- Prevents accidental deletion of `main`.
- Prevents direct commits to stable branches.
- Requires Pull Requests for code integration.
- Enforces automated quality checks.
- Encourages code reviews.
- Prevents force pushes.
- Maintains a stable development history.

All Pellora repositories should use consistent protection policies.

---

## 3. Branch Protection Strategy

Pellora follows a Pull Request-based development workflow.

The recommended process is:

```text
Developer
    |
    v
Feature Branch
    |
    v
Implement Changes
    |
    v
Push to GitHub
    |
    v
Create Pull Request
    |
    v
Automated Checks
    |
    v
Code Review
    |
    v
Merge into main
```

Direct development on `main` should not be part of the normal workflow.

---

## 4. Recommended Protection Rules

Configure the following rules for the `main` branch.

| Rule | Recommendation |
|---|---|
| Require Pull Request before merging | Enabled |
| Require approvals | Enabled when another reviewer is available |
| Require status checks | Enabled when CI is configured |
| Require branches to be up to date | Recommended |
| Require conversation resolution | Enabled |
| Require linear history | Optional |
| Allow force pushes | Disabled |
| Allow branch deletion | Disabled |
| Require signed commits | Optional |
| Restrict who can push | Recommended for team repositories |

The exact available options depend on the GitHub repository settings and plan.

---

## 5. Configure Branch Protection on GitHub

Repeat these steps for each Pellora repository.

### Step 1: Open the Repository

Open the GitHub repository.

Example:

```text
pellora-back
```

Repeat for:

- `pellora-front`
- `pellora-app`
- `pellora-docs`

### Step 2: Open Repository Settings

Navigate to:

```text
Settings → Rules → Rulesets
```

GitHub also provides branch protection rules under:

```text
Settings → Branches
```

The available configuration interface may vary depending on repository settings and GitHub updates.

### Step 3: Create a Branch Protection Rule

Create a new branch ruleset or branch protection rule.

Use the following configuration:

| Setting | Value |
|---|---|
| Rule name | Protect Main |
| Target branch | `main` |
| Enforcement status | Active |

### Step 4: Enable Pull Request Requirements

Enable:

- Require a pull request before merging.
- Require conversation resolution before merging.
- Require approvals when another reviewer is available.

For team repositories, require at least one approval.

For solo development, do not configure a mandatory approval requirement that prevents the repository owner from merging their own Pull Requests.

### Step 5: Enable Status Checks

When CI/CD workflows are configured, enable required status checks.

Examples:

Backend:
- Django checks.
- Backend tests.
- Python linting.

Frontend:
- Angular build.
- TypeScript checks.
- Frontend tests.

Mobile:
- Flutter analysis.
- Flutter tests.

Documentation:
- Markdown linting.
- Link validation.

Only select status checks that have been configured and are consistently reported by GitHub Actions or another CI provider.

### Step 6: Restrict Force Pushes

Disable force pushes to `main`.

Force pushes can rewrite branch history and remove commits from the shared branch.

### Step 7: Prevent Branch Deletion

Enable the rule that prevents deletion of `main`.

This protects the primary integration branch from accidental removal.

### Step 8: Save the Rule

Save the configuration and verify that the ruleset is active.

---

## 6. Recommended Configuration for Pellora

Use the following baseline configuration across all repositories.

| Protection | Backend | Frontend | Mobile | Docs |
|---|---|---|---|---|
| Protect `main` | Yes | Yes | Yes | Yes |
| Require Pull Request | Yes | Yes | Yes | Yes |
| Require approval | Team-dependent | Team-dependent | Team-dependent | Team-dependent |
| Require CI checks | When configured | When configured | When configured | When configured |
| Resolve conversations | Yes | Yes | Yes | Yes |
| Block force push | Yes | Yes | Yes | Yes |
| Prevent deletion | Yes | Yes | Yes | Yes |

This creates a consistent development process across the Pellora ecosystem.

---

## 7. Solo Developer Configuration

If Pellora is being maintained by one developer, use a practical configuration.

Recommended:

- Protect `main`.
- Require Pull Requests.
- Block force pushes.
- Prevent branch deletion.
- Require successful automated checks when available.
- Review your own changes before merging.

Do not require another person's approval if no additional reviewer is available.

A Pull Request is still useful for solo development because it provides:

- A clear record of changes.
- A place to review code.
- Automated CI validation.
- A documented reason for integration.
- A history of completed work.

---

## 8. Team Development Configuration

When additional developers join Pellora, strengthen repository protection.

Recommended:

- Require at least one Pull Request approval.
- Require successful CI checks.
- Require conversation resolution.
- Restrict direct pushes to `main`.
- Require review for changes to critical modules.
- Assign code owners for important areas when needed.
- Prevent force pushes and branch deletion.

For sensitive changes involving authentication, payments, permissions, or database migrations, additional review may be appropriate.

---

## 9. CODEOWNERS Configuration

GitHub supports a `CODEOWNERS` file that identifies people responsible for reviewing changes to specific parts of a repository.

Create the file at:

```text
.github/CODEOWNERS
```

Example for `pellora-back`:

```text
# Backend code ownership

/app/auth/       @github-username
/app/users/      @github-username
/config/         @github-username
```

Example for `pellora-front`:

```text
# Frontend code ownership

/src/app/auth/       @github-username
/src/app/dashboard/  @github-username
/src/app/core/       @github-username
```

Example for `pellora-app`:

```text
# Mobile code ownership

/lib/features/auth/       @github-username
/lib/features/profile/    @github-username
/lib/core/                @github-username
```

Example for `pellora-docs`:

```text
# Documentation ownership

/git/             @github-username
/architecture/    @github-username
/technical/       @github-username
```

Replace `@github-username` with the actual GitHub username or team.

For a solo developer, CODEOWNERS is optional. It becomes more useful as the team grows.

---

## 10. GitHub Actions and Branch Protection

Branch protection becomes more effective when combined with automated CI workflows.

Example backend workflow:

```yaml
name: Backend CI

on:
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Django checks
        run: python manage.py check

      - name: Run tests
        run: python manage.py test
```

This is an illustrative workflow. The actual Python version, dependency installation, environment variables, database services, and test commands must match the backend implementation.

Once the workflow runs successfully and reports its status to GitHub, configure its status check as a required check.

Do not require a status check before the corresponding workflow has been configured and tested.

---

## 11. Handling Emergency Changes

In rare situations, an emergency production issue may require expedited integration.

Recommended process:

1. Create a hotfix branch.
2. Implement the smallest safe correction.
3. Run relevant tests.
4. Open a Pull Request.
5. Review the change.
6. Merge after required checks pass.
7. Deploy and verify the correction.

Avoid disabling branch protection as a routine shortcut.

If an administrator must temporarily change a protection rule, restore it immediately after the emergency and document the reason.

---

## 12. Verifying Branch Protection

After configuration, verify that protection is working.

Test the following:

- Attempt to create a direct commit on `main`.
- Confirm that Pull Requests are required.
- Confirm that required checks are enforced.
- Confirm that force pushes are blocked.
- Confirm that `main` cannot be deleted by ordinary repository contributors.

Do not test destructive operations against production data or important repository history.

---

## 13. Branch Protection Maintenance

Review branch protection settings whenever:

- A new developer joins.
- Repository permissions change.
- CI/CD workflows are added or removed.
- New critical modules are introduced.
- GitHub changes repository settings.
- Development and release workflows change.

Keep all four Pellora repositories aligned with the same baseline policy.

---

## 14. Important Rules

1. Always protect the `main` branch.
2. Do not allow normal development directly on `main`.
3. Require Pull Requests for integration.
4. Enable automated checks when available.
5. Prevent force pushes.
6. Prevent accidental deletion of `main`.
7. Configure approvals according to team size.
8. Keep repository protection settings consistent.
9. Do not bypass protection without a valid reason.
10. Review protection settings periodically.

---

## 15. Next Documentation

Continue with:

[`08-issues-labels-and-milestones.md`](08-issues-labels-and-milestones.md)

This document defines how Pellora uses GitHub Issues, labels, milestones, task tracking, and feature planning across repositories.