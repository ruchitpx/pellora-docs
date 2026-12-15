# Pellora: Development Environment

## 1. Purpose

This document defines the local development environment required to develop, test and maintain Pellora.

It covers the tools, software dependencies, environment configuration and setup practices shared across the project's repositories.

Pellora consists of four repositories:

| Repository | Technology | Purpose |
|---|---|---|
| `pellora-back` | Python, Django, Django REST Framework | Backend API |
| `pellora-front` | Angular, TypeScript | Web application |
| `pellora-app` | Flutter, Dart | Mobile application |
| `pellora-docs` | Markdown | Project documentation |

The backend provides a shared API for the Angular and Flutter applications.

---

## 2. Development Environment Principles

The development environment should follow these principles:

- Keep development configuration separate from staging and production.
- Use consistent tool versions across developers.
- Store configuration in environment variables.
- Never commit credentials or secrets.
- Use PostgreSQL as the primary development database.
- Use Docker where practical to simplify local infrastructure.
- Keep frontend and mobile applications connected to the same backend API.
- Make the development environment reproducible through documentation and configuration files.

---

## 3. Required Software

### 3.1 General tools

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Repository hosting and collaboration |
| Visual Studio Code | Code editor |
| Docker | Containerization |
| Docker Compose | Local multi-service environment |
| Postman or equivalent | API testing |
| PostgreSQL | Relational database |
| pgAdmin or equivalent | Database management |

### 3.2 Backend tools

| Tool | Purpose |
|---|---|
| Python | Backend programming language |
| pip | Python package management |
| Django | Backend framework |
| Django REST Framework | REST API development |
| PostgreSQL driver | Database connectivity |
| pytest | Automated testing |
| Ruff | Python linting and formatting |
| drf-spectacular | OpenAPI documentation |

### 3.3 Frontend tools

| Tool | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| npm | Package management |
| Angular CLI | Angular development |
| TypeScript | Programming language |
| RxJS | Reactive programming |
| Playwright | End-to-end testing |

### 3.4 Mobile tools

| Tool | Purpose |
|---|---|
| Flutter SDK | Mobile application development |
| Dart SDK | Programming language |
| Android Studio | Android development |
| Android SDK | Android build tools |
| Xcode | iOS development on macOS |
| Flutter DevTools | Debugging and profiling |

---

## 4. Recommended Development Machine

Recommended baseline:

| Component | Recommendation |
|---|---|
| Operating system | Windows, macOS or Linux |
| RAM | 16 GB or more |
| Processor | Modern multi-core processor |
| Storage | SSD with sufficient free space |
| Internet | Stable connection |
| Display | Full HD or higher |

Running Docker, PostgreSQL, Angular and Flutter tools simultaneously can require additional memory and processing capacity.

iOS development requires macOS with compatible Xcode tooling.

---

## 5. Repository Setup

Clone the repositories into a common workspace.

Example:

```text
pellora-workspace/
├── pellora-back/
├── pellora-front/
├── pellora-app/
└── pellora-docs/
```

Clone each repository:

```bash
git clone <BACKEND_REPOSITORY_URL> pellora-back
git clone <FRONTEND_REPOSITORY_URL> pellora-front
git clone <MOBILE_REPOSITORY_URL> pellora-app
git clone <DOCUMENTATION_REPOSITORY_URL> pellora-docs
```

Replace the placeholders with the actual Git repository URLs.

Each repository maintains its own Git history, branches and configuration.

---

## 6. Backend Development Setup

### 6.1 Python environment

Install a Python version compatible with the backend project's configured dependencies.

Verify installation:

```bash
python --version
pip --version
```

### 6.2 Create a virtual environment

Navigate to the backend repository:

```bash
cd pellora-back
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it.

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
source .venv/bin/activate
```

### 6.3 Install dependencies

```bash
pip install -r requirements.txt
```

If the project uses separate development dependencies, install those according to the repository's dependency-management instructions.

### 6.4 Configure environment variables

Create a local environment file using the example configuration:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the required values, including:

- Django secret key.
- Database name.
- Database username.
- Database password.
- Database host and port.
- Debug mode.
- Allowed hosts.
- CORS settings.
- Email configuration.

Do not commit `.env`.

### 6.5 Run database migrations

```bash
python manage.py migrate
```

### 6.6 Create a development administrator

```bash
python manage.py createsuperuser
```

### 6.7 Start the backend server

```bash
python manage.py runserver
```

The default local development address is:

```text
http://127.0.0.1:8000/
```

The actual API base path must follow the backend API configuration.

---

## 7. Frontend Development Setup

### 7.1 Install Node.js

Install a Node.js version compatible with the Angular version used by Pellora.

Verify installation:

```bash
node --version
npm --version
```

### 7.2 Install Angular dependencies

Navigate to the frontend repository:

```bash
cd pellora-front
```

Install dependencies:

```bash
npm install
```

For reproducible installations in CI or when following the committed lockfile, use:

```bash
npm ci
```

### 7.3 Configure environment settings

Configure the Angular development environment with the local backend API address.

Example:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://127.0.0.1:8000/api/v1'
};
```

The example must match the actual backend API prefix.

Do not place secrets or private credentials in Angular environment files. Values included in a browser application are visible to users.

### 7.4 Start Angular

```bash
ng serve
```

Or use the configured npm script:

```bash
npm start
```

The default development address is:

```text
http://localhost:4200/
```

---

## 8. Mobile Development Setup

### 8.1 Install Flutter

Install the Flutter SDK and configure the system PATH.

Verify installation:

```bash
flutter --version
dart --version
```

Check the development environment:

```bash
flutter doctor
```

Resolve the required issues reported by Flutter Doctor.

### 8.2 Install project dependencies

Navigate to the mobile repository:

```bash
cd pellora-app
```

Install dependencies:

```bash
flutter pub get
```

### 8.3 Configure API addresses

The mobile application must connect to the same backend API used by the web application.

Typical local addresses:

| Environment | API host |
|---|---|
| Android emulator | `10.0.2.2` |
| iOS simulator | `localhost` |
| Physical device | Development machine's reachable local IP |
| Staging | Configured staging API domain |
| Production | Configured production API domain |

Example:

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

For iOS Simulator:

```bash
flutter run --dart-define=API_BASE_URL=http://localhost:8000/api/v1
```

The application must read the same compile-time variable name used by its configuration implementation.

For physical devices, ensure the development machine and device can communicate over the network. Configure the backend host binding and firewall accordingly.

Local HTTP development exceptions should be limited to development builds. Staging and production must use HTTPS.

---

## 9. PostgreSQL Development Database

PostgreSQL is the primary database for Pellora.

Developers can install PostgreSQL locally or run it through Docker Compose.

Example database configuration:

```env
DB_NAME=pellora_dev
DB_USER=pellora_user
DB_PASSWORD=change_this_local_password
DB_HOST=localhost
DB_PORT=5432
```

Example database creation:

```sql
CREATE DATABASE pellora_dev;

CREATE USER pellora_user WITH PASSWORD 'change_this_local_password';

GRANT ALL PRIVILEGES ON DATABASE pellora_dev TO pellora_user;
```

Additional schema privileges may be required depending on the PostgreSQL version and migration configuration.

The database must support the extensions and constraints required by the backend, including `btree_gist` where the booking-overlap exclusion constraint is implemented.

Never use production customer data as a local development database.

---

## 10. Local Service Architecture

A typical local development environment contains:

```mermaid
flowchart TB
    WEB["Angular application<br/>localhost:4200"]
    MOBILE["Flutter application"]
    API["Django REST API<br/>localhost:8000"]
    DB[("PostgreSQL<br/>localhost:5432")]
    MAIL["Development email service"]

    WEB --> API
    MOBILE --> API
    API --> DB
    API --> MAIL
```

The backend is responsible for:

- Authentication and authorization.
- Booking creation and status transitions.
- Provider availability.
- Staff scheduling.
- Pricing and business rules.
- Notification processing.
- Database operations.

The frontend and mobile application must not independently enforce business rules as a replacement for backend validation.

---

## 11. Local Development Environment Variables

Each repository should maintain its own `.env.example` or equivalent configuration template.

Suggested backend variables:

```env
DJANGO_SECRET_KEY=replace-with-local-secret
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=pellora_dev
DB_USER=pellora_user
DB_PASSWORD=replace-with-local-password
DB_HOST=localhost
DB_PORT=5432
```

Suggested frontend configuration:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://127.0.0.1:8000/api/v1'
};
```

Suggested mobile configuration:

```bash
--dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

These are examples, not a complete list of required settings. The actual configuration must match each repository's implementation.

---

## 12. Development Tools and Editor Extensions

Recommended Visual Studio Code extensions:

| Extension | Purpose |
|---|---|
| Python | Python development |
| Pylance | Python language support |
| Django | Django syntax support |
| Angular Language Service | Angular development |
| ESLint | TypeScript and JavaScript linting |
| Prettier | Code formatting |
| Dart | Dart language support |
| Flutter | Flutter development |
| Docker | Container management |
| GitLens | Git history and code insights |
| PostgreSQL extension | Database access |
| Markdown All in One | Markdown editing |

Extensions should be installed according to the repository being developed.

---

## 13. Development Startup Order

For a typical local development session:

1. Start PostgreSQL.
2. Verify database connectivity.
3. Activate the backend virtual environment.
4. Start the Django backend.
5. Start the Angular application or Flutter application.
6. Verify API connectivity.
7. Test authentication and the required application workflow.

For Docker-based development, start the required services using the documented Compose configuration.

---

## 14. Development Environment Validation

Before beginning feature development, verify the following.

### General

- [ ] Git is installed and configured.
- [ ] All required repositories are cloned.
- [ ] Repository dependencies are documented.
- [ ] Local environment files are configured.
- [ ] No secrets are committed.

### Backend

- [ ] Python version is compatible.
- [ ] Virtual environment is active.
- [ ] Dependencies are installed.
- [ ] PostgreSQL is accessible.
- [ ] Database migrations succeed.
- [ ] Django development server starts.

### Frontend

- [ ] Node.js version is compatible.
- [ ] npm dependencies are installed.
- [ ] API URL is configured.
- [ ] Angular development server starts.
- [ ] Backend API requests work.

### Mobile

- [ ] Flutter SDK is installed.
- [ ] Flutter Doctor reports the required tools.
- [ ] Dependencies are installed.
- [ ] Emulator or physical device is available.
- [ ] API URL is configured correctly.
- [ ] Application can communicate with the backend.

### Database

- [ ] PostgreSQL is running.
- [ ] Development database exists.
- [ ] Database credentials work.
- [ ] Required extensions are available.
- [ ] Migrations complete successfully.

---

## 15. Common Development Problems

| Problem | Possible cause | Resolution |
|---|---|---|
| Django cannot connect to PostgreSQL | Incorrect credentials or database host | Verify database configuration |
| Migration fails | Database schema or extension issue | Check migration dependencies and PostgreSQL extensions |
| Angular cannot access API | Incorrect API URL or CORS configuration | Verify backend URL and CORS settings |
| Android emulator cannot access API | Incorrect localhost address | Use `10.0.2.2` for the host machine |
| Flutter dependencies fail | SDK or package version mismatch | Check Flutter version and dependency constraints |
| Port already in use | Another process uses the port | Stop the conflicting process or configure another port |
| Environment variables are missing | Incorrect environment setup | Check the example configuration and startup instructions |
| Git changes include local secrets | Missing ignore rules | Update `.gitignore` and remove exposed secrets from tracking |

---

## 16. Development Environment Security

Development environments must follow basic security practices:

- Never commit `.env` files containing secrets.
- Use local-only credentials.
- Do not reuse production passwords.
- Do not expose the Django debug server publicly.
- Avoid exposing PostgreSQL ports beyond the local development network.
- Use HTTPS for staging and production.
- Do not include private API credentials in Angular or Flutter client code.
- Use test accounts and synthetic customer data.
- Keep dependencies updated.
- Rotate credentials if they are accidentally exposed.

---

## 17. Related Documentation

- [Docker Setup](docker-setup.md)
- [Docker Compose](docker-compose.md)
- [Environment Management](environment-management.md)
- [Backend Development Workflow](../backend/backend-development-workflow.md)
- [Frontend Development Workflow](../frontend/frontend-development-workflow.md)
- [Mobile Development Workflow](../mobile/mobile-development-workflow.md)
- [Security](../backend/security.md)
- [Git and GitHub Documentation](../../git/README.md)

---

## 18. Maintenance

This document should be updated whenever:

- Supported Python, Node.js or Flutter versions change.
- Development dependencies change.
- Repository setup procedures change.
- Local database configuration changes.
- API development addresses change.
- New development tools are introduced.
- The local development architecture changes.