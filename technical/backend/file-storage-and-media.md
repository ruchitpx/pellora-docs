# Backend File Storage and Media Management

## 1. Overview

This document defines the file storage and media management strategy for the Pellora backend (`pellora-back`).

Pellora may handle different types of uploaded files, including:

- Business logos.
- Business cover images.
- Service images.
- Staff profile photos.
- Customer profile photos.
- Review images.
- Supporting documents, if introduced later.

The backend is responsible for validating uploads, managing file metadata, controlling access, and providing secure media URLs.

---

## 2. Technology Stack

| Area | Technology |
|---|---|
| Backend | Django |
| API Framework | Django REST Framework |
| Local Storage | Django File Storage |
| Production Storage | Amazon S3 or compatible object storage |
| Image Processing | Pillow |
| Database | PostgreSQL |
| CDN | CloudFront or compatible CDN |
| Background Processing | Celery (when required) |

Use local storage during development and object storage for production.

---

## 3. Storage Architecture

```mermaid
flowchart TD
    A["Angular / Flutter Client"] --> B["Django REST API"]
    B --> C["Authentication and Validation"]
    C --> D["File Storage Service"]
    D --> E["Object Storage"]
    E --> F["CDN"]
    F --> A
    D --> G["PostgreSQL File Metadata"]
```

### Upload Flow

1. Client selects a file.
2. Client sends the file to the backend.
3. Backend authenticates the request.
4. Backend validates file type and size.
5. Backend checks upload permissions.
6. Backend stores the file.
7. Backend saves file metadata.
8. Backend returns the file URL or identifier.

### Retrieval Flow

1. Client requests an authorized resource.
2. Backend verifies access.
3. Backend returns an appropriate media URL.
4. Client loads the file from storage or CDN.

---

## 4. Storage Types

### 4.1 Local Storage

Used for development.

Example:

```text
media/
├── businesses/
├── services/
├── staff/
├── users/
└── reviews/
```

Do not rely on local container storage for production uploads unless persistent storage and backup are explicitly configured.

### 4.2 Object Storage

Recommended for production.

Suitable options include:

- Amazon S3.
- Cloudflare R2.
- Google Cloud Storage.
- Other S3-compatible storage providers.

Object storage provides durable file storage independently of application servers.

### 4.3 CDN

A CDN can distribute public images closer to users.

Potential benefits:

- Faster image delivery.
- Reduced backend traffic.
- Lower application server load.
- Better performance for image-heavy pages.

Private files should not be made publicly accessible through a CDN without appropriate authorization.

---

## 5. File Categories

| Category | Visibility | Example |
|---|---|---|
| Business logo | Public | Business branding |
| Business cover | Public | Business profile |
| Service image | Public | Service catalog |
| Staff photo | Public, if enabled | Staff profile |
| Customer photo | Restricted | Customer profile |
| Review image | Controlled public visibility | Review attachment |
| Supporting document | Private | Future verification documents |

Define access rules for each category before implementation.

---

## 6. File Naming Convention

Use unique, non-guessable file names.

Recommended format:

```text
<category>/<resource-id>/<uuid>.<extension>
```

Example:

```text
businesses/123/550e8400-e29b-41d4-a716-446655440000.webp

services/456/550e8400-e29b-41d4-a716-446655440001.jpg

staff/789/550e8400-e29b-41d4-a716-446655440002.webp
```

Guidelines:

- Avoid original filenames when they contain personal information.
- Generate unique identifiers.
- Normalize extensions.
- Prevent path traversal.
- Avoid exposing internal storage paths.

---

## 7. File Upload Validation

Validate every uploaded file.

### Required Checks

- File size.
- Allowed extension.
- Actual file content.
- MIME type.
- Image dimensions.
- Image integrity.
- Upload permissions.
- Filename safety.

Do not trust the MIME type supplied by the client.

Use content inspection and image decoding where appropriate.

### Suggested Initial Image Limits

| Image Type | Maximum Size |
|---|---:|
| Profile photo | 5 MB |
| Business logo | 5 MB |
| Business cover | 10 MB |
| Service image | 10 MB |
| Review image | 10 MB |

These values can be adjusted based on product requirements.

Recommended formats:

- JPEG.
- PNG.
- WebP.

Avoid accepting SVG uploads from untrusted users unless sanitization and a safe serving strategy are implemented.

---

## 8. Django Media Configuration

Development configuration:

```python
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

Development URL configuration:

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # Application URLs
]

if settings.DEBUG:
    urlpatterns += static(
        settings.MEDIA_URL,
        document_root=settings.MEDIA_ROOT,
    )
```

Do not use Django's development media serving configuration in production.

---

## 9. Image Processing

Use Pillow for image validation and processing.

Possible operations:

- Resize large images.
- Generate thumbnails.
- Convert supported formats to WebP.
- Remove unnecessary metadata.
- Normalize image orientation.
- Validate image dimensions.

Suggested image variants:

| Variant | Purpose |
|---|---|
| Thumbnail | Small cards |
| Medium | Search results |
| Large | Business or service details |
| Original | Retained source, if required |

Generate image variants through a dedicated service.

For expensive image processing, use background tasks.

---

## 10. File Metadata Model

Recommended model:

```python
import uuid

from django.conf import settings
from django.db import models


class MediaFile(models.Model):

    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )

    uploaded_by = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
    )

    file = models.FileField(
        upload_to="uploads/",
    )

    original_name = models.CharField(
        max_length=255,
        blank=True,
    )

    content_type = models.CharField(
        max_length=100,
    )

    file_size = models.PositiveBigIntegerField()

    is_public = models.BooleanField(default=False)

    created_at = models.DateTimeField(
        auto_now_add=True,
    )
```

The final model should also support resource ownership and business-level authorization where required.

Avoid storing unnecessary sensitive metadata.

---

## 11. API Endpoints

Recommended upload endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/media/upload/` | Upload a file |
| GET | `/api/v1/media/{id}/` | Retrieve media metadata |
| DELETE | `/api/v1/media/{id}/` | Delete an authorized file |
| POST | `/api/v1/businesses/{id}/logo/` | Upload business logo |
| POST | `/api/v1/services/{id}/images/` | Upload service images |
| POST | `/api/v1/users/me/photo/` | Update profile photo |

These are proposed endpoints. Implement only those needed by the product.

---

## 12. Upload Request Example

Use multipart form data.

Example:

```http
POST /api/v1/media/upload/
Content-Type: multipart/form-data
Authorization: Bearer <access_token>
```

Example fields:

```text
file: selected-image.webp
category: business_logo
```

Example response:

```json
{
  "success": true,
  "message": "File uploaded successfully.",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "url": "https://cdn.example.com/businesses/logo.webp",
    "content_type": "image/webp",
    "file_size": 245760
  }
}
```

The URL is illustrative. Production URLs must come from the configured storage provider.

---

## 13. Access Control

Apply access rules according to file ownership and business permissions.

Examples:

- Customers can update their own profile photos.
- Providers can update media for authorized businesses.
- Business managers can manage permitted service images.
- Staff can access only files permitted by their assigned role.
- Private documents must not be publicly accessible.
- Administrators can access files according to administrative permissions.

Never assume that possession of a file identifier grants permission to retrieve or delete the file.

---

## 14. Public and Private Files

### Public Files

Examples:

- Business logos.
- Public business images.
- Public service images.

These can use public object storage or CDN delivery.

### Private Files

Examples:

- Verification documents.
- Private customer attachments.
- Sensitive business documents.

Use private buckets and short-lived signed URLs.

Signed URLs should:

- Have short expiration periods.
- Be generated only after authorization.
- Avoid unnecessary exposure in logs.
- Be restricted to the intended object and operation.

---

## 15. File Deletion

Deleting a database record does not automatically guarantee that its stored file is deleted.

Implement an explicit deletion workflow.

Recommended process:

1. Verify deletion permission.
2. Mark the media record for deletion or remove its reference.
3. Delete the stored object.
4. Record the result.
5. Retry failed storage deletion when appropriate.

Avoid deleting files that are still referenced by other resources.

For important files, consider soft deletion and delayed cleanup.

---

## 16. Security Requirements

Implement the following protections:

- Validate actual file content.
- Restrict allowed formats.
- Enforce upload size limits.
- Generate unique filenames.
- Prevent path traversal.
- Require authentication for private uploads.
- Enforce resource ownership.
- Use private storage for sensitive documents.
- Avoid executing uploaded files.
- Restrict upload request rates.
- Use HTTPS.
- Scan higher-risk document uploads where appropriate.
- Keep storage credentials outside source control.

Never serve untrusted uploads as executable application content.

---

## 17. Storage Configuration

Example environment variables:

```env
MEDIA_STORAGE_BACKEND=local

AWS_STORAGE_BUCKET_NAME=
AWS_S3_REGION_NAME=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=

MEDIA_CDN_DOMAIN=
MEDIA_MAX_UPLOAD_SIZE=10485760
```

Use provider-specific credentials and settings according to the selected storage backend.

Do not commit real credentials.

---

## 18. Backup and Recovery

Define backup policies for:

- PostgreSQL media metadata.
- Object storage files.
- Storage configuration.
- File ownership relationships.

Database backups and object storage backups must be coordinated.

A database backup without the associated files may result in broken media references.

A storage backup without the corresponding database records may leave orphaned objects.

Test restoration procedures periodically.

---

## 19. Testing Strategy

Test:

- Successful upload.
- Unsupported file formats.
- Oversized files.
- Invalid image content.
- Unauthorized upload.
- Cross-business access attempts.
- Private file access.
- File deletion.
- Failed storage operations.
- Image processing.
- Missing media files.
- Storage cleanup.

Use temporary storage or mocked storage providers in automated tests.

Do not use production storage buckets for normal test execution.

---

## 20. Implementation Roadmap

### Phase 1: Initial Development

- Configure Django local media storage.
- Implement upload validation.
- Add business logo uploads.
- Add service image uploads.
- Add profile photo uploads.
- Implement access control.

### Phase 2: Production Storage

- Select object storage provider.
- Configure private and public storage.
- Implement CDN delivery.
- Add image processing.
- Configure backups.

### Phase 3: Advanced Features

- Add private document uploads if required.
- Add malware scanning where appropriate.
- Add image optimization tasks.
- Add storage usage monitoring.
- Implement automated orphan-file cleanup.

---

## 21. File Storage Checklist

- [ ] Local media storage configured.
- [ ] Production object storage selected.
- [ ] Upload validation implemented.
- [ ] File size limits enforced.
- [ ] Unique filenames generated.
- [ ] Public and private storage separated.
- [ ] Business-level permissions enforced.
- [ ] Image processing configured.
- [ ] File deletion workflow implemented.
- [ ] Storage credentials secured.
- [ ] Backup and recovery tested.
- [ ] Upload tests implemented.

---

## 22. Final Guidelines

- Use local storage for development.
- Use object storage for production.
- Store file metadata in PostgreSQL.
- Validate every upload.
- Generate unique file names.
- Separate public and private files.
- Enforce business-level access control.
- Use a CDN for public media where beneficial.
- Keep storage credentials secure.
- Coordinate database and file backups.