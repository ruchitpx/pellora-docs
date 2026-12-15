# Frontend Development Workflow

## 1. Purpose

This document defines the standard development workflow for the Pellora Angular frontend.

It establishes guidelines for:

- Feature development.
- Project organization.
- Angular coding standards.
- API integration.
- State management.
- Testing.
- Git workflow.
- Code reviews.
- Pull requests.
- Documentation.

The goal is to maintain a consistent, maintainable, scalable, and testable frontend codebase.

---

## 2. Repository

Repository: `pellora-front`

Technology stack:

| Component | Technology |
|---|---|
| Framework | Angular |
| Language | TypeScript |
| Styling | SCSS |
| UI | Angular components |
| State Management | Angular Signals and RxJS |
| Forms | Angular Reactive Forms |
| API Communication | Angular HttpClient |
| Routing | Angular Router |
| Unit Testing | Angular testing tools |
| E2E Testing | Playwright |
| Package Manager | npm |
| Build Tool | Angular CLI |

---

## 3. Development Principles

Follow these principles:

1. Use standalone Angular components.
2. Organize code by business features.
3. Keep components focused on presentation and interaction.
4. Put reusable business operations in services.
5. Use Signals for local and shared synchronous state.
6. Use RxJS for asynchronous streams.
7. Use Reactive Forms for complex forms.
8. Keep API communication centralized.
9. Reuse shared UI components.
10. Write tests for important functionality.
11. Follow accessibility standards.
12. Avoid unnecessary dependencies.

---

## 4. Project Structure

Follow the feature-based structure.

```text
src/
├── app/
│   ├── core/
│   │   ├── auth/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── config/
│   │   └── services/
│   │
│   ├── shared/
│   │   ├── components/
│   │   ├── directives/
│   │   ├── pipes/
│   │   └── models/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── customer/
│   │   ├── provider/
│   │   ├── admin/
│   │   ├── bookings/
│   │   ├── services/
│   │   └── availability/
│   │
│   ├── app.config.ts
│   └── app.routes.ts
│
├── environments/
├── assets/
└── styles/
```

Each feature should own its components, services, models, and tests where practical.

---

## 5. Feature Development Workflow

Every new feature should follow a consistent implementation process.

```mermaid id="j5zq3w"
flowchart TD
    A["Understand Requirement"] --> B["Review API Contract"]
    B --> C["Plan UI and Data Flow"]
    C --> D["Create Feature Structure"]
    D --> E["Implement Components"]
    E --> F["Implement Services"]
    F --> G["Integrate API"]
    G --> H["Implement Validation"]
    H --> I["Write Tests"]
    I --> J["Review Accessibility"]
    J --> K["Code Review"]
    K --> L["Merge"]
```

### Step 1: Understand the Requirement

Before implementation:

- Understand the user story.
- Identify the target user role.
- Identify required pages and interactions.
- Review expected data.
- Identify loading, empty, error, and success states.
- Check authorization requirements.

### Step 2: Review the API Contract

Confirm the required backend endpoints.

Check:

- HTTP method.
- Endpoint URL.
- Request format.
- Response format.
- Authentication requirements.
- Permissions.
- Validation errors.
- Pagination and filtering.
- Error responses.

Do not invent API response structures.

Coordinate with backend development when an endpoint or contract is missing.

### Step 3: Plan the UI

Identify:

- Pages.
- Components.
- Navigation.
- Forms.
- Reusable controls.
- State requirements.
- Responsive behavior.
- Accessibility requirements.

### Step 4: Implement the Feature

Create the feature folder and implement components, services, models, and tests.

### Step 5: Test and Review

Verify expected behavior before opening a pull request.

---

## 6. Angular Component Standards

Components should have clear responsibilities.

Recommended component categories:

| Component | Responsibility |
|---|---|
| Page component | Page-level composition |
| Feature component | Feature-specific UI |
| Shared component | Reusable UI |
| Form component | User input |
| Layout component | Page structure |

Avoid placing API calls, complex business rules, and unrelated UI behavior directly inside components.

Example:

```typescript
@Component({
  selector: 'app-booking-list',
  standalone: true,
  templateUrl: './booking-list.component.html',
})
export class BookingListComponent {
  private readonly bookingService = inject(BookingService);

  readonly bookings = signal<Booking[]>([]);
  readonly loading = signal(false);
}
```

Keep components small and focused.

---

## 7. Service Standards

Services should handle reusable operations and application logic.

Examples:

```text
core/services/
├── api/
├── auth/
├── notification/
└── storage/

features/bookings/services/
├── booking.service.ts
└── booking-state.service.ts
```

Responsibilities:

- API communication.
- State coordination.
- Data transformation.
- Reusable business operations.
- Error handling.

Avoid creating services that only wrap one method without adding meaningful value.

---

## 8. TypeScript Standards

Use strict TypeScript wherever practical.

Requirements:

- Define interfaces and types.
- Avoid unnecessary `any`.
- Use meaningful variable names.
- Prefer immutable data updates.
- Use explicit return types for important public methods.
- Avoid duplicated data structures.
- Keep types aligned with API contracts.

Example:

```typescript
export interface Booking {
  id: string;
  serviceId: string;
  providerId: string;
  startAt: string;
  endAt: string;
  status: BookingStatus;
}

export type BookingStatus =
  | 'requested'
  | 'confirmed'
  | 'completed'
  | 'cancelled'
  | 'no_show';
```

Use the backend API contract as the source of truth.

---

## 9. API Integration Workflow

All backend communication must use Angular HttpClient through organized API services.

Example:

```typescript
@Injectable({
  providedIn: 'root',
})
export class BookingService {
  private readonly http = inject(HttpClient);
  private readonly apiUrl = `${environment.apiBaseUrl}/bookings/`;

  getBookings(): Observable<Booking[]> {
    return this.http.get<Booking[]>(this.apiUrl);
  }

  createBooking(
    payload: CreateBookingRequest
  ): Observable<Booking> {
    return this.http.post<Booking>(this.apiUrl, payload);
  }
}
```

Requirements:

- Centralize API configuration.
- Use typed request and response models.
- Use interceptors for cross-cutting concerns.
- Handle API errors consistently.
- Avoid direct HTTP calls from templates.
- Do not duplicate backend business rules.

---

## 10. State Management Workflow

Use the simplest state-management approach that meets the feature requirements.

| Requirement | Recommended Approach |
|---|---|
| Component state | Signals |
| Feature state | Feature service with Signals |
| Asynchronous operations | RxJS |
| HTTP requests | HttpClient Observables |
| Complex application-wide state | Consider NgRx |

Do not introduce NgRx without a clear requirement.

For booking workflows, maintain a clear distinction between:

- Temporary booking selections.
- Server-provided availability.
- Submitted booking records.

The backend remains the source of truth for booking status and availability.

---

## 11. Forms and Validation

Use Angular Reactive Forms for complex forms.

Requirements:

- Define form controls explicitly.
- Add client-side validation.
- Display accessible error messages.
- Map backend validation errors to relevant fields.
- Prevent duplicate submissions.
- Preserve user input when recovering from appropriate errors.

Examples of forms:

- Registration.
- Login.
- Customer profile.
- Provider profile.
- Service creation.
- Availability management.
- Booking creation.

Client-side validation improves usability but does not replace backend validation.

---

## 12. UI and Design Standards

Follow the Pellora design system.

Requirements:

- Reuse shared components.
- Maintain consistent typography.
- Use design tokens.
- Support responsive layouts.
- Maintain consistent spacing.
- Use consistent button and form styles.
- Follow accessibility requirements.

Before creating a new shared component, check whether an existing component can be reused.

See:

`technical/frontend/ui-and-design-system.md`

---

## 13. Routing and Navigation

Use Angular Router for navigation.

Requirements:

- Organize routes by feature.
- Lazy-load major feature areas.
- Protect authenticated routes.
- Apply role-based navigation.
- Provide unauthorized and not-found pages.
- Preserve appropriate query parameters.
- Support browser navigation.

Route guards improve navigation and user experience but do not replace backend authorization.

---

## 14. Error Handling

Handle errors consistently across the application.

Common scenarios:

- Network failure.
- Authentication expiration.
- Permission denied.
- Validation failure.
- Booking conflict.
- Unavailable time slot.
- Server error.

Requirements:

- Display understandable messages.
- Preserve relevant user input.
- Provide retry actions where appropriate.
- Avoid exposing internal server details.
- Log diagnostic information without sensitive data.

Use centralized HTTP error handling and reusable notification components.

---

## 15. Testing Workflow

Testing should be included during feature development.

Recommended testing levels:

| Test Type | Purpose |
|---|---|
| Unit tests | Test individual logic |
| Component tests | Test component behavior |
| Service tests | Test API and service behavior |
| Integration tests | Test component and service interactions |
| E2E tests | Test complete user journeys |
| Accessibility tests | Identify accessibility problems |

Important user journeys to test:

- Registration and login.
- Service discovery.
- Provider selection.
- Availability selection.
- Booking creation.
- Booking cancellation.
- Provider booking management.
- Admin operations.

See:

`technical/frontend/testing-strategy.md`

---

## 16. Git Branching Strategy

Recommended branches:

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration branch |
| `feature/*` | New features |
| `fix/*` | Bug fixes |
| `hotfix/*` | Urgent production fixes |
| `release/*` | Release preparation |

Example:

```bash
git checkout develop
git pull origin develop

git checkout -b feature/customer-booking
```

After implementation:

```bash
git add .
git commit -m "feat(bookings): add customer booking flow"

git push -u origin feature/customer-booking
```

Create a pull request against `develop`.

Adapt the branching strategy if the team adopts trunk-based development.

---

## 17. Commit Message Convention

Use Conventional Commits.

Format:

```text
type(scope): description
```

Examples:

```text
feat(auth): add login page
feat(bookings): implement booking creation
fix(calendar): correct date selection
refactor(api): centralize API configuration
test(bookings): add booking service tests
docs(frontend): update development workflow
style(layout): improve mobile navigation
chore(deps): update Angular dependencies
```

Commit messages should describe the actual change.

---

## 18. Pull Request Process

Before opening a pull request:

- [ ] Requirement implemented.
- [ ] Code follows project conventions.
- [ ] Tests added or updated.
- [ ] Existing tests pass.
- [ ] Build succeeds.
- [ ] No unnecessary dependencies added.
- [ ] Accessibility reviewed.
- [ ] Responsive behavior checked.
- [ ] API contract verified.
- [ ] Documentation updated where necessary.

Pull requests should include:

1. Summary.
2. Related issue or requirement.
3. Implementation details.
4. Screenshots for UI changes where useful.
5. Testing performed.
6. Known limitations.

At least one appropriate review should be completed before merging.

---

## 19. Code Review Standards

Reviewers should check:

- Correctness.
- Readability.
- Maintainability.
- Type safety.
- Component responsibilities.
- API integration.
- Error handling.
- Accessibility.
- Security.
- Performance.
- Test coverage.

Avoid unnecessary architectural complexity.

Prefer simple, consistent implementations.

---

## 20. Development Order

Recommended frontend implementation sequence:

### Phase 1: Foundation

- Angular project setup.
- Environment configuration.
- Global styles.
- Shared UI components.
- API integration.
- Authentication.

### Phase 2: Customer Features

- Home page.
- Service discovery.
- Provider discovery.
- Service details.
- Availability selection.
- Booking creation.
- Customer booking history.
- Customer profile.

### Phase 3: Provider Features

- Provider dashboard.
- Business profile.
- Service management.
- Staff management.
- Working hours.
- Availability management.
- Booking management.

### Phase 4: Admin Features

- Admin dashboard.
- User management.
- Provider management.
- Booking monitoring.
- Category management.
- Platform configuration.

### Phase 5: Improvements

- Reviews.
- Notifications.
- Promotions.
- Analytics.
- Performance improvements.
- Accessibility improvements.

---

## 21. Definition of Done

A frontend feature is considered complete when:

- Requirements are implemented.
- UI follows the design system.
- API integration works.
- Validation is implemented.
- Loading and error states are handled.
- Responsive behavior is verified.
- Accessibility requirements are addressed.
- Tests pass.
- Code review is completed.
- Documentation is updated where required.
- Changes are merged into the appropriate branch.

---

## 22. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/project-structure.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/state-management.md`
- `technical/frontend/forms-and-validation.md`
- `technical/frontend/testing-strategy.md`
- `technical/frontend/accessibility.md`
- `technical/frontend/environment-configuration.md`
- `technical/frontend/build-and-deployment.md`
- `technical/backend/backend-development-workflow.md`