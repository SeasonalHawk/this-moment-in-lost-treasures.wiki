# API Reference

## POST `/api/pipeline` — Primary Streaming Endpoint

The main endpoint. Handles story generation and TTS in a single streaming response.

**Request:**

```json
{
  "month": 3,
  "day": 14,
  "genre": "Buried Pirate Loot"
}
```

| Field | Type | Required | Validation |
|-------|------|----------|-----------|
| `month` | integer | Yes | 1-12 |
| `day` | integer | Yes | 1-31 |
| `genre` | string | No | Must match one of 20 treasure genres |

**Response:** `Content-Type: application/x-ndjson`

```
Line 1: {"type":"story","story":"...","eventTitle":"...","eventYear":"1715","mlaCitation":"...","genre":"Sunken Ships & Drowned Gold","inputTokens":700,"outputTokens":295}
Line 2: {"type":"audio","audio":"SUQzBAAAAAAAI1RTU0UAAA...","ttsCharacters":1150}
```

**Error responses:**

| Status | Body | Cause |
|--------|------|-------|
| 400 | `{"error": "month must be an integer between 1 and 12"}` | Validation failure |
| 429 | `{"error": "Too many requests", "retryAfter": 45}` | Rate limit exceeded |
| 500 | `{"error": "API key not configured"}` | Missing env var |

## POST `/api/history` — Standalone Story Endpoint (Fallback)

Generates a story without TTS. Same request format. Returns JSON with `story`, `eventTitle`, `eventYear`, `mlaCitation`, `genre`.

## POST `/api/tts` — Standalone TTS Endpoint (Fallback)

Converts text to speech. Returns raw audio bytes (`audio/mpeg`).

| Field | Type | Required | Validation |
|-------|------|----------|-----------|
| `text` | string | Yes | Non-empty, max 5,000 characters |
| `eventTitle` | string | No | Appended to branding outro |
| `eventDate` | string | No | Appended to branding outro |
| `eventYear` | string | No | Appended to branding outro |
