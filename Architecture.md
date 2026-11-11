# Architecture

BetterMind is a single Next.js 14 application using the **App Router**. The same deployment serves the UI (React Server/Client Components) and the backend (`/api/*` Route Handlers), talking to MongoDB and a few optional external services.

## System diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Next.js 14 (App Router)                       │
│                                                                         │
│   ┌─────────────────────────┐         ┌──────────────────────────────┐ │
│   │     Client Components    │  fetch  │        Route Handlers         │ │
│   │                          │ ──────► │                               │ │
│   │  AuthContext             │  JSON   │  /api/auth/*    (login, 2FA)  │ │
│   │  (user + guest + gate)   │ ◄────── │  /api/mood, /api/assessment   │ │
│   │                          │         │  /api/chat       (LLM)        │ │
│   │  Pages:                  │         │  /api/doctors, /appointments  │ │
│   │  dashboard, mood,        │         │  /api/doctor/*  /api/admin/*  │ │
│   │  assessment, chat,       │         │                               │ │
│   │  doctors, appointments,  │         │  verifyAuth() on every        │ │
│   │  resources, settings     │         │  protected handler            │ │
│   └─────────────────────────┘         └───────────────┬───────────────┘ │
└──────────────────────────────────────────────────────┼─────────────────┘
                                                         │
        ┌────────────────────┬────────────────────┬─────┴──────────────┐
        │                    │                    │                     │
  ┌─────▼──────┐      ┌──────▼──────┐      ┌──────▼──────┐      ┌────────▼────────┐
  │  MongoDB   │      │    Groq     │      │ Google APIs │      │  otplib (TOTP)  │
  │  (driver)  │      │ Llama 3.3   │      │  Calendar   │      │   + AES crypto  │
  └────────────┘      └─────────────┘      └─────────────┘      └─────────────────┘
   required            optional             optional             local
```

## Request lifecycle (protected route)

1. A client page calls `fetch('/api/...')`. The browser automatically attaches the httpOnly `token` cookie.
2. The Route Handler reads the cookie and calls `verifyAuth(token)` from `lib/authServer.js`.
3. `verifyAuth` checks an **in-memory cache** (5-minute TTL keyed by token). On a miss it `jwt.verify`s the token and confirms the user still exists in MongoDB, then caches the result.
4. The handler enforces **role** (`patient` / `doctor` / `admin`) and returns JSON.
5. The client renders. `AuthContext` already knows the current user from `/api/auth/check` on mount.

## Rendering model

- **Client Components** drive the interactive pages (`'use client'`) because they rely on `AuthContext`, animations, and live data fetching.
- **Route Handlers** are marked `export const dynamic = 'force-dynamic'` because they depend on per-request cookies and must never be statically cached.
- Pages that read `useSearchParams()` (e.g. `login`, `appointments/new`) are wrapped in `<Suspense>` to satisfy the App Router's streaming requirements.

## Data collections (MongoDB)

| Collection | Purpose | Notable fields |
|---|---|---|
| `users` | All accounts | `name`, `email`, `password` (bcrypt), `role`, `verified`, `twoFactorAuth` |
| `doctors` | Doctor profiles | `userId`, `specialty`, `credentials`, `licenseNumber`, `workingHours`, `reviews[]`, `averageRating`, `verified`, `rejected`, `rejectionReason` |
| `moods` | Daily mood logs | `userId` (ObjectId), `mood` (1–10), `activities[]`, `notes` (**encrypted**), `createdAt` |
| `assessments` | PHQ-9 / GAD-7 results | `userId` (ObjectId), `phq9Score`, `gad7Score`, `phq9Answers` / `gad7Answers` (**encrypted**), severities, `date`, `createdAt` |
| `appointments` | Bookings | `userId` (the patient), `doctorId`, `dateTime`, `status`, `googleEventId`, `notes` |
| `chatMessages` | AI chat history | `userId` (string), `sender`, `content`, `timestamp` (not encrypted) |
| `googleTokens`, `oauthState` | Google Calendar OAuth | per-user tokens / pending redirect |

## Key design decisions

- **Custom JWT over a turnkey auth framework.** Gives full control of the 2FA challenge (the session JWT is issued only *after* a valid TOTP/recovery code, with the password step proven by a short-lived httpOnly pending cookie) and consistent role gating. `next-auth` was removed during the audit because it was installed but unused — mixing two auth systems is a liability.
- **Two JWT checks.** `jose` at the edge for a cheap reject; `jsonwebtoken` + a database lookup in each route. `verifyAuth` caches results per token for 5 minutes to avoid a DB round-trip on every API call.
- **Fail-fast secrets.** `JWT_SECRET` and `ENCRYPTION_SECRET` have no defaults and are read lazily (the build works without them; using them without a value throws). The MongoDB URI check is also deferred to request time.
- **Graceful degradation for the AI.** The AI chat (Llama 3.3 via Groq, through the OpenAI-compatible SDK) falls back to keyword→specialist matching without `LLM_API_KEY` or when the model errors.
- **Guest Mode is a client-side demo; the server enforces the rules.** No fake server session is created and demo data is generated client-side, but the guarantee that guests cannot write is server-side: every write route returns `401` without a session. See [[Guest-Mode]].
- **Reusable rate-limiter factory** instead of bespoke logic per route — see [[Authentication-and-Security]].

## Known limitations (data and booking)

- **Appointment booking is check-then-insert, not atomic.** `POST /api/appointments` reads the doctor's already-booked slots, validates the requested slot with `slotGenerator`, then inserts. There is no unique index on `(doctorId, dateTime)`, so two simultaneous requests for the same slot can both succeed (a double booking). Fix: a unique partial index on active appointments, or an atomic upsert.
- **Test coverage is concentrated on security.** Auth/2FA, encryption, rate limiting, the edge middleware, RBAC, guest-mode writes, doctor verification and the AI chat are tested (368 tests). Mood, assessment scoring, appointments, slot generation, recommendations and the dashboard have no dedicated tests yet.
- See also the Known limitations in the README (in-memory rate limits, token revocation, Google Calendar sync).

## Related

- [[API-Reference]] · [[Authentication-and-Security]] · [[Guest-Mode]]
