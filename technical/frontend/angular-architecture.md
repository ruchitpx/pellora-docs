# Angular Application Architecture

## 1. Purpose

This document defines the internal architecture of the Pellora Angular frontend application.

The objective is to build a modular, scalable, maintainable, and testable web application.

Pellora uses:

- Angular
- TypeScript
- Standalone Components
- Angular Router
- Angular Signals
- RxJS
- Angular HttpClient
- Reactive Forms
- SCSS
- Angular Material

The frontend communicates with the Django REST API.

---

## 2. Architecture Overview

Pellora follows a feature-based architecture combined with clear separation of responsibilities.

```mermaid
flowchart TD
    APP["Angular Application"]

    CORE["Core Layer"]
    SHARED["Shared Layer"]
    FEATURES["Feature Layer"]

    API["API Communication"]
    BACKEND["Django REST API"]

    APP --> CORE
    APP --> SHARED
    APP --> FEATURES

    FEATURES --> SHARED
    FEATURES --> CORE
    FEATURES --> API

    CORE --> API
    API --> BACKEND
```

### Main Layers

| Layer | Responsibility |
|---|---|
| Core | Application-wide services and infrastructure |
| Shared | Reusable UI components and utilities |
| Features | Business functionality |
| API | Backend communication |

---

## 3. Core Layer

Location:

```text
src/app/core/
```

The core layer contains application-wide functionality.

Responsibilities:

- Authentication state.
- HTTP interceptors.
- Route guards.
- Global services.
- Application layouts.
- Global configuration.
- Session handling.

Recommended structure:

```text
core/
├── auth/
├── guards/
├── interceptors/
├── layouts/
├── services/
└── models/
```

### Core Services

Examples:

| Service | Responsibility |
|---|---|
| AuthService | Authentication operations |
| AuthStateService | Current authentication state |
| TokenService | Token lifecycle |
| ApiService | Common API configuration |
| NotificationService | Application notifications |
| LoadingService | Global loading state |

Use Angular dependency injection and appropriate provider scopes.

---

## 4. Shared Layer

Location:

```text
src/app/shared/
```

The shared layer provides reusable functionality across features.

Responsibilities:

- Reusable components.
- Form controls.
- Common pipes.
- Directives.
- Shared interfaces.
- Utility functions.

Examples:

- Loading spinner.
- Confirmation dialog.
- Pagination.
- Search input.
- Data table.
- Empty state.
- Error message.
- Reusable date display.

Shared components should remain independent of Pellora-specific business workflows.

---

## 5. Feature Layer

Location:

```text
src/app/features/
```

The feature layer contains business-specific functionality.

Recommended features:

```text
features/
├── auth/
├── customer/
├── provider/
├── admin/
├── businesses/
├── services/
├── bookings/
├── availability/
├── notifications/
├── reviews/
└── profile/
```

Each feature owns its:

- Components.
- Pages.
- Services.
- Models.
- Routes.
- Feature-specific utilities.

This approach makes features easier to develop, test, and maintain.

---

## 6. Component Architecture

Use standalone Angular components.

Components should have focused responsibilities.

### Component Types

| Type | Responsibility |
|---|---|
| Page component | Represents a complete route |
| Feature component | Implements a feature-specific UI section |
| Shared component | Reusable UI functionality |
| Layout component | Defines application page structure |
| Form component | Handles a specific form |

### Example

```text
businesses/
├── pages/
│   └── business-list/
│       └── business-list.component.ts
│
├── components/
│   ├── business-card/
│   ├── business-search/
│   └── business-filters/
│
└── services/
    └── business.service.ts
```

A page component coordinates its child components and feature services.

Avoid putting large amounts of business logic inside templates or components.

---

## 7. Service Architecture

Services contain reusable application operations and API communication.

Example:

```text
features/
└── businesses/
    └── services/
        └── business.service.ts
```

Example implementation:

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

import { Business } from '../models/business.model';

@Injectable({
  providedIn: 'root'
})
export class BusinessService {
  private readonly http = inject(HttpClient);

  getBusinesses(): Observable<Business[]> {
    return this.http.get<Business[]>('/api/v1/businesses/');
  }

  getBusiness(id: number): Observable<Business> {
    return this.http.get<Business>(`/api/v1/businesses/${id}/`);
  }
}
```

Responsibilities:

- API requests.
- Data retrieval.
- Data submission.
- API response mapping where needed.
- Feature-specific reusable operations.

Do not duplicate HTTP requests across components.

---

## 8. State Management Architecture

Start with Angular Signals and RxJS.

### 8.1 Angular Signals

Use Signals for reactive state.

Suitable examples:

- Current user.
- Selected filters.
- UI visibility.
- Loading state.
- Dashboard summaries.
- Selected booking information.

Example:

```typescript
import { Injectable, signal, computed } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class BookingStateService {
  private readonly _selectedBooking = signal<number | null>(null);

  readonly selectedBooking = this._selectedBooking.asReadonly();

  readonly hasSelection = computed(
    () => this._selectedBooking() !== null
  );

  selectBooking(id: number): void {
    this._selectedBooking.set(id);
  }

  clearSelection(): void {
    this._selectedBooking.set(null);
  }
}
```

### 8.2 RxJS

Use RxJS for:

- HTTP requests.
- Search streams.
- Debouncing.
- Event streams.
- Combining asynchronous operations.
- Cancellation of ongoing requests.

### 8.3 NgRx

Introduce NgRx only when application complexity requires more formal global state management.

Do not introduce it simply because the application has multiple features.

---

## 9. API Communication Architecture

Angular communicates with Django REST Framework through HTTP APIs.

```mermaid
sequenceDiagram
    participant C as Component
    participant S as Feature Service
    participant H as HttpClient
    participant B as Django API
    participant D as PostgreSQL

    C->>S: Request business data
    S->>H: HTTP GET
    H->>B: API request
    B->>D: Query database
    D-->>B: Database result
    B-->>H: JSON response
    H-->>S: Observable response
    S-->>C: Business data
```

Use centralized API configuration.

API responsibilities:

- Authentication headers.
- Request serialization.
- Response handling.
- Error handling.
- Pagination.
- Filtering.
- File uploads.

Follow the backend API contract rather than inventing frontend-specific endpoints.

---

## 10. Authentication Architecture

Authentication should be centralized.

Components should not independently manage JWT tokens.

Recommended structure:

```text
core/
├── auth/
│   ├── auth.service.ts
│   ├── auth-state.service.ts
│   └── token.service.ts
│
├── guards/
│   ├── auth.guard.ts
│   ├── guest.guard.ts
│   └── role.guard.ts
│
└── interceptors/
    └── auth.interceptor.ts
```

Responsibilities:

- Login.
- Registration.
- Logout.
- Token refresh.
- Session state.
- Route protection.
- Authentication headers.

Prefer secure HttpOnly cookie-based refresh-token handling when supported by the backend architecture.

The backend remains responsible for authentication and authorization.

---

## 11. Routing Architecture

Use Angular Router.

Organize routes by feature.

Example:

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadChildren: () =>
      import('./features/customer/customer.routes')
        .then(m => m.CUSTOMER_ROUTES)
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
  }
];
```

Use:

- Lazy loading.
- Authentication guards.
- Role guards.
- Route parameters.
- Query parameters.
- Route resolvers only where useful.

---

## 12. Form Architecture

Use Angular Reactive Forms.

Form responsibilities:

- Input validation.
- Conditional fields.
- Dynamic form controls.
- Validation messages.
- Server-side validation display.
- Form submission.

Example:

```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, Validators, ReactiveFormsModule } from '@angular/forms';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: ''
})
export class LoginComponent {
  private readonly fb = inject(FormBuilder);

  readonly loginForm = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', Validators.required]
  });
}
```

Keep reusable validation logic in appropriate shared utilities or validators.

---

## 13. Layout Architecture

Pellora has different user experiences.

Recommended layouts:

```text
core/layouts/
├── public-layout/
├── customer-layout/
├── provider-layout/
└── admin-layout/
```

### Public Layout

Used for:

- Home page.
- Business discovery.
- Public business profiles.
- Authentication pages.

### Customer Layout

Used for:

- Customer dashboard.
- Bookings.
- Profile.

### Provider Layout

Used for:

- Provider dashboard.
- Business management.
- Staff.
- Services.
- Availability.
- Bookings.

### Admin Layout

Used for:

- Platform dashboard.
- User management.
- Business moderation.
- Platform administration.

Layouts should reuse navigation and shared UI components.

---

## 14. Error Handling Architecture

Centralize HTTP error handling through interceptors and shared services.

Handle:

- 400 Bad Request.
- 401 Unauthorized.
- 403 Forbidden.
- 404 Not Found.
- 409 Conflict.
- 422 Unprocessable Content, if used by the API.
- 429 Too Many Requests.
- 500 Internal Server Error.
- Network errors.

Feature components should display meaningful messages.

Do not expose raw backend exceptions to users.

Booking conflicts should receive specific handling so customers can select another available time.

---

## 15. Loading and Notification Architecture

Use centralized services for common UI feedback.

### Loading Service

Responsible for:

- Global loading indicators.
- API request progress.
- Page-level loading state.

Avoid displaying global loading indicators for every small background request.

### Notification Service

Responsible for:

- Success messages.
- Error messages.
- Warning messages.
- Informational messages.

Examples:

- Booking created successfully.
- Booking time is no longer available.
- Profile updated.
- Session expired.

---

## 16. Date and Time Architecture

Pellora supports bookings across different business locations.

Frontend date and time handling must follow backend rules.

Requirements:

- Receive timestamps in ISO 8601 format.
- Handle UTC timestamps correctly.
- Display times in the appropriate business timezone.
- Avoid treating local browser time as business time.
- Preserve timezone information during booking operations.
- Handle daylight-saving transitions where relevant.

Use a well-defined date/time utility layer.

The backend remains responsible for validating booking times and timezone-sensitive availability.

---

## 17. Performance Architecture

Use Angular performance features.

Recommended practices:

- Lazy-loaded routes.
- Optimized production builds.
- Efficient change detection.
- Signals for suitable reactive state.
- Pagination for large datasets.
- Debounced search.
- Image optimization.
- Avoid unnecessary subscriptions.
- Track repeated list items efficiently.
- Avoid duplicate API requests.

Monitor bundle sizes and application loading performance.

---

## 18. Security Architecture

Frontend security requirements:

- Use HTTPS.
- Avoid storing secrets in frontend code.
- Avoid unsafe HTML rendering.
- Sanitize untrusted content where necessary.
- Use secure authentication mechanisms.
- Avoid exposing sensitive customer information.
- Protect sensitive routes with guards.
- Handle session expiration.
- Validate file uploads.
- Avoid logging tokens or personal information.

Route guards are not security boundaries. All permissions must be enforced by Django REST Framework.

---

## 19. Testing Architecture

Testing should cover each architectural layer.

| Layer | Testing |
|---|---|
| Components | Component tests |
| Services | Unit tests |
| Forms | Validation tests |
| Guards | Route access tests |
| Interceptors | HTTP behavior tests |
| Features | Integration tests |
| Application workflows | Playwright tests |

Prioritize critical customer booking and provider management workflows.

---

## 20. Architecture Decision Records

Record significant frontend architecture decisions.

Examples:

| Decision | Initial Choice |
|---|---|
| Frontend framework | Angular |
| Language | TypeScript |
| Component architecture | Standalone components |
| UI library | Angular Material |
| State management | Signals and RxJS |
| Routing | Angular Router |
| Forms | Reactive Forms |
| Styling | SCSS |
| API communication | Angular HttpClient |
| End-to-end testing | Playwright |

Revisit decisions when product requirements or technical constraints change.

---

## 21. Implementation Roadmap

### Phase 1: Foundation

- Angular application setup.
- Core services.
- Shared components.
- Routing.
- API configuration.
- Authentication.

### Phase 2: Customer Features

- Business discovery.
- Service catalog.
- Availability selection.
- Booking workflow.
- Customer dashboard.

### Phase 3: Provider Features

- Provider dashboard.
- Business management.
- Service management.
- Staff management.
- Availability management.
- Booking management.

### Phase 4: Administration

- Admin dashboard.
- User management.
- Business moderation.
- Booking monitoring.

### Phase 5: Optimization

- Performance improvements.
- Accessibility.
- Testing.
- Error handling.
- Security review.

---

## 22. Architecture Checklist

- [ ] Feature-based structure implemented.
- [ ] Core layer implemented.
- [ ] Shared layer implemented.
- [ ] Standalone components used.
- [ ] Services separated from components.
- [ ] Signals and RxJS used appropriately.
- [ ] Lazy loading configured.
- [ ] Authentication centralized.
- [ ] HTTP interceptors configured.
- [ ] Error handling centralized.
- [ ] Date and timezone handling defined.
- [ ] Responsive layouts implemented.
- [ ] Security requirements addressed.
- [ ] Tests implemented.

---

## 23. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-setup.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/routing-and-navigation.md`
- `technical/frontend/state-management.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/authentication.md`
- `technical/backend/api-standards.md`
- `technical/architecture/application-architecture.md`