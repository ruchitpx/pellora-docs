# Authentication and Authorization

## 1. Overview

Pellora uses Django authentication and Django REST Framework (DRF) to manage user identity, authentication, authorization, and access control.

JWT (JSON Web Token) authentication is used for communication between the backend and client applications.

The authentication system supports:

- Customer accounts.
- Provider accounts.
- Staff accounts.
- Platform administrators.
- Registration and login.
- Password management.
- Token generation and refresh.
- Role-based permissions.
- Business-level access control.
- Account activation and deactivation.

Authentication and authorization must be enforced by the backend.

---

## 2. Authentication Architecture

Pellora uses a centralized authentication architecture.

```mermaid
flowchart TD
    A["Angular Web Application"] --> D["Django REST API"]
    B["Flutter Mobile Application"] --> D

    D --> E["Authentication Middleware"]
    E --> F["JWT Validation"]
    F --> G["User Identification"]
    G --> H["Permission Checks"]
    H --> I["API View / Service"]
    I --> J["PostgreSQL"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Angular | Web login and token handling |
| Flutter | Mobile login and token handling |
| Django | Authentication management |
| DRF | API authentication and permissions |
| Simple JWT | Access and refresh token handling |
| PostgreSQL | User and authentication data storage |

Both client applications use the same authentication API.

---

## 3. User Model

Pellora should implement a custom Django user model from the beginning.

Recommended application:

```text
apps/accounts/
```

Recommended model:

```python
class User(AbstractUser):
    email = models.EmailField(
        unique=True,
    )

    phone_number = models.CharField(
        max_length=20,
        blank=True,
    )

    is_email_verified = models.BooleanField(
        default=False,
    )

    is_phone_verified = models.BooleanField(
        default=False,
    )

    is_active = models.BooleanField(
        default=True,
    )
```

This is a conceptual example. The actual model should also define appropriate username, normalization, validation, and manager behavior.

### User Model Guidelines

- Use a custom user model before the first database migration.
- Keep authentication credentials separate from business profile information.
- Enforce unique email addresses.
- Normalize email addresses consistently.
- Store phone numbers in a consistent international format.
- Never store plaintext passwords.
- Use Django's password hashing framework.

---

## 4. User Roles

Pellora supports multiple user roles.

| Role | Description |
|---|---|
| Customer | Books beauty, grooming, and wellness services |
| Provider | Owns or manages a service business |
| Staff | Works for a provider business |
| Admin | Manages the Pellora platform |

A user may have more than one business-related role.

For example, one user may be a customer and also manage a provider business.

### Recommended Role Design

Use Django Groups and Permissions for platform-level permissions.

Use business membership records for business-specific roles.

Example:

```text
User
  |
  ├── Customer Profile
  |
  └── Business Memberships
          |
          ├── Owner
          ├── Manager
          └── Staff
```

Do not assume that a user's global role alone determines access to every business.

---

## 5. Registration

### Registration Endpoint

```http
POST /api/v1/auth/register/
```

Example request:

```json
{
  "email": "customer@example.com",
  "password": "StrongPassword123!",
  "first_name": "Rahul",
  "last_name": "Shah",
  "phone_number": "+919876543210"
}
```

Example response:

```json
{
  "success": true,
  "message": "Account created successfully.",
  "data": {
    "id": 101,
    "email": "customer@example.com",
    "is_email_verified": false
  }
}
```

### Registration Flow

1. Customer submits registration details.
2. Backend validates the request.
3. Backend checks whether the email already exists.
4. Backend creates the user.
5. Backend hashes the password.
6. Backend creates the required profile.
7. Backend initiates email verification.
8. Customer verifies the email.
9. Account becomes eligible for normal authenticated access.

### Registration Guidelines

- Validate email addresses.
- Enforce password policies.
- Normalize email addresses.
- Prevent duplicate accounts.
- Do not expose whether sensitive account information exists unnecessarily.
- Apply registration rate limits.

---

## 6. Login

### Login Endpoint

```http
POST /api/v1/auth/login/
```

Example request:

```json
{
  "email": "customer@example.com",
  "password": "StrongPassword123!"
}
```

Example response:

```json
{
  "success": true,
  "message": "Login successful.",
  "data": {
    "access": "<access_token>",
    "refresh": "<refresh_token>",
    "user": {
      "id": 101,
      "email": "customer@example.com"
    }
  }
}
```

### Login Flow

1. User submits credentials.
2. Backend validates credentials.
3. Backend verifies account status.
4. Backend generates JWT tokens.
5. Backend returns authentication information.
6. Client stores tokens using its approved secure storage strategy.
7. Client uses the access token for protected API requests.

### Security Requirements

- Never return passwords.
- Use generic invalid-credential messages.
- Apply login rate limiting.
- Record relevant authentication events.
- Prevent inactive accounts from authenticating.
- Do not log access or refresh tokens.

---

## 7. JWT Authentication

Pellora uses Simple JWT.

There are two token types.

### Access Token

Used to authenticate API requests.

Example:

```http
Authorization: Bearer <access_token>
```

Recommended initial lifetime:

```text
30 minutes
```

### Refresh Token

Used to obtain a new access token.

Recommended initial lifetime:

```text
7 days
```

These values are initial configuration choices and should be reviewed based on security and user experience requirements.

### Token Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Django API
    participant DB as PostgreSQL

    C->>API: Login credentials
    API->>DB: Validate user
    DB-->>API: User information
    API-->>C: Access and refresh tokens

    C->>API: Protected request with access token
    API->>API: Validate access token
    API-->>C: API response

    C->>API: Refresh token
    API->>API: Validate refresh token
    API-->>C: New access and refresh tokens
```

### Token Configuration

Example:

```python
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=30),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
    "AUTH_HEADER_TYPES": ("Bearer",),
}
```

Use the same configuration conventions defined in the backend settings documentation.

---

## 8. Token Refresh

### Endpoint

```http
POST /api/v1/auth/token/refresh/
```

Example request:

```json
{
  "refresh": "<refresh_token>"
}
```

Example response:

```json
{
  "access": "<new_access_token>",
  "refresh": "<new_refresh_token>"
}
```

### Refresh Flow

1. Client detects that the access token has expired.
2. Client sends the refresh token.
3. Backend validates the refresh token.
4. Backend checks whether the token has been revoked or blacklisted.
5. Backend generates a new access token.
6. Backend rotates the refresh token when configured.
7. Client securely replaces the stored tokens.

### Guidelines

- Handle refresh failures.
- Prevent multiple simultaneous refresh requests from creating inconsistent client state.
- Clear authentication state when refresh fails.
- Never retry indefinitely with an invalid refresh token.

---

## 9. Logout

### Endpoint

```http
POST /api/v1/auth/logout/
```

Example request:

```json
{
  "refresh": "<refresh_token>"
}
```

### Logout Flow

1. Client requests logout.
2. Backend validates the refresh token.
3. Backend blacklists the refresh token.
4. Client removes locally stored authentication tokens.
5. Client clears authenticated application state.
6. User returns to the public application.

### Important

JWT access tokens may remain valid until expiration unless additional revocation mechanisms are implemented.

For sensitive applications, consider short access-token lifetimes and additional token-revocation strategies.

---

## 10. Password Management

Pellora should provide password management endpoints.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/auth/password-change/` | POST | Change password |
| `/api/v1/auth/password-reset/` | POST | Request password reset |
| `/api/v1/auth/password-reset/confirm/` | POST | Confirm password reset |

### Password Change

Requires an authenticated user.

Example request:

```json
{
  "current_password": "OldPassword123!",
  "new_password": "NewPassword456!"
}
```

### Password Reset Flow

1. User submits registered email address.
2. Backend generates a secure, time-limited reset token.
3. Backend sends a password reset link.
4. User opens the link.
5. User submits a new password.
6. Backend validates the reset token.
7. Backend updates the password.
8. Backend invalidates the reset token.
9. Existing sessions should be invalidated where the security implementation supports it.

### Security Guidelines

- Never send passwords through email.
- Use single-use reset tokens.
- Set an expiration time.
- Apply rate limits.
- Avoid revealing whether an email address is registered.
- Do not log reset tokens.

---

## 11. Email Verification

Email verification helps confirm account ownership.

### Endpoint

```text
POST /api/v1/auth/email-verification/
POST /api/v1/auth/email-verification/resend/
```

### Verification Flow

1. User registers.
2. Backend generates a secure verification token.
3. Backend sends a verification email.
4. User opens the verification link.
5. Backend validates the token.
6. Backend marks the email as verified.
7. User can access features that require a verified email.

### Guidelines

- Use single-use verification tokens.
- Set expiration times.
- Prevent token reuse.
- Rate-limit resend requests.
- Do not expose verification secrets in logs.

Email verification tokens should be managed separately from JWT authentication tokens.

---

## 12. Phone Verification

Phone verification may be introduced to support:

- Account verification.
- Booking notifications.
- Provider communication.
- Future OTP-based authentication.

### Possible Endpoints

```text
POST /api/v1/auth/phone/send-otp/
POST /api/v1/auth/phone/verify-otp/
```

### OTP Guidelines

- Generate cryptographically secure OTP values.
- Store OTP values securely, preferably as hashes.
- Set short expiration times.
- Limit verification attempts.
- Rate-limit OTP requests.
- Prevent OTP reuse.
- Avoid revealing whether a phone number belongs to an account.

SMS delivery can be integrated through an external provider when required.

---

## 13. Authorization Architecture

Authorization determines what an authenticated user is allowed to do.

Pellora uses multiple authorization layers:

1. Authentication.
2. Platform-level permissions.
3. Business membership permissions.
4. Object-level permissions.
5. Business-rule validation.

### Authorization Flow

```mermaid
flowchart TD
    A["Incoming API Request"] --> B["JWT Authentication"]
    B --> C["Identify User"]
    C --> D["Check Platform Permission"]
    D --> E["Check Business Membership"]
    E --> F["Check Object Ownership"]
    F --> G["Validate Business Rules"]
    G --> H["Allow Request"]
```

A failed authorization check should reject the request.

---

## 14. Platform Permissions

Use Django Groups and Permissions for platform-level access.

Example groups:

```text
Customers
Providers
Staff
Administrators
```

Example permissions:

```text
accounts.view_user
accounts.change_user
businesses.add_business
businesses.change_business
bookings.view_booking
bookings.change_booking
```

Use permissions to control access to administrative and application operations.

Do not create excessive role combinations when a clear permission structure is sufficient.

---

## 15. Business-Level Permissions

A provider may manage one or more businesses.

A staff member may belong to a specific business.

Business access must be checked against membership records.

Example:

```text
User
  |
  ├── Business A
  |     └── Owner
  |
  └── Business B
        └── Manager
```

A manager of Business B must not automatically gain access to Business A.

### Business Membership Permissions

| Operation | Owner | Manager | Staff |
|---|---:|---:|---:|
| View business | Yes | Yes | Limited |
| Update business profile | Yes | Yes, if permitted | No |
| Manage services | Yes | Yes, if permitted | No |
| Manage staff | Yes | Yes, if permitted | No |
| View assigned bookings | Yes | Yes | Yes |
| View all business bookings | Yes | Yes, if permitted | No |
| Manage business settings | Yes | Limited | No |

The final permission matrix should be implemented through explicit backend permission classes and business membership checks.

---

## 16. Object-Level Permissions

Users must only access resources they are authorized to view or modify.

Examples:

- Customers can view their own bookings.
- Providers can view bookings belonging to their businesses.
- Staff can view bookings assigned to them, subject to business permissions.
- Customers cannot modify another customer's profile.
- Providers cannot modify another provider's business.

Example:

```python
def get_queryset(self):
    user = self.request.user

    return Booking.objects.filter(
        customer=user
    )
```

This example illustrates customer filtering. Provider and staff querysets must apply their own business membership and assignment rules.

Do not retrieve unrestricted objects and rely only on frontend filtering.

---

## 17. DRF Permission Classes

Create reusable permission classes.

Recommended structure:

```text
apps/accounts/
    api/
        permissions.py
```

Example:

```python
from rest_framework.permissions import BasePermission


class IsBusinessOwner(BasePermission):

    def has_object_permission(
        self,
        request,
        view,
        obj,
    ):
        return obj.owner_id == request.user.id
```

This is a basic example. Actual business permissions should account for membership records, ownership changes, and active membership status.

### Recommended Permission Classes

```text
IsAuthenticated
IsAdminUser
IsCustomer
IsBusinessMember
IsBusinessOwner
IsBusinessManager
IsAssignedStaff
IsResourceOwner
```

Avoid duplicating authorization logic across multiple views.

---

## 18. Account Status Management

Accounts should support appropriate status controls.

Recommended fields:

| Field | Purpose |
|---|---|
| `is_active` | Whether the account is active |
| `is_email_verified` | Whether the email is verified |
| `is_phone_verified` | Whether the phone is verified |
| `date_joined` | Account creation date |
| `last_login` | Most recent login |

Additional business membership status may include:

```text
active
inactive
suspended
```

### Account Deactivation

When an account is deactivated:

- Prevent new authentication.
- Revoke or invalidate refresh tokens where supported.
- Prevent unauthorized access to protected operations.
- Preserve required booking and transaction records.
- Follow applicable data retention requirements.

Account deletion and business membership removal should be handled separately.

---

## 19. Angular Authentication Integration

The Angular application should implement authentication through a centralized authentication service.

Recommended structure:

```text
src/app/
│
├── core/
│   ├── auth/
│   │   ├── auth.service.ts
│   │   ├── auth.guard.ts
│   │   ├── auth.interceptor.ts
│   │   └── auth.models.ts
│
├── features/
│   └── auth/
│       ├── login/
│       ├── register/
│       ├── forgot-password/
│       └── reset-password/
```

### Responsibilities

| Component | Responsibility |
|---|---|
| AuthService | Login, logout, refresh, user state |
| AuthGuard | Protect authenticated routes |
| AuthInterceptor | Attach access tokens to API requests |
| Auth Models | Define authentication data types |

### Angular Security Guidelines

- Use HTTPS in production.
- Prefer secure, HttpOnly, Secure, SameSite cookies for browser token handling when the backend architecture supports them.
- If using cookies for authentication, implement appropriate CSRF protection.
- Avoid storing sensitive tokens in local storage.
- Do not treat route guards as backend authorization.
- Clear sensitive application state on logout.

---

## 20. Flutter Authentication Integration

The Flutter application should use a centralized authentication service.

Recommended structure:

```text
lib/
│
├── core/
│   ├── auth/
│   │   ├── auth_service.dart
│   │   ├── auth_state.dart
│   │   └── token_storage.dart
│
├── features/
│   └── auth/
│       ├── login/
│       ├── register/
│       ├── forgot_password/
│       └── reset_password/
```

### Responsibilities

| Component | Responsibility |
|---|---|
| AuthService | Authentication API operations |
| AuthState | Current authentication state |
| TokenStorage | Secure token storage |
| API Client | Attach access token to requests |

### Flutter Security Guidelines

- Use secure device storage for authentication tokens.
- Avoid plaintext token storage.
- Clear tokens on logout.
- Handle token expiration.
- Handle refresh failures.
- Avoid exposing tokens in application logs.

---

## 21. Authentication Testing

Authentication tests should cover:

### Registration

- Successful registration.
- Duplicate email.
- Invalid email.
- Weak password.
- Missing required fields.

### Login

- Successful login.
- Incorrect password.
- Unknown account.
- Inactive account.
- Invalid credentials.

### JWT

- Valid access token.
- Expired access token.
- Invalid access token.
- Valid refresh token.
- Expired refresh token.
- Blacklisted refresh token.
- Token rotation.

### Authorization

- Unauthenticated request.
- Unauthorized role.
- Business membership validation.
- Object ownership validation.
- Cross-business access prevention.
- Staff assignment validation.

### Password Management

- Successful password change.
- Incorrect current password.
- Valid password reset.
- Expired reset token.
- Reused reset token.

---

## 22. Security Checklist

- [ ] Use a custom user model.
- [ ] Use secure password hashing.
- [ ] Configure JWT authentication.
- [ ] Configure refresh token rotation.
- [ ] Implement logout and token blacklisting.
- [ ] Implement email verification.
- [ ] Implement password reset.
- [ ] Configure authentication rate limits.
- [ ] Implement platform permissions.
- [ ] Implement business-level permissions.
- [ ] Implement object-level permissions.
- [ ] Protect customer and provider data.
- [ ] Use secure token storage in Angular.
- [ ] Use secure token storage in Flutter.
- [ ] Prevent cross-business access.
- [ ] Test authentication and authorization flows.

---

## 23. Final Guidelines

- Authentication identifies the user.
- Authorization controls access.
- Use JWT for API authentication.
- Use Django Groups and Permissions for platform-level access.
- Use business membership records for business-level permissions.
- Enforce object-level access restrictions.
- Keep authentication logic centralized.
- Keep frontend and backend authentication behavior consistent.
- Never trust client-side authorization decisions.
- Test all security-sensitive operations.