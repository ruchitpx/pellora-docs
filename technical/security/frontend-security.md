# Pellora Frontend Security

## 1. Purpose

This document defines security requirements for the Pellora Angular frontend.

The frontend is responsible for presenting information and interacting with the backend API. It must protect user sessions, handle sensitive information carefully, and prevent common browser-based security vulnerabilities.

Frontend security applies to:

- Customer-facing booking interfaces.
- Provider dashboards.
- Staff interfaces.
- Administrative interfaces.
- Authentication and account management.
- API communication.
- Browser storage.
- File uploads.
- Third-party frontend integrations.

The Angular frontend is not a trusted security boundary. All important business rules, permissions, and data access restrictions must be enforced by the Django backend.

---

## 2. Security Principles

Pellora frontend development follows these principles.

### 2.1 Backend as the Security Authority

The backend must enforce:

- Authentication.
- Authorization.
- Resource ownership.
- Booking permissions.
- Provider access restrictions.
- Staff permissions.
- Administrative permissions.
- Business rules.

Angular route guards and UI restrictions improve user experience but do not replace backend authorization.

### 2.2 Least Privilege

Users should only see and interact with functionality permitted by their assigned roles.

### 2.3 Secure by Default

Frontend functionality should avoid exposing sensitive information or allowing unsafe operations.

### 2.4 Defense in Depth

Use multiple security controls, including:

- Angular's built-in security mechanisms.
- Secure API communication.
- Content Security Policy.
- Appropriate authentication handling.
- Input validation.
- Safe output rendering.
- Dependency management.
- Security testing.

---

## 3. Angular Security Architecture

Pellora uses Angular and TypeScript for its web frontend.

```mermaid
flowchart TB
    A["Browser"] --> B["Angular Application"]
    B --> C["Authentication Services"]
    B --> D["Feature Components"]
    B --> E["API Services"]
    C --> E
    D --> E
    E --> F["HTTPS"]
    F --> G["Django REST API"]
    G --> H["Backend Authentication and Authorization"]
    H --> I["PostgreSQL"]
```

### Responsibilities

| Layer | Security Responsibility |
|---|---|
| Browser | Protect browser session and local application state |
| Angular | Secure rendering and controlled interaction |
| Authentication services | Manage authentication state |
| Route guards | Control navigation experience |
| API services | Centralize backend communication |
| Django backend | Enforce actual security policies |
| PostgreSQL | Maintain persistent data integrity |

---

## 4. Authentication Security

Pellora uses JWT-based authentication through the Django backend.

The frontend must handle authentication credentials carefully.

### Requirements

- Use HTTPS in production.
- Avoid exposing credentials in URLs.
- Protect access and refresh tokens.
- Handle expired sessions.
- Clear sensitive state on logout.
- Avoid logging authentication information.
- Prevent unauthorized users from accessing protected interfaces.

### 4.1 Token Storage

Where the authentication architecture supports it, prefer:

- HttpOnly cookies.
- Secure cookies.
- Appropriate SameSite settings.
- CSRF protection for cookie-authenticated requests.

HttpOnly cookies prevent ordinary JavaScript from reading the cookie value.

If browser-accessible token storage is required by the chosen architecture, evaluate the associated XSS risks carefully.

Do not treat local storage as a secure secret store.

### 4.2 Token Expiration

The frontend should handle expired access tokens consistently.

Possible behavior:

1. Receive an authentication failure.
2. Attempt a refresh when supported.
3. Retry the original request safely when appropriate.
4. Clear authentication state if refresh fails.
5. Redirect the user to authentication.

Avoid infinite refresh loops.

### 4.3 Logout

Logout should:

- Clear local authentication state.
- Remove sensitive cached information.
- Revoke or invalidate refresh credentials through the backend where supported.
- Navigate to an appropriate public page.

---

## 5. Authorization and Route Protection

Angular route guards can prevent unauthorized navigation.

They are not a substitute for backend authorization.

### Example

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';

export const authenticatedGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/login']);
};
```

### Role-Based Navigation

The frontend may display different interfaces for:

- Customers.
- Providers.
- Staff.
- Administrators.

However, a user must not gain additional permissions by modifying browser state or manually navigating to a restricted route.

The backend must verify every protected API operation.

---

## 6. Cross-Site Scripting (XSS)

Cross-Site Scripting occurs when malicious content is executed in a user's browser.

Angular provides built-in protections for common unsafe rendering scenarios.

### 6.1 Safe Template Binding

Prefer normal Angular interpolation:

```html
<p>{{ provider.description }}</p>
```

Angular escapes interpolated text.

Avoid manually inserting untrusted HTML.

### 6.2 Avoid Unsafe DOM Operations

Avoid:

- Direct manipulation of `innerHTML`.
- Unsafe HTML insertion.
- Untrusted DOM APIs.
- Unnecessary use of `ElementRef`.
- Third-party scripts that execute untrusted content.

### 6.3 Angular Sanitization

Angular sanitizes values in supported template contexts.

Do not bypass sanitization without a carefully reviewed requirement.

Avoid using:

```typescript
bypassSecurityTrustHtml()
```

or related bypass methods with untrusted input.

### 6.4 Rich Text

If Pellora introduces rich-text descriptions:

- Sanitize HTML using a maintained sanitization library.
- Define an explicit allowed-content policy.
- Remove scripts and dangerous attributes.
- Test malicious input.
- Avoid rendering raw user-generated HTML.

---

## 7. Cross-Site Request Forgery (CSRF)

CSRF is relevant when authentication relies on automatically attached browser credentials, especially cookies.

### Requirements

If cookie-based authentication is used:

- Enable appropriate Django CSRF protection.
- Configure trusted origins.
- Use secure cookie settings.
- Send CSRF tokens with protected requests.
- Validate state-changing requests.
- Configure SameSite behavior appropriately.

Do not assume that CORS configuration prevents CSRF.

If authentication uses browser-accessible bearer tokens instead, evaluate its different threat model, particularly XSS exposure.

The final CSRF implementation must match the selected authentication architecture.

---

## 8. Cross-Origin Resource Sharing (CORS)

CORS controls which browser origins may access API responses.

The Django backend should allow only approved frontend origins.

### Requirements

- Avoid unrestricted wildcard origins in production.
- Configure allowed origins explicitly.
- Enable credentialed requests only when required.
- Review development and production origin differences.
- Avoid treating CORS as authorization.

CORS is a browser-enforced access mechanism, not a replacement for API authentication or permissions.

---

## 9. Content Security Policy (CSP)

Content Security Policy reduces the risk of certain browser-based attacks.

Pellora should define a CSP appropriate to its frontend architecture.

### Recommended Directives

| Directive | Purpose |
|---|---|
| `default-src` | Default resource restrictions |
| `script-src` | Allowed script sources |
| `style-src` | Allowed style sources |
| `img-src` | Allowed image sources |
| `connect-src` | Allowed API and network connections |
| `font-src` | Allowed font sources |
| `object-src` | Restrict embedded objects |
| `base-uri` | Restrict document base URLs |
| `frame-ancestors` | Restrict embedding by other sites |
| `form-action` | Restrict form submission destinations |

Illustrative policy:

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self';
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
  connect-src 'self' https://api.example.com;
```

The actual policy must account for the application's assets, fonts, APIs, and integrations.

Avoid adding broad unsafe directives simply to resolve deployment issues.

Use nonces or hashes where required by the selected deployment architecture.

Test CSP in report-only mode before enforcing a new policy in production.

---

## 10. Security Headers

The frontend hosting layer should configure appropriate HTTP security headers.

Recommended headers include:

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` | Enforce HTTPS |
| `Content-Security-Policy` | Restrict browser resource loading |
| `X-Content-Type-Options` | Prevent MIME-type sniffing |
| `Referrer-Policy` | Control referrer information |
| `Permissions-Policy` | Restrict browser capabilities |
| `X-Frame-Options` | Legacy framing protection |

`frame-ancestors` in CSP is the preferred modern mechanism for controlling embedding.

Header configuration should be coordinated with the frontend hosting infrastructure.

---

## 11. Input Validation

Frontend validation improves usability but cannot guarantee data security.

All important validation must also be performed by the backend.

### Examples

- Email format.
- Phone number format.
- Required fields.
- Date and time selection.
- Service selection.
- Booking location.
- Address fields.
- File size and type.

### Angular Reactive Forms

Use Angular Reactive Forms for structured form validation.

```typescript
import { FormControl, FormGroup, Validators } from '@angular/forms';

export const bookingForm = new FormGroup({
  serviceId: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required],
  }),

  bookingDate: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required],
  }),
});
```

The backend must independently validate submitted values.

Never trust client-side validation as the only security control.

---

## 12. API Communication Security

All communication with the Pellora backend must use HTTPS in production.

### Requirements

- Use a centralized Angular API service.
- Avoid hardcoded credentials.
- Avoid exposing tokens in URLs.
- Validate response handling.
- Handle authentication failures consistently.
- Avoid sending unnecessary personal information.
- Restrict API access to approved endpoints.

### API Interceptors

Angular HTTP interceptors may be used for:

- Authentication headers where appropriate.
- Error handling.
- Request correlation identifiers.
- Consistent request configuration.

Interceptors must not expose secrets or log sensitive request data.

---

## 13. Sensitive Data Exposure

The frontend should display only information required by the current user and workflow.

### Examples of Sensitive Information

- Customer home addresses.
- Personal contact details.
- Booking history.
- Authentication state.
- Private provider documents.
- Internal administrative information.

### Requirements

- Avoid exposing sensitive data in URLs.
- Avoid placing personal information in query parameters.
- Avoid unnecessary browser caching.
- Clear sensitive state after logout.
- Avoid displaying private information in public pages.
- Avoid including sensitive details in error messages.

The backend must return only fields the current user is authorized to access.

---

## 14. Browser Storage

Browser storage should be used carefully.

### Local Storage

Appropriate for non-sensitive preferences where necessary.

Examples:

- Theme preference.
- Non-sensitive UI settings.

Avoid storing:

- Passwords.
- Private API keys.
- Sensitive customer records.
- Long-lived authentication credentials without a reviewed security design.

### Session Storage

May be used for temporary non-sensitive interface state.

### Cookies

Authentication cookies should use appropriate security attributes:

- `HttpOnly`
- `Secure`
- `SameSite`

Cookie configuration must align with the backend authentication and CSRF architecture.

### Cache Management

Avoid caching sensitive API responses in shared browser caches.

Use suitable cache-control policies for authenticated and private responses.

---

## 15. File Upload Security

The frontend may allow users to upload:

- Profile images.
- Provider business images.
- Service images.
- Supporting documents.

Frontend validation should check:

- File size.
- File extension.
- Expected MIME type.
- Allowed file categories.

However, browser-provided file metadata can be manipulated.

The backend must independently verify file content, type, size, and authorization.

The frontend should not assume a file is safe merely because it passes client-side validation.

---

## 16. Dependency Security

Angular applications depend on third-party packages.

Dependencies must be maintained and reviewed.

### Requirements

- Use maintained packages.
- Remove unused dependencies.
- Review dependency updates.
- Monitor security advisories.
- Run dependency vulnerability scans.
- Avoid untrusted packages.
- Commit and review lockfiles.
- Upgrade vulnerable dependencies promptly.

Useful commands:

```bash
npm audit
npm outdated
```

Review audit results before applying fixes.

Do not blindly apply dependency updates that may introduce breaking changes.

---

## 17. Third-Party Scripts and Integrations

Third-party scripts can access browser application context and may introduce security risks.

Examples include:

- Analytics scripts.
- Maps integrations.
- Customer support widgets.
- Payment interface libraries.

Requirements:

- Use trusted providers.
- Load only required scripts.
- Review permissions and data collection.
- Apply CSP restrictions.
- Avoid exposing authentication tokens.
- Review third-party updates.
- Remove unused integrations.

Where supported, use Subresource Integrity for externally hosted static resources.

---

## 18. Error Handling

Frontend error messages must not expose internal implementation details.

Avoid displaying:

- Stack traces.
- Database errors.
- Internal server paths.
- Authentication tokens.
- Secret values.
- Unnecessary personal information.

Provide user-friendly messages.

Detailed diagnostics should be recorded through approved logging mechanisms with sensitive data redacted.

---

## 19. Open Redirect Protection

Redirect destinations should be validated.

Do not blindly redirect users to arbitrary URLs received from query parameters or external input.

For authentication return paths:

- Prefer internal application routes.
- Validate destination paths.
- Reject dangerous schemes.
- Reject untrusted external domains unless explicitly allowed.

This helps prevent phishing and authentication-flow abuse.

---

## 20. Clickjacking Protection

Pellora should restrict unauthorized embedding of its application in third-party websites.

Use appropriate CSP `frame-ancestors` configuration.

Where required for legacy compatibility, configure `X-Frame-Options`.

Review any legitimate embedding requirements before applying restrictive policies.

---

## 21. Production Build Security

Production Angular builds must use production configuration.

### Requirements

- Disable development debugging features.
- Do not include development credentials.
- Do not include private environment variables.
- Avoid unnecessary source map publication.
- Configure secure HTTP headers.
- Enforce HTTPS.
- Review production dependencies.
- Verify API endpoint configuration.

Source maps may be retained privately for error diagnosis, but should not be publicly exposed without an explicit decision.

---

## 22. Frontend Security Testing

Security testing should cover common browser and application threats.

### Authentication

- Unauthenticated users cannot access protected pages.
- Expired sessions are handled correctly.
- Logout clears sensitive state.
- Invalid authentication responses are handled safely.

### Authorization

- Restricted navigation is blocked in the interface.
- Direct API access is rejected by the backend.
- Users cannot access another user's private information.

### XSS

- User-generated text is rendered safely.
- Malicious HTML is not executed.
- Unsafe sanitization bypasses are absent.

### CSRF and CORS

- Cookie-authenticated state-changing requests use CSRF protection.
- Unauthorized origins are rejected by the browser where applicable.
- Credential handling follows the configured authentication model.

### Storage

- Sensitive information is not unnecessarily persisted.
- Logout clears sensitive application state.
- Private responses are not cached inappropriately.

### Dependencies

- Vulnerable dependencies are identified.
- Security updates are reviewed.
- Lockfiles are maintained.

Use Playwright for browser-level security-related end-to-end tests where appropriate.

---

## 23. Frontend Security Checklist

### Authentication

- [ ] Authentication state is handled consistently.
- [ ] Tokens or cookies are protected appropriately.
- [ ] Logout clears sensitive state.
- [ ] Session expiration is handled safely.

### Authorization

- [ ] Route guards protect restricted navigation.
- [ ] Backend authorization is enforced independently.
- [ ] Sensitive UI elements are role-aware.
- [ ] Private information is not exposed unnecessarily.

### Browser Security

- [ ] Angular sanitization is used appropriately.
- [ ] Unsafe DOM operations are avoided.
- [ ] CSP is configured.
- [ ] Security headers are configured.
- [ ] HTTPS is enforced.

### API Security

- [ ] API communication uses HTTPS.
- [ ] CORS is restricted appropriately.
- [ ] CSRF is configured for cookie-based authentication.
- [ ] Sensitive values are not placed in URLs.
- [ ] Error responses do not reveal internal details.

### Dependencies and Deployment

- [ ] Dependencies are reviewed.
- [ ] Vulnerability scans are performed.
- [ ] Production builds exclude private credentials.
- [ ] Source map exposure is reviewed.
- [ ] Third-party scripts are controlled.

---

## 24. Related Documentation

- [Security Architecture](security-architecture.md)
- [Authentication and Authorization](authentication-and-authorization.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Security Testing](security-testing.md)
- [Vulnerability Management](vulnerability-management.md)
- [Frontend Authentication](../frontend/authentication.md)
- [Frontend API Integration](../frontend/api-integration.md)
- [Frontend Error Handling](../frontend/error-handling.md)
- [Frontend Accessibility](../frontend/accessibility.md)
- [Frontend Build and Deployment](../frontend/build-and-deployment.md)

---

## 25. Maintenance

Review this document whenever:

- Angular is upgraded.
- Authentication architecture changes.
- New browser storage mechanisms are introduced.
- Third-party scripts are added.
- New frontend features handle sensitive information.
- Hosting or security-header configuration changes.
- A frontend security vulnerability is identified.

Frontend security must be maintained throughout development, testing, deployment, and ongoing application maintenance.