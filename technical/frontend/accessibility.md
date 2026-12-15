# Frontend Accessibility

## 1. Purpose

This document defines accessibility standards and implementation guidelines for the Pellora Angular application.

Pellora should be usable by people with different abilities, including users who rely on:

- Screen readers.
- Keyboard navigation.
- Voice control.
- Browser zoom.
- High-contrast settings.
- Assistive technologies.

Accessibility must be considered throughout development rather than treated as a final testing activity.

---

## 2. Accessibility Standards

Pellora should target:

**WCAG 2.2 Level AA**

The application should follow four fundamental accessibility principles:

| Principle | Meaning |
|---|---|
| Perceivable | Information must be available to users in perceivable ways |
| Operable | Interface controls must be operable |
| Understandable | Content and interactions must be understandable |
| Robust | Content must work with assistive technologies |

---

## 3. Accessibility Architecture

Accessibility should be implemented across all application layers.

```mermaid
flowchart TD
    A["Pellora Angular Application"] --> B["Semantic HTML"]
    A --> C["Keyboard Navigation"]
    A --> D["Screen Reader Support"]
    A --> E["Visual Accessibility"]
    A --> F["Accessible Forms"]
    A --> G["Accessible Interactions"]

    B --> H["Accessible User Experience"]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

Shared UI components should implement accessibility requirements once and reuse them throughout the application.

---

## 4. Semantic HTML

Use appropriate HTML elements.

Examples:

| Element | Purpose |
|---|---|
| `<header>` | Page or section header |
| `<nav>` | Navigation |
| `<main>` | Main page content |
| `<section>` | Thematic content |
| `<article>` | Independent content |
| `<button>` | Interactive action |
| `<form>` | User input |
| `<label>` | Form control label |
| `<footer>` | Footer content |

Avoid using generic `<div>` elements for every component.

Use semantic elements to improve screen-reader navigation and document structure.

---

## 5. Heading Structure

Maintain a logical heading hierarchy.

Recommended structure:

```html
<main>
  <h1>My Bookings</h1>

  <section>
    <h2>Upcoming Bookings</h2>

    <article>
      <h3>Hair Styling</h3>
    </article>
  </section>
</main>
```

Guidelines:

- Use one primary page heading.
- Do not skip heading levels without a structural reason.
- Use headings to represent content hierarchy.
- Do not use headings only for visual styling.

---

## 6. Keyboard Navigation

All interactive functionality must be accessible through a keyboard.

Supported keys should include:

- Tab.
- Shift + Tab.
- Enter.
- Space.
- Escape.
- Arrow keys where appropriate.

Requirements:

- Interactive elements must be focusable.
- Focus order must be logical.
- Focus indicators must be visible.
- Dialogs must manage focus correctly.
- Menus must support keyboard interaction.
- Users must not become trapped unexpectedly.

Avoid using positive `tabindex` values.

Prefer native HTML controls whenever possible.

---

## 7. Focus Management

Focus management is particularly important for:

- Dialogs.
- Dropdown menus.
- Navigation changes.
- Form validation.
- Booking confirmation.
- Error messages.

### Dialog Requirements

When a dialog opens:

1. Move focus into the dialog.
2. Keep keyboard navigation within the modal while it is open.
3. Support Escape when appropriate.
4. Restore focus to the triggering element when closed.

Use Angular CDK Dialog or another accessible dialog implementation instead of creating custom behavior without proper focus management.

---

## 8. Screen Reader Support

Ensure important information is accessible to screen readers.

Requirements:

- Meaningful accessible names.
- Proper form labels.
- Descriptive button text.
- Appropriate alternative text.
- Semantic document structure.
- Accessible error messages.
- Status announcements.

Use ARIA only when necessary.

Prefer native HTML semantics over unnecessary ARIA attributes.

Example:

```html
<button
  type="button"
  aria-label="Close booking details"
>
  <span aria-hidden="true">×</span>
</button>
```

Avoid using generic labels such as "Click here" or "Button".

---

## 9. Accessible Forms

All Pellora forms should be accessible.

Important requirements:

- Every form field has a visible label.
- Required fields are identified.
- Errors are associated with their fields.
- Instructions are available where needed.
- Validation messages are understandable.
- Keyboard navigation works correctly.

Example:

```html
<label for="email">
  Email address
</label>

<input
  id="email"
  type="email"
  formControlName="email"
  aria-describedby="email-error"
/>

@if (emailControl.invalid && emailControl.touched) {
  <p id="email-error" role="alert">
    Enter a valid email address.
  </p>
}
```

Do not communicate validation errors only through red borders.

See:

`technical/frontend/forms-and-validation.md`

---

## 10. Color and Contrast

Ensure sufficient contrast between text and background.

WCAG AA reference ratios:

| Content | Minimum Contrast |
|---|---:|
| Normal text | 4.5:1 |
| Large text | 3:1 |
| Meaningful UI components | 3:1 |

Requirements:

- Avoid low-contrast text.
- Ensure placeholder text remains readable.
- Make focus indicators visible.
- Do not communicate information using color alone.
- Support high-contrast browser settings.

For booking statuses, combine colors with text labels.

Example:

- Green + Confirmed.
- Orange + Requested.
- Red + Cancelled.

---

## 11. Images and Media

Provide alternative text for meaningful images.

Example:

```html
<img
  src="/assets/business-interior.webp"
  alt="Interior of the beauty salon"
/>
```

For decorative images:

```html
<img
  src="/assets/decorative-shape.svg"
  alt=""
  aria-hidden="true"
/>
```

Requirements:

- Avoid unnecessary alternative text.
- Describe meaningful image content.
- Provide captions where needed.
- Do not embed essential text only inside images.

---

## 12. Accessible Buttons and Links

Use buttons for actions and links for navigation.

Correct examples:

```html
<button type="button">
  Cancel Booking
</button>
```

```html
<a routerLink="/customer/bookings">
  My Bookings
</a>
```

Avoid using clickable `<div>` elements as replacements for native buttons.

All interactive controls must have understandable labels and visible focus states.

---

## 13. Accessible Navigation

Navigation should support:

- Keyboard interaction.
- Screen-reader identification.
- Logical focus order.
- Clear active states.
- Responsive layouts.

Example:

```html
<nav aria-label="Customer navigation">
  <a routerLink="/customer/dashboard">
    Dashboard
  </a>

  <a routerLink="/customer/bookings">
    My Bookings
  </a>

  <a routerLink="/customer/profile">
    Profile
  </a>
</nav>
```

For the active route, use Angular's `routerLinkActive` appropriately and ensure the current page is identifiable.

---

## 14. Accessible Booking Workflow

The booking process must be usable without relying on visual interaction alone.

Important requirements:

- Clearly identify each booking step.
- Provide accessible date selection.
- Make time slots keyboard accessible.
- Announce availability changes.
- Identify selected options.
- Display validation errors clearly.
- Provide meaningful progress information.

### Date Selection

The calendar must support:

- Keyboard navigation.
- Accessible date labels.
- Identification of unavailable dates.
- Identification of the selected date.
- Clear month and year navigation.

### Time Slot Selection

Time slots should expose:

- Start time.
- End time where useful.
- Availability.
- Selected state.

Do not use color alone to indicate selection.

---

## 15. Accessible Status Updates

Use live regions for important asynchronous updates.

Examples:

- Booking successfully created.
- Availability refreshed.
- Form submitted.
- Search results updated.
- File uploaded successfully.

Example:

```html
<div aria-live="polite" aria-atomic="true">
  {{ statusMessage() }}
</div>
```

Use `role="alert"` for urgent errors that require immediate attention.

Avoid announcing every minor UI update.

---

## 16. Responsive Accessibility

Responsive layouts should remain accessible.

Requirements:

- Content should reflow at increased zoom.
- Avoid horizontal scrolling for normal page content.
- Touch targets should be sufficiently large.
- Navigation should remain keyboard accessible.
- Text should remain readable.
- Essential controls should not disappear on mobile.

Test at different viewport sizes and zoom levels.

---

## 17. Motion and Animation

Animations should not interfere with accessibility.

Requirements:

- Respect reduced-motion preferences.
- Avoid flashing content.
- Avoid unnecessary motion.
- Do not communicate important information through animation alone.
- Provide immediate access to important actions.

Example:

```scss
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

Review third-party components to ensure they also respect reduced-motion settings.

---

## 18. Accessible Tables

Provider and admin dashboards may contain large data tables.

Requirements:

- Use semantic table markup.
- Provide column headers.
- Associate headers with data cells.
- Make sorting controls accessible.
- Ensure pagination is keyboard accessible.
- Provide mobile-friendly alternatives where needed.

Example:

```html
<table>
  <caption>Upcoming bookings</caption>

  <thead>
    <tr>
      <th scope="col">Service</th>
      <th scope="col">Date</th>
      <th scope="col">Status</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Hair Styling</td>
      <td>20 December 2026</td>
      <td>Confirmed</td>
    </tr>
  </tbody>
</table>
```

---

## 19. Accessibility Testing Tools

Recommended tools:

| Tool | Purpose |
|---|---|
| axe DevTools | Accessibility issue detection |
| Lighthouse | Accessibility audits |
| WAVE | Web accessibility evaluation |
| NVDA | Screen reader testing |
| VoiceOver | Apple screen reader testing |
| Chrome DevTools | Accessibility inspection |
| Playwright | Automated browser testing |

Automated tools cannot detect every accessibility problem.

Manual testing is necessary.

---

## 20. Accessibility Testing Checklist

### Visual

- [ ] Text contrast verified.
- [ ] Focus indicators visible.
- [ ] Text remains readable at zoom.
- [ ] Statuses do not rely only on color.
- [ ] Images have appropriate alternative text.

### Keyboard

- [ ] All controls accessible by keyboard.
- [ ] Focus order is logical.
- [ ] Dialog focus is managed.
- [ ] Escape behavior works where appropriate.
- [ ] No unexpected keyboard traps.

### Screen Reader

- [ ] Headings are meaningful.
- [ ] Navigation has accessible names.
- [ ] Forms have labels.
- [ ] Errors are announced.
- [ ] Dynamic updates are announced.
- [ ] Dialogs are identified correctly.

### Booking

- [ ] Calendar is keyboard accessible.
- [ ] Time slots expose their states.
- [ ] Selected options are identifiable.
- [ ] Booking errors are understandable.
- [ ] Confirmation is announced.

---

## 21. Development Rules

1. Use semantic HTML first.
2. Prefer native controls.
3. Use ARIA only when necessary.
4. Ensure keyboard accessibility.
5. Maintain visible focus indicators.
6. Associate errors with form controls.
7. Avoid color-only communication.
8. Support reduced motion.
9. Test with screen readers.
10. Include accessibility checks in pull requests.

Accessibility requirements should apply to shared components and feature-specific pages.

---

## 22. Implementation Order

1. Review accessibility requirements.
2. Configure shared accessible components.
3. Implement semantic layouts.
4. Add keyboard navigation.
5. Implement focus management.
6. Improve form accessibility.
7. Improve booking calendar accessibility.
8. Add screen-reader announcements.
9. Verify color contrast.
10. Test responsive accessibility.
11. Perform manual screen-reader testing.
12. Integrate accessibility checks into CI.

---

## 23. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/ui-and-design-system.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/forms-and-validation.md`
- `technical/frontend/booking-workflow.md`
- `technical/frontend/error-handling.md`
- `technical/frontend/testing-strategy.md`
- `technical/frontend/performance-and-optimization.md`