# Frontend Testing Strategy

## 1. Purpose

This document defines the testing strategy for the Pellora Angular frontend application.

The objective is to ensure that the application is:

- Functionally correct.
- Reliable.
- Secure.
- Responsive.
- Accessible.
- Maintainable.
- Consistent across supported browsers and devices.

Testing should cover customer, provider, and admin experiences.

---

## 2. Testing Technology Stack

| Technology | Purpose |
|---|---|
| Angular Testing Utilities | Angular component and service testing |
| Vitest or Jasmine/Karma | Unit testing, depending on Angular project configuration |
| Angular Testing Library | Component behavior testing |
| Playwright | End-to-end testing |
| TypeScript | Type checking |
| ESLint | Code quality |
| Angular CLI | Build and test execution |

Choose the test runner supported by the selected Angular version and project configuration. Avoid maintaining multiple unit-test runners without a clear reason.

---

## 3. Testing Levels

Pellora frontend testing should include:

| Testing Level | Purpose |
|---|---|
| Unit Testing | Test individual functions and services |
| Component Testing | Test Angular components |
| Integration Testing | Test interactions between frontend modules |
| API Testing | Verify HTTP communication |
| End-to-End Testing | Test complete user workflows |
| Visual Testing | Verify UI appearance |
| Accessibility Testing | Verify accessibility requirements |
| Performance Testing | Evaluate frontend performance |

---

## 4. Testing Directory Structure

Recommended structure:

```text
src/
└── app/
    ├── core/
    │   ├── services/
    │   └── interceptors/
    │
    ├── features/
    │   ├── auth/
    │   │   ├── pages/
    │   │   └── services/
    │   │
    │   ├── booking/
    │   │   ├── pages/
    │   │   ├── components/
    │   │   └── services/
    │   │
    │   └── provider/
    │
    └── shared/
        └── components/
```

Keep unit and component test files close to their corresponding source files.

Example:

```text
booking-state.service.ts
booking-state.service.spec.ts

booking-review.component.ts
booking-review.component.spec.ts
```

End-to-end tests should be maintained separately.

```text
e2e/
├── auth/
├── customer/
├── booking/
├── provider/
└── admin/
```

---

## 5. Unit Testing

Unit tests verify individual pieces of application logic.

Test:

- Utility functions.
- Date and time formatting.
- Price formatting.
- Validators.
- State management.
- API service behavior.
- Data transformations.
- Permission helpers.

Example:

```typescript
describe('PriceFormatter', () => {
  it('should format a price correctly', () => {
    const amount = 1500;

    expect(formatPrice(amount, 'INR'))
      .toContain('1,500');
  });
});
```

Unit tests should be:

- Independent.
- Predictable.
- Fast.
- Easy to understand.

Avoid unnecessary dependencies on real APIs or external services.

---

## 6. Component Testing

Component tests verify UI behavior.

Test:

- Component rendering.
- Input properties.
- Output events.
- Button interactions.
- Form validation.
- Loading states.
- Empty states.
- Error states.
- Conditional rendering.

Example:

```typescript
describe('BookingStatusBadgeComponent', () => {
  it('should display the booking status', () => {
    const status = 'confirmed';

    expect(getBookingStatusLabel(status))
      .toBe('Confirmed');
  });
});
```

Prefer testing observable user behavior rather than private component implementation details.

---

## 7. Service Testing

Angular services contain application logic and API communication.

Important services to test:

| Service | Test Coverage |
|---|---|
| AuthService | Login, logout, refresh |
| BookingApiService | Booking API requests |
| AvailabilityApiService | Availability requests |
| BookingStateService | Booking draft updates |
| NotificationService | Notification behavior |
| ErrorHandlerService | Error classification |
| UserService | Current-user operations |

Use Angular HTTP testing utilities to mock API responses.

Example:

```typescript
const httpTestingController =
  TestBed.inject(HttpTestingController);

service.getBookings().subscribe(bookings => {
  expect(bookings.length).toBe(1);
});

const request = httpTestingController.expectOne(
  '/api/v1/bookings/'
);

expect(request.request.method).toBe('GET');

request.flush({
  results: [
    { id: 'booking-1', status: 'confirmed' }
  ]
});

httpTestingController.verify();
```

Never use production API endpoints in automated unit tests.

---

## 8. Authentication Testing

Authentication is a critical part of Pellora.

Test the following scenarios:

### Registration

- Valid registration.
- Invalid email.
- Missing required fields.
- Duplicate email.
- Password validation.
- Backend validation errors.

### Login

- Valid credentials.
- Invalid credentials.
- Empty form submission.
- Server failure.
- Rate-limit response.

### Session Management

- Access token handling.
- Token refresh.
- Expired session.
- Logout.
- Protected route access.
- Unauthorized API response.

### Authorization

- Customer accessing customer pages.
- Provider accessing provider pages.
- Admin accessing admin pages.
- Unauthorized role access.
- Direct URL access without permission.

Frontend route guards improve navigation but do not replace backend authorization.

---

## 9. Booking Workflow Testing

Booking is one of Pellora's most important features.

Test the complete customer workflow.

### Business Selection

- Load businesses.
- Search businesses.
- Filter businesses.
- Select a business.
- Handle unavailable businesses.

### Service Selection

- Load available services.
- Select a service.
- Handle inactive services.
- Change selected service.

### Staff Selection

- Load eligible staff.
- Select staff.
- Handle unavailable staff.
- Support automatic assignment where available.

### Location Selection

- Select provider location.
- Select customer home.
- Select event venue.
- Validate required address information.

### Availability

- Load available dates.
- Load time slots.
- Handle no available slots.
- Change selected date.
- Handle stale availability.
- Handle timezone differences.

### Booking Submission

- Submit valid booking.
- Prevent repeated submissions.
- Handle successful booking.
- Handle unavailable slot.
- Handle network failure.
- Handle expired authentication.
- Handle backend validation errors.

### Booking Management

- View bookings.
- View booking details.
- Cancel booking.
- Reschedule booking.
- Handle restricted operations.

---

## 10. Provider Dashboard Testing

Test provider functionality.

### Dashboard

- Load dashboard statistics.
- Display upcoming bookings.
- Display recent activity.
- Handle empty data.
- Handle API failures.

### Services

- Create service.
- Update service.
- Deactivate service.
- Validate service details.
- Handle invalid prices and durations.

### Staff

- Add staff.
- Update staff.
- Assign services.
- Manage staff availability.

### Availability

- Configure working hours.
- Add time off.
- Update schedules.
- Display booking conflicts.

### Bookings

- View bookings.
- Confirm booking.
- Complete booking.
- Cancel booking.
- Mark no-show where permitted.

All permissions and business rules must be validated by the backend.

---

## 11. Admin Dashboard Testing

Test administrative functionality.

Examples:

- User management.
- Business management.
- Provider management.
- Booking monitoring.
- Review management.
- Account status updates.
- Access restrictions.

Verify that administrative actions are available only to authorized users.

---

## 12. API Integration Testing

Test frontend interactions with the backend API.

Verify:

- Correct HTTP methods.
- Correct endpoint paths.
- Query parameters.
- Request payloads.
- Response mapping.
- Authentication headers.
- Error handling.
- Pagination.
- Filtering.
- File uploads.

Use mocked HTTP responses for frontend tests.

Use dedicated integration environments for broader frontend/backend contract testing.

---

## 13. End-to-End Testing

Use Playwright to test complete user journeys.

Recommended E2E scenarios:

### Customer Journey

1. Open Pellora.
2. Register or log in.
3. Search for a business.
4. Select a service.
5. Select a staff member.
6. Select a location.
7. Select a date.
8. Select an available time.
9. Review booking details.
10. Submit booking.
11. View confirmation.
12. Open booking details.

### Provider Journey

1. Log in as provider.
2. Open dashboard.
3. View upcoming bookings.
4. Open a booking.
5. Confirm booking.
6. Update booking status.
7. Manage service availability.

### Admin Journey

1. Log in as admin.
2. Open admin dashboard.
3. View users.
4. View businesses.
5. Open booking records.
6. Perform an authorized administrative action.

Use dedicated test accounts and test data.

Do not run destructive E2E tests against production data.

---

## 14. Playwright Configuration

Example configuration:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',

  fullyParallel: true,

  retries: process.env.CI ? 2 : 0,

  reporter: 'html',

  use: {
    baseURL: 'http://localhost:4200',
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure'
  },

  projects: [
    {
      name: 'chromium',
      use: {
        browserName: 'chromium'
      }
    }
  ],

  webServer: {
    command: 'npm start',
    url: 'http://localhost:4200',
    reuseExistingServer: !process.env.CI
  }
});
```

Adjust the configuration based on the actual Angular development command and CI environment.

---

## 15. Visual Testing

Visual testing verifies that UI components appear as expected.

Important areas:

- Public landing page.
- Business listing.
- Service cards.
- Booking calendar.
- Time-slot selector.
- Customer dashboard.
- Provider dashboard.
- Admin dashboard.
- Responsive navigation.

Use consistent viewport dimensions and test data.

Visual snapshots should be updated only after reviewing intentional UI changes.

---

## 16. Accessibility Testing

Pellora should target WCAG 2.2 Level AA.

Test:

- Keyboard navigation.
- Focus visibility.
- Form labels.
- Accessible error messages.
- Screen-reader compatibility.
- Dialog focus management.
- Color contrast.
- Image alternative text.
- Heading structure.
- Reduced-motion support.

Automated accessibility tools can help identify issues, but manual testing is also required.

---

## 17. Responsive Testing

Verify layouts across common screen sizes.

| Device Type | Suggested Viewport |
|---|---|
| Small mobile | 375 × 667 |
| Mobile | 390 × 844 |
| Large mobile | 430 × 932 |
| Tablet | 768 × 1024 |
| Laptop | 1366 × 768 |
| Desktop | 1920 × 1080 |

Test:

- Navigation.
- Cards.
- Forms.
- Tables.
- Booking calendar.
- Dialogs.
- Dashboard layouts.

Ensure important booking actions remain accessible on mobile screens.

---

## 18. Performance Testing

Measure:

- Initial application load.
- Route loading.
- API response rendering.
- Image loading.
- Large list rendering.
- Booking calendar performance.
- JavaScript bundle size.

Use browser performance tools and Lighthouse where appropriate.

Focus on:

- Lazy loading.
- Optimized images.
- Efficient change detection.
- Avoiding unnecessary subscriptions.
- Proper list tracking.
- Reducing unnecessary API requests.

---

## 19. Test Data Management

Use predictable test data.

Recommended test entities:

- Customer accounts.
- Provider accounts.
- Admin accounts.
- Businesses.
- Services.
- Staff members.
- Working hours.
- Time-off records.
- Bookings.

Test data should be created through controlled fixtures, factories, or test setup APIs.

Avoid depending on manually created records.

Keep test accounts and credentials outside source control.

---

## 20. Test Environment Configuration

Recommended environments:

| Environment | Purpose |
|---|---|
| Local | Developer testing |
| CI | Automated testing |
| Staging | Pre-release verification |
| Production | Real application |

Testing configuration should use environment-specific API endpoints.

Never use production credentials in test configuration.

---

## 21. Code Coverage

Track coverage for important application areas.

Suggested initial targets:

| Area | Target |
|---|---:|
| Utility functions | 90% |
| State management | 85% |
| API services | 85% |
| Business logic | 85% |
| Shared components | 80% |
| Overall unit tests | 80% |

These are initial quality targets, not substitutes for meaningful assertions.

Prioritize critical business logic and failure scenarios over achieving a high coverage percentage.

---

## 22. Continuous Integration

Run frontend checks through GitHub Actions.

Recommended pipeline:

```mermaid
flowchart TD
    A["Pull Request"] --> B["Install Dependencies"]
    B --> C["TypeScript Checks"]
    C --> D["Lint"]
    D --> E["Unit Tests"]
    E --> F["Production Build"]
    F --> G["E2E Tests"]
    G --> H["Publish Test Results"]
    H --> I["Merge Approval"]
```

Suggested commands:

```bash
npm ci
npx tsc --noEmit
npm run lint
npm test -- --watch=false
npm run build
npx playwright test
```

Use the actual scripts configured in `package.json`.

The CI pipeline should fail when critical checks fail.

---

## 23. Pull Request Testing Requirements

Before merging frontend changes:

- [ ] Application builds successfully.
- [ ] TypeScript checks pass.
- [ ] Lint checks pass.
- [ ] Relevant unit tests pass.
- [ ] Component tests pass.
- [ ] API integration behavior verified.
- [ ] E2E tests pass where applicable.
- [ ] Responsive behavior checked.
- [ ] Accessibility reviewed.
- [ ] No secrets committed.
- [ ] Documentation updated where required.

---

## 24. Testing Best Practices

1. Test user-visible behavior.
2. Keep tests independent.
3. Use meaningful test descriptions.
4. Avoid arbitrary fixed delays in E2E tests.
5. Prefer stable selectors and accessible roles.
6. Mock external dependencies.
7. Test both success and failure scenarios.
8. Keep test data predictable.
9. Avoid testing private implementation details.
10. Run relevant tests before opening pull requests.

---

## 25. Implementation Order

Recommended testing setup:

1. Configure Angular test runner.
2. Configure TypeScript checks.
3. Configure linting.
4. Create shared test utilities.
5. Add service unit tests.
6. Add component tests.
7. Add authentication tests.
8. Add booking workflow tests.
9. Add provider dashboard tests.
10. Add admin dashboard tests.
11. Configure Playwright.
12. Add customer E2E workflow.
13. Add provider E2E workflow.
14. Add accessibility checks.
15. Add GitHub Actions CI pipeline.

---

## 26. Completion Checklist

- [ ] Unit testing configured.
- [ ] Component testing configured.
- [ ] Service testing configured.
- [ ] HTTP testing configured.
- [ ] Authentication tests implemented.
- [ ] Booking tests implemented.
- [ ] Provider tests implemented.
- [ ] Admin tests implemented.
- [ ] Playwright configured.
- [ ] E2E workflows implemented.
- [ ] Accessibility tests implemented.
- [ ] Responsive testing completed.
- [ ] Performance checks configured.
- [ ] Test data strategy established.
- [ ] Coverage reporting configured.
- [ ] CI pipeline implemented.
- [ ] Pull request testing requirements documented.

---

## 27. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-setup.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/authentication.md`
- `technical/frontend/booking-workflow.md`
- `technical/frontend/error-handling.md`
- `technical/backend/testing-strategy.md`
- `technical/backend/api-documentation.md`