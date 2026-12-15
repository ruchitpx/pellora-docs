# Angular Project Setup

## 1. Purpose

This document explains how to set up the Pellora frontend development environment and initialize the Angular application.

The frontend repository is:

```text
pellora-front
```

Technology stack:

- Angular
- TypeScript
- HTML5
- SCSS
- Angular CLI
- Angular Router
- Angular HttpClient
- RxJS
- Angular Signals
- Angular Material

---

## 2. Prerequisites

Install the following tools before starting development.

| Tool | Purpose |
|---|---|
| Node.js (LTS) | JavaScript runtime |
| npm | Package management |
| Angular CLI | Angular development tooling |
| Git | Version control |
| VS Code | Code editor |
| PostgreSQL | Backend database |
| Python | Backend development |
| Django | Backend framework |

Verify installations:

```bash
node --version
npm --version
git --version
```

Install Angular CLI:

```bash
npm install -g @angular/cli
```

Verify:

```bash
ng version
```

Use a Node.js version supported by the selected Angular release.

---

## 3. Clone the Repository

Clone the frontend repository:

```bash
git clone <PELLORA_FRONT_REPOSITORY_URL>
```

Navigate into the project:

```bash
cd pellora-front
```

If the repository is empty, initialize the Angular application in the repository root.

---

## 4. Create Angular Application

Create the Angular application:

```bash
ng new pellora-front --routing --style=scss --standalone
```

Recommended options:

| Option | Value |
|---|---|
| Routing | Yes |
| Stylesheet | SCSS |
| Standalone components | Yes |
| Server-side rendering | No initially |
| Package manager | npm |

If the repository itself is already named `pellora-front`, create the application in the current directory using the appropriate Angular CLI option rather than creating an unnecessary nested project.

Keep the application structure simple initially.

---

## 5. Recommended Dependencies

Angular provides most required functionality.

Install Angular Material:

```bash
ng add @angular/material
```

Choose a theme and configure typography and animations according to the design requirements.

Useful built-in Angular features:

- Angular Router.
- Angular HttpClient.
- Angular Reactive Forms.
- Angular Signals.
- Angular testing utilities.

Avoid adding unnecessary third-party libraries during initial setup.

Additional libraries should be introduced when a concrete requirement exists.

---

## 6. Recommended Project Structure

```text
pellora-front/
│
├── public/
│
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── auth/
│   │   │   ├── guards/
│   │   │   ├── interceptors/
│   │   │   ├── services/
│   │   │   └── layouts/
│   │   │
│   │   ├── shared/
│   │   │   ├── components/
│   │   │   ├── directives/
│   │   │   ├── pipes/
│   │   │   └── models/
│   │   │
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── customer/
│   │   │   ├── provider/
│   │   │   ├── admin/
│   │   │   ├── businesses/
│   │   │   ├── services/
│   │   │   ├── bookings/
│   │   │   ├── availability/
│   │   │   └── profile/
│   │   │
│   │   ├── app.config.ts
│   │   ├── app.routes.ts
│   │   └── app.ts
│   │
│   ├── environments/
│   ├── styles/
│   ├── index.html
│   └── main.ts
│
├── angular.json
├── package.json
├── tsconfig.json
├── .editorconfig
├── .gitignore
└── README.md
```

The exact generated filenames may differ depending on the Angular version and CLI configuration.

---

## 7. Generate Feature Structure

Create feature directories:

```text
src/app/features/
├── auth/
├── customer/
├── provider/
├── admin/
├── businesses/
├── services/
├── bookings/
├── availability/
└── profile/
```

Create shared directories:

```text
src/app/shared/
├── components/
├── directives/
├── pipes/
└── models/
```

Create core directories:

```text
src/app/core/
├── auth/
├── guards/
├── interceptors/
├── services/
└── layouts/
```

These directories separate application-wide functionality from business features.

---

## 8. Configure Application Routing

Define the application's main routes in:

```text
src/app/app.routes.ts
```

Example:

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./features/customer/pages/home/home.component')
        .then(m => m.HomeComponent)
  },
  {
    path: 'auth',
    loadChildren: () =>
      import('./features/auth/auth.routes')
        .then(m => m.AUTH_ROUTES)
  },
  {
    path: 'provider',
    loadChildren: () =>
      import('./features/provider/provider.routes')
        .then(m => m.PROVIDER_ROUTES)
  },
  {
    path: 'admin',
    loadChildren: () =>
      import('./features/admin/admin.routes')
        .then(m => m.ADMIN_ROUTES)
  },
  {
    path: '**',
    redirectTo: ''
  }
];
```

Create feature-specific route files as the application develops.

Use lazy loading to avoid loading every feature at application startup.

---

## 9. Configure API Communication

Configure Angular HttpClient in:

```text
src/app/app.config.ts
```

Example:

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';

import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient()
  ]
};
```

Create an API service directory:

```text
src/app/core/services/
```

Recommended initial services:

```text
core/services/
├── api.service.ts
├── auth.service.ts
├── user.service.ts
└── notification.service.ts
```

Feature-specific API services should remain inside their respective feature directories.

---

## 10. Environment Configuration

Configure separate development and production API endpoints.

Example development configuration:

```typescript
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8000/api/v1'
};
```

Example production configuration:

```typescript
export const environment = {
  production: true,
  apiBaseUrl: 'https://api.example.com/api/v1'
};
```

Replace the example production domain when the deployment domain is finalized.

Frontend environment values are visible to browser users. Never store secret credentials in them.

---

## 11. Configure Global Styles

Create:

```text
src/styles/
├── _variables.scss
├── _mixins.scss
├── _typography.scss
├── _utilities.scss
└── styles.scss
```

Use global styles for:

- Brand colors.
- Typography.
- Spacing.
- Layout utilities.
- Responsive breakpoints.
- Common design tokens.

Keep component-specific styles inside their respective components.

Pellora should maintain a consistent visual identity across customer, provider, and admin interfaces.

---

## 12. Configure Development Server

Start the Angular application:

```bash
ng serve
```

Or:

```bash
ng serve --open
```

The default development server generally runs at:

```text
http://localhost:4200
```

The backend API should be available separately, typically at:

```text
http://localhost:8000
```

Configure Django CORS settings to allow the frontend development origin.

---

## 13. Configure API Proxy (Optional)

A development proxy can simplify local API communication.

Create:

```text
proxy.conf.json
```

Example:

```json
{
  "/api": {
    "target": "http://localhost:8000",
    "secure": false,
    "changeOrigin": true
  }
}
```

Configure the Angular development server to use this proxy.

With this approach, frontend requests can use:

```text
/api/v1/
```

instead of hardcoding the backend host.

Do not use development proxy configuration as a replacement for production reverse-proxy configuration.

---

## 14. Testing Setup

Run Angular tests using the test runner configured by the generated project.

Common commands:

```bash
ng test
```

Run production build:

```bash
ng build
```

Testing should cover:

- Components.
- Services.
- Forms.
- Route guards.
- HTTP integration.
- Booking workflows.

Playwright can be introduced for end-to-end testing.

---

## 15. Code Quality

Use consistent TypeScript and Angular coding conventions.

Recommended practices:

- Strict TypeScript settings.
- Standalone components.
- Feature-based organization.
- Reactive Forms.
- Angular Signals where appropriate.
- RxJS for asynchronous streams.
- Reusable components.
- Clear service responsibilities.
- Meaningful naming.
- Consistent formatting.

Run the configured lint command before submitting changes.

---

## 16. Git Configuration

Recommended `.gitignore` entries:

```gitignore
node_modules/
dist/
.angular/
coverage/

.env
.env.*
!.env.example

*.log

.DS_Store
.idea/
.vscode/*
!.vscode/extensions.json
```

Commit:

- Angular source code.
- Dependency lockfile.
- Configuration templates.
- Documentation.
- Tests.

Do not commit:

- `node_modules/`.
- Generated build output.
- Secrets.
- Local environment files.
- Temporary files.

---

## 17. Development Commands

| Command | Purpose |
|---|---|
| `ng serve` | Start development server |
| `ng build` | Build application |
| `ng test` | Run unit tests |
| `ng lint` | Run linting if configured |
| `ng generate component` | Generate component |
| `ng generate service` | Generate service |
| `ng generate guard` | Generate route guard |
| `ng generate interceptor` | Generate HTTP interceptor |
| `ng generate interface` | Generate interface |

Example component generation:

```bash
ng generate component features/businesses/business-list
```

Example service generation:

```bash
ng generate service features/businesses/business
```

---

## 18. Initial Setup Checklist

### Environment

- [ ] Node.js installed.
- [ ] npm installed.
- [ ] Angular CLI installed.
- [ ] Git configured.
- [ ] VS Code configured.

### Angular Application

- [ ] Repository cloned.
- [ ] Angular project initialized.
- [ ] SCSS configured.
- [ ] Routing enabled.
- [ ] Standalone components enabled.
- [ ] Angular Material installed.
- [ ] Application starts successfully.

### Architecture

- [ ] Core structure created.
- [ ] Shared structure created.
- [ ] Feature directories created.
- [ ] API configuration added.
- [ ] Environment configuration added.
- [ ] Global styles configured.

### Quality

- [ ] Git ignore configured.
- [ ] Unit testing works.
- [ ] Production build works.
- [ ] README updated.
- [ ] Dependencies committed.

---

## 19. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/routing-and-navigation.md`
- `technical/frontend/api-integration.md`
- `technical/backend/api-standards.md`
- `technical/backend/authentication-and-authorization.md`