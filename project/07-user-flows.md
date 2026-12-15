# Pellora – User Flows

## 1. Overview

This document describes how different users interact with Pellora.

It defines the primary workflows for:

- Customers.
- Provider Owners.
- Staff Members.
- Platform Administrators.

The purpose is to establish consistent user journeys before implementing the application.

## 2. User Roles

| Role | Primary Responsibility |
|---|---|
| Customer | Discover providers and book services |
| Provider Owner | Manage business, services, staff and appointments |
| Staff Member | Manage assigned appointments and availability |
| Administrator | Manage and monitor the platform |

## 3. Customer User Flows

### 3.1 Customer Registration

**Goal:** Create a customer account.

Flow:

1. Customer opens Pellora.
2. Customer selects Register.
3. Customer enters personal details.
4. Customer enters mobile number or email.
5. System validates the submitted information.
6. System verifies the contact information when required.
7. Customer account is created.
8. Customer is redirected to the customer dashboard.

**Alternative flows:**
- Invalid information: Display validation errors.
- Existing account: Ask the customer to log in.
- Verification failure: Allow verification to be retried.

### 3.2 Customer Login

**Goal:** Access an existing account.

Flow:

1. Customer opens the login page.
2. Customer enters login credentials.
3. System validates credentials.
4. System verifies account status.
5. Customer is authenticated.
6. Customer is redirected to the appropriate dashboard.

**Alternative flows:**
- Incorrect credentials.
- Inactive account.
- Locked or restricted account.
- Password recovery.

### 3.3 Provider Booking Page

**Goal:** View a provider's services and booking options.

Flow:

1. Customer opens a provider's booking page.
2. System displays business information.
3. Customer views available services.
4. Customer selects a service.
5. System displays service details.
6. Customer proceeds to booking.

The booking page should display:

- Business name.
- Business description.
- Business address.
- Service categories.
- Services and prices.
- Service duration.
- Available booking options.
- Contact information.

### 3.4 Book an Appointment

**Goal:** Book a service with a provider.

Flow:

1. Customer opens the provider booking page.
2. Customer selects a service.
3. Customer selects a staff member or chooses any available staff member.
4. Customer selects a supported service location.
5. Customer selects a date.
6. System retrieves available time slots.
7. Customer selects a time slot.
8. Customer enters booking information.
9. Customer reviews booking details.
10. Customer submits the booking.
11. System validates availability again.
12. System creates the booking.
13. System displays the booking confirmation or pending status.
14. Customer receives a notification.

**Important validation:**

- Service must be active.
- Provider must be active.
- Staff member must be eligible for the service.
- Selected time must be available.
- Booking must fit within working hours.
- Breaks and time off must be respected.
- No conflicting appointment must exist.

### 3.5 View Customer Appointments

**Goal:** View upcoming and previous appointments.

Flow:

1. Customer logs in.
2. Customer opens My Bookings.
3. System retrieves customer bookings.
4. Customer views upcoming appointments.
5. Customer can open an appointment.
6. System displays booking details.

Booking details include:

- Provider information.
- Service name.
- Staff member.
- Appointment date.
- Appointment time.
- Location.
- Booking status.

### 3.6 Cancel an Appointment

**Goal:** Cancel an eligible booking.

Flow:

1. Customer opens My Bookings.
2. Customer selects an appointment.
3. Customer selects Cancel Booking.
4. System displays cancellation information.
5. Customer confirms cancellation.
6. System validates cancellation eligibility.
7. System updates booking status.
8. System releases the reserved time slot.
9. Provider and customer receive notifications.

**Alternative flows:**
- Cancellation is not permitted.
- Appointment has already been completed.
- Appointment is already cancelled.
- Cancellation policy does not allow the requested action.

### 3.7 Reschedule an Appointment

**Goal:** Change an existing appointment.

Flow:

1. Customer opens My Bookings.
2. Customer selects an appointment.
3. Customer selects Reschedule.
4. System retrieves available dates and time slots.
5. Customer selects a new time.
6. System validates the new availability.
7. Customer confirms the change.
8. System updates the booking.
9. System notifies the provider and customer.

The system must prevent conflicts between the old and new appointment reservations.

## 4. Provider Owner User Flows

### 4.1 Provider Registration

**Goal:** Register a business on Pellora.

Flow:

1. Provider opens the provider registration page.
2. Provider enters owner information.
3. Provider enters business information.
4. Provider selects business category.
5. Provider enters business address.
6. Provider selects supported service locations.
7. Provider uploads required documents.
8. Provider reviews the submitted information.
9. Provider submits the application.
10. System creates a provider application.
11. Administrator reviews the application.
12. Provider receives the approval or rejection notification.

### 4.2 Provider Login

Flow:

1. Provider opens the login page.
2. Provider enters credentials.
3. System validates credentials.
4. System verifies provider account status.
5. Provider accesses the dashboard.

Only authorized and active providers should be allowed to manage their businesses.

### 4.3 Configure Business Profile

**Goal:** Set up a business profile.

Flow:

1. Provider logs in.
2. Provider opens Business Profile.
3. Provider enters business name.
4. Provider adds description.
5. Provider adds contact information.
6. Provider configures business address.
7. Provider uploads photographs.
8. Provider configures supported locations.
9. Provider saves changes.
10. System updates the business profile.

### 4.4 Add a Service

**Goal:** Create a service available for booking.

Flow:

1. Provider opens Service Management.
2. Provider selects Add Service.
3. Provider enters service name.
4. Provider selects a category.
5. Provider enters description.
6. Provider configures price.
7. Provider configures duration.
8. Provider assigns eligible staff members.
9. Provider configures supported locations.
10. Provider saves the service.
11. System validates the information.
12. Service becomes available according to its status and provider configuration.

### 4.5 Manage Staff

**Goal:** Add and manage staff members.

Flow:

1. Provider opens Staff Management.
2. Provider selects Add Staff.
3. Provider enters staff details.
4. Provider assigns services.
5. Provider configures working hours.
6. Provider saves staff information.
7. System creates the staff record.
8. Staff member becomes available for eligible assignments.

### 4.6 Configure Staff Availability

**Goal:** Manage staff schedules.

Flow:

1. Provider opens Staff Management.
2. Provider selects a staff member.
3. Provider opens Availability.
4. Provider selects working days.
5. Provider configures start and end times.
6. Provider adds breaks.
7. Provider adds holidays or time off.
8. Provider saves the schedule.
9. System updates availability.

### 4.7 Manage Appointments

**Goal:** Manage customer appointments.

Flow:

1. Provider logs in.
2. Provider opens Appointments.
3. System displays appointment information.
4. Provider selects an appointment.
5. Provider views customer and service details.
6. Provider confirms, rejects, cancels or reschedules when permitted.
7. System updates booking status.
8. System notifies relevant users.

### 4.8 View Dashboard

**Goal:** Monitor business activity.

Flow:

1. Provider logs in.
2. Provider opens Dashboard.
3. System retrieves business information.
4. Dashboard displays:
   - Today's appointments.
   - Upcoming appointments.
   - Pending requests.
   - Confirmed appointments.
   - Cancelled appointments.
   - Staff availability.
5. Provider selects an item to view more details.

## 5. Staff Member User Flows

### 5.1 Staff Login

Flow:

1. Staff member opens the login page.
2. Staff member enters credentials.
3. System validates credentials.
4. System verifies staff account status.
5. Staff member accesses the staff dashboard.

### 5.2 View Assigned Appointments

Flow:

1. Staff member logs in.
2. Staff member opens My Appointments.
3. System retrieves assigned appointments.
4. Staff member views daily and upcoming appointments.
5. Staff member selects an appointment.
6. System displays appointment details.

### 5.3 Update Appointment Status

Flow:

1. Staff member opens an assigned appointment.
2. Staff member views booking information.
3. Staff member selects an allowed status update.
4. System validates permissions.
5. System updates the appointment.
6. System records the change.

Staff permissions must be configured by the provider owner.

## 6. Administrator User Flows

### 6.1 Administrator Login

Flow:

1. Administrator opens the administration login page.
2. Administrator enters credentials.
3. System validates credentials.
4. System verifies administrator permissions.
5. Administrator accesses the admin dashboard.

### 6.2 Review Provider Application

Flow:

1. Administrator opens Provider Management.
2. Administrator selects Pending Applications.
3. System displays submitted applications.
4. Administrator opens an application.
5. Administrator reviews business information.
6. Administrator reviews submitted documents.
7. Administrator selects Approve, Reject or Request Information.
8. System updates application status.
9. Provider receives a notification.

### 6.3 Manage Users

Flow:

1. Administrator opens User Management.
2. Administrator searches for a user.
3. Administrator opens the user profile.
4. Administrator reviews account information.
5. Administrator performs an authorized action.
6. System records the action in the audit log.

### 6.4 Monitor Platform Bookings

Flow:

1. Administrator opens Booking Management.
2. System retrieves booking records.
3. Administrator applies filters.
4. Administrator opens a booking.
5. Administrator reviews booking details.
6. Administrator takes an authorized action if necessary.

## 7. Booking Lifecycle

The booking lifecycle describes the overall progression of an appointment.

```text
Customer Selects Service
          |
          v
Selects Staff and Date
          |
          v
System Checks Availability
          |
          v
Customer Selects Time Slot
          |
          v
Customer Submits Booking
          |
          v
System Validates Availability
          |
          v
Booking Created
          |
          v
Pending / Confirmed
          |
          v
Provider Processes Booking
          |
          v
Confirmed Appointment
          |
          v
Appointment Completed
```

Alternative outcomes:

```text
Pending
   |
   +----> Rejected
   |
   +----> Cancelled

Confirmed
   |
   +----> Cancelled
   |
   +----> Rescheduled
   |
   +----> Completed
   |
   +----> No-show
```

All booking status transitions must follow defined business rules.

## 8. Provider Onboarding Flow

```text
Provider Registration
        |
        v
Submit Business Information
        |
        v
Submit Verification Documents
        |
        v
Application Submitted
        |
        v
Administrator Review
        |
        +----> Rejected
        |
        +----> More Information Required
        |
        +----> Approved
                  |
                  v
          Configure Business
                  |
                  v
            Add Services
                  |
                  v
             Add Staff
                  |
                  v
        Configure Availability
                  |
                  v
        Activate Booking Page
                  |
                  v
          Accept Bookings
```

## 9. Notification Flow

Notifications should be triggered by relevant business events.

```text
Booking Event
      |
      v
System Processes Event
      |
      v
Notification Created
      |
      v
Notification Channel Selected
      |
      v
Notification Sent
      |
      v
Delivery Result Recorded
      |
      +----> Delivered
      |
      +----> Failed
                |
                v
          Retry if Eligible
```

Notifications must not be sent before the corresponding booking operation is successfully committed.

## 10. Home-Service Booking Flow

Home-service booking will be introduced as a controlled feature and expanded after the initial pilot.

Planned flow:

1. Customer selects a home-service option.
2. Customer enters the service address.
3. System checks whether the address is within the provider's service area.
4. Customer selects a service.
5. Customer selects a date and available time.
6. Provider availability and travel requirements are checked.
7. Customer submits the request.
8. Provider reviews the request.
9. Provider confirms or rejects it.
10. Customer receives the booking status.

Advanced travel-time calculations and service-area management are planned for a later phase.

## 11. Bridal and Event Booking Flow

Bridal and event booking will be introduced after validating the core appointment workflow.

Planned flow:

1. Customer opens an event booking option.
2. Customer enters event details.
3. Customer selects the event date.
4. Customer enters venue information.
5. Customer provides the number of people.
6. Customer selects requested services.
7. Customer submits the request.
8. Provider reviews the request.
9. Provider provides a quotation or package.
10. Customer accepts the proposal.
11. Provider confirms the booking.

## 12. Error and Exception Flows

The system must handle common errors consistently.

| Scenario | Expected System Behaviour |
|---|---|
| Invalid login | Display authentication error |
| Inactive account | Prevent access |
| Invalid service | Display validation error |
| Unavailable time slot | Ask customer to select another slot |
| Double-booking attempt | Reject conflicting booking |
| Provider suspended | Prevent new bookings |
| Staff unavailable | Exclude staff from available slots |
| Booking already cancelled | Prevent duplicate cancellation |
| Invalid reschedule | Preserve existing valid booking |
| Notification failure | Record failure and retry if eligible |
| Unauthorized action | Deny access and record security event |

## 13. General User Experience Rules

- Each user should see only the features permitted by their role.
- Forms should provide clear validation messages.
- Important actions should require confirmation.
- Booking information should be easy to understand.
- Users should receive feedback after successful operations.
- Errors should explain how users can recover.
- The interface should support English, Hindi and Gujarati.
- The interface should work on desktop, tablet and mobile browsers.

## 14. Security and Permission Rules

- Customers can access their own bookings.
- Providers can access bookings belonging to their business.
- Staff can access only permitted business and appointment information.
- Administrators can access platform management features according to their permissions.
- Sensitive information must not be exposed to unauthorized users.
- Important changes must be recorded.
- Authentication and authorization must be enforced on the server.

## 15. Related Documentation

- [Project Introduction](01-introduction.md)
- [Target Users and Roles](04-target-users-and-roles.md)
- [Features and Scope](06-features-and-scope.md)
- [Trust and Safety](10-trust-and-safety.md)
- [System Design](../system-design/README.md)

---

**Project:** Pellora  
**Document:** User Flows  
**Status:** In Progress  
**Version:** 1.0