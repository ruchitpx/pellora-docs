# Environment Variables

## 1. Overview

Pellora uses environment variables to configure application behavior across development, testing, staging, and production environments.

Environment variables should store configuration that may change between environments, including:

- Database credentials.
- Django security settings.
- JWT configuration.
- CORS and CSRF settings.
- Email provider configuration.
- External API credentials.
- Storage configuration.
- Background worker settings.

Sensitive values must never be committed to Git.

---

## 2. Configuration Principles

Follow these principles:

1. Keep secrets outside source code.
2. Use separate environment files for each environment.
3. Provide safe defaults only for non-sensitive development settings.
4. Validate required variables during application startup.
5. Never commit production credentials.
6. Document every environment variable.
7. Use the deployment platform's secret manager in production.

---

## 3. Environment Files

Recommended backend structure:

```text
pellora-back/
├── .env
├── .env.example
├── .gitignore
├── manage.py
├── config/
└── apps/
```

### File Responsibilities

| File | Purpose | Git |
|---|---|---|
| `.env` | Local development configuration | Ignored |
| `.env.example` | Example variable names and placeholders | Committed |
| `.env.test` | Optional local test configuration | Ignored |
| Production secrets | Deployment environment configuration | Never committed |

Do not create separate production secret files inside the repository.

---

## 4. Backend Environment Variables

### 4.1 Django Configuration

| Variable | Description | Example |
|---|---|---|
| `DJANGO_SECRET_KEY` | Django secret key | Generated secret |
| `DJANGO_DEBUG` | Debug mode | `True` |
| `DJANGO_ALLOWED_HOSTS` | Allowed hostnames | `localhost,127.0.0.1` |
| `DJANGO_SETTINGS_MODULE` | Settings module | `config.settings.development` |
| `DJANGO_TIME_ZONE` | Application timezone | `Asia/Kolkata` |

Production requirements:

- `DJANGO_DEBUG=False`
- Use a unique, securely generated secret key.
- Configure exact allowed hostnames.
- Enable HTTPS-related security settings.

### 4.2 PostgreSQL Configuration

| Variable | Description | Example |
|---|---|---|
| `DB_NAME` | Database name | `pellora_db` |
| `DB_USER` | Database username | `pellora_user` |
| `DB_PASSWORD` | Database password | Local secret |
| `DB_HOST` | Database hostname | `localhost` |
| `DB_PORT` | Database port | `5432` |
| `DB_CONN_MAX_AGE` | Persistent connection lifetime | `60` |

### 4.3 CORS and CSRF Configuration

| Variable | Description | Example |
|---|---|---|
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins | `http://localhost:4200` |
| `CSRF_TRUSTED_ORIGINS` | Trusted CSRF origins | `http://localhost:4200` |

Only configure origins that are required by the deployment.

Do not use unrestricted CORS settings in production.

### 4.4 JWT Configuration

| Variable | Description | Example |
|---|---|---|
| `JWT_ACCESS_TOKEN_MINUTES` | Access token lifetime | `15` |
| `JWT_REFRESH_TOKEN_DAYS` | Refresh token lifetime | `7` |

Token lifetimes should be configured according to the application's security requirements.

### 4.5 Email Configuration

| Variable | Description | Example |
|---|---|---|
| `EMAIL_BACKEND` | Django email backend | SMTP backend |
| `EMAIL_HOST` | SMTP hostname | Provider hostname |
| `EMAIL_PORT` | SMTP port | `587` |
| `EMAIL_HOST_USER` | SMTP username | Provider username |
| `EMAIL_HOST_PASSWORD` | SMTP password | Secret |
| `EMAIL_USE_TLS` | Enable TLS | `True` |
| `DEFAULT_FROM_EMAIL` | Default sender address | `noreply@example.com` |

Use a dedicated email provider for production.

### 4.6 Background Task Configuration

If Celery and Redis are introduced:

| Variable | Description | Example |
|---|---|---|
| `REDIS_URL` | Redis connection URL | `redis://localhost:6379/0` |
| `CELERY_BROKER_URL` | Celery message broker | Redis URL |
| `CELERY_RESULT_BACKEND` | Task result storage | Redis URL |

Do not make background task infrastructure mandatory until the corresponding services are implemented.

### 4.7 File Storage Configuration

| Variable | Description | Example |
|---|---|---|
| `MEDIA_STORAGE_TYPE` | Storage backend | `local` |
| `MEDIA_ROOT` | Local media directory | `media/` |
| `MEDIA_URL` | Media URL prefix | `/media/` |
| `AWS_STORAGE_BUCKET_NAME` | Optional cloud bucket | Bucket name |
| `AWS_ACCESS_KEY_ID` | Optional cloud access key | Secret |
| `AWS_SECRET_ACCESS_KEY` | Optional cloud secret | Secret |

Cloud storage variables should only be required when the corresponding storage integration is enabled.

---

## 5. Example `.env.example`

The following file documents the expected configuration.

```env
# Django
DJANGO_SECRET_KEY=replace-with-a-development-secret
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
DJANGO_SETTINGS_MODULE=config.settings.development
DJANGO_TIME_ZONE=Asia/Kolkata

# PostgreSQL
DB_NAME=pellora_db
DB_USER=pellora_user
DB_PASSWORD=replace-me
DB_HOST=localhost
DB_PORT=5432
DB_CONN_MAX_AGE=60

# CORS and CSRF
CORS_ALLOWED_ORIGINS=http://localhost:4200
CSRF_TRUSTED_ORIGINS=http://localhost:4200

# JWT
JWT_ACCESS_TOKEN_MINUTES=15
JWT_REFRESH_TOKEN_DAYS=7

# Email
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=True
DEFAULT_FROM_EMAIL=noreply@pellora.local

# Background tasks - optional
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# Media storage
MEDIA_STORAGE_TYPE=local
MEDIA_ROOT=media
MEDIA_URL=/media/
```

The example file must contain placeholders, not real credentials.

---

## 6. Loading Environment Variables

Use `django-environ` or an equivalent environment configuration library.

Install:

```bash
pip install django-environ
```

Example:

```python
import environ

env = environ.Env()

environ.Env.read_env()

SECRET_KEY = env("DJANGO_SECRET_KEY")

DEBUG = env.bool("DJANGO_DEBUG", default=False)

ALLOWED_HOSTS = env.list(
    "DJANGO_ALLOWED_HOSTS",
    default=[],
)
```

Database configuration:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": env("DB_NAME"),
        "USER": env("DB_USER"),
        "PASSWORD": env("DB_PASSWORD"),
        "HOST": env("DB_HOST"),
        "PORT": env("DB_PORT"),
        "CONN_MAX_AGE": env.int(
            "DB_CONN_MAX_AGE",
            default=60,
        ),
    }
}
```

For optional integrations, use defaults that are appropriate for the selected environment.

---

## 7. Environment-Specific Configuration

Pellora should support four environments.

| Environment | Purpose | Debug |
|---|---|---|
| Development | Local development | Enabled |
| Testing | Automated tests | Disabled |
| Staging | Pre-production validation | Disabled |
| Production | Live application | Disabled |

### Development

- Local PostgreSQL.
- Local media storage.
- Console email backend.
- Development frontend origin.
- Detailed development logging.

### Testing

- Isolated test database.
- Test-specific credentials.
- Mock external services.
- Deterministic test configuration.
- No production data.

### Staging

- Production-like infrastructure.
- Separate database.
- Separate external service credentials.
- HTTPS enabled.
- Debug disabled.

### Production

- Managed secrets.
- Production database.
- HTTPS enabled.
- Restricted allowed hosts.
- Production email provider.
- Centralized logging and monitoring.
- Secure storage configuration.

---

## 8. Git Security

The backend `.gitignore` should include:

```gitignore
# Environment files
.env
.env.*
!.env.example

# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
.venv/
venv/

# Django
staticfiles/
media/
*.log

# Testing
.pytest_cache/
.coverage
htmlcov/

# IDE
.vscode/
.idea/
```

Review the ignore rules before committing.

If a secret is accidentally committed:

1. Revoke or rotate the exposed credential immediately.
2. Update the affected environment.
3. Review access logs where appropriate.
4. Remove the secret from repository history when necessary.
5. Do not assume deleting the file from the latest commit makes the secret safe.

---

## 9. Docker Environment Configuration

Docker Compose can load environment variables from an ignored local `.env` file.

Example:

```yaml
services:
  db:
    image: postgres:16
    container_name: pellora-db
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

The Compose file should not contain real credentials.

For production, use the hosting platform's secret-management mechanism rather than relying on a committed `.env` file.

---

## 10. Frontend and Mobile Configuration

The Angular and Flutter applications have their own environment configuration.

### Angular

Angular should use environment-specific build configuration for public settings such as:

- API base URL.
- Public application name.
- Public feature flags.

Never place private API credentials or server secrets in Angular environment files. Values included in a frontend build can be inspected by users.

### Flutter

Flutter should use build flavors or another environment-specific configuration approach for:

- API base URL.
- Application environment.
- Public feature flags.

Do not embed private backend credentials in the mobile application.

Both clients should communicate with the backend through the authenticated API.

---

## 11. Startup Validation

The backend should fail fast when required configuration is missing or invalid.

Validate:

- Django secret key.
- Database connection settings.
- Allowed hosts.
- Production debug setting.
- Required external service configuration.
- Security-related settings.

Optional integrations should only be validated when enabled.

Do not print secret values during startup validation.

---

## 12. Configuration Management Checklist

- [ ] Create `.env.example`.
- [ ] Add `.env` to `.gitignore`.
- [ ] Install and configure environment variable loading.
- [ ] Configure PostgreSQL variables.
- [ ] Configure Django security variables.
- [ ] Configure CORS and CSRF origins.
- [ ] Configure JWT lifetimes.
- [ ] Configure email settings.
- [ ] Document optional Redis and Celery variables.
- [ ] Configure media storage.
- [ ] Separate development, testing, staging, and production.
- [ ] Validate required variables at startup.
- [ ] Verify no secrets are committed to Git.
- [ ] Configure production secrets through a secure platform.

---

## 13. Final Guidelines

- Environment variables control deployment-specific configuration.
- `.env.example` documents required variables.
- `.env` remains local and untracked.
- Production secrets belong in secure secret management.
- Frontend environment files contain public configuration only.
- Never expose credentials in logs or API responses.
- Keep configuration documentation synchronized with the application.