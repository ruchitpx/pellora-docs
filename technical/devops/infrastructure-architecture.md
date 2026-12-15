# Infrastructure Architecture

## 1. Purpose

This document describes the infrastructure architecture required to operate Pellora across development, testing, staging, and production environments.

It defines:

- Application hosting architecture.
- Backend and frontend deployment components.
- Database infrastructure.
- Network architecture.
- Storage and media handling.
- External service connectivity.
- Security boundaries.
- Scalability and availability considerations.
- Monitoring, logging, and backup requirements.

The production hosting provider and deployment platform have not yet been finalized. This document therefore describes a provider-neutral architecture that can be implemented using a suitable cloud or hosting platform.

---

## 2. Infrastructure Objectives

Pellora infrastructure should support the following objectives:

1. Reliable access for customers, providers, and administrators.
2. Secure communication between applications and backend services.
3. Centralized business logic through the Django backend.
4. Reliable PostgreSQL database operations.
5. Independent deployment of frontend and backend applications.
6. Support for Flutter mobile applications.
7. Secure storage of uploaded files and media.
8. Scalable application hosting.
9. Automated deployment and recovery procedures.
10. Reasonable infrastructure costs during the initial launch.

Infrastructure should remain simple during the initial pilot and evolve as traffic and operational requirements increase.

---

## 3. High-Level Infrastructure Architecture

Pellora uses a centralized backend architecture.

Angular and Flutter clients communicate with the same Django REST API.

```mermaid
flowchart TB
    subgraph Clients["Client Applications"]
        C["Customer Browser"]
        P["Provider Dashboard"]
        A["Admin Dashboard"]
        M["Flutter Mobile App"]
    end

    subgraph Edge["Public Entry Layer"]
        DNS["DNS"]
        CDN["CDN / Static Asset Delivery"]
        WAF["Firewall / WAF"]
        LB["Load Balancer / Reverse Proxy"]
    end

    subgraph Application["Application Infrastructure"]
        FE["Angular Frontend Hosting"]
        API["Django REST API"]
        WORKER["Background Workers"]
        SCHEDULER["Scheduled Tasks"]
    end

    subgraph Data["Data Infrastructure"]
        DB[("PostgreSQL")]
        CACHE[("Redis - Optional")]
        STORAGE["Object Storage"]
    end

    subgraph External["External Services"]
        EMAIL["Email Provider"]
        PUSH["Push Notification Service"]
        WHATSAPP["WhatsApp"]
        MAPS["Maps Provider - Future"]
        PAYMENTS["Payment Provider - Future"]
    end

    C --> DNS
    P --> DNS
    A --> DNS
    M --> DNS

    DNS --> CDN
    DNS --> WAF
    CDN --> FE
    WAF --> LB

    FE --> LB
    LB --> API
    M --> API

    API --> DB
    API --> CACHE
    API --> STORAGE
    API --> WORKER

    WORKER --> DB
    WORKER --> CACHE
    WORKER --> EMAIL
    WORKER --> PUSH
    WORKER --> WHATSAPP

    API --> MAPS
    API --> PAYMENTS
```

The diagram represents logical responsibilities. The actual infrastructure may combine or separate these components depending on the selected hosting platform.

---

## 4. Infrastructure Components

### 4.1 DNS

DNS maps Pellora domain names to the appropriate infrastructure endpoints.

Example domains:

| Domain | Purpose |
|---|---|
| `example.com` | Main website |
| `www.example.com` | Public website |
| `api.example.com` | Backend API |
| `staging.example.com` | Staging frontend |
| `staging-api.example.com` | Staging backend |

These are illustrative domains and must be replaced with the actual registered domains.

DNS responsibilities include:

- Domain resolution.
- Routing users to frontend hosting.
- Routing API requests to backend infrastructure.
- Supporting staging and production environments.
- Managing DNS records during infrastructure changes.

Use appropriate DNS security and access controls.

### 4.2 CDN

A Content Delivery Network can distribute static frontend assets closer to users.

Potential benefits:

- Faster asset delivery.
- Reduced load on frontend hosting.
- Improved caching.
- Better handling of static traffic.

Suitable CDN content includes:

- JavaScript bundles.
- CSS files.
- Fonts.
- Public images.
- Versioned static assets.

Private customer media must not be exposed through public caching rules.

### 4.3 Firewall and Web Application Firewall

A firewall controls network traffic entering and leaving infrastructure.

A Web Application Firewall (WAF), where available, can provide additional protection against common web attacks.

Security responsibilities include:

- Restricting unnecessary public ports.
- Filtering suspicious HTTP requests.
- Applying rate limits.
- Protecting administrative endpoints.
- Restricting database network access.
- Preventing direct public access to internal services.

A WAF does not replace application-level validation, authentication, or authorization.

### 4.4 Load Balancer and Reverse Proxy

The load balancer or reverse proxy routes incoming API requests to available backend instances.

Responsibilities include:

- HTTPS termination where appropriate.
- Request routing.
- Health checks.
- Backend instance distribution.
- Connection management.
- Forwarding required request headers.

The architecture may initially use one backend instance behind a reverse proxy.

Multiple backend instances can be introduced when traffic or availability requirements justify them.

---

## 5. Frontend Infrastructure

The Angular application is built into static files and served through suitable web hosting infrastructure.

### 5.1 Frontend Deployment

The frontend deployment process includes:

1. Install dependencies.
2. Run linting and tests.
3. Build the production application.
4. Publish the generated files.
5. Configure the web server or hosting platform.
6. Configure SPA routing fallback.
7. Verify frontend availability.

### 5.2 Frontend Hosting Options

Possible hosting approaches include:

- Static website hosting.
- Object storage with CDN delivery.
- Containerized Nginx hosting.
- A managed frontend hosting platform.

The final choice should consider cost, deployment simplicity, availability, and operational requirements.

### 5.3 Frontend Routing

Angular uses client-side routing.

The web server must return the Angular application entry point for supported frontend routes.

For example:

```text
/
 /login
 /register
 /services
 /providers
 /bookings
 /provider/dashboard
 /admin
```

Without SPA fallback configuration, direct navigation to a frontend route may return a server-side 404 error.

---

## 6. Backend Infrastructure

The Django backend provides the central application API.

It handles:

- Authentication.
- Authorization.
- Customer management.
- Provider management.
- Service management.
- Booking creation and updates.
- Availability calculations.
- Pricing validation.
- Notification orchestration.
- Administrative operations.

### 6.1 Backend Deployment Model

A typical deployment consists of:

```text
Internet
   |
   v
Reverse Proxy / Load Balancer
   |
   v
Django Application Server
   |
   +---- PostgreSQL
   |
   +---- Redis (optional)
   |
   +---- Object Storage
   |
   +---- Background Worker
```

The Django application should run through a production application server rather than the development server.

### 6.2 Backend Scaling

The backend should be designed to support multiple application instances.

Requirements include:

- Shared database.
- Shared object storage.
- Centralized configuration.
- Shared cache where needed.
- Stateless request handling where practical.
- No dependence on local instance files for persistent data.

Authentication and session architecture must remain compatible with multiple backend instances.

### 6.3 Background Processing

Long-running tasks should be processed outside normal HTTP request handling.

Examples:

- Email delivery.
- Push notification delivery.
- Reminder scheduling.
- Expensive report generation.
- Bulk data processing.

A background worker and task queue may be introduced when required.

The task system should support retries, failure tracking, and safe duplicate handling where appropriate.

---

## 7. Database Infrastructure

PostgreSQL is Pellora's primary relational database.

It stores:

- User accounts.
- Customer profiles.
- Provider profiles.
- Services.
- Staff information.
- Availability.
- Bookings.
- Booking locations.
- Notification records.
- Payment records when payment processing is introduced.
- Audit information.

### 7.1 Database Architecture

```mermaid
flowchart TB
    API["Django API Instances"]
    WORKER["Background Workers"]
    DB[("PostgreSQL Primary")]
    BACKUP["Backup Storage"]
    MON["Database Monitoring"]

    API --> DB
    WORKER --> DB
    DB --> BACKUP
    DB --> MON
```

### 7.2 Database Requirements

Production database infrastructure should provide:

- Persistent storage.
- Restricted network access.
- Authentication.
- Automated backups.
- Recovery procedures.
- Monitoring.
- Connection management.
- Migration support.

A managed PostgreSQL service may reduce operational responsibilities, but a self-managed database is also possible.

### 7.3 Database Connection Management

The backend must use appropriate database connection settings.

Consider:

- Maximum database connections.
- Application instance count.
- Connection pooling where necessary.
- Connection timeouts.
- Idle connection management.
- Database resource limits.

The total number of connections from all application instances and workers must remain within database capacity.

### 7.4 Booking Consistency

Booking availability and conflict prevention must be enforced by the backend and database.

Important rules:

- Booking operations must use database transactions where required.
- Overlapping active bookings for the same staff member must be prevented.
- PostgreSQL exclusion constraints should be used where applicable.
- Availability must be recalculated by the backend.
- Frontend availability checks are informational and cannot guarantee a booking slot.

The database remains the authoritative persistence layer.

---

## 8. Cache Infrastructure

Redis may be introduced for caching, background task coordination, or temporary application data.

Potential use cases:

- Frequently accessed service data.
- Provider discovery results.
- Rate limiting.
- Background task queues.
- Temporary verification codes.
- Short-lived application data.

Caching must not replace PostgreSQL as the authoritative booking store.

### 8.1 Cache Rules

- Define expiration policies.
- Avoid caching sensitive data unnecessarily.
- Invalidate data when important records change.
- Avoid relying on cache for booking conflict prevention.
- Monitor memory consumption.
- Restrict Redis network access.
- Require authentication and encryption where supported.

Redis is optional for the initial deployment and should be introduced when a clear requirement exists.

---

## 9. File and Media Storage

Pellora may store:

- Provider profile images.
- Service images.
- Customer-uploaded images.
- Documents.
- Other application media.

### 9.1 Storage Architecture

Object storage is recommended for persistent media when the application moves beyond a basic local deployment.

```mermaid
flowchart LR
    CLIENT["Client Application"]
    API["Django API"]
    STORAGE["Private or Public Object Storage"]
    CDN["CDN"]

    CLIENT --> API
    API --> STORAGE
    STORAGE --> CDN
    CDN --> CLIENT
```

### 9.2 Storage Rules

- Do not rely on application container filesystems for persistent uploads.
- Validate file types and sizes.
- Generate safe object names.
- Restrict private media access.
- Use signed URLs where appropriate.
- Apply retention policies.
- Protect uploads against unauthorized access.
- Back up important media according to business requirements.

Public service images and private customer documents must have different access policies.

Refer to the backend file storage and media documentation for application-level implementation details.

---

## 10. Network Architecture

Infrastructure should use separate public and private network boundaries where supported.

### 10.1 Public Components

Potentially public components include:

- DNS endpoints.
- CDN.
- Public frontend.
- HTTPS reverse proxy.
- Public API endpoint.

### 10.2 Private Components

The following should normally remain private:

- PostgreSQL database.
- Redis.
- Background workers.
- Internal administration services.
- Internal monitoring endpoints.
- Private storage management interfaces.

### 10.3 Network Flow

```mermaid
flowchart TB
    INTERNET["Public Internet"]

    subgraph PUBLIC["Public Network"]
        CDN["CDN / Frontend"]
        PROXY["HTTPS Reverse Proxy"]
    end

    subgraph PRIVATE["Private Application Network"]
        API["Django Backend"]
        WORKER["Background Worker"]
    end

    subgraph DATA["Private Data Network"]
        DB[("PostgreSQL")]
        REDIS[("Redis")]
        STORAGE["Object Storage"]
    end

    INTERNET --> CDN
    INTERNET --> PROXY

    PROXY --> API
    API --> DB
    API --> REDIS
    API --> STORAGE

    API --> WORKER
    WORKER --> DB
    WORKER --> REDIS
```

### 10.4 Network Security Rules

- Use HTTPS for public application traffic.
- Do not expose PostgreSQL directly to the internet.
- Do not expose Redis directly to the internet.
- Restrict administrative access.
- Allow only required service-to-service communication.
- Keep internal ports private.
- Use secure remote administration methods.
- Review firewall rules periodically.

---

## 11. Mobile Application Infrastructure

The Flutter application is distributed through mobile application distribution channels.

The mobile application does not require a separate business backend.

It communicates with the same Django REST API used by the Angular application.

### 11.1 Mobile Request Flow

```mermaid
flowchart LR
    APP["Flutter App"]
    DNS["DNS"]
    API["Django REST API"]
    DB[("PostgreSQL")]
    PUSH["Push Notification Service"]

    APP --> DNS
    DNS --> API
    API --> DB
    API --> PUSH
    PUSH --> APP
```

### 11.2 Mobile Infrastructure Requirements

- Public HTTPS API endpoint.
- Authentication and authorization.
- Device registration for push notifications.
- Secure token storage on devices.
- Environment-specific API configuration.
- Mobile release signing.
- App distribution and release management.

### 11.3 Push Notification Flow

The backend should initiate push notifications through the configured notification provider.

The mobile application receives notifications through the platform notification services.

Notification delivery must not be treated as proof that a booking was successfully created, confirmed, or updated.

The backend remains the source of truth for booking status.

---

## 12. External Service Infrastructure

Pellora may connect to external providers.

| Service | Purpose | Status |
|---|---|---|
| Email provider | Booking confirmations and reminders | Planned integration |
| Firebase Cloud Messaging | Push notifications | Planned integration |
| WhatsApp | Customer-provider communication | Click-to-chat initially |
| Maps provider | Location and distance features | Future |
| Payment provider | Online payment processing | Future |

External integrations should use secure credentials and environment-specific configuration.

### 12.1 Integration Reliability

External services may be unavailable.

The application should:

- Handle timeouts.
- Retry transient failures carefully.
- Record integration failures.
- Avoid duplicate operations.
- Track delivery status where supported.
- Keep booking operations independent of nonessential notification delivery.

A temporary email or push notification failure should not invalidate a successfully committed booking.

---

## 13. Security Architecture

Security must be applied across all infrastructure layers.

### 13.1 Application Security

- Enforce backend authentication.
- Apply role-based authorization.
- Validate all incoming data.
- Protect sensitive endpoints.
- Configure CORS and CSRF correctly.
- Keep dependencies updated.
- Disable production debug mode.

### 13.2 Infrastructure Security

- Restrict public ports.
- Use private networking for databases.
- Apply HTTPS.
- Protect deployment credentials.
- Limit administrative access.
- Monitor infrastructure events.
- Apply operating system and runtime updates.

### 13.3 Data Security

- Protect database credentials.
- Encrypt network communication.
- Use encrypted backups where supported.
- Restrict access to customer data.
- Apply appropriate data retention policies.
- Avoid logging passwords, tokens, or sensitive personal information.

### 13.4 Secrets

Secrets must not be committed to Git or embedded in frontend and mobile bundles.

Use protected environment configuration or a dedicated secrets manager.

Refer to the secrets management documentation.

---

## 14. Scalability Strategy

Pellora should scale incrementally based on observed usage.

### 14.1 Initial Stage

For the initial pilot:

- One production backend deployment.
- One PostgreSQL instance.
- Static Angular hosting.
- Basic object storage if media uploads are required.
- Basic monitoring and backups.
- Background workers only for required asynchronous operations.

Avoid introducing unnecessary infrastructure before the application needs it.

### 14.2 Growth Stage

As usage increases:

- Add backend instances.
- Introduce a load balancer.
- Add Redis where justified.
- Introduce dedicated background workers.
- Use CDN caching.
- Optimize database queries.
- Add database connection pooling.
- Improve monitoring and alerting.

### 14.3 Larger Scale

At higher traffic levels:

- Evaluate database read replicas.
- Consider database partitioning where justified.
- Separate high-volume background workloads.
- Introduce more advanced queue infrastructure.
- Evaluate regional deployment requirements.
- Review database capacity and connection limits.
- Perform regular load testing.

Do not introduce distributed architecture without a measurable operational or performance requirement.

---

## 15. High Availability and Reliability

Production infrastructure should minimize avoidable downtime.

Potential improvements include:

- Managed database availability features.
- Automated application restarts.
- Health checks.
- Load balancing.
- Automated backups.
- Deployment rollback procedures.
- Redundant infrastructure where justified.
- Monitoring and alerting.

### 15.1 Health Checks

The backend should provide an appropriate health-check endpoint.

Health checks may validate:

- Application availability.
- Database connectivity.
- Critical dependency availability.

Avoid exposing sensitive internal infrastructure details through public health endpoints.

### 15.2 Failure Handling

| Failure | Expected Response |
|---|---|
| Backend unavailable | Show a controlled application error |
| Database unavailable | Return an appropriate service error |
| Email provider unavailable | Record and retry delivery when appropriate |
| Push provider unavailable | Record notification failure |
| Redis unavailable | Use a documented fallback where supported |
| Object storage unavailable | Report upload or retrieval failure |
| Frontend CDN unavailable | Follow the hosting platform's recovery procedure |

The application must not silently treat failed operations as successful.

---

## 16. Monitoring and Observability

Infrastructure monitoring should provide visibility into application health.

### 16.1 Infrastructure Metrics

Monitor:

- CPU usage.
- Memory usage.
- Disk utilization.
- Network traffic.
- Database connections.
- Database storage.
- Application response time.
- Error rates.
- Background queue depth.
- Worker failures.

### 16.2 Application Monitoring

Monitor:

- API request failures.
- Authentication failures.
- Booking operation failures.
- Database errors.
- Notification failures.
- External integration errors.
- Unexpected application exceptions.

### 16.3 Alerting

Alerts should be configured for important operational conditions.

Examples:

- API unavailable.
- Database unavailable.
- Disk space critically low.
- High error rate.
- Excessive response times.
- Background task queue backlog.
- Backup failure.

Monitoring and alerting tools can be selected after the hosting platform is finalized.

---

## 17. Backup and Disaster Recovery

Infrastructure must support recovery from accidental deletion, application failures, and infrastructure incidents.

### 17.1 Database Backups

Production PostgreSQL should have:

- Scheduled backups.
- Appropriate backup retention.
- Protected backup storage.
- Recovery procedures.
- Periodic restoration tests.

Point-in-time recovery may be considered depending on database hosting capabilities and recovery requirements.

### 17.2 Media Backups

Important media files should have an appropriate backup or recovery strategy.

Database backups alone do not protect files stored separately in object storage.

### 17.3 Disaster Recovery

The recovery plan should document:

- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).
- Database restoration.
- Media restoration.
- Application redeployment.
- DNS or traffic switching.
- Verification after recovery.

Actual RPO and RTO targets must be established according to business requirements.

Refer to the backup and disaster recovery documentation for detailed procedures.

---

## 18. Cost Management

Infrastructure should be cost-effective during the initial launch.

Potential cost categories include:

| Component | Cost Consideration |
|---|---|
| Frontend hosting | Static hosting and bandwidth |
| Backend hosting | Compute and memory |
| Database | Storage, compute, backups |
| Object storage | Media storage and transfer |
| CDN | Bandwidth and request volume |
| Monitoring | Data ingestion and retention |
| Email | Delivery volume |
| Push notifications | Provider-specific pricing |
| Domain and DNS | Registration and DNS services |

### 18.1 Cost Optimization

- Start with appropriately sized infrastructure.
- Avoid unnecessary always-on services.
- Monitor database and storage growth.
- Apply media lifecycle policies.
- Use caching where beneficial.
- Review unused resources.
- Track infrastructure spending.
- Scale based on measured demand.

Cost optimization must not compromise security, data integrity, or essential backups.

---

## 19. Infrastructure Deployment Strategy

Infrastructure changes should follow a controlled process.

```mermaid
flowchart TD
    A["Infrastructure Change"] --> B["Review Requirements"]
    B --> C["Update Configuration or Infrastructure"]
    C --> D["Validate in Development"]
    D --> E["Test in Staging"]
    E --> F{"Validation Passed?"}
    F -->|No| G["Fix Configuration"]
    G --> D
    F -->|Yes| H["Approve Production Change"]
    H --> I["Deploy"]
    I --> J["Health Checks"]
    J --> K["Monitor"]
```

Infrastructure configuration should be version-controlled wherever practical.

Sensitive values must remain outside source control.

Infrastructure changes should include a recovery procedure for potentially disruptive operations.

---

## 20. Infrastructure Implementation Phases

### Phase 1: Initial Pilot

- Set up frontend hosting.
- Deploy Django backend.
- Configure PostgreSQL.
- Configure DNS and HTTPS.
- Configure environment variables.
- Set up basic logging.
- Configure database backups.
- Verify API and frontend connectivity.

### Phase 2: Production Readiness

- Configure restricted network access.
- Implement automated CI/CD.
- Configure monitoring and alerts.
- Configure media storage.
- Review security settings.
- Test backup restoration.
- Document deployment and recovery procedures.

### Phase 3: Growth

- Introduce load balancing if required.
- Add additional backend instances.
- Introduce Redis if justified.
- Separate background workers.
- Improve CDN configuration.
- Review database scaling requirements.
- Introduce more detailed monitoring.

### Phase 4: Advanced Operations

- Evaluate high-availability architecture.
- Improve disaster recovery capabilities.
- Introduce infrastructure as code.
- Evaluate regional deployment needs.
- Perform regular load and recovery testing.

---

## 21. Infrastructure Readiness Checklist

### Application Hosting

- [ ] Frontend hosting is configured.
- [ ] Backend hosting is configured.
- [ ] Production application server is configured.
- [ ] Health checks are available.
- [ ] HTTPS is enabled.

### Database

- [ ] PostgreSQL is configured.
- [ ] Database is not publicly exposed.
- [ ] Credentials are protected.
- [ ] Backups are enabled.
- [ ] Restoration has been tested.

### Network

- [ ] DNS records are configured.
- [ ] Firewall rules are reviewed.
- [ ] Internal services are private.
- [ ] Public endpoints use HTTPS.
- [ ] Administrative access is restricted.

### Storage

- [ ] Media storage is configured where required.
- [ ] Private media access is protected.
- [ ] Upload validation is implemented.
- [ ] Important media has a recovery strategy.

### Security

- [ ] Production debug mode is disabled.
- [ ] Secrets are securely stored.
- [ ] Access permissions are restricted.
- [ ] Dependencies are maintained.
- [ ] Sensitive information is excluded from logs.

### Operations

- [ ] CI/CD is configured.
- [ ] Monitoring is enabled.
- [ ] Alerts are configured.
- [ ] Backup procedures are documented.
- [ ] Recovery procedures are documented.
- [ ] Deployment procedures are documented.

---

## 22. Related Documentation

- [Development Environment](development-environment.md)
- [Docker Setup](docker-setup.md)
- [Docker Compose](docker-compose.md)
- [GitHub Actions](github-actions.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Environment Management](environment-management.md)
- [Backend Deployment](backend-deployment.md)
- [Frontend Deployment](frontend-deployment.md)
- [Database Operations](database-operations.md)
- [Secrets Management](secrets-management.md)
- [Monitoring and Logging](monitoring-and-logging.md)
- [Backup and Recovery](backup-and-recovery.md)
- [Disaster Recovery](disaster-recovery.md)