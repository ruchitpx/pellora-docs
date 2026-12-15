# Pellora: GitHub Actions

## 1. Purpose

This document describes how GitHub Actions is used to automate development workflows, code quality checks, testing and deployment preparation for Pellora.

GitHub Actions is a CI/CD automation platform integrated with GitHub repositories.

Pellora uses GitHub Actions to:

- Run automated tests.
- Validate code quality.
- Check formatting and linting.
- Build application artifacts.
- Validate database migrations.
- Execute security checks.
- Automate deployment workflows.
- Prevent broken code from being merged into the main branch.

Each repository can maintain its own GitHub Actions workflows.

---

## 2. Repository Strategy

Pellora maintains four independent repositories.

| Repository | Technology | CI/CD responsibilities |
|---|---|---|
| `pellora-back` | Django, Python | Backend tests, linting, migrations, image builds |
| `pellora-front` | Angular, TypeScript | Frontend tests, linting, builds, E2E tests |
| `pellora-app` | Flutter, Dart | Flutter analysis, tests, Android/iOS builds |
| `pellora-docs` | Markdown | Markdown validation, broken-link checks |

Each repository should have its own `.github/workflows/` directory.

Example:

```text
pellora-back/
└── .github/
    └── workflows/
        ├── ci.yml
        ├── security.yml
        └── deploy.yml

pellora-front/
└── .github/
    └── workflows/
        ├── ci.yml
        ├── e2e.yml
        └── deploy.yml

pellora-app/
└── .github/
    └── workflows/
        ├── ci.yml
        └── release.yml

pellora-docs/
└── .github/
    └── workflows/
        └── documentation.yml
```

---

## 3. GitHub Actions Fundamentals

A GitHub Actions workflow is defined in a YAML file.

Important concepts:

| Concept | Description |
|---|---|
| Workflow | Automated process defined in YAML |
| Event | Action that triggers a workflow |
| Job | Group of steps executed together |
| Step | Individual command or action |
| Runner | Machine executing the workflow |
| Action | Reusable automation component |
| Artifact | File produced by a workflow |
| Secret | Protected value used by a workflow |
| Environment | Deployment environment with optional protection rules |

### Workflow execution

```mermaid
flowchart TD
    A["Developer pushes code"]
    B["GitHub event triggers workflow"]
    C["Runner starts"]
    D["Checkout repository"]
    E["Install dependencies"]
    F["Run quality checks"]
    G["Run automated tests"]
    H["Build application"]
    I["Workflow result"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

---

## 4. Workflow Triggers

Pellora workflows can be triggered by:

| Event | Purpose |
|---|---|
| `push` | Run checks after code is pushed |
| `pull_request` | Validate proposed changes |
| `workflow_dispatch` | Start a workflow manually |
| `schedule` | Run periodic maintenance tasks |
| `release` | Execute release-related automation |

Example:

```yaml
name: Backend CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

  workflow_dispatch:
```

Branch names must match the actual Git branching strategy used by the repository.

---

## 5. Backend CI Workflow

The backend workflow validates Django application code.

It should perform:

1. Repository checkout.
2. Python setup.
3. Dependency installation.
4. Ruff linting.
5. Django system checks.
6. Database migration checks.
7. Automated tests.

### Example backend workflow

Create:

`.github/workflows/ci.yml`

```yaml
name: Backend CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

  workflow_dispatch:

jobs:
  test:
    name: Backend Tests

    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16

        env:
          POSTGRES_DB: pellora_test
          POSTGRES_USER: pellora_user
          POSTGRES_PASSWORD: test_password

        ports:
          - 5432:5432

        options: >-
          --health-cmd "pg_isready -U pellora_user -d pellora_test"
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
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-django ruff

      - name: Run Ruff
        run: |
          ruff check .

      - name: Run Django checks
        env:
          DJANGO_SECRET_KEY: test-secret-key
          DJANGO_DEBUG: "False"
          DB_NAME: pellora_test
          DB_USER: pellora_user
          DB_PASSWORD: test_password
          DB_HOST: localhost
          DB_PORT: 5432
        run: |
          python manage.py check

      - name: Check migrations
        env:
          DJANGO_SECRET_KEY: test-secret-key
          DJANGO_DEBUG: "False"
          DB_NAME: pellora_test
          DB_USER: pellora_user
          DB_PASSWORD: test_password
          DB_HOST: localhost
          DB_PORT: 5432
        run: |
          python manage.py makemigrations --check --dry-run

      - name: Run tests
        env:
          DJANGO_SECRET_KEY: test-secret-key
          DJANGO_DEBUG: "False"
          DB_NAME: pellora_test
          DB_USER: pellora_user
          DB_PASSWORD: test_password
          DB_HOST: localhost
          DB_PORT: 5432
        run: |
          pytest
```

This example assumes that the backend reads the specified environment variables and that its test configuration is compatible with PostgreSQL.

If Pellora uses a different Python version, dependency-management approach or database configuration, update the workflow accordingly.

---

## 6. Frontend CI Workflow

The frontend workflow validates the Angular application.

It should perform:

1. Repository checkout.
2. Node.js setup.
3. Dependency installation.
4. Linting.
5. Unit testing.
6. Production build.

### Example frontend workflow

Create:

`.github/workflows/ci.yml`

```yaml
name: Frontend CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

  workflow_dispatch:

jobs:
  build:
    name: Angular Build and Tests

    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v5
        with:
          node-version: "22"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint --if-present

      - name: Run unit tests
        run: npm run test -- --watch=false

      - name: Build application
        run: npm run build -- --configuration production
```

The exact test command depends on the Angular test runner configured in the repository.

If the test runner requires a browser, configure the required browser and headless execution environment.

---

## 7. Mobile CI Workflow

The mobile workflow validates the Flutter application.

It should perform:

1. Repository checkout.
2. Flutter setup.
3. Dependency installation.
4. Dart formatting validation.
5. Static analysis.
6. Unit and widget tests.
7. Android build validation.

### Example mobile workflow

Create:

`.github/workflows/ci.yml`

```yaml
name: Mobile CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

  workflow_dispatch:

jobs:
  test:
    name: Flutter Tests

    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true

      - name: Install dependencies
        run: flutter pub get

      - name: Check formatting
        run: dart format --output=none --set-exit-if-changed .

      - name: Run static analysis
        run: flutter analyze

      - name: Run tests
        run: flutter test

      - name: Build Android APK
        run: flutter build apk --debug
```

Pin the Flutter version used by the project instead of relying indefinitely on whichever version is latest on the stable channel.

The Android build validates Android compilation. It does not replace signed release builds or physical-device testing.

iOS builds require a macOS runner with compatible Xcode tooling.

---

## 8. Documentation CI Workflow

The documentation repository should validate Markdown files.

Suggested checks:

- Markdown formatting.
- Broken internal links.
- Invalid Markdown syntax.
- Required documentation files.
- Documentation structure.

Example workflow:

```yaml
name: Documentation CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

  workflow_dispatch:

jobs:
  validate:
    name: Validate Documentation

    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v5
        with:
          node-version: "22"

      - name: Validate Markdown links
        run: |
          npx --yes markdown-link-check \
            $(find . -name '*.md' -not -path './.git/*')
```

For larger documentation repositories, use a dedicated configuration file to exclude intentionally unavailable external links and control validation behavior.

---

## 9. Pull Request Validation

Every pull request should run the relevant repository CI workflow.

Recommended requirements:

- CI workflow must pass.
- Required tests must pass.
- Code review must be completed.
- Merge conflicts must be resolved.
- No unintended secrets should be included.
- Database migrations must be reviewed.
- API contract changes must be documented.

Recommended GitHub branch protection:

| Setting | Recommendation |
|---|---|
| Require pull request | Enabled |
| Require status checks | Enabled |
| Require review | Enabled |
| Require conversation resolution | Enabled |
| Restrict force pushes | Enabled |
| Restrict branch deletion | Enabled |

The exact settings depend on team size and repository permissions.

---

## 10. GitHub Secrets

Secrets store sensitive values used by workflows.

Examples include:

- Container registry credentials.
- Deployment credentials.
- Cloud access credentials.
- SSH private keys.
- Production environment credentials.
- Third-party deployment tokens.

Never store secrets directly in workflow YAML files.

Example:

```yaml
- name: Deploy application
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
  run: |
    ./scripts/deploy.sh
```

Secrets should be configured through GitHub repository or environment settings.

Use the minimum permissions necessary.

For cloud deployments, prefer short-lived credentials through OpenID Connect (OIDC) when supported by the deployment platform.

---

## 11. GitHub Environments

GitHub Environments can separate deployment configurations.

Recommended environments:

| Environment | Purpose |
|---|---|
| `development` | Development deployment |
| `staging` | Pre-production validation |
| `production` | Live application |

Production environment protection can include:

- Required reviewers.
- Deployment branch restrictions.
- Environment-specific secrets.
- Manual approval.

Example:

```yaml
jobs:
  deploy:
    name: Deploy to Staging

    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run deployment
        run: |
          echo "Configure the actual staging deployment command"
```

This is a workflow structure example. The deployment command must be implemented for the selected hosting environment.

---

## 12. Build Artifacts

GitHub Actions can store generated artifacts.

Examples:

| Repository | Artifact |
|---|---|
| Backend | Deployment package or container image |
| Frontend | Angular production build |
| Mobile | Android APK or AAB |
| Documentation | Generated documentation site |

Example:

```yaml
- name: Upload build artifact
  uses: actions/upload-artifact@v4
  with:
    name: pellora-build
    path: dist/
    retention-days: 7
```

The artifact path must match the actual build output directory.

Artifacts should be retained only as long as required.

---

## 13. Docker Image Builds

The backend and frontend can build Docker images through GitHub Actions.

Example:

```yaml
name: Docker Build

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build backend image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: pellora-back:latest
```

For a production workflow:

- Use immutable image tags.
- Tag images with commit SHA or release version.
- Scan images for vulnerabilities.
- Push images only to an approved registry.
- Avoid using `latest` as the only deployment identifier.

---

## 14. Workflow Permissions

Workflows should use minimum required permissions.

Example:

```yaml
permissions:
  contents: read
```

Grant additional permissions only when necessary.

For example, publishing a release or uploading an artifact to a package registry may require additional permissions.

Avoid unrestricted write permissions across all workflow jobs.

Where possible, set permissions at the individual job level.

---

## 15. Dependency Caching

Caching reduces repeated dependency installation time.

Common caches:

| Repository | Cache |
|---|---|
| Backend | pip |
| Frontend | npm |
| Mobile | Flutter and Pub dependencies |

Example Python cache:

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: "pip"
```

Example npm cache:

```yaml
- uses: actions/setup-node@v5
  with:
    node-version: "22"
    cache: "npm"
```

Example Flutter cache:

```yaml
- uses: subosito/flutter-action@v2
  with:
    channel: stable
    cache: true
```

Cache dependencies, not sensitive application configuration.

---

## 16. Security Workflows

Security checks should be included in the CI/CD process.

Recommended checks:

### Backend

- Python dependency vulnerability checks.
- Static code analysis.
- Secret scanning.
- Docker image scanning.

### Frontend

- npm dependency vulnerability checks.
- Static analysis.
- Secret scanning.
- Production dependency review.

### Mobile

- Dart dependency review.
- Static analysis.
- Secret scanning.
- Android dependency review.

### Repository

- Dependabot alerts.
- Dependabot security updates.
- GitHub secret scanning where available.
- Code scanning where configured.

Security workflows should not expose secrets in logs or upload sensitive artifacts.

---

## 17. Workflow Optimization

To keep CI/CD efficient:

- Cache dependencies.
- Avoid duplicate test execution.
- Separate independent jobs.
- Run targeted tests where practical.
- Cancel obsolete pull request runs.
- Use concurrency controls.
- Avoid unnecessary full builds.
- Use supported runner versions.
- Keep workflow files maintainable.

Example concurrency configuration:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Use concurrency settings carefully for deployment workflows so that an active production deployment is not interrupted unexpectedly.

---

## 18. Workflow Monitoring

Developers should monitor:

- Workflow success and failure.
- Test execution duration.
- Build duration.
- Deployment status.
- Security alerts.
- Artifact availability.
- Failed dependency installation.

When a workflow fails:

1. Open the failed GitHub Actions run.
2. Identify the failing job.
3. Inspect the failed step logs.
4. Reproduce the failure locally where possible.
5. Fix the underlying issue.
6. Push the correction.
7. Confirm the workflow passes.

Do not bypass required CI checks simply to merge code.

---

## 19. Recommended CI/CD Strategy

Pellora should implement CI/CD incrementally.

### Phase 1: Basic CI

- Backend linting and tests.
- Frontend linting and tests.
- Flutter analysis and tests.
- Documentation validation.

### Phase 2: Build automation

- Backend Docker image builds.
- Frontend production builds.
- Android debug build validation.
- Build artifact storage.

### Phase 3: Staging deployment

- Automatic deployment after approved changes.
- Staging environment configuration.
- Database migration validation.
- Smoke tests.

### Phase 4: Production deployment

- Versioned releases.
- Production approval.
- Secure deployment credentials.
- Post-deployment verification.
- Rollback procedure.

---

## 20. Maintenance

Update this document whenever:

- Workflow files are added or removed.
- Programming language versions change.
- Dependency installation changes.
- Test commands change.
- GitHub Actions versions change.
- Deployment infrastructure changes.
- Repository permissions change.
- Security requirements change.

Review third-party GitHub Actions before adopting them, pin versions appropriately, and consider pinning actions to verified commit SHAs for stronger supply-chain security.

---

## 21. Related Documentation

- [Development Environment](development-environment.md)
- [Docker Setup](docker-setup.md)
- [Docker Compose](docker-compose.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Environment Management](environment-management.md)
- [Secrets Management](secrets-management.md)
- [Backend Testing Strategy](../backend/testing-strategy.md)
- [Frontend Testing Strategy](../frontend/testing-strategy.md)
- [Mobile Testing Strategy](../mobile/testing-strategy.md)
- [Release Management](release-management.md)