# Pellora: Infrastructure Monitoring

## 1. Introduction

This document defines the infrastructure monitoring strategy for Pellora.

Infrastructure monitoring provides visibility into the availability, performance, resource utilization, and reliability of the systems that host and support Pellora.

Pellora infrastructure includes:

- Backend application hosting.
- Angular frontend hosting.
- PostgreSQL database hosting.
- Background worker processes.
- Task queue infrastructure.
- File and media storage.
- Network and connectivity components.
- Containerized services where applicable.
- Deployment and supporting infrastructure.

The production hosting provider and infrastructure architecture have not yet been finalized. This document defines technology-neutral monitoring requirements that can be implemented on the selected platform.

---

## 2. Objectives

Infrastructure monitoring should:

1. Detect infrastructure failures.
2. Monitor server and container health.
3. Track CPU and memory utilization.
4. Monitor disk capacity and storage performance.
5. Detect network problems.
6. Monitor application hosting availability.
7. Identify resource bottlenecks.
8. Detect infrastructure capacity risks.
9. Support incident investigation.
10. Generate actionable infrastructure alerts.
11. Improve deployment reliability.
12. Support infrastructure capacity planning.

---

## 3. Monitoring Scope

| Infrastructure Component | Monitoring Focus |
|---|---|
| Application servers | Availability, CPU, memory |
| Containers | State, restarts, resource usage |
| Database hosting | Availability, storage, connections |
| Network | Connectivity, latency, packet loss |
| Load balancer or proxy | Availability, traffic, errors |
| Storage | Capacity, latency, failures |
| Task queue | Availability, backlog |
| Background workers | Process health and resource usage |
| DNS | Resolution and availability |
| TLS certificates | Expiration and validity |
| Deployment infrastructure | Deployment and service health |

Not every infrastructure component must be monitored independently if the selected hosting platform already provides reliable managed-service metrics.

---

## 4. Infrastructure Monitoring Architecture

The conceptual monitoring flow is:

```mermaid
flowchart TB
    subgraph Infrastructure
        SERVER["Application Hosts"]
        CONTAINER["Containers"]
        DATABASE["PostgreSQL"]
        STORAGE["File Storage"]
        NETWORK["Network and DNS"]
        PROXY["Reverse Proxy / Load Balancer"]
        WORKERS["Background Workers"]
    end

    subgraph Collection
        AGENT["Monitoring Agents"]
        EXPORTER["Metrics Exporters"]
        PROVIDER["Platform Metrics"]
    end

    subgraph Monitoring
        COLLECT["Metrics Collection"]
        STORE["Metrics Storage"]
        DASH["Dashboards"]
        ALERT["Alert Evaluation"]
    end

    subgraph Operations
        TEAM["Engineering Team"]
        INCIDENT["Incident Response"]
    end

    SERVER --> AGENT
    CONTAINER --> AGENT
    DATABASE --> EXPORTER
    STORAGE --> PROVIDER
    NETWORK --> PROVIDER
    PROXY --> EXPORTER
    WORKERS --> AGENT

    AGENT --> COLLECT
    EXPORTER --> COLLECT
    PROVIDER --> COLLECT

    COLLECT --> STORE
    STORE --> DASH
    STORE --> ALERT

    DASH --> TEAM
    ALERT --> TEAM
    TEAM --> INCIDENT
```

The implementation may use host agents, exporters, managed monitoring integrations, or platform-native metrics.

---

## 5. Server Monitoring

If Pellora uses virtual machines or dedicated servers, monitor the following resources.

### 5.1 CPU

Monitor:

- CPU utilization.
- CPU load.
- CPU saturation.
- Process-level CPU usage.
- Sustained high CPU consumption.

High CPU usage may indicate:

- Increased API traffic.
- Inefficient application processing.
- Expensive database operations.
- Excessive background task execution.
- Unexpected application loops.
- Insufficient server capacity.

### 5.2 Memory

Monitor:

- Total memory.
- Available memory.
- Memory utilization.
- Swap usage.
- Process memory usage.
- Out-of-memory events.

Memory problems can cause:

- Application instability.
- Process termination.
- Slow response times.
- Worker restarts.
- Database performance degradation.

### 5.3 Disk

Monitor:

- Total disk capacity.
- Available disk space.
- Disk utilization.
- Disk read and write operations.
- Disk I/O latency.
- Filesystem errors.

Pay particular attention to:

- Database storage.
- Application logs.
- Temporary files.
- Uploaded media.
- Backup storage.
- Container storage.

Disk capacity alerts should provide sufficient warning before storage becomes exhausted.

---

## 6. Container Monitoring

If Pellora uses Docker or another container platform, monitor container health and resource consumption.

### Monitoring Requirements

- Container running state.
- Container restart count.
- Container health-check status.
- CPU consumption.
- Memory consumption.
- Network usage.
- Storage usage.
- Exit codes.
- Container startup failures.

### Important Containers

Potential containerized components include:

- Django backend.
- Angular frontend.
- PostgreSQL for local development or self-managed hosting.
- Background workers.
- Task queue services.
- Reverse proxy.
- Supporting infrastructure.

### Container Health

A container being in a running state does not necessarily mean its application is healthy.

Use application-level health checks in addition to container process monitoring.

### Restart Monitoring

Repeated container restarts may indicate:

- Application crashes.
- Memory exhaustion.
- Configuration errors.
- Failed dependencies.
- Invalid deployment configuration.

Repeated restarts should generate an operational alert.

---

## 7. Database Infrastructure Monitoring

PostgreSQL infrastructure monitoring should cover:

- Database host availability.
- CPU usage.
- Memory usage.
- Storage utilization.
- Disk I/O.
- Network connectivity.
- Connection capacity.
- Database process health.

Database-specific query performance, locks, and connection analysis are covered in:

`database-monitoring.md`

Infrastructure monitoring should distinguish between:

- Database server unavailable.
- Database service running but unhealthy.
- Application unable to connect.
- Database storage approaching capacity.
- Database resource exhaustion.

---

## 8. Network Monitoring

Network monitoring helps identify connectivity problems between Pellora components.

### 8.1 Network Availability

Monitor connectivity between:

- Angular frontend and backend API.
- Flutter mobile and backend API.
- Backend and PostgreSQL.
- Backend and task queue.
- Workers and external services.
- Application servers and storage.

### 8.2 Network Performance

Monitor:

- Network latency.
- Packet loss.
- Bandwidth utilization.
- Connection failures.
- DNS resolution time.
- Connection timeouts.

### 8.3 Network Security

Review:

- Firewall rules.
- Publicly exposed services.
- Private network access.
- Database network restrictions.
- Administrative access paths.
- Unexpected inbound traffic.

Production database services should not be exposed publicly without a documented and justified security architecture.

---

## 9. Reverse Proxy and Load Balancer Monitoring

If Pellora uses a reverse proxy or load balancer, monitor:

- Service availability.
- Request volume.
- HTTP error responses.
- Upstream response time.
- Upstream connection failures.
- Connection saturation.
- TLS termination errors.
- Backend health-check status.

Potential components include:

- Nginx.
- Managed load balancers.
- Platform-provided ingress services.

The selected implementation should determine the exact metrics and alert rules.

---

## 10. Storage Monitoring

Pellora may store:

- Provider profile images.
- Service images.
- Customer-uploaded files.
- Booking-related documents where supported.
- Application-generated media.
- Database backups.

Monitor:

- Storage capacity.
- Storage growth.
- Upload failures.
- Download failures.
- Storage latency.
- Access errors.
- Failed deletion operations.
- Backup storage availability.

### Storage Security

- Restrict access to private files.
- Monitor unauthorized access attempts where supported.
- Protect storage credentials.
- Use secure transport.
- Apply retention and deletion policies.
- Separate backup storage from ordinary application storage where practical.

Object storage and local disk storage may require different monitoring approaches.

---

## 11. DNS and TLS Monitoring

### DNS Monitoring

Monitor:

- DNS record resolution.
- Domain availability.
- Resolution failures.
- Unexpected DNS configuration changes where observable.
- DNS propagation after planned changes.

Important domains may include:

- Customer-facing web application.
- API endpoint.
- Administrative interfaces.
- Other production services.

### TLS Certificate Monitoring

Monitor:

- Certificate expiration.
- Certificate validity.
- Certificate hostname matching.
- Certificate chain validity.
- HTTPS availability.

Certificate expiration alerts should provide sufficient time for renewal and troubleshooting.

Production traffic should use valid HTTPS certificates.

---

## 12. Background Infrastructure Monitoring

Background processing may depend on:

- Task queue services.
- Worker processes.
- Scheduled task mechanisms.
- Message brokers.

Infrastructure monitoring should verify:

- Queue service availability.
- Worker process availability.
- Worker resource utilization.
- Queue connection health.
- Worker restart frequency.
- Scheduled process availability.

Task execution performance and business processing failures are covered in:

`background-task-monitoring.md`

---

## 13. Cloud and Managed Service Monitoring

If Pellora uses managed infrastructure, use the monitoring capabilities provided by the hosting platform where appropriate.

Examples of managed services include:

- Managed PostgreSQL.
- Managed object storage.
- Managed application hosting.
- Managed load balancing.
- Managed networking.
- Managed container hosting.

Monitor:

- Service availability.
- Resource utilization.
- Service quotas.
- Connection limits.
- Storage capacity.
- Managed backup status.
- Provider-reported incidents.
- Service-level metrics.

Managed infrastructure reduces some operational responsibilities but does not eliminate the need for application-level monitoring.

---

## 14. Infrastructure Metrics

Recommended infrastructure metrics include:

| Metric | Purpose |
|---|---|
| CPU utilization | Detect compute saturation |
| Memory utilization | Detect memory pressure |
| Disk utilization | Prevent storage exhaustion |
| Disk I/O latency | Identify storage bottlenecks |
| Network throughput | Understand network usage |
| Network latency | Identify connectivity delays |
| Packet loss | Detect network quality problems |
| Container restarts | Identify unstable services |
| Host availability | Detect server failures |
| TLS certificate expiry | Prevent certificate expiration |
| Storage growth | Support capacity planning |
| Queue service availability | Monitor asynchronous processing dependencies |

Metrics should include appropriate environment and component labels.

Avoid high-cardinality labels containing user IDs, booking IDs, email addresses, or other sensitive identifiers.

---

## 15. Infrastructure Alerting

Suggested infrastructure alerts:

| Alert | Condition |
|---|---|
| Host unavailable | Monitoring cannot reach the host |
| High CPU | CPU remains above an established threshold |
| High memory | Memory pressure persists |
| Low disk space | Available storage approaches a critical level |
| Container restarting | Repeated restarts occur |
| Database host unavailable | Database infrastructure is unreachable |
| Network failure | Connectivity checks fail |
| High network latency | Network delay remains elevated |
| Storage failure | Storage requests repeatedly fail |
| Certificate expiration | Certificate approaches expiry |
| Queue unavailable | Task queue cannot be reached |
| Worker unavailable | No healthy worker is available |

### Alert Design

Each alert should specify:

- Name.
- Description.
- Severity.
- Affected component.
- Environment.
- Trigger condition.
- Evaluation duration.
- Responsible owner.
- Recommended response.

Thresholds should be calibrated against actual capacity and operational requirements.

A brief resource spike should not automatically trigger a critical incident unless it creates an immediate risk.

---

## 16. Capacity Planning

Infrastructure monitoring should help Pellora plan for future growth.

Review:

- CPU usage trends.
- Memory usage trends.
- Database storage growth.
- Media storage growth.
- Network traffic.
- API traffic.
- Background queue volume.
- Concurrent application processes.

### Capacity Planning Questions

- Is the current server sufficient for expected traffic?
- Is database storage growing faster than expected?
- Are background workers keeping up with task volume?
- Is application traffic approaching connection limits?
- Are network resources becoming constrained?
- Is additional infrastructure required?

Capacity decisions should use measured trends rather than isolated measurements.

---

## 17. Infrastructure Failure Handling

Infrastructure failures may affect multiple application components.

Examples:

### Backend Host Failure

Potential impact:

- API unavailable.
- Customer booking unavailable.
- Provider dashboard unavailable.
- Background processing interrupted if colocated.

Response:

1. Confirm the host failure.
2. Check platform status.
3. Determine affected services.
4. Restore or replace the host.
5. Verify application readiness.
6. Run critical workflow smoke tests.

### Database Infrastructure Failure

Potential impact:

- Authentication failures.
- Booking operations unavailable.
- Provider calendar unavailable.
- Background processing errors.

Response:

1. Confirm database availability.
2. Inspect connection and resource metrics.
3. Check database logs.
4. Follow database recovery procedures.
5. Verify data integrity.
6. Restore application connectivity.

### Storage Failure

Potential impact:

- Upload failures.
- Image loading failures.
- File download failures.

Response:

1. Identify the affected storage service.
2. Check storage provider status.
3. Verify credentials and connectivity.
4. Restore access.
5. Validate affected application workflows.

Incident recovery should follow the procedures in the DevOps documentation.

---

## 18. Security Considerations

Infrastructure monitoring systems must be secured.

Requirements:

- Restrict monitoring-agent permissions.
- Protect monitoring credentials.
- Use encrypted communication.
- Restrict access to infrastructure dashboards.
- Avoid exposing internal host details publicly.
- Review firewall configuration.
- Monitor administrative access.
- Protect monitoring endpoints.
- Keep agents and exporters updated.
- Review third-party monitoring permissions.

Infrastructure monitoring must not create additional unnecessary attack surfaces.

---

## 19. Implementation Recommendations

### Initial Implementation

- Enable host or platform health monitoring.
- Monitor CPU and memory.
- Monitor disk capacity.
- Monitor database availability.
- Monitor container restarts where applicable.
- Configure basic network checks.
- Monitor TLS certificates.
- Configure infrastructure alerts.

### Intermediate Implementation

- Add detailed database infrastructure metrics.
- Monitor reverse proxy performance.
- Monitor object storage.
- Monitor background queue infrastructure.
- Build infrastructure dashboards.
- Establish resource utilization baselines.

### Advanced Implementation

- Introduce capacity forecasting.
- Automate infrastructure health checks.
- Correlate infrastructure and application incidents.
- Monitor multi-instance deployments.
- Implement infrastructure-level service objectives where appropriate.

These stages are recommendations and do not prescribe a particular hosting provider.

---

## 20. Infrastructure Monitoring Checklist

### Compute Resources

- [ ] Host availability is monitored.
- [ ] CPU utilization is monitored.
- [ ] Memory utilization is monitored.
- [ ] Disk utilization is monitored.
- [ ] Disk I/O is monitored.
- [ ] Resource exhaustion alerts are configured.

### Containers

- [ ] Container status is monitored.
- [ ] Container health checks are configured.
- [ ] Restart counts are monitored.
- [ ] CPU and memory limits are reviewed.
- [ ] Container failures generate alerts.

### Network

- [ ] Network connectivity is monitored.
- [ ] Network latency is measured.
- [ ] DNS resolution is monitored.
- [ ] Firewall rules are reviewed.
- [ ] Database network access is restricted.
- [ ] TLS certificates are monitored.

### Storage

- [ ] Storage availability is monitored.
- [ ] Storage capacity is monitored.
- [ ] Storage errors are tracked.
- [ ] Backup storage is monitored.
- [ ] File access permissions are reviewed.

### Supporting Services

- [ ] Reverse proxy health is monitored where applicable.
- [ ] Load balancer health is monitored where applicable.
- [ ] Queue service availability is monitored.
- [ ] Background worker infrastructure is monitored.
- [ ] Managed service health is reviewed.

### Operations

- [ ] Infrastructure dashboards are available.
- [ ] Infrastructure alerts are configured.
- [ ] Capacity trends are reviewed.
- [ ] Monitoring access is restricted.
- [ ] Infrastructure recovery procedures are documented.
- [ ] Monitoring is validated after infrastructure changes.

---

## 21. Related Documentation

- [Monitoring Overview](README.md)
- [Monitoring Architecture](monitoring-architecture.md)
- [Application Monitoring](application-monitoring.md)
- [Database Monitoring](database-monitoring.md)
- [API Monitoring](api-monitoring.md)
- [Background Task Monitoring](background-task-monitoring.md)
- [Metrics and Dashboards](metrics-and-dashboards.md)
- [Alerting Strategy](alerting-strategy.md)
- [Uptime and Health Checks](uptime-and-health-checks.md)
- [Monitoring Checklist](monitoring-checklist.md)

### DevOps Documentation

- [Infrastructure Architecture](../devops/infrastructure-architecture.md)
- [Docker Setup](../devops/docker-setup.md)
- [Docker Compose](../devops/docker-compose.md)
- [Backend Deployment](../devops/backend-deployment.md)
- [Frontend Deployment](../devops/frontend-deployment.md)
- [Database Operations](../devops/database-operations.md)
- [Backup and Recovery](../devops/backup-and-recovery.md)
- [Disaster Recovery](../devops/disaster-recovery.md)

### Security Documentation

- [Infrastructure Security](../security/infrastructure-security.md)
- [Secrets and Credentials](../security/secrets-and-credentials.md)
- [Logging and Auditing](../security/logging-and-auditing.md)

---

## 22. Maintenance

Review infrastructure monitoring whenever:

- Hosting infrastructure changes.
- Servers or containers are added.
- Database hosting changes.
- Storage architecture changes.
- Network architecture changes.
- Traffic increases significantly.
- Resource limits are modified.
- Production incidents reveal monitoring gaps.

Infrastructure monitoring should evolve with Pellora's deployment architecture and actual operational requirements.