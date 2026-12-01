# LEARW — Debug Log

Running log of debugging and fixes. Newest entries are appended at the bottom.
Each entry is tagged `DEBUGGING - <date>` so the history stays easy to scan.

## Repository layout
- **Repository root** — the **original program**, kept untouched as the reference. It is pinned
  at commit `17c8795 "before bugfixing"`.
- `V2/` — the **fixed program**: a copy of the original with every adjustment below applied,
  plus this log and `GUIDE.md`. Run and test the fixes from here.

Locally the git clone lives in `V1/`, so the fixed version sits at `V1/V2/`. To compare side by
side, run the backend from the repo root (`apps/backend`, original) and from `V2/apps/backend`
(fixed).

Related docs (the fixed versions live in `V2/`):
- `V2/GUIDE.md` — how to stage and push the V2 folder.
- `V2/MOCK-SMS-SETUP.md`, `V2/TWILIO-SMS-SETUP.md`, `V2/TEXTBEE-SMS-SETUP.md` — provider `.env`
  configuration and connection-testing guides (mock, Twilio, textbee).
- `V2/apps/backend/README.md` — backend setup and the SMS verification section.
- `V2/requests.http` — ready-to-run Postman / VS Code REST Client requests.
- `V2/specs/001-emergency-alert-platform/contracts/openapi.yaml` — API contract.

---

## DEBUGGING - 2026-11-16

### Scope
Full review of the **backend** (originally `V1/apps/backend`) with emphasis on the messaging /
Twilio path, because that is where the issues were concentrated. Every change was kept
consistent with the existing structure and verified with `typecheck`, `lint`, and the unit
test suite. The fixes now live in **`V2/`**; `V1/` is the untouched original.

> Relocation note (same date): the fixes were first applied in place under `V1/`. They were then
> moved into `V2/` so `V1/` can serve as a clean reference. `V1/` was restored to its
> `before bugfixing` commit, and the fixed tree was copied to `V2/`.

### Environment baseline (before changes)
| Check | Command | Result |
| --- | --- | --- |
| Types | `npm run typecheck` | PASS |
| Lint | `npm run lint` | PASS |
| Tests | `npm test` | PASS — 8 suites / 29 tests (9 DB suites skipped) |

Install note: this environment's npm blocks lifecycle scripts, so `prisma generate` did not
run automatically. It was run manually with `npx prisma generate` (Prisma Client v6.19.3).

### Issues found and fixed

#### 1. Twilio provider was brittle and gave no clear signal when unconfigured
`src/modules/messaging/twilio.provider.ts`
- Previously the Twilio client was created eagerly and failures surfaced as a generic 500
  with no indication of *which* environment variable was missing.
- Now the provider exposes `name = 'twilio'`, exports `missingTwilioConfig()` to list every
  empty `TWILIO_*` value, and the constructor throws a clear
  `AppError(500, 'MESSAGING_PROVIDER=twilio requires ...', 'MESSAGING_NOT_CONFIGURED')`.
- `send()` now appends the Twilio error code to the failure message, e.g.
  `"The number is unverified (Twilio code 21608)"`, which makes trial-account problems
  obvious in the API response.

#### 2. `MESSAGING_PROVIDER` was not validated
`src/config/env.ts`
- Added `parseMessagingProvider()`: trims, lowercases, and **fails fast** on any value other
  than `mock` / `twilio`. A typo like `Twilio ` no longer silently falls back to the mock
  provider.
- Added `MESSAGING_MOCK_FAILURES` so retry logic can be exercised deterministically.

#### 3. No way to test the messaging layer directly from Postman
New files: `src/modules/messaging/messaging.controller.ts`, `src/modules/messaging/messaging.routes.ts`
- `GET /api/admin/messaging/status` (any admin) — reports the active provider, whether its
  credentials are complete, the `from` number, and retry settings. **No secrets are returned.**
- `POST /api/admin/messaging/test` (SUPERADMIN only) — sends one message through the active
  provider without composing a broadcast. Normalizes `to` to E.164 via `normalizePhone`, and
  returns `{ provider, to, body, result }`.
- Mounted in `src/app.ts` (`app.use('/api', messagingRouter)`).
- Added `getProviderInfo()` to `src/modules/messaging/index.ts`.

#### 4. Provider interface lacked a stable identifier
`src/modules/messaging/provider.ts`, `mock.provider.ts`
- Added `readonly name: string` to `MessagingProvider`; `MockProvider` reports `'mock'`.
- `mockProvider` now respects `MESSAGING_MOCK_FAILURES` so the default provider can simulate
  failures for testing.

#### 5. Dispatch retry loop could be broken by a throwing provider
`src/modules/messaging/dispatch.service.ts`
- `provider.send()` is now wrapped in `try/catch`; a provider that throws records a `FAILURE`
  and retries instead of aborting the whole broadcast.
- `maxAttempts = Math.max(1, env.MESSAGING_MAX_RETRIES)` guarantees at least one attempt even
  if the env value is `0` or negative.

#### 6. Error handler returned 500 for client mistakes
`src/middleware/error.ts`
- Added Prisma error mapping: `P2002` → 409 `DUPLICATE`, `P2003` → 400 `VALIDATION_ERROR`,
  `P2025` → 404 `NOT_FOUND`.
- Framework errors (e.g. malformed JSON from `express.json`) now map their `status`/`statusCode`
  to a 4xx response (`BAD_REQUEST`) instead of a misleading 500.

### Documentation updated
- `apps/backend/.env.example` — Twilio notes + `MESSAGING_MOCK_FAILURES=0`.
- `apps/backend/README.md` — new endpoints and Twilio trial-account notes.
- `requests.http` — messaging status/test requests added.
- `specs/.../contracts/openapi.yaml` — `/api/admin/messaging/status` and
  `/api/admin/messaging/test` added with `MessagingStatus`, `MessagingTestRequest`,
  `MessagingTestResult` schemas.

### Tests added
- `tests/unit/messaging.test.ts` — status endpoint, auth requirement, normalized test send,
  invalid-number rejection, superadmin-only enforcement, and Twilio config validation.
- `tests/unit/error-handling.test.ts` — malformed JSON returns 400, not 500.
- `tests/setup.ts` — clears `TWILIO_*` env vars so tests never depend on local credentials.

### Verification (after changes)
| Check | Command | Result |
| --- | --- | --- |
| Types | `npm run typecheck` | PASS |
| Lint | `npm run lint` | PASS |
| Tests | `npm test` | PASS — 10 suites / 37 tests (9 DB suites skipped) |

### Known limitation (local environment)
The DB-backed integration/contract suites are gated behind `RUN_DB_TESTS=1` and need a running
PostgreSQL. This machine has **no PostgreSQL** (port 5432 refused), **no Docker**, and **no WSL**,
so those suites were skipped and `npm run test:coverage` reports below-threshold numbers purely
because of the skipped tests. With a database available, `validation.md` records the full suite
as **17 suites / 73 tests** and **86.75% statement coverage**. Run it with:

```powershell
$env:RUN_DB_TESTS = '1'
npm run test:coverage
```

### How to verify Twilio through Postman
1. Log in as the seeded superadmin to get a JWT:
   `POST /api/auth/admin/login` → `{ "email": "superadmin@example.com", "password": "Password123!" }`
   (see `prisma/seed.ts`).
2. Confirm the active provider (no secrets returned):
   `GET /api/admin/messaging/status` with `Authorization: Bearer <token>`.
3. Free dry run first: keep `MESSAGING_PROVIDER=mock`, then
   `POST /api/admin/messaging/test` → `{ "to": "+639171234567", "body": "LEARW test message" }`.
4. Real SMS: set `MESSAGING_PROVIDER=twilio` plus `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`,
   and `TWILIO_FROM_NUMBER` in `.env`, restart the server, and re-send the test request.
   - On a **trial** account the destination number must be **verified in Twilio** and the
     `from` number must be a Twilio number / verified caller ID; otherwise Twilio returns
     error `21608` (unverified number), which the response now surfaces.
   - Each message is billable (per-message cost), so use the mock provider for everyday runs.

### Running the original vs the fixed version side by side
Both apps default to port `4000`, so change `PORT` in one of their `.env` files before starting
both. From each app's `apps/backend` folder:

```powershell
npm run dev     # original at PORT=4000, V2 at PORT=4001 — adjust as needed
```

`V2/apps/backend/node_modules` was copied from the original, so V2 runs without reinstalling. If
you ever reinstall it, remember this environment blocks install scripts — run `npx prisma generate`
by hand.

### Notes for the next append
- Add a new `## DEBUGGING - <date>` section below this one.
- The repo root is the original program (commit `17c8795`); `V2/` is the fixed program + this log.
- `V2/` is committed on branch `add-v2` of `RCVB28/Software-Engineering-2` for teammates to review.

---

## DEBUGGING - 2026-11-17

### Scope
Follow-up to the messaging fixes. The user could not create a Twilio account because of **regional
constraints**, so a second real provider was added behind the existing `MessagingProvider`
abstraction: **textbee.dev**, an open-source SMS gateway that sends through an **Android phone the
user owns** (the phone's SIM is the sender). This avoids Twilio signup entirely.

### Why textbee
- No carrier-grade account, no number rental, no A2P registration, no region-locked signup.
- Free tier: 300 messages/month, 50/day, 1 device.
- Requirement: a physical Android phone with an active SIM, running the textbee app and kept online.
- Its API gives a **free connectivity check that sends no SMS** (`GET /gateway/stats` and
  `GET /gateway/devices`), which also confirms the phone is registered and reporting.

### Issues found and fixed

#### 1. Only two providers were supported
`src/config/env.ts`
- `MessagingProviderName` is now `'mock' | 'twilio' | 'textbee'`, and `parseMessagingProvider()`
  accepts the new value. The fail-fast error now reads
  `MESSAGING_PROVIDER must be "mock", "twilio" or "textbee"`.
- Added `TEXTBEE_API_KEY`, `TEXTBEE_DEVICE_ID`, and `TEXTBEE_BASE_URL` to the typed env.

#### 2. New textbee provider
`src/modules/messaging/textbee.provider.ts` (new)
- `TextbeeProvider` implements `MessagingProvider` with `name = 'textbee'`.
- Constructor validates config and throws the same clear
  `AppError(500, 'MESSAGING_PROVIDER=textbee requires TEXTBEE_API_KEY to be set',
  'MESSAGING_NOT_CONFIGURED')` used by Twilio.
- `send()` POSTs to `POST /api/v1/gateway/send-sms` with the `x-api-key` header, maps
  `data.smsBatchId` to `providerMessageId`, and turns non-2xx responses into a `FAILURE` whose
  message includes the provider's reason **and** the HTTP status (e.g. `(HTTP 401)`).
- The constructor accepts an optional config object (defaulting to `env`) so the send path is
  unit-testable with a mocked `fetch`. Uses the built-in `fetch` — no new dependency.

#### 3. Provider selection and status
`src/modules/messaging/index.ts`
- `getProvider()` now selects mock / twilio / textbee.
- `getProviderInfo()` reports `missing` for whichever provider is active and exposes a new
  `deviceId` field (the textbee analogue of Twilio's `fromNumber`; `null` otherwise). No secrets
  are returned.

### Documentation updated
- `apps/backend/.env.example` — textbee block.
- `apps/backend/README.md` — provider table + textbee notes.
- `requests.http` — comments mention twilio **or** textbee.
- `specs/.../contracts/openapi.yaml` — `MessagingStatus.provider` enum adds `textbee`; added
  `deviceId`.
- `specs/.../quickstart.md`, `specs/.../validation.md` — provider lists.
- `README.md` — textbee row + updated file list and test counts.
- New `V2/MOCK-SMS-SETUP.md`, `V2/TWILIO-SMS-SETUP.md`, `V2/TEXTBEE-SMS-SETUP.md` — step-by-step
  `.env` configuration and connection-testing guides for each provider.

### Tests added
`tests/unit/messaging.test.ts` — a `TextbeeProvider` suite:
- `missingTextbeeConfig()` reports the missing key.
- The constructor throws a clear error when the key is absent.
- `send()` posts the right URL/headers/body and returns the batch id on success.
- A non-2xx response surfaces the provider message and status code.
- A thrown network error is reported as a `FAILURE`, not propagated.
`tests/setup.ts` — clears `TEXTBEE_*` so tests never depend on local credentials.

### Verification (after changes)
| Check | Command | Result |
| --- | --- | --- |
| Types | `npm run typecheck` | PASS |
| Lint | `npm run lint` | PASS |
| Tests | `npm test` | PASS — 10 suites / 42 tests (9 DB suites skipped) |

### How to verify textbee through Postman (no SMS sent)
1. Log in as the seeded superadmin to get a JWT:
   `POST /api/auth/admin/login` → `{ "email": "superadmin@example.com", "password": "Password123!" }`.
2. Confirm the app loaded the config: `GET /api/admin/messaging/status` with
   `Authorization: Bearer <token>` → `{ "provider": "textbee", "configured": true, "missing": [] }`.
3. Free connection check — call textbee directly, no SMS:
   `GET https://api.textbee.dev/api/v1/gateway/stats` with header `x-api-key: <TEXTBEE_API_KEY>`.
   `200` means the key is valid; `401` means it is missing/invalid/revoked.
   Optionally `GET https://api.textbee.dev/api/v1/gateway/devices` to confirm a phone is
   `enabled` with a recent `lastHeartbeat`.
4. Real SMS (optional): with the phone registered and online,
   `POST /api/admin/messaging/test` → `{ "to": "+639171234567", "body": "LEARW test" }`.

### Notes for the next append
- Add a new `## DEBUGGING - <date>` section below this one.
- textbee needs no new npm dependency (uses the built-in `fetch`); Twilio remains available.
- Full provider setup guides live in `V2/MOCK-SMS-SETUP.md`, `V2/TWILIO-SMS-SETUP.md`, and
  `V2/TEXTBEE-SMS-SETUP.md`.

---

## DEBUGGING - 2026-11-24

### Scope
Live verification of the textbee path after the Android app was installed and the gateway enabled.
**No source code changed** — this entry records end-to-end evidence and an important operational
caveat discovered during the real send.

### Connection checks (no SMS sent)
- `GET https://api.textbee.dev/api/v1/gateway/stats` → `200`.
  `totalDeviceCount` went `0 → 1`; `totalApiKeyCount: 2`.
- `GET .../gateway/devices` → `200`, one device:
  `enabled: true`, `isDefault: true`, **OPPO CPH2237 / Android 13**, app `2.10.0`,
  `heartbeatEnabled: true`, `lastHeartbeat: 2026-11-23T21:25:08Z` (~3 minutes old at check time),
  `networkInfo.networkType: wifi`, `hasSendSmsPermission: true`, `hasReceiveSmsPermission: true`.
  Note: `simInfo.sims: []` and `hasReadPhoneStatePermission: false` — the app cannot enumerate SIMs,
  but sending uses the default subscription and worked.
- App-level check: `GET /api/admin/messaging/status` →
  `{ "provider": "textbee", "configured": true, "missing": [] }`.

### Live SMS test (sent from the site)
- `POST /api/admin/messaging/test` →
  `{ "to": "+639982305607", "body": "LEARW textbee live test" }`
  (number supplied by the user as a 10-digit PH number, self-send; `+63` prefix added to make it
  E.164):
  ```json
  { "status": "SUCCESS", "providerMessageId": "6b04b0ae96bbd64a7061f910" }
  ```
- textbee stats before/after: `totalSentSMSCount` **0 → 1**. This confirms textbee actually
  dispatched the batch through the registered phone, not merely that our API returned `OK`.
- The user confirmed the message **arrived on the phone**.

### Caveat discovered: status label vs. actual delivery
- The live test was a **self-send**: the destination `+639982305607` is the user's own number.
- Our API returned `SUCCESS`, textbee's counter incremented (`0 → 1`), and the user **received the
  message on the phone**.
- However, textbee/the phone showed **"Failed to send"** for that same self-send. The user first
  attributed this to an empty prepaid balance, then confirmed the message *did* arrive. The label is
  therefore a **status-reporting inconsistency** — possibly a self-send quirk (the phone sends to its
  own number and loops back); the exact cause was not confirmed — and **not** proof that the SMS was
  not delivered.
- The general point still holds: a `SUCCESS` from our API (and from textbee's `/send-sms` endpoint)
  means **accepted and queued**, **not** guaranteed handset delivery. Final delivery additionally
  depends on the phone being online, having signal, and the SIM having enough load. textbee reports
  that asynchronously in the app/dashboard; `provider.send()` cannot see it.
- **Impact on LEARW:** `DeliveryStatus.SUCCESS` is written as soon as textbee accepts the batch, so
  it must **not** be treated as proof of carrier delivery for textbee. (The same distinction applies
  conceptually to Twilio's "accepted" state, though Twilio exposes delivery callbacks.)
  A future improvement would be to poll textbee's delivery-status endpoint or add a webhook.
- **Practical note for demos:** textbee's displayed status can be stale or misleading, especially for
  self-sends. Treat **actual receipt on the phone** as the authoritative success signal, and do not
  rely on the textbee status label in front of an audience.

### Documentation updated
- `TEXTBEE-SMS-SETUP.md` — corrected the caveat: `SUCCESS` means queued, and the app's
  "Failed to send" label can be wrong for self-sends. Updated the "SUCCESS means queued" note, the
  free-tier reminders, and the troubleshooting table.
- `DEMO_GUIDELINESmd` — added a Q&A quick-answer section and corrected the textbee demo guidance.

### Verification
- No source changes, so the checks from the previous entry still apply: typecheck PASS, lint PASS,
  tests PASS (10 suites / 42 tests).
- `git status` was clean before this log entry; `.env` (which holds the real API key) is gitignored
  via `V2/.gitignore`, so the key was never committed.

---

## DEBUGGING - 2026-12-02

### Issue: a draft alert could not be re-opened for editing
- **Symptom:** clicking a `DRAFT` in "Recent alerts" opened the read-only Delivery Results page.
  The backend already supported `PATCH /api/admin/alerts/:id` (DRAFT-only) and the composer already
  had an "Update draft" path, but nothing loaded an existing draft back into the composer — editing
  only worked for a draft created in the same session.
- **Fix (frontend only; no API or schema change):** draft rows now link to
  `/admin/compose?draft=<id>`. The composer reads the `draft` query param, loads the alert, hydrates
  content/category/targets, and shows "Update draft". Non-draft rows still link to delivery results;
  a non-draft id in the query is redirected to its delivery page defensively.
- **Files:** `V2/apps/frontend/src/pages/admin/AlertComposer.tsx`.
- **Verified:** frontend `typecheck` PASS, `lint` PASS, production `build` PASS.

### Resident demo account and Google sign-in dev fallback
- Resident authentication is **Google-only** (residents have no password), so a seeded resident is
  not directly loginable without a Google client.
- `GOOGLE_CLIENT_ID` now uses the public Google **OAuth 2.0 Playground** client in local dev, so ID
  tokens pasted from `https://developers.google.com/oauthplayground/` verify. Keep the frontend
  `VITE_GOOGLE_CLIENT_ID` unset to use the paste-token fallback.
- `prisma/seed.ts` can optionally create a personal resident from `SEED_RESIDENT_EMAIL` and
  `SEED_RESIDENT_PHONE` (both kept in the gitignored `.env`; nothing personal is committed).
- **Verified:** the seeded resident is found by email and a pasted ID token verifies against the
  configured audience.

### textbee: intermittent "No enabled device found" and unreliable status
- **Cause:** `TEXTBEE_DEVICE_ID` was empty, so every send relied on textbee resolving a default
  device. When that lookup missed, the API returned `400 No enabled device found` before creating
  any message (the failed recipient had no textbee message record at all).
- **Fix (config only):** set `TEXTBEE_DEVICE_ID` in the gitignored `.env` to the actual device.
  Passing `deviceId` explicitly is textbee's documented way to pin the sending phone.
- **Separate caveat:** textbee's message history can report `failed` (`GENERIC_FAILURE`) for a
  message the handset actually received. The website's `SUCCESS` only means textbee accepted and
  queued the batch — still verify on the phone.
- **Note:** a delivery record for a seeded placeholder number (e.g. `+639170000000`) is only an
  *attempt*. Check its status; `FAILURE` means no SMS was sent.

### Local resident login for demos (no Google token)
- Resident auth is still Google-only by default. Added `POST /api/auth/resident/dev` that signs in
  an existing resident by email and returns the same JWT. It is **disabled when
  `NODE_ENV=production`** (returns 404).
- The Resident tab shows a small "Developer sign-in" box only in Vite dev mode
  (`import.meta.env.DEV`), so it disappears from production builds.
- **Files:** `V2/apps/backend/src/modules/auth/auth.routes.ts`,
  `V2/apps/frontend/src/services/api.ts`, `V2/apps/frontend/src/hooks/useAuth.tsx`,
  `V2/apps/frontend/src/components/ResidentAuthForm.tsx`.
- **Verified:** backend `typecheck` PASS; frontend `typecheck` PASS, `lint` PASS; a dev login for
  the seeded resident returns 200 and the token works on `/api/auth/me`; unknown email returns 404.
