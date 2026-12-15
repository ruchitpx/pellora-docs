# Pellora Secrets and Credentials Management

## 1. Purpose

This document defines how Pellora manages secrets, credentials, tokens, and other sensitive configuration values across its repositories and environments.

Secrets must be protected against unauthorized access, accidental exposure, and misuse.

This policy applies to:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`
- Development environments.
- Testing environments.
- Staging environments.
- Production environments.
- CI/CD pipelines.
- External integrations.

---

## 2. What Are Secrets?

Secrets are sensitive values used to authenticate, authorize, encrypt, or establish trusted communication between systems.

Examples include:

| Secret Type | Examples |
|---|---|
| Database credentials | PostgreSQL username and password |
| Django secrets | `SECRET_KEY` |
| JWT configuration | Signing and verification keys |
| API credentials | Third-party API keys |
| Email credentials | SMTP username and password |
| Cloud credentials | Storage access keys |
| Webhook secrets | Webhook signature verification secrets |
| Payment credentials | Payment provider API keys |
| Deployment credentials | Server access credentials |
| Encryption keys | Application-level encryption keys |
| CI/CD credentials | Deployment tokens |

Public configuration values are not necessarily secrets.

For example, an API base URL or public application identifier may be exposed in a frontend application without compromising security.

---

## 3. Core Security Principles

Pellora follows these principles for secret management.

### 3.1 Never Commit Secrets

Secrets must never be committed to Git repositories.

Do not commit:

- Production passwords.
- Database credentials.
- API keys.
- Private certificates.
- Private SSH keys.
- Access tokens.
- Real environment files containing secrets.

### 3.2 Least Privilege

Each application and integration should receive only the permissions it requires.

### 3.3 Environment Separation

Development, testing, staging, and production must use separate credentials wherever practical.

### 3.4 Secure Storage

Secrets must be stored in approved secure locations.

### 3.5 Rotation

Credentials should be rotated when required, particularly after suspected exposure or personnel access changes.

### 3.6 Limited Exposure

Secrets should only be accessible to authorized developers, services, and deployment processes.

---

## 4. Secret Categories

### 4.1 Backend Secrets

The Django backend may require:

- Django `SECRET_KEY`.
- PostgreSQL credentials.
- JWT signing configuration.
- Email service credentials.
- Storage credentials.
- Webhook secrets.
- External API credentials.

### 4.2 Frontend Configuration

Angular configuration may contain public application settings.

Examples:

- API base URL.
- Public feature flags.
- Public analytics identifiers, if used.

Never place private backend credentials in Angular environment files.

Angular applications run in the user's browser. Values included in frontend bundles must be treated as publicly accessible.

### 4.3 Mobile Configuration

Flutter configuration may contain:

- API base URL.
- Public application identifiers.
- Non-sensitive feature settings.

Do not embed private backend API keys or administrative credentials in the mobile application.

Mobile application binaries can be inspected.

### 4.4 Infrastructure Secrets

Infrastructure may require:

- Server credentials.
- Database credentials.
- Container registry credentials.
- Cloud storage credentials.
- Deployment credentials.
- TLS private keys.

Access should be limited to the infrastructure components that require them.

---

## 5. Environment Configuration

Pellora should maintain separate configuration for each environment.

| Environment | Purpose |
|---|---|
| Development | Local developer machines |
| Testing | Automated and isolated tests |
| Staging | Pre-production validation |
| Production | Live application |

### 5.1 Environment Isolation

Do not reuse production secrets in local development.

Do not use development credentials in production.

Use separate database instances and credentials where practical.

### 5.2 Example Backend Environment Variables

```env
DJANGO_SECRET_KEY=replace-with-secure-random-value
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=api.example.com

DATABASE_URL=postgresql://pellora_user:password@localhost:5432/pellora

JWT_SIGNING_KEY=replace-with-secure-signing-key

EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_HOST_USER=replace-with-email-user
EMAIL_HOST_PASSWORD=replace-with-email-password

MEDIA_STORAGE_ACCESS_KEY=replace-with-access-key
MEDIA_STORAGE_SECRET_KEY=replace-with-secret-key
```

These values are illustrative placeholders.

Real credentials must be supplied through approved environment-specific secret management.

### 5.3 Environment Files

Local development may use an untracked `.env` file.

Example:

```text
pellora-back/
├── .env
├── .env.example
├── .gitignore
└── manage.py
```

The `.env.example` file must contain placeholder values only.

Never put real credentials in `.env.example`.

---

## 6. Git Secret Protection

All Pellora repositories must protect sensitive files from accidental commits.

### 6.1 Gitignore Rules

Example backend `.gitignore` entries:

```gitignore
.env
.env.*
!.env.example

*.pem
*.key
*.p12
*.pfx

secrets/
credentials/
private/
```

Review ignore patterns before committing.

Do not ignore all files blindly if the repository intentionally contains non-sensitive examples or documentation.

### 6.2 Before Committing

Developers should verify:

- No credentials are included.
- No private keys are included.
- No production configuration is included.
- No database dumps containing personal information are included.
- No real tokens are included.

### 6.3 Git History

Deleting a secret from the latest commit does not remove it from previous Git history.

If a secret is committed:

1. Treat it as exposed.
2. Revoke or rotate it immediately.
3. Identify systems that may have used it.
4. Review access logs where available.
5. Remove the secret from repository history when appropriate.
6. Coordinate repository cleanup with contributors.
7. Verify that the exposed credential can no longer be used.

History cleanup does not replace credential rotation.

---

## 7. Secret Storage Strategy

Pellora should use an appropriate secret storage mechanism based on its deployment environment.

Possible options include:

- Managed cloud secret managers.
- Managed parameter stores.
- CI/CD platform secrets.
- Secure deployment environment variables.
- Local development secret files.

The final production secret manager will depend on the selected hosting infrastructure.

### Requirements

- Encrypt secrets at rest where supported.
- Restrict access through roles and permissions.
- Maintain access audit records where available.
- Avoid exposing secrets in dashboards or logs.
- Support credential rotation.
- Separate secret values from application source code.

---

## 8. Django Secret Management

### 8.1 Django SECRET_KEY

Django's `SECRET_KEY` must be unique and securely generated for each environment.

It must not be committed to Git.

Example:

```python
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```

Production startup should fail if the required secret is missing.

Do not silently fall back to a publicly known development secret.

### 8.2 DEBUG Configuration

Production must not run with debug mode enabled.

```python
DEBUG = os.getenv("DJANGO_DEBUG", "False").lower() == "true"
```

Use explicit environment validation to prevent accidental insecure production configuration.

### 8.3 Database Credentials

Database credentials should be supplied through secure configuration.

Example:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": os.environ["DB_HOST"],
        "PORT": os.environ.get("DB_PORT", "5432"),
    }
}
```

The application database user should have only the permissions needed by the backend.

Avoid using PostgreSQL superuser credentials for normal application operations.

---

## 9. JWT and Authentication Secrets

Pellora uses JWT-based authentication through Django REST Framework and Simple JWT.

Signing configuration must be protected.

### Requirements

- Keep signing keys outside source control.
- Use strong cryptographic keys.
- Restrict key access.
- Define key rotation procedures.
- Protect refresh tokens.
- Revoke compromised credentials where supported.

### Important

If the JWT configuration uses Django's `SECRET_KEY` as its signing key, changing that key may affect other Django functionality.

A dedicated signing key may be preferable when independent rotation is required.

Key rotation must account for existing token validity and verification behavior.

---

## 10. Frontend Secret Management

Angular environment configuration is not a secure secret store.

Example:

```typescript
export const environment = {
  production: true,
  apiBaseUrl: 'https://api.example.com/api/v1'
};
```

This is acceptable because the API base URL is public configuration.

Never include:

```typescript
export const environment = {
  production: true,
  databasePassword: 'private-password',
  backendSecretKey: 'private-secret'
};
```

Anything compiled into the frontend bundle can be inspected by users.

Private operations must be performed by the backend.

---

## 11. Flutter Secret Management

Flutter applications are distributed to user devices.

Values included in the application binary must not be considered confidential.

### Acceptable Configuration

- API base URL.
- Public application identifiers.
- Non-sensitive feature configuration.

### Prohibited Configuration

- Database passwords.
- Django secret keys.
- Private server credentials.
- Administrative API credentials.
- Private third-party service keys.

### Secure Local Storage

Use secure platform storage for sensitive user-specific values such as authentication tokens.

Recommended package:

- `flutter_secure_storage`

Secure local storage protects device data but does not make embedded application secrets safe.

---

## 12. CI/CD Secret Management

Pellora uses GitHub Actions for automated workflows.

Secrets required by CI/CD must be stored in GitHub's supported secret management facilities or an approved external secret manager.

### 12.1 GitHub Secrets

Possible secret categories:

- Deployment credentials.
- Container registry credentials.
- Staging configuration.
- Production deployment credentials.
- External service credentials required by workflows.

### 12.2 Workflow Security

- Never print secrets.
- Avoid passing secrets as command-line arguments when they may appear in process listings or logs.
- Restrict workflow permissions.
- Avoid exposing secrets to untrusted pull request workflows.
- Use protected environments for production deployment.
- Require approvals where appropriate.
- Prefer short-lived credentials and OIDC federation when supported.

### 12.3 Example

```yaml
name: Deploy Backend

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: |
          ./scripts/deploy.sh
```

This is an illustrative workflow.

The deployment script must avoid printing the token or exposing it through subprocess output.

Pin third-party GitHub Actions to reviewed versions or commit SHAs according to repository security policy.

---

## 13. External Integration Credentials

Pellora may integrate with external services.

Examples include:

- Email delivery.
- WhatsApp communication.
- Push notifications.
- Cloud storage.
- Payment services in the future.
- Maps services in the future.

Each integration must have its own credential management strategy.

### Requirements

- Use separate credentials for different environments.
- Restrict permissions.
- Store credentials securely.
- Document ownership and purpose.
- Rotate credentials when necessary.
- Revoke unused credentials.
- Monitor usage where supported.

Never share one unrestricted credential across unrelated integrations when separate credentials are available.

---

## 14. Webhook Secrets

Webhook integrations may use shared secrets or signing keys to verify incoming requests.

Requirements:

- Keep webhook secrets on the backend.
- Validate signatures using the provider's documented method.
- Reject invalid signatures.
- Protect against replay attacks where applicable.
- Avoid logging secret values.
- Rotate compromised webhook secrets.

Never expose webhook signing secrets in Angular or Flutter applications.

---

## 15. Secret Rotation

Secrets should be rotated when:

- A credential is suspected to be exposed.
- A developer with access leaves the project.
- A vendor or integration relationship ends.
- A credential reaches its defined expiration.
- A security review requires rotation.
- A provider recommends rotation.

### Rotation Process

1. Identify the affected secret.
2. Identify dependent services.
3. Generate a replacement credential.
4. Store it securely.
5. Update the dependent application or integration.
6. Verify successful operation.
7. Revoke the previous credential.
8. Review relevant access records.
9. Document the rotation.

### Zero-Downtime Rotation

Where supported, use a controlled transition:

1. Create a new credential.
2. Allow both credentials temporarily.
3. Update consumers.
4. Verify that consumers use the new credential.
5. Revoke the old credential.

Not all secret types support overlapping credentials. Follow the relevant provider's rotation procedure.

---

## 16. Secret Access Management

Access should be granted according to role and responsibility.

| Role | Expected Access |
|---|---|
| Backend developer | Required development secrets |
| Frontend developer | Public frontend configuration |
| Mobile developer | Public mobile configuration and approved test credentials |
| DevOps engineer | Deployment and infrastructure secrets |
| CI/CD workflow | Only secrets required by that workflow |
| Administrator | Controlled administrative access |

Production access should be more restricted than development access.

Access must be reviewed periodically and removed when no longer required.

---

## 17. Secret Exposure Response

If a secret is exposed, treat it as compromised.

### Response Procedure

1. Identify the exposed credential.
2. Determine its purpose and scope.
3. Revoke or rotate it immediately.
4. Check for unauthorized usage.
5. Identify affected systems.
6. Review logs and access records.
7. Update dependent applications.
8. Remove exposed values from accessible locations where practical.
9. Clean Git history if necessary.
10. Document the incident.
11. Identify how the exposure occurred.
12. Add preventive controls.

Do not assume a secret is safe because the repository is private.

---

## 18. Secret Scanning

Pellora should use automated secret scanning to detect accidental credential exposure.

Recommended controls:

- GitHub secret scanning where available.
- Push protection where available.
- Secret scanning in CI pipelines.
- Local pre-commit scanning.
- Periodic repository scans.

Secret scanning tools may produce false positives.

Detected credentials must be investigated and confirmed.

---

## 19. Local Development Practices

Developers should follow these practices:

- Keep local `.env` files outside Git.
- Use separate local credentials.
- Never copy production credentials into local environments.
- Avoid sharing credentials through chat or email.
- Use approved password managers or secret stores.
- Remove obsolete credentials.
- Avoid printing environment variables.
- Use synthetic data for local testing.

When a developer needs access to a shared service, provide an appropriately scoped credential.

---

## 20. Documentation Requirements

Document secret metadata without documenting secret values.

Maintain an inventory containing:

| Field | Description |
|---|---|
| Secret name | Identifier used by the application |
| Purpose | Why the secret exists |
| Environment | Development, testing, staging or production |
| Owner | Responsible person or team |
| Storage location | Approved secret manager or configuration store |
| Rotation policy | Expected rotation approach |
| Dependencies | Services that use the secret |
| Status | Active, expired or revoked |

Never include actual secret values in documentation.

---

## 21. Secret Management Checklist

### Repository Security

- [ ] `.env` files are ignored.
- [ ] `.env.example` contains placeholders only.
- [ ] Private keys are excluded from Git.
- [ ] Secret scanning is enabled where available.
- [ ] No credentials are committed.

### Backend

- [ ] Django `SECRET_KEY` comes from secure configuration.
- [ ] Database credentials are protected.
- [ ] JWT signing configuration is protected.
- [ ] Integration credentials are protected.
- [ ] Production debug mode is disabled.

### Frontend and Mobile

- [ ] No private credentials are embedded in Angular.
- [ ] No private credentials are embedded in Flutter.
- [ ] Authentication tokens use appropriate secure storage.
- [ ] Public configuration is separated from private configuration.

### CI/CD

- [ ] GitHub secrets are used appropriately.
- [ ] Workflow permissions are restricted.
- [ ] Production deployment is protected.
- [ ] Secrets are not printed in logs.
- [ ] Untrusted workflows cannot access production secrets.

### Operations

- [ ] Secret ownership is documented.
- [ ] Rotation procedures exist.
- [ ] Access is reviewed.
- [ ] Exposed credentials are revoked.
- [ ] Unused credentials are removed.

---

## 22. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Database Security](database-security.md)
- [Infrastructure Security](infrastructure-security.md)
- [Incident Response](incident-response.md)
- [Backend Environment Variables](../backend/environment-variables.md)
- [DevOps Secrets Management](../devops/secrets-management.md)
- [DevOps GitHub Actions](../devops/github-actions.md)

---

## 23. Maintenance

Review this document whenever:

- New integrations are introduced.
- Deployment infrastructure changes.
- Authentication architecture changes.
- Secret storage mechanisms change.
- A credential exposure incident occurs.
- Access responsibilities change.

All Pellora contributors must follow the secret management requirements applicable to their responsibilities.