# Pricing and Duration

## 1. Purpose

This document defines the pricing and duration domain within Pellora.

Every bookable service needs pricing and duration information so customers can understand the expected cost and appointment time before booking.

Pricing determines the amount charged for a service. Duration determines how much time must be reserved in the provider's or staff member's schedule.

This document covers:

- Service pricing models.
- Currency and monetary representation.
- Service duration.
- Staff-specific pricing and duration considerations.
- Price calculation.
- Booking price snapshots.
- Discounts and additional charges.
- Location-based pricing considerations.
- Price and duration updates.
- Validation and business rules.

## 2. Domain Overview

Pricing and duration are associated with services offered by providers.

A service may have a configured price and expected duration.

For example:

| Service | Price | Duration |
|---|---:|---:|
| Haircut | ₹500 | 30 minutes |
| Facial | ₹1,200 | 60 minutes |
| Hair Coloring | ₹2,500 | 120 minutes |
| Manicure | ₹700 | 45 minutes |
| Massage | ₹1,800 | 60 minutes |

These values are illustrative.

The actual price and duration are determined by the provider's service configuration and applicable platform rules.

```mermaid
flowchart TD
    A["Provider"] --> B["Service"]
    B --> C["Price Configuration"]
    B --> D["Duration Configuration"]
    C --> E["Booking Price Calculation"]
    D --> F["Appointment Time Calculation"]
    E --> G["Booking Snapshot"]
    F --> G
    G --> H["Customer Confirmation"]
```

## 3. Pricing Ownership

The provider is responsible for configuring the price of their services, subject to platform policies.

The backend is responsible for validating and calculating the authoritative booking amount.

Customers may view prices but must not be able to determine or manipulate the final amount by submitting arbitrary values.

Platform administrators may have separate permissions for:

- Reviewing pricing policies.
- Managing platform-wide promotional rules.
- Reviewing suspicious pricing changes.
- Managing platform fees, if introduced.
- Handling pricing-related support cases.

The exact administrative responsibilities remain subject to product requirements.

## 4. Pricing Models

Pellora may support different pricing models as the marketplace evolves.

### 4.1 Fixed Price

A fixed price is a predefined amount for a service.

Example:

```text
Service: Haircut
Price: ₹500
```

The customer sees the configured price before booking.

This is the simplest pricing model and is suitable for the initial implementation.

### 4.2 Starting Price

A starting price indicates the minimum expected cost.

Example:

```text
Service: Hair Coloring
Starting price: ₹2,000
```

The final price may depend on additional factors such as hair length or selected options.

If starting prices are supported, the customer must understand that the final amount may differ.

### 4.3 Price Range

A provider may configure a price range.

Example:

```text
Service: Bridal Makeup
Price range: ₹5,000–₹12,000
```

The final price should be established before the customer confirms the booking.

### 4.4 Custom Quotation

Some services may require a customized quotation.

Example:

- Event makeup.
- Large event grooming arrangements.
- Specialized wellness packages.

The provider may need additional information before providing a final amount.

Quotation workflows should be implemented separately from ordinary fixed-price booking if required.

### 4.5 Initial Pricing Recommendation

For the initial Pellora implementation, fixed-price services are the simplest starting point.

Additional pricing models should be introduced only when their workflows, validation rules, and customer disclosures are clearly defined.

## 5. Monetary Representation

Financial values must be represented accurately.

### 5.1 Decimal Precision

Do not use binary floating-point values for monetary calculations.

Use:

- Python `Decimal` in the backend.
- PostgreSQL `NUMERIC` or an appropriate Django `DecimalField`.
- Decimal-safe serialization in the API.
- Decimal-safe handling in Angular and Flutter.

Example Django field:

```python
from django.db import models


class Service(models.Model):
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
    )
```

The precision and scale should be finalized according to supported currencies and pricing requirements.

### 5.2 Currency

Pellora's initial market may use Indian Rupees (INR).

Currency should be explicit in the pricing model or determined through a clearly defined platform or provider configuration.

Example:

```json
{
  "amount": "1200.00",
  "currency": "INR"
}
```

Do not assume that a numeric amount alone identifies the currency.

### 5.3 Currency Changes

If Pellora expands into additional countries, currency handling must be designed carefully.

A booking must retain the currency agreed at confirmation.

Changing a provider's default currency must not silently change historical booking amounts.

## 6. Service Duration

Service duration represents the expected time required to perform a service.

Duration is essential for scheduling and availability calculations.

Examples:

| Service | Duration |
|---|---:|
| Haircut | 30 minutes |
| Facial | 60 minutes |
| Manicure | 45 minutes |
| Hair Coloring | 120 minutes |
| Massage | 90 minutes |

These are example values, not default platform settings.

### 6.1 Duration Representation

Duration should be represented in a consistent unit, such as integer minutes.

Example:

```json
{
  "duration_minutes": 60
}
```

Integer minutes simplify:

- Availability calculations.
- Booking start and end time calculations.
- Schedule conflict detection.
- Calendar display.
- Duration validation.

### 6.2 Duration Validation

The backend should enforce:

- Duration is required for ordinary bookable services.
- Duration must be greater than zero.
- Duration must not exceed configured limits.
- Duration must be compatible with supported scheduling rules.

The maximum allowed duration should be configurable according to product requirements.

## 7. Booking Time Calculation

The expected booking end time is derived from the start time and applicable duration.

Conceptually:

```text
Booking end time = Booking start time + Service duration
```

Example:

```text
Service: Facial
Duration: 60 minutes

Start: 10:00
End:   11:00
```

If the service includes additional configured time, such as preparation or cleanup, the scheduling model should explicitly define whether that time blocks the staff calendar.

### 7.1 Time Zones

Pellora should store booking timestamps in UTC.

The applicable provider or business timezone is used for customer-facing and provider-facing schedule presentation.

The default timezone is `Asia/Kolkata`.

Duration arithmetic must use the intended elapsed appointment time, with appropriate timezone-aware conversion when displaying local times.

### 7.2 Buffer Time

Some services may require additional time before or after the customer appointment.

Examples include:

- Equipment preparation.
- Room cleaning.
- Setup.
- Travel between locations.

Buffer time should be modeled separately from customer-facing service duration when it has scheduling significance.

For example:

```text
Service duration: 60 minutes
Preparation buffer: 10 minutes
Cleanup buffer: 10 minutes
Total calendar block: 80 minutes
```

The initial implementation may not require configurable buffers. If introduced, their effect on availability must be explicit.

## 8. Staff-Specific Pricing and Duration

A provider may assign services to multiple staff members.

Staff members may have different skills, experience, or service capabilities.

Future requirements may introduce staff-specific pricing or duration.

For example:

| Staff member | Service | Price | Duration |
|---|---|---:|---:|
| Staff A | Haircut | ₹500 | 30 minutes |
| Staff B | Haircut | ₹700 | 45 minutes |

These variations should not be assumed to exist in the initial service model.

If staff-specific values are introduced, Pellora must define:

- Whether the service has a base price.
- Whether staff pricing overrides the base price.
- Whether duration varies by staff member.
- How customers see the selected price.
- How the selected values are stored in bookings.
- How service changes affect future appointments.

The backend must resolve the applicable values before booking confirmation.

## 9. Location-Based Pricing

Services may be offered at different locations:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

The provider may eventually charge different amounts depending on the requested location.

Examples include:

- Travel charges for home visits.
- Event venue setup fees.
- Additional travel costs outside a service area.

Location-based pricing should be explicit rather than hidden inside client-side calculations.

If supported, the backend should calculate the final price using validated location information and configured provider rules.

The customer should see relevant charges before confirming the booking.

The initial implementation should avoid assuming that location-based pricing is already available.

## 10. Additional Charges

Some bookings may include charges beyond the base service price.

Potential examples include:

- Travel charges.
- Material charges.
- Additional service options.
- Platform fees.
- Applicable taxes.

Each charge should have a clear business definition.

A price breakdown may eventually look like:

```json
{
  "currency": "INR",
  "items": [
    {
      "type": "service",
      "description": "Facial",
      "amount": "1200.00"
    },
    {
      "type": "travel",
      "description": "Home visit",
      "amount": "150.00"
    }
  ],
  "subtotal": "1350.00",
  "discount": "0.00",
  "tax": "0.00",
  "total": "1350.00"
}
```

This is an illustrative structure.

Tax treatment, platform fees, and additional charges require explicit business and jurisdictional decisions before implementation.

## 11. Discounts and Promotions

Pellora may introduce promotional pricing.

Potential discount types include:

- Fixed monetary discount.
- Percentage discount.
- Provider-specific promotion.
- Platform-wide promotion.
- First-booking offer.
- Time-limited promotion.

A discount should have clearly defined:

- Eligibility.
- Validity period.
- Maximum discount.
- Minimum booking amount.
- Applicable services.
- Provider restrictions.
- Usage limits.
- Combination rules.

The backend must validate and calculate discounts.

Clients must not be trusted to submit an arbitrary discounted total.

### 11.1 Discount Snapshot

If a discount is applied to a booking, the booking should retain the discount details used during confirmation.

This helps explain the historical amount even after a promotion expires or changes.

## 12. Booking Price Snapshot

A confirmed booking should preserve the financial details agreed at booking time.

This is important because providers may change service prices later.

A booking snapshot may contain:

| Field | Description |
|---|---|
| Service name | Name at booking time |
| Base price | Service price used |
| Currency | Currency used |
| Discount | Applied discount |
| Additional charges | Applicable extra charges |
| Tax | Tax amount, if applicable |
| Total amount | Final agreed amount |
| Duration | Duration used for scheduling |

The actual snapshot structure depends on the final booking and payment models.

### 12.1 Snapshot Example

```json
{
  "service": {
    "id": "service_123",
    "name": "Facial"
  },
  "pricing": {
    "base_amount": "1200.00",
    "discount_amount": "100.00",
    "additional_charges": "0.00",
    "tax_amount": "0.00",
    "total_amount": "1100.00",
    "currency": "INR"
  },
  "duration_minutes": 60
}
```

This example illustrates the concept rather than a finalized API contract.

### 12.2 Snapshot Immutability

Once a booking is confirmed, its agreed pricing and duration should not be silently overwritten by ordinary service updates.

If a legitimate booking adjustment is required, it should follow an explicit modification workflow with appropriate authorization and history.

## 13. Price Updates

Providers may update their service prices.

A typical workflow:

1. Provider opens service details.
2. Provider changes the price.
3. Backend validates the new amount.
4. Backend saves the updated configuration.
5. Updated price applies to eligible future bookings.
6. Historical bookings retain their original price snapshot.

### 13.1 Price Change History

Pellora may maintain a price change history for operational and audit purposes.

Potential fields include:

- Service reference.
- Previous price.
- New price.
- Currency.
- Changed by.
- Change timestamp.
- Optional reason.

This history may be implemented using audit records or a dedicated pricing history model.

### 13.2 Pending Bookings

Price changes should not automatically modify existing confirmed bookings.

For requested or pending bookings, the platform must define whether the amount is locked at request creation or recalculated before confirmation.

This behavior should be consistent and communicated to customers and providers.

## 14. Duration Updates

Providers may change service duration as their offering evolves.

A duration update should affect future availability calculations.

Existing bookings should retain the duration used when they were created or confirmed, according to the finalized booking policy.

For example:

```text
Original duration: 60 minutes
Updated duration: 75 minutes

Existing booking: 60-minute snapshot
New booking: 75-minute duration
```

The backend must not silently change existing appointment end times when a service duration changes.

## 15. Pricing and Booking Lifecycle

Pricing and duration interact with the booking lifecycle.

A typical flow:

1. Customer selects a service.
2. Backend retrieves the current service configuration.
3. Backend determines applicable price and duration.
4. Backend validates staff and location eligibility.
5. Backend calculates the expected booking end time.
6. Backend validates availability.
7. Backend creates the booking with the applicable snapshot.
8. Booking proceeds through its lifecycle.

The backend remains authoritative throughout the process.

## 16. Pricing and Duration Validation

The backend should enforce the following rules:

### Pricing

- Price must be valid and non-negative.
- Currency must be supported.
- Decimal precision must be controlled.
- Discounts must satisfy configured eligibility rules.
- Additional charges must be explicitly defined.
- Final totals must be calculated on the backend.
- Historical booking amounts must be preserved.

### Duration

- Duration must be positive.
- Duration must follow configured limits.
- Booking end time must be derived from authoritative duration.
- Buffer time must be handled consistently if enabled.
- Historical booking duration must be preserved.

### Booking

- Price and duration must be resolved before confirmation.
- Availability must be validated using the applicable duration.
- Conflicting bookings must be prevented.
- Any pricing adjustment must be authorized and auditable.

## 17. Domain Events

Potential pricing and duration events include:

| Event | Description |
|---|---|
| `service.price_updated` | Service price changed |
| `service.duration_updated` | Service duration changed |
| `booking.price_calculated` | Booking amount calculated |
| `booking.discount_applied` | Discount applied |
| `booking.price_adjusted` | Booking price explicitly adjusted |
| `booking.duration_snapshot_created` | Booking duration snapshot created |

Event names are illustrative and should follow the backend event conventions.

Financially significant changes should be auditable.

## 18. Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Provider creates fixed-price service | Valid price saved |
| Provider submits negative price | Validation error |
| Provider submits excessive decimal precision | Validation error or defined normalization |
| Provider submits unsupported currency | Validation error |
| Provider submits zero duration | Validation error |
| Provider submits invalid duration | Validation error |
| Customer submits manipulated price | Backend calculates authoritative price |
| Customer books a service | Correct duration used |
| Provider updates service price | Future eligible bookings use updated price |
| Existing booking after price update | Original amount preserved |
| Provider updates service duration | Future bookings use updated duration |
| Existing booking after duration update | Original duration preserved |
| Discount is expired | Discount rejected |
| Discount is ineligible | Discount rejected |
| Location charge applies | Backend includes configured charge |
| Two bookings overlap | Scheduling conflict prevented |
| Booking price is adjusted | Authorized change recorded |

## 19. Related Documentation

- [Domain Overview](domain-overview.md)
- [Service Catalog](service-catalog.md)
- [Service Categories](service-categories.md)
- [Provider Domain](provider-domain.md)
- [Staff Management](staff-management.md)
- [Availability and Scheduling](availability-and-scheduling.md)
- [Booking Domain](booking-domain.md)
- [Booking Lifecycle](booking-lifecycle.md)
- [Cancellation and Rescheduling](cancellation-and-rescheduling.md)
- [Payments and Refunds](payments-and-refunds.md)
- [Business Rules](business-rules.md)
- [Service Endpoints](../api/service-endpoints.md)
- [Booking Endpoints](../api/booking-endpoints.md)
- [Database Schema](../database/database-schema.md)

---

**Document status:** Initial pricing and duration domain definition.

**Important:** Fixed-price services are a practical initial model. Staff-specific pricing, variable quotations, taxes, platform fees, discounts, and location-based charges require additional product decisions. The final pricing model must be reflected consistently in the backend, API, database, Angular application, and Flutter application.