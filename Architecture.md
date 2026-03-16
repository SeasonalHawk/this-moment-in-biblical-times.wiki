# Architecture

## File Map

### Pages & API Routes (`src/app/`)

| File | Purpose |
|------|---------|
| `page.tsx` | Storybook Lamp home screen — orchestrates views (lamp, bookshelf, settings), pipeline, audio |
| `layout.tsx` | Root layout with metadata, fonts, OG tags |
| `globals.css` | Tailwind config, color tokens (indigo/amber/cream), animations |
| `api/pipeline/route.ts` | Unified streaming pipeline: Claude story generation + ElevenLabs TTS → NDJSON |
| `api/history/route.ts` | Standalone story generation endpoint |
| `api/tts/route.ts` | Standalone TTS endpoint |

### Components (`src/components/`)

| File | Purpose |
|------|---------|
| `TonightStoryCard.tsx` | Hero card for tonight's curated story with "Read to Me" CTA |
| `StoryPlayer.tsx` | Story display with audio controls, moral, scripture footer, Goodnight card |
| `Bookshelf.tsx` | Category shelf layout with horizontal scrollable BookSpines |
| `BookSpine.tsx` | Individual book card on shelf (read/unread glow states) |
| `BookPreview.tsx` | Slide-up preview overlay with story details + "Read to Me" |
| `Settings.tsx` | Parent-facing settings page with Bible version dropdown |
| `ProgressTracker.tsx` | Progress bar (stories heard / total) |
| `LoadingState.tsx` | Multi-phase loading display with timing |
| `Collapsible.tsx` | Generic expand/collapse accordion |

### Hooks (`src/hooks/`)

| File | Purpose |
|------|---------|
| `useBibleStory.ts` | Bible story state management (story, metadata, loading, error) |
| `useTextToSpeech.ts` | TTS audio lifecycle (play, pause, replay, cleanup) |
| `useBackgroundMusic.ts` | Background music with fade-in/fade-out |

### Libraries (`src/lib/`)

| File | Purpose |
|------|---------|
| `bibleStories.ts` | 65-story catalog with metadata (themes, categories, scripture refs) |
| `storyProgress.ts` | localStorage progress tracking + tonight's story rotation |
| `settings.ts` | Bible version resolution (localStorage → env → NABRE fallback) |
| `prompts.ts` | System prompt builder with Bible version injection + tool schema |
| `validation.ts` | Request validation for storyId/bibleVersion |
| `loadingMessages.ts` | Bedtime-themed loading messages |
| `costs.ts` | API cost calculation utilities |
| `rateLimit.ts` | IP-based rate limiting |

## Data Flow

```
Home (Storybook Lamp)
  → TonightStoryCard shows tonight's story
  → User taps "Read to Me"
  → POST /api/pipeline { storyId, bibleVersion }
  → Claude generates story (tool use: publish_bible_story)
  → NDJSON line 1: { type: "story", story, title, theme, scriptureReference, verseText, moral }
  → Client displays story immediately via StoryPlayer
  → ElevenLabs generates TTS audio
  → NDJSON line 2: { type: "audio", audio: "<base64>" }
  → Client decodes and plays narration
  → Background music fades in on playback start
  → Story ends → Goodnight card + music fade-out
```

## Bible Version Resolution

```
getBibleVersion()
  → Check localStorage('bibleVersion')
  → If set and valid → return it
  → Check process.env.BIBLE_VERSION
  → If set and valid → return it
  → Fallback → 'NABRE'
```

## State Management

All state is client-side:

| Data | Storage | Scope |
|------|---------|-------|
| Stories heard | `localStorage('storiesHeard')` | Per-device, persistent |
| Bible version | `localStorage('bibleVersion')` | Per-device, persistent |
| Tonight's story | Deterministic daily rotation | Session |
| Story content | React state (useBibleStory) | Session |
| Audio | React refs (useTextToSpeech) | Session |
