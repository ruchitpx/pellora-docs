# Backend Development Workflow

## 1. Overview

This document defines the development workflow for the Pellora backend repository (`pellora-back`).

It establishes consistent practices for:

- Feature development.
- Bug fixing.
- Git branching.
- Code organization.
- Database migrations.
- API development.
- Testing.
- Code reviews.
- Pull requests.
- Releases.

The goal is to maintain readable, maintainable, secure, and testable backend code.

---

## 2. Technology Stack

| Area | Technology |
|---|---|
| Language | Python |
| Backend Framework | Django |
| API Framework | Django REST Framework |
| Database | PostgreSQL |
| Authentication | JWT / Simple JWT |
| API Documentation | drf-spectacular |
| ORM | Django ORM |
| Testing | pytest / pytest-django |
| Code Quality | Ruff |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Background Tasks | Celery / Redis (when required) |

---

## 3. Repository Structure

Recommended repository structure:

```text
pellora-back/
├── config/
├── apps/
│   ├── accounts/
│   ├── businesses/
│   ├── catalog/
│   ├── bookings/
│   ├── availability/
│   ├── notifications/
│   └── reviews/
├── common/
├── integrations/
├── tests/
├── requirements/
├── scripts/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── manage.py
├── pyproject.toml
└── README.md
```

Create applications when their functionality is required.

Do not introduce empty applications without a clear purpose.

---

## 4. Git Branching Strategy

Use a simple feature-branch workflow.

### Main Branches

| Branch | Purpose |
|---|---|
| `main` | Stable production-ready code |
| `develop` | Integration branch, if used by the team |

### Working Branches

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality | `feature/booking-api` |
| `bugfix/` | Bug fixes | `bugfix/booking-conflict` |
| `hotfix/` | Urgent production fixes | `hotfix/auth-token-error` |
| `refactor/` | Code improvements | `refactor/booking-service` |
| `docs/` | Documentation changes | `docs/api-standards` |
| `test/` | Test-related changes | `test/booking-coverage` |

### Example Workflow

```text
main
  |
  └── develop
        |
        ├── feature/accounts-api
        |
        ├── feature/business-api
        |
        └── feature/booking-api
```

The project may use direct feature branches from `main` if the development team is small.

Keep the branching strategy consistent across the team.

---

## 5. Feature Development Process

Follow these steps when implementing a feature.

### Step 1: Understand Requirements

- Review the relevant product documentation.
- Understand business requirements.
- Identify affected Django apps.
- Review API contracts.
- Identify database changes.
- Identify permissions.
- Identify testing requirements.

### Step 2: Create a Branch

Example:

```bash
git checkout develop
git pull origin develop

git checkout -b feature/booking-api
```

### Step 3: Implement Database Changes

- Create or update models.
- Define relationships.
- Add constraints.
- Add indexes where needed.
- Generate migrations.

```bash
python manage.py makemigrations
```

### Step 4: Implement Business Logic

Implement business rules inside service modules.

Avoid placing complex business logic directly inside views or serializers.

### Step 5: Implement API Endpoints

Create:

- Serializers.
- Views or ViewSets.
- URL configurations.
- Permission classes.
- API documentation.

### Step 6: Write Tests

Test:

- Successful operations.
- Invalid inputs.
- Authentication.
- Authorization.
- Business rules.
- Database constraints.
- Error handling.

### Step 7: Run Quality Checks

```bash
ruff check .
ruff format --check .
python manage.py check
pytest
```

### Step 8: Commit Changes

Use meaningful commit messages.

### Step 9: Create Pull Request

- Describe the changes.
- Link the related issue.
- Include testing information.
- Explain database migrations.
- Request review.

### Step 10: Merge

Merge only after required checks and reviews pass.

---

## 6. Django Application Development Standards

Each Django app should follow a consistent structure.

Example:

```text
apps/bookings/
├── migrations/
├── models.py
├── serializers.py
├── views.py
├── urls.py
├── permissions.py
├── services/
│   ├── __init__.py
│   └── booking_service.py
├── selectors/
│   ├── __init__.py
│   └── booking_queries.py
├── tasks.py
├── admin.py
├── apps.py
└── tests/
```

Not every app needs every file.

### Responsibilities

| File / Module | Responsibility |
|---|---|
| `models.py` | Database models |
| `serializers.py` | API validation and serialization |
| `views.py` | HTTP request handling |
| `urls.py` | API routing |
| `permissions.py` | Authorization |
| `services/` | Business operations |
| `selectors/` | Complex read queries |
| `tasks.py` | Background tasks |
| `admin.py` | Django admin configuration |
| `tests/` | Automated tests |

---

## 7. Coding Standards

### Python Style

- Follow PEP 8.
- Use meaningful variable names.
- Use type hints where practical.
- Keep functions focused.
- Avoid duplicated code.
- Prefer clear implementations over unnecessary abstraction.
- Add docstrings to important public functions and classes.

### Example

```python
def calculate_booking_total(
    service_price,
    additional_charges=0,
):
    return service_price + additional_charges
```

For production business logic, use appropriate decimal types for monetary values rather than floating-point arithmetic.

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Variables | snake_case | `booking_status` |
| Functions | snake_case | `create_booking()` |
| Classes | PascalCase | `BookingService` |
| Constants | UPPER_SNAKE_CASE | `MAX_BOOKING_DAYS` |
| Modules | snake_case | `booking_service.py` |

---

## 8. API Development Standards

All APIs should follow the conventions defined in:

`technical/backend/api-standards.md`

Requirements:

- Use RESTful endpoints.
- Use consistent response formats.
- Validate requests through serializers.
- Enforce authentication.
- Enforce object-level permissions.
- Use appropriate HTTP status codes.
- Apply pagination.
- Document endpoints using OpenAPI.
- Maintain backward compatibility where practical.

---

## 9. Database Development Standards

Before changing database models:

1. Understand existing relationships.
2. Check whether the field is nullable.
3. Consider default values.
4. Review deletion behavior.
5. Evaluate indexing requirements.
6. Consider data migration requirements.
7. Check booking constraints.

### Migration Workflow

```bash
python manage.py makemigrations

python manage.py migrate

python manage.py showmigrations
```

Review generated migrations before committing them.

Never edit an already-applied production migration casually.

For large or potentially destructive changes, use a staged migration strategy.

---

## 10. Testing Standards

Use pytest and pytest-django.

### Test Categories

| Test Type | Purpose |
|---|---|
| Unit tests | Test isolated business logic |
| API tests | Test REST endpoints |
| Integration tests | Test multiple components |
| Permission tests | Verify access restrictions |
| Database tests | Verify constraints and transactions |
| Regression tests | Prevent previously fixed bugs |

### Important Test Areas

- Registration and authentication.
- Business management.
- Service management.
- Staff management.
- Availability calculations.
- Booking creation.
- Booking cancellation.
- Booking rescheduling.
- Booking conflict prevention.
- Notifications.
- Role-based access.

### Testing Command

```bash
pytest
```

---

## 11. Code Quality

Use Ruff for linting and formatting.

### Lint

```bash
ruff check .
```

### Format

```bash
ruff format .
```

### Verify Formatting

```bash
ruff format --check .
```

### Django Checks

```bash
python manage.py check
```

Run these checks before opening a pull request.

---

## 12. Commit Message Convention

Use descriptive commit messages.

Recommended format:

```text
<type>: <short description>
```

Examples:

```text
feat: add customer registration API
feat: implement booking creation
fix: prevent overlapping staff bookings
refactor: simplify availability service
test: add booking permission tests
docs: update backend setup guide
chore: update Django dependencies
```

Keep commits focused on a single logical change.

Avoid committing unrelated formatting changes with feature implementation.

---

## 13. Pull Request Standards

Every pull request should include:

### Title

A short and descriptive title.

Example:

`feat: implement booking creation API`

### Description

- What changed?
- Why was it changed?
- Which features are affected?
- Are database migrations included?
- Are API contracts changed?
- Were tests added?
- Are configuration changes required?

### Review Checklist

- [ ] Code follows project conventions.
- [ ] Business logic is in the correct layer.
- [ ] Authentication and permissions are correct.
- [ ] Input validation is implemented.
- [ ] Database migrations are reviewed.
- [ ] Tests are included.
- [ ] Documentation is updated.
- [ ] No secrets are committed.
- [ ] CI checks pass.

---

## 14. Dependency Management

Use separate dependency groups where appropriate.

Example:

```text
requirements/
├── base.txt
├── development.txt
└── production.txt
```

Guidelines:

- Pin dependencies for reproducible deployments.
- Review package updates.
- Remove unused dependencies.
- Avoid unnecessary packages.
- Check dependency security.
- Keep production dependencies minimal.

---

## 15. Environment Management

Use separate configurations for:

- Development.
- Testing.
- Staging.
- Production.

Refer to:

`technical/backend/environment-variables.md`

Never commit local environment secrets.

Never use production database credentials in automated tests.

---

## 16. Documentation Requirements

Update documentation when changing:

- API endpoints.
- Database models.
- Authentication.
- Permissions.
- Environment variables.
- External integrations.
- Deployment configuration.
- Business workflows.

Relevant documentation belongs in `pellora-docs`.

Backend code changes and documentation changes should remain synchronized.

---

## 17. Recommended Development Order

Recommended backend implementation sequence:

1. Django project initialization.
2. Environment configuration.
3. PostgreSQL connection.
4. Custom user model.
5. Authentication and authorization.
6. Business and provider management.
7. Service catalog.
8. Staff management.
9. Working hours and availability.
10. Booking management.
11. Booking conflict prevention.
12. Notifications.
13. Reviews and ratings.
14. Administrative functionality.
15. External integrations.
16. Performance optimization.
17. Production deployment.

The implementation sequence may be adjusted when dependencies or product requirements change.

---

## 18. Backend Development Checklist

### Before Development

- [ ] Review requirements.
- [ ] Review technical documentation.
- [ ] Identify affected applications.
- [ ] Create feature branch.

### During Development

- [ ] Follow application architecture.
- [ ] Keep business logic in services.
- [ ] Implement validation.
- [ ] Implement permissions.
- [ ] Create migrations.
- [ ] Write automated tests.

### Before Pull Request

- [ ] Run Ruff.
- [ ] Run Django checks.
- [ ] Run pytest.
- [ ] Review migrations.
- [ ] Update documentation.
- [ ] Check for exposed secrets.
- [ ] Write meaningful commit messages.

### Before Merge

- [ ] CI passes.
- [ ] Code review completed.
- [ ] API changes reviewed.
- [ ] Database changes reviewed.
- [ ] Pull request approved.

---

## 19. Final Guidelines

- Follow a consistent Git workflow.
- Keep Django apps modular.
- Separate business logic from HTTP handling.
- Validate all incoming data.
- Enforce permissions on the backend.
- Review database migrations carefully.
- Write automated tests.
- Maintain API documentation.
- Keep dependencies controlled.
- Update technical documentation with implementation changes.