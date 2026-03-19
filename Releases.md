# Releases

## v2.1.0 — Follow-Along, Pre-Built Stories & Audio Overhaul

**Date:** March 2026

### What Changed

**New Features:**
- **Follow-along word highlighting** — karaoke-style amber glow tracks the currently-spoken word during narration, using character-level alignment from ElevenLabs `/with-timestamps`
- **Pre-built static story framework** — generation scripts pre-generate audio + alignment + story text as static files; app checks for pre-built assets first and falls back to on-demand pipeline
- **Holiday Stories category** — 16 stories following the liturgical calendar (Advent → Pentecost), displayed as the first bookshelf row
- **Follow Along setting** — toggleable in Settings (on by default)
- **Story catalog expanded** to 71 stories across 6 categories

**Audio Overhaul:**
- Switched to **Moonlit narrator** voice (warm bedtime voice, ID: `oTQK6KgOJHp8UGGZjwUu`)
- Replaced 3 old background tracks with **Moonlit Storytime Lullaby**
- Added `playBlob()` method to useTextToSpeech for static audio playback

**Architecture Changes:**
- New: `alignment.ts` (character-to-word timing mapper)
- New: `staticStory.ts` (pre-built story loader)
- New: `HighlightedText.tsx` (word-level highlighting component)
- New: `useWordHighlight.ts` (audio sync → word index at 60Hz)
- New: `scripts/generate-story.ts`, `scripts/generate-all.ts` (pre-generation CLI tools)
- Modified: `page.tsx` (pre-built check before pipeline), `Settings.tsx` (follow-along toggle)
- Modified: `pipeline/route.ts` (alignment data in audio response)
- Fixed: StoryPlayer close button uses `div[role="button"]` to avoid nested `<button>` hydration error

**Tests:**
- 277 tests across 17 files (was 245 across 14)
- New test files: `alignment.test.ts`, `HighlightedText.test.tsx`, `useWordHighlight.test.ts`

---

## v2.0.0 — Bible Bedtime Stories (Major Redesign)

**Date:** March 2026

Complete pivot from "strange history calendar" to Bible bedtime stories for children ages 6-12.

### What Changed

**New Features:**
- Storybook Lamp home screen with Tonight's Story
- 65-story Bible catalog across 5 categories
- Bookshelf browse view with category organization
- Bible version configuration (NABRE, NIV, KJV, ESV, NLT, NKJV)
- In-app Settings page (parent-facing)
- Scripture footer citations with actual verse text
- Goodnight card with blessing at story end
- Progress tracking (stories heard / total)
- Story rotation (different story each day)
- "Surprise Me" random story feature

**Architecture Changes:**
- `CalendarPicker.tsx` → deleted (replaced by TonightStoryCard + Bookshelf)
- `StoryCard.tsx` → `StoryPlayer.tsx` (simplified for bedtime flow)
- `genres.ts` → `bibleStories.ts` (65 stories with metadata)
- `useHistoryStory.ts` → `useBibleStory.ts`
- `prompts.ts` → complete rewrite (Bible storytelling + version injection)
- `validation.ts` → storyId/bibleVersion validation (was month/day)
- New: `settings.ts`, `storyProgress.ts`, `Settings.tsx`, `Bookshelf.tsx`, `BookSpine.tsx`, `BookPreview.tsx`, `TonightStoryCard.tsx`, `ProgressTracker.tsx`

**Visual Theme:**
- Color palette: indigo-950 background, amber accents, cream text
- Typography: serif titles (Georgia), larger sizes for young readers

**Dependencies:**
- Removed: `react-day-picker`, `date-fns`
- Package name: `this-moment-in-biblical-times`

**Tests:**
- 242 tests across 14 files (rewritten from 234)
- New test files: `bibleStories.test.ts`, `StoryPlayer.test.tsx`
- Deleted: `StoryCard.test.tsx`, `genres.test.ts`

---

## v1.x — This Moment in Strange History (Original)

Calendar-based "strange history" storytelling with AI narration. Pick a date, get a historical vignette with voice narration.
