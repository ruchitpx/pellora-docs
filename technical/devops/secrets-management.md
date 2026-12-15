# Secrets Management

## 1. Purpose

This document defines how Pellora manages sensitive configuration values, credentials, tokens, certificates, and other secrets across development, testing, staging, and production environments.

Secrets management is essential for protecting:

- Customer information.
- Provider and staff information.
- Database access.
- Backend APIs.
- Authentication systems.
- Third-party integrations.
- Deployment infrastructure.
- Application signing credentials.

The objective is to ensure that secrets are stored securely, accessed only by authorized systems, rotated when necessary, and never exposed through source code or application logs.

---

## 2. Scope

Secrets may be required by all Pellora repositories:

| Repository | Potential secrets |
|---|---|
| `pellora-back` | Database credentials, Django secret key, JWT configuration, email credentials |
| `pellora-front` | Normally no private runtime secrets |
| `pellora-app` | Signing credentials and service configuration |
| `pellora-docs` | Normally no application secrets |

The backend is the primary holder of server-side integration credentials.

Frontend and mobile applications must never contain private server credentials.

---

## 3. What Is a Secret?

A secret is any sensitive value that should not be publicly accessible.

Examples include:

| Secret Type | Example |
|---|---|
| Database password | PostgreSQL password |
| Django secret key | `SECRET_KEY` |
| API credentials | Private API keys |
| JWT signing key | Token signing secret |
| Email credentials | SMTP password |
| Storage credentials | Object storage access keys |
| Payment credentials | Payment gateway secret key |
| Webhook secret | Webhook signature verification secret |
| OAuth credentials | Client secret |
| Mobile signing credentials | Android keystore and passwords |
| Push notification credentials | Server-side Firebase credentials |

Not every configuration value is secret.

For example:

- Application name.
- Public API base URL.
- Frontend feature flags.
- Public Firebase client configuration.

These may be environment-specific but are not automatically confidential.

---

## 4. Secrets Management Principles

Pellora follows these principles:

1. Never commit secrets to Git.
2. Never expose server-side secrets to browsers or mobile applications.
3. Use separate credentials for different environments.
4. Grant only the permissions required.
5. Rotate credentials when necessary.
6. Restrict access to production secrets.
7. Avoid logging sensitive values.
8. Keep secrets separate from application source code.
9. Review access periodically.
10. Revoke compromised credentials immediately.

---

## 5. Environment Separation

Each environment must have independent secrets.

| Environment | Secret Management |
|---|---|
| Local | Developer-specific environment files |
| Development | Development secret storage |
| Testing | Temporary test credentials |
| Staging | Staging secret storage |
| Production | Restricted production secret storage |

### 5.1 Environment Isolation

Never reuse production credentials in local development.

Development credentials must not provide access to production resources.

Staging credentials should access only staging services.

Production secrets should be available only to authorized production workloads and administrators.

---

## 6. Local Development Secrets

Developers may use local environment files to configure their applications.

Example backend `.env`:

```env
DEBUG=True

SECRET_KEY=<local-development-secret>

DATABASE_NAME=pellora_local
DATABASE_USER=pellora
DATABASE_PASSWORD=<local-database-password>
DATABASE_HOST=localhost
DATABASE_PORT=5432

EMAIL_HOST_USER=<local-email-user>
EMAIL_HOST_PASSWORD=<local-email-password>
```

### 6.1 Local Secret Rules

- Keep `.env` files outside version control.
- Use individual credentials where possible.
- Do not copy production secrets into local files.
- Use test credentials for external services.
- Restrict access to local secret files.
- Remove obsolete credentials.

### 6.2 Example `.gitignore`

```gitignore
# Environment files
.env
.env.*
!.env.example

# Secret files
secrets/
*.pem
*.key
*.p12
*.pfx

# Mobile signing files
*.jks
*.keystore
key.properties
```

Review ignore patterns carefully.

Some certificates and keys may legitimately belong in a controlled public or test fixture. Do not blindly ignore files required by the project.

---

## 7. Environment Example Files

Each repository should provide an example configuration file containing placeholder values.

Example:

```env
DEBUG=False

SECRET_KEY=replace-with-a-secure-secret

DATABASE_NAME=pellora
DATABASE_USER=pellora
DATABASE_PASSWORD=replace-with-a-secure-password
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

The example file must:

- Contain no real credentials.
- Document required variables.
- Explain expected formats.
- Use safe placeholder values.
- Be committed to Git.

Example files help developers configure the project without exposing actual secrets.

---

## 8. Backend Secret Management

The Django backend uses several sensitive configuration values.

### 8.1 Django Secret Key

Django's `SECRET_KEY` must remain confidential.

It is used by Django for cryptographic signing and other security-related operations.

Rules:

- Generate a strong random value.
- Keep it outside source code.
- Use separate values for each environment.
- Restrict access to the production value.
- Rotate it through a planned process.

Changing the Django secret key may invalidate existing signed values and sessions, depending on the configuration and compatibility settings.

### 8.2 Database Credentials

Database credentials must be supplied through secure environment configuration or a secrets manager.

Do not store production database passwords in:

- Python source files.
- Docker images.
- Git repositories.
- Public CI logs.
- Frontend environment files.

### 8.3 JWT Signing Configuration

JWT signing credentials must be protected.

If using a symmetric signing algorithm, the signing secret must remain server-side.

If using asymmetric signing, protect the private key and distribute public verification keys only where required.

### 8.4 Integration Credentials

Third-party credentials must be managed separately.

Examples:

- Email provider credentials.
- WhatsApp integration credentials.
- Cloud storage credentials.
- Payment gateway credentials.
- Maps API credentials.
- Push notification service credentials.

Only configure integrations that have been selected and implemented.

---

## 9. Frontend Secret Management

Angular applications run in the user's browser.

Anything included in the frontend build must be treated as publicly accessible.

### 9.1 Public Configuration

The frontend may contain:

```typescript
export const environment = {
  production: true,
  apiBaseUrl: "https://api.example.com",
};
```

The example domain must be replaced with the actual deployment API domain.

### 9.2 Never Store Private Secrets in Angular

Do not include:

- Database passwords.
- Django secret keys.
- JWT signing secrets.
- Private payment API keys.
- SMTP passwords.
- Cloud service private credentials.

Environment files used by Angular are compiled into browser-accessible assets.

They are not secure secret storage.

### 9.3 API Authentication

The frontend should authenticate through the backend API.

Private authentication and authorization decisions must remain on the backend.

---

## 10. Mobile Secret Management

Flutter applications are distributed to user devices.

Application binaries can be inspected, so embedded credentials cannot be treated as confidential.

### 10.1 Public Mobile Configuration

Examples of acceptable configuration:

- API base URL.
- Application environment name.
- Public service identifiers.
- Public Firebase configuration where applicable.

### 10.2 Sensitive Mobile Credentials

Never embed:

- Database credentials.
- Backend signing keys.
- Private API keys.
- Server-side payment credentials.
- Private cloud access keys.

### 10.3 Secure Local Storage

Sensitive user-specific information, such as authentication tokens, should use appropriate secure storage.

Pellora mobile application technology:

- Flutter.
- Flutter Secure Storage.
- SharedPreferences for non-sensitive preferences.

Do not use ordinary preferences to store passwords or long-lived sensitive credentials.

### 10.4 Mobile Signing Credentials

Android signing keystores and their passwords must be protected.

iOS signing certificates and provisioning credentials must also be restricted.

Keep signing credentials out of Git and provide access only to authorized release workflows.

---

## 11. Docker Secret Management

Docker introduces additional considerations for handling credentials.

### 11.1 Development Environment

For local development, environment variables may be loaded from an ignored `.env` file.

Example:

```yaml
services:
  backend:
    build:
      context: ./pellora-back
    env_file:
      - ./pellora-back/.env
```

This is intended for local development.

### 11.2 Production Environment

Do not assume Docker Compose environment files are a complete production secrets-management solution.

Production deployments should use the selected hosting platform's secret-management capabilities or an appropriate dedicated secrets manager.

### 11.3 Docker Rules

- Do not copy `.env` files into production images.
- Do not pass secrets through Docker build arguments.
- Avoid embedding credentials in image layers.
- Restrict access to container inspection.
- Avoid exposing secrets through container logs.
- Use runtime secret injection where supported.

---

## 12. GitHub Actions Secrets

GitHub Actions may require credentials to run deployment workflows.

Examples:

- Container registry credentials.
- Deployment credentials.
- Cloud provider credentials.
- Signing credentials.
- External service tokens.

### 12.1 Secret Storage

Use GitHub repository, organization, or environment secrets according to the required access scope.

Production deployment secrets should be restricted to the production environment.

### 12.2 Access Control

Recommended practices:

- Restrict who can modify deployment workflows.
- Require approval for production deployments where appropriate.
- Use protected GitHub environments.
- Limit secret access to required workflows.
- Avoid exposing secrets to untrusted pull requests.
- Review repository permissions.

### 12.3 GitHub Actions Example

```yaml
name: Deploy Backend

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Deploy application
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: |
          ./scripts/deploy.sh
```

This is an illustrative workflow.

The deployment script and authentication mechanism must match the selected hosting platform.

### 12.4 Prefer Short-Lived Credentials

Where supported, prefer OpenID Connect (OIDC) federation over long-lived cloud access keys.

OIDC allows a trusted CI workflow to obtain temporary credentials from a compatible identity provider.

---

## 13. Secret Rotation

Secrets should be rotated when:

- A credential is compromised.
- A team member with access leaves.
- A credential is accidentally exposed.
- A third-party provider requires rotation.
- A security policy requires periodic rotation.

### 13.1 Rotation Procedure

1. Identify the affected credential.
2. Determine which systems depend on it.
3. Generate a replacement credential.
4. Update the secure secret store.
5. Deploy or reload dependent services.
6. Verify successful authentication.
7. Revoke the old credential.
8. Record the rotation.

### 13.2 Zero-Downtime Rotation

Where supported, use overlapping credentials:

1. Create the new credential.
2. Configure the application to use it.
3. Verify the application works.
4. Revoke the old credential.

Some credentials, such as a Django secret key, may require a more careful migration strategy.

### 13.3 Rotation Records

Maintain an operational record containing:

- Secret category.
- Environment.
- Rotation date.
- Responsible role.
- Verification status.

Never include the actual secret value in the record.

---

## 14. Secret Exposure and Incident Response

If a secret is exposed, assume it may have been copied.

Removing it from the latest Git commit is not sufficient.

### 14.1 Immediate Actions

1. Identify the exposed credential.
2. Determine which systems it can access.
3. Revoke or rotate it.
4. Check access logs where available.
5. Review potentially affected resources.
6. Update dependent applications.
7. Verify that the replacement works.
8. Document the incident.

### 14.2 Git Exposure

If a secret was committed:

- Revoke or rotate it immediately.
- Remove it from the current source where appropriate.
- Review Git history and repository copies.
- Restrict access if necessary.
- Consider history rewriting when appropriate.
- Coordinate with collaborators before rewriting shared history.

History rewriting does not invalidate a compromised credential.

Credential rotation is the priority.

### 14.3 Incident Documentation

Record:

- Incident date.
- Secret category.
- Affected environment.
- Potential impact.
- Actions taken.
- Credential rotation status.
- Follow-up improvements.

Do not include secret values in incident reports.

---

## 15. Logging and Secret Protection

Application logs must not expose sensitive configuration.

### 15.1 Never Log

- Passwords.
- API keys.
- Database connection strings containing passwords.
- JWT signing secrets.
- Authentication tokens.
- Private certificates.
- Payment credentials.

### 15.2 Safe Logging

Log operational information instead:

```python
logger.info(
    "Database connection established",
    extra={
        "environment": environment_name,
    },
)
```

Do not log the complete database connection configuration.

### 15.3 Error Handling

When handling exceptions:

- Avoid exposing connection strings.
- Avoid returning internal configuration to API clients.
- Sanitize exception messages where necessary.
- Restrict detailed error output to authorized internal logs.

---

## 16. Third-Party Secret Management

Pellora may integrate with external services.

Each integration must have its own credentials and access restrictions.

| Integration | Secret Examples |
|---|---|
| Email | SMTP password or API key |
| WhatsApp | Access token and webhook verification token |
| Firebase | Server-side service credentials |
| Object storage | Access key and secret key |
| Payment gateway | Private API key and webhook secret |
| Maps | Restricted API key, if required |

### 16.1 Integration Rules

- Use separate credentials for staging and production.
- Apply provider-side restrictions where available.
- Grant minimum required permissions.
- Rotate credentials when compromised.
- Keep private credentials on the backend.
- Review third-party access periodically.

---

## 17. Recommended Secrets Architecture

The following architecture illustrates the intended production model.

```mermaid
flowchart TB
    ADMIN["Authorized Administrator"]
    CI["GitHub Actions"]
    SECRET["Secure Secrets Manager"]

    subgraph ENV["Production Environment"]
        BACKEND["Django Backend"]
        DB["PostgreSQL"]
        EXTERNAL["External Services"]
    end

    ADMIN --> SECRET
    CI --> SECRET

    SECRET -->|"Runtime secrets"| BACKEND

    BACKEND --> DB
    BACKEND --> EXTERNAL
```

The exact secrets manager and deployment mechanism will depend on the hosting platform selected for Pellora.

The application should retrieve or receive secrets through secure runtime configuration.

---

## 18. Secrets Management Checklist

### General

- [ ] No real secrets are committed to Git.
- [ ] Each environment has separate credentials.
- [ ] Production secrets have restricted access.
- [ ] Secret rotation procedures are documented.
- [ ] Access permissions are reviewed periodically.

### Backend

- [ ] Django `SECRET_KEY` is protected.
- [ ] Database credentials are protected.
- [ ] JWT signing credentials are protected.
- [ ] Third-party credentials remain server-side.
- [ ] Sensitive values are excluded from logs.

### Frontend

- [ ] No private credentials are included in Angular builds.
- [ ] Only public configuration is exposed.
- [ ] Authentication uses the backend API.

### Mobile

- [ ] No private server credentials are embedded.
- [ ] Authentication tokens use secure storage.
- [ ] Signing credentials are protected.
- [ ] Public configuration is distinguished from secrets.

### Docker and CI/CD

- [ ] Local environment files are ignored by Git.
- [ ] Production secrets are injected securely.
- [ ] Secrets are not embedded in container images.
- [ ] GitHub Actions secrets have restricted access.
- [ ] Production deployment permissions are controlled.
- [ ] OIDC is preferred where supported.

### Incident Response

- [ ] Credential exposure procedures are documented.
- [ ] Compromised credentials can be revoked.
- [ ] Secret rotation is tested.
- [ ] Incident records do not contain secret values.

---

## 19. Related Documentation

- [Development Environment](development-environment.md)
- [Docker Setup](docker-setup.md)
- [Docker Compose](docker-compose.md)
- [GitHub Actions](github-actions.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Environment Management](environment-management.md)
- [Backend Deployment](backend-deployment.md)
- [Frontend Deployment](frontend-deployment.md)
- [Database Operations](database-operations.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Release Management](release-management.md)
- [Backend Environment Variables](../backend/environment-variables.md)
- [Backend Security](../backend/security.md)
- [Mobile Security](../mobile/security.md)