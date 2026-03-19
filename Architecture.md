# Architecture

## System Overview

This Moment in Lost Treasures is a full-stack AI storytelling application built on Next.js 16. A single streaming API endpoint coordinates two external services — Anthropic Claude for story generation and ElevenLabs for voice narration — and delivers both results to the browser over an NDJSON stream. The client renders stories immediately while audio is still generating on the server.

## Data Flow

```
User clicks a date (or "Random Treasure")
    |
    v
page.tsx: runPipeline(date, genre?)
    |
    |-- tts.cleanup()            // Destroy previous audio
    |-- bgMusic.stop()           // Hard stop previous music
    |-- tts.warmUp()             // Create Audio element (autoplay policy)
    |-- bgMusic.warmUp()         // Create bg Audio element (autoplay policy)
    |
    v
fetch('/api/pipeline', { month, day, genre? })
    |
    v
pipeline/route.ts (SERVER):
    |
    |-- Phase 1: Claude Haiku 4.5           [~3-4 seconds]
    |   |-- System prompt + tool_choice: publish_vignette
    |   |-- FLUSH: {"type":"story", ...}\n
    |
    |-- Phase 2: ElevenLabs Flash v2.5      [~5-8 seconds]
    |   |-- story + outro text --> audio bytes
    |   |-- FLUSH: {"type":"audio", "audio":"<base64>"}\n
    |
    v
Client reads NDJSON stream:
    |-- "story" → display immediately
    |-- "audio" → decode base64, auto-play narration + background music
```

## Component Tree

```
<Home>  (page.tsx)
  |-- <CalendarPicker>          Date picker
  |-- <LoadingState>            Multi-phase loading with live timers
  |     |-- <Collapsible locked>
  |-- <StoryCard>               Story + audio controls + timing
  |     |-- <Collapsible locked>
  |-- Error display
  |-- Empty state
```

## Key Design Patterns

| Pattern | Where | Why |
|---------|-------|-----|
| **NDJSON Streaming** | `/api/pipeline` | Story displays while audio generates |
| **warmUp()** | TTS + Music hooks | Satisfies browser autoplay policy |
| **tool_use + tool_choice** | Claude API | Guarantees structured JSON output |
| **useRef for handlers** | `handleEndedRef` | Stable event listener identity |
| **Persistent DOM** | LoadingState, StoryCard | No flash-of-unmount |
| **Locked Collapsible** | Headers | System-controlled expand/collapse |
| **Asymmetric Fade** | Music (2s in, 3s out) | Professional audio trail-off |

## Hook Architecture

| Hook | Concern | Key Methods |
|------|---------|-------------|
| `useHistoryStory` | Story state | `fetchStory`, `startLoading`, `setResult`, `setErrorState` |
| `useTextToSpeech` | Narration playback | `warmUp`, `playBlob`, `togglePlayPause`, `replay`, `download` |
| `useBackgroundMusic` | Background music | `warmUp`, `play`, `fadeOut`, `stop`, `toggleMute` |
