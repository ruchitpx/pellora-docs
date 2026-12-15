# Mobile Local Storage and Caching

## 1. Purpose

This document defines how the Pellora Flutter application stores data locally and manages cached information.

Local storage improves application performance, supports user preferences, and reduces unnecessary API requests.

The mobile application must distinguish between:

- Sensitive information.
- User preferences.
- Temporary application state.
- Cached API responses.
- Downloaded media.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

---

## 2. Storage Architecture

Pellora uses different storage mechanisms depending on the type of information.

| Storage Technology | Purpose |
|---|---|
| Flutter Secure Storage | Authentication tokens and sensitive values |
| SharedPreferences | Non-sensitive user preferences |
| Riverpod | Temporary application state |
| In-memory cache | Short-lived API response caching |
| File system | Downloaded images and temporary files |
| SQLite or Drift | Structured local persistence, if required later |

Do not use one storage mechanism for every type of data.

### Storage Architecture

```mermaid
flowchart TD
    A["Flutter Application"] --> B["Storage Layer"]

    B --> C["Flutter Secure Storage"]
    B --> D["SharedPreferences"]
    B --> E["In-Memory Cache"]
    B --> F["Local File System"]
    B --> G["SQLite / Drift (Future)"]

    C --> H["Authentication Data"]
    D --> I["User Preferences"]
    E --> J["Temporary API Data"]
    F --> K["Images and Files"]
    G --> L["Structured Offline Data"]
```

---

## 3. Sensitive Data Storage

Sensitive information must be stored securely.

Use `flutter_secure_storage` for:

- Access tokens.
- Refresh tokens.
- Other authentication secrets, if required by the backend contract.

Install:

```bash
flutter pub add flutter_secure_storage
```

### Secure Storage Service

Recommended structure:

```text
lib/core/storage/
├── secure_storage_service.dart
├── preferences_service.dart
└── cache_service.dart
```

Example:

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class SecureStorageService {
  SecureStorageService(this._storage);

  final FlutterSecureStorage _storage;

  Future<void> saveAccessToken(String token) async {
    await _storage.write(
      key: 'access_token',
      value: token,
    );
  }

  Future<String?> getAccessToken() async {
    return _storage.read(key: 'access_token');
  }

  Future<void> deleteAccessToken() async {
    await _storage.delete(key: 'access_token');
  }

  Future<void> clearAuthenticationData() async {
    await _storage.deleteAll();
  }
}
```

The actual implementation should ensure that clearing authentication data does not unintentionally remove unrelated secure values.

### Security Rules

1. Never store passwords locally.
2. Never store authentication tokens in SharedPreferences.
3. Never log authentication tokens.
4. Use platform-supported secure storage.
5. Clear authentication data during logout.
6. Follow backend token expiration and refresh rules.

---

## 4. User Preferences

Use `shared_preferences` for non-sensitive preferences.

Install:

```bash
flutter pub add shared_preferences
```

Examples:

- Selected language.
- Theme preference.
- Onboarding completion.
- Notification display preferences, when locally needed.
- Preferred display settings.

Example:

```dart
import 'package:shared_preferences/shared_preferences.dart';

class PreferencesService {
  Future<void> saveThemeMode(String value) async {
    final preferences = await SharedPreferences.getInstance();

    await preferences.setString('theme_mode', value);
  }

  Future<String?> getThemeMode() async {
    final preferences = await SharedPreferences.getInstance();

    return preferences.getString('theme_mode');
  }
}
```

Important:

- Do not store passwords.
- Do not store JWT tokens.
- Do not store sensitive personal information.
- Do not treat local notification preferences as authoritative if the backend manages them.

---

## 5. Temporary Application State

Use Riverpod for temporary application state.

Examples:

- Selected service.
- Selected provider.
- Selected booking date.
- Selected time slot.
- Current search filters.
- Loading indicators.
- Temporary form values.

Temporary state should not automatically be persisted.

For example, a booking form can be reset when:

- The customer completes a booking.
- The customer abandons the workflow.
- The selected provider changes.
- The customer logs out.

The application should persist only information that has a clear product requirement.

---

## 6. API Response Caching

Caching reduces repeated network requests.

Potentially cacheable information:

| Data | Suggested Strategy |
|---|---|
| Service categories | Short or moderate cache |
| Public service information | Short cache |
| Provider profiles | Short cache |
| Provider images | File or image cache |
| Customer profile | Refresh after relevant updates |
| Booking history | Short-lived cache |
| Booking details | Refresh when opened |
| Availability | Very short-lived cache |
| Authentication state | Secure storage and backend validation |

Cache durations should be configured based on actual product requirements.

Do not treat cached information as authoritative.

---

## 7. Availability Caching

Booking availability requires special handling.

Available time slots can change because another customer may book a slot.

Therefore:

- Cache availability only briefly, if caching is needed.
- Refresh availability when the customer changes the date.
- Refresh availability before booking submission when appropriate.
- Always allow the backend to perform final availability validation.
- Handle booking conflicts even when the displayed slot was previously available.

The mobile application must never guarantee a booking based only on cached availability.

---

## 8. Cache Service

Create a reusable cache abstraction.

Example structure:

```dart
abstract interface class CacheService {
  Future<void> save(
    String key,
    String value,
  );

  Future<String?> get(String key);

  Future<void> remove(String key);

  Future<void> clear();
}
```

A simple in-memory implementation can be used for short-lived data.

Example:

```dart
class MemoryCacheService implements CacheService {
  final Map<String, String> _cache = {};

  @override
  Future<void> save(String key, String value) async {
    _cache[key] = value;
  }

  @override
  Future<String?> get(String key) async {
    return _cache[key];
  }

  @override
  Future<void> remove(String key) async {
    _cache.remove(key);
  }

  @override
  Future<void> clear() async {
    _cache.clear();
  }
}
```

A production implementation should also support expiration and appropriate invalidation.

---

## 9. Cache Expiration

Cached data should have a defined lifetime.

Example policy:

| Data | Example Cache Duration |
|---|---|
| Service categories | 30 minutes |
| Public service details | 10 minutes |
| Provider profiles | 10 minutes |
| Booking history | 2 minutes |
| Booking details | 1 minute |
| Availability | 30 seconds |
| Search results | 2 minutes |

These are initial suggestions, not fixed requirements.

The final policy should be adjusted based on API behavior and user experience.

Cache expiration should be implemented consistently rather than scattered across UI screens.

---

## 10. Cache Invalidation

Cached data must be invalidated when it becomes outdated.

Examples:

| Event | Cache Action |
|---|---|
| Booking created | Refresh booking history and affected availability |
| Booking cancelled | Refresh booking details and availability |
| Provider profile updated | Refresh provider profile |
| Service information updated | Refresh service details |
| Customer profile updated | Refresh customer profile |
| User logs out | Clear user-specific cached data |

Use repository-level cache invalidation where possible.

Avoid relying on individual screens to remember every cache invalidation rule.

---

## 11. Image and File Caching

Provider profiles and service listings may contain images.

Use Flutter image caching where appropriate.

A commonly used package is:

```bash
flutter pub add cached_network_image
```

Example:

```dart
CachedNetworkImage(
  imageUrl: provider.profileImageUrl,
  placeholder: (context, url) {
    return const CircularProgressIndicator();
  },
  errorWidget: (context, url, error) {
    return const Icon(Icons.person);
  },
)
```

Image caching should:

- Avoid repeated downloads.
- Display placeholders.
- Handle failed requests.
- Limit unnecessary disk usage.
- Respect authenticated image access requirements.

Do not store sensitive documents in publicly accessible cache directories.

---

## 12. Offline Behavior

Pellora should provide graceful behavior when the device loses connectivity.

Possible offline capabilities:

- Display previously loaded public service information.
- Display cached provider information.
- Display non-sensitive user preferences.
- Show a clear offline message.
- Allow customers to retry failed requests.

Do not allow offline booking confirmation.

Booking creation, cancellation, and other important operations require backend confirmation.

### Offline Booking Rules

1. Do not assume a cached slot remains available.
2. Do not mark an unsubmitted booking as confirmed.
3. Do not queue booking requests for automatic submission without a defined safe retry mechanism.
4. Display connectivity errors clearly.
5. Refresh data after connectivity returns.

---

## 13. User Logout and Data Cleanup

When a customer logs out, clear user-specific local data.

Recommended cleanup:

```text
Logout
├── Remove access token
├── Remove refresh token
├── Clear authenticated API state
├── Clear user-specific in-memory cache
├── Reset Riverpod user state
├── Clear sensitive temporary files
└── Unregister device token when required
```

Public cached data may remain if the application design permits it.

Do not allow one user's cached private data to appear in another user's session.

---

## 14. Data Privacy

Follow these rules:

1. Store only information required by the application.
2. Use secure storage for authentication secrets.
3. Avoid storing unnecessary personal information.
4. Do not cache sensitive API responses without a clear need.
5. Clear user-specific data on logout.
6. Avoid logging private cached content.
7. Use HTTPS for API communication.
8. Protect locally stored files appropriately.
9. Respect data deletion and account removal requirements.

Local storage must follow Pellora's privacy and security requirements.

---

## 15. Future Offline Database

SQLite or Drift may be introduced if Pellora requires more advanced offline functionality.

Potential use cases:

- Structured offline service catalogs.
- Persistent search history.
- Offline provider browsing.
- Locally persisted non-sensitive application data.
- More advanced synchronization.

Do not introduce a local database without a clear requirement.

If offline persistence is introduced, define:

- Data ownership.
- Synchronization strategy.
- Conflict resolution.
- Cache invalidation.
- Data migration.
- Logout cleanup.
- Offline mutation behavior.

The backend must remain the authoritative source for bookings and availability.

---

## 16. Testing Strategy

### Secure Storage Tests

- Save access token.
- Retrieve access token.
- Delete access token.
- Clear authentication data.

### Preferences Tests

- Save theme preference.
- Retrieve theme preference.
- Handle missing preferences.

### Cache Tests

- Save and retrieve values.
- Remove cached values.
- Clear cache.
- Expire old entries.
- Invalidate updated data.

### Booking Cache Tests

- Refresh availability.
- Invalidate availability after booking.
- Refresh booking history after cancellation.
- Avoid confirming bookings from cached data.

### Logout Tests

- Remove authentication data.
- Clear user-specific cache.
- Reset authenticated application state.
- Prevent previous-user data from appearing.

---

## 17. Recommended Implementation Order

1. Define storage interfaces.
2. Implement secure storage service.
3. Implement preferences service.
4. Integrate secure storage with authentication.
5. Implement in-memory cache.
6. Define cache expiration policies.
7. Integrate caching into repositories.
8. Implement cache invalidation.
9. Configure image caching.
10. Implement logout cleanup.
11. Add offline error handling.
12. Add storage and cache tests.

---

## 18. Related Documentation

- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/api-integration.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/notifications.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/security.md`
- `technical/backend/performance-and-optimization.md`
- `technical/backend/security.md`