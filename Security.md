# Security

## PIN Authentication

The app is gated behind an 8-digit PIN using iron-session encrypted cookies. See the [Authentication](Authentication) page for full details.

- Client-side `<AuthProvider>` gates the UI
- Server-side `requireAuth()` guards all API routes (401 without valid session)
- 5 failed attempts per IP triggers 15-minute lockout
- Timing-safe PIN comparison (`crypto.timingSafeEqual`)

## API Key Protection

Both Anthropic and ElevenLabs keys are stored in `.env.local` (gitignored) and only accessed in server-side API routes. The browser never sees the keys.

## Rate Limiting

In-memory rate limiter in `src/lib/rateLimit.ts`:

| Setting | Default | Configurable Via |
|---------|---------|-----------------|
| Max requests per IP | 10 | `RATE_LIMIT_MAX` env var |
| Window duration | 60 seconds | `RATE_LIMIT_WINDOW_MS` env var |
| Scope | Shared across all endpoints | — |
| Response | 429 with `retryAfter` seconds | — |

## Input Validation

| Field | Rule |
|-------|------|
| `month` | Integer 1-12 |
| `day` | Integer 1-31 |
| `genre` | Must match one of 20 treasure genres (or omitted) |
| TTS `text` | Non-empty, max 5,000 characters |

## HTTP Security Headers (via vercel.json)

| Header | Value | Purpose |
|--------|-------|---------|
| `Strict-Transport-Security` | `max-age=63072000` | Forces HTTPS |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME sniffing |
| `X-Frame-Options` | `DENY` | Blocks iframe embedding |
| `X-XSS-Protection` | `1; mode=block` | Browser XSS filter |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limits referrer leakage |
| `Content-Security-Policy` | `default-src 'self'` | Restricts resource loading |
