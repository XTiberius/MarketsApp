---
name: supabase-sql-apply
description: >-
  Apply SQL — migrations, grants, RLS/storage policies — to a REMOTE Supabase
  project safely, without ever using the secret service-role key or DB password.
  Two paths: the LINKED CLI (preferred, hands-off via `supabase db push`) and the
  dashboard SQL editor (fallback). Use when: running/repairing Supabase
  migrations, hitting "permission denied for table X", "must be owner of table
  objects", "new row violates row-level security policy", a paused project
  (NXDOMAIN on *.supabase.co), or any change to a remote Supabase database.
---

# supabase-sql-apply

**Never use the service-role key or DB password directly** — they are secrets
(`~/.claude/SECURITY.md`). Both paths below keep the secret out of the agent's hands.

## Path A — linked Supabase CLI (preferred; hands-off)

Once the project is linked, the agent applies migrations itself with
`supabase db push`. The human does a one-time auth; the CLI holds the credential —
the agent never sees it.

**One-time setup**
1. Install the CLI (`brew install supabase/tap/supabase`, or the platform equivalent).
2. **Human** runs, in the project dir: `supabase login` (browser), then
   `supabase link --project-ref <ref>`. Link may prompt for the DB password — it
   goes **into the CLI, never to the agent**, and is cached for a working connection.
3. **Adopt an existing, manually-migrated DB — the common trap.** If migrations were
   applied by hand, the remote has **no migration history**: `supabase migration list`
   shows the Remote column empty even though the tables exist. A blind `db push` would
   try to re-run `create table …` and fail. So **baseline first** — record the
   already-present migrations as applied *without running them*:
   `supabase migration repair --status applied <v1> <v2> …`
4. **Heal inconsistent state with one idempotent "ensure" migration.** Manual
   application is often *partial* (some grants/policies missing). Write a single
   idempotent reconcile migration that re-asserts the needed grants/policies, then
   push it — the real DB ends in the correct state regardless of what the baselined
   history claims.

**Forever after:** write a migration file → `supabase db push`. Fully hands-off.

**CLI gotchas**
- `db push` lists the pending migrations and asks to confirm — review before confirming.
- `storage.objects` policies **do** apply via `db push` (admin connection) — unlike the
  SQL editor (Path B).
- `supabase/.temp` holds the link/connection state — **gitignore it; never commit**.
- **NEVER `supabase db reset` on a remote with real data — it wipes the database.**
- Non-timestamp migration names (e.g. `001_…`) aren't accepted by every CLI version —
  check `supabase migration list` first; rename to `<timestamp>_name.sql` if rejected.

## Path B — dashboard SQL editor (fallback)

When the CLI can't be linked (no access, a true one-off). The agent can't reach the
DB, so **hand the human the exact SQL to paste** (not "open file X"): dashboard →
**SQL Editor → New query → Run**. Then **verify for real** against the app (curl the
anon route / reload) — never assume success.

**SQL-editor gotchas**
- **Whole script = one transaction.** Any statement failing rolls back EVERYTHING —
  including grants that "succeeded" earlier. Split risky statements from the grants you
  actually need.
- **`storage.objects` policies fail here** (`must be owner of table objects`). Apply
  them via Path A or the dashboard **Storage → Policies** UI, not the SQL editor.

## Idempotency (both paths — so re-runs and reconciles are safe)
- Grants: `grant …` is a harmless no-op if already present.
- Policies: `drop policy if exists "<name>" on <table>;` then `create policy …`.
- Conditional DDL: `do $$ begin if not exists (…) then … end if; end $$;`.
- Avoid bare `create table` / `alter table add column` in a reconcile — use `if not exists`.

## Diagnosis cheat-sheet
- **`permission denied for table X`** → missing **GRANT** (table-privilege layer, checked
  *before* RLS). Fix with `grant … to anon|authenticated`, **not** by editing RLS — RLS
  only filters rows, it never grants table access.
- **`new row violates row-level security policy`** → missing/incorrect **RLS policy**
  (often a `storage.objects` insert policy) — a different layer than the grant error above.
- **`must be owner of table objects`** → creating a storage policy via the SQL editor; use
  the CLI / Storage UI instead.
- **`getaddrinfo ENOTFOUND <ref>.supabase.co` / NXDOMAIN** → project **paused or deleted**
  (free tier auto-pauses). Human resumes it in the dashboard; recreate + repoint env if deleted.
