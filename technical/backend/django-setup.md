# Django Backend Setup

## 1. Overview

This document explains how to set up the Pellora backend using Python, Django, Django REST Framework, and PostgreSQL.

The backend provides REST APIs consumed by the Angular web application and Flutter mobile application.

### Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django | Backend web framework |
| Django REST Framework | REST API development |
| PostgreSQL | Primary database |
| Simple JWT | JWT authentication |
| drf-spectacular | OpenAPI and Swagger documentation |
| pytest | Automated testing |
| Ruff | Code formatting and linting |
| django-cors-headers | Cross-origin request handling |
| python-decouple | Environment configuration |

---

## 2. Prerequisites

Install the following tools before starting development:

- Python 3.12 or the project-approved version.
- PostgreSQL.
- Git.
- Visual Studio Code or another Python IDE.
- Postman or an equivalent API testing tool.

Verify the installations:

```bash
python --version
pip --version
git --version
psql --version
```

---

## 3. Repository Structure

The backend repository is:

```text
pellora-back/
```

Recommended initial structure:

```text
pellora-back/
│
├── config/
│   ├── __init__.py
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── development.py
│   │   ├── production.py
│   │   └── testing.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── apps/
│   ├── accounts/
│   ├── businesses/
│   ├── catalog/
│   ├── bookings/
│   ├── availability/
│   ├── notifications/
│   └── reviews/
│
├── common/
│
├── tests/
│
├── scripts/
│
├── .env.example
├── .gitignore
├── manage.py
├── requirements.txt
└── README.md
```

The application modules can be created incrementally as development progresses.

---

## 4. Clone the Repository

Clone the backend repository:

```bash
git clone <PELLORA_BACK_REPOSITORY_URL>
```

Navigate into the project:

```bash
cd pellora-back
```

---

## 5. Create a Virtual Environment

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate it.

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Verify the active Python environment:

```bash
python --version
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

The virtual environment isolates project dependencies from other Python projects.

---

## 6. Install Dependencies

Install the initial dependencies:

```bash
pip install django
pip install djangorestframework
pip install psycopg[binary]
pip install djangorestframework-simplejwt
pip install django-cors-headers
pip install drf-spectacular
pip install python-decouple
pip install pillow
pip install gunicorn
pip install pytest pytest-django
pip install ruff
```

Save dependencies:

```bash
pip freeze > requirements.txt
```

Install dependencies on another development machine:

```bash
pip install -r requirements.txt
```

For production, use a controlled dependency lock or pinned requirements file and review dependency upgrades before deployment.

---

## 7. Initialize the Django Project

Create the Django project configuration:

```bash
django-admin startproject config .
```

Create the application directory:

```bash
mkdir apps
```

Create the initial Django applications:

```bash
python manage.py startapp accounts apps/accounts
python manage.py startapp businesses apps/businesses
python manage.py startapp catalog apps/catalog
python manage.py startapp bookings apps/bookings
python manage.py startapp availability apps/availability
python manage.py startapp notifications apps/notifications
python manage.py startapp reviews apps/reviews
```

Ensure the `apps` directory is a Python package:

```bash
touch apps/__init__.py
```

On Windows, create the file manually if `touch` is unavailable.

Each application should have its own `apps.py`, models, serializers, views, URLs, services, and tests as appropriate.

---

## 8. Configure Django Settings

Use separate settings files for different environments.

Recommended structure:

```text
config/
└── settings/
    ├── __init__.py
    ├── base.py
    ├── development.py
    ├── production.py
    └── testing.py
```

### 8.1 Base Settings

`config/settings/base.py` should contain shared configuration:

- Installed applications.
- Middleware.
- Database defaults.
- Authentication.
- REST Framework configuration.
- Internationalization.
- Static and media settings.
- API documentation.
- Shared security configuration.

### 8.2 Development Settings

`config/settings/development.py` should contain development-specific configuration:

- Debug mode.
- Local database connection.
- Local development hosts.
- Development logging.
- Local CORS origins.

### 8.3 Production Settings

`config/settings/production.py` should contain production-specific configuration:

- Debug disabled.
- Secure cookies.
- HTTPS security settings.
- Production database.
- Trusted origins.
- Production logging.
- Security headers.

Production secrets must be supplied through environment variables or a secrets manager.

### 8.4 Testing Settings

`config/settings/testing.py` should contain test-specific configuration:

- Test database settings.
- Test email backend.
- Fast test configuration where appropriate.
- Isolated external service integrations.

---

## 9. Configure Environment Variables

Create:

```text
.env.example
```

Example:

```env
# Django
SECRET_KEY=replace-with-a-secure-secret
DEBUG=True
DJANGO_SETTINGS_MODULE=config.settings.development
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DB_NAME=pellora
DB_USER=postgres
DB_PASSWORD=replace-with-local-password
DB_HOST=localhost
DB_PORT=5432

# Application
TIME_ZONE=Asia/Kolkata

# CORS
CORS_ALLOWED_ORIGINS=http://localhost:4200

# Email
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=True
```

Create a local `.env` file using these variables.

Never commit `.env` files or real credentials to Git.

The `.env.example` file should contain placeholder values only.

---

## 10. Configure PostgreSQL

Create a PostgreSQL database:

```sql
CREATE DATABASE pellora;
```

Create a dedicated database user if one does not already exist:

```sql
CREATE USER pellora_user WITH PASSWORD 'your-secure-password';
```

Grant database privileges:

```sql
GRANT ALL PRIVILEGES ON DATABASE pellora TO pellora_user;
```

Configure the database connection in Django settings.

Example:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": config("DB_NAME"),
        "USER": config("DB_USER"),
        "PASSWORD": config("DB_PASSWORD"),
        "HOST": config("DB_HOST"),
        "PORT": config("DB_PORT"),
    }
}
```

For the initial setup, use PostgreSQL locally or through Docker Compose.

---

## 11. Configure Django REST Framework

Configure DRF in the base settings:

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

Public endpoints must explicitly define their permission requirements.

Examples include:

- Registration.
- Login.
- Public provider profiles.
- Public service listings.

Do not assume every API endpoint should be publicly accessible.

---

## 12. Configure JWT Authentication

Use Django REST Framework Simple JWT.

Example:

```python
from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=30),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
}
```

Add the token blacklist application when refresh-token rotation and blacklisting are enabled:

```python
INSTALLED_APPS = [
    # Existing applications
    "rest_framework_simplejwt.token_blacklist",
]
```

Run migrations after enabling the application.

Authentication endpoints will be implemented in the accounts application.

---

## 13. Configure API Documentation

Use drf-spectacular to generate OpenAPI documentation.

Configure:

```python
SPECTACULAR_SETTINGS = {
    "TITLE": "Pellora API",
    "DESCRIPTION": "API documentation for the Pellora platform.",
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
}
```

Add documentation routes to `config/urls.py`:

```python
from django.urls import path
from drf_spectacular.views import (
    SpectacularAPIView,
    SpectacularSwaggerView,
    SpectacularRedocView,
)

urlpatterns = [
    path(
        "api/schema/",
        SpectacularAPIView.as_view(),
        name="schema",
    ),
    path(
        "api/docs/",
        SpectacularSwaggerView.as_view(url_name="schema"),
        name="swagger-ui",
    ),
    path(
        "api/redoc/",
        SpectacularRedocView.as_view(url_name="schema"),
        name="redoc",
    ),
]
```

The API documentation will be available at:

```text
http://127.0.0.1:8000/api/docs/
```

---

## 14. Configure CORS

Install and enable `django-cors-headers`.

Add the application to `INSTALLED_APPS`:

```python
"corsheaders",
```

Add middleware near the beginning of the middleware list:

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    # Other middleware
]
```

Configure allowed development origins:

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:4200",
]
```

Add other required origins explicitly.

Do not use unrestricted CORS settings in production.

---

## 15. Configure API URL Structure

Use versioned API routes.

Recommended structure:

```text
/api/v1/
    accounts/
    businesses/
    services/
    bookings/
    availability/
    notifications/
    reviews/
```

Example:

```python
from django.urls import include, path

urlpatterns = [
    path("api/v1/accounts/", include("apps.accounts.urls")),
    path("api/v1/businesses/", include("apps.businesses.urls")),
    path("api/v1/services/", include("apps.catalog.urls")),
    path("api/v1/bookings/", include("apps.bookings.urls")),
    path("api/v1/availability/", include("apps.availability.urls")),
    path("api/v1/notifications/", include("apps.notifications.urls")),
    path("api/v1/reviews/", include("apps.reviews.urls")),
]
```

Individual application URL files should be added as the corresponding modules are implemented.

---

## 16. Run Initial Database Migrations

Run Django migrations:

```bash
python manage.py migrate
```

Create an administrative user:

```bash
python manage.py createsuperuser
```

Run the development server:

```bash
python manage.py runserver
```

Open the following addresses:

| Resource | URL |
|---|---|
| Django server | http://127.0.0.1:8000/ |
| Django admin | http://127.0.0.1:8000/admin/ |
| OpenAPI schema | http://127.0.0.1:8000/api/schema/ |
| Swagger UI | http://127.0.0.1:8000/api/docs/ |
| ReDoc | http://127.0.0.1:8000/api/redoc/ |

---

## 17. Configure Git Ignore

Ensure `.gitignore` excludes local and generated files:

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo

# Virtual environment
venv/
.venv/

# Environment variables
.env
.env.*

!.env.example

# Django
db.sqlite3
staticfiles/
media/

# Testing
.pytest_cache/
.coverage
htmlcov/

# IDE
.vscode/
.idea/

# Operating system
.DS_Store
Thumbs.db
```

Review ignore rules before committing to ensure required project files are not excluded.

---

## 18. Run Tests

Use pytest for backend testing.

Run all tests:

```bash
pytest
```

Run tests for a specific application:

```bash
pytest apps/accounts/
```

Run with coverage:

```bash
pytest --cov=apps --cov-report=html
```

Tests should cover:

- Authentication.
- Permissions.
- Business profile management.
- Service management.
- Availability calculations.
- Booking creation and updates.
- Booking conflict prevention.
- API validation.
- Notifications.

Use isolated test data and avoid sending real notifications or payments during automated tests.

---

## 19. Code Quality

Run Ruff checks:

```bash
ruff check .
```

Format code:

```bash
ruff format .
```

Run both before submitting a pull request.

---

## 20. Initial Setup Checklist

- [ ] Clone `pellora-back`.
- [ ] Install the required Python version.
- [ ] Create and activate a virtual environment.
- [ ] Install backend dependencies.
- [ ] Initialize Django project configuration.
- [ ] Create initial Django applications.
- [ ] Configure environment variables.
- [ ] Install and configure PostgreSQL.
- [ ] Configure Django settings.
- [ ] Configure Django REST Framework.
- [ ] Configure JWT authentication.
- [ ] Configure CORS.
- [ ] Configure OpenAPI documentation.
- [ ] Run database migrations.
- [ ] Create a superuser.
- [ ] Start the development server.
- [ ] Verify API documentation.
- [ ] Run automated tests.
- [ ] Run Ruff checks.
- [ ] Verify `.gitignore`.

---

## 21. Development Guidelines

1. Keep business logic out of API views wherever practical.
2. Use serializers for request validation and response representation.
3. Use service modules for important business operations.
4. Use Django ORM for database access.
5. Use database transactions for operations that must succeed or fail together.
6. Enforce booking conflict prevention at the database level as well as in application logic.
7. Store timestamps in UTC and display them using the relevant business timezone.
8. Keep secrets outside source control.
9. Write automated tests for business-critical functionality.
10. Maintain API compatibility between Angular, Flutter, and the backend.

---

## 22. Next Steps

After completing the initial setup, proceed with:

1. Custom user model and account management.
2. Authentication and JWT endpoints.
3. Business and provider management.
4. Service catalog.
5. Staff and availability management.
6. Booking lifecycle and conflict prevention.
7. Notification integration.
8. API testing and documentation.