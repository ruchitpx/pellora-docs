# Pellora: Mobile Monitoring

## 1. Introduction

This document defines the mobile monitoring strategy for Pellora's Flutter application.

Pellora's mobile application is built using Flutter and Dart. It communicates with the shared Django REST API and provides mobile access to customer booking functionality, with provider capabilities introduced according to the product roadmap.

Mobile monitoring helps identify crashes, performance problems, API failures, notification issues, and device-specific problems.

The mobile application must follow the same backend business rules as the Angular web application. Booking availability, booking status transitions, permissions, and booking validation remain controlled by the backend.

---

## 2. Objectives

Mobile monitoring should:

1. Detect application crashes.
2. Monitor application startup performance.
3. Track screen loading performance.
4. Monitor API communication.
5. Identify booking workflow failures.
6. Monitor push notification delivery and handling.
7. Detect device-specific problems.
8. Monitor application version adoption.
9. Track network connectivity problems.
10. Identify storage and synchronization issues.
11. Monitor mobile application releases.
12. Protect customer and provider privacy.

---

## 3. Monitoring Scope

| Area | Monitoring Focus |
|---|---|
| Availability | Application startup and usability |
| Crashes | Flutter and native crashes |
| Performance | Startup, rendering, and screen transitions |
| API integration | Network failures and request latency |
| Booking workflow | Booking journey reliability |
| Notifications | Push registration and handling |
| Device compatibility | OS and device-specific issues |
| Local storage | Cache and persistence problems |
| Connectivity | Network availability and retries |
| Releases | Application version health |
| Security | Secure storage and platform configuration |

---

## 4. Mobile Monitoring Architecture

```mermaid
flowchart TB
    subgraph Mobile
        APP["Flutter Application"]
        RIVERPOD["Riverpod State Management"]
        DIO["Dio API Client"]
        STORAGE["Local Storage"]
        FCM["Firebase Cloud Messaging"]
        CRASH["Crash and Error Reporting"]
        PERF["Performance Instrumentation"]
    end

    subgraph Backend
        API["Django REST API"]
        DB[("PostgreSQL")]
        TASKS["Background Tasks"]
    end

    subgraph Observability
        COLLECTOR["Telemetry Collection"]
        ERRORS["Crash Reports"]
        METRICS["Performance Metrics"]
        EVENTS["Application Events"]
        DASH["Mobile Dashboard"]
        ALERTS["Alerts"]
    end

    APP --> RIVERPOD
    APP --> DIO
    APP --> STORAGE
    APP --> FCM
    APP --> CRASH
    APP --> PERF

    DIO --> API
    API --> DB
    API --> TASKS

    CRASH --> COLLECTOR
    PERF --> COLLECTOR
    APP --> EVENTS
    COLLECTOR --> ERRORS
    COLLECTOR --> METRICS
    EVENTS --> METRICS

    ERRORS --> DASH
    METRICS --> DASH
    METRICS --> ALERTS
```

The implementation may combine Flutter instrumentation, native platform diagnostics, Firebase Cloud Messaging diagnostics, and an external monitoring service.

The specific crash-reporting and performance-monitoring provider has not yet been selected.

---

## 5. Application Availability Monitoring

Monitor whether the mobile application starts and becomes usable.

Track:

- Application launch success.
- Application startup duration.
- Initialization failures.
- Authentication initialization.
- Local storage initialization.
- API configuration failures.
- Critical screen loading failures.
- Unexpected application termination.

### Startup Monitoring

Important startup stages include:

1. Native application launch.
2. Flutter engine initialization.
3. Application configuration loading.
4. Local storage initialization.
5. Authentication state restoration.
6. Initial navigation.
7. First meaningful screen display.

Monitoring should help identify which stage is responsible for startup delays or failures.

### Availability Considerations

A mobile application may be installed and launch successfully while the backend is unavailable.

Track application startup health separately from backend API availability.

---

## 6. Crash Monitoring

Crash monitoring is essential for identifying application stability problems.

Monitor:

- Flutter framework errors.
- Unhandled Dart exceptions.
- Unhandled asynchronous errors.
- Native Android crashes.
- Native iOS crashes.
- Application termination events where observable.
- Fatal initialization errors.

### Flutter Error Handling

Flutter provides error-handling mechanisms such as:

- `FlutterError.onError`
- `PlatformDispatcher.instance.onError`

These mechanisms can capture different categories of application errors.

Illustrative example:

```dart
import 'dart:ui';

import 'package:flutter/foundation.dart';
import 'package:flutter/widgets.dart';

void main() {
  FlutterError.onError = (details) {
    FlutterError.presentError(details);

    // Send sanitized error details
    // to the configured reporting service.
  };

  PlatformDispatcher.instance.onError = (
    error,
    stack,
  ) {
    // Report the uncaught asynchronous error.
    return true;
  };

  runApp(const PelloraApp());
}
```

This is an architectural example. Production error reporting should be configured with the selected monitoring SDK and should preserve appropriate debugging behavior.

### Crash Report Metadata

Useful metadata includes:

- Application version.
- Build number.
- Environment.
- Operating system.
- Device category.
- Screen or feature context.
- Error category.
- Timestamp.

Avoid including personal information, authentication tokens, or sensitive application state.

---

## 7. Application Performance Monitoring

Mobile performance directly affects the booking experience.

Monitor:

- Cold startup duration.
- Warm startup duration.
- Screen rendering time.
- Screen transition duration.
- UI frame performance.
- Slow operations.
- Memory usage.
- CPU utilization.
- Battery impact where measurable.

### Flutter Performance

Flutter provides performance profiling tools through Flutter DevTools.

Use these tools during development and performance investigations to identify:

- Slow widget builds.
- Excessive rebuilds.
- Expensive layout operations.
- Frame rendering delays.
- Memory growth.
- Unnecessary background work.

Production telemetry should capture aggregated performance information without collecting unnecessary device or user data.

### Performance Investigation

When performance degrades:

1. Identify the affected application version.
2. Identify affected device and OS categories.
3. Review startup and screen timing.
4. Inspect API request duration.
5. Review memory and CPU usage.
6. Inspect widget rebuild behavior.
7. Review image and asset loading.
8. Check local database or storage operations.
9. Compare with previous releases.
10. Verify improvements on representative devices.

---

## 8. Screen and Navigation Monitoring

Pellora uses GoRouter for Flutter navigation.

Monitor:

- Application navigation failures.
- Screen initialization errors.
- Unexpected redirects.
- Deep-link failures.
- Authentication navigation problems.
- Screen transition performance.
- Repeated navigation events.

### Important Screens

Monitor representative screens such as:

- Customer home.
- Service discovery.
- Provider profile.
- Service selection.
- Availability calendar.
- Booking confirmation or result.
- Customer booking history.
- Authentication.
- Provider dashboard when supported.

Actual screen and route names should follow the implemented Flutter application.

### Navigation Privacy

Record screen identifiers or route templates rather than sensitive route parameters.

Do not include authentication tokens or personal information in navigation telemetry.

---

## 9. API Integration Monitoring

The Flutter application communicates with the Django REST API using Dio.

Monitor:

- Request success rate.
- Request latency.
- Connection failures.
- Request timeouts.
- DNS and TLS failures.
- Authentication failures.
- Authorization failures.
- Validation errors.
- Booking conflict responses.
- Unexpected response formats.

### Dio Interceptors

Dio interceptors can provide centralized request and response instrumentation.

Illustrative example:

```dart
import 'package:dio/dio.dart';

class ApiMonitoringInterceptor extends Interceptor {
  @override
  void onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) {
    // Record safe request metadata.
    // Do not log authorization headers or
    // sensitive request payloads.

    handler.next(options);
  }

  @override
  void onError(
    DioException err,
    ErrorInterceptorHandler handler,
  ) {
    // Record sanitized error information.

    handler.next(err);
  }
}
```

A complete implementation should also measure request duration and capture successful responses without changing normal API behavior.

### API Error Categories

Distinguish:

- Network failures.
- Timeout failures.
- Authentication failures.
- Permission failures.
- Validation failures.
- Booking conflicts.
- Server errors.

Expected booking conflicts should not be reported as unexpected mobile application crashes.

### Request Correlation

Where supported, propagate request or trace identifiers to the backend.

This helps connect a mobile error report with backend API logs.

---

## 10. Booking Workflow Monitoring

Booking is a critical mobile application journey.

Monitor the complete customer workflow.

### Booking Steps

1. Browse available services.
2. Select a provider.
3. Select a service.
4. Choose a booking location.
5. View availability.
6. Select a date and time.
7. Submit the booking request.
8. View the result.

### Booking Locations

Pellora supports:

- `at_provider`
- `at_customer_home`
- `at_event_venue`

Monitor failures related to location selection and validation.

### Booking Statuses

The backend manages the following statuses:

- `requested`
- `confirmed`
- `completed`
- `cancelled`
- `no_show`

The mobile application should display the status returned by the backend rather than independently determining booking state.

### Workflow Events

Possible event names:

```text
mobile_service_list_viewed
mobile_provider_selected
mobile_service_selected
mobile_booking_location_selected
mobile_availability_loaded
mobile_booking_time_selected
mobile_booking_submission_started
mobile_booking_submission_succeeded
mobile_booking_submission_failed
mobile_booking_conflict_received
```

These names are illustrative.

### Monitoring Requirements

Track:

- Workflow step completion.
- Availability loading failures.
- Booking submission failures.
- Booking conflict responses.
- API timeouts.
- Repeated submission attempts.
- Unexpected navigation interruptions.

Use aggregated analytics and avoid recording customer names, phone numbers, addresses, or other unnecessary personal information.

---

## 11. Push Notification Monitoring

Pellora uses Firebase Cloud Messaging (FCM) for push notification delivery.

Mobile monitoring should cover token registration, notification handling, and notification navigation.

### Monitor

- FCM token registration success.
- FCM token refresh.
- Token registration failures.
- Notification receipt where observable.
- Foreground notification handling.
- Background notification handling.
- Notification tap events.
- Deep-link or navigation failures.
- Invalid or expired token handling.

### Notification Types

Potential notification categories include:

- Booking request updates.
- Booking confirmations.
- Booking cancellations.
- Booking reminders.
- Provider updates.
- Account-related notifications.

Actual notification types should follow the implemented backend notification system.

### Delivery Considerations

FCM acceptance does not guarantee that a notification was displayed to the user.

Delivery can be affected by:

- Device connectivity.
- Operating system restrictions.
- Notification permissions.
- Battery optimization.
- Background execution limits.
- Device-specific behavior.

Distinguish notification submission, provider acceptance, device receipt where observable, and user interaction.

### Privacy

Avoid including sensitive customer information in push notification payloads.

Notifications should contain only the information necessary to identify the event and open the appropriate application screen.

---

## 12. Device and Operating System Monitoring

Mobile behavior can vary by device manufacturer and operating system version.

Monitor:

- Android OS version.
- iOS version.
- Device category.
- Screen dimensions.
- Application version.
- Crash rate by device category.
- Performance by OS version.
- Permission-related failures.

### Device Compatibility

Investigate issues such as:

- Application startup failures.
- Layout problems.
- Camera or location permission issues where applicable.
- Notification registration problems.
- Secure storage failures.
- Background execution restrictions.
- Device-specific rendering defects.

Avoid collecting unnecessary hardware identifiers or persistent device fingerprints.

---

## 13. Network Connectivity Monitoring

Mobile users may switch between Wi-Fi, mobile data, and offline states.

Monitor:

- Connection failures.
- Request timeouts.
- DNS failures.
- TLS errors.
- Interrupted requests.
- Retry frequency.
- Network recovery behavior.

### Connectivity Considerations

A device reporting network connectivity does not guarantee that the backend is reachable.

Monitor actual request outcomes.

### Retry Behavior

Retries should be appropriate for the operation.

For example:

- Retrying a read-only service discovery request may be safe.
- Retrying booking creation requires idempotency protection to prevent duplicate bookings.
- Retrying a cancellation should follow backend idempotency and state-transition rules.

Do not retry indefinitely.

---

## 14. Local Storage Monitoring

Pellora may use:

- Flutter Secure Storage.
- SharedPreferences.
- Local caching mechanisms.

Monitor:

- Storage initialization failures.
- Secure storage read failures.
- Secure storage write failures.
- Cache read and write errors.
- Serialization and deserialization failures.
- Cache invalidation problems.
- Storage migration failures.

### Storage Responsibilities

Use secure storage for sensitive credentials and appropriate lightweight preferences storage for non-sensitive settings.

Do not store authoritative booking availability or booking state as a substitute for backend validation.

Cached data should be treated as potentially stale.

### Recovery Behavior

When local storage fails:

1. Capture a sanitized error.
2. Identify the affected storage operation.
3. Apply a safe recovery path where possible.
4. Avoid silently discarding important user data.
5. Require re-authentication if credentials cannot be restored safely.

---

## 15. Background Processing Monitoring

Mobile operating systems restrict background execution.

Monitor application behavior involving:

- Background notification handling.
- Scheduled local notifications.
- Background refresh where implemented.
- Application resume.
- Interrupted operations.
- Background task failures.

Do not assume that a mobile application can execute scheduled work reliably while terminated.

Important business operations should be handled by the backend or a reliable server-side task system.

---

## 16. Mobile Logging

Mobile logs should provide enough information to investigate application problems without exposing sensitive information.

### Recommended Event Structure

```json
{
  "timestamp": "2026-12-16T10:30:00Z",
  "level": "ERROR",
  "application": "pellora-app",
  "environment": "production",
  "version": "1.0.0",
  "platform": "android",
  "screen": "booking",
  "event": "api_request_failed",
  "request_id": "example-request-id",
  "error_category": "network"
}
```

This is an illustrative event structure.

### Logging Requirements

- Use structured events.
- Include application version.
- Include environment.
- Record platform and OS category.
- Include safe screen identifiers.
- Include request correlation identifiers where available.
- Exclude passwords and tokens.
- Exclude sensitive request payloads.
- Apply appropriate retention.
- Restrict access to production logs.

Avoid logging complete local storage contents or authentication state.

---

## 17. Application Release Monitoring

Every mobile release should be monitored independently.

Track:

- Application version.
- Build number.
- Release channel.
- Platform.
- Installation and update trends where available.
- Crash-free sessions where supported.
- Crash-free users where supported.
- API compatibility errors.
- Booking workflow performance.

### Release Validation

After a release:

1. Verify Android and iOS builds.
2. Confirm application startup.
3. Test authentication.
4. Verify API connectivity.
5. Test representative booking workflows.
6. Validate notification registration.
7. Check secure storage behavior.
8. Review crash reports.
9. Compare performance with previous versions.

### Gradual Rollout

Where distribution platforms support staged releases, consider gradual rollout.

Monitor the new release before increasing distribution.

If serious problems appear, follow the appropriate release rollback or update strategy.

---

## 18. Mobile Security Monitoring

Monitor security-related failures and events, including:

- Secure storage failures.
- Unexpected authentication errors.
- Certificate validation failures.
- Suspicious API request patterns.
- Excessive permission requests.
- Unexpected application configuration.
- Debug build usage in inappropriate environments.

### Security Requirements

- Use HTTPS.
- Protect JWT credentials using secure storage.
- Avoid embedding server secrets in the application.
- Request only necessary platform permissions.
- Validate backend responses.
- Keep dependencies updated.
- Use properly signed release builds.
- Protect crash reports and telemetry.

Code obfuscation can make reverse engineering harder but does not make embedded secrets safe.

---

## 19. Mobile Metrics

Recommended metrics:

| Metric | Purpose |
|---|---|
| Crash count | Track application stability |
| Crash-free sessions | Measure session reliability |
| Crash-free users | Measure user impact |
| Startup duration | Monitor launch experience |
| Screen load duration | Measure navigation performance |
| API request latency | Monitor backend communication |
| API error rate | Identify request failures |
| Network failure count | Monitor connectivity issues |
| Booking completion rate | Measure booking journey reliability |
| Booking submission failures | Identify booking problems |
| FCM token registration failures | Monitor notification setup |
| Notification interaction rate | Understand notification usage |
| Storage error count | Detect local persistence problems |
| Application version distribution | Monitor release adoption |

Use aggregated metrics and avoid high-cardinality identifiers.

---

## 20. Alerting Strategy

Suggested alerts:

| Alert | Trigger Condition |
|---|---|
| Crash spike | Crash frequency increases unexpectedly |
| Startup failure increase | Application initialization failures rise |
| High startup latency | Startup duration exceeds established targets |
| API failure increase | Mobile API failures rise |
| Booking workflow degradation | Booking submission failures increase |
| Notification registration failure | FCM token registration degrades |
| Secure storage failure | Storage operations fail unexpectedly |
| Device-specific crash spike | Failures concentrate on a device or OS category |
| Release regression | New release performs worse than expected |
| Network failure spike | Connectivity-related failures increase |

Thresholds should be calibrated using actual application usage.

Each alert should include:

- Application version.
- Platform.
- OS category.
- Error category.
- Affected screen where available.
- Detection time.
- Relevant dashboard.
- Suggested investigation steps.

---

## 21. Mobile Dashboards

### Application Overview

Display:

- Active application versions.
- Crash-free sessions.
- Crash-free users.
- Startup performance.
- API failure rate.
- Current incidents.

### Performance Dashboard

Display:

- Cold startup duration.
- Warm startup duration.
- Screen load duration.
- API latency.
- Memory and rendering issues where available.
- Performance by device and OS category.

### Booking Dashboard

Display:

- Booking workflow completion.
- Availability failures.
- Booking submission failures.
- Booking conflict responses.
- Booking API latency.

### Notifications Dashboard

Display:

- FCM token registration.
- Token refresh failures.
- Notification handling events.
- Notification tap events.
- Deep-link navigation failures.

### Release Dashboard

Display:

- Application version distribution.
- Crash rate by version.
- Performance by version.
- API compatibility failures.
- Release rollout health.

---

## 22. Incident Investigation Procedure

When a mobile monitoring alert occurs:

1. Identify the affected platform.
2. Identify the application version.
3. Review crash and error reports.
4. Check affected device and OS categories.
5. Inspect startup or screen performance.
6. Review API request failures.
7. Check backend availability.
8. Inspect notification or storage errors where relevant.
9. Review recent releases.
10. Reproduce the issue on a representative device.
11. Apply a fix or release mitigation.
12. Verify the corrected behavior.
13. Record the root cause and follow-up actions.

When investigating booking problems, verify the backend booking record and status before attempting any corrective action.

---

## 23. Implementation Recommendations

### Phase 1: Essential Monitoring

- Configure Flutter error reporting.
- Capture application crashes.
- Record application version and platform.
- Monitor startup failures.
- Track API failures.
- Monitor FCM token registration.

### Phase 2: Performance and Workflow Monitoring

- Track startup performance.
- Monitor screen transitions.
- Monitor booking workflow events.
- Track network failures.
- Monitor secure storage errors.
- Build mobile dashboards.

### Phase 3: Advanced Monitoring

- Introduce production performance monitoring.
- Correlate mobile and backend traces.
- Improve device-specific diagnostics.
- Monitor staged release health.
- Analyze notification handling.
- Refine alerts using real production behavior.

---

## 24. Mobile Monitoring Checklist

### Availability and Stability

- [ ] Application startup is monitored.
- [ ] Flutter errors are captured.
- [ ] Native crashes are monitored where supported.
- [ ] Initialization failures are tracked.
- [ ] Application versions are recorded.

### Performance

- [ ] Startup duration is monitored.
- [ ] Screen loading is measured.
- [ ] API latency is tracked.
- [ ] Rendering performance is reviewed.
- [ ] Device-specific performance is investigated.

### API Integration

- [ ] Dio request failures are tracked.
- [ ] Network timeouts are monitored.
- [ ] Authentication failures are tracked.
- [ ] Booking conflicts are classified correctly.
- [ ] Request correlation identifiers are propagated where available.

### Booking Workflow

- [ ] Service discovery is monitored.
- [ ] Provider selection is monitored.
- [ ] Availability loading is monitored.
- [ ] Booking submission is monitored.
- [ ] Booking status display is verified against backend responses.
- [ ] Duplicate submission risks are handled.

### Notifications

- [ ] FCM token registration is monitored.
- [ ] Token refresh is handled.
- [ ] Notification handling is monitored.
- [ ] Notification navigation is tested.
- [ ] Sensitive information is excluded from payloads.

### Local Storage and Connectivity

- [ ] Secure storage failures are tracked.
- [ ] Cache errors are monitored.
- [ ] Network failures are recorded.
- [ ] Retry behavior is reviewed.
- [ ] Cached booking data is not treated as authoritative.

### Security and Privacy

- [ ] HTTPS is enforced.
- [ ] Credentials use secure storage.
- [ ] Sensitive data is excluded from logs.
- [ ] Platform permissions are reviewed.
- [ ] Crash reports are protected.
- [ ] Telemetry retention is documented.

### Releases

- [ ] Android and iOS releases are monitored.
- [ ] Release versions are recorded.
- [ ] Post-release validation is performed.
- [ ] Crash rates are compared between releases.
- [ ] Rollback or mitigation procedures are documented.

---

## 25. Related Documentation

### Monitoring

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [Frontend Monitoring](frontend-monitoring.md)
- [Background Task Monitoring](background-task-monitoring.md)
- [External Integration Monitoring](external-integration-monitoring.md)
- [Logging Strategy](logging-strategy.md)
- [Distributed Tracing](distributed-tracing.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)

### Mobile

- [Flutter Setup](../mobile/flutter-setup.md)
- [Mobile Architecture](../mobile/mobile-architecture.md)
- [API Integration](../mobile/api-integration.md)
- [Authentication](../mobile/authentication.md)
- [Booking Workflow](../mobile/booking-workflow.md)
- [Notifications](../mobile/notifications.md)
- [Local Storage and Caching](../mobile/local-storage-and-caching.md)
- [Error Handling](../mobile/error-handling.md)
- [Performance and Optimization](../mobile/performance-and-optimization.md)
- [Security](../mobile/security.md)
- [Build and Release](../mobile/build-and-release.md)

### Backend and Security

- [API Monitoring](api-monitoring.md)
- [Backend Notifications](../backend/notifications-system.md)
- [API Security](../security/api-security.md)
- [Mobile Security](../security/mobile-security.md)
- [Logging and Auditing](../security/logging-and-auditing.md)

---

## 26. Maintenance

Review mobile monitoring whenever:

- Flutter architecture changes.
- New mobile features are introduced.
- API contracts change.
- Booking workflows change.
- Notification behavior changes.
- Supported Android or iOS versions change.
- New device-specific issues appear.
- Application releases introduce regressions.
- Privacy or security requirements change.

Mobile monitoring should help Pellora maintain a stable, responsive, secure, and reliable experience across supported devices and operating systems.