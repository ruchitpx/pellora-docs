# Pellora File Upload Security

## 1. Purpose

This document defines security requirements for uploading, storing, processing, downloading, and deleting files in the Pellora platform.

Pellora may allow customers, providers, and staff members to upload files for profile management, business presentation, and other platform functionality.

File uploads introduce security risks because uploaded content originates from users and cannot be trusted.

This document covers:

- File type validation.
- File size restrictions.
- File content inspection.
- Malware protection.
- Secure file storage.
- File access authorization.
- File download security.
- Image processing.
- File retention and deletion.
- Upload monitoring.
- Security testing.

These requirements apply to the Django backend, Angular frontend, and Flutter mobile application.

---

## 2. Security Principles

Pellora follows these principles for file upload security.

### 2.1 Never Trust Uploaded Files

Uploaded files must be treated as untrusted input.

Do not trust:

- File extensions.
- Client-provided MIME types.
- Original filenames.
- Browser validation.
- Mobile application validation.
- File metadata.

The backend must independently validate uploaded content.

### 2.2 Defense in Depth

File security must combine multiple controls:

- Authentication.
- Authorization.
- File size restrictions.
- Content validation.
- Safe filenames.
- Malware scanning where appropriate.
- Secure storage.
- Restricted access.
- Monitoring.

### 2.3 Least Privilege

Users should only upload, access, modify, or delete files permitted by their roles and ownership.

### 2.4 Secure Storage

Private files must not be publicly accessible without authorization.

### 2.5 Data Minimization

Store only files required for a defined business purpose.

---

## 3. File Upload Use Cases

Pellora may support the following upload categories.

| Category | Example | Access |
|---|---|---|
| Customer profile image | Profile photograph | According to profile visibility |
| Provider profile image | Business or provider photograph | Public or restricted according to settings |
| Service image | Beauty or grooming service image | Public when published |
| Staff profile image | Staff photograph | According to provider configuration |
| Business document | Verification document | Restricted |
| Supporting document | Operational attachment | Restricted |

The actual supported file categories should be defined by the corresponding product features.

---

## 4. File Security Architecture

```mermaid
flowchart TB
    A["Angular / Flutter Client"] --> B["Django REST API"]
    B --> C["Authentication"]
    C --> D["Authorization"]
    D --> E["Upload Validation"]
    E --> F["Content Inspection"]
    F --> G["Optional Malware Scanning"]
    G --> H["Secure File Storage"]
    H --> I["Database File Metadata"]
    I --> J["Authorized Download"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Angular | Basic upload validation and user feedback |
| Flutter | Basic upload validation and user feedback |
| Django REST API | Authoritative upload validation |
| Authorization layer | Verify upload permissions |
| Content inspection | Validate file content |
| Malware scanner | Inspect files where appropriate |
| Storage service | Store uploaded files securely |
| PostgreSQL | Store file metadata and relationships |

The backend must control the upload and download lifecycle.

---

## 5. Allowed File Types

Pellora should define an explicit allowlist of supported file types.

An illustrative allowlist:

| Category | Extensions | MIME Types |
|---|---|---|
| JPEG image | `.jpg`, `.jpeg` | `image/jpeg` |
| PNG image | `.png` | `image/png` |
| WebP image | `.webp` | `image/webp` |
| PDF document | `.pdf` | `application/pdf` |

The final allowlist should depend on actual product requirements.

Avoid allowing arbitrary file uploads.

### Prohibited or Restricted Types

Unless a specific business requirement exists, reject:

- Executable files.
- Shell scripts.
- HTML files.
- JavaScript files.
- Server-side scripts.
- Batch files.
- Unknown binary formats.
- Archive files containing unrestricted content.

Do not accept SVG uploads without a specific sanitization and serving strategy. SVG can contain active content and introduce browser security risks.

---

## 6. File Size Restrictions

File size limits protect application availability and reduce resource abuse.

Suggested initial limits:

| File Category | Suggested Maximum |
|---|---:|
| Profile image | 5 MB |
| Service image | 5 MB |
| Business image | 10 MB |
| Supporting PDF | 10 MB |

These values are initial recommendations and should be adjusted according to actual product requirements and infrastructure capacity.

### Requirements

- Enforce limits on the backend.
- Validate size before processing.
- Reject oversized uploads.
- Apply request body limits at the infrastructure layer.
- Avoid loading unnecessarily large files into memory.
- Apply limits to both individual files and total request payloads.

Frontend size validation should provide early feedback but must not replace backend enforcement.

---

## 7. File Extension Validation

File extensions provide an initial indication of file type but are not reliable proof of content.

A malicious file can be renamed to use an allowed extension.

### Requirements

- Normalize filenames.
- Validate extensions against an allowlist.
- Compare extensions with detected content type.
- Reject unexpected combinations.
- Avoid using the original filename as a storage path.

Example:

A file named `profile.jpg` should not be accepted as a valid JPEG merely because its extension is `.jpg`.

---

## 8. MIME Type Validation

The backend should inspect the uploaded file and verify its actual content type.

Do not rely exclusively on the browser-provided `Content-Type` header.

### Validation Strategy

1. Receive the file.
2. Validate file size.
3. Inspect its content.
4. Detect the actual file type.
5. Compare detected type with the allowed list.
6. Reject mismatches.
7. Continue to additional security checks.

For images, use a maintained image-processing library to verify that the file can be decoded successfully.

For documents, use appropriate file inspection tools.

---

## 9. Filename Security

Original filenames may contain malicious or unexpected values.

Potential problems include:

- Path traversal.
- Special characters.
- Unicode normalization issues.
- Extremely long filenames.
- Confusing extensions.
- Overwriting existing files.

### Requirements

- Generate server-side storage names.
- Never use raw user filenames as filesystem paths.
- Remove or normalize unsafe characters in display names.
- Prevent directory traversal.
- Avoid filename collisions.
- Store original filenames only when needed.

Example generated filename:

```text
uploads/providers/8f3a2d9c-1e74-4c1b-a321-6c7d8e9f0123.webp
```

A UUID or equivalent random identifier can be used for storage naming.

---

## 10. Django Backend Validation

The Django backend is responsible for authoritative validation.

Example:

```python
from pathlib import Path

from django.core.exceptions import ValidationError

ALLOWED_EXTENSIONS = {
    ".jpg",
    ".jpeg",
    ".png",
    ".webp",
}

MAX_FILE_SIZE = 5 * 1024 * 1024


def validate_uploaded_image(uploaded_file):
    extension = Path(uploaded_file.name).suffix.lower()

    if extension not in ALLOWED_EXTENSIONS:
        raise ValidationError("Unsupported file extension.")

    if uploaded_file.size > MAX_FILE_SIZE:
        raise ValidationError("File size exceeds the allowed limit.")

    return uploaded_file
```

This is only a basic validation example.

Production validation must also inspect the actual file content and verify that it is a valid supported image.

Do not assume extension and size validation are sufficient.

---

## 11. Image Processing Security

Pellora may process uploaded images for profile and service presentation.

Image processing introduces additional risks, including malformed image files and resource exhaustion.

### Requirements

- Use maintained image-processing libraries.
- Validate image dimensions.
- Limit processing resources.
- Reject malformed images.
- Restrict supported image formats.
- Avoid trusting image metadata.
- Remove unnecessary metadata.
- Generate optimized derivatives where appropriate.

### Image Dimensions

Define maximum dimensions according to product requirements.

For example:

- Profile images: square or near-square.
- Service images: responsive aspect ratios.
- Business images: supported landscape or portrait formats.

### Metadata Removal

Where appropriate, remove unnecessary metadata such as:

- EXIF information.
- Embedded GPS coordinates.
- Device information.
- Unnecessary camera metadata.

This helps reduce accidental exposure of personal information.

---

## 12. Malware Scanning

Malware scanning may be required for document uploads or other file categories.

### Recommended Approach

For higher-risk uploads:

1. Store the file in a quarantine location.
2. Prevent public access.
3. Scan the file using an approved malware detection service.
4. Record the scan result.
5. Mark the file as approved or rejected.
6. Move approved files to the appropriate storage location.
7. Delete or isolate rejected files.

### Important

A file must not become available to users before required security checks are complete.

Malware scanning requirements should be based on file category and threat assessment.

Image-only upload workflows may use a different inspection strategy from document upload workflows.

---

## 13. Secure File Storage

Uploaded files must be stored separately from application source code.

Possible storage options include:

- Private object storage.
- Dedicated media storage.
- Restricted filesystem storage.

The final storage provider has not yet been selected.

### Requirements

- Use unique storage identifiers.
- Restrict storage access.
- Protect storage credentials.
- Separate public and private files.
- Apply appropriate encryption.
- Prevent executable file execution.
- Maintain backup procedures.
- Monitor storage capacity.

### Storage Organization

Illustrative structure:

```text
media/
├── public/
│   ├── providers/
│   ├── services/
│   └── profiles/
└── private/
    ├── verification-documents/
    └── supporting-documents/
```

The actual storage implementation may use object-storage prefixes rather than physical directories.

---

## 14. Public and Private Files

Pellora should explicitly classify uploaded files.

### 14.1 Public Files

Examples:

- Published provider profile images.
- Published service images.
- Public business photographs.

Public files may be accessible through controlled public URLs.

### 14.2 Private Files

Examples:

- Business verification documents.
- Customer supporting documents.
- Private operational attachments.
- Sensitive identity-related documents, if such functionality is introduced.

Private files must require authorization.

### 14.3 Access Control

Before allowing access to a private file, the backend must verify:

- The requesting user is authenticated.
- The user has permission to access the associated resource.
- The file belongs to the relevant account or business.
- The file is in an approved state.
- The request complies with any additional access restrictions.

Possession of a file identifier must not grant access.

---

## 15. File Download Security

File downloads must follow the same authorization principles as uploads.

### Requirements

- Authenticate protected downloads.
- Verify resource ownership.
- Restrict private file access.
- Avoid predictable public identifiers.
- Use short-lived signed URLs where appropriate.
- Set appropriate response headers.
- Prevent path traversal.
- Avoid exposing internal storage paths.

### Download Headers

For private files, consider:

```http
Cache-Control: private, no-store
X-Content-Type-Options: nosniff
Content-Disposition: attachment
```

The appropriate `Content-Disposition` depends on the file type and intended user experience.

For potentially active content, prefer attachment downloads rather than inline browser rendering.

---

## 16. Content Delivery Network Security

If Pellora introduces a CDN for public media:

- Restrict origin access.
- Serve only approved public files.
- Configure appropriate cache behavior.
- Avoid caching private documents publicly.
- Prevent unrestricted origin access.
- Use HTTPS.
- Review access logs.

Private files should use an authenticated delivery mechanism or appropriately scoped short-lived access URLs.

Do not configure a public CDN distribution to expose an entire private storage bucket.

---

## 17. Upload Authorization

Only authorized users should be allowed to upload files.

### Customer Uploads

Customers may upload files associated with their own accounts or supported workflows.

### Provider Uploads

Providers may upload files associated with their own business profiles and services.

### Staff Uploads

Staff members may upload files only where their assigned permissions allow it.

### Administrative Uploads

Administrative uploads should be restricted to authorized operations.

### Backend Enforcement

The backend must verify ownership and permissions before accepting a file.

Do not trust user-supplied account, provider, or staff identifiers without authorization checks.

---

## 18. File Replacement and Deletion

File replacement and deletion must be controlled.

### Replacement Workflow

1. Authenticate the user.
2. Verify ownership and permissions.
3. Validate the replacement file.
4. Store the new file safely.
5. Update the database reference.
6. Remove the old file when safe.
7. Record the operation where required.

Avoid deleting the existing file before confirming that the replacement has been stored successfully.

### Deletion Requirements

- Verify deletion permissions.
- Remove database references appropriately.
- Delete associated storage objects.
- Handle failed deletion operations.
- Consider backup retention.
- Record important deletion events.

A failed storage deletion should not silently leave unmanaged sensitive files.

---

## 19. Upload Rate Limiting

File uploads can consume significant network, storage, and processing resources.

Apply appropriate rate limits.

Possible controls:

- Maximum upload requests per user.
- Maximum total upload size per request.
- Maximum daily upload volume.
- Maximum concurrent processing jobs.
- Restrictions for suspicious accounts.

Limits should be configured according to actual usage patterns and infrastructure capacity.

Rate limiting should be enforced by the backend and, where appropriate, the infrastructure layer.

---

## 20. Asynchronous File Processing

Large or expensive file-processing operations may be performed asynchronously.

Examples:

- Image resizing.
- Thumbnail generation.
- Malware scanning.
- Document inspection.
- Media optimization.

### Processing Workflow

```mermaid
flowchart TD
    A["Receive Upload"] --> B["Validate Request"]
    B --> C["Store in Quarantine"]
    C --> D["Create Processing Job"]
    D --> E["Inspect and Process"]
    E --> F{"Approved?"}
    F -->|Yes| G["Move to Approved Storage"]
    F -->|No| H["Reject and Delete or Isolate"]
    G --> I["Update File Status"]
    H --> I
```

The processing system must:

- Limit resource consumption.
- Handle failures.
- Prevent duplicate processing.
- Track processing status.
- Avoid exposing unapproved files.

---

## 21. Database File Metadata

PostgreSQL should store metadata and relationships for uploaded files.

Possible fields include:

| Field | Description |
|---|---|
| `id` | File identifier |
| `owner_id` | Associated owner |
| `file_name` | Safe display filename |
| `storage_key` | Internal storage identifier |
| `file_type` | Validated file category |
| `file_size` | File size in bytes |
| `visibility` | Public or private |
| `status` | Processing or approval state |
| `created_at` | Upload timestamp |
| `updated_at` | Last modification timestamp |

Possible file statuses:

- `pending`
- `processing`
- `approved`
- `rejected`
- `deleted`

These values are illustrative and should be aligned with the implemented model.

Do not store unnecessary file contents directly in ordinary database fields when dedicated file storage is more appropriate.

---

## 22. Error Handling

File upload errors should be clear without exposing internal implementation details.

Possible user-facing errors:

- Unsupported file type.
- File size exceeds the limit.
- File could not be processed.
- Upload failed.
- Access denied.
- File is unavailable.

Avoid exposing:

- Internal filesystem paths.
- Storage credentials.
- Detailed processing stack traces.
- Internal server configuration.
- Private storage identifiers where unnecessary.

Detailed diagnostics should be recorded securely.

---

## 23. File Upload Logging and Auditing

Important file operations should be auditable.

Record relevant events such as:

- Upload initiated.
- Upload completed.
- Upload rejected.
- File downloaded.
- File replaced.
- File deleted.
- Malware scan failed.
- Unauthorized access attempted.

Audit records should contain:

- Actor identifier.
- File identifier.
- Operation.
- Timestamp.
- Relevant result.
- Request correlation identifier where available.

Avoid logging file contents or unnecessary personal information.

---

## 24. File Upload Testing

Security tests should cover the complete upload lifecycle.

### Validation

- Allowed files are accepted.
- Unsupported extensions are rejected.
- MIME mismatches are rejected.
- Oversized files are rejected.
- Malformed files are rejected.

### Authorization

- Unauthenticated uploads are rejected.
- Customers cannot modify unrelated customer files.
- Providers cannot modify unrelated business files.
- Private downloads require authorization.

### Storage

- Uploaded filenames cannot cause path traversal.
- Existing files cannot be overwritten unexpectedly.
- Private files are not publicly accessible.
- Rejected files cannot be downloaded.

### Processing

- Image processing handles malformed content safely.
- Resource limits are enforced.
- Failed processing does not expose unapproved files.
- Duplicate processing is handled safely.

### Deletion

- Unauthorized deletion is rejected.
- Associated storage objects are removed.
- Failed deletion operations are tracked.

---

## 25. File Upload Security Checklist

### Validation

- [ ] Allowed file types are explicitly defined.
- [ ] File size limits are enforced.
- [ ] File content is inspected.
- [ ] MIME types are verified.
- [ ] Filenames are generated safely.
- [ ] Image dimensions are restricted.

### Authorization

- [ ] Upload operations require appropriate authentication.
- [ ] Ownership is verified.
- [ ] Private downloads require authorization.
- [ ] File deletion permissions are enforced.

### Storage

- [ ] Public and private files are separated.
- [ ] Storage credentials are protected.
- [ ] Private files are not publicly accessible.
- [ ] File access is controlled.
- [ ] Backups are protected.

### Processing

- [ ] Malformed files are rejected.
- [ ] Malware scanning is applied where appropriate.
- [ ] Image metadata is removed where appropriate.
- [ ] Processing resource limits are enforced.
- [ ] Unapproved files remain inaccessible.

### Operations

- [ ] Upload rate limits are configured.
- [ ] File operations are audited.
- [ ] Storage capacity is monitored.
- [ ] Deletion procedures are documented.
- [ ] Security tests cover upload and download workflows.

---

## 26. Related Documentation

- [Security Architecture](security-architecture.md)
- [API Security](api-security.md)
- [Data Protection and Privacy](data-protection-and-privacy.md)
- [Secrets and Credentials](secrets-and-credentials.md)
- [Database Security](database-security.md)
- [Logging and Auditing](logging-and-auditing.md)
- [Vulnerability Management](vulnerability-management.md)
- [Security Testing](security-testing.md)
- [Backend File Storage and Media](../backend/file-storage-and-media.md)
- [Backend API Standards](../backend/api-standards.md)
- [Backend Security](../backend/security.md)
- [Frontend Forms and Validation](../frontend/forms-and-validation.md)
- [Mobile API Integration](../mobile/api-integration.md)
- [DevOps Backup and Recovery](../devops/backup-and-recovery.md)

---

## 27. Maintenance

Review this document whenever:

- New upload categories are introduced.
- Storage infrastructure changes.
- File processing capabilities change.
- Private document functionality is added.
- New third-party scanning services are introduced.
- File retention requirements change.
- A file-related security incident occurs.

File upload security must be enforced consistently across all Pellora clients and backend services.