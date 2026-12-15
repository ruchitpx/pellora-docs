# Pellora Frontend Documentation

## 1. Overview

The Pellora frontend is a web application built using **Angular and TypeScript**.

It provides interfaces for:

- Customers to discover services and book appointments.
- Providers to manage businesses, services, staff, and bookings.
- Administrators to manage and monitor the platform.

The frontend communicates with the Pellora backend through REST APIs.

### Technology Stack

| Technology | Purpose |
|---|---|
| Angular | Frontend framework |
| TypeScript | Programming language |
| HTML5 | Application structure |
| SCSS | Styling |
| Angular Router | Application navigation |
| Angular Signals | Reactive state management |
| RxJS | Asynchronous operations |
| Angular HttpClient | API communication |
| Angular Reactive Forms | Form management |
| Angular CLI | Development and build tooling |
| Angular Material | UI component library |
| Jest or Vitest | Unit testing |
| Playwright | End-to-end testing |

Use compatible versions of Angular and its tooling, and keep dependency versions controlled.

---

## 2. Frontend Responsibilities

The frontend is responsible for:

- Displaying application interfaces.
- Managing user interactions.
- Form validation.
- Authentication interface and token handling.
- API communication.
- Displaying booking availability.
- Managing frontend navigation.
- Showing loading and error states.
- Responsive layouts.
- Role-based navigation and UI visibility.
- Accessibility and usability.

Business-critical validation and authorization must always be enforced by the backend.

---

## 3. Application Types

Pellora will initially use one Angular web application with separate feature areas.

| Application Area | Description |
|---|---|
| Customer | Service discovery and booking |
| Provider | Business and booking management |
| Admin | Platform administration |
| Authentication | Registration, login, password recovery |
| Public | Landing pages and public business profiles |

These areas can share common components, services, and infrastructure.

---

## 4. Frontend Architecture

Use a feature-based architecture with standalone Angular components.

```mermaid
flowchart TD
    APP["Angular Application"]
    CORE["Core Module / Services"]
    SHARED["Shared Components"]
    FEATURES["Feature Areas"]
    API["API Services"]
    ROUTER["Angular Router"]

    APP --> CORE
    APP --> SHARED
    APP --> FEATURES
    APP --> ROUTER
    FEATURES --> API
    API --> BACKEND["Django REST API"]
```

### Architecture Principles

- Organize code by business feature.
- Use standalone components.
- Lazy-load feature routes.
- Keep API communication inside services.
- Use Angular Signals for local and shared reactive state where appropriate.
- Use RxJS for asynchronous streams and HTTP operations.
- Keep components focused on presentation and interaction.
- Avoid duplicating backend business rules.
- Reuse common UI components.

---

## 5. Recommended Project Structure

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
│   ├── assets/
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

The structure may evolve as the application grows.

---

## 6. Frontend Feature Areas

### 6.1 Authentication

Features:

- Customer registration.
- Provider registration.
- Login.
- Logout.
- Access token handling.
- Token refresh.
- Password reset.
- Email verification.
- Protected routes.

### 6.2 Customer

Features:

- Home page.
- Search businesses.
- Browse categories.
- View business profiles.
- View services.
- Select service and provider.
- Check availability.
- Create bookings.
- View booking history.
- Cancel bookings.
- Manage customer profile.

### 6.3 Provider

Features:

- Provider dashboard.
- Business profile management.
- Location management.
- Service management.
- Staff management.
- Working hours.
- Availability management.
- Booking calendar.
- Booking confirmation.
- Booking cancellation.
- Customer information.
- Reviews.

### 6.4 Admin

Features:

- Admin dashboard.
- User management.
- Business management.
- Provider management.
- Category management.
- Booking monitoring.
- Review moderation.
- Platform configuration.

### 6.5 Shared Features

- Notifications.
- Search.
- Filters.
- Pagination.
- File uploads.
- Profile management.
- Error handling.

---

## 7. Routing Strategy

Use Angular Router with lazy-loaded feature routes.

Suggested route structure:

```text
/
├── home
├── search
├── businesses/:slug
├── categories
│
├── auth/
│   ├── login
│   ├── register
│   └── forgot-password
│
├── customer/
│   ├── dashboard
│   ├── bookings
│   └── profile
│
├── provider/
│   ├── dashboard
│   ├── business
│   ├── services
│   ├── staff
│   ├── availability
│   └── bookings
│
└── admin/
    ├── dashboard
    ├── users
    ├── businesses
    └── bookings
```

### Route Protection

Use:

- Authentication guards.
- Role-based route guards.
- Permission-aware navigation.

Route guards improve navigation and user experience, but backend authorization remains mandatory.

---

## 8. State Management

Start with Angular Signals and RxJS.

Use Signals for:

- Current user state.
- UI state.
- Selected filters.
- Dashboard summaries.
- Component-level state.

Use RxJS for:

- HTTP requests.
- Search streams.
- Debouncing.
- Asynchronous event streams.
- Combining API responses.

Introduce NgRx only if application complexity justifies a dedicated state management solution.

Avoid unnecessary global state.

---

## 9. API Integration

The Angular application communicates with the Django REST API.

Example:

```text
Angular Application
       |
       v
Angular API Services
       |
       v
Angular HttpClient
       |
       v
Django REST API
       |
       v
PostgreSQL
```

API integration must follow:

`technical/backend/api-standards.md`

Recommended frontend API services:

- AuthService
- UserService
- BusinessService
- ServiceCatalogService
- BookingService
- AvailabilityService
- NotificationService
- ReviewService

Use environment configuration for API base URLs.

---

## 10. Authentication and Authorization

The frontend should support the backend JWT authentication system.

Responsibilities include:

- Login and registration forms.
- Secure token lifecycle management.
- Authentication state.
- HTTP authorization headers.
- Token refresh handling.
- Logout.
- Protected navigation.

Prefer secure, HttpOnly cookie-based refresh-token handling when supported by the backend architecture. Avoid storing long-lived sensitive tokens in local storage.

The backend must validate every protected request.

---

## 11. UI and Design System

Use Angular Material as the initial UI component library.

Create reusable components for:

- Buttons.
- Inputs.
- Select fields.
- Date pickers.
- Dialogs.
- Cards.
- Tables.
- Navigation.
- Alerts.
- Loading indicators.
- Empty states.

Maintain consistent:

- Colors.
- Typography.
- Spacing.
- Border radius.
- Component behavior.
- Responsive layouts.

Custom Pellora branding should be maintained through shared design tokens and SCSS variables.

---

## 12. Responsive Design

The web application must support:

- Desktop.
- Laptop.
- Tablet.
- Mobile browsers.

Prioritize mobile-friendly customer booking flows.

Provider dashboards should support desktop layouts while remaining usable on smaller screens.

Use responsive CSS layouts and test important workflows across viewport sizes.

---

## 13. Form Handling

Use Angular Reactive Forms.

Forms should support:

- Required-field validation.
- Email validation.
- Phone validation.
- Numeric validation.
- Date and time validation.
- Conditional fields.
- Server-side validation errors.
- Accessible error messages.

Frontend validation improves usability but does not replace backend validation.

---

## 14. Error Handling

Handle common API and application errors:

- Network failures.
- Unauthorized requests.
- Forbidden requests.
- Validation errors.
- Booking conflicts.
- Not-found responses.
- Server errors.
- Expired sessions.

Use centralized HTTP interceptors and reusable error display components.

Follow:

`technical/backend/error-handling-and-logging.md`

---

## 15. Testing Strategy

Use:

| Tool | Purpose |
|---|---|
| Jest or Vitest | Unit testing |
| Angular testing utilities | Component and service testing |
| Playwright | End-to-end testing |

Important test areas:

- Authentication.
- Route guards.
- Form validation.
- API services.
- Business discovery.
- Booking workflow.
- Provider dashboard.
- Role-based navigation.
- Responsive layouts.

Use the test runner supported by the selected Angular version and project configuration.

---

## 16. Environment Configuration

Maintain separate configurations for:

- Development.
- Staging.
- Production.

Example:

```text
src/
└── environments/
    ├── environment.ts
    ├── environment.development.ts
    └── environment.production.ts
```

Example configuration:

```typescript
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8000/api/v1'
};
```

Production configuration must use the production API endpoint.

Never place secret API keys or private credentials in frontend environment files. Browser-delivered configuration is publicly accessible.

---

## 17. Performance Optimization

Recommended practices:

- Lazy-load feature routes.
- Use optimized production builds.
- Optimize images.
- Avoid unnecessary subscriptions.
- Use Signals appropriately.
- Use `OnPush` change detection where appropriate.
- Track list items efficiently.
- Implement pagination.
- Avoid unnecessary API requests.
- Use caching carefully.
- Monitor frontend bundle sizes.

---

## 18. Accessibility

Follow accessibility best practices:

- Semantic HTML.
- Keyboard navigation.
- Visible focus indicators.
- Accessible form labels.
- Screen-reader-friendly messages.
- Sufficient color contrast.
- Appropriate ARIA attributes.
- Accessible dialogs and menus.

Aim for WCAG 2.2 AA compliance as the product matures.

---

## 19. Development Workflow

Recommended development process:

1. Pull the latest frontend code.
2. Install dependencies.
3. Start the Angular development server.
4. Review backend API documentation.
5. Implement the feature.
6. Integrate API services.
7. Add validation and error handling.
8. Write tests.
9. Run linting and production builds.
10. Commit changes.
11. Create a pull request.

---

## 20. Build and Deployment

Development:

```bash
ng serve
```

Production build:

```bash
ng build --configuration production
```

The production build generates static application assets that can be hosted using a web server or static hosting provider.

Configure the hosting server to support Angular client-side routing.

Deployment must use HTTPS and the correct backend API endpoint.

---

## 21. Frontend Development Priorities

### Phase 1: Foundation

- Angular project setup.
- Routing.
- Shared layout.
- Design system.
- API integration.
- Authentication.

### Phase 2: Customer Experience

- Home page.
- Business discovery.
- Business details.
- Service selection.
- Availability.
- Booking creation.
- Customer dashboard.

### Phase 3: Provider Dashboard

- Business management.
- Service management.
- Staff management.
- Availability management.
- Booking management.

### Phase 4: Administration

- Admin dashboard.
- User management.
- Business moderation.
- Platform monitoring.

### Phase 5: Optimization

- Responsive improvements.
- Accessibility.
- Performance.
- Automated testing.
- Production deployment.

---

## 22. Related Documentation

- `technical/README.md`
- `technical/architecture/system-architecture.md`
- `technical/architecture/application-architecture.md`
- `technical/backend/api-standards.md`
- `technical/backend/authentication-and-authorization.md`
- `technical/backend/booking-and-availability-logic.md`
- `technical/backend/api-documentation.md`
- `technical/frontend/` (frontend documentation)