# Booking Locations

## 1. Purpose

This document defines how Pellora handles the physical location where a beauty, grooming, or wellness service is delivered.

Customers may choose between:

1. Visiting the provider's studio or business location.
2. Receiving the service at their home.
3. Receiving the service at an event venue.

The booking location influences:

- Customer experience.
- Provider eligibility.
- Staff availability.
- Travel requirements.
- Service pricing.
- Address collection.
- Scheduling.
- Booking confirmation.
- Notifications and instructions.

The backend is responsible for validating location eligibility and enforcing location-related business rules.

## 2. Supported Booking Location Types

Pellora uses the following location types:

| Location type | Value | Description |
|---|---|---|
| Provider location | `at_provider` | Customer visits the provider's registered business location |
| Customer home | `at_customer_home` | Provider or assigned staff visits the customer's home |
| Event venue | `at_event_venue` | Service takes place at an event-specific venue |

These values should remain consistent across the backend, Angular frontend, Flutter application, database, and API.

## 3. Provider Location

The `at_provider` location type indicates that the customer will visit the provider's business premises.

Examples include:

- Beauty salons.
- Hair salons.
- Barbershops.
- Spas.
- Wellness studios.
- Other registered service locations.

### 3.1 Location Information

A provider location may contain:

| Field | Description |
|---|---|
| Location ID | Unique identifier |
| Provider ID | Associated provider |
| Name | Location or branch name |
| Address | Full business address |
| Landmark | Optional nearby landmark |
| City | City |
| State | State or region |
| Postal code | Postal code |
| Country | Country |
| Latitude | Optional geographic coordinate |
| Longitude | Optional geographic coordinate |
| Status | Active or inactive |

A provider may eventually support multiple business locations.

Each location should have its own availability and service eligibility rules where necessary.

### 3.2 Booking Requirements

Before accepting a provider-location booking, the backend should validate:

- Provider location exists.
- Location is active.
- Selected service is available there.
- Assigned staff can work at that location.
- Requested appointment time is valid.
- Required operational conditions are satisfied.

### 3.3 Customer Experience

The customer should be able to view:

- Business name.
- Address.
- Location instructions.
- Available appointment slots.
- Relevant contact information.
- Directions or map information when supported.

The customer should receive the location details with the booking confirmation.

## 4. Customer Home

The `at_customer_home` location type indicates that the provider or assigned staff member travels to the customer's home.

This option is useful for customers who prefer services at their residence.

### 4.1 Address Information

A customer-home booking may require:

| Field | Description |
|---|---|
| Address ID | Saved address identifier, if applicable |
| Address line 1 | Primary address |
| Address line 2 | Optional additional address |
| Landmark | Optional landmark |
| City | City |
| State | State or region |
| Postal code | Postal code |
| Country | Country |
| Latitude | Optional coordinate |
| Longitude | Optional coordinate |
| Instructions | Optional visit instructions |

The customer should be able to select a saved address or provide a new address.

### 4.2 Provider Eligibility

Not every provider or service necessarily supports home appointments.

The backend should validate:

- Provider offers home services.
- Selected service supports customer-home delivery.
- Customer address is within the supported service area.
- Assigned staff can perform home visits.
- Travel requirements can be accommodated.
- Requested appointment time is feasible.

### 4.3 Service Area

Providers may define service coverage using:

- Supported postal codes.
- Supported cities.
- Defined geographic regions.
- Radius-based coverage.
- Manually managed service areas.

The exact service-area model is not finalized.

The backend must validate the address against the provider's configured coverage rules.

### 4.4 Travel Considerations

Home appointments may require additional scheduling considerations:

- Travel time before the appointment.
- Travel time after the appointment.
- Distance between consecutive appointments.
- Staff transportation availability.
- Geographic clustering of appointments.

A staff member should not be assigned appointments that are impossible to reach within the available time.

Travel-time calculations may be introduced when maps or routing integrations are implemented.

## 5. Event Venue

The `at_event_venue` location type indicates that the service will be delivered at a venue associated with a specific event.

Examples include:

- Weddings.
- Engagement ceremonies.
- Parties.
- Corporate events.
- Photoshoots.
- Other private or public events.

### 5.1 Venue Information

An event-venue booking may include:

| Field | Description |
|---|---|
| Venue name | Name of the venue |
| Address | Venue address |
| Landmark | Optional landmark |
| City | City |
| State | State or region |
| Postal code | Postal code |
| Country | Country |
| Latitude | Optional coordinate |
| Longitude | Optional coordinate |
| Event date | Date of the event |
| Event instructions | Additional information |

Some bookings may require event-specific timing and preparation details.

### 5.2 Provider Eligibility

The backend should validate:

- Provider supports event services.
- Selected service supports event-venue delivery.
- Venue is within the provider's service coverage.
- Required staff are available.
- Event timing is feasible.
- Any required preparation or travel time is considered.

### 5.3 Event-Specific Requirements

Depending on the service, additional details may be necessary:

- Event type.
- Number of people receiving services.
- Required arrival time.
- Service completion deadline.
- Venue access instructions.
- Preparation requirements.

These fields should be introduced according to actual service requirements rather than imposed on every booking.

## 6. Location and Service Compatibility

Not every service supports every location type.

A service may support one or more locations.

Example:

| Service | Provider location | Customer home | Event venue |
|---|---:|---:|---:|
| Haircut | Yes | Optional | Optional |
| Hair styling | Yes | Yes | Yes |
| Facial | Yes | Optional | Optional |
| Bridal makeup | Yes | Yes | Yes |
| Massage | Yes | Subject to policy | Subject to policy |
| Grooming service | Yes | Optional | Optional |

The table is illustrative.

Actual location eligibility should be configured by the provider and constrained by platform rules.

The backend must reject bookings for unsupported location combinations.

## 7. Location Selection Workflow

A typical customer booking workflow is:

```mermaid id="k4e1ax"
flowchart TD
    A[Select Service] --> B[Select Provider]
    B --> C[Choose Location Type]
    C --> D{Location Type}
    D -->|Provider| E[Select Business Location]
    D -->|Customer Home| F[Enter or Select Home Address]
    D -->|Event Venue| G[Enter Venue Details]
    E --> H[Validate Location Eligibility]
    F --> H
    G --> H
    H --> I[Check Availability]
    I --> J[Select Date and Time]
    J --> K[Review Booking]
    K --> L[Submit Booking Request]
```

The workflow may vary depending on the selected service.

For example, a service that only supports provider-location appointments may skip location-type selection.

## 8. Location Validation Rules

Location validation must happen on the backend.

The frontend may provide immediate feedback, but it cannot be the final authority.

Validation should include:

### 8.1 Location Type

- Location type must be supported.
- Selected service must support the location type.
- Provider must offer the selected location type.

### 8.2 Address

- Required address fields must be present.
- Postal code and country should be validated appropriately.
- Coordinates, if supplied, must be valid.
- Address information must not be accepted as trusted merely because it came from a client.

### 8.3 Provider Coverage

- Provider coverage must include the requested location where applicable.
- Service-area restrictions must be enforced.
- Inactive provider locations must not be bookable.

### 8.4 Staff Eligibility

- Assigned staff must support the requested service.
- Staff must be eligible for the selected location type.
- Travel requirements must be considered where applicable.

### 8.5 Availability

- Appointment time must be valid.
- Staff schedule must permit the appointment.
- Required travel buffers must be considered when implemented.
- Conflicting active bookings must be rejected.

## 9. Location and Availability

Location type can affect appointment scheduling.

### Provider Location

Availability is primarily based on:

- Provider business hours.
- Location operating hours.
- Staff schedules.
- Service duration.
- Existing bookings.

### Customer Home

Availability may additionally depend on:

- Provider service area.
- Staff travel time.
- Travel buffers.
- Geographic distance.

### Event Venue

Availability may additionally depend on:

- Event schedule.
- Venue access time.
- Required arrival time.
- Service completion deadline.
- Staff travel requirements.

The availability engine must account for the applicable constraints before presenting bookable slots.

A displayed slot is not a reservation. The backend must revalidate availability when creating the booking.

## 10. Location and Pricing

Location type may influence service pricing.

Potential pricing components include:

| Component | Description |
|---|---|
| Base service price | Standard service price |
| Home visit fee | Additional charge for home appointments |
| Travel fee | Distance- or area-based travel charge |
| Event fee | Additional charge for event services |
| Special arrangement fee | Approved additional service cost |

Not every provider needs all pricing components.

The pricing model should be transparent before booking submission.

### 10.1 Price Calculation

The backend must calculate the final booking amount.

It must not trust a total amount submitted by Angular or Flutter.

The booking should preserve a snapshot of the agreed price and applicable fees.

Changes to provider pricing should not silently modify historical bookings.

## 11. Location Data and Privacy

Customer addresses and event venue information may contain sensitive personal information.

Pellora should apply appropriate privacy and access controls.

### 11.1 Access Restrictions

- Customers can access their own saved addresses.
- Providers can access location details necessary for their bookings.
- Assigned staff can access only the information needed to perform the appointment.
- Administrators should have controlled access based on operational responsibilities.

### 11.2 Data Minimization

- Collect only necessary location information.
- Avoid exposing full addresses in public provider listings.
- Avoid including full addresses in push notification payloads.
- Do not log complete customer addresses unnecessarily.
- Limit retention according to applicable business and legal requirements.

### 11.3 Location Permissions

Device location access should be optional unless a clearly justified feature requires it.

Customers should be able to enter an address manually.

The application should explain why location permission is requested.

## 12. Maps and Geographic Integrations

Maps and location-provider integrations may support:

- Address autocomplete.
- Address validation.
- Coordinate lookup.
- Map display.
- Distance estimation.
- Route estimation.
- Service-area validation.

The maps provider has not been finalized.

The integration should be abstracted so the provider can be changed without rewriting booking business logic.

Location data should remain usable when an external maps service is unavailable.

See [Maps and Location Integration](../integrations/maps-and-location-integration.md).

## 13. Location Changes After Booking

Changing a booking location may affect:

- Service eligibility.
- Provider eligibility.
- Staff assignment.
- Availability.
- Travel requirements.
- Price.
- Customer instructions.

A location change must therefore be validated as a booking modification.

The backend should not allow clients to modify location fields without checking the resulting booking conditions.

If a location change requires a different appointment arrangement, the system may require rescheduling or cancellation and replacement.

The final modification policy is not yet defined.

## 14. Location Snapshot in Bookings

A booking should preserve the location information agreed upon at the time of booking.

This is important because:

- Providers may change business addresses.
- Customers may edit saved addresses.
- Event venue information may change.
- Service coverage may be updated.

The booking should not automatically inherit changes to unrelated address records.

The implementation should preserve the necessary historical location snapshot while controlling access to personal information.

## 15. Administrative Management

Administrators may need to manage location-related information.

Potential operations include:

- Reviewing provider locations.
- Activating or deactivating locations.
- Reviewing service-area configurations.
- Investigating location-related booking issues.
- Correcting invalid location records.
- Reviewing geographic coverage.

Administrative changes should be permission-controlled and audited.

Deactivating a provider location should not silently cancel existing bookings.

Affected future bookings should be handled through an explicit operational workflow.

## 16. Error Scenarios

| Scenario | Expected behavior |
|---|---|
| Unsupported location type | Reject booking |
| Service does not support selected location | Reject booking |
| Provider location is inactive | Prevent new booking |
| Customer address is incomplete | Request correction |
| Customer address outside service area | Explain that the provider cannot serve the address |
| Staff cannot perform home visits | Reject assignment |
| Event venue details are incomplete | Request required details |
| Travel time makes schedule infeasible | Do not offer the conflicting slot |
| Maps service is unavailable | Allow manual address entry where possible |
| Location changes after booking | Revalidate the booking |
| Unauthorized user accesses address | Deny access |

## 17. Testing Scenarios

Location-related tests should cover:

- All three supported location types.
- Service and location compatibility.
- Provider location activation and deactivation.
- Customer address validation.
- Event venue validation.
- Provider service-area validation.
- Staff location eligibility.
- Location-specific availability.
- Travel-buffer calculations when supported.
- Location-related pricing.
- Location snapshot preservation.
- Location changes after booking.
- Address access permissions.
- Privacy of notification payloads.
- Maps integration failures.
- Manual address entry without device location permission.

## 18. Related Documentation

- [Domain Overview](domain-overview.md)
- [Provider Domain](provider-domain.md)
- [Service Catalog](service-catalog.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Business Rules](business-rules.md)
- [Maps and Location Integration](../integrations/maps-and-location-integration.md)
- [Booking Endpoints](../api/booking-endpoints.md)
- [Availability Endpoints](../api/availability-endpoints.md)
- [Booking Data Model](../database/booking-data-model.md)
- [File Storage and Media](../backend/file-storage-and-media.md)

---

**Document status:** Initial booking location definition.

**Important:** The three location types are established domain concepts. Exact address schema, provider coverage model, travel-time calculations, location-specific fees, and post-booking location modification policies remain subject to implementation and product decisions.