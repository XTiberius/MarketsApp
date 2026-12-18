---
name: autonomous-e2e
description: >-
  Verify AUTHENTICATED end-to-end UI flows with zero humans — no emailed OTP, no
  manual clicks, no logged-in browser. The trick: seed the session programmatically
  (service-role / test-auth backdoor → Playwright storageState) so role-gated pages
  (admin/investor/user) run headless. Use when: self-verifying a gated flow in an
  execution loop or before a merge; the user says "run the tests"/"verify it works"
  on something behind login; or you hit the wall of "I can't log in because the code
  goes to the user's inbox." Project-agnostic; works in any repo with a Playwright (or
  similar) harness. Complements the `verify`/`run` skills (those drive the app for an
  unauthenticated/visual check; this one gets you *past* auth automatically).
---

# autonomous-e2e

The blocker this removes: authenticated flows normally need a human (an OTP to their
inbox, a click). That makes them un-runnable in an autonomous loop. The fix is to
**never log in like a human** — mint the session out-of-band and hand it to the browser.

## Core technique — bypass human login
1. **Seed auth programmatically.** Use a privileged backend credential the *test runner*
   already holds to create/confirm a test user and produce a real session, then write it
   as the browser's auth state. For Supabase apps: `SUPABASE_SERVICE_ROLE_KEY` →
   `auth.admin.createUser({ email_confirm: true })` + build Playwright `storageState`
   (cookies + localStorage in the SSR client's exact shape). For other stacks: a
   test-only login endpoint, a signed JWT, or a seeded session cookie — same idea.
2. **Run the suite headless** with that state mounted per role (Playwright `projects`
   each with their own `storageState`).
3. Assert real outcomes end-to-end (UI action → DB/state change → observable result).

## Prerequisite — one-time secret provisioning (the enabler)
Autonomy requires the privileged credential to **exist in the project's env** (local
`.env.local` and/or CI secrets). You cannot bypass auth without it, and writing a secret
is a human action — so this is a one-time setup the operator does, not something the agent
can self-provision. For Supabase: `SUPABASE_SERVICE_ROLE_KEY=<service_role / sb_secret_… key>`
in `.env.local`. **Until it's present the suite SKIPS by design** (not fails) — if you see
"N skipped" and "SERVICE_ROLE_KEY is not set", that's the signal the key is missing, not a
bug. After it's provisioned once, every future run is fully hands-off.

## Secret hygiene (non-negotiable)
- **You never read, print, or pass the privileged key.** The *runner* loads it (e.g.
  `process.loadEnvFile('.env.local')` in `playwright.config`). You only invoke
  `npm test`. Do NOT `cat`/`grep`/echo the env file — that trips the secrets guard and
  leaks nothing useful anyway.
- If the key is absent, the suite must **skip gracefully** (`test.skip(!key, …)`), not fail.

## How to run
1. Detect the harness: `playwright.config.*` + a `test` script in `package.json`.
2. Ensure the browser exists: `npx playwright install chromium` (idempotent).
3. Make sure nothing stale holds the dev port (the config's `webServer` builds+starts the
   app; `reuseExistingServer` will grab a wrong server if one is up).
4. Run: `npm test`, or scope it — `npx playwright test --project=admin` (one role) or
   `npx playwright test path/to.spec.ts -g "name"` (one test). Headless by default.
5. On failure, open the trace/screenshot Playwright writes; re-run a genuine flake once
   before reporting red.

## Test-data hygiene
- Assume tests hit the **real** backend. Use **clearly-marked** fixtures (e.g.
  `e2e+admin@…test`, "E2E Test Listing").
- Tear down **everything** you create — rows AND side effects that aren't FK-cascaded
  (uploaded storage objects, external artifacts). Target your own fixtures only; never
  blanket-delete a shared path.

## Adding coverage (the repeatable pattern)
1. Add stable `data-testid`s to the elements you'll drive/assert — mirror the repo's
   existing convention (e.g. `{context}-{action}`: `form-submit-button`, `logo-file-input`).
2. Put the spec under the right auth **project** so it inherits that role's `storageState`.
3. Seed/reset fixture state at the start of each test; clean up after.
4. File uploads: `setInputFiles` the hidden `<input type=file>` (covers click + drag-drop,
   which share the handler). Radix/portal selects: open the trigger, then
   `getByRole('option', { name })`.
5. Assert end-to-end (e.g. publish in admin → the item appears on the public, gated list).

## Canonical reference implementation
`~/MarketsApp` (Supabase + Next.js + Playwright):
- `playwright.config.ts` — `projects` (public/investor/admin) each with a per-role
  `storageState`; env auto-load; `webServer: build && start`.
- `tests/fixtures/global-setup.ts` — `storageStateFromSession()` crafts the SSR cookie/
  localStorage from a service-role-minted session (the OTP-bypass core).
- `tests/e2e/admin.spec.ts` — `adminClient()`/`fixtureIds()` helpers, the
  `test.skip(!serviceRoleKey)` guard, and admin specs (KYC, bids, listing edit→publish,
  logo upload) that run with no human.
