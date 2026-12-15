# Mobile API Integration

## 1. Purpose

This document defines how the Pellora Flutter mobile application communicates with the Pellora Django REST API.

It establishes standards for:

- HTTP communication.
- API client configuration.
- Request and response handling.
- Authentication headers.
- Token refresh.
- Serialization.
- Repository implementation.
- Error handling.
- Pagination.
- Network security.

**Mobile repository:** `pellora-app`

**Backend repository:** `pellora-back`

**Technology:** Flutter, Dart, Dio, Django REST Framework.

---

## 2. API Architecture

Pellora uses a centralized REST API architecture.

Both Angular and Flutter communicate with the same backend.

```mermaid
flowchart TD
    A["Flutter Application"] --> B["API Integration Layer"]
    B --> C["Dio HTTP Client"]
    C --> D["Django REST API"]
    D --> E["Business Logic"]
    E --> F["PostgreSQL"]

    G["Angular Application"] --> D
```

### Architecture Principles

1. One backend API serves all clients.
2. API communication uses HTTPS.
3. API endpoints follow consistent naming conventions.
4. Authentication is handled centrally.
5. API models are separated from UI widgets.
6. Errors are translated into application-level failures.
7. Backend business rules remain authoritative.

---

## 3. API Base URLs

Different environments should use different API base URLs.

| Environment | API Base URL |
|---|---|
| Local Android emulator | `http://10.0.2.2:8000/api/v1` |
| Local iOS simulator | `http://localhost:8000/api/v1` |
| Development device | Development server URL |
| Staging | `https://api-staging.pellora.example/api/v1` |
| Production | `https://api.pellora.example/api/v1` |

The production environment must always use HTTPS.

Local development URLs should not be hardcoded throughout the application.

---

## 4. Dependencies

Recommended package:

```yaml
dependencies:
  dio: ^latest
  flutter_riverpod: ^latest
```

Additional packages may be used for:

- JSON serialization.
- Secure storage.
- Network connectivity.
- API model generation.

Use compatible stable versions when implementing the application.

---

## 5. API Integration Directory Structure

Recommended structure:

```text
lib/core/network/
├── api_client.dart
├── api_interceptors.dart
├── api_response.dart
├── api_exception.dart
└── network_info.dart
```

Feature-specific API communication:

```text
lib/features/bookings/data/
├── datasources/
│   └── booking_remote_datasource.dart
│
├── models/
│   └── booking_model.dart
│
└── repositories/
    └── booking_repository_impl.dart
```

Responsibilities:

| Component | Responsibility |
|---|---|
| API Client | HTTP configuration |
| Interceptors | Headers and token handling |
| Remote Data Source | Endpoint communication |
| API Model | JSON serialization |
| Repository | Data transformation |
| Provider | Exposes data to presentation |

---

## 6. Dio HTTP Client

Dio should be configured centrally.

Example:

```dart
import 'package:dio/dio.dart';

class ApiClient {
  late final Dio dio;

  ApiClient({
    required String baseUrl,
  }) {
    dio = Dio(
      BaseOptions(
        baseUrl: baseUrl,
        connectTimeout: const Duration(seconds: 15),
        receiveTimeout: const Duration(seconds: 15),
        sendTimeout: const Duration(seconds: 15),
        headers: {
          'Accept': 'application/json',
          'Content-Type': 'application/json',
        },
      ),
    );
  }
}
```

Configuration should support:

- Base URL.
- Request timeout.
- Response timeout.
- Default headers.
- Interceptors.
- Error handling.

Avoid creating separate Dio instances unnecessarily.

---

## 7. API Request Methods

Pellora follows REST conventions.

| HTTP Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get services |
| POST | Create data or execute an operation | Create booking |
| PUT | Replace a resource | Update profile |
| PATCH | Partially update a resource | Update booking details |
| DELETE | Delete a resource | Delete saved item |

Example:

```dart
final response = await dio.get(
  '/services/',
);
```

Creating a booking:

```dart
final response = await dio.post(
  '/bookings/',
  data: {
    'service_id': serviceId,
    'provider_id': providerId,
    'start_at': startAt.toUtc().toIso8601String(),
    'location_type': 'at_provider',
  },
);
```

The request body must follow the backend API contract. The example is illustrative; required fields depend on the finalized booking API.

---

## 8. Authentication Headers

Protected API requests require an access token.

Example:

```http
Authorization: Bearer <access_token>
```

Authentication headers should be added through a centralized interceptor.

Example:

```dart
class AuthInterceptor extends Interceptor {
  final SecureStorageService storage;

  AuthInterceptor(this.storage);

  @override
  Future<void> onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    final token = await storage.getAccessToken();

    if (token != null && token.isNotEmpty) {
      options.headers['Authorization'] = 'Bearer $token';
    }

    handler.next(options);
  }
}
```

Never manually add authentication headers in every feature.

---

## 9. Token Refresh

When an access token expires, the application may use the refresh token to obtain a new access token.

Recommended flow:

```mermaid
sequenceDiagram
    participant APP as Flutter App
    participant API as Django API
    participant AUTH as Authentication API
    participant STORE as Secure Storage

    APP->>API: Protected request
    API-->>APP: 401 Unauthorized
    APP->>STORE: Read refresh token
    APP->>AUTH: Refresh token request
    AUTH-->>APP: New tokens
    APP->>STORE: Save updated tokens
    APP->>API: Retry original request
    API-->>APP: Successful response
```

Requirements:

1. Detect authentication expiration.
2. Read the refresh token securely.
3. Call the backend refresh endpoint.
4. Save updated tokens.
5. Retry the original request once.
6. Log out if refresh fails.
7. Prevent infinite retry loops.

Concurrent requests should share a single refresh operation rather than initiating multiple refresh requests.

The exact refresh and token rotation behavior must match the backend authentication implementation.

---

## 10. Request and Response Models

Use typed models for API responses.

Example booking model:

```dart
class BookingModel {
  final String id;
  final String serviceId;
  final String providerId;
  final DateTime startAt;
  final DateTime endAt;
  final String status;

  const BookingModel({
    required this.id,
    required this.serviceId,
    required this.providerId,
    required this.startAt,
    required this.endAt,
    required this.status,
  });

  factory BookingModel.fromJson(Map<String, dynamic> json) {
    return BookingModel(
      id: json['id'].toString(),
      serviceId: json['service_id'].toString(),
      providerId: json['provider_id'].toString(),
      startAt: DateTime.parse(json['start_at']),
      endAt: DateTime.parse(json['end_at']),
      status: json['status'],
    );
  }
}
```

Use `json_serializable` when model complexity grows.

Avoid accessing raw JSON throughout UI widgets.

---

## 11. Remote Data Sources

Remote data sources are responsible for API endpoint communication.

Example:

```dart
class BookingRemoteDataSource {
  final Dio dio;

  BookingRemoteDataSource({
    required this.dio,
  });

  Future<List<BookingModel>> getBookings() async {
    final response = await dio.get('/bookings/');

    final results = response.data['results'] as List;

    return results
        .map(
          (item) => BookingModel.fromJson(item),
        )
        .toList();
  }
}
```

The implementation must match the actual backend pagination and response format.

Do not put presentation logic inside remote data sources.

---

## 12. Repository Layer

Repositories provide a stable interface between the application and data sources.

Example contract:

```dart
abstract class BookingRepository {
  Future<List<Booking>> getBookings();

  Future<Booking> createBooking(
    Map<String, dynamic> request,
  );

  Future<void> cancelBooking(
    String bookingId,
  );
}
```

Repository implementation:

```dart
class BookingRepositoryImpl implements BookingRepository {
  final BookingRemoteDataSource remoteDataSource;

  BookingRepositoryImpl({
    required this.remoteDataSource,
  });

  @override
  Future<List<Booking>> getBookings() async {
    final models = await remoteDataSource.getBookings();

    return models.map((model) {
      return Booking(
        id: model.id,
        serviceId: model.serviceId,
        providerId: model.providerId,
        startAt: model.startAt,
        endAt: model.endAt,
        status: model.status,
      );
    }).toList();
  }

  @override
  Future<Booking> createBooking(
    Map<String, dynamic> request,
  ) async {
    // Submit through the remote data source
    // and map the response to a domain entity.
    throw UnimplementedError();
  }

  @override
  Future<void> cancelBooking(
    String bookingId,
  ) async {
    // Implement cancellation through the remote data source.
    throw UnimplementedError();
  }
}
```

The example shows the architecture. Complete implementations should use typed request models and domain entities.

---

## 13. API Error Handling

Dio exceptions should be translated into application-level errors.

Common HTTP status codes:

| Status | Meaning | Expected Behavior |
|---|---|---|
| 400 | Bad Request | Display validation errors |
| 401 | Unauthorized | Refresh token or reauthenticate |
| 403 | Forbidden | Display permission message |
| 404 | Not Found | Display unavailable resource |
| 409 | Conflict | Handle booking conflict |
| 422 | Unprocessable Entity | Handle validation if used by API |
| 429 | Too Many Requests | Respect retry guidance |
| 500 | Internal Server Error | Display generic error |
| 503 | Service Unavailable | Offer retry |

The backend may use different status codes for specific errors. The mobile application must follow the documented API contract.

Example:

```dart
try {
  final response = await dio.get('/bookings/');
  return response.data;
} on DioException catch (error) {
  throw ApiException.fromDio(error);
}
```

Do not expose internal server messages directly to customers.

---

## 14. API Response Standards

Pellora should maintain consistent API response structures.

Example successful response:

```json
{
  "id": "booking-123",
  "status": "confirmed",
  "start_at": "2026-12-20T10:00:00Z"
}
```

Example paginated response:

```json
{
  "count": 100,
  "next": "https://api.pellora.example/api/v1/bookings/?page=2",
  "previous": null,
  "results": []
}
```

Example validation response:

```json
{
  "detail": "Validation failed.",
  "errors": {
    "start_at": [
      "The selected time is unavailable."
    ]
  }
}
```

Actual response fields must remain consistent with the backend implementation.

---

## 15. Pagination

Large collections should use pagination.

Examples:

- Service listings.
- Provider listings.
- Booking history.
- Reviews.
- Notifications.

The mobile application should:

1. Load the first page.
2. Display available results.
3. Detect when more results are needed.
4. Load the next page.
5. Prevent duplicate requests.
6. Handle pagination errors.
7. Support refresh when appropriate.

Avoid loading large datasets in one request.

---

## 16. Date and Time Serialization

Pellora stores appointment timestamps in UTC.

The mobile application should serialize timestamps using ISO 8601.

Example:

```dart
final apiTimestamp = selectedDateTime
    .toUtc()
    .toIso8601String();
```

When displaying appointment times:

- Use the provider's business timezone.
- Respect the API timezone contract.
- Avoid assuming that device timezone equals provider timezone.
- Handle timezone conversion consistently.

The default business timezone is `Asia/Kolkata`.

---

## 17. File Uploads

The mobile application may upload:

- Profile images.
- Provider images where supported.
- Other approved documents.

Use multipart requests.

Example:

```dart
final formData = FormData.fromMap({
  'image': await MultipartFile.fromFile(
    imageFile.path,
    filename: 'profile.jpg',
  ),
});

await dio.post(
  '/profile/image/',
  data: formData,
);
```

Requirements:

- Validate file size.
- Validate supported formats.
- Handle upload progress.
- Handle network interruptions.
- Avoid exposing private file URLs.
- Follow backend upload restrictions.

---

## 18. Network Security

Security requirements:

1. Use HTTPS in staging and production.
2. Never hardcode production secrets.
3. Store tokens securely.
4. Avoid logging authentication headers.
5. Validate API responses.
6. Handle untrusted input safely.
7. Set appropriate timeouts.
8. Avoid unnecessary sensitive data transmission.
9. Keep dependencies updated.
10. Do not rely on client-side authorization alone.

---

## 19. API Testing

API integration tests should cover:

- Successful GET requests.
- Successful POST requests.
- Authentication headers.
- Token refresh.
- Unauthorized responses.
- Validation errors.
- Booking conflicts.
- Pagination.
- Network failures.
- File uploads.
- Response parsing.

Use mocked Dio responses for isolated tests.

Use staging or dedicated test environments for actual backend integration tests.

Never use production customer data in automated tests.

---

## 20. API Integration Rules

1. Use Dio for HTTP communication.
2. Centralize API configuration.
3. Use environment-specific base URLs.
4. Keep endpoint calls in remote data sources.
5. Use typed API models.
6. Keep repository responsibilities clear.
7. Centralize authentication handling.
8. Implement safe token refresh.
9. Translate API errors consistently.
10. Follow backend response contracts.
11. Use pagination for large collections.
12. Keep booking validation on the backend.

---

## 21. Related Documentation

- `technical/backend/api-standards.md`
- `technical/backend/api-documentation.md`
- `technical/backend/authentication-and-authorization.md`
- `technical/mobile/README.md`
- `technical/mobile/mobile-architecture.md`
- `technical/mobile/state-management.md`
- `technical/mobile/authentication.md`
- `technical/mobile/booking-workflow.md`
- `technical/mobile/error-handling.md`
- `technical/mobile/testing-strategy.md`