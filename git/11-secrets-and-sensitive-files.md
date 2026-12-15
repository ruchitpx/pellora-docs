# Secrets and Sensitive Files

## 1. Purpose

This document defines the security practices for managing secrets and sensitive files in Pellora repositories.

It covers:

- Environment variables.
- Database credentials.
- Django secret keys.
- API keys and access tokens.
- Authentication credentials.
- SSH keys.
- Cloud provider credentials.
- Mobile application configuration.
- Git ignore rules.
- Secret exposure prevention.
- Credential rotation.

The objective is to prevent sensitive information from being committed to GitHub or exposed through application code, logs, documentation, or build artifacts.

---

## 2. Security Principles

All Pellora repositories must follow these principles:

1. Never commit real credentials to Git.
2. Never expose private keys or access tokens.
3. Keep development, staging, and production secrets separate.
4. Use environment variables or approved secret-management systems.
5. Commit example configuration files without real values.
6. Restrict access to production credentials.
7. Rotate credentials immediately if they are exposed.
8. Avoid printing secrets in application logs.
9. Never store passwords directly in source code.
10. Review sensitive-file changes before merging pull requests.

**Important:** Making a GitHub repository private does not make committing secrets safe.

Private repositories can still be accessed by authorized collaborators, integrations, CI/CD systems, and other permitted applications.

---

## 3. Types of Sensitive Information

The following information must never be committed to Git.

| Category | Examples |
|---|---|
| Database credentials | PostgreSQL passwords |
| Application secrets | Django `SECRET_KEY` |
| API credentials | Third-party API keys |
| Authentication secrets | JWT signing keys, OAuth client secrets |
| Cloud credentials | AWS, Azure, or other provider credentials |
| SSH credentials | Private SSH keys |
| Certificates | Private TLS certificates and keys |
| Personal information | Sensitive user data |
| Payment credentials | Payment gateway secret keys |
| Access tokens | GitHub personal access tokens |
| Encryption keys | Application encryption keys |

Public configuration values may be committed when they do not contain credentials or confidential information.

---

## 4. Environment Configuration Strategy

Pellora should use environment-specific configuration.

Recommended environments:

| Environment | Purpose |
|---|---|
| Development | Local development |
| Testing | Automated testing |
| Staging | Pre-production verification |
| Production | Live application |

Each environment should have its own configuration and secrets.

Example:

```text
Development
    |
    |-- Local environment variables
    |
Testing
    |
    |-- Test environment variables
    |
Staging
    |
    |-- Staging secrets
    |
Production
    |
    |-- Production secrets
```

Never reuse production credentials for local development or testing.

---

## 5. Environment Files

Environment files may contain sensitive values.

Common examples:

```text
.env
.env.local
.env.development
.env.production
.env.test
```

These files should not be committed when they contain secrets.

### Example Environment File

Backend example:

```env
DJANGO_SECRET_KEY=replace-with-a-local-secret
DJANGO_DEBUG=True

DATABASE_URL=postgresql://username:password@localhost:5432/pellora

ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:4200
```

This is an illustrative local configuration. Never replace the placeholders with actual production credentials in a committed file.

### Example Configuration File

Create an example file such as:

```text
.env.example
```

Example:

```env
DJANGO_SECRET_KEY=
DJANGO_DEBUG=True

DATABASE_URL=

ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:4200
```

The example file documents required configuration without containing real secrets.

---

## 6. Repository-Specific Security Guidelines

### 6.1 Backend — `pellora-back`

The backend may contain sensitive configuration related to:

- Django secret key.
- PostgreSQL credentials.
- Email service credentials.
- JWT signing secrets.
- OAuth credentials.
- External API keys.
- Cloud storage credentials.

Recommended configuration:

```env
DJANGO_SECRET_KEY=
DJANGO_DEBUG=
DATABASE_URL=
ALLOWED_HOSTS=
CORS_ALLOWED_ORIGINS=
EMAIL_HOST=
EMAIL_PORT=
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
```

Security requirements:

- Never hardcode `SECRET_KEY`.
- Never use production database credentials locally.
- Disable Django debug mode in production.
- Restrict allowed hosts.
- Protect administrative credentials.
- Avoid exposing sensitive configuration through API responses.
- Keep database backups protected.

### 6.2 Frontend — `pellora-front`

Angular applications require special attention because frontend code runs in users' browsers.

Anything included in a browser-delivered application should be treated as potentially public.

Never place these values in Angular application configuration:

- Private API keys.
- Database passwords.
- Django secret keys.
- JWT signing secrets.
- OAuth client secrets.
- Cloud provider private credentials.

Public configuration values may include:

```typescript
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8000/api'
};
```

The API base URL is generally not a secret.

**Important:** Environment files bundled into an Angular application are not secure storage. Build-time replacement does not make confidential values private.

Sensitive operations must be performed by the backend.

### 6.3 Mobile — `pellora-app`

Flutter applications may contain configuration required for:

- API base URLs.
- Application identifiers.
- Public service configuration.
- Build environment selection.

Never assume that values compiled into a mobile application are secret.

Do not embed:

- Database credentials.
- Backend private keys.
- Private API credentials.
- Server-side signing secrets.

Use secure platform storage for sensitive user credentials, such as authentication tokens.

Examples include platform-backed secure storage mechanisms.

### 6.4 Documentation — `pellora-docs`

Documentation must never contain actual credentials.

Do not publish:

- Production environment files.
- Private database connection strings.
- Access tokens.
- Passwords.
- Private certificates.
- SSH private keys.
- Confidential infrastructure details.

Use placeholders in documentation:

```text
DATABASE_URL=<DATABASE_CONNECTION_STRING>
DJANGO_SECRET_KEY=<DJANGO_SECRET_KEY>
API_KEY=<API_KEY>
```

Documentation should explain how to configure secrets without exposing their values.

---

## 7. Git Ignore Configuration

Every repository should maintain an appropriate `.gitignore` file.

### 7.1 Backend `.gitignore`

Example:

```gitignore
# Python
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

# IDE
.idea/
.vscode/

# Operating system
.DS_Store
Thumbs.db
```

### 7.2 Frontend `.gitignore`

Example:

```gitignore
# Dependencies
node_modules/

# Build output
dist/
.angular/
coverage/

# Environment files
.env
.env.*
!.env.example

# Logs
npm-debug.log*
yarn-debug.log*

# IDE
.idea/
.vscode/

# Operating system
.DS_Store
Thumbs.db
```

Angular environment TypeScript files are often intentionally committed because they contain public build configuration. Do not ignore them automatically.

Review the generated Angular project structure and ignore only files that contain actual local secrets.

### 7.3 Mobile `.gitignore`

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

# IDE
.idea/
.vscode/

# Android
android/local.properties
android/key.properties
*.jks
*.keystore

# iOS
Pods/
DerivedData/

# Operating system
.DS_Store
Thumbs.db
```

Review signing configuration carefully. Release signing keys and credentials must never be committed.

### 7.4 Documentation `.gitignore`

Example:

```gitignore
# Local environment files
.env
.env.*
!.env.example

# Credentials and private keys
*.pem
*.key
*.p12
*.pfx

# Local temporary files
*.log
*.tmp
.DS_Store
Thumbs.db

# Editor files
.idea/
.vscode/
```

Documentation examples should use placeholders rather than actual secrets.

---

## 8. Important `.gitignore` Rules

A `.gitignore` file prevents untracked files from being added accidentally.

However, it does not automatically remove files that Git already tracks.

For example, if `.env` was committed previously, adding it to `.gitignore` will not remove it from the repository.

To stop tracking an already committed file:

```bash
git rm --cached .env
```

Commit the change:

```bash
git add .gitignore
git commit -m "chore(git): stop tracking environment file"
```

The file remains on the local machine but is removed from future repository snapshots.

This does not remove the secret from previous Git history.

If a secret was committed, rotate it immediately.

---

## 9. Local Development Setup

Developers should create local environment files from example files.

Example:

```bash
cp .env.example .env
```

Then configure local values.

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

For each repository, follow its own setup instructions.

Do not copy production credentials into local environment files.

---

## 10. Secret Management in CI/CD

Automated workflows may require credentials for:

- Database access.
- Cloud deployments.
- Container registries.
- Package publishing.
- External services.
- Application signing.

Use GitHub Actions secrets or an approved external secret-management service.

Example workflow:

```yaml
name: Backend Tests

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
          python-version: '3.x'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        env:
          DJANGO_SECRET_KEY: ${{ secrets.DJANGO_SECRET_KEY }}
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
        run: |
          python manage.py test
```

This is an illustrative workflow. Adjust dependency installation and environment configuration to match the actual backend project.

### CI/CD Security Rules

- Store sensitive values in GitHub Actions secrets or approved secret managers.
- Never print secrets in workflow logs.
- Avoid exposing secrets to untrusted pull request workflows.
- Restrict production deployment permissions.
- Use environment protection rules where available.
- Prefer short-lived credentials when supported.
- Review third-party GitHub Actions before using them.
- Pin third-party actions to verified commit SHAs where practical.

---

## 11. GitHub Secrets Organization

GitHub supports secrets at different levels.

| Secret Scope | Purpose |
|---|---|
| Repository secrets | Used by one repository |
| Environment secrets | Used by a deployment environment |
| Organization secrets | Shared across authorized repositories |

Recommended organization:

**Backend repository**
- `DJANGO_SECRET_KEY`
- `PRODUCTION_DATABASE_URL`
- `EMAIL_HOST_PASSWORD`

**Frontend repository**
- Deployment credentials.
- Hosting provider credentials.

**Mobile repository**
- Release signing credentials.
- Store publishing credentials.

**Documentation repository**
- Deployment credentials if documentation publishing is automated.

Only create secrets that are genuinely required.

Do not share production secrets with repositories that do not need them.

---

## 12. SSH Keys and GitHub Authentication

SSH private keys must never be committed to Git.

Examples of sensitive files:

```text
id_rsa
id_ed25519
*.pem
*.ppk
```

Use SSH authentication for GitHub access.

Verify SSH authentication:

```bash
ssh -T git@github.com
```

Never share:

- SSH private keys.
- Personal access tokens.
- Recovery codes.
- Authentication cookies.
- Passwords.

If a credential is exposed, revoke or rotate it immediately.

---

## 13. Database Security

Pellora uses PostgreSQL.

Database credentials must be stored securely.

Example connection string:

```text
postgresql://username:password@host:5432/database
```

Never commit real database connection strings.

Recommended practices:

- Use separate databases for development, testing, staging, and production.
- Use separate credentials for each environment.
- Apply least-privilege database permissions.
- Avoid using PostgreSQL superuser credentials for application access.
- Restrict network access to production databases.
- Protect database backups.
- Rotate credentials when necessary.

Production database access should be limited to authorized personnel and approved services.

---

## 14. Handling Exposed Secrets

If a secret is accidentally committed or exposed, treat it as compromised.

Follow this procedure:

### Step 1: Revoke or Rotate the Secret

Examples:

- Generate a new API key.
- Change the database password.
- Rotate the Django secret key.
- Revoke the exposed access token.
- Replace compromised certificates.

Do this immediately.

### Step 2: Identify the Exposure

Determine:

- Which repository was affected.
- Which branch or commit contained the secret.
- Whether the repository was accessed by others.
- Whether CI/CD logs or artifacts exposed it.
- Whether the credential was used.

### Step 3: Remove the Secret from Current Files

Remove the sensitive value and replace it with secure configuration.

Add the relevant file patterns to `.gitignore`.

### Step 4: Review Git History

Removing a secret from the latest commit does not remove it from earlier commits.

Git history rewriting may be required to remove exposed material from repository history.

Use approved history-rewriting procedures and coordinate with collaborators before performing them.

### Step 5: Investigate and Document

Record:

- Incident details.
- Affected credential.
- Rotation actions.
- Exposure scope.
- Corrective actions.

Never include the exposed secret itself in the incident report.

---

## 15. Secret Scanning

Enable GitHub secret scanning and push protection where available for the repositories.

These features help detect known credential patterns and prevent accidental secret commits.

Additional options include:

- Pre-commit secret scanning.
- CI/CD secret scanning.
- Dependency vulnerability scanning.
- Manual security reviews.

Secret scanning is a preventive control, not a guarantee.

Unknown or custom credentials may not be detected automatically.

---

## 16. Sensitive Information in Logs

Application logs must not expose confidential information.

Never log:

- Passwords.
- Access tokens.
- Refresh tokens.
- API keys.
- Database connection strings.
- Private keys.
- Full authentication headers.
- Sensitive personal information.

Example of unsafe logging:

```python
logger.info("User login request: %s", request.data)
```

This may expose passwords or other sensitive request fields.

Prefer:

```python
logger.info("User login attempted")
```

Log only the information necessary for debugging, monitoring, and auditing.

---

## 17. Credential Rotation Policy

Rotate credentials when:

- A credential is exposed.
- An employee or collaborator loses access.
- A third-party service requires rotation.
- A security incident occurs.
- A credential reaches its defined expiration.
- An access token is no longer needed.

Use the following general process:

1. Generate a replacement credential.
2. Update the approved secret store.
3. Update dependent services.
4. Verify application functionality.
5. Revoke the previous credential.
6. Document the rotation.

Avoid unnecessary credential rotation that causes operational disruption without improving security.

---

## 18. Pull Request Security Checklist

Before merging a pull request, verify:

- [ ] No passwords are committed.
- [ ] No API keys are committed.
- [ ] No private keys are committed.
- [ ] No production environment files are committed.
- [ ] No database credentials are exposed.
- [ ] No sensitive logs are introduced.
- [ ] `.gitignore` is appropriate.
- [ ] Example configuration uses placeholders.
- [ ] CI/CD secrets are referenced securely.
- [ ] Frontend and mobile configuration contains no private server credentials.

If a pull request contains exposed secrets, do not merge it until the issue is resolved.

---

## 19. Security Responsibility

All contributors are responsible for protecting sensitive information.

| Responsibility | Owner |
|---|---|
| Local environment security | Individual developer |
| Repository security | Repository maintainers |
| GitHub access management | Organization administrators |
| CI/CD secret management | Authorized maintainers |
| Production credentials | Authorized operations personnel |
| Security incident response | Project maintainers |

Access should follow the principle of least privilege.

---

## 20. Final Guidelines

Pellora follows these security rules:

1. Never commit real secrets.
2. Use `.env.example` for configuration documentation.
3. Keep environment files out of Git.
4. Never embed private credentials in frontend or mobile applications.
5. Store CI/CD secrets in approved secret-management systems.
6. Protect SSH private keys.
7. Separate database credentials by environment.
8. Prevent sensitive information from appearing in logs.
9. Enable available secret-scanning protections.
10. Rotate exposed credentials immediately.
11. Review sensitive configuration changes before merging.
12. Treat GitHub repository privacy as an additional access control, not a replacement for secret management.

Security must be considered throughout development, testing, deployment, and maintenance.