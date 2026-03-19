# Architecture

## File Map

### Pages & API Routes (`src/app/`)

| File | Purpose |
|------|---------|
| `page.tsx` | Storybook Lamp home screen — orchestrates views (lamp, bookshelf, settings), pre-built check, pipeline, audio, follow-along |
| `layout.tsx` | Root layout with metadata, fonts, OG tags |
| `globals.css` | Tailwind config, color tokens (indigo/amber/cream), animations |
| `api/pipeline/route.ts` | Unified streaming pipeline: Claude story generation + ElevenLabs TTS with alignment → NDJSON |
| `api/history/route.ts` | Standalone story generation endpoint |
| `api/tts/route.ts` | Standalone TTS endpoint |

### Components (`src/components/`)

| File | Purpose |
|------|---------|
| `TonightStoryCard.tsx` | Hero card for tonight's curated story with "Read to Me" CTA |
| `StoryPlayer.tsx` | Story display with audio controls, follow-along text, moral, scripture footer, Goodnight card |
| `HighlightedText.tsx` | Word-level karaoke highlighting — renders each word in a `<span>`, active word gets amber glow |
| `Bookshelf.tsx` | Category shelf layout with horizontal scrollable BookSpines |
| `BookSpine.tsx` | Individual book card on shelf (read/unread glow states) |
| `BookPreview.tsx` | Slide-up preview overlay with story details + "Read to Me" |
| `Settings.tsx` | Parent-facing settings page with Bible version dropdown + Follow Along toggle |
| `ProgressTracker.tsx` | Progress bar (stories heard / total) |
| `LoadingState.tsx` | Multi-phase loading display with timing |
| `Collapsible.tsx` | Generic expand/collapse accordion |

### Hooks (`src/hooks/`)

| File | Purpose |
|------|---------|
| `useBibleStory.ts` | Bible story state management (story, metadata, loading, error) |
| `useTextToSpeech.ts` | TTS audio lifecycle (play, pause, replay, playBlob, cleanup) |
| `useBackgroundMusic.ts` | Background music (Moonlit Storytime Lullaby) with fade-in/fade-out |
| `useWordHighlight.ts` | Follow-along engine — syncs `audio.currentTime` to word index at 60Hz via requestAnimationFrame |

### Libraries (`src/lib/`)

| File | Purpose |
|------|---------|
| `bibleStories.ts` | 71-story catalog with metadata (themes, categories, scripture refs) |
| `alignment.ts` | Character-to-word timing mapper — converts ElevenLabs character alignment to word-level timings |
| `staticStory.ts` | Pre-built story loader — fetches story.json + audio.mp3 + alignment.json from `/stories/{storyId}/` |
| `storyProgress.ts` | localStorage progress tracking + tonight's story rotation |
| `settings.ts` | Bible version + follow-along resolution (localStorage → env → fallback) |
| `prompts.ts` | System prompt builder with Bible version injection + tool schema |
| `validation.ts` | Request validation for storyId/bibleVersion |
| `loadingMessages.ts` | Bedtime-themed loading messages |
| `costs.ts` | API cost calculation utilities |
| `rateLimit.ts` | IP-based rate limiting |

### Scripts (`scripts/`)

| File | Purpose |
|------|---------|
| `generate-story.ts` | Pre-generate one story: Claude text + ElevenLabs audio + alignment → static files |
| `generate-all.ts` | Batch pre-generate all stories (skips already-generated) |

### Static Assets (`public/`)

| Path | Purpose |
|------|---------|
| `audio/moonlit-storytime-lullaby.mp3` | Background music (calming bedtime lullaby) |
| `stories/{storyId}/story.json` | Pre-built story text + metadata |
| `stories/{storyId}/audio.mp3` | Pre-built narrated audio |
| `stories/{storyId}/alignment.json` | Pre-built character-level timing data |

## Data Flow

```
User taps "Read to Me"
  │
  ├─ Check: does /stories/{storyId}/story.json exist?
  │   ├─ YES → Load story.json + audio.mp3 + alignment.json (instant playback)
  │   │         → Display story → Play audio → Follow-along highlighting
  │   │
  │   └─ NO  → POST /api/pipeline { storyId, bibleVersion }
  │             → Claude generates story (tool use: publish_bible_story)
  │             → NDJSON line 1: { type: "story", story, title, theme, ... }
  │             → Client displays story immediately via StoryPlayer
  │             → ElevenLabs /with-timestamps generates TTS + alignment
  │             → NDJSON line 2: { type: "audio", audio: "<base64>", alignment: {...} }
  │             → Client decodes, maps alignment to words, plays narration
  │
  └─ Both paths → Background music fades in → Follow-along highlights words
                 → Story ends → Goodnight card + music fade-out
```

## Follow-Along Highlighting Flow

```
ElevenLabs /with-timestamps
  → CharacterAlignment { characters[], start_times[], end_times[] }
  → mapCharacterAlignmentToWords() → WordTiming[] { word, startTime, endTime }
  → useWordHighlight hook: requestAnimationFrame @ 60Hz
  → Reads audio.currentTime → binary search → currentWordIndex
  → HighlightedText: renders word spans, active word gets bg-amber-300/40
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
| Follow-along | `localStorage('followAlong')` | Per-device, persistent |
| Tonight's story | Deterministic daily rotation | Session |
| Story content | React state (useBibleStory) | Session |
| Audio | React refs (useTextToSpeech) | Session |
| Word timings | React state (WordTiming[]) | Session |
