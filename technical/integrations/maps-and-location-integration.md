# Maps and Location Integration

## 1. Purpose

This document defines how Pellora may use maps, geolocation, address search, and location-related services.

Location capabilities support booking experiences where customers choose where a beauty, grooming, or wellness service will take place.

Pellora supports three booking location types:

- `at_provider` — the customer visits the provider's studio or business location.
- `at_customer_home` — the provider visits the customer's home.
- `at_event_venue` — the provider visits an event venue or another specified location.

The maps provider has not yet been finalized. This document describes a provider-independent integration approach.

## 2. Goals

The integration should support:

- Displaying provider business locations.
- Allowing customers to enter or select an address.
- Searching for addresses and places.
- Converting addresses into geographic coordinates.
- Displaying selected locations on a map.
- Supporting location selection during booking.
- Helping providers understand service destinations.
- Supporting distance calculations where required.
- Preserving customer privacy.
- Maintaining consistent location data across web and mobile clients.

Maps and geolocation services should improve the booking experience without becoming a dependency for core booking operations.

## 3. Integration architecture

All authoritative location-related business operations should pass through the Django backend.

```mermaid
flowchart TD
    A["Angular Web Application"] --> B["Django REST API"]
    C["Flutter Mobile Application"] --> B
    A --> D["Maps SDK or Places API"]
    C --> D
    B --> E["Location Integration Layer"]
    E --> F["Geocoding Provider"]
    E --> G["Distance Provider"]
    E --> H["Maps Provider"]
    B --> I["PostgreSQL"]
```

The exact provider architecture may vary depending on the selected service and licensing requirements.

### 3.1 Component responsibilities

| Component | Responsibility |
|---|---|
| Angular | Address entry, map display, location selection |
| Flutter | Mobile location selection and map display |
| Django REST API | Validation, permissions, business rules, persistence |
| Location integration layer | Provider-independent location operations |
| Geocoding provider | Address and coordinate conversion |
| Maps provider | Map tiles, place search, navigation-related capabilities |
| PostgreSQL | Persisting approved location information |

The backend remains responsible for booking validation, service-area rules, and access control.

## 4. Provider selection

The maps provider is not finalized.

Potential providers and technologies may include:

- Google Maps Platform.
- Mapbox.
- OpenStreetMap-based services.
- Other regional or commercial mapping providers.

Provider selection should consider:

- Geographic coverage.
- Address accuracy in target markets.
- Place search quality.
- Geocoding accuracy.
- Maps SDK availability for Angular and Flutter.
- API pricing and usage limits.
- Data retention and privacy policies.
- Licensing and attribution requirements.
- Availability and performance.
- Support for required routing or distance calculations.

Do not assume that a provider's map tiles, geocoding data, and routing services share the same licensing or pricing terms.

## 5. Location data model

Pellora should distinguish between a human-readable address and geographic coordinates.

A conceptual location model:

```python
class Location:
    id: UUID
    label: str | None
    address_line_1: str
    address_line_2: str | None
    locality: str
    city: str
    state: str | None
    postal_code: str | None
    country_code: str
    latitude: Decimal | None
    longitude: Decimal | None
    created_at: datetime
    updated_at: datetime
```

This is an illustrative model. The final Django implementation may use separate address and coordinate models or embed location fields in provider and booking records.

### 5.1 Address fields

| Field | Description |
|---|---|
| `label` | Optional user-friendly name such as Home or Studio |
| `address_line_1` | Primary street address |
| `address_line_2` | Apartment, building, or additional details |
| `locality` | Locality or neighborhood |
| `city` | City |
| `state` | State or administrative region |
| `postal_code` | Postal or ZIP code |
| `country_code` | ISO country code |
| `latitude` | Geographic latitude |
| `longitude` | Geographic longitude |

Coordinates should use appropriate decimal precision and validation.

### 5.2 Coordinate validation

Validate that:

- Latitude is between -90 and 90.
- Longitude is between -180 and 180.
- Both coordinates are provided together.
- Coordinates are not accepted as proof of address ownership.
- Coordinates are associated with the intended address or location.

Do not rely solely on coordinates supplied by the client when making important service-area or pricing decisions.

## 6. Booking location types

The selected booking location determines how location data is collected and validated.

### 6.1 At provider location

For `at_provider`:

- The booking references the provider's registered business location.
- Customers can view the address before confirming.
- The backend validates that the provider offers the selected service at that location.
- The booking should retain a location snapshot if historical address accuracy is important.

### 6.2 At customer home

For `at_customer_home`:

- The customer provides the service address.
- The backend validates that the provider offers home visits.
- The address is associated with the booking.
- The provider receives the location only when authorized by the booking workflow.
- Private address details must not be publicly exposed.

### 6.3 At event venue

For `at_event_venue`:

- The customer provides the event location.
- Additional address instructions may be collected.
- The provider confirms whether the venue is within the supported service area.
- The booking retains the agreed venue details.
- Any access instructions should be treated as private information.

### 6.4 Location comparison

| Booking location | Address source | Typical access |
|---|---|---|
| `at_provider` | Provider business profile | Public business address |
| `at_customer_home` | Customer booking input | Private booking participants |
| `at_event_venue` | Customer booking input | Private booking participants |

The exact visibility rules must be enforced by backend authorization.

## 7. Address search and autocomplete

Address autocomplete can reduce customer effort and improve address consistency.

### 7.1 Expected behavior

1. The user begins entering an address.
2. The client requests matching suggestions from the selected provider.
3. Suggestions are displayed to the user.
4. The user selects an address.
5. The client obtains the selected address details.
6. The backend validates and stores the relevant address data.

### 7.2 Search requirements

- Debounce user input.
- Avoid sending requests for very short queries.
- Handle empty and ambiguous results.
- Provide a manual address-entry fallback.
- Display provider-required attribution.
- Respect provider usage limits.
- Avoid logging full private address queries unnecessarily.

Autocomplete results are suggestions, not proof that an address is valid for a particular booking.

### 7.3 Manual entry

Manual address entry must remain available when:

- The provider cannot find the address.
- The user is in a low-connectivity area.
- The address is new or not indexed.
- The user needs to provide additional directions.

The backend should validate required address fields independently of the maps provider.

## 8. Geocoding and reverse geocoding

Geocoding converts an address into geographic coordinates.

Reverse geocoding converts geographic coordinates into a human-readable address.

### 8.1 Geocoding use cases

- Assigning coordinates to provider business locations.
- Resolving customer-selected addresses.
- Supporting service-area checks.
- Preparing map displays.

### 8.2 Reverse geocoding use cases

- Showing a readable address for a selected map point.
- Helping users identify a location.
- Supporting map-based address selection.

### 8.3 Validation requirements

- Treat provider results as external data.
- Handle incomplete or ambiguous results.
- Do not overwrite a manually corrected address without user approval.
- Store the source and verification status if useful.
- Do not assume that a successful geocoding result guarantees service availability.

Geocoding should not silently modify the user's submitted address.

## 9. Map display

Maps may be used in customer and provider experiences.

### 9.1 Customer experience

Customers may use maps to:

- View a provider's business location.
- Understand where a service will take place.
- Select an address.
- Review a selected location before booking.

### 9.2 Provider experience

Providers may use maps to:

- View their registered business location.
- Review a customer's service destination.
- Understand the general area of upcoming bookings.
- Open an external navigation application where supported.

### 9.3 Map requirements

- Display the correct location marker.
- Allow users to reposition the marker when selection is supported.
- Keep address text synchronized with selected coordinates.
- Handle map loading failures gracefully.
- Support manual address entry.
- Respect map-provider attribution and licensing rules.
- Avoid displaying private customer locations to unauthorized users.

## 10. Geolocation and device permissions

Device geolocation may help users select their current location.

It must remain optional unless a future feature has a justified requirement.

### 10.1 Permission handling

Before requesting location access:

- Explain why location access is useful.
- Request permission only when the user initiates a relevant action.
- Handle permission denial gracefully.
- Provide manual address entry as an alternative.
- Do not repeatedly prompt users who have denied permission.

### 10.2 Location accuracy

Device coordinates may be inaccurate because of:

- Indoor positioning limitations.
- Network conditions.
- Device hardware.
- Permission settings.
- Environmental conditions.

The user must be able to review and correct the selected location.

### 10.3 Continuous location tracking

Continuous background tracking is not required for the initial Pellora booking experience.

Do not collect continuous location data without a separately defined product requirement, explicit permission model, privacy review, and appropriate retention policy.

## 11. Service-area validation

Providers may have geographic restrictions on where they offer services.

Possible service-area models include:

- A maximum travel radius.
- A list of supported postal codes.
- A list of supported cities or regions.
- Provider-defined service zones.
- Manual provider confirmation.

The initial implementation should choose a clear and maintainable model rather than assuming every provider supports every location.

### 11.1 Validation workflow

For a customer-home or event-venue booking:

1. Collect the proposed address.
2. Resolve or validate coordinates where possible.
3. Retrieve the provider's service-area configuration.
4. Evaluate the booking location against the configured rules.
5. Return an availability result or request manual confirmation.
6. Continue with the normal booking workflow.

The backend must perform the authoritative validation.

### 11.2 Service-area limitations

A distance calculation alone does not establish that a provider can serve a location.

Actual service eligibility may also depend on:

- Provider working hours.
- Staff availability.
- Travel time.
- Booking duration.
- Provider-specific restrictions.
- Additional travel fees.
- Venue or building access constraints.

These rules should remain separate from the maps provider integration.

## 12. Distance and travel calculations

Distance calculations may be introduced to support provider service areas or travel estimates.

Possible approaches:

- Straight-line geographic distance.
- Road distance.
- Estimated travel duration.

These values serve different purposes and must not be treated as interchangeable.

### 12.1 Straight-line distance

Straight-line distance is useful for simple radius-based service-area checks.

It does not account for:

- Road networks.
- Traffic.
- Travel restrictions.
- Terrain.
- Actual travel routes.

### 12.2 Road distance and travel duration

A routing or distance-matrix provider may be used when road distance or estimated travel duration is required.

The application should:

- Handle unavailable routes.
- Respect provider rate limits.
- Cache results where appropriate.
- Avoid presenting estimates as guaranteed arrival times.
- Recalculate when relevant addresses change.

### 12.3 Travel fees

If Pellora introduces travel fees:

- The backend must calculate the fee.
- Pricing rules must be explicit and versioned where necessary.
- The customer must see applicable charges before booking confirmation.
- The final amount must be stored with the booking.
- The maps provider must not become the source of pricing rules.

## 13. API design

The backend may expose location-related endpoints.

Illustrative endpoint structure:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/locations/search/` | Search address suggestions |
| POST | `/api/v1/locations/geocode/` | Resolve an address |
| POST | `/api/v1/locations/reverse-geocode/` | Resolve coordinates |
| GET | `/api/v1/providers/{id}/location/` | Retrieve permitted provider location |
| POST | `/api/v1/bookings/location-validation/` | Validate a proposed booking location |

These endpoints are examples. The final API structure should follow the API standards and actual implementation.

### 13.1 API requirements

- Authenticate requests where private data is involved.
- Validate all submitted address and coordinate fields.
- Apply rate limits to expensive provider operations.
- Avoid returning provider credentials.
- Enforce booking and provider ownership rules.
- Use consistent API error formats.
- Avoid exposing private addresses through public search endpoints.

### 13.2 Provider credentials

Public map SDK keys may be required by Angular or Flutter. Such keys must be restricted using the provider's available application, domain, package, or API restrictions.

Server-side provider credentials must remain in backend configuration and must never be included in client applications.

## 14. Provider abstraction

Use a location integration layer to avoid tightly coupling business logic to one maps provider.

Example conceptual interface:

```python
from typing import Protocol


class LocationProvider(Protocol):
    def search_addresses(
        self,
        query: str,
        *,
        country_code: str | None = None,
    ) -> list[dict]:
        ...

    def geocode(
        self,
        address: str,
    ) -> dict:
        ...

    def reverse_geocode(
        self,
        latitude: float,
        longitude: float,
    ) -> dict:
        ...

    def calculate_distance(
        self,
        origin: tuple[float, float],
        destination: tuple[float, float],
    ) -> dict:
        ...
```

This interface is illustrative. Methods should be implemented only when the selected provider and product requirements support them.

Provider-specific response formats should be normalized into Pellora's internal location representation.

## 15. Configuration

Location integration configuration must be environment-specific.

Illustrative environment variables:

```env
MAPS_PROVIDER=
MAPS_PUBLIC_API_KEY=
MAPS_SERVER_API_KEY=
MAPS_API_BASE_URL=

GEOCODING_ENABLED=
DISTANCE_CALCULATION_ENABLED=
LOCATION_SEARCH_COUNTRY_RESTRICTION=

LOCATION_SEARCH_RATE_LIMIT=
LOCATION_CACHE_TTL=
```

These names are examples and may change with the selected provider.

Requirements:

- Keep server-side keys in secrets management.
- Restrict public keys to approved applications and APIs.
- Use separate credentials for development, staging, and production where supported.
- Validate required settings during startup.
- Avoid exposing secrets in logs or error responses.
- Document provider-specific restrictions and billing configuration.

## 16. Caching strategy

Some location operations may be cached to reduce latency and provider costs.

Potential cache candidates:

- Public provider business locations.
- Repeated address-search results.
- Geocoding results for stable business addresses.
- Distance calculations for unchanged location pairs.

Caching requirements:

- Define appropriate expiration periods.
- Avoid caching private customer address data unnecessarily.
- Invalidate cached results when source addresses change.
- Respect provider caching and licensing rules.
- Avoid treating stale distance estimates as guaranteed travel information.

Private location data should use strict access controls even when cached.

## 17. Privacy and security

Location data can reveal sensitive information about customers and providers.

### 17.1 Data minimization

Collect only location information required for the booking or requested feature.

Do not collect background location data for ordinary booking operations.

### 17.2 Access control

- Public provider locations may be visible according to provider settings.
- Customer home addresses must remain private.
- Event venue details must be available only to authorized booking participants.
- Administrative access must follow role-based permissions.
- Frontend visibility must not replace backend authorization.

### 17.3 Logging

Avoid logging:

- Full customer home addresses.
- Exact private coordinates.
- Location-related access tokens.
- Sensitive venue instructions.

Operational logs should use identifiers and coarse information wherever possible.

### 17.4 Retention

Define retention rules for:

- Customer saved addresses.
- Booking location snapshots.
- Provider business locations.
- Geocoding caches.
- Location-related audit records.

Deletion and retention rules should align with the broader data protection policy.

## 18. Failure handling

Maps and location services may be unavailable or return incomplete information.

| Failure | Expected handling |
|---|---|
| Maps SDK unavailable | Provide manual address entry |
| Address search unavailable | Allow manual address entry |
| Geocoding failure | Ask the user to review or correct the address |
| Ambiguous address | Ask the user to select or clarify |
| Invalid coordinates | Reject the submitted location |
| Distance provider unavailable | Use an approved fallback or request manual review |
| Provider rate limit reached | Return a controlled retryable error |
| Location permission denied | Continue with manual address entry |
| Map rendering failure | Preserve the selected address and booking flow |

A maps-provider failure should not automatically prevent a booking when the required address information can otherwise be collected and validated.

## 19. Monitoring and logging

Monitor:

- Address search request volume.
- Search latency.
- Geocoding success and failure rates.
- Reverse-geocoding failures.
- Distance calculation latency.
- Provider rate-limit responses.
- Maps SDK loading failures.
- Provider API availability.
- Cache hit rates.
- Unexpected provider billing or usage increases.

Use correlation IDs to connect backend operations with API requests.

Do not include private address details or exact customer coordinates in routine monitoring events.

## 20. Testing strategy

### 20.1 Unit tests

Test:

- Address normalization.
- Coordinate validation.
- Location model validation.
- Service-area rules.
- Distance thresholds.
- Provider response normalization.
- Permission checks.
- Cache expiration and invalidation.

### 20.2 Integration tests

Test:

- Address search integration.
- Geocoding and reverse geocoding.
- Provider API timeout handling.
- Rate-limit handling.
- Location persistence.
- Booking location validation.
- Provider location visibility.
- Private customer location authorization.

Use mocked provider responses for predictable automated tests.

### 20.3 Frontend tests

Angular and Flutter tests should cover:

- Address autocomplete.
- Manual address entry.
- Map rendering failures.
- Marker selection.
- Location permission denial.
- Loading and error states.
- Booking location selection.
- Address review before submission.

### 20.4 End-to-end tests

Validate the complete booking flows for:

- `at_provider`.
- `at_customer_home`.
- `at_event_venue`.

Confirm that each flow preserves the selected address and enforces the appropriate visibility rules.

## 21. Implementation phases

### Phase 1: Basic address support

- Define the location data model.
- Support structured manual address entry.
- Store provider business addresses.
- Store booking-specific locations.
- Enforce location privacy and authorization.
- Support the three booking location types.

### Phase 2: Maps integration

- Select a maps provider.
- Integrate address autocomplete.
- Add geocoding.
- Display provider locations on maps.
- Add map-based location selection where useful.
- Add provider usage monitoring.

### Phase 3: Advanced location capabilities

- Introduce service-area validation.
- Add distance calculations if required.
- Evaluate travel-duration estimates.
- Consider travel-fee calculations.
- Optimize caching and provider usage.
- Review location-related privacy and retention policies.

## 22. Implementation checklist

### Architecture

- [ ] Maps provider selected and documented.
- [ ] Provider-independent location integration layer designed.
- [ ] Backend remains the authority for location validation.
- [ ] Provider-specific client and server responsibilities defined.

### Data model

- [ ] Address fields defined.
- [ ] Coordinate validation implemented.
- [ ] Booking location types supported.
- [ ] Provider business locations supported.
- [ ] Historical booking location behavior defined.

### User experience

- [ ] Manual address entry supported.
- [ ] Address autocomplete implemented where required.
- [ ] Map selection supported where useful.
- [ ] Location permission handling implemented.
- [ ] Map failure fallback implemented.

### Business rules

- [ ] Provider service-area rules defined.
- [ ] Backend validates booking locations.
- [ ] Travel calculations are separated from pricing rules.
- [ ] Location visibility rules implemented.

### Security and privacy

- [ ] Private customer addresses protected.
- [ ] Public map keys restricted.
- [ ] Server-side credentials secured.
- [ ] Location data excluded from sensitive logs.
- [ ] Retention rules documented.

### Operations and testing

- [ ] Provider usage and errors monitored.
- [ ] Rate limits configured.
- [ ] Location integration tests added.
- [ ] Booking location E2E tests added.
- [ ] Provider outage fallback tested.

## 23. Related documentation

- `technical/integrations/README.md`
- `technical/integrations/integration-architecture.md`
- `technical/integrations/integration-standards.md`
- `technical/integrations/external-api-security.md`
- `technical/integrations/retry-and-failure-handling.md`
- `technical/backend/booking-and-availability-logic.md`
- `technical/backend/api-standards.md`
- `technical/backend/security.md`
- `technical/security/data-protection-and-privacy.md`
- `technical/monitoring/integration-monitoring.md`

## 24. Future considerations

The following decisions remain open:

- Maps and geocoding provider.
- Map SDK selection for Angular and Flutter.
- Address autocomplete requirements.
- Location accuracy requirements.
- Service-area validation model.
- Distance and travel-time calculation requirements.
- Travel-fee rules.
- Location cache retention.
- Location data retention and deletion policies.
- Provider licensing and attribution requirements.

These decisions should be finalized before enabling production maps functionality.