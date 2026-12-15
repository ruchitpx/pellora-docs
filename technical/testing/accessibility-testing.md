# Pellora Accessibility Testing

## 1. Purpose

This document defines the accessibility testing strategy for Pellora.

Accessibility testing verifies that customers, providers, staff, and administrators can use Pellora regardless of their physical abilities, sensory abilities, or interaction preferences.

The objectives are to:

- Identify accessibility barriers.
- Support keyboard navigation.
- Ensure compatibility with screen readers.
- Improve visual readability.
- Validate accessible forms and interactions.
- Support users with different device and input requirements.
- Maintain accessibility across web and mobile applications.

Accessibility should be considered throughout design, development, and testing rather than treated as a final verification step.

---

## 2. Accessibility Scope

Accessibility testing covers all user-facing Pellora applications.

| Application | Accessibility Testing Focus |
|---|---|
| Angular frontend | Web accessibility and keyboard navigation |
| Flutter mobile | Screen readers, touch targets, and semantics |
| Backend API | Accessible validation and meaningful error responses |
| Design system | Accessible colors, typography, components, and interactions |
| Booking workflow | Accessible service selection, forms, calendars, and confirmation |
| Provider dashboard | Accessible scheduling and management interfaces |

The backend does not directly determine visual accessibility, but its response structures must support understandable validation and error handling.

---

## 3. Accessibility Standards

Pellora should use the following standards and guidance as its accessibility baseline.

### 3.1 WCAG

The primary reference is:

**Web Content Accessibility Guidelines (WCAG) 2.2 Level AA**

WCAG organizes accessibility requirements into four principles:

1. Perceivable.
2. Operable.
3. Understandable.
4. Robust.

### 3.2 WAI-ARIA

Use WAI-ARIA when native HTML semantics are insufficient.

Prefer semantic HTML elements before adding custom ARIA attributes.

### 3.3 Mobile Accessibility

Follow accessibility guidance provided by:

- Android Accessibility.
- Apple Accessibility.
- Flutter accessibility documentation.

### 3.4 Compliance Considerations

Accessibility testing against WCAG is a technical quality practice. It does not automatically establish legal compliance.

Applicable accessibility requirements should be reviewed based on Pellora's operating jurisdictions and legal obligations.

---

## 4. Accessibility Testing Principles

### 4.1 Accessibility by Default

Use accessible components and patterns from the beginning.

### 4.2 Semantic Structure

Use appropriate headings, landmarks, labels, buttons, and form controls.

### 4.3 Keyboard Accessibility

All essential web functionality should be usable without a mouse.

### 4.4 Screen Reader Compatibility

Users should be able to understand the interface through assistive technologies.

### 4.5 Clear Feedback

Errors, loading states, successful actions, and status changes should be communicated clearly.

### 4.6 Consistent Interactions

Similar controls should behave consistently across the application.

### 4.7 Multiple Testing Methods

Automated tools are useful but cannot detect every accessibility problem.

Combine automated checks, manual testing, and assistive technology testing.

---

## 5. Accessibility Testing Architecture

```mermaid id="z4xv6d"
flowchart TD
    A["Accessibility Testing"] --> B["Automated Testing"]
    A --> C["Manual Testing"]
    A --> D["Assistive Technology Testing"]

    B --> E["Accessibility Rules"]
    C --> F["Keyboard and Visual Checks"]
    D --> G["Screen Reader Validation"]

    E --> H["Accessibility Findings"]
    F --> H
    G --> H

    H --> I["Fix and Retest"]
```

---

## 6. Web Accessibility Testing

Angular frontend accessibility testing should cover every major user journey.

### 6.1 Semantic HTML

Verify that:

- Pages have meaningful headings.
- Heading levels follow a logical structure.
- Buttons use button elements.
- Navigation uses appropriate navigation landmarks.
- Forms use proper labels.
- Lists use semantic list elements.
- Tables use appropriate table markup.
- Links describe their destinations.

Avoid using generic elements such as `div` for interactive controls when semantic HTML elements are available.

### 6.2 Page Structure

Each page should provide:

- A meaningful page title.
- A clear main heading.
- Logical content sections.
- Consistent navigation.
- Appropriate landmarks.

### 6.3 Keyboard Navigation

Verify that users can:

- Navigate through interactive elements using Tab.
- Move backward using Shift + Tab.
- Activate buttons using the keyboard.
- Operate supported menus.
- Use forms without a mouse.
- Navigate dialogs.
- Close dialogs using supported keyboard interactions.
- Identify the current focus location.

Keyboard focus should never disappear unexpectedly.

### 6.4 Focus Management

Test:

- Visible focus indicators.
- Logical focus order.
- Focus movement after navigation.
- Focus restoration after closing dialogs.
- Focus placement after form errors.
- Focus behavior in dynamic interfaces.

Avoid keyboard traps.

### 6.5 Color and Contrast

Verify sufficient contrast between:

- Text and background.
- Buttons and surrounding content.
- Form borders and backgrounds.
- Focus indicators and surrounding elements.
- Icons and backgrounds.

WCAG 2.2 AA contrast reference:

| Element | Minimum Contrast |
|---|---:|
| Normal text | 4.5:1 |
| Large text | 3:1 |
| Essential UI components and graphical objects | 3:1 |

Do not communicate information using color alone.

For example, booking statuses should include readable text in addition to color indicators.

### 6.6 Text and Typography

Verify:

- Text remains readable when enlarged.
- Content supports browser zoom.
- Text spacing adjustments do not break layouts.
- Important information is not clipped.
- Line length and spacing remain comfortable.
- Responsive layouts support different screen sizes.

### 6.7 Images and Icons

Verify:

- Meaningful images have appropriate alternative text.
- Decorative images are ignored by assistive technologies.
- Icon-only buttons have accessible names.
- Complex images have suitable textual descriptions.

Avoid repeating redundant descriptions.

---

## 7. Angular Accessibility Testing

Angular provides features that help build accessible interfaces.

### 7.1 Angular CDK

Consider Angular CDK accessibility utilities for:

- Focus management.
- Focus monitoring.
- Keyboard interaction.
- Accessible overlays.
- Live announcements.

### 7.2 Angular Material

If Angular Material is used, verify component accessibility and adapt components where necessary.

Do not assume that using a component library automatically makes the complete application accessible.

### 7.3 Form Accessibility

Reactive Forms should provide:

- Visible field labels.
- Required-field indicators.
- Associated validation messages.
- Clear error descriptions.
- Appropriate input types.
- Logical keyboard navigation.

Example:

```html
<label for="customer-email">
  Email address
</label>

<input
  id="customer-email"
  type="email"
  formControlName="email"
  aria-describedby="email-error"
/>

<div
  id="email-error"
  role="alert"
>
  Please enter a valid email address.
</div>
```

The example assumes the validation message is relevant and visible when the field contains an error.

Avoid announcing every form update unnecessarily.

### 7.4 Dynamic Content

Test accessible announcements for:

- Successful booking creation.
- Booking cancellation.
- Form submission errors.
- Availability updates.
- Loading completion.
- Important status changes.

Use live regions carefully to avoid excessive screen reader announcements.

---

## 8. Booking Workflow Accessibility

The booking workflow is one of Pellora's most important accessibility testing areas.

### 8.1 Service Selection

Verify:

- Service names are understandable.
- Prices are readable.
- Durations are clearly presented.
- Selection controls are keyboard accessible.
- Selected states are communicated.
- Images have appropriate alternative text.

### 8.2 Provider Selection

Verify:

- Provider names are accessible.
- Ratings are not communicated through stars alone.
- Location details are understandable.
- Selection controls have accessible names.
- Provider information is logically structured.

### 8.3 Booking Location

Pellora supports:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Verify that location choices:

- Have clear labels.
- Are keyboard accessible.
- Communicate selection state.
- Display relevant fields when selected.
- Explain required address information.

### 8.4 Date Selection

Calendar interfaces should support:

- Keyboard navigation.
- Screen reader announcements.
- Clear month and year information.
- Accessible date labels.
- Disabled-date communication.
- Selected-date communication.

Do not rely on visual highlighting alone.

### 8.5 Time Selection

Verify:

- Available slots have clear labels.
- Unavailable slots are communicated.
- Selected time is identifiable.
- Time information is understandable.
- The business timezone is communicated where necessary.

### 8.6 Booking Confirmation

After booking submission:

- Announce success.
- Display booking details.
- Clearly communicate booking status.
- Provide accessible next actions.
- Ensure users can reach the confirmation information without searching the page.

---

## 9. Provider Dashboard Accessibility

Provider interfaces should support accessible daily operations.

Test:

- Dashboard navigation.
- Booking lists.
- Calendar views.
- Service management forms.
- Staff management.
- Availability configuration.
- Booking status updates.

### Calendar Accessibility

Calendar interfaces can be difficult for keyboard and screen reader users.

Provide alternatives such as:

- Accessible appointment lists.
- Date-based navigation.
- Clear time labels.
- Textual booking summaries.
- Keyboard-operable controls.

Do not make a visual calendar the only way to access scheduling information.

---

## 10. Mobile Accessibility Testing

Flutter applications should be tested with native assistive technologies.

### 10.1 Screen Readers

Test with:

- TalkBack on Android.
- VoiceOver on iOS.

Verify:

- Meaningful labels.
- Correct reading order.
- Appropriate control roles.
- Selected and disabled states.
- Form validation announcements.
- Navigation announcements.

### 10.2 Touch Targets

Ensure interactive controls have sufficiently large touch areas.

WCAG 2.2 AA includes a minimum target-size criterion of 24 by 24 CSS pixels, subject to its exceptions.

For mobile usability, a larger target is generally preferable.

Android and iOS platform guidance should also be considered.

### 10.3 Text Scaling

Test:

- Larger system text.
- Display scaling.
- Dynamic content.
- Responsive layouts.
- Long translated or user-generated text.

Content should not become inaccessible when text size increases.

### 10.4 Flutter Semantics

Flutter provides a semantics system for assistive technologies.

Example:

```dart
Semantics(
  label: 'Confirm booking',
  button: true,
  child: ElevatedButton(
    onPressed: () {
      // Handle booking confirmation.
    },
    child: const Text('Confirm'),
  ),
)
```

Use explicit semantics when the default widget semantics are insufficient.

Avoid redundant labels or conflicting semantic information.

### 10.5 Mobile Forms

Verify:

- Appropriate keyboard types.
- Clear labels.
- Validation messages.
- Focus movement.
- Error announcements.
- Logical field order.
- Accessible submit buttons.

### 10.6 Mobile Navigation

Verify:

- Navigation controls have meaningful labels.
- Current navigation state is communicated.
- Dialogs are accessible.
- Back navigation behaves predictably.
- Important actions are not gesture-only.

---

## 11. Backend and API Accessibility Considerations

Although the backend does not render the interface, API behavior affects accessibility.

Verify that:

- Validation errors identify relevant fields.
- Error responses are understandable.
- Status values are documented.
- API responses provide sufficient information for accessible labels.
- Pagination provides usable navigation metadata.
- Important state changes can be communicated to users.

Avoid requiring frontend applications to infer critical business information from undocumented response structures.

---

## 12. Automated Accessibility Testing

Automated accessibility tools can detect common problems.

Recommended tools include:

| Tool | Purpose |
|---|---|
| axe-core | Automated web accessibility checks |
| Playwright | Browser automation |
| Lighthouse | Accessibility audits |
| Angular CDK | Accessibility utilities |
| Flutter Semantics tests | Mobile semantic validation |
| Flutter Accessibility Guideline API | Automated guideline checks |

### 12.1 Playwright with axe-core

Install the required packages:

```bash
npm install --save-dev @axe-core/playwright
```

Example:

```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('service page has no detected accessibility violations', async ({
  page,
}) => {
  await page.goto('/services');

  const accessibilityScan = await new AxeBuilder({
    page,
  }).analyze();

  expect(accessibilityScan.violations).toEqual([]);
});
```

This example checks the current page for accessibility violations detectable by axe-core.

It does not establish complete WCAG conformance.

### 12.2 Lighthouse

Use Lighthouse to evaluate representative pages.

Review:

- Accessibility findings.
- Performance findings.
- Best-practice findings.
- Relevant recommendations.

### 12.3 Flutter Accessibility Guideline Testing

Flutter supports accessibility guideline checks in widget tests.

Example:

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('basic accessibility guideline check', (tester) async {
    await tester.pumpWidget(
      const MaterialApp(
        home: Scaffold(
          body: Text('Pellora'),
        ),
      ),
    );

    final handle = tester.ensureSemantics();

    await expectLater(
      tester,
      meetsGuideline(androidTapTargetGuideline),
    );

    handle.dispose();
  });
}
```

Additional checks can be added for labels and text contrast where appropriate.

---

## 13. Manual Accessibility Testing

Manual testing is essential because automated tools cannot understand every usability problem.

### 13.1 Keyboard-Only Testing

Complete important workflows without using a mouse.

Test:

- Registration.
- Login.
- Service discovery.
- Provider selection.
- Booking creation.
- Booking cancellation.
- Provider dashboard operations.

### 13.2 Screen Reader Testing

Use actual assistive technologies to evaluate:

- Reading order.
- Labels.
- Headings.
- Form errors.
- Dialogs.
- Dynamic content.
- Status announcements.

### 13.3 Visual Testing

Review:

- Contrast.
- Zoom.
- Text resizing.
- Focus indicators.
- Layout behavior.
- Color-independent communication.

### 13.4 Cognitive Accessibility

Evaluate:

- Clear instructions.
- Predictable navigation.
- Consistent labels.
- Understandable error messages.
- Avoidance of unnecessary complexity.
- Confirmation before consequential actions.

---

## 14. Accessibility Testing Across Browsers and Devices

Test accessibility across representative environments.

### Web

- Chrome.
- Firefox.
- Safari.
- Edge.

### Mobile

- Android devices.
- iOS devices.
- Different screen sizes.
- Different text scaling settings.

The exact browser and device matrix should reflect the supported Pellora user base.

---

## 15. Accessibility Defect Prioritization

Accessibility defects should be prioritized based on their impact.

| Severity | Example |
|---|---|
| Critical | A user cannot complete booking using assistive technology |
| High | Important controls are inaccessible through keyboard navigation |
| Medium | Form errors are difficult to identify |
| Low | Minor accessibility labeling or presentation inconsistency |

Severity should also consider:

- Number of affected users.
- Workflow importance.
- Availability of alternatives.
- Whether a task can be completed independently.

---

## 16. Accessibility Testing in CI/CD

Automated accessibility checks should be included in frontend validation.

Suggested workflow:

```mermaid id="j3p5za"
flowchart TD
    A["Pull Request"] --> B["Frontend Tests"]
    B --> C["Start Application"]
    C --> D["Run Playwright Tests"]
    D --> E["Run axe-core Checks"]
    E --> F["Generate Reports"]
    F --> G["Review Findings"]
```

CI should:

- Run automated accessibility checks on critical pages.
- Report violations.
- Preserve test artifacts.
- Track known exceptions.
- Prevent new serious violations where practical.

Manual testing remains necessary before major releases and when important workflows change.

---

## 17. Accessibility Test Reporting

Accessibility reports should contain:

- Page or screen name.
- Application platform.
- Browser or device.
- Assistive technology used.
- Testing method.
- Accessibility criterion.
- Defect description.
- Reproduction steps.
- Severity.
- Recommended correction.
- Verification status.

Avoid recording unnecessary personal or sensitive user information during accessibility testing.

---

## 18. Accessibility Testing Checklist

### General

- [ ] WCAG 2.2 AA is used as the target baseline.
- [ ] Semantic structures are implemented.
- [ ] Text is readable.
- [ ] Color contrast is sufficient.
- [ ] Information is not communicated through color alone.
- [ ] Interactive elements have accessible names.

### Web

- [ ] Keyboard navigation works.
- [ ] Focus indicators are visible.
- [ ] Focus order is logical.
- [ ] Forms have accessible labels.
- [ ] Validation errors are understandable.
- [ ] Dialogs manage focus correctly.
- [ ] Screen readers can interpret page content.
- [ ] Browser zoom does not break important workflows.

### Booking Workflow

- [ ] Service selection is accessible.
- [ ] Provider selection is accessible.
- [ ] Booking location choices are accessible.
- [ ] Date selection is accessible.
- [ ] Time selection is accessible.
- [ ] Booking confirmation is announced.
- [ ] Booking status is understandable.

### Provider Dashboard

- [ ] Dashboard navigation is accessible.
- [ ] Booking lists are accessible.
- [ ] Calendar information has a textual alternative.
- [ ] Management forms are accessible.
- [ ] Status actions are keyboard operable.

### Mobile

- [ ] TalkBack is tested.
- [ ] VoiceOver is tested.
- [ ] Touch targets are sufficiently large.
- [ ] Text scaling is supported.
- [ ] Flutter semantics are meaningful.
- [ ] Forms are accessible.
- [ ] Navigation is accessible.

### Automation

- [ ] axe-core checks are configured.
- [ ] Lighthouse audits are performed.
- [ ] Flutter accessibility tests are configured.
- [ ] Accessibility checks run in CI.
- [ ] Manual testing is performed.
- [ ] Findings are tracked and retested.

---

## 19. Related Documentation

- [Testing Overview](README.md)
- [Testing Strategy](testing-strategy.md)
- [Testing Standards](testing-standards.md)
- [Test Organization](test-organization.md)
- [Test Data Management](test-data-management.md)
- [Test Automation](test-automation.md)
- [Regression Testing](regression-testing.md)
- [End-to-End Testing](end-to-end-testing.md)
- [API Testing](api-testing.md)
- [Performance Testing](performance-testing.md)
- [Compatibility Testing](compatibility-testing.md)
- [User Acceptance Testing](user-acceptance-testing.md)
- [Bug Reporting and Defect Management](bug-reporting-and-defect-management.md)
- [Release Quality Assurance](release-quality-assurance.md)
- [Testing Checklist](testing-checklist.md)
- [Frontend Accessibility](../frontend/accessibility.md)
- [Mobile Accessibility](../mobile/accessibility.md)
- [Frontend UI and Design System](../frontend/ui-and-design-system.md)
- [Security Testing](../security/security-testing.md)

---

## 20. Maintenance

Review this document whenever:

- New application screens are introduced.
- Booking workflows change.
- New interactive components are added.
- The design system changes.
- Mobile navigation changes.
- Accessibility standards evolve.
- New supported devices or browsers are introduced.
- Accessibility defects are identified.

Accessibility is an ongoing product quality responsibility. Pellora should continuously improve its interfaces so customers and providers can complete essential tasks independently and confidently.