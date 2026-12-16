# Provider Onboarding

## 1. Purpose

This document describes the provider onboarding process in Pellora.

Provider onboarding is the process through which a business or independent professional registers on Pellora, creates a provider profile, configures business information, publishes services, and becomes eligible to receive customer bookings.

The onboarding process should help providers establish their presence on the platform while ensuring that required business information is collected and validated.

This document covers:

- Provider registration.
- Provider account association.
- Business profile creation.
- Contact information.
- Business location.
- Provider verification.
- Service configuration.
- Staff setup.
- Availability configuration.
- Provider activation.
- Onboarding status management.

## 2. Onboarding Objectives

The provider onboarding process should achieve the following objectives.

### 2.1 Simple registration

Allow eligible businesses and professionals to register without unnecessary complexity.

### 2.2 Complete business information

Collect enough information to create a useful provider profile.

### 2.3 Service readiness

Help providers configure the services, prices, durations, and locations they offer.

### 2.4 Scheduling readiness

Ensure providers configure the information required to calculate appointment availability.

### 2.5 Marketplace quality

Support verification and administrative review if required by Pellora's trust and safety policies.

### 2.6 Booking eligibility

Ensure that providers satisfy the required onboarding conditions before accepting new bookings.

## 3. Provider Onboarding Overview

A proposed onboarding journey is:

```mermaid id="c8v3qa"
flowchart TD
    A["Start Provider Registration"] --> B["Authenticate or Create Account"]
    B --> C["Create Provider Profile"]
    C --> D["Enter Business Information"]
    D --> E["Configure Business Location"]
    E --> F["Add Services"]
    F --> G["Configure Pricing and Duration"]
    G --> H["Add Staff if Applicable"]
    H --> I["Configure Availability"]
    I --> J["Submit Onboarding"]
    J --> K{"Verification Required?"}
    K -->|Yes| L["Administrative Review"]
    K -->|No| M["Evaluate Activation Requirements"]
    L --> N{"Approved?"}
    N -->|Yes| M
    N -->|No| O["Request Changes or Reject"]
    M --> P["Activate Provider"]
    P --> Q["Provider Eligible for Bookings"]
```

This represents a proposed workflow. The final onboarding stages depend on product and operational decisions.

## 4. Provider Registration

Provider registration establishes the user's intention to offer services through Pellora.

A provider may register using an existing account or through a registration process that creates a new account.

### 4.1 Registration Information

Potential registration fields include:

| Field | Description |
|---|---|
| Full name | Name of the registering person |
| Email | Account email address |
| Phone number | Contact number |
| Password | Authentication credential, if password-based registration is used |
| Provider type | Business or independent professional |
| Business name | Public business name |

The exact required fields must be defined by the registration requirements.

### 4.2 Account Association

The provider profile must be associated with an authenticated user or authorized account.

The relationship between a user and a provider must be established by the backend.

The client must not be able to associate itself with arbitrary provider IDs or assign privileged roles through registration payloads.

### 4.3 Duplicate Registration

The onboarding process should handle duplicate registrations carefully.

Potential duplicate checks may include:

- Existing account email.
- Existing verified phone number.
- Existing provider profile associated with the account.
- Duplicate business registration information, where collected.

Duplicate detection should not unnecessarily expose another user's private information.

## 5. Provider Profile Creation

After registration, the provider creates a business profile.

The profile represents the provider publicly within Pellora.

### 5.1 Profile Information

Potential profile information includes:

| Field | Description |
|---|---|
| Business name | Provider's public name |
| Business description | Introduction to the business |
| Provider type | Business or independent professional |
| Profile image | Business or professional image |
| Contact email | Business contact email |
| Contact phone | Business contact number |
| Business address | Primary business address |
| Service categories | Categories associated with offerings |
| Business timezone | Timezone used for scheduling |

### 5.2 Profile Image and Gallery

Providers may upload images to improve their profiles.

Potential image types include:

- Business logo.
- Profile image.
- Service images.
- Work portfolio.
- Business interior images.

All uploads must follow Pellora's file validation and storage security requirements.

### 5.3 Profile Completeness

The platform may calculate a profile completeness indicator.

Potential completeness conditions include:

- Business name provided.
- Description provided.
- Contact information verified where required.
- Location configured.
- At least one service created.
- Required images uploaded, if applicable.

A completeness score should not automatically imply verification or approval.

## 6. Business Information

Providers should supply information that helps customers understand the business.

Potential business information includes:

- Business name.
- Business description.
- Business category.
- Contact information.
- Business operating model.
- Service delivery options.
- Business hours.
- Public location information.

The platform should distinguish information intended for customers from private administrative information.

## 7. Business Location Setup

Providers configure the locations associated with their services.

### 7.1 Provider Business Address

A provider offering services at their premises should provide a valid business address.

Potential address fields include:

- Address line.
- Locality.
- City.
- State.
- Postal code.
- Country.
- Geographic coordinates, if supported.

### 7.2 Service Location Preferences

Providers may choose which service delivery arrangements they support.

The initial supported booking location types are:

| Value | Description |
|---|---|
| `at_provider` | Customer visits provider premises |
| `at_customer_home` | Provider visits customer home |
| `at_event_venue` | Provider visits an event venue |

The provider's supported location types should be validated when customers create bookings.

### 7.3 Business Timezone

The provider should have an associated business timezone for scheduling.

The default business timezone is Asia/Kolkata.

Appointment timestamps should be stored in UTC and displayed using the relevant business timezone.

## 8. Provider Verification

Verification may be introduced to improve marketplace trust and validate provider information.

### 8.1 Potential Verification Information

Depending on the provider type and business requirements, verification may involve:

- Identity information.
- Business contact verification.
- Business address.
- Business registration information.
- Professional credentials.
- Supporting documents.

Not every provider should automatically be assumed to require the same verification documents.

### 8.2 Verification Workflow

A potential verification process:

1. Provider submits required information.
2. Backend records the submission.
3. Provider enters a review state.
4. Authorized administrator reviews the submission.
5. Administrator approves, rejects, or requests additional information.
6. Provider receives the result.
7. Provider completes any outstanding requirements.

### 8.3 Verification Status

Potential verification statuses include:

| Status | Description |
|---|---|
| `not_started` | Verification has not started |
| `pending` | Submission is awaiting review |
| `under_review` | Submission is being evaluated |
| `approved` | Verification requirements were satisfied |
| `rejected` | Submission was not accepted |
| `requires_changes` | Additional information is required |

These values are illustrative and should be finalized with the verification workflow.

### 8.4 Verification and Provider Activation

Verification status and provider activation status should be separate concepts.

A provider may have completed profile setup but still be awaiting approval.

Similarly, a provider may be verified but temporarily inactive.

The backend should evaluate the applicable conditions before allowing new bookings.

## 9. Service Configuration

Providers must configure at least one eligible service before receiving bookings.

### 9.1 Service Creation

A service may require:

- Service name.
- Description.
- Category.
- Price.
- Duration.
- Supported locations.
- Eligible staff, where applicable.

### 9.2 Service Validation

The backend should validate:

- Required service fields.
- Valid price.
- Positive duration.
- Valid service category.
- Provider ownership.
- Supported location types.
- Staff eligibility.

### 9.3 Service Activation

Providers should be able to activate or deactivate services according to their permissions.

Inactive services should not be available for new bookings.

Existing bookings should retain their historical service details.

## 10. Staff Setup

Providers operating with multiple staff members may configure staff during onboarding or later.

Staff setup may include:

- Staff name.
- Contact details.
- Profile image.
- Assigned services.
- Working schedule.
- Unavailable periods.
- Active or inactive status.

Independent providers may skip staff setup if the product supports self-performed services.

Staff login access is optional and should be handled separately from staff profile creation.

## 11. Availability Configuration

Providers must configure the scheduling information required to receive bookings.

### 11.1 Provider Operating Hours

The provider may define operating hours for each day of the week.

Example:

| Day | Opening | Closing |
|---|---|---|
| Monday | 09:00 | 18:00 |
| Tuesday | 09:00 | 18:00 |
| Wednesday | 09:00 | 18:00 |
| Thursday | 09:00 | 18:00 |
| Friday | 09:00 | 18:00 |
| Saturday | 10:00 | 17:00 |
| Sunday | Closed | Closed |

These values are examples, not Pellora's default business hours.

### 11.2 Staff Availability

For multi-staff providers, individual staff schedules may be configured.

Staff availability must be considered when determining whether a particular appointment can be accepted.

### 11.3 Unavailable Periods

Providers should be able to define unavailable periods such as:

- Holidays.
- Temporary closures.
- Staff leave.
- Maintenance.
- Special events.

### 11.4 Availability Validation

The backend should calculate availability using:

- Provider operating hours.
- Staff schedules.
- Service duration.
- Existing active bookings.
- Unavailable periods.
- Appointment location constraints.

A displayed slot is only an availability result. It does not reserve the appointment.

The backend must revalidate the slot when the customer submits a booking.

## 12. Onboarding Progress

Pellora may provide an onboarding progress indicator.

Potential stages include:

| Stage | Completion condition |
|---|---|
| Account setup | Required account information completed |
| Provider profile | Required business profile information completed |
| Location setup | Required location information configured |
| Service setup | At least one valid service created |
| Pricing setup | Valid service prices configured |
| Staff setup | Required staff configuration completed |
| Availability setup | Scheduling information configured |
| Verification | Required verification completed |
| Final review | Activation requirements satisfied |

The progress indicator should help providers understand what remains before they can receive bookings.

It should not replace backend validation.

## 13. Provider Activation

Provider activation determines whether the provider is eligible to use booking-related functionality.

### 13.1 Activation Requirements

Potential activation requirements include:

- Valid provider account.
- Complete required profile information.
- Valid business contact information.
- At least one active service.
- Valid pricing and duration.
- Required location configuration.
- Valid availability configuration.
- Required verification approval.
- No active administrative suspension.

The exact requirements must be finalized.

### 13.2 Activation States

Potential provider operational states include:

| Status | Description |
|---|---|
| `draft` | Provider profile is being configured |
| `pending` | Awaiting required submission or review |
| `active` | Provider is eligible for permitted operations |
| `inactive` | Provider is not currently accepting bookings |
| `suspended` | Provider access is restricted |
| `rejected` | Provider application was not approved |

These are proposed states. The implementation should use a clearly defined lifecycle and permitted transitions.

### 13.3 Activation Enforcement

The backend must verify provider eligibility when:

- Publishing a provider profile.
- Activating services.
- Displaying bookable provider offerings.
- Creating bookings.
- Performing restricted provider operations.

Frontend visibility alone must not determine provider eligibility.

## 14. Incomplete Onboarding

Providers may leave onboarding before completing all required steps.

Pellora should support saving incomplete progress where appropriate.

Potential behavior includes:

- Saving profile information as a draft.
- Allowing providers to return later.
- Displaying incomplete requirements.
- Preventing booking activation until required steps are complete.
- Preserving submitted verification information.
- Allowing corrections after administrative feedback.

Incomplete onboarding should not create publicly bookable services unintentionally.

## 15. Provider Rejection and Resubmission

If provider verification or approval is introduced, rejected submissions should have a clear resolution process.

Potential capabilities include:

- Displaying the rejection reason.
- Requesting updated information.
- Uploading replacement documents.
- Resubmitting the application.
- Tracking review status.

The platform should avoid exposing internal administrative notes as public rejection messages.

Resubmission permissions and limits should be defined in the operational policy.

## 16. Provider Suspension During or After Onboarding

Administrators may need to suspend a provider for operational or policy reasons.

Suspension may restrict:

- Provider profile visibility.
- New booking creation.
- Service activation.
- Provider management operations.

Existing bookings should not be silently cancelled because a provider is suspended.

Affected appointments should be handled through an explicit operational process.

Suspension and reinstatement actions should be recorded in audit logs.

## 17. Onboarding Notifications

Providers may receive notifications about onboarding progress.

Potential events include:

- Registration completed.
- Profile setup incomplete.
- Verification submitted.
- Verification approved.
- Verification rejected.
- Additional information requested.
- Provider activated.
- Provider suspended.

Notifications may use in-app, email, or push channels depending on available integrations.

Notifications should not contain sensitive verification documents or unnecessary personal information.

## 18. Onboarding Domain Events

Potential onboarding-related events include:

| Event | Description |
|---|---|
| `provider.registration_started` | Provider registration initiated |
| `provider.profile_created` | Provider profile created |
| `provider.profile_completed` | Required profile information completed |
| `provider.verification_submitted` | Verification information submitted |
| `provider.verification_approved` | Verification approved |
| `provider.verification_rejected` | Verification rejected |
| `provider.onboarding_completed` | Required onboarding steps completed |
| `provider.activated` | Provider activated |
| `provider.onboarding_reopened` | Provider returned to complete outstanding requirements |

These event names are illustrative.

The actual event system should follow Pellora's backend architecture and integration standards.

## 19. Onboarding Security and Privacy

Provider onboarding may collect sensitive business and identity information.

The platform must:

- Authenticate provider actions.
- Validate provider ownership.
- Restrict verification document access.
- Validate uploaded files.
- Protect private contact information.
- Avoid exposing sensitive documents through public APIs.
- Store credentials outside source control.
- Record sensitive administrative actions.
- Apply appropriate data retention policies.
- Restrict administrative review permissions.

Verification documents should be stored using appropriate private file-storage controls.

## 20. Onboarding Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| User starts provider registration | Registration initiated |
| User creates provider profile | Profile associated with authorized account |
| User attempts to create another user's provider profile | Denied |
| Provider saves incomplete profile | Draft preserved |
| Provider adds valid service | Service created |
| Provider adds invalid service | Validation error |
| Provider skips optional staff setup | Allowed where supported |
| Provider submits verification | Submission recorded |
| Unauthorized user accesses verification document | Denied |
| Administrator approves eligible submission | Verification updated |
| Provider completes required onboarding | Completion recorded |
| Provider attempts booking while ineligible | Booking rejected |
| Provider becomes active | Eligible operations permitted |
| Suspended provider attempts new booking | Booking rejected |
| Provider resumes incomplete onboarding | Saved progress available |

Testing should include permission checks, document security, state transitions, and booking eligibility.

## 21. Related Documentation

- [Domain Overview](domain-overview.md)
- [Business Model](business-model.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Provider Domain](provider-domain.md)
- [Staff Management](staff-management.md)
- [Service Catalog](service-catalog.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Business Rules](business-rules.md)
- [File Upload Security](../security/file-upload-security.md)
- [File Storage Integration](../integrations/file-storage-integration.md)
- [Provider Endpoints](../api/provider-endpoints.md)
- [Security Architecture](../security/security-architecture.md)

---

**Document status:** Initial provider onboarding definition.

**Important:** Provider registration, profile creation, service configuration, and availability setup form the proposed onboarding process. Verification requirements, mandatory documents, approval policies, and exact activation conditions remain subject to product and operational decisions.