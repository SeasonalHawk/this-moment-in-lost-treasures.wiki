# Cost Model

Every request makes two API calls: Anthropic (story generation) and ElevenLabs (voice narration).

## Per-Request Breakdown

| Component | Typical Cost |
|-----------|-------------|
| Claude Haiku 4.5 — input (~700 tokens) | $0.0007 |
| Claude Haiku 4.5 — output (~300 tokens) | $0.0015 |
| **Claude total** | **~$0.0022** |
| ElevenLabs Flash v2.5 (~1,150 chars) | **~$0.13** |
| Background music (static asset) | **$0.00** |
| **Total per story** | **~$0.13** |

## Key Takeaways

- **ElevenLabs dominates cost** — TTS is ~98% of per-request spend
- **System prompt is fixed overhead** — ~640 of ~700 input tokens are identical every request (prompt caching can reduce by 90%)
- **Genre adds only ~50 tokens** — negligible cost impact
- **Shorter stories (150-200 words) save on both APIs**

## Client-Side Cost Display

The pipeline returns `inputTokens`, `outputTokens`, and `ttsCharacters` in NDJSON events. `src/lib/costs.ts` calculates and formats the estimated cost, displayed on the StoryCard.
