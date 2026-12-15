# Pellora Authentication and Authorization

## 1. Purpose

This document defines authentication and authorization requirements for the Pellora platform.

Authentication verifies the identity of a user.

Authorization determines which resources and operations an authenticated user can access.

Pellora uses Django REST Framework with JWT authentication through Simple JWT.

The backend is responsible for enforcing authentication, permissions, resource ownership, and business-level access rules.

---

## 2. Authentication and Authorization Overview

Pellora supports multiple user categories:

- Customers.
- Providers.
- Staff members.
- Platform administrators.

Each category has different access requirements.

Authentication identifies the account making a request. Authorization determines whether that account is permitted to perform the requested operation.

### 2.1 Authentication Flow

```mermaid
flowchart TD
    A["User Opens Application"] --> B["Enter Login Credentials"]
    B --> C["Send Login Request"]
    C --> D["Django Authentication"]
    D --> E{"Credentials Valid?"}
    E -->|No| F["Return Authentication Error"]
    E -->|Yes| G["Generate JWT Tokens"]
    G --> H["Return Tokens"]
    H --> I["Store Tokens Securely"]
    I --> J["Access Protected API"]
    J --> K["Validate Access Token"]
    K --> L{"Token Valid?"}
    L -->|No| M["Return 401 Unauthorized"]
    L -->|Yes| N["Evaluate Permissions"]
    N --> O["Process Authorized Request"]
```

---

## 3. Authentication Technology

| Component | Technology |
|---|---|
| Authentication framework | Django Authentication |
| API framework | Django REST Framework |
| Token authentication | JWT |
| JWT implementation | Simple JWT |
| Password hashing | Django password hashers |
| Web client | Angular |
| Mobile client | Flutter |

The backend should use established authentication libraries rather than implementing password hashing or JWT cryptography manually.

---

## 4. User Account Model

Pellora should maintain a centralized identity model.

A user account represents an authenticated identity.

Business-specific information should be stored in related profile or business models.

### 4.1 Conceptual Structure

```mermaid
erDiagram
    USER ||--o| CUSTOMER_PROFILE : has
    USER ||--o| PROVIDER_PROFILE : has
    USER ||--o{ STAFF_MEMBERSHIP : belongs_to
    PROVIDER_PROFILE ||--o{ STAFF_MEMBERSHIP : manages

    USER {
        uuid id PK
        string email
        string phone_number
        string password
        boolean is_active
        datetime date_joined
    }

    CUSTOMER_PROFILE {
        uuid id PK
        uuid user_id FK
        string display_name
    }

    PROVIDER_PROFILE {
        uuid id PK
        uuid user_id FK
        string business_name
    }

    STAFF_MEMBERSHIP {
        uuid id PK
        uuid user_id FK
        uuid provider_id FK
        string role
    }
```

This is a conceptual model. The actual database structure and relationships should be defined in the backend data-model documentation.

### 4.2 Account Requirements

Each account should have:

- A unique identifier.
- A unique normalized email address where email is used for login.
- A securely hashed password.
- An account status.
- Creation and update timestamps.
- Relevant profile relationships.

Phone-number uniqueness should follow the final account and verification requirements.

---

## 5. User Roles

### 5.1 Customer

Customers can:

- Register an account.
- Log in and log out.
- Manage their own profile.
- Discover providers and services.
- View available booking slots.
- Create bookings.
- View their own bookings.
- Cancel eligible bookings.
- Manage their notification preferences.

Customers must not access another customer's private information or bookings.

### 5.2 Provider

Providers can:

- Manage their business profile.
- Manage their services.
- Manage prices.
- Configure availability.
- Manage staff where supported.
- View bookings belonging to their business.
- Confirm or reject booking requests according to business rules.
- Manage eligible booking operations.

Providers must not access unrelated businesses' private resources.

### 5.3 Staff

Staff permissions depend on their assigned business role.

Possible capabilities include:

- View assigned bookings.
- Manage availability.
- Update permitted booking information.
- View relevant customer details.
- Perform assigned operational tasks.

Staff members should not automatically inherit all provider-owner permissions.

### 5.4 Administrator

Administrators can perform authorized platform-management operations.

Administrative permissions should be explicitly defined and restricted.

Administrative access should not be granted merely because a user has a provider or customer account.

---

## 6. Authentication Methods

### 6.1 Email and Password

Initial authentication may use email and password.

Requirements:

- Normalize email addresses consistently.
- Validate password requirements.
- Use Django's password hashing system.
- Return generic authentication failure messages.
- Apply appropriate rate limiting.
- Avoid exposing account existence through login errors.

### 6.2 Phone-Based Authentication

Phone-based login or OTP authentication may be introduced later.

If implemented:

- Use a trusted OTP generation and delivery mechanism.
- Set a short OTP validity period.
- Limit verification attempts.
- Prevent OTP reuse.
- Protect against repeated OTP requests.
- Avoid logging OTP values.

### 6.3 Social Login

Social login may be introduced in the future.

The backend must verify identity tokens using the relevant provider's supported verification mechanism.

The frontend must not be trusted to assert a user's identity based only on client-side profile information.

---

## 7. JWT Authentication

JWT tokens are used to authenticate API requests.

### 7.1 Token Types

**Access Token**

A short-lived token used to access protected API endpoints.

**Refresh Token**

A token used to obtain a new access token without requiring the user to log in again.

### 7.2 Token Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant API as Django API

    U->>C: Login
    C->>API: Submit credentials
    API-->>C: Access and refresh tokens

    C->>API: Protected request with access token
    API-->>C: API response

    Note over C,API: Access token expires

    C->>API: Refresh request
    API-->>C: New access token

    C->>API: Retry protected request
    API-->>C: API response
```

### 7.3 Token Configuration

Token lifetimes should be configured centrally.

Example starting configuration:

```python
from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=15),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
    "AUTH_HEADER_TYPES": ("Bearer",),
}
```

These are initial example values.

Actual lifetimes should be selected according to security requirements and user experience.

If refresh-token blacklisting is enabled, configure and maintain the required Simple JWT blacklist application.

### 7.4 Token Payload

JWT payloads should contain only the claims required for authentication and authorization.

Avoid storing:

- Passwords.
- Sensitive personal information.
- Payment information.
- Unnecessary business information.

The backend should not rely on stale role or permission claims when current authorization state must be checked.

---

## 8. Token Storage

Token storage must account for the security characteristics of each client.

### 8.1 Angular

Angular runs inside the browser and is exposed to browser-based attacks.

Preferred approaches include:

- Secure, HttpOnly, SameSite cookies where supported by the authentication architecture.
- CSRF protection when cookie-based authentication is used.
- Avoiding long-lived tokens in browser-accessible storage.
- Restricting token exposure to JavaScript.
- Applying XSS prevention measures.

If browser-accessible token storage is used, its risks must be explicitly considered.

### 8.2 Flutter

Flutter should use platform-backed secure storage for refresh tokens and other sensitive authentication data.

Recommended package:

- Flutter Secure Storage.

Avoid storing sensitive tokens in:

- SharedPreferences.
- Plain-text files.
- Debug logs.
- Application source code.

The application should clear locally stored authentication information when the user logs out.

---

## 9. Login and Logout

### 9.1 Login

The login process should:

1. Accept login credentials.
2. Validate request data.
3. Identify the account.
4. Verify the password.
5. Check whether the account is active.
6. Generate authentication tokens.
7. Return the appropriate response.

Example request:

```http
POST /api/v1/auth/login/
Content-Type: application/json
```

```json
{
  "email": "customer@example.com",
  "password": "example-password"
}
```

Example response:

```json
{
  "user": {
    "id": "USER_UUID",
    "email": "customer@example.com",
    "role": "customer"
  },
  "access": "ACCESS_TOKEN",
  "refresh": "REFRESH_TOKEN"
}
```

The example response is illustrative. The actual API contract must be defined by the backend implementation.

### 9.2 Logout

Logout should:

1. Submit the refresh token for invalidation where supported.
2. Revoke or blacklist the token where the configured strategy supports it.
3. Clear client-side authentication state.
4. Clear locally stored tokens.
5. Redirect the user to an appropriate public page.

Access tokens that are already issued may remain valid until expiration unless an additional revocation mechanism is implemented.

---

## 10. Password Security

Passwords must be protected throughout their lifecycle.

### 10.1 Password Requirements

Pellora should:

- Enforce appropriate password length requirements.
- Reject commonly compromised passwords where practical.
- Avoid arbitrary password composition rules that reduce usability.
- Support secure password changes.
- Never store plaintext passwords.
- Never log passwords.

Django's password validation framework should be configured appropriately.

### 10.2 Password Hashing

Use Django's built-in password hashing framework.

Do not implement custom password hashing.

Use a supported, secure password hasher and review its configuration periodically.

### 10.3 Password Change

Password changes should require:

- An authenticated user.
- Appropriate identity verification.
- Current password verification where applicable.
- New password validation.
- Secure password update.
- Appropriate session or refresh-token invalidation.

---

## 11. Password Reset

Password reset must not expose account existence.

### 11.1 Password Reset Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant API as Django API
    participant E as Email Service

    U->>C: Request password reset
    C->>API: Submit email address
    API->>API: Generate reset token
    API->>E: Send reset message
    API-->>C: Generic success response

    U->>C: Open reset link
    C->>API: Submit token and new password
    API->>API: Validate reset token
    API->>API: Update password
    API-->>C: Reset successful
```

### 11.2 Security Requirements

- Reset tokens must be unpredictable.
- Tokens must expire.
- Tokens must be single-use where supported.
- Reset requests must be rate-limited.
- Reset links must use HTTPS.
- Password reset must not reveal whether an email exists.
- Relevant sessions should be invalidated after a successful reset.

---

## 12. Account Verification

Pellora may require email or phone verification.

### 12.1 Email Verification

Email verification can help confirm ownership of an email address.

Requirements:

- Generate secure verification tokens.
- Apply token expiration.
- Prevent token reuse.
- Limit repeated verification requests.
- Update verification state only after successful validation.

### 12.2 Phone Verification

If phone verification is implemented:

- Use a trusted OTP delivery provider.
- Limit verification attempts.
- Apply expiration.
- Prevent OTP reuse.
- Protect against abuse and automated requests.

### 12.3 Verification Policy

The backend should determine which operations require a verified email or phone number.

Do not rely on frontend verification indicators.

---

## 13. Authorization Architecture

Authorization is enforced by Django REST Framework permissions and backend business logic.

### 13.1 Authorization Layers

1. Authentication: Is the user authenticated?
2. Role permission: Is the user permitted to perform this category of action?
3. Object permission: Does the user have access to this specific resource?
4. Business permission: Is the requested operation valid under current business rules?

### 13.2 Example

A provider requests access to a booking.

The backend must verify:

- The provider is authenticated.
- The provider account is active.
- The provider has the required permission.
- The booking belongs to the provider's business.
- The requested operation is allowed for the current booking status.

All checks must happen on the backend.

---

## 14. Role and Permission Matrix

The following is an initial authorization model.

| Operation | Customer | Provider | Staff | Administrator |
|---|---|---|---|---|
| View public providers | Yes | Yes | Yes | Yes |
| Manage own profile | Yes | Yes | Yes | As authorized |
| Manage business profile | No | Yes | Limited | As authorized |
| Manage services | No | Yes | Limited | As authorized |
| View own bookings | Yes | No | Assigned scope | As authorized |
| View business bookings | No | Yes | Assigned scope | As authorized |
| Create customer booking | Yes | As authorized | As authorized | As authorized |
| Confirm booking | No | Yes | If permitted | As authorized |
| Cancel own booking | Yes | As authorized | If permitted | As authorized |
| Manage platform users | No | No | No | Yes |

This matrix is a starting point.

Final permissions must reflect Pellora's implemented business roles and workflows.

---

## 15. Resource Ownership

Every private resource must have an ownership or access relationship.

Examples:

- Customer profiles belong to customer accounts.
- Provider profiles belong to provider accounts.
- Bookings belong to the relevant customer and provider business.
- Staff memberships connect staff accounts to authorized businesses.
- Private documents have explicitly defined access rules.

### 15.1 Ownership Validation

The backend should filter querysets according to the authenticated user's permitted scope.

Illustrative example:

```python
def get_queryset(self):
    user = self.request.user

    if user.is_superuser:
        return Booking.objects.all()

    if hasattr(user, "customer_profile"):
        return Booking.objects.filter(
            customer=user.customer_profile
        )

    if hasattr(user, "provider_profile"):
        return Booking.objects.filter(
            provider=user.provider_profile
        )

    return Booking.objects.none()
```

This example is conceptual. Actual relationships and role-resolution logic must match the implemented data model.

Object-level permissions should also be applied where appropriate.

---

## 16. Booking Authorization

Booking operations require particular attention because they affect customers, providers, and staff.

### 16.1 Customer Permissions

Customers may:

- Create their own bookings.
- View their own bookings.
- Cancel bookings when cancellation rules permit.
- Access their own booking details.

Customers must not:

- Change another customer's booking.
- Change provider-owned information.
- Directly confirm bookings unless the business workflow explicitly allows it.

### 16.2 Provider Permissions

Providers may:

- View bookings associated with their business.
- Confirm eligible booking requests.
- Reject or cancel bookings where permitted.
- Mark eligible bookings as completed.
- Manage booking operations within their business.

Providers must not modify bookings belonging to unrelated businesses.

### 16.3 Staff Permissions

Staff permissions must depend on:

- Staff membership.
- Assigned business.
- Assigned operational role.
- Specific booking access requirements.

### 16.4 Booking Status Transitions

The backend must validate status transitions.

Supported statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

The frontend must not directly control arbitrary status changes.

---

## 17. Administrative Authorization

Administrative operations require additional protection.

### 17.1 Requirements

- Separate administrative permissions from ordinary user roles.
- Restrict access to administrative endpoints.
- Require appropriate authentication.
- Record sensitive administrative actions.
- Review administrator access periodically.
- Protect administrative credentials.
- Avoid sharing administrator accounts.

### 17.2 Sensitive Operations

Examples include:

- Managing platform accounts.
- Suspending accounts.
- Changing user roles.
- Reviewing business records.
- Modifying platform configuration.
- Accessing sensitive operational information.

Administrative access should be granted only when necessary.

---

## 18. Session and Token Security

### 18.1 Access Token Expiration

Access tokens should have a limited lifetime.

This reduces the exposure window if a token is compromised.

### 18.2 Refresh Token Rotation

Where enabled, refresh-token rotation should be configured and tested.

The backend should reject revoked or blacklisted refresh tokens.

### 18.3 Concurrent Sessions

Pellora should define whether users may maintain multiple active sessions.

If session management is introduced, it should support:

- Session identification.
- Session revocation.
- Logout from individual devices.
- Logout from all devices where required.

### 18.4 Account Deactivation

When an account is disabled or suspended:

- Prevent new authenticated operations.
- Invalidate or revoke relevant sessions where supported.
- Preserve required business records.
- Apply the documented account lifecycle policy.

---

## 19. Authentication API Endpoints

Suggested API structure:

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| POST | `/api/v1/auth/register/` | Register account | No |
| POST | `/api/v1/auth/login/` | Authenticate user | No |
| POST | `/api/v1/auth/token/refresh/` | Refresh access token | Refresh token |
| POST | `/api/v1/auth/logout/` | End session | Yes |
| GET | `/api/v1/auth/me/` | Current user details | Yes |
| POST | `/api/v1/auth/password/change/` | Change password | Yes |
| POST | `/api/v1/auth/password/reset/` | Request password reset | No |
| POST | `/api/v1/auth/password/reset/confirm/` | Confirm password reset | Reset token |
| POST | `/api/v1/auth/email/verify/` | Verify email | Verification token |

These endpoints are proposed conventions, not confirmation that they already exist.

The final API contract must match the implemented backend.

---

## 20. Error Handling

Authentication and authorization errors should use consistent HTTP status codes.

| Status | Meaning | Example |
|---|---|---|
| 400 | Bad Request | Invalid request payload |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated user lacks permission |
| 404 | Not Found | Resource does not exist or is intentionally hidden |
| 429 | Too Many Requests | Authentication rate limit exceeded |

Avoid revealing internal account information through error responses.

---

## 21. Security Requirements

Authentication and authorization must follow these rules:

- Never trust user roles submitted by clients.
- Never trust ownership identifiers submitted by clients.
- Never expose passwords or password hashes.
- Never log authentication tokens.
- Enforce permissions on every protected backend operation.
- Use secure password hashing.
- Apply rate limits to sensitive authentication endpoints.
- Protect password reset and verification flows.
- Use secure token storage.
- Review access permissions periodically.
- Record important administrative actions.

---

## 22. Testing Requirements

Authentication and authorization must be covered by automated tests.

### 22.1 Authentication Tests

- Successful login.
- Invalid password.
- Unknown account.
- Disabled account.
- Expired access token.
- Invalid refresh token.
- Refresh token rotation.
- Logout behavior.
- Password reset.
- Password change.

### 22.2 Authorization Tests

- Customer accessing own booking.
- Customer attempting to access another customer's booking.
- Provider accessing own business bookings.
- Provider attempting to access another provider's bookings.
- Staff accessing assigned resources.
- Staff attempting unauthorized administrative operations.
- Unauthenticated access to protected endpoints.
- Disabled account attempting protected operations.

### 22.3 Example Test Cases

```python
def test_customer_cannot_access_another_customers_booking(
    authenticated_customer_client,
    another_customers_booking,
):
    response = authenticated_customer_client.get(
        f"/api/v1/bookings/{another_customers_booking.id}/"
    )

    assert response.status_code in (403, 404)
```

The exact expected status depends on Pellora's resource-disclosure policy.

---

## 23. Implementation Checklist

### Authentication

- [ ] Centralized user identity model.
- [ ] Secure password hashing.
- [ ] JWT authentication configured.
- [ ] Access token expiration configured.
- [ ] Refresh token rotation reviewed.
- [ ] Logout and token revocation behavior defined.
- [ ] Password reset implemented securely.
- [ ] Email or phone verification policy defined.
- [ ] Authentication rate limiting configured.

### Authorization

- [ ] User roles defined.
- [ ] Backend permission classes implemented.
- [ ] Object-level access checks implemented.
- [ ] Resource ownership enforced.
- [ ] Staff permissions scoped to business membership.
- [ ] Administrative permissions restricted.
- [ ] Booking status transitions validated by backend.

### Client Applications

- [ ] Angular authentication handling implemented.
- [ ] Flutter secure token storage implemented.
- [ ] Token expiration handled.
- [ ] Logout clears local authentication state.
- [ ] Sensitive information excluded from logs.

### Testing

- [ ] Authentication tests implemented.
- [ ] Authorization tests implemented.
- [ ] Cross-account access tests implemented.
- [ ] Token lifecycle tests implemented.
- [ ] Administrative permission tests implemented.

---

## 24. Related Documentation

- [Security Architecture](security-architecture.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Database Security](database-security.md)
- [Frontend Security](frontend-security.md)
- [Mobile Security](mobile-security.md)
- [Security Testing](security-testing.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Frontend Authentication](../frontend/authentication.md)
- [Mobile Authentication](../mobile/authentication.md)

---

## 25. Maintenance

Review this document whenever:

- Authentication mechanisms change.
- New user roles are introduced.
- New permissions are added.
- Account recovery behavior changes.
- Token configuration changes.
- New sensitive API endpoints are introduced.

Authentication and authorization must remain consistent across Angular, Flutter, and the Django backend.