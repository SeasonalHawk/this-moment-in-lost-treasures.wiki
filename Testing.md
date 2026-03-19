# Testing

214 tests across 13 test files. Run in ~2.5 seconds with Vitest.

```bash
pnpm test          # Run all tests
pnpm test:watch    # Watch mode
```

## Test Files

| File | Tests | Coverage |
|------|-------|----------|
| `useBackgroundMusic.test.ts` | 36 | Audio source, warmUp, fade-in/out, mute, cleanup |
| `StoryCard.test.tsx` | 36 | Rendering, audio controls, genre badge, download, accordion |
| `Collapsible.test.tsx` | 20 | Accordion toggle, locked mode, aria attrs, chevron, opacity |
| `validation.test.ts` | 18 | Input validation, monthName, buildUserMessage |
| `ttsRoute.test.ts` | 16 | TTS validation, voice config (Flash v2.5) |
| `issueTwoRegression.test.ts` | 16 | Loading UX guards, pipeline config |
| `pipelineConfig.test.ts` | 16 | Pipeline models (Haiku + Flash), shared prompt |
| `rateLimit.test.ts` | 15 | Allow/block, per-IP tracking, window reset |
| `LoadingState.test.tsx` | 14 | Phases, live timers, auto-expand/collapse, locked mode |
| `costs.test.ts` | 12 | Cost calculation, formatting, edge cases |
| `issueOneRegression.test.ts` | 10 | Architecture guards (warmUp, playBlob, pipeline helpers) |
| `loadingMessages.test.ts` | 10 | Themed message arrays, pickRandom |
| `genres.test.ts` | 5 | Genre list integrity, random selection |

## Testing Philosophy

Tests verify **user-visible behavior**, not implementation details:

```typescript
// Good: tests what the user sees
expect(screen.getByText('Random Treasure')).toBeInTheDocument();

// Good: tests interaction behavior
fireEvent.click(screen.getByText('Pause'));
expect(onTogglePlayPause).toHaveBeenCalledOnce();
```

Configuration tests verify hardcoded constants match expected values — catching accidental changes to model IDs, voice IDs, or prompt content.
