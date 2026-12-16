# Authentication Endpoints

## 1. Purpose

This document describes the authentication endpoints exposed by the Pellora REST API.

Authentication allows customers, providers, staff members, and administrators to securely access the platform.

Pellora uses Django REST Framework with JWT-based authentication through Django REST Framework Simple JWT.

Authentication is handled by the backend and shared by the Angular web application and Flutter mobile application.

## 2. Authentication architecture

The authentication flow follows this structure:

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Authentication API"]
    B --> C["Validate Credentials"]
    C --> D["Django User System"]
    D --> E["Generate JWT Tokens"]
    E --> F["Return Authentication Response"]
    F --> A
    A --> G["Protected API Request"]
    G --> H["JWT Authentication"]
    H --> I["Permission Checks"]
    I --> J["API Resource"]
```

The backend is responsible for:

- Validating credentials.
- Creating user accounts.
- Generating and validating JWTs.
- Refreshing access tokens.
- Revoking refresh tokens where supported.
- Enforcing account status restrictions.
- Enforcing authorization and permissions.
- Managing password reset and verification workflows.

The frontend must never be treated as the authority for authentication or authorization.

## 3. Base URL

Local development:

```text
http://localhost:8000/api/v1/
```

Illustrative production structure:

```text
https://api.example.com/api/v1/
```

The production hostname has not yet been finalized.

## 4. Authentication endpoints overview

The following endpoint paths are proposed API contracts.

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| POST | `/auth/register/` | Register a new account | Public |
| POST | `/auth/login/` | Authenticate a user | Public |
| POST | `/auth/token/refresh/` | Refresh access token | Refresh token |
| POST | `/auth/logout/` | Log out and revoke refresh token | Authenticated |
| GET | `/auth/me/` | Retrieve current user | Authenticated |
| POST | `/auth/password/change/` | Change password | Authenticated |
| POST | `/auth/password/reset/` | Request password reset | Public |
| POST | `/auth/password/reset/confirm/` | Confirm password reset | Public |
| POST | `/auth/email/verify/` | Verify email address | Public |
| POST | `/auth/email/resend-verification/` | Resend verification email | Authenticated |

The final endpoint list should match the implemented backend.

## 5. User registration

### Endpoint

```http
POST /api/v1/auth/register/
```

### Purpose

Creates a new Pellora user account.

Registration may support customer and provider account types.

Provider onboarding may require additional information and verification before provider services become publicly bookable.

### Example request

```json
{
  "full_name": "Aarav Sharma",
  "email": "aarav@example.com",
  "phone_number": "+919876543210",
  "password": "StrongPassword123!",
  "account_type": "customer"
}
```

### Example success response

```json
{
  "success": true,
  "message": "Account created successfully.",
  "data": {
    "id": 101,
    "full_name": "Aarav Sharma",
    "email": "aarav@example.com",
    "account_type": "customer",
    "is_email_verified": false
  }
}
```

### Validation requirements

- Full name must be valid.
- Email must have a valid format.
- Email uniqueness must be enforced according to account policy.
- Phone number must follow the accepted format.
- Password must satisfy configured password validation rules.
- Account type must be allowed.
- Client-supplied privileged roles must be rejected.

The backend must assign privileged roles through controlled administrative or onboarding workflows.

### Possible status codes

- `201 Created` — Account created.
- `400 Bad Request` — Validation failure.
- `409 Conflict` — Account conflict, if this response convention is adopted.
- `429 Too Many Requests` — Rate limit exceeded.

## 6. User login

### Endpoint

```http
POST /api/v1/auth/login/
```

### Purpose

Authenticates a user using supported credentials.

### Example request

```json
{
  "email": "aarav@example.com",
  "password": "StrongPassword123!"
}
```

The login identifier may be email, phone number, or another configured credential.

### Example success response

```json
{
  "success": true,
  "message": "Login successful.",
  "data": {
    "access": "<access_token>",
    "refresh": "<refresh_token>",
    "user": {
      "id": 101,
      "full_name": "Aarav Sharma",
      "email": "aarav@example.com",
      "account_type": "customer"
    }
  }
}
```

The response structure depends on the selected token transport strategy.

For browser clients, secure HttpOnly cookies may be preferred where the authentication architecture supports them. Flutter can use platform-backed secure storage.

### Authentication requirements

- Validate credentials on the backend.
- Reject invalid credentials without exposing sensitive details.
- Check whether the account is active.
- Apply account verification requirements where configured.
- Apply login throttling.
- Record relevant security events.
- Never log passwords or authentication tokens.

### Possible status codes

- `200 OK` — Login successful.
- `400 Bad Request` — Invalid request.
- `401 Unauthorized` — Invalid credentials.
- `403 Forbidden` — Account restricted or verification required, where applicable.
- `429 Too Many Requests` — Rate limit exceeded.

## 7. Access token and refresh token

Pellora uses JWT access and refresh tokens.

### Access token

The access token is sent with protected API requests.

Example:

```http
Authorization: Bearer <access_token>
```

Responsibilities:

- Identify the authenticated user.
- Establish the authentication context.
- Allow the backend to perform permission checks.
- Provide short-lived API access.

### Refresh token

The refresh token is used to obtain a new access token.

It should be stored and transmitted more carefully than an access token because it can provide continued access to the account.

### Proposed token configuration

The following values are initial examples, not finalized production settings:

| Setting | Example |
|---|---|
| Access token lifetime | 15 minutes |
| Refresh token lifetime | 7 days |
| Refresh rotation | Enabled |
| Refresh token blacklist | Enabled |

Token lifetimes should be reviewed against security requirements and user experience.

## 8. Token refresh

### Endpoint

```http
POST /api/v1/auth/token/refresh/
```

### Purpose

Obtains a new access token using a valid refresh token.

### Example request

```json
{
  "refresh": "<refresh_token>"
}
```

### Example response

```json
{
  "access": "<new_access_token>",
  "refresh": "<new_refresh_token>"
}
```

A replacement refresh token may be returned when token rotation is enabled.

### Requirements

- Validate the refresh token.
- Reject expired or revoked tokens.
- Apply token rotation where configured.
- Blacklist previously rotated tokens where supported.
- Prevent reuse of revoked refresh tokens.
- Avoid logging token values.

### Possible status codes

- `200 OK` — Token refreshed.
- `400 Bad Request` — Invalid request.
- `401 Unauthorized` — Invalid, expired, or revoked refresh token.

## 9. User logout

### Endpoint

```http
POST /api/v1/auth/logout/
```

### Purpose

Ends the current authenticated session.

Where refresh-token blacklisting is implemented, the backend should revoke the submitted refresh token.

### Example request

```json
{
  "refresh": "<refresh_token>"
}
```

### Example response

```json
{
  "success": true,
  "message": "Logged out successfully."
}
```

### Requirements

- Require authentication where the endpoint is designed for authenticated sessions.
- Validate refresh-token ownership and validity.
- Revoke the refresh token where supported.
- Clear authentication cookies when cookie-based authentication is used.
- Clear locally stored credentials in the client.
- Ensure revoked refresh tokens cannot be reused.

Access tokens may remain valid until expiration unless a separate access-token revocation mechanism is implemented.

## 10. Current user profile

### Endpoint

```http
GET /api/v1/auth/me/
```

### Purpose

Returns the authenticated user's account information.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 101,
    "full_name": "Aarav Sharma",
    "email": "aarav@example.com",
    "phone_number": "+919876543210",
    "account_type": "customer",
    "is_email_verified": true,
    "is_active": true
  }
}
```

### Requirements

- Require authentication.
- Return only fields the user is allowed to access.
- Never expose password hashes or internal security fields.
- Derive the user identity from the authenticated request.
- Do not accept another user's ID to determine the current profile.

## 11. Change password

### Endpoint

```http
POST /api/v1/auth/password/change/
```

### Purpose

Allows an authenticated user to change their password.

### Example request

```json
{
  "current_password": "OldPassword123!",
  "new_password": "NewStrongPassword456!"
}
```

### Requirements

- Require authentication.
- Verify the current password.
- Validate the new password.
- Prevent accidental password disclosure.
- Apply session and token revocation policy where appropriate.
- Notify the user about successful password changes.

A password change may require other active sessions to be revoked, depending on the session security policy.

## 12. Request password reset

### Endpoint

```http
POST /api/v1/auth/password/reset/
```

### Purpose

Starts the password recovery process.

### Example request

```json
{
  "email": "aarav@example.com"
}
```

### Example response

```json
{
  "success": true,
  "message": "If an account exists for this address, password reset instructions will be sent."
}
```

The response should not reveal whether an email address belongs to an existing account.

### Requirements

- Validate the submitted email.
- Generate a secure, time-limited reset token.
- Send reset instructions through the configured email integration.
- Rate-limit repeated requests.
- Avoid account enumeration.
- Record relevant security events.
- Do not log reset tokens.

## 13. Confirm password reset

### Endpoint

```http
POST /api/v1/auth/password/reset/confirm/
```

### Purpose

Allows a user to set a new password using a valid reset token.

### Example request

```json
{
  "uid": "<encoded_user_identifier>",
  "token": "<password_reset_token>",
  "new_password": "NewStrongPassword456!"
}
```

### Requirements

- Validate the reset token.
- Verify token expiration.
- Verify the account associated with the token.
- Validate the new password.
- Prevent token reuse.
- Apply the configured session revocation policy.
- Notify the user after successful completion.

## 14. Email verification

### Endpoint

```http
POST /api/v1/auth/email/verify/
```

### Purpose

Verifies the user's email address.

### Example request

```json
{
  "token": "<email_verification_token>"
}
```

### Example response

```json
{
  "success": true,
  "message": "Email verified successfully."
}
```

### Requirements

- Generate secure verification tokens.
- Enforce token expiration.
- Prevent token reuse.
- Associate the token with the correct account.
- Update the verification status.
- Record successful verification.

Email verification requirements may differ between customers and providers.

## 15. Resend verification email

### Endpoint

```http
POST /api/v1/auth/email/resend-verification/
```

### Purpose

Requests a new email verification message.

### Example response

```json
{
  "success": true,
  "message": "If verification is available, instructions will be sent."
}
```

### Requirements

- Apply request throttling.
- Avoid exposing unnecessary account information.
- Prevent excessive email delivery.
- Invalidate previous tokens where appropriate.
- Record delivery attempts.

## 16. Authentication and authorization distinction

Authentication confirms who the user is.

Authorization determines what the user is allowed to do.

For Pellora:

| User category | Example capabilities |
|---|---|
| Customer | Manage own profile and bookings |
| Provider | Manage own provider profile and services |
| Staff | Access assigned operational resources |
| Administrator | Access authorized administrative functions |

These permissions are conceptual. Exact roles and permissions must match the implemented account and authorization model.

Every protected endpoint must enforce authorization on the backend.

## 17. Client-side token handling

### Angular

The Angular application should:

- Use a centralized authentication service.
- Attach access credentials to protected API requests.
- Handle expired access tokens.
- Coordinate token refresh requests.
- Prevent repeated refresh attempts.
- Clear authentication state after logout.
- Avoid exposing credentials in application logs.

If browser cookies are used, configure Secure, HttpOnly, and appropriate SameSite attributes. Apply CSRF protection to state-changing requests where required.

### Flutter

The Flutter application should:

- Use secure platform-backed storage for credentials.
- Avoid storing tokens in ordinary preferences.
- Attach access tokens through the API client.
- Refresh expired access tokens safely.
- Clear credentials on logout.
- Handle invalid or revoked tokens.
- Avoid including credentials in crash reports.

## 18. Authentication error handling

Authentication endpoints should follow the shared API error format.

Example:

```json
{
  "success": false,
  "error": {
    "code": "invalid_credentials",
    "message": "Unable to authenticate with the provided credentials."
  }
}
```

Possible error codes include:

| Error code | Meaning |
|---|---|
| `invalid_credentials` | Login credentials are invalid |
| `account_inactive` | Account is inactive |
| `token_expired` | Token has expired |
| `token_invalid` | Token is invalid |
| `token_revoked` | Token has been revoked |
| `verification_required` | Account verification is required |
| `password_validation_failed` | Password does not meet requirements |
| `rate_limit_exceeded` | Too many requests |

Error messages must not expose passwords, tokens, internal user records, or sensitive account information.

## 19. Security requirements

Authentication endpoints are sensitive and require additional protection.

Required safeguards include:

- HTTPS for all non-local environments.
- Secure password hashing through Django's password system.
- Strong password validation.
- Login and password-reset throttling.
- Secure token generation.
- Refresh-token rotation and revocation where configured.
- Account status validation.
- Protection against account enumeration.
- CSRF protection when cookie-based authentication is used.
- No credential or token logging.
- Security-event auditing.
- Controlled session invalidation.
- Monitoring of suspicious authentication activity.

The frontend must not be trusted to enforce authentication rules.

## 20. Authentication testing checklist

### Registration

- [ ] Valid registration succeeds.
- [ ] Duplicate account identifiers are handled.
- [ ] Invalid email is rejected.
- [ ] Weak password is rejected.
- [ ] Privileged account types cannot be self-assigned.

### Login

- [ ] Valid credentials succeed.
- [ ] Invalid credentials fail.
- [ ] Inactive accounts are handled.
- [ ] Verification requirements are enforced.
- [ ] Rate limiting works.

### Tokens

- [ ] Access token authenticates protected requests.
- [ ] Expired access token is rejected.
- [ ] Valid refresh token generates a new access token.
- [ ] Expired refresh token is rejected.
- [ ] Revoked refresh token cannot be reused.
- [ ] Token rotation behaves correctly.

### Password management

- [ ] Password change verifies the current password.
- [ ] Password reset request does not reveal account existence.
- [ ] Invalid reset tokens are rejected.
- [ ] Expired reset tokens are rejected.
- [ ] Successful password reset follows session revocation policy.

### Email verification

- [ ] Valid verification token succeeds.
- [ ] Invalid token is rejected.
- [ ] Expired token is rejected.
- [ ] Reused token is rejected.
- [ ] Resend requests are rate-limited.

### Client integration

- [ ] Angular authentication works.
- [ ] Flutter authentication works.
- [ ] Token refresh is handled correctly.
- [ ] Logout clears local credentials.
- [ ] Protected routes and API resources enforce authorization.

## 21. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Design Guidelines](api-design-guidelines.md)
- [API Versioning](api-versioning.md)
- [User Endpoints](user-endpoints.md)
- [Error Response Format](error-response-format.md)
- [API Security](api-security.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [Frontend Authentication](../frontend/authentication.md)
- [Mobile Authentication](../mobile/authentication.md)
- [Security Architecture](../security/security-architecture.md)

---

**Document status:** Authentication API specification.

**Important:** Endpoint paths, payloads, response formats, token lifetimes, and verification policies are proposed contracts. Finalize them against the actual Django implementation and OpenAPI schema.