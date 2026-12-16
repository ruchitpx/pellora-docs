# File Storage Integration

## 1. Purpose

This document defines how Pellora stores, retrieves, validates, and manages files through external or self-hosted storage services.

File storage supports features such as:

- Customer profile images.
- Provider profile images and business logos.
- Service images and galleries.
- Booking-related attachments, if introduced.
- Administrative documents, where required.
- Other application media approved by the platform.

The integration must provide secure, reliable, and maintainable file handling across the Angular web application, Flutter mobile application, and Django backend.

The storage provider has not yet been finalized. This document therefore describes a provider-independent integration approach.

## 2. Integration architecture

All file operations must be controlled by the backend.

```mermaid
flowchart TD
    A["Angular Web Application"] --> B["Django REST API"]
    C["Flutter Mobile Application"] --> B
    B --> D["File Validation Layer"]
    D --> E["Storage Adapter"]
    E --> F["External or Self-hosted Storage"]
    B --> G["PostgreSQL File Metadata"]
    F --> H["Stored File"]
```

### 2.1 Responsibilities

| Component | Responsibility |
|---|---|
| Angular | File selection, previews, upload progress |
| Flutter | File selection, previews, upload progress |
| Django REST API | Authentication, authorization, validation, upload coordination |
| File validation layer | Type, size, content, and security checks |
| Storage adapter | Provider-independent storage operations |
| Storage provider | Physical file storage and retrieval |
| PostgreSQL | File metadata, ownership, relationships, and lifecycle state |

### 2.2 Backend ownership

The backend must remain responsible for:

- Determining whether a user may upload a file.
- Validating file metadata and content.
- Assigning storage keys.
- Managing file ownership and relationships.
- Controlling access to private files.
- Deleting or replacing files safely.
- Recording file lifecycle events.

Frontend validation improves usability but must never replace backend validation.

## 3. Storage provider strategy

The storage provider is not finalized.

Possible implementation approaches include:

- Object storage compatible with S3 APIs.
- Cloud-provider-managed object storage.
- Self-hosted object storage.
- Local filesystem storage for development.

Production storage should be selected based on:

- Availability and durability.
- Security and access-control capabilities.
- Cost and expected storage growth.
- File size and bandwidth limits.
- Backup and recovery requirements.
- Geographic and data-residency considerations.
- Integration with the deployment environment.

The application should avoid depending directly on a specific provider's SDK throughout the business logic.

## 4. Storage abstraction

Use a storage adapter to isolate provider-specific operations.

Example interface:

```python
from typing import BinaryIO, Protocol


class StorageAdapter(Protocol):
    def save(
        self,
        key: str,
        content: BinaryIO,
        content_type: str,
    ) -> str:
        ...

    def delete(self, key: str) -> None:
        ...

    def exists(self, key: str) -> bool:
        ...

    def get_access_url(
        self,
        key: str,
        expires_in: int | None = None,
    ) -> str:
        ...
```

The interface is illustrative. The final implementation should account for the selected provider's streaming, metadata, and access-control capabilities.

### 4.1 Adapter responsibilities

The adapter should handle:

- Uploading file content.
- Deleting stored objects.
- Checking object existence when necessary.
- Generating controlled access URLs.
- Translating provider-specific errors.
- Applying provider-specific metadata.
- Handling storage timeouts and failures.

Business services should interact with the adapter rather than calling provider SDKs directly.

## 5. File metadata model

Store file metadata in PostgreSQL.

A possible model is:

```python
class StoredFile:
    id: UUID
    owner_id: UUID
    original_filename: str
    storage_key: str
    content_type: str
    file_size: int
    checksum: str | None
    category: str
    visibility: str
    status: str
    created_at: datetime
    updated_at: datetime
```

This is a conceptual model, not a finalized Django model definition.

### 5.1 Important fields

| Field | Description |
|---|---|
| `id` | Unique file identifier |
| `owner_id` | User or account responsible for the file |
| `original_filename` | Sanitized original filename |
| `storage_key` | Internal storage object identifier |
| `content_type` | Validated media type |
| `file_size` | File size in bytes |
| `checksum` | Optional integrity verification value |
| `category` | Profile image, service image, attachment, etc. |
| `visibility` | Public or private access classification |
| `status` | Pending, active, failed, or deletion pending |
| `created_at` | Creation timestamp |
| `updated_at` | Last metadata update |

The actual model may use foreign keys to customers, providers, services, or other domain entities instead of relying only on `owner_id`.

### 5.2 File ownership

Every file must have a clearly defined owner or owning resource.

Examples:

- A customer profile image belongs to the customer account.
- A provider logo belongs to the provider account.
- A service image belongs to a provider's service.
- A booking attachment belongs to the booking and must follow booking access permissions.

Ownership checks must be enforced by the backend.

## 6. File categories

Define supported categories centrally.

| Category | Example | Suggested visibility |
|---|---|---|
| Customer profile | Profile image | Public only if explicitly intended |
| Provider profile | Profile image | Public only if explicitly intended |
| Business branding | Logo or banner | Public |
| Service media | Service photographs | Public |
| Booking attachment | Supporting document | Private |
| Administrative document | Internal document | Private |

Visibility must be explicitly assigned rather than inferred from a filename or upload location.

Public files should contain only content intended for public access.

## 7. Upload workflow

The upload process should follow a controlled sequence.

```mermaid
sequenceDiagram
    participant Client
    participant API as Django API
    participant Validator
    participant Storage
    participant DB as PostgreSQL

    Client->>API: Upload request
    API->>API: Authenticate and authorize
    API->>Validator: Validate file
    Validator-->>API: Validation result
    API->>Storage: Store file
    Storage-->>API: Storage key
    API->>DB: Save file metadata
    DB-->>API: Metadata saved
    API-->>Client: Upload response
```

### 7.1 Upload steps

1. The client selects a file.
2. The client submits the file using an authenticated API request.
3. The backend authenticates the user.
4. The backend checks upload permissions and ownership.
5. The backend validates file size, type, and content.
6. The backend generates a unique storage key.
7. The backend uploads the file through the storage adapter.
8. The backend records file metadata.
9. The API returns the file identifier and permitted access information.

The API must not return internal credentials or unrestricted storage configuration.

### 7.2 Upload response

A successful response may contain:

```json
{
  "id": "file-uuid",
  "category": "service_image",
  "content_type": "image/jpeg",
  "file_size": 245760,
  "status": "active",
  "url": "https://example.com/media/file"
}
```

The URL is illustrative. Private files should use an authorized retrieval mechanism rather than an unrestricted public URL.

## 8. File validation

File validation is a critical security boundary.

### 8.1 Allowed file types

Define allowlists for each category.

Example policy:

| Category | Possible allowed formats |
|---|---|
| Profile images | JPEG, PNG, WebP |
| Provider logos | JPEG, PNG, WebP, SVG only if safely sanitized |
| Service images | JPEG, PNG, WebP |
| Documents | PDF, if document uploads are enabled |

These are proposed defaults. Final formats should follow product requirements and security review.

### 8.2 Validation requirements

The backend should validate:

- File extension.
- Declared MIME type.
- Actual file signature or content.
- Maximum file size.
- Image dimensions where relevant.
- File parsing safety.
- Category-specific restrictions.

Do not trust the browser or mobile application to supply accurate MIME information.

### 8.3 Filename handling

- Treat filenames as untrusted input.
- Remove path separators and control characters.
- Do not use the original filename as the storage key.
- Generate unique storage keys.
- Preserve a sanitized original filename only when needed for display.
- Prevent path traversal and filename collisions.

### 8.4 Image processing

For image uploads, consider:

- Resizing oversized images.
- Generating thumbnails.
- Converting images to supported formats.
- Removing EXIF metadata when appropriate.
- Enforcing maximum dimensions.
- Rejecting malformed or unsupported images.

Image processing should happen in a controlled backend process or isolated worker where appropriate.

## 9. Storage key design

Storage keys should be generated by the backend.

Example:

```text
profiles/customers/{customer_id}/{file_uuid}.webp
providers/{provider_id}/branding/{file_uuid}.webp
services/{service_id}/images/{file_uuid}.webp
bookings/{booking_id}/attachments/{file_uuid}.pdf
```

These paths are logical examples. The actual storage key should not expose sensitive personal information unnecessarily.

Recommended rules:

- Use UUIDs or similarly unpredictable identifiers.
- Avoid using user-supplied filenames as object keys.
- Keep keys stable after upload.
- Avoid embedding secrets or personal data.
- Separate environments where practical.
- Prevent users from choosing arbitrary storage keys.

## 10. Public and private file access

Files must be classified according to their intended audience.

### 10.1 Public files

Examples:

- Provider logos.
- Public service images.
- Public business profile photographs.

Public access may use a CDN or public object URLs if the storage configuration supports it.

Public URLs should not reveal internal infrastructure details.

### 10.2 Private files

Examples:

- Booking attachments.
- Internal administrative documents.
- Sensitive supporting documents.

Private files must require backend authorization.

Possible retrieval approaches:

1. Stream the file through an authenticated backend endpoint.
2. Generate a short-lived signed URL after checking access permissions.

Signed URLs must:

- Have limited expiration.
- Be generated only after authorization.
- Avoid unnecessarily broad permissions.
- Be treated as temporary bearer credentials.
- Never be written to application logs.

### 10.3 Access-control checks

Before returning a private file, verify:

- The requesting user is authenticated.
- The user has permission to access the owning resource.
- The file belongs to that resource.
- The file is in an accessible lifecycle state.

A file identifier alone must never grant access.

## 11. File retrieval

The backend should expose controlled file retrieval operations.

Illustrative API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/files/` | Upload a file |
| GET | `/api/v1/files/{id}/` | Retrieve file metadata |
| GET | `/api/v1/files/{id}/download/` | Retrieve an authorized file |
| DELETE | `/api/v1/files/{id}/` | Request file deletion |

These endpoint paths are proposed conventions and must be aligned with the final API design.

### 11.1 Retrieval requirements

- Verify access before returning private content.
- Use correct content types.
- Set safe content-disposition headers.
- Prevent unsafe inline rendering of untrusted documents.
- Avoid exposing storage credentials.
- Apply caching rules based on visibility and sensitivity.
- Use download URLs with limited validity when applicable.

## 12. File replacement and deletion

File lifecycle operations must account for database and storage consistency.

### 12.1 Replacing a file

A safe replacement process should:

1. Validate the replacement file.
2. Store the new file under a new key.
3. Update the database reference.
4. Confirm the new file is active.
5. Schedule deletion of the old file.
6. Record the operation for auditing where appropriate.

Do not delete the existing file before confirming that the replacement has been stored successfully.

### 12.2 Deleting a file

Database transactions cannot generally roll back an operation already performed by an external object storage provider.

Use a lifecycle such as:

```text
active
  |
  v
deletion_pending
  |
  v
deleted
```

Recommended deletion workflow:

1. Verify deletion permission.
2. Mark the file as pending deletion.
3. Execute the storage deletion.
4. Confirm successful deletion.
5. Update the file record or retain a minimal tombstone.
6. Record failures for retry and investigation.

The system should define whether metadata is retained for auditing or removed after a retention period.

### 12.3 Orphaned files

An orphaned file exists in storage without a valid database reference.

A periodic reconciliation process may:

- Identify objects without matching records.
- Identify database records whose objects are missing.
- Report inconsistent states.
- Delete confirmed orphaned objects after a safe review period.

Avoid automatically deleting objects based only on temporary inconsistencies.

## 13. Upload consistency and background processing

For larger uploads or image transformations, background processing may be appropriate.

Possible workflow:

```text
Upload received
      |
      v
Temporary or quarantine storage
      |
      v
Validation and processing
      |
      v
Permanent storage
      |
      v
Metadata activated
```

The implementation should consider:

- Temporary object cleanup.
- Retryable processing.
- Idempotent operations.
- Duplicate upload prevention.
- File status tracking.
- Worker failure handling.

A database transaction and an external storage operation are not a single atomic transaction. The implementation must explicitly handle partial failures.

## 14. Security requirements

File storage must follow the Pellora security architecture.

### 14.1 Access security

- Enforce authentication and authorization on uploads and downloads.
- Use least-privilege storage credentials.
- Keep private storage buckets or containers private.
- Avoid public listing of stored objects.
- Use short-lived signed URLs when applicable.
- Separate development, staging, and production storage.

### 14.2 Content security

- Validate file signatures and actual content.
- Enforce upload size limits.
- Restrict file types by category.
- Scan files for malware where appropriate.
- Sanitize SVG files or disallow them.
- Prevent executable content from being served as trusted application content.
- Use safe response headers.

### 14.3 Credential security

- Store storage credentials in the approved secrets-management system.
- Never include credentials in Angular or Flutter builds.
- Never commit credentials to source control.
- Rotate credentials according to the security policy.
- Restrict credentials to required operations and storage locations.

### 14.4 Abuse prevention

Apply appropriate controls for:

- Upload frequency.
- Maximum file sizes.
- Per-user storage quotas, if required.
- Repeated failed uploads.
- Unauthorized file retrieval attempts.
- Excessive signed URL generation.

## 15. Configuration

Storage configuration must be environment-specific.

Illustrative environment variables:

```env
FILE_STORAGE_BACKEND=
FILE_STORAGE_BUCKET=
FILE_STORAGE_REGION=
FILE_STORAGE_ENDPOINT=
FILE_STORAGE_ACCESS_KEY=
FILE_STORAGE_SECRET_KEY=
FILE_STORAGE_PUBLIC_BASE_URL=

FILE_MAX_UPLOAD_SIZE=
FILE_SIGNED_URL_TTL=
FILE_PRIVATE_STORAGE_ENABLED=
```

These names are examples, not finalized settings.

Requirements:

- Validate required settings during application startup.
- Do not hardcode credentials.
- Use separate storage resources for different environments where practical.
- Keep private and public storage configuration distinct.
- Avoid exposing secret values through diagnostics or logs.
- Document provider-specific settings in the deployment configuration.

## 16. Frontend integration

### 16.1 Angular

Angular should provide:

- File selection.
- Client-side size and format checks for usability.
- Image previews.
- Upload progress.
- Upload cancellation where supported.
- Clear validation and error messages.
- Display of permitted uploaded media.

The Angular application must not upload directly to unrestricted storage locations.

If direct-to-storage uploads are introduced later, the backend must issue narrowly scoped, short-lived upload authorization and verify the resulting object before activating it.

### 16.2 Flutter

Flutter should provide:

- Image and document selection where supported.
- Local preview.
- File size checks.
- Upload progress.
- Retry controls.
- Cancellation where supported.
- Clear error messages.

The application should use the shared backend API and must not contain permanent storage credentials.

### 16.3 Client-side limitations

Client-side checks are usability features only.

The backend remains responsible for all security validation, ownership checks, and access decisions.

## 17. Performance and scalability

File handling should not unnecessarily increase API latency or backend memory usage.

Recommended practices:

- Stream large files instead of loading them entirely into memory.
- Set upload and download limits.
- Use image thumbnails for list views.
- Use a CDN for suitable public assets.
- Cache public files with appropriate cache headers.
- Use private caching policies for sensitive content.
- Process expensive transformations asynchronously.
- Monitor storage capacity and bandwidth.
- Avoid repeatedly downloading the same large file.

Direct-to-storage upload may be considered if application traffic or file sizes justify it, but it requires backend-issued upload authorization and post-upload verification.

## 18. Failure handling

The integration should handle failures explicitly.

| Failure | Expected handling |
|---|---|
| Invalid file type | Reject upload with validation error |
| File too large | Reject upload and explain the limit |
| Storage unavailable | Return a controlled error and record the failure |
| Upload timeout | Check object state before retrying |
| Metadata save failure | Reconcile or delete the uploaded object safely |
| Missing stored object | Report an unavailable file and trigger investigation |
| Unauthorized access | Reject the request without exposing file details |
| Deletion failure | Keep deletion pending and retry safely |
| Processing failure | Mark the file as failed and retain diagnostic information |

### 18.1 Retry strategy

- Retry transient network and provider errors only.
- Use bounded retries with backoff.
- Avoid retrying permanent validation failures.
- Use idempotent operation identifiers where appropriate.
- Verify object state before repeating uploads or deletions.
- Send repeated failures to operational monitoring.

## 19. Monitoring and logging

Monitor:

- Upload request volume.
- Upload success and failure rates.
- Upload duration.
- File size distribution.
- Storage usage.
- Download errors.
- Storage provider availability.
- Image-processing failures.
- Deletion backlog.
- Orphaned object counts.
- Signed URL generation failures.

Logs should include:

- Request or correlation ID.
- File ID.
- Operation type.
- Storage adapter result.
- Error category.
- Processing duration.

Do not log:

- File contents.
- Storage credentials.
- Signed URLs.
- Sensitive personal information.
- Private document contents.

Audit-sensitive operations, such as uploading, replacing, or deleting important documents, should be recorded through the audit logging system where required.

## 20. Testing strategy

### 20.1 Unit tests

Test:

- Storage adapter behavior.
- Storage key generation.
- Filename sanitization.
- File category rules.
- File size validation.
- MIME and content validation.
- Permission checks.
- Lifecycle state transitions.
- Error translation.

### 20.2 Integration tests

Test:

- Upload through the backend API.
- Metadata persistence.
- Storage adapter interaction.
- Authorized file retrieval.
- Unauthorized retrieval.
- File replacement.
- File deletion.
- Provider timeout handling.
- Partial upload failures.
- Reconciliation jobs.

Use a dedicated test storage resource or an isolated local implementation.

### 20.3 Security tests

Test:

- Path traversal attempts.
- Spoofed MIME types.
- Disallowed extensions.
- Oversized uploads.
- Malformed image and document files.
- Unauthorized ownership changes.
- Private file access by unrelated users.
- Signed URL expiration.
- Storage bucket privacy.
- Malicious or malformed SVG content, if SVG is supported.

## 21. Backup and recovery

File storage recovery must be coordinated with PostgreSQL recovery.

The recovery plan should account for:

- File object durability.
- Database metadata backups.
- Storage versioning, if supported.
- Accidental deletion recovery.
- Object lifecycle policies.
- Cross-region recovery, if required.
- Consistency between metadata and stored objects.

A database backup alone does not guarantee that referenced file objects can be recovered.

Regular recovery tests should verify that database records and corresponding files remain consistent.

## 22. Implementation phases

### Phase 1: Initial implementation

- Select a storage provider.
- Implement the storage adapter.
- Add file metadata models.
- Define supported file categories.
- Implement authenticated upload and retrieval.
- Add backend validation.
- Configure public and private access.
- Integrate Angular upload and preview flows.
- Add basic monitoring and tests.

### Phase 2: Extended capabilities

- Add Flutter file upload and retrieval.
- Add image resizing and thumbnails.
- Add background processing.
- Add deletion and reconciliation jobs.
- Improve storage usage monitoring.
- Add more advanced recovery capabilities.

### Phase 3: Scale and optimization

- Evaluate CDN integration.
- Consider direct-to-storage uploads.
- Add storage quotas if needed.
- Improve lifecycle policies.
- Introduce advanced malware scanning where appropriate.
- Review storage cost and performance.

## 23. Implementation checklist

### Architecture

- [ ] Storage provider selected and documented.
- [ ] Provider-independent storage adapter implemented.
- [ ] Backend controls all file access decisions.
- [ ] Public and private storage are separated logically.

### Data model

- [ ] File metadata model implemented.
- [ ] File ownership and relationships defined.
- [ ] File categories and visibility rules documented.
- [ ] File lifecycle states defined.

### Upload and validation

- [ ] Authenticated upload endpoint implemented.
- [ ] File size limits enforced.
- [ ] Allowed formats defined by category.
- [ ] Actual file content validated.
- [ ] Storage keys generated by the backend.
- [ ] Upload failures handled safely.

### Access and security

- [ ] Private file authorization enforced.
- [ ] Storage credentials kept out of clients.
- [ ] Storage resources are not publicly listable.
- [ ] Signed URLs are restricted and short-lived where used.
- [ ] Safe content-disposition and response headers configured.
- [ ] Upload abuse controls implemented.

### Lifecycle and reliability

- [ ] File replacement workflow implemented.
- [ ] File deletion workflow implemented.
- [ ] Partial failures handled.
- [ ] Orphan reconciliation planned or implemented.
- [ ] Backup and recovery procedures documented.

### Integration and operations

- [ ] Angular upload and preview flow implemented.
- [ ] Flutter integration planned or implemented.
- [ ] Storage monitoring configured.
- [ ] Sensitive data excluded from logs.
- [ ] Unit and integration tests added.
- [ ] Security tests completed.

## 24. Related documentation

- `technical/integrations/README.md`
- `technical/integrations/integration-architecture.md`
- `technical/integrations/integration-standards.md`
- `technical/integrations/external-api-security.md`
- `technical/integrations/retry-and-failure-handling.md`
- `technical/backend/file-storage-and-media.md`
- `technical/backend/security.md`
- `technical/backend/backup-and-recovery.md`
- `technical/security/file-upload-security.md`
- `technical/monitoring/integration-monitoring.md`
- `technical/devops/backup-and-recovery.md`

## 25. Future considerations

The following decisions remain open until implementation requirements and the deployment environment are finalized:

- Storage provider and hosting region.
- Public and private storage topology.
- Maximum upload sizes by category.
- Supported image and document formats.
- Image transformation technology.
- Malware scanning approach.
- Storage retention and deletion policies.
- CDN requirements.
- Direct-to-storage upload requirements.
- Storage quotas and cost controls.

These decisions should be documented before production rollout.