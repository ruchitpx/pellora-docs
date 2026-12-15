# Pellora: Docker Compose

## 1. Purpose

This document explains how Docker Compose is used to manage Pellora's local development services.

Docker Compose allows multiple containers to be configured and started together using a single YAML configuration file.

For Pellora, Docker Compose can manage:

- PostgreSQL database.
- Django backend API.
- Angular frontend.
- Supporting development services.
- Persistent storage.
- Container networking.

The primary goal is to make the local development environment consistent and easy to start.

Docker Compose is intended primarily for local development. Production orchestration and deployment must follow separate deployment documentation.

---

## 2. Local Architecture

Pellora has four repositories:

| Repository | Technology | Responsibility |
|---|---|---|
| `pellora-back` | Django, Python | Backend API |
| `pellora-front` | Angular, TypeScript | Web application |
| `pellora-app` | Flutter, Dart | Mobile application |
| `pellora-docs` | Markdown | Documentation |

The backend provides the shared API used by Angular and Flutter.

A typical local Docker Compose environment contains PostgreSQL and Django. Angular can also run through Docker Compose or directly through Angular CLI.

Flutter normally runs through the native Flutter development tools.

### Architecture diagram

```mermaid
flowchart TB
    WEB["Angular<br/>localhost:4200"]
    MOBILE["Flutter Emulator"]
    API["Django API<br/>localhost:8000"]
    DB[("PostgreSQL<br/>localhost:5432")]

    WEB --> API
    MOBILE --> API
    API --> DB
```

---

## 3. Recommended Directory Structure

For centralized local development, use the following workspace structure:

```text
pellora-workspace/
├── pellora-back/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── ...
│
├── pellora-front/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── ...
│
├── pellora-app/
│   └── ...
│
├── pellora-docs/
│   └── ...
│
└── docker-compose.yml
```

The root `docker-compose.yml` coordinates the backend, frontend and database.

This file can be maintained in the workspace or a dedicated infrastructure repository if the repositories are managed independently.

Do not commit a local Compose configuration containing real credentials.

---

## 4. Docker Compose Installation

Verify Docker Compose installation:

```bash
docker compose version
```

Docker Compose is included with current Docker Desktop installations.

On supported Linux installations, install the Docker Compose plugin if it is not already available.

---

## 5. Basic Docker Compose Configuration

Create `docker-compose.yml` in the workspace root.

Example:

```yaml
services:
  db:
    image: postgres:16
    container_name: pellora-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME:-pellora_dev}
      POSTGRES_USER: ${DB_USER:-pellora_user}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-local_dev_password}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test:
        [
          "CMD-SHELL",
          "pg_isready -U ${DB_USER:-pellora_user} -d ${DB_NAME:-pellora_dev}"
        ]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build:
      context: ./pellora-back
      dockerfile: Dockerfile
    container_name: pellora-backend
    restart: unless-stopped
    env_file:
      - ./pellora-back/.env
    environment:
      DB_HOST: db
      DB_PORT: 5432
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./pellora-back:/app
    command: >
      python manage.py runserver 0.0.0.0:8000

  frontend:
    build:
      context: ./pellora-front
      dockerfile: Dockerfile
    container_name: pellora-frontend
    ports:
      - "4200:80"
    depends_on:
      - backend

volumes:
  postgres_data:
```

This is an illustrative development configuration.

Before using it, verify:

- Backend Dockerfile exists.
- Frontend Dockerfile exists.
- Backend `.env` contains the required settings.
- Django supports the configured database variables.
- Frontend build and Nginx configuration are compatible.
- The frontend API URL points to an address reachable by the browser.

**Important:** The Angular application runs in the user's browser. Its API URL must be reachable from the browser, not merely from inside the frontend container. For local development, use an appropriate host address or configure a reverse proxy.

The default passwords in this example are for local development only. Replace them with local-only credentials and never reuse them in shared or production environments.

---

## 6. Environment Configuration

Create a root `.env` file for Compose-level variables.

Example:

```env
DB_NAME=pellora_dev
DB_USER=pellora_user
DB_PASSWORD=local_dev_password
```

Create the backend-specific environment file:

```text
pellora-back/.env
```

Example:

```env
DJANGO_SECRET_KEY=replace-with-local-secret
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,backend

DB_NAME=pellora_dev
DB_USER=pellora_user
DB_PASSWORD=local_dev_password
DB_HOST=db
DB_PORT=5432
```

The exact environment variable names must match the backend settings implementation.

Add the following to the workspace `.gitignore`:

```gitignore
.env
.env.*
!.env.example

pellora-back/.env
pellora-front/.env
```

Review ignore rules to ensure that real credentials cannot accidentally be committed.

Commit example files containing placeholder values, not actual secrets.

---

## 7. Start the Environment

Navigate to the workspace root:

```bash
cd pellora-workspace
```

Build images and start services:

```bash
docker compose up --build
```

Run services in the background:

```bash
docker compose up -d --build
```

Check running services:

```bash
docker compose ps
```

Expected local services:

| Service | Address |
|---|---|
| PostgreSQL | `localhost:5432` |
| Django backend | `http://localhost:8000` |
| Angular frontend | `http://localhost:4200` |

Actual API endpoints depend on backend routing configuration.

---

## 8. Database Migrations

After the backend and database are running, execute migrations:

```bash
docker compose exec backend python manage.py migrate
```

Create a development administrator:

```bash
docker compose exec backend python manage.py createsuperuser
```

Open a Django shell:

```bash
docker compose exec backend python manage.py shell
```

The backend container should connect to PostgreSQL through the Compose service name:

```text
DB_HOST=db
```

Do not use `localhost` as the database host from inside the backend container.

---

## 9. View Logs

View logs for all services:

```bash
docker compose logs
```

Follow logs:

```bash
docker compose logs -f
```

View backend logs:

```bash
docker compose logs -f backend
```

View frontend logs:

```bash
docker compose logs -f frontend
```

View database logs:

```bash
docker compose logs -f db
```

Logs help identify application startup errors, database connection issues and configuration problems.

---

## 10. Execute Commands Inside Containers

Open a shell inside the backend container:

```bash
docker compose exec backend sh
```

Run Django management commands:

```bash
docker compose exec backend python manage.py check
```

Run tests:

```bash
docker compose exec backend pytest
```

Install a database extension when required:

```bash
docker compose exec db psql -U pellora_user -d pellora_dev
```

Then execute the appropriate SQL command:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
```

The database user must have sufficient privileges to install the extension.

---

## 11. PostgreSQL Data Persistence

The Compose configuration uses a named volume:

```yaml
volumes:
  postgres_data:
```

This keeps database files separate from the PostgreSQL container lifecycle.

List volumes:

```bash
docker volume ls
```

Inspect the database volume:

```bash
docker volume inspect <project_name>_postgres_data
```

Stopping and restarting containers does not normally remove named volumes.

However, removing volumes can permanently delete local database data.

**Warning:** Never use destructive volume cleanup commands without checking which data will be removed.

---

## 12. Start Individual Services

Start only PostgreSQL:

```bash
docker compose up -d db
```

Start PostgreSQL and backend:

```bash
docker compose up -d db backend
```

Start the complete environment:

```bash
docker compose up -d
```

Restart a service:

```bash
docker compose restart backend
```

Stop a service:

```bash
docker compose stop backend
```

---

## 13. Stop the Environment

Stop running services:

```bash
docker compose stop
```

Stop and remove containers and networks:

```bash
docker compose down
```

Remove containers, networks and named volumes:

```bash
docker compose down -v
```

The final command deletes the database volume and its stored data.

Use it only when intentionally resetting the local environment.

---

## 14. Angular Development Options

There are two common approaches to running Angular locally.

### Option A: Run Angular directly

Start the database and backend through Docker Compose:

```bash
docker compose up -d db backend
```

Navigate to the frontend repository:

```bash
cd pellora-front
```

Install dependencies:

```bash
npm install
```

Start Angular:

```bash
ng serve
```

The frontend runs at:

```text
http://localhost:4200
```

This approach supports Angular hot reload and is convenient for daily frontend development.

### Option B: Run Angular inside Docker

Build and start the frontend service:

```bash
docker compose up --build frontend
```

This approach is useful for testing the containerized frontend build.

For active Angular development, configure a dedicated development Compose service if hot reload is required.

---

## 15. Flutter Development with Docker Compose

Flutter is normally run outside Docker Compose.

Start the backend and database:

```bash
docker compose up -d db backend
```

Navigate to the mobile repository:

```bash
cd pellora-app
```

Install dependencies:

```bash
flutter pub get
```

Run on Android Emulator:

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

Run on iOS Simulator:

```bash
flutter run --dart-define=API_BASE_URL=http://localhost:8000/api/v1
```

The backend must be reachable from the emulator or physical device.

---

## 16. Docker Compose Profiles

Profiles can be used to start optional services only when needed.

Example:

```yaml
services:
  db:
    image: postgres:16

  backend:
    build:
      context: ./pellora-back
    depends_on:
      - db

  frontend:
    profiles:
      - web
    build:
      context: ./pellora-front

  adminer:
    profiles:
      - tools
    image: adminer
    ports:
      - "8080:8080"
```

Start the default services:

```bash
docker compose up -d
```

Start with the web profile:

```bash
docker compose --profile web up -d
```

Start with the tools profile:

```bash
docker compose --profile tools up -d
```

Optional database administration tools should remain local-only and must not be exposed publicly.

---

## 17. Health Checks and Service Dependencies

Docker Compose supports health checks to determine whether a service is ready.

For PostgreSQL:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U pellora_user -d pellora_dev"]
  interval: 10s
  timeout: 5s
  retries: 5
```

Backend startup can depend on PostgreSQL health:

```yaml
depends_on:
  db:
    condition: service_healthy
```

This helps avoid starting Django before PostgreSQL is ready.

Application-level retry handling should still be implemented where appropriate. A healthy database container does not guarantee that every application operation will succeed.

---

## 18. Docker Compose Security

Follow these practices:

- Use local-only credentials.
- Do not commit real environment files.
- Avoid exposing PostgreSQL to external networks.
- Bind development services to localhost when external access is unnecessary.
- Do not expose database administration tools publicly.
- Avoid privileged containers.
- Use maintained image versions.
- Do not use development configurations in production.
- Keep production secrets in managed secret storage.
- Review port mappings before sharing a development environment.

---

## 19. Common Problems

| Problem | Possible cause | Resolution |
|---|---|---|
| Database connection refused | PostgreSQL is not ready | Check database health and logs |
| Backend cannot resolve `db` | Services are not on the same Compose network | Check service configuration |
| Port 5432 is occupied | Local PostgreSQL is already running | Stop it or change the host port |
| Backend environment variables missing | Incorrect `env_file` path | Verify file location |
| Frontend cannot call backend | Browser cannot resolve container-only hostname | Use a browser-reachable API URL |
| Database data disappears | Volume removed | Restore backup or recreate local data |
| Compose build fails | Dockerfile or dependency issue | Inspect build logs |
| Container keeps restarting | Startup command fails | Inspect container logs |
| Angular refresh returns 404 | Nginx fallback missing | Configure SPA routing |

---

## 20. Recommended Development Workflow

For normal backend development:

```bash
docker compose up -d db
```

Start Django directly or through Compose, depending on the selected development workflow.

For full-stack development:

```bash
docker compose up -d db backend
```

Then start Angular:

```bash
cd pellora-front
ng serve
```

For mobile development:

```bash
docker compose up -d db backend
```

Then start Flutter:

```bash
cd pellora-app
flutter run
```

For testing the complete containerized environment:

```bash
docker compose up --build
```

---

## 21. Maintenance

Update this document whenever:

- Compose services are added or removed.
- Docker networking changes.
- Database configuration changes.
- Environment variables change.
- Persistent volume configuration changes.
- Container startup commands change.
- Health checks change.
- Development service ports change.

The Compose configuration should be tested whenever the backend or frontend Dockerfile is modified.

---

## 22. Related Documentation

- [Development Environment](development-environment.md)
- [Docker Setup](docker-setup.md)
- [GitHub Actions](github-actions.md)
- [CI/CD Pipeline](ci-cd-pipeline.md)
- [Environment Management](environment-management.md)
- [Infrastructure Architecture](infrastructure-architecture.md)
- [Backend Deployment](backend-deployment.md)
- [Frontend Deployment](frontend-deployment.md)
- [Database Operations](database-operations.md)