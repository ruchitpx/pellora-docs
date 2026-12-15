# Frontend UI and Design System

## 1. Purpose

This document defines the UI architecture, visual design standards, reusable components, and design system for the Pellora Angular application.

Pellora should provide a consistent, modern, accessible, and responsive experience across:

- Customer-facing web pages.
- Customer account dashboard.
- Provider dashboard.
- Admin dashboard.
- Booking workflows.

The design system should make the application visually consistent while allowing individual features to evolve independently.

---

## 2. Design Principles

Follow these principles throughout the application:

### 2.1 Simplicity

- Keep interfaces easy to understand.
- Avoid unnecessary visual elements.
- Use clear navigation.
- Minimize the number of steps in booking workflows.

### 2.2 Consistency

- Reuse colors, typography, spacing, and components.
- Follow consistent interaction patterns.
- Use standardized form controls.
- Maintain consistent button styles.

### 2.3 Accessibility

- Support keyboard navigation.
- Use readable typography.
- Provide sufficient color contrast.
- Include accessible labels.
- Communicate errors clearly.

### 2.4 Responsive Design

- Support desktop, tablet, and mobile browsers.
- Use flexible layouts.
- Avoid horizontal scrolling.
- Optimize navigation for smaller screens.

### 2.5 Reusability

- Create reusable UI components.
- Keep feature-specific components inside their features.
- Avoid duplicating common styles.

---

## 3. UI Technology Stack

| Technology | Purpose |
|---|---|
| Angular | Frontend framework |
| TypeScript | Application logic |
| HTML | UI structure |
| SCSS | Styling |
| Angular CDK | Accessible UI behavior and utilities |
| Angular Material | Optional component library |
| CSS Variables | Design tokens |
| CSS Grid | Page layouts |
| Flexbox | Component layouts |
| Angular Signals | Reactive UI state |

### Component Library Decision

Two approaches are possible:

1. Angular Material as the primary component library.
2. Custom reusable components using Angular CDK and SCSS.

Recommended starting approach:

- Use Angular Material for common interactive components where appropriate.
- Create Pellora-specific components for branding and booking experiences.
- Avoid introducing multiple overlapping component libraries.

---

## 4. Design System Architecture

Recommended structure:

```text
src/app/
├── core/
│   └── layouts/
│       ├── public-layout/
│       ├── customer-layout/
│       ├── provider-layout/
│       └── admin-layout/
│
└── shared/
    ├── components/
    │   ├── buttons/
    │   ├── cards/
    │   ├── dialogs/
    │   ├── forms/
    │   ├── navigation/
    │   ├── tables/
    │   ├── badges/
    │   ├── loaders/
    │   └── notifications/
    │
    ├── directives/
    ├── pipes/
    └── styles/
```

Global design tokens should be stored separately from feature-specific styles.

---

## 5. Brand Identity

Pellora is a beauty, grooming, and wellness booking platform.

The visual identity should communicate:

- Trust.
- Elegance.
- Comfort.
- Simplicity.
- Professionalism.
- Convenience.

### Design Direction

Recommended visual direction:

- Clean and modern.
- Soft neutral backgrounds.
- Elegant typography.
- Subtle accent colors.
- Rounded cards and controls.
- High-quality business and service imagery.
- Clear calls to action.

Avoid excessive gradients, heavy shadows, and unnecessary animations.

---

## 6. Color System

Define colors centrally using CSS variables.

Suggested initial palette:

| Token | Suggested Value | Usage |
|---|---|---|
| Primary | `#8B5CF6` | Main brand actions |
| Primary Dark | `#6D28D9` | Hover and active states |
| Secondary | `#EC4899` | Secondary brand accents |
| Background | `#FAF9FC` | Application background |
| Surface | `#FFFFFF` | Cards and panels |
| Text Primary | `#1F2937` | Main text |
| Text Secondary | `#6B7280` | Supporting text |
| Border | `#E5E7EB` | Dividers and outlines |
| Success | `#16A34A` | Successful operations |
| Warning | `#D97706` | Warnings |
| Error | `#DC2626` | Errors |
| Info | `#2563EB` | Informational messages |

These are initial design suggestions, not final brand decisions.

Validate color contrast before adopting the palette.

### CSS Variables

File:

```text
src/styles/_tokens.scss
```

Example:

```scss
:root {
  --color-primary: #8b5cf6;
  --color-primary-dark: #6d28d9;
  --color-secondary: #ec4899;

  --color-background: #faf9fc;
  --color-surface: #ffffff;

  --color-text-primary: #1f2937;
  --color-text-secondary: #6b7280;

  --color-border: #e5e7eb;

  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-error: #dc2626;
  --color-info: #2563eb;
}
```

Components should use design tokens instead of repeatedly defining color values.

---

## 7. Typography

Use a consistent typography system.

Suggested typography:

| Element | Suggested Size |
|---|---|
| Main page heading | 32–40px |
| Section heading | 24–28px |
| Card heading | 18–20px |
| Body text | 14–16px |
| Supporting text | 12–14px |
| Button text | 14–16px |

Recommended font direction:

- Modern sans-serif.
- Good readability.
- Clear distinction between headings and body text.

A font such as Inter can be evaluated for the initial design.

Load external fonts efficiently and provide system font fallbacks.

---

## 8. Spacing System

Use a consistent spacing scale.

| Token | Value |
|---|---:|
| `space-1` | 4px |
| `space-2` | 8px |
| `space-3` | 12px |
| `space-4` | 16px |
| `space-5` | 20px |
| `space-6` | 24px |
| `space-8` | 32px |
| `space-10` | 40px |
| `space-12` | 48px |
| `space-16` | 64px |

Use spacing tokens for:

- Page margins.
- Card padding.
- Form spacing.
- Navigation gaps.
- Section separation.

Avoid arbitrary spacing values wherever possible.

---

## 9. Border Radius and Shadows

Suggested design tokens:

| Token | Value | Usage |
|---|---|---|
| Small | 4px | Small controls |
| Medium | 8px | Inputs and buttons |
| Large | 12px | Cards |
| Extra Large | 16px | Large panels |
| Full | 9999px | Pills and avatars |

Use subtle shadows.

Avoid strong shadows on every component.

---

## 10. Buttons

Create reusable button variants.

Recommended variants:

| Variant | Usage |
|---|---|
| Primary | Main actions |
| Secondary | Secondary actions |
| Outline | Alternative actions |
| Text | Low-emphasis actions |
| Danger | Destructive actions |
| Disabled | Unavailable actions |

Button sizes:

- Small.
- Medium.
- Large.

Button requirements:

- Clear labels.
- Visible hover states.
- Visible focus states.
- Disabled state.
- Loading state.
- Accessible keyboard interaction.

Example:

```html
<button
  type="button"
  class="btn btn-primary"
>
  Book Now
</button>
```

Use shared button styles or a reusable button component where consistent behavior is required.

---

## 11. Cards

Cards are commonly used for:

- Business listings.
- Service listings.
- Staff profiles.
- Booking summaries.
- Dashboard statistics.
- Reviews.

Recommended card structure:

```text
Card
├── Image
├── Header
├── Description
├── Metadata
└── Actions
```

Card design should be consistent across features.

Use different card variants only when their content or behavior genuinely differs.

---

## 12. Form Components

Standardize form controls.

Required shared components may include:

```text
shared/components/forms/
├── text-input/
├── email-input/
├── password-input/
├── phone-input/
├── select-input/
├── date-picker/
├── time-picker/
├── textarea/
├── checkbox/
├── radio-group/
└── file-upload/
```

All form components should support:

- Labels.
- Required indicators.
- Validation errors.
- Disabled states.
- Accessible descriptions.
- Consistent spacing.

See:

`technical/frontend/forms-and-validation.md`

---

## 13. Navigation Components

Create reusable navigation components.

```text
shared/components/navigation/
├── header/
├── footer/
├── sidebar/
├── mobile-navigation/
├── breadcrumbs/
└── pagination/
```

Different application areas may use different navigation layouts.

### Public Navigation

- Logo.
- Home.
- Search.
- Categories.
- Login.
- Register.

### Customer Navigation

- Dashboard.
- My bookings.
- Profile.
- Notifications.

### Provider Navigation

- Dashboard.
- Services.
- Staff.
- Availability.
- Bookings.
- Business settings.

### Admin Navigation

- Dashboard.
- Users.
- Businesses.
- Providers.
- Bookings.
- Reviews.

Display navigation items according to the authenticated user's permissions.

---

## 14. Dashboard Components

Provider and admin dashboards should use reusable data visualization components.

Examples:

- Summary cards.
- Booking statistics.
- Upcoming appointments.
- Recent activity.
- Revenue summaries when supported.
- Status indicators.
- Tables.
- Calendar views.

Keep dashboard layouts consistent while allowing different data and permissions.

---

## 15. Status Badges

Use consistent status indicators.

Booking statuses:

| Status | Suggested Meaning |
|---|---|
| `requested` | Awaiting confirmation |
| `confirmed` | Confirmed booking |
| `completed` | Service completed |
| `cancelled` | Booking cancelled |
| `no_show` | Customer did not attend |

Use text labels alongside colors.

Do not communicate booking status through color alone.

---

## 16. Dialogs and Notifications

Create shared components for:

- Confirmation dialogs.
- Success notifications.
- Error notifications.
- Warning notifications.
- Informational messages.

Examples:

- Booking created successfully.
- Booking cancellation confirmation.
- Service updated successfully.
- Failed to load availability.
- Session expired.

Important destructive actions should require clear confirmation.

Avoid excessive notifications that interrupt the user.

---

## 17. Responsive Design

Pellora must support:

- Desktop.
- Laptop.
- Tablet.
- Mobile browsers.

Suggested breakpoints:

| Breakpoint | Width |
|---|---:|
| Small mobile | 480px |
| Mobile | 576px |
| Tablet | 768px |
| Small desktop | 992px |
| Desktop | 1200px |
| Large desktop | 1440px |

These are starting points. Adjust them based on actual layouts and content.

### Responsive Requirements

- Navigation collapses on smaller screens.
- Cards adapt to available width.
- Forms use mobile-friendly layouts.
- Tables provide suitable mobile alternatives.
- Booking workflows remain usable on touch devices.
- Buttons have adequate touch targets.
- No unintended horizontal scrolling.

---

## 18. Icons and Images

Use a consistent icon library.

Possible options:

- Material Symbols.
- Angular Material icons.
- Lucide icons.

Choose one primary icon system.

Use icons consistently for:

- Navigation.
- Actions.
- Booking statuses.
- Notifications.
- Profile controls.
- Dashboard statistics.

Images should be optimized.

Use appropriate image sizes and formats.

Provide alternative text for meaningful images.

Decorative images should not create unnecessary screen-reader output.

---

## 19. Dark Mode

Dark mode is optional for the initial release.

If introduced, use semantic design tokens.

Example:

```scss
:root {
  --color-background: #faf9fc;
  --color-surface: #ffffff;
  --color-text-primary: #1f2937;
}

[data-theme='dark'] {
  --color-background: #111827;
  --color-surface: #1f2937;
  --color-text-primary: #f9fafb;
}
```

Do not implement dark mode by manually overriding every component.

---

## 20. Animation and Interaction

Use subtle transitions.

Suitable interactions:

- Button hover effects.
- Dropdown transitions.
- Modal appearance.
- Loading indicators.
- Card hover states.
- Navigation transitions.

Avoid excessive animation.

Respect the user's reduced-motion preference.

Do not delay critical booking interactions with unnecessary animation.

---

## 21. Accessibility Standards

Target WCAG 2.2 Level AA where practical.

Requirements:

- Semantic HTML.
- Keyboard accessibility.
- Visible focus indicators.
- Sufficient color contrast.
- Accessible form labels.
- Meaningful alternative text.
- Accessible dialogs.
- Screen-reader-friendly status messages.
- Proper heading hierarchy.
- Responsive zoom support.

Accessibility should be included during component development rather than added at the end.

---

## 22. Global Styles Structure

Recommended structure:

```text
src/
└── styles/
    ├── _tokens.scss
    ├── _typography.scss
    ├── _reset.scss
    ├── _utilities.scss
    ├── _mixins.scss
    └── styles.scss
```

Responsibilities:

| File | Purpose |
|---|---|
| `_tokens.scss` | Colors, spacing, radius, shadows |
| `_typography.scss` | Font definitions and text styles |
| `_reset.scss` | Base browser normalization |
| `_utilities.scss` | Shared utility classes |
| `_mixins.scss` | Reusable SCSS mixins |
| `styles.scss` | Global stylesheet entry point |

Avoid placing feature-specific styling in global stylesheets.

---

## 23. Design System Development Rules

1. Use design tokens.
2. Reuse shared components.
3. Keep feature-specific components inside their features.
4. Avoid duplicated styling.
5. Follow consistent spacing.
6. Use semantic HTML.
7. Make components accessible.
8. Test responsive behavior.
9. Avoid unnecessary UI libraries.
10. Keep visual behavior consistent across customer, provider, and admin areas.

---

## 24. Testing Strategy

Test UI components for:

### Visual Behavior

- Correct layout.
- Consistent spacing.
- Correct colors.
- Responsive behavior.
- Loading states.
- Empty states.

### Interaction

- Button actions.
- Dialog behavior.
- Form controls.
- Navigation.
- Dropdowns.
- Pagination.

### Accessibility

- Keyboard navigation.
- Focus management.
- Labels.
- Screen reader support.
- Color contrast.

### Cross-Device

- Desktop browser.
- Tablet viewport.
- Mobile viewport.

---

## 25. Implementation Checklist

- [ ] Brand direction defined.
- [ ] Color palette finalized.
- [ ] Typography selected.
- [ ] Design tokens created.
- [ ] Global styles configured.
- [ ] Button components created.
- [ ] Card components created.
- [ ] Form components created.
- [ ] Navigation components created.
- [ ] Status badges created.
- [ ] Dialog components created.
- [ ] Notification components created.
- [ ] Responsive layouts implemented.
- [ ] Icon library selected.
- [ ] Accessibility reviewed.
- [ ] UI components tested.

---

## 26. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/forms-and-validation.md`
- `technical/frontend/routing-and-navigation.md`
- `technical/frontend/booking-workflow.md`
- `technical/frontend/accessibility.md`
- `technical/frontend/performance-and-optimization.md`