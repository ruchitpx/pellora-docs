# User Roles and Permissions

## 1. Purpose

This document defines the user roles and permission model for Pellora.

Pellora supports customers, service providers, staff members, and platform administrators. Each category interacts with different parts of the platform and has different responsibilities.

The permission model ensures that users can access only the information and operations required for their role.

This document describes the proposed business-level authorization model. Exact Django permissions, database relationships, API permission classes, and frontend access rules should follow the finalized implementation.

## 2. Authorization Principles

Pellora's authorization model follows these principles.

### 2.1 Least privilege

Users should receive only the permissions necessary to perform their responsibilities.

A customer should not access provider management operations. A provider should not access another provider's private business information.

### 2.2 Backend enforcement

The backend is the authoritative enforcement point for permissions.

Angular route guards, Flutter navigation restrictions, and hidden UI controls improve the user experience but do not replace backend authorization.

Every protected operation must be validated by the backend.

### 2.3 Ownership-based access

Access to business resources should be restricted by ownership.

Examples:

- Customers can access their own bookings.
- Providers can manage their own services.
- Providers can manage their own staff.
- Staff can access only authorized provider resources.
- Administrators can access platform resources according to their administrative permissions.

### 2.4 Explicit permissions

Permissions should be defined for individual operations rather than inferred from UI visibility or client-submitted role information.

### 2.5 Separation of responsibilities

Authentication establishes who the user is.

Authorization determines what the authenticated user can do.

These responsibilities must remain separate.

## 3. User Categories

Pellora has four primary user categories.

| Role | Description |
|---|---|
| Customer | Person who discovers and books services |
| Provider | Business or professional offering services |
| Staff | Person working for a provider |
| Administrator | Authorized platform operator |

A user account may have different profile types depending on the supported account model.

The exact account-to-role relationship must be defined in the implementation.

## 4. Customer Role

A customer uses Pellora to discover and book services.

### 4.1 Customer capabilities

A customer may be allowed to:

- Register an account.
- Log in and log out.
- Manage their profile.
- View public providers.
- Browse service categories.
- View available services.
- View public provider information.
- Check appointment availability.
- Create bookings.
- View their own bookings.
- View booking details.
- Cancel eligible bookings.
- Request rescheduling where supported.
- Manage notification preferences.
- Register their mobile device for push notifications.
- Submit reviews when the review feature is available.

### 4.2 Customer restrictions

A customer must not be allowed to:

- Modify another customer's profile.
- Access another customer's private bookings.
- Change provider service prices.
- Modify provider schedules.
- Manage provider staff.
- Confirm bookings as a provider.
- Access provider administration resources.
- Perform platform administration operations.

### 4.3 Customer booking ownership

A customer should be able to access a booking only when the authenticated account is associated with that booking.

The backend must validate ownership for retrieval, updates, cancellation, and other protected actions.

## 5. Provider Role

A provider manages a business or independent professional profile.

Providers are responsible for maintaining their service offerings and appointment operations.

### 5.1 Provider capabilities

A provider may be allowed to:

- Manage their provider profile.
- Manage business information.
- Manage business locations.
- Create services.
- Update service descriptions.
- Manage service prices.
- Configure service durations.
- Activate or deactivate services.
- Manage service categories where permitted.
- Add staff members.
- Update staff information.
- Assign services to staff.
- Configure working schedules.
- Manage unavailable periods.
- View provider bookings.
- View booking details.
- Confirm eligible booking requests.
- Complete appointments.
- Mark eligible appointments as no-show.
- Cancel bookings according to policy.
- View relevant operational reports.

### 5.2 Provider restrictions

A provider must not be allowed to:

- Modify another provider's profile.
- Manage another provider's services.
- Access another provider's private bookings.
- Manage another provider's staff.
- Change platform-level configuration.
- Grant themselves administrative permissions.
- Modify audit records without authorization.

### 5.3 Provider ownership

Every provider-managed resource must be associated with an authorized provider.

Examples include:

- Services.
- Staff members.
- Working schedules.
- Unavailable periods.
- Provider locations.
- Provider bookings.

The backend must derive or validate provider ownership from authenticated context.

It must not trust a client-submitted provider ID as proof of ownership.

## 6. Staff Role

Staff members perform services for a provider.

Their permissions should be narrower than provider permissions unless the business explicitly grants additional responsibilities.

### 6.1 Staff capabilities

Depending on the provider's configuration, staff may be allowed to:

- View their own profile.
- View assigned services.
- View their working schedule.
- View assigned bookings.
- View relevant customer appointment information.
- Update permitted appointment progress.
- Manage their own unavailable periods, if supported.
- Receive booking notifications.

### 6.2 Staff restrictions

A staff member should not automatically be allowed to:

- Modify provider ownership information.
- Change provider-level settings.
- Manage other staff members.
- Change service prices.
- Access unrelated provider bookings.
- Manage provider financial information.
- Perform platform administration operations.

### 6.3 Provider-controlled staff access

The provider controls the staff member's operational responsibilities.

The provider should be able to determine which staff capabilities are available within the supported permission model.

Staff access should be revoked or restricted when the staff relationship becomes inactive.

### 6.4 Staff account distinction

A staff profile and a staff login account are separate concepts.

A provider may maintain staff records without giving every staff member direct access to Pellora.

If staff login is introduced, authentication and account ownership must be linked to the relevant staff profile.

## 7. Administrator Role

Administrators manage platform-level operations.

Administrative access should be separated into appropriate permission groups.

### 7.1 Potential administrative responsibilities

An administrator may be authorized to:

- View platform-level user information.
- Manage customer accounts.
- Review provider registrations.
- Approve or reject provider applications, if onboarding requires approval.
- Suspend or reactivate providers.
- Manage service categories.
- Investigate booking issues.
- Review reports.
- Handle support cases.
- Review audit logs.
- Manage selected platform configuration.

### 7.2 Administrative restrictions

Administrative capabilities should not be unlimited by default.

For example:

- Support staff may need booking visibility without permission to change provider configuration.
- Content administrators may manage categories without accessing private customer information.
- Read-only administrators may inspect records without modifying them.

Sensitive operations should require explicit permissions and appropriate audit records.

## 8. Permission Matrix

The following matrix provides a proposed high-level permission model.

| Operation | Customer | Provider | Staff | Administrator |
|---|---|---|---|---|
| Manage own profile | Yes | Yes | If account exists | According to permissions |
| View public providers | Yes | Yes | Yes | Yes |
| View public services | Yes | Yes | Yes | Yes |
| Create bookings | Yes | Policy-dependent | No by default | According to permissions |
| View own bookings | Yes | Yes | Assigned bookings | According to permissions |
| Confirm bookings | No | Yes | If authorized | According to permissions |
| Complete bookings | No | Yes | If authorized | According to permissions |
| Cancel bookings | Own eligible bookings | Provider bookings | If authorized | According to permissions |
| Manage services | No | Own provider | No by default | If authorized |
| Manage staff | No | Own provider | No | If authorized |
| Manage schedules | No | Own provider | Own schedule if supported | If authorized |
| Manage service categories | No | No by default | No | If authorized |
| Manage platform users | No | No | No | If authorized |
| View audit logs | No | Own permitted activity, if supported | No by default | If authorized |

This matrix is a starting point. Each operation must be mapped to explicit permissions and ownership rules.

## 9. Resource-Level Permissions

Permissions must be evaluated against both the operation and the target resource.

For example, having the provider role does not mean a user can access every provider's bookings.

A provider must also own or be explicitly authorized to manage the requested resource.

### 9.1 Example: Service management

A provider may update a service only when:

1. The request is authenticated.
2. The user has provider management permissions.
3. The service exists.
4. The service belongs to the authenticated provider.
5. The requested update is valid.

### 9.2 Example: Booking access

A booking may be accessed when:

- The authenticated customer owns the booking.
- The authenticated provider owns the booking's provider.
- The authenticated staff member is assigned and authorized.
- An administrator has the required administrative permission.

The backend should enforce these checks consistently.

## 10. Booking-Specific Permissions

Booking operations require additional business validation.

| Operation | Customer | Provider | Staff |
|---|---|---|---|
| Create booking | Yes | Not by default | Not by default |
| View booking | Own bookings | Own provider bookings | Assigned bookings |
| Confirm booking | No | Yes | If authorized |
| Complete booking | No | Yes | If authorized |
| Mark no-show | No | Yes | If authorized |
| Cancel booking | Own eligible bookings | Eligible provider bookings | If authorized |
| Request reschedule | Own eligible bookings | According to policy | Not by default |
| Approve reschedule | No | According to policy | If authorized |

The backend must validate:

- Current booking status.
- User role.
- Resource ownership.
- Allowed status transition.
- Applicable cancellation or rescheduling policy.
- Scheduling conflicts.

A user must not be able to change booking status simply by submitting a different status value.

## 11. Role Assignment and Management

Role assignment must be controlled by trusted backend operations.

### 11.1 Customer registration

New customer accounts should receive only the permissions appropriate to the registration flow.

A user must not be able to grant themselves provider or administrator privileges by submitting role information in a public registration request.

### 11.2 Provider registration

Provider registration should create or associate a provider profile through an authorized workflow.

Provider activation may depend on verification or approval requirements if those are introduced.

### 11.3 Staff assignment

Staff records should be created and managed by an authorized provider.

The provider relationship must be validated before staff permissions are granted.

### 11.4 Administrator assignment

Administrative roles must be assigned through a protected administrative process.

Public APIs must never allow users to promote themselves to administrator.

## 12. Account Status and Access

Account status and user role are different concepts.

A user may have a valid role but still be restricted because the account is inactive or suspended.

Potential account statuses include:

| Status | Description |
|---|---|
| `active` | Account can use permitted functionality |
| `inactive` | Account is not currently active |
| `suspended` | Account access is restricted |
| `pending` | Account is awaiting a required action or review |

These are proposed status values and should be aligned with the final account lifecycle.

The backend should check account status before allowing protected operations.

Provider and staff status should also be considered when determining service and booking eligibility.

## 13. Authentication and Authorization Relationship

Authentication and authorization work together.

A typical request flow:

```mermaid id="8xg4ju"
flowchart TD
    A["Client Request"] --> B["Authenticate User"]
    B --> C{"Authenticated?"}
    C -->|No| D["Reject Request"]
    C -->|Yes| E["Load User and Role Context"]
    E --> F["Check Account Status"]
    F --> G["Check Required Permission"]
    G --> H["Check Resource Ownership"]
    H --> I{"Authorized?"}
    I -->|No| J["Return Forbidden Response"]
    I -->|Yes| K["Execute Business Operation"]
```

The backend should perform authorization before exposing protected resource data or executing sensitive business operations.

## 14. API Permission Enforcement

Pellora uses Django REST Framework for its backend API.

The authorization implementation may combine:

- Authentication classes.
- Permission classes.
- Queryset filtering.
- Object-level permission checks.
- Business-service validation.
- Database constraints where appropriate.

### 14.1 Authentication

Protected API operations require a valid authenticated identity.

Authentication mechanisms are documented separately in:

`technical/backend/authentication-and-authorization.md`

### 14.2 Permission classes

Permission classes should enforce broad access requirements.

Examples include:

- Authenticated user required.
- Provider role required.
- Administrator permission required.
- Staff access required.

### 14.3 Queryset filtering

List endpoints must filter records according to the authenticated user's access scope.

For example, provider booking lists should return only bookings belonging to that provider.

### 14.4 Object-level authorization

Individual resource operations must verify ownership or explicit authorization.

Filtering a list endpoint alone is not sufficient protection for detail endpoints.

### 14.5 Business-rule authorization

Some operations require more than a role check.

For example, a provider may confirm a booking only when the booking belongs to that provider and its current status permits confirmation.

## 15. Frontend and Mobile Access Control

Angular and Flutter clients should provide role-appropriate interfaces.

### Angular

The web application may use:

- Route guards.
- Permission-aware navigation.
- Role-specific layouts.
- Conditional action visibility.
- Restricted administrative screens.

### Flutter

The mobile application may use:

- Role-aware navigation.
- Protected routes.
- Permission-aware actions.
- Session-aware UI.
- Appropriate handling of unauthorized responses.

These controls improve usability but must never be considered security boundaries.

The backend must independently validate every protected request.

## 16. Permission Naming Conventions

Permissions should use clear, consistent names.

A proposed convention is:

`<resource>.<action>`

Examples:

| Permission | Meaning |
|---|---|
| `profile.view` | View permitted profile information |
| `profile.update` | Update permitted profile information |
| `provider.manage` | Manage provider resources |
| `service.create` | Create a service |
| `service.update` | Update a service |
| `staff.manage` | Manage staff |
| `availability.manage` | Manage availability |
| `booking.view` | View authorized bookings |
| `booking.confirm` | Confirm eligible bookings |
| `booking.cancel` | Cancel eligible bookings |
| `booking.complete` | Mark eligible bookings completed |
| `category.manage` | Manage service categories |
| `audit.view` | View authorized audit records |

These names are illustrative and may be implemented using Django permissions, custom DRF permissions, or a combination.

## 17. Security Requirements

The permission system must protect against common authorization vulnerabilities.

Important requirements include:

- Never trust client-submitted role values.
- Validate ownership on every protected resource.
- Prevent insecure direct object reference vulnerabilities.
- Restrict administrative operations.
- Filter list endpoints by access scope.
- Validate staff-provider relationships.
- Prevent unauthorized booking status changes.
- Recheck permissions after account suspension.
- Avoid exposing private data through error messages.
- Record sensitive administrative actions.
- Test both allowed and denied access scenarios.

## 18. Authorization Testing

Authorization tests should cover every role and relevant resource boundary.

Examples:

| Test scenario | Expected result |
|---|---|
| Customer accesses own booking | Allowed |
| Customer accesses another customer's booking | Denied |
| Provider accesses own service | Allowed |
| Provider accesses another provider's service | Denied |
| Provider manages own staff | Allowed |
| Provider manages another provider's staff | Denied |
| Assigned staff views permitted booking | Allowed |
| Unassigned staff accesses restricted booking | Denied |
| Customer confirms booking | Denied |
| Provider confirms eligible own booking | Allowed |
| Suspended account performs protected operation | Denied |
| Ordinary user grants themselves admin access | Denied |
| Administrator performs permitted operation | Allowed |

Tests should also verify object-level access, list filtering, account status checks, and booking business rules.

## 19. Related Documentation

- [Domain Overview](domain-overview.md)
- [Business Model](business-model.md)
- [Customer Domain](customer-domain.md)
- [Provider Domain](provider-domain.md)
- [Provider Onboarding](provider-onboarding.md)
- [Staff Management](staff-management.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Business Rules](business-rules.md)
- [Backend Authentication and Authorization](../backend/authentication-and-authorization.md)
- [API Security](../api/api-security.md)
- [Security Architecture](../security/security-architecture.md)
- [Security Checklist](../security/security-checklist.md)

---

**Document status:** Initial role and permission model.

**Important:** The role categories and ownership principles establish the intended authorization model. Exact permissions, staff login behavior, administrator groups, and account lifecycle values must be finalized during implementation.