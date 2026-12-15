# Backend Deployment

## 1. Overview

This document describes how to deploy the Pellora Django REST Framework backend across development, staging, and production environments.

The deployment process should provide:

- Consistent application builds.
- Secure configuration management.
- Reliable database connectivity.
- Automated testing.
- Controlled database migrations.
- Application monitoring.
- Backup and recovery procedures.
- Rollback capabilities.

The backend is deployed independently from the Angular frontend and Flutter mobile application.

---

## 2. Deployment Architecture

```mermaid
flowchart TD
    U["Users"] --> LB["HTTPS / Reverse Proxy"]
    LB --> API["Django REST API"]

    API --> DB[("PostgreSQL")]
    API --> REDIS["Redis - Optional"]
    API --> STORAGE["Media Storage"]
    API --> EMAIL["Email Provider"]

    REDIS --> WORKER["Celery Worker - Optional"]
    WORKER --> EMAIL
    WORKER --> STORAGE

    ADMIN["Deployment Pipeline"] --> API
    ADMIN --> DB
```

### Main Components

| Component | Responsibility |
|---|---|
| Django | Backend application |
| DRF | REST API |
| PostgreSQL | Primary database |
| Gunicorn | WSGI application server |
| Nginx or platform proxy | HTTPS and reverse proxy |
| Redis | Optional task broker and cache |
| Celery | Optional background processing |
| Object storage | Production media storage |

---

## 3. Deployment Environments

Pellora should maintain separate environments.

| Environment | Purpose | Deployment |
|---|---|---|
| Development | Local development | Manual / Docker |
| Testing | Automated tests | CI pipeline |
| Staging | Pre-production verification | Automated |
| Production | Live application | Controlled release |

Each environment must have separate:

- Database.
- Environment variables.
- Secret credentials.
- Storage configuration.
- External service credentials.

Never use production credentials in development or testing.

---

## 4. Production Server Requirements

The production environment should provide:

- Supported Python version.
- PostgreSQL database.
- HTTPS support.
- Application server.
- Persistent media storage where required.
- Environment variable management.
- Monitoring and logging.
- Automated backups.

The actual server specifications should be selected according to expected traffic and workload.

---

## 5. Production Dependencies

Example dependencies:

```text
Django
djangorestframework
djangorestframework-simplejwt
psycopg[binary]
drf-spectacular
django-cors-headers
gunicorn
django-environ
```

Optional dependencies:

```text
celery
redis
django-storages
boto3
sentry-sdk
```

Use a committed dependency lock or pinned requirements file for reproducible deployments.

Do not install development-only packages in the production environment.

---

## 6. Production Settings

Use a dedicated production settings module.

Recommended structure:

```text
config/
    settings/
        __init__.py
        base.py
        development.py
        testing.py
        production.py
```

Production settings should enforce:

```python
DEBUG = False

SECURE_SSL_REDIRECT = True

SESSION_COOKIE_SECURE = True

CSRF_COOKIE_SECURE = True

SECURE_CONTENT_TYPE_NOSNIFF = True
```

Configure:

- Exact allowed hosts.
- HTTPS and trusted proxy behavior.
- Secure cookies.
- CORS origins.
- CSRF trusted origins.
- Database credentials.
- Email provider.
- Logging.
- Static and media storage.

Review Django's deployment checklist before releasing.

Do not blindly enable proxy-related security settings without verifying the reverse proxy configuration.

---

## 7. Docker Deployment

Docker provides a consistent deployment environment.

### Backend Dockerfile

Example:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements/ requirements/

RUN pip install --no-cache-dir \
    -r requirements/production.txt

COPY . .

RUN python manage.py collectstatic --noinput

EXPOSE 8000

CMD ["gunicorn", "config.wsgi:application", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "3"]
```

Adjust the Python version and worker configuration to match the project's tested dependencies and deployment resources.

### Important Docker Guidelines

- Run the application as a non-root user.
- Keep secrets outside the image.
- Use a production dependency file.
- Avoid storing persistent user uploads inside an ephemeral container.
- Use health checks.
- Pin production image versions.
- Build and test images through CI.

---

## 8. Database Deployment

PostgreSQL should be managed separately from the application container where possible.

### Deployment Requirements

- Create a production database.
- Create a dedicated database user.
- Configure restricted network access.
- Enable automated backups.
- Monitor storage and connections.
- Use encrypted connections where supported.

### Database Migrations

Before deploying application changes:

```bash
python manage.py migrate --check
python manage.py migrate
```

The migration process must be controlled.

Recommended sequence:

1. Create a database backup when required.
2. Review pending migrations.
3. Test migrations in staging.
4. Deploy compatible application code.
5. Apply production migrations.
6. Verify application health.

For changes that may break compatibility, use an expand-and-contract migration strategy.

Avoid destructive schema changes in the same release that introduces new application code depending on the replacement schema.

---

## 9. Static and Media Files

Django static files and user-uploaded media must be handled separately.

### Static Files

Collect static files during deployment:

```bash
python manage.py collectstatic --noinput
```

Serve static files through the configured web server or storage provider.

### Media Files

User-uploaded files may include:

- Business logos.
- Staff profile images.
- Service images.
- Customer-uploaded images, if supported.

Production media should use persistent storage, such as an object storage service.

Do not rely on the container's temporary filesystem for permanent uploads.

Validate uploaded file types, sizes, and access permissions.

---

## 10. Application Server

Use Gunicorn to serve Django through WSGI.

Example:

```bash
gunicorn config.wsgi:application \
    --bind 0.0.0.0:8000 \
    --workers 3 \
    --timeout 60
```

Worker count and timeout values should be tuned according to:

- CPU resources.
- Memory availability.
- Request duration.
- Database connection limits.
- Expected concurrent traffic.

Do not use Django's development server in production.

---

## 11. Reverse Proxy and HTTPS

A reverse proxy or hosting platform ingress should:

- Terminate HTTPS.
- Forward requests to Gunicorn.
- Set appropriate forwarding headers.
- Enforce request size limits.
- Serve static files when configured.
- Apply security headers where appropriate.

Use valid TLS certificates and automated renewal.

The application must correctly identify HTTPS requests when operating behind a trusted proxy.

---

## 12. Background Workers

If Celery is implemented, deploy workers separately from the Django web process.

Example:

```bash
celery -A config worker \
    --loglevel=INFO
```

For scheduled tasks:

```bash
celery -A config beat \
    --loglevel=INFO
```

Background tasks may handle:

- Booking reminders.
- Email delivery.
- Push notifications.
- Retry operations.
- Other non-blocking processing.

The web application should remain operational if an optional notification provider temporarily fails.

Configure worker monitoring, task retries, and failure handling.

---

## 13. Health Checks

Provide health endpoints for deployment monitoring.

Recommended endpoints:

| Endpoint | Purpose |
|---|---|
| `/health/live/` | Application process is alive |
| `/health/ready/` | Application is ready to receive traffic |

### Liveness Check

Should verify that the application process is running.

### Readiness Check

May verify critical dependencies, such as database connectivity.

Health endpoints should not expose credentials, internal configuration, or sensitive infrastructure details.

Use separate monitoring checks for optional dependencies where appropriate.

---

## 14. CI/CD Pipeline

Use GitHub Actions to automate backend quality checks and deployment.

Recommended pipeline:

```mermaid
flowchart TD
    A["Push / Pull Request"] --> B["Install Dependencies"]
    B --> C["Lint and Format Checks"]
    C --> D["Run Tests"]
    D --> E["Build Docker Image"]
    E --> F["Deploy to Staging"]
    F --> G["Smoke Tests"]
    G --> H["Production Approval"]
    H --> I["Deploy Production"]
    I --> J["Health Verification"]
```

### CI Checks

- Dependency installation.
- Ruff linting.
- Formatting checks.
- Django system checks.
- Automated tests.
- Migration checks.
- Docker image build.

### Deployment Checks

- Successful application startup.
- Database connectivity.
- Migration success.
- Health endpoint response.
- Critical API smoke tests.

Production deployment should require appropriate approval and permissions.

---

## 15. Example GitHub Actions Workflow

Create:

```text
.github/
    workflows/
        backend-ci.yml
```

Example:

```yaml
name: Backend CI

on:
  push:
    branches:
      - main
      - develop
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: pellora_test
          POSTGRES_USER: pellora
          POSTGRES_PASSWORD: pellora_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd="pg_isready -U pellora"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=5

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements/development.txt

      - name: Run lint checks
        run: ruff check .

      - name: Run Django checks
        env:
          DJANGO_SETTINGS_MODULE: config.settings.testing
        run: python manage.py check

      - name: Run migrations check
        env:
          DJANGO_SETTINGS_MODULE: config.settings.testing
          DB_NAME: pellora_test
          DB_USER: pellora
          DB_PASSWORD: pellora_test
          DB_HOST: localhost
          DB_PORT: 5432
        run: python manage.py migrate --check

      - name: Run tests
        env:
          DJANGO_SETTINGS_MODULE: config.settings.testing
          DB_NAME: pellora_test
          DB_USER: pellora
          DB_PASSWORD: pellora_test
          DB_HOST: localhost
          DB_PORT: 5432
        run: pytest
```

This workflow is a starting point. Adjust dependency paths, required environment variables, and settings modules to match the actual repository.

Pin third-party GitHub Actions to reviewed commit SHAs for stronger supply-chain security.

---

## 16. Deployment Procedure

### Step 1: Prepare Release

- Review merged changes.
- Confirm tests pass.
- Review dependency changes.
- Review database migrations.
- Prepare release notes.

### Step 2: Build Application

- Build the production Docker image.
- Run security and quality checks.
- Tag the image with a version or commit identifier.

### Step 3: Configure Environment

- Set production environment variables.
- Configure database access.
- Configure external integrations.
- Verify secrets are available.

### Step 4: Deploy Application

- Deploy the new application image.
- Apply approved database migrations.
- Start or restart application processes.
- Start background workers if configured.

### Step 5: Verify Deployment

- Check health endpoints.
- Verify database connectivity.
- Test authentication.
- Test booking APIs.
- Verify logs and monitoring.
- Confirm background processing.

### Step 6: Complete Release

- Record the deployed version.
- Update release documentation.
- Monitor application health.

---

## 17. Rollback Strategy

A rollback plan should be prepared before every production release.

### Application Rollback

- Identify the previously deployed image.
- Redeploy the previous compatible image.
- Verify application health.
- Check API functionality.

### Database Rollback

Database rollback requires additional care.

Preferred approach:

- Use backward-compatible migrations.
- Avoid destructive changes during initial deployment.
- Restore backups only when necessary.
- Test database recovery procedures.

Rolling back application code does not automatically reverse database migrations.

---

## 18. Monitoring and Logging

Monitor:

- Application availability.
- API response time.
- HTTP 4xx and 5xx rates.
- Database connectivity.
- Database storage.
- CPU and memory usage.
- Background worker status.
- Notification delivery failures.

Centralize application logs and protect them from unauthorized access.

Alert on critical failures and sustained performance degradation.

---

## 19. Backup and Recovery

Production database backups must be automated.

Recommended practices:

- Schedule regular backups.
- Encrypt backups.
- Store backups separately from the primary database.
- Restrict backup access.
- Define retention policies.
- Test restoration periodically.

Define:

- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).

Back up uploaded media separately from PostgreSQL.

A backup is not considered reliable until restoration has been tested.

---

## 20. Security Checklist

- [ ] `DEBUG=False`.
- [ ] HTTPS enabled.
- [ ] Secure cookies configured.
- [ ] Allowed hosts restricted.
- [ ] CORS origins restricted.
- [ ] Secrets stored securely.
- [ ] Database access restricted.
- [ ] Application runs as non-root.
- [ ] Dependencies reviewed and updated.
- [ ] Upload validation implemented.
- [ ] Logs do not expose secrets.
- [ ] Backups encrypted.
- [ ] Production access restricted.
- [ ] Monitoring and alerting enabled.

---

## 21. Deployment Checklist

### Before Deployment

- [ ] Tests pass.
- [ ] Lint checks pass.
- [ ] Docker image builds.
- [ ] Migrations reviewed.
- [ ] Environment variables verified.
- [ ] Database backup completed when required.
- [ ] Rollback plan prepared.

### During Deployment

- [ ] Deploy application image.
- [ ] Apply migrations.
- [ ] Start application processes.
- [ ] Start workers if configured.
- [ ] Verify health checks.

### After Deployment

- [ ] Test authentication.
- [ ] Test booking functionality.
- [ ] Check application logs.
- [ ] Check database connectivity.
- [ ] Check notification processing.
- [ ] Confirm monitoring is healthy.
- [ ] Record release version.

---

## 22. Final Guidelines

- Keep deployment environments separate.
- Use Docker for reproducible builds.
- Never deploy Django's development server.
- Use Gunicorn or an appropriate production application server.
- Manage secrets outside Git.
- Apply database migrations carefully.
- Use persistent storage for user uploads.
- Automate tests and deployment checks.
- Maintain a tested rollback strategy.
- Monitor production continuously.