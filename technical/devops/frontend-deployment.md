# Frontend Deployment

## 1. Purpose

This document describes the deployment process for the Pellora frontend application.

The frontend is built using Angular and TypeScript. It provides the user interfaces for:

- Customers.
- Service providers.
- Staff members.
- Administrators.

The Angular application communicates with the Django REST API provided by `pellora-back`.

This document covers:

- Frontend deployment architecture.
- Build configuration.
- Environment-specific API URLs.
- Production builds.
- Static file hosting.
- Nginx configuration.
- CDN integration.
- Docker deployment.
- CI/CD automation.
- Security.
- Monitoring.
- Rollback procedures.

The final hosting provider has not yet been selected. Deployment examples are provider-neutral and should be adapted to the selected infrastructure.

---

## 2. Deployment Objectives

Frontend deployment must provide:

1. Reliable delivery of the Angular application.
2. Secure communication with the backend API.
3. Environment-specific configuration.
4. Optimized production builds.
5. Correct Angular client-side routing.
6. Efficient static asset delivery.
7. HTTPS support.
8. Browser compatibility.
9. Automated deployment.
10. Simple rollback and recovery.

The frontend must not contain business-critical authorization or booking rules that should be enforced by the backend.

---

## 3. Frontend Deployment Architecture

The Angular application is compiled into static assets and served through web hosting infrastructure.

```mermaid
flowchart TB
    USER["Customer / Provider / Admin"]

    subgraph PUBLIC["Public Infrastructure"]
        DNS["DNS"]
        CDN["CDN - Optional"]
        HOST["Frontend Hosting"]
    end

    subgraph APPLICATION["Application Infrastructure"]
        ANGULAR["Angular Production Build"]
        API["Django REST API"]
    end

    subgraph DATA["Backend Data Infrastructure"]
        DB[("PostgreSQL")]
    end

    USER --> DNS
    DNS --> CDN
    CDN --> HOST
    HOST --> ANGULAR
    ANGULAR --> API
    API --> DB
```

The Angular application and backend API may be hosted independently.

Recommended domain structure:

| Domain | Purpose |
|---|---|
| `example.com` | Main Pellora website |
| `www.example.com` | Public website |
| `api.example.com` | Backend API |
| `staging.example.com` | Staging frontend |
| `staging-api.example.com` | Staging API |

These are examples. Replace them with the actual registered domains.

---

## 4. Deployment Environments

The frontend should support separate environments.

| Environment | Purpose |
|---|---|
| Local | Developer machine |
| Development | Shared development |
| Testing | Automated and manual testing |
| Staging | Release validation |
| Production | Live application |

Each environment should use the correct backend API endpoint.

### 4.1 Local

Example:

```text
Frontend: http://localhost:4200
Backend:  http://localhost:8000/api/v1
```

### 4.2 Development

Example:

```text
Frontend: https://dev.example.com
Backend:  https://dev-api.example.com/api/v1
```

### 4.3 Staging

Example:

```text
Frontend: https://staging.example.com
Backend:  https://staging-api.example.com/api/v1
```

### 4.4 Production

Example:

```text
Frontend: https://example.com
Backend:  https://api.example.com/api/v1
```

All non-local deployment domains are placeholders.

---

## 5. Frontend Build Requirements

The production application must be built using the Angular CLI.

Required tools:

- Node.js version compatible with the Angular version.
- npm or the package manager selected by the project.
- Angular CLI.
- Project dependencies.

The actual versions must be defined in the repository and used consistently in local development and CI.

### 5.1 Install Dependencies

```bash
npm ci
```

Use `npm ci` in CI/CD when the project uses npm and commits `package-lock.json`.

### 5.2 Development Build

```bash
ng build
```

### 5.3 Production Build

```bash
ng build --configuration production
```

The generated build output is written to the configured Angular output directory.

The exact output path depends on `angular.json`.

### 5.4 Build Optimization

Production builds should use appropriate Angular optimizations:

- Minification.
- Tree shaking.
- Dead-code elimination.
- Production optimizations.
- Content hashing.
- Optimized asset generation.

Review build warnings and bundle sizes during CI.

---

## 6. Environment Configuration

The frontend must use the correct API base URL for each environment.

### 6.1 Angular Environment Files

A recommended structure:

```text
pellora-front/
└── src/
    └── environments/
        ├── environment.ts
        ├── environment.development.ts
        └── environment.production.ts
```

### 6.2 Development Configuration

Example:

```typescript
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8000/api/v1',
  appName: 'Pellora',
};
```

### 6.3 Production Configuration

Example:

```typescript
export const environment = {
  production: true,
  apiBaseUrl: 'https://api.example.com/api/v1',
  appName: 'Pellora',
};
```

### 6.4 Configuration Rules

- Keep API URLs centralized.
- Do not hardcode API URLs in individual components.
- Do not include backend secrets in frontend configuration.
- Use HTTPS for staging and production.
- Keep environment-specific configuration predictable.
- Verify the selected configuration before deployment.

Important: Angular environment values are included in the client-side bundle. They are publicly accessible and must never contain private credentials.

---

## 7. Static Hosting

Angular production builds consist of static files.

Typical files include:

```text
dist/
├── browser/
│   ├── index.html
│   ├── main-*.js
│   ├── styles-*.css
│   ├── polyfills-*.js
│   └── assets/
```

The exact structure depends on the Angular version and build configuration.

### 7.1 Hosting Options

Possible hosting approaches:

- Static website hosting.
- Object storage with CDN.
- Nginx web server.
- Containerized Nginx.
- Managed frontend hosting platforms.

The final selection should consider:

- Cost.
- Performance.
- Deployment simplicity.
- CDN support.
- HTTPS support.
- Rollback capability.
- Operational requirements.

### 7.2 Static File Requirements

The hosting platform should:

- Serve `index.html`.
- Serve JavaScript and CSS bundles.
- Serve static assets.
- Support browser refresh on Angular routes.
- Return appropriate HTTP status codes.
- Support HTTPS.
- Apply suitable caching policies.

---

## 8. Nginx Deployment

Nginx can serve the Angular production build.

### 8.1 Example Nginx Configuration

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com www.example.com;

    root /var/www/pellora/browser;
    index index.html;

    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privatekey.pem;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /assets/ {
        try_files $uri =404;

        expires 30d;
        add_header Cache-Control "public";
    }

    location = /index.html {
        add_header Cache-Control "no-cache";
    }
}
```

This is an illustrative configuration.

The `root` directory must match the actual Angular build output.

### 8.2 Angular Routing

Angular uses client-side routing.

When a user directly opens a route such as:

```text
https://example.com/services
https://example.com/providers
https://example.com/bookings
```

The web server must return the Angular application entry point when the route is handled by the frontend router.

The `try_files` configuration provides this fallback.

Without it, refreshing an Angular route may return a server-side 404 response.

### 8.3 Cache Configuration

Different files require different cache strategies.

| File | Recommended Strategy |
|---|---|
| `index.html` | Revalidate or avoid long-term caching |
| Hashed JavaScript | Long-term immutable caching |
| Hashed CSS | Long-term immutable caching |
| Fonts | Long-term caching when versioned |
| Static images | Cache according to update frequency |

Do not apply long-lived immutable caching to files whose contents can change without their URLs changing.

---

## 9. CDN Integration

A CDN can improve frontend performance.

### 9.1 CDN Benefits

- Faster static asset delivery.
- Reduced origin server traffic.
- Improved global content delivery.
- Better caching.
- More efficient handling of static requests.

### 9.2 Recommended CDN Assets

Suitable assets include:

- JavaScript bundles.
- CSS bundles.
- Fonts.
- Public images.
- Versioned static resources.

### 9.3 CDN Configuration Rules

- Keep private content out of public caches.
- Configure cache invalidation appropriately.
- Use content-hashed filenames.
- Avoid caching authenticated API responses publicly.
- Configure HTTPS.
- Review origin access permissions.

CDN usage is optional for the initial deployment.

---

## 10. Backend API Integration

The Angular application communicates with the Django API.

Example API base URL:

```typescript
environment.apiBaseUrl
```

Example request:

```typescript
this.http.get(
  `${environment.apiBaseUrl}/services/`
);
```

The actual endpoint and service implementation must follow the backend API contract.

### 10.1 CORS Configuration

If frontend and backend use different origins, the backend must allow the frontend origin.

Example:

```text
Frontend: https://example.com
Backend:  https://api.example.com
```

The backend should allow only the intended origins.

Do not use unrestricted CORS configuration in production without a justified requirement.

### 10.2 Authentication

The frontend must use the established backend authentication mechanism.

Deployment must ensure:

- API requests use HTTPS.
- Authentication tokens are handled according to the frontend security design.
- Expired sessions are handled correctly.
- Unauthorized users are redirected appropriately.
- Backend authorization remains authoritative.

Frontend route guards improve navigation behavior but do not replace backend permission checks.

### 10.3 API Compatibility

Frontend and backend releases should use compatible API contracts.

Before deployment:

- Verify API endpoints.
- Verify request and response formats.
- Verify authentication behavior.
- Verify error response handling.
- Test critical booking workflows.

---

## 11. Docker-Based Frontend Deployment

Docker can package the Angular application and a web server.

A multi-stage build can separate compilation from runtime hosting.

### 11.1 Example Dockerfile

```dockerfile
# Build stage
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build -- --configuration production

# Runtime stage
FROM nginx:alpine

COPY --from=build /app/dist/pellora-front/browser /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

This example assumes:

- npm is used.
- The project has a valid lockfile.
- The Angular output path is `dist/pellora-front/browser`.
- The production build is compatible with the selected Node version.

Adjust the output path and base image versions to match the actual project.

### 11.2 Docker Deployment Rules

- Use maintained base images.
- Pin image versions.
- Do not store secrets in image layers.
- Use a suitable runtime web server.
- Configure health checks.
- Scan images for vulnerabilities.
- Keep deployment configuration outside the image where practical.

### 11.3 Container Image Versioning

Examples:

```text
pellora-front:1.0.0
pellora-front:release-2026-12
pellora-front:<commit-sha>
```

Use identifiable release versions rather than relying only on `latest`.

---

## 12. CI/CD Pipeline

GitHub Actions can automate frontend validation and deployment.

### 12.1 Pipeline Stages

```mermaid
flowchart TD
    A["Code Push / Pull Request"] --> B["Install Dependencies"]
    B --> C["Lint"]
    C --> D["Unit Tests"]
    D --> E["Production Build"]
    E --> F{"All Checks Passed?"}
    F -->|No| G["Stop Pipeline"]
    F -->|Yes| H["Deploy to Staging"]
    H --> I["Smoke Tests"]
    I --> J{"Approved?"}
    J -->|No| G
    J -->|Yes| K["Deploy to Production"]
    K --> L["Verify Deployment"]
```

### 12.2 Example GitHub Actions Workflow

```yaml
name: Frontend CI

on:
  push:
    branches:
      - main
      - develop
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v5
        with:
          node-version: "22"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint --if-present

      - name: Run tests
        run: npm test -- --watch=false

      - name: Build production application
        run: npm run build -- --configuration production
```

This workflow is illustrative.

The test command, Node version, build script, and output path must match the actual Angular project.

Verify GitHub Actions versions and compatibility when implementing the workflow.

### 12.3 Deployment Requirements

Production deployment should use:

- Protected deployment environments.
- Restricted deployment permissions.
- Environment-specific configuration.
- Approved release artifacts.
- Deployment logs.
- Rollback procedures.

Prefer deploying the exact artifact that passed CI rather than rebuilding different source code during production deployment.

---

## 13. Frontend Security

The frontend is publicly accessible, so security must be designed accordingly.

### 13.1 HTTPS

Production and staging must use HTTPS.

All API communication must use secure endpoints.

### 13.2 Security Headers

Consider configuring:

- Content-Security-Policy.
- Strict-Transport-Security.
- X-Content-Type-Options.
- Referrer-Policy.
- Permissions-Policy.

Headers must be tested against actual application requirements.

A restrictive Content Security Policy should be introduced carefully to avoid breaking legitimate application functionality.

### 13.3 Sensitive Information

Never include:

- Database credentials.
- Django secret keys.
- JWT signing secrets.
- Private API keys.
- Payment provider secret keys.
- Storage credentials.

Frontend environment files do not provide secret storage.

### 13.4 Dependency Security

- Keep Angular and npm dependencies updated.
- Review dependency vulnerabilities.
- Remove unused packages.
- Avoid untrusted third-party scripts.
- Review package changes before merging.
- Use a committed dependency lockfile.

### 13.5 Authentication Security

Follow the authentication strategy documented in the frontend authentication specification.

Consider:

- Secure token handling.
- Protection against cross-site scripting.
- Session expiration.
- Logout behavior.
- Refresh token handling.
- Appropriate cookie attributes when cookie-based authentication is used.

Do not expose authorization decisions solely through frontend logic.

---

## 14. Performance Optimization

Frontend performance affects user experience.

### 14.1 Build Optimization

Use Angular production optimizations.

Review:

- Initial bundle size.
- Lazy-loaded feature modules or routes.
- Unused dependencies.
- Large assets.
- Font loading.
- Image optimization.

### 14.2 Lazy Loading

Load major features when required.

Potential lazy-loaded features:

- Customer bookings.
- Provider dashboard.
- Service management.
- Profile management.
- Administration.

### 14.3 Asset Optimization

- Compress images.
- Use suitable image formats.
- Avoid unnecessarily large images.
- Load noncritical assets when needed.
- Use caching for versioned resources.

### 14.4 API Performance

The frontend should:

- Avoid duplicate API requests.
- Use pagination for large lists.
- Avoid unnecessary polling.
- Handle loading states.
- Use caching carefully.
- Avoid repeated expensive requests.

Booking availability must always be validated by the backend before a booking is accepted.

---

## 15. Monitoring and Error Tracking

Frontend deployment should include appropriate monitoring.

### 15.1 Monitor

- Application availability.
- Page loading failures.
- JavaScript runtime errors.
- Failed API requests.
- Asset loading failures.
- Browser compatibility issues.
- Core Web Vitals.

### 15.2 Error Reporting

Client-side errors may be reported to a monitoring service when one is selected.

Error reports must avoid exposing:

- Authentication tokens.
- Passwords.
- Private customer information.
- Sensitive request payloads.

### 15.3 Availability Checks

Periodically verify:

- Main website availability.
- Login page availability.
- Public service pages.
- API connectivity.
- Static asset delivery.

---

## 16. Deployment Verification

After deployment, validate the application.

### 16.1 Basic Checks

- [ ] Main website loads.
- [ ] HTTPS works.
- [ ] Angular routes load directly.
- [ ] Browser refresh works.
- [ ] Static assets load.
- [ ] API requests reach the correct backend.
- [ ] No development API URL is present.
- [ ] No critical browser console errors occur.

### 16.2 Authentication Checks

- [ ] Login works.
- [ ] Logout works.
- [ ] Session expiration is handled.
- [ ] Protected routes behave correctly.
- [ ] Backend authorization is enforced.

### 16.3 Booking Checks

- [ ] Services can be listed.
- [ ] Providers can be discovered.
- [ ] Availability can be viewed.
- [ ] Booking requests can be submitted.
- [ ] Booking status is displayed correctly.
- [ ] Backend validation errors are handled.

### 16.4 Responsive Checks

Test the application on:

- Desktop browsers.
- Tablet layouts.
- Mobile browsers.
- Supported browser versions.

---

## 17. Rollback Strategy

A frontend rollback restores a previously working frontend release.

### 17.1 Rollback Process

1. Identify the faulty release.
2. Stop further deployment activity.
3. Select the previous known-good artifact.
4. Restore the previous static files or container image.
5. Purge relevant CDN caches if necessary.
6. Verify the website.
7. Verify API communication.
8. Monitor browser and application errors.
9. Record the incident.

### 17.2 API Compatibility

Frontend rollback must account for backend API compatibility.

A previous frontend release may fail if the backend has introduced incompatible changes.

Therefore:

- Prefer backward-compatible API changes.
- Avoid removing API fields without a migration strategy.
- Coordinate frontend and backend releases.
- Test release combinations in staging.

---

## 18. Common Deployment Problems

| Problem | Possible Cause | Resolution |
|---|---|---|
| Angular route returns 404 | Missing SPA fallback | Configure server fallback to `index.html` |
| API requests fail | Incorrect API URL | Verify environment configuration |
| CORS error | Backend does not allow frontend origin | Update backend CORS configuration |
| Blank page | Build or runtime error | Inspect browser console |
| Old application version appears | Browser or CDN cache | Review cache policy and invalidation |
| Assets return 404 | Incorrect output directory | Verify build output and hosting root |
| HTTPS errors | Certificate or domain configuration | Verify TLS configuration |
| Login fails | Authentication configuration mismatch | Check frontend and backend authentication contracts |
| Production contains development URL | Incorrect build configuration | Rebuild with production configuration |

---

## 19. Production Deployment Checklist

### Build

- [ ] Dependencies installed using the lockfile.
- [ ] Linting passes.
- [ ] Unit tests pass.
- [ ] Production build succeeds.
- [ ] Bundle size reviewed.
- [ ] Environment configuration verified.

### Hosting

- [ ] Frontend hosting is configured.
- [ ] DNS is configured.
- [ ] HTTPS is enabled.
- [ ] Angular SPA fallback is configured.
- [ ] Static asset caching is configured.
- [ ] CDN configured where required.

### Security

- [ ] No secrets are present in the frontend bundle.
- [ ] Security headers are reviewed.
- [ ] API uses HTTPS.
- [ ] Dependencies are reviewed.
- [ ] Authentication behavior is tested.

### Release

- [ ] Staging deployment is validated.
- [ ] Release artifact is identified.
- [ ] Production deployment is approved.
- [ ] Smoke tests pass.
- [ ] Rollback artifact is available.
- [ ] Monitoring is enabled.

---

## 20. Related Documentation

- [Infrastructure Architecture](infrastructure-architecture.md)
- [Environment Management](environment-management.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Backend Deployment](backend-deployment.md)
- [Database Operations](database-operations.md)
- [Secrets Management](secrets-management.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Release Management](release-management.md)
- [Frontend Build and Deployment](../frontend/build-and-deployment.md)
- [Frontend Environment Configuration](../frontend/environment-configuration.md)
- [Frontend Authentication](../frontend/authentication.md)
- [Frontend Security and Accessibility](../frontend/accessibility.md)