# Pellora: Docker Setup

## 1. Purpose

This document describes how Docker is used in Pellora to create consistent development and deployment environments.

Docker allows developers to package applications and their dependencies into containers. It reduces differences between local development machines and deployment environments.

Pellora uses Docker primarily for:

- Running PostgreSQL locally.
- Running the Django backend in a container.
- Running supporting services.
- Creating reproducible development environments.
- Building application images for deployment.
- Supporting automated CI/CD workflows.

Docker is an infrastructure and development tool. It does not replace the application's architecture or business logic.

---

## 2. Docker Architecture

Pellora consists of four repositories:

| Repository | Technology | Docker usage |
|---|---|---|
| `pellora-back` | Django, Python | Backend application container |
| `pellora-front` | Angular, TypeScript | Frontend build and web server container |
| `pellora-app` | Flutter, Dart | Optional build environment; mobile apps are packaged separately |
| `pellora-docs` | Markdown | No application container required |

The backend and frontend can be containerized independently.

PostgreSQL runs as a separate service.

### Architecture diagram

```mermaid
flowchart TB
    USER["Developer"]
    WEB["Angular container"]
    API["Django container"]
    DB[("PostgreSQL container")]
    MOBILE["Flutter development environment"]

    USER --> WEB
    USER --> MOBILE
    WEB --> API
    MOBILE --> API
    API --> DB
```

---

## 3. Docker Installation

Install Docker Desktop on Windows or macOS, or Docker Engine and the Compose plugin on supported Linux distributions.

Verify installation:

```bash
docker --version
```

Verify Docker Compose:

```bash
docker compose version
```

Check whether Docker is running:

```bash
docker info
```

If Docker is not running, start the Docker service or Docker Desktop.

---

## 4. Docker Concepts

| Concept | Description |
|---|---|
| Image | A packaged application and its runtime dependencies |
| Container | A running instance of an image |
| Dockerfile | Instructions for building an image |
| Volume | Persistent or shared storage |
| Network | Communication between containers |
| Port mapping | Exposes a container port to the host |
| Registry | Stores and distributes Docker images |
| Compose | Defines and manages multiple containers |

### Image and container relationship

A Docker image is a reusable template.

A container is created from an image and runs as an isolated process.

For example:

```text
Django Docker Image
        |
        v
Django Container
        |
        v
Django REST API
```

---

## 5. Dockerfile for the Backend

The backend repository should contain a Dockerfile.

Suggested location:

```text
pellora-back/
├── Dockerfile
├── .dockerignore
├── requirements.txt
├── manage.py
├── config/
└── apps/
```

Example Dockerfile:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       build-essential \
       libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

This is a development-oriented example.

Production images should use a production application server, a non-root user, controlled dependencies and an appropriate startup process.

The Python image version must match the version supported by the backend project.

---

## 6. Backend Docker Ignore File

Create `.dockerignore` in the backend repository.

Example:

```text
.venv/
venv/
__pycache__/
*.py[cod]
*.sqlite3
.env
.git/
.gitignore
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
media/
staticfiles/
```

The ignore file prevents unnecessary local files and sensitive configuration from being included in the Docker build context.

Review exclusions carefully. Required application files must remain available to the image build.

---

## 7. Build the Backend Image

Navigate to the backend repository:

```bash
cd pellora-back
```

Build the image:

```bash
docker build -t pellora-back:dev .
```

Verify the image:

```bash
docker images
```

Run the container:

```bash
docker run --rm -p 8000:8000 pellora-back:dev
```

The example starts Django, but a functional application also requires a reachable PostgreSQL database and valid environment configuration.

Do not use the development startup command for production.

---

## 8. PostgreSQL Docker Image

PostgreSQL can run in a container without requiring a local PostgreSQL installation.

Example:

```bash
docker run -d \
  --name pellora-postgres \
  -e POSTGRES_DB=pellora_dev \
  -e POSTGRES_USER=pellora_user \
  -e POSTGRES_PASSWORD=local_dev_password \
  -p 5432:5432 \
  -v pellora_postgres_data:/var/lib/postgresql/data \
  postgres:16
```

Verify the container:

```bash
docker ps
```

View logs:

```bash
docker logs pellora-postgres
```

Stop the container:

```bash
docker stop pellora-postgres
```

Start it again:

```bash
docker start pellora-postgres
```

The example uses a local development password. Never use this password in staging or production.

Use a PostgreSQL version compatible with the project's database configuration.

---

## 9. Docker Networking

Containers running in the same Docker network can communicate using their service or container names.

For example:

```text
Django container
       |
       | DB_HOST=db
       |
       v
PostgreSQL container
```

When Django runs directly on the host machine, it normally connects through:

```text
DB_HOST=localhost
```

When Django runs inside Docker Compose and PostgreSQL is another Compose service, it should connect through the service name:

```text
DB_HOST=db
```

This distinction is important because `localhost` inside a container refers to that container itself.

---

## 10. Docker Volumes

Docker volumes provide persistent storage beyond the lifecycle of an individual container.

Pellora may use volumes for:

- PostgreSQL database files.
- Local development media.
- Other services requiring persistent data.

Example:

```bash
docker volume create pellora_postgres_data
```

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect pellora_postgres_data
```

Remove a volume:

```bash
docker volume rm pellora_postgres_data
```

**Warning:** Removing a PostgreSQL volume can permanently delete the database data stored in it. Never remove a volume without confirming that its contents are no longer required.

Docker volumes are not a replacement for database backups.

---

## 11. Frontend Docker Image

The Angular application can be built inside Docker and served through Nginx.

Suggested frontend structure:

```text
pellora-front/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── angular.json
└── src/
```

Example multi-stage Dockerfile:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

This is a starting example.

The actual Angular build output directory must match the project's Angular configuration. If the build produces a nested browser directory, the Nginx copy path must be adjusted.

Configure Nginx to support Angular client-side routing through an appropriate SPA fallback.

The API URL should be configured through the application's environment-specific build process. Do not include secrets in the frontend image.

---

## 12. Frontend Docker Ignore File

Example `.dockerignore`:

```text
node_modules/
dist/
.angular/
coverage/
.git/
.gitignore
.env
*.log
```

This reduces unnecessary build context files.

---

## 13. Flutter and Docker

Flutter applications are different from conventional web applications.

Docker is not required to run Flutter on a developer's machine.

Flutter development normally uses:

- Flutter SDK.
- Dart SDK.
- Android SDK.
- Android emulator or physical device.
- Xcode for iOS development on macOS.

Docker may be used for controlled build environments or supporting CI tasks where the required Android or Flutter tooling is available.

However:

- Android builds still require compatible Android build tooling.
- iOS builds require macOS and Xcode.
- Docker containers on non-macOS hosts cannot replace the supported native iOS build environment.

The Flutter application should continue using the shared Django REST API.

---

## 14. Docker Security Practices

Follow these security practices:

- Use official base images where practical.
- Pin image versions rather than relying on `latest`.
- Keep base images updated.
- Never copy `.env` files into images.
- Do not hardcode credentials in Dockerfiles.
- Avoid running production containers as root.
- Expose only required ports.
- Use private image registries for private application images.
- Scan images for known vulnerabilities.
- Keep production secrets outside the image.
- Use read-only filesystems where compatible.
- Limit container privileges.
- Separate development and production configurations.

Docker images should contain application code and runtime dependencies, not production credentials.

---

## 15. Docker Image Management

List images:

```bash
docker images
```

Remove an image:

```bash
docker rmi pellora-back:dev
```

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Inspect an image:

```bash
docker image inspect pellora-back:dev
```

Be careful with cleanup commands. Removing unused images or volumes can affect local development environments.

---

## 16. Docker Logs and Troubleshooting

View running containers:

```bash
docker ps
```

View all containers:

```bash
docker ps -a
```

View container logs:

```bash
docker logs <container_name>
```

Follow logs:

```bash
docker logs -f <container_name>
```

Open a shell inside a container:

```bash
docker exec -it <container_name> sh
```

Inspect container configuration:

```bash
docker inspect <container_name>
```

### Common problems

| Problem | Possible cause | Resolution |
|---|---|---|
| Docker daemon unavailable | Docker is not running | Start Docker |
| Image build fails | Invalid Dockerfile or dependency issue | Review build output |
| Backend cannot connect to PostgreSQL | Incorrect host or network | Check Docker networking |
| Port already allocated | Another service uses the port | Stop the conflicting service or change the mapping |
| Container exits immediately | Startup command fails | Inspect container logs |
| Database data disappears | Container created without persistent volume | Configure a named volume |
| Angular routes return 404 | Missing Nginx SPA fallback | Configure Nginx routing |
| Image becomes too large | Unnecessary build files included | Improve `.dockerignore` and use multi-stage builds |

---

## 17. Development and Production Differences

| Area | Development | Production |
|---|---|---|
| Django server | Django development server | Production application server |
| Debug mode | Enabled when appropriate | Disabled |
| Secrets | Local environment configuration | Managed secret storage |
| Database | Local PostgreSQL | Managed or securely operated PostgreSQL |
| Frontend | Angular development server | Optimized build served by web server |
| Logging | Developer-readable logs | Centralized structured logging |
| Images | Local development tags | Versioned release tags |
| Security | Local development restrictions | Hardened container configuration |
| Data | Synthetic test data | Protected production data |

Never assume that a development Dockerfile is production-ready.

---

## 18. Recommended Docker Repository Structure

```text
pellora-back/
├── Dockerfile
├── .dockerignore
└── ...

pellora-front/
├── Dockerfile
├── .dockerignore
└── ...

pellora-app/
├── pubspec.yaml
└── ...

pellora-docs/
└── technical/
    └── devops/
```

Docker Compose configuration may be maintained in a dedicated repository-level infrastructure directory or in the repository responsible for local orchestration.

The chosen location should be documented and used consistently by developers.

---

## 19. Related Documentation

- [Development Environment](development-environment.md)
- [Docker Compose](docker-compose.md)
- [Environment Management](environment-management.md)
- [GitHub Actions](github-actions.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Backend Deployment](backend-deployment.md)
- [Frontend Deployment](frontend-deployment.md)
- [Infrastructure Architecture](infrastructure-architecture.md)

---

## 20. Maintenance

Update this document whenever:

- Docker base image versions change.
- Backend or frontend Dockerfiles change.
- Container security requirements change.
- PostgreSQL image configuration changes.
- Docker networking changes.
- Build or deployment procedures change.
- New containerized services are introduced.