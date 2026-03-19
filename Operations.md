# Operations

## API Costs

### On-Demand Generation (per story play)

| Service | Model | Pricing | Typical Cost |
|---------|-------|---------|-------------|
| Anthropic Claude | Haiku 4.5 | $1.00/1M input, $5.00/1M output | ~$0.003/story |
| ElevenLabs | Flash v2.5 | ~$0.11/1K chars | ~$0.142/story |
| **Total per play** | | | **~$0.145** |

TTS dominates at 98% of the cost. Claude generation is negligible.

### Pre-Built Stories (recommended)

Pre-generate all stories once for **~$10.29 total**, then serve as static files with **$0.00 per play**.

```bash
pnpm generate-story birth-of-jesus   # One story (~$0.15)
pnpm generate-all                     # All 71 stories (~$10.29)
```

See [Guide > Pre-Built Story System](Guide#pre-built-story-system) for details.

### Cost Calculation Utilities

`src/lib/costs.ts` provides:

```typescript
const CLAUDE_INPUT_COST_PER_TOKEN = 1.0 / 1_000_000;   // $1.00 / 1M
const CLAUDE_OUTPUT_COST_PER_TOKEN = 5.0 / 1_000_000;  // $5.00 / 1M
const ELEVENLABS_COST_PER_CHAR = 0.00011;              // $0.11 / 1K chars

calculateCost({ inputTokens, outputTokens, ttsCharacters }) → number
formatCost(dollars) → string  // "~$0.12" or "<$0.01"
```

## Rate Limiting

IP-based rate limiting via `src/lib/rateLimit.ts`:

| Setting | Default | Env Variable |
|---------|---------|-------------|
| Max requests per window | 10 | `RATE_LIMIT_MAX` |
| Window duration | 60s | `RATE_LIMIT_WINDOW_MS` |
| Sweep interval | 5 min | (hardcoded) |

## Bible Version Configuration

### Environment Variable

```env
BIBLE_VERSION=NABRE
```

Supported: `NABRE`, `NIV`, `KJV`, `ESV`, `NLT`, `NKJV`

### Per-Device Override

Users can change the Bible version and follow-along preference via the in-app Settings page. These save to localStorage and override env defaults for that device.

## localStorage Schema

| Key | Type | Description |
|-----|------|-------------|
| `storiesHeard` | `Record<string, number>` | Map of storyId → timestamp when heard |
| `bibleVersion` | `string` | User's Bible version preference |
| `followAlong` | `string` | "true" or "false" — word highlighting preference |
| `tonight-index` | `string` | Current story index in daily rotation |
| `tonight-date` | `string` | ISO date of last rotation |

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

Pre-built stories in `public/stories/` are served as static assets by Vercel at zero cost.
