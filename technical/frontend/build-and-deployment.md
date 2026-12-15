# Frontend Build and Deployment

## 1. Purpose

This document defines the build, deployment, and release process for the Pellora Angular web application.

It covers:

- Development builds.
- Staging builds.
- Production builds.
- Static asset generation.
- Web hosting.
- Deployment automation.
- Environment configuration.
- Release verification.
- Rollback procedures.

The frontend is maintained in the `pellora-front` repository.

---

## 2. Technology Stack

| Component | Technology |
|---|---|
| Framework | Angular |
| Language | TypeScript |
| Runtime | Node.js |
| Package Manager | npm |
| Build Tool | Angular CLI |
| Styling | SCSS |
| API | Django REST Framework |
| Testing | Angular testing tools |
| E2E Testing | Playwright |
| CI/CD | GitHub Actions |
| Hosting | Nginx or cloud static hosting |

---

## 3. Deployment Architecture

Pellora uses a separately deployed frontend and backend.

```mermaid
flowchart TD
    U["Customer / Provider / Admin"] --> CDN["CDN / Reverse Proxy"]
    CDN --> WEB["Angular Application"]
    WEB --> API["Django REST API"]
    API --> DB["PostgreSQL"]

    API --> EXT["External Services"]
```

Responsibilities:

| Component | Responsibility |
|---|---|
| Angular | User interface and client-side interactions |
| CDN | Static asset delivery |
| Nginx | Static file hosting and routing |
| Django REST API | Business logic and API |
| PostgreSQL | Application data |

The frontend must never connect directly to PostgreSQL.

---

## 4. Deployment Environments

Pellora should maintain three deployment environments.

| Environment | Purpose |
|---|---|
| Development | Local development |
| Staging | Testing before production |
| Production | Live application |

Recommended deployment domains:

| Environment | Frontend |
|---|---|
| Development | `http://localhost:4200` |
| Staging | `https://staging.pellora.example` |
| Production | `https://pellora.example` |

Replace example domains with actual domains before deployment.

---

## 5. Build Process

The Angular application must be built using Angular CLI.

General build workflow:

1. Install dependencies.
2. Validate TypeScript.
3. Run unit tests.
4. Run lint checks.
5. Build the application.
6. Verify generated files.
7. Deploy build artifacts.

Install dependencies:

```bash
npm ci
```

Run tests:

```bash
npm test
```

Build for development:

```bash
ng build --configuration development
```

Build for staging:

```bash
ng build --configuration staging
```

Build for production:

```bash
ng build --configuration production
```

The exact output directory depends on the Angular project configuration.

---

## 6. Production Build Requirements

Production builds should include:

- JavaScript optimization.
- CSS optimization.
- Tree shaking.
- Dead code elimination.
- Asset hashing.
- Lazy loading.
- Production API configuration.
- No development-only debugging features.

Example:

```bash
ng build --configuration production
```

Production builds should be generated through CI/CD rather than manually modified after compilation.

---

## 7. Build Output Structure

Example:

```text
dist/
└── pellora-front/
    └── browser/
        ├── index.html
        ├── main-*.js
        ├── styles-*.css
        ├── polyfills-*.js
        ├── assets/
        └── chunk-*.js
```

The exact structure depends on the Angular CLI version and selected application builder.

The deployment process must publish the generated browser application files.

Do not assume the output path without checking `angular.json`.

---

## 8. Hosting Options

Possible hosting solutions:

| Hosting | Use Case |
|---|---|
| Nginx | Self-managed VPS deployment |
| AWS S3 + CloudFront | Static hosting with CDN |
| Azure Static Web Apps | Managed static hosting |
| Cloudflare Pages | Static frontend hosting |
| Other CDN-backed hosting | Production asset delivery |

For the initial Pellora deployment, Nginx on a VPS or managed static hosting can be used.

The final choice should consider cost, operational complexity, scalability, and team requirements.

---

## 9. Nginx Configuration

Example Nginx configuration for an Angular SPA:

```nginx
server {
    listen 80;
    server_name pellora.example;

    root /var/www/pellora-front/browser;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /assets/ {
        try_files $uri =404;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location = /index.html {
        add_header Cache-Control "no-cache";
    }
}
```

Important:

- Configure HTTPS in production.
- Use the actual Angular output directory.
- Preserve SPA fallback routing.
- Configure caching carefully.
- Do not cache `index.html` for long periods.
- Apply suitable security headers.

For hashed static assets, long-lived caching is appropriate because filenames change when content changes.

---

## 10. HTTPS Configuration

Production must use HTTPS.

Requirements:

- Obtain a valid TLS certificate.
- Redirect HTTP traffic to HTTPS.
- Enable secure cookies where applicable.
- Use HTTPS API endpoints.
- Configure HSTS after verifying the HTTPS setup.
- Avoid mixed-content requests.

The frontend and backend must use secure communication.

---

## 11. API Integration During Deployment

The Angular application communicates with the deployed Django REST API.

Example:

```typescript
export const environment = {
  production: true,
  apiBaseUrl: 'https://api.pellora.example/api/v1',
};
```

Before deployment, verify:

- API URL is correct.
- Backend is accessible.
- CORS allows the frontend origin.
- Authentication works.
- API version is supported.
- File uploads work.
- Booking creation works.

See:

`technical/frontend/api-integration.md`

---

## 12. SPA Routing Configuration

Angular uses client-side routing.

The web server must return `index.html` for valid frontend routes that do not match physical files.

Example routes:

```text
/customer/dashboard
/customer/bookings
/provider/dashboard
/provider/services
/admin/dashboard
```

Without SPA fallback configuration, refreshing a nested route may return a server-side 404.

Static asset requests should still return proper 404 responses when files do not exist.

---

## 13. GitHub Actions CI/CD

Pellora should automate frontend testing and deployment using GitHub Actions.

Suggested workflow:

```text
pellora-front/
└── .github/
    └── workflows/
        ├── frontend-ci.yml
        ├── deploy-staging.yml
        └── deploy-production.yml
```

Example CI workflow:

```yaml
name: Frontend CI

on:
  push:
    branches:
      - develop
      - main
  pull_request:

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test -- --watch=false

      - name: Build production
        run: npm run build -- --configuration production
```

Adjust the Node.js version and test command to match the Angular version and project scripts.

---

## 14. Deployment Workflow

Recommended workflow:

```mermaid
flowchart TD
    A["Developer Push"] --> B["GitHub Actions"]
    B --> C["Install Dependencies"]
    C --> D["Lint and Type Check"]
    D --> E["Unit Tests"]
    E --> F["Production Build"]
    F --> G["Deploy to Staging"]
    G --> H["Smoke Tests"]
    H --> I["Production Approval"]
    I --> J["Deploy to Production"]
    J --> K["Post-deployment Verification"]
```

Production deployment should require appropriate authorization.

---

## 15. Deployment Checklist

### Before Deployment

- [ ] Code reviewed.
- [ ] Tests passing.
- [ ] Lint checks passing.
- [ ] Production build successful.
- [ ] API URL verified.
- [ ] Environment configuration verified.
- [ ] No secrets exposed.
- [ ] Dependency vulnerabilities reviewed.

### During Deployment

- [ ] Build artifact uploaded.
- [ ] Existing deployment preserved for rollback.
- [ ] Static files deployed.
- [ ] CDN cache handled appropriately.
- [ ] HTTPS verified.
- [ ] Application health checked.

### After Deployment

- [ ] Homepage loads.
- [ ] Login works.
- [ ] Registration works.
- [ ] Customer booking flow works.
- [ ] Provider dashboard works.
- [ ] Admin dashboard works.
- [ ] API communication works.
- [ ] Browser console checked.
- [ ] Mobile responsive behavior checked.

---

## 16. Rollback Strategy

If a production deployment introduces a critical problem:

1. Identify the problematic release.
2. Stop further deployment.
3. Restore the previous frontend build artifact.
4. Clear or invalidate relevant CDN caches.
5. Verify application functionality.
6. Investigate the issue.
7. Prepare a corrected release.

Frontend rollback should not require a database rollback because the Angular application does not own the database.

However, frontend and backend releases must remain API-compatible.

---

## 17. Versioning and Release Management

Use Git tags to identify production releases.

Example:

```bash
git tag -a v1.0.0 -m "Pellora frontend release 1.0.0"
git push origin v1.0.0
```

Suggested versioning:

- Major: Breaking changes.
- Minor: New features.
- Patch: Bug fixes.

Maintain release notes for significant changes.

---

## 18. Monitoring and Performance

Monitor:

- Application availability.
- JavaScript runtime errors.
- Failed API requests.
- Page loading performance.
- Core Web Vitals.
- CDN availability.
- Authentication failures.

Do not log passwords, access tokens, or sensitive customer information.

Use an appropriate frontend error monitoring service when production usage justifies it.

---

## 19. Deployment Security

Security requirements:

- Use HTTPS.
- Keep deployment credentials in secret storage.
- Restrict production deployment permissions.
- Avoid exposing source maps publicly unless intentionally configured.
- Configure Content Security Policy where practical.
- Apply suitable security headers.
- Keep dependencies updated.
- Review third-party scripts.
- Do not expose backend secrets in frontend bundles.

---

## 20. Future Deployment Improvements

Possible improvements:

- Automated preview deployments for pull requests.
- CDN-based global asset delivery.
- Blue-green deployment.
- Automated accessibility checks.
- Automated visual regression tests.
- Release approval workflows.
- Frontend error monitoring.
- Progressive Web App support.

These improvements can be introduced as Pellora grows.

---

## 21. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-setup.md`
- `technical/frontend/environment-configuration.md`
- `technical/frontend/performance-and-optimization.md`
- `technical/frontend/testing-strategy.md`
- `technical/backend/deployment.md`
- `technical/backend/environment-variables.md`
- `technical/architecture/infrastructure-architecture.md`