# AI Architecture

> **Status:** Source of Truth — Phase 0  
> **Last updated:** 2026-08-10

---

## Design Principles

1. **Provider abstraction** — Application code never calls AI providers directly.
2. **Replaceable providers** — Swap OpenAI for Anthropic, Gemini, or local models without changing business logic.
3. **Structured output** — All AI responses parsed into typed objects, never raw strings in business logic.
4. **Graceful degradation** — AI failures never block manual workflows.
5. **Cost awareness** — Track token usage per request for future billing/limits.

---

## Package Structure

```
packages/ai/
├── src/
│   ├── index.ts                 # Public API
│   ├── types.ts                 # Interfaces and types
│   ├── providers/
│   │   ├── base.provider.ts     # Abstract base class
│   │   ├── openai.provider.ts   # OpenAI implementation (default)
│   │   └── mock.provider.ts     # Mock for testing
│   ├── services/
│   │   ├── title.service.ts
│   │   ├── description.service.ts
│   │   ├── tags.service.ts
│   │   ├── research.service.ts
│   │   ├── thumbnail.service.ts
│   │   └── analysis.service.ts
│   ├── prompts/
│   │   ├── titles.prompt.ts
│   │   ├── descriptions.prompt.ts
│   │   ├── tags.prompt.ts
│   │   ├── research.prompt.ts
│   │   └── thumbnails.prompt.ts
│   └── utils/
│       ├── token-counter.ts
│       └── response-parser.ts
├── package.json
└── tsconfig.json
```

---

## Core Interface

```typescript
interface AIProvider {
  generateCompletion(request: CompletionRequest): Promise<CompletionResponse>;
  generateImage(request: ImageRequest): Promise<ImageResponse>;
}

interface CompletionRequest {
  systemPrompt: string;
  userPrompt: string;
  temperature?: number;
  maxTokens?: number;
  responseFormat?: 'text' | 'json';
}

interface CompletionResponse {
  content: string;
  usage: { promptTokens: number; completionTokens: number };
  model: string;
  provider: string;
}

interface ImageRequest {
  prompt: string;
  sourceImages?: Buffer[];
  size?: '1024x576' | '1280x720';
  count?: number;
  style?: string;
}

interface ImageResponse {
  images: Array<{ buffer: Buffer; mimeType: string }>;
  usage: { images: number };
  provider: string;
}
```

---

## Service Interfaces

### TitleService

```typescript
interface TitleService {
  generateTitles(input: TitleGenerationInput): Promise<TitleGenerationResult>;
  scoreTitle(input: TitleScoreInput): Promise<TitleScoreResult>;
}

interface TitleGenerationInput {
  topic: string;
  roughTitle?: string;
  keywords?: string[];
  additionalContext?: string;
  count?: number; // default 5
}

interface TitleGenerationResult {
  titles: string[];
  usage: TokenUsage;
}
```

### DescriptionService

```typescript
interface DescriptionService {
  generateDescription(input: DescriptionGenerationInput): Promise<DescriptionGenerationResult>;
}

type DescriptionStyle = 'SHORT' | 'SEO_OPTIMIZED' | 'DETAILED' | 'STORYTELLING';

interface DescriptionGenerationInput {
  title: string;
  topic: string;
  keywords?: string[];
  style: DescriptionStyle;
  includeChapters?: boolean;
  includeHashtags?: boolean;
  includeCta?: boolean;
  includeSocialLinks?: boolean;
  transcript?: string;
  additionalContext?: string;
}
```

### TagsService

```typescript
interface TagsService {
  generateTags(input: TagGenerationInput): Promise<TagGenerationResult>;
}

interface TagGenerationInput {
  title: string;
  topic: string;
  description?: string;
  keywords?: string[];
  maxTags?: number; // default 15, YouTube limit ~500 chars total
}
```

### ResearchService

```typescript
interface ResearchService {
  researchTopic(input: ResearchInput): Promise<ResearchResult>;
  generateContentIdeas(input: ContentIdeasInput): Promise<ContentIdeasResult>;
}

interface ResearchInput {
  topic: string;
  additionalContext?: string;
}

interface ResearchResult {
  relatedTopics: string[];
  contentIdeas: string[];
  keywords: string[];
  searchIntent: string;
  questions: string[];
  contentGaps: string[];
  suggestedTitles: string[];
  suggestedDescriptions: string[];
  suggestedTags: string[];
  suggestedAngles: string[];
}
```

### ThumbnailService

```typescript
interface ThumbnailService {
  generateThumbnail(input: ThumbnailGenerationInput): Promise<ThumbnailGenerationResult>;
  analyzeThumbnail(input: ThumbnailAnalysisInput): Promise<ThumbnailAnalysisResult>;
}

type ThumbnailStyle = 'HIGH_CTR' | 'CINEMATIC' | 'TRAVEL' | 'TECH' | 'VLOG' | 'MINIMAL';

interface ThumbnailGenerationInput {
  sourceImages: Buffer[];
  style: ThumbnailStyle;
  customText?: string;
  title?: string;
  count?: number; // default 4
}
```

### AnalysisService (Future)

```typescript
interface AnalysisService {
  analyzeVideo(input: VideoAnalysisInput): Promise<VideoAnalysisResult>;
  scoreTitle(input: TitleScoreInput): Promise<TitleScoreResult>;
  analyzeThumbnail(input: ThumbnailAnalysisInput): Promise<ThumbnailAnalysisResult>;
}
```

---

## Provider Configuration

```typescript
// Environment-based provider selection
const aiConfig = {
  provider: process.env.AI_PROVIDER || 'openai',       // openai | anthropic | mock
  imageProvider: process.env.IMAGE_AI_PROVIDER || 'openai', // openai | stability | mock
  openai: {
    apiKey: process.env.OPENAI_API_KEY,
    model: process.env.OPENAI_MODEL || 'gpt-4o',
    imageModel: process.env.OPENAI_IMAGE_MODEL || 'dall-e-3',
  },
};
```

Factory pattern for provider instantiation:

```typescript
function createAIProvider(config: AIConfig): AIProvider {
  switch (config.provider) {
    case 'openai': return new OpenAIProvider(config.openai);
    case 'mock': return new MockProvider();
    default: throw new Error(`Unknown AI provider: ${config.provider}`);
  }
}
```

---

## Prompt Engineering Guidelines

1. **System prompts** define role and output format.
2. **User prompts** include all contextual data.
3. All generation prompts request **JSON output** for structured parsing.
4. Prompts stored in dedicated files, not inline in services.
5. Version prompts with comments; changes tracked in git.

### Example: Title Generation Prompt

```
System: You are a YouTube title optimization expert. Generate click-worthy,
SEO-friendly titles. Return JSON: { "titles": ["title1", "title2", ...] }

User: Generate {count} YouTube title suggestions for:
Topic: {topic}
Keywords: {keywords}
Context: {additionalContext}
Rough title idea: {roughTitle}

Requirements:
- 50-70 characters ideal length
- Include primary keyword naturally
- Create curiosity without clickbait
- Vary styles (question, comparison, personal experience)
```

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Provider timeout (30s) | Retry once, then return error to user |
| Rate limit from provider | Queue job with backoff |
| Invalid JSON response | Retry with stricter prompt, then fail |
| Content policy violation | Return user-friendly message |
| Provider unavailable | Return error; user can proceed manually |

---

## Token Usage Tracking

Every AI call logs:

```typescript
interface AIUsageLog {
  userId: string;
  service: string;        // 'titles' | 'descriptions' | 'tags' | 'research' | 'thumbnails'
  provider: string;
  model: string;
  promptTokens: number;
  completionTokens: number;
  latencyMs: number;
  success: boolean;
}
```

Stored in audit_logs or dedicated ai_usage_logs table (future).

---

## Testing Strategy

| Layer | Approach |
|-------|----------|
| Unit tests | MockProvider returns deterministic responses |
| Integration tests | MockProvider in test environment |
| Prompt tests | Snapshot tests for prompt templates |
| E2E tests | MockProvider; no real API calls in CI |

Never call real AI APIs in automated tests.

---

## Future Enhancements

- Provider fallback chain (OpenAI → Anthropic → local)
- Response caching for identical inputs
- Fine-tuned models for title/description
- A/B testing of prompt variants
- User feedback loop (thumbs up/down on suggestions)
- Cost budgeting per user/plan
