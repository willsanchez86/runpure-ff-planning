# Accounts and Sign-in — Implementation Checklist

**Date:** 2026-12-02 · **Status:** Proposed, with [the spec](ff-accounts-and-sign-in-spec.md) it builds. No step has started.
**Work item:** tracker F03 · **Branch:** `auth` in all three repos · **Acceptance:** A1–A14, spec §8.

**Order**

| Phase | Needs first | Result |
|---|---|---|
| 0 Planning | — | Spec approved and on `main` |
| B1 Database and renames | 0 | Same behavior, new tables and IDs |
| B2 Sign-in call | B1 | Accounts created and sign-ins recorded |
| F1 Contract | B2 | Frontend can call `signIn` |
| F2 Session | F1 | Retries, 401, 403 and cache clearing |
| F3 Screens | 0 (sample data), F2 (real data) | Every screen in spec §6 |
| V Verify | B2, F3 | Real sign-in works |

**Every commit:** auth changes only; stage files by name; run that repo's checks first. Never push to `main`, merge, force-push or use `--no-verify`. The owner opens and merges pull requests.

| Repo | Checks |
|---|---|
| Planning | `node .claude/skills/doc-check/check.mjs` |
| Backend | `npm run lint`, `npm run typecheck`, `npm test` (with `TEST_DATABASE_URL`), `npm run schema` leaves no unexpected change, `npm audit --omit=dev` |
| Frontend | `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`, `npm audit --omit=dev --audit-level=high` |

---

## Phase 0 — Planning

- [x] **0.1** ADR-0040 to ADR-0043 written; ADR-0021 revised
- [x] **0.2** Spec and affected documents updated
- [x] **0.3** Migration script run on a throwaway database
- [ ] **0.4** Owner approves the spec; its status changes to Approved
- [ ] **0.5** Owner merges the planning pull request (the backend and frontend build only from planning `main`)

## Phase B1 — Database and renames (backend, one commit)

Code and tables change together; neither works without the other.

**Database**
- [ ] **B1.1** Add `sql/0019_accounts.sql` with the script in spec §3.1
- [ ] **B1.2** `sql/README.md`: describe 0019, its deploy order (stop the backend, apply, start the new backend) and the backup

**Account ID becomes text**
- [ ] **B1.3** `src/modules/account/model/user.model.ts`: `AppUser = { id: string; isOperator: boolean }`; `findUserByFirebaseUid` becomes `findUser(pool, userId)`, reading `users` by `user_id`
- [ ] **B1.4** `src/middleware/auth.ts`: use `findUser`; the local bypass user becomes `{ id: 'local-dev', isOperator: true }`
- [ ] **B1.5** `src/modules/platform/`: every Runpure `userId: number` becomes `string`
  - `model/connection.model.ts`, `model/read.model.ts`
  - `service/connection.service.ts` (the cooldown map too), `service/league-view.service.ts`
- [ ] **B1.6** `service/connection.service.ts`: `requireAccount` checks for `local-dev` instead of `0`
- [ ] **B1.7** `src/jobs/spike-yoga.ts`: use a text ID

**New table names**
- [ ] **B1.8** `platform_connection` → `user_platforms` in `connection.model.ts`, `read.model.ts`, `league-view.service.ts`
- [ ] **B1.9** `platform_user_league` → `user_leagues` in `connection.model.ts`, `league.model.ts`, `read.model.ts`
- [ ] **B1.10** `lockAccountConnections` locks `users` by `user_id`
- [ ] **B1.11** `model/db.ts`: `uq_platform_connection_account` → `uq_user_platforms_account`

**Tests**
- [ ] **B1.12** `schema.integration.test.ts`: new names; add `user_logins`; foreign keys 127 → 128; check the type of every `user_id` against `users.user_id`
- [ ] **B1.13** `pipeline.rules.test.ts`: the no-`ON DUPLICATE KEY` rule covers `user_platforms` and `user_logins`
- [ ] **B1.14** `platform.integration.test.ts`, `pipeline.graphql.test.ts`: new names and text IDs. The tests for one user not reading another's data stay (A7)
- [ ] **B1.15** Migration test on a throwaway database built from 0001–0018 with rows in it: connections and users keep their data (A8)
- [ ] **B1.16** Search: no `platform_connection`, `platform_user_league`, `firebase_uid` or `users.id` left outside `sql/0002`, `sql/0018` and `sql/0019`

**Done when:** all checks pass, and `schema.graphql` has not changed.

## Phase B2 — Sign-in call (backend)

**Identity and access (commit 1)**
- [ ] **B2.1** `src/middleware/auth.ts`: verify the token, set `req.identity = { uid, authTime }`, then look up `req.user`, which may be missing. Still 401 for no token or a bad one. The JSON 403 is removed; B2.3 replaces it
- [ ] **B2.2** `src/graphql/server.ts` and `builder.ts`: the context carries `identity`; reading `user` without an account throws `ACCOUNT_REQUIRED`, as a second lock behind the gate
- [ ] **B2.3** New `src/graphql/account-gate.ts`, a Yoga plugin that runs before execution. With no account, it refuses unless the document has one operation, a mutation, whose only top-level selection is the field `signIn` (no fragment at the top). Refusal: HTTP 403, code `ACCOUNT_REQUIRED`
- [ ] **B2.4** The token check and account lookup can be replaced in tests, so no test needs Firebase

**Recording (commit 2)**
- [ ] **B2.5** Move `inTransaction` from the platform module to `src/db/transaction.ts`; no behavior change
- [ ] **B2.6** `user.model.ts`: `insertUserIfMissing` and `insertLogin`, with bound parameters. A duplicate on `uq_user_logins_sign_in` means already recorded; any other error is thrown
- [ ] **B2.7** New `src/modules/account/service/sign-in.service.ts`: both writes in one transaction; `signed_in_at` from `authTime`, in UTC; one retry on a deadlock; returns the user. Under the local bypass it writes nothing
- [ ] **B2.8** `account.graphql.ts`: `signIn: User!`, no arguments; `User.id` is the uid
- [ ] **B2.9** Run `npm run schema`; commit `schema.graphql`

**Tests**
- [ ] **B2.10** First sign-in, later sign-in, same sign-in twice, and two at once (A1, A2)
- [ ] **B2.11** A failed login insert saves no account (A3)
- [ ] **B2.12** No account: every stored operation except `signIn` gets 403. So do: `signIn` with another field, `signIn` inside a fragment, two operations in one document, a query named `signIn`, and introspection (A4)
- [ ] **B2.13** No token, broken token, expired token: 401, and nothing written (A5)
- [ ] **B2.14** An ID or operator flag in the request changes nothing; SQL-like text as a uid is stored as plain text (A6)
- [ ] **B2.15** The log holds no token or uid

**Documents**
- [ ] **B2.16** Backend `README.md`: sign-in, 401 and 403 rules, the local bypass

**Done when:** all checks pass; the only change to `schema.graphql` is `signIn`, plus any `User.id` description.

## Phase F1 — Contract (frontend, plus one backend file)

- [ ] **F1.1** `npm run schema:pull` (also brings in the Sleeper types; nothing uses them yet)
- [ ] **F1.2** New `graphql/signIn.graphql`; run `npm run codegen`
- [ ] **F1.3** `npm run persisted:copy`; commit the backend's `persisted/frontend.json` on its `auth` branch
- [ ] **F1.4** `src/lib/api/contract.ts`, `apiSource.ts`, `sources.ts`: add `signIn(): Promise<Me>`; the sample source returns the sample user
- [ ] **F1.5** `src/lib/api/gql.ts`: `GqlError` gains `status` and `code`, read from failed responses too; add a timeout option
- [ ] **F1.6** Tests in `gql.test.ts`: 401, 403 with a code, 500, timeout, network failure

## Phase F2 — Session (frontend)

**Sending and retrying**
- [ ] **F2.1** New `src/lib/auth/signInRecord.ts`: read, save and clear the last confirmed sign-in (uid and `auth_time`) in `localStorage`; works when storage is blocked
- [ ] **F2.2** New `src/lib/auth/recordSignIn.ts`: one call at a time; 10-second timeout; 3 retries after 1, 2 and 4 seconds for network errors, timeouts and 5xx only
- [ ] **F2.3** `AuthProvider.tsx`: states `loading`, `signedOut`, `registering`, `signedIn`; add `retrySignIn`

| Situation | What `AuthProvider` does |
|---|---|
| New sign-in | `registering` → call → fill the `me` cache → `signedIn` |
| New sign-in, call fails after retries | `signedIn`; `AccountGate` asks for `me` and shows the right screen |
| Reload, sign-in confirmed | `signedIn`; no call |
| Reload, sign-in not confirmed | `signedIn`; call in the background |

**Reacting to the API**
- [ ] **F2.4** 401 from any request: sign out, clear cached data, go to `/sign-in`
- [ ] **F2.5** 403 `ACCOUNT_REQUIRED` from any request: show "Your account isn't set up yet"
- [ ] **F2.6** Clear cached data whenever the Firebase user changes or ends
- [ ] **F2.7** `queryClient.ts`: don't retry 4xx

**Tests**
- [ ] **F2.8** Retry timing with a fake clock; no retry on 401 or 403 (A10)
- [ ] **F2.9** Reload after success sends nothing; reload after failure sends again (A11)
- [ ] **F2.10** Changing user, ending the session and a 401 each clear cached data (A13)

## Phase F3 — Screens (frontend)

**Shared**
- [ ] **F3.1** `src/components/Spinner.tsx`, respecting reduced motion
- [ ] **F3.2** `src/lib/auth/authErrors.ts`: Firebase error → message (spec §6.1, §6.3)
- [ ] **F3.3** `src/lib/auth/emailLink.ts`: send the link, save and delete the email, check and finish the link

**Sign-in page** (`src/app/sign-in/page.tsx`)
- [ ] **F3.4** Google button, "or" divider, email form; the invite-only line removed
- [ ] **F3.5** Busy state: everything disabled, spinner and "Signing in…" on the one in use
- [ ] **F3.6** "Check your email" panel with "Use a different email"
- [ ] **F3.7** Google: pop-up, redirect if blocked, no error when the user closes it

**Email link page** (new `src/app/sign-in/email/page.tsx`)
- [ ] **F3.8** Same browser: finishes automatically
- [ ] **F3.9** Otherwise: asks for the email
- [ ] **F3.10** Wrong email, old or used link, no connection, already signed in
- [ ] **F3.11** Remove the link's code from the address bar

**When sign-in can't finish** (`AccountGate.tsx`)
- [ ] **F3.12** "Your account isn't set up yet": Try again (with spinner), Sign out
- [ ] **F3.13** "Couldn't check your account": Try again, Sign out

**Tests**
- [ ] **F3.14** `sign-in/page.test.tsx` updated; a double click sends one call (A9)
- [ ] **F3.15** Tests for the email page, each message, and both failure screens (A12)
- [ ] **F3.16** In the browser: phone and desktop width, keyboard only, focus, spec §6.5

## Phase V — Verify

**Setup (owner)**
- [ ] **V1** Firebase: Google and Email link on; one account per email; `localhost` allowed
- [ ] **V2** Frontend `.env.local`: Firebase settings and the API data source
- [ ] **V3** Backend: key file outside the repo, `GOOGLE_APPLICATION_CREDENTIALS` set, sign-in bypass off
- [ ] **V4** Back up the development database, stop the backend, apply `0019`, start the new backend

**Real sign-in**
- [ ] **V5** Google, first time: one account row, one login row (A1)
- [ ] **V6** Reload: no new login row. Sign out and in: one more (A1, A11)
- [ ] **V7** Email link, same browser: no extra click. Other browser: asks for the email (A12; Spark sends 5 emails a day)
- [ ] **V8** Same address by Google and email link: one account (A14)
- [ ] **V9** Backend stopped during a first sign-in: retries, then "Couldn't check your account"; backend started: Try again works (A10)
- [ ] **V10** Account row missing and the sign-in call failing: "Your account isn't set up yet"; Try again creates it (A10)

**Review and close**
- [ ] **V11** Independent security review of the token check, gate, `signIn` and email link; findings fixed
- [ ] **V12** Every acceptance item A1–A14 has evidence
- [ ] **V13** Specs marked built and verified; **Implementation started** lines added to ADR-0021 and ADR-0040 to ADR-0043
- [ ] **V14** Pull requests, merged by the owner in this order: backend, then frontend. Each lists this spec under `Implements:`
