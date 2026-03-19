# Getting Started

A complete walkthrough of the app for new users and developers.

## For Parents

### Opening the App

When you open the app, you see the **Storybook Lamp** home screen:
- A warm lamp icon with a gentle glow
- "Good Evening" greeting
- **Tonight's Story** card — a curated Bible story ready for bedtime

### Listening to a Story

1. Tap **"Read to Me"** on Tonight's Story card
2. The app generates a gentle, immersive retelling of the Bible story
3. A warm narrator voice reads the story aloud with **follow-along highlighting** — each word glows as it's spoken
4. Calming background music (Moonlit Storytime Lullaby) plays softly
5. When the story ends, a **Goodnight card** appears with a blessing

### Browsing Stories

Tap **"Browse Stories"** to open the Bookshelf:
- Stories are organized into 6 categories
- **Holiday Stories** appears first — 16 stories following the church calendar
- Gold-glowing books have already been heard
- Tap any book to see a preview, then "Read to Me"
- Try **"Surprise Me"** for a random story

### Settings

Tap the gear icon to access Settings:
- **Bible Version** — Choose your preferred translation (NABRE, NIV, KJV, ESV, NLT, NKJV)
- **Follow Along** — Toggle word-by-word highlighting on/off
- This affects the scripture citations shown below each story

### Progress

The progress bar at the bottom tracks how many of the 71 stories you have heard.

---

## For Developers

### Prerequisites

- Node.js 18+
- pnpm (not npm or yarn)
- [Anthropic API key](https://console.anthropic.com)
- [ElevenLabs API key](https://elevenlabs.io)

### Setup

```bash
git clone https://github.com/SeasonalHawk/this-moment-in-biblical-times.git
cd this-moment-in-biblical-times
pnpm install
```

### Environment Variables

Create `.env.local`:

```env
ANTHROPIC_API_KEY=your-anthropic-key
ELEVENLABS_API_KEY=your-elevenlabs-key
BIBLE_VERSION=NABRE
```

### Running

```bash
pnpm dev              # Start dev server
pnpm test             # Run all 277 tests
pnpm build            # Production build
pnpm lint             # ESLint
pnpm generate-story   # Pre-generate a single story (e.g., pnpm generate-story birth-of-jesus)
pnpm generate-all     # Pre-generate all 71 stories
```

### How the Pipeline Works

1. User taps "Read to Me" on a story
2. App checks for pre-built static files (`/stories/{storyId}/story.json`)
3. **If pre-built exists**: instant playback from static files (no API calls)
4. **If not pre-built**: Client POSTs to `/api/pipeline` with `{ storyId, bibleVersion }`
5. Server generates story via Claude (Haiku 4.5) with tool use
6. Server generates TTS via ElevenLabs `/with-timestamps` (Flash v2.5) — includes character-level alignment
7. Response is NDJSON — two lines streamed back:
   - Line 1: Story data (title, text, theme, scripture, moral)
   - Line 2: Audio data (base64 MP3 + alignment for follow-along)
8. Client displays story immediately on line 1, plays audio with follow-along highlighting on line 2

### Pre-Generating Stories

To pre-generate stories for instant playback (zero ongoing API cost):

```bash
pnpm generate-story birth-of-jesus   # One story
pnpm generate-all                     # All 71 stories (~$10 one-time)
```

This creates `story.json`, `audio.mp3`, and `alignment.json` in `public/stories/{storyId}/`.

### Bible Version Configuration

The app uses a **two-tier config pattern**:

```
getUserPreference (localStorage)
  → falls through to envDefault (BIBLE_VERSION env var)
  → falls through to hardcodedFallback ('NABRE')
```

This means:
- **Parents** can change it in Settings (saves to localStorage)
- **Deployers** can set it in `.env` for their audience
- **Cloners** can fork and change one env var to switch translations
