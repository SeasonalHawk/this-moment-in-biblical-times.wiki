# Releases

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
