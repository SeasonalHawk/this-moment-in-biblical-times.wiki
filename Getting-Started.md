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
3. A warm narrator voice reads the story aloud
4. Calming background music plays softly
5. When the story ends, a **Goodnight card** appears with a blessing

### Browsing Stories

Tap **"Browse Stories"** to open the Bookshelf:
- Stories are organized into 5 categories
- Gold-glowing books have already been heard
- Tap any book to see a preview, then "Read to Me"
- Try **"Surprise Me"** for a random story

### Settings

Tap the gear icon to access Settings:
- **Bible Version** — Choose your preferred translation (NABRE, NIV, KJV, ESV, NLT, NKJV)
- This affects the scripture citations shown below each story

### Progress

The progress bar at the bottom tracks how many of the 65 stories you have heard.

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
pnpm dev          # Start dev server on localhost:3002
pnpm test         # Run all 242 tests
pnpm build        # Production build
pnpm lint         # ESLint
```

### How the Pipeline Works

1. User taps "Read to Me" on a story
2. Client POSTs to `/api/pipeline` with `{ storyId, bibleVersion }`
3. Server generates story via Claude (Haiku 4.5) with tool use
4. Server generates TTS via ElevenLabs (Flash v2.5)
5. Response is NDJSON — two lines streamed back:
   - Line 1: Story data (title, text, theme, scripture, moral)
   - Line 2: Audio data (base64 MP3)
6. Client displays story immediately on line 1, plays audio on line 2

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
