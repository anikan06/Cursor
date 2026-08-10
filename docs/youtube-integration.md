# YouTube Integration

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10  
> **API:** YouTube Data API v3  
> **Package:** `packages/youtube`

---

## Overview

YouTube integration is handled entirely server-side via the `packages/youtube` package. The frontend never makes direct YouTube API calls.

Two distinct OAuth flows:

| Flow | Purpose | Scopes |
|------|---------|--------|
| **App Login** | Authenticate user into our platform | `openid`, `email`, `profile` |
| **YouTube Connect** | Authorize YouTube operations | `youtube.upload`, `youtube`, `youtube.force-ssl` |

---

## OAuth Flows

### Application Login (Google Sign-In)

```
Browser → GET /api/v1/auth/google
       → Redirect to Google (openid, email, profile)
       → GET /api/v1/auth/google/callback
       → Create/find user by google_id
       → Set session cookie
       → Redirect to /dashboard
```

### YouTube Authorization

```
Browser → GET /api/v1/google-accounts/connect
       → Redirect to Google (youtube scopes)
       → GET /api/v1/google-accounts/callback
       → Exchange code for tokens (server-side)
       → Encrypt and store refresh_token
       → Fetch channels via YouTube API
       → Redirect to /settings/channels
```

**Critical:** Refresh tokens are encrypted with AES-256-GCM before database storage. Access tokens are refreshed transparently by the YouTube service.

---

## Required OAuth Scopes

```
https://www.googleapis.com/auth/youtube.upload
https://www.googleapis.com/auth/youtube
https://www.googleapis.com/auth/youtube.force-ssl
```

These scopes allow:
- Uploading videos
- Managing video metadata
- Managing playlists
- Setting thumbnails
- Reading channel information

---

## Package Structure

```
packages/youtube/
├── src/
│   ├── index.ts
│   ├── types.ts
│   ├── client.ts              # Authenticated YouTube API client
│   ├── services/
│   │   ├── auth.service.ts    # Token refresh, credential management
│   │   ├── channel.service.ts # List channels, get channel info
│   │   ├── video.service.ts   # Upload, update, delete videos
│   │   ├── playlist.service.ts # List, create, manage playlists
│   │   └── thumbnail.service.ts # Set video thumbnails
│   └── utils/
│       ├── quota-tracker.ts   # Track API quota usage
│       └── error-handler.ts   # YouTube-specific error mapping
├── package.json
└── tsconfig.json
```

---

## Token Management

### Storage

```typescript
interface StoredCredentials {
  googleAccountId: string;
  accessToken: string;      // encrypted
  refreshToken: string;     // encrypted
  tokenExpiresAt: Date;
  scopes: string[];
}
```

### Refresh Flow

```typescript
async function getAuthenticatedClient(googleAccountId: string): Promise<YouTubeClient> {
  const creds = await repository.getCredentials(googleAccountId);
  
  if (isTokenExpired(creds.tokenExpiresAt)) {
    const newTokens = await refreshAccessToken(creds.refreshToken);
    await repository.updateTokens(googleAccountId, newTokens);
    return createClient(newTokens.accessToken);
  }
  
  return createClient(decrypt(creds.accessToken));
}
```

### Token Refresh Error Handling

| Error | Action |
|-------|--------|
| `invalid_grant` | Mark account as disconnected; notify user to reconnect |
| Network timeout | Retry up to 3 times with backoff |
| Rate limit | Wait and retry |

---

## Channel Operations

### List Channels

```typescript
async function listChannels(googleAccountId: string): Promise<YouTubeChannel[]> {
  const client = await getAuthenticatedClient(googleAccountId);
  const response = await client.channels.list({
    part: ['snippet', 'statistics', 'contentDetails'],
    mine: true,
  });
  return response.items.map(mapToChannel);
}
```

### Sync Channels to Database

On connect or manual sync:
1. Fetch channels from YouTube API
2. Upsert into `youtube_channels` table
3. If user has no default channel, set first as default

---

## Video Publishing

### Upload Flow

YouTube resumable upload protocol:

```
1. Create video resource (metadata only)     → videos.insert (status only)
2. Upload video bytes (resumable)            → Resumable upload session
3. Set thumbnail                             → thumbnails.set
4. Add to playlist (optional)                → playlistItems.insert
```

### Resumable Upload Implementation

```typescript
async function uploadVideo(params: UploadVideoParams): Promise<string> {
  const client = await getAuthenticatedClient(params.googleAccountId);
  
  // Step 1: Initialize resumable upload
  const uploadUrl = await client.videos.insert({
    part: ['snippet', 'status'],
    requestBody: {
      snippet: {
        title: params.title,
        description: params.description,
        tags: params.tags,
        categoryId: '22', // People & Blogs (configurable)
      },
      status: {
        privacyStatus: params.visibility,
        publishAt: params.scheduledAt?.toISOString(), // for scheduling
        selfDeclaredMadeForKids: false,
      },
    },
    media: { body: params.videoStream },
  });
  
  return uploadUrl.data.id; // YouTube video ID
}
```

### Publishing from S3

The YouTube worker:
1. Downloads video from S3 to temp storage (or streams)
2. Performs resumable upload to YouTube
3. Sets thumbnail from S3
4. Adds to playlist if specified
5. Updates video record with `youtube_video_id` and `youtube_url`

---

## Playlist Operations

### List Playlists

```typescript
async function listPlaylists(channelId: string): Promise<Playlist[]> {
  const client = await getAuthenticatedClient(googleAccountId);
  const response = await client.playlists.list({
    part: ['snippet', 'status'],
    channelId: youtubeChannelId,
    maxResults: 50,
  });
  return response.items.map(mapToPlaylist);
}
```

### Create Playlist

```typescript
async function createPlaylist(params: CreatePlaylistParams): Promise<Playlist> {
  const response = await client.playlists.insert({
    part: ['snippet', 'status'],
    requestBody: {
      snippet: { title: params.title, description: params.description },
      status: { privacyStatus: params.visibility },
    },
  });
  return mapToPlaylist(response.data);
}
```

### Add Video to Playlist

```typescript
async function addVideoToPlaylist(playlistId: string, videoId: string): Promise<void> {
  await client.playlistItems.insert({
    part: ['snippet'],
    requestBody: {
      snippet: {
        playlistId,
        resourceId: { kind: 'youtube#video', videoId },
      },
    },
  });
}
```

---

## Thumbnail Upload

```typescript
async function setThumbnail(videoId: string, imageBuffer: Buffer): Promise<void> {
  await client.thumbnails.set({
    videoId,
    media: { body: Readable.from(imageBuffer) },
  });
}
```

Requirements:
- Max 2 MB
- JPG, GIF, or PNG
- Recommended: 1280×720 (16:9)

---

## Scheduling

YouTube supports native scheduling via `status.publishAt`:

```typescript
status: {
  privacyStatus: 'private',  // Must be private for scheduling
  publishAt: '2026-08-15T14:00:00.000Z', // ISO 8601 UTC
}
```

Our platform:
1. User selects date/time + timezone
2. Convert to UTC
3. Pass `publishAt` to YouTube API
4. Store `scheduled_at` in our database
5. Video status → `SCHEDULED`

For additional reliability, a background job also checks `scheduled_at` and verifies publish status.

---

## Quota Management

YouTube Data API v3 default quota: **10,000 units/day**.

| Operation | Cost |
|-----------|------|
| videos.insert (upload) | 1,600 |
| videos.update | 50 |
| thumbnails.set | 50 |
| playlists.insert | 50 |
| playlistItems.insert | 50 |
| channels.list | 1 |
| playlists.list | 1 |

**Daily capacity estimate:** ~6 full uploads/day on default quota.

### Quota Protection

1. Track quota usage in Redis (daily counter)
2. Warn at 80% usage
3. Block non-critical operations at 95%
4. Log quota errors with user-friendly messages
5. Request quota increase for production

---

## Error Handling

| YouTube Error | User Message | Action |
|---------------|-------------|--------|
| `quotaExceeded` | "YouTube API limit reached. Try again tomorrow." | Log, notify admin |
| `uploadLimitExceeded` | "YouTube upload limit reached for this channel." | Inform user |
| `invalidCredentials` | "YouTube connection expired. Please reconnect." | Mark account inactive |
| `videoNotFound` | "Video not found on YouTube." | Log error |
| `playlistNotFound` | "Playlist no longer exists. Please select another." | Refresh playlists |
| Network timeout | "Upload failed due to network issue. Retrying..." | Retry with backoff |
| `badRequest` (thumbnail) | "Thumbnail doesn't meet YouTube requirements." | Validate before upload |

---

## Security Considerations

1. OAuth client secret stored in environment variables only
2. Refresh tokens encrypted at rest
3. Access tokens never sent to frontend
4. YouTube API calls only from backend services and workers
5. State parameter in OAuth flow prevents CSRF
6. PKCE recommended for OAuth (future enhancement)

---

## Testing

| Test Type | Approach |
|-----------|----------|
| Unit tests | Mock YouTube client responses |
| Integration tests | Use YouTube API sandbox / mock server |
| E2E tests | Mock all YouTube API calls |

Test fixtures for common responses (channels, playlists, upload success/failure).

---

## Environment Variables

```
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REDIRECT_URI=http://localhost:3001/api/v1/google-accounts/callback
GOOGLE_AUTH_REDIRECT_URI=http://localhost:3001/api/v1/auth/google/callback
YOUTUBE_API_KEY=... (for public data, optional)
TOKEN_ENCRYPTION_KEY=... (32-byte hex for AES-256)
```
