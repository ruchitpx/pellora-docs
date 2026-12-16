# Media Endpoints

## 1. Purpose

This document describes the REST API endpoints responsible for managing media and file uploads in Pellora.

Media files may include:

- Provider profile photographs.
- Provider business logos.
- Staff profile photographs.
- Service images.
- Customer profile photographs.
- Booking-related attachments, where supported.
- Other approved application documents.

The media API provides a centralized mechanism for uploading, retrieving, updating, and deleting files.

The Django backend is responsible for validating uploads, managing file metadata, enforcing permissions, and coordinating storage operations.

Angular and Flutter applications must use the same media API.

## 2. Media architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Media API"]
    B --> C["Authentication"]
    C --> D["Permission Validation"]
    D --> E["File Validation"]
    E --> F["Media Service"]
    F --> G["Storage Adapter"]
    G --> H["File Storage"]
    F --> I["PostgreSQL Metadata"]
    B --> J["API Response"]
```

The database stores file metadata and references rather than assuming that the uploaded binary content should be stored directly in ordinary relational columns.

The storage implementation should be abstracted so that the underlying storage provider can be changed without rewriting application business logic.

## 3. Media storage approach

The storage provider has not yet been finalized.

The architecture should support:

- Local storage for development.
- Private object storage for restricted files.
- Public or CDN-backed delivery for approved public assets.
- Temporary signed URLs where supported.
- Separate storage configuration for development, staging, and production.

Production storage should not depend on a developer's local filesystem.

## 4. Media resource model

A media record may contain the following fields:

| Field | Description |
|---|---|
| ID | Unique media identifier |
| Owner | User who uploaded the file |
| File name | Original or normalized filename |
| Storage key | Internal storage reference |
| File URL | Accessible URL, if applicable |
| MIME type | Validated content type |
| File size | File size in bytes |
| File category | Profile image, service image, document, etc. |
| Visibility | Public or private |
| Related object | Associated provider, service, staff member, or other resource |
| Upload status | Current processing status |
| Created at | Upload timestamp |
| Updated at | Last modification timestamp |

The actual database schema may contain additional fields.

Internal storage keys should not be exposed unnecessarily.

## 5. Supported media categories

Possible media categories include:

| Category | Purpose | Visibility |
|---|---|---|
| `profile_image` | Customer or provider profile image | Public or restricted according to profile settings |
| `business_logo` | Provider business logo | Public |
| `service_image` | Service gallery image | Public |
| `staff_image` | Staff profile image | Public or restricted |
| `booking_attachment` | Booking-related file | Private |
| `document` | Approved account or verification document | Private |

The backend must validate that each category is supported and that the authenticated user is authorized to upload it.

The exact categories should follow Pellora's implemented data model.

## 6. Base URL

Local development:

```text
http://localhost:8000/api/v1/
```

Illustrative production structure:

```text
https://api.example.com/api/v1/
```

## 7. Endpoint overview

The following endpoint paths are proposed API contracts.

| Method | Endpoint | Purpose | Authorization |
|---|---|---|---|
| POST | `/media/upload/` | Upload a file | Authenticated |
| GET | `/media/` | List accessible media records | Authenticated |
| GET | `/media/{id}/` | Retrieve media metadata | Authorized user |
| PATCH | `/media/{id}/` | Update permitted metadata | Owner or authorized user |
| DELETE | `/media/{id}/` | Delete or deactivate media | Owner or authorized user |
| POST | `/media/{id}/replace/` | Replace an existing file | Owner or authorized user |
| GET | `/media/{id}/download/` | Retrieve private file access | Authorized user |

Public media may also be served through a storage URL or CDN rather than through an authenticated API download endpoint.

## 8. Upload media

### Endpoint

```http
POST /api/v1/media/upload/
```

### Purpose

Uploads a file and creates its associated media metadata record.

### Content type

```http
Content-Type: multipart/form-data
```

### Example form fields

```text
file: profile-image.jpg
category: profile_image
visibility: public
```

### Example response

```json
{
  "success": true,
  "message": "File uploaded successfully.",
  "data": {
    "id": 7001,
    "file_name": "profile-image.jpg",
    "category": "profile_image",
    "mime_type": "image/jpeg",
    "file_size": 245760,
    "visibility": "public",
    "file_url": "https://media.example.com/profiles/7001.jpg",
    "created_at": "2026-12-17T03:30:00Z"
  }
}
```

The returned URL is illustrative. Actual file delivery may use a CDN, storage URL, or temporary signed URL.

### Backend validation

The backend must:

1. Authenticate the user.
2. Validate the requested media category.
3. Validate file presence.
4. Enforce file size limits.
5. Validate the actual file content.
6. Check the MIME type against the allowed category.
7. Generate a safe storage filename.
8. Prevent path traversal and unsafe file paths.
9. Apply malware scanning where appropriate.
10. Apply image processing where required.
11. Store the file using the configured storage adapter.
12. Persist media metadata.
13. Associate the media with the permitted application resource.

The backend must not trust the filename extension or client-provided MIME type alone.

## 9. Supported file types

Allowed formats should be defined by media category.

Example policy:

| Category | Possible formats |
|---|---|
| Profile image | JPEG, PNG, WebP |
| Business logo | JPEG, PNG, WebP, SVG only with safe sanitization |
| Service image | JPEG, PNG, WebP |
| Booking attachment | Explicitly approved document formats |
| Verification document | Explicitly approved document formats |

SVG files require special care because they may contain active content.

If SVG support is unnecessary, it is safer to reject SVG uploads.

The final allowlist should be configured centrally in the backend.

## 10. File size limits

File size limits should be configurable by category.

Illustrative starting limits:

| Category | Example maximum |
|---|---:|
| Profile image | 5 MB |
| Business logo | 5 MB |
| Service image | 10 MB |
| Booking attachment | 10 MB |
| Verification document | 15 MB |

These are example values, not finalized product requirements.

Limits should also be enforced at the reverse proxy and application server layers to prevent oversized uploads from consuming unnecessary resources.

## 11. List media records

### Endpoint

```http
GET /api/v1/media/
```

### Purpose

Returns media records accessible to the authenticated user.

### Example request

```http
GET /api/v1/media/?category=service_image&page=1&page_size=20
```

### Example response

```json
{
  "success": true,
  "data": [
    {
      "id": 7001,
      "file_name": "service-image.webp",
      "category": "service_image",
      "mime_type": "image/webp",
      "file_size": 180240,
      "visibility": "public",
      "file_url": "https://media.example.com/services/7001.webp",
      "created_at": "2026-12-17T03:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

### Possible filters

| Parameter | Purpose |
|---|---|
| `category` | Filter by media category |
| `visibility` | Filter public or private media |
| `owner` | Filter by owner where permitted |
| `date_from` | Starting upload date |
| `date_to` | Ending upload date |
| `page` | Page number |
| `page_size` | Results per page |

### Requirements

- Return only accessible media records.
- Enforce ownership and role-based permissions.
- Apply pagination.
- Validate filters.
- Avoid exposing internal storage credentials or keys.
- Do not return private file URLs to unauthorized users.

## 12. Retrieve media details

### Endpoint

```http
GET /api/v1/media/{id}/
```

### Purpose

Returns metadata for a media record.

### Example response

```json
{
  "success": true,
  "data": {
    "id": 7001,
    "file_name": "service-image.webp",
    "category": "service_image",
    "mime_type": "image/webp",
    "file_size": 180240,
    "visibility": "public",
    "file_url": "https://media.example.com/services/7001.webp",
    "created_at": "2026-12-17T03:30:00Z"
  }
}
```

### Requirements

- Verify access permissions.
- Return only permitted metadata.
- Avoid exposing storage credentials.
- Ensure private media remains protected.
- Handle missing or deleted records consistently.

## 13. Update media metadata

### Endpoint

```http
PATCH /api/v1/media/{id}/
```

### Purpose

Updates permitted metadata associated with a media record.

### Example request

```json
{
  "visibility": "private"
}
```

### Example response

```json
{
  "success": true,
  "message": "Media metadata updated successfully.",
  "data": {
    "id": 7001,
    "visibility": "private"
  }
}
```

### Requirements

- Verify ownership or administrative permission.
- Allow only explicitly editable fields.
- Validate visibility changes.
- Prevent users from changing ownership.
- Prevent users from modifying internal storage references.
- Apply authorization rules to the associated resource.

Changing visibility must also update the actual delivery permissions. Changing a database field alone does not make a publicly accessible object private.

## 14. Replace media file

### Endpoint

```http
POST /api/v1/media/{id}/replace/
```

### Purpose

Replaces an existing media file while preserving the relevant resource association.

### Example request

```http
Content-Type: multipart/form-data
```

```text
file: updated-profile-image.jpg
```

### Example response

```json
{
  "success": true,
  "message": "Media file replaced successfully.",
  "data": {
    "id": 7001,
    "file_name": "updated-profile-image.jpg",
    "mime_type": "image/jpeg",
    "file_size": 280000,
    "updated_at": "2026-12-17T04:00:00Z"
  }
}
```

### Requirements

- Verify ownership.
- Validate the replacement file.
- Upload the replacement safely.
- Update metadata only after successful storage.
- Preserve the association with the related resource.
- Avoid leaving inconsistent references.
- Clean up the previous file after successful replacement.
- Record the replacement operation where required.

The replacement workflow should account for storage failures and database transaction boundaries.

## 15. Delete media

### Endpoint

```http
DELETE /api/v1/media/{id}/
```

### Purpose

Deletes or deactivates a media record and removes its associated file when appropriate.

### Example response

```json
{
  "success": true,
  "message": "Media deleted successfully."
}
```

### Requirements

- Verify ownership or administrative permission.
- Check whether the file is referenced by other records.
- Prevent accidental deletion of shared media.
- Apply soft deletion where history or audit requirements demand it.
- Delete the storage object safely.
- Record deletion metadata where appropriate.
- Handle storage deletion failures.
- Make repeated deletion requests safe.

A media deletion must not accidentally delete its associated provider, service, customer, or booking.

## 16. Download private media

### Endpoint

```http
GET /api/v1/media/{id}/download/
```

### Purpose

Provides authorized access to a private file.

### Possible response

```json
{
  "success": true,
  "data": {
    "download_url": "https://storage.example.com/signed-resource",
    "expires_at": "2026-12-17T04:30:00Z"
  }
}
```

The example represents a signed URL approach. The backend may instead stream the file directly.

### Requirements

- Authenticate the requester.
- Validate resource ownership or permissions.
- Generate short-lived access where signed URLs are supported.
- Avoid exposing permanent private storage URLs.
- Avoid logging signed URL query parameters.
- Ensure expired links cannot be reused.
- Prevent unauthorized access through predictable file identifiers.

## 17. Image processing

Image processing may be performed after upload.

Possible operations include:

- Resizing.
- Thumbnail generation.
- Format conversion.
- Compression.
- Orientation correction.
- Metadata removal.
- Image dimension validation.

For example, one uploaded profile image may produce:

```text
original/
    profile.jpg

processed/
    profile-thumbnail.webp
    profile-medium.webp
    profile-large.webp
```

The exact variants should be selected based on frontend and mobile display requirements.

Processing may run asynchronously when it is computationally expensive.

The original file should be retained only when required by product functionality or operational policy.

## 18. Media association

Uploaded media may be associated with application resources.

Examples:

| Resource | Media association |
|---|---|
| Customer | Profile image |
| Provider | Business logo and gallery |
| Staff | Profile image |
| Service | Service gallery |
| Booking | Approved attachments |

The backend must verify association permissions.

For example:

- A provider may upload images for their own business.
- A provider may upload images for services they manage.
- Authorized staff may manage permitted provider media.
- A customer may manage their own profile image.
- A customer must not attach arbitrary private files to another customer's booking.

A successful upload does not automatically imply that the media has been attached to a resource.

The association operation should be validated separately or explicitly included in the upload workflow.

## 19. Public and private media

Media visibility should be treated as an access-control decision.

### Public media

Examples:

- Public provider logos.
- Public service images.
- Public gallery images.

Public media may be served through a CDN or public object storage.

### Private media

Examples:

- Verification documents.
- Booking attachments.
- Sensitive account documents.

Private media should require authorization.

Requirements:

- Keep private storage objects inaccessible anonymously.
- Use short-lived signed URLs or authorized backend downloads.
- Validate access on every request.
- Avoid predictable permanent download links.
- Apply appropriate retention and deletion policies.

## 20. Storage failure handling

Storage operations may fail independently of database operations.

Possible failures include:

- Upload timeout.
- Storage provider unavailable.
- Insufficient storage quota.
- Network interruption.
- File processing failure.
- Database persistence failure.
- File deletion failure.

The media service should handle these cases safely.

Recommended practices:

- Use bounded retries for transient failures.
- Avoid retrying permanent validation failures.
- Track incomplete uploads.
- Clean up orphaned objects.
- Reconcile metadata and storage periodically.
- Log failures without exposing file contents or credentials.
- Make retryable operations idempotent where possible.

Database transactions do not automatically roll back external object storage operations.

The implementation must explicitly handle partial failures.

## 21. Security requirements

All media endpoints must enforce:

- JWT authentication where required.
- Object-level authorization.
- File extension allowlists.
- MIME type validation.
- Actual content validation.
- File size limits.
- Safe generated filenames.
- Path traversal protection.
- Malware scanning where appropriate.
- Secure private storage.
- Restricted file downloads.
- Rate limiting.
- HTTPS outside local development.
- Secure deletion and retention procedures.

Additional precautions:

- Do not trust client-provided file metadata.
- Do not execute uploaded files.
- Do not serve uploaded HTML or scripts from the application's trusted origin.
- Avoid inline rendering of untrusted documents.
- Strip sensitive image metadata where appropriate.
- Prevent public access to private documents.
- Avoid storing sensitive file content in application logs.

## 22. Error handling

Example error response:

```json
{
  "success": false,
  "error": {
    "code": "file_type_not_allowed",
    "message": "The uploaded file type is not supported."
  }
}
```

Possible error codes:

| Error code | Meaning |
|---|---|
| `media_not_found` | Media record does not exist or is inaccessible |
| `media_access_denied` | User is not authorized |
| `file_required` | No file was submitted |
| `file_type_not_allowed` | Unsupported file type |
| `file_too_large` | File exceeds configured size limit |
| `invalid_file_content` | File content is invalid |
| `unsafe_file` | File failed security validation |
| `storage_unavailable` | Storage operation failed |
| `media_in_use` | Media is still referenced by another resource |
| `invalid_media_category` | Unsupported media category |
| `validation_error` | Submitted data is invalid |

Error responses should not reveal internal storage paths, provider credentials, or sensitive file metadata.

## 23. Testing checklist

### Upload

- [ ] Authenticated users can upload supported files.
- [ ] Unsupported formats are rejected.
- [ ] Oversized files are rejected.
- [ ] MIME type and actual content are validated.
- [ ] Unsafe filenames are handled safely.
- [ ] File size and metadata are persisted correctly.
- [ ] Storage failures are handled safely.

### Retrieval

- [ ] Users can retrieve authorized media.
- [ ] Unauthorized private media access is rejected.
- [ ] Public media is accessible according to visibility policy.
- [ ] Private downloads require authorization.
- [ ] Signed URLs expire where applicable.

### Update and deletion

- [ ] Only authorized users can update metadata.
- [ ] Visibility changes affect actual file access.
- [ ] File replacement preserves resource associations.
- [ ] Referenced media cannot be accidentally deleted.
- [ ] Deletion handles storage failures.
- [ ] Repeated deletion requests are safe.

### Security and reliability

- [ ] Path traversal attempts are rejected.
- [ ] Malware scanning integration is tested where enabled.
- [ ] Uploaded files cannot execute as application code.
- [ ] Private storage is not publicly exposed.
- [ ] Storage credentials are protected.
- [ ] Orphaned files can be identified.
- [ ] Media processing failures can be recovered.

## 24. Related documentation

- [API Documentation Overview](README.md)
- [API Architecture](api-architecture.md)
- [API Security](api-security.md)
- [Request and Response Format](request-and-response-format.md)
- [Error Response Format](error-response-format.md)
- [Backend File Storage and Media](../backend/file-storage-and-media.md)
- [File Storage Integration](../integrations/file-storage-integration.md)
- [File Upload Security](../security/file-upload-security.md)
- [Database Schema](../database/database-schema.md)
- [Mobile API Integration](../mobile/api-integration.md)
- [Frontend API Integration](../frontend/api-integration.md)

---

**Document status:** Media API specification.

**Important:** Endpoint paths, file categories, file size limits, supported formats, storage provider, image variants, and retention policies are proposed contracts. Finalize them against the selected storage architecture and implemented application requirements.