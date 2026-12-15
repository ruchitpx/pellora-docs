# Pellora – Features and Product Scope

## 1. Overview

This document defines the functional features and product scope of Pellora.

It separates the initial Minimum Viable Product (MVP) from future enhancements and features that are explicitly excluded from the first release.

The primary objective is to develop a reliable booking and appointment management platform for small salons, studios and independent beauty professionals.

## 2. Product Scope

Pellora will initially provide three major application areas:

1. Customer Booking Platform.
2. Provider Management Platform.
3. Platform Administration.

The mobile application will be developed after validating the initial web application.

## 3. Feature Prioritization

Features are classified into four priorities.

| Priority | Meaning |
|---|---|
| P0 – Critical | Essential for the MVP to function |
| P1 – High | Important for the initial pilot |
| P2 – Medium | Planned after MVP validation |
| P3 – Low | Long-term enhancement |

## 4. Authentication and Account Management

### 4.1 User Registration

Users should be able to create accounts based on their roles.

Supported roles:
- Customer.
- Provider Owner.
- Staff.

Administrators will have separately controlled access.

**Features:**
- Account registration.
- Login and logout.
- Contact verification.
- Password management.
- Account activation.
- Account deactivation.

**Priority:** P0

### 4.2 User Profiles

Users should be able to maintain their personal information.

Profile information may include:
- Full name.
- Email address.
- Mobile number.
- Profile photo.
- Preferred language.

**Priority:** P1

## 5. Provider Management

### 5.1 Provider Registration

Providers should be able to register their businesses.

**Features:**
- Business registration.
- Business name.
- Business description.
- Business category.
- Contact information.
- Business address.
- Service location preferences.
- Identity verification documents.
- Business photographs.

**Priority:** P0

### 5.2 Provider Verification

Administrators should review provider registrations.

**Features:**
- View submitted applications.
- Review business information.
- Review verification documents.
- Approve providers.
- Reject applications.
- Request additional information.
- Suspend approved providers when necessary.

**Priority:** P0

### 5.3 Provider Profile Management

Providers should be able to manage their public booking profiles.

**Features:**
- Update business information.
- Upload profile photos.
- Upload gallery images.
- Update contact details.
- Manage business address.
- Configure supported service locations.
- Set business visibility.

**Priority:** P1

## 6. Service Management

Providers should be able to create and manage their service menus.

### Features

- Create services.
- Edit services.
- Delete or deactivate services.
- Assign categories.
- Add descriptions.
- Configure prices.
- Configure durations.
- Assign eligible staff.
- Configure supported location types.
- Configure service buffers.

### Service Information

| Field | Description |
|---|---|
| Service Name | Name of the service |
| Category | Service category |
| Description | Service details |
| Duration | Estimated service duration |
| Price | Service price |
| Assigned Staff | Eligible staff members |
| Location Type | Supported booking locations |
| Buffer Time | Additional required time |
| Status | Active or inactive |

**Priority:** P0

## 7. Staff Management

Providers should be able to manage employees and professionals working under their business.

### Features

- Add staff members.
- Edit staff information.
- Activate or deactivate staff.
- Assign services.
- Configure working hours.
- Configure breaks.
- Configure time off.
- View staff calendars.
- View assigned appointments.

### Staff Information

- Full name.
- Email.
- Mobile number.
- Profile photo.
- Assigned services.
- Working schedule.
- Account status.

**Priority:** P0

## 8. Working Hours and Availability Management

The platform must support configurable provider and staff schedules.

### Features

- Weekly working hours.
- Daily working hours.
- Break schedules.
- Holidays.
- Leave management.
- Temporary schedule changes.
- Appointment buffers.
- Booking availability.

### Availability Rules

A time slot must only be displayed when:

1. The provider is available.
2. The selected staff member is available.
3. The service is active.
4. The service duration fits within working hours.
5. No conflicting appointment exists.
6. Breaks and time off are respected.
7. Required buffers are respected.

**Priority:** P0

## 9. Booking Management

Booking management is one of Pellora's most important features.

### 9.1 Customer Booking

Customers should be able to:

- Open provider booking pages.
- View services.
- Select a service.
- Select a staff member.
- Choose any available staff member.
- Select a location.
- Select a date.
- View available time slots.
- Enter customer information.
- Submit booking requests.
- Receive booking confirmation.

**Priority:** P0

### 9.2 Booking Status

The platform should support the following booking statuses:

| Status | Description |
|---|---|
| Pending | Booking is awaiting provider confirmation |
| Confirmed | Booking has been accepted |
| Rejected | Provider has declined the request |
| Cancelled | Booking has been cancelled |
| Completed | Service has been completed |
| No-show | Customer did not attend |

**Priority:** P0

### 9.3 Booking Management for Providers

Providers should be able to:

- View all business appointments.
- View daily appointments.
- View upcoming appointments.
- Confirm pending requests.
- Reject requests.
- Cancel appointments.
- Reschedule appointments.
- Update booking status.
- View customer details.
- View booking history.

**Priority:** P0

### 9.4 Booking Rules

- A confirmed appointment must reserve the required time.
- Conflicting confirmed appointments must not be allowed.
- Cancelled bookings must release their reserved availability.
- Rescheduling must validate the new time slot.
- Booking policies must be visible to customers.
- All booking changes must be recorded.
- Booking operations must be protected against concurrent requests.

**Priority:** P0

## 10. Customer Management

Providers should have access to relevant customer information associated with their bookings.

### Features

- Customer profiles.
- Customer contact information.
- Booking history.
- Previous services.
- Upcoming appointments.
- Customer notes where permitted.

Customer information must only be accessible to authorized users.

**Priority:** P1

## 11. Notifications and Reminders

Pellora should notify customers and providers about important booking events.

### Notification Events

- New booking request.
- Booking confirmation.
- Booking rejection.
- Booking cancellation.
- Booking rescheduling.
- Upcoming appointment reminder.

### Notification Channels

Potential channels:

- Email.
- SMS.
- WhatsApp.

The initial notification channel will be finalized separately.

### Notification Management

- Notification templates.
- Notification scheduling.
- Delivery status.
- Retry handling.
- Notification preferences.

**Priority:** P1

## 12. Provider Dashboard

Providers should have a centralized dashboard.

### Dashboard Information

- Today's appointments.
- Upcoming appointments.
- Pending booking requests.
- Confirmed appointments.
- Cancelled appointments.
- Completed appointments.
- Staff availability.
- Recent booking activity.

**Priority:** P0

## 13. Administration

The platform administration area will provide operational controls.

### Features

- Customer management.
- Provider management.
- Provider verification.
- Staff management.
- Booking monitoring.
- Report management.
- Complaint management.
- Account suspension.
- Platform activity monitoring.

### Administrative Requirements

- Role-based access.
- Secure authentication.
- Audit logs.
- Restricted sensitive data access.

**Priority:** P0

## 14. Languages and Localization

Pellora initially plans to support:

1. English.
2. Hindi.
3. Gujarati.

### Features

- Language selection.
- Translated interface labels.
- Translated navigation.
- Localized validation messages.
- Localized notifications.
- Date and time formatting.

All translations should maintain consistent terminology.

**Priority:** P1

## 15. Reviews and Ratings

Customers should eventually be able to review providers after completed appointments.

### Features

- Submit ratings.
- Write reviews.
- View provider ratings.
- Report inappropriate reviews.
- Administrative review moderation.

Only customers with completed bookings should be eligible to submit booking-related reviews.

**Priority:** P2

## 16. Home-Service Management

Providers offering home visits will require additional scheduling features.

### Features

- Define service areas.
- Configure supported locations.
- Validate customer addresses.
- Configure travel-time buffers.
- Configure travel fees.
- Manage travel availability.
- Confirm home-service requests.

**Priority:** P2

## 17. Bridal and Event Booking

The platform will eventually support event-based service requests.

### Features

- Event date.
- Event venue.
- Event address.
- Number of people.
- Requested services.
- Package selection.
- Additional requirements.
- Provider quotation.
- Provider acceptance or rejection.
- Booking confirmation.

**Priority:** P2

## 18. Online Payments

Online payments will be introduced after the initial pilot.

### Planned Features

- Payment gateway integration.
- Online service payments.
- Advance deposits.
- Payment status.
- Refund handling.
- Payment transaction history.
- Subscription payments.

Payments must be handled through an appropriate licensed payment gateway.

Pellora should not directly hold customer funds.

**Priority:** P2

## 19. Marketplace and Discovery

Pellora may introduce a public marketplace after establishing a sufficient provider base.

### Features

- Search providers.
- Search by location.
- Search by service category.
- Filter by price.
- Filter by availability.
- View ratings.
- Compare providers.
- Book services.

**Priority:** P2

## 20. Business Reports and Analytics

Providers will eventually receive reports about their business performance.

### Planned Reports

- Total bookings.
- Completed bookings.
- Cancelled bookings.
- No-show rate.
- Revenue summaries.
- Popular services.
- Busiest hours.
- Repeat customers.
- Staff performance.

**Priority:** P2

## 21. Mobile Application

Pellora plans to introduce a Flutter-based mobile application.

### Planned Platforms

- Android.
- iOS.

### Planned Features

- Customer authentication.
- Provider discovery.
- Booking management.
- Appointment notifications.
- Provider dashboard.
- Staff schedule management.

**Priority:** P2

## 22. Out-of-Scope Features for MVP

The following features are excluded from the first release:

| Feature | Reason |
|---|---|
| Online payments | Avoid unnecessary payment complexity during validation |
| Public marketplace | Focus on provider subscriptions first |
| Mobile applications | Validate the web platform first |
| Medical services | Requires additional compliance evaluation |
| Product sales | Outside the initial booking scope |
| Advanced analytics | Not required for initial validation |
| Complex bridal packages | Introduce after core booking works |
| Multi-branch management | Not required for the initial pilot |

## 23. MVP Feature Summary

| Module | Feature | Priority |
|---|---|---|
| Authentication | User registration and login | P0 |
| Provider | Provider registration | P0 |
| Provider | Provider verification | P0 |
| Provider | Business profile | P0 |
| Services | Service management | P0 |
| Staff | Staff management | P0 |
| Scheduling | Working hours | P0 |
| Scheduling | Breaks and time off | P0 |
| Availability | Slot calculation | P0 |
| Booking | Customer booking | P0 |
| Booking | Booking management | P0 |
| Booking | Cancellation and rescheduling | P0 |
| Dashboard | Provider dashboard | P0 |
| Admin | Provider approval | P0 |
| Admin | Booking monitoring | P0 |
| Notifications | Booking confirmations and reminders | P1 |
| Customers | Customer history | P1 |
| Localization | English, Hindi and Gujarati | P1 |

## 24. MVP Acceptance Criteria

The MVP will be considered functionally ready for pilot testing when:

1. A provider can register successfully.
2. An administrator can approve a provider.
3. An approved provider can configure a business profile.
4. A provider can add services and prices.
5. A provider can add staff members.
6. Staff working hours can be configured.
7. The system calculates available appointment slots.
8. Customers can book available appointments.
9. The system prevents double bookings.
10. Providers can manage appointments.
11. Customers can cancel or reschedule eligible bookings.
12. Booking confirmations can be delivered.
13. Providers can view today's appointments.
14. Administrators can monitor provider activity.
15. Role-based permissions prevent unauthorized access.

## 25. Scope Management Rules

- P0 features must be completed before expanding the MVP.
- P1 features should be prioritized based on pilot requirements.
- P2 features should not delay the initial release.
- New features must have a clear business or user benefit.
- Changes to MVP scope must be documented.
- Technical implementation details belong in the technical documentation.

## 26. Related Documentation

- [Project Introduction](01-introduction.md)
- [Target Users and Roles](04-target-users-and-roles.md)
- [Service Categories and Locations](05-service-categories-and-locations.md)
- [User Flows](07-user-flows.md)
- [Business Model](09-business-model.md)
- [Product Roadmap](12-product-roadmap.md)

---

**Project:** Pellora  
**Document:** Features and Product Scope  
**Status:** In Progress  
**Version:** 1.0