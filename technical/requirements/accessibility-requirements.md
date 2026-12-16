# Accessibility Requirements

## 1. Purpose

This document defines accessibility requirements for Pellora.

The goal is to make Pellora usable by people with different abilities, including users with visual, auditory, motor, cognitive, and situational limitations.

Accessibility must be considered throughout the design, development, testing, and maintenance of the platform.

Pellora should aim to follow the Web Content Accessibility Guidelines (WCAG) 2.2 Level AA as its accessibility baseline for web experiences, with applicable mobile accessibility practices incorporated into Flutter applications.

The applicable legal and regulatory accessibility obligations must be reviewed separately.

## 2. Scope

Accessibility requirements cover:

- Angular web application.
- Flutter mobile application.
- Navigation and interaction.
- Forms and validation.
- Service discovery.
- Availability selection.
- Booking workflows.
- Provider dashboards.
- Staff interfaces.
- Administrative interfaces.
- Notifications and feedback.
- Images and media.
- Typography and visual presentation.
- Assistive technology compatibility.
- Accessibility testing.

## 3. Requirement Identification

Accessibility requirements use the identifier format:

`ACC-<CATEGORY>-<NUMBER>`

Examples:

- `ACC-WEB-001`
- `ACC-MOBILE-001`
- `ACC-FORM-001`
- `ACC-BOOK-001`

Each requirement should include:

- Requirement ID.
- Description.
- Priority.
- Status.
- Affected application.
- Acceptance criteria.
- Verification method.

## 4. Accessibility Principles

Pellora should follow these principles:

### 4.1 Perceivable

Users must be able to perceive important information through available sensory channels.

Examples:

- Text alternatives for meaningful images.
- Sufficient color contrast.
- Captions or alternatives for meaningful audio content.
- Clear visual indicators.
- Content that adapts to text scaling.

### 4.2 Operable

Users must be able to interact with the platform using different input methods.

Examples:

- Keyboard navigation.
- Screen reader navigation.
- Touch interaction.
- Visible focus indicators.
- Sufficient target sizes.
- Avoidance of inaccessible gestures.

### 4.3 Understandable

The interface and its behavior should be predictable and clear.

Examples:

- Consistent navigation.
- Understandable labels.
- Clear instructions.
- Helpful validation messages.
- Predictable booking steps.

### 4.4 Robust

Applications should work with supported browsers, devices, and assistive technologies.

Examples:

- Semantic HTML.
- Accessible component structures.
- Correct accessibility labels.
- Compatible focus behavior.
- Platform accessibility APIs.

## 5. General Accessibility Requirements

### ACC-GEN-001 — Accessibility by Design

**Priority:** Must Have  
**Status:** Proposed

Accessibility must be considered during product design and implementation.

Acceptance criteria:

- New features are reviewed for accessibility.
- Common components follow accessibility standards.
- Accessibility issues are recorded and prioritized.
- Accessibility is included in release reviews.
- Visual design does not override accessibility requirements.

### ACC-GEN-002 — Consistent Interface Behavior

**Priority:** Should Have  
**Status:** Proposed

The platform should provide consistent interaction patterns.

Acceptance criteria:

- Navigation remains consistent.
- Similar controls behave similarly.
- Important actions use clear labels.
- Error messages follow consistent patterns.
- Users can predict the result of common actions.

### ACC-GEN-003 — Accessible Language

**Priority:** Must Have  
**Status:** Proposed

User-facing content should use clear and understandable language.

Acceptance criteria:

- Labels are descriptive.
- Instructions avoid unnecessary technical terminology.
- Error messages explain the problem and possible correction.
- Important booking details are presented clearly.
- Abbreviations are explained where necessary.

## 6. Visual Accessibility Requirements

### ACC-VIS-001 — Color Contrast

**Priority:** Must Have  
**Status:** Proposed

Text and interface components must provide sufficient contrast.

Target WCAG 2.2 AA contrast ratios:

| Content Type | Minimum Contrast |
|---|---:|
| Normal text | 4.5:1 |
| Large text | 3:1 |
| Meaningful non-text interface elements | 3:1 |

Acceptance criteria:

- Text contrast is checked against its background.
- Buttons and controls have distinguishable boundaries or indicators.
- Disabled controls follow applicable accessibility guidance.
- Contrast is evaluated in all supported themes.
- Important information is not conveyed by color alone.

### ACC-VIS-002 — Text Resizing

**Priority:** Must Have  
**Status:** Proposed

Users must be able to enlarge text without losing important functionality.

Acceptance criteria:

- Web content supports text resizing up to 200% without loss of information or functionality.
- Layouts adapt to larger text.
- Mobile screens respect platform text scaling.
- Important controls remain visible and usable.
- Text is not clipped unnecessarily.

### ACC-VIS-003 — Responsive Layout

**Priority:** Must Have  
**Status:** Proposed

The interface must adapt to different screen sizes and orientations.

Acceptance criteria:

- Content remains readable on supported screen sizes.
- Horizontal scrolling is avoided for ordinary content where possible.
- Controls remain accessible on smaller screens.
- Dialogs and overlays fit within the viewport.
- Layout changes do not hide important booking information.

### ACC-VIS-004 — Visual Focus Indicators

**Priority:** Must Have  
**Status:** Proposed

Interactive controls must provide visible focus indicators.

Acceptance criteria:

- Keyboard focus is visually distinguishable.
- Focus indicators have sufficient contrast.
- Focus is not hidden behind overlays.
- Focus order follows the logical interaction sequence.
- Focus indicators remain visible across supported themes.

### ACC-VIS-005 — Avoid Color-Only Communication

**Priority:** Must Have  
**Status:** Proposed

The platform must not rely exclusively on color to communicate important states.

Examples:

- Booking status.
- Payment status, when introduced.
- Form validation.
- Availability.
- Notification state.
- Warning and error messages.

Acceptance criteria:

- States include text, icons, or other meaningful indicators.
- Icons have accessible names where necessary.
- Color remains supplementary rather than the only signal.

## 7. Navigation and Interaction Requirements

### ACC-NAV-001 — Keyboard Navigation

**Priority:** Must Have  
**Status:** Proposed

The web application must support keyboard navigation.

Acceptance criteria:

- Interactive elements are keyboard accessible.
- Tab order is logical.
- Users can activate controls using appropriate keyboard commands.
- Focus is not trapped unexpectedly.
- Custom controls provide equivalent keyboard interaction.

### ACC-NAV-002 — Skip Navigation

**Priority:** Should Have  
**Status:** Proposed

The web application should provide a way to bypass repeated navigation content.

Acceptance criteria:

- A skip-to-main-content mechanism is available where appropriate.
- The skip link becomes visible when focused.
- Activating it moves focus to the main content region.
- Repeated navigation does not unnecessarily obstruct keyboard users.

### ACC-NAV-003 — Accessible Focus Management

**Priority:** Must Have  
**Status:** Proposed

Focus must be managed correctly when interface content changes.

Acceptance criteria:

- Dialogs receive appropriate initial focus.
- Focus remains within modal dialogs while open where appropriate.
- Focus returns to the triggering control when a dialog closes.
- Route changes establish a meaningful focus position.
- Dynamic content does not unexpectedly move focus.

### ACC-NAV-004 — Touch Accessibility

**Priority:** Must Have  
**Status:** Proposed

Mobile controls must be usable through touch interaction.

Acceptance criteria:

- Interactive targets have sufficient size and spacing.
- Important actions are not dependent on precise gestures.
- Controls do not require complex multi-finger gestures without alternatives.
- Touch feedback is understandable.
- Small controls do not create accidental activation risks.

WCAG 2.2 target-size requirements should be applied, including the 24 by 24 CSS pixel minimum criterion where applicable, with larger targets preferred for common mobile interactions.

## 8. Screen Reader Requirements

### ACC-SR-001 — Semantic Structure

**Priority:** Must Have  
**Status:** Proposed

The web application must use semantic HTML and accessible component structures.

Acceptance criteria:

- Headings follow a meaningful hierarchy.
- Navigation uses appropriate landmarks.
- Buttons use button semantics.
- Links use link semantics.
- Form controls have accessible labels.
- Tables use appropriate headers and structure.

### ACC-SR-002 — Accessible Names

**Priority:** Must Have  
**Status:** Proposed

Interactive elements must expose meaningful accessible names.

Acceptance criteria:

- Icon-only buttons have accessible labels.
- Form fields have descriptive labels.
- Controls are distinguishable to assistive technology.
- Decorative images are excluded from unnecessary screen reader announcements.
- Meaningful images have appropriate alternatives.

### ACC-SR-003 — Dynamic Content Announcements

**Priority:** Should Have  
**Status:** Proposed

Important dynamic updates should be communicated to assistive technology.

Examples:

- Booking creation success.
- Form validation errors.
- Availability loading results.
- Notification updates.
- Booking cancellation results.

Acceptance criteria:

- Important status changes are announced appropriately.
- Live regions are used carefully.
- Announcements do not overwhelm users.
- Focus is not moved unnecessarily.
- Error summaries are accessible.

### ACC-SR-004 — Screen Reader Compatibility

**Priority:** Must Have  
**Status:** Proposed

The platform should support commonly used screen readers on supported platforms.

Potential test combinations include:

- NVDA with supported desktop browsers.
- VoiceOver with Safari on Apple devices.
- TalkBack with supported Android devices.

Acceptance criteria:

- Important workflows can be completed with screen reader assistance.
- Labels and roles are understandable.
- Form errors are announced.
- Dialogs and navigation are accessible.
- Booking details are presented in a meaningful order.

## 9. Forms and Validation

### ACC-FORM-001 — Accessible Form Labels

**Priority:** Must Have  
**Status:** Proposed

Every form control must have an accessible label.

Acceptance criteria:

- Labels describe the expected input.
- Required fields are identified clearly.
- Placeholder text is not the only label.
- Related controls are grouped appropriately.
- Labels remain available when fields contain values.

### ACC-FORM-002 — Accessible Validation Errors

**Priority:** Must Have  
**Status:** Proposed

Validation errors must be understandable and accessible.

Acceptance criteria:

- Error messages identify the affected field.
- Errors explain how to correct the problem.
- Errors are associated with their relevant controls.
- Error states are not communicated only through color.
- Screen readers can discover validation messages.

### ACC-FORM-003 — Error Summary

**Priority:** Should Have  
**Status:** Proposed

Complex forms should provide an accessible summary of validation errors.

Acceptance criteria:

- The summary identifies all relevant errors.
- Each error links or refers to the affected field where possible.
- Focus can move to the summary after failed submission.
- Users can navigate to individual invalid fields.
- The summary updates when errors are corrected.

### ACC-FORM-004 — Clear Instructions

**Priority:** Should Have  
**Status:** Proposed

Forms should provide clear instructions for expected input.

Acceptance criteria:

- Date and time formats are explained where necessary.
- Phone number expectations are clear.
- Address fields provide understandable guidance.
- Optional and required fields are distinguishable.
- Instructions are available to assistive technologies.

## 10. Booking Workflow Accessibility

### ACC-BOOK-001 — Accessible Booking Steps

**Priority:** Must Have  
**Status:** Proposed

The booking workflow must be understandable and navigable.

Acceptance criteria:

- Booking steps are clearly identified.
- Users can understand their current position.
- Previous and next actions are clearly labeled.
- Required information is communicated.
- Step transitions preserve relevant user input.

### ACC-BOOK-002 — Service Selection

**Priority:** Must Have  
**Status:** Proposed

Customers must be able to browse and select services accessibly.

Acceptance criteria:

- Service names are exposed to screen readers.
- Prices and durations are readable.
- Service images have meaningful alternatives where necessary.
- Selection controls are keyboard and touch accessible.
- Service availability is not communicated only by color.

### ACC-BOOK-003 — Provider Selection

**Priority:** Must Have  
**Status:** Proposed

Customers must be able to select providers using accessible controls.

Acceptance criteria:

- Provider names and relevant details are readable.
- Ratings are presented in text or accessible equivalent form.
- Provider cards have meaningful interaction labels.
- Selection state is communicated.
- Provider information is logically organized.

### ACC-BOOK-004 — Accessible Date and Time Selection

**Priority:** Must Have  
**Status:** Proposed

Availability selection must support assistive technologies and different input methods.

Acceptance criteria:

- Date selection has an accessible alternative to purely visual calendar interaction.
- Available and unavailable slots are distinguishable.
- Selected date and time are clearly announced.
- Timezone context is communicated where necessary.
- Users can navigate available slots using supported keyboard or assistive input.

### ACC-BOOK-005 — Booking Confirmation

**Priority:** Must Have  
**Status:** Proposed

Booking confirmation must clearly communicate the selected appointment details.

Acceptance criteria:

- Service details are presented.
- Provider and staff information is accessible where applicable.
- Appointment date and time are clear.
- Booking location is communicated.
- Price and duration are understandable.
- Confirmation results are announced.

## 11. Notification Accessibility

### ACC-NOTIF-001 — Accessible Notification Content

**Priority:** Should Have  
**Status:** Proposed

Notifications must communicate important information clearly.

Acceptance criteria:

- Notification content uses understandable language.
- Important information is not communicated through color alone.
- Message text is concise.
- Essential booking details remain available in the application.
- Notification actions have meaningful labels.

### ACC-NOTIF-002 — Notification Preferences

**Priority:** Should Have  
**Status:** Proposed

Notification preference controls must be accessible.

Acceptance criteria:

- Preferences have clear labels.
- Toggle states are exposed to assistive technology.
- Users can understand the effect of each setting.
- Controls are keyboard and touch accessible.
- Preference changes provide understandable feedback.

## 12. Media and Content Accessibility

### ACC-MEDIA-001 — Alternative Text

**Priority:** Must Have  
**Status:** Proposed

Meaningful images must have appropriate text alternatives.

Acceptance criteria:

- Provider profile images have suitable alternatives where meaningful.
- Service images have appropriate descriptions where necessary.
- Decorative images use empty alternatives or equivalent treatment.
- Image descriptions avoid unnecessary repetition.
- Complex informative graphics have an accessible text equivalent.

### ACC-MEDIA-002 — Accessible Icons

**Priority:** Must Have  
**Status:** Proposed

Icons used for meaningful actions must expose accessible names.

Acceptance criteria:

- Icon-only controls have descriptive labels.
- Decorative icons are ignored by assistive technology.
- Icons are not the only indication of important state.
- Similar actions use consistent icon and label combinations.

### ACC-MEDIA-003 — Audio and Video Alternatives

**Priority:** Could Have  
**Status:** Proposed

If Pellora introduces meaningful audio or video content, accessible alternatives must be provided.

Acceptance criteria:

- Videos include captions where speech or meaningful audio exists.
- Audio content has text alternatives where appropriate.
- Important visual information is described when necessary.
- Playback controls are accessible.

## 13. Time, Date, and Location Accessibility

### ACC-TIME-001 — Clear Date and Time Presentation

**Priority:** Must Have  
**Status:** Proposed

Dates and times must be presented clearly.

Acceptance criteria:

- Date formats are consistent.
- Ambiguous date representations are avoided.
- Time formats are understandable.
- Relevant timezone information is communicated.
- Appointment times are displayed in the provider or business timezone where appropriate.

Pellora stores timestamps in UTC and displays appointment times using the relevant business timezone, with Asia/Kolkata as the default.

### ACC-TIME-002 — Accessible Calendar Controls

**Priority:** Must Have  
**Status:** Proposed

Calendar controls must be usable without relying exclusively on pointer interaction.

Acceptance criteria:

- Calendar navigation supports keyboard interaction on web.
- Selected dates are announced.
- Disabled dates are distinguishable.
- Calendar controls have accessible names.
- An alternative date-entry mechanism is considered.

### ACC-LOC-001 — Understandable Location Information

**Priority:** Should Have  
**Status:** Proposed

Booking location information must be presented clearly.

Acceptance criteria:

- The booking location type is explicitly identified.
- Address information is readable.
- Location details are not communicated only through a map.
- Customers can understand whether an appointment is at the provider, their home, or an event venue.

Supported booking location types:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

## 14. Angular Web Accessibility

### ACC-WEB-001 — Angular Component Accessibility

**Priority:** Must Have  
**Status:** Proposed

Angular components must provide accessible interaction behavior.

Acceptance criteria:

- Semantic HTML is used where possible.
- Custom controls implement appropriate keyboard behavior.
- Component inputs and outputs do not interfere with accessibility.
- Focus handling is tested.
- Dynamic updates are accessible.

### ACC-WEB-002 — Accessible Routing

**Priority:** Should Have  
**Status:** Proposed

Angular navigation should communicate route changes appropriately.

Acceptance criteria:

- Page titles identify the current view.
- Route changes provide meaningful focus behavior.
- Navigation state is communicated.
- Browser back and forward navigation remain usable.
- Deep-linked pages are accessible.

### ACC-WEB-003 — Accessible Tables and Lists

**Priority:** Should Have  
**Status:** Proposed

Data-heavy provider and administrative screens must present information accessibly.

Acceptance criteria:

- Tables use appropriate headers.
- Row and column relationships are clear.
- Sorting state is communicated.
- Pagination controls are accessible.
- Complex data is not presented only through visual positioning.

## 15. Flutter Mobile Accessibility

### ACC-MOBILE-001 — Screen Reader Support

**Priority:** Must Have  
**Status:** Proposed

Flutter screens must expose meaningful content to platform screen readers.

Acceptance criteria:

- Important controls have semantic labels.
- Decorative elements do not create unnecessary announcements.
- Reading order is logical.
- Selection and disabled states are communicated.
- Important dynamic updates are announced appropriately.

### ACC-MOBILE-002 — Text Scaling

**Priority:** Must Have  
**Status:** Proposed

Flutter layouts must respect platform text scaling.

Acceptance criteria:

- Text can scale using device accessibility settings.
- Layouts adapt to larger text.
- Buttons remain usable.
- Important content is not clipped.
- Scrolling remains available where required.

### ACC-MOBILE-003 — Touch Target Accessibility

**Priority:** Must Have  
**Status:** Proposed

Mobile interactive controls must have sufficiently large touch targets.

Acceptance criteria:

- Buttons and icons are comfortably tappable.
- Important actions are not placed too close together.
- Controls remain usable with reduced motor precision.
- Platform accessibility guidance is followed.

### ACC-MOBILE-004 — Platform Accessibility Features

**Priority:** Should Have  
**Status:** Proposed

The Flutter application should respect relevant device accessibility settings.

Potential settings include:

- Larger text.
- Screen reader.
- High contrast preferences where supported.
- Reduced motion.
- Bold text.
- Platform display scaling.

Acceptance criteria:

- Application behavior is tested with relevant accessibility settings.
- Important functionality remains available.
- Animations do not obstruct essential tasks.
- Layouts adapt appropriately.

## 16. Motion and Animation Requirements

### ACC-MOTION-001 — Reduced Motion

**Priority:** Should Have  
**Status:** Proposed

The platform should respect reduced-motion preferences where supported.

Acceptance criteria:

- Non-essential animation can be reduced or disabled.
- Important content does not depend on animation.
- Motion does not flash excessively.
- Loading indicators do not create unnecessary visual distraction.

### ACC-MOTION-002 — Avoid Harmful Flashing

**Priority:** Must Have  
**Status:** Proposed

The platform must avoid content that could trigger photosensitive reactions.

Acceptance criteria:

- Rapid flashing is avoided.
- Animated content follows applicable accessibility guidance.
- Auto-playing animations do not obstruct important content.
- Motion is not required to understand essential information.

## 17. Accessibility Testing Requirements

### 17.1 Automated Testing

Automated accessibility checks should be integrated where appropriate.

Potential tools include:

- axe-based accessibility testing.
- Browser accessibility inspection.
- Angular component accessibility tests.
- Flutter widget accessibility tests.
- CI accessibility checks for selected workflows.

Acceptance criteria:

- Automated checks cover important interfaces.
- Critical violations are investigated.
- Automated results are not treated as complete accessibility certification.

### 17.2 Manual Testing

Manual testing must complement automated checks.

Testing should include:

- Keyboard-only navigation.
- Screen reader navigation.
- Text resizing.
- High contrast or relevant display settings.
- Reduced motion.
- Mobile touch interaction.
- Form validation.
- Booking workflow completion.

### 17.3 Assistive Technology Testing

Representative combinations should be tested.

| Platform | Assistive Technology |
|---|---|
| Windows web | NVDA |
| macOS and iOS | VoiceOver |
| Android | TalkBack |
| Browser keyboard navigation | Keyboard only |

Exact supported browser and device combinations should be defined in compatibility requirements.

### 17.4 User Testing

Where feasible, accessibility reviews should involve people with different accessibility needs.

Acceptance criteria:

- Feedback is recorded.
- Critical barriers are prioritized.
- Improvements are verified.
- Accessibility issues are included in product quality reviews.

## 18. Accessibility Acceptance Criteria

Accessibility readiness requires:

- Important workflows can be completed using keyboard navigation.
- Screen reader labels and reading order are meaningful.
- Text and interface contrast meet applicable requirements.
- Text resizing does not break core functionality.
- Forms provide accessible labels and errors.
- Booking date and time selection is accessible.
- Booking statuses are not communicated by color alone.
- Angular components provide appropriate semantics.
- Flutter screens respect relevant platform accessibility features.
- Important images have appropriate alternatives.
- Focus behavior is predictable.
- Automated and manual accessibility testing is performed.
- Critical accessibility issues are resolved before release.

## 19. Open Accessibility Decisions

| Decision | Current Status |
|---|---|
| Formal accessibility conformance target | WCAG 2.2 AA proposed |
| Applicable legal obligations | Requires review |
| Supported browser combinations | Defined separately |
| Supported screen readers | Requires compatibility planning |
| Accessibility testing tools | Not finalized |
| Accessibility audit frequency | Not finalized |
| Multilingual accessibility | Requires product planning |
| Reduced-motion behavior | Requires implementation review |
| Accessible calendar implementation | Not finalized |
| Accessibility user testing process | Not finalized |
| Mobile accessibility test devices | Not finalized |

## 20. Related Documentation

- `technical/requirements/non-functional-requirements.md`
- `technical/requirements/customer-requirements.md`
- `technical/requirements/provider-requirements.md`
- `technical/requirements/staff-requirements.md`
- `technical/requirements/booking-requirements.md`
- `technical/frontend/accessibility.md`
- `technical/frontend/ui-and-design-system.md`
- `technical/frontend/forms-and-validation.md`
- `technical/frontend/booking-workflow.md`
- `technical/mobile/accessibility.md`
- `technical/mobile/booking-workflow.md`
- `technical/testing/accessibility-testing.md`
- `technical/testing/compatibility-testing.md`
- `technical/testing/user-acceptance-testing.md`

## 21. Requirement Status Summary

Accessibility is a core quality requirement for Pellora's customer-facing and operational interfaces.

The initial focus should be on navigation, forms, provider and service discovery, availability selection, booking creation, and booking management.

Accessibility must be evaluated continuously rather than treated as a final visual review.

The proposed WCAG 2.2 Level AA baseline is a design and testing target, not a claim of formal certification or legal compliance.