# Environment Management

## 1. Purpose

This document defines how Pellora manages configuration across development, testing, staging, and production environments.

The goals are to:

- Keep environment-specific settings separate from application code.
- Prevent development configuration from reaching production.
- Protect credentials, API keys, and other sensitive information.
- Make deployments repeatable and predictable.
- Ensure backend, frontend, and mobile applications use the correct environment.
- Reduce configuration errors during development and release.

Environment configuration must remain consistent across all Pellora repositories.

---

## 2. Environment Overview

Pellora uses the following environments.

| Environment | Purpose | Users |
|---|---|---|
| Local | Individual development | Developers |
| Development | Shared development and integration | Development team |
| Testing | Automated and manual testing | QA and developers |
| Staging | Pre-production validation | QA, product, and selected stakeholders |
| Production | Live application | Customers, providers, and administrators |

Not every environment needs a separate deployment initially. The project can begin with local development, testing, staging, and production, adding a shared development environment when required.

### 2.1 Local

Used by developers on their machines.

Characteristics:

- Local Django backend.
- Local PostgreSQL database or Docker database.
- Angular development server.
- Flutter emulator, simulator, or physical device.
- Development credentials.
- Debugging enabled.
- Test email and notification integrations where possible.

### 2.2 Development

Used for integrating changes from different developers.

Characteristics:

- Shared backend environment.
- Shared development database.
- Development frontend deployment.
- Test accounts and sample data.
- Development integrations.
- Frequent deployments.

### 2.3 Testing

Used to validate application behavior.

Characteristics:

- Automated test execution.
- Isolated test database.
- Controlled test data.
- Mocked or sandbox integrations.
- No real customer transactions.
- Repeatable test execution.

Testing may run inside CI rather than requiring a permanently deployed environment.

### 2.4 Staging

Used to validate a release before production.

Characteristics:

- Production-like configuration.
- Production-like database structure.
- HTTPS enabled.
- Debugging disabled.
- Test accounts and synthetic data.
- Sandbox integrations where available.
- Deployment and migration validation.

Staging should resemble production as closely as practical without exposing real customer data unnecessarily.

### 2.5 Production

The live Pellora environment.

Characteristics:

- Real customers and providers.
- Production database.
- Production credentials.
- HTTPS required.
- Debugging disabled.
- Restricted administrative access.
- Monitoring and alerting.
- Scheduled backups.
- Controlled deployments.

Production must never use development credentials or development databases.

---

## 3. Configuration Management Principles

Pellora follows these principles.

### 3.1 Configuration Outside Source Code

Environment-specific values must not be hardcoded into application source code.

Examples include:

- Database connection details.
- API base URLs.
- Secret keys.
- Authentication signing keys.
- Email credentials.
- Storage credentials.
- Third-party API keys.
- External service endpoints.

Applications should read these values through environment variables or an appropriate platform configuration mechanism.

### 3.2 Separate Configuration from Secrets

Not every environment variable is sensitive.

Examples of non-secret configuration:

```env
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=staging-api.example.com
TIME_ZONE=Asia/Kolkata
LOG_LEVEL=INFO
```

Examples of sensitive configuration:

```env
DJANGO_SECRET_KEY=<secret>
DATABASE_PASSWORD=<secret>
JWT_SIGNING_KEY=<secret>
EMAIL_PASSWORD=<secret>
```

Sensitive values must be stored in a secure secrets manager or protected deployment configuration.

### 3.3 Safe Defaults

Applications must fail safely when required production configuration is missing.

For example:

- Production must not silently enable debug mode.
- Missing database credentials must prevent startup.
- Missing secret keys must prevent startup.
- Missing allowed-host configuration must not result in unrestricted access.
- External integrations must not silently use development endpoints in production.

### 3.4 Consistency Across Environments

The application should behave consistently across environments.

Differences should be limited to intentional configuration, infrastructure, credentials, and integrations.

Business rules must not change merely because an application is running in staging or production.

---

## 4. Backend Environment Configuration

The Django backend uses environment variables for configuration.

A recommended configuration structure is:

```text
pellora-back/
├── config/
├── apps/
├── tests/
├── requirements/
├── .env.example
├── .gitignore
├── manage.py
└── requirements.txt
```

The actual project structure may differ.

### 4.1 Example Backend Environment Variables

The following is an illustrative `.env.example`:

```env
# Application
DJANGO_SETTINGS_MODULE=config.settings.local
DJANGO_SECRET_KEY=replace-me
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DATABASE_NAME=pellora
DATABASE_USER=pellora
DATABASE_PASSWORD=replace-me
DATABASE_HOST=localhost
DATABASE_PORT=5432

# Timezone
TIME_ZONE=Asia/Kolkata

# CORS and CSRF
CORS_ALLOWED_ORIGINS=http://localhost:4200
CSRF_TRUSTED_ORIGINS=http://localhost:4200

# Authentication
ACCESS_TOKEN_LIFETIME_MINUTES=15
REFRESH_TOKEN_LIFETIME_DAYS=7

# Email
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=True
DEFAULT_FROM_EMAIL=no-reply@example.com

# Storage
MEDIA_STORAGE_BACKEND=local

# Logging
LOG_LEVEL=DEBUG
```

Values are examples, not a finalized production configuration.

The actual variable names must match the Django settings implementation.

### 4.2 Django Settings Organization

A recommended settings organization is:

```text
config/
└── settings/
    ├── __init__.py
    ├── base.py
    ├── local.py
    ├── development.py
    ├── test.py
    ├── staging.py
    └── production.py
```

Responsibilities:

| File | Responsibility |
|---|---|
| `base.py` | Shared application settings |
| `local.py` | Developer machine settings |
| `development.py` | Shared development settings |
| `test.py` | Automated testing settings |
| `staging.py` | Pre-production settings |
| `production.py` | Live environment settings |

Environment-specific files should import common settings and override only the required values.

### 4.3 Production Configuration

Production must enforce secure settings.

Example:

```python
DEBUG = False

SECURE_SSL_REDIRECT = True

SESSION_COOKIE_SECURE = True

CSRF_COOKIE_SECURE = True

SECURE_CONTENT_TYPE_NOSNIFF = True
```

Additional security settings must be configured according to the deployment architecture.

For example, proxy SSL handling and trusted proxy headers must only be enabled when the reverse proxy is correctly configured.

The production application must also define:

- Allowed hosts.
- CORS origins.
- CSRF trusted origins.
- Database connection settings.
- Secret keys.
- Email configuration.
- Storage configuration.
- Logging configuration.

---

## 5. Frontend Environment Configuration

The Angular application requires environment-specific API endpoints and feature configuration.

Recommended structure:

```text
pellora-front/
├── src/
│   ├── app/
│   └── environments/
│       ├── environment.ts
│       ├── environment.development.ts
│       └── environment.production.ts
├── angular.json
└── package.json
```

The exact environment file replacement configuration depends on the Angular CLI project setup.

### 5.1 Development Environment

Example:

```typescript
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8000/api/v1',
  appName: 'Pellora',
};
```

### 5.2 Production Environment

Example:

```typescript
export const environment = {
  production: true,
  apiBaseUrl: 'https://api.example.com/api/v1',
  appName: 'Pellora',
};
```

Replace placeholder domains with the actual deployment domains.

### 5.3 Frontend Configuration Rules

- Do not include backend secrets in Angular environment files.
- Assume all frontend configuration is publicly accessible to users.
- Do not store database credentials in frontend code.
- Do not store private API keys in frontend bundles.
- Use HTTPS for staging and production API communication.
- Keep API URL configuration centralized.
- Avoid scattering environment-specific URLs throughout components and services.

Angular environment files are generally bundled into the application during builds. They must not be treated as secure storage.

---

## 6. Mobile Environment Configuration

The Flutter application must support separate development, staging, and production configurations.

Recommended configuration approach:

- Use Dart compile-time environment values.
- Keep environment-specific API URLs outside business logic.
- Avoid committing sensitive values.
- Use separate application identifiers when practical for different deployment environments.

### 6.1 Development Configuration

Example:

```bash
flutter run \
  --dart-define=APP_ENV=development \
  --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

For local development:

| Platform | Backend URL |
|---|---|
| Android emulator | `http://10.0.2.2:8000` |
| iOS simulator | `http://localhost:8000` |
| Physical device | Developer machine's reachable LAN address |

The physical device and development computer must be able to communicate over the local network.

### 6.2 Staging Configuration

```bash
flutter build apk \
  --dart-define=APP_ENV=staging \
  --dart-define=API_BASE_URL=https://staging-api.example.com/api/v1
```

### 6.3 Production Configuration

```bash
flutter build appbundle \
  --dart-define=APP_ENV=production \
  --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

These commands are examples. Actual build commands may include signing, flavor, and platform-specific configuration.

### 6.4 Mobile Configuration Rules

- Never embed backend secret keys in the mobile application.
- Do not assume compile-time values are secret.
- Use secure storage for authentication tokens.
- Separate development and production push notification configuration.
- Use HTTPS in staging and production.
- Verify the API endpoint before releasing a build.
- Avoid shipping development endpoints in production builds.

---

## 7. Database Environment Separation

Each environment must use an appropriate database.

| Environment | Database |
|---|---|
| Local | Local PostgreSQL |
| Development | Development PostgreSQL |
| Testing | Isolated test database |
| Staging | Staging PostgreSQL |
| Production | Production PostgreSQL |

### 7.1 Database Rules

- Never connect local development to the production database by default.
- Never use production credentials in local development.
- Keep database passwords outside source control.
- Use separate database users and credentials for different environments.
- Apply migrations through controlled deployment procedures.
- Restrict production database network access.
- Enable appropriate backups for staging and production.
- Avoid using real customer information in development and testing.

### 7.2 Database Migration Consistency

All environments must use the same committed Django migration history.

Before deploying a release:

1. Review pending migrations.
2. Validate migrations in CI.
3. Apply migrations to staging.
4. Verify application compatibility.
5. Apply migrations to production through the approved release process.

A rollback of application code does not automatically reverse database migrations.

Use backward-compatible migration strategies when possible.

---

## 8. External Service Configuration

Pellora may integrate with several external services.

Each integration must support environment-specific credentials and endpoints.

| Integration | Development | Staging | Production |
|---|---|---|---|
| Email | Console or test provider | Test account | Production account |
| Push notifications | Development project | Staging project | Production project |
| WhatsApp | Test configuration | Test configuration | Approved production integration |
| Maps | Development key | Restricted staging key | Production key |
| Payments | Sandbox | Sandbox | Live credentials |

Some integrations may not be available in the initial release.

### 8.1 Email

Development should use console output or a test email service.

Staging should use a controlled test account.

Production should use the approved production email provider.

### 8.2 Push Notifications

Use separate Firebase configuration where practical.

Ensure that staging notifications cannot accidentally reach production users.

### 8.3 WhatsApp

The initial implementation may use WhatsApp click-to-chat links.

If an official WhatsApp Business API integration is introduced later, its credentials and webhook configuration must be managed separately for each environment.

### 8.4 Payment Integrations

When payment processing is introduced:

- Use sandbox credentials outside production.
- Never use live payment credentials in development.
- Validate webhook signatures.
- Separate webhook endpoints by environment.
- Verify payment state on the backend.

---

## 9. Environment Files and Git Management

Environment files containing actual secrets must never be committed.

Recommended `.gitignore` entries:

```gitignore
# Environment files
.env
.env.*
!.env.example

# Python
__pycache__/
*.py[cod]
.venv/

# Node
node_modules/
dist/

# Flutter
.dart_tool/
.flutter-plugins
.flutter-plugins-dependencies
build/

# Local files
*.log
*.sqlite3

# IDE
.idea/
.vscode/
```

Adjust these entries according to repository requirements.

Some IDE configuration files may be intentionally shared with the team. Do not ignore useful project configuration without reviewing it.

### 9.1 Example Files

Every repository should provide an example configuration file where useful.

Examples:

```text
pellora-back/.env.example
pellora-front/.env.example
pellora-app/.env.example
```

Example files must contain:

- Required variable names.
- Safe placeholder values.
- Short descriptions where needed.
- No actual passwords or credentials.

### 9.2 Developer Setup

A new developer should be able to:

1. Clone the repository.
2. Read the setup documentation.
3. Copy the example configuration.
4. Enter local values.
5. Install dependencies.
6. Start the application.
7. Connect to the local database and required services.

Do not commit the developer's actual `.env` file.

---

## 10. Secrets Management

Secrets must be handled separately from normal application configuration.

Examples:

- Django secret key.
- Database password.
- JWT signing key.
- Email password.
- Storage access keys.
- Push notification credentials.
- Payment provider credentials.
- External API tokens.

### 10.1 Development

Developers may use local `.env` files that are excluded from Git.

### 10.2 CI/CD

Use protected GitHub Actions secrets or environment-specific secrets.

Prefer short-lived identity-based authentication, such as OIDC, when the deployment platform supports it.

### 10.3 Staging and Production

Use a secure secrets manager or the deployment platform's protected secret configuration.

Restrict access according to job responsibilities.

### 10.4 Secret Rotation

Secrets should be rotated:

- When exposure is suspected.
- When an employee or contractor with access leaves.
- According to the provider's security requirements.
- As part of planned security maintenance.

After rotation, verify that all dependent applications and services use the updated values.

---

## 11. Environment Access Control

Access to environments must be controlled.

| Role | Local | Development | Staging | Production |
|---|---|---|---|---|
| Developer | Full | Appropriate access | Limited | Restricted |
| QA | As needed | Appropriate access | Full testing access | No routine access |
| DevOps | As needed | Administrative | Administrative | Controlled administrative |
| Administrator | As needed | As authorized | As authorized | Restricted |

The actual access model should reflect team size and operational responsibilities.

### 11.1 Production Access

Production access should follow these rules:

- Use individual accounts.
- Require strong authentication.
- Grant minimum required permissions.
- Avoid shared administrator credentials.
- Log privileged operations where possible.
- Review access periodically.
- Revoke access when no longer required.

---

## 12. Feature Flags and Environment-Specific Features

Some application capabilities may need controlled activation.

Examples:

- Payment integration.
- Provider mobile dashboard.
- Promotional campaigns.
- Experimental booking features.
- New notification channels.

Feature flags should be used when a feature requires controlled rollout or temporary activation.

Important rules:

- Do not use feature flags as a replacement for authorization.
- Enforce permissions on the backend.
- Do not expose privileged operations through frontend-only checks.
- Keep flag values environment-specific.
- Remove temporary flags when no longer needed.

For sensitive functionality, the backend must independently validate whether an operation is permitted.

---

## 13. Configuration Validation

Applications should validate configuration during startup or deployment.

Examples of validation:

- Required variables are present.
- Database credentials are valid.
- Production debug mode is disabled.
- Allowed hosts are configured.
- Production endpoints use HTTPS.
- Secret values are not placeholders.
- External service credentials match the intended environment.

Invalid production configuration should prevent deployment or startup rather than silently falling back to unsafe defaults.

Do not print secret values in validation errors or application logs.

---

## 14. Environment Deployment Workflow

A standard deployment flow is:

```mermaid
flowchart TD
    A["Code committed"] --> B["CI validation"]
    B --> C{"Checks passed?"}
    C -->|No| D["Fix and recommit"]
    D --> B
    C -->|Yes| E["Deploy to development or test"]
    E --> F["Integration testing"]
    F --> G["Deploy to staging"]
    G --> H["Release validation"]
    H --> I{"Approved?"}
    I -->|No| J["Fix or reject release"]
    J --> B
    I -->|Yes| K["Deploy to production"]
    K --> L["Health checks and monitoring"]
```

### 14.1 Development Deployment

- Triggered by approved development changes.
- Uses development configuration.
- Uses development database and integrations.
- Validated through integration tests.

### 14.2 Staging Deployment

- Triggered by a release candidate.
- Uses staging configuration.
- Applies reviewed database migrations.
- Runs smoke and acceptance tests.
- Requires release validation.

### 14.3 Production Deployment

- Requires an approved release.
- Uses production secrets and configuration.
- Applies reviewed migrations.
- Performs health checks.
- Monitors errors after deployment.
- Uses the documented rollback or recovery procedure when required.

Refer to the CI/CD pipeline documentation for detailed automation.

---

## 15. Configuration Change Management

Changes to environment configuration must be reviewed.

Examples:

- Changing API base URLs.
- Updating database connection settings.
- Changing email providers.
- Rotating credentials.
- Enabling new integrations.
- Modifying CORS or CSRF settings.

A configuration change should document:

- What changed.
- Which environment is affected.
- Why the change is required.
- Whether a deployment is needed.
- Whether application restarts are required.
- How the change will be validated.
- How to recover if the change fails.

Never include secret values in change documentation.

---

## 16. Common Environment Problems

| Problem | Possible Cause | Resolution |
|---|---|---|
| Backend cannot connect to database | Incorrect credentials or host | Verify database configuration |
| Angular cannot access API | Incorrect API URL or CORS settings | Check frontend and backend configuration |
| Flutter cannot reach local backend | Incorrect emulator or device address | Use the correct platform-specific URL |
| Production application starts with debug enabled | Incorrect settings selection | Enforce production settings validation |
| Email is not delivered | Invalid provider configuration | Check credentials and provider logs |
| Push notifications fail | Incorrect Firebase configuration | Verify project and device registration |
| Migration fails | Schema or migration conflict | Review migration history and database state |
| Staging uses production services | Incorrect environment credentials | Separate staging and production configuration |

---

## 17. Environment Management Checklist

### Local Development

- [ ] Local configuration is documented.
- [ ] `.env.example` is available.
- [ ] Actual `.env` files are excluded from Git.
- [ ] Local database connection works.
- [ ] Frontend API URL is correct.
- [ ] Flutter API URL is correct.
- [ ] Development integrations are configured safely.

### Testing

- [ ] Test database is isolated.
- [ ] Test data is controlled.
- [ ] External services are mocked or sandboxed.
- [ ] Tests do not depend on production credentials.

### Staging

- [ ] Production-like configuration is used.
- [ ] Debug mode is disabled.
- [ ] HTTPS is enabled.
- [ ] Staging database is separate.
- [ ] Staging integrations are isolated.
- [ ] Release validation is completed.

### Production

- [ ] Production secrets are securely stored.
- [ ] Debug mode is disabled.
- [ ] HTTPS is enforced.
- [ ] Allowed hosts are configured.
- [ ] Database access is restricted.
- [ ] Backups are configured.
- [ ] Monitoring is enabled.
- [ ] Deployment access is restricted.
- [ ] Health checks pass.

---

## 18. Related Documentation

- [Development Environment](development-environment.md)
- [Docker Setup](docker-setup.md)
- [Docker Compose](docker-compose.md)
- [GitHub Actions](github-actions.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Infrastructure Architecture](infrastructure-architecture.md)
- [Backend Environment Variables](../backend/environment-variables.md)
- [Frontend Environment Configuration](../frontend/environment-configuration.md)
- [Mobile Environment Configuration](../mobile/environment-configuration.md)
- [Backend Security](../backend/security.md)
- [Mobile Security](../mobile/security.md)
- [Secrets Management](secrets-management.md)