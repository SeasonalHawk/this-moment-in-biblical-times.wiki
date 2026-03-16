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
| `feature/*` | New features |
| `fix/*` | Bug fixes |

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

### File Naming

| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `StoryPlayer.tsx` |
| Hooks | camelCase with use prefix | `useBibleStory.ts` |
| Libraries | camelCase | `bibleStories.ts` |
| Tests | *.test.ts(x) matching source | `StoryPlayer.test.tsx` |

### Testing
- Vitest + React Testing Library
- Test files in `src/__tests__/`
- All new components need tests
- Run `pnpm test` before submitting PR

## Project Structure

```
src/
├── app/             # Pages and API routes
│   ├── page.tsx     # Home (Storybook Lamp)
│   └── api/         # Pipeline, history, TTS routes
├── components/      # React components
├── hooks/           # Custom React hooks
├── lib/             # Shared utilities and data
└── __tests__/       # All test files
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

3. Run `pnpm test` to verify
