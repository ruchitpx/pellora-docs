# Frontend Authentication

## 1. Purpose

This document defines the authentication and session management strategy for the Pellora Angular frontend.

Authentication allows customers, providers, staff members, and administrators to securely access the platform.

The frontend authentication system is responsible for:

- User registration.
- User login.
- Logout.
- Access token handling.
- Refresh token handling.
- Session management.
- Current user information.
- Password recovery.
- Email verification.
- Route protection.
- Authentication state.
- Role-based navigation.

The Django REST Framework backend is responsible for validating credentials and enforcing authorization.

---

## 2. Authentication Technology

| Technology | Purpose |
|---|---|
| Angular | Frontend application |
| Angular HttpClient | Authentication API requests |
| Angular Signals | Authentication state |
| Angular Interceptors | Authentication headers and errors |
| Angular Router Guards | Route protection |
| Django REST Framework | Backend authentication |
| Simple JWT | JWT authentication |
| HTTPS | Secure communication |

The backend authentication implementation is documented in:

`technical/backend/authentication-and-authorization.md`

---

## 3. Authentication Architecture

```mermaid
flowchart TD
    A["Angular Application"] --> B["Authentication Service"]
    B --> C["Authentication API"]
    C --> D["Django REST Framework"]
    D --> E["Credential Validation"]
    E --> F["JWT Token Generation"]
    F --> G["Authentication Response"]
    G --> H["Angular Session Management"]
    H --> I["Protected API Requests"]
    I --> D
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Login component | Collect login credentials |
| Registration component | Collect registration information |
| Auth service | Coordinate authentication operations |
| Auth API service | Communicate with authentication endpoints |
| Auth state service | Maintain current user state |
| Token service | Manage authentication credentials according to the selected storage strategy |
| Auth interceptor | Attach credentials to API requests |
| Auth guard | Protect authenticated routes |
| Role guard | Restrict navigation based on application roles |

---

## 4. Authentication Flow

Pellora uses JWT-based authentication.

The backend issues authentication credentials after successful login.

The frontend uses the credentials according to the agreed token storage strategy.

Typical flow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Angular
    participant B as Django API
    participant D as Database

    U->>A: Enter email and password
    A->>B: POST login request
    B->>D: Validate user credentials
    D-->>B: User information
    B-->>A: Authentication response
    A->>A: Initialize authentication state
    A-->>U: Redirect to application
    A->>B: Request protected resource
    B->>B: Validate JWT
    B-->>A: Protected resource
```

The exact authentication response depends on the backend API contract.

---

## 5. Recommended Project Structure

```text
src/app/
└── core/
    └── auth/
        ├── auth.service.ts
        ├── auth-api.service.ts
        ├── auth-state.service.ts
        ├── auth-token.service.ts
        ├── auth.models.ts
        ├── auth.interceptor.ts
        ├── auth.guard.ts
        └── guest.guard.ts

src/app/features/
└── auth/
    ├── pages/
    │   ├── login/
    │   ├── register/
    │   ├── forgot-password/
    │   ├── reset-password/
    │   └── verify-email/
    ├── components/
    └── auth.routes.ts
```

Keep authentication infrastructure inside `core/auth`.

Keep authentication pages inside the authentication feature.

---

## 6. Authentication Models

Define TypeScript interfaces that match the backend API.

Example:

```typescript
export interface LoginRequest {
  email: string;
  password: string;
}

export interface RegisterRequest {
  email: string;
  password: string;
  first_name: string;
  last_name: string;
}

export interface AuthUser {
  id: number;
  email: string;
  first_name: string;
  last_name: string;
  role: string;
}

export interface LoginResponse {
  access: string;
  refresh?: string;
  user: AuthUser;
}
```

These are illustrative models.

Adjust field names and response structures to match the implemented Django API.

Do not assume that every authentication response includes the user object or both tokens.

---

## 7. Authentication API Endpoints

Recommended endpoint conventions:

| Operation | Method | Endpoint |
|---|---|---|
| Register | POST | `/api/v1/auth/register/` |
| Login | POST | `/api/v1/auth/login/` |
| Refresh token | POST | `/api/v1/auth/token/refresh/` |
| Logout | POST | `/api/v1/auth/logout/` |
| Current user | GET | `/api/v1/auth/me/` |
| Forgot password | POST | `/api/v1/auth/forgot-password/` |
| Reset password | POST | `/api/v1/auth/reset-password/` |
| Verify email | POST | `/api/v1/auth/verify-email/` |
| Resend verification | POST | `/api/v1/auth/resend-verification/` |

These are proposed conventions. The actual endpoints must match the backend implementation.

---

## 8. Authentication API Service

The authentication API service handles HTTP requests.

Example:

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { API_BASE_URL } from '../../core/config/api.config';
import {
  LoginRequest,
  LoginResponse,
  RegisterRequest
} from './auth.models';

@Injectable({
  providedIn: 'root'
})
export class AuthApiService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = inject(API_BASE_URL);

  login(payload: LoginRequest) {
    return this.http.post<LoginResponse>(
      `${this.baseUrl}/auth/login/`,
      payload
    );
  }

  register(payload: RegisterRequest) {
    return this.http.post(
      `${this.baseUrl}/auth/register/`,
      payload
    );
  }

  getCurrentUser() {
    return this.http.get(
      `${this.baseUrl}/auth/me/`
    );
  }

  logout() {
    return this.http.post(
      `${this.baseUrl}/auth/logout/`,
      {}
    );
  }
}
```

The API service should not manage navigation or display UI notifications.

Those responsibilities belong to the authentication service and components.

---

## 9. Authentication State Management

Use Angular Signals to maintain authentication state.

Example:

```typescript
import { Injectable, computed, signal } from '@angular/core';

export interface AuthUser {
  id: number;
  email: string;
  role: string;
}

@Injectable({
  providedIn: 'root'
})
export class AuthStateService {
  private readonly user = signal<AuthUser | null>(null);
  private readonly initialized = signal(false);

  readonly currentUser = this.user.asReadonly();

  readonly isAuthenticated = computed(
    () => this.user() !== null
  );

  readonly isInitialized = this.initialized.asReadonly();

  setUser(user: AuthUser | null): void {
    this.user.set(user);
  }

  setInitialized(value: boolean): void {
    this.initialized.set(value);
  }

  clear(): void {
    this.user.set(null);
  }
}
```

Authentication initialization should be completed before protected application routes make assumptions about the current session.

Do not rely only on the presence of a user object in memory to prove that a session is still valid.

---

## 10. Token Storage Strategy

Choose the token storage approach together with the backend implementation.

Two common approaches are:

### Option A: Secure HttpOnly Cookies

The backend sets authentication cookies with appropriate security attributes.

Recommended attributes:

- `HttpOnly`
- `Secure`
- Appropriate `SameSite` policy
- Appropriate cookie path and expiration

Advantages:

- JavaScript cannot directly read HttpOnly cookies.
- Reduces exposure of tokens to certain XSS attacks.
- Browser manages cookie transmission.

Requirements:

- Configure Angular requests with credentials where required.
- Configure Django CORS credentials.
- Implement CSRF protection for unsafe requests.
- Configure cookie domain and SameSite behavior correctly.

### Option B: Bearer Tokens

The backend returns JWT tokens and the frontend attaches the access token to API requests.

Advantages:

- Explicit token handling.
- Works with bearer-token API clients.
- Suitable for clients that do not rely on browser cookies.

Risks:

- JavaScript-accessible storage increases token exposure if an XSS vulnerability exists.
- Token lifecycle and refresh behavior require careful implementation.

Avoid storing long-lived refresh tokens in local storage.

Do not implement both approaches simultaneously without a clear authentication design.

**Recommended decision:** Prefer secure HttpOnly cookies for browser authentication when the deployment architecture supports them and CSRF protection is configured correctly. Use a separately designed token strategy for Flutter if required.

---

## 11. Login Flow

The login process:

1. User opens the login page.
2. User enters email and password.
3. Angular validates required fields.
4. Angular sends credentials to the backend.
5. Backend validates the credentials.
6. Backend returns the authentication response or sets cookies.
7. Angular initializes the current user state.
8. Angular redirects the user to the appropriate page.

Possible destinations:

| User role | Destination |
|---|---|
| Customer | `/customer/dashboard` |
| Provider | `/provider/dashboard` |
| Staff | Provider area permitted to that staff member |
| Admin | `/admin/dashboard` |

The destination must be based on verified user information and permissions returned by the backend.

---

## 12. Registration Flow

Customer registration should collect the minimum required information.

Typical fields:

- First name.
- Last name.
- Email.
- Phone number, if required.
- Password.
- Password confirmation.
- Acceptance of terms and conditions.

Registration flow:

```mermaid
flowchart TD
    A["Registration Page"] --> B["Enter Details"]
    B --> C["Frontend Validation"]
    C --> D["Submit Registration"]
    D --> E["Backend Validation"]
    E --> F["Create Account"]
    F --> G["Send Verification Email"]
    G --> H["Verify Email"]
    H --> I["Account Ready"]
```

Provider registration may require an additional onboarding process for business details.

Do not automatically grant administrative permissions through public registration.

---

## 13. Token Refresh

Access tokens may expire.

The frontend should use the agreed refresh endpoint or cookie-based session renewal strategy.

Typical bearer-token flow:

1. An API request returns an authentication failure.
2. The authentication service checks whether refresh is possible.
3. A refresh request is sent.
4. A new access token is received.
5. The original request is retried once.
6. If refresh fails, the session is cleared and the user is redirected to login.

Important rules:

- Prevent multiple simultaneous refresh requests.
- Do not retry refresh requests recursively.
- Retry the original request at most once.
- Handle refresh failure consistently.
- Avoid infinite authentication loops.

For cookie-based authentication, session renewal may use the refresh cookie without exposing its contents to JavaScript.

---

## 14. Logout Flow

Logout should:

1. Call the backend logout endpoint when supported.
2. Revoke or invalidate refresh credentials when supported.
3. Clear frontend authentication state.
4. Clear user-specific cached data.
5. Clear temporary booking or provider state when appropriate.
6. Redirect the user to a public page.

Do not rely only on deleting frontend state if the backend supports token revocation.

---

## 15. Route Protection

Use Angular route guards.

Recommended guards:

```text
core/guards/
├── auth.guard.ts
├── guest.guard.ts
└── role.guard.ts
```

### Authentication Guard

Allows access only when the user has an authenticated session.

### Guest Guard

Prevents authenticated users from accessing login and registration pages when appropriate.

### Role Guard

Checks whether the current user has the role required by the route.

Example route:

```typescript
{
  path: 'provider',
  canActivate: [authGuard, roleGuard],
  data: {
    roles: ['provider']
  },
  loadChildren: () =>
    import('../../features/provider/provider.routes')
      .then(m => m.PROVIDER_ROUTES)
}
```

Frontend guards improve navigation and user experience.

They are not a security boundary. Django must enforce authorization independently.

---

## 16. Current User Initialization

When the application starts:

1. Initialize the authentication subsystem.
2. Check whether a valid session may exist.
3. Request the current user from the backend when appropriate.
4. Update authentication state.
5. Mark authentication initialization complete.
6. Allow protected navigation to continue.

With cookie-based authentication, the frontend can request the current user using the browser's session cookie.

With bearer-token authentication, follow the selected access and refresh token strategy.

Avoid assuming that a browser refresh means the user has logged out.

---

## 17. Password Recovery

Password recovery should use backend-generated secure reset tokens.

Flow:

1. User enters their email address.
2. Angular submits a password recovery request.
3. Backend sends a reset email when appropriate.
4. User opens the reset link.
5. Angular reads the reset token from the link.
6. User enters a new password.
7. Angular submits the reset request.
8. Backend validates the token and updates the password.
9. User receives confirmation.

Security requirements:

- Do not reveal whether an email address is registered.
- Use expiring reset tokens.
- Do not log reset tokens.
- Do not place passwords in URLs.
- Require backend validation.
- Invalidate reset tokens after successful use.

---

## 18. Email Verification

Email verification confirms ownership of the registered email address.

Frontend pages:

```text
features/auth/pages/
├── verify-email/
└── resend-verification/
```

Responsibilities:

- Read verification token from the link.
- Submit token to the backend.
- Display verification status.
- Allow resending verification email.
- Handle expired or invalid tokens.

The backend determines whether the account is verified.

---

## 19. Role and Permission Handling

Pellora supports different user experiences.

| Role | Frontend area |
|---|---|
| Customer | Customer dashboard |
| Provider | Provider dashboard |
| Staff | Authorized provider operations |
| Admin | Administration dashboard |

A user may have more than one role or business-specific permission.

The frontend should use the backend's actual permission model rather than assuming that every user has exactly one permanent role.

Navigation items should be displayed based on the current user's permissions.

The backend must enforce every protected operation.

---

## 20. Session Expiration

When a session expires:

1. Stop protected operations where possible.
2. Attempt refresh if the authentication strategy supports it.
3. If refresh fails, clear authentication state.
4. Clear user-specific cached information.
5. Redirect to login.
6. Show a clear session-expired message.

Do not display sensitive cached information after logout or session expiration.

---

## 21. Authentication Security

Follow these rules:

- Use HTTPS in production.
- Never log passwords or authentication tokens.
- Never expose secrets in frontend source code.
- Use secure cookie attributes when using cookies.
- Implement CSRF protection for cookie-based authentication.
- Avoid unsafe redirect URLs.
- Validate all authentication responses.
- Handle expired sessions.
- Protect against brute-force attempts through backend rate limiting.
- Do not rely on route guards for backend security.
- Clear user-specific state on logout.
- Keep authentication error messages appropriately generic.

---

## 22. Testing Strategy

### Login

- Valid credentials authenticate successfully.
- Invalid credentials display an error.
- Network failures are handled.
- Authenticated users are redirected appropriately.

### Registration

- Required fields are validated.
- Invalid input is rejected.
- Duplicate accounts are handled.
- Successful registration displays the correct next step.

### Session Management

- Current user initializes correctly.
- Browser refresh preserves a valid session.
- Expired sessions are handled.
- Logout clears user state.
- Refresh failure redirects to login.

### Authorization

- Customers cannot access provider-only operations.
- Providers cannot access admin operations.
- Staff permissions are respected.
- Backend authorization is independently tested.

### Password Recovery

- Reset request is submitted.
- Invalid tokens are rejected.
- Expired tokens are handled.
- Successful password reset displays confirmation.

---

## 23. Implementation Checklist

- [ ] Authentication models created.
- [ ] Authentication API service created.
- [ ] Authentication state service created.
- [ ] Token/session strategy finalized.
- [ ] Login page implemented.
- [ ] Registration page implemented.
- [ ] Logout implemented.
- [ ] Current-user initialization implemented.
- [ ] Token refresh or session renewal implemented.
- [ ] Authentication interceptor configured.
- [ ] Authentication guard implemented.
- [ ] Guest guard implemented.
- [ ] Role guard implemented.
- [ ] Password recovery implemented.
- [ ] Email verification implemented.
- [ ] Session expiration handled.
- [ ] User-specific state cleared on logout.
- [ ] Authentication tests completed.
- [ ] Backend authorization verified.

---

## 24. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/routing-and-navigation.md`
- `technical/frontend/state-management.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/error-handling.md`
- `technical/backend/authentication-and-authorization.md`
- `technical/backend/security.md`
- `technical/backend/api-standards.md`