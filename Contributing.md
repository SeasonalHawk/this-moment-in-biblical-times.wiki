# Contributing

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/this-moment-in-biblical-times.git`
3. Install: `pnpm install`
4. Create `.env.local` with your API keys
5. Run dev server: `pnpm dev`
6. Run tests: `pnpm test`

## Branch Model

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready code |
| `dev` | Integration branch |
| `prod` | Production deployment |
| `feature/*` | New features |
| `fix/*` | Bug fixes |

Flow: `feature/*` → `dev` → `main` → `prod`

## Conventions

### Package Manager
**pnpm only.** Do not use npm or yarn.

### Commits
Use conventional commit format:
- `feat: add new story to catalog`
- `fix: resolve audio playback on Safari`
- `docs: update wiki architecture page`
- `test: add StoryPlayer rendering tests`

### Components
- Client components use `'use client'` directive
- Props interfaces defined above the component
- JSDoc comment describing the component purpose
- Tailwind classes for styling (no CSS modules)
- Interactive elements inside `<button>` headers must use `div[role="button"]` to avoid nested button hydration errors

### File Naming

| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `StoryPlayer.tsx` |
| Hooks | camelCase with use prefix | `useBibleStory.ts` |
| Libraries | camelCase | `bibleStories.ts` |
| Tests | *.test.ts(x) matching source | `StoryPlayer.test.tsx` |
| Scripts | kebab-case | `generate-story.ts` |

### Testing
- Vitest + React Testing Library
- Test files in `src/__tests__/`
- All new components need tests
- Run `pnpm test` before submitting PR
- Currently: 277 tests across 17 files

## Project Structure

```
this-moment-in-biblical-times/
├── public/              # Static assets (audio, logos, favicons, PWA manifest)
│   └── stories/         # Pre-built story audio + alignment data
├── scripts/             # Story generation scripts
│   ├── generate-story.ts
│   └── generate-all.ts
├── src/
│   ├── app/             # Pages and API routes
│   │   ├── page.tsx     # Home (Storybook Lamp)
│   │   └── api/         # Pipeline, history, TTS routes
│   ├── components/      # React components
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Shared utilities and data
│   └── __tests__/       # All test files (17 files)
└── docs/                # Technical documentation
```

## Adding a New Story

1. Open `src/lib/bibleStories.ts`
2. Add a new entry to the `BIBLE_STORIES` array:

```typescript
{
  id: 'your-story-slug',
  title: 'Your Story Title',
  testament: 'Old Testament', // or 'New Testament'
  category: 'Heroes of Faith', // one of STORY_CATEGORIES
  themes: ['Courage', 'Faith'], // from STORY_THEMES
  scriptureRef: 'Book Chapter:Verses',
  teaser: 'A one-line hook for the story preview.',
},
```

3. Update `TOTAL_STORIES` constant if it exists
4. Run `pnpm test` to verify
5. Optionally pre-generate: `pnpm generate-story your-story-slug`
