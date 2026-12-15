# Management Commands and Background Tasks

## 1. Overview

Pellora requires scheduled operations and background processing to handle tasks that should not block normal API requests.

Examples include:

- Booking reminders.
- Email notifications.
- Push notifications.
- Expired booking cleanup.
- Notification retries.
- Data maintenance.
- Scheduled reports.
- Administrative operations.

Django management commands and background tasks serve different purposes.

| Feature | Purpose |
|---|---|
| Django Management Commands | Execute administrative and maintenance operations |
| Celery Tasks | Execute asynchronous background operations |
| Celery Beat | Schedule recurring background operations |
| Redis | Optional task broker and cache |

---

## 2. Architecture

```mermaid
flowchart TD
    A["Django REST API"] --> B["Application Services"]
    B --> C["Task Queue"]
    C --> D["Redis"]
    D --> E["Celery Worker"]

    F["Celery Beat"] --> D

    G["Django Management Commands"] --> H["Django Application"]
    E --> H

    H --> I[("PostgreSQL")]
    H --> J["Email / Push / WhatsApp"]
```

### Responsibilities

- Django commands handle manual and operational tasks.
- Celery handles asynchronous processing.
- Celery Beat schedules recurring tasks.
- Redis transports queued tasks when configured.
- PostgreSQL stores application and task-related business data.

---

## 3. Directory Structure

Recommended backend structure:

```text
pellora-back/
├── apps/
│   ├── bookings/
│   │   ├── management/
│   │   │   └── commands/
│   │   │       ├── __init__.py
│   │   │       └── cleanup_bookings.py
│   │   └── tasks.py
│   │
│   ├── notifications/
│   │   └── tasks.py
│   │
│   └── accounts/
│       └── management/
│           └── commands/
│
├── config/
│   ├── celery.py
│   └── __init__.py
│
└── common/
    └── tasks.py
```

Place commands inside the Django app responsible for the related business functionality.

---

## 4. Django Management Commands

Django management commands provide custom operations through `manage.py`.

### Common Use Cases

- Create initial platform data.
- Clean expired records.
- Generate reports.
- Import business data.
- Validate application configuration.
- Reconcile inconsistent records.
- Perform maintenance operations.

### Example: Cleanup Command

Create:

```text
apps/bookings/management/commands/cleanup_bookings.py
```

Implementation:

```python
from django.core.management.base import BaseCommand

from apps.bookings.services.cleanup import (
    cleanup_expired_bookings,
)


class Command(BaseCommand):
    help = "Clean up expired booking records"

    def handle(self, *args, **options):
        result = cleanup_expired_bookings()

        self.stdout.write(
            self.style.SUCCESS(
                f"Cleanup completed: {result}"
            )
        )
```

Run:

```bash
python manage.py cleanup_bookings
```

The business logic should remain inside the service layer rather than being duplicated in the command.

---

## 5. Recommended Management Commands

| Command | Purpose | Priority |
|---|---|---|
| `seed_initial_data` | Create initial categories and configuration | High |
| `cleanup_bookings` | Handle eligible expired bookings | Medium |
| `cleanup_notifications` | Remove eligible old notification records | Medium |
| `send_booking_reminders` | Trigger due reminders | High |
| `reconcile_bookings` | Identify inconsistent booking records | Medium |
| `generate_reports` | Generate operational reports | Future |
| `import_businesses` | Import approved business data | Future |

Commands should support safe execution and clear output.

For destructive operations, consider a dry-run option.

---

## 6. Celery Background Processing

Celery may be introduced when asynchronous workloads become necessary.

### Installation

```bash
pip install celery redis
```

### Celery Configuration

Create:

```text
config/celery.py
```

Example:

```python
import os

from celery import Celery

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "config.settings.development",
)

app = Celery("pellora")

app.config_from_object(
    "django.conf:settings",
    namespace="CELERY",
)

app.autodiscover_tasks()
```

Update `config/__init__.py`:

```python
from .celery import app as celery_app

__all__ = ("celery_app",)
```

Configure the broker through environment variables.

```python
CELERY_BROKER_URL = env("CELERY_BROKER_URL")

CELERY_RESULT_BACKEND = env(
    "CELERY_RESULT_BACKEND",
    default=None,
)
```

---

## 7. Example Background Task

Create:

```text
apps/notifications/tasks.py
```

Example:

```python
from celery import shared_task

from apps.notifications.services.email import (
    send_pending_notification,
)


@shared_task(
    autoretry_for=(Exception,),
    retry_backoff=True,
    retry_kwargs={"max_retries": 3},
)
def send_notification_task(notification_id):
    send_pending_notification(notification_id)
```

Run a worker:

```bash
celery -A config worker --loglevel=INFO
```

This example illustrates the task structure. Production implementations should distinguish temporary provider failures from permanent failures rather than retrying every exception.

---

## 8. Booking Reminder Tasks

Booking reminders are an important Pellora background operation.

### Reminder Requirements

- Send reminders before confirmed bookings.
- Respect customer notification preferences.
- Respect provider notification preferences.
- Avoid duplicate reminders.
- Handle timezone conversion correctly.
- Track delivery attempts.
- Handle cancelled bookings.
- Retry temporary failures.

### Example Reminder Schedule

| Reminder | Example Timing |
|---|---|
| First reminder | 24 hours before |
| Second reminder | 2 hours before |
| Provider reminder | Before the appointment |

Actual reminder timings should be configurable.

### Reminder Flow

```mermaid
flowchart TD
    A["Scheduled Reminder Task"] --> B["Find Due Reminders"]
    B --> C["Check Booking Status"]
    C --> D{"Still Confirmed?"}
    D -->|No| E["Skip Reminder"]
    D -->|Yes| F["Check Notification Preference"]
    F --> G["Create Notification"]
    G --> H["Queue Delivery"]
    H --> I["Record Delivery Result"]
```

---

## 9. Scheduled Tasks with Celery Beat

Celery Beat schedules recurring operations.

Example:

```python
from celery.schedules import crontab

CELERY_BEAT_SCHEDULE = {
    "process-booking-reminders": {
        "task": (
            "apps.notifications.tasks."
            "process_booking_reminders"
        ),
        "schedule": crontab(minute="*/5"),
    },
}
```

Run the scheduler:

```bash
celery -A config beat --loglevel=INFO
```

Run the worker separately:

```bash
celery -A config worker --loglevel=INFO
```

Only one active scheduler should own a particular schedule unless a distributed scheduling solution explicitly supports multiple instances.

---

## 10. Task Reliability

Background tasks must be designed to handle failures.

### Requirements

- Use retries for temporary failures.
- Use exponential backoff.
- Set task time limits.
- Make tasks idempotent.
- Track task status.
- Avoid duplicate processing.
- Log failures.
- Monitor queue length.

### Idempotency

A task should not create duplicate effects when executed more than once.

For example, sending a booking reminder should first verify whether the same reminder has already been successfully processed.

Use database constraints or transactional state changes where necessary to prevent duplicate processing.

---

## 11. Transactional Task Scheduling

Avoid scheduling a background task before the associated database transaction commits.

Use Django's `transaction.on_commit()`.

Example:

```python
from django.db import transaction

from apps.notifications.tasks import (
    send_notification_task,
)


with transaction.atomic():
    booking = create_booking()

    transaction.on_commit(
        lambda: send_notification_task.delay(
            booking.id
        )
    )
```

This prevents a worker from processing a task for database changes that have not yet committed.

For critical workflows where losing a queued event is unacceptable, consider a transactional outbox pattern.

---

## 12. Task Monitoring

Monitor:

- Pending task count.
- Task execution duration.
- Failed task count.
- Retry count.
- Worker availability.
- Scheduler availability.
- Queue processing delays.

Tools may include:

- Celery events.
- Flower.
- Application monitoring platforms.

Do not expose task-monitoring dashboards publicly without authentication and access restrictions.

---

## 13. Testing Management Commands and Tasks

### Management Command Tests

Test:

- Successful command execution.
- Invalid input.
- Empty database.
- Existing records.
- Dry-run behavior.
- Error handling.

### Background Task Tests

Test:

- Successful task execution.
- Temporary provider failure.
- Retry behavior.
- Duplicate task execution.
- Missing database records.
- Cancelled booking handling.
- Notification preference handling.

Use eager task execution or mocked task queues for suitable unit tests. Use integration tests to verify actual worker and broker behavior.

---

## 14. Implementation Roadmap

| Phase | Feature |
|---|---|
| MVP | Basic Django management commands |
| MVP | Email notification processing |
| Initial growth | Celery and Redis |
| Initial growth | Booking reminder tasks |
| Initial growth | Scheduled cleanup tasks |
| Future | Advanced task monitoring |
| Future | Transactional outbox |
| Future | Advanced reporting and reconciliation |

Celery and Redis should be introduced when the operational requirements justify them.

Do not add unnecessary infrastructure to the initial MVP.

---

## 15. Implementation Checklist

- [ ] Establish management command conventions.
- [ ] Create initial data commands.
- [ ] Implement safe cleanup commands.
- [ ] Add dry-run support for destructive operations.
- [ ] Configure Celery when required.
- [ ] Configure Redis when required.
- [ ] Implement notification tasks.
- [ ] Implement booking reminder tasks.
- [ ] Configure Celery Beat.
- [ ] Use transaction commit hooks.
- [ ] Implement task idempotency.
- [ ] Configure retries and timeouts.
- [ ] Add task monitoring.
- [ ] Write command and task tests.

---

## 16. Final Guidelines

- Use management commands for operational tasks.
- Use background workers for asynchronous processing.
- Keep business logic inside service modules.
- Make tasks idempotent.
- Avoid duplicate notifications.
- Schedule tasks after database transactions commit.
- Monitor task failures and queue delays.
- Introduce Celery and Redis according to actual requirements.