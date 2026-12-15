# Daily Development Workflow

## 1. Introduction

This document defines the standard daily Git workflow for developing and maintaining the Pellora project.

It explains how to:

- Synchronize local repositories with GitHub.
- Create and manage development branches.
- Implement features and bug fixes.
- Commit and push changes.
- Open and merge Pull Requests.
- Keep multiple repositories synchronized.

This workflow applies to:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

---

## 2. Daily Workflow Overview

Every development task should follow this process:

```text
Start Development
       |
       v
Check Repository Status
       |
       v
Update Local Main Branch
       |
       v
Create Feature Branch
       |
       v
Implement Changes
       |
       v
Run Tests and Checks
       |
       v
Review Changes
       |
       v
Commit Changes
       |
       v
Push Feature Branch
       |
       v
Create Pull Request
       |
       v
Review and Merge
       |
       v
Delete Feature Branch
       |
       v
Update Local Main
       |
       v
Task Completed
```

---

## 3. Step 1: Open the Required Repository

Navigate to the Pellora workspace:

```bash
cd pellora
```

Choose the repository where the task will be implemented.

Example:

```bash
cd pellora-back
```

Always verify the current repository:

```bash
pwd
```

Check Git status:

```bash
git status
```

Make sure you are working in the intended repository before executing Git commands.

---

## 4. Step 2: Synchronize the Main Branch

Before starting a new task, update the local `main` branch.

```bash
git checkout main
git fetch origin
git pull origin main
```

This ensures your local branch contains the latest changes from GitHub.

If you have uncommitted work, save or safely stash it before switching branches.

Check the latest commit:

```bash
git log -1 --oneline
```

---

## 5. Step 3: Create a Development Branch

Create a new branch based on the task.

For a new feature:

```bash
git checkout -b feature/user-authentication
```

For a bug fix:

```bash
git checkout -b fix/login-validation
```

For documentation:

```bash
git checkout -b docs/authentication-guide
```

For maintenance:

```bash
git checkout -b chore/update-dependencies
```

Follow the naming conventions defined in:

[`03-branching-strategy.md`](03-branching-strategy.md)

---

## 6. Step 4: Implement Changes

Start implementing the task in the appropriate repository.

### Backend Development

Repository: `pellora-back`

Typical activities:

- Django models and migrations.
- Django REST Framework serializers.
- API views and endpoints.
- Authentication and authorization.
- Business logic and services.
- Database integration.
- Backend tests.

### Frontend Development

Repository: `pellora-front`

Typical activities:

- Angular components.
- Angular services.
- Routing and route guards.
- Forms and validation.
- API integration.
- State management.
- Responsive UI.
- Frontend tests.

### Mobile Development

Repository: `pellora-app`

Typical activities:

- Flutter screens and widgets.
- Dart services and models.
- API integration.
- Navigation.
- Local storage.
- Authentication.
- Mobile-specific functionality.
- Flutter tests.

### Documentation Development

Repository: `pellora-docs`

Typical activities:

- Project documentation.
- System architecture.
- Technical specifications.
- API documentation.
- Development guidelines.
- Roadmap updates.
- Deployment documentation.

Keep changes limited to the task assigned to the branch.

---

## 7. Step 5: Run Tests and Quality Checks

Before committing, run the relevant checks for the repository.

### Backend

From `pellora-back`:

```bash
python manage.py check
```

Run tests:

```bash
python manage.py test
```

If the project uses a configured virtual environment, activate it before executing these commands.

### Frontend

From `pellora-front`:

```bash
npm install
```

Run the configured test command:

```bash
npm test
```

Run the production build:

```bash
ng build
```

The exact test command may depend on the Angular project configuration.

### Mobile

From `pellora-app`:

```bash
flutter pub get
```

Analyze the project:

```bash
flutter analyze
```

Run tests:

```bash
flutter test
```

### Documentation

From `pellora-docs`:

- Check Markdown formatting.
- Verify internal links.
- Review spelling and grammar.
- Confirm code examples are readable.
- Check that documentation reflects the current implementation.

---

## 8. Step 6: Review Changes

Before committing, inspect the modified files.

Check status:

```bash
git status
```

Review unstaged changes:

```bash
git diff
```

Review staged changes:

```bash
git diff --cached
```

Check modified files:

```bash
git diff --name-only
```

Look for:

- Unintended changes.
- Debugging statements.
- Temporary files.
- Credentials or secrets.
- Incorrect configuration.
- Unnecessary dependencies.
- Missing tests.

Stage only the files relevant to the task.

```bash
git add path/to/file
```

Alternatively, stage all intended changes:

```bash
git add .
```

---

## 9. Step 7: Commit Changes

Use the Pellora commit message convention.

Example:

```bash
git commit -m "feat(auth): add user authentication"
```

Other examples:

```bash
git commit -m "fix(api): handle invalid request payload"

git commit -m "test(auth): add login API tests"

git commit -m "docs(api): document authentication endpoints"

git commit -m "chore(deps): update project dependencies"
```

Refer to:

[`04-commit-message-convention.md`](04-commit-message-convention.md)

for the complete commit message format.

---

## 10. Step 8: Push Changes to GitHub

Push the development branch:

```bash
git push -u origin feature/user-authentication
```

For subsequent pushes:

```bash
git push
```

Verify that the branch is available on GitHub.

Do not push feature work directly to `main`.

---

## 11. Step 9: Create a Pull Request

Open the corresponding GitHub repository.

Create a Pull Request with:

- Base branch: `main`
- Compare branch: your development branch

Example:

```text
Base: main
Compare: feature/user-authentication
```

Use a clear Pull Request title:

```text
feat(auth): implement user authentication
```

Include the following information in the description:

1. What was implemented?
2. Why was the change required?
3. Which files or modules were affected?
4. What tests were performed?
5. Are there any known limitations?
6. Is there a related GitHub issue?

See:

[`06-pull-request-guidelines.md`](06-pull-request-guidelines.md)

for the detailed Pull Request process.

---

## 12. Step 10: Review and Merge

Before merging:

- Review the complete code changes.
- Confirm that the implementation matches the requirement.
- Verify tests and quality checks.
- Resolve review comments.
- Resolve merge conflicts.
- Confirm that required CI checks pass.

Recommended merge method:

**Squash and merge**

After successful merging, delete the development branch from GitHub.

---

## 13. Step 11: Update Local Main Branch

After the Pull Request has been merged:

```bash
git checkout main
git pull origin main
```

Delete the local feature branch:

```bash
git branch -d feature/user-authentication
```

Check repository status:

```bash
git status
```

Your local repository is now synchronized with GitHub.

---

## 14. Working Across Multiple Pellora Repositories

Some tasks require changes in more than one repository.

Example: Implementing user authentication.

| Repository | Responsibility |
|---|---|
| `pellora-back` | Authentication APIs and backend logic |
| `pellora-front` | Angular login and registration interfaces |
| `pellora-app` | Flutter authentication screens |
| `pellora-docs` | Authentication and API documentation |

### Recommended Workflow

1. Understand the complete feature requirement.
2. Identify the affected repositories.
3. Create a separate branch in each repository.
4. Implement backend changes first when API contracts are involved.
5. Document or communicate the API contract.
6. Implement frontend and mobile integration.
7. Update documentation.
8. Test the complete integration.
9. Open separate Pull Requests for each repository.
10. Merge changes in a dependency-aware order.

Example branch names:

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

### Important

Git operations are independent for each repository.

A commit in `pellora-back` does not automatically update `pellora-front`, `pellora-app`, or `pellora-docs`.

Each repository must have its own branch, commits, and Pull Request.

---

## 15. Handling Uncommitted Changes

If you need to temporarily switch branches without committing your current work, use Git stash.

Save changes:

```bash
git stash push -m "temporary authentication work"
```

List stashes:

```bash
git stash list
```

Restore the latest stash and remove it from the stash list:

```bash
git stash pop
```

Apply a stash without removing it:

```bash
git stash apply
```

Stash is useful for temporary work, but it should not replace regular commits.

---

## 16. Handling Merge Conflicts

If Git reports a merge conflict:

1. Open the conflicting files.
2. Identify the conflicting sections.
3. Decide which changes should be retained.
4. Remove conflict markers.
5. Save the corrected files.
6. Run relevant tests.
7. Stage the resolved files.
8. Complete the merge.

Example:

```bash
git status
```

After resolving conflicts:

```bash
git add .
```

If resolving a normal merge:

```bash
git commit
```

If resolving a rebase:

```bash
git rebase --continue
```

Do not blindly accept one side of a conflict without understanding the changes.

---

## 17. Daily Git Command Reference

| Command | Purpose |
|---|---|
| `git status` | Check repository status |
| `git branch` | List local branches |
| `git checkout main` | Switch to main |
| `git pull origin main` | Update main |
| `git fetch origin` | Fetch remote changes |
| `git checkout -b feature/name` | Create a feature branch |
| `git add .` | Stage intended changes |
| `git diff` | Review unstaged changes |
| `git commit -m "message"` | Commit changes |
| `git push` | Push current branch |
| `git log --oneline` | View commit history |
| `git stash` | Temporarily save changes |
| `git merge origin/main` | Merge latest remote main |
| `git branch -d branch-name` | Delete a merged local branch |

---

## 18. Daily Development Checklist

### Before Development

- [ ] Open the correct repository.
- [ ] Check Git status.
- [ ] Switch to `main`.
- [ ] Pull the latest changes.
- [ ] Create a task-specific branch.

### During Development

- [ ] Implement only the intended task.
- [ ] Follow project coding standards.
- [ ] Write or update tests.
- [ ] Commit changes regularly.
- [ ] Use meaningful commit messages.
- [ ] Push changes regularly.

### Before Pull Request

- [ ] Review all modified files.
- [ ] Remove debugging code.
- [ ] Verify no secrets are included.
- [ ] Run relevant tests.
- [ ] Check the build.
- [ ] Confirm commit messages follow conventions.
- [ ] Push the latest changes.

### After Pull Request

- [ ] Complete review requirements.
- [ ] Resolve conflicts.
- [ ] Merge the Pull Request.
- [ ] Delete the development branch.
- [ ] Update local `main`.
- [ ] Verify the repository is clean.

---

## 19. Important Development Rules

1. Always synchronize `main` before starting new work.
2. Never develop directly on `main`.
3. Use one branch for one logical task.
4. Keep commits small and meaningful.
5. Test changes before opening a Pull Request.
6. Never commit secrets or environment files.
7. Do not mix unrelated changes.
8. Use separate Pull Requests for separate repositories.
9. Keep backend and frontend API contracts synchronized.
10. Update documentation when architecture or functionality changes.
11. Delete completed branches.
12. Keep the `main` branch stable.

---

## 20. Next Documentation

Continue with:

[`06-pull-request-guidelines.md`](06-pull-request-guidelines.md)

This document defines Pull Request naming, descriptions, review requirements, approval rules, merge strategies, and the standards for integrating changes into Pellora repositories.