# Pellora: CI/CD Pipeline

## 1. Purpose

This document defines the Continuous Integration (CI) and Continuous Delivery/Deployment (CD) strategy for Pellora.

CI/CD automates the process of validating, building, testing and deploying application changes.

Pellora uses GitHub Actions as its primary CI/CD automation platform.

The pipeline covers four repositories:

| Repository | Technology | Pipeline responsibility |
|---|---|---|
| `pellora-back` | Django, Python | Backend testing and deployment |
| `pellora-front` | Angular, TypeScript | Frontend testing and deployment |
| `pellora-app` | Flutter, Dart | Mobile testing and release builds |
| `pellora-docs` | Markdown | Documentation validation and publishing |

The initial deployment strategy prioritizes the web application. Mobile application releases can be introduced after the web platform is stable.

---

## 2. CI/CD Objectives

The CI/CD pipeline should:

- Detect errors before code reaches production.
- Automate application testing.
- Maintain consistent build environments.
- Validate database migrations.
- Build versioned application artifacts.
- Deploy changes through controlled environments.
- Protect production credentials.
- Support rollback and recovery.
- Reduce manual deployment errors.
- Provide visibility into build and deployment status.

---

## 3. Continuous Integration

Continuous Integration means developers frequently integrate their changes into shared branches.

Each integration should trigger automated validation.

### CI responsibilities

1. Checkout source code.
2. Install required dependencies.
3. Check code formatting.
4. Run linting.
5. Run static analysis.
6. Execute automated tests.
7. Validate application builds.
8. Report workflow results.

### CI workflow

```mermaid
flowchart TD
    A["Developer creates commit"]
    B["Push branch to GitHub"]
    C["Create or update Pull Request"]
    D["GitHub Actions starts"]
    E["Install dependencies"]
    F["Run lint and static analysis"]
    G["Run automated tests"]
    H["Build application"]
    I{"All checks pass?"}
    J["Approve and merge"]
    K["Fix issues and push again"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
    I -->|Yes| J
    I -->|No| K
    K --> D
```

---

## 4. Continuous Delivery and Deployment

Continuous Delivery ensures that validated application changes are ready for deployment.

Continuous Deployment automatically releases validated changes to an environment.

Pellora should initially use controlled deployment with manual production approval.

### CD responsibilities

- Build release artifacts.
- Create versioned Docker images.
- Publish artifacts to an approved registry.
- Deploy backend services.
- Deploy frontend assets.
- Apply database migrations.
- Verify application health.
- Monitor deployment results.
- Support rollback.

Production deployment should not happen automatically from an unreviewed feature branch.

---

## 5. Deployment Environments

Pellora should maintain separate environments.

| Environment | Purpose | Deployment approach |
|---|---|---|
| Local | Developer workstation | Manual |
| Development | Shared development testing | Automated or manual |
| Staging | Pre-production validation | Automated after integration |
| Production | Live application | Controlled approval |

### Environment architecture

```mermaid
flowchart TD
    DEV["Developer workstation"]
    GIT["GitHub repository"]
    CI["GitHub Actions CI"]
    DEVELOPMENT["Development environment"]
    STAGING["Staging environment"]
    APPROVAL["Production approval"]
    PRODUCTION["Production environment"]

    DEV --> GIT
    GIT --> CI
    CI --> DEVELOPMENT
    DEVELOPMENT --> STAGING
    STAGING --> APPROVAL
    APPROVAL --> PRODUCTION
```

Each environment must have independent configuration and credentials.

Production data must never be copied into development or staging without an approved data-protection process.

---

## 6. Branching Strategy

Pellora can use the following Git branching model:

| Branch | Purpose |
|---|---|
| `main` | Stable production code |
| `develop` | Integration branch |
| `feature/*` | New features |
| `fix/*` | General bug fixes |
| `hotfix/*` | Urgent production fixes |
| `release/*` | Release preparation |

Example:

```text
main
 |
 └── develop
      |
      ├── feature/customer-booking
      ├── feature/provider-dashboard
      ├── feature/notifications
      └── fix/booking-validation
```

The exact branching strategy should remain consistent across all repositories.

For smaller teams, a simpler trunk-based workflow may be more appropriate.

---

## 7. Backend CI/CD Pipeline

The backend pipeline validates and deploys the Django REST API.

### CI stages

1. Checkout repository.
2. Set up Python.
3. Install dependencies.
4. Run Ruff.
5. Run Django system checks.
6. Validate migrations.
7. Run pytest.
8. Build Docker image.

### CD stages

1. Create a versioned backend image.
2. Push the image to the configured container registry.
3. Deploy to development or staging.
4. Execute database migrations.
5. Run health checks.
6. Deploy to production after approval.
7. Verify API availability.

### Backend pipeline

```mermaid
flowchart TD
    A["Backend code push"]
    B["Install Python dependencies"]
    C["Lint and static checks"]
    D["Run backend tests"]
    E["Validate migrations"]
    F["Build Docker image"]
    G["Push image to registry"]
    H["Deploy backend"]
    I["Apply migrations"]
    J["Health checks"]
    K["Deployment complete"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K
```

### Migration safety

Database migrations require special attention.

Before production deployment:

- Review migration operations.
- Identify potentially destructive changes.
- Check migration compatibility with the running application.
- Back up the database when appropriate.
- Prefer backward-compatible schema changes.
- Avoid combining risky schema changes and application changes into one irreversible operation.

For zero-downtime changes, use an expand-and-contract migration strategy.

---

## 8. Frontend CI/CD Pipeline

The frontend pipeline validates and deploys the Angular application.

### CI stages

1. Checkout repository.
2. Set up Node.js.
3. Install dependencies using `npm ci`.
4. Run linting.
5. Run unit tests.
6. Build production assets.
7. Execute E2E tests where configured.

### CD stages

1. Generate production build.
2. Publish build artifacts.
3. Deploy assets to the configured hosting environment.
4. Configure web server routing.
5. Verify application availability.

### Frontend pipeline

```mermaid
flowchart TD
    A["Frontend code push"]
    B["Install npm dependencies"]
    C["Run lint"]
    D["Run unit tests"]
    E["Build Angular application"]
    F["Run E2E tests"]
    G["Publish build artifact"]
    H["Deploy frontend"]
    I["Verify application"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

The frontend must use the correct API base URL for each environment.

Never include private credentials in Angular production bundles.

---

## 9. Mobile CI/CD Pipeline

The mobile pipeline validates Flutter code and prepares platform-specific release artifacts.

### CI stages

1. Checkout repository.
2. Install Flutter.
3. Run `flutter pub get`.
4. Validate Dart formatting.
5. Run `flutter analyze`.
6. Execute Flutter tests.
7. Validate Android builds.

### CD stages

1. Select release version.
2. Prepare release configuration.
3. Build signed Android App Bundle.
4. Build signed iOS application.
5. Validate release artifacts.
6. Publish to the appropriate distribution channel.
7. Monitor release status.

### Mobile pipeline

```mermaid
flowchart TD
    A["Mobile code push"]
    B["Set up Flutter"]
    C["Install dependencies"]
    D["Dart formatting and analysis"]
    E["Run Flutter tests"]
    F["Build validation"]
    G["Prepare release"]
    H["Sign Android and iOS builds"]
    I["Publish to distribution channels"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

iOS release builds require macOS runners and compatible Xcode tooling.

Mobile signing credentials must be securely managed.

Mobile releases should be coordinated with backend API compatibility requirements.

---

## 10. Documentation CI/CD Pipeline

Documentation changes should also pass automated validation.

Suggested checks:

- Markdown syntax validation.
- Internal link validation.
- Documentation structure validation.
- Required file checks.
- Optional documentation site generation.

Documentation should be updated when API contracts, architecture, deployment processes or business rules change.

---

## 11. Docker Image Versioning

Backend and frontend container images should use identifiable tags.

Recommended tagging strategy:

```text
pellora-back:1.0.0
pellora-back:1.0.1
pellora-back:<commit-sha>

pellora-front:1.0.0
pellora-front:1.0.1
pellora-front:<commit-sha>
```

Use:

- Semantic versions for releases.
- Commit SHA tags for traceability.
- Immutable image references for production deployment.

Avoid relying only on the `latest` tag.

Each production deployment should be traceable to a specific source commit and image digest.

---

## 12. Database Migration Pipeline

Database migrations must be treated as a separate deployment concern.

Recommended process:

```mermaid
flowchart TD
    A["Migration committed"]
    B["CI checks migration files"]
    C["Run migration tests"]
    D["Review migration"]
    E["Create database backup if required"]
    F["Deploy compatible application"]
    G["Apply migration"]
    H["Verify database"]
    I["Deployment continues"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

Important rules:

- Never manually modify production schema without recording the change.
- Never delete migration history casually.
- Review data migrations carefully.
- Avoid destructive operations without a recovery plan.
- Ensure the application and schema remain compatible during deployment.
- Use database backups before high-risk changes.

---

## 13. Deployment Configuration

Each environment requires its own configuration.

Example:

| Configuration | Development | Staging | Production |
|---|---|---|---|
| Django debug | Enabled when appropriate | Disabled | Disabled |
| Database | Development DB | Staging DB | Production DB |
| API domain | Development domain | Staging domain | Production domain |
| Frontend domain | Development domain | Staging domain | Production domain |
| Email | Test service | Staging configuration | Production provider |
| Logging | Developer-friendly | Structured | Structured and centralized |
| Credentials | Local secrets | Protected environment secrets | Protected production secrets |

Configuration should be provided through environment variables or an approved secrets-management mechanism.

---

## 14. GitHub Actions Deployment Workflow

Deployment workflows should be stored in:

```text
.github/workflows/deploy.yml
```

Example deployment structure:

```yaml
name: Deploy Backend

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    name: Deploy to Staging

    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Validate deployment configuration
        run: |
          test -n "${{ vars.DEPLOY_TARGET }}"

      - name: Deploy application
        env:
          DEPLOY_TARGET: ${{ vars.DEPLOY_TARGET }}
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: |
          echo "Connect this step to the selected deployment platform"
```

This is a structural example, not a complete deployment implementation.

The actual deployment mechanism must be selected before adding production deployment commands.

Avoid printing secrets or sensitive configuration in workflow logs.

---

## 15. Production Deployment Approval

Production deployments should require explicit approval.

Recommended process:

1. Release candidate is prepared.
2. Staging deployment completes.
3. Automated smoke tests pass.
4. Product or technical review is completed.
5. Production deployment is approved.
6. Deployment workflow executes.
7. Post-deployment checks run.

GitHub Environments can enforce required reviewers and restrict which branches are allowed to deploy.

---

## 16. Deployment Health Checks

After deployment, verify the application.

### Backend checks

- API health endpoint responds successfully.
- Database connection works.
- Authentication endpoints work.
- Critical API endpoints respond correctly.
- Background workers are operational where applicable.

### Frontend checks

- Main application loads.
- Angular routing works.
- API communication succeeds.
- Authentication flow works.
- Critical booking pages load.

### Mobile checks

- Release build installs.
- Application launches.
- Authentication works.
- API connectivity works.
- Critical booking flows function.
- Push notifications work where configured.

Health checks should verify actual application readiness, not only whether a container is running.

---

## 17. Rollback Strategy

Every production deployment must have a rollback plan.

### Backend rollback

- Identify the previously deployed image.
- Confirm database schema compatibility.
- Restore the previous image if appropriate.
- Verify API availability.
- Investigate the failed release.

### Frontend rollback

- Identify the previous successful build.
- Restore the previous deployed assets.
- Verify application loading.
- Confirm API compatibility.

### Database rollback

Database rollback is more complex than application rollback.

Prefer forward-fix migrations when practical.

Before attempting a database restoration:

- Identify the affected data.
- Determine the recovery point.
- Verify available backups.
- Understand the impact on new customer bookings.
- Coordinate application and database recovery.

Never assume that reverting application code automatically reverses database migrations.

---

## 18. Deployment Monitoring

Monitor the following after each release:

| Area | Monitoring target |
|---|---|
| Backend | API availability and error rate |
| Database | Connectivity and query performance |
| Frontend | Availability and browser errors |
| Mobile | Crash reports and release stability |
| Background jobs | Queue failures and processing delays |
| Notifications | Delivery and processing failures |
| Infrastructure | CPU, memory and storage |
| Security | Authentication anomalies and security alerts |

Production monitoring should include alerts for critical failures.

---

## 19. CI/CD Security

Follow these security practices:

- Use protected GitHub branches.
- Require pull request reviews.
- Use minimum workflow permissions.
- Store secrets in GitHub Secrets or an approved secret manager.
- Prefer OIDC-based cloud authentication where supported.
- Pin third-party actions to verified versions or commit SHAs.
- Scan dependencies and container images.
- Restrict production deployment permissions.
- Avoid exposing secrets in logs.
- Use immutable release artifacts.
- Keep production and staging credentials separate.

---

## 20. Recommended Implementation Phases

### Phase 1: Basic automation

- Configure CI for all repositories.
- Run backend tests.
- Run frontend tests.
- Run Flutter tests.
- Validate documentation.

### Phase 2: Build automation

- Build backend Docker images.
- Build frontend production assets.
- Validate Android builds.
- Store build artifacts.

### Phase 3: Staging deployment

- Configure staging environments.
- Configure deployment credentials.
- Automate staging deployment.
- Add smoke tests.
- Validate database migrations.

### Phase 4: Production deployment

- Configure protected production environment.
- Introduce release approvals.
- Deploy versioned artifacts.
- Add monitoring and alerts.
- Document rollback procedures.

### Phase 5: Mobile distribution

- Configure Android signing.
- Configure iOS signing.
- Automate release builds.
- Introduce store distribution workflows.
- Monitor application stability.

---

## 21. CI/CD Completion Checklist

### Continuous Integration

- [ ] Backend CI configured.
- [ ] Frontend CI configured.
- [ ] Mobile CI configured.
- [ ] Documentation CI configured.
- [ ] Automated tests execute successfully.
- [ ] Pull request checks are required.
- [ ] Dependency caching configured.

### Continuous Delivery

- [ ] Backend Docker image build configured.
- [ ] Frontend production build configured.
- [ ] Mobile release builds configured.
- [ ] Artifacts are versioned.
- [ ] Staging environment configured.
- [ ] Deployment credentials secured.

### Production

- [ ] Production approval configured.
- [ ] Database migration strategy documented.
- [ ] Backups configured.
- [ ] Health checks configured.
- [ ] Monitoring configured.
- [ ] Rollback procedure tested.
- [ ] Release documentation maintained.

---

## 22. Related Documentation

- [GitHub Actions](github-actions.md)
- [Docker Setup](docker-setup.md)
- [Docker Compose](docker-compose.md)
- [Environment Management](environment-management.md)
- [Infrastructure Architecture](infrastructure-architecture.md)
- [Backend Deployment](backend-deployment.md)
- [Frontend Deployment](frontend-deployment.md)
- [Database Operations](database-operations.md)
- [Secrets Management](secrets-management.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Backup and Recovery](backup-and-recovery.md)
- [Release Management](release-management.md)
- [Disaster Recovery](disaster-recovery.md)

---

## 23. Maintenance

Review and update the CI/CD pipeline whenever:

- Repository branching strategies change.
- Programming language versions change.
- New automated tests are introduced.
- Hosting infrastructure changes.
- Deployment procedures change.
- Database migration strategy changes.
- Security requirements change.
- New application components are introduced.