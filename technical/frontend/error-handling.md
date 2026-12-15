# Frontend Error Handling

## 1. Purpose

This document defines how the Pellora Angular application handles errors, API failures, validation errors, authentication failures, and unexpected application issues.

The goal is to provide a consistent and user-friendly error-handling experience across:

- Customer-facing pages.
- Customer dashboard.
- Provider dashboard.
- Admin dashboard.
- Booking workflows.
- Authentication.
- API communication.

Error handling should help users understand what happened and what action they can take next.

---

## 2. Error-Handling Principles

Follow these principles:

1. Display understandable messages.
2. Avoid exposing internal technical details.
3. Handle API failures consistently.
4. Preserve user input whenever possible.
5. Provide retry options for recoverable failures.
6. Distinguish validation errors from system errors.
7. Log unexpected errors for debugging.
8. Never silently ignore important failures.
9. Handle expired authentication sessions safely.
10. Avoid displaying duplicate error notifications.

---

## 3. Error Categories

Pellora frontend errors can be divided into the following categories.

| Category | Examples |
|---|---|
| Validation | Invalid email, missing required field |
| Authentication | Invalid credentials, expired token |
| Authorization | User does not have permission |
| Not Found | Business or booking does not exist |
| Conflict | Selected booking slot is unavailable |
| Network | Internet connection unavailable |
| Server | Internal server error |
| Application | Unexpected JavaScript error |
| File Upload | Invalid file or upload failure |
| External Service | Maps or payment integration failure |

Each category should have an appropriate user-facing response.

---

## 4. HTTP Status Code Handling

The frontend should interpret standard HTTP status codes consistently.

| Status | Meaning | Frontend Behavior |
|---|---|---|
| 200 | Successful request | Display response |
| 201 | Resource created | Show success |
| 204 | Successful request without content | Update UI |
| 400 | Invalid request | Display validation or request error |
| 401 | Unauthorized | Handle authentication |
| 403 | Forbidden | Display permission error |
| 404 | Resource not found | Display not-found state |
| 409 | Conflict | Refresh relevant data |
| 422 | Validation error, if used by API | Display field errors |
| 429 | Too many requests | Display rate-limit message |
| 500 | Internal server error | Display generic error |
| 502 | Bad gateway | Display temporary failure |
| 503 | Service unavailable | Offer retry |
| 504 | Gateway timeout | Display timeout message |

The actual mapping must follow the backend API error contract.

---

## 5. Centralized Error Handling Architecture

Use Angular HTTP interceptors and shared error-handling services.

Recommended structure:

```text
src/app/core/
├── interceptors/
│   ├── auth.interceptor.ts
│   └── error.interceptor.ts
│
├── services/
│   ├── error-handler.service.ts
│   ├── notification.service.ts
│   └── logging.service.ts
│
└── models/
    └── api-error.model.ts
```

Responsibilities:

| Component | Responsibility |
|---|---|
| HTTP interceptor | Handle HTTP-level failures |
| Error handler service | Normalize and classify errors |
| Notification service | Display messages |
| Logging service | Record diagnostic information |
| Feature component | Handle feature-specific recovery |

Do not place all error-handling logic inside individual components.

---

## 6. Standard API Error Model

Define a TypeScript interface that matches the backend API error response.

Example:

```typescript
export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, unknown>;
  errors?: Record<string, string[]>;
  requestId?: string;
}
```

Example API response:

```json
{
  "code": "booking_slot_unavailable",
  "message": "The selected time slot is no longer available.",
  "details": {},
  "request_id": "request-123"
}
```

The backend response format is authoritative. Adapt the frontend model to the actual API contract.

---

## 7. HTTP Error Interceptor

Use an HTTP interceptor to catch API-level errors centrally.

Example:

```typescript
import {
  HttpErrorResponse,
  HttpInterceptorFn
} from '@angular/common/http';

import { inject } from '@angular/core';
import { catchError, throwError } from 'rxjs';

import { ErrorHandlerService } from '../services/error-handler.service';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const errorHandler = inject(ErrorHandlerService);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      errorHandler.handleHttpError(error);

      return throwError(() => error);
    })
  );
};
```

Register the interceptor through Angular's HTTP provider configuration.

Important:

- Do not automatically display a global notification for every HTTP failure.
- Some errors should be handled locally.
- Avoid duplicate notifications.
- Preserve the original error so feature services can react appropriately.

---

## 8. Error Handler Service

The error handler service should classify errors and provide appropriate messages.

Example:

```typescript
import { Injectable } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class ErrorHandlerService {

  handleHttpError(error: HttpErrorResponse): void {
    if (error.status === 0) {
      this.handleNetworkError();
      return;
    }

    switch (error.status) {
      case 400:
        this.handleBadRequest(error);
        break;

      case 401:
        this.handleUnauthorized(error);
        break;

      case 403:
        this.handleForbidden();
        break;

      case 404:
        this.handleNotFound();
        break;

      case 409:
        this.handleConflict(error);
        break;

      case 429:
        this.handleRateLimit();
        break;

      case 500:
      case 502:
      case 503:
      case 504:
        this.handleServerError();
        break;

      default:
        this.handleUnknownError();
    }
  }

  private handleNetworkError(): void {
    // Handle unavailable network.
  }

  private handleBadRequest(error: HttpErrorResponse): void {
    // Handle invalid request.
  }

  private handleUnauthorized(error: HttpErrorResponse): void {
    // Coordinate authentication handling.
  }

  private handleForbidden(): void {
    // Handle insufficient permissions.
  }

  private handleNotFound(): void {
    // Handle missing resource.
  }

  private handleConflict(error: HttpErrorResponse): void {
    // Handle booking or resource conflict.
  }

  private handleRateLimit(): void {
    // Handle request throttling.
  }

  private handleServerError(): void {
    // Handle temporary server failure.
  }

  private handleUnknownError(): void {
    // Handle unexpected failures.
  }
}
```

This is a structural example. Connect each method to the appropriate application behavior.

---

## 9. Authentication Errors

Authentication failures require special handling.

### 401 Unauthorized

Possible causes:

- Access token expired.
- Refresh token invalid.
- User session expired.
- Invalid authentication credentials.

Expected behavior:

1. Attempt token refresh when supported.
2. Retry the original request only when safe.
3. If refresh fails, clear the local authentication state.
4. Redirect to login when appropriate.
5. Preserve the intended destination where safe.

Avoid infinite refresh loops.

Do not attempt refresh for the refresh endpoint itself.

### 403 Forbidden

Display a permission message.

Example:

> You do not have permission to perform this action.

Do not automatically log the user out for a 403 response.

---

## 10. Form Validation Errors

Form validation errors should be displayed close to the relevant fields.

Example:

```json
{
  "code": "validation_error",
  "message": "Please correct the highlighted fields.",
  "errors": {
    "email": [
      "Enter a valid email address."
    ],
    "phone": [
      "Phone number is required."
    ]
  }
}
```

Frontend behavior:

- Map backend field names to form controls.
- Display field-specific errors.
- Preserve entered values.
- Display general errors separately.
- Avoid showing the same validation error multiple times.

Angular reactive forms should be used to manage validation state.

See:

`technical/frontend/forms-and-validation.md`

---

## 11. Booking-Specific Errors

Booking workflows require specialized error handling.

| Error | Expected Behavior |
|---|---|
| Slot unavailable | Refresh availability |
| Staff unavailable | Reload staff options |
| Service unavailable | Ask customer to choose another service |
| Business closed | Ask customer to select another date |
| Invalid location | Display location validation |
| Booking conflict | Request another time slot |
| Cancellation not allowed | Explain cancellation restriction |
| Rescheduling not allowed | Explain rescheduling restriction |

### Booking Conflict Recovery

When the backend returns a conflict:

1. Keep the selected business and service.
2. Clear the invalid time slot.
3. Refresh available slots.
4. Display an informative message.
5. Allow the customer to select another time.

Never assume that a previously displayed slot remains available.

---

## 12. Network Errors

Network errors may occur because of:

- No internet connection.
- DNS failure.
- Server unavailable.
- Request timeout.
- Browser connectivity issues.

Recommended message:

> Unable to connect. Please check your internet connection and try again.

Provide retry actions where appropriate.

Do not automatically retry non-idempotent requests unless the API supports safe idempotency.

---

## 13. Loading and Error States

Every API-driven page should support consistent states.

| State | UI Behavior |
|---|---|
| Initial | Display page structure |
| Loading | Show progress indicator |
| Success | Display data |
| Empty | Display empty-state message |
| Error | Display error message |
| Retrying | Show retry progress |

Example:

```html
@if (isLoading()) {
  <app-loader />
} @else if (errorMessage()) {
  <app-error-state
    [message]="errorMessage()!"
    (retry)="loadData()"
  />
} @else if (items().length === 0) {
  <app-empty-state
    message="No results found."
  />
} @else {
  <app-item-list [items]="items()" />
}
```

Avoid showing a blank page when an API request fails.

---

## 14. Global Error Notifications

Use a shared notification service for application-wide messages.

Suggested notification types:

- Success.
- Error.
- Warning.
- Information.

Examples:

| Situation | Notification |
|---|---|
| Booking created | Booking confirmed successfully |
| Profile updated | Profile updated successfully |
| Network failure | Unable to connect |
| Session expired | Your session has expired |
| Server failure | Something went wrong. Please try again |

Use notifications for short messages.

Use inline error components for errors that require user action or additional explanation.

---

## 15. Not Found and Access Denied Pages

Create dedicated pages:

```text
src/app/
└── shared/
    └── pages/
        ├── not-found-page/
        └── access-denied-page/
```

### Not Found

Display when:

- A route does not exist.
- A booking cannot be found.
- A business is unavailable.
- A requested resource has been deleted.

### Access Denied

Display when:

- The user lacks permission.
- A protected feature is unavailable to the current role.

Provide a suitable navigation action.

---

## 16. Unexpected Application Errors

Handle unexpected JavaScript errors through Angular's application error-handling mechanisms.

Use Angular's `ErrorHandler` for application-level errors that are not already handled locally.

Recommended behavior:

1. Capture diagnostic information.
2. Avoid exposing stack traces to customers.
3. Record an error identifier when available.
4. Display a friendly fallback message.
5. Allow the user to recover when possible.

Do not use a global error handler as a replacement for normal API error handling.

---

## 17. Logging and Monitoring

The frontend may record diagnostic information such as:

- Error category.
- HTTP status.
- API endpoint.
- Timestamp.
- Application version.
- Request ID.
- Browser information.
- Relevant non-sensitive context.

Do not log:

- Passwords.
- Access tokens.
- Refresh tokens.
- Payment credentials.
- Sensitive personal information.
- Full private booking addresses unless explicitly required and protected.

In production, use an approved monitoring service if required.

Diagnostic logging should not interfere with the user experience.

---

## 18. Error Message Guidelines

User-facing messages should be:

- Short.
- Clear.
- Helpful.
- Non-technical.
- Action-oriented.

Examples:

| Avoid | Prefer |
|---|---|
| HTTP 500 Internal Server Error | Something went wrong. Please try again. |
| NetworkError | Unable to connect. Check your connection. |
| NullReferenceException | We could not load this information. |
| IntegrityError | This time slot is no longer available. |
| PermissionDenied | You do not have permission to do this. |

Never display raw backend stack traces or database errors.

---

## 19. Error Handling Security

- Do not expose internal server details.
- Do not expose database exceptions.
- Do not expose authentication tokens.
- Do not trust error messages as authorization decisions.
- Do not reveal whether private resources belong to another user.
- Sanitize untrusted content before rendering.
- Avoid leaking personal information through monitoring tools.

---

## 20. Testing Strategy

### Unit Tests

Test:

- Error classification.
- HTTP status mapping.
- Error message generation.
- Notification behavior.
- Authentication failure handling.
- Form error mapping.

### HTTP Integration Tests

Test:

- 400 responses.
- 401 responses.
- 403 responses.
- 404 responses.
- 409 responses.
- 429 responses.
- 500 responses.
- Network failures.

### Feature Tests

Test:

- Booking conflict recovery.
- Failed login.
- Expired session.
- Failed profile update.
- Failed file upload.
- Empty data states.
- Retry behavior.

### End-to-End Tests

Use Playwright to verify important user-facing error scenarios.

---

## 21. Implementation Checklist

- [ ] API error model defined.
- [ ] Error interceptor implemented.
- [ ] Error handler service implemented.
- [ ] Notification service implemented.
- [ ] Authentication errors handled.
- [ ] Backend validation errors mapped to forms.
- [ ] Booking conflicts handled.
- [ ] Network errors handled.
- [ ] Loading states implemented.
- [ ] Empty states implemented.
- [ ] Retry behavior implemented.
- [ ] Not-found page implemented.
- [ ] Access-denied page implemented.
- [ ] Unexpected errors captured.
- [ ] Sensitive information excluded from logs.
- [ ] Error handling tests completed.

---

## 22. Related Documentation

- `technical/backend/error-handling-and-logging.md`
- `technical/backend/api-standards.md`
- `technical/backend/security.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/authentication.md`
- `technical/frontend/forms-and-validation.md`
- `technical/frontend/booking-workflow.md`
- `technical/frontend/testing-strategy.md`