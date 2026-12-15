# Backend Data Import and Export

## 1. Purpose

This document defines how Pellora handles importing and exporting business data.

Data import and export features support:

- Onboarding new businesses and providers.
- Importing service catalogs.
- Importing staff information.
- Exporting bookings and customer records.
- Generating business reports.
- Migrating data from external systems.
- Providing administrators with controlled data access.

All import and export operations must follow Pellora's validation, authorization, privacy, and data integrity rules.

---

## 2. Supported Data

### 2.1 Importable Data

| Data | Format | Priority |
|---|---|---|
| Business information | CSV, XLSX | Medium |
| Business locations | CSV, XLSX | Medium |
| Service categories | CSV, XLSX | Medium |
| Services and pricing | CSV, XLSX | High |
| Staff information | CSV, XLSX | High |
| Staff-service assignments | CSV, XLSX | Medium |
| Working hours | CSV, XLSX | Medium |
| Time-off records | CSV, XLSX | Medium |
| Customer information | CSV, XLSX | Future |
| Historical bookings | CSV, XLSX | Future |

### 2.2 Exportable Data

| Data | Format | Priority |
|---|---|---|
| Bookings | CSV, XLSX | High |
| Customers | CSV, XLSX | Medium |
| Services | CSV, XLSX | High |
| Staff | CSV, XLSX | Medium |
| Business locations | CSV, XLSX | Medium |
| Reviews | CSV, XLSX | Low |
| Revenue summaries | CSV, XLSX | Future |
| Operational reports | CSV, XLSX | Future |

PDF reports may be introduced later for printable business reports.

---

## 3. Supported File Formats

### 3.1 CSV

CSV is the preferred format for simple data exchange.

Advantages:

- Easy to generate.
- Supported by spreadsheet applications.
- Suitable for large tabular datasets.
- Simple to process using Python.

Example:

```csv
name,description,duration_minutes,price
Haircut,Basic haircut,30,300
Hair Coloring,Professional hair coloring,90,1500
Facial,Standard facial treatment,60,800
```

### 3.2 XLSX

XLSX is useful for business users who work with spreadsheets.

Recommended Python library:

- `openpyxl`

Use XLSX for templates and reports that benefit from multiple worksheets, formatting, or data validation.

### 3.3 JSON

JSON may be used for system-to-system data migration and internal integrations.

JSON imports should follow documented schemas and validation rules.

---

## 4. Application Architecture

Import and export functionality belongs in the backend.

```mermaid
flowchart TD
    U["Authorized User"] --> API["Django REST API"]
    API --> P["Permission Validation"]
    P --> I["Import / Export Service"]
    I --> V["Validation Layer"]
    V --> DB["PostgreSQL"]
    I --> S["File Storage"]
    I --> T["Background Task Queue"]
    T --> R["Generated Export / Import Result"]
    R --> U
```

Responsibilities:

| Component | Responsibility |
|---|---|
| Django REST API | Receive import/export requests |
| Permission layer | Verify user access |
| Import service | Parse and process input files |
| Validation layer | Validate data and relationships |
| Export service | Retrieve and format data |
| PostgreSQL | Store application records |
| Object storage | Store temporary and generated files |
| Celery | Process large jobs asynchronously |

Small operations may run synchronously. Large operations should use background tasks.

---

## 5. Django Application Structure

Import and export functionality can initially live inside the relevant Django apps.

For example:

```text
apps/
├── businesses/
│   ├── imports.py
│   ├── exports.py
│   └── services/
├── catalog/
│   ├── imports.py
│   ├── exports.py
│   └── services/
├── bookings/
│   ├── exports.py
│   └── services/
└── common/
    └── data_transfer/
        ├── parsers.py
        ├── validators.py
        ├── exceptions.py
        ├── storage.py
        └── utils.py
```

Keep business-specific validation in the corresponding Django app.

Avoid placing all import/export logic in a single large utility module.

---

## 6. Import Workflow

Recommended import process:

1. User downloads an import template.
2. User fills in the required data.
3. User uploads the completed file.
4. Backend validates file type and size.
5. Backend parses the file.
6. Backend validates individual rows.
7. Backend checks business ownership and permissions.
8. Backend identifies duplicate or conflicting records.
9. User receives a validation summary.
10. User confirms the import when required.
11. Backend processes valid records.
12. Backend returns an import report.

For large imports, steps 5–12 should be handled asynchronously.

---

## 7. Import Validation

Validation must happen before writing data to PostgreSQL.

### 7.1 File Validation

Check:

- Allowed file extensions.
- Actual file format.
- Maximum file size.
- Required columns.
- Duplicate column names.
- Empty files.
- Invalid encoding.
- Malformed CSV or XLSX content.

Do not trust the uploaded filename or MIME type alone.

### 7.2 Field Validation

Examples:

| Field | Validation |
|---|---|
| Service name | Required, valid length |
| Description | Optional, maximum length |
| Duration | Positive integer |
| Price | Non-negative decimal |
| Staff email | Valid email format |
| Phone number | Valid supported format |
| Working hours | Valid time range |
| Business ID | Must belong to authorized business |

Use the same domain rules as normal API operations wherever possible.

### 7.3 Relationship Validation

Validate related records before importing.

Examples:

- Service category belongs to the business.
- Staff member belongs to the business.
- Staff-service assignment references valid records.
- Business location belongs to the business.
- Working hours reference valid staff or locations.

Never accept arbitrary object IDs without checking ownership and authorization.

---

## 8. Import Strategies

### 8.1 All-or-Nothing Import

If any row is invalid, reject the entire import.

Use this strategy when partial data would create inconsistent business records.

### 8.2 Partial Import

Import valid rows and report invalid rows.

Example:

```text
Total rows: 100
Successful rows: 92
Failed rows: 8
```

This is useful for large service catalogs and staff imports.

### 8.3 Dry Run

A dry run validates data without saving records.

It should return:

- Total rows.
- Valid rows.
- Invalid rows.
- Duplicate rows.
- Validation errors.
- Potential conflicts.

Dry-run support is recommended for business-critical imports.

---

## 9. Import Error Reporting

Return actionable errors.

Example:

```json
{
  "status": "failed",
  "summary": {
    "total_rows": 3,
    "successful_rows": 0,
    "failed_rows": 2
  },
  "errors": [
    {
      "row": 2,
      "field": "duration_minutes",
      "message": "Duration must be greater than zero."
    },
    {
      "row": 3,
      "field": "price",
      "message": "Price must be a valid non-negative number."
    }
  ]
}
```

For large imports, provide a downloadable error report.

Avoid exposing internal database errors or sensitive information in import reports.

---

## 10. Import Transaction Management

Use Django database transactions to maintain data integrity.

Example:

```python
from django.db import transaction


@transaction.atomic
def import_services(validated_rows, business):
    created_services = []

    for row in validated_rows:
        service = Service.objects.create(
            business=business,
            name=row["name"],
            duration_minutes=row["duration_minutes"],
            price=row["price"],
        )
        created_services.append(service)

    return created_services
```

This example illustrates an all-or-nothing transaction.

For large imports:

- Process data in controlled batches.
- Define whether partial success is allowed.
- Record each batch's result.
- Make retries safe.
- Avoid holding database transactions open for unnecessarily long periods.

---

## 11. Export Workflow

Recommended export process:

1. User requests an export.
2. Backend authenticates the user.
3. Backend checks permissions and business ownership.
4. Backend validates filters.
5. Backend retrieves permitted records.
6. Backend formats the data.
7. Backend generates CSV or XLSX.
8. Backend stores the generated file temporarily if necessary.
9. Backend returns the file or a secure download link.

Large exports should run in the background.

---

## 12. Export Filters

Users should be able to filter exported data.

For bookings, possible filters include:

- Date range.
- Booking status.
- Staff member.
- Service.
- Business location.
- Booking location type.
- Customer.
- Payment status, when payments are implemented.

Example:

```text
GET /api/v1/bookings/export/
    ?start_date=2026-12-01
    &end_date=2026-12-31
    &status=completed
    &format=csv
```

The backend must apply the same authorization rules as the normal booking API.

---

## 13. Export Security

Exports may contain personal and business-sensitive information.

Security requirements:

- Require authentication.
- Verify business ownership.
- Apply role-based permissions.
- Export only authorized fields.
- Exclude passwords, tokens, and internal secrets.
- Protect generated files.
- Use short-lived download links.
- Delete temporary files according to retention policy.
- Record sensitive export operations in audit logs.

Customer personal information should only be included when the requesting user has a legitimate business need and appropriate permissions.

---

## 14. CSV Export Safety

Spreadsheet applications may interpret values beginning with characters such as:

- `=`
- `+`
- `-`
- `@`

as formulas.

Untrusted user-controlled values must be handled safely when generating CSV files.

Use a CSV serialization library and apply a documented formula-injection mitigation strategy.

Do not assume that quoting CSV fields alone prevents spreadsheet formula execution.

---

## 15. API Endpoints

Suggested endpoints:

### Import Templates

```http
GET /api/v1/imports/templates/services/
GET /api/v1/imports/templates/staff/
GET /api/v1/imports/templates/working-hours/
```

### Import Operations

```http
POST /api/v1/imports/services/validate/
POST /api/v1/imports/services/
POST /api/v1/imports/staff/validate/
POST /api/v1/imports/staff/
```

### Export Operations

```http
GET /api/v1/exports/bookings/
GET /api/v1/exports/services/
GET /api/v1/exports/staff/
```

### Background Job Status

```http
GET /api/v1/data-jobs/{job_id}/
```

These endpoints are proposed conventions. Final routes should follow the API standards documented in `api-standards.md`.

---

## 16. Import and Export Job Tracking

For asynchronous operations, maintain a job record.

Suggested fields:

| Field | Description |
|---|---|
| id | Job identifier |
| business | Related business, if applicable |
| requested_by | User who requested the job |
| job_type | Import or export |
| resource_type | Bookings, services, staff, etc. |
| status | Pending, processing, completed, failed |
| total_rows | Total records processed |
| successful_rows | Successful records |
| failed_rows | Failed records |
| file_path | Temporary file location |
| error_file_path | Validation report location |
| created_at | Request time |
| started_at | Processing start |
| completed_at | Processing completion |

Possible statuses:

```text
pending
processing
completed
partially_completed
failed
cancelled
```

Job records should follow the project's data retention policy.

---

## 17. Performance Considerations

For large datasets:

- Use background workers.
- Process records in batches.
- Use `bulk_create()` where appropriate.
- Avoid unnecessary ORM queries.
- Use `select_related()` and `prefetch_related()` for exports.
- Limit maximum file size.
- Limit maximum rows per import.
- Avoid loading very large files entirely into memory.
- Monitor task execution time.
- Provide job progress where useful.

Bulk operations may bypass model `save()` methods and Django signals. Ensure required business logic is executed explicitly before using them.

---

## 18. Testing Strategy

### Import Tests

Test:

- Valid CSV import.
- Valid XLSX import.
- Missing required columns.
- Invalid file format.
- Empty files.
- Invalid field values.
- Duplicate records.
- Invalid relationships.
- Unauthorized imports.
- Cross-business data access.
- Partial import behavior.
- All-or-nothing rollback.
- Dry-run behavior.
- Large file handling.

### Export Tests

Test:

- CSV generation.
- XLSX generation.
- Date filters.
- Status filters.
- Business ownership restrictions.
- Role-based permissions.
- Sensitive field exclusion.
- CSV formula-injection protection.
- Empty result sets.
- Large export processing.
- Download link expiration.

### Background Task Tests

Test:

- Job creation.
- Job status transitions.
- Worker failures.
- Retry behavior.
- Duplicate task execution.
- Temporary file cleanup.

---

## 19. Implementation Roadmap

### Phase 1: Initial Business Onboarding

- Service catalog CSV template.
- Service import validation.
- Service import.
- Import error reports.

### Phase 2: Provider Management

- Staff import.
- Working hours import.
- Business location import.
- Dry-run validation.

### Phase 3: Business Reporting

- Booking CSV export.
- Date and status filters.
- Staff and service exports.
- Secure file downloads.

### Phase 4: Advanced Data Management

- XLSX support.
- Background import/export jobs.
- Historical booking migration.
- Revenue reports.
- Scheduled exports.
- External system integrations.

---

## 20. Production Readiness Checklist

### Import

- [ ] File type validation implemented.
- [ ] File size limits configured.
- [ ] Required field validation implemented.
- [ ] Relationship ownership validated.
- [ ] Duplicate handling defined.
- [ ] Transaction strategy documented.
- [ ] Dry-run support implemented where needed.
- [ ] Import error reports available.

### Export

- [ ] Authentication required.
- [ ] Business ownership checked.
- [ ] Role-based permissions applied.
- [ ] Sensitive fields excluded.
- [ ] CSV formula-injection mitigation implemented.
- [ ] Large exports processed asynchronously.
- [ ] Temporary files cleaned up.

### Operations

- [ ] Background job tracking implemented.
- [ ] Retry behavior documented.
- [ ] Import/export activity audited.
- [ ] Monitoring configured.
- [ ] Automated tests implemented.

---

## 21. Related Documentation

- `technical/backend/project-structure.md`
- `technical/backend/models-and-relationships.md`
- `technical/backend/api-standards.md`
- `technical/backend/management-commands-and-tasks.md`
- `technical/backend/audit-logging.md`
- `technical/backend/file-storage-and-media.md`
- `technical/backend/security.md`
- `technical/backend/testing-strategy.md`