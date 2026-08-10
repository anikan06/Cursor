# API Contract

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10  
> **Base URL:** `/api/v1`  
> **Format:** JSON  
> **Auth:** HTTP-only session cookie (or `Authorization: Bearer` for future API clients)

---

## Response Envelope

### Success

```json
{
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 42
  }
}
```

### Error

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ]
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `UNAUTHORIZED` | 401 | Not authenticated |
| `FORBIDDEN` | 403 | Not authorized for resource |
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 400 | Input validation failed |
| `CONFLICT` | 409 | Duplicate or state conflict |
| `RATE_LIMITED` | 429 | Too many requests |
| `YOUTUBE_ERROR` | 502 | YouTube API failure |
| `AI_ERROR` | 502 | AI provider failure |
| `STORAGE_ERROR` | 502 | Object storage failure |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

## Authentication

### POST /auth/register

Register a new user.

**Request:**
```json
{
  "email": "creator@example.com",
  "password": "securePassword123",
  "name": "Creator Name"
}
```

**Response:** `201` — `{ data: { user: { id, email, name } } }` + session cookie

---

### POST /auth/login

**Request:**
```json
{
  "email": "creator@example.com",
  "password": "securePassword123"
}
```

**Response:** `200` — `{ data: { user } }` + session cookie

---

### POST /auth/logout

**Response:** `200` — clears session cookie

---

### POST /auth/forgot-password

**Request:** `{ "email": "creator@example.com" }`  
**Response:** `200` — always returns success (no email enumeration)

---

### POST /auth/reset-password

**Request:**
```json
{
  "token": "reset-token",
  "password": "newSecurePassword123"
}
```

---

### GET /auth/google

Initiate Google OAuth for application login. Redirects to Google.

---

### GET /auth/google/callback

Google OAuth callback. Sets session cookie, redirects to dashboard.

---

### GET /auth/me

**Response:**
```json
{
  "data": {
    "user": {
      "id": "uuid",
      "email": "creator@example.com",
      "name": "Creator Name",
      "avatarUrl": null,
      "emailVerified": true
    }
  }
}
```

---

## Users

### GET /users/profile

Get current user profile.

### PATCH /users/profile

**Request:**
```json
{
  "name": "Updated Name",
  "avatarUrl": "https://..."
}
```

---

## Google Accounts & YouTube

### GET /google-accounts

List connected Google accounts for current user.

**Response:**
```json
{
  "data": {
    "accounts": [
      {
        "id": "uuid",
        "googleEmail": "user@gmail.com",
        "isActive": true,
        "channelsCount": 2
      }
    ]
  }
}
```

---

### GET /google-accounts/connect

Initiate YouTube OAuth. Redirects to Google with YouTube scopes.

---

### GET /google-accounts/callback

YouTube OAuth callback. Stores tokens, redirects to channel selection.

---

### DELETE /google-accounts/:id

Disconnect a Google account.

---

### GET /youtube-channels

List channels for all connected accounts.

**Response:**
```json
{
  "data": {
    "channels": [
      {
        "id": "uuid",
        "youtubeChannelId": "UC...",
        "title": "My Channel",
        "thumbnailUrl": "https://...",
        "subscriberCount": 1000,
        "isDefault": true,
        "googleAccountId": "uuid"
      }
    ]
  }
}
```

---

### POST /youtube-channels/:id/set-default

Set a channel as the user's default.

---

## Videos

### POST /videos

Create a new video (draft).

**Request:**
```json
{
  "youtubeChannelId": "uuid",
  "roughTopic": "GoPro vs DJI comparison",
  "researchId": "uuid (optional)"
}
```

**Response:** `201` — `{ data: { video: { id, status: "DRAFT", ... } } }`

---

### GET /videos

List videos with filters.

**Query params:** `status`, `page`, `limit`, `sort` (createdAt, publishedAt)

**Response:**
```json
{
  "data": {
    "videos": [
      {
        "id": "uuid",
        "title": "Video Title",
        "status": "PUBLISHED",
        "thumbnailUrl": "https://...",
        "youtubeUrl": "https://youtube.com/watch?v=...",
        "visibility": "PUBLIC",
        "publishedAt": "2026-08-01T10:00:00Z",
        "playlistTitle": "Comparisons"
      }
    ]
  },
  "meta": { "page": 1, "limit": 20, "total": 5 }
}
```

---

### GET /videos/:id

Get full video details.

---

### PATCH /videos/:id

Update video metadata.

**Request:**
```json
{
  "title": "Final Title",
  "description": "Full description...",
  "visibility": "PUBLIC",
  "roughTopic": "...",
  "keywords": "keyword1, keyword2",
  "additionalContext": "..."
}
```

---

### DELETE /videos/:id

Delete a video and associated resources.

---

### POST /videos/:id/upload-url

Request a presigned upload URL.

**Request:**
```json
{
  "fileName": "video.mp4",
  "fileSize": 104857600,
  "mimeType": "video/mp4"
}
```

**Response:**
```json
{
  "data": {
    "uploadUrl": "https://s3.../presigned",
    "storageKey": "videos/uuid/video.mp4",
    "expiresAt": "2026-08-10T10:30:00Z"
  }
}
```

---

### POST /videos/:id/upload-complete

Notify server that upload finished.

**Response:** `{ data: { video: { id, status: "PROCESSING" } } }`

---

### POST /videos/:id/upload-cancel

Cancel an in-progress upload.

---

## Tags

### GET /videos/:id/tags

**Response:** `{ data: { tags: ["tag1", "tag2"] } }`

---

### PUT /videos/:id/tags

Replace all tags.

**Request:** `{ "tags": ["dji osmo", "gopro hero 11", "comparison"] }`

---

## Thumbnails

### POST /videos/:id/thumbnails/upload-url

Get presigned URL for thumbnail upload.

---

### POST /videos/:id/thumbnails/generate

Generate AI thumbnails.

**Request:**
```json
{
  "sourceImageKeys": ["thumbnails/uuid/photo1.jpg"],
  "style": "HIGH_CTR",
  "customText": "DJI vs GOPRO",
  "count": 4
}
```

**Response:** `202` — `{ data: { jobId: "uuid" } }`

---

### GET /videos/:id/thumbnails

List thumbnails for a video.

---

### POST /videos/:id/thumbnails/:thumbnailId/select

Select a thumbnail for publishing.

---

## AI Generation

### POST /ai/titles

**Request:**
```json
{
  "videoId": "uuid",
  "topic": "GoPro Hero 11 vs DJI Osmo Action 6",
  "keywords": "action camera, comparison",
  "count": 5
}
```

**Response:**
```json
{
  "data": {
    "titles": [
      "DJI Osmo Action 6 vs GoPro Hero 11 – Which Is Better?",
      "DJI Osmo Action 6 vs GoPro Hero 11 | Full Comparison",
      "I Tested DJI Osmo Action 6 & GoPro Hero 11 – Here's the Winner!"
    ]
  }
}
```

---

### POST /ai/descriptions

**Request:**
```json
{
  "videoId": "uuid",
  "title": "Selected title",
  "topic": "...",
  "style": "SEO_OPTIMIZED",
  "includeChapters": true,
  "includeHashtags": true,
  "includeCta": true
}
```

**Response:** `{ data: { description: "..." } }`

---

### POST /ai/tags

**Request:**
```json
{
  "videoId": "uuid",
  "title": "...",
  "topic": "...",
  "description": "..."
}
```

**Response:** `{ data: { tags: ["tag1", "tag2", ...] } }`

---

## Playlists

### GET /playlists

List playlists for active channel.

**Query:** `youtubeChannelId`

---

### POST /playlists

Create a new playlist on YouTube.

**Request:**
```json
{
  "youtubeChannelId": "uuid",
  "title": "Camera Comparisons",
  "description": "All camera comparison videos",
  "visibility": "PUBLIC"
}
```

---

### POST /playlists/sync

Sync playlists from YouTube for a channel.

**Request:** `{ "youtubeChannelId": "uuid" }`

---

## Publishing

### POST /videos/:id/publish

Publish or schedule a video.

**Request:**
```json
{
  "publishType": "SCHEDULED",
  "scheduledAt": "2026-08-15T14:00:00",
  "scheduledTimezone": "Asia/Kolkata",
  "playlistId": "uuid (optional)"
}
```

For immediate publish: `{ "publishType": "IMMEDIATE" }`

**Response:** `202` — `{ data: { publishJob: { id, status: "PENDING" } } }`

---

### GET /videos/:id/publish-status

Check publish job status.

**Response:**
```json
{
  "data": {
    "publishJob": {
      "id": "uuid",
      "status": "PROCESSING",
      "attempts": 1,
      "errorMessage": null
    }
  }
}
```

---

### POST /videos/:id/save-draft

Explicitly save as draft (same as PATCH but sets status DRAFT).

---

## Research

### POST /research

Start topic research.

**Request:** `{ "topic": "DJI Osmo Action 6 vs GoPro Hero 11" }`

**Response:** `202` — `{ data: { research: { id, status: "PENDING" } } }`

---

### GET /research/:id

Get research results.

**Response:**
```json
{
  "data": {
    "research": {
      "id": "uuid",
      "topic": "...",
      "status": "COMPLETED",
      "relatedTopics": ["..."],
      "contentIdeas": ["..."],
      "keywords": ["..."],
      "searchIntent": "...",
      "questions": ["..."],
      "contentGaps": ["..."],
      "suggestedTitles": ["..."],
      "suggestedDescriptions": ["..."],
      "suggestedTags": ["..."],
      "suggestedAngles": ["..."]
    }
  }
}
```

---

### GET /research

List past research for current user.

---

### POST /research/:id/create-video

Create a video pre-populated from research.

**Response:** `201` — `{ data: { video: { id, status: "DRAFT", ... } } }`

---

## Dashboard

### GET /dashboard

Aggregated dashboard data.

**Response:**
```json
{
  "data": {
    "activeChannel": { "id", "title", "thumbnailUrl" },
    "stats": {
      "totalVideos": 10,
      "published": 7,
      "drafts": 2,
      "scheduled": 1,
      "failed": 0
    },
    "recentUploads": [ ... ],
    "drafts": [ ... ],
    "scheduled": [ ... ],
    "failed": [ ... ]
  }
}
```

---

## Health

### GET /health

**Response:** `{ "status": "ok", "timestamp": "..." }`

---

## Rate Limits

| Endpoint Group | Limit |
|---------------|-------|
| Auth (login/register) | 10 req/min per IP |
| AI generation | 20 req/hour per user |
| Upload URL | 30 req/hour per user |
| General API | 100 req/min per user |
| Research | 10 req/hour per user |

---

## Webhooks (Future)

Not in MVP. Planned for publish completion notifications and third-party integrations.
