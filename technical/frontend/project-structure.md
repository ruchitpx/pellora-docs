# Frontend Project Structure

## 1. Purpose

This document defines the directory structure, file organization, naming conventions, and responsibilities of the Pellora Angular frontend repository.

Repository:

```text
pellora-front/
```

Technology:

- Angular
- TypeScript
- SCSS
- Angular Router
- Angular Signals
- RxJS
- Angular Material

The objective is to maintain a scalable, modular, and maintainable frontend application.

---

## 2. Architecture Principles

Follow these principles:

1. Organize code by business feature.
2. Use standalone Angular components.
3. Separate application-wide functionality from feature-specific functionality.
4. Keep API communication inside services.
5. Reuse shared components.
6. Lazy-load feature routes.
7. Keep components focused on presentation and interaction.
8. Avoid unnecessary dependencies.
9. Use strict TypeScript settings.
10. Maintain consistent naming conventions.

---

## 3. Root Directory Structure

Recommended structure:

```text
pellora-front/
│
├── public/
│   ├── favicon.ico
│   └── images/
│
├── src/
│   ├── app/
│   │   ├── core/
│   │   ├── shared/
│   │   ├── features/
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
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.spec.json
├── .editorconfig
├── .gitignore
├── README.md
└── proxy.conf.json
```

Some filenames may vary according to the Angular CLI version.

---

## 4. Core Directory

Location:

```text
src/app/core/
```

The core directory contains application-wide services and infrastructure.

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
├── interceptors/
│   ├── auth.interceptor.ts
│   ├── error.interceptor.ts
│   └── loading.interceptor.ts
│
├── layouts/
│   ├── public-layout/
│   ├── customer-layout/
│   ├── provider-layout/
│   └── admin-layout/
│
├── services/
│   ├── api.service.ts
│   ├── notification.service.ts
│   ├── loading.service.ts
│   └── storage.service.ts
│
└── models/
    └── current-user.model.ts
```

### Responsibilities

| Directory | Responsibility |
|---|---|
| auth | Authentication and session management |
| guards | Route protection |
| interceptors | HTTP request and response handling |
| layouts | Application-wide page layouts |
| services | Global application services |
| models | Core application interfaces |

Avoid placing feature-specific business logic in this directory.

---

## 5. Shared Directory

Location:

```text
src/app/shared/
```

The shared directory contains reusable UI and utility functionality.

Recommended structure:

```text
shared/
├── components/
│   ├── button/
│   ├── confirmation-dialog/
│   ├── data-table/
│   ├── empty-state/
│   ├── loading-spinner/
│   ├── pagination/
│   └── search-input/
│
├── directives/
│   └── autofocus.directive.ts
│
├── pipes/
│   └── truncate.pipe.ts
│
├── models/
│   ├── api-response.model.ts
│   ├── pagination.model.ts
│   └── select-option.model.ts
│
└── utils/
    ├── date.utils.ts
    └── format.utils.ts
```

### Responsibilities

- Reusable components.
- Common directives.
- Common pipes.
- Shared interfaces.
- General utility functions.

Shared components should not depend on specific business features.

---

## 6. Features Directory

Location:

```text
src/app/features/
```

The features directory contains Pellora's business functionality.

Each feature should be independently organized.

Recommended structure:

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
├── profile/
├── notifications/
└── reviews/
```

Each feature owns its components, services, models, and routes where applicable.

---

## 7. Feature-Level Structure

Example: Businesses feature.

```text
businesses/
├── components/
│   ├── business-card/
│   ├── business-filters/
│   └── business-search/
│
├── pages/
│   ├── business-list/
│   ├── business-details/
│   └── business-create/
│
├── services/
│   └── business.service.ts
│
├── models/
│   ├── business.model.ts
│   └── business-filter.model.ts
│
└── businesses.routes.ts
```

### Components

Reusable components used inside the feature.

### Pages

Route-level components representing complete pages.

### Services

Feature-specific API communication and application operations.

### Models

TypeScript interfaces and types used by the feature.

### Routes

Feature-specific navigation configuration.

---

## 8. Authentication Feature

Location:

```text
features/auth/
```

Recommended structure:

```text
auth/
├── components/
│   ├── login-form/
│   ├── register-form/
│   └── forgot-password-form/
│
├── pages/
│   ├── login/
│   ├── register/
│   ├── forgot-password/
│   └── reset-password/
│
├── services/
│   └── auth-api.service.ts
│
├── models/
│   ├── login-request.model.ts
│   └── register-request.model.ts
│
└── auth.routes.ts
```

Responsibilities:

- Login.
- Registration.
- Password recovery.
- Email verification.
- Authentication forms.
- Authentication API requests.

Global authentication state belongs in `core/auth/`.

---

## 9. Customer Feature

Location:

```text
features/customer/
```

Recommended structure:

```text
customer/
├── components/
│   ├── customer-sidebar/
│   └── booking-summary/
│
├── pages/
│   ├── dashboard/
│   ├── my-bookings/
│   ├── booking-details/
│   └── profile/
│
├── services/
│   └── customer.service.ts
│
├── models/
│
└── customer.routes.ts
```

Responsibilities:

- Customer dashboard.
- Booking history.
- Booking details.
- Customer profile.
- Customer account management.

Business discovery and booking creation can remain in their dedicated feature directories.

---

## 10. Provider Feature

Location:

```text
features/provider/
```

Recommended structure:

```text
provider/
├── components/
│   ├── provider-sidebar/
│   ├── dashboard-summary/
│   └── booking-calendar/
│
├── pages/
│   ├── dashboard/
│   ├── business-settings/
│   ├── staff-management/
│   ├── service-management/
│   ├── availability-management/
│   └── booking-management/
│
├── services/
│   └── provider-dashboard.service.ts
│
├── models/
│
└── provider.routes.ts
```

Responsibilities:

- Provider dashboard.
- Business management.
- Staff management.
- Service management.
- Availability management.
- Booking operations.

Shared business functionality should remain in its dedicated feature where appropriate.

---

## 11. Admin Feature

Location:

```text
features/admin/
```

Recommended structure:

```text
admin/
├── components/
│   ├── admin-sidebar/
│   ├── statistics-card/
│   └── admin-data-table/
│
├── pages/
│   ├── dashboard/
│   ├── users/
│   ├── businesses/
│   ├── providers/
│   ├── bookings/
│   └── reviews/
│
├── services/
│   └── admin.service.ts
│
├── models/
│
└── admin.routes.ts
```

Responsibilities:

- Platform administration.
- User management.
- Business moderation.
- Provider management.
- Booking monitoring.
- Review moderation.

---

## 12. Booking Feature

Location:

```text
features/bookings/
```

Recommended structure:

```text
bookings/
├── components/
│   ├── booking-card/
│   ├── booking-status/
│   ├── booking-form/
│   ├── booking-summary/
│   └── booking-filters/
│
├── pages/
│   ├── booking-create/
│   ├── booking-details/
│   └── booking-list/
│
├── services/
│   └── booking.service.ts
│
├── models/
│   ├── booking.model.ts
│   ├── booking-request.model.ts
│   └── booking-status.model.ts
│
└── bookings.routes.ts
```

Responsibilities:

- Booking creation.
- Booking details.
- Booking history.
- Booking cancellation.
- Booking status display.
- Booking filtering.

The backend remains responsible for booking validation and conflict prevention.

---

## 13. Availability Feature

Location:

```text
features/availability/
```

Recommended structure:

```text
availability/
├── components/
│   ├── date-picker/
│   ├── time-slot-list/
│   └── availability-calendar/
│
├── pages/
│   └── availability-selection/
│
├── services/
│   └── availability.service.ts
│
├── models/
│   ├── availability.model.ts
│   └── time-slot.model.ts
│
└── availability.routes.ts
```

Responsibilities:

- Date selection.
- Available time slots.
- Staff availability.
- Provider calendar display.
- Availability API integration.

Always revalidate availability through the backend before creating a booking.

---

## 14. Profile Feature

Location:

```text
features/profile/
```

Responsibilities:

- User profile.
- Profile editing.
- Contact information.
- Profile image.
- Password management.
- Account preferences.

Customer-specific and provider-specific profile behavior should use their respective feature components where necessary.

---

## 15. Models and Interfaces

Use TypeScript interfaces to define API data structures.

Example:

```typescript
export interface Business {
  id: number;
  name: string;
  slug: string;
  description: string;
  address: string;
  is_active: boolean;
}
```

Booking example:

```typescript
export type BookingStatus =
  | 'requested'
  | 'confirmed'
  | 'completed'
  | 'cancelled'
  | 'no_show';

export interface Booking {
  id: number;
  service_id: number;
  staff_id: number;
  start_at: string;
  end_at: string;
  status: BookingStatus;
}
```

Keep frontend models aligned with backend API contracts.

Use generated TypeScript API types from the OpenAPI schema when that becomes practical.

---

## 16. Naming Conventions

Follow consistent naming conventions.

| Item | Convention | Example |
|---|---|---|
| Component | kebab-case | `business-card` |
| Component file | `.component.ts` | `business-card.component.ts` |
| Service | kebab-case | `business.service.ts` |
| Service class | PascalCase | `BusinessService` |
| Interface | PascalCase | `Business` |
| Model file | kebab-case | `business.model.ts` |
| Pipe | kebab-case | `truncate.pipe.ts` |
| Directive | kebab-case | `autofocus.directive.ts` |
| Route file | kebab-case | `businesses.routes.ts` |
| Constant | UPPER_SNAKE_CASE | `API_BASE_URL` |

Follow Angular CLI naming conventions for generated files.

---

## 17. Dependency Rules

Maintain clear dependencies between directories.

```mermaid
flowchart TD
    FEATURES["Features"]
    SHARED["Shared"]
    CORE["Core"]
    API["Backend API"]

    FEATURES --> SHARED
    FEATURES --> CORE
    CORE --> API
```

Rules:

- Features may use shared components.
- Features may use core services.
- Shared components must not depend on specific features.
- Core services must not depend on feature components.
- Avoid circular dependencies.
- Keep API models close to the feature that owns them unless they are genuinely shared.

---

## 18. Testing Structure

Keep tests near their corresponding source files.

Example:

```text
businesses/
├── components/
│   └── business-card/
│       ├── business-card.component.ts
│       └── business-card.component.spec.ts
│
├── services/
│   ├── business.service.ts
│   └── business.service.spec.ts
```

Use end-to-end tests for important customer and provider workflows.

---

## 19. Implementation Order

Build the frontend structure incrementally.

### Phase 1: Foundation

- Core directory.
- Shared directory.
- Application routing.
- Global styles.
- API configuration.
- Authentication.

### Phase 2: Customer

- Business discovery.
- Service catalog.
- Availability.
- Booking creation.
- Customer dashboard.

### Phase 3: Provider

- Provider dashboard.
- Business settings.
- Services.
- Staff.
- Availability.
- Booking management.

### Phase 4: Administration

- Admin dashboard.
- User management.
- Business management.
- Booking monitoring.

### Phase 5: Optimization

- Component reuse.
- Performance.
- Accessibility.
- Testing.
- Documentation.

---

## 20. Project Structure Checklist

- [ ] Root Angular structure created.
- [ ] Core directory created.
- [ ] Shared directory created.
- [ ] Feature directories created.
- [ ] Authentication structure created.
- [ ] Customer structure created.
- [ ] Provider structure created.
- [ ] Admin structure created.
- [ ] Booking structure created.
- [ ] Availability structure created.
- [ ] Models organized.
- [ ] Naming conventions followed.
- [ ] Dependencies kept modular.
- [ ] Tests organized.
- [ ] README updated.

---

## 21. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-setup.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/routing-and-navigation.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/authentication.md`
- `technical/backend/api-standards.md`