# Getting Started

## Prerequisites

- Node.js 18+
- pnpm (declared in `package.json` as `pnpm@10.32.1`)
- An Anthropic API key ([console.anthropic.com](https://console.anthropic.com))
- An ElevenLabs API key ([elevenlabs.io](https://elevenlabs.io)) with `text_to_speech` permission

## Setup

```bash
git clone https://github.com/SeasonalHawk/this-moment-in-lost-treasures.git
cd this-moment-in-lost-treasures
pnpm install
```

Create `.env.local` with your API keys and access PIN:

```env
ANTHROPIC_API_KEY=your-anthropic-key
ELEVENLABS_API_KEY=your-elevenlabs-key
SESSION_SECRET=a-random-string-at-least-32-characters-long
APP_ACCESS_PIN=your-8-digit-pin
```

## Run

```bash
pnpm dev           # Start development server on http://localhost:3000
pnpm test          # Run all 214 tests
pnpm build         # Production build

# Or use convenience scripts:
./start.sh         # Launches pnpm dev in background
./stop.sh          # Kills process on port 3000
```

## Optional Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `RATE_LIMIT_MAX` | 10 | Max requests per IP per window |
| `RATE_LIMIT_WINDOW_MS` | 60000 | Rate limit window in milliseconds |

## How It Works

1. **Pick a date** from the calendar
2. **Read** the AI-generated comical vignette about a lost treasure
3. **Listen** — narration auto-generates with Adam's voice and background music
4. **Control** — Play/Pause, Replay, Download MP3, Mute Music
5. **Discover** — click "Random Treasure" for a genre-themed story
6. **Download** the audio as an MP3 (includes branding outro)

## Git Branching

| Branch | Purpose |
|--------|---------|
| `main` | Stable release branch |
| `dev` | Active development |
| `prod` | Production deployment |
| `feature/*` | Feature branches (branch from `dev`) |
