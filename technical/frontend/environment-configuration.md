# Frontend Environment Configuration

## 1. Purpose

This document defines how environment-specific configuration is managed in the Pellora Angular application.

The frontend must support separate configurations for:

- Local development.
- Testing.
- Staging.
- Production.

Environment configuration allows the same application codebase to run in different environments without manually changing source code.

---

## 2. Configuration Architecture

Pellora uses Angular environment configuration and build-time configuration replacement.

```mermaid
flowchart TD
    A["Angular Application"] --> B["Environment Configuration"]
    B --> C["Development"]
    B --> D["Testing"]
    B --> E["Staging"]
    B --> F["Production"]

    C --> G["Local Backend API"]
    D --> H["Test API"]
    E --> I["Staging API"]
    F --> J["Production API"]
```

Each environment should define its own API endpoint and environment-specific settings.

---

## 3. Environment Types

| Environment | Purpose | API |
|---|---|---|
| Development | Local development | Local Django API |
| Testing | Automated tests | Test API or mocked services |
| Staging | Pre-production validation | Staging API |
| Production | Live application | Production API |

Example API endpoints:

| Environment | API Base URL |
|---|---|
| Development | `http://localhost:8000/api/v1` |
| Testing | Configured test endpoint |
| Staging | `https://api-staging.pellora.example/api/v1` |
| Production | `https://api.pellora.example/api/v1` |

Replace example domains with actual deployment domains.

---

## 4. Environment File Structure

Recommended structure:

```text
pellora-front/
├── src/
│   ├── environments/
│   │   ├── environment.ts
│   │   ├── environment.development.ts
│   │   ├── environment.staging.ts
│   │   └── environment.production.ts
│   │
│   ├── app/
│   └── styles/
│
├── angular.json
├── package.json
└── tsconfig.json
```

Angular CLI configuration should define the appropriate file replacements for each build configuration.

---

## 5. Development Configuration

File:

`src/environments/environment.development.ts`

```typescript
export const environment = {
  production: false,

  appName: 'Pellora',

  apiBaseUrl: 'http://localhost:8000/api/v1',

  enableDebugLogging: true,

  enableApiLogging: true,
};
```

Development configuration is used when running the local Angular application.

---

## 6. Production Configuration

File:

`src/environments/environment.production.ts`

```typescript
export const environment = {
  production: true,

  appName: 'Pellora',

  apiBaseUrl: 'https://api.pellora.example/api/v1',

  enableDebugLogging: false,

  enableApiLogging: false,
};
```

Production configuration should:

- Use HTTPS.
- Disable debug logging.
- Avoid exposing internal implementation details.
- Use production API endpoints.
- Disable development-only functionality.

---

## 7. Staging Configuration

File:

`src/environments/environment.staging.ts`

```typescript
export const environment = {
  production: false,

  appName: 'Pellora',

  apiBaseUrl: 'https://api-staging.pellora.example/api/v1',

  enableDebugLogging: true,

  enableApiLogging: false,
};
```

Staging should closely resemble production while allowing additional diagnostics where appropriate.

---

## 8. Angular Build Configuration

Configure environment replacements in `angular.json`.

Example:

```json
{
  "projects": {
    "pellora-front": {
      "architect": {
        "build": {
          "configurations": {
            "development": {
              "optimization": false,
              "sourceMap": true
            },
            "staging": {
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.staging.ts"
                }
              ],
              "optimization": true,
              "sourceMap": true
            },
            "production": {
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.production.ts"
                }
              ],
              "optimization": true,
              "sourceMap": false,
              "outputHashing": "all"
            }
          }
        }
      }
    }
  }
}
```

The exact configuration structure may differ depending on the Angular CLI version and project builder.

The development, staging, and production configurations must also be defined under the appropriate build and serve configurations.

---

## 9. Accessing Environment Variables

Import the environment configuration wherever required.

Example:

```typescript
import { environment } from '../environments/environment';

console.log(environment.apiBaseUrl);
```

For API services, prefer using a centralized configuration provider instead of importing environment values throughout the application.

Example:

```typescript
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiBaseUrl: string;
  production: boolean;
}

export const APP_CONFIG = new InjectionToken<AppConfig>(
  'APP_CONFIG'
);
```

Register the configuration through Angular dependency injection.

This makes configuration easier to test and replace.

---

## 10. API Configuration

The frontend must communicate with the Django REST Framework backend through a centralized API configuration.

Recommended structure:

```text
src/app/core/
├── config/
│   ├── app-config.ts
│   └── app-config.token.ts
│
└── services/
    └── api/
        ├── api.service.ts
        └── api-endpoints.ts
```

Example:

```typescript
export const API_ENDPOINTS = {
  auth: {
    login: '/auth/login/',
    register: '/auth/register/',
    refresh: '/auth/token/refresh/',
  },

  bookings: {
    list: '/bookings/',
    detail: '/bookings/{id}/',
    create: '/bookings/',
  },

  services: {
    list: '/services/',
  },
};
```

All API requests should use the configured API base URL.

---

## 11. Runtime Configuration

Angular environment files are normally bundled into the application during the build process.

For deployments where the same build artifact must be promoted between environments, runtime configuration may be preferable.

Example file:

`assets/config/app-config.json`

```json
{
  "appName": "Pellora",
  "apiBaseUrl": "https://api.pellora.example/api/v1",
  "environment": "production"
}
```

The application can load this configuration before initialization using Angular application initializers.

Runtime configuration should be validated before the application starts.

Important:

- Do not expose secrets.
- Do not place private API keys in this file.
- Validate required configuration values.
- Prevent application startup when critical configuration is invalid.

Choose either build-time configuration or runtime configuration as the primary deployment strategy. Avoid maintaining conflicting values in both.

---

## 12. Feature Flags

Feature flags allow functionality to be enabled or disabled without maintaining separate codebases.

Possible Pellora feature flags:

```typescript
export const FEATURE_FLAGS = {
  enableReviews: true,
  enableOnlinePayments: false,
  enableProviderAnalytics: true,
  enablePromotions: false,
};
```

Potential uses:

- Enable reviews after the initial release.
- Introduce online payments later.
- Roll out new booking functionality gradually.
- Test features in staging.

Feature flags in frontend code are not security controls.

The backend must independently enforce permissions and feature availability.

---

## 13. Configuration Security

Never store sensitive information in Angular environment files.

Frontend configuration is visible to users through browser developer tools and application bundles.

Never include:

- Database passwords.
- Django secret keys.
- JWT signing secrets.
- Private payment credentials.
- SMTP passwords.
- Private API tokens.
- Cloud storage secret keys.

Only public configuration values should be exposed.

All sensitive credentials must remain on the backend.

---

## 14. Local Development Configuration

Recommended local setup:

```text
Angular Application
    |
    | http://localhost:4200
    |
Django REST API
    |
    | http://localhost:8000
    |
PostgreSQL
```

Local development requirements:

1. Start PostgreSQL.
2. Start the Django backend.
3. Configure the local API URL.
4. Start Angular.
5. Verify API communication.
6. Verify authentication and booking functionality.

Example command:

```bash
ng serve --configuration development
```

The backend must configure CORS to allow the local Angular development origin.

---

## 15. Build Commands

Recommended commands:

Development:

```bash
ng serve --configuration development
```

Production build:

```bash
ng build --configuration production
```

Staging build:

```bash
ng build --configuration staging
```

Unit tests:

```bash
ng test
```

End-to-end tests:

```bash
npx playwright test
```

Use the commands supported by the installed Angular CLI version.

---

## 16. Environment Validation

Validate configuration during application initialization.

Required checks:

- API base URL exists.
- API base URL uses the expected protocol.
- Required application settings exist.
- Production does not use localhost endpoints.
- No unexpected development settings are enabled in production.

Example:

```typescript
export function validateConfig(
  apiBaseUrl: string,
  production: boolean
): void {
  if (!apiBaseUrl) {
    throw new Error('API base URL is missing.');
  }

  if (
    production &&
    apiBaseUrl.includes('localhost')
  ) {
    throw new Error(
      'Production cannot use a localhost API URL.'
    );
  }
}
```

Configuration validation should fail early rather than allowing unexpected runtime errors.

---

## 17. CI/CD Environment Configuration

GitHub Actions should use separate configurations for development, staging, and production builds.

Recommended workflow:

```mermaid
flowchart TD
    A["Git Push"] --> B["GitHub Actions"]
    B --> C["Install Dependencies"]
    C --> D["Run Tests"]
    D --> E["Build Application"]
    E --> F["Select Environment"]
    F --> G["Deploy Staging"]
    F --> H["Deploy Production"]
```

CI/CD requirements:

- Use the correct build configuration.
- Keep deployment credentials in GitHub secrets or environment-specific secret stores.
- Restrict production deployment permissions.
- Run tests before deployment.
- Verify production configuration.
- Store build artifacts where required.

Never commit deployment credentials to the repository.

---

## 18. Environment Configuration Checklist

### Development

- [ ] Development API URL configured.
- [ ] Local backend accessible.
- [ ] CORS configured.
- [ ] Debug logging enabled where useful.
- [ ] No production credentials used.

### Staging

- [ ] Staging API URL configured.
- [ ] HTTPS enabled.
- [ ] Test environment connected.
- [ ] Production-like build tested.
- [ ] Debugging does not expose sensitive information.

### Production

- [ ] Production API URL configured.
- [ ] HTTPS enforced.
- [ ] Debug logging disabled.
- [ ] No secrets exposed.
- [ ] Production build optimized.
- [ ] Source maps handled securely.
- [ ] Deployment configuration verified.

---

## 19. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-setup.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/authentication.md`
- `technical/frontend/build-and-deployment.md`
- `technical/backend/environment-variables.md`
- `technical/backend/deployment.md`