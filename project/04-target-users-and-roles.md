# Pellora – Target Users and Roles

## 1. Overview

This document defines Pellora's target audience, user categories, platform roles, responsibilities and access requirements.

Pellora serves customers who book beauty, grooming and wellness services, as well as providers who offer and manage those services.

The platform also supports staff members and administrators who handle daily operations and platform management.

## 2. Target Audience

Pellora targets individuals and businesses involved in the beauty, grooming and wellness industry.

### 2.1 Primary Users

**Customers**

Individuals who want to discover and book beauty, grooming and wellness services.

**Service Providers**

Salons, studios and independent professionals who offer services and manage appointments.

### 2.2 Secondary Users

**Staff Members**

Employees or professionals working under a registered provider who perform services and manage assigned appointments.

**Platform Administrators**

Authorized platform operators responsible for provider verification, user management, reports and platform operations.

## 3. Customer Persona

### 3.1 Individual Customers

Customers looking for convenient beauty, grooming and wellness appointments.

**Examples:**
- People looking for haircuts.
- Customers booking facials.
- Individuals booking manicure or pedicure services.
- Customers looking for massage services.
- People booking makeup for special occasions.

**Requirements:**
- Easy service discovery.
- Clear service prices.
- Provider information.
- Available appointment slots.
- Convenient booking.
- Booking confirmations.
- Appointment reminders.
- Cancellation and rescheduling options.

### 3.2 Group Customers

Customers booking services for multiple people.

**Examples:**
- Bridal parties.
- Wedding guests.
- Family makeup bookings.
- Group grooming appointments.
- Special event bookings.

**Requirements:**
- Multiple service requests.
- Event date and location.
- Multiple customer details.
- Provider availability.
- Package-based bookings.

Group and event booking capabilities will be introduced after the initial MVP.

## 4. Provider Personas

### 4.1 Salon Owners

Business owners managing salons with multiple employees.

**Requirements:**
- Business profile management.
- Service and price management.
- Staff management.
- Appointment calendar.
- Staff availability.
- Customer records.
- Booking notifications.
- Business reports.

### 4.2 Independent Professionals

Individuals operating their own beauty or grooming businesses.

**Examples:**
- Independent hairstylists.
- Beauticians.
- Makeup artists.
- Nail technicians.
- Massage professionals.

**Requirements:**
- Personal business profile.
- Service menu.
- Individual calendar.
- Online booking page.
- Customer management.
- Appointment reminders.

### 4.3 Home-Service Providers

Professionals who travel to customer locations.

**Requirements:**
- Home-service availability.
- Service area configuration.
- Customer address information.
- Travel-time buffers.
- Travel charges.
- Appointment scheduling.

### 4.4 Bridal and Event Specialists

Professionals offering services at weddings, parties and other events.

**Requirements:**
- Event booking requests.
- Event date and venue.
- Multiple services.
- Packages.
- Customer requirements.
- Provider confirmation.

### 4.5 Clinics and Specialist Centres

Medical and aesthetic service providers may be considered in a later phase.

Their onboarding will require separate evaluation of applicable licensing, privacy, professional and advertising requirements.

They are outside the initial product scope.

## 5. User Roles

Pellora will initially define four primary application roles.

| Role | Description |
|---|---|
| Customer | Books and manages appointments |
| Provider Owner | Manages a business and its operations |
| Staff | Performs services and manages assigned appointments |
| Admin | Manages and monitors the platform |

## 6. Role Responsibilities

### 6.1 Customer

Customers interact with provider booking pages and manage their own bookings.

**Permissions:**
- Register and log in.
- View provider profiles.
- View service menus.
- Check availability.
- Create bookings.
- View personal bookings.
- Cancel eligible bookings.
- Reschedule eligible bookings.
- Receive notifications.
- Submit reports.

**Restrictions:**
- Cannot modify provider information.
- Cannot manage staff schedules.
- Cannot access other customers' private information.
- Cannot access provider administration features.

### 6.2 Provider Owner

The provider owner has administrative control over their business account.

**Permissions:**
- Manage business profile.
- Upload business photos.
- Manage services.
- Configure service prices and durations.
- Add and manage staff.
- Configure working hours.
- Manage breaks and holidays.
- View business appointments.
- Confirm or reject applicable booking requests.
- Cancel and reschedule appointments according to policies.
- View customer booking history.
- Access business dashboards.
- Manage provider-level settings.

**Restrictions:**
- Cannot access another provider's private business data.
- Cannot access platform-level administration.
- Cannot modify platform-wide settings.

### 6.3 Staff

Staff members work under a provider account.

**Permissions:**
- View assigned appointments.
- View their working schedule.
- Access relevant customer and service details.
- Update appointment status where authorized.
- Manage availability where permitted.

**Restrictions:**
- Cannot access platform administration.
- Cannot modify provider ownership.
- Cannot access unauthorized business information.
- Cannot manage other staff members unless explicitly authorized.

### 6.4 Admin

Administrators manage platform operations.

**Permissions:**
- View and manage customer accounts.
- View and manage provider accounts.
- Review provider registration requests.
- Approve or reject providers.
- Suspend or deactivate accounts when justified.
- View platform bookings.
- Handle reports and complaints.
- Monitor platform activity.
- Manage platform-level settings.

**Restrictions:**
- Administrative access must be limited to authorized personnel.
- Sensitive customer information should only be accessed when operationally necessary.
- Administrative actions should be recorded in audit logs.

## 7. Role and Permission Matrix

| Feature | Customer | Provider Owner | Staff | Admin |
|---|---|---|---|---|
| Register account | Yes | Yes | Invited | Managed |
| View provider profiles | Yes | Yes | Yes | Yes |
| Manage own profile | Yes | Yes | Limited | Yes |
| Manage business profile | No | Yes | No | Yes |
| Manage services | No | Yes | No | Yes |
| Manage staff | No | Yes | No | Yes |
| View availability | Yes | Yes | Own schedule | Yes |
| Create booking | Yes | Yes, if authorized | No | Administrative |
| View appointments | Own bookings | Business bookings | Assigned bookings | Platform-wide |
| Cancel booking | Own eligible bookings | Business bookings | If authorized | Administrative |
| Reschedule booking | Own eligible bookings | Business bookings | If authorized | Administrative |
| Manage business hours | No | Yes | Limited | Yes |
| View reports | No | Business reports | Limited | Platform reports |
| Approve providers | No | No | No | Yes |
| Manage platform | No | No | No | Yes |

Permissions will be enforced by the backend API, not only by frontend visibility.

## 8. Provider Business Structure

Pellora must support both independent professionals and multi-staff businesses.

### 8.1 Independent Provider

An independent provider may manage their own business without additional employees.

Example:

```text
Provider Account
    |
    ├── Business Profile
    ├── Services
    ├── Working Hours
    ├── Availability
    └── Bookings
```

### 8.2 Multi-Staff Salon

A salon owner may manage several employees.

Example:

```text
Provider Owner
    |
    └── Salon Business
          |
          ├── Business Profile
          |
          ├── Services
          |
          ├── Staff
          |    ├── Staff Member 1
          |    ├── Staff Member 2
          |    └── Staff Member 3
          |
          ├── Working Hours
          |
          ├── Availability
          |
          └── Bookings
```

All staff members belong to a provider business and have individual schedules.

## 9. User Onboarding

### 9.1 Customer Onboarding

1. Open Pellora or a provider booking page.
2. Register or continue through the supported booking process.
3. Enter required customer information.
4. Verify contact details where required.
5. Browse services.
6. Make a booking.

### 9.2 Provider Onboarding

1. Register a provider account.
2. Enter business information.
3. Add business address or service area.
4. Upload required photos and identity information.
5. Add services and prices.
6. Add staff members if applicable.
7. Configure working hours.
8. Submit the profile for verification.
9. Wait for administrator approval.
10. Activate the booking page after approval.

### 9.3 Staff Onboarding

1. Provider owner creates a staff invitation.
2. Staff member receives an invitation.
3. Staff member registers or accepts the invitation.
4. Staff account is linked to the provider business.
5. Owner assigns permissions and working hours.
6. Staff member accesses their schedule.

## 10. Account and Access Management

Pellora will follow these principles:

- Every user must have an authenticated identity for protected operations.
- Users must only access resources they are authorized to access.
- Provider business data must remain isolated between businesses.
- Staff access must be limited to assigned responsibilities.
- Administrative access must be restricted.
- Sensitive operations should be logged.
- Account suspension must prevent unauthorized access.
- User data must be handled according to applicable privacy requirements.

## 11. Future User Roles

Additional roles may be introduced as Pellora grows.

| Role | Purpose | Planned Phase |
|---|---|---|
| Provider Manager | Manage daily business operations | Future |
| Receptionist | Handle bookings and customer communication | Future |
| Branch Manager | Manage a specific business location | Future |
| Marketplace Moderator | Review public listings and content | Marketplace |
| Support Agent | Handle customer and provider support | Future |
| Finance Manager | Manage subscriptions and financial reports | Future |

These roles are not required for the initial MVP.

## 12. MVP User Priorities

| User Type | MVP Priority | Reason |
|---|---|---|
| Provider Owner | Critical | Main paying customer |
| Customer | Critical | Uses the booking system |
| Staff | High | Required for multi-staff businesses |
| Admin | High | Required for provider approval and platform operations |

## 13. Related Documentation

- [Project Introduction](01-introduction.md)
- [Problem and Solution](03-problem-and-solution.md)
- [Service Categories and Locations](05-service-categories-and-locations.md)
- [Features and Scope](06-features-and-scope.md)
- [User Flows](07-user-flows.md)
- [Trust and Safety](10-trust-and-safety.md)

---

**Project:** Pellora  
**Document:** Target Users and Roles  
**Status:** In Progress  
**Version:** 1.0