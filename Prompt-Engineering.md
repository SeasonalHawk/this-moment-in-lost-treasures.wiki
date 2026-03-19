# Prompt Engineering

The Claude system prompt (`src/lib/prompts.ts`) is a 400+ word instruction set built with the Kajiro IQ Pro methodology.

## Voice & Tone

The AI writes as a **comedic historian-storyteller** — equal parts stand-up comedian and tenured treasure-studies professor. Key rules:

- **Second person** ("you") — places the reader inside the moment
- **Present tense** — creates immediacy
- **Sensory opening** — a sound, smell, texture, or glint of gold. Never "On this day..."
- **Comedy from situation** — the humor comes from HOW treasures were lost (incompetence, bad luck, bureaucratic idiocy), never from wordplay or puns
- **Factual integrity** — every event, date, person, and location must be documented
- **Punchline ending** — ends with an ironic kicker, never a moral lesson

## Anti-Patterns

The prompt explicitly prohibits:
- Encyclopedia-style openings ("On this day in [year]...")
- Wikipedia summaries or dry tone
- Bullet points or lists
- Puns in the narrative voice
- Moralizing or "lessons learned"
- Mocking deaths or genuine suffering

## Structured Output via Tool Use

The `publish_vignette` tool forces Claude to return structured data:

| Field | Type | Description |
|-------|------|-------------|
| `story` | string | 150-200 word comical vignette |
| `eventTitle` | string | Short title for the event |
| `eventYear` | string | Year the event occurred |
| `mlaCitation` | string | MLA 9th edition citation |

`tool_choice: { type: 'tool', name: 'publish_vignette' }` guarantees the tool is always called.

## Genre as a Lens

When "Random Treasure" is clicked, one of 20 genres shapes the story angle — not a database filter, but a prompt modifier. Same date can yield 20 different stories, all historically accurate.
