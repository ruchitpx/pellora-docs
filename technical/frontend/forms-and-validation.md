# Frontend Forms and Validation

## 1. Purpose

This document defines the form architecture and validation standards for the Pellora Angular application.

Forms are used throughout Pellora for:

- User registration and login.
- Customer profile management.
- Business registration and configuration.
- Service creation and editing.
- Staff management.
- Working hours and availability.
- Booking creation and rescheduling.
- Reviews and feedback.
- Administrative operations.

The objective is to provide consistent, accessible, secure, and maintainable forms.

---

## 2. Technology

| Technology | Purpose |
|---|---|
| Angular Reactive Forms | Form management |
| FormControl | Individual form fields |
| FormGroup | Group related fields |
| FormArray | Dynamic form fields |
| Validators | Built-in validation |
| Custom Validators | Business-specific validation |
| TypeScript | Form models and types |
| RxJS | Asynchronous validation and form events |

Use Angular Reactive Forms as the standard approach.

Avoid mixing template-driven and reactive forms within the same feature without a clear reason.

---

## 3. Form Architecture

Organize forms inside their respective features.

```text
src/app/features/
├── auth/
│   └── components/
│       ├── login-form/
│       └── registration-form/
│
├── businesses/
│   └── components/
│       ├── business-form/
│       └── location-form/
│
├── services/
│   └── components/
│       └── service-form/
│
├── bookings/
│   └── components/
│       └── booking-form/
│
├── availability/
│   └── components/
│       ├── working-hours-form/
│       └── time-off-form/
│
└── profile/
    └── components/
        └── profile-form/
```

Keep form construction, validation, submission, and presentation logically separated.

---

## 4. Reactive Forms

Use Reactive Forms to define form structure in TypeScript.

Example:

```typescript
import { Component, inject } from '@angular/core';
import {
  FormBuilder,
  Validators,
  ReactiveFormsModule
} from '@angular/forms';

@Component({
  selector: 'app-login-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: './login-form.component.html'
})
export class LoginFormComponent {
  private readonly fb = inject(FormBuilder);

  readonly loginForm = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', Validators.required]
  });

  submit(): void {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    const payload = this.loginForm.getRawValue();

    // Submit through the authentication service.
  }
}
```

The form component should delegate API operations to a feature service.

---

## 5. Validation Strategy

Validation should happen at multiple levels.

### Frontend Validation

Provides immediate feedback and improves user experience.

Examples:

- Required fields.
- Email format.
- Password length.
- Phone number format.
- Minimum and maximum values.
- Date selection.
- Field dependencies.

### Backend Validation

Provides authoritative validation and protects application data.

Examples:

- Duplicate email addresses.
- User permissions.
- Business ownership.
- Service availability.
- Booking conflicts.
- Pricing rules.
- Business operating hours.

Frontend validation must never replace backend validation.

---

## 6. Common Validation Rules

| Field | Validation |
|---|---|
| First name | Required, maximum length |
| Last name | Required, maximum length |
| Email | Required, valid email format |
| Phone | Valid format according to supported country rules |
| Password | Required, minimum length, backend password policy |
| Business name | Required, maximum length |
| Service name | Required, maximum length |
| Price | Non-negative, supported precision |
| Duration | Positive integer within supported limits |
| Booking date | Valid date, permitted booking window |
| Booking time | Valid time and available slot |
| Review rating | Allowed rating range |
| Description | Maximum length |

The backend must define the authoritative limits.

---

## 7. Built-in Validators

Use Angular validators wherever possible.

Example:

```typescript
this.fb.nonNullable.group({
  name: [
    '',
    [
      Validators.required,
      Validators.minLength(2),
      Validators.maxLength(100)
    ]
  ],
  email: [
    '',
    [
      Validators.required,
      Validators.email
    ]
  ],
  price: [
    0,
    [
      Validators.required,
      Validators.min(0)
    ]
  ]
});
```

Avoid duplicating custom validation logic when a built-in validator already meets the requirement.

---

## 8. Custom Validators

Create custom validators for application-specific rules.

Examples:

- Password confirmation.
- End time after start time.
- Minimum booking notice.
- Valid service duration.
- Date range validation.
- Business-specific form constraints.

Example password confirmation validator:

```typescript
import {
  AbstractControl,
  ValidationErrors,
  ValidatorFn
} from '@angular/forms';

export const passwordMatchValidator: ValidatorFn = (
  control: AbstractControl
): ValidationErrors | null => {
  const password = control.get('password')?.value;
  const confirmPassword = control.get('confirmPassword')?.value;

  if (!password || !confirmPassword) {
    return null;
  }

  return password === confirmPassword
    ? null
    : { passwordMismatch: true };
};
```

Attach group-level validators to the appropriate FormGroup.

---

## 9. Form Error Messages

Display validation errors clearly.

Recommended messages:

| Validation | Message |
|---|---|
| Required | This field is required. |
| Invalid email | Enter a valid email address. |
| Minimum length | Enter the minimum required characters. |
| Maximum length | The value is too long. |
| Invalid phone | Enter a valid phone number. |
| Password mismatch | Passwords do not match. |
| Invalid price | Enter a valid non-negative price. |
| Invalid date | Select a valid date. |

Show errors when:

- The field has been touched.
- The field has been modified and validation has run.
- The user attempts to submit an invalid form.

Avoid showing every validation error immediately when a page first loads.

---

## 10. Reusable Form Components

Create shared form controls for repeated UI patterns.

Examples:

```text
shared/components/forms/
├── form-field/
├── text-input/
├── email-input/
├── phone-input/
├── password-input/
├── select-input/
├── date-picker/
├── time-picker/
├── textarea/
└── file-upload/
```

Reusable components should support:

- Labels.
- Required indicators.
- Error messages.
- Disabled state.
- Accessibility attributes.
- Consistent styling.

Do not create a reusable component for every individual input if it adds unnecessary complexity.

---

## 11. Form Submission

Follow a consistent submission lifecycle:

1. Validate the form.
2. Mark invalid fields as touched.
3. Prevent duplicate submissions.
4. Set the submitting state.
5. Send the request through the feature service.
6. Handle success.
7. Handle backend validation errors.
8. Reset or preserve form data as appropriate.
9. Clear the submitting state.

Example:

```typescript
isSubmitting = false;

submit(): void {
  if (this.loginForm.invalid || this.isSubmitting) {
    this.loginForm.markAllAsTouched();
    return;
  }

  this.isSubmitting = true;

  const payload = this.loginForm.getRawValue();

  // Call the authentication service.
  // Handle success and errors.
  // Set isSubmitting to false when finished.
}
```

For asynchronous operations, prefer RxJS or Signals to manage submission state consistently.

---

## 12. Backend Validation Errors

Django REST Framework may return field-level validation errors.

Example:

```json
{
  "email": [
    "A user with this email already exists."
  ],
  "password": [
    "This password is too common."
  ]
}
```

Map backend errors to Angular form controls.

Example:

```typescript
applyServerErrors(
  errors: Record<string, string[]>
): void {
  Object.entries(errors).forEach(([field, messages]) => {
    const control = this.loginForm.get(field);

    if (control) {
      control.setErrors({
        ...control.errors,
        server: messages.join(' ')
      });
    }
  });
}
```

Adapt this example to the actual API error response format.

For errors that do not belong to a specific field, display a form-level message.

---

## 13. Dynamic Forms

Use `FormArray` when users can add or remove repeated fields.

Examples:

- Business locations.
- Staff working hours.
- Service options.
- Event venue details.
- Multiple contact numbers.

Example:

```typescript
import { FormArray, FormBuilder, Validators } from '@angular/forms';
import { inject } from '@angular/core';

export class WorkingHoursFormComponent {
  private readonly fb = inject(FormBuilder);

  readonly form = this.fb.group({
    schedules: this.fb.array([
      this.createSchedule()
    ])
  });

  get schedules(): FormArray {
    return this.form.get('schedules') as FormArray;
  }

  createSchedule() {
    return this.fb.group({
      dayOfWeek: [1, Validators.required],
      startTime: ['09:00', Validators.required],
      endTime: ['18:00', Validators.required]
    });
  }

  addSchedule(): void {
    this.schedules.push(this.createSchedule());
  }

  removeSchedule(index: number): void {
    this.schedules.removeAt(index);
  }
}
```

Validate overlapping working-hour ranges and invalid time ranges on the backend as well.

---

## 14. Booking Form Validation

Booking forms require additional validation.

Validate the following:

- Business selection.
- Service selection.
- Staff selection when required.
- Booking location.
- Booking date.
- Booking time.
- Customer details.
- Required address or venue details.

### Booking Location Rules

Pellora supports:

| Location type | Meaning |
|---|---|
| `at_provider` | Customer visits provider location |
| `at_customer_home` | Provider visits customer |
| `at_event_venue` | Service takes place at an event venue |

Show additional address fields when the selected location requires them.

### Availability Validation

The frontend may validate that a selected slot appears available.

However, the backend must revalidate availability during booking creation.

A slot can become unavailable after the customer selects it.

Handle booking conflicts without losing all previously entered information.

---

## 15. Date and Time Validation

Pellora must support business-specific timezones.

Follow these rules:

- Use date-only values for booking dates where appropriate.
- Use consistent time formats.
- Display times in the business timezone.
- Validate that the selected date is within the booking window.
- Validate that the selected time is offered by the backend.
- Do not assume the browser timezone is the business timezone.

The backend is responsible for authoritative scheduling rules.

---

## 16. File Upload Forms

File upload forms may be used for:

- Business logos.
- Business gallery images.
- Provider profile images.
- Service images.
- Supporting documents where required.

Frontend validation should check:

- Allowed file extensions.
- MIME type.
- Maximum file size.
- Number of files.
- Image dimensions where applicable.

The backend must independently validate file content and permissions.

Use `FormData` when submitting multipart uploads.

---

## 17. Accessibility

All forms must support accessible interaction.

Requirements:

- Every input has an associated label.
- Required fields are identified.
- Error messages are associated with inputs.
- Keyboard navigation works.
- Focus states are visible.
- Form controls have accessible names.
- Color is not the only way errors are communicated.
- Dynamic validation messages are announced appropriately.
- Submission status is communicated to assistive technologies.

Use appropriate HTML form elements instead of custom interactive elements where possible.

---

## 18. Security Considerations

- Never store passwords in browser storage.
- Never log passwords or sensitive form values.
- Do not trust frontend validation alone.
- Validate permissions on the backend.
- Sanitize and validate uploaded files.
- Avoid inserting untrusted HTML into the page.
- Protect sensitive operations with authentication.
- Use HTTPS in production.
- Apply backend rate limits to sensitive endpoints.

Do not expose internal backend exception details through form error messages.

---

## 19. Testing Strategy

Test forms at component and integration levels.

### Basic Validation

- Required fields.
- Email format.
- Minimum and maximum length.
- Numeric ranges.
- Custom validation rules.

### Submission

- Valid form submission.
- Invalid form submission.
- Duplicate submission prevention.
- Loading state.
- Successful response.
- API failure.

### Backend Errors

- Field-level errors.
- Form-level errors.
- Duplicate email.
- Booking conflict.
- Permission errors.

### Booking Forms

- Required selections.
- Conditional address fields.
- Invalid dates.
- Unavailable time slots.
- Successful booking submission.

### Accessibility

- Label associations.
- Keyboard navigation.
- Error announcements.
- Focus management.

---

## 20. Implementation Checklist

- [ ] Reactive Forms adopted as the standard.
- [ ] Common validators implemented.
- [ ] Custom validators implemented.
- [ ] Reusable form components created where appropriate.
- [ ] Form error messages standardized.
- [ ] Backend validation errors mapped to controls.
- [ ] Duplicate submissions prevented.
- [ ] Dynamic forms implemented where needed.
- [ ] Booking form validation implemented.
- [ ] Date and time validation implemented.
- [ ] File upload validation implemented.
- [ ] Accessibility requirements verified.
- [ ] Form tests completed.
- [ ] Backend validation independently verified.

---

## 21. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/authentication.md`
- `technical/frontend/booking-workflow.md`
- `technical/frontend/ui-and-design-system.md`
- `technical/backend/api-standards.md`
- `technical/backend/booking-and-availability-logic.md`
- `technical/backend/file-storage-and-media.md`
- `technical/backend/security.md`