# API Reference

All endpoints are Next.js **Route Handlers** under `src/app/api/`. Each protected handler is `force-dynamic` and verifies the JWT via `verifyAuth()`. Auth is carried by the httpOnly `token` cookie. Every `/api/*` route except `/api/auth/*` also gets a `401` from the edge middleware when there is no valid token, and every write route returns `401` to an unauthenticated request (covered by tests).

Legend: 🔓 public · 🔑 authenticated · 🩺 doctor · 🛡️ admin

## Authentication — `/api/auth`

| Method | Route | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | 🔓 | Create a patient account (rate-limited 10/hour/IP). The email is trimmed and lower-cased. Returns JWT cookie |
| POST | `/api/auth/register/doctor` | 🔓 | Create a doctor account (`verified: false`, pending review). The email is trimmed and lower-cased |
| POST | `/api/auth/login` | 🔓 | Authenticate with the email in any letter case (rate-limited 5/account and 20/IP per 15 min). If 2FA is enabled, returns `{ requires2FA: true }` and sets an httpOnly 2FA-pending cookie **without** issuing the JWT |
| GET | `/api/auth/check` | 🔑 | Returns `{ authenticated, user }`; used by `AuthContext` on mount |
| GET | `/api/auth/logout` | 🔓 | Clears the session cookie (does not revoke the token) |
| GET | `/api/auth/2fa/setup` | 🔑 | Generates a TOTP secret + provisioning URI (rendered as QR client-side). `400` if 2FA is already enabled |
| POST | `/api/auth/2fa/setup` | 🔑 | Verifies the first code (wrong code → `400`), enables 2FA, returns one-time recovery codes. Per-user rate limit |
| POST | `/api/auth/2fa/verify` | 🔓* | Body `{ code }` (TOTP or recovery code). *Requires the httpOnly 2FA-pending cookie from login (`401` without it); the user comes from the cookie, never the body. Rate-limited 5/user and 20/IP per 15 min. On success issues the JWT and clears the pending cookie |
| POST | `/api/auth/2fa/disable` | 🔑 | Disables 2FA after verifying a current TOTP code (wrong code → `401`). Per-user rate limit |
| GET | `/api/auth/google` | 🔑 | Begins Google OAuth (Calendar) |
| GET | `/api/auth/google/callback` | 🔑 | OAuth callback; stores tokens in the `googleTokens` collection *(Calendar sync is experimental)* |
| GET | `/api/auth/google/status` | 🔑 | `{ connected: boolean }` |

## Mood — `/api/mood`

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/mood?days=30` | 🔑 | Returns `{ moods: [...] }` within the window. Notes are decrypted; an unreadable note is `null` with `decryptionFailed: true` |
| POST | `/api/mood` | 🔑 | Logs `{ mood (1–10), activities[], notes }` |

## Assessments — `/api/assessment`

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/assessment?limit=N` | 🔑 | Returns `{ assessments: [...] }` (newest first). Not rate-limited |
| POST | `/api/assessment` | 🔑 | Saves PHQ-9/GAD-7 scores, answers, and severities |
| GET | `/api/assessment/[id]` | 🔑 | Returns one assessment's full breakdown |

## AI Chat — `/api/chat`

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/chat` | 🔑 | Returns prior `{ messages }` |
| POST | `/api/chat` | 🔑 | Sends a message; replies via Llama 3.3 70B on Groq (OpenAI-compatible SDK), rate-limited 30/min/IP. The prompt includes the average mood over the **last 7 days** and the latest PHQ-9/GAD-7 result. Falls back to keyword→specialist matching without `LLM_API_KEY` or if the model errors |

## Doctors — `/api/doctors`

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/doctors?specialty=...` | 🔑 | Lists **verified** doctors only (admins see all), optional specialty filter and `?date=` availability |
| POST | `/api/doctors` | 🛡️ | Create a doctor (saved as verified) |
| GET | `/api/doctors/[id]` | 🔑 | One doctor (`404` if unverified, except for admins and the doctor themselves); with `?date=YYYY-MM-DD` returns `{ availableSlots }` generated from the doctor's `workingHours` and existing bookings (no Google Calendar required) |
| POST | `/api/doctors/[id]` (body: `{ rating, comment }`) | 🔑 | Submit a review (patient-only, needs a confirmed or completed appointment with that doctor); recomputes `averageRating` |

**Slot generation:** Available time slots are produced by `src/app/lib/slotGenerator.js` — it reads the doctor's `workingHours` from MongoDB and subtracts already-booked slots. No Google Calendar credentials needed.

## Appointments — `/api/appointments`

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/appointments` | 🔑 | Patient's appointments |
| POST | `/api/appointments` | 🔑 | Book `{ doctorId, dateTime, notes, useGoogleCalendar }`. `400` if the doctor is not verified or the slot is not available (validated against `slotGenerator`) — no Google Calendar required for booking |
| PUT / DELETE | `/api/appointments/[id]` | 🔑 | Update / cancel one of the caller's own appointments |
| POST | `/api/appointments/sync` | 🔑 | Sync confirmed appointments to Google Calendar |

## Doctor portal — `/api/doctor`

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/doctor/stats` | 🩺 | Upcoming count, total patients, pending reviews, avg rating |
| GET | `/api/doctor/appointments?limit=N` | 🩺 | Doctor's upcoming appointments |
| GET / PUT | `/api/doctor/profile` | 🩺 | Read/update profile incl. education, experience, working hours |
| GET | `/api/doctor/reviews` | 🩺 | Reviews for the doctor |

## Admin — `/api/admin`

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/admin/doctors?status=pending|verified|rejected` | 🛡️ | List doctors by verification status |
| POST | `/api/admin/doctors/[id]/verify` | 🛡️ | Approve or reject (`{ verified, rejected, rejectionReason }`) |
| POST | `/api/admin/doctors/[id]/force-verify` | 🛡️ | Force-verify a doctor and their user. Admin only (`401` unauthenticated, `403` otherwise); a `GET` is not supported |

## User & misc

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/api/user/profile` | 🔑 | Current user profile (name, DOB, gender, phone, address, emergencyContact, `twoFactorAuth` status) |
| PUT | `/api/user/profile` | 🔑 | Update profile fields. UI: `/settings/profile` |
| GET | `/api/resources` | 🔑 | Paginated resource library. Falls back to bundled 102-item seed if collection is empty |
| GET | `/api/resources/saved` | 🔑 | User's bookmarked resources |
| POST | `/api/resources/saved` | 🔑 | Bookmark `{ resourceId }` |
| DELETE | `/api/resources/saved/[id]` | 🔑 | Remove bookmark |
| GET | `/api/recommendations` | 🔑 | Personalized resource + doctor recommendations based on latest PHQ-9/GAD-7 and mood trends |
| GET | `/api/dashboard/export?format=json\|csv&days=N` | 🔑 | Export mood and assessment data as JSON or CSV (notes decrypted) |

## Related

- [[Authentication-and-Security]] · [[Architecture]]
