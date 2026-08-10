# Development Plan

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10

---

## Phase Overview

| Phase | Name | Scope |
|-------|------|-------|
| 0 | Repository Analysis & Documentation | ✅ Current |
| 1 | Project Foundation | Monorepo, auth, database, layout |
| 2 | Google & YouTube OAuth | Connect accounts, channel selection |
| 3 | Video Upload | Presigned URLs, object storage, states |
| 4 | Video Metadata | Manual title, description, tags |
| 5 | AI Generation | Titles, descriptions, tags |
| 6 | Playlists & Visibility | YouTube playlists, visibility settings |
| 7 | Publishing & Scheduling | YouTube publish, background jobs |
| 8 | Thumbnails | Upload and AI generation |
| 9 | Dashboard & Management | Recent uploads, drafts, scheduled |
| 10 | Topic Research | Research page, create video from research |
| 11 | Testing, Security & Polish | Full test suite, security review |

---

## Phase 0: Repository Analysis & Documentation ✅

**Status:** Complete

### Deliverables
- [x] Repository inspection
- [x] Technology stack recommendation
- [x] `/docs/product-requirements.md`
- [x] `/docs/architecture.md`
- [x] `/docs/database.md`
- [x] `/docs/api-contract.md`
- [x] `/docs/ai-architecture.md`
- [x] `/docs/youtube-integration.md`
- [x] `/docs/security.md`
- [x] `/docs/testing-strategy.md`
- [x] `/docs/development-plan.md`

---

## Phase 1: Project Foundation

### Goals
- Initialize monorepo with pnpm + Turborepo
- Set up Fastify API server with health check
- Set up React + Vite frontend with routing
- Configure PostgreSQL + Prisma with initial schema
- Configure Redis connection
- Implement email/password auth (register, login, logout)
- Implement session management
- Create basic app layout with navigation shell
- Docker Compose for local development
- CI pipeline skeleton

### Files to Create

```
package.json
pnpm-workspace.yaml
turbo.json
.env.example
docker-compose.yml
.gitignore
apps/api/package.json
apps/api/tsconfig.json
apps/api/src/app.ts
apps/api/src/server.ts
apps/api/src/plugins/auth.ts
apps/api/src/plugins/session.ts
apps/api/src/modules/auth/*
apps/api/prisma/schema.prisma
apps/api/prisma/seed.ts
apps/web/package.json
apps/web/tsconfig.json
apps/web/vite.config.ts
apps/web/index.html
apps/web/src/main.tsx
apps/web/src/App.tsx
apps/web/src/routes/*
apps/web/src/components/layout/*
packages/shared/package.json
packages/shared/src/index.ts
packages/shared/src/types/*
packages/shared/src/schemas/*
.github/workflows/ci.yml
```

### Acceptance Criteria
- `pnpm dev` starts API and frontend
- `POST /api/v1/auth/register` creates user
- `POST /api/v1/auth/login` returns session
- `GET /api/v1/auth/me` returns user when authenticated
- Frontend shows login/register pages
- Navigation shell renders with placeholder pages
- Docker Compose starts PostgreSQL and Redis
- Prisma migrations run successfully

---

## Phase 2: Google & YouTube OAuth

### Goals
- Google Sign-In for application login
- Separate YouTube OAuth connection flow
- Store encrypted refresh tokens
- List YouTube channels
- Select default channel
- Settings page for account management

### Key Files
```
apps/api/src/modules/google-accounts/*
apps/api/src/modules/youtube-channels/*
apps/api/src/lib/encryption.ts
packages/youtube/src/*
apps/web/src/features/settings/*
apps/web/src/features/channels/*
```

### Acceptance Criteria
- User can log in with Google
- User can connect YouTube account (separate flow)
- Channels listed and selectable
- Default channel persists across sessions
- Token refresh works transparently
- Disconnect account removes tokens

---

## Phase 3: Video Upload

### Goals
- Presigned URL generation for S3 upload
- Browser direct-to-S3 upload with progress
- Upload cancellation and retry
- Video state machine (DRAFT → UPLOADING → PROCESSING → READY)
- Video processing worker

### Key Files
```
apps/api/src/modules/videos/*
apps/api/src/lib/storage.ts
apps/api/src/workers/video-processing.worker.ts
apps/web/src/features/upload/*
apps/web/src/hooks/useVideoUpload.ts
```

### Acceptance Criteria
- Drag-and-drop upload works
- Progress bar shows upload percentage
- Cancel mid-upload works
- Video transitions through states correctly
- Failed uploads can be retried

---

## Phase 4: Video Metadata

### Goals
- Metadata entry form (topic, title, description, keywords)
- Manual title/description/tags editing
- Save as draft
- Tag management (comma-separated input)

### Key Files
```
apps/api/src/modules/videos/video-metadata.*
apps/web/src/features/upload/steps/MetadataStep.tsx
apps/web/src/features/upload/steps/TagsStep.tsx
```

### Acceptance Criteria
- All metadata fields editable
- Tags parsed from comma-separated input
- Draft saved and retrievable
- Metadata persists across sessions

---

## Phase 5: AI Generation

### Goals
- AI title generation (3-5 suggestions)
- AI description generation (4 styles)
- AI tag generation
- Regenerate functionality
- Manual override always available

### Key Files
```
packages/ai/src/*
apps/api/src/modules/ai/*
apps/api/src/workers/ai-generation.worker.ts
apps/web/src/features/upload/steps/TitleStep.tsx
apps/web/src/features/upload/steps/DescriptionStep.tsx
```

### Acceptance Criteria
- Titles generated and selectable
- Descriptions generated with style options
- Tags generated and editable
- Regenerate produces new suggestions
- Manual editing never blocked
- AI failures show error but allow manual entry

---

## Phase 6: Playlists & Visibility

### Goals
- List YouTube playlists for channel
- Create new playlist on YouTube
- Assign video to playlist
- Set video visibility (Public/Private/Unlisted)

### Key Files
```
apps/api/src/modules/playlists/*
packages/youtube/src/services/playlist.service.ts
apps/web/src/features/upload/steps/PlaylistStep.tsx
apps/web/src/features/upload/steps/VisibilityStep.tsx
```

### Acceptance Criteria
- Playlists fetched from YouTube
- New playlist created and appears in list
- Visibility setting saved
- Playlist assignment works

---

## Phase 7: Publishing & Scheduling

### Goals
- Final review step before publish
- Immediate publish to YouTube
- Schedule publication with timezone
- Background job for publishing
- Publish status tracking
- Idempotent publish requests

### Key Files
```
apps/api/src/modules/publishing/*
apps/api/src/modules/scheduling/*
apps/api/src/workers/youtube-publish.worker.ts
apps/web/src/features/upload/steps/ReviewStep.tsx
```

### Acceptance Criteria
- Review page shows all metadata
- Publish immediately uploads to YouTube
- Schedule sets future publish time
- Background job handles upload (not HTTP)
- Status tracked and displayed
- Duplicate publish prevented
- Failed publish can be retried

---

## Phase 8: Thumbnails

### Goals
- Upload custom thumbnail
- AI thumbnail generation from photos
- Style presets and custom text
- Thumbnail selection

### Key Files
```
apps/api/src/modules/thumbnails/*
apps/api/src/workers/thumbnail-generation.worker.ts
apps/web/src/features/upload/steps/ThumbnailStep.tsx
apps/web/src/features/thumbnails/*
```

### Acceptance Criteria
- Custom thumbnail upload works
- AI generates multiple thumbnail options
- Style presets affect generation
- Custom text overlay supported
- Selected thumbnail used in publish

---

## Phase 9: Dashboard & Management

### Goals
- Dashboard with stats and recent activity
- Videos page with filtering
- Drafts page
- Scheduled videos page
- Failed uploads with retry

### Key Files
```
apps/api/src/modules/dashboard/*
apps/web/src/features/dashboard/*
apps/web/src/features/videos/*
apps/web/src/features/drafts/*
apps/web/src/features/scheduled/*
```

### Acceptance Criteria
- Dashboard shows channel, stats, recent uploads
- Videos page lists all videos with status
- Drafts filterable and editable
- Scheduled videos show publish time
- Failed uploads show error and retry option

---

## Phase 10: Topic Research

### Goals
- Research page with topic input
- AI-powered research results
- Content ideas generation
- Create video from research (pre-populated)

### Key Files
```
apps/api/src/modules/research/*
apps/api/src/workers/research.worker.ts
apps/web/src/features/research/*
```

### Acceptance Criteria
- Research returns comprehensive results
- Content ideas displayed
- "Create Video" pre-populates upload workflow
- Research history accessible

---

## Phase 11: Testing, Security & Polish

### Goals
- Complete unit test suite
- Integration tests for all API endpoints
- E2E test for critical publish flow
- Security review against checklist
- Error handling polish
- Performance optimization
- Documentation review

### Acceptance Criteria
- 80%+ code coverage
- E2E publish flow passes
- Security checklist complete
- All error scenarios handled gracefully
- No TypeScript errors in strict mode
- Documentation synchronized with implementation

---

## Files to Create (Complete List)

### Root
- `package.json`, `pnpm-workspace.yaml`, `turbo.json`
- `docker-compose.yml`, `.env.example`, `.gitignore`
- `.github/workflows/ci.yml`

### apps/api (~60 files)
- Server setup, plugins, all 15 modules, workers, Prisma schema

### apps/web (~80 files)
- Vite config, routes, features, components, hooks, stores

### packages/shared (~15 files)
- Types, enums, Zod schemas, constants

### packages/ai (~20 files)
- Provider abstraction, services, prompts

### packages/youtube (~15 files)
- Client, services, error handling

### docs (9 files) ✅
- All source-of-truth documentation

**Estimated total:** ~200 files

---

## Files to Modify

| File | When |
|------|------|
| `README.md` | Phase 1 — project setup instructions |
| `docs/*.md` | Any phase that changes architecture or API |
| `.env.example` | As new environment variables are added |
| `docker-compose.yml` | If new services needed (e.g., MinIO) |
| `turbo.json` | As new packages/tasks are added |

---

## Risk Register

| Risk | Impact | Mitigation |
|------|--------|-----------|
| YouTube API quota limits | Can't publish | Quota tracking, request increase |
| Large video upload failures | Poor UX | Resumable uploads, retry logic |
| AI provider downtime | Can't generate metadata | Manual entry always available |
| OAuth token revocation | Can't publish | Detect and prompt reconnect |
| S3 storage costs | Budget | Lifecycle policies, cleanup jobs |
| Complex upload flow UX | User confusion | Step-by-step wizard, progress indicators |

---

## Next Step

**Await approval to begin Phase 1: Project Foundation.**

No application code will be written until the repository analysis and documentation are reviewed.
