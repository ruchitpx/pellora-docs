# Pellora Non-Functional Requirements

## 1. Purpose

This document defines the non-functional requirements (NFRs) for Pellora.

Non-functional requirements describe how well the platform must operate rather than the specific business functions it provides.

They establish expectations for:

- Performance and responsiveness.
- Security and privacy.
- Reliability and availability.
- Scalability.
- Usability and accessibility.
- Compatibility.
- Maintainability.
- Data integrity.
- Monitoring and operational readiness.

These requirements apply across the Pellora backend, Angular web application, Flutter mobile application, database, and supporting infrastructure.

Quantitative targets that have not been approved are identified as proposed or pending decisions.

## 2. Requirement Identification

Each requirement uses the following identifier format:

`NFR-<CATEGORY>-<NUMBER>`

Examples:

- `NFR-PERF-001` — API response performance.
- `NFR-SEC-001` — Secure API communication.
- `NFR-REL-001` — Booking reliability.

### 2.1 Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Essential for the agreed release |
| Should Have | Important quality expectation |
| Could Have | Additional improvement |
| Won't Have Now | Excluded from the current scope |

### 2.2 Requirement Status

Requirements may use:

- Proposed
- Under Review
- Approved
- In Progress
- Implemented
- Verified
- Deferred
- Rejected

## 3. Performance Requirements

### NFR-PERF-001 — API Response Time

**Priority:** Must Have

The backend API shall respond within acceptable time limits for normal application workloads.

Acceptance criteria:

- API response times are measured.
- Slow endpoints can be identified.
- Database query time is included in performance investigations.
- Performance is evaluated under representative workloads.
- Long-running operations are handled asynchronously where appropriate.

Specific response-time targets must be established through performance testing.

### NFR-PERF-002 — Database Query Efficiency

**Priority:** Must Have

Database queries shall be designed to avoid unnecessary resource consumption.

Acceptance criteria:

- Frequently used query paths are reviewed.
- Appropriate indexes are maintained.
- N+1 query problems are investigated.
- Large result sets use pagination.
- Slow queries can be identified through monitoring.

### NFR-PERF-003 — Availability Calculation Performance

**Priority:** Must Have

Availability calculations shall return results efficiently for supported booking scenarios.

Acceptance criteria:

- Relevant provider and staff schedules are queried efficiently.
- Existing bookings are considered without unnecessary repeated database queries.
- Date-range queries are bounded.
- Performance is tested with representative scheduling data.
- Caching, if used, does not replace authoritative booking validation.

### NFR-PERF-004 — Booking Submission Performance

**Priority:** Must Have

Booking creation and rescheduling operations shall complete within acceptable time limits while preserving transaction integrity.

Acceptance criteria:

- Availability validation is performed efficiently.
- Database constraints protect booking consistency.
- External notification delivery does not unnecessarily delay booking persistence.
- Failed transactions do not leave partial booking records.
- Booking performance is tested under concurrent requests.

### NFR-PERF-005 — Web Application Loading

**Priority:** Should Have

The Angular application should load and render primary user experiences efficiently.

Acceptance criteria:

- Production builds use appropriate optimization.
- Unnecessary JavaScript and assets are minimized.
- Images are optimized.
- Route-level lazy loading is considered.
- Core Web Vitals are monitored where appropriate.

### NFR-PERF-006 — Mobile Application Responsiveness

**Priority:** Should Have

The Flutter application should provide responsive interactions on supported devices.

Acceptance criteria:

- Primary screens render without unnecessary delays.
- Expensive operations do not block the user interface.
- Large lists use appropriate rendering strategies.
- Network operations expose loading and failure states.
- Performance is tested on representative devices.

### NFR-PERF-007 — Background Task Performance

**Priority:** Should Have

Background operations shall process work within operationally acceptable time limits.

Acceptance criteria:

- Task execution duration is measurable.
- Queue delays are monitored where a queue is used.
- Failed tasks are handled safely.
- Retry behavior is bounded.
- Long-running tasks do not block unrelated work.

## 4. Security Requirements

### NFR-SEC-001 — Secure API Communication

**Priority:** Must Have

Production API communication shall use HTTPS.

Acceptance criteria:

- Production API endpoints do not accept unencrypted application traffic.
- TLS certificates are valid.
- Sensitive authentication data is not transmitted over insecure connections.
- Redirect and proxy configuration does not weaken transport security.

### NFR-SEC-002 — Authentication Security

**Priority:** Must Have

Authentication mechanisms shall protect user accounts and sessions.

Acceptance criteria:

- Passwords are securely hashed.
- Authentication tokens or sessions follow the configured expiration policy.
- Refresh operations are protected.
- Logout and revocation behavior is defined.
- Authentication failures are handled safely.

### NFR-SEC-003 — Authorization Enforcement

**Priority:** Must Have

The backend shall enforce access permissions for protected operations.

Acceptance criteria:

- Users cannot access unauthorized resources by changing identifiers.
- Provider ownership is checked.
- Staff permissions are checked.
- Administrative access is restricted.
- Frontend visibility controls are not treated as authorization.

### NFR-SEC-004 — Input Validation

**Priority:** Must Have

All externally supplied input shall be validated before business processing.

Acceptance criteria:

- Required fields are checked.
- Data types and formats are validated.
- Invalid values are rejected.
- File uploads are validated separately.
- Database operations use safe ORM or parameterized query patterns.

### NFR-SEC-005 — Sensitive Data Protection

**Priority:** Must Have

Sensitive user and business information shall be protected against unauthorized access and disclosure.

Acceptance criteria:

- Sensitive information is restricted by role.
- Authentication credentials are not exposed in API responses.
- Private addresses are not exposed through public provider discovery.
- Sensitive information is not unnecessarily stored in logs.
- Data retention and deletion follow approved policies.

### NFR-SEC-006 — Secret Management

**Priority:** Must Have

Application secrets shall be stored and managed securely.

Acceptance criteria:

- Secrets are not committed to source control.
- Different environments use separate credentials where appropriate.
- Access is limited to authorized services and personnel.
- Secret rotation procedures are documented.
- Exposed credentials can be revoked or replaced.

### NFR-SEC-007 — Dependency Security

**Priority:** Should Have

Application dependencies shall be reviewed for known security vulnerabilities.

Acceptance criteria:

- Dependencies are tracked.
- Security scanning is incorporated into development or CI workflows.
- Vulnerabilities are assessed and prioritized.
- Critical updates are applied through a controlled process.

## 5. Reliability and Availability Requirements

### NFR-REL-001 — Booking Data Reliability

**Priority:** Must Have

Booking operations shall preserve data consistency.

Acceptance criteria:

- Booking creation uses appropriate database transactions.
- Invalid state transitions are rejected.
- Conflicting active appointments are prevented.
- Failed operations do not leave incomplete business records.
- Booking history remains available according to retention policy.

### NFR-REL-002 — Concurrent Booking Protection

**Priority:** Must Have

The system shall prevent conflicting active bookings when multiple users attempt to book the same staff member.

Acceptance criteria:

- Availability is revalidated during booking submission.
- Database-level conflict protection is implemented.
- Concurrent booking requests are tested against PostgreSQL.
- A conflicting request receives an appropriate error response.

The intended database protection uses a PostgreSQL exclusion constraint with `btree_gist` for applicable booking intervals.

### NFR-REL-003 — External Integration Failure Isolation

**Priority:** Must Have

Failures in external integrations shall not unnecessarily compromise core booking operations.

Acceptance criteria:

- External requests use bounded timeouts.
- Retry behavior is controlled.
- Booking persistence is separated from non-critical notification delivery.
- Integration failures are recorded.
- Failed operations can be investigated and recovered where appropriate.

### NFR-REL-004 — Graceful Error Handling

**Priority:** Must Have

The platform shall handle application and dependency failures without exposing sensitive internal information.

Acceptance criteria:

- Users receive understandable error messages.
- API errors use consistent response structures.
- Stack traces and internal implementation details are not exposed in production.
- Failures are logged with appropriate context.
- Clients can distinguish validation, authorization, network, and server errors.

### NFR-REL-005 — Backup Availability

**Priority:** Must Have

Production data shall be backed up according to an approved backup policy.

Acceptance criteria:

- Database backups are scheduled.
- Backup integrity is checked.
- Backup access is restricted.
- Recovery procedures are documented.
- Restore operations are tested periodically.

### NFR-REL-006 — Recovery Readiness

**Priority:** Should Have

The platform shall maintain documented procedures for restoring critical services after operational failures.

Acceptance criteria:

- Recovery responsibilities are defined.
- Database restoration procedures are available.
- Application deployment and configuration recovery are documented.
- Recovery exercises are performed periodically.
- Recovery results are recorded.

Specific recovery time objective (RTO) and recovery point objective (RPO) targets require approval.

## 6. Scalability Requirements

### NFR-SCALE-001 — Application Growth

**Priority:** Should Have

The architecture should support growth in users, providers, services, staff, and bookings.

Acceptance criteria:

- Application components have clear responsibilities.
- Database queries are optimized for expected growth.
- Resource utilization is monitored.
- Performance bottlenecks can be identified.
- Scaling options can be evaluated independently for suitable components.

### NFR-SCALE-002 — API Scalability

**Priority:** Should Have

The backend API should support increased request volume without requiring changes to business rules.

Acceptance criteria:

- API instances can be scaled according to the deployment architecture.
- Shared state is managed appropriately.
- Authentication and rate-limiting mechanisms support multiple instances.
- Database connection limits are considered.
- Long-running tasks can be moved out of synchronous request handling.

### NFR-SCALE-003 — Database Scalability

**Priority:** Should Have

The database design should support increasing data volume.

Acceptance criteria:

- Frequently queried fields have appropriate indexes.
- Pagination is used for large collections.
- Query plans are reviewed for important operations.
- Database growth is monitored.
- Archiving and retention strategies can be introduced when necessary.

### NFR-SCALE-004 — Notification Scalability

**Priority:** Should Have

Notification processing should support increased notification volume.

Acceptance criteria:

- Notification generation is separated from delivery where appropriate.
- Retry behavior is bounded.
- Failed notifications can be identified.
- Duplicate processing is controlled.
- Delivery activity is monitored.

## 7. Usability Requirements

### NFR-USE-001 — Consistent User Experience

**Priority:** Must Have

The web and mobile applications shall provide consistent terminology and business behavior.

Acceptance criteria:

- Booking statuses use consistent terminology.
- Service and provider information follow shared definitions.
- Important actions have clear labels.
- Similar operations provide consistent feedback.
- Client behavior does not contradict backend business rules.

### NFR-USE-002 — Booking Workflow Clarity

**Priority:** Must Have

The booking workflow shall guide customers through the appointment selection process.

Acceptance criteria:

- Service selection is understandable.
- Provider selection is clear.
- Available appointment slots are distinguishable.
- Location requirements are communicated.
- Booking confirmation or failure is clearly presented.

### NFR-USE-003 — Form Feedback

**Priority:** Must Have

Forms shall provide useful validation and submission feedback.

Acceptance criteria:

- Required fields are identified.
- Invalid fields are explained.
- Submission progress is visible.
- Duplicate submissions are controlled where necessary.
- Successful operations provide confirmation.

### NFR-USE-004 — Error Recovery Guidance

**Priority:** Should Have

The user interface should explain recoverable failures and indicate appropriate next actions.

Acceptance criteria:

- Network failures are distinguishable from validation failures.
- Booking conflicts provide a useful explanation.
- Retry actions are available when safe.
- Users are not encouraged to repeat non-idempotent operations blindly.

## 8. Accessibility Requirements

### NFR-ACCESS-001 — Accessible Web Navigation

**Priority:** Should Have

The Angular application should support keyboard navigation.

Acceptance criteria:

- Interactive controls are keyboard accessible.
- Focus order is logical.
- Focus indicators are visible.
- Keyboard users can navigate primary workflows.

### NFR-ACCESS-002 — Screen Reader Support

**Priority:** Should Have

The web and mobile applications should provide accessible information to assistive technologies.

Acceptance criteria:

- Important controls have meaningful labels.
- Form fields expose associated labels.
- Validation errors are announced appropriately.
- Dynamic status changes are communicated where supported.

### NFR-ACCESS-003 — Visual Accessibility

**Priority:** Should Have

The interface should support users with visual accessibility needs.

Acceptance criteria:

- Text contrast is sufficient.
- Information is not communicated through color alone.
- Text can be resized appropriately.
- Icons have accessible descriptions when needed.

### NFR-ACCESS-004 — Touch Accessibility

**Priority:** Should Have

The mobile application should provide usable touch targets.

Acceptance criteria:

- Interactive controls have appropriate touch target sizes.
- Important actions are not excessively close together.
- Screen layouts adapt to supported device sizes.

## 9. Compatibility Requirements

### NFR-COMPAT-001 — Browser Compatibility

**Priority:** Must Have

The web application shall support the agreed browser compatibility matrix.

Acceptance criteria:

- Supported browser versions are documented.
- Primary workflows are tested across supported browsers.
- Unsupported browser behavior is handled gracefully.

The exact browser matrix must be approved before release.

### NFR-COMPAT-002 — Mobile Compatibility

**Priority:** Must Have

The Flutter application shall support the agreed Android and iOS versions.

Acceptance criteria:

- Minimum operating system versions are documented.
- Core workflows are tested on representative devices.
- Device-specific permission behavior is handled.
- Unsupported operating system versions are identified.

### NFR-COMPAT-003 — Responsive Layout

**Priority:** Must Have

The web application shall provide usable layouts across supported screen sizes.

Acceptance criteria:

- Primary workflows are usable on desktop and mobile browsers.
- Content does not require unnecessary horizontal scrolling.
- Navigation adapts to available screen space.
- Forms remain usable on smaller displays.

## 10. Maintainability Requirements

### NFR-MAINT-001 — Modular Architecture

**Priority:** Must Have

Application components shall follow clear architectural responsibilities.

Acceptance criteria:

- Backend business logic is separated from presentation and transport concerns.
- Angular features are organized into maintainable modules or feature areas.
- Flutter code follows a consistent application architecture.
- Integration-specific logic is isolated from core business rules.

### NFR-MAINT-002 — Coding Standards

**Priority:** Must Have

Repositories shall follow documented coding and formatting conventions.

Acceptance criteria:

- Backend Python code follows agreed linting and formatting rules.
- Angular and TypeScript code follows project conventions.
- Flutter and Dart code follows Dart and Flutter conventions.
- Automated checks run during development or CI.

### NFR-MAINT-003 — Documentation

**Priority:** Must Have

Important system behavior and technical decisions shall be documented.

Acceptance criteria:

- APIs have maintained documentation.
- Database changes are documented through migrations.
- Environment configuration is documented.
- Deployment and recovery procedures are maintained.
- Significant architectural decisions are recorded.

### NFR-MAINT-004 — Automated Testing

**Priority:** Must Have

Critical application behavior shall be covered by automated tests.

Acceptance criteria:

- Backend business logic has automated tests.
- API behavior is tested.
- Angular components and workflows are tested.
- Flutter functionality is tested.
- Critical booking workflows have end-to-end coverage.
- Tests run in the CI pipeline where applicable.

## 11. Data Integrity and Consistency Requirements

### NFR-DATA-001 — Referential Integrity

**Priority:** Must Have

The database shall maintain valid relationships between related business records.

Acceptance criteria:

- Foreign key constraints are used where appropriate.
- Invalid references are rejected.
- Deletion behavior is explicitly defined.
- Historical booking relationships are preserved where required.

### NFR-DATA-002 — Financial Precision

**Priority:** Must Have

Financial values shall use decimal-safe representations.

Acceptance criteria:

- Monetary values are not stored using binary floating-point fields.
- Currency is represented explicitly where needed.
- Calculations use consistent rounding rules.
- Client-submitted amounts are not trusted as authoritative.

### NFR-DATA-003 — Time Consistency

**Priority:** Must Have

The platform shall use consistent timestamp and timezone handling.

Acceptance criteria:

- Stored appointment timestamps are timezone-aware UTC values.
- Business-local times are converted consistently.
- The applicable business timezone is identifiable.
- The default timezone is Asia/Kolkata.
- Ambiguous or invalid local-time inputs are handled explicitly.

### NFR-DATA-004 — Historical Data Preservation

**Priority:** Must Have

Important historical business information shall remain consistent when current profiles or service information change.

Acceptance criteria:

- Booking history is retained according to policy.
- Historical booking prices are not silently recalculated.
- Historical service details remain available where required.
- Account deactivation does not unintentionally destroy required business history.

## 12. Monitoring and Observability Requirements

### NFR-OBS-001 — Application Logging

**Priority:** Must Have

The platform shall produce useful operational logs.

Acceptance criteria:

- Important application failures are logged.
- Logs include timestamps and relevant request context.
- Sensitive information is redacted.
- Log levels are used consistently.
- Logs can be searched during incident investigation.

### NFR-OBS-002 — Performance Monitoring

**Priority:** Should Have

The platform should expose performance metrics for important application components.

Acceptance criteria:

- API latency is measurable.
- Error rates are measurable.
- Database performance is monitored.
- Background task activity is monitored where applicable.
- Significant performance degradation can be investigated.

### NFR-OBS-003 — Health Checks

**Priority:** Must Have

Critical services shall expose appropriate health information.

Acceptance criteria:

- Application liveness can be checked.
- Application readiness can be checked.
- Critical dependency failures can be identified.
- Health endpoints do not expose sensitive internal information.

### NFR-OBS-004 — Request Correlation

**Priority:** Should Have

Requests should be traceable across relevant application components.

Acceptance criteria:

- Requests can be associated with correlation identifiers.
- Relevant logs include the identifier.
- Background task context is propagated where appropriate.
- Identifiers are not treated as authentication credentials.

## 13. Deployment and Operational Requirements

### NFR-OPS-001 — Environment Separation

**Priority:** Must Have

Development, staging, and production environments shall be logically separated.

Acceptance criteria:

- Environment-specific configuration is maintained.
- Production credentials are not reused in ordinary development.
- Test data is isolated from production data.
- Deployment procedures identify the target environment.

### NFR-OPS-002 — Controlled Deployment

**Priority:** Must Have

Application releases shall follow a controlled deployment process.

Acceptance criteria:

- Changes pass required quality checks.
- Database migrations are reviewed.
- Deployment outcomes are monitored.
- Rollback or recovery procedures are documented.
- Production changes are traceable to approved releases.

### NFR-OPS-003 — Configuration Management

**Priority:** Must Have

Environment-specific settings shall be managed outside application source code where appropriate.

Acceptance criteria:

- Secrets are stored securely.
- Required configuration is documented.
- Invalid configuration is detected.
- Sensitive configuration values are not logged.

### NFR-OPS-004 — Operational Documentation

**Priority:** Should Have

Critical operational procedures shall be documented.

Acceptance criteria:

- Deployment procedures are available.
- Backup and recovery procedures are available.
- Incident response procedures are available.
- Monitoring and alerting procedures are documented.

## 14. Privacy Requirements

### NFR-PRIV-001 — Data Minimization

**Priority:** Must Have

The platform shall collect and process only information required for its supported business operations.

Acceptance criteria:

- Forms request necessary information.
- Optional information is distinguishable from required information.
- Sensitive data is not collected without a defined purpose.
- Data usage is documented appropriately.

### NFR-PRIV-002 — Personal Data Access

**Priority:** Must Have

Personal information shall only be accessible to authorized users and services.

Acceptance criteria:

- Customer information is restricted by ownership and role.
- Appointment addresses are restricted to relevant participants.
- Administrative access is controlled.
- API responses exclude unnecessary personal information.

### NFR-PRIV-003 — Data Retention

**Priority:** Should Have

The platform should maintain documented retention and deletion policies.

Acceptance criteria:

- Retention requirements are identified by data category.
- Deletion behavior considers legal, operational, and historical requirements.
- Backup retention is considered separately.
- Data deletion actions are auditable where appropriate.

## 15. Quantitative Targets and Measurement

Some non-functional requirements need measurable targets before production readiness can be evaluated.

The following table identifies candidate metrics. The values are not approved service-level commitments.

| Area | Metric | Target status |
|---|---|---|
| API | Response latency | To be defined |
| API | Error rate | To be defined |
| Database | Query latency | To be defined |
| Booking | Booking operation latency | To be defined |
| Availability | Slot calculation latency | To be defined |
| Web | Core Web Vitals | Target to be approved |
| Mobile | Startup and screen performance | Target to be approved |
| Reliability | Service availability | To be defined |
| Recovery | RTO | To be approved |
| Recovery | RPO | To be approved |
| Notifications | Processing delay | To be defined |
| Security | Vulnerability remediation time | To be defined |

Targets should be established using:

- Expected initial user volume.
- Expected concurrent booking activity.
- Business operating hours.
- Infrastructure capacity.
- User experience expectations.
- Operational support capabilities.

Measurement methods and reporting intervals should be documented alongside approved targets.

## 16. Verification Strategy

Non-functional requirements should be verified through appropriate testing and operational evidence.

| Requirement area | Verification approach |
|---|---|
| Performance | Load testing, profiling, metrics |
| Security | Security testing, code review, vulnerability scanning |
| Reliability | Failure testing, recovery exercises |
| Scalability | Load and capacity testing |
| Usability | User acceptance testing |
| Accessibility | Automated and manual accessibility testing |
| Compatibility | Browser and device testing |
| Maintainability | Code review, linting, automated tests |
| Data integrity | Database and concurrency tests |
| Observability | Log, metric, and alert validation |
| Operations | Deployment and recovery exercises |
| Privacy | Data-flow and access-control review |

A requirement is verified only when the relevant evidence demonstrates that its acceptance criteria are satisfied.

## 17. Dependencies

Non-functional requirements depend on several technical and product decisions.

| Dependency | Impact |
|---|---|
| Production infrastructure | Performance, availability, scalability |
| Database hosting | Database reliability and recovery |
| Authentication design | Security and session management |
| Storage provider | Media availability and security |
| Notification providers | Notification reliability |
| Monitoring solution | Operational visibility |
| Expected workload | Performance and capacity targets |
| Browser and device matrix | Compatibility |
| Retention policy | Privacy and data lifecycle |
| Support model | Incident response and recovery |

Unselected providers and infrastructure components must remain implementation decisions rather than assumed requirements.

## 18. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/functional-requirements.md`
- `technical/requirements/security-requirements.md`
- `technical/requirements/performance-requirements.md`
- `technical/requirements/accessibility-requirements.md`
- `technical/security/`
- `technical/testing/`
- `technical/monitoring/`
- `technical/devops/`
- `technical/database/`
- `technical/architecture/`

## 19. Maintenance

This document should be reviewed when:

- Production workload expectations change.
- Security requirements are revised.
- New integrations are introduced.
- Infrastructure decisions are finalized.
- New platforms or device types are supported.
- Performance or reliability targets are approved.
- Operational incidents reveal additional quality requirements.

Approved changes should be reflected in the relevant technical documents and verification plans.

## 20. Baseline Principle

Non-functional requirements are measurable quality expectations, not general aspirations.

Each approved requirement should have:

1. A clearly defined expected outcome.
2. An agreed priority.
3. A measurable acceptance condition where possible.
4. An identified verification method.
5. A responsible implementation area.

Unapproved numerical targets and unresolved infrastructure decisions must not be represented as established production guarantees.