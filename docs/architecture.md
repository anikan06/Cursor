# Architecture

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10

## Repository Discovery Summary

The repository is **empty** (greenfield). Only an initial commit with `README.md` exists on branch `develop`. No framework, language, database, or infrastructure is pre-selected.

**Decision:** Initialize a modern TypeScript monorepo with a modular monolith backend and React SPA frontend.

---

## Recommended Technology Stack

### Monorepo Tooling

| Tool | Purpose |
|------|---------|
| **pnpm workspaces** | Package manager and monorepo orchestration |
| **Turborepo** | Build caching and task orchestration |
| **TypeScript 5.x** | Strict mode across all packages |

### Frontend (`apps/web`)

| Technology | Purpose |
|------------|---------|
| **React 18** | UI framework |
| **Vite** | Dev server and bundler |
| **React Router v6** | Client-side routing |
| **TanStack Query** | Server state / API caching |
| **Zustand** | Lightweight client state |
| **React Hook Form + Zod** | Form handling and validation |
| **Tailwind CSS + shadcn/ui** | Styling and accessible components |
| **Axios** | HTTP client |

### Backend (`apps/api`)

| Technology | Purpose |
|------------|---------|
| **Node.js 20 LTS** | Runtime |
| **Fastify** | HTTP framework (performance, schema validation) |
| **Prisma** | ORM and migrations |
| **BullMQ** | Background job queue |
| **ioredis** | Redis client |
| **Zod** | Request/response validation |
| **Pino** | Structured logging |
| **@fastify/cookie + @fastify/session** | Session management |

### Shared Packages

| Package | Purpose |
|---------|---------|
| `packages/shared` | Shared types, enums, constants, Zod schemas |
| `packages/ai` | AI provider abstraction layer |
| `packages/youtube` | YouTube API client wrapper |

### Data & Infrastructure

| Technology | Purpose |
|------------|---------|
| **PostgreSQL 16** | Primary database |
| **Redis 7** | Sessions, cache, job queue |
| **S3-compatible storage** | Video and thumbnail files (MinIO for local dev) |
| **Docker Compose** | Local development services |

### Testing

| Tool | Scope |
|------|-------|
| **Vitest** | Unit and integration tests |
| **Supertest** | API endpoint tests |
| **Playwright** | E2E browser tests |
| **MSW** | API mocking in frontend tests |

### External Integrations

| Service | Purpose |
|---------|---------|
| Google OAuth 2.0 | Application login + YouTube authorization |
| YouTube Data API v3 | Publishing, playlists, channels |
| OpenAI API (default) | LLM for titles, descriptions, tags, research |
| Image generation API | AI thumbnail generation (provider TBD, abstracted) |

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser (SPA)                        │
│  React + TanStack Query + React Hook Form                   │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS / REST API
┌──────────────────────────▼──────────────────────────────────┐
│                     API Server (Fastify)                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │   Auth   │ │  Videos  │ │    AI    │ │  Publishing  │   │
│  │  Module  │ │  Module  │ │  Module  │ │    Module    │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ YouTube  │ │ Research │ │Thumbnail │ │  Scheduling  │   │
│  │  Module  │ │  Module  │ │  Module  │ │    Module    │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
└──────┬──────────────┬──────────────┬──────────────┬─────────┘
       │              │              │              │
┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐
│ PostgreSQL  │ │   Redis   │ │  BullMQ   │ │ S3 / GCS  │
│  (Prisma)   │ │ (sessions │ │  Workers  │ │ (presigned│
│             │ │  + cache) │ │           │ │  uploads) │
└─────────────┘ └───────────┘ └─────┬─────┘ └───────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
              ┌─────▼─────┐   ┌──────▼──────┐   ┌──────▼──────┐
              │ YouTube   │   │     AI      │   │  Thumbnail  │
              │  Worker   │   │   Worker    │   │   Worker    │
              └───────────┘   └─────────────┘   └─────────────┘
```

---

## Project Structure

```
/
├── apps/
│   ├── api/                    # Backend API server
│   │   ├── src/
│   │   │   ├── modules/        # Feature modules
│   │   │   │   ├── auth/
│   │   │   │   ├── users/
│   │   │   │   ├── google-accounts/
│   │   │   │   ├── youtube-channels/
│   │   │   │   ├── videos/
│   │   │   │   ├── thumbnails/
│   │   │   │   ├── playlists/
│   │   │   │   ├── publishing/
│   │   │   │   ├── scheduling/
│   │   │   │   ├── ai/
│   │   │   │   ├── research/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── notifications/
│   │   │   │   └── audit/
│   │   │   ├── plugins/        # Fastify plugins
│   │   │   ├── workers/        # BullMQ worker processes
│   │   │   ├── lib/            # Shared server utilities
│   │   │   └── app.ts
│   │   └── prisma/
│   │       └── schema.prisma
│   └── web/                    # React frontend
│       ├── src/
│       │   ├── components/     # Reusable UI components
│       │   ├── features/       # Feature-specific pages/logic
│       │   ├── hooks/          # Custom React hooks
│       │   ├── lib/            # API client, utilities
│       │   ├── stores/         # Zustand stores
│       │   └── routes/         # Route definitions
│       └── index.html
├── packages/
│   ├── shared/                 # Shared types and schemas
│   ├── ai/                     # AI provider abstraction
│   └── youtube/                # YouTube API wrapper
├── docs/                       # Source of Truth documentation
├── docker-compose.yml          # Local dev services
├── turbo.json
├── pnpm-workspace.yaml
├── package.json
└── .env.example
```

---

## Application Modules

Each module follows a consistent internal structure:

```
modules/<name>/
├── <name>.routes.ts      # HTTP route definitions
├── <name>.controller.ts  # Request handling (thin)
├── <name>.service.ts     # Business logic
├── <name>.repository.ts  # Database access
├── <name>.schema.ts      # Zod validation schemas
└── <name>.test.ts        # Unit/integration tests
```

### Module Responsibilities

| Module | Responsibility |
|--------|---------------|
| **auth** | Registration, login, logout, password reset, Google OAuth login, sessions |
| **users** | User profile management |
| **google-accounts** | YouTube OAuth connection, token storage/refresh, multi-account |
| **youtube-channels** | Channel listing, selection, default channel |
| **videos** | Video CRUD, upload orchestration, state machine |
| **thumbnails** | Upload, AI generation, selection |
| **playlists** | List, create, assign to videos |
| **publishing** | YouTube publish orchestration |
| **scheduling** | Schedule management, trigger publish jobs |
| **ai** | Proxy to AI abstraction layer |
| **research** | Topic research, content ideas |
| **dashboard** | Aggregated stats and recent activity |
| **notifications** | User notifications for job completion/failure |
| **audit** | Audit log recording and querying |

---

## Authentication Architecture

Two **separate** OAuth flows:

### 1. Application Authentication

- Email/password registration and login
- Google Sign-In for app access (OpenID Connect)
- Session-based auth via HTTP-only secure cookies
- JWT optional for API-only clients (future)

### 2. YouTube Authorization

- Initiated after app login via "Connect YouTube" button
- Separate Google OAuth consent with YouTube scopes
- Refresh tokens encrypted at rest (AES-256-GCM)
- Token refresh handled server-side transparently
- Multiple Google accounts per user supported

```
User Login → App Session (cookie)
                ↓
         Connect YouTube → Google OAuth (server-side)
                ↓
         Store encrypted refresh token
                ↓
         List channels → User selects default
```

---

## Video Upload Architecture

Large files never pass through the API server:

```
1. Client requests presigned upload URL  →  POST /api/videos/:id/upload-url
2. API validates auth, creates video record (UPLOADING), returns presigned URL
3. Browser uploads directly to S3         →  PUT <presigned-url>
4. Client notifies upload complete        →  POST /api/videos/:id/upload-complete
5. Worker validates file, transitions state → PROCESSING → READY
```

---

## Background Job Architecture

BullMQ queues with dedicated workers:

| Queue | Jobs | Retry Policy |
|-------|------|-------------|
| `video-processing` | Validate upload, extract metadata | 3 retries, exponential backoff |
| `ai-generation` | Titles, descriptions, tags, research | 2 retries |
| `thumbnail-generation` | AI thumbnail creation | 2 retries |
| `youtube-publish` | Upload to YouTube, set metadata | 5 retries, longer backoff |
| `playlist` | Create playlist, add video to playlist | 3 retries |
| `notification` | Email/in-app notifications | 3 retries |
| `scheduled-publish` | Trigger publish at scheduled time | 5 retries |

All jobs are idempotent via job ID = entity ID + action.

---

## API Design Principles

- RESTful JSON API under `/api/v1/`
- Consistent response envelope: `{ data, error, meta }`
- Zod validation on all inputs
- Pagination via cursor or offset (`?page=1&limit=20`)
- Rate limiting per user/IP
- Versioned API prefix for future breaking changes

---

## Deployment Architecture (Future)

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   CDN /     │     │  API Server │     │  Workers    │
│   Static    │────▶│  (Fastify)  │────▶│  (BullMQ)   │
│   (Web SPA) │     └──────┬──────┘     └──────┬──────┘
└─────────────┘            │                    │
                    ┌──────▼──────┐     ┌──────▼──────┐
                    │ PostgreSQL  │     │    Redis    │
                    └─────────────┘     └─────────────┘
                           │
                    ┌──────▼──────┐
                    │  S3 / GCS   │
                    └─────────────┘
```

Initial deployment target: Docker containers on a single host or managed platform (Railway, Fly.io, or AWS ECS). Kubernetes deferred.

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Modular monolith | Faster iteration; modules extractable later |
| Fastify over Express | Built-in schema validation, better performance |
| Prisma over raw SQL | Type-safe queries, migration management |
| BullMQ over Bull | Active maintenance, better TypeScript support |
| Presigned uploads | Avoids proxying large video files through API |
| Separate OAuth flows | App auth ≠ YouTube authorization (security) |
| pnpm + Turborepo | Efficient monorepo with shared packages |

---

## Assumptions

1. Single deployment region initially (no multi-region).
2. One API server instance + separate worker process(es) in production.
3. Session store in Redis (not in-memory).
4. Object storage bucket per environment (dev/staging/prod).
