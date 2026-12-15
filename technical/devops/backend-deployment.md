# Backend Deployment

## 1. Purpose

This document describes the deployment process for the Pellora backend application.

The backend is built using Python, Django, and Django REST Framework (DRF). It provides the central API used by the Angular frontend and Flutter mobile application.

This document covers:

- Backend deployment architecture.
- Server requirements.
- Production configuration.
- Database connectivity.
- Application server setup.
- Reverse proxy configuration.
- Static and media files.
- Database migrations.
- Background workers.
- CI/CD integration.
- Health checks.
- Rollback procedures.
- Production deployment checklist.

The hosting provider and production infrastructure have not yet been finalized. Commands and configurations in this document are examples and must be adapted to the selected hosting platform.

---

## 2. Deployment Objectives

Backend deployment must provide:

1. Secure access to the API.
2. Reliable application execution.
3. Persistent database connectivity.
4. Secure environment configuration.
5. Controlled database migrations.
6. Proper error logging.
7. Health monitoring.
8. Repeatable deployment procedures.
9. Application rollback capability.
10. Minimal service interruption during releases.

The backend must remain the source of truth for business rules, booking availability, authorization, and booking status transitions.

---

## 3. Backend Deployment Architecture

The production backend follows this logical architecture:

```mermaid
flowchart TB
    CLIENT["Angular / Flutter Clients"]

    subgraph PUBLIC["Public Network"]
        DNS["DNS"]
        PROXY["HTTPS Reverse Proxy"]
    end

    subgraph PRIVATE["Private Application Network"]
        API["Django Application"]
        WORKER["Background Worker"]
        SCHEDULER["Scheduled Tasks"]
    end

    subgraph DATA["Data Infrastructure"]
        DB[("PostgreSQL")]
        REDIS[("Redis - Optional")]
        STORAGE["Object Storage"]
    end

    CLIENT --> DNS
    DNS --> PROXY
    PROXY --> API

    API --> DB
    API --> REDIS
    API --> STORAGE

    API --> WORKER
    WORKER --> DB
    WORKER --> REDIS
    SCHEDULER --> WORKER
```

The components may run on separate servers, containers, or managed services depending on the selected infrastructure.

---

## 4. Deployment Environments

The backend should support multiple deployment environments.

| Environment | Purpose | Configuration |
|---|---|---|
| Local | Developer workstation | Local settings |
| Development | Shared development | Development settings |
| Testing | Automated tests | Test settings |
| Staging | Release validation | Staging settings |
| Production | Live application | Production settings |

Each environment must have:

- Separate configuration.
- Appropriate database access.
- Environment-specific credentials.
- Correct external service endpoints.
- Appropriate logging levels.

Production credentials must never be reused in development or testing.

---

## 5. Server Requirements

The backend hosting environment must support the application's runtime requirements.

### 5.1 Software Requirements

| Component | Requirement |
|---|---|
| Operating system | Supported Linux distribution or compatible hosting platform |
| Python | Python 3.12 example; match project configuration |
| Django | Version defined by project dependencies |
| Django REST Framework | Version defined by project dependencies |
| PostgreSQL | Version compatible with project requirements |
| Application server | Gunicorn or another suitable WSGI/ASGI server |
| Reverse proxy | Nginx or platform-managed equivalent |
| Process management | System service manager or container orchestrator |

The actual versions must be defined and maintained in the project dependency and deployment configuration.

### 5.2 Infrastructure Requirements

Production infrastructure should provide:

- Sufficient CPU and memory.
- Persistent database storage.
- Secure network access.
- Application process management.
- Centralized logs.
- Automated backups.
- HTTPS support.
- Monitoring and health checks.

Resource sizing should be based on expected traffic and measured application performance.

---

## 6. Production Django Configuration

The production Django settings must be explicitly configured.

### 6.1 Required Settings

Important production settings include:

```python
DEBUG = False

ALLOWED_HOSTS = [
    "api.example.com",
]

SECURE_SSL_REDIRECT = True

SESSION_COOKIE_SECURE = True

CSRF_COOKIE_SECURE = True

SECURE_CONTENT_TYPE_NOSNIFF = True
```

The example hostname must be replaced with the actual API domain.

Additional settings should include:

- Production database configuration.
- Secret key.
- CORS allowed origins.
- CSRF trusted origins.
- Email configuration.
- Storage configuration.
- Logging configuration.
- Secure cookie settings.
- Appropriate security headers.

### 6.2 Secret Key

The Django secret key must be supplied through secure environment configuration.

Do not:

- Commit the production secret key.
- Reuse a development secret key.
- Print the secret key in logs.
- Expose it through API responses.

If the key is compromised, rotate it through a controlled procedure and assess the impact on signed data and active sessions.

### 6.3 Database Configuration

The backend must connect to the production PostgreSQL database.

Example environment variables:

```env
DATABASE_NAME=pellora_production
DATABASE_USER=pellora_backend
DATABASE_PASSWORD=<secure-secret>
DATABASE_HOST=<private-database-host>
DATABASE_PORT=5432
```

Use a dedicated database user with only the permissions required by the application and migration process.

---

## 7. Application Server

Django's development server must not be used for production traffic.

Use a production-capable application server.

### 7.1 WSGI Deployment

For a standard Django WSGI deployment, Gunicorn is a suitable option.

Example:

```bash
gunicorn config.wsgi:application \
  --bind 127.0.0.1:8000 \
  --workers 3 \
  --timeout 60
```

The module path must match the actual Django project structure.

Worker count and timeout values are illustrative. They should be selected based on available resources and workload.

### 7.2 ASGI Deployment

If Pellora introduces asynchronous features requiring ASGI, an ASGI-compatible server can be used.

The deployment architecture must match the application's actual interface and dependencies.

### 7.3 Process Management

The application server must run under a process manager or container runtime.

The process manager should:

- Start the application automatically.
- Restart failed processes.
- Support controlled restarts.
- Capture application output.
- Stop processes gracefully.
- Prevent unauthorized process execution.

Do not run production application processes manually in an interactive terminal.

---

## 8. Reverse Proxy Configuration

A reverse proxy sits between public clients and the Django application.

Nginx is one possible implementation.

### 8.1 Example Nginx Configuration

```nginx
server {
    listen 80;
    server_name api.example.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privatekey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

This is an illustrative configuration. Certificate paths, TLS settings, proxy timeouts, and security headers must be adapted to the actual environment.

### 8.2 Proxy Responsibilities

The reverse proxy should:

- Handle public HTTPS traffic.
- Redirect HTTP to HTTPS.
- Forward requests to Django.
- Set appropriate forwarding headers.
- Enforce request size limits.
- Support application health checks.
- Apply suitable timeout settings.

Django proxy-related security settings must match the actual proxy configuration.

---

## 9. Static and Media Files

Django static files and user-uploaded media have different storage requirements.

### 9.1 Static Files

Static files include:

- Django admin CSS and JavaScript.
- Application static assets.
- Other collected static resources.

Run the following command during deployment when required:

```bash
python manage.py collectstatic --noinput
```

Serve static files through an appropriate web server or static file storage service.

### 9.2 Media Files

Media files may include:

- Provider profile images.
- Service images.
- Customer uploads.
- Documents.

Production media should use persistent storage.

Object storage is recommended when appropriate.

Do not rely on a temporary application container filesystem for persistent uploads.

### 9.3 Media Security

- Validate file types.
- Enforce file size limits.
- Use safe file names.
- Restrict private media access.
- Use signed URLs where appropriate.
- Prevent unauthorized file downloads.
- Apply retention policies.

---

## 10. Database Migration Deployment

Django migrations update the database schema.

They must be handled carefully during deployment.

### 10.1 Migration Workflow

Before production deployment:

1. Review migration files.
2. Validate migrations in CI.
3. Test against a staging database.
4. Confirm application compatibility.
5. Take or verify a suitable backup when required.
6. Apply approved migrations.
7. Verify migration status.
8. Deploy compatible application code.

### 10.2 Migration Commands

Check migration status:

```bash
python manage.py showmigrations
```

Review generated SQL where useful:

```bash
python manage.py sqlmigrate app_name migration_name
```

Apply migrations:

```bash
python manage.py migrate
```

These commands must run against the intended environment.

### 10.3 Safe Migration Strategy

Prefer backward-compatible schema changes.

For potentially disruptive changes, use an expand-and-contract approach:

1. Add new database structures without removing old ones.
2. Deploy application code compatible with both structures.
3. Migrate or backfill existing data.
4. Verify application behavior.
5. Remove obsolete structures in a later deployment.

A database migration is not automatically reversed when application code is rolled back.

---

## 11. Background Workers and Scheduled Tasks

Pellora may require asynchronous processing.

Examples:

- Booking confirmation emails.
- Booking reminders.
- Push notifications.
- Bulk notifications.
- Report generation.
- Data processing.

### 11.1 Background Worker Architecture

```mermaid
flowchart LR
    API["Django API"]
    QUEUE["Task Queue"]
    WORKER["Background Worker"]
    DB[("PostgreSQL")]
    EMAIL["Email Provider"]
    PUSH["Push Notification Provider"]

    API --> QUEUE
    QUEUE --> WORKER
    WORKER --> DB
    WORKER --> EMAIL
    WORKER --> PUSH
```

A task queue such as Celery may be introduced if the application requires distributed background processing.

Redis or another supported broker may be used depending on the selected task architecture.

### 11.2 Worker Deployment

Workers should:

- Use the same application release as the backend.
- Use appropriate environment configuration.
- Access only required services.
- Support graceful shutdown.
- Record task failures.
- Retry transient failures carefully.
- Prevent duplicate side effects where necessary.

### 11.3 Scheduled Tasks

Scheduled tasks may be required for:

- Booking reminders.
- Cleanup operations.
- Periodic reports.
- Expired token cleanup.
- Maintenance operations.

The scheduler must use the intended business timezone and UTC storage conventions.

For booking reminders, use the provider or booking timezone when determining the appropriate delivery time.

Avoid scheduling duplicate reminder jobs for the same booking event.

---

## 12. Deployment Process

The production backend deployment should follow a controlled process.

```mermaid
flowchart TD
    A["Approved Release"] --> B["Build Backend Artifact"]
    B --> C["Run Automated Tests"]
    C --> D{"Tests Passed?"}
    D -->|No| E["Stop Deployment"]
    D -->|Yes| F["Deploy to Staging"]
    F --> G["Run Staging Validation"]
    G --> H{"Approved?"}
    H -->|No| E
    H -->|Yes| I["Prepare Production"]
    I --> J["Apply Approved Migrations"]
    J --> K["Deploy Backend"]
    K --> L["Restart Workers"]
    L --> M["Run Health Checks"]
    M --> N{"Healthy?"}
    N -->|No| O["Investigate / Roll Back"]
    N -->|Yes| P["Monitor Production"]
```

### 12.1 Pre-Deployment Checklist

Before deployment:

- [ ] Release version is identified.
- [ ] CI checks have passed.
- [ ] Dependencies are locked or reproducibly resolved.
- [ ] Production configuration is available.
- [ ] Database migrations are reviewed.
- [ ] Required backups are available.
- [ ] External integrations are configured.
- [ ] Deployment access is authorized.

### 12.2 Deployment Steps

A typical deployment includes:

1. Obtain the approved application artifact or source revision.
2. Install or activate the required dependencies.
3. Load production configuration.
4. Verify database connectivity.
5. Apply approved database migrations.
6. Collect static files if required.
7. Deploy the application release.
8. Restart application processes.
9. Restart or update background workers.
10. Execute health checks.
11. Monitor application logs and metrics.

The exact order may differ when using containers or platform-managed deployment services.

---

## 13. Docker-Based Deployment

Docker can package the Django application and its runtime dependencies.

### 13.1 Backend Container

A production backend container should:

- Use a maintained Python base image.
- Install dependencies from project configuration.
- Run as a non-root user where practical.
- Avoid storing secrets in image layers.
- Expose only the required application port.
- Start the production application server.
- Support graceful termination.

### 13.2 Image Versioning

Use immutable or identifiable image tags.

Examples:

```text
pellora-back:1.0.0
pellora-back:release-2026-12
pellora-back:<commit-sha>
```

Avoid relying only on the `latest` tag for production deployments.

### 13.3 Container Deployment Rules

- Keep production configuration outside the image.
- Store persistent media outside ephemeral containers.
- Use health checks.
- Restrict container permissions.
- Scan dependencies and images.
- Keep the database outside the application container lifecycle.
- Use a controlled deployment strategy.

Docker Compose may be suitable for a simple deployment, but production orchestration requirements should be evaluated separately.

---

## 14. CI/CD Integration

GitHub Actions can automate backend validation and deployment.

A typical backend pipeline includes:

1. Code checkout.
2. Python setup.
3. Dependency installation.
4. Linting.
5. Automated tests.
6. Migration validation.
7. Artifact or image creation.
8. Deployment to staging.
9. Production approval.
10. Production deployment.

### 14.1 Example CI Workflow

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
          POSTGRES_PASSWORD: test-password
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U pellora"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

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
          pip install -r requirements.txt

      - name: Run lint
        run: |
          ruff check .

      - name: Run tests
        env:
          DJANGO_SETTINGS_MODULE: config.settings.test
        run: |
          pytest
```

This example assumes:

- The project uses Ruff.
- The project uses pytest.
- The settings module matches the actual project.
- The dependency file is named `requirements.txt`.

Adjust the workflow to match the repository structure and dependency management approach.

### 14.2 Deployment Workflow

Production deployment should use:

- Protected GitHub environments.
- Restricted deployment permissions.
- Environment-specific secrets.
- Approved release artifacts.
- Deployment audit records.
- A documented rollback procedure.

Prefer identity-based authentication such as OIDC when supported by the hosting platform.

---

## 15. Health Checks

The backend should expose an appropriate health endpoint.

Example:

```text
GET /api/health/
```

A successful response might look like:

```json
{
  "status": "ok"
}
```

This response is illustrative.

### 15.1 Health Check Requirements

Health checks should determine whether the application can serve requests.

Depending on the infrastructure, checks may validate:

- Application process availability.
- Database connectivity.
- Required dependency availability.

Do not expose database credentials, internal hostnames, stack traces, or other sensitive infrastructure details.

### 15.2 Readiness and Liveness

Where the hosting platform supports them, distinguish:

**Liveness check**

Determines whether the application process is alive.

**Readiness check**

Determines whether the application is ready to accept traffic.

These checks help prevent traffic from being routed to an unhealthy or uninitialized application instance.

---

## 16. Logging and Monitoring

Production backend logs should provide enough information to investigate failures without exposing sensitive data.

### 16.1 Log Categories

- Application logs.
- HTTP request logs.
- Authentication failures.
- Database errors.
- Background task failures.
- External integration failures.
- Deployment events.
- Security-related events.

### 16.2 Monitoring Metrics

Monitor:

- API response time.
- HTTP error rate.
- Request volume.
- CPU usage.
- Memory usage.
- Database connections.
- Database query performance.
- Background task queue depth.
- Worker failures.

### 16.3 Sensitive Data Protection

Never log:

- Passwords.
- Authentication tokens.
- Secret keys.
- Full payment credentials.
- Sensitive customer information unnecessarily.

Logs should have appropriate access controls and retention periods.

---

## 17. Security Requirements

Production deployment must enforce security controls.

### Application

- [ ] Debug mode disabled.
- [ ] Allowed hosts configured.
- [ ] CORS configured.
- [ ] CSRF protection configured.
- [ ] Authentication enabled.
- [ ] Authorization enforced by the backend.
- [ ] Input validation implemented.
- [ ] Dependencies maintained.

### Infrastructure

- [ ] HTTPS enabled.
- [ ] Database access restricted.
- [ ] Secrets securely stored.
- [ ] Application runs with appropriate permissions.
- [ ] Administrative access restricted.
- [ ] Firewall rules reviewed.
- [ ] Logs protected.

### API

- [ ] Rate limiting considered.
- [ ] Sensitive endpoints protected.
- [ ] Error responses do not reveal internal details.
- [ ] Booking operations use appropriate transactions.
- [ ] Booking conflicts are prevented at the database level.

---

## 18. Rollback Strategy

A rollback restores a previously working application release when a deployment introduces a serious problem.

### 18.1 Application Rollback

A typical rollback process:

1. Identify the failed release.
2. Stop further deployment activity.
3. Select the last known-good application artifact.
4. Restore the previous application version.
5. Restart application processes.
6. Verify health checks.
7. Monitor logs and metrics.
8. Record the incident.

### 18.2 Database Considerations

Application rollback does not automatically reverse database changes.

Before deploying schema changes:

- Review migration compatibility.
- Avoid destructive migrations in the same release as dependent code changes.
- Preserve compatibility with the previous application version where practical.
- Prepare a recovery strategy for data changes.

Database restoration should be performed only through an approved recovery procedure.

### 18.3 Rollback Verification

After rollback, verify:

- API availability.
- Authentication.
- Database connectivity.
- Booking creation.
- Booking retrieval.
- Availability calculations.
- Background worker operation.
- Notification processing.

Booking integrity must be verified before considering the rollback complete.

---

## 19. Production Deployment Checklist

### Before Deployment

- [ ] Release has been approved.
- [ ] Automated tests have passed.
- [ ] Dependencies are available.
- [ ] Environment configuration is validated.
- [ ] Database migrations have been reviewed.
- [ ] Backup status is verified.
- [ ] External integrations are configured.
- [ ] Rollback plan is available.

### During Deployment

- [ ] Application artifact is deployed.
- [ ] Database migrations are applied safely.
- [ ] Static files are collected if required.
- [ ] Application processes are restarted.
- [ ] Background workers are updated.
- [ ] Health checks are executed.

### After Deployment

- [ ] API responds successfully.
- [ ] Authentication works.
- [ ] Booking workflows work.
- [ ] Availability calculations work.
- [ ] Database operations work.
- [ ] Notifications are processed.
- [ ] Error rates are normal.
- [ ] Monitoring is active.
- [ ] Deployment is recorded.

---

## 20. Operational Best Practices

1. Deploy tested and identifiable application versions.
2. Avoid manual production changes where automation is available.
3. Keep production configuration outside source control.
4. Review migrations before deployment.
5. Prefer backward-compatible database changes.
6. Keep application instances stateless where practical.
7. Store persistent media outside temporary containers.
8. Monitor deployment health.
9. Keep rollback artifacts available.
10. Document infrastructure changes.
11. Restrict production access.
12. Test database recovery regularly.

---

## 21. Related Documentation

- [Infrastructure Architecture](infrastructure-architecture.md)
- [Environment Management](environment-management.md)
- [Docker Setup](docker-setup.md)
- [Docker Compose](docker-compose.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Frontend Deployment](frontend-deployment.md)
- [Database Operations](database-operations.md)
- [Secrets Management](secrets-management.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Backup and Recovery](backup-and-recovery.md)
- [Backend Deployment](../backend/deployment.md)
- [Backend Security](../backend/security.md)
- [Backend Environment Variables](../backend/environment-variables.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)