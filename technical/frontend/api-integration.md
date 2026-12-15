# Frontend API Integration

## 1. Purpose

This document defines how the Pellora Angular frontend communicates with the Django REST Framework backend.

The Angular application uses REST APIs to:

- Register and authenticate users.
- Retrieve businesses and services.
- Search for providers.
- Retrieve availability.
- Create and manage bookings.
- Manage customer profiles.
- Manage provider businesses.
- Manage services, staff, and schedules.
- Retrieve notifications.
- Support administrative operations.

The backend is the central source of truth for application data and business rules.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Angular | Frontend framework |
| TypeScript | Application language |
| Angular HttpClient | HTTP communication |
| RxJS | Asynchronous operations |
| Angular Interceptors | Authentication and error handling |
| Angular Services | API integration layer |
| Django REST Framework | Backend REST API |
| JWT | API authentication |
| OpenAPI | API contract and documentation |

---

## 3. API Architecture

The frontend must communicate with the backend through a centralized API integration layer.

```mermaid
flowchart TD
    A["Angular Components"] --> B["Feature Services"]
    B --> C["API Services"]
    C --> D["Angular HttpClient"]
    D --> E["HTTP Interceptors"]
    E --> F["Django REST API"]
    F --> G["Business Logic"]
    G --> H["PostgreSQL"]
```

### Responsibilities

| Layer | Responsibility |
|---|---|
| Components | Display data and handle user interactions |
| Feature services | Manage feature-specific operations |
| API services | Define backend API requests |
| HttpClient | Execute HTTP requests |
| Interceptors | Add headers and process common errors |
| Backend | Validate requests and execute business logic |

Components should not contain direct HTTP request logic.

---

## 4. API Base URL Configuration

Use Angular environment configuration to define the backend API URL.

Example:

```typescript
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8000/api/v1'
};
```

Production example:

```typescript
export const environment = {
  production: true,
  apiBaseUrl: 'https://api.example.com/api/v1'
};
```

The production domain is a placeholder and must be replaced with the actual deployment domain.

Never hardcode API URLs throughout feature services.

### Recommended Structure

```text
src/
└── environments/
    ├── environment.ts
    └── environment.development.ts
```

Configure environment replacement through Angular CLI build configurations.

---

## 5. Central API Configuration

Create a centralized API configuration.

File:

```text
src/app/core/config/api.config.ts
```

Example:

```typescript
import { InjectionToken } from '@angular/core';
import { environment } from '../../../environments/environment';

export const API_BASE_URL = new InjectionToken<string>(
  'API_BASE_URL',
  {
    providedIn: 'root',
    factory: () => environment.apiBaseUrl
  }
);
```

Services can inject this token instead of depending directly on environment files.

---

## 6. API Service Structure

Organize API services by feature.

```text
src/app/
├── core/
│   ├── config/
│   │   └── api.config.ts
│   ├── interceptors/
│   │   ├── auth.interceptor.ts
│   │   └── error.interceptor.ts
│   └── services/
│       └── api-client.service.ts
│
└── features/
    ├── auth/
    │   └── services/
    │       └── auth-api.service.ts
    ├── businesses/
    │   └── services/
    │       └── business-api.service.ts
    ├── bookings/
    │   └── services/
    │       └── booking-api.service.ts
    ├── availability/
    │   └── services/
    │       └── availability-api.service.ts
    ├── services/
    │   └── services/
    │       └── service-api.service.ts
    └── profile/
        └── services/
            └── profile-api.service.ts
```

Keep API services focused on HTTP communication.

Feature state management and UI behavior should remain separate.

---

## 7. Central HTTP Client

Angular's `HttpClient` should be used for API requests.

Example:

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { API_BASE_URL } from '../config/api.config';

@Injectable({
  providedIn: 'root'
})
export class ApiClientService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = inject(API_BASE_URL);

  get<T>(endpoint: string) {
    return this.http.get<T>(
      `${this.baseUrl}${endpoint}`
    );
  }

  post<T>(endpoint: string, body: unknown) {
    return this.http.post<T>(
      `${this.baseUrl}${endpoint}`,
      body
    );
  }

  put<T>(endpoint: string, body: unknown) {
    return this.http.put<T>(
      `${this.baseUrl}${endpoint}`,
      body
    );
  }

  patch<T>(endpoint: string, body: unknown) {
    return this.http.patch<T>(
      `${this.baseUrl}${endpoint}`,
      body
    );
  }

  delete<T>(endpoint: string) {
    return this.http.delete<T>(
      `${this.baseUrl}${endpoint}`
    );
  }
}
```

This service is optional. Feature services may inject `HttpClient` directly when that is simpler.

Avoid building an unnecessarily complex wrapper around Angular HttpClient.

---

## 8. API Endpoint Standards

All API endpoints should use the versioned API prefix.

Base URL:

```text
/api/v1/
```

Recommended endpoint organization:

| Feature | Endpoint |
|---|---|
| Authentication | `/api/v1/auth/` |
| Users | `/api/v1/users/` |
| Businesses | `/api/v1/businesses/` |
| Locations | `/api/v1/locations/` |
| Services | `/api/v1/services/` |
| Staff | `/api/v1/staff/` |
| Availability | `/api/v1/availability/` |
| Bookings | `/api/v1/bookings/` |
| Reviews | `/api/v1/reviews/` |
| Notifications | `/api/v1/notifications/` |

The frontend must follow the actual endpoint contract implemented by the backend.

---

## 9. TypeScript API Models

Define TypeScript interfaces for API request and response data.

Recommended structure:

```text
features/
└── bookings/
    └── models/
        ├── booking.model.ts
        ├── booking-request.model.ts
        └── booking-response.model.ts
```

Example booking model:

```typescript
export type BookingStatus =
  | 'requested'
  | 'confirmed'
  | 'completed'
  | 'cancelled'
  | 'no_show';

export type BookingLocationType =
  | 'at_provider'
  | 'at_customer_home'
  | 'at_event_venue';

export interface Booking {
  id: number;
  serviceId: number;
  businessId: number;
  staffId: number | null;
  bookingDate: string;
  startTime: string;
  endTime: string;
  status: BookingStatus;
  locationType: BookingLocationType;
}
```

Example request:

```typescript
export interface CreateBookingRequest {
  businessId: number;
  serviceId: number;
  staffId?: number;
  bookingDate: string;
  startTime: string;
  locationType: BookingLocationType;
  customerNotes?: string;
}
```

Important:

- Match field names to the actual API contract.
- Use consistent date and time representations.
- Avoid using `any`.
- Use `unknown` when the response type is not yet known.
- Separate request and response models when their structures differ.

If the backend uses snake_case and the frontend uses camelCase, agree on a consistent API serialization strategy. Do not silently assume automatic conversion.

---

## 10. Authentication Integration

Authentication requests should be handled by a dedicated API service.

Example:

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { API_BASE_URL } from '../../../core/config/api.config';

@Injectable({
  providedIn: 'root'
})
export class AuthApiService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = inject(API_BASE_URL);

  login(payload: {
    email: string;
    password: string;
  }) {
    return this.http.post(
      `${this.baseUrl}/auth/login/`,
      payload
    );
  }

  register(payload: {
    email: string;
    password: string;
  }) {
    return this.http.post(
      `${this.baseUrl}/auth/register/`,
      payload
    );
  }

  refreshToken() {
    return this.http.post(
      `${this.baseUrl}/auth/token/refresh/`,
      {}
    );
  }
}
```

The endpoint paths and payloads must match the backend implementation.

Authentication state should be updated after successful authentication.

See:

`technical/frontend/authentication.md`

---

## 11. HTTP Interceptors

Use interceptors for cross-cutting HTTP behavior.

Recommended interceptors:

```text
core/interceptors/
├── auth.interceptor.ts
├── error.interceptor.ts
└── loading.interceptor.ts
```

### 11.1 Authentication Interceptor

Responsibilities:

- Attach authentication credentials when required.
- Avoid adding credentials to unrelated external requests.
- Handle authentication-related responses through the agreed refresh strategy.

For bearer-token authentication:

```typescript
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthTokenService } from '../auth/auth-token.service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const tokenService = inject(AuthTokenService);
  const token = tokenService.getAccessToken();

  if (!token || !req.url.startsWith(tokenService.apiBaseUrl)) {
    return next(req);
  }

  const authenticatedRequest = req.clone({
    setHeaders: {
      Authorization: `Bearer ${token}`
    }
  });

  return next(authenticatedRequest);
};
```

The token storage implementation must follow the security decisions in the authentication documentation.

If using secure HttpOnly cookies instead of bearer tokens, configure credential handling and CSRF protection appropriately. Do not expose HttpOnly cookies to JavaScript.

### 11.2 Error Interceptor

Responsibilities:

- Handle common HTTP errors.
- Detect expired authentication.
- Handle server errors.
- Normalize API error responses.
- Avoid displaying duplicate error notifications.

Feature-specific validation errors should still be handled by the relevant feature.

### 11.3 Loading Interceptor

A loading interceptor may track active requests for global loading indicators.

Avoid showing a global loading screen for every background request.

---

## 12. HTTP Methods

Use HTTP methods according to REST conventions.

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or execute defined actions |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

Example:

```typescript
getBookings() {
  return this.http.get<Booking[]>(
    `${this.baseUrl}/bookings/`
  );
}

createBooking(payload: CreateBookingRequest) {
  return this.http.post<Booking>(
    `${this.baseUrl}/bookings/`,
    payload
  );
}
```

---

## 13. Booking API Integration

Booking APIs are central to Pellora.

Recommended operations:

| Operation | Method | Endpoint |
|---|---|---|
| List bookings | GET | `/bookings/` |
| Retrieve booking | GET | `/bookings/{id}/` |
| Create booking | POST | `/bookings/` |
| Cancel booking | POST or PATCH | Backend-defined cancellation endpoint |
| Reschedule booking | PATCH or POST | Backend-defined rescheduling endpoint |

Availability endpoints:

| Operation | Method | Endpoint |
|---|---|---|
| Retrieve available dates | GET | `/availability/dates/` |
| Retrieve available slots | GET | `/availability/slots/` |
| Retrieve staff availability | GET | `/availability/staff/` |

These are proposed endpoint conventions, not a substitute for the backend API specification.

### Booking Integration Rules

1. Retrieve availability from the backend.
2. Display available time slots.
3. Submit the selected booking details.
4. Handle validation and conflict responses.
5. Display the authoritative booking response.
6. Refresh relevant booking data.

Never assume that a time slot remains available between retrieval and booking submission.

The backend must perform the final availability validation and prevent overlapping bookings.

---

## 14. Pagination, Filtering, and Sorting

Support backend pagination for large datasets.

Example request:

```text
GET /api/v1/bookings/?page=1&page_size=20&status=confirmed
```

Example response:

```json
{
  "count": 100,
  "next": "https://api.example.com/api/v1/bookings/?page=2",
  "previous": null,
  "results": []
}
```

The actual response format must match the pagination configuration in Django REST Framework.

Frontend responsibilities:

- Track the current page.
- Display total records when provided.
- Handle next and previous pages.
- Preserve relevant filters.
- Reset pagination when filters change.
- Avoid loading duplicate records.

---

## 15. Date and Time Handling

Pellora supports bookings across different business locations.

Follow these rules:

- Store timestamps in UTC on the backend.
- Use the business timezone for business operating hours and appointment display.
- Use ISO 8601 date and time formats.
- Preserve timezone offsets where timestamps represent actual moments.
- Avoid parsing date-only values as UTC timestamps without an explicit conversion strategy.
- Do not rely on the browser timezone for business availability calculations.

Example date:

```text
2026-12-15
```

Example UTC timestamp:

```text
2026-12-15T10:30:00Z
```

The frontend should display the appointment using the relevant business timezone.

---

## 16. File Upload Integration

Use `FormData` for file uploads.

Example:

```typescript
uploadBusinessImage(file: File) {
  const formData = new FormData();

  formData.append('image', file);

  return this.http.post(
    `${this.baseUrl}/businesses/images/`,
    formData
  );
}
```

Do not manually set the multipart `Content-Type` header. The browser must generate the correct boundary.

Validate file size and type in the frontend for usability.

The backend must independently validate uploaded files.

---

## 17. API Error Handling

Common HTTP status codes:

| Status | Meaning | Frontend behavior |
|---|---|---|
| 400 | Bad request | Display validation errors |
| 401 | Unauthorized | Handle authentication |
| 403 | Forbidden | Display access-denied message |
| 404 | Not found | Display missing-resource message |
| 409 | Conflict | Display booking conflict message |
| 422 | Validation error, if used | Display field errors |
| 429 | Too many requests | Display retry guidance |
| 500 | Server error | Display generic error |
| 503 | Service unavailable | Display temporary failure message |

Django REST Framework commonly uses 400 for serializer validation errors. The frontend must follow the actual backend contract rather than assume every validation failure returns 422.

See:

`technical/frontend/error-handling.md`

---

## 18. Request Cancellation and Duplicate Requests

Use RxJS operators where appropriate.

Examples:

- `switchMap` for search requests.
- `debounceTime` for search input.
- `distinctUntilChanged` for repeated values.
- `takeUntilDestroyed` for component lifecycle management.

Avoid sending duplicate requests when the user rapidly changes filters.

Prevent accidental repeated booking submissions by disabling the submit action while a request is in progress.

For important write operations, consider idempotency keys where supported by the backend.

---

## 19. API Security

Follow these rules:

- Use HTTPS in production.
- Never expose secrets in Angular environment files.
- Do not store passwords in browser storage.
- Avoid logging authentication tokens.
- Validate user input before submission.
- Do not trust frontend role checks.
- Handle expired sessions safely.
- Protect sensitive operations.
- Configure backend CORS correctly.
- Use CSRF protection when cookie-based authentication requires it.

The backend must enforce authentication, authorization, validation, and business rules.

---

## 20. API Documentation and Contract

The backend should publish an OpenAPI schema using drf-spectacular.

Angular developers should use the API documentation as the authoritative contract.

Recommended workflow:

1. Backend developer implements an endpoint.
2. Backend developer updates serializers and OpenAPI documentation.
3. Frontend developer reviews request and response structures.
4. TypeScript models are created or updated.
5. Angular API service is implemented.
6. Integration tests verify the contract.

Do not independently invent request fields or response structures.

---

## 21. Testing Strategy

Test API services using Angular's HTTP testing utilities.

Test:

### Request Handling

- Correct HTTP method.
- Correct endpoint.
- Correct request body.
- Correct query parameters.
- Correct headers.

### Response Handling

- Successful response.
- Empty response.
- Validation error.
- Unauthorized response.
- Forbidden response.
- Server error.
- Network failure.

### Authentication

- Credentials attached correctly.
- Public requests remain unauthenticated.
- Expired sessions are handled.
- Refresh behavior follows the authentication strategy.

### Booking

- Booking creation succeeds.
- Validation errors are displayed.
- Slot conflicts are handled.
- Duplicate submissions are prevented.
- Booking details are refreshed after creation.

---

## 22. Implementation Checklist

- [ ] API base URL configured.
- [ ] Central API configuration created.
- [ ] HttpClient configured.
- [ ] API services organized by feature.
- [ ] TypeScript API models created.
- [ ] Authentication integration implemented.
- [ ] Authentication interceptor implemented.
- [ ] Error interceptor implemented.
- [ ] Loading behavior implemented.
- [ ] Pagination supported.
- [ ] Filtering and sorting supported.
- [ ] Date and timezone handling implemented.
- [ ] File upload integration implemented.
- [ ] Booking API integration tested.
- [ ] OpenAPI contract reviewed.
- [ ] API security requirements verified.

---

## 23. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/routing-and-navigation.md`
- `technical/frontend/state-management.md`
- `technical/frontend/authentication.md`
- `technical/frontend/error-handling.md`
- `technical/backend/api-standards.md`
- `technical/backend/api-documentation.md`
- `technical/backend/authentication-and-authorization.md`
- `technical/backend/booking-and-availability-logic.md`