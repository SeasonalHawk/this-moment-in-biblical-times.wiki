# Assets & Branding

## Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Indigo 950 | `#1e1b4b` | Background |
| Indigo 900 | `#312e81` | Card backgrounds |
| Indigo 800 | `#3730a3` | Secondary surfaces |
| Amber 500 | `#f59e0b` | Primary accent, CTA buttons |
| Amber 400 | `#fbbf24` | Hover states, headings |
| Amber 300 | `#fcd34d` | Theme badges, highlights |
| Cream (Amber 50) | `#fef3c7` | Primary text |
| Indigo 200 | `#c7d2fe` | Secondary text |
| Indigo 400 | `#818cf8` | Muted text, icons |

## Typography

| Element | Font | Weight |
|---------|------|--------|
| Story titles | Georgia, Times New Roman, serif | Bold |
| Body text | System sans-serif (Geist) | Light/Regular |
| Badges/labels | System sans-serif | Medium |
| UI controls | System sans-serif | Semibold |

Font sizes are bumped up from standard to accommodate young readers (ages 6-12).

## Iconography

| Icon | Context |
|------|---------|
| Lamp | Home screen — warm, ritual feel |
| Star | Read indicator on stories |
| Books | Browse Stories button |
| Gift | Surprise Me random story |
| Gear | Settings (SVG icon) |
| Sparkle | Goodnight card |

## Audio

| Asset | File | Description |
|-------|------|-------------|
| Background Music | `public/audio/moonlit-storytime-lullaby.mp3` | Calming bedtime lullaby, fades in at 12% volume |
| Story Narration | ElevenLabs TTS (Moonlit narrator) | Generated on-demand or pre-built as static MP3 |

## Animation

| Animation | Duration | Usage |
|-----------|----------|-------|
| Lamp pulse | CSS animate-pulse | Home screen lamp glow |
| Slide up | 0.3s ease-out | BookPreview overlay |
| Fade in/out | 2s/3s | Background music |
| Word highlight | 60Hz (rAF) | Follow-along amber glow tracking |

## Logos & Favicons

Located in `public/`:
- `favicon.ico` — 16x16, 32x32, 48x48
- `favicon-16x16.png`, `favicon-32x32.png`
- `apple-touch-icon.png` — 180x180
- `logo-full.png` — 1456x816 (OG image)
- `site.webmanifest` — PWA manifest
