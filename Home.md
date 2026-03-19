# This Moment in Biblical Times

AI-powered Bible bedtime stories for children ages 6-12 with voice narration.

## Features

- **Storybook Lamp** — warm home screen with Tonight's Story ready to play
- **71 Bible Stories** — curated catalog across 6 categories (Holiday Stories, Old Testament Adventures, New Testament Stories, Parables & Teachings, Heroes of Faith, Miracles & Wonders)
- **Holiday Stories** — 16 stories following the liturgical calendar (Advent → Pentecost), displayed as the first bookshelf row
- **Bookshelf Browse** — category-organized library with read/unread tracking
- **Follow-Along Highlighting** — karaoke-style word highlighting synced to narration (toggleable in Settings)
- **Immersive Narration** — AI-generated 2nd-person bedtime retellings with ElevenLabs TTS (Moonlit narrator voice)
- **Pre-Built Stories** — instant playback for pre-generated stories (no API wait), with on-demand fallback
- **Bible Version Config** — NABRE default, switchable to NIV, KJV, ESV, NLT, NKJV (parent-facing settings)
- **Scripture Citations** — footer citations with actual verse text for parents
- **Goodnight Card** — story ends with a blessing and music fade-out
- **Progress Tracking** — tracks stories heard via localStorage

## Pages

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | File map, data flow, component hierarchy |
| [Guide](Guide) | Developer setup, component reference, configuration |
| [Operations](Operations) | API costs, rate limiting, deployment |
| [Releases](Releases) | Version history and changelog |
| [Roadmap](Roadmap) | Future plans and feature ideas |
| [Assets](Assets) | Branding, color palette, typography |
| [Contributing](Contributing) | How to contribute, conventions |
| [Getting Started](Getting-Started) | Full walkthrough for new users |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| AI | Anthropic Claude (Haiku 4.5) with tool use |
| TTS | ElevenLabs (Moonlit narrator voice, Flash v2.5) |
| Follow-Along | Karaoke-style word highlighting synced to narration |
| Background Music | Moonlit Storytime Lullaby (static asset) |
| Testing | Vitest + React Testing Library (277 tests) |
| Prompt Framework | Kajiro IQ Pro |
