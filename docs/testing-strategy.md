# Testing Strategy

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10

---

## Testing Pyramid

```
        ╱  E2E (Playwright)  ╲         ~10 tests
       ╱  API Integration     ╲      ~50 tests
      ╱  Unit Tests (Vitest)    ╲     ~200 tests
     ╱──────────────────────────╲
```

---

## Test Infrastructure

| Tool | Purpose |
|------|---------|
| **Vitest** | Unit and integration test runner |
| **Supertest** | HTTP API testing |
| **Playwright** | Browser E2E tests |
| **MSW** | API mocking in frontend tests |
| **Testcontainers** | PostgreSQL and Redis in integration tests |
| **Fishery** | Test data factories |

---

## Directory Structure

```
apps/api/
├── src/
│   └── modules/
│       └── auth/
│           ├── auth.service.ts
│           ├── auth.service.test.ts    # Unit test (co-located)
│           └── auth.integration.test.ts
├── tests/
│   ├── setup.ts                        # Global test setup
│   ├── helpers/
│   │   ├── db.ts                       # Test database helpers
│   │   ├── auth.ts                     # Auth test helpers
│   │   └── factories.ts               # Data factories
│   └── integration/
│       └── publish-flow.test.ts

apps/web/
├── src/
│   └── features/
│       └── upload/
│           ├── UploadForm.tsx
│           └── UploadForm.test.tsx
├── tests/
│   ├── setup.ts
│   └── e2e/
│       ├── auth.spec.ts
│       ├── upload-flow.spec.ts
│       └── publish-flow.spec.ts

packages/ai/
└── src/
    └── services/
        ├── title.service.ts
        └── title.service.test.ts

packages/youtube/
└── src/
    └── services/
        ├── video.service.ts
        └── video.service.test.ts
```

---

## Unit Tests

### Scope

- Service layer business logic
- Utility functions
- Zod schema validation
- AI prompt parsing
- State machine transitions
- Token encryption/decryption

### Conventions

- Co-located with source: `*.test.ts` or `*.spec.ts`
- Descriptive test names: `it('should reject expired refresh tokens')`
- Arrange-Act-Assert pattern
- No database or network calls
- Mock all external dependencies

### Example

```typescript
describe('VideoService', () => {
  describe('transitionStatus', () => {
    it('should allow DRAFT → UPLOADING', () => {
      expect(canTransition('DRAFT', 'UPLOADING')).toBe(true);
    });

    it('should reject PUBLISHED → DRAFT', () => {
      expect(canTransition('PUBLISHED', 'DRAFT')).toBe(false);
    });
  });
});
```

---

## Integration Tests

### Scope

- API endpoint request/response
- Database operations via Prisma
- Authentication middleware
- Background job enqueueing
- Module interaction

### Setup

```typescript
// tests/setup.ts
import { PostgreSqlContainer } from '@testcontainers/postgresql';

let container: StartedPostgreSqlContainer;

beforeAll(async () => {
  container = await new PostgreSqlContainer().start();
  process.env.DATABASE_URL = container.getConnectionUri();
  await runMigrations();
});

afterAll(async () => {
  await container.stop();
});

beforeEach(async () => {
  await truncateAllTables();
});
```

### Example

```typescript
describe('POST /api/v1/videos', () => {
  it('should create a draft video for authenticated user', async () => {
    const { session } = await createAuthenticatedUser();
    
    const response = await request(app)
      .post('/api/v1/videos')
      .set('Cookie', session)
      .send({ roughTopic: 'Test topic' });

    expect(response.status).toBe(201);
    expect(response.body.data.video.status).toBe('DRAFT');
  });

  it('should return 401 for unauthenticated request', async () => {
    const response = await request(app)
      .post('/api/v1/videos')
      .send({ roughTopic: 'Test topic' });

    expect(response.status).toBe(401);
  });
});
```

---

## API Tests

### Critical Endpoints

| Endpoint | Tests |
|----------|-------|
| `POST /auth/register` | Valid registration, duplicate email, weak password |
| `POST /auth/login` | Valid login, wrong password, non-existent user |
| `GET /auth/me` | Authenticated, unauthenticated |
| `POST /videos` | Create draft, missing channel |
| `POST /videos/:id/upload-url` | Valid request, invalid MIME, oversized |
| `POST /ai/titles` | Generate titles, missing topic |
| `POST /videos/:id/publish` | Immediate, scheduled, missing metadata |
| `POST /research` | Start research, rate limited |

---

## E2E Tests

### Tool: Playwright

### Critical Flow

```
Register → Login → Connect Google → Connect YouTube → Select Channel
→ Upload Video → Generate Title → Generate Description → Generate Tags
→ Select Thumbnail → Select Playlist → Set Visibility → Schedule → Publish
```

### Test Files

| File | Coverage |
|------|----------|
| `auth.spec.ts` | Register, login, logout, Google login |
| `youtube-connect.spec.ts` | Connect account, select channel |
| `upload-flow.spec.ts` | Upload video, enter metadata |
| `ai-generation.spec.ts` | Generate titles, descriptions, tags |
| `publish-flow.spec.ts` | Full publish workflow |
| `research.spec.ts` | Research topic, create video from research |
| `dashboard.spec.ts` | Dashboard data display |

### E2E Configuration

```typescript
// playwright.config.ts
export default {
  testDir: './tests/e2e',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
  },
  webServer: [
    { command: 'pnpm --filter api dev', port: 3001 },
    { command: 'pnpm --filter web dev', port: 5173 },
  ],
};
```

### Mocking in E2E

- YouTube API: MSW or custom mock server
- AI providers: MockProvider
- S3: Local MinIO or mock presigned URLs
- No real external API calls in CI

---

## Failure Scenario Tests

| Scenario | Test |
|----------|------|
| OAuth failure | Redirect to error page with message |
| Token expiration | Auto-refresh or prompt reconnect |
| YouTube quota exceeded | User-friendly error, retry disabled |
| Upload failure | Retry button, status → FAILED |
| AI generation failure | Manual entry still works |
| Thumbnail generation failure | Upload fallback available |
| Duplicate publish | Idempotency key prevents double publish |
| Scheduling failure | Job retries, user notified |
| Network timeout | Graceful error, retry option |

---

## Test Data Factories

```typescript
// tests/helpers/factories.ts
import { Factory } from 'fishery';

export const userFactory = Factory.define<User>(({ sequence }) => ({
  id: faker.string.uuid(),
  email: `user${sequence}@test.com`,
  name: `Test User ${sequence}`,
  passwordHash: await hashPassword('password123'),
}));

export const videoFactory = Factory.define<Video>(({ associations }) => ({
  id: faker.string.uuid(),
  userId: associations.user?.id ?? faker.string.uuid(),
  status: 'DRAFT',
  title: 'Test Video',
}));
```

---

## CI Pipeline

```yaml
# .github/workflows/test.yml
jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm install
      - run: pnpm turbo test:unit

  integration:
    runs-on: ubuntu-latest
    services:
      postgres: ...
      redis: ...
    steps:
      - run: pnpm turbo test:integration

  e2e:
    runs-on: ubuntu-latest
    steps:
      - run: pnpm turbo test:e2e
```

---

## Coverage Targets

| Layer | Target |
|-------|--------|
| Service layer (business logic) | 90% |
| API routes | 80% |
| Utilities | 90% |
| React components | 70% |
| Overall | 80% |

Coverage enforced in CI with minimum thresholds.

---

## Test Commands

```bash
pnpm test              # Run all tests
pnpm test:unit         # Unit tests only
pnpm test:integration  # Integration tests
pnpm test:e2e          # Playwright E2E
pnpm test:coverage     # With coverage report
```

---

## What NOT to Test

- Third-party library internals
- Prisma generated client
- Simple getters/setters
- Configuration files
- Static UI layout (no logic)
