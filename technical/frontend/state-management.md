# Frontend State Management

## 1. Purpose

This document defines the state management strategy for the Pellora Angular application.

State management controls how application data is stored, updated, shared, and synchronized between components and backend APIs.

Pellora needs state management for:

- Authentication and user information.
- Customer profile.
- Business and service information.
- Search filters and results.
- Booking workflows.
- Provider dashboard data.
- Availability and calendar information.
- Notifications.
- Admin dashboard data.

The primary goal is to keep state predictable, maintainable, and easy to test.

---

## 2. State Management Technology

Use Angular's built-in state management capabilities initially.

| Technology | Purpose |
|---|---|
| Angular Signals | Reactive local and shared state |
| RxJS | Asynchronous streams and API operations |
| Angular Services | Shared state and business logic |
| HttpClient | Backend API communication |
| NgRx Signal Store | Optional structured state management |
| NgRx Store | Optional complex application-wide state |

Do not introduce a large state management library before the application requires it.

---

## 3. State Categories

Organize application state into the following categories.

### 3.1 Local Component State

State used by a single component.

Examples:

- Dropdown visibility.
- Selected tab.
- Modal visibility.
- Temporary form values.
- Expand and collapse state.

Use Angular Signals for local reactive state.

Example:

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-service-filter',
  templateUrl: './service-filter.component.html'
})
export class ServiceFilterComponent {
  readonly isOpen = signal(false);

  toggle(): void {
    this.isOpen.update(value => !value);
  }
}
```

### 3.2 Feature State

State shared by components within a feature.

Examples:

- Booking filters.
- Selected booking.
- Search results.
- Provider service list.
- Availability calendar data.

Use feature-level services with Signals and RxJS.

### 3.3 Application State

State shared across multiple application features.

Examples:

- Current authenticated user.
- Authentication status.
- User permissions.
- Global loading state.
- Application configuration.

Use services provided at the application root.

### 3.4 Server State

Data received from the Django REST API.

Examples:

- Business details.
- Services.
- Bookings.
- Staff.
- Availability.
- Reviews.

Server state must be treated as backend-owned data.

The frontend may cache server responses, but the backend remains the source of truth.

---

## 4. Recommended Architecture

```text
src/app/
├── core/
│   ├── auth/
│   │   ├── auth-state.service.ts
│   │   └── auth.service.ts
│   │
│   ├── state/
│   │   └── app-state.service.ts
│   │
│   └── services/
│
└── features/
    ├── bookings/
    │   └── services/
    │       └── booking-state.service.ts
    │
    ├── businesses/
    │   └── services/
    │       └── business-state.service.ts
    │
    ├── availability/
    │   └── services/
    │       └── availability-state.service.ts
    │
    ├── search/
    │   └── services/
    │       └── search-state.service.ts
    │
    └── provider/
        └── services/
            └── provider-dashboard-state.service.ts
```

Keep state close to the feature that owns it.

Avoid creating one large global state service containing unrelated application data.

---

## 5. Angular Signals

Angular Signals provide reactive state management.

Use Signals for:

- Current user state.
- Loading indicators.
- Selected filters.
- Selected business.
- Selected service.
- Booking workflow state.
- UI preferences.
- Derived values.

Example:

```typescript
import { Injectable, computed, signal } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class AppStateService {
  readonly isLoading = signal(false);

  readonly currentPage = signal(1);

  readonly hasMorePages = signal(false);

  readonly isInitialLoading = computed(
    () => this.isLoading() && this.currentPage() === 1
  );
}
```

Use read-only signals when exposing state to other components.

Prefer updating state through service methods rather than allowing unrelated components to modify shared state directly.

---

## 6. RxJS

Use RxJS for asynchronous and stream-based operations.

Examples:

- HTTP requests.
- Search input debounce.
- Route parameter changes.
- Combining multiple API responses.
- Cancellation of outdated requests.
- Real-time event streams.

Example:

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class BookingService {
  private readonly http = inject(HttpClient);

  getBookings(): Observable<Booking[]> {
    return this.http.get<Booking[]>('/api/v1/bookings/');
  }
}
```

Use Signals and RxJS together where appropriate.

For example, convert an observable into a signal when a component needs signal-based rendering.

---

## 7. Authentication State

Authentication state should be managed centrally.

Recommended structure:

```text
core/auth/
├── auth.service.ts
├── auth-state.service.ts
├── auth.interceptor.ts
└── auth.models.ts
```

Authentication state may contain:

- Authentication status.
- Current user.
- User roles.
- User permissions.
- Session initialization status.

Example:

```typescript
import { Injectable, computed, signal } from '@angular/core';

export interface CurrentUser {
  id: number;
  email: string;
  role: string;
}

@Injectable({
  providedIn: 'root'
})
export class AuthStateService {
  private readonly user = signal<CurrentUser | null>(null);

  readonly currentUser = this.user.asReadonly();

  readonly isAuthenticated = computed(
    () => this.user() !== null
  );

  setUser(user: CurrentUser | null): void {
    this.user.set(user);
  }

  clearUser(): void {
    this.user.set(null);
  }
}
```

The actual user model must match the backend API contract.

Do not treat frontend authentication state as proof of authorization. The backend must verify every protected request.

---

## 8. Booking Workflow State

Booking state is important because the customer moves through multiple steps.

Suggested booking workflow:

```text
booking-state.service.ts
```

State may contain:

- Selected business.
- Selected service.
- Selected staff member.
- Booking location.
- Selected date.
- Selected time slot.
- Customer notes.
- Booking summary.

Example:

```typescript
import { Injectable, computed, signal } from '@angular/core';

@Injectable()
export class BookingStateService {
  readonly selectedBusinessId = signal<number | null>(null);

  readonly selectedServiceId = signal<number | null>(null);

  readonly selectedStaffId = signal<number | null>(null);

  readonly selectedDate = signal<string | null>(null);

  readonly selectedTime = signal<string | null>(null);

  readonly canContinue = computed(
    () =>
      this.selectedBusinessId() !== null &&
      this.selectedServiceId() !== null &&
      this.selectedDate() !== null &&
      this.selectedTime() !== null
  );

  reset(): void {
    this.selectedBusinessId.set(null);
    this.selectedServiceId.set(null);
    this.selectedStaffId.set(null);
    this.selectedDate.set(null);
    this.selectedTime.set(null);
  }
}
```

Provide this service at the booking workflow component or route level if the state should exist only during that workflow.

Do not store sensitive customer information unnecessarily.

Before final booking submission, the backend must revalidate:

- Service availability.
- Staff availability.
- Booking duration.
- Business working hours.
- Existing bookings.
- Pricing.
- Booking location rules.

The frontend must not assume that a previously selected time slot is still available.

---

## 9. Search State

Search state should support:

- Search keywords.
- Service category.
- Location.
- Date.
- Price range.
- Rating.
- Service type.
- Pagination.
- Sorting.

Example:

```typescript
import { Injectable, signal } from '@angular/core';

@Injectable()
export class SearchStateService {
  readonly query = signal('');

  readonly categoryId = signal<number | null>(null);

  readonly location = signal('');

  readonly page = signal(1);

  readonly ordering = signal('relevance');

  reset(): void {
    this.query.set('');
    this.categoryId.set(null);
    this.location.set('');
    this.page.set(1);
    this.ordering.set('relevance');
  }
}
```

For shareable search results, synchronize important filters with URL query parameters.

Avoid maintaining separate conflicting copies of the same filter state.

---

## 10. Provider Dashboard State

Provider dashboard state may include:

- Business information.
- Booking summaries.
- Upcoming appointments.
- Staff information.
- Service information.
- Availability information.
- Revenue summaries, when supported.

Keep dashboard-specific state inside the provider feature.

Avoid loading all provider data into the global application state.

Load dashboard data through dedicated API services.

---

## 11. Server Data and Caching

Use a clear strategy for server data.

| Data | Recommended handling |
|---|---|
| Current user | Shared authentication state |
| Business details | Feature-level state or short-lived cache |
| Service catalogue | Feature-level state or cache |
| Search results | URL filters and feature state |
| Booking list | Load from API with pagination |
| Availability | Short-lived cache |
| Booking confirmation | Fetch authoritative API response |
| Notifications | API-backed state with refresh or real-time updates |

Important rules:

1. Do not assume cached data is always current.
2. Refresh data after important mutations.
3. Clear user-specific state on logout.
4. Avoid storing sensitive data in browser storage.
5. Never use cached availability as final booking confirmation.

---

## 12. State Persistence

Persist only state that needs to survive a page refresh or application restart.

Possible examples:

- Non-sensitive UI preferences.
- Search preferences.
- Selected language.
- Theme preference.

Avoid persisting:

- Passwords.
- Access tokens in local storage.
- Sensitive personal information.
- Payment credentials.
- Temporary booking data beyond its useful lifetime.

Authentication token storage should follow the security strategy documented in `authentication.md`.

For booking workflows, prefer route parameters or carefully scoped temporary state. Revalidate all data with the backend when the workflow resumes.

---

## 13. State Reset Rules

Reset state when its lifecycle ends.

| Event | State action |
|---|---|
| User logs out | Clear user-specific state |
| Booking completes | Clear temporary booking workflow state |
| Booking is cancelled | Refresh relevant booking data |
| Search filters reset | Restore default filters |
| Business changes | Clear business-dependent state |
| Session expires | Clear authentication state |
| Provider switches business | Reload business-specific data |

State reset logic should be centralized where practical.

---

## 14. Error and Loading State

Each feature should manage its own loading and error state.

Example:

```typescript
import { Injectable, signal } from '@angular/core';

@Injectable()
export class BookingListStateService {
  readonly isLoading = signal(false);

  readonly errorMessage = signal<string | null>(null);

  setLoading(value: boolean): void {
    this.isLoading.set(value);
  }

  setError(message: string | null): void {
    this.errorMessage.set(message);
  }
}
```

Avoid using one global loading flag for unrelated API requests.

A dashboard loading operation should not block an unrelated navigation action.

---

## 15. When to Introduce NgRx

Start with Angular Signals, services, and RxJS.

Consider NgRx Signal Store or NgRx Store when:

- Multiple features share complex state.
- State transitions need consistent centralized rules.
- State debugging becomes difficult.
- Many components depend on the same data.
- Complex asynchronous workflows need coordination.
- The team needs standardized state architecture.

Do not introduce NgRx simply because the application has many pages.

Choose the smallest solution that keeps state understandable.

---

## 16. Testing Strategy

Test state services independently.

### Authentication State

- User can be set.
- User can be cleared.
- Authentication status updates correctly.
- Logout clears user-specific state.

### Booking State

- Selected business is stored.
- Selected service is stored.
- Selected date and time are stored.
- Continue eligibility is calculated correctly.
- Reset clears temporary state.

### Search State

- Filters update correctly.
- Pagination resets when appropriate.
- Reset restores default values.

### Server State

- Loading state updates.
- API errors are handled.
- Successful responses update feature state.
- Failed requests do not leave stale loading indicators.

---

## 17. State Management Rules

Follow these development rules:

1. Prefer Angular Signals for synchronous reactive state.
2. Use RxJS for asynchronous streams and HTTP operations.
3. Keep state close to its owning feature.
4. Use root-level services only for genuinely shared state.
5. Keep API communication separate from state management.
6. Do not duplicate the same state across unrelated services.
7. Keep backend-owned data authoritative.
8. Clear sensitive or user-specific state when appropriate.
9. Avoid unnecessary browser storage persistence.
10. Introduce NgRx only when complexity justifies it.

---

## 18. Implementation Checklist

- [ ] Application state service created.
- [ ] Authentication state service created.
- [ ] Feature-level state services created.
- [ ] Booking workflow state implemented.
- [ ] Search state implemented.
- [ ] Provider dashboard state implemented.
- [ ] Loading and error states implemented.
- [ ] State reset rules implemented.
- [ ] URL query parameter synchronization implemented.
- [ ] Sensitive state persistence avoided.
- [ ] State services tested.
- [ ] Server data refresh rules documented.

---

## 19. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/routing-and-navigation.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/authentication.md`
- `technical/frontend/booking-workflow.md`
- `technical/backend/api-standards.md`
- `technical/backend/booking-and-availability-logic.md`