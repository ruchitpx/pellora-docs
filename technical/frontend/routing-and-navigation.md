# Frontend Routing and Navigation

## 1. Purpose

This document defines the routing and navigation architecture of the Pellora Angular application.

Angular Router is responsible for:

- Navigating between pages.
- Managing application routes.
- Lazy-loading features.
- Protecting authenticated routes.
- Handling role-based navigation.
- Managing route parameters.
- Handling query parameters.
- Supporting navigation history.

Pellora has three primary user areas:

1. Customer
2. Provider
3. Admin

Public pages are accessible without authentication.

---

## 2. Routing Technology

| Technology | Purpose |
|---|---|
| Angular Router | Application navigation |
| Route Guards | Route access control |
| Lazy Loading | Load features when needed |
| Route Parameters | Dynamic resource identifiers |
| Query Parameters | Search and filter state |
| Route Resolvers | Preload data when necessary |

Use standalone route configuration.

---

## 3. Route Architecture

Organize routes by business feature.

```text
src/app/
├── app.routes.ts
│
├── core/
│   └── guards/
│       ├── auth.guard.ts
│       ├── guest.guard.ts
│       └── role.guard.ts
│
└── features/
    ├── auth/
    │   └── auth.routes.ts
    │
    ├── customer/
    │   └── customer.routes.ts
    │
    ├── provider/
    │   └── provider.routes.ts
    │
    ├── admin/
    │   └── admin.routes.ts
    │
    ├── businesses/
    │   └── businesses.routes.ts
    │
    ├── bookings/
    │   └── bookings.routes.ts
    │
    └── availability/
        └── availability.routes.ts
```

Each feature manages its own route definitions.

---

## 4. Main Route Structure

Recommended URL structure:

```text
/
├── home
├── search
├── categories
├── businesses/:slug
│
├── auth/
│   ├── login
│   ├── register
│   ├── forgot-password
│   └── reset-password
│
├── customer/
│   ├── dashboard
│   ├── bookings
│   ├── bookings/:id
│   └── profile
│
├── provider/
│   ├── dashboard
│   ├── business
│   ├── locations
│   ├── services
│   ├── staff
│   ├── availability
│   └── bookings
│
└── admin/
    ├── dashboard
    ├── users
    ├── businesses
    ├── providers
    ├── bookings
    └── reviews
```

Use readable URLs that reflect the application's information architecture.

---

## 5. Root Route Configuration

File:

```text
src/app/app.routes.ts
```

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
    path: 'auth',
    loadChildren: () =>
      import('./features/auth/auth.routes')
        .then(m => m.AUTH_ROUTES)
  },
  {
    path: 'businesses',
    loadChildren: () =>
      import('./features/businesses/businesses.routes')
        .then(m => m.BUSINESS_ROUTES)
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

The customer feature should define the home route and customer-specific routes carefully to avoid route conflicts.

---

## 6. Authentication Routes

File:

```text
src/app/features/auth/auth.routes.ts
```

Routes:

| Route | Page | Access |
|---|---|---|
| `/auth/login` | Login | Guest |
| `/auth/register` | Registration | Guest |
| `/auth/forgot-password` | Forgot password | Guest |
| `/auth/reset-password` | Reset password | Guest |
| `/auth/verify-email` | Email verification | Public |

Example:

```typescript
import { Routes } from '@angular/router';
import { guestGuard } from '../../core/guards/guest.guard';

export const AUTH_ROUTES: Routes = [
  {
    path: 'login',
    canActivate: [guestGuard],
    loadComponent: () =>
      import('./pages/login/login.component')
        .then(m => m.LoginComponent)
  },
  {
    path: 'register',
    canActivate: [guestGuard],
    loadComponent: () =>
      import('./pages/register/register.component')
        .then(m => m.RegisterComponent)
  },
  {
    path: 'forgot-password',
    canActivate: [guestGuard],
    loadComponent: () =>
      import('./pages/forgot-password/forgot-password.component')
        .then(m => m.ForgotPasswordComponent)
  }
];
```

---

## 7. Customer Routes

File:

```text
src/app/features/customer/customer.routes.ts
```

Suggested routes:

| Route | Purpose |
|---|---|
| `/` | Home |
| `/search` | Search services and businesses |
| `/categories` | Browse categories |
| `/customer/dashboard` | Customer dashboard |
| `/customer/bookings` | Booking history |
| `/customer/bookings/:id` | Booking details |
| `/customer/profile` | Customer profile |

Customer-specific routes should require authentication.

Public discovery routes should remain accessible without login.

Example:

```typescript
import { Routes } from '@angular/router';
import { authGuard } from '../../core/guards/auth.guard';

export const CUSTOMER_ROUTES: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./pages/home/home.component')
        .then(m => m.HomeComponent)
  },
  {
    path: 'customer',
    canActivate: [authGuard],
    children: [
      {
        path: 'dashboard',
        loadComponent: () =>
          import('./pages/dashboard/dashboard.component')
            .then(m => m.DashboardComponent)
      },
      {
        path: 'bookings',
        loadComponent: () =>
          import('../bookings/pages/booking-list/booking-list.component')
            .then(m => m.BookingListComponent)
      }
    ]
  }
];
```

---

## 8. Provider Routes

File:

```text
src/app/features/provider/provider.routes.ts
```

Suggested routes:

| Route | Purpose |
|---|---|
| `/provider/dashboard` | Provider dashboard |
| `/provider/business` | Business settings |
| `/provider/locations` | Business locations |
| `/provider/services` | Service management |
| `/provider/staff` | Staff management |
| `/provider/availability` | Availability management |
| `/provider/bookings` | Booking management |

Provider routes must require authentication and appropriate provider permissions.

Example:

```typescript
import { Routes } from '@angular/router';
import { authGuard } from '../../core/guards/auth.guard';
import { roleGuard } from '../../core/guards/role.guard';

export const PROVIDER_ROUTES: Routes = [
  {
    path: '',
    canActivate: [authGuard, roleGuard],
    data: {
      roles: ['provider']
    },
    children: [
      {
        path: 'dashboard',
        loadComponent: () =>
          import('./pages/dashboard/dashboard.component')
            .then(m => m.DashboardComponent)
      },
      {
        path: 'services',
        loadComponent: () =>
          import('./pages/service-management/service-management.component')
            .then(m => m.ServiceManagementComponent)
      },
      {
        path: 'bookings',
        loadComponent: () =>
          import('./pages/booking-management/booking-management.component')
            .then(m => m.BookingManagementComponent)
      }
    ]
  }
];
```

---

## 9. Admin Routes

File:

```text
src/app/features/admin/admin.routes.ts
```

Suggested routes:

| Route | Purpose |
|---|---|
| `/admin/dashboard` | Admin dashboard |
| `/admin/users` | User management |
| `/admin/businesses` | Business management |
| `/admin/providers` | Provider management |
| `/admin/bookings` | Booking monitoring |
| `/admin/reviews` | Review moderation |

Admin routes should require the appropriate administrative permissions.

Do not assume that hiding admin links provides security.

The backend must independently enforce administrative access.

---

## 10. Route Guards

Route guards control navigation based on application state.

Recommended guards:

```text
core/guards/
├── auth.guard.ts
├── guest.guard.ts
└── role.guard.ts
```

### 10.1 Authentication Guard

Prevents unauthenticated users from accessing protected routes.

Example:

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthStateService } from '../auth/auth-state.service';

export const authGuard: CanActivateFn = () => {
  const authState = inject(AuthStateService);
  const router = inject(Router);

  if (authState.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/auth/login']);
};
```

### 10.2 Guest Guard

Prevents authenticated users from accessing guest-only pages when appropriate.

Example:

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthStateService } from '../auth/auth-state.service';

export const guestGuard: CanActivateFn = () => {
  const authState = inject(AuthStateService);
  const router = inject(Router);

  if (!authState.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/']);
};
```

### 10.3 Role Guard

Checks the current user's application role.

Example:

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthStateService } from '../auth/auth-state.service';

export const roleGuard: CanActivateFn = (route) => {
  const authState = inject(AuthStateService);
  const router = inject(Router);

  const allowedRoles = route.data['roles'] as string[];
  const userRole = authState.currentUser()?.role;

  if (userRole && allowedRoles.includes(userRole)) {
    return true;
  }

  return router.createUrlTree(['/']);
};
```

The actual role values must match the backend authentication contract.

If users can have multiple roles or business-specific permissions, extend this approach to check the appropriate permissions.

---

## 11. Route Parameters

Use route parameters for resource identifiers.

Examples:

```text
/businesses/glamour-studio
/customer/bookings/125
/provider/services/45
/admin/users/100
```

Access route parameters through Angular's `ActivatedRoute`.

Example:

```typescript
import { ActivatedRoute } from '@angular/router';
import { inject } from '@angular/core';

export class BookingDetailsComponent {
  private readonly route = inject(ActivatedRoute);

  readonly bookingId = this.route.snapshot.paramMap.get('id');
}
```

Validate identifiers before making API requests.

---

## 12. Query Parameters

Use query parameters for filters, sorting, and pagination.

Example:

```text
/search?category=salon&city=surat&page=1
```

Booking filters:

```text
/provider/bookings?status=confirmed&date=2026-12-15
```

Benefits:

- Shareable URLs.
- Browser navigation support.
- Refresh persistence.
- Search engine compatibility where applicable.

Validate query parameters before sending them to the backend.

---

## 13. Navigation Service

For complex navigation logic, use Angular Router directly or create a small navigation service.

Example:

```typescript
import { Injectable, inject } from '@angular/core';
import { Router } from '@angular/router';

@Injectable({
  providedIn: 'root'
})
export class NavigationService {
  private readonly router = inject(Router);

  goToLogin(): void {
    this.router.navigate(['/auth/login']);
  }

  goToProviderDashboard(): void {
    this.router.navigate(['/provider/dashboard']);
  }

  goToBooking(id: number): void {
    this.router.navigate(['/customer/bookings', id]);
  }
}
```

Avoid creating a navigation service that only duplicates simple Router functionality without adding value.

---

## 14. Layout-Based Navigation

Use separate layouts for different user experiences.

```text
core/layouts/
├── public-layout/
├── customer-layout/
├── provider-layout/
└── admin-layout/
```

### Public Navigation

- Home.
- Categories.
- Search.
- Login.
- Register.

### Customer Navigation

- Dashboard.
- My bookings.
- Profile.
- Notifications.
- Logout.

### Provider Navigation

- Dashboard.
- Business.
- Services.
- Staff.
- Availability.
- Bookings.
- Profile.
- Logout.

### Admin Navigation

- Dashboard.
- Users.
- Businesses.
- Providers.
- Bookings.
- Reviews.
- Settings.

Navigation menus should reflect the current user's permissions.

---

## 15. Unauthorized and Not Found Pages

Create dedicated pages for:

```text
features/
└── errors/
    ├── forbidden/
    ├── not-found/
    └── server-error/
```

Recommended routes:

| Route | Purpose |
|---|---|
| `/403` | Forbidden |
| `/404` | Not found |
| `/500` | Server error |

Configure wildcard routes to display a proper not-found page rather than redirecting every unknown URL to the homepage.

---

## 16. Authentication Redirects

When an unauthenticated user accesses a protected page:

1. Store the intended destination.
2. Redirect to login.
3. Authenticate the user.
4. Validate the destination.
5. Navigate to the original page when appropriate.

Example:

```typescript
return router.createUrlTree(['/auth/login'], {
  queryParams: {
    returnUrl: state.url
  }
});
```

Validate return URLs to prevent open redirect vulnerabilities. Only allow safe internal application destinations.

---

## 17. Booking Navigation Flow

Suggested customer booking navigation:

```mermaid id="a6v8bc"
flowchart TD
    A["Home"] --> B["Search Business"]
    B --> C["Business Details"]
    C --> D["Select Service"]
    D --> E["Select Staff"]
    E --> F["Select Date"]
    F --> G["Select Time Slot"]
    G --> H["Booking Summary"]
    H --> I["Confirm Booking"]
    I --> J["Booking Details"]
```

The backend must validate availability and create the booking.

If a selected time slot becomes unavailable, show a clear message and allow the customer to select another time.

---

## 18. Browser Navigation

Support:

- Browser back.
- Browser forward.
- Page refresh.
- Direct URL access.
- Bookmarkable pages.
- Query parameter persistence.

Important authenticated pages should reload their data safely after a browser refresh.

Do not rely exclusively on in-memory component state for critical information.

---

## 19. Route Security Considerations

- Protect authenticated routes.
- Validate user roles.
- Avoid exposing administrative pages to unauthorized users.
- Do not rely on frontend guards as security boundaries.
- Validate resource access on the backend.
- Avoid unsafe redirect destinations.
- Handle expired sessions.
- Do not expose sensitive information through URL parameters.

All resource-level authorization must be implemented in Django REST Framework.

---

## 20. Testing Strategy

Test the following:

### Authentication

- Unauthenticated users are redirected.
- Authenticated users can access protected pages.
- Guest users cannot access guest-only pages after login.

### Authorization

- Customers cannot access provider-only navigation.
- Providers cannot access admin routes.
- Admin routes require appropriate permissions.

### Navigation

- Route parameters work.
- Query parameters work.
- Browser back and forward work.
- Direct URL access works.
- Unknown routes show the not-found page.

### Booking Flow

- Customer can navigate through booking steps.
- Invalid or unavailable slots are handled.
- Booking confirmation redirects correctly.
- Refreshing booking details loads the correct data.

---

## 21. Implementation Checklist

- [ ] Root routes configured.
- [ ] Feature routes created.
- [ ] Lazy loading configured.
- [ ] Authentication guard implemented.
- [ ] Guest guard implemented.
- [ ] Role guard implemented.
- [ ] Public layout configured.
- [ ] Customer layout configured.
- [ ] Provider layout configured.
- [ ] Admin layout configured.
- [ ] Route parameters handled.
- [ ] Query parameters handled.
- [ ] Unauthorized page created.
- [ ] Not-found page created.
- [ ] Authentication redirects implemented.
- [ ] Booking navigation tested.
- [ ] Backend authorization verified.

---

## 22. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/state-management.md`
- `technical/frontend/authentication.md`
- `technical/frontend/api-integration.md`
- `technical/backend/authentication-and-authorization.md`
- `technical/backend/api-standards.md`
- `technical/backend/booking-and-availability-logic.md`