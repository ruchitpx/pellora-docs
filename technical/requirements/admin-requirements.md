# Admin Requirements

## 1. Purpose

This document defines the requirements for Pellora's administrative functionality.

The administration system enables authorized personnel to manage platform operations, oversee customer and provider accounts, monitor bookings, maintain service categories, investigate issues, and review operational activity.

Administrative functionality must follow least-privilege access, clear authorization boundaries, and auditable actions.

## 2. Scope

Administrative capabilities include:

- Administrator authentication and access.
- Role and permission management.
- Customer account management.
- Provider account management.
- Staff and service oversight.
- Service category management.
- Booking oversight.
- Review moderation.
- Notification oversight.
- Media and content management.
- Operational dashboards and reports.
- Audit log access.
- Support and issue investigation.
- Platform configuration where authorized.

Payment administration is conditional on future payment functionality.

## 3. Requirement Identification

Admin requirements use the identifier format:

`FR-ADMIN-<NUMBER>`

Example:

`FR-ADMIN-001`

Each requirement should include:

- Requirement ID.
- Description.
- Priority.
- Status.
- Acceptance criteria.
- Related permissions.
- Related test cases.

## 4. Administrator Roles

The following roles are proposed for the administration system.

| Role | Responsibility |
|---|---|
| Platform Administrator | Broad platform configuration and administrative access |
| Operations Administrator | Provider, booking, and operational management |
| Support Administrator | Customer and provider support activities |
| Content Administrator | Service category and content management |
| Read-Only Administrator | View authorized administrative information without modification |

These roles are proposed examples, not finalized production roles.

### 4.1 Role-Based Access Control

**FR-ADMIN-001 — Role-Based Administrative Access**

**Priority:** Must Have  
**Status:** Proposed

The system must restrict administrative functionality according to assigned permissions.

Acceptance criteria:

- Every administrative account has an assigned role or permission set.
- Permissions are enforced by the backend.
- Unauthorized actions are rejected.
- Read-only roles cannot perform modification operations.
- Sensitive operations require explicit permissions.
- Permission changes are recorded in audit history.

### 4.2 Administrator Authentication

**FR-ADMIN-002 — Secure Administrator Authentication**

**Priority:** Must Have  
**Status:** Proposed

The system must provide secure authentication for administrators.

Acceptance criteria:

- Administrative endpoints require authentication.
- Administrative permissions are checked independently of ordinary customer access.
- Inactive or suspended administrators cannot access protected functionality.
- Authentication failures are handled safely.
- Session and token security follow platform authentication standards.

Multi-factor authentication should be evaluated before production administrative access is enabled.

### 4.3 Administrator Account Management

**FR-ADMIN-003 — Administrator Account Management**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to manage administrative accounts.

Acceptance criteria:

- Authorized personnel can create or invite administrators.
- Administrator roles can be assigned or changed.
- Accounts can be deactivated.
- Administrative access changes are audited.
- Administrators cannot grant themselves unauthorized privileges.
- Privileged actions require appropriate authorization.

## 5. Customer Management

### 5.1 Customer Listing

**FR-ADMIN-004 — View Customer Accounts**

**Priority:** Must Have  
**Status:** Proposed

Authorized administrators must be able to view customer account records.

Acceptance criteria:

- Customer records can be listed.
- Records support pagination.
- Administrators can search using permitted fields.
- Sensitive personal information is restricted.
- Customer account status is visible where appropriate.
- Access is limited to authorized administrators.

### 5.2 Customer Details

**FR-ADMIN-005 — View Customer Details**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to inspect customer account information.

Potential information includes:

- Customer profile.
- Account status.
- Registration date.
- Relevant booking history.
- Support-related information.
- Relevant account verification state, if implemented.

Acceptance criteria:

- Administrators see only information necessary for their responsibilities.
- Customer records are protected against unauthorized access.
- Sensitive fields are masked or restricted where appropriate.
- Administrative access is logged when required by audit policy.

### 5.3 Customer Account Status

**FR-ADMIN-006 — Manage Customer Account Status**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to change customer account status.

Possible actions:

- Activate an account.
- Suspend an account.
- Restore an eligible account.

Acceptance criteria:

- Only authorized administrators can change account status.
- Every status change includes an audit record.
- Suspension prevents access according to the approved account policy.
- Existing booking history is preserved.
- Account suspension does not silently delete customer data.
- The system handles active bookings according to an approved operational policy.

The final account status model and suspension policy remain undecided.

## 6. Provider Management

### 6.1 Provider Listing

**FR-ADMIN-007 — View Providers**

**Priority:** Must Have  
**Status:** Proposed

Authorized administrators must be able to view provider accounts.

Acceptance criteria:

- Providers can be listed with pagination.
- Administrators can filter by provider status.
- Search supports permitted provider attributes.
- Provider ownership and account relationships remain intact.
- Sensitive information is restricted.

### 6.2 Provider Profile Review

**FR-ADMIN-008 — Review Provider Profiles**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to review provider profiles.

Potential review information includes:

- Business name.
- Business description.
- Contact information.
- Business address.
- Service categories.
- Services offered.
- Business operating information.
- Submitted verification information, if applicable.

Acceptance criteria:

- Only authorized administrators can access restricted provider information.
- Review decisions are recorded.
- Sensitive documents are accessible only when required.
- Providers can be associated with their review history.

### 6.3 Provider Approval

**FR-ADMIN-009 — Manage Provider Approval**

**Priority:** Should Have  
**Status:** Proposed

The system should support provider approval workflows if platform onboarding requires approval.

Proposed provider onboarding states:

- Draft.
- Submitted.
- Under review.
- Approved.
- Rejected.
- Suspended.

Acceptance criteria:

- Authorized administrators can review submitted provider profiles.
- Approval and rejection actions are permission-controlled.
- Decisions are recorded with timestamps.
- Rejection reasons can be recorded.
- Provider visibility follows the approved onboarding policy.
- Providers are notified of relevant decisions where notification functionality is enabled.

These are proposed onboarding states, not confirmed implementation values.

### 6.4 Provider Suspension

**FR-ADMIN-010 — Manage Provider Suspension**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to suspend providers when necessary.

Acceptance criteria:

- Only authorized personnel can suspend a provider.
- Suspension reasons are recorded.
- Suspended providers follow the approved visibility and access policy.
- Existing bookings are preserved.
- Active bookings are not silently cancelled.
- Customers and providers receive appropriate operational communication where required.

## 7. Staff Management Oversight

**FR-ADMIN-011 — View Staff Records**

**Priority:** Could Have  
**Status:** Proposed

Authorized administrators may need to view staff records associated with providers.

Acceptance criteria:

- Staff records are associated with the correct provider.
- Staff access is restricted according to administrative permissions.
- Administrators can inspect relevant staff status.
- Staff records are not exposed publicly without authorization.
- Staff account access and staff profile data remain distinguishable.

Staff login and account management policies are not finalized.

## 8. Service Catalog Administration

### 8.1 Service Category Management

**FR-ADMIN-012 — Manage Service Categories**

**Priority:** Should Have  
**Status:** Proposed

Authorized content or platform administrators should be able to manage service categories.

Potential actions:

- Create category.
- Update category.
- Activate category.
- Deactivate category.
- Configure display order.
- Maintain category descriptions.
- Associate categories with supported service types.

Acceptance criteria:

- Category changes are permission-controlled.
- Category identifiers remain stable where possible.
- Deactivation does not silently delete historical service references.
- Existing services are handled according to the category lifecycle policy.
- Changes are auditable.

### 8.2 Service Oversight

**FR-ADMIN-013 — View and Moderate Services**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to inspect service listings.

Acceptance criteria:

- Administrators can search and filter services.
- Service ownership is visible to authorized personnel.
- Service status is available.
- Inappropriate or invalid listings can be handled through approved moderation actions.
- Changes do not silently rewrite historical booking snapshots.

## 9. Booking Oversight

### 9.1 Booking Listing

**FR-ADMIN-014 — View Platform Bookings**

**Priority:** Must Have  
**Status:** Proposed

Authorized administrators must be able to inspect platform booking records.

Acceptance criteria:

- Bookings can be listed with pagination.
- Administrators can filter by booking status.
- Search supports permitted booking identifiers and related entities.
- Booking details respect role-based access.
- Customer and provider relationships are preserved.

Booking statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

### 9.2 Booking Details

**FR-ADMIN-015 — View Booking Details**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to inspect relevant booking information.

Potential information includes:

- Booking identifier.
- Customer.
- Provider.
- Assigned staff.
- Service.
- Appointment date and time.
- Booking location type.
- Booking status.
- Historical price and duration.
- Status transition history.

Acceptance criteria:

- Sensitive booking information is restricted.
- Historical booking snapshots are preserved.
- Timestamps are displayed using the relevant business timezone.
- Administrative access follows privacy and audit requirements.

### 9.3 Administrative Booking Actions

**FR-ADMIN-016 — Manage Booking Exceptions**

**Priority:** Could Have  
**Status:** Proposed

The system may allow specifically authorized administrators to resolve booking issues.

Potential actions:

- Review booking conflicts.
- Investigate incorrect booking information.
- Assist with cancellation disputes.
- Correct approved administrative errors.
- Escalate operational issues.

Acceptance criteria:

- Administrative actions follow backend booking lifecycle rules.
- Unauthorized status transitions are rejected.
- Changes require an appropriate reason.
- Previous booking values remain auditable.
- Notifications are triggered when required by the relevant workflow.
- Payment and refund states are not modified implicitly.

Administrative override capabilities require explicit business approval.

## 10. Review Moderation

**FR-ADMIN-017 — Review Moderation**

**Priority:** Could Have  
**Status:** Proposed

Authorized administrators should be able to review reported or potentially inappropriate customer reviews.

Acceptance criteria:

- Administrators can inspect eligible review records.
- Moderation actions are permission-controlled.
- Moderation decisions are recorded.
- Original review content is preserved in moderation history where appropriate.
- Published rating aggregates are updated consistently.
- Moderation actions do not silently modify unrelated booking records.

Possible moderation actions include hiding, restoring, or rejecting reviews, subject to the final review policy.

## 11. Notification Oversight

**FR-ADMIN-018 — Notification Monitoring**

**Priority:** Could Have  
**Status:** Proposed

Authorized administrators should be able to inspect relevant notification operations.

Acceptance criteria:

- Administrators can inspect notification status where permitted.
- Failed notification operations can be identified.
- Sensitive notification content is restricted.
- Notification delivery state is distinguishable from booking state.
- Retry operations follow integration reliability rules.
- Administrative retries do not create duplicate notifications.

This requirement does not imply that email or automated WhatsApp messaging providers have been selected.

## 12. Payment Administration

**FR-ADMIN-019 — Payment Record Oversight**

**Priority:** Could Have  
**Status:** Deferred

If payment processing is introduced, authorized administrators may need access to payment records.

Acceptance criteria:

- Payment records can be searched using permitted identifiers.
- Payment status is visible.
- Gateway references are available to authorized personnel.
- Payment and booking statuses remain separate.
- Sensitive payment information is not exposed.

**FR-ADMIN-020 — Administrative Refund Operations**

**Priority:** Could Have  
**Status:** Deferred

If refunds are supported, authorized administrators may need to initiate or review refund operations.

Acceptance criteria:

- Refund actions require explicit permission.
- Refund eligibility is validated by the backend.
- Refund amounts cannot exceed the remaining refundable balance.
- Refund reasons are recorded.
- Refund status changes are auditable.
- Gateway verification remains authoritative.

The payment gateway, refund policy, and administrative refund permissions are not finalized.

## 13. Dashboard and Reporting

### 13.1 Administrative Dashboard

**FR-ADMIN-021 — Platform Overview Dashboard**

**Priority:** Should Have  
**Status:** Proposed

The system should provide an administrative overview of platform activity.

Potential metrics:

- Total registered customers.
- Total registered providers.
- Active providers.
- Total bookings.
- Booking status distribution.
- Recent provider registrations.
- Recent booking activity.
- Operational exceptions.
- Notification failures, where available.

Acceptance criteria:

- Dashboard data is based on authorized records.
- Aggregated metrics are calculated consistently.
- Time-based reports use explicit timezone boundaries.
- Dashboard access is permission-controlled.
- Sensitive customer information is not unnecessarily displayed.

### 13.2 Booking Reports

**FR-ADMIN-022 — Booking Reports**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to review booking trends.

Potential report dimensions:

- Booking creation date.
- Appointment date.
- Booking status.
- Provider.
- Service category.
- Booking location.
- Cancellation trends.

Acceptance criteria:

- Reports support approved filters.
- Results use consistent booking definitions.
- Date ranges are handled using explicit timezone rules.
- Access is permission-controlled.

### 13.3 Provider Reports

**FR-ADMIN-023 — Provider Activity Reports**

**Priority:** Could Have  
**Status:** Proposed

The system may provide reports on provider activity.

Potential metrics:

- Provider registration and approval trends.
- Active provider count.
- Service listing count.
- Booking volume by provider.
- Provider activity trends.

Acceptance criteria:

- Reports use reliable source data.
- Provider-specific information is access-controlled.
- Inactive and suspended providers are represented consistently.
- Reporting does not imply unapproved provider performance rankings.

### 13.4 Data Export

**FR-ADMIN-024 — Administrative Data Export**

**Priority:** Could Have  
**Status:** Proposed

Authorized administrators may export approved operational reports.

Acceptance criteria:

- Export access is permission-controlled.
- Exported data respects filters and access rules.
- Sensitive fields are excluded unless explicitly authorized.
- Large exports are processed safely.
- Export operations are auditable.
- Downloaded files are protected against unauthorized access.

## 14. Audit and Administrative Activity

### 14.1 Audit History

**FR-ADMIN-025 — Administrative Audit Logging**

**Priority:** Must Have  
**Status:** Proposed

The system must maintain audit records for sensitive administrative actions.

Examples include:

- Administrator role changes.
- Customer account suspension.
- Provider approval or rejection.
- Provider suspension.
- Service category changes.
- Booking overrides.
- Review moderation.
- Refund operations.
- Sensitive configuration changes.

Acceptance criteria:

- Audit records identify the acting administrator.
- The action and affected entity are recorded.
- Timestamps are stored consistently.
- Relevant before-and-after values are captured safely.
- Audit records are protected against unauthorized modification.
- Ordinary administrators cannot silently delete audit history.

### 14.2 Audit Log Access

**FR-ADMIN-026 — View Audit Logs**

**Priority:** Should Have  
**Status:** Proposed

Authorized administrators should be able to inspect audit history.

Acceptance criteria:

- Audit records can be filtered by actor, action, entity, and date.
- Access is permission-controlled.
- Sensitive values are redacted.
- Audit records are presented in a chronological and understandable format.
- Audit access itself follows the applicable logging policy.

## 15. Support and Issue Investigation

**FR-ADMIN-027 — Operational Issue Investigation**

**Priority:** Should Have  
**Status:** Proposed

The system should help authorized support personnel investigate customer and provider issues.

Potential capabilities:

- Search customer and provider records.
- Inspect relevant booking history.
- Review booking status changes.
- Inspect notification status.
- Review relevant audit events.
- Record investigation notes where a support case system exists.

Acceptance criteria:

- Support personnel see only necessary information.
- Investigation access follows privacy rules.
- Sensitive operations require elevated permission.
- Support notes do not replace authoritative booking or payment records.
- Actions taken during investigations are auditable.

A dedicated support ticketing system has not been selected.

## 16. Platform Configuration

**FR-ADMIN-028 — Manage Approved Platform Configuration**

**Priority:** Could Have  
**Status:** Proposed

Authorized administrators may manage approved business configuration.

Potential settings:

- Service category visibility.
- Platform content.
- Approved notification templates.
- Selected booking policy configuration.
- Feature availability.

Acceptance criteria:

- Only approved settings are exposed for modification.
- Configuration changes require appropriate permissions.
- Changes are validated before saving.
- Sensitive infrastructure secrets are not managed through ordinary administrative interfaces.
- Configuration changes are audited.
- Invalid configuration cannot silently disrupt booking operations.

Infrastructure credentials, gateway secrets, and deployment secrets remain outside ordinary admin configuration.

## 17. Search, Filtering, and Pagination

**FR-ADMIN-029 — Administrative Data Navigation**

**Priority:** Should Have  
**Status:** Proposed

Administrative listing screens should support efficient data navigation.

Acceptance criteria:

- Large datasets use pagination.
- Search fields are explicitly defined.
- Filters are restricted to supported fields.
- Sorting is deterministic.
- Backend authorization is applied before returning results.
- Invalid filters produce clear validation errors.
- Sensitive data is not exposed through search responses.

## 18. Security and Privacy Requirements

Administrative functionality must satisfy the following requirements:

- Enforce backend authorization for every protected operation.
- Apply least-privilege permissions.
- Protect administrative authentication.
- Restrict access to customer addresses and contact information.
- Protect provider verification information.
- Avoid exposing payment credentials or secrets.
- Record sensitive administrative operations.
- Apply rate limits to sensitive endpoints.
- Protect exports and downloadable files.
- Avoid leaking personal information in logs.
- Review privileged account activity.
- Use secure communication over HTTPS.

Frontend route guards are usability controls, not authorization boundaries.

## 19. Performance and Reliability

Administrative features should:

- Support paginated access to large datasets.
- Avoid unbounded database queries.
- Use appropriate indexes for common filters.
- Avoid expensive report calculations during ordinary interactive requests.
- Handle export operations asynchronously when necessary.
- Maintain consistent data during concurrent administrative actions.
- Provide useful errors when dependencies are unavailable.
- Avoid making core booking operations dependent on dashboard availability.

Quantitative performance targets remain subject to performance planning.

## 20. Acceptance Criteria

The administration system is acceptable for release when:

- Administrator authentication is enforced.
- Administrative roles and permissions are defined.
- Backend authorization protects every administrative operation.
- Customer and provider records can be managed according to approved permissions.
- Booking oversight preserves booking history.
- Service category management follows data integrity rules.
- Sensitive actions produce audit records.
- Administrative reports respect access controls.
- Customer and provider private information is protected.
- Administrative operations are tested for unauthorized access.
- Operational documentation is available.

Optional capabilities must meet their own acceptance criteria before release.

## 21. Testing Requirements

### 21.1 Authentication and Authorization

- Unauthenticated requests are rejected.
- Non-administrators cannot access administrative endpoints.
- Read-only administrators cannot modify records.
- Support administrators cannot perform unauthorized privileged actions.
- Suspended administrators cannot access protected functionality.
- Role changes take effect according to the authentication design.

### 21.2 Account Management

- List customers.
- View customer details.
- Suspend and restore accounts.
- List providers.
- Review provider profiles.
- Approve or reject providers where enabled.
- Suspend providers.
- Verify ownership and access restrictions.

### 21.3 Booking and Service Management

- Search bookings.
- View booking details.
- Inspect booking history.
- Attempt unauthorized booking overrides.
- Manage service categories.
- Verify historical booking snapshots remain unchanged.

### 21.4 Audit Testing

- Verify sensitive administrative actions create audit records.
- Verify audit records contain actor and timestamp.
- Verify unauthorized users cannot modify audit history.
- Verify sensitive information is redacted.
- Verify audit filtering and access controls.

### 21.5 Reporting and Export

- Verify report calculations.
- Verify date filtering and timezone behavior.
- Verify role-based report access.
- Verify export permissions.
- Verify exported data excludes unauthorized fields.
- Verify large export processing behavior.

### 21.6 Security Testing

- Attempt privilege escalation.
- Attempt access to another user's private information.
- Attempt unauthorized provider or booking modifications.
- Attempt unauthorized refund operations.
- Attempt access to protected exports.
- Verify administrative rate limiting.
- Verify sensitive actions are audited.

## 22. Open Business and Technical Decisions

| Decision | Current Status |
|---|---|
| Final administrator roles | Not finalized |
| Permission matrix | Not finalized |
| Administrator invitation process | Not finalized |
| Multi-factor authentication | Requires decision |
| Provider approval requirement | Not finalized |
| Provider verification workflow | Not finalized |
| Customer suspension policy | Not finalized |
| Provider suspension policy | Not finalized |
| Staff administrative access | Not finalized |
| Service category ownership | Not finalized |
| Booking override permissions | Not finalized |
| Review moderation policy | Not finalized |
| Notification oversight capabilities | Not finalized |
| Payment administration | Deferred |
| Refund permissions | Deferred |
| Reporting requirements | Not finalized |
| Data export formats | Not finalized |
| Support ticketing workflow | Not selected |
| Audit retention policy | Requires review |
| Administrative data access policy | Requires review |

These decisions should be resolved before finalizing administrative permissions and workflows.

## 23. Related Documentation

- `technical/domain/user-roles-and-permissions.md`
- `technical/domain/provider-onboarding.md`
- `technical/domain/staff-management.md`
- `technical/domain/booking-lifecycle.md`
- `technical/domain/service-catalog.md`
- `technical/requirements/user-requirements.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/staff-requirements.md`
- `technical/requirements/booking-requirements.md`
- `technical/requirements/security-requirements.md`
- `technical/api/admin-endpoints.md`
- `technical/api/api-security.md`
- `technical/security/authentication-and-authorization.md`
- `technical/security/logging-and-auditing.md`
- `technical/testing/accessibility-testing.md`
- `technical/testing/user-acceptance-testing.md`
- `technical/monitoring/metrics-and-dashboards.md`

## 24. Requirement Status Summary

Administrative functionality is part of Pellora's platform requirements.

Core account oversight, booking visibility, access control, and auditability are important foundations for operating the platform safely.

Advanced reporting, moderation, payment administration, and configuration capabilities should be prioritized according to business needs.

All proposed administrator roles, permissions, workflows, and operational policies require review before being treated as finalized implementation requirements.