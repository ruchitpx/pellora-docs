# Mobile Authentication

## 1. Purpose

This document defines the authentication and session management strategy for the Pellora Flutter mobile application.

Authentication is handled by the Pellora Django REST API using JWT-based authentication.

This document covers:

- User registration.
- Login.
- Logout.
- Access tokens.
- Refresh tokens.
- Secure token storage.
- Session restoration.
- Token refresh.
- Authentication state.
- Protected routes.
- Security requirements.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

**Technology:** Flutter, Dart, Riverpod, Dio, Flutter Secure Storage, Django REST Framework, Simple JWT.

---

## 2. Authentication Architecture

The Flutter application does not authenticate users independently.

All authentication operations are performed through the Django REST API.

```mermaid
flowchart TD
    U["Customer"] --> APP["Flutter Application"]

    APP --> AUTH["Authentication Feature"]
    AUTH --> STATE["Riverpod Auth State"]
    AUTH --> STORAGE["Secure Storage"]
    AUTH --> API["Dio HTTP Client"]

    API --> BACK["Django REST API"]
    BACK --> JWT["JWT Authentication"]
    BACK --> DB["PostgreSQL"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Flutter UI | Login and registration screens |
| Auth Provider | Authentication state |
| Auth Repository | Authentication operations |
| Auth Data Source | Authentication API requests |
| Secure Storage | Sensitive token storage |
| Django API | Authentication and authorization |
| PostgreSQL | User and related records |

The backend is responsible for validating credentials and issuing tokens.

---

## 3. Authentication Features

Pellora should support the following authentication capabilities.

| Feature | Description |
|---|---|
| Registration | Create a customer account |
| Login | Authenticate an existing user |
| Logout | End the current session |
| Access token | Authorize protected API requests |
| Refresh token | Obtain a new access token |
| Current user | Retrieve authenticated user information |
| Password reset | Initiate password recovery |
| Session restoration | Restore a valid session after application restart |

Additional authentication methods, such as social login or OTP login, can be introduced later.

---

## 4. JWT Authentication

Pellora uses JSON Web Tokens.

Two token types are expected:

### Access Token

Used to authenticate protected API requests.

Example:

```http
Authorization: Bearer <access_token>
```

Access tokens should have a relatively short lifetime.

### Refresh Token

Used to obtain a new access token after expiration.

Refresh tokens should be stored securely and handled according to the backend's rotation and revocation configuration.

Never expose tokens in application logs.

---

## 5. Authentication Directory Structure

Recommended structure:

```text
lib/features/auth/
├── data/
│   ├── datasources/
│   │   └── auth_remote_datasource.dart
│   │
│   ├── models/
│   │   ├── user_model.dart
│   │   └── auth_tokens_model.dart
│   │
│   └── repositories/
│       └── auth_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   └── user.dart
│   │
│   ├── repositories/
│   │   └── auth_repository.dart
│   │
│   └── usecases/
│       ├── login.dart
│       ├── register.dart
│       ├── logout.dart
│       ├── refresh_token.dart
│       └── get_current_user.dart
│
└── presentation/
    ├── providers/
    │   └── auth_provider.dart
    │
    ├── screens/
    │   ├── login_screen.dart
    │   ├── register_screen.dart
    │   └── forgot_password_screen.dart
    │
    └── widgets/
        ├── login_form.dart
        └── register_form.dart
```

---

## 6. Registration Flow

New customers can create an account through the registration screen.

Registration flow:

```mermaid
sequenceDiagram
    participant U as Customer
    participant APP as Flutter App
    participant API as Django API
    participant DB as PostgreSQL

    U->>APP: Enter registration details
    APP->>APP: Validate input
    APP->>API: Submit registration
    API->>DB: Create customer account
    DB-->>API: Account created
    API-->>APP: Registration response
    APP-->>U: Registration success
```

Registration requirements:

- Validate required fields.
- Validate email format.
- Validate password requirements.
- Prevent duplicate accounts.
- Display field-level validation errors.
- Handle server-side validation.
- Avoid logging passwords.

The exact registration fields must follow the backend API contract.

---

## 7. Login Flow

Login allows existing customers to authenticate.

```mermaid
sequenceDiagram
    participant U as Customer
    participant APP as Flutter App
    participant API as Django API
    participant STORE as Secure Storage

    U->>APP: Enter credentials
    APP->>API: Submit login request
    API-->>APP: Access and refresh tokens
    APP->>STORE: Store tokens securely
    APP->>API: Request current user
    API-->>APP: User profile
    APP-->>U: Open authenticated application
```

Login requirements:

1. Validate required fields.
2. Submit credentials over HTTPS.
3. Handle invalid credentials.
4. Receive authentication tokens.
5. Store tokens securely.
6. Retrieve current user information.
7. Update authentication state.
8. Navigate to the authenticated application.

The application should not store passwords after successful authentication.

---

## 8. Secure Token Storage

Use Flutter Secure Storage for sensitive authentication information.

Recommended storage:

| Information | Storage |
|---|---|
| Access token | Secure storage |
| Refresh token | Secure storage |
| Password | Never stored |
| User profile | Backend API or carefully managed cache |
| Theme preference | SharedPreferences |
| Language preference | SharedPreferences |

Example:

```dart
class SecureStorageService {
  static const _accessTokenKey = 'access_token';
  static const _refreshTokenKey = 'refresh_token';

  final FlutterSecureStorage storage;

  SecureStorageService({
    required this.storage,
  });

  Future<void> saveTokens({
    required String accessToken,
    required String refreshToken,
  }) async {
    await storage.write(
      key: _accessTokenKey,
      value: accessToken,
    );

    await storage.write(
      key: _refreshTokenKey,
      value: refreshToken,
    );
  }

  Future<String?> getAccessToken() {
    return storage.read(key: _accessTokenKey);
  }

  Future<String?> getRefreshToken() {
    return storage.read(key: _refreshTokenKey);
  }

  Future<void> clearTokens() async {
    await storage.delete(key: _accessTokenKey);
    await storage.delete(key: _refreshTokenKey);
  }
}
```

Configure platform-specific secure storage options appropriately.

---

## 9. Session Restoration

When a customer reopens Pellora, the application should determine whether a valid session exists.

Recommended flow:

```mermaid
flowchart TD
    A["Application Starts"] --> B["Read Secure Storage"]
    B --> C{"Refresh Token Exists?"}

    C -->|No| D["Unauthenticated"]
    C -->|Yes| E["Attempt Session Restoration"]

    E --> F{"Session Valid?"}
    F -->|Yes| G["Load Current User"]
    F -->|No| H["Clear Authentication Data"]

    G --> I["Authenticated"]
    H --> D
```

Session restoration responsibilities:

- Read stored tokens.
- Validate or refresh the session.
- Retrieve current user information.
- Update authentication state.
- Navigate to the appropriate screen.

Do not assume that the presence of a locally stored token means the session is valid.

---

## 10. Token Refresh

Access tokens expire.

When a protected API request returns an authentication-expiration response, the application should attempt token refresh.

```mermaid
sequenceDiagram
    participant APP as Flutter App
    participant API as Django API
    participant STORE as Secure Storage

    APP->>API: Protected request
    API-->>APP: 401 Unauthorized
    APP->>STORE: Read refresh token
    APP->>API: Submit refresh token
    API-->>APP: New access token
    APP->>STORE: Save new token
    APP->>API: Retry original request
    API-->>APP: Successful response
```

Requirements:

1. Detect expired access tokens.
2. Read the refresh token.
3. Submit the refresh request.
4. Store newly issued tokens.
5. Retry the original request once.
6. Prevent infinite retries.
7. Handle refresh failures.
8. Clear the session when reauthentication is required.

If refresh token rotation is enabled, replace the stored refresh token whenever a new one is returned.

Concurrent refresh requests should be coordinated to prevent multiple simultaneous refresh operations.

---

## 11. Logout Flow

Logout should terminate the local authenticated session.

Recommended flow:

```mermaid
flowchart TD
    A["Customer Selects Logout"] --> B["Call Backend Logout if Supported"]
    B --> C["Clear Secure Tokens"]
    C --> D["Clear Authentication State"]
    D --> E["Clear User-Specific Cached Data"]
    E --> F["Navigate to Login"]
```

Logout requirements:

- Revoke the refresh token through the backend when supported.
- Clear access and refresh tokens.
- Clear user-specific cached information.
- Reset authentication providers.
- Navigate to the public application area.
- Prevent access to protected screens.

Local session cleanup should still happen if the backend is temporarily unavailable.

---

## 12. Authentication State Management

Use Riverpod to manage authentication state.

Recommended states:

```dart
sealed class AuthState {
  const AuthState();
}

class AuthInitializing extends AuthState {
  const AuthInitializing();
}

class Authenticated extends AuthState {
  final User user;

  const Authenticated(this.user);
}

class Unauthenticated extends AuthState {
  const Unauthenticated();
}
```

Authentication state should support:

- Initial session loading.
- Successful login.
- Successful registration.
- Logout.
- Session expiration.
- Token refresh.
- Current user updates.

Avoid maintaining separate conflicting authentication states across multiple features.

---

## 13. Protected Navigation

Use GoRouter redirects to protect authenticated routes.

Public routes:

- Login.
- Registration.
- Forgot password.
- Public discovery pages, if enabled.

Protected routes:

- Profile.
- Booking creation.
- Booking history.
- Notifications.
- Account settings.

Navigation should wait until authentication initialization is complete.

Example:

```dart
redirect: (context, state) {
  if (authState is AuthInitializing) {
    return '/splash';
  }

  final isAuthenticated = authState is Authenticated;

  final isPublicRoute = {
    '/login',
    '/register',
    '/forgot-password',
  }.contains(state.matchedLocation);

  if (!isAuthenticated && !isPublicRoute) {
    return '/login';
  }

  if (isAuthenticated && isPublicRoute) {
    return '/home';
  }

  return null;
},
```

Preserve the intended destination when redirecting an unauthenticated customer to login.

The backend must independently enforce authorization.

---

## 14. Current User Information

After authentication, retrieve the current user from the backend.

Expected information may include:

- User ID.
- Full name.
- Email.
- Phone number.
- Account status.
- Profile image.
- Customer-related information.

The exact fields depend on the backend user model and API serializer.

Do not assume that information stored locally is always current.

Refresh user information when appropriate.

---

## 15. Password Reset

Pellora should provide a password recovery workflow.

Expected steps:

1. Customer opens forgot password.
2. Customer enters registered email or another supported identifier.
3. Application submits the recovery request.
4. Backend initiates the recovery process.
5. Customer receives the recovery instructions.
6. Customer completes the reset process.
7. Customer signs in using the updated password.

Security requirements:

- Do not reveal whether an account exists through distinguishable responses.
- Use time-limited recovery tokens.
- Avoid logging recovery tokens.
- Enforce backend password policies.

---

## 16. Authentication Error Handling

| Scenario | Expected Behavior |
|---|---|
| Invalid credentials | Display login error |
| Account unavailable | Display appropriate account message |
| Duplicate registration | Display registration validation |
| Network failure | Offer retry |
| Access token expired | Attempt refresh |
| Refresh token expired | Clear session |
| Refresh request rejected | Require login |
| Password reset failure | Display recovery error |

Messages should be understandable and should not expose internal implementation details.

---

## 17. Authentication Security Rules

1. Use HTTPS.
2. Never store passwords locally.
3. Store JWT tokens in secure storage.
4. Never print tokens in logs.
5. Never place tokens in URLs.
6. Handle token expiration.
7. Prevent repeated refresh requests.
8. Clear authentication data on logout.
9. Protect private routes.
10. Validate authorization on the backend.
11. Keep dependencies updated.
12. Avoid transmitting unnecessary personal information.

---

## 18. Authentication Testing

Authentication tests should cover:

### Registration
- Successful registration.
- Invalid email.
- Invalid password.
- Duplicate account.
- Server validation errors.

### Login
- Successful login.
- Incorrect credentials.
- Network failure.
- Token storage.
- Current user retrieval.

### Session Management
- Session restoration.
- Expired access token.
- Successful token refresh.
- Failed token refresh.
- Refresh token rotation.
- Logout.
- Cached user data cleanup.

### Navigation
- Protected route access.
- Public route access.
- Login redirects.
- Logout redirects.
- Session expiration redirects.

Use mocked repositories and secure storage in unit and widget tests.

---

## 19. Implementation Order

Recommended implementation sequence:

1. Configure authentication API endpoints.
2. Implement secure storage.
3. Create authentication models.
4. Implement authentication remote data source.
5. Implement authentication repository.
6. Implement login.
7. Implement registration.
8. Implement current user retrieval.
9. Implement Riverpod authentication state.
10. Configure Dio authentication interceptor.
11. Implement token refresh.
12. Configure protected routes.
13. Implement session restoration.
14. Implement logout.
15. Implement password recovery.
16. Add automated tests.

---

## 20. Related Documentation

- `technical/backend/authentication-and-authorization.md`
- `technical/backend/security.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/navigation-and-routing.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/testing-strategy.md`