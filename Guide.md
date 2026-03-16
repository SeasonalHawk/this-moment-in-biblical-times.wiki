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
pnpm dev          # Development server
pnpm test         # Run 242 tests
pnpm build        # Production build
pnpm lint         # ESLint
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
```

The version is injected into the AI system prompt via `buildSystemPrompt(bibleVersion)` so Claude uses the correct translation style.

## Story Catalog

`src/lib/bibleStories.ts` contains 65 Bible stories with metadata:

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

### Categories
- Old Testament Adventures
- New Testament Stories
- Parables & Teachings
- Heroes of Faith
- Miracles & Wonders

## Progress Tracking

`src/lib/storyProgress.ts` uses localStorage:

- `markStoryHeard(storyId)` — records a story as heard with timestamp
- `getStoriesHeardCount()` — count for progress bar
- `getHeardStoryIds()` — Set for read/unread styling
- `getTonightsStory()` — deterministic daily rotation (date-based hash)

## Component Reference

### TonightStoryCard
Hero card on the lamp home screen. Shows title, theme badges, teaser, scripture ref, and a big "Read to Me" button.

### StoryPlayer
Main content display. Wraps story in a Collapsible with:
- Story text (2nd-person bedtime retelling)
- Moral/takeaway box
- Audio controls (Play/Pause, Replay, Music toggle)
- Goodnight card (shown when narration ends)
- Footer citation (scripture ref + verse text — parent-facing)

### Bookshelf
Category-organized grid of BookSpines. Horizontal scroll per category. "Surprise Me" random story button at bottom.

### Settings
Parent-facing page with Bible version dropdown. Accessible via gear icon on home screen.

## AI Prompt Architecture

The system prompt (`src/lib/prompts.ts`) instructs Claude:
- Warm, gentle bedtime storyteller voice
- 2nd-person present tense ("You walk along the dusty road...")
- 150-250 words, age-appropriate for 6-12
- Opens with sensory detail, NOT "Long ago..."
- Returns structured data via `publish_bible_story` tool
- Tool output: `{ story, title, theme, scriptureReference, verseText, moral }`
