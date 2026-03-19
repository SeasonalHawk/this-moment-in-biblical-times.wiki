# Developer Guide

## Setup

```bash
git clone https://github.com/SeasonalHawk/this-moment-in-biblical-times.git
cd this-moment-in-biblical-times
pnpm install
```

Create `.env.local`:

```env
ANTHROPIC_API_KEY=your-key
ELEVENLABS_API_KEY=your-key
BIBLE_VERSION=NABRE
```

```bash
pnpm dev              # Development server
pnpm test             # Run 277 tests
pnpm build            # Production build
pnpm lint             # ESLint
pnpm generate-story   # Pre-generate a single story
pnpm generate-all     # Pre-generate all stories
```

## Bible Version Configuration

The app supports a two-tier config pattern for Bible version:

1. **localStorage** (per-device) — set via Settings page, overrides env
2. **Environment variable** (`BIBLE_VERSION`) — deployment default
3. **Hardcoded fallback** — `NABRE` if nothing else is set

This makes the app **clone-ready**: fork the repo, change `BIBLE_VERSION=NIV` in `.env`, and the entire app switches translation.

### Supported Versions

`NABRE`, `NIV`, `KJV`, `ESV`, `NLT`, `NKJV`

### How It Works

```typescript
// src/lib/settings.ts
getBibleVersion() → localStorage → env → 'NABRE'
setBibleVersion(version) → saves to localStorage
getFollowAlong() → localStorage → true (default)
setFollowAlong(enabled) → saves to localStorage
```

The version is injected into the AI system prompt via `buildSystemPrompt(bibleVersion)` so Claude uses the correct translation style.

## Story Catalog

`src/lib/bibleStories.ts` contains 71 Bible stories with metadata:

```typescript
interface BibleStory {
  id: string;           // URL-safe slug
  title: string;        // Display title
  testament: 'Old Testament' | 'New Testament';
  category: StoryCategory;
  themes: StoryTheme[];
  scriptureRef: string; // e.g., "1 Samuel 17:1-54"
  teaser: string;       // One-line hook
}
```

### Categories (6)
- **Holiday Stories** (16) — Liturgical calendar: Advent → Christmas → Epiphany → Lent → Holy Week → Easter → Ascension → Pentecost
- **Old Testament Adventures** (10)
- **New Testament Stories** (6)
- **Parables & Teachings** (9)
- **Heroes of Faith** (14)
- **Miracles & Wonders** (16)

### Themes (12)
Courage, Kindness, Faith, Forgiveness, Obedience, Love, Hope, Patience, Wisdom, Trust, Gratitude, Perseverance

## Pre-Built Story System

Stories can be pre-generated as static files for instant playback (zero API cost per play).

### Generating Stories

```bash
pnpm generate-story birth-of-jesus   # Generate one story
pnpm generate-all                     # Generate all stories (skips existing)
```

Each story generates three files in `public/stories/{storyId}/`:
- `story.json` — Story text + metadata (title, theme, scriptureRef, verseText, moral)
- `audio.mp3` — Narrated audio from ElevenLabs
- `alignment.json` — Character-level timing data for follow-along highlighting

### How It Works at Runtime

1. User taps "Read to Me"
2. `loadPreBuiltStory(storyId)` fetches the three static files in parallel
3. If all three exist → instant playback (no loading spinner)
4. If any file is missing → falls back to on-demand `/api/pipeline`

## Follow-Along Highlighting

Words highlight in sync with narration using character-level alignment from ElevenLabs.

### Data Pipeline

```
ElevenLabs /with-timestamps → CharacterAlignment
  → mapCharacterAlignmentToWords() → WordTiming[]
  → useWordHighlight hook (requestAnimationFrame @ 60Hz)
  → HighlightedText component (active word gets amber glow)
```

### Key Types

```typescript
// src/lib/alignment.ts
interface CharacterAlignment {
  characters: string[];
  character_start_times_seconds: number[];
  character_end_times_seconds: number[];
}

interface WordTiming {
  word: string;
  wordIndex: number;
  startTime: number;
  endTime: number;
}
```

### Settings

Follow-along is enabled by default. Users can toggle it in Settings. The preference persists in localStorage.

## Progress Tracking

`src/lib/storyProgress.ts` uses localStorage:

- `markStoryHeard(storyId)` — records a story as heard with timestamp
- `getStoriesHeardCount()` — count for progress bar
- `getHeardStoryIds()` — Set for read/unread styling
- `getTonightsStory()` — deterministic daily rotation (cycles sequentially, wraps at 71)

## Component Reference

### TonightStoryCard
Hero card on the lamp home screen. Shows title, theme badges, teaser, scripture ref, and a big "Read to Me" button.

### StoryPlayer
Main content display. Wraps story in a Collapsible with:
- Story text with follow-along highlighting (HighlightedText component)
- Moral/takeaway box
- Audio controls (Play/Pause, Replay, Music toggle)
- Goodnight card (shown when narration ends)
- Footer citation (scripture ref + verse text — parent-facing)
- Close button uses `div[role="button"]` to avoid nested `<button>` hydration errors

### HighlightedText
Renders story text word-by-word in `<span>` elements. Active word gets `bg-amber-300/40` highlight. Auto-scrolls active word into view. Renders plain text when disabled (zero overhead).

### Bookshelf
Category-organized grid of BookSpines. Horizontal scroll per category. Holiday Stories renders as the first row. "Surprise Me" random story button at bottom.

### Settings
Parent-facing page with:
- Bible version dropdown (NABRE, NIV, KJV, ESV, NLT, NKJV)
- Follow Along toggle (highlight words as story is read aloud)

## AI Prompt Architecture

The system prompt (`src/lib/prompts.ts`) instructs Claude:
- Warm, gentle bedtime storyteller voice
- 2nd-person present tense ("You walk along the dusty road...")
- 150-250 words, age-appropriate for 6-12
- Opens with sensory detail, NOT "Long ago..."
- Returns structured data via `publish_bible_story` tool
- Tool output: `{ story, title, theme, scriptureReference, verseText, moral }`

## TTS Configuration

| Setting | Value |
|---------|-------|
| Voice | Moonlit narrator (ID: `oTQK6KgOJHp8UGGZjwUu`) — warm bedtime voice |
| Model | `eleven_flash_v2_5` (fastest English model) |
| Stability | 0.6 |
| Similarity boost | 0.7 |
| Style | 0.1 |
| Alignment | `/with-timestamps` endpoint for character-level timing |
