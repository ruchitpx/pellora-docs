# Django Settings Configuration

## 1. Overview

Pellora uses separate Django settings for development, testing, and production.

This approach keeps environment-specific configuration isolated while maintaining shared application settings.

The configuration must support:

- Django and Django REST Framework.
- PostgreSQL.
- JWT authentication.
- CORS.
- OpenAPI documentation.
- Environment variables.
- Static and media files.
- Logging.
- Security.
- Automated testing.

---

## 2. Settings Directory Structure

Recommended structure:

```text
config/
│
├── __init__.py
│
├── settings/
│   ├── __init__.py
│   ├── base.py
│   ├── development.py
│   ├── production.py
│   └── testing.py
│
├── urls.py
├── asgi.py
└── wsgi.py
```

### File Responsibilities

| File             | Responsibility                  |
| ---------------- | ------------------------------- |
| `base.py`        | Shared configuration            |
| `development.py` | Local development configuration |
| `production.py`  | Production configuration        |
| `testing.py`     | Automated testing configuration |
| `__init__.py`    | Python package initialization   |

---

## 3. Environment Variables

Django settings should read environment-specific values from environment variables.

Use `python-decouple` for configuration management.

Example `.env`:

```env
# Django
SECRET_KEY=replace-with-a-secure-secret
DEBUG=True
DJANGO_SETTINGS_MODULE=config.settings.development
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DB_NAME=pellora
DB_USER=pellora_user
DB_PASSWORD=local-password
DB_HOST=localhost
DB_PORT=5432

# Application
TIME_ZONE=Asia/Kolkata
LANGUAGE_CODE=en-us

# CORS
CORS_ALLOWED_ORIGINS=http://localhost:4200

# Email
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=True
DEFAULT_FROM_EMAIL=noreply@pellora.example
```

Never commit the actual `.env` file.

Use `.env.example` to document the required variables without exposing credentials.

---

## 4. Base Settings

File:

```text
config/settings/base.py
```

This file contains settings shared by all environments.

### 4.1 Imports

```python
from datetime import timedelta
from pathlib import Path

from decouple import Csv, config
```

### 4.2 Base Directory

```python
BASE_DIR = Path(__file__).resolve().parent.parent.parent
```

### 4.3 Security Settings

```python
SECRET_KEY = config("SECRET_KEY")

DEBUG = False

ALLOWED_HOSTS = config(
    "ALLOWED_HOSTS",
    cast=Csv(),
    default="localhost,127.0.0.1",
)
```

The default `DEBUG` value should remain disabled in the shared configuration.

### 4.4 Installed Applications

```python
INSTALLED_APPS = [
    # Django applications
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    # Third-party applications
    "rest_framework",
    "corsheaders",
    "drf_spectacular",
    "rest_framework_simplejwt.token_blacklist",

    # Pellora applications
    "apps.accounts",
    "apps.businesses",
    "apps.catalog",
    "apps.bookings",
    "apps.availability",
    "apps.notifications",
    "apps.reviews",
]
```

Add applications as they are implemented.

### 4.5 Middleware

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

Keep CORS middleware before `CommonMiddleware`.

### 4.6 URL Configuration

```python
ROOT_URLCONF = "config.urls"
```

### 4.7 Template Configuration

```python
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]
```

### 4.8 Application Entry Points

```python
WSGI_APPLICATION = "config.wsgi.application"

ASGI_APPLICATION = "config.asgi.application"
```

---

## 5. Database Configuration

Pellora uses PostgreSQL as its primary database.

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": config("DB_NAME"),
        "USER": config("DB_USER"),
        "PASSWORD": config("DB_PASSWORD"),
        "HOST": config("DB_HOST", default="localhost"),
        "PORT": config("DB_PORT", default="5432"),
        "CONN_MAX_AGE": 60,
    }
}
```

### Database Guidelines

- Use PostgreSQL in development, testing, and production where practical.
- Keep credentials outside source control.
- Use migrations for schema changes.
- Back up production data regularly.
- Use database transactions for critical operations.
- Use database constraints to protect important business rules.

For booking conflict prevention, use an appropriate PostgreSQL exclusion constraint in addition to application-level validation.

---

## 6. Custom User Model

Pellora should use a custom user model from the beginning.

Add:

```python
AUTH_USER_MODEL = "accounts.User"
```

The custom user model should be created before the first production database migration.

Changing the user model after substantial database development can require complex migration work.

User roles and permissions should be designed separately from authentication credentials.

---

## 7. Authentication Configuration

Use Django REST Framework Simple JWT.

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
}
```

### JWT Configuration

```python
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=30),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
    "AUTH_HEADER_TYPES": ("Bearer",),
}
```

Authentication endpoints should be implemented inside the accounts application.

Public endpoints must explicitly override the default authentication and permission requirements where appropriate.

For browser clients, define a secure token storage and refresh strategy. Do not store sensitive authentication tokens in insecure browser storage.

---

## 8. Internationalization and Timezone

Pellora may support customers and providers in different regions.

Configure:

```python
LANGUAGE_CODE = "en-us"

TIME_ZONE = config(
    "TIME_ZONE",
    default="Asia/Kolkata",
)

USE_I18N = True

USE_TZ = True
```

### Timezone Guidelines

- Store timestamps in UTC.
- Use timezone-aware datetime values.
- Display booking times in the relevant business timezone.
- Keep the business timezone in the business profile.
- Avoid relying on the server's local timezone.
- Validate date and time inputs carefully.

The initial default timezone is `Asia/Kolkata`.

---

## 9. Static and Media Files

Configure:

```python
STATIC_URL = "static/"

STATIC_ROOT = BASE_DIR / "staticfiles"

MEDIA_URL = "media/"

MEDIA_ROOT = BASE_DIR / "media"
```

### Static Files

Static files include:

- Django admin assets.
- Backend-served CSS and JavaScript.
- Other static resources.

### Media Files

Media files may include:

- Business profile images.
- Provider profile images.
- Service images.
- Review attachments, if supported.

In production, use suitable object storage or media storage infrastructure rather than relying on the application container's local filesystem.

---

## 10. CORS Configuration

Angular development typically runs on:

```text
http://localhost:4200
```

Configure:

```python
CORS_ALLOWED_ORIGINS = config(
    "CORS_ALLOWED_ORIGINS",
    cast=Csv(),
    default="http://localhost:4200",
)
```

For production, explicitly configure approved frontend origins.

Do not use unrestricted origins with credentials enabled.

CORS is a browser access policy, not a replacement for API authentication or authorization.

---

## 11. API Documentation Configuration

Use drf-spectacular.

```python
SPECTACULAR_SETTINGS = {
    "TITLE": "Pellora API",
    "DESCRIPTION": (
        "REST API documentation for the Pellora "
        "beauty, grooming, and wellness booking platform."
    ),
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
}
```

Documentation endpoints:

```text
/api/schema/
/api/docs/
/api/redoc/
```

Production documentation access should follow the project's API security policy.

---

## 12. Password Validation

Use Django's password validation framework.

```python
AUTH_PASSWORD_VALIDATORS = [
    {
        "NAME": (
            "django.contrib.auth.password_validation."
            "UserAttributeSimilarityValidator"
        ),
    },
    {
        "NAME": (
            "django.contrib.auth.password_validation."
            "MinimumLengthValidator"
        ),
    },
    {
        "NAME": (
            "django.contrib.auth.password_validation."
            "CommonPasswordValidator"
        ),
    },
    {
        "NAME": (
            "django.contrib.auth.password_validation."
            "NumericPasswordValidator"
        ),
    },
]
```

Additional password policies may be introduced based on security requirements.

---

## 13. Email Configuration

Email can be used for:

- Account verification.
- Password reset.
- Booking confirmation.
- Booking cancellation.
- Booking reminders.
- Provider notifications.

Example:

```python
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"

EMAIL_HOST = config("EMAIL_HOST", default="")
EMAIL_PORT = config("EMAIL_PORT", cast=int, default=587)

EMAIL_HOST_USER = config("EMAIL_HOST_USER", default="")
EMAIL_HOST_PASSWORD = config("EMAIL_HOST_PASSWORD", default="")

EMAIL_USE_TLS = config(
    "EMAIL_USE_TLS",
    cast=bool,
    default=True,
)

DEFAULT_FROM_EMAIL = config(
    "DEFAULT_FROM_EMAIL",
    default="noreply@pellora.example",
)
```

For local development, Django's console email backend can be used to inspect outgoing email content without sending actual emails.

Email delivery should be handled through the notifications application.

---

## 14. Logging Configuration

Use Python's logging framework.

Example:

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "verbose": {
            "format": (
                "{levelname} {asctime} "
                "{name} {message}"
            ),
            "style": "{",
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "verbose",
        },
    },
    "root": {
        "handlers": ["console"],
        "level": "INFO",
    },
}
```

Logging should support:

- API errors.
- Application errors.
- Authentication failures.
- Booking workflow failures.
- External integration failures.
- Background task failures.

Never log passwords, access tokens, refresh tokens, or sensitive payment information.

---

## 15. Development Settings

File:

```text
config/settings/development.py
```

Example:

```python
from .base import *

DEBUG = True

ALLOWED_HOSTS = [
    "localhost",
    "127.0.0.1",
]

EMAIL_BACKEND = (
    "django.core.mail.backends.console.EmailBackend"
)
```

Development configuration may enable additional debugging features.

Never reuse development settings in production.

---

## 16. Production Settings

File:

```text
config/settings/production.py
```

Example:

```python
from .base import *

DEBUG = False

SECURE_SSL_REDIRECT = True

SESSION_COOKIE_SECURE = True

CSRF_COOKIE_SECURE = True

SECURE_CONTENT_TYPE_NOSNIFF = True

X_FRAME_OPTIONS = "DENY"
```

Production settings must also configure:

- Approved hosts.
- Trusted CSRF origins.
- HTTPS termination and proxy behavior.
- Secure database connections where required.
- Production email.
- Production media storage.
- Centralized logging.
- Secret management.

If TLS terminates at a reverse proxy, configure proxy-related security settings only when the proxy is trusted and correctly configured.

Run Django's deployment checks before release:

```bash
python manage.py check --deploy --settings=config.settings.production
```

---

## 17. Testing Settings

File:

```text
config/settings/testing.py
```

Example:

```python
from .base import *

DEBUG = False

PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.MD5PasswordHasher",
]

EMAIL_BACKEND = (
    "django.core.mail.backends.locmem.EmailBackend"
)
```

Use a dedicated test database.

Do not run automated tests against production databases or production external services.

---

## 18. Environment Selection

Set the Django settings module using an environment variable.

### Development

```bash
DJANGO_SETTINGS_MODULE=config.settings.development
```

### Testing

```bash
DJANGO_SETTINGS_MODULE=config.settings.testing
```

### Production

```bash
DJANGO_SETTINGS_MODULE=config.settings.production
```

Run the development server:

```bash
python manage.py runserver
```

Or specify the settings module explicitly:

```bash
python manage.py runserver \
    --settings=config.settings.development
```

On Windows PowerShell, set an environment variable using:

```powershell
$env:DJANGO_SETTINGS_MODULE="config.settings.development"
```

---

## 19. Settings Security Guidelines

1. Never commit `.env` files.
2. Never expose `SECRET_KEY`.
3. Never enable `DEBUG` in production.
4. Restrict `ALLOWED_HOSTS`.
5. Restrict CORS origins.
6. Configure HTTPS in production.
7. Use secure cookies where applicable.
8. Protect database credentials.
9. Avoid logging sensitive information.
10. Review Django deployment checks before every production release.

---

## 20. Configuration Checklist

- [ ] Create the settings directory.
- [ ] Create `base.py`.
- [ ] Create `development.py`.
- [ ] Create `production.py`.
- [ ] Create `testing.py`.
- [ ] Configure environment variables.
- [ ] Configure PostgreSQL.
- [ ] Configure custom user model.
- [ ] Configure Django REST Framework.
- [ ] Configure JWT authentication.
- [ ] Configure CORS.
- [ ] Configure timezone.
- [ ] Configure static and media files.
- [ ] Configure email.
- [ ] Configure API documentation.
- [ ] Configure logging.
- [ ] Verify production security settings.
- [ ] Run Django system checks.

---

## 21. Final Guidelines

- Keep shared settings in `base.py`.
- Keep environment-specific settings isolated.
- Use environment variables for secrets and deployment configuration.
- Use PostgreSQL consistently across environments.
- Keep production configuration secure.
- Use UTC internally for timestamps.
- Document every new environment variable.
- Review configuration changes before deployment.
