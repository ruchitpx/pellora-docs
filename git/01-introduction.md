# 1. Introduction

## 1.1 Purpose

This documentation defines the Git and GitHub standards, version control practices, and repository management guidelines for the Pellora project.

The purpose is to maintain a consistent development workflow across all Pellora repositories, ensure proper source code management, maintain development history, and simplify collaboration as the project grows.

All developers working on Pellora should follow these guidelines.

## 1.2 Introduction to Git

Git is a distributed version control system used to track changes in source code and project files.

Git helps Pellora developers to:

- Track source code changes.
- Maintain development history.
- Work on multiple features independently.
- Manage different development branches.
- Revert unwanted changes.
- Collaborate without overwriting other developers' work.
- Maintain stable versions of the application.

## 1.3 Introduction to GitHub

GitHub is a cloud-based platform used to host Git repositories and manage software development activities.

Pellora uses GitHub for:

- Private repository hosting.
- Source code management.
- Branch and commit management.
- Pull requests and code reviews.
- Issue tracking.
- Project management.
- Release management.
- Version control collaboration.

## 1.4 Pellora GitHub Repositories

Pellora maintains four separate GitHub repositories.

| Repository | Purpose | Technology |
|---|---|---|
| `pellora-back` | Backend application and REST APIs | Python, Django, Django REST Framework, PostgreSQL |
| `pellora-front` | Web application | Angular, TypeScript |
| `pellora-app` | Mobile application | Flutter, Dart |
| `pellora-docs` | Project and technical documentation | Markdown |

All repositories are private.

The default branch for each repository is `main`.

### 1.4.1 pellora-back

Responsible for:

- Backend application development.
- REST API development.
- Authentication and authorization.
- Business logic.
- Database integration.
- API validation.
- Backend testing.
- Backend deployment.

### 1.4.2 pellora-front

Responsible for:

- Angular web application.
- User interface development.
- Frontend routing.
- API integration.
- State management.
- Form validation.
- Responsive design.
- Frontend testing.

### 1.4.3 pellora-app

Responsible for:

- Flutter mobile application.
- Android and iOS application development.
- API integration.
- Mobile user interface.
- Application state management.
- Mobile-specific functionality.

Mobile application development will begin after the web pilot is established.

### 1.4.4 pellora-docs

Responsible for:

- Project documentation.
- Technical documentation.
- System architecture.
- Database documentation.
- API documentation.
- Development guidelines.
- Git and GitHub documentation.
- Project roadmap.
- Architecture decision records.

## 1.5 Git Branching Overview

Pellora follows the GitHub Flow branching strategy.

The main development branches are:

| Branch | Purpose |
|---|---|
| `main` | Stable and deployable code |
| `feature/*` | New feature development |
| `fix/*` | Bug fixes |
| `docs/*` | Documentation changes |
| `chore/*` | Maintenance and configuration |
| `refactor/*` | Code restructuring |
| `hotfix/*` | Urgent production fixes |

All development work should be performed on separate branches and merged into `main` through pull requests.

Detailed branching rules are documented in [Branching Strategy](03-branching-strategy.md).

## 1.6 Standard Development Workflow

Every development task should follow this sequence:

1. Pull the latest changes from `main`.
2. Create a new development branch.
3. Implement the required changes.
4. Run relevant tests and quality checks.
5. Commit changes using the agreed commit convention.
6. Push the branch to GitHub.
7. Create a pull request.
8. Review and merge the pull request.
9. Delete the merged branch.

## 1.7 General Git Guidelines

All Pellora repositories should follow these rules:

- Keep the `main` branch stable.
- Never commit directly to `main`.
- Create separate branches for development tasks.
- Use meaningful branch names.
- Follow Conventional Commits.
- Use pull requests for merging changes.
- Test changes before creating pull requests.
- Never commit passwords, API keys, tokens, or `.env` files.
- Keep repository documentation updated.
- Delete branches after successful merging.

## 1.8 Documentation Structure

Git and GitHub documentation is maintained inside the `git/` directory of `pellora-docs`.

The documentation is divided into individual Markdown files covering setup, development workflow, branching, commits, pull requests, repository management, security, and troubleshooting.

Refer to [README.md](README.md) for the complete documentation index.