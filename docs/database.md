# Database Schema

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10  
> **ORM:** Prisma  
> **Database:** PostgreSQL 16

---

## Entity Relationship Overview

```
User ──────────┬──── GoogleAccount ──── YoutubeChannel
               │
               ├──── Video ────┬──── VideoTag
               │               ├──── Thumbnail
               │               ├──── VideoPlaylist ──── Playlist
               │               └──── PublishJob
               │
               ├──── Research
               │
               └──── AuditLog
```

---

## Tables

### users

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK, default gen_random_uuid() | |
| email | VARCHAR(255) | UNIQUE, NOT NULL | |
| password_hash | VARCHAR(255) | NULLABLE | Null for Google-only users |
| name | VARCHAR(255) | NOT NULL | |
| avatar_url | TEXT | NULLABLE | |
| google_id | VARCHAR(255) | UNIQUE, NULLABLE | Google OIDC subject |
| email_verified | BOOLEAN | DEFAULT false | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |
| updated_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `email`, `google_id`

---

### google_accounts

Stores YouTube OAuth credentials (separate from app login).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → users.id, NOT NULL | |
| google_email | VARCHAR(255) | NOT NULL | |
| access_token | TEXT | ENCRYPTED | Short-lived |
| refresh_token | TEXT | ENCRYPTED, NOT NULL | Encrypted at rest |
| token_expires_at | TIMESTAMPTZ | NOT NULL | |
| scopes | TEXT[] | NOT NULL | Granted OAuth scopes |
| is_active | BOOLEAN | DEFAULT true | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |
| updated_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `user_id`, `(user_id, google_email)` UNIQUE

---

### youtube_channels

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| google_account_id | UUID | FK → google_accounts.id, NOT NULL | |
| youtube_channel_id | VARCHAR(255) | NOT NULL | YouTube's channel ID |
| title | VARCHAR(255) | NOT NULL | |
| description | TEXT | NULLABLE | |
| thumbnail_url | TEXT | NULLABLE | |
| subscriber_count | INTEGER | NULLABLE | Cached |
| is_default | BOOLEAN | DEFAULT false | User's default channel |
| created_at | TIMESTAMPTZ | DEFAULT now() | |
| updated_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `google_account_id`, `youtube_channel_id`, `(google_account_id, youtube_channel_id)` UNIQUE

---

### videos

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → users.id, NOT NULL | |
| youtube_channel_id | UUID | FK → youtube_channels.id, NULLABLE | |
| status | VARCHAR(50) | NOT NULL, DEFAULT 'DRAFT' | State machine enum |
| title | VARCHAR(500) | NULLABLE | |
| description | TEXT | NULLABLE | |
| rough_topic | TEXT | NULLABLE | User's initial input |
| rough_title | VARCHAR(500) | NULLABLE | |
| rough_description | TEXT | NULLABLE | |
| keywords | TEXT | NULLABLE | Comma-separated rough keywords |
| additional_context | TEXT | NULLABLE | |
| visibility | VARCHAR(20) | DEFAULT 'PRIVATE' | PUBLIC, PRIVATE, UNLISTED |
| storage_key | TEXT | NULLABLE | S3 object key |
| storage_url | TEXT | NULLABLE | |
| file_name | VARCHAR(500) | NULLABLE | Original filename |
| file_size | BIGINT | NULLABLE | Bytes |
| mime_type | VARCHAR(100) | NULLABLE | |
| duration_seconds | INTEGER | NULLABLE | |
| selected_thumbnail_id | UUID | FK → thumbnails.id, NULLABLE | |
| youtube_video_id | VARCHAR(255) | NULLABLE | After publish |
| youtube_url | TEXT | NULLABLE | |
| scheduled_at | TIMESTAMPTZ | NULLABLE | |
| scheduled_timezone | VARCHAR(100) | NULLABLE | IANA timezone |
| published_at | TIMESTAMPTZ | NULLABLE | |
| error_message | TEXT | NULLABLE | Last failure reason |
| research_id | UUID | FK → researches.id, NULLABLE | If created from research |
| created_at | TIMESTAMPTZ | DEFAULT now() | |
| updated_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `user_id`, `status`, `youtube_channel_id`, `scheduled_at`, `created_at DESC`

**Status enum:** `DRAFT`, `UPLOADING`, `PROCESSING`, `AI_GENERATING`, `READY`, `PUBLISHING`, `PUBLISHED`, `SCHEDULED`, `FAILED`

---

### video_tags

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| video_id | UUID | FK → videos.id, ON DELETE CASCADE | |
| tag | VARCHAR(500) | NOT NULL | Individual tag |
| is_ai_generated | BOOLEAN | DEFAULT false | |
| sort_order | INTEGER | DEFAULT 0 | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `video_id`, `(video_id, tag)` UNIQUE

---

### thumbnails

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| video_id | UUID | FK → videos.id, ON DELETE CASCADE | |
| storage_key | TEXT | NOT NULL | S3 object key |
| storage_url | TEXT | NOT NULL | |
| source_type | VARCHAR(20) | NOT NULL | UPLOAD, AI_GENERATED |
| style | VARCHAR(50) | NULLABLE | AI style preset |
| custom_text | VARCHAR(255) | NULLABLE | Overlay text |
| is_selected | BOOLEAN | DEFAULT false | |
| width | INTEGER | NULLABLE | |
| height | INTEGER | NULLABLE | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `video_id`

---

### playlists

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| youtube_channel_id | UUID | FK → youtube_channels.id, NOT NULL | |
| youtube_playlist_id | VARCHAR(255) | NULLABLE | Null until synced/created |
| title | VARCHAR(255) | NOT NULL | |
| description | TEXT | NULLABLE | |
| visibility | VARCHAR(20) | DEFAULT 'PUBLIC' | |
| is_synced | BOOLEAN | DEFAULT false | Synced from YouTube |
| created_at | TIMESTAMPTZ | DEFAULT now() | |
| updated_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `youtube_channel_id`, `youtube_playlist_id`

---

### video_playlists

Junction table for video ↔ playlist assignment.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| video_id | UUID | FK → videos.id, ON DELETE CASCADE | |
| playlist_id | UUID | FK → playlists.id, ON DELETE CASCADE | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `(video_id, playlist_id)` UNIQUE

---

### researches

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → users.id, NOT NULL | |
| topic | TEXT | NOT NULL | User's research query |
| status | VARCHAR(20) | DEFAULT 'PENDING' | PENDING, PROCESSING, COMPLETED, FAILED |
| results | JSONB | NULLABLE | Full research output |
| related_topics | JSONB | NULLABLE | |
| content_ideas | JSONB | NULLABLE | |
| keywords | JSONB | NULLABLE | |
| search_intent | TEXT | NULLABLE | |
| questions | JSONB | NULLABLE | |
| content_gaps | JSONB | NULLABLE | |
| suggested_titles | JSONB | NULLABLE | |
| suggested_descriptions | JSONB | NULLABLE | |
| suggested_tags | JSONB | NULLABLE | |
| suggested_angles | JSONB | NULLABLE | |
| error_message | TEXT | NULLABLE | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |
| updated_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `user_id`, `status`, `created_at DESC`

---

### publish_jobs

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| video_id | UUID | FK → videos.id, NOT NULL | |
| status | VARCHAR(20) | DEFAULT 'PENDING' | PENDING, PROCESSING, COMPLETED, FAILED |
| job_type | VARCHAR(20) | NOT NULL | IMMEDIATE, SCHEDULED |
| scheduled_at | TIMESTAMPTZ | NULLABLE | |
| started_at | TIMESTAMPTZ | NULLABLE | |
| completed_at | TIMESTAMPTZ | NULLABLE | |
| attempts | INTEGER | DEFAULT 0 | |
| max_attempts | INTEGER | DEFAULT 5 | |
| error_message | TEXT | NULLABLE | |
| idempotency_key | VARCHAR(255) | UNIQUE, NOT NULL | Prevent duplicate publishes |
| bull_job_id | VARCHAR(255) | NULLABLE | BullMQ job reference |
| created_at | TIMESTAMPTZ | DEFAULT now() | |
| updated_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `video_id`, `status`, `scheduled_at`, `idempotency_key`

---

### audit_logs

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → users.id, NULLABLE | |
| action | VARCHAR(100) | NOT NULL | e.g. video.publish, auth.login |
| entity_type | VARCHAR(50) | NULLABLE | video, user, playlist, etc. |
| entity_id | UUID | NULLABLE | |
| metadata | JSONB | NULLABLE | Additional context |
| ip_address | INET | NULLABLE | |
| user_agent | TEXT | NULLABLE | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `user_id`, `action`, `entity_type`, `created_at DESC`

---

### sessions

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | VARCHAR(255) | PK | Session ID |
| user_id | UUID | FK → users.id, NOT NULL | |
| data | JSONB | NOT NULL | Session payload |
| expires_at | TIMESTAMPTZ | NOT NULL | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `user_id`, `expires_at`

---

### password_reset_tokens

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → users.id, NOT NULL | |
| token_hash | VARCHAR(255) | UNIQUE, NOT NULL | |
| expires_at | TIMESTAMPTZ | NOT NULL | |
| used_at | TIMESTAMPTZ | NULLABLE | |
| created_at | TIMESTAMPTZ | DEFAULT now() | |

**Indexes:** `token_hash`, `user_id`

---

## Migration Strategy

1. Use Prisma Migrate for all schema changes.
2. Migration files committed to `apps/api/prisma/migrations/`.
3. Run `prisma migrate deploy` in CI/CD and production.
4. Seed script for development data (`prisma/seed.ts`).
5. Never modify existing migrations; always create new ones.

---

## Data Retention

| Entity | Retention Policy |
|--------|-----------------|
| Videos (DRAFT/FAILED) | Retained until user deletes |
| Videos (PUBLISHED) | Retained indefinitely |
| Audit logs | 90 days (configurable) |
| Sessions | Expire per TTL (24h default) |
| Password reset tokens | 1 hour expiry, deleted after use |
| S3 objects (unpublished) | Deleted 30 days after FAILED or user delete |

---

## Encryption

- `google_accounts.access_token` and `refresh_token` encrypted with AES-256-GCM.
- Encryption key from environment variable `TOKEN_ENCRYPTION_KEY`.
- Application-level encryption (not pgcrypto) for portability.
