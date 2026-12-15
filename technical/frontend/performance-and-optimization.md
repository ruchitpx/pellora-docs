# Frontend Performance and Optimization

## 1. Purpose

This document defines performance optimization strategies for the Pellora Angular application.

The objective is to deliver a fast, responsive, and reliable experience across desktop, tablet, and mobile browsers.

Performance optimization should cover:

- Application loading.
- Page navigation.
- API communication.
- Rendering.
- State management.
- Images and media.
- Booking calendar.
- Search and filtering.
- Dashboard performance.
- Production builds.

---

## 2. Performance Goals

Pellora should prioritize the following:

1. Fast initial page loading.
2. Smooth navigation between routes.
3. Responsive user interactions.
4. Efficient API communication.
5. Optimized image delivery.
6. Minimal unnecessary rendering.
7. Efficient memory usage.
8. Good performance on mobile devices.

### Core Web Vitals

Use Google's Core Web Vitals as performance indicators.

| Metric | Recommended Target |
|---|---:|
| Largest Contentful Paint (LCP) | ≤ 2.5 seconds |
| Interaction to Next Paint (INP) | ≤ 200 milliseconds |
| Cumulative Layout Shift (CLS) | ≤ 0.1 |

Targets should be evaluated at the 75th percentile of real-user measurements where sufficient data is available.

---

## 3. Performance Architecture

Performance optimization should happen at multiple levels.

```mermaid
flowchart TD
    A["Angular Application"] --> B["Initial Loading"]
    A --> C["Component Rendering"]
    A --> D["API Communication"]
    A --> E["State Management"]
    A --> F["Media Delivery"]

    B --> G["Lazy Loading and Code Splitting"]
    C --> H["Signals and Efficient Rendering"]
    D --> I["Caching and Pagination"]
    E --> J["Avoid Unnecessary State Updates"]
    F --> K["Image Optimization and CDN"]
```

---

## 4. Angular Build Optimization

Use Angular production builds for deployment.

```bash
ng build --configuration production
```

Production builds should use:

- Minification.
- Tree shaking.
- Dead-code elimination.
- Optimized bundling.
- AOT compilation.
- Appropriate asset optimization.

Review the generated build output regularly.

Avoid including unnecessary libraries in the application bundle.

---

## 5. Lazy Loading

Use lazy loading for feature routes.

Recommended feature areas:

- Authentication.
- Customer.
- Booking.
- Provider.
- Admin.
- Profile.
- Notifications.

Example:

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: 'booking',
    loadChildren: () =>
      import('./features/booking/booking.routes')
        .then(m => m.BOOKING_ROUTES)
  },
  {
    path: 'provider',
    loadChildren: () =>
      import('./features/provider/provider.routes')
        .then(m => m.PROVIDER_ROUTES)
  }
];
```

Benefits:

- Smaller initial JavaScript bundle.
- Faster first application load.
- Feature code downloaded when needed.
- Better separation of application areas.

---

## 6. Component Optimization

Avoid unnecessary component rendering.

Recommended practices:

- Use Angular Signals for reactive state where appropriate.
- Use `OnPush` change detection when beneficial.
- Avoid expensive calculations in templates.
- Use computed values for derived state.
- Keep components focused.
- Avoid unnecessary subscriptions.
- Clean up subscriptions when required.

Example:

```typescript
import {
  ChangeDetectionStrategy,
  Component,
  computed,
  signal
} from '@angular/core';

@Component({
  selector: 'app-booking-summary',
  standalone: true,
  templateUrl: './booking-summary.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class BookingSummaryComponent {
  readonly items = signal<number[]>([]);

  readonly totalItems = computed(
    () => this.items().length
  );
}
```

Do not introduce optimization complexity without measuring an actual problem.

---

## 7. List Rendering Optimization

Large lists may affect rendering performance.

Pellora may display:

- Business listings.
- Service listings.
- Staff lists.
- Booking histories.
- Provider dashboards.
- Admin tables.

Recommended practices:

- Use pagination.
- Use virtual scrolling for genuinely large lists.
- Track items by stable identifiers.
- Avoid loading unnecessary records.
- Avoid repeated expensive calculations.

Example:

```html
@for (booking of bookings(); track booking.id) {
  <app-booking-card [booking]="booking" />
}
```

Use Angular CDK virtual scrolling when appropriate.

---

## 8. API Performance

Frontend performance depends heavily on API communication.

Recommended practices:

- Avoid duplicate requests.
- Use pagination.
- Request only required fields where supported.
- Debounce search input.
- Cancel outdated requests.
- Avoid unnecessary polling.
- Cache suitable reference data.
- Handle loading states efficiently.

Example search with debounce:

```typescript
import { debounceTime, distinctUntilChanged } from 'rxjs';

searchControl.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged()
).subscribe(value => {
  searchBusinesses(value);
});
```

Ensure subscriptions are managed appropriately.

---

## 9. API Request Cancellation

Cancel outdated requests when the user changes search terms or filters.

Example:

```typescript
import { switchMap } from 'rxjs';

searchControl.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(query => businessService.search(query))
);
```

`switchMap` unsubscribes from the previous observable when a newer value arrives.

For Angular `HttpClient`, this generally cancels the previous in-flight request.

This is useful for:

- Business search.
- Service filtering.
- Availability lookup.
- Address autocomplete.

---

## 10. Caching Strategy

Cache data that does not change frequently.

Suitable candidates:

- Service categories.
- Public business information.
- Static configuration.
- Public service metadata.
- Reference data.

Avoid caching sensitive or frequently changing information without a clear invalidation strategy.

### Booking Availability

Availability is dynamic.

The frontend may temporarily reuse availability responses to improve navigation, but must refresh when appropriate.

The backend must always revalidate availability during booking creation.

Frontend caching must never be treated as the source of truth.

See:

`technical/backend/caching-strategy.md`

---

## 11. Image Optimization

Business and service images are important to Pellora.

Optimize images using:

- WebP or AVIF where supported.
- Appropriate image dimensions.
- Compression.
- Responsive image sources.
- Lazy loading.
- CDN delivery.

Example:

```html
<img
  src="/assets/business-placeholder.webp"
  alt="Business interior"
  loading="lazy"
  width="400"
  height="300"
/>
```

For important above-the-fold images, evaluate whether eager loading is more appropriate.

Avoid loading full-resolution images into small cards.

---

## 12. Font Optimization

Fonts can affect initial rendering.

Recommended practices:

- Limit font families.
- Use only required font weights.
- Prefer efficient font formats.
- Use `font-display: swap`.
- Provide fallback fonts.
- Avoid unnecessary external font requests.

Preload only critical fonts.

---

## 13. Booking Calendar Optimization

The booking calendar may request availability frequently.

Recommended practices:

1. Load availability for the selected date or visible date range.
2. Avoid fetching every date for an entire year.
3. Debounce rapid date navigation where appropriate.
4. Cancel outdated requests.
5. Cache short-lived results carefully.
6. Refresh when relevant booking details change.
7. Display loading and unavailable states.

The backend must remain authoritative for availability.

---

## 14. Search Optimization

Search should remain responsive when customers browse businesses and services.

Recommended practices:

- Debounce text input.
- Use server-side search.
- Apply server-side pagination.
- Avoid filtering large datasets in the browser.
- Cancel outdated requests.
- Preserve search parameters in query strings when useful.

Search filters may include:

- Category.
- Location.
- Price range.
- Rating.
- Service type.
- Available date.

---

## 15. State Management Optimization

Use Angular Signals and RxJS appropriately.

Recommended practices:

- Keep local state inside components where possible.
- Share only necessary application state.
- Avoid duplicating API data unnecessarily.
- Use computed Signals for derived state.
- Avoid frequent unnecessary updates.
- Clear obsolete booking draft data.
- Avoid storing large media objects in application state.

Introduce NgRx only when application complexity justifies it.

---

## 16. Subscription Management

Unmanaged subscriptions may cause memory leaks.

Use appropriate Angular lifecycle management.

Example:

```typescript
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-example',
  standalone: true,
  template: ''
})
export class ExampleComponent {
  private readonly destroyRef = inject(DestroyRef);

  constructor(private readonly service: ExampleService) {
    this.service.getData()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe();
  }
}
```

Prefer the `async` pipe or Signals when they simplify subscription management.

---

## 17. Bundle Size Optimization

Keep the application bundle small.

Recommended practices:

- Remove unused dependencies.
- Avoid large utility libraries for simple operations.
- Lazy-load feature modules.
- Import only required library features.
- Review bundle reports.
- Avoid duplicating dependencies.
- Optimize third-party scripts.

Analyze bundle size during major releases.

---

## 18. Third-Party Library Optimization

Before adding a dependency, evaluate:

- Package size.
- Maintenance status.
- Security.
- Angular compatibility.
- Browser support.
- Runtime performance.
- Whether native browser APIs can solve the requirement.

Avoid introducing multiple libraries that provide the same functionality.

---

## 19. Rendering and Layout Optimization

Avoid layout instability.

Recommended practices:

- Set image dimensions.
- Reserve space for asynchronous content.
- Avoid unnecessary DOM manipulation.
- Minimize expensive CSS effects.
- Use CSS Grid and Flexbox efficiently.
- Avoid excessive animations.
- Respect reduced-motion preferences.

Ensure loading placeholders do not cause major layout shifts.

---

## 20. Dashboard Optimization

Provider and admin dashboards may contain many data sections.

Recommended practices:

- Load essential information first.
- Lazy-load secondary dashboard sections.
- Paginate booking tables.
- Request summary data from dedicated endpoints where appropriate.
- Avoid repeated API calls.
- Use appropriate loading placeholders.
- Refresh data only when necessary.

Do not load large booking histories just to display a small dashboard summary.

---

## 21. Error and Retry Optimization

Retries should be used carefully.

Recommended practices:

- Retry transient failures where safe.
- Use bounded retry attempts.
- Apply exponential backoff where appropriate.
- Avoid retrying invalid requests.
- Avoid duplicate booking submissions.
- Use idempotency support for retryable booking operations.

A retry mechanism must not create duplicate bookings.

---

## 22. Progressive Web App Considerations

Pellora may later support Progressive Web App functionality.

Possible improvements:

- Installable application.
- App shell caching.
- Offline fallback pages.
- Cached static assets.
- Push notifications.

Important:

- Do not treat cached availability as current.
- Do not confirm bookings offline.
- Synchronize important changes with the backend.
- Clearly communicate offline status.

PWA support should be introduced after core booking functionality is stable.

---

## 23. Performance Monitoring

Measure performance using:

- Chrome DevTools.
- Lighthouse.
- Angular build statistics.
- Browser Performance API.
- Real User Monitoring (RUM), if implemented.

Monitor:

- Initial load time.
- Core Web Vitals.
- Route navigation.
- API latency.
- JavaScript errors.
- Bundle size.
- Image loading.

Use production measurements rather than relying only on local development results.

---

## 24. Performance Testing

Test:

### Application Loading

- Initial page load.
- Direct route navigation.
- Lazy-loaded feature navigation.
- Refresh behavior.

### Rendering

- Large business lists.
- Booking histories.
- Dashboard tables.
- Calendar navigation.

### API Communication

- Slow API responses.
- Repeated search requests.
- Network interruptions.
- Request cancellation.

### Devices

- Low-end mobile devices.
- Tablets.
- Desktop browsers.
- Different network conditions.

---

## 25. Optimization Priorities

Recommended implementation order:

1. Configure production build optimization.
2. Implement lazy loading.
3. Optimize initial bundle size.
4. Optimize images and fonts.
5. Implement efficient API communication.
6. Optimize business and service search.
7. Optimize booking calendar.
8. Optimize dashboard data loading.
9. Implement suitable caching.
10. Monitor Core Web Vitals.
11. Perform real-device testing.
12. Introduce advanced optimizations based on measurements.

---

## 26. Performance Checklist

- [ ] Production build configured.
- [ ] Feature routes lazy-loaded.
- [ ] Bundle size reviewed.
- [ ] Unused dependencies removed.
- [ ] Images optimized.
- [ ] Fonts optimized.
- [ ] Large lists paginated.
- [ ] Virtual scrolling evaluated.
- [ ] API requests optimized.
- [ ] Search debounced.
- [ ] Outdated requests cancelled.
- [ ] State updates optimized.
- [ ] Subscriptions managed.
- [ ] Booking calendar optimized.
- [ ] Dashboard loading optimized.
- [ ] Caching strategy implemented.
- [ ] Core Web Vitals monitored.
- [ ] Responsive performance tested.

---

## 27. Related Documentation

- `technical/frontend/README.md`
- `technical/frontend/angular-architecture.md`
- `technical/frontend/state-management.md`
- `technical/frontend/api-integration.md`
- `technical/frontend/booking-workflow.md`
- `technical/frontend/testing-strategy.md`
- `technical/frontend/ui-and-design-system.md`
- `technical/backend/performance-and-optimization.md`
- `technical/backend/caching-strategy.md`