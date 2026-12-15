# Pellora – Application Architecture

## 1. Introduction

This document describes the internal architecture of the three primary Pellora applications:

1. Backend – Django and Django REST Framework.
2. Web Frontend – Angular and TypeScript.
3. Mobile Application – Flutter and Dart.

Each application has independent responsibilities but works together through a centralized REST API.

The architecture follows separation of concerns, modular development and reusable business logic.

## 2. Application Overview

| Application | Repository | Technology | Responsibility |
|---|---|---|---|
| Backend | `pellora-back` | Python, Django, DRF | Business logic and APIs |
| Frontend | `pellora-front` | Angular, TypeScript | Web interface |
| Mobile | `pellora-app` | Flutter, Dart | Mobile interface |
| Documentation | `pellora-docs` | Markdown | Technical documentation |

## 3. Backend Architecture

### 3.1 Technology

- Python
- Django
- Django REST Framework
- PostgreSQL
- Simple JWT
- drf-spectacular

### 3.2 Architectural Pattern

The backend follows a modular layered architecture.

Responsibilities are separated into:

1. API Layer.
2. Serializer Layer.
3. Service Layer.
4. Model Layer.
5. Database Layer.

### 3.3 Backend Architecture Diagram

```mermaid
flowchart TB
    CLIENT["Angular / Flutter Client"]

    subgraph DJANGO["Django Backend"]
        API["API Layer<br/>DRF Views and ViewSets"]
        SERIALIZER["Serializer Layer<br/>Validation and Transformation"]
        SERVICE["Service Layer<br/>Business Logic"]
        MODEL["Model Layer<br/>Django ORM"]
    end

    DB[("PostgreSQL")]

    CLIENT --> API
    API --> SERIALIZER
    SERIALIZER --> SERVICE
    SERVICE --> MODEL
    MODEL --> DB
```

### 3.4 Backend Layer Responsibilities

| Layer | Responsibility |
|---|---|
| API Layer | Handles HTTP requests and responses |
| Serializer Layer | Validates and transforms request data |
| Service Layer | Implements business operations |
| Model Layer | Defines database entities and relationships |
| Database Layer | Stores and retrieves persistent data |

### 3.5 Backend Applications

The backend is divided into Django applications.

| Django App | Responsibility |
|---|---|
| `accounts` | Users, authentication and roles |
| `businesses` | Business profiles and staff |
| `catalog` | Service categories and services |
| `bookings` | Booking lifecycle management |
| `availability` | Working hours and slot calculations |
| `notifications` | Notifications and reminders |
| `reviews` | Ratings and feedback |
| `payments` | Payment integration (future) |

Each application should maintain its own models, serializers, views, URLs, services and tests where applicable.

## 4. Frontend Architecture

### 4.1 Technology

- Angular
- TypeScript
- Angular Router
- Angular HttpClient
- RxJS
- Angular Forms
- Angular PWA
- OpenAPI-generated or maintained API types

### 4.2 Architectural Pattern

The frontend follows a feature-based architecture.

The application is divided into:

1. Core Module.
2. Shared Components.
3. Feature Areas.
4. Routing.
5. API Services.
6. Authentication and Authorization.

Use Angular standalone components and route-level lazy loading as the preferred approach.

### 4.3 Frontend Architecture Diagram

```mermaid
flowchart TB
    USER["User"]

    subgraph ANGULAR["Angular Application"]
        APP["Application Bootstrap"]

        CORE["Core<br/>Authentication, Guards, Interceptors"]

        SHARED["Shared<br/>Components, Pipes, Directives"]

        ROUTER["Angular Router"]

        subgraph FEATURES["Feature Areas"]
            AUTH["Authentication"]
            BOOKING["Customer Booking"]
            PROVIDER["Provider Dashboard"]
            ADMIN["Admin Dashboard"]
        end

        API["API Services<br/>HttpClient"]
    end

    BACKEND["Django REST API"]

    USER --> APP
    APP --> CORE
    APP --> SHARED
    APP --> ROUTER
    ROUTER --> FEATURES
    FEATURES --> API
    API --> BACKEND
```

### 4.4 Frontend Responsibilities

| Area | Responsibility |
|---|---|
| Core | Application-wide services and configuration |
| Shared | Reusable UI components |
| Authentication | Login, registration and session management |
| Booking | Customer booking experience |
| Provider | Provider business management |
| Admin | Platform administration |
| API Services | Communication with backend APIs |
| Routing | Navigation and route protection |

### 4.5 State Management

Use Angular signals for local and shared UI state where appropriate.

Use RxJS for asynchronous operations and reactive data flows.

Use a dedicated state management solution such as NgRx only when application complexity justifies it.

Server data should be loaded through API services with appropriate caching and loading-state management.

## 5. Mobile Architecture

### 5.1 Technology

- Flutter
- Dart
- Flutter Material
- HTTP client such as Dio
- Riverpod or another selected state management solution
- GoRouter
- Flutter Secure Storage

### 5.2 Architectural Pattern

The Flutter application follows a feature-based layered architecture.

Primary layers:

1. Presentation Layer.
2. Application Layer.
3. Domain Layer.
4. Data Layer.

### 5.3 Mobile Architecture Diagram

```mermaid
flowchart TB
    USER["Mobile User"]

    subgraph FLUTTER["Flutter Application"]
        PRESENTATION["Presentation Layer<br/>Screens and Widgets"]
        APPLICATION["Application Layer<br/>State and Controllers"]
        DOMAIN["Domain Layer<br/>Entities and Use Cases"]
        DATA["Data Layer<br/>Repositories and Data Sources"]
        API["API Client"]
        STORAGE["Local Secure Storage"]
    end

    BACKEND["Django REST API"]

    USER --> PRESENTATION
    PRESENTATION --> APPLICATION
    APPLICATION --> DOMAIN
    DOMAIN --> DATA
    DATA --> API
    DATA --> STORAGE
    API --> BACKEND
```

### 5.4 Mobile Responsibilities

| Layer | Responsibility |
|---|---|
| Presentation | Screens, widgets and user interaction |
| Application | State management and application workflows |
| Domain | Business entities and use cases |
| Data | Repository implementations and data sources |
| API Client | HTTP communication |
| Secure Storage | Secure local token storage |

### 5.5 Mobile Platform Support

The mobile application should support:

- Android.
- iOS.

Platform-specific features should be isolated from shared application logic.

## 6. Shared Backend and API Architecture

Both Angular and Flutter use the same backend.

The backend provides a single source of business logic.

```mermaid
flowchart TB
    WEB["Angular Web Application"]
    MOBILE["Flutter Mobile Application"]

    API["Django REST Framework"]

    subgraph SERVICES["Backend Services"]
        ACCOUNT["Account Services"]
        BUSINESS["Business Services"]
        BOOKING["Booking Services"]
        AVAILABILITY["Availability Services"]
        NOTIFICATION["Notification Services"]
    end

    DB[("PostgreSQL")]

    WEB --> API
    MOBILE --> API

    API --> SERVICES
    SERVICES --> DB
```

Important rules:

- Do not duplicate booking business logic in Angular and Flutter.
- Both clients must follow the same API contracts.
- API validation must happen on the backend.
- Client applications must not connect directly to PostgreSQL.
- API response structures should remain consistent.

## 7. Authentication Architecture

Pellora uses JWT-based authentication.

The backend is responsible for:

- Credential validation.
- Access token generation.
- Refresh token generation.
- Token validation.
- Token expiration.
- Role-based authorization.

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Angular / Flutter
    participant API as Django API
    participant DB as PostgreSQL

    U->>C: Enter login credentials
    C->>API: POST /api/v1/auth/login/
    API->>DB: Validate account
    DB-->>API: Account information
    API-->>C: Access and refresh tokens
    C->>C: Store tokens securely
    C->>API: Request protected resource
    API->>API: Validate access token
    API-->>C: Return authorized response
```

Token storage must follow platform-specific security requirements.

For the web application, prefer secure, HttpOnly cookies where the authentication architecture supports them.

For Flutter, use secure platform storage.

## 8. Application Routing

### 8.1 Angular Routes

Proposed route structure:

| Route | Description |
|---|---|
| `/` | Home |
| `/login` | Customer and provider login |
| `/register` | Registration |
| `/businesses` | Business discovery |
| `/businesses/:id` | Business profile |
| `/booking` | Booking process |
| `/my-bookings` | Customer appointments |
| `/provider/dashboard` | Provider dashboard |
| `/provider/bookings` | Provider appointments |
| `/provider/services` | Service management |
| `/provider/staff` | Staff management |
| `/admin/dashboard` | Admin dashboard |

### 8.2 Flutter Navigation

The mobile application should use a structured navigation system.

Proposed navigation areas:

- Home.
- Discover.
- Bookings.
- Notifications.
- Profile.

Provider-specific navigation should be displayed according to the authenticated user's role and permissions.

## 9. Internationalization

Pellora initially supports:

- English.
- Hindi.
- Gujarati.

### Angular

Use Angular's supported internationalization approach or a translation library selected during frontend setup.

### Flutter

Use Flutter's localization framework with generated localization resources.

Translation content should remain separate from application logic.

## 10. Error Handling

All applications should follow consistent error-handling principles.

### Backend

- Validate requests.
- Return appropriate HTTP status codes.
- Use consistent API error structures.
- Log application errors without exposing sensitive information.

### Angular

- Use HTTP interceptors for common HTTP error handling.
- Display meaningful user-facing messages.
- Handle authentication expiration.

### Flutter

- Handle network failures.
- Handle API validation errors.
- Display appropriate error states.
- Handle authentication expiration.

## 11. Testing Architecture

| Application | Testing Tools | Testing Scope |
|---|---|---|
| Backend | pytest, pytest-django | Models, services, APIs and permissions |
| Frontend | Angular testing tools | Components, services and routing |
| Mobile | Flutter Test | Widgets, state and application logic |
| Integration | API integration tests | Client and backend communication |

Critical booking and availability operations must have dedicated automated tests.

## 12. Architecture Development Guidelines

The following guidelines apply to all applications:

1. Keep application responsibilities separated.
2. Avoid duplicating business logic.
3. Use reusable services and components.
4. Follow consistent naming conventions.
5. Validate data at appropriate boundaries.
6. Keep API contracts documented.
7. Implement authorization on the backend.
8. Write tests for important functionality.
9. Avoid unnecessary architectural complexity.
10. Document significant architectural changes.

## 13. Related Documentation

| Document | Description |
|---|---|
| `system-architecture.md` | Overall system architecture |
| `infrastructure-architecture.md` | Infrastructure and deployment |
| `../backend/README.md` | Backend architecture |
| `../frontend/README.md` | Angular architecture |
| `../mobile/README.md` | Flutter architecture |
| `../api/README.md` | API architecture |

---

**Project:** Pellora  
**Backend:** Python, Django, Django REST Framework  
**Database:** PostgreSQL  
**Frontend:** Angular, TypeScript  
**Mobile:** Flutter, Dart  
**Architecture:** Modular Layered Architecture