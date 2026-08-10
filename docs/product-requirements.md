# Product Requirements

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10  
> **Repository state at authoring:** Empty (greenfield)

## Vision

Build a production-ready **AI-powered YouTube Creator Platform** — an operating system for creators that simplifies the entire publishing workflow:

> "I have a video. Everything else should be made easy for me."

Long-term lifecycle:

```
Research → Create → Optimize → Publish → Analyze → Learn → Improve next video
```

Phase 1–10 of implementation focuses on **Research → Create → Optimize → Publish**. Analytics and learning loops are deferred to a future phase.

---

## Target Users

- Independent YouTube creators
- Small content teams managing one or more channels
- Creators who want AI assistance without losing manual control

---

## Core User Stories

### Authentication & Accounts

| ID | Story | Priority |
|----|-------|----------|
| AUTH-01 | As a user, I can register with email and password | P0 |
| AUTH-02 | As a user, I can log in with email and password | P0 |
| AUTH-03 | As a user, I can log in with Google (application auth) | P0 |
| AUTH-04 | As a user, I can reset my password | P0 |
| AUTH-05 | As a user, I can log out | P0 |
| AUTH-06 | As a user, I can manage my profile | P1 |

### YouTube Connection

| ID | Story | Priority |
|----|-------|----------|
| YT-01 | As a user, I can connect a Google account for YouTube access (separate from app login) | P0 |
| YT-02 | As a user, I can connect multiple Google accounts | P1 |
| YT-03 | As a user, I can see all YouTube channels for a connected account | P0 |
| YT-04 | As a user, I can select a default YouTube channel | P0 |
| YT-05 | As a user, I can switch active channel | P0 |

### Video Upload & Metadata

| ID | Story | Priority |
|----|-------|----------|
| VID-01 | As a creator, I can upload a video via drag-and-drop or file picker | P0 |
| VID-02 | As a creator, I see upload progress, can cancel, and retry | P0 |
| VID-03 | As a creator, I can enter rough topic/title/description/keywords | P0 |
| VID-04 | As a creator, I can manually edit title, description, and tags at any time | P0 |
| VID-05 | As a creator, I can save a video as draft | P0 |

### AI Generation

| ID | Story | Priority |
|----|-------|----------|
| AI-01 | As a creator, I can generate 3–5 AI title suggestions | P0 |
| AI-02 | As a creator, I can regenerate titles and select/edit any suggestion | P0 |
| AI-03 | As a creator, I can generate descriptions (short, SEO, detailed, storytelling) | P0 |
| AI-04 | As a creator, I can generate comma-separated tags | P0 |
| AI-05 | As a creator, I can generate AI thumbnails from uploaded photos | P1 |
| AI-06 | AI suggestions never block manual editing | P0 |

### Thumbnails

| ID | Story | Priority |
|----|-------|----------|
| THM-01 | As a creator, I can upload a custom thumbnail | P0 |
| THM-02 | As a creator, I can generate AI thumbnails with style presets | P1 |
| THM-03 | As a creator, I can add custom text to AI thumbnails | P1 |
| THM-04 | As a creator, I can select one thumbnail for publishing | P0 |

### Playlists & Visibility

| ID | Story | Priority |
|----|-------|----------|
| PL-01 | As a creator, I can list my YouTube playlists | P0 |
| PL-02 | As a creator, I can create a new playlist | P0 |
| PL-03 | As a creator, I can assign a video to a playlist | P0 |
| VIS-01 | As a creator, I can set visibility: Public / Private / Unlisted | P0 |

### Publishing & Scheduling

| ID | Story | Priority |
|----|-------|----------|
| PUB-01 | As a creator, I can review all metadata before publishing | P0 |
| PUB-02 | As a creator, I can publish immediately | P0 |
| PUB-03 | As a creator, I can schedule publication with date, time, and timezone | P0 |
| PUB-04 | Scheduled publishing uses background jobs (not long HTTP requests) | P0 |

### Dashboard & Management

| ID | Story | Priority |
|----|-------|----------|
| DASH-01 | Dashboard shows current channel, recent uploads, drafts, scheduled, failed | P0 |
| DASH-02 | Videos page lists all videos with status, thumbnail, YouTube URL | P0 |
| DASH-03 | Drafts page for in-progress videos | P0 |
| DASH-04 | Scheduled page for upcoming publications | P1 |

### Topic Research

| ID | Story | Priority |
|----|-------|----------|
| RES-01 | As a creator, I can research a topic and get related ideas, keywords, gaps | P1 |
| RES-02 | As a creator, I can generate content ideas from research | P1 |
| RES-03 | As a creator, I can create a video directly from research (pre-populated metadata) | P1 |

---

## Navigation Structure

```
Dashboard
├── Upload Video
├── Research
├── Videos
├── Scheduled
├── Drafts
├── Thumbnails
└── Settings
```

---

## Video State Machine

```
DRAFT → UPLOADING → PROCESSING → AI_GENERATING → READY → PUBLISHING → PUBLISHED
                                                              ↘ SCHEDULED
Any state → FAILED (with recovery path)
```

| State | Description |
|-------|-------------|
| DRAFT | Metadata saved, no video file or incomplete upload |
| UPLOADING | Browser uploading to object storage |
| PROCESSING | Server-side validation / transcoding checks |
| AI_GENERATING | AI metadata or thumbnail generation in progress |
| READY | All metadata complete, ready to publish |
| PUBLISHING | YouTube upload in progress |
| PUBLISHED | Live on YouTube |
| SCHEDULED | Queued for future publication |
| FAILED | Error occurred; user can retry |

---

## Upload Flow (Step-by-Step)

1. **Upload Video** — presigned URL, direct-to-S3 upload
2. **Enter Metadata** — rough topic, title, description, keywords
3. **AI Title** — generate, select, edit
4. **AI Description** — generate with style options, edit
5. **Tags** — manual comma-separated + AI generate
6. **Thumbnail** — upload or AI generate, select
7. **Playlist** — select existing or create new
8. **Visibility** — Public / Private / Unlisted
9. **Schedule** — publish now or schedule
10. **Final Review** — safety checkpoint before publish

---

## Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Performance | Large video uploads bypass backend; presigned direct upload |
| Security | OAuth secrets server-side only; encrypted refresh tokens |
| Reliability | Background jobs with retry, backoff, idempotency |
| Accessibility | WCAG 2.1 AA target for UI |
| Scalability | Modular monolith; extractable modules |
| Observability | Structured logging, audit trail |
| Testing | Unit, integration, API, E2E coverage on critical paths |

---

## Out of Scope (Phase 1)

- YouTube Analytics integration
- Multi-user team/organization accounts
- Video editing / trimming
- Live streaming
- Comment management
- Monetization settings
- Mobile native apps
- Multi-language UI

---

## Assumptions

1. Users have a Google account with at least one YouTube channel.
2. YouTube Data API v3 quota is sufficient for MVP; quota management is built in.
3. AI providers (OpenAI or compatible) and image generation APIs are available via API keys.
4. S3-compatible object storage is available (AWS S3, MinIO, or GCS with S3 interop).
5. Single-tenant per user (no shared workspaces in MVP).
