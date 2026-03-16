# Operations

## API Costs

Each story generation incurs two API costs:

| Service | Model | Pricing | Typical Cost |
|---------|-------|---------|-------------|
| Anthropic Claude | Haiku 4.5 | $0.80/1M input, $4/1M output | ~$0.002/story |
| ElevenLabs | Flash v2.5 | Per character | ~$0.01/story |

Estimated cost per story: **~$0.012**

## Rate Limiting

IP-based rate limiting via `src/lib/rateLimit.ts`:

| Setting | Default | Env Variable |
|---------|---------|-------------|
| Max requests per window | 10 | `RATE_LIMIT_MAX` |
| Window duration | 60s | `RATE_LIMIT_WINDOW_MS` |

## Bible Version Configuration

### Environment Variable

```env
BIBLE_VERSION=NABRE
```

Supported: `NABRE`, `NIV`, `KJV`, `ESV`, `NLT`, `NKJV`

### Per-Device Override

Users can change the Bible version via the in-app Settings page. This saves to localStorage and overrides the env default for that device.

## localStorage Schema

| Key | Type | Description |
|-----|------|-------------|
| `storiesHeard` | `Record<string, number>` | Map of storyId → timestamp when heard |
| `bibleVersion` | `string` | User's Bible version preference |

## Security

- API keys are server-side only (never sent to client)
- Rate limiting per IP
- Input validation on all API routes
- No user authentication (stateless app)
- No database — all persistence is localStorage

## Deployment

Deploy to Vercel:

1. Connect GitHub repo
2. Set environment variables: `ANTHROPIC_API_KEY`, `ELEVENLABS_API_KEY`, `BIBLE_VERSION`
3. Deploy

The app uses Next.js App Router with static + dynamic routes:
- `/` — Static (prerendered)
- `/api/*` — Dynamic (server-rendered on demand)
