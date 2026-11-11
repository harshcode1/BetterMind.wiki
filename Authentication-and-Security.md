# Authentication & Security

BetterMind uses a **custom JWT auth layer** rather than a turnkey framework, giving full control over the two-factor challenge and role gating.

## Session model

- On successful login the server signs a JWT (7 days) and sets it as an **httpOnly, `sameSite=strict` cookie** named `token` (not readable by JavaScript → mitigates XSS token theft; `strict` limits cross-site requests). The same flags are used by login, register and doctor registration.
- The client never stores the token; `AuthContext` learns the current user by calling `GET /api/auth/check` on mount.
- Every protected Route Handler calls `verifyAuth(token)` from `lib/authServer.js`.

### Two JWT checks

1. **Edge middleware** (`src/middleware.js`, `jose`): verifies signature and expiry for every `/api/*` route except `/api/auth/*` and answers `401` JSON if it fails. The Edge runtime has no Node `crypto` or MongoDB driver, so this check is deliberately cheap.
2. **Route handlers** call `verifyAuth(token)` from `lib/authServer.js` (`jsonwebtoken`), which also loads the user from MongoDB and takes the **role from the database**, not from the token.

```
verifyAuth(token):
  if no token            → { authenticated: false }
  if token in cache (TTL 5 min) → return cached result
  jwt.verify(token, getJwtSecret())
  confirm user still exists in MongoDB
  (if doctor) attach doctorId
  cache + return { authenticated: true, user }
```

The 5-minute in-memory cache avoids a DB round-trip on every API call. Trade-off: a deleted or demoted user keeps access for up to 5 minutes (see Known limitations in the README).

### Secrets

`JWT_SECRET` and `ENCRYPTION_SECRET` have **no defaults**. `lib/secrets.js` reads them when first needed and throws if they are missing, so the app cannot silently run with a key that is public in the repository. The edge middleware answers `500` (not `401`) in that case, because it is a deployment error.

## Login flow (with optional 2FA)

```
POST /api/auth/login   (rate limited: 5 / account and 20 / IP per 15 min)
        │
        ├─ password invalid ────────► 401
        │
        ├─ 2FA disabled ───► issue JWT cookie ───► { user }
        │
        └─ 2FA enabled ───► { requires2FA: true }  + httpOnly "twofa_pending" cookie   ◄── no JWT yet!
                                   │
                                   ▼
                         /login/2fa challenge page
                                   │
                         POST /api/auth/2fa/verify { code }   (needs the pending cookie)
                                   │
                         code valid ───► issue JWT cookie, clear pending cookie ───► authenticated
```

The **pending cookie** is a signed 5-minute token: `httpOnly`, `secure`, `sameSite=strict`, `path=/api/auth/2fa`. It is bound to the user (`sub`), carries `purpose: "2fa-pending"`, and is signed with a key derived from `JWT_SECRET` that differs from the session key, so it cannot be used as a session (or the other way round). `/2fa/verify` takes the user **only** from this cookie and ignores any `userId` in the body; without a valid pending cookie it returns `401`.

The crucial property: **the JWT is only issued after a valid TOTP or recovery code**, so a stolen password alone cannot create a session.

## Two-Factor Authentication (TOTP)

Implemented with `otplib` v13 (which requires explicit crypto plugins — the Noble crypto + Scure base32 plugins are wired up in `lib/twoFactorAuth.js`).

| Step | Endpoint | Result |
|---|---|---|
| Setup | `GET /api/auth/2fa/setup` | Generates a secret + `otpauth://` URI, stored as a *pending* secret; the client renders it as a QR via `qrcode`. Refused if 2FA is already enabled |
| Enable | `POST /api/auth/2fa/setup` | Verifies the first 6-digit code against the pending secret, enables 2FA, returns **10 one-time recovery codes** (stored only as SHA-256 hashes) |
| Challenge | `POST /api/auth/2fa/verify` | Needs the pending cookie. Validates a TOTP code or a recovery code, then issues the JWT |
| Disable | `POST /api/auth/2fa/disable` | Requires authentication and a valid current TOTP code |

A recovery code is verified and removed in **one atomic update**, so it works exactly once even if two requests race. Setup-confirm, verify and disable all share the same per-user attempt limit (below).

The `/settings/security` page provides the full enable → QR scan → confirm → save-recovery-codes flow, and a confirm-to-disable flow.

## Encryption

Mood `notes` and assessment `phq9Answers` / `gad7Answers` are encrypted at rest with **AES-256-GCM** (`lib/encryption.js`):

- **Key:** one 32-byte key per user, `scrypt(ENCRYPTION_SECRET, salt + userId)`. `ENCRYPTION_SECRET` is required; `ENCRYPTION_SALT` is optional (a built-in default is used, and it must not change once data exists).
- **Per field:** a random IV and an authentication tag are stored next to the ciphertext.
- **Tamper / wrong key:** GCM fails authentication. The field is returned as `null` and the item carries `decryptionFailed: true` — the raw encrypted object is never returned.
- Rotating `ENCRYPTION_SECRET` makes existing encrypted data unreadable unless it is re-encrypted first.

Not encrypted: AI chat messages and other profile fields.

## Rate limiting

A reusable limiter factory in `lib/rateLimit.js` (`createRateLimiter({ windowMs, max, keyPrefix })`) throttles abuse-prone endpoints. Exceeding a limit returns **HTTP 429** with a `Retry-After` header.

| Endpoint | Limit |
|---|---|
| Login | 5 / account and 20 / IP per 15 min. Every attempt counts; a successful login resets only the account counter |
| 2FA verify (TOTP + recovery codes), 2FA setup-confirm, 2FA disable | 5 / user and 20 / IP per 15 min (user id comes from the pending token or session, so logging in again does not reset it) |
| Register | 10 / hour / IP |
| Chat | 30 / min / IP |

Assessments and mood logging are **not** rate limited.

**Limitation:** counters live in each server instance's memory. On serverless hosting they reset on cold starts and are not shared between instances. A shared store (e.g. Redis) would fix that and is intentionally not used.

## Role-Based Access Control (RBAC)

Three roles — `patient`, `doctor`, `admin` — enforced on **both** layers:

- **Server:** handlers check `user.role` after `verifyAuth`.
- **Client:** `AuthContext` exposes `isDoctor()`, `isVerifiedDoctor()`, `isAdmin()`, `isPatient()`, and pages redirect based on role.

Doctors register as unverified; an **admin** approves or rejects them (`verified: true`, or a `rejectionReason` the doctor can see). Admin-only actions — including `force-verify`, which is a `POST` — require an authenticated admin. Unverified or rejected doctors are **hidden from patients and other doctors** (`GET /api/doctors`, `GET /api/doctors/[id]`) and **cannot be booked** (`POST /api/appointments` returns `400`); admins and the doctor themselves can still see the profile, and doctors added by an admin are verified automatically.

## Threats considered

| Threat | Mitigation |
|---|---|
| XSS token theft | httpOnly cookies; the 2FA pending state is also an httpOnly cookie, never in JS-readable storage or the URL |
| Password-only compromise | TOTP 2FA: no session until a valid code is entered |
| Brute force (password or 2FA code) | Per-account and per-IP rate limits (`429`), bcrypt |
| Privilege escalation | Server-side role checks on every protected route; role taken from the database |
| Unauthenticated writes (incl. Guest Mode) | Edge middleware and every route return `401` without a session; tested for every write route |
| Unverified practitioners | Admin verification workflow, enforced server-side: unverified doctors are not listed, not visible by id, and cannot be booked |
| Data-at-rest exposure | AES-256-GCM per-user keys for mood notes and assessment answers |
| Running with default secrets | No defaults for `JWT_SECRET` / `ENCRYPTION_SECRET`; missing values throw |

## Related

- [[API-Reference]] · [[Architecture]]
