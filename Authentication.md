# Authentication

The app uses a static 8-digit PIN gate with iron-session encrypted cookies to protect API credits from unauthorized use.

## How It Works

```
First visit → AuthProvider checks /api/auth/status → not authenticated → PinGate shown
User enters PIN → POST /api/auth/verify → iron-session cookie set → app renders
Next visit → cookie sent → /api/auth/status returns true → app renders immediately
API call without cookie → requireAuth() returns null → 401 Unauthorized
```

## Architecture

| Layer | File | Purpose |
|-------|------|---------|
| Session config | `src/lib/session.ts` | iron-session options, `getSession()`, `requireAuth()` |
| PIN verification | `src/lib/pinAuth.ts` | Timing-safe comparison, brute-force lockout |
| Verify endpoint | `src/app/api/auth/verify/route.ts` | POST — validates PIN, sets session cookie |
| Status endpoint | `src/app/api/auth/status/route.ts` | GET — returns `{ authenticated: bool }` |
| Logout endpoint | `src/app/api/auth/logout/route.ts` | POST — destroys session |
| PIN gate UI | `src/components/PinGate.tsx` | 8-digit input form with error/lockout states |
| Auth wrapper | `src/components/AuthProvider.tsx` | Client wrapper — checks session, gates app |
| Layout integration | `src/app/layout.tsx` | Wraps `{children}` with `<AuthProvider>` |
| API guards | All three API routes | `requireAuth()` check before any processing |

## Security Configuration

| Setting | Value |
|---------|-------|
| Cookie: HttpOnly | `true` |
| Cookie: Secure | `true` (production) |
| Cookie: SameSite | `lax` |
| Cookie: maxAge | 24 hours |
| PIN comparison | `crypto.timingSafeEqual` |
| Max PIN attempts | 5 per IP |
| Lockout duration | 15 minutes |
| PIN format | Exactly 8 digits |

## Environment Variables

```env
SESSION_SECRET=a-random-string-at-least-32-characters-long
APP_ACCESS_PIN=your-8-digit-pin
```

- `SESSION_SECRET`: Encrypts the iron-session cookie. Must be 32+ characters.
- `APP_ACCESS_PIN`: The 8-digit PIN users enter. Share with authorized users out-of-band (email, text, etc.).

## Defense in Depth

1. **Client-side**: `<AuthProvider>` in `layout.tsx` prevents rendering the app UI without authentication
2. **Server-side**: `requireAuth()` in every API route rejects unauthenticated requests with 401
3. **Brute-force**: 5 failed attempts per IP triggers 15-minute lockout
4. **Rate limiting**: Existing 10 req/IP/60s rate limiter also applies to PIN verification
5. **Cookie security**: Encrypted, HttpOnly (no JS access), Secure (HTTPS only in prod), SameSite=Lax

## Changing the PIN

Update `APP_ACCESS_PIN` in `.env.local` and restart the server. All existing sessions remain valid until they expire (24 hours) or the `SESSION_SECRET` is rotated.

## Revoking All Sessions

Change the `SESSION_SECRET` in `.env.local` and restart. All existing cookies become undecryptable, forcing everyone to re-enter the PIN.
