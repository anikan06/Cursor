# Security

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10

---

## Threat Model

| Threat | Mitigation |
|--------|-----------|
| Credential theft | Encrypted tokens, no secrets in frontend |
| Session hijacking | HTTP-only secure cookies, CSRF tokens |
| Unauthorized access | Auth middleware on all protected routes |
| Tenant isolation | All queries scoped by user_id |
| Injection attacks | Parameterized queries (Prisma), Zod validation |
| File upload abuse | MIME validation, size limits, presigned URLs |
| Rate abuse | Per-user and per-IP rate limiting |
| OAuth CSRF | State parameter validation |
| XSS | React auto-escaping, CSP headers |
| Data breach | Encryption at rest for sensitive fields |

---

## Authentication

### Password Security

- Hashing: **bcrypt** with cost factor 12
- Minimum password length: 8 characters
- Password reset tokens: cryptographically random, SHA-256 hashed in DB, 1-hour expiry
- No password hints or security questions

### Session Management

- Storage: Redis-backed sessions
- Cookie flags: `HttpOnly`, `Secure` (production), `SameSite=Lax`
- Session TTL: 24 hours (configurable)
- Session rotation on login
- Explicit logout destroys session

### Google OAuth (App Login)

- OpenID Connect flow
- Validate `id_token` signature and claims
- Link existing accounts by email (with verification)
- State parameter for CSRF protection

---

## Authorization

### Route Protection

```typescript
// All routes under /api/v1 except:
const publicRoutes = [
  'POST /auth/register',
  'POST /auth/login',
  'POST /auth/forgot-password',
  'POST /auth/reset-password',
  'GET /auth/google',
  'GET /auth/google/callback',
  'GET /health',
];
```

### Resource Ownership

Every data access query includes `user_id` filter:

```typescript
// CORRECT
const video = await prisma.video.findFirst({
  where: { id: videoId, userId: currentUser.id },
});

// NEVER
const video = await prisma.video.findFirst({
  where: { id: videoId },
});
```

### Role Model (MVP)

Single role: `user`. Admin role deferred to future phase.

---

## OAuth Token Security

### YouTube Refresh Tokens

```
Storage:  AES-256-GCM encrypted in PostgreSQL
Key:      TOKEN_ENCRYPTION_KEY env var (32 bytes, hex-encoded)
IV:       Random 12 bytes per encryption, stored alongside ciphertext
Format:   { iv: hex, ciphertext: hex, authTag: hex }
```

### Token Lifecycle

| Event | Action |
|-------|--------|
| Connect YouTube | Store encrypted refresh token |
| API call | Decrypt access token, use, discard from memory |
| Token expired | Refresh using encrypted refresh token |
| Refresh fails | Mark account disconnected, notify user |
| Disconnect | Delete tokens from database |
| User deleted | Cascade delete all tokens |

### Never Expose

- OAuth client secrets
- Refresh tokens (encrypted or decrypted)
- Access tokens
- AI provider API keys
- Encryption keys
- Database credentials
- S3 secret keys

---

## Input Validation

### Request Validation

- All API inputs validated with **Zod** schemas
- Reject unknown fields (`strict()` mode)
- String length limits enforced
- Email format validation
- UUID format validation for IDs

### File Upload Validation

| Check | Rule |
|-------|------|
| Video MIME | `video/mp4`, `video/quicktime`, `video/x-msvideo`, `video/webm` |
| Video size | Max 256 GB (YouTube limit) |
| Thumbnail MIME | `image/jpeg`, `image/png`, `image/gif` |
| Thumbnail size | Max 2 MB |
| Source image MIME | `image/jpeg`, `image/png`, `image/webp` |
| Source image size | Max 10 MB |

Validation occurs at:
1. Presigned URL request (server validates intent)
2. Upload completion (server verifies S3 object metadata)

---

## Rate Limiting

Implemented via `@fastify/rate-limit` with Redis store:

| Endpoint | Limit | Window |
|----------|-------|--------|
| `POST /auth/login` | 10 | 1 minute (per IP) |
| `POST /auth/register` | 5 | 1 minute (per IP) |
| `POST /auth/forgot-password` | 3 | 1 hour (per IP) |
| AI endpoints | 20 | 1 hour (per user) |
| Upload URL | 30 | 1 hour (per user) |
| Research | 10 | 1 hour (per user) |
| All other API | 100 | 1 minute (per user) |

---

## HTTP Security Headers

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

## CSRF Protection

- Session-based auth uses `SameSite=Lax` cookies (default CSRF protection)
- State parameter in OAuth flows
- For future API token auth: require `X-CSRF-Token` header

---

## CORS

```typescript
{
  origin: process.env.FRONTEND_URL, // e.g. http://localhost:5173
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}
```

---

## Audit Logging

All security-relevant actions logged to `audit_logs`:

| Action | Logged Data |
|--------|------------|
| `auth.login` | user_id, IP, user_agent, method (email/google) |
| `auth.login_failed` | email (hashed), IP, reason |
| `auth.logout` | user_id, IP |
| `auth.password_reset` | user_id, IP |
| `google_account.connect` | user_id, google_email |
| `google_account.disconnect` | user_id, google_account_id |
| `video.publish` | user_id, video_id, visibility |
| `video.delete` | user_id, video_id |

Audit logs are append-only. No user can delete or modify audit records.

---

## Secrets Management

### Development

- `.env` files (gitignored)
- `.env.example` committed with placeholder values

### Production

- Environment variables injected by deployment platform
- No secrets in Docker images or source code
- Rotate `TOKEN_ENCRYPTION_KEY` with re-encryption migration plan

### Required Secrets

```
DATABASE_URL
REDIS_URL
SESSION_SECRET
TOKEN_ENCRYPTION_KEY
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
OPENAI_API_KEY
S3_ACCESS_KEY
S3_SECRET_KEY
S3_BUCKET
S3_ENDPOINT
```

---

## Data Privacy

- Users can delete their account and all associated data
- Account deletion cascades: videos, thumbnails, research, tokens, sessions
- S3 objects deleted on account/video deletion
- No third-party analytics in MVP
- GDPR considerations documented for future compliance phase

---

## Dependency Security

- `pnpm audit` in CI pipeline
- Dependabot or Renovate for automated updates
- Pin major versions, allow patch updates
- Review security advisories before merging dependency updates

---

## Security Checklist (Pre-Production)

- [ ] All secrets in environment variables
- [ ] HTTPS enforced in production
- [ ] Rate limiting active
- [ ] Input validation on all endpoints
- [ ] OAuth tokens encrypted
- [ ] CORS restricted to frontend domain
- [ ] Security headers configured
- [ ] Audit logging enabled
- [ ] File upload validation active
- [ ] Tenant isolation verified in all queries
- [ ] No secrets in client-side bundle
- [ ] Dependency audit clean
- [ ] Error messages don't leak internal details
