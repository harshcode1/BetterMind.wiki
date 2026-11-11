# Local Development

## Prerequisites

- **Node.js 18+**
- A **MongoDB** instance (local `mongod` or a free MongoDB Atlas cluster)
- *(Optional)* a **Groq API key** for live AI chat (Llama 3.3 via the OpenAI-compatible SDK)
- *(Optional)* **Google OAuth** credentials for Calendar sync

## Setup

```bash
git clone https://github.com/harshcode1/BetterMind.git
cd BetterMind
npm install

# Create .env.local and fill in the values below
# Then optionally seed demo doctors:
node scripts/seed-doctors.mjs

npm run dev
```

App runs at **http://localhost:3000**. Just visit without signing in — guest mode is automatic and no DB writes are required (see [[Guest-Mode]]).

## Environment variables

Copy `.env.example` (committed, no values) to `.env.local` and fill it in. All `.env*` files except `.env.example` are git-ignored.

```bash
# ── Required ── the app will not authenticate or encrypt without them (no built-in defaults)
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/bettermind
JWT_SECRET=a_long_random_string          # openssl rand -base64 48
ENCRYPTION_SECRET=a_long_random_string   # keep stable: changing it makes encrypted data unreadable

# ── Optional ──
ENCRYPTION_SALT=any_short_string         # unset = built-in default; never change once data exists
LLM_API_KEY=...                          # AI chat → keyword fallback if absent (OPENAI_API_KEY is still read as a temporary fallback)
GOOGLE_CLIENT_ID=...                     # Calendar sync (experimental)
GOOGLE_CLIENT_SECRET=...
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/google/callback
```

> `JWT_SECRET` and `ENCRYPTION_SECRET` are read when first used, so `npm run build` works without them, but login/auth and encryption throw until they are set. Use different values for dev and production.

> The MongoDB URI check is also deferred to request time, so the UI boots even without a database — handy for UI-only work.

## Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the dev server (hot reload) |
| `npm run build` | Production build (also runs lint/type checks) |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |
| `npm test` | Jest suite (in-memory MongoDB, mocked AI client; the first run downloads a `mongod` binary) |
| `node scripts/seed-doctors.mjs` | Seed 6 demo doctors into MongoDB (idempotent — safe to re-run) |

## Creating test accounts

1. **Patient** — sign up at `/signup`.
2. **Doctor** — sign up at `/signup/doctor` (lands as *pending* verification).
3. **Admin** — set a user's `role` to `admin` directly in MongoDB, then visit `/admin/dashboard` to approve the doctor.

## Verifying key flows

| Flow | How |
|---|---|
| **2FA** | `/settings/security` → enable → scan QR in an authenticator app → confirm → log out → log back in and complete the challenge |
| **AI chat** | Set `LLM_API_KEY`, open `/chat`, send a message (without the key you'll get the keyword fallback) |
| **Calendar sync** | Configure Google OAuth, connect on `/appointments`, book an appointment, confirm the event appears |
| **Reviews** | Complete an appointment, leave a review, confirm the doctor's `averageRating` updates |
| **Rate limiting** | Enter 6 wrong passwords for one account or 6 wrong 2FA codes → expect HTTP 429 (also `/api/chat`: 30/min) |

## Troubleshooting

| Symptom | Fix |
|---|---|
| Port 3000 in use | Stop the other process or run `next dev -p 3001` |
| `MONGODB_URI` errors at request time | Ensure Mongo is running and the URI is correct |
| AI replies look like canned keyword matches | `LLM_API_KEY` is missing/invalid — that's the intended fallback |
| `JWT_SECRET is not set` / `ENCRYPTION_SECRET is not set` | Add them to `.env.local` (see above) and restart the dev server |
| Build warnings about `react-hooks/exhaustive-deps` | Non-blocking; pre-existing intentional effect deps |

## Related

- [[Architecture]] · [[Authentication-and-Security]] · [[Guest-Mode]]
