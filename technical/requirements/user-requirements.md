# Pellora User Requirements

## 1. Purpose

This document defines the user requirements for Pellora, an online booking platform for beauty, grooming, and wellness services.

User requirements describe what different users need from the platform to accomplish their goals.

They provide a user-centered foundation for:

- Product planning.
- User experience and interface design.
- Functional requirements.
- Role and permission design.
- API development.
- Acceptance testing.

The requirements cover customers, service providers, staff members, and platform administrators.

## 2. User Requirement Identification

Each user requirement uses the following identifier format:

`UR-<ROLE>-<NUMBER>`

Examples:

- `UR-CUST-001` — Customer registration.
- `UR-PROV-001` — Provider profile management.
- `UR-STAFF-001` — Staff appointment access.
- `UR-ADMIN-001` — Administrative account management.

### 2.1 Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Essential for the agreed release |
| Should Have | Important but can be deferred |
| Could Have | Additional enhancement |
| Won't Have Now | Excluded from the current scope |

Requirements should initially be considered proposed unless formally approved.

## 3. User Groups

Pellora has four primary user groups.

| User group | Primary objective |
|---|---|
| Customer | Discover and book services |
| Provider | Manage a service business |
| Staff | Access assigned work and appointments |
| Administrator | Manage and oversee the platform |

Each group has different information needs and permissions.

The same account may support multiple roles if the approved account model allows it.

## 4. Customer Requirements

### 4.1 Account Access

#### UR-CUST-001 — Register an Account

**Priority:** Must Have

As a customer, I want to register an account so that I can use Pellora's booking services.

Acceptance criteria:

- I can submit the required registration information.
- I receive useful validation feedback.
- Duplicate registration is handled appropriately.
- Successful registration creates my account.

#### UR-CUST-002 — Log In

**Priority:** Must Have

As a customer, I want to log in securely so that I can access my personal information and bookings.

Acceptance criteria:

- I can authenticate using the supported login method.
- Invalid credentials are rejected.
- I receive appropriate feedback when authentication fails.
- My protected account information is accessible after successful authentication.

#### UR-CUST-003 — Manage My Profile

**Priority:** Must Have

As a customer, I want to view and update my profile so that my information remains accurate.

Acceptance criteria:

- I can view my profile.
- I can update permitted information.
- Invalid information is rejected with useful feedback.
- I cannot modify protected account information without authorization.

#### UR-CUST-004 — Recover Account Access

**Priority:** Should Have

As a customer, I want to recover access to my account if I forget my password.

Acceptance criteria:

- I can initiate the supported recovery process.
- Verification requirements are followed.
- Recovery information is handled securely.
- Successful recovery allows me to regain access.

### 4.2 Provider and Service Discovery

#### UR-CUST-005 — Discover Providers

**Priority:** Must Have

As a customer, I want to discover service providers so that I can find businesses offering services I need.

Acceptance criteria:

- I can browse eligible providers.
- I can view relevant business information.
- Inactive or ineligible providers are not presented as bookable.
- Private provider information is not exposed.

#### UR-CUST-006 — View Provider Details

**Priority:** Must Have

As a customer, I want to view provider details so that I can decide whether to book with that provider.

Acceptance criteria:

- I can view public business information.
- I can review available services.
- I can see relevant location information.
- I can identify whether the provider offers the service I want.

#### UR-CUST-007 — Browse Services

**Priority:** Must Have

As a customer, I want to browse available services so that I can select an appropriate treatment or appointment.

Acceptance criteria:

- I can view service names and descriptions.
- I can see applicable prices and durations.
- I can browse service categories where available.
- Inactive services are excluded from new booking options.

#### UR-CUST-008 — Search and Filter Services

**Priority:** Should Have

As a customer, I want to search and filter services so that I can find relevant options more easily.

Potential filters include:

- Service category.
- Provider.
- Location.
- Service type.
- Availability.

The final filter set depends on approved product scope.

### 4.3 Booking

#### UR-CUST-009 — Select a Service

**Priority:** Must Have

As a customer, I want to select a service so that I can begin the booking process.

Acceptance criteria:

- I can select an eligible service.
- I can review its price and duration.
- I can understand the supported appointment locations.
- Ineligible services cannot be booked.

#### UR-CUST-010 — Select a Provider

**Priority:** Must Have

As a customer, I want to select a provider so that I can book a service with my preferred business.

Acceptance criteria:

- I can view eligible providers.
- I can review provider details.
- Provider-service eligibility is validated.
- I cannot create a booking with an unavailable or ineligible provider.

#### UR-CUST-011 — Select a Staff Member

**Priority:** Should Have

As a customer, I want to select an eligible staff member where the booking process supports staff selection.

Acceptance criteria:

- I can see eligible staff options where selection is enabled.
- Staff-service assignments are respected.
- Unavailable staff are excluded.
- The backend validates staff eligibility when submitting the booking.

If the platform automatically assigns staff, the user should receive clear information about the resulting appointment.

#### UR-CUST-012 — View Available Appointment Slots

**Priority:** Must Have

As a customer, I want to view available appointment dates and times so that I can choose a suitable appointment.

Acceptance criteria:

- I can view availability for an eligible service and provider.
- Unavailable slots are not presented as available.
- Appointment times are displayed in the relevant business timezone.
- Availability is checked again when I submit the booking.

#### UR-CUST-013 — Select Appointment Location

**Priority:** Must Have

As a customer, I want to select an available appointment location so that the service can take place at a suitable place.

Supported location types:

- Provider location.
- My home.
- Event venue.

Acceptance criteria:

- I can select only locations supported by the service and provider.
- I can provide an address when required.
- Location information is validated.
- Private address details are protected.

#### UR-CUST-014 — Create a Booking

**Priority:** Must Have

As a customer, I want to submit a booking so that I can request an appointment.

Acceptance criteria:

- I can review the selected service, provider, time, and location.
- The system validates current availability.
- The system calculates authoritative price and duration.
- I receive a clear result after submission.
- A successful booking has a valid initial status.

#### UR-CUST-015 — View Booking Details

**Priority:** Must Have

As a customer, I want to view my booking details so that I know the appointment information.

Acceptance criteria:

- I can view my upcoming and previous bookings.
- I can see the service and provider.
- I can see appointment date, time, and location.
- I can see the current booking status.
- I cannot view another customer's private booking information.

#### UR-CUST-016 — View Booking History

**Priority:** Must Have

As a customer, I want to review my booking history so that I can track previous appointments.

Acceptance criteria:

- I can view completed bookings.
- I can view cancelled bookings.
- I can view other relevant historical statuses.
- Booking information remains available according to the retention policy.

#### UR-CUST-017 — Cancel a Booking

**Priority:** Must Have

As a customer, I want to cancel an eligible booking so that I can manage changes to my plans.

Acceptance criteria:

- I can cancel bookings that are eligible under the cancellation policy.
- I receive confirmation of the cancellation result.
- The booking status is updated.
- Applicable cancellation rules are enforced.
- Relevant participants receive notifications where configured.

#### UR-CUST-018 — Reschedule a Booking

**Priority:** Should Have

As a customer, I want to reschedule an eligible booking so that I can choose another suitable appointment time.

Acceptance criteria:

- I can request an eligible reschedule.
- Available replacement slots are validated.
- My original appointment remains unchanged if the replacement cannot be secured.
- The resulting appointment details are clearly displayed.
- Relevant participants are notified where configured.

#### UR-CUST-019 — Receive Booking Updates

**Priority:** Must Have

As a customer, I want to receive important booking updates so that I remain informed about my appointments.

Potential events include:

- Booking requested.
- Booking confirmed.
- Booking cancelled.
- Booking rescheduled.
- Booking completed.

Available channels depend on the implemented notification integrations and user preferences.

### 4.4 Reviews and Communication

#### UR-CUST-020 — Review a Completed Service

**Priority:** Could Have

As a customer, I want to review a completed service so that I can share feedback.

Acceptance criteria:

- Only eligible customers can submit reviews.
- Review eligibility follows the approved policy.
- Rating values are validated.
- Duplicate submissions are handled appropriately.

#### UR-CUST-021 — View Provider Reviews

**Priority:** Could Have

As a customer, I want to view provider reviews so that I can make a more informed booking decision.

Acceptance criteria:

- Only eligible public reviews are displayed.
- Review information is presented clearly.
- Private customer information is not exposed.

#### UR-CUST-022 — Contact a Provider

**Priority:** Could Have

As a customer, I want to contact a provider through supported communication options so that I can clarify service details.

The initial WhatsApp approach may use click-to-chat links. The platform must not imply that a message has been automatically sent or delivered.

## 5. Provider Requirements

### 5.1 Provider Account and Business Profile

#### UR-PROV-001 — Register as a Provider

**Priority:** Must Have

As a service provider, I want to register my business so that I can offer services through Pellora.

Acceptance criteria:

- I can submit the required provider information.
- My provider profile is associated with my account.
- Registration status is recorded.
- Applicable onboarding or approval requirements are communicated.

#### UR-PROV-002 — Manage Business Profile

**Priority:** Must Have

As a provider, I want to manage my business profile so that customers can view accurate information.

Acceptance criteria:

- I can view my business profile.
- I can update permitted business information.
- I can manage public-facing information.
- Changes are validated and saved.

#### UR-PROV-003 — Manage Business Location

**Priority:** Must Have

As a provider, I want to maintain my business location so that customers can understand where services are offered.

Acceptance criteria:

- I can maintain permitted address information.
- Location details are validated.
- Public and private location information are handled separately.
- Existing bookings retain their relevant historical location details.

### 5.2 Service Management

#### UR-PROV-004 — Create Services

**Priority:** Must Have

As a provider, I want to create services so that customers can discover what my business offers.

Acceptance criteria:

- I can enter service information.
- I can configure the applicable price and duration.
- I can select supported appointment locations.
- New services are associated with my business.

#### UR-PROV-005 — Update Services

**Priority:** Must Have

As a provider, I want to update my services so that customers see current information.

Acceptance criteria:

- I can update permitted service information.
- Invalid values are rejected.
- Historical booking details are preserved.
- Changes affect future bookings according to the approved policy.

#### UR-PROV-006 — Deactivate Services

**Priority:** Must Have

As a provider, I want to deactivate services that I no longer offer.

Acceptance criteria:

- I can deactivate eligible services.
- Deactivated services are excluded from new booking options.
- Existing bookings remain available for management.
- Deactivation does not silently delete booking history.

### 5.3 Staff Management

#### UR-PROV-007 — Add Staff Members

**Priority:** Must Have

As a provider, I want to add staff members so that I can manage the people delivering my services.

Acceptance criteria:

- I can create staff profiles associated with my business.
- Staff information is validated.
- I can view my staff list.
- I cannot manage staff belonging to another provider.

#### UR-PROV-008 — Assign Services to Staff

**Priority:** Must Have

As a provider, I want to assign services to eligible staff members so that bookings are made with appropriately qualified staff.

Acceptance criteria:

- I can manage staff-service assignments.
- Only my services and staff are available for assignment.
- Invalid assignments are rejected.
- Booking availability respects assignments.

#### UR-PROV-009 — Manage Staff Schedules

**Priority:** Must Have

As a provider, I want to manage staff schedules so that appointment availability reflects staff working hours.

Acceptance criteria:

- I can configure working hours.
- I can record unavailable periods.
- Existing appointments are considered.
- Schedule conflicts are handled safely.

#### UR-PROV-010 — Manage Staff Status

**Priority:** Should Have

As a provider, I want to activate or deactivate staff members so that I can manage staffing changes.

Acceptance criteria:

- I can update permitted staff status.
- Inactive staff are excluded from new eligible bookings.
- Existing appointments are preserved and handled according to policy.

### 5.4 Availability and Booking Management

#### UR-PROV-011 — Manage Business Availability

**Priority:** Must Have

As a provider, I want to manage my business operating hours so that customers see appropriate appointment availability.

Acceptance criteria:

- I can configure operating days and hours.
- I can update schedules.
- Invalid schedule entries are rejected.
- Existing bookings are not silently cancelled by schedule changes.

#### UR-PROV-012 — View Booking Requests

**Priority:** Must Have

As a provider, I want to view incoming booking requests so that I can manage customer appointments.

Acceptance criteria:

- I can view bookings belonging to my business.
- I can identify the customer and requested service.
- I can see appointment date, time, location, and status.
- I cannot access another provider's private bookings.

#### UR-PROV-013 — Confirm Bookings

**Priority:** Must Have

As a provider, I want to confirm eligible booking requests so that customers know their appointments are accepted.

Acceptance criteria:

- I can confirm eligible requests.
- Invalid state transitions are rejected.
- Booking details remain consistent.
- Customers receive applicable updates.

#### UR-PROV-014 — Cancel Bookings

**Priority:** Must Have

As a provider, I want to cancel eligible bookings when necessary so that I can manage operational changes.

Acceptance criteria:

- Only authorized cancellations are permitted.
- Applicable policies are enforced.
- Cancellation reasons may be recorded where supported.
- Relevant customers are notified.

#### UR-PROV-015 — Mark Bookings Completed

**Priority:** Must Have

As a provider, I want to mark eligible appointments as completed so that booking history reflects the actual service outcome.

Acceptance criteria:

- Only eligible bookings can be completed.
- The operation is authorized.
- The status change is recorded.
- Relevant follow-up workflows can be triggered.

#### UR-PROV-016 — View Booking Calendar

**Priority:** Should Have

As a provider, I want to view appointments in a calendar-style interface so that I can understand my business schedule.

Acceptance criteria:

- I can view appointments by date.
- I can identify booking statuses.
- I can filter or organize appointments by supported criteria.
- Time values are displayed in the relevant business timezone.

## 6. Staff Requirements

The exact staff account model and permitted actions require approval. These requirements describe expected staff-facing capabilities where staff access is enabled.

### UR-STAFF-001 — Access Assigned Appointments

**Priority:** Should Have

As a staff member, I want to view appointments assigned to me so that I know my work schedule.

Acceptance criteria:

- I can access only authorized appointments.
- Appointment information is relevant to my responsibilities.
- Customer information is restricted to what I need to perform the service.

### UR-STAFF-002 — View Work Schedule

**Priority:** Should Have

As a staff member, I want to view my working schedule so that I can plan my availability.

Acceptance criteria:

- I can view my permitted schedule.
- Appointment times are clear.
- Schedule changes are reflected appropriately.

### UR-STAFF-003 — View Booking Details

**Priority:** Should Have

As a staff member, I want to view relevant booking details so that I can prepare for an appointment.

Acceptance criteria:

- I can view assigned appointment details.
- I can access permitted service information.
- Private information outside my responsibilities is restricted.

### UR-STAFF-004 — Update Appointment Status

**Priority:** Could Have

As a staff member, I want to update appointment outcomes when authorized so that booking information remains accurate.

Acceptance criteria:

- Only permitted status transitions are available.
- Authorization is checked by the backend.
- Status changes are recorded.
- Unauthorized operations are rejected.

### UR-STAFF-005 — View Unavailable Periods

**Priority:** Should Have

As a staff member, I want to understand my unavailable periods so that I can avoid scheduling conflicts.

Acceptance criteria:

- I can view relevant unavailable periods.
- Private provider information is not exposed.
- Availability reflects the applicable business rules.

## 7. Administrator Requirements

### 7.1 Platform Management

#### UR-ADMIN-001 — Access Administration Tools

**Priority:** Must Have

As an administrator, I want to access authorized administrative tools so that I can manage platform operations.

Acceptance criteria:

- Administrative access requires authentication.
- Permissions determine available actions.
- Administrative access is logged appropriately.
- Ordinary user accounts cannot access administrative functions.

#### UR-ADMIN-002 — Manage Customer Accounts

**Priority:** Should Have

As an administrator, I want to review and manage customer accounts so that I can handle operational issues.

Acceptance criteria:

- I can search or retrieve authorized customer records.
- I can view permitted account information.
- Supported account status operations are permission-controlled.
- Administrative changes are auditable.

#### UR-ADMIN-003 — Manage Provider Accounts

**Priority:** Should Have

As an administrator, I want to review provider accounts so that I can manage provider onboarding and platform eligibility.

Acceptance criteria:

- I can review provider information.
- I can perform authorized approval or status operations.
- Provider status changes are recorded.
- Existing bookings are handled according to approved policy.

#### UR-ADMIN-004 — Manage Service Categories

**Priority:** Should Have

As an administrator, I want to manage service categories so that service discovery remains organized.

Acceptance criteria:

- I can create and update categories.
- I can manage category status.
- Existing service relationships are handled consistently.

### 7.2 Booking and Operational Oversight

#### UR-ADMIN-005 — View Platform Bookings

**Priority:** Should Have

As an administrator, I want to view bookings across the platform so that I can support operational activities.

Acceptance criteria:

- I can search and filter permitted booking records.
- I can view relevant booking information.
- Access is restricted according to administrative permissions.
- Sensitive information is protected.

#### UR-ADMIN-006 — Review Audit Records

**Priority:** Should Have

As an administrator, I want to review important platform activity so that I can investigate operational issues.

Acceptance criteria:

- Relevant business and administrative events are recorded.
- I can access records according to my permissions.
- Audit history cannot be silently modified through ordinary administrative operations.

#### UR-ADMIN-007 — View Operational Reports

**Priority:** Could Have

As an administrator, I want to view platform reports so that I can understand operational activity.

Potential reports include:

- Booking volume.
- Booking status distribution.
- Provider activity.
- Customer activity.
- Service usage.
- Notification processing status.

Report definitions and access permissions require approval.

## 8. Shared User Experience Requirements

### UR-SHARED-001 — Clear Navigation

**Priority:** Must Have

As a platform user, I want clear navigation so that I can find the features relevant to my role.

Acceptance criteria:

- Navigation reflects available permissions.
- Important actions are easy to locate.
- Page and screen labels use consistent terminology.

### UR-SHARED-002 — Understandable Feedback

**Priority:** Must Have

As a platform user, I want clear feedback after important actions so that I understand whether an operation succeeded.

Acceptance criteria:

- Successful operations are acknowledged.
- Validation failures identify the relevant fields.
- Permission errors explain that access is unavailable.
- Network and server failures are distinguishable where possible.

### UR-SHARED-003 — Loading States

**Priority:** Must Have

As a platform user, I want to know when information is loading or an operation is processing.

Acceptance criteria:

- Loading indicators are displayed for relevant operations.
- Duplicate submissions are controlled.
- Long-running operations provide suitable feedback.

### UR-SHARED-004 — Responsive Web Experience

**Priority:** Must Have

As a web user, I want the application to work across supported screen sizes so that I can use Pellora on different devices.

Acceptance criteria:

- Primary workflows work on supported desktop and mobile browsers.
- Content adapts to available screen space.
- Forms and interactive controls remain usable.

### UR-SHARED-005 — Accessible Interaction

**Priority:** Should Have

As a user with accessibility needs, I want the platform to support accessible interactions.

Acceptance criteria:

- Important controls have meaningful labels.
- Keyboard navigation works on the web application.
- Screen reader information is available where supported.
- Text and interactive elements remain usable with accessibility settings.

### UR-SHARED-006 — Secure Access to Personal Information

**Priority:** Must Have

As a user, I want my personal information protected so that other users cannot access it without authorization.

Acceptance criteria:

- Users can access only permitted records.
- Sensitive data is not exposed through public interfaces.
- Protected operations are validated by the backend.

## 9. User Requirements Across Platforms

Pellora provides access through Angular web and Flutter mobile applications.

The intended experience should be consistent across both platforms.

| Capability | Web application | Mobile application |
|---|---|---|
| Account access | Supported | Supported |
| Profile management | Supported | Supported |
| Provider discovery | Supported | Supported |
| Service discovery | Supported | Supported |
| Availability viewing | Supported | Supported |
| Booking creation | Supported | Supported |
| Booking management | Supported | Supported |
| Notifications | Web-compatible notification experience | Push and in-app support planned |
| Provider operations | According to approved role scope | According to approved role scope |
| Staff operations | If included in approved scope | If included in approved scope |
| Administration | Web-oriented management experience | Not an initial assumption |

The exact platform feature matrix should be finalized for each release.

## 10. User Journey Summaries

### 10.1 Customer Booking Journey

1. Customer opens Pellora.
2. Customer registers or logs in.
3. Customer discovers providers or services.
4. Customer selects a service.
5. Customer selects an eligible provider.
6. Customer reviews available appointment slots.
7. Customer selects a date and time.
8. Customer selects an eligible appointment location.
9. Customer reviews booking information.
10. Customer submits the booking.
11. Backend validates and persists the booking.
12. Customer receives the booking result and applicable updates.

### 10.2 Provider Setup Journey

1. Provider registers.
2. Provider completes required business information.
3. Provider completes any applicable onboarding process.
4. Provider configures business information.
5. Provider creates services.
6. Provider adds staff members.
7. Provider assigns services to staff.
8. Provider configures operating hours and staff schedules.
9. Eligible services and availability become available for customer discovery.

### 10.3 Provider Booking Management Journey

1. Provider accesses the booking dashboard.
2. Provider reviews incoming booking requests.
3. Provider reviews appointment details.
4. Provider confirms or otherwise manages eligible bookings.
5. Provider handles schedule changes where permitted.
6. Provider marks eligible completed appointments.
7. Booking history reflects the resulting activity.

### 10.4 Staff Appointment Journey

1. Staff member accesses the supported staff interface.
2. Staff member views their schedule.
3. Staff member reviews assigned appointments.
4. Staff member accesses permitted customer and service information.
5. Staff member performs authorized appointment operations.
6. Relevant booking changes are recorded.

### 10.5 Administrator Operations Journey

1. Administrator authenticates.
2. Administrator opens authorized management tools.
3. Administrator searches relevant platform records.
4. Administrator reviews provider, customer, or booking information.
5. Administrator performs permitted operational actions.
6. Administrative activity is recorded.

## 11. User Permissions and Privacy Expectations

Users should only access information necessary for their responsibilities.

| Information | Customer | Provider | Staff | Administrator |
|---|---|---|---|---|
| Own profile | Own | Own | According to account model | Authorized access |
| Public provider profile | View | Manage own | View where relevant | Manage where authorized |
| Customer booking | Own | Own business | Assigned bookings only | Authorized access |
| Provider services | View | Manage own | View assigned services | Authorized access |
| Staff schedules | Limited booking context | Manage own business | Own schedule | Authorized access |
| Private appointment address | Own booking | Relevant business bookings | Only when needed | Authorized access |
| Audit records | Not normally | Limited relevant records | Not normally | Authorized access |

This table is an initial access model. Actual permissions must be defined and enforced through the backend authorization system.

## 12. Usability and Accessibility Expectations

All user groups should be able to complete their primary workflows without unnecessary complexity.

The platform should:

- Use consistent terminology.
- Present important information clearly.
- Provide understandable form validation.
- Show relevant loading and processing states.
- Prevent accidental duplicate submissions.
- Provide clear confirmation before sensitive actions.
- Support accessible navigation and controls.
- Avoid exposing irrelevant technical error messages.

## 13. Dependencies and Open Decisions

Some user requirements depend on decisions that are not yet finalized.

| Decision | Affected users |
|---|---|
| Registration and verification methods | Customers, providers, staff |
| Multi-role account support | All users |
| Provider approval workflow | Providers, administrators |
| Staff login model | Staff, providers |
| Staff selection during booking | Customers, providers |
| Automatic staff assignment | Customers, providers, staff |
| Cancellation deadlines and fees | Customers, providers |
| Rescheduling policy | Customers, providers |
| Notification preferences | All users |
| Review eligibility and moderation | Customers, providers, administrators |
| Payment methods and timing | Customers, providers |
| Administrative permission groups | Administrators |
| Mobile release feature scope | All user groups |

These decisions should be recorded and approved before dependent user experiences are finalized.

## 14. Related Documentation

- `technical/requirements/requirements-overview.md`
- `technical/requirements/functional-requirements.md`
- `technical/requirements/business-requirements.md`
- `technical/requirements/customer-requirements.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/staff-requirements.md`
- `technical/domain/user-roles-and-permissions.md`
- `technical/domain/customer-domain.md`
- `technical/domain/provider-domain.md`
- `technical/domain/staff-management.md`
- `technical/domain/booking-domain.md`
- `technical/frontend/`
- `technical/mobile/`
- `technical/security/`

## 15. Maintenance

User requirements should be reviewed when:

- New user roles are introduced.
- Existing workflows change.
- The web or mobile feature scope changes.
- User feedback reveals usability problems.
- Permission policies change.
- New business capabilities are introduced.

Changes should be reflected in the relevant functional requirements, interface designs, API specifications, and acceptance tests.

## 16. Baseline Principle

User requirements describe the outcomes Pellora users need, not the internal implementation details.

Each approved requirement should be understandable to its intended user group and traceable to:

1. A functional or non-functional requirement.
2. A relevant user workflow.
3. A technical implementation area.
4. An acceptance test.

Unresolved account, permission, and business policies must remain explicit until approved.