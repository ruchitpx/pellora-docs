# Mobile Accessibility

## 1. Purpose

This document defines accessibility requirements for the Pellora Flutter mobile application.

Pellora should provide an inclusive experience for customers with different abilities, devices, and interaction preferences.

Accessibility should be considered throughout application design and development rather than added after implementation.

The application should support:

- Screen readers.
- Text scaling.
- Keyboard and alternative navigation where applicable.
- Sufficient color contrast.
- Clear labels and instructions.
- Accessible forms.
- Touch-friendly controls.
- Reduced reliance on visual-only information.

**Mobile repository:** `pellora-app`

---

## 2. Accessibility Standards

Pellora should use the following accessibility guidelines:

- WCAG 2.2 Level AA as a design and evaluation reference.
- Android Accessibility guidance.
- Apple accessibility guidance.
- Flutter accessibility best practices.

Native platform behavior should be respected wherever possible.

Accessibility compliance should be evaluated on both Android and iOS.

---

## 3. Accessibility Principles

Follow these principles:

| Principle | Description |
|---|---|
| Perceivable | Information must be available through appropriate sensory alternatives |
| Operable | Controls must be usable through supported interaction methods |
| Understandable | Content and navigation must be clear |
| Robust | Application interfaces should work with assistive technologies |

These principles guide the design of accessible mobile experiences.

---

## 4. Screen Reader Support

Pellora should support:

- TalkBack on Android.
- VoiceOver on iOS.

All interactive elements must have meaningful accessible labels.

Example:

```dart
Semantics(
  label: 'Book appointment',
  button: true,
  child: ElevatedButton(
    onPressed: () {},
    child: const Text('Book Now'),
  ),
)
```

### Requirements

1. Buttons must have meaningful labels.
2. Images must have appropriate descriptions when informative.
3. Decorative images should not create unnecessary announcements.
4. Form fields must have accessible labels.
5. Error messages must be accessible.
6. Status changes should be announced when appropriate.
7. Screen reader navigation order must be logical.

Avoid duplicate announcements caused by unnecessary nested semantic widgets.

---

## 5. Text Scaling

Customers should be able to increase text size using their device accessibility settings.

Avoid fixed text sizes that prevent scaling.

Use Flutter's text theme:

```dart
Text(
  'Choose your service',
  style: Theme.of(context).textTheme.titleLarge,
)
```

Requirements:

- Support larger system text settings.
- Avoid clipping important information.
- Allow layouts to expand vertically.
- Prevent overlapping text.
- Test long labels and translated content.
- Avoid disabling system text scaling without a strong technical reason.

Important booking information must remain readable at larger text sizes.

---

## 6. Color Contrast

Text and interactive elements must have sufficient contrast.

Recommended WCAG 2.2 AA reference ratios:

| Element | Minimum Contrast |
|---|---|
| Normal text | 4.5:1 |
| Large text | 3:1 |
| Important UI components | 3:1 |

Do not communicate important information using color alone.

For example, booking status should include text labels rather than relying only on colored badges.

Example:

```text
Confirmed
Cancelled
Requested
Completed
```

Use color as an additional visual indicator.

---

## 7. Touch Target Sizes

Interactive controls should be easy to activate.

Recommended minimum target size:

- Android: 48 × 48 logical pixels.
- iOS: approximately 44 × 44 points.

Important controls include:

- Buttons.
- Calendar dates.
- Time slots.
- Navigation items.
- Checkboxes.
- Close icons.
- Form controls.

Example:

```dart
IconButton(
  constraints: const BoxConstraints(
    minWidth: 48,
    minHeight: 48,
  ),
  onPressed: () {},
  icon: const Icon(Icons.close),
)
```

Avoid placing interactive elements too close together.

---

## 8. Accessible Forms

Forms are important throughout Pellora.

Examples:

- Registration.
- Login.
- Profile information.
- Address selection.
- Booking details.
- Search and filters.

Requirements:

1. Every input must have a meaningful label.
2. Required fields must be identified.
3. Validation errors must be clearly explained.
4. Error messages must be associated with relevant fields.
5. Input types should match expected data.
6. Keyboard types should be appropriate.
7. Autofill should be supported where useful.
8. Focus order must be logical.

Example:

```dart
TextFormField(
  decoration: const InputDecoration(
    labelText: 'Email address',
    hintText: 'Enter your email address',
  ),
  keyboardType: TextInputType.emailAddress,
  textInputAction: TextInputAction.next,
  validator: (value) {
    if (value == null || value.isEmpty) {
      return 'Email address is required';
    }

    return null;
  },
)
```

Do not communicate form errors using color alone.

---

## 9. Booking Workflow Accessibility

The booking workflow must remain accessible from beginning to end.

Important screens:

- Service selection.
- Provider selection.
- Location selection.
- Date selection.
- Time slot selection.
- Booking review.
- Booking confirmation.
- Booking history.

### Service Selection

Requirements:

- Service names must be readable by screen readers.
- Prices must have clear labels.
- Informative images should have descriptions.
- Selection state must be communicated.

### Provider Selection

Requirements:

- Provider names must be accessible.
- Ratings should have meaningful text descriptions.
- Provider availability should not rely only on color.

### Location Selection

Requirements:

- Each location option must have a clear label.
- Selected options must be announced.
- Additional address fields must be accessible.

### Date Selection

Requirements:

- Dates must be understandable.
- Available and unavailable dates must have clear labels.
- Selected date state must be communicated.
- Navigation between dates must be accessible.

### Time Slot Selection

Requirements:

- Each slot must expose its time.
- Unavailable slots must be identified.
- Selected slot state must be communicated.
- Selection must not depend only on visual highlighting.

### Booking Confirmation

Requirements:

- Confirmation status must be announced.
- Booking reference must be accessible.
- Appointment details must be readable.
- Important next steps must be clearly explained.

---

## 10. Accessible Navigation

Pellora should provide consistent navigation.

Requirements:

- Navigation controls must have meaningful labels.
- Current navigation destination should be identifiable.
- Back navigation should behave consistently.
- Screen reader focus should be managed appropriately.
- Dialogs should have accessible titles.
- Important actions should not depend on gestures alone.

For GoRouter-based navigation, verify that route changes produce sensible screen reader focus behavior.

---

## 11. Images and Icons

Informative images require meaningful descriptions.

Decorative images should be excluded from unnecessary screen reader announcements.

Example:

```dart
Image.network(
  provider.profileImageUrl,
  semanticLabel: 'Profile photo of the service provider',
)
```

For icons:

```dart
IconButton(
  tooltip: 'Open notifications',
  onPressed: () {},
  icon: const Icon(Icons.notifications),
)
```

Do not use ambiguous labels such as:

- Image.
- Icon.
- Button.
- Click here.

Use descriptions that explain the purpose of the element.

---

## 12. Loading and Error Accessibility

Loading and error states must be accessible.

Examples:

- Loading available time slots.
- Booking submission in progress.
- Network connection failure.
- No providers available.
- Booking successfully created.

Use appropriate semantic announcements.

Example:

```dart
Semantics(
  liveRegion: true,
  label: 'Loading available time slots',
  child: const CircularProgressIndicator(),
)
```

For errors:

```dart
Semantics(
  liveRegion: true,
  child: const Text(
    'Unable to load available time slots. Please try again.',
  ),
)
```

Avoid excessive repeated announcements.

---

## 13. Motion and Animation

Animations should not interfere with usability.

Requirements:

- Avoid unnecessary flashing effects.
- Keep transitions understandable.
- Avoid excessive motion.
- Respect reduced-motion preferences where practical.
- Do not communicate important state changes through animation alone.

Provide a clear alternative when motion-based interactions are used.

---

## 14. Localization and Readability

Pellora may support multiple languages in the future.

Accessibility requirements should account for:

- Longer translated labels.
- Different text directions where supported.
- Localized date formats.
- Localized currency formats.
- Readable language-specific typography.
- Correct screen reader pronunciation where possible.

Avoid hardcoding text inside widgets.

Use Flutter localization infrastructure for application strings.

---

## 15. Accessibility Testing

Accessibility testing should be part of normal development.

### Manual Testing

Test with:

- TalkBack on Android.
- VoiceOver on iOS.
- Larger system text.
- Device display scaling.
- High-contrast settings where supported.
- Reduced-motion settings where supported.

### Widget Testing

Flutter provides accessibility guideline checks.

Example:

```dart
testWidgets('booking button meets accessibility guidelines', (
  tester,
) async {
  await tester.pumpWidget(
    const MaterialApp(
      home: Scaffold(
        body: ElevatedButton(
          onPressed: null,
          child: Text('Book appointment'),
        ),
      ),
    ),
  );

  await expectLater(
    tester,
    meetsGuideline(androidTapTargetGuideline),
  );
});
```

Additional checks can include:

- Labeled tap targets.
- Text contrast.
- Semantic structure.
- Logical focus order.

### Integration Testing

Test complete workflows using screen readers and actual devices.

Prioritize the customer booking journey.

---

## 16. Accessibility Checklist

### General UI

- [ ] Meaningful semantic labels.
- [ ] Screen reader support.
- [ ] Logical focus order.
- [ ] Appropriate text scaling.
- [ ] Sufficient color contrast.
- [ ] Touch-friendly controls.
- [ ] No color-only communication.

### Forms

- [ ] Accessible field labels.
- [ ] Clear validation errors.
- [ ] Appropriate keyboard types.
- [ ] Logical focus movement.
- [ ] Required fields identified.

### Booking

- [ ] Accessible service selection.
- [ ] Accessible provider selection.
- [ ] Accessible location selection.
- [ ] Accessible date selection.
- [ ] Accessible time slot selection.
- [ ] Accessible confirmation screen.

### Testing

- [ ] TalkBack tested.
- [ ] VoiceOver tested.
- [ ] Large text tested.
- [ ] Accessibility guidelines tested.
- [ ] Important workflows tested on physical devices.

---

## 17. Related Documentation

- `technical/mobile/README.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/ui-and-design-system.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/testing-strategy.md`
- `technical/frontend/accessibility.md`