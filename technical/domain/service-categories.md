# Service Categories

## 1. Purpose

This document defines the service category domain within Pellora.

Categories organize beauty, grooming, and wellness services into meaningful groups. They help customers discover relevant services and help providers classify their offerings consistently.

This document covers:

- Category structure and hierarchy.
- Category ownership and administration.
- Parent and child categories.
- Service-category relationships.
- Category visibility and lifecycle.
- Customer discovery and filtering.
- Category validation and integrity.
- Future category expansion.

## 2. Category Overview

A service category is a classification used to group related services.

Examples include:

- Hair.
- Skin Care.
- Makeup.
- Nails.
- Grooming.
- Massage.
- Wellness.

Categories provide a consistent structure across the Pellora marketplace.

```mermaid
flowchart TD
    A["Service Categories"] --> B["Beauty"]
    A --> C["Grooming"]
    A --> D["Wellness"]

    B --> E["Hair"]
    B --> F["Skin Care"]
    B --> G["Makeup"]
    B --> H["Nails"]

    C --> I["Haircut"]
    C --> J["Beard Care"]

    D --> K["Massage"]
    D --> L["Spa Treatments"]
```

The hierarchy above is illustrative rather than a finalized category taxonomy.

## 3. Category Ownership

Categories are part of the platform-wide catalog structure.

Platform administrators should control the creation and maintenance of official categories.

Providers select from available categories when creating or editing services.

Providers should not independently create or modify global categories unless a future product decision explicitly supports custom provider categories.

This approach helps maintain:

- Consistent classification.
- Predictable customer discovery.
- Standardized category names.
- Reliable filtering.
- Better catalog reporting.

## 4. Category Information

A category may contain the following fields:

| Field | Description |
|---|---|
| Category ID | Unique identifier |
| Name | Category display name |
| Slug | URL-friendly identifier |
| Description | Optional category description |
| Parent category | Optional parent category |
| Image | Optional category image |
| Display order | Ordering preference |
| Status | Active or inactive |
| Created at | Creation timestamp |
| Updated at | Last modification timestamp |

The final database schema should reflect actual product requirements.

## 5. Category Hierarchy

Pellora may support a hierarchical category structure.

A category without a parent is a top-level category.

A category with a parent is a child category.

For example:

```text
Beauty
├── Hair
│   ├── Haircut
│   ├── Hair Coloring
│   └── Hair Styling
├── Skin Care
│   ├── Facial
│   └── Skin Treatment
├── Makeup
│   ├── Party Makeup
│   └── Bridal Makeup
└── Nails
    ├── Manicure
    └── Pedicure

Grooming
├── Men's Haircut
├── Beard Styling
└── Shaving

Wellness
├── Massage
└── Spa Treatments
```

The actual hierarchy should be designed around customer search behavior and provider offerings.

### 5.1 Parent Categories

Parent categories provide broad classification.

Examples:

- Beauty.
- Grooming.
- Wellness.

A parent category may contain multiple child categories.

### 5.2 Child Categories

Child categories provide more specific classification.

Examples:

- Hair Coloring under Hair.
- Bridal Makeup under Makeup.
- Manicure under Nails.

Child categories may contain services directly if the product design permits it.

### 5.3 Hierarchy Depth

The initial implementation should avoid unnecessary hierarchy complexity.

A two-level structure may be sufficient:

1. Main category.
2. Subcategory.

Additional nesting should be introduced only when it improves discovery and management.

## 6. Category-Service Relationship

A category organizes services in the catalog.

A simple initial relationship may be:

- One category contains multiple services.
- Each service belongs to one category.

```mermaid id="x4kq1z"
erDiagram
    CATEGORY ||--o{ SERVICE : contains
    PROVIDER ||--o{ SERVICE : offers

    CATEGORY {
        uuid id
        string name
        string slug
        uuid parent_id
        string status
    }

    PROVIDER {
        uuid id
        string name
    }

    SERVICE {
        uuid id
        uuid provider_id
        uuid category_id
        string name
        string status
    }
```

If future requirements allow a service to appear in multiple categories, the relationship may be changed to many-to-many through an explicit association model.

The initial relationship should remain simple unless there is a clear product requirement for multiple classifications.

## 7. Category Management

Authorized platform administrators may manage categories.

Potential management operations include:

- Create category.
- View category.
- Update category.
- Change category image.
- Change display order.
- Assign parent category.
- Activate category.
- Deactivate category.
- Review associated services.

Category management should be restricted to authorized administrative roles.

### 7.1 Category Creation

A typical workflow:

1. Administrator opens category management.
2. Administrator enters category name.
3. Administrator provides an optional description.
4. Administrator selects an optional parent category.
5. Administrator configures display order.
6. Administrator optionally uploads a category image.
7. Backend validates the category.
8. Category is saved.

### 7.2 Category Updates

Administrators may update category information.

Updates may include:

- Name.
- Description.
- Slug.
- Image.
- Parent category.
- Display order.
- Status.

Changing a category name should not unnecessarily break existing service references or public navigation.

### 7.3 Category Deactivation

Deactivation prevents a category from being used for new public discovery or new service classification, according to the finalized product policy.

Deactivation should not automatically delete associated services.

Existing bookings and historical service records must remain intact.

The handling of existing services assigned to an inactive category should be explicitly defined. Possible approaches include:

- Keep existing services but exclude them from new discovery.
- Require providers to select a replacement category.
- Allow existing services to remain visible under a controlled migration policy.

The selected behavior should be consistent across the backend, web, and mobile applications.

## 8. Category Validation

The backend must validate category operations.

Important validation rules include:

- Category name is required.
- Category name must follow configured length limits.
- Slug must be unique where used as an identifier.
- Parent category must exist.
- A category cannot be its own parent.
- Circular parent-child relationships must be prevented.
- Parent category must satisfy hierarchy rules.
- Inactive categories must not be selectable for new service creation.
- Category deletion must not break existing service references.

Validation should be enforced by backend business logic and appropriate database constraints.

## 9. Customer Category Discovery

Categories provide a primary navigation mechanism for customers.

Customers may browse categories before selecting a specific service or provider.

A typical discovery flow:

1. Customer opens service discovery.
2. Pellora displays active top-level categories.
3. Customer selects a category.
4. Pellora displays relevant subcategories, if available.
5. Customer selects a subcategory.
6. Pellora displays eligible services.
7. Customer selects a service.
8. Customer proceeds to provider selection or booking.

The exact customer journey may evolve as the marketplace experience develops.

### 9.1 Category Display

Customer-facing category information may include:

- Category name.
- Description.
- Image or icon.
- Available service count.
- Child categories.

Only information intended for public display should be returned.

### 9.2 Empty Categories

Categories without eligible services should be handled intentionally.

Possible behaviors include:

- Hide empty categories.
- Display categories with an empty-state message.
- Keep selected seasonal or upcoming categories visible.

The initial experience should avoid directing customers to empty or unusable discovery pages.

### 9.3 Category Filtering

Customers may filter services by category.

Filtering should consider:

- Category.
- Subcategory.
- Provider eligibility.
- Service status.
- Requested location.
- Other discovery filters.

The backend must apply visibility and authorization rules before returning results.

## 10. Provider Service Classification

Providers select an existing category when creating a service.

For example:

| Service | Category |
|---|---|
| Haircut | Hair |
| Hair Coloring | Hair |
| Facial | Skin Care |
| Bridal Makeup | Makeup |
| Manicure | Nails |
| Deep Tissue Massage | Massage |

Providers should select the most relevant available category.

The backend must reject references to nonexistent or ineligible categories.

If a category becomes inactive after a service has been created, the service should not be silently deleted.

## 11. Category Search and Navigation

Category information should support predictable navigation.

Potential features include:

- Category listing.
- Parent category navigation.
- Subcategory listing.
- Category-based service filtering.
- Search by category name.
- Display ordering.
- Public category detail pages.

Slugs may be used for readable web URLs.

Category identifiers should remain stable even if display names change.

Search should handle reasonable differences in capitalization and whitespace.

More advanced search capabilities may be introduced as the catalog grows.

## 12. Category Images and Media

Categories may have images to improve visual discovery.

Category image handling should follow Pellora's file storage and media security rules.

Requirements include:

- Supported file formats.
- Maximum upload size.
- Content validation.
- Safe file naming.
- Image processing where required.
- Controlled access to administrative upload operations.
- Secure storage and delivery.
- Image replacement and cleanup.

Category images should not expose private files or internal storage paths.

## 13. Category Data Integrity

The category structure should remain consistent as the catalog evolves.

Important integrity rules include:

- Every category has a unique identifier.
- Slugs are unique within the intended scope.
- Parent categories must exist.
- Circular references are prohibited.
- Category hierarchy follows defined depth rules.
- Service-category references must remain valid.
- Historical service and booking references must be preserved.
- Inactive categories must follow the defined selection policy.

Category deletion should generally be restricted when services or historical records reference the category.

Deactivation or archival is usually safer than physical deletion.

## 14. Category Lifecycle

A simple category lifecycle may use these statuses:

| Status | Description |
|---|---|
| `active` | Available for permitted service classification and public discovery |
| `inactive` | Not available for new classification or public discovery |
| `archived` | Retained for historical and administrative reference |

These status values are proposed and should be aligned with the actual implementation.

A possible lifecycle:

```mermaid id="n4p8vh"
stateDiagram-v2
    [*] --> Active
    Active --> Inactive
    Inactive --> Active
    Inactive --> Archived
    Active --> Archived
```

Allowed transitions should be enforced by backend business rules.

## 15. Category Domain Events

Potential category-related events include:

| Event | Description |
|---|---|
| `category.created` | Category created |
| `category.updated` | Category information updated |
| `category.activated` | Category activated |
| `category.deactivated` | Category deactivated |
| `category.archived` | Category archived |
| `category.parent_changed` | Parent category changed |
| `category.display_order_changed` | Display order changed |

These event names are illustrative.

Events may support audit logging, cache invalidation, search index updates, and downstream processing.

## 16. Category Testing Scenarios

| Scenario | Expected behavior |
|---|---|
| Administrator creates category | Category saved |
| Unauthorized provider creates global category | Access denied |
| Administrator creates duplicate slug | Validation error |
| Administrator creates child category | Parent relationship saved |
| Category assigned to itself as parent | Validation error |
| Circular hierarchy attempted | Validation error |
| Provider selects active category | Assignment permitted |
| Provider selects inactive category | Assignment rejected |
| Customer browses active category | Category displayed |
| Customer browses hidden category | Category not publicly exposed |
| Category is deactivated | Existing service references preserved |
| Category image is uploaded | File validation applied |
| Category is deleted while referenced | Deletion prevented or controlled |
| Category name changes | Existing references remain valid |

## 17. Related Documentation

- [Domain Overview](domain-overview.md)
- [Service Catalog](service-catalog.md)
- [Pricing and Duration](pricing-and-duration.md)
- [Provider Domain](provider-domain.md)
- [Customer Domain](customer-domain.md)
- [Booking Domain](booking-domain.md)
- [Business Rules](business-rules.md)
- [Service Endpoints](../api/service-endpoints.md)
- [Admin Endpoints](../api/admin-endpoints.md)
- [Database Schema](../database/database-schema.md)
- [File Storage Integration](../integrations/file-storage-integration.md)
- [Frontend Service Catalog](../frontend/README.md)

---

**Document status:** Initial service category domain definition.

**Important:** Category ownership, hierarchy, service-category cardinality, and category lifecycle are proposed domain decisions. The final taxonomy and administrative policies should be established before implementation.