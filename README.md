# YouTube Creator Platform

An AI-powered platform that simplifies the entire YouTube publishing workflow.

> "I have a video. Everything else should be made easy for me."

## Vision

```
Research → Create → Optimize → Publish → Analyze → Learn → Improve
```

## Status

**Phase 0 complete** — Repository analysis and architecture documentation.

See [`/docs`](./docs/) for the project's Source of Truth:

| Document | Description |
|----------|-------------|
| [Product Requirements](./docs/product-requirements.md) | User stories, features, state machine |
| [Architecture](./docs/architecture.md) | Tech stack, modules, system design |
| [Database](./docs/database.md) | Schema, relationships, migrations |
| [API Contract](./docs/api-contract.md) | REST API endpoints and contracts |
| [AI Architecture](./docs/ai-architecture.md) | AI provider abstraction layer |
| [YouTube Integration](./docs/youtube-integration.md) | OAuth, publishing, playlists |
| [Security](./docs/security.md) | Auth, encryption, rate limiting |
| [Testing Strategy](./docs/testing-strategy.md) | Unit, integration, E2E tests |
| [Development Plan](./docs/development-plan.md) | Phased implementation roadmap |

## Recommended Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend:** Node.js, Fastify, Prisma, PostgreSQL, Redis, BullMQ
- **Storage:** S3-compatible object storage
- **AI:** OpenAI (abstracted, replaceable)
- **Monorepo:** pnpm workspaces + Turborepo

## Getting Started

Implementation begins in Phase 1. See [Development Plan](./docs/development-plan.md) for details.
