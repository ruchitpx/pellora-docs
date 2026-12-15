# Pellora – Service Categories and Locations

## 1. Overview

This document defines the service categories supported by Pellora, the types of providers who can register on the platform and the locations where services can be delivered.

Pellora focuses on beauty, grooming and wellness services.

The platform is designed to support both fixed-location businesses, such as salons and studios, and independent professionals who provide services at customer homes or event venues.

## 2. Service Categories

Pellora will organize services into categories to make service management and customer booking easier.

### 2.1 Hair Services

Services related to hair care, styling and treatment.

Examples:
- Haircut.
- Hair styling.
- Hair colouring.
- Hair highlights.
- Hair straightening.
- Hair smoothing.
- Hair spa.
- Hair treatment.
- Hair washing.
- Bridal hairstyling.

### 2.2 Nail Services

Services related to hand, foot and nail care.

Examples:
- Manicure.
- Pedicure.
- Nail art.
- Gel nails.
- Acrylic nails.
- Nail extensions.
- Nail polish.
- Nail removal.
- Nail treatments.

### 2.3 Face and Skin Services

Beauty and skincare services.

Examples:
- Facial.
- Cleanup.
- Threading.
- Face waxing.
- Skin polishing.
- Face masks.
- Basic skincare treatments.
- Beauty treatments.

Medical and clinical skin treatments are outside the initial scope.

### 2.4 Body Services

Personal care and wellness services related to the body.

Examples:
- Body massage.
- Body polishing.
- Body waxing.
- Full-body treatments.
- Relaxation treatments.
- Body scrubs.

### 2.5 Bridal and Occasion Services

Services for weddings, celebrations and special occasions.

Examples:
- Bridal makeup.
- Party makeup.
- Engagement makeup.
- Reception makeup.
- Mehndi.
- Saree draping.
- Bridal hairstyling.
- Groom makeup.
- Wedding packages.

These services may require advance booking and special provider confirmation.

### 2.6 Grooming Services

Personal grooming services.

Examples:
- Beard trimming.
- Beard styling.
- Shaving.
- Haircut.
- Men's facial.
- Men's grooming packages.
- Hair removal.

### 2.7 Specialist Treatments

Advanced beauty, aesthetic and wellness services.

Examples:
- Advanced skincare.
- Dermatology services.
- Aesthetic treatments.
- Specialist wellness treatments.

**Scope:** These services will be evaluated for future releases after applicable licensing, professional requirements and advertising regulations have been reviewed.

## 3. Service Category Structure

Pellora will use a hierarchical category structure.

Example:

```text
Pellora
   |
   └── Beauty and Wellness
         |
         ├── Hair
         |    ├── Haircut
         |    ├── Hair Styling
         |    └── Hair Treatment
         |
         ├── Nails
         |    ├── Manicure
         |    ├── Pedicure
         |    └── Nail Art
         |
         ├── Face and Skin
         |    ├── Facial
         |    ├── Cleanup
         |    └── Threading
         |
         ├── Body
         |    ├── Massage
         |    ├── Waxing
         |    └── Body Polish
         |
         ├── Bridal and Occasion
         |    ├── Bridal Makeup
         |    ├── Party Makeup
         |    └── Mehndi
         |
         └── Grooming
              ├── Beard Styling
              ├── Shaving
              └── Men's Grooming
```

The platform should allow administrators to manage categories and subcategories.

## 4. Provider Types

Pellora will support different business structures.

### 4.1 Salons

Businesses operating from a dedicated commercial location.

Characteristics:
- Fixed business address.
- Multiple services.
- Multiple staff members.
- Business working hours.
- Customer appointments.
- Multiple staff calendars.

### 4.2 Beauty and Wellness Studios

Specialized businesses offering selected services.

Examples:
- Nail studios.
- Makeup studios.
- Skincare studios.
- Massage studios.

Characteristics:
- Fixed service location.
- Specialized service menu.
- One or multiple professionals.
- Appointment-based operations.

### 4.3 Independent Professionals

Individuals operating their own service businesses.

Examples:
- Independent hairstylists.
- Makeup artists.
- Beauticians.
- Nail technicians.

Characteristics:
- Individual provider profile.
- Personal availability.
- Own service menu.
- Individual booking calendar.

### 4.4 Home-Service Providers

Professionals who travel to customer locations.

Characteristics:
- Defined service areas.
- Travel-time requirements.
- Customer address information.
- Optional travel fees.
- Appointment scheduling based on travel availability.

### 4.5 Bridal and Event Specialists

Professionals who provide services at event venues.

Characteristics:
- Event-based booking requests.
- Advance scheduling.
- Venue information.
- Multiple services.
- Packages.
- Provider confirmation.

### 4.6 Clinics and Specialist Centres

Medical or specialist businesses offering regulated treatments.

Characteristics:
- Professional qualifications.
- Applicable licences.
- Additional privacy requirements.
- Specialized service information.

These providers will be considered in a later phase.

## 5. Service Location Types

Pellora will support three primary service location types.

### 5.1 Provider Location

The customer visits the provider's business location.

Examples:
- Salon.
- Beauty studio.
- Nail studio.
- Home-based salon.

**Booking Requirements:**
- Provider address.
- Selected service.
- Selected staff member.
- Available date and time.
- Booking confirmation.

**Example:**

A customer books a haircut at a salon for 4:30 PM.

### 5.2 Customer Home

The provider travels to the customer's home.

Examples:
- Home makeup.
- Hair styling.
- Home grooming.
- Home beauty treatments.

**Booking Requirements:**
- Customer address.
- Service area validation.
- Provider availability.
- Travel-time buffer.
- Optional travel charges.
- Provider confirmation where required.

**Example:**

A customer books a facial at home for 11:00 AM.

### 5.3 Event Venue

The provider travels to a wedding, party or another event location.

Examples:
- Bridal makeup.
- Wedding hairstyling.
- Party makeup.
- Group grooming.
- Event beauty packages.

**Booking Requirements:**
- Event date.
- Event location.
- Venue address.
- Selected services.
- Number of people where applicable.
- Event details.
- Provider availability.
- Provider confirmation.

**Example:**

A customer requests bridal makeup and hairstyling at a wedding venue.

## 6. Service Location Comparison

| Feature | Provider Location | Customer Home | Event Venue |
|---|---|---|---|
| Provider address | Required | Optional | Optional |
| Customer address | Not required | Required | Required |
| Service area validation | Not required | Required | Required |
| Travel buffer | Not required | Required | Required |
| Travel fee | Optional | Optional | Optional |
| Advance request | Optional | Optional | Recommended |
| Provider confirmation | Configurable | Configurable | Required |
| Event details | No | Optional | Required |

## 7. Service Configuration

Each provider service should contain structured information.

| Field | Description |
|---|---|
| Service Name | Name of the service |
| Category | Main service category |
| Subcategory | Specific service type |
| Description | Service information |
| Duration | Estimated service duration |
| Price | Service price |
| Assigned Staff | Staff members who can perform it |
| Location Types | Supported service locations |
| Buffer Time | Additional time required |
| Active Status | Whether the service is available |
| Booking Type | Instant booking or provider approval |

### Example Service

| Attribute | Value |
|---|---|
| Service Name | Haircut |
| Category | Hair |
| Duration | 30 minutes |
| Price | ₹300 |
| Location | Provider Location |
| Buffer | 10 minutes |
| Staff | Available salon staff |
| Booking Type | Instant Confirmation |

Prices and durations are examples and will be configured by individual providers.

## 8. Service Availability Rules

A service can only be booked when the following conditions are satisfied:

1. The provider is active and approved.
2. The service is active.
3. The selected staff member can perform the service.
4. The selected staff member is available.
5. The provider's working hours permit the appointment.
6. The requested time does not conflict with existing bookings.
7. The service duration fits within available working time.
8. Required breaks and buffers are respected.
9. The requested location type is supported.
10. Location restrictions are satisfied.

For home and event bookings, additional travel and service-area checks apply.

## 9. Multiple Services in One Booking

Pellora may support customers selecting multiple services in one booking.

Example:

```text
Customer Booking
    |
    ├── Haircut
    |     Duration: 30 minutes
    |
    ├── Hair Wash
    |     Duration: 15 minutes
    |
    └── Hair Styling
          Duration: 30 minutes
```

The system must calculate the total appointment duration and determine whether the selected staff member or staff members can perform the requested services.

Multiple-service booking rules will be finalized during the booking-system design.

## 10. Service Location Restrictions

Providers must configure which location types they support.

Example:

| Provider | Provider Location | Customer Home | Event Venue |
|---|---|---|---|
| Traditional Salon | Yes | No | No |
| Independent Beautician | Yes | Yes | Yes |
| Home-Service Professional | No | Yes | Optional |
| Bridal Makeup Artist | Yes | Yes | Yes |
| Nail Studio | Yes | Optional | Optional |

A customer must only see location options supported by the selected provider and service.

## 11. Initial MVP Scope

The initial release will prioritize:

- Hair services.
- Nail services.
- Face and skin services.
- Body services.
- Bridal and occasion services.
- Grooming services.
- Provider-location bookings.

Home and event booking support should be introduced through a controlled scope, with full travel and event management capabilities planned for later releases.

Medical and specialist treatments are excluded from the MVP.

## 12. Future Enhancements

Potential improvements include:

- Advanced service categorization.
- Custom service packages.
- Group bookings.
- Bridal packages.
- Home-service travel management.
- Multiple business locations.
- Service-specific staff assignments.
- Location-based provider discovery.
- Advanced pricing configurations.

## 13. Related Documentation

- [Project Introduction](01-introduction.md)
- [Target Users and Roles](04-target-users-and-roles.md)
- [Features and Scope](06-features-and-scope.md)
- [User Flows](07-user-flows.md)
- [Business Model](09-business-model.md)
- [Product Roadmap](12-product-roadmap.md)

---

**Project:** Pellora  
**Document:** Service Categories and Locations  
**Status:** In Progress  
**Version:** 1.0