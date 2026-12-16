# Domain Glossary

## 1. Purpose

This document defines commonly used terms across the Pellora platform.

The glossary establishes consistent terminology for:

- Product requirements.
- Business discussions.
- Technical documentation.
- API design.
- Database models.
- Frontend and mobile interfaces.
- Testing and operational processes.

Developers, designers, product stakeholders, and operations teams should use these definitions consistently.

## 2. Platform Terminology

| Term | Definition |
|---|---|
| Pellora | Online booking platform for beauty, grooming, and wellness services. |
| Platform | The complete Pellora ecosystem, including backend, web, mobile, and supporting services. |
| Customer | A person who discovers and books services through Pellora. |
| Provider | A business or service professional offering bookable services. |
| Staff | A person associated with a provider who performs services. |
| Administrator | An authorized person responsible for platform-level operations. |
| Web application | Pellora's Angular-based browser application. |
| Mobile application | Pellora's Flutter-based mobile application. |
| Backend | The Django application responsible for APIs, business logic, authorization, and persistence. |
| API | The interface through which applications communicate with the backend. |
| Business rule | A rule defining how Pellora should behave in a particular business situation. |
| Domain | A business area with related concepts, rules, and responsibilities. |

## 3. Customer Terminology

| Term | Definition |
|---|---|
| Customer account | A registered account used to access customer functionality. |
| Customer profile | Personal and contact information associated with a customer. |
| Customer discovery | The process of finding providers and services. |
| Service search | Searching for services using names, categories, locations, or other supported criteria. |
| Booking history | A customer's historical and current bookings. |
| Saved provider | A provider a customer has bookmarked, if this feature is supported. |
| Notification preference | A customer's settings for receiving supported notifications. |
| Customer address | An address supplied by a customer for relevant booking operations. |
| Customer home service | A service appointment performed at the customer's home. |

## 4. Provider Terminology

| Term | Definition |
|---|---|
| Provider account | An account associated with a service provider. |
| Provider profile | Public-facing and business information about a provider. |
| Business profile | Information describing the provider's business. |
| Provider onboarding | The process of registering and configuring a provider on Pellora. |
| Provider approval | Administrative approval required for restricted provider operations, if applicable. |
| Provider status | The current operational state of a provider. |
| Provider studio | A physical location where a provider delivers services. |
| Service area | A geographic area within which a provider offers eligible services. |
| Provider schedule | The provider's configured business availability. |
| Provider dashboard | An interface for managing provider operations. |
| Provider suspension | A restriction placed on a provider's platform activity. |

## 5. Staff Terminology

| Term | Definition |
|---|---|
| Staff member | A person associated with a provider who may perform services. |
| Staff profile | Information about a staff member. |
| Staff assignment | The association between a staff member and a service or booking. |
| Staff availability | Time during which a staff member can accept eligible bookings. |
| Staff schedule | The working hours configured for a staff member. |
| Staff unavailability | A period during which a staff member cannot accept bookings. |
| Staff capacity | The amount of bookable work a staff member can accommodate under scheduling rules. |
| Staff deactivation | Making a staff member unavailable for new eligible assignments without deleting historical records. |

## 6. Service Catalog Terminology

| Term | Definition |
|---|---|
| Service | A bookable offering provided by a provider. |
| Service catalog | The collection of services offered by a provider or listed on the platform. |
| Service category | A classification used to organize services. |
| Service description | Information explaining what a service includes. |
| Service price | The configured price for a service. |
| Service duration | The expected time required to perform a service. |
| Service image | An image used to represent a service. |
| Service assignment | The association between a service and eligible staff members. |
| Active service | A service currently eligible for booking, subject to other rules. |
| Inactive service | A service unavailable for new bookings. |
| Location eligibility | The locations at which a service can be performed. |
| Service buffer | Additional time reserved before or after a service, if configured. |

## 7. Booking Terminology

| Term | Definition |
|---|---|
| Booking | A record representing a customer's request or appointment for a service. |
| Booking request | A submitted request awaiting confirmation or further processing. |
| Appointment | The scheduled service arrangement associated with a booking. |
| Booking ID | The unique identifier of a booking. |
| Booking reference | A human-readable reference for identifying a booking. |
| Booking status | The current state of a booking. |
| Booking confirmation | Acceptance of a booking request. |
| Booking cancellation | The process of cancelling an eligible booking. |
| Booking rescheduling | Changing the scheduled time or other permitted booking details. |
| Booking history | The record of booking events and changes. |
| Booking snapshot | A preserved representation of relevant booking information at a particular point in time. |
| Booking conflict | An overlap or other scheduling condition that prevents a booking. |
| Booking slot | A time interval offered for a possible appointment. |
| Booking capacity | The number of appointments that can be accommodated under applicable scheduling rules. |

### 7.1 Booking Status Values

Pellora uses the following booking status values:

| Status | Definition |
|---|---|
| `requested` | Booking request has been submitted. |
| `confirmed` | Booking has been accepted. |
| `completed` | Service has been completed. |
| `cancelled` | Booking has been cancelled. |
| `no_show` | The expected customer did not attend or receive the service as expected. |

The exact operational policy for no-show handling remains subject to product decisions.

## 8. Booking Location Terminology

| Term | Value | Definition |
|---|---|---|
| Provider location | `at_provider` | Service is performed at the provider's studio or business location. |
| Customer home | `at_customer_home` | Service is performed at the customer's home. |
| Event venue | `at_event_venue` | Service is performed at a designated event location. |

Additional terms:

| Term | Definition |
|---|---|
| Service location | The physical location where the service will be performed. |
| Venue address | The address of an event or other designated service location. |
| Travel fee | An additional charge associated with provider travel, if applicable. |
| Travel time | Time required for a provider or staff member to reach a service location. |
| Geolocation | Geographic coordinates representing a physical location. |
| Service coverage | The geographic area in which a provider accepts service requests. |

## 9. Availability and Scheduling Terminology

| Term | Definition |
|---|---|
| Availability | Time during which a provider or staff member may accept bookings. |
| Availability slot | A specific interval offered for booking. |
| Working hours | Configured periods during which a provider or staff member works. |
| Unavailable period | A period during which bookings cannot be accepted. |
| Schedule exception | A deviation from the normal working schedule. |
| Time slot | A defined interval that may be available for an appointment. |
| Buffer time | Additional time reserved around an appointment. |
| Overlapping booking | Two or more bookings whose time intervals conflict under applicable scheduling rules. |
| Scheduling conflict | A condition that prevents a requested appointment from being accepted. |
| Business timezone | The timezone used to interpret and display a provider's local schedule. |
| UTC | Coordinated Universal Time, used as the standard storage reference for timestamps. |
| Half-open interval | A time interval including its start and excluding its end: `[start, end)`. |

### 9.1 Timezone Convention

Pellora stores timestamps in UTC and displays appointment times in the relevant business timezone.

The default timezone is:

```text
Asia/Kolkata
```

## 10. Pricing and Financial Terminology

| Term | Definition |
|---|---|
| Base price | The configured price of a service before applicable adjustments. |
| Subtotal | The amount calculated before applicable taxes or additional charges, according to pricing rules. |
| Discount | An approved reduction in the payable amount. |
| Tax | A tax amount applicable under the relevant pricing and legal rules. |
| Additional fee | An explicitly defined charge added to the service amount. |
| Travel fee | A location-related charge, if applicable. |
| Total amount | The final calculated amount payable. |
| Currency | The monetary unit used for a financial transaction. |
| Price snapshot | The preserved price information associated with a booking. |
| Commission | A fee charged by Pellora or another party under an agreed commercial arrangement. |
| Provider earnings | The amount attributable to a provider under the applicable settlement model. |
| Settlement | The financial process of transferring collected funds to an eligible recipient. |
| Reconciliation | Comparing internal financial records with external transaction records. |

Monetary calculations must use decimal-safe representations.

## 11. Payment Terminology

| Term | Definition |
|---|---|
| Payment | A financial transaction associated with a booking or other supported operation. |
| Payment gateway | An external service that processes payment transactions. |
| Payment attempt | An individual attempt to collect payment. |
| Payment reference | An identifier associated with a payment transaction. |
| Payment status | The current state of a payment operation. |
| Checkout session | A payment provider session used to complete a transaction. |
| Payment verification | Backend validation of a payment result. |
| Webhook | An HTTP event sent by an external system to notify Pellora about an event. |
| Idempotency key | A key used to prevent duplicate execution of supported operations. |
| Chargeback | A payment reversal initiated through a card or payment dispute process. |
| Dispute | A contested financial transaction requiring investigation or resolution. |

### 11.1 Payment Status Values

The following values are proposed for payment operations:

| Status | Definition |
|---|---|
| `pending` | Payment operation has been initiated. |
| `processing` | Payment provider is processing the operation. |
| `succeeded` | Payment has been successfully collected. |
| `failed` | Payment attempt failed. |
| `cancelled` | Payment operation was cancelled. |
| `refunded` | Full refund has been completed. |
| `partially_refunded` | Part of the collected amount has been refunded. |

These are proposed values, not a finalized implementation contract.

## 12. Refund Terminology

| Term | Definition |
|---|---|
| Refund | Return of previously collected money. |
| Full refund | Return of the entire refundable amount. |
| Partial refund | Return of only part of the refundable amount. |
| Refund eligibility | Conditions determining whether a refund is allowed. |
| Refund amount | Amount approved for return. |
| Refund request | A request to initiate a refund operation. |
| Refund reference | Identifier associated with a refund transaction. |
| Refund status | Current state of a refund operation. |
| Refund reconciliation | Comparing Pellora refund records with payment provider records. |
| Refund failure | A refund operation that did not complete successfully. |

### 12.1 Refund Status Values

Proposed refund status values:

| Status | Definition |
|---|---|
| `pending` | Refund request created. |
| `processing` | Refund is being processed. |
| `succeeded` | Refund completed successfully. |
| `failed` | Refund operation failed. |
| `cancelled` | Refund operation was cancelled where supported. |

Refund status is separate from booking status.

## 13. Notification Terminology

| Term | Definition |
|---|---|
| Notification | A message communicating a platform event or update. |
| In-app notification | A notification displayed inside a Pellora application. |
| Push notification | A notification delivered through a mobile push service. |
| Email notification | A notification delivered through email. |
| WhatsApp click-to-chat | A user-initiated WhatsApp conversation opened through a supported link. |
| Notification event | An application event that may trigger a notification. |
| Notification preference | A setting controlling supported notification categories or channels. |
| Delivery attempt | An attempt to send a notification through a channel. |
| Device token | A token identifying an application installation for push delivery. |
| Firebase Cloud Messaging | The push messaging service planned for mobile notifications. |
| Read status | Whether a user has marked an in-app notification as read. |
| Delivery status | The recorded state of a notification delivery attempt. |

Read status and delivery status are separate concepts.

## 14. Review and Rating Terminology

| Term | Definition |
|---|---|
| Review | Customer feedback associated with an eligible booking. |
| Rating | A numeric assessment of a service experience. |
| Review moderation | The process of reviewing content for policy compliance. |
| Published review | A review approved for public display. |
| Hidden review | A review not currently visible to ordinary users. |
| Provider response | A provider's reply to a customer review. |
| Rating aggregate | A calculated summary of eligible ratings. |
| Review eligibility | Conditions determining whether a customer may submit a review. |

The proposed initial rating scale is 1–5 stars.

## 15. Authentication and Security Terminology

| Term | Definition |
|---|---|
| Authentication | Verification of a user's identity. |
| Authorization | Determination of whether a user may perform an operation. |
| Access token | A credential used to access protected API resources. |
| Refresh token | A credential used to obtain a new access token. |
| JWT | JSON Web Token, a token format used for authentication. |
| Role-based access control | Authorization based on assigned roles. |
| Object-level permission | Authorization based on access to a particular resource. |
| Least privilege | Granting only the permissions necessary for a task. |
| Audit log | A record of important actions and changes. |
| Sensitive data | Information requiring additional protection. |
| Secret | A confidential credential used to authenticate or authorize a system. |
| Rate limiting | Restricting the frequency of requests. |
| CORS | Cross-Origin Resource Sharing, a browser security mechanism controlling cross-origin requests. |
| CSRF | Cross-Site Request Forgery, an attack involving unauthorized requests made using a user's authenticated browser context. |
| XSS | Cross-Site Scripting, an attack involving execution of untrusted scripts in a user's browser context. |

## 16. API and Technical Terminology

| Term | Definition |
|---|---|
| REST API | An HTTP-based API organized around resources and standard HTTP methods. |
| Endpoint | A specific API operation identified by its path and HTTP method. |
| Request | Data sent by a client to the backend. |
| Response | Data returned by the backend. |
| Serializer | A component used to validate and transform API data in Django REST Framework. |
| Validation | Checking whether submitted data satisfies defined requirements. |
| HTTP status code | A numeric response indicating the outcome of an HTTP request. |
| Pagination | Dividing a large result set into smaller pages. |
| Filtering | Restricting results according to selected criteria. |
| Sorting | Ordering results by supported fields. |
| OpenAPI | A specification for describing HTTP APIs. |
| Swagger UI | A browser interface for exploring and testing documented APIs. |
| API version | A version identifier used to manage API compatibility. |
| Request ID | An identifier used to correlate a request across application components. |
| Trace ID | An identifier used to correlate operations in distributed tracing. |
| Idempotent operation | An operation that produces the same intended effect when safely repeated. |

## 17. Database Terminology

| Term | Definition |
|---|---|
| Database | The system used to persist structured application data. |
| PostgreSQL | The relational database used by Pellora. |
| Django ORM | Django's object-relational mapping system. |
| Model | A Django class representing a database entity. |
| Table | A database structure containing records. |
| Record | A stored row in a database table. |
| Primary key | A field that uniquely identifies a record. |
| Foreign key | A field referencing another database record. |
| Constraint | A database rule enforcing data integrity. |
| Index | A database structure that improves query performance. |
| Migration | A version-controlled database schema change. |
| Transaction | A group of database operations managed as a single unit of work. |
| Atomic operation | An operation that either completes fully or does not take effect. |
| Exclusion constraint | A PostgreSQL constraint that prevents conflicting records according to specified conditions. |
| Soft deletion | Marking a record as deleted or inactive without physically removing it. |
| Data retention | Rules governing how long information is stored. |

## 18. Infrastructure and Operations Terminology

| Term | Definition |
|---|---|
| Repository | A version-controlled project containing source code or documentation. |
| Docker | A platform for building and running containerized applications. |
| Docker Compose | A tool for defining and running multi-container applications. |
| CI | Continuous Integration, the automated validation of code changes. |
| CD | Continuous Delivery or Continuous Deployment, depending on the deployment process. |
| Pipeline | An automated sequence of build, test, validation, and deployment steps. |
| Environment | A configured application context such as development, staging, or production. |
| Development environment | The environment used for local development. |
| Staging environment | A pre-production environment used for validation. |
| Production environment | The live environment serving real users. |
| Deployment | Releasing an application version into an environment. |
| Release | A version of an application made available for use. |
| Rollback | Returning an application deployment to a previous version. |
| Backup | A recoverable copy of data or system state. |
| Disaster recovery | Processes for restoring service after a major incident. |
| Monitoring | Continuous observation of application and infrastructure health. |
| Observability | The ability to understand system behavior using logs, metrics, and traces. |
| Alert | A notification generated when a monitored condition requires attention. |
| Health check | An operation used to determine whether a service is functioning or ready. |

## 19. Application-Specific Terminology

| Term | Definition |
|---|---|
| Angular | The TypeScript framework used for Pellora's web frontend. |
| TypeScript | The programming language used by the Angular frontend. |
| Flutter | The framework used to build Pellora's mobile application. |
| Dart | The programming language used by Flutter. |
| Django | The Python web framework used for Pellora's backend. |
| Django REST Framework | The toolkit used to build Pellora's REST APIs. |
| Simple JWT | The Django REST Framework authentication package used for JWT support. |
| Riverpod | A state-management solution planned for Flutter. |
| GoRouter | A routing solution planned for Flutter. |
| Dio | An HTTP client planned for Flutter API communication. |
| RxJS | A reactive programming library used by Angular. |
| Playwright | An end-to-end browser testing framework. |
| pytest | A Python testing framework. |
| Flutter Test | The Flutter testing framework. |
| Firebase Cloud Messaging | The planned push notification delivery service. |
| drf-spectacular | A Django REST Framework OpenAPI schema generation tool. |

## 20. Common Abbreviations

| Abbreviation | Full Form |
|---|---|
| API | Application Programming Interface |
| CI | Continuous Integration |
| CD | Continuous Delivery / Continuous Deployment |
| CRUD | Create, Read, Update, Delete |
| DB | Database |
| DRF | Django REST Framework |
| FCM | Firebase Cloud Messaging |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| ID | Identifier |
| JSON | JavaScript Object Notation |
| JWT | JSON Web Token |
| ORM | Object-Relational Mapping |
| PCI | Payment Card Industry |
| PII | Personally Identifiable Information |
| QA | Quality Assurance |
| REST | Representational State Transfer |
| SDK | Software Development Kit |
| SQL | Structured Query Language |
| TLS | Transport Layer Security |
| UTC | Coordinated Universal Time |
| UUID | Universally Unique Identifier |
| UX | User Experience |

## 21. Naming Conventions

The following naming conventions should be used consistently.

### 21.1 Business Terminology

Prefer:

- Customer instead of client when referring to a person booking services.
- Provider instead of vendor when referring to a service business.
- Staff member instead of employee unless an employment relationship is explicitly relevant.
- Booking instead of order when referring to a service appointment.
- Service instead of product when referring to a bookable offering.
- Refund instead of reversal when money is returned to a customer.

### 21.2 Status Naming

Use lowercase `snake_case` for status values.

Examples:

```text
requested
confirmed
completed
cancelled
no_show
```

### 21.3 Location Naming

Use the established booking location values:

```text
at_provider
at_customer_home
at_event_venue
```

### 21.4 Technical Naming

Use naming conventions appropriate to each technology:

- Python and Django: `snake_case`.
- TypeScript: follow Angular conventions.
- Dart: `lowerCamelCase` for variables and methods.
- JSON API fields: `snake_case`, as the proposed shared API convention.
- Database tables and columns: follow Django model and migration conventions.

Actual naming should remain consistent across API serializers, database models, and application clients.

## 22. Glossary Maintenance

The glossary should evolve alongside Pellora's domain model.

When a new business concept is introduced:

1. Define the concept in the relevant domain document.
2. Add the term to this glossary.
3. Use the same terminology in API and database documentation.
4. Review frontend and mobile labels for consistency.
5. Update tests and examples where terminology changes.
6. Avoid introducing duplicate terms for the same concept.

When a term changes meaning, update the relevant domain documentation and assess its impact on existing data and APIs.

---

**Document status:** Initial domain glossary.

**Important:** This glossary establishes shared terminology. Proposed statuses, features, and business policies remain subject to confirmation in their respective domain documents.