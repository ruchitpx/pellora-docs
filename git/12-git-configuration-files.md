# Git Configuration Files

## 1. Purpose

This document defines the configuration files and repository-level settings used across Pellora repositories.

It covers:

- `.gitignore`
- `.gitattributes`
- `.editorconfig`
- `.gitmessage`
- `README.md`
- `LICENSE`
- `CONTRIBUTING.md`
- `CODEOWNERS`
- GitHub issue templates.
- Pull request templates.
- GitHub Actions configuration.

The objective is to maintain consistent development practices, reduce unnecessary files in Git, and standardize repository behavior.

---

## 2. Pellora Repositories

Pellora maintains four independent repositories:

| Repository | Technology |
|---|---|
| `pellora-back` | Python, Django, Django REST Framework |
| `pellora-front` | Angular, TypeScript |
| `pellora-app` | Flutter, Dart |
| `pellora-docs` | Markdown |

Each repository should maintain configuration files relevant to its technology and development workflow.

Not every configuration file needs to exist in every repository.

---

## 3. Recommended Configuration Files

| File | Purpose | Recommended |
|---|---|---|
| `.gitignore` | Exclude generated and local files | All repositories |
| `.gitattributes` | Control Git file attributes and line endings | All repositories |
| `.editorconfig` | Standardize editor formatting | All repositories |
| `.gitmessage` | Commit message template | Optional |
| `README.md` | Repository introduction | All repositories |
| `LICENSE` | Define usage and distribution rights | As decided |
| `CONTRIBUTING.md` | Contributor guidelines | All repositories |
| `CODEOWNERS` | Define code ownership | As needed |
| `.github/ISSUE_TEMPLATE/` | Issue templates | All repositories |
| `.github/pull_request_template.md` | Pull request template | All repositories |
| `.github/workflows/` | GitHub Actions automation | As needed |

---

## 4. `.gitignore`

The `.gitignore` file tells Git which untracked files and directories should be excluded from version control.

It helps prevent developers from committing:

- Dependencies.
- Build output.
- Temporary files.
- IDE configuration.
- Local environment files.
- Generated artifacts.
- Sensitive configuration.

### 4.1 Backend `.gitignore`

Repository: `pellora-back`

Example:

```gitignore
# Python cache
__pycache__/
*.py[cod]
*.pyo

# Virtual environments
venv/
.venv/
env/

# Environment variables
.env
.env.*
!.env.example

# Django
db.sqlite3
media/
staticfiles/

# Testing
.pytest_cache/
.coverage
htmlcov/

# Type checking
.mypy_cache/
.pyright/

# Build artifacts
build/
dist/
*.egg-info/

# Logs
*.log

# IDE
.idea/
.vscode/

# Operating system
.DS_Store
Thumbs.db
```

### 4.2 Frontend `.gitignore`

Repository: `pellora-front`

Example:

```gitignore
# Dependencies
node_modules/

# Angular build output
dist/
.angular/

# Testing
coverage/

# Logs
npm-debug.log*
yarn-debug.log*
pnpm-debug.log*

# Environment files
.env
.env.*
!.env.example

# Temporary files
*.tmp
*.log

# IDE
.idea/
.vscode/

# Operating system
.DS_Store
Thumbs.db
```

Angular environment TypeScript files may be intentionally committed when they contain public build configuration.

Do not ignore the application's environment configuration automatically.

### 4.3 Mobile `.gitignore`

Repository: `pellora-app`

Example:

```gitignore
# Dart
.dart_tool/
.packages
.pub-cache/
.pub/

# Flutter
build/
.flutter-plugins
.flutter-plugins-dependencies

# Environment files
.env
.env.*
!.env.example

# Android
android/local.properties
android/key.properties
*.jks
*.keystore

# iOS
Pods/
DerivedData/

# IDE
.idea/
.vscode/

# Operating system
.DS_Store
Thumbs.db
```

Review the generated Flutter `.gitignore` and preserve required Flutter-specific rules.

### 4.4 Documentation `.gitignore`

Repository: `pellora-docs`

Example:

```gitignore
# Local environment files
.env
.env.*
!.env.example

# Sensitive files
*.pem
*.key
*.p12
*.pfx

# Temporary files
*.log
*.tmp
*.bak

# Editor files
.idea/
.vscode/

# Operating system
.DS_Store
Thumbs.db
```

### 4.5 Important `.gitignore` Rules

- Do not ignore source code.
- Do not ignore required configuration files.
- Do not commit generated dependencies unnecessarily.
- Keep environment files out of Git.
- Review ignore rules when introducing new tools.
- Avoid overly broad patterns that hide important files.

**Important:** `.gitignore` does not remove files that are already tracked by Git.

To stop tracking an existing file:

```bash
git rm --cached .env
```

---

## 5. `.gitattributes`

The `.gitattributes` file defines how Git handles specific files.

It is useful for:

- Consistent line endings.
- Text and binary file identification.
- Diff behavior.
- Export rules.
- Cross-platform development.

Create a `.gitattributes` file in each repository.

### Recommended Configuration

```gitattributes
# Automatically detect text files
* text=auto

# Normalize common text files to LF
*.py text eol=lf
*.js text eol=lf
*.ts text eol=lf
*.tsx text eol=lf
*.html text eol=lf
*.css text eol=lf
*.scss text eol=lf
*.json text eol=lf
*.yaml text eol=lf
*.yml text eol=lf
*.md text eol=lf
*.dart text eol=lf
*.sql text eol=lf
*.sh text eol=lf

# Windows batch files
*.bat text eol=crlf
*.cmd text eol=crlf

# Binary files
*.png binary
*.jpg binary
*.jpeg binary
*.gif binary
*.webp binary
*.ico binary
*.pdf binary
*.zip binary
*.woff binary
*.woff2 binary
*.ttf binary
*.otf binary
```

This is a baseline configuration. Extend it when new file types are introduced.

### Why Line Ending Rules Matter

Different operating systems use different line-ending conventions.

| Operating System | Common Line Ending |
|---|---|
| Linux | LF |
| macOS | LF |
| Windows | CRLF |

Without consistent rules, Git may report unnecessary changes across entire files.

Using `.gitattributes` helps normalize text files.

### Apply Line Ending Normalization

After introducing or changing `.gitattributes`, normalization may be required.

```bash
git add --renormalize .
```

Review the resulting changes carefully before committing.

---

## 6. `.editorconfig`

The `.editorconfig` file helps maintain consistent formatting across different editors and IDEs.

Create this file in every repository.

### Recommended Configuration

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4

[*.md]
trim_trailing_whitespace = false

[*.json]
indent_size = 2

[*.yml]
indent_size = 2

[*.yaml]
indent_size = 2

[*.ts]
indent_size = 2

[*.html]
indent_size = 2

[*.scss]
indent_size = 2

[*.css]
indent_size = 2

[*.dart]
indent_size = 2

[*.py]
indent_size = 4
```

### Formatting Guidelines

| File Type | Indentation |
|---|---|
| Python | 4 spaces |
| TypeScript | 2 spaces |
| JavaScript | 2 spaces |
| HTML | 2 spaces |
| CSS / SCSS | 2 spaces |
| JSON | 2 spaces |
| YAML | 2 spaces |
| Dart | 2 spaces |
| Markdown | 2 spaces where indentation is needed |

EditorConfig settings are supported by many modern editors.

Use language-specific formatters and linters as the authoritative formatting tools where configured.

---

## 7. `.gitmessage`

Git supports a commit message template.

Pellora follows the Conventional Commits format.

An optional `.gitmessage` file can help developers follow the convention.

### Example

```text
# <type>(<scope>): <short description>

# Types:
# feat, fix, docs, style, refactor, test, chore, perf, ci, build

# Scope examples:
# auth, api, database, user, dashboard, mobile, config

# Keep the subject concise and imperative.
#
# Optional body:
# Explain why the change was made.
#
# Optional footer:
# Closes #123
```

### Configure the Template

Run:

```bash
git config --global commit.template ~/.gitmessage
```

This command assumes the template file is stored at `~/.gitmessage`.

On Windows, use the actual path where the file is saved:

```bash
git config --global commit.template "C:/Users/<USERNAME>/.gitmessage"
```

Verify configuration:

```bash
git config --global --get commit.template
```

This template is optional. Developers must still follow the commit convention documented in `04-commit-message-convention.md`.

---

## 8. `README.md`

Every repository must have a README file in its root directory.

The README should explain the repository's purpose and how to use it.

### Recommended README Structure

```markdown
# Repository Name

## Overview

Brief project description.

## Technology Stack

List technologies and frameworks.

## Features

List implemented features.

## Prerequisites

List required software and versions.

## Installation

Explain how to install dependencies.

## Configuration

Explain environment configuration.

## Running Locally

Provide development commands.

## Testing

Explain how to run tests.

## Project Structure

Describe important directories.

## Contribution Guidelines

Reference CONTRIBUTING.md.

## Documentation

Link relevant documentation.

## License

Mention the project's license.
```

Keep README instructions accurate and aligned with the actual implementation.

Do not document planned features as completed functionality.

---

## 9. `CONTRIBUTING.md`

Every repository should have contribution guidelines.

This file explains how developers should contribute to the repository.

Recommended topics:

- Development setup.
- Branch naming.
- Commit conventions.
- Pull request requirements.
- Testing expectations.
- Code formatting.
- Issue tracking.
- Review expectations.

The main Git documentation in `pellora-docs` should remain the authoritative reference for shared Git practices.

Repository-specific contribution instructions should link to the relevant documentation.

---

## 10. `CODEOWNERS`

The `CODEOWNERS` file defines automatic review requests for designated code owners.

GitHub supports placing it in:

```text
.github/CODEOWNERS
```

Example:

```text
# Backend
/                         @<GITHUB-USERNAME>

/authentication/          @<BACKEND-OWNER>
/api/                     @<BACKEND-OWNER>
/database/                @<BACKEND-OWNER>

# Configuration
/.github/                 @<REPOSITORY-MAINTAINER>
```

This is an illustrative example. Replace placeholders with actual GitHub usernames or teams.

### Guidelines

- Assign owners to important areas.
- Keep ownership information current.
- Use teams when available.
- Do not assign nonexistent users or teams.
- Combine CODEOWNERS with branch protection when review enforcement is required.

A CODEOWNERS file does not automatically enforce approval requirements by itself.

---

## 11. GitHub Issue Templates

Issue templates help contributors submit consistent and useful information.

Store issue templates in:

```text
.github/ISSUE_TEMPLATE/
```

Recommended structure:

```text
.github/
|
|-- ISSUE_TEMPLATE/
|   |
|   |-- bug_report.md
|   |-- feature_request.md
|   |-- task.md
|   |
|-- pull_request_template.md
|
|-- CODEOWNERS
```

### Bug Report Template

File:

`.github/ISSUE_TEMPLATE/bug_report.md`

```markdown
---
name: Bug Report
about: Report unexpected application behavior
title: "[BUG] "
labels: "type: bug"
assignees: ""
---

## Bug Summary

Describe the problem.

## Environment

- Repository:
- Environment:
- Version:

## Steps to Reproduce

1.
2.
3.

## Expected Behavior

Describe the expected result.

## Actual Behavior

Describe the actual result.

## Screenshots / Logs

Add relevant evidence.

## Acceptance Criteria

- [ ] Root cause is identified.
- [ ] Bug is fixed.
- [ ] Tests are updated.
```

### Feature Request Template

File:

`.github/ISSUE_TEMPLATE/feature_request.md`

```markdown
---
name: Feature Request
about: Suggest a new feature
title: "[FEATURE] "
labels: "type: feature"
assignees: ""
---

## Feature Summary

Describe the feature.

## Objective

Explain why the feature is needed.

## Requirements

- Requirement 1
- Requirement 2

## Expected Behavior

Describe the expected result.

## Acceptance Criteria

- [ ] Feature is implemented.
- [ ] Tests are added.
- [ ] Documentation is updated if required.

## Dependencies

List related issues or dependencies.
```

### Task Template

File:

`.github/ISSUE_TEMPLATE/task.md`

```markdown
---
name: Development Task
about: Track development or maintenance work
title: "[TASK] "
labels: "type: task"
assignees: ""
---

## Task Summary

Describe the task.

## Objective

Explain its purpose.

## Implementation Details

Describe the required work.

## Acceptance Criteria

- [ ] Task is completed.
- [ ] Relevant tests pass.
- [ ] Documentation is updated if required.

## Dependencies

List related tasks.
```

Ensure that the labels referenced in template metadata exist in the repository.

---

## 12. Pull Request Template

Store the pull request template at:

```text
.github/pull_request_template.md
```

Recommended template:

```markdown
## Summary

Describe the changes.

## Related Issues

Closes #

## Changes Made

- Change 1
- Change 2

## Testing

- [ ] Unit tests pass.
- [ ] Integration tests pass where applicable.
- [ ] Manual testing completed where required.

## Documentation

- [ ] Documentation updated.
- [ ] No documentation changes required.

## Checklist

- [ ] Code follows project conventions.
- [ ] Commit messages follow the convention.
- [ ] No secrets or sensitive information added.
- [ ] No unrelated changes included.
- [ ] Breaking changes are documented.

## Screenshots

Attach screenshots for UI changes.

## Additional Notes

Add relevant implementation details.
```

Customize testing and documentation checklists for each repository.

---

## 13. GitHub Actions Configuration

GitHub Actions workflow files are stored in:

```text
.github/workflows/
```

Example structure:

```text
.github/
|
|-- workflows/
|   |
|   |-- backend-ci.yml
|   |-- frontend-ci.yml
|   |-- mobile-ci.yml
|   |
|-- ISSUE_TEMPLATE/
|-- pull_request_template.md
|-- CODEOWNERS
```

Each repository should contain only the workflows relevant to its technology.

Examples:

| Repository | Possible Workflows |
|---|---|
| `pellora-back` | Python tests, linting, Django checks |
| `pellora-front` | Angular build, linting, tests |
| `pellora-app` | Flutter analyze, tests, build |
| `pellora-docs` | Markdown linting, link validation |

Workflow files must not contain hardcoded credentials.

Use GitHub Actions secrets or an approved secret-management service.

---

## 14. Recommended Repository Root Structure

The following structures are illustrative starting points, not mandatory final application architectures.

### Backend

```text
pellora-back/
|
|-- .github/
|   |-- ISSUE_TEMPLATE/
|   |-- workflows/
|   |-- pull_request_template.md
|   |-- CODEOWNERS
|
|-- .editorconfig
|-- .gitattributes
|-- .gitignore
|-- CONTRIBUTING.md
|-- README.md
|-- requirements.txt
```

### Frontend

```text
pellora-front/
|
|-- .github/
|   |-- ISSUE_TEMPLATE/
|   |-- workflows/
|   |-- pull_request_template.md
|   |-- CODEOWNERS
|
|-- .editorconfig
|-- .gitattributes
|-- .gitignore
|-- CONTRIBUTING.md
|-- README.md
|-- package.json
|-- angular.json
```

### Mobile

```text
pellora-app/
|
|-- .github/
|   |-- ISSUE_TEMPLATE/
|   |-- workflows/
|   |-- pull_request_template.md
|   |-- CODEOWNERS
|
|-- .editorconfig
|-- .gitattributes
|-- .gitignore
|-- CONTRIBUTING.md
|-- README.md
|-- pubspec.yaml
```

### Documentation

```text
pellora-docs/
|
|-- .github/
|   |-- ISSUE_TEMPLATE/
|   |-- workflows/
|   |-- pull_request_template.md
|   |-- CODEOWNERS
|
|-- .editorconfig
|-- .gitattributes
|-- .gitignore
|-- CONTRIBUTING.md
|-- README.md
|
|-- git/
|-- project/
|-- technical/
|-- system-design/
|-- roadmap/
```

The documentation directory names above are examples. Use the actual directory structure established for the Pellora documentation repository.

---

## 15. Adding Configuration Files to Existing Repositories

When adding a new configuration file:

1. Navigate to the appropriate repository.
2. Check whether an equivalent file already exists.
3. Review the existing configuration.
4. Add or update the required settings.
5. Validate the configuration.
6. Review the Git diff.
7. Commit the change.
8. Create a pull request.

Example:

```bash
git checkout main
git pull origin main

git checkout -b chore/add-repository-config

git status
git add .gitignore .gitattributes .editorconfig

git diff --cached

git commit -m "chore(config): add repository configuration files"

git push -u origin chore/add-repository-config
```

Create the pull request through GitHub.

Do not overwrite existing framework-generated configuration without reviewing it.

---

## 16. Configuration Maintenance Rules

Follow these rules:

- Keep configuration files small and understandable.
- Avoid unnecessary duplicate settings.
- Document unusual configuration decisions.
- Review configuration changes in pull requests.
- Remove obsolete settings.
- Keep editor and formatting rules consistent.
- Avoid committing generated or machine-specific files.
- Never place secrets in configuration files.
- Validate CI/CD workflow changes before merging.

Configuration files should support development rather than introduce unnecessary complexity.

---

## 17. Configuration Review Checklist

Before merging configuration changes:

- [ ] `.gitignore` excludes unnecessary files.
- [ ] Required source files are not ignored.
- [ ] `.gitattributes` uses consistent line-ending rules.
- [ ] `.editorconfig` matches project formatting standards.
- [ ] README instructions are accurate.
- [ ] CONTRIBUTING guidelines are current.
- [ ] CODEOWNERS entries are valid.
- [ ] Issue templates use existing labels.
- [ ] Pull request templates are appropriate.
- [ ] GitHub Actions workflows are valid.
- [ ] No credentials or sensitive information are included.

---

## 18. Final Guidelines

Pellora follows these configuration standards:

1. Maintain `.gitignore` in every repository.
2. Use `.gitattributes` for consistent Git file handling.
3. Use `.editorconfig` for shared formatting rules.
4. Maintain a clear README in every repository.
5. Document repository-specific contribution instructions.
6. Use issue and pull request templates.
7. Use CODEOWNERS where ownership needs to be defined.
8. Keep CI/CD workflows inside `.github/workflows/`.
9. Review existing configuration before replacing it.
10. Never store secrets in tracked configuration files.

Consistent repository configuration improves collaboration, reduces avoidable Git problems, and makes Pellora easier to maintain.