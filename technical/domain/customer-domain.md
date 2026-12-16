# Customer Domain

## 1. Purpose

This document describes the customer domain within Pellora.

Customers are individuals who use Pellora to discover, explore, and book beauty, grooming, and wellness services.

The customer domain covers:

- Customer accounts and profiles.
- Personal and contact information.
- Service discovery.
- Provider exploration.
- Booking activities.
- Appointment history.
- Customer preferences.
- Notifications.
- Customer-related permissions and privacy.

It establishes the business requirements for customer-facing functionality across Pellora's web and mobile applications.

## 2. Customer Overview

A customer is a person who uses Pellora to find and book services offered by participating providers.

Customers interact with the platform to:

1. Discover service providers.
2. Explore available services.
3. Review service descriptions and pricing.
4. Check appointment availability.
5. Select an appointment location.
6. Choose a date and time.
7. Submit a booking request.
8. Track booking status.
9. Manage eligible bookings.
10. Receive appointment-related notifications.

A customer account provides a consistent identity across Pellora's supported applications.

## 3. Customer Lifecycle

A typical customer lifecycle includes the following stages:

```mermaid
flowchart TD
    A["Discover Pellora"] --> B["Register Account"]
    B --> C["Verify Account if Required"]
    C --> D["Complete Profile"]
    D --> E["Discover Providers and Services"]
    E --> F["Create Booking"]
    F --> G["Track Appointment"]
    G --> H["Complete Service"]
    H --> I["View Booking History"]
    I --> J["Submit Review if Supported"]
```

Customers may browse public information before registering, depending on the application's access policy.

Authentication should be required before performing protected customer operations such as creating a booking.

## 4. Customer Account

A customer account represents the authenticated identity used to access Pellora.

An account may contain:

| Attribute | Description |
|---|---|
| User ID | Unique account identifier |
| Email | Customer email address, if provided |
| Phone number | Customer contact number |
| Password credential | Securely managed authentication credential |
| Account status | Current account state |
| Created at | Account creation timestamp |
| Updated at | Last account update timestamp |
| Last login | Most recent successful login, if tracked |

The actual account fields depend on the finalized authentication and registration requirements.

### 4.1 Account Identity

Customer identity should be consistent across web and mobile applications.

The same backend account should be used when a customer accesses Pellora through:

- Angular web application.
- Flutter mobile application.

Customer data should not be duplicated merely because the user accesses different clients.

### 4.2 Account Registration

The customer registration process may collect:

- Name.
- Email address.
- Phone number.
- Password or supported authentication credentials.
- Acceptance of applicable terms and privacy notices.

Required fields must be finalized as part of the registration policy.

### 4.3 Account Verification

Pellora may require email or phone verification.

Verification helps establish control over the supplied contact information.

If verification is required:

- Verification challenges should expire.
- Verification tokens should be single-use.
- Resending should be rate-limited.
- Verification state should be maintained by the backend.
- Sensitive verification information should not be exposed in application logs.

The verification channel and exact workflow remain subject to product decisions.

## 5. Customer Profile

The customer profile stores information used to personalize the customer experience and support bookings.

Potential profile information includes:

| Field | Description |
|---|---|
| Full name | Customer's display name |
| Profile image | Optional profile photograph |
| Email | Contact email |
| Phone number | Contact phone |
| Preferred language | Preferred communication language, if supported |
| Default address | Optional saved address |
| Notification preferences | Preferred notification settings |

The profile should contain only information required for the platform's functionality.

### 5.1 Profile Management

Customers may be allowed to:

- View their profile.
- Update their name.
- Update contact information.
- Change their profile image.
- Manage saved addresses.
- Update notification preferences.
- Change authentication credentials through supported workflows.

Changes to sensitive account information may require re-verification.

### 5.2 Profile Data Validation

The backend should validate:

- Required fields.
- Field lengths.
- Email formats.
- Phone number formats.
- Image upload requirements.
- Address structure.
- Allowed profile updates.

The frontend should provide immediate validation feedback, but backend validation remains authoritative.

## 6. Customer Addresses

Customers may need to provide addresses for services delivered at their home or an event venue.

Address information may include:

| Attribute | Description |
|---|---|
| Address label | Home, work, or custom label |
| Recipient name | Person associated with the address |
| Phone number | Contact number |
| Address line | Street and building information |
| Area | Locality or neighborhood |
| City | City |
| State | State or region |
| Postal code | Postal or PIN code |
| Country | Country |
| Latitude | Optional geographic coordinate |
| Longitude | Optional geographic coordinate |

Address fields should follow the supported geographic requirements.

### 6.1 Saved Addresses

Customers may be allowed to save frequently used addresses.

Examples include:

- Home.
- Work.
- Other frequently used locations.

Saved addresses should be accessible only to their owner and authorized backend operations.

### 6.2 Booking Address Snapshot

When a booking requires a customer address, the relevant address information should be preserved with the booking.

This prevents later edits to a saved address from silently changing the location of an existing appointment.

The booking should retain the location details required to fulfill the appointment.

## 7. Service Discovery

Customers use Pellora to discover services and providers.

The discovery experience may include:

- Service categories.
- Provider profiles.
- Service listings.
- Service descriptions.
- Pricing.
- Service duration.
- Supported appointment locations.
- Availability information.
- Provider ratings, when supported.

### 7.1 Discovery by Category

Customers may explore services through categories such as:

- Hair.
- Makeup.
- Skin care.
- Grooming.
- Nail care.
- Wellness.

The final category structure should be managed according to Pellora's service catalog requirements.

### 7.2 Provider Exploration

A provider profile may display:

- Business name.
- Description.
- Profile or gallery images.
- Business location.
- Available services.
- Pricing information.
- Business hours or availability information.
- Reviews and ratings, if supported.

Only information intended for public discovery should be displayed.

### 7.3 Service Details

A customer should be able to review the selected service before creating a booking.

Important details include:

- Service name.
- Description.
- Provider.
- Price.
- Duration.
- Supported locations.
- Availability.

The backend must remain authoritative for the price and duration used when a booking is created.

## 8. Customer Booking Interaction

Customers initiate bookings through the booking workflow.

### 8.1 Booking Information

A booking request may contain:

- Selected provider.
- Selected service.
- Selected staff member, where applicable.
- Appointment date.
- Appointment time.
- Appointment location type.
- Customer address or venue details, where required.
- Customer notes, if supported.

The backend should derive trusted information such as current service pricing and duration.

### 8.2 Booking Creation

The customer submits a booking request.

The backend must:

1. Authenticate the customer.
2. Validate the selected provider.
3. Validate service availability and eligibility.
4. Validate staff assignment, if applicable.
5. Validate appointment location.
6. Calculate appointment duration and price.
7. Recheck availability.
8. Prevent scheduling conflicts.
9. Create the booking.
10. Trigger applicable notifications.

The booking must be created only if all required validations succeed.

### 8.3 Booking Ownership

Customers may access their own bookings.

They must not be able to retrieve or modify another customer's private booking by changing an identifier in an API request.

The backend must enforce ownership for every protected booking operation.

## 9. Customer Booking History

Customers should be able to review their previous and upcoming bookings.

Booking history may include:

- Booking reference.
- Provider information.
- Service information.
- Appointment date and time.
- Appointment location.
- Booking price.
- Booking status.
- Relevant booking updates.

### 9.1 Upcoming Bookings

Upcoming bookings are appointments scheduled for a future time.

Customers may be able to:

- View booking details.
- Review provider information.
- Check appointment status.
- Request cancellation.
- Request rescheduling where supported.

Available actions depend on booking status and applicable policies.

### 9.2 Past Bookings

Past bookings include completed, cancelled, and other historical appointments.

Customers should be able to review relevant historical booking information.

Historical booking details should remain understandable even if the provider later changes the service name, price, or description.

## 10. Booking Cancellation and Rescheduling

Customers may be allowed to cancel or request changes to eligible bookings.

Cancellation and rescheduling behavior must follow the finalized booking policies.

Potential considerations include:

- Current booking status.
- Time remaining before the appointment.
- Provider cancellation policy.
- Staff availability.
- Whether the appointment has already started.
- Applicable cancellation fees.
- Payment or refund state, if payment functionality exists.

The backend must determine whether an operation is permitted.

A customer must not be able to cancel a completed booking or bypass cancellation restrictions through direct API requests.

Detailed policies are documented in:

`technical/domain/cancellation-and-rescheduling.md`

## 11. Customer Notifications

Customers may receive notifications about important booking events.

Examples include:

| Event | Possible notification |
|---|---|
| Booking requested | Request acknowledgement |
| Booking confirmed | Confirmation |
| Booking cancelled | Cancellation update |
| Booking rescheduled | Updated appointment details |
| Appointment approaching | Reminder |
| Booking completed | Completion update |

Potential channels:

- In-app notifications.
- Push notifications.
- Email.
- WhatsApp click-to-chat.

Notification preferences and supported channels should be managed according to product requirements.

Notification delivery failure must not automatically reverse a valid booking operation.

## 12. Customer Reviews and Feedback

Customers may eventually be able to provide feedback about completed services.

Potential capabilities include:

- Rating a completed appointment.
- Writing a review.
- Viewing submitted reviews.
- Editing or deleting a review where permitted.
- Reporting inappropriate content.

Review eligibility should be associated with a valid booking.

The platform should prevent unauthorized users from submitting reviews for appointments they did not attend or book.

Review moderation and editing policies remain to be finalized.

## 13. Customer Privacy

Customer information must be protected throughout the platform.

Important privacy requirements include:

- Restrict access to personal profile information.
- Protect saved addresses.
- Limit access to booking details.
- Avoid exposing contact information unnecessarily.
- Protect authentication credentials.
- Avoid including sensitive data in logs.
- Use secure communication channels.
- Apply appropriate retention rules.
- Provide supported account-data management processes.

Customer addresses should be shared with providers or assigned staff only when required for service delivery and permitted by the platform's privacy policy.

## 14. Customer Account Status

Customer account status determines whether an account can access protected functionality.

Potential statuses include:

| Status | Description |
|---|---|
| `active` | Account is permitted to use available functionality |
| `inactive` | Account is not currently active |
| `suspended` | Account access is restricted |
| `pending` | Account requires an additional action |

These values are proposed and should match the final account lifecycle implementation.

Suspended or inactive accounts should not be able to perform restricted operations.

Existing booking records should remain available to authorized operational processes even when an account is suspended.

## 15. Customer Domain Business Rules

The following rules guide customer-related behavior.

### Account rules

- Customer accounts must have unique identifiers.
- Registration must validate required information.
- Authentication must be handled by the backend.
- Users cannot assign themselves privileged roles.
- Sensitive profile changes may require verification.

### Profile rules

- Customers can manage only their own profiles.
- Private information must not be exposed through public endpoints.
- Profile uploads must follow file security requirements.
- Contact information must be validated.

### Address rules

- Customers can manage only their own saved addresses.
- Booking addresses should preserve historical appointment information.
- Address information should be exposed only to authorized parties.

### Discovery rules

- Inactive or ineligible services should not be bookable.
- Public provider information should exclude private account data.
- Displayed prices and availability must be revalidated by the backend.

### Booking rules

- Customers can create bookings only for eligible services.
- Booking creation must revalidate availability.
- Customers can access only their own bookings.
- Customers cannot directly assign arbitrary booking statuses.
- Cancellation and rescheduling must follow business policies.

### Review rules

- Reviews should be associated with eligible bookings.
- Customers cannot review unrelated appointments.
- Review content must follow platform moderation policies.

## 16. Customer Domain Events

The customer domain may produce events used by other parts of Pellora.

| Event | Description |
|---|---|
| `customer.registered` | A customer account was created |
| `customer.profile_updated` | Customer profile information changed |
| `customer.contact_verified` | A contact method was verified |
| `customer.address_created` | A saved address was created |
| `customer.address_updated` | A saved address was updated |
| `customer.address_deleted` | A saved address was removed |
| `customer.account_suspended` | Customer account was suspended |

These event names are illustrative.

The actual event mechanism and naming conventions should follow the backend architecture.

Events should avoid unnecessary personal information in their payloads.

## 17. Customer Domain Testing Scenarios

Important test scenarios include:

| Scenario | Expected behavior |
|---|---|
| Customer registration with valid information | Account created |
| Registration with invalid information | Validation error |
| Duplicate account identifier | Registration rejected |
| Customer updates own profile | Update allowed |
| Customer updates another user's profile | Access denied |
| Customer views public provider | Allowed |
| Customer views private provider information | Restricted |
| Customer creates valid booking | Booking created |
| Customer creates booking for unavailable time | Request rejected |
| Customer accesses own booking | Allowed |
| Customer accesses another customer's booking | Access denied |
| Customer cancels eligible booking | Cancellation processed |
| Customer cancels completed booking | Rejected |
| Customer updates saved address | Own address updated |
| Customer accesses another customer's address | Access denied |
| Suspended customer creates booking | Rejected |
| Customer receives booking notification | Notification generated through configured channels |

Tests should cover backend validation, API authorization, frontend behavior, and mobile behavior.

## 18. Related Documentation

- [Domain Overview](domain-overview.md)
- [Business Model](business-model.md)
- [User Roles and Permissions](user-roles-and-permissions.md)
- [Provider Domain](provider-domain.md)
- [Provider Onboarding](provider-onboarding.md)
- [Service Catalog](service-catalog.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Booking Locations](booking-locations.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Notifications Domain](notifications-domain.md)
- [Reviews and Ratings](reviews-and-ratings.md)
- [Data Protection and Privacy](../security/data-protection-and-privacy.md)
- [Authentication and Authorization](../backend/authentication-and-authorization.md)

---

**Document status:** Initial customer domain definition.

**Important:** This document describes the intended customer experience and business rules. Exact registration fields, verification requirements, address management, review policies, and cancellation rules must be finalized before implementation.