# Git Development Practices

## 1. Purpose

This document defines the recommended Git development practices for the Pellora project.

Its objectives are to:

- Maintain clean and understandable Git history.
- Keep the `main` branch stable.
- Improve collaboration between developers.
- Reduce merge conflicts.
- Maintain consistent repository structures.
- Protect source code and sensitive information.
- Support independent development across multiple repositories.
- Make code reviews and releases predictable.

These practices apply to all Pellora repositories:

| Repository | Purpose | Primary Technology |
|---|---|---|
| `pellora-back` | Backend services and APIs | Python, Django, DRF |
| `pellora-front` | Web application | Angular, TypeScript |
| `pellora-app` | Mobile application | Flutter, Dart |
| `pellora-docs` | Project and technical documentation | Markdown |

---

## 2. Core Git Principles

All developers should follow these principles.

### 2.1 Keep Main Stable

The `main` branch must always represent the stable, reviewed state of the repository.

- Do not develop directly on `main`.
- Do not commit unfinished work to `main`.
- Use feature branches for development.
- Merge changes through pull requests.
- Ensure required checks pass before merging.

### 2.2 Use Small, Focused Changes

Each branch and pull request should address a specific task.

Avoid combining unrelated changes in one pull request.

For example:

**Good:**
- Add user registration API.
- Fix login validation.
- Update authentication documentation.

**Avoid:**
- Add authentication, redesign dashboard, update dependencies, and rewrite documentation in one pull request.

Smaller changes are easier to review, test, and maintain.

### 2.3 Maintain Readable Git History

Use meaningful branch names and commit messages.

Recommended commit format:

```text
<type>(<scope>): <short description>
```

Examples:

```text
feat(auth): add user registration
fix(api): correct token validation
docs(git): update branching strategy
refactor(user): simplify profile service
```

Refer to `04-commit-message-convention.md` for the complete convention.

### 2.4 Review Before Merging

Every pull request should be reviewed before merging.

Reviewers should check:

- Correctness.
- Code quality.
- Security.
- Testing.
- Maintainability.
- Documentation.
- Compatibility with related repositories.

For a solo maintainer, perform a deliberate self-review and run all relevant checks before merging.

---

## 3. Repository Organization

Each Pellora repository must maintain a clear and understandable structure.

### 3.1 General Repository Files

Where applicable, maintain:

```text
repository/
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── .gitignore
├── .gitattributes
├── .editorconfig
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

Not every file is required immediately. Add files when they serve a clear project need.

### 3.2 Backend Repository

Example structure:

```text
pellora-back/
├── .github/
├── config/
├── apps/
├── tests/
├── requirements/
├── scripts/
├── .env.example
├── .gitignore
├── manage.py
└── README.md
```

Recommended practices:

- Keep Django applications logically separated.
- Keep environment-specific settings outside committed secrets.
- Organize database migrations with their respective applications.
- Add automated tests for important business logic.
- Keep dependency declarations consistent.
- Document API behavior and configuration.

### 3.3 Frontend Repository

Example structure:

```text
pellora-front/
├── .github/
├── src/
├── public/
├── e2e/
├── angular.json
├── package.json
├── package-lock.json
├── tsconfig.json
├── .gitignore
└── README.md
```

Recommended practices:

- Organize Angular code by feature or domain.
- Keep reusable components and services organized.
- Commit the appropriate dependency lockfile.
- Avoid committing generated build output.
- Keep API configuration environment-aware.
- Add tests for important components and services.

### 3.4 Mobile Repository

Example structure:

```text
pellora-app/
├── .github/
├── android/
├── ios/
├── lib/
├── test/
├── integration_test/
├── assets/
├── pubspec.yaml
├── pubspec.lock
├── analysis_options.yaml
├── .gitignore
└── README.md
```

Recommended practices:

- Organize Dart code by feature or domain.
- Keep reusable widgets and services separate.
- Commit dependency lockfiles for the application.
- Avoid committing generated build output.
- Protect signing credentials.
- Test platform-specific changes.

### 3.5 Documentation Repository

Example structure:

```text
pellora-docs/
├── .github/
├── project/
├── architecture/
├── technical/
├── git/
├── roadmap/
├── api/
├── deployment/
├── README.md
└── .gitignore
```

Recommended practices:

- Use descriptive filenames.
- Keep documentation organized by topic.
- Use consistent Markdown formatting.
- Update documentation when implementation changes.
- Avoid duplicate or conflicting documentation.
- Verify relative links before merging.

These structures are examples and can evolve as the project grows.

---

## 4. Branch Management Practices

Pellora follows a simplified GitHub Flow.

### 4.1 Main Branch

The `main` branch is the stable integration branch.

It should contain only reviewed and approved changes.

### 4.2 Feature Branches

Create a separate branch for every feature or task.

Examples:

```text
feature/123-user-registration
feature/124-user-login
feature/125-user-profile
```

### 4.3 Bug Fix Branches

Use:

```text
fix/126-login-validation
fix/127-api-response
```

### 4.4 Documentation Branches

Use:

```text
docs/128-update-api-documentation
docs/129-update-git-guide
```

### 4.5 Maintenance Branches

Use:

```text
chore/130-update-dependencies
refactor/131-cleanup-authentication
hotfix/132-production-login-fix
```

Refer to `03-branching-strategy.md` for detailed branch naming and lifecycle rules.

### 4.6 Branch Naming Rules

- Use lowercase letters.
- Separate words using hyphens.
- Use the appropriate branch prefix.
- Include an issue number when available.
- Keep names short and descriptive.
- Avoid spaces and special characters.

---

## 5. Commit Best Practices

### 5.1 Commit Frequently

Commit when a meaningful unit of work is complete.

Avoid:
- One enormous commit containing unrelated changes.
- Commits with no meaningful description.
- Committing unfinished or broken work to shared branches.

### 5.2 Write Clear Commit Messages

Good examples:

```text
feat(auth): add refresh token support
fix(user): validate email uniqueness
test(api): add registration endpoint tests
docs(api): document authentication endpoints
chore(deps): update Django dependencies
```

Avoid:

```text
update
changes
final
fix
work
test
```

### 5.3 Review Changes Before Committing

Use:

```bash
git status
git diff
git diff --cached
```

Stage specific files when practical:

```bash
git add path/to/file
```

Avoid staging unrelated files.

### 5.4 Avoid Unnecessary Amendments

Amending a commit is useful for correcting a recent local commit:

```bash
git commit --amend
```

Do not amend commits that other developers already depend on without coordinating the history change.

---

## 6. Daily Development Practices

Follow this workflow for normal development.

### Step 1: Open the Repository

```bash
cd pellora-back
```

Replace the repository name when working on another project component.

### Step 2: Check Current Status

```bash
git status
```

### Step 3: Update Main

```bash
git checkout main
git pull origin main
```

### Step 4: Create a Feature Branch

```bash
git checkout -b feature/123-user-registration
```

### Step 5: Implement Changes

Make the required changes and run relevant local checks.

### Step 6: Review Changes

```bash
git status
git diff
```

### Step 7: Commit Changes

```bash
git add .
git commit -m "feat(auth): add user registration"
```

Prefer staging specific files instead of `git add .` when unrelated files may be present.

### Step 8: Push the Branch

```bash
git push -u origin feature/123-user-registration
```

### Step 9: Create a Pull Request

Open a pull request targeting `main`.

### Step 10: Review and Merge

- Complete required reviews.
- Resolve feedback.
- Ensure checks pass.
- Merge using the repository's configured strategy.

### Step 11: Update Local Main

```bash
git checkout main
git pull origin main
```

### Step 12: Clean Up the Feature Branch

```bash
git branch -d feature/123-user-registration
```

Delete the remote branch if it has not already been deleted:

```bash
git push origin --delete feature/123-user-registration
```

---

## 7. Multi-Repository Development Practices

Pellora is maintained through four independent repositories.

A single feature may require coordinated changes across multiple repositories.

### 7.1 Keep Repository Histories Independent

Each repository has its own:

- Git history.
- Main branch.
- Feature branches.
- Commits.
- Pull requests.
- Release tags.

Never assume a branch created in one repository exists in another.

### 7.2 Use Matching Task References

When one task affects multiple repositories, use a common issue or task reference where possible.

Example:

| Repository | Branch |
|---|---|
| `pellora-back` | `feature/123-user-registration` |
| `pellora-front` | `feature/123-user-registration` |
| `pellora-app` | `feature/123-user-registration` |
| `pellora-docs` | `docs/123-user-registration` |

The names may be similar, but these are separate branches in separate repositories.

### 7.3 Coordinate API Changes

When backend and frontend changes are related:

1. Agree on the API contract.
2. Implement the backend changes.
3. Document the request and response formats.
4. Coordinate frontend integration.
5. Test both sides.
6. Merge the related pull requests in a planned order.

For mobile integration, follow the same API contract.

### 7.4 Update Documentation

When a feature changes system behavior, update relevant documentation in `pellora-docs`.

Examples:

- API changes.
- Database schema changes.
- Authentication changes.
- Deployment changes.
- Architecture changes.
- Configuration changes.

### 7.5 Track Cross-Repository Dependencies

Clearly identify which pull requests depend on other pull requests.

Do not merge dependent changes before their required components are ready.

---

## 8. Code Review Practices

Code review is an important part of maintaining project quality.

### 8.1 Review Scope

A reviewer should verify:

- The pull request solves the intended issue.
- Changes are limited to the intended scope.
- Naming and structure are consistent.
- Error handling is appropriate.
- Security concerns are addressed.
- Tests cover important behavior.
- Documentation is updated where necessary.

### 8.2 Review Comments

Review comments should be:

- Clear.
- Respectful.
- Specific.
- Actionable.
- Related to the code change.

### 8.3 Pull Request Size

Prefer focused pull requests that can be reviewed without excessive context switching.

If a task becomes too large, split it into logical parts when possible.

### 8.4 Before Approval

Confirm that:

- Requested changes are addressed.
- Automated checks pass.
- Merge conflicts are resolved.
- The target branch is correct.
- No sensitive information is included.

---

## 9. Testing and Quality Practices

Git workflows should support reliable testing.

### 9.1 Backend Quality Checks

Recommended checks:

```bash
python manage.py check
python manage.py test
```

Add project-specific linting and formatting checks when configured.

### 9.2 Frontend Quality Checks

Recommended checks depend on the scripts configured in `package.json`.

Typical examples:

```bash
npm install
npm run build
npm test
```

### 9.3 Mobile Quality Checks

```bash
flutter pub get
flutter analyze
flutter test
```

### 9.4 Documentation Quality Checks

```bash
git diff --check
```

Also review Markdown rendering and relative links.

### 9.5 Continuous Integration

Use GitHub Actions to automate appropriate checks.

Typical CI checks include:

- Dependency installation.
- Code formatting.
- Linting.
- Unit tests.
- Build verification.
- Security checks.

Required checks should be configured through repository branch protection or rulesets.

---

## 10. Repository Hygiene

Keep repositories clean and maintainable.

### 10.1 Avoid Committing Generated Files

Do not commit unnecessary:

- Build output.
- Temporary files.
- Cache directories.
- Local IDE state.
- Test artifacts.
- Operating system metadata.

Use `.gitignore` to exclude files that should not be tracked.

### 10.2 Keep Dependencies Controlled

- Review dependency changes.
- Commit appropriate lockfiles.
- Avoid unnecessary dependency upgrades.
- Document major dependency changes.
- Test after upgrading dependencies.

### 10.3 Avoid Large Binary Files

Do not commit large generated files, archives, or unrelated binary assets.

For legitimate large assets, evaluate an appropriate storage solution or Git LFS.

### 10.4 Keep Documentation Current

Update documentation when a change affects how developers build, configure, test, deploy, or maintain the system.

---

## 11. Security Best Practices

Security is mandatory across all repositories.

### 11.1 Never Commit Secrets

Never commit:

- Passwords.
- API keys.
- Database credentials.
- Private keys.
- Access tokens.
- Production environment files.
- Signing credentials.

### 11.2 Use Environment Examples

Commit sanitized configuration examples such as:

```text
.env.example
```

Do not place real credentials in example files.

### 11.3 Protect GitHub Access

- Enable appropriate account security.
- Use SSH keys or approved HTTPS authentication.
- Apply least-privilege repository permissions.
- Review access periodically.
- Revoke unused credentials.

### 11.4 Review Dependencies

Use dependency scanning and security alerts where available.

Investigate security warnings rather than ignoring them.

### 11.5 Handle Exposed Credentials

If a credential is accidentally committed:

1. Revoke or rotate it immediately.
2. Notify the maintainer.
3. Identify affected repositories.
4. Remove it from current files.
5. Clean Git history if necessary.
6. Verify that the old credential no longer works.

Refer to `11-secrets-and-sensitive-files.md` for detailed security procedures.

---

## 12. Git Commands Developers Should Know

| Command | Purpose |
|---|---|
| `git status` | Check repository status |
| `git branch` | List local branches |
| `git branch -a` | List all branches |
| `git checkout main` | Switch to main |
| `git checkout -b feature/example` | Create and switch to a branch |
| `git pull origin main` | Update local main |
| `git fetch origin` | Fetch remote changes |
| `git add <file>` | Stage a file |
| `git commit -m "message"` | Create a commit |
| `git push -u origin <branch>` | Push a branch |
| `git log --oneline` | Review commit history |
| `git diff` | Review unstaged changes |
| `git diff --cached` | Review staged changes |
| `git stash` | Temporarily save changes |
| `git merge` | Merge branches |
| `git restore <file>` | Discard unstaged file changes |
| `git reflog` | Inspect recent HEAD movements |

Refer to `13-git-command-reference.md` for detailed command usage.

---

## 13. Practices to Avoid

The following practices should be avoided.

| Avoid | Recommended Practice |
|---|---|
| Direct commits to `main` | Use feature branches |
| Unclear commit messages | Follow commit conventions |
| Very large pull requests | Keep changes focused |
| Force-pushing shared branches | Coordinate history changes |
| Committing secrets | Use secure configuration |
| Ignoring merge conflicts | Resolve and test carefully |
| Committing generated files | Configure `.gitignore` |
| Unreviewed dependency updates | Review and test changes |
| Mixing unrelated repository changes | Keep repository work independent |
| Merging failed CI checks | Fix the underlying issue |
| Deleting branches without checking | Verify branch status first |
| Rewriting shared history casually | Obtain maintainer approval |

---

## 14. Developer Checklist

### Before Development

- [ ] Correct repository selected.
- [ ] Local `main` updated.
- [ ] Working tree checked.
- [ ] Correct feature branch created.
- [ ] Related issues and requirements reviewed.

### During Development

- [ ] Changes are focused.
- [ ] Code follows project conventions.
- [ ] Meaningful commits created.
- [ ] Relevant tests executed.
- [ ] No credentials or private information added.
- [ ] Documentation updated where required.

### Before Pull Request

- [ ] Latest relevant changes integrated.
- [ ] Git diff reviewed.
- [ ] No accidental files included.
- [ ] Commit messages are meaningful.
- [ ] Tests and builds pass.
- [ ] Pull request targets `main`.
- [ ] Description explains the changes.

### Before Merge

- [ ] Review completed.
- [ ] Required approvals obtained.
- [ ] CI checks passed.
- [ ] Merge conflicts resolved.
- [ ] Related repository dependencies considered.
- [ ] Documentation is consistent.

### After Merge

- [ ] Local `main` updated.
- [ ] Merged feature branch cleaned up.
- [ ] Related tasks updated.
- [ ] Release requirements reviewed.

---

## 15. Final Development Standards

Every developer working on Pellora is expected to:

1. Follow the documented Git workflow.
2. Maintain clean and understandable repository history.
3. Keep `main` stable.
4. Use focused feature branches.
5. Follow commit message conventions.
6. Review code before merging.
7. Run appropriate tests.
8. Protect credentials and sensitive information.
9. Keep documentation synchronized with implementation.
10. Coordinate changes across repositories.

These practices should evolve as Pellora grows, while preserving the fundamental principles of stable branches, reviewed changes, secure development, and maintainable Git history.