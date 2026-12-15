# Pellora: DevOps Documentation

## 1. Purpose

This section documents the DevOps practices, infrastructure, automation, deployment, and operational processes used by Pellora.

It provides guidelines for managing application environments and delivering reliable releases across the backend, frontend, and mobile applications.

**Repositories covered:**

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

---

## 2. DevOps Objectives

The DevOps strategy aims to:

1. Automate application builds and testing.
2. Maintain consistent development, staging, and production environments.
3. Simplify application deployment.
4. Improve infrastructure reliability.
5. Protect application secrets.
6. Monitor application health.
7. Support backup and recovery.
8. Enable safe releases and rollbacks.
9. Reduce manual operational work.
10. Maintain deployment documentation.

---

## 3. Technology Stack

| Area | Technology |
|---|---|
| Version control | Git |
| Repository hosting | GitHub |
| CI/CD | GitHub Actions |
| Backend | Django, Django REST Framework |
| Frontend | Angular, TypeScript |
| Mobile | Flutter, Dart |
| Database | PostgreSQL |
| Containerization | Docker |
| Container orchestration | Docker Compose |
| Web server / reverse proxy | Nginx |
| API documentation | OpenAPI / Swagger |
| Application monitoring | To be selected |
| Error tracking | To be selected |
| Push notifications | Firebase Cloud Messaging |

Specific infrastructure providers and monitoring services should be documented when selected.

---

## 4. DevOps Architecture

```mermaid
flowchart TD
    A["Developer"] --> B["GitHub Repositories"]

    B --> C["GitHub Actions"]

    C --> D["Code Quality Checks"]
    D --> E["Automated Tests"]
    E --> F["Application Builds"]

    F --> G["Backend Deployment"]
    F --> H["Frontend Deployment"]

    G --> I["Django API"]
    H --> J["Angular Application"]

    I --> K["PostgreSQL"]
    I --> L["External Services"]

    M["Flutter Application"] --> I

    N["Monitoring and Logging"] --> G
    N --> H
    N --> K
```

The architecture supports independent deployment of the backend and frontend.

The Flutter application is built and distributed separately through Android and iOS distribution channels.

---

## 5. Environment Strategy

Pellora should maintain three environments.

| Environment | Purpose |
|---|---|
| Development | Local development and debugging |
| Staging | Integration testing and release verification |
| Production | Live customer-facing application |

### Development

Used by developers to implement and test features.

Typical services:

- Local Django backend.
- Local PostgreSQL database.
- Angular development server.
- Flutter emulator or simulator.
- Local environment variables.

### Staging

Used for:

- QA testing.
- API integration testing.
- Frontend verification.
- Mobile release testing.
- Database migration verification.
- Pre-production checks.

### Production

Used for actual customer traffic.

Production must have:

- HTTPS.
- Secure environment variables.
- Production PostgreSQL database.
- Automated backups.
- Monitoring.
- Error logging.
- Controlled deployments.

---

## 6. CI/CD Strategy

GitHub Actions is the primary CI/CD automation platform.

Each repository should have its own workflows according to its technology stack.

### Backend CI

- Install Python dependencies.
- Run Ruff.
- Run Django checks.
- Run pytest.
- Validate migrations.
- Build Docker image.

### Frontend CI

- Install Node.js dependencies.
- Run Angular formatting and lint checks.
- Run unit tests.
- Build Angular application.
- Run applicable end-to-end tests.

### Mobile CI

- Install Flutter.
- Run Dart formatting.
- Run Flutter analysis.
- Run Flutter tests.
- Build Android artifacts.
- Build iOS artifacts using macOS runners.

### Documentation CI

- Validate Markdown formatting.
- Check internal documentation links.
- Check Mermaid diagram syntax where tooling is available.

---

## 7. Infrastructure Management

Infrastructure should be documented and managed consistently.

Important components:

| Component | Responsibility |
|---|---|
| Application server | Runs Django backend |
| Web server | Serves Angular application |
| Reverse proxy | Routes HTTPS requests |
| Database server | Stores application data |
| File storage | Stores uploaded media |
| DNS | Resolves application domains |
| SSL/TLS | Secures communication |
| Monitoring | Tracks application health |

The actual hosting provider and infrastructure topology should be recorded after deployment decisions are finalized.

---

## 8. Containerization

Docker should be used to provide consistent application environments.

Recommended containerized services:

- Django backend.
- PostgreSQL database.
- Redis, if introduced.
- Background workers, if required.
- Nginx, where appropriate.

Docker Compose should be used for local multi-service development and suitable deployment environments.

Production deployments must use persistent storage, secure secrets, health checks, and controlled database migration procedures.

---

## 9. Deployment Strategy

Backend and frontend deployments should be independent.

### Backend Deployment

Typical process:

1. Validate code.
2. Run automated tests.
3. Build application image.
4. Deploy application.
5. Apply database migrations.
6. Restart or replace application processes.
7. Verify health endpoints.
8. Monitor logs.

### Frontend Deployment

Typical process:

1. Install dependencies.
2. Run tests.
3. Build Angular production application.
4. Upload build artifacts.
5. Configure Nginx or hosting platform.
6. Verify application availability.

### Mobile Deployment

Mobile releases are distributed through:

- Google Play Console.
- Apple App Store Connect.
- Internal testing channels.

Refer to:

`technical/mobile/build-and-release.md`

---

## 10. Database Operations

PostgreSQL is Pellora's primary database.

Database operations must include:

- Controlled schema migrations.
- Automated backups.
- Backup retention.
- Restore testing.
- Database monitoring.
- Access control.
- Connection management.

Database migrations should be reviewed before production deployment.

Destructive migrations require a documented recovery or data migration strategy.

---

## 11. Security and Secrets Management

Security requirements apply to all environments.

Rules:

1. Never commit secrets to Git.
2. Use GitHub Actions secrets for CI/CD credentials.
3. Restrict production deployment permissions.
4. Use HTTPS.
5. Protect database credentials.
6. Restrict infrastructure access.
7. Rotate compromised credentials.
8. Keep dependencies updated.
9. Maintain secure backups.
10. Review access permissions periodically.

Environment-specific secrets must remain separate.

---

## 12. Monitoring and Logging

Monitoring should provide visibility into:

- Backend availability.
- API response times.
- HTTP error rates.
- Database health.
- Background task failures.
- Frontend availability.
- Mobile application crashes.
- Storage usage.
- Resource utilization.

Logs should be centralized where practical.

Sensitive information, authentication tokens, and private customer data must not be exposed through logs.

---

## 13. Backup and Recovery

Backup procedures should cover:

- PostgreSQL database.
- Uploaded media.
- Important configuration.
- Infrastructure deployment configuration.
- Required application artifacts.

Recovery procedures should be tested periodically.

Define and document:

- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).
- Backup frequency.
- Retention policy.
- Backup encryption.
- Restoration responsibilities.

---

## 14. Release Management

Every production release should be traceable.

Maintain:

- Release version.
- Git commit reference.
- Deployment date.
- Environment.
- Database migration details.
- Release notes.
- Deployment status.
- Rollback instructions.

Production deployment should require successful CI checks and appropriate approval.

---

## 15. DevOps Documentation Structure

Recommended directory structure:

```text
technical/
└── devops/
    ├── README.md
    ├── development-environment.md
    ├── docker-setup.md
    ├── docker-compose.md
    ├── github-actions.md
    ├── ci-cd-pipeline.md
    ├── environment-management.md
    ├── infrastructure-architecture.md
    ├── backend-deployment.md
    ├── frontend-deployment.md
    ├── database-operations.md
    ├── secrets-management.md
    ├── monitoring-and-logging.md
    ├── backup-and-recovery.md
    ├── release-management.md
    └── disaster-recovery.md
```

Each document should explain its purpose, configuration, operational procedures, and relevant security considerations.

---

## 16. DevOps Best Practices

1. Automate repetitive operations.
2. Keep development and production environments separate.
3. Use version-controlled infrastructure configuration.
4. Run automated tests before deployment.
5. Protect deployment credentials.
6. Maintain database backups.
7. Test recovery procedures.
8. Monitor production continuously.
9. Document deployment changes.
10. Prefer small, reversible releases.
11. Avoid unreviewed production changes.
12. Keep infrastructure documentation updated.

---

## 17. Related Documentation

- `technical/README.md`
- `technical/architecture/system-architecture.md`
- `technical/architecture/infrastructure-architecture.md`
- `technical/backend/deployment.md`
- `technical/backend/backup-and-recovery.md`
- `technical/frontend/build-and-deployment.md`
- `technical/mobile/build-and-release.md`
- `technical/mobile/security.md`