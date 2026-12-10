# Implementation Spec — Accounts and Sign-in

**How a person signs in, how their account is created on first sign-in, how sign-ins are recorded, and the screens for it, across `runpure-ff-backend` and `runpure-ff-frontend`.**

**Date:** 2026-12-10 · **Version:** v1.4 · **Status:** Approved (owner, 2026-12-02), with its [implementation plan](ff-accounts-and-sign-in-spec-implementation-plan.md). Built 2026-12-02 on the `auth` branches (backend `c83824c`, frontend `36b71eb`) and merged (backend PR #11, `270821c`; frontend PR #2); real sign-in not verified (§8). v1.2 build status (2026-12-07): the 500 rule is merged (backend PR #17); the sample session removal is merged (frontend PR #6); the bypass removal and the emulator refusal are merged (backend PR #18). v1.3 (2026-12-10): sign-in failures are logged with their error (§4.2, §4.3, §5.7). v1.4 (2026-12-10, edited in place by the owner's order): an error message in the sign-in box for each failure, loading instead of blank screens, and a 15-second limit (§0.3, §5.1, §5.3, §5.5, §6). Both are on the `signin` branches, not yet merged. A4 is tested with hand-made documents instead of every stored operation (owner, 2026-12-07). v1.2 (2026-12-06), as the owner decided: the local sign-in bypass is removed (§4.4); a server fault in the token check or the account lookup is answered 500, not 401 (§4.2); production refuses to start with the Firebase Auth emulator setting (§4.4); the frontend's sample session is removed (§5.6).
**Requirements:** tracker F03 Application Foundation ([Overview](../prds/00-overview.md)) has no PRD of its own. The requirements are [system design](../design/system-design.md) §3 rows 1–3 and the ADRs in §0.1.
**Builds on:** [`ff-frontend-foundation-spec.md`](ff-frontend-foundation-spec.md) §2, §5 and §6; [`ff-platform-integration-spec.md`](ff-platform-integration-spec.md) §2.
**Code inspected:** backend `7522d79`, frontend `6cd2e23` (2026-12-02).

**Contents:** 0 Decisions · 1 Scope · 2 Journey · 3 Database · 4 Backend · 5 Frontend · 6 Screens · 7 Setup · 8 Tests and acceptance · 9 Build order · 10 Deferred

---

## 0. Decisions

### 0.1 Owner decisions this spec implements

| Source | What it means here |
|---|---|
| [ADR-0015](../design/decisions/ADR-0015-authenticate-users-with-firebase-authentication.md), [ADR-0021](../design/decisions/ADR-0021-sign-in-with-google-and-passwordless-email-link.md) | Google and email link through Firebase; the Admin SDK verifies the token; MySQL stores no name, email or provider data |
| [ADR-0017](../design/decisions/ADR-0017-use-graphql-for-the-backend-api.md) | The sign-in call is a GraphQL mutation sent by POST; no separate endpoint |
| [ADR-0040](../design/decisions/ADR-0040-create-an-account-on-first-sign-in-open-to-anyone.md) | Open sign-up; the backend is called on every sign-in with only the token and decides who is new; retries; blocked without an account |
| [ADR-0041](../design/decisions/ADR-0041-record-every-sign-in-in-user-logins.md) | One `user_logins` row per sign-in |
| [ADR-0042](../design/decisions/ADR-0042-use-the-firebase-uid-as-the-account-id.md) | The Firebase uid is the account ID, `VARCHAR(50)` |
| [ADR-0043](../design/decisions/ADR-0043-name-the-account-tables-users-user-logins-user-platforms-and-user-leagues.md) | Table names |
| Owner, 2026-12-02 | Email link: the email is never in the link. The same browser finishes automatically from the saved email; otherwise a screen asks for the email |
| Owner, 2026-12-02 | The sign-in button is disabled and shows visible progress while the backend works |
| Owner, 2026-12-02 | Role-based permissions deferred until before deployment; `is_operator` is not used by this work, so the column stays, always `false` (§3.2) |
| Owner, 2026-12-03 and 2026-12-10 | Sign-in failures are logged with the error's own message, so they can be found and reproduced, in production too. Never logged: a token, a credential, or a database error's text, which can quote the uid (§4.2, §4.3, §5.7) |
| Owner, 2026-12-03, decided 2026-12-10 | "An error alert like toast or other standard best practice design for feedback should be implemented. The loading should've been implemeneted during onging request as well." Decided: the message shows inside the sign-in box; the wording in §6, from FirebaseUI's and Auth0's messages and published error-message guidance; the account check and `signIn` give up after 15 seconds (§5.3) |
| Owner, 2026-12-06 | No local sign-in bypass: `AUTH_MODE=disabled` and the `local-dev` user are removed. A server fault in the token check is answered 500, not 401. Production refuses to start with `FIREBASE_AUTH_EMULATOR_HOST` set (§4.2, §4.4) |

### 0.2 Details approved with this spec (owner, 2026-12-02)

| ID | Section | Detail |
|---|---|---|
| P1 | §4 | The names: mutation `signIn`; code `ACCOUNT_REQUIRED` on the existing 403; code `SIGN_IN_FAILED` when saving fails |
| P2 | §5.2 | A page reload is not a new sign-in |
| P3 | §5.3 | The numbers: 3 retries after 1, 2 and 4 seconds; 10-second timeout |
| P4 | §2, §6 | Layouts, wording and the route `/sign-in/email`; everyone lands on `/players`, as today |
| P5 | §4.4 | Withdrawn in v1.2 (owner, 2026-12-06): there is no local sign-in bypass |

### 0.3 Gaps left unfixed (owner, 2026-12-02; revised in place by the owner's order, 2026-12-10)

The built code is the approved plan's code. The owner chose to fix none of these.

| Section | What the code does |
|---|---|
| §4.3 | If the account lookup fails, the log can include the uid |
| §6.5 | Keyboard focus is missing on some screens |

v1.4 fixes three gaps formerly listed here (owner's order, 2026-12-10): a blank page when the server never answers, missing progress messages, and no message after a failed Google redirect. v1.2 fixed another: a server setup problem was answered 401, so the person was signed out (owner, 2026-12-06; §4.2).

## 1. Scope

**In:** account creation, sign-in recording, Google and email-link sign-in, the failure screens, sign-out on an invalid token, clearing cached data when the user changes, migration 0019, and the table renames in the Sleeper backend.

**Out:** the 30-minute sign-out ([ADR-0037](../design/decisions/ADR-0037-sign-users-out-after-30-minutes-of-inactivity.md)), role-based permissions, account deletion, the Sleeper screens, and anything in §10.

## 2. Journey

1. The person signs in with Google or an email link. Firebase returns a token.
2. The frontend sends `signIn` with the token and nothing else.
3. The backend verifies the token and reads the user ID and sign-in time from it.
4. In one transaction it adds the `users` row if it's missing, and the `user_logins` row.
5. The frontend goes to `/players`.

| Outcome of the call | What happens |
|---|---|
| Success | Go to `/players` |
| Token refused (401) | Sign out, clear cached data, go to `/sign-in` |
| Still failing after retries, account exists | Go to `/players`; the login is sent again at the next page load |
| Still failing after retries, no account | "Your account isn't set up yet" (§6.4) |
| Still failing after retries, backend unreachable | "Couldn't check your account" (§6.4) |

"Account exists" is found by asking for `me`: data means yes; `ACCOUNT_REQUIRED` means no; anything else means unreachable.

## 3. Database (`sql/0019_accounts.sql`)

Applied by hand (ADR-0011) as a new file, because 0018 has already run in development. **Deploy order:** stop the backend, apply 0019, start the new backend. The old code can't run on the new tables.

**Checked 2026-12-02:** the script below ran on a throwaway MySQL 8.4 database built from `sql/0001`–`0018`, with two users connected to one platform account. Both connections and users survived with the right IDs. The database was dropped.

### 3.1 Script

```sql
-- 1. The connection's user_id becomes the Firebase uid (rows kept).
ALTER TABLE platform_connection
  ADD COLUMN firebase_user_id VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NULL AFTER user_id;
UPDATE platform_connection c JOIN users u ON u.id = c.user_id SET c.firebase_user_id = u.firebase_uid;
ALTER TABLE platform_connection
  DROP FOREIGN KEY fk_platform_connection_user,
  DROP FOREIGN KEY fk_platform_connection_platform_user,
  DROP CHECK ck_platform_connection_disconnected,
  DROP INDEX uq_platform_connection_account,
  DROP COLUMN user_id;

-- 2. users: the Firebase uid is the primary key (ADR-0042).
ALTER TABLE users
  MODIFY COLUMN id INT UNSIGNED NOT NULL,
  DROP PRIMARY KEY,
  DROP INDEX uq_users_firebase_uid;
ALTER TABLE users
  DROP COLUMN id,
  CHANGE COLUMN firebase_uid user_id VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NOT NULL FIRST,
  MODIFY COLUMN created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ADD PRIMARY KEY (user_id);

-- 3. platform_connection -> user_platforms (ADR-0043).
RENAME TABLE platform_connection TO user_platforms;
ALTER TABLE user_platforms
  CHANGE COLUMN firebase_user_id user_id VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NOT NULL AFTER id,
  RENAME INDEX ix_platform_connection_platform_user TO ix_user_platforms_platform_user,
  ADD UNIQUE KEY uq_user_platforms_account (user_id, source_code, source_user_id),
  ADD CONSTRAINT fk_user_platforms_user FOREIGN KEY (user_id) REFERENCES users (user_id) ON DELETE CASCADE,
  ADD CONSTRAINT fk_user_platforms_platform_user FOREIGN KEY (source_code, source_user_id)
    REFERENCES platform_user (source_code, source_user_id) ON DELETE RESTRICT,
  ADD CONSTRAINT ck_user_platforms_disconnected CHECK ((status = 'inactive') = (disconnected_at IS NOT NULL));

-- 4. platform_user_league -> user_leagues (name only, ADR-0043).
RENAME TABLE platform_user_league TO user_leagues;
ALTER TABLE user_leagues
  DROP FOREIGN KEY fk_platform_user_league_platform_user,
  DROP FOREIGN KEY fk_platform_user_league_league;
ALTER TABLE user_leagues
  RENAME INDEX ix_platform_user_league_league TO ix_user_leagues_league,
  ADD CONSTRAINT fk_user_leagues_platform_user FOREIGN KEY (source_code, source_user_id)
    REFERENCES platform_user (source_code, source_user_id) ON DELETE RESTRICT,
  ADD CONSTRAINT fk_user_leagues_league FOREIGN KEY (league_id, source_code)
    REFERENCES fantasy_league (id, source_code) ON DELETE CASCADE;

-- 5. One row per sign-in (ADR-0041).
CREATE TABLE user_logins (
  id           BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id      VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  signed_in_at DATETIME NOT NULL,
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_user_logins_sign_in (user_id, signed_in_at),
  CONSTRAINT fk_user_logins_user FOREIGN KEY (user_id) REFERENCES users (user_id) ON DELETE CASCADE
) ENGINE = InnoDB;
```

### 3.2 Notes

- Account IDs are `VARCHAR(50)` (owner, 2026-12-02). A longer ID is refused, never cut short.
- `users` ends as `user_id` (primary key), `is_operator`, `created_at`, `updated_at`.
- A user's leagues: `user_platforms` (by `user_id`) → `user_leagues` → `fantasy_league`.
- `is_operator` stays because the GraphQL contract and ADR-0017 item 11 use it. No one has it, so `pipelineRuns` and `ingestLedger` are refused to everyone who signs in normally.
- Deleting a user would remove their logins and connections (`ON DELETE CASCADE`). Nothing in this work deletes users.

## 4. Backend

### 4.1 Contract

```graphql
type Mutation {
  "Records this sign-in, creating the account on the first one."
  signIn: User!
}
```

`User.id` keeps its type (`ID!`) and now holds the Firebase uid. The change is additive (ADR-0016). `signIn` takes no arguments, so a client can't supply an ID, a time or a permission.

### 4.2 Who gets through

| Request | Result |
|---|---|
| No token, or an invalid or expired one | 401, as today |
| The server can't check the token (Firebase setup or internal error) or can't look up the account | 500, logged; the person is not signed out. Exception: firebase-admin reports a failure to fetch Google's public keys as a bad token, so that case is 401 |
| Valid token, account exists | Runs |
| Valid token, no account, `signIn` | Runs |
| Valid token, no account, anything else | 403, code `ACCOUNT_REQUIRED` |

- The middleware verifies the token, sets the identity (uid and `auth_time`), then looks up the account.
- A gate before execution refuses a request with no account unless its operation is a mutation whose **only** top-level field is `signIn`. The gate reads the parsed operation, not its name. This is default-deny: a new operation is refused unless it's `signIn`.
- Resolvers get the account through `viewer(ctx)`, which refuses when there is none. Only `signIn` reads the identity.
- `me` is unchanged. Without an account it is refused, not null.
- Every 401 is logged as a warning: a missing header with the request's method and path; a refused Firebase token with Firebase's own message, which says why and never quotes the token; a refused local test token.

### 4.3 `signIn` service

One transaction:

1. `INSERT INTO users (user_id) VALUES (?) ON DUPLICATE KEY UPDATE user_id = user_id`. The primary key is this table's only unique key, so R32 allows it.
2. `INSERT INTO user_logins (user_id, signed_in_at) VALUES (?, ?)`. A duplicate-key error (1062) on `uq_user_logins_sign_in` means it's already recorded, and counts as success. `ON DUPLICATE KEY UPDATE` is not used here (R32: more than one unique key).
3. Commit. A deadlock (1213) is retried once.

- `signed_in_at` is the token's `auth_time`, in seconds, stored as UTC. It is not the time of the call.
- All values are bound parameters.
- A failure answers HTTP 500 with the code `SIGN_IN_FAILED` and logs the database error number only: the error's text can quote the uid.

### 4.4 Other backend changes

- `AppUser` becomes `{ id: string; isOperator: boolean }`, with `id` the uid.
- The platform module uses the new table names and a text user ID. `lockAccountConnections` locks `users` by `user_id`.
- No local sign-in bypass (v1.2): every request needs a valid token. `AUTH_MODE` and the `local-dev` user are removed, and services have no check for them; a caller without an account is stopped by the gate (§4.2). Local development signs in through Firebase.
- In production (`NODE_ENV=production`), the backend refuses to start when `FIREBASE_AUTH_EMULATOR_HOST` is set: with it set, the Admin SDK does not check token signatures.
- The schema check, the source rules test and the platform tests use the new names. `sql/0002_users.sql` is history and stays as it is.
- `schema.graphql` is regenerated. The Sleeper operations don't change.

## 5. Frontend

### 5.1 Session states

| State | Shown |
|---|---|
| Checking | "Loading…" with a spinner |
| Signed out | Sign-in screen |
| Registering (Firebase done, backend call running) | "Signing in…" (§6.1, §6.3) |
| Ready | The app |
| No account | §6.4 |
| Can't check | §6.4 |

### 5.2 When `signIn` is sent

- The frontend keeps the last confirmed sign-in (uid and `auth_time`) in `localStorage`.
- If the current Firebase sign-in is different, `signIn` is sent. If it's the same, nothing is sent. So a page reload isn't a new sign-in, and a sign-in that failed, came back from a redirect or was interrupted is sent at the next load.
- If storage isn't available, it's sent on every load. The database ignores repeats.
- On success the returned user fills the `me` cache, so there's no second request.
- At a later load, the app opens as soon as `me` answers, and an unconfirmed login is sent in the background. If there is no account yet, "Signing in…" shows until that call ends.

### 5.3 Retries

Retried: network errors, timeouts and 5xx. Not retried: 401 and other 4xx. At most 3 retries, after 1, 2 and 4 seconds. Only one `signIn` runs at a time per tab. "Try again" starts a new round.

`signIn` and the account check (`me`) each give up after 15 seconds. `me` is retried once, then §6.4 "Can't check" shows.

### 5.4 Sign-in methods

- **Google:** pop-up. If the pop-up is blocked, redirect (foundation spec §5). Closing the pop-up is not an error. *To check in the build:* some browsers block third-party storage, so the redirect may need the sign-in domain to match the app's domain.
- **Email link, sending:** `sendSignInLinkToEmail` to `<origin>/sign-in/email`, with `handleCodeInApp`. The address holds no email. The email is saved in `localStorage`.
- **Email link, opening:** `/sign-in/email` checks the link. If the saved email is there, it finishes automatically. If not, it asks. The saved email is deleted on success and on sign-out, and the link's code is removed from the address bar.

### 5.5 Clearing data

- Cached data is cleared whenever the Firebase user changes or ends, not only on the Sign out button (ADR-0001).
- Any 401 from the API signs out and goes to `/sign-in`, which says why (§6.1).
- A 403 `ACCOUNT_REQUIRED` at any time shows §6.4.
- `GqlError` gains the HTTP status and the error code.

### 5.6 Missing Firebase settings (v1.2)

There is no sample session (owner, 2026-12-06). Without the four Firebase settings, the sign-in screen says the build is missing its Firebase settings and offers no way to sign in.

### 5.7 Failures in the browser console (v1.3)

Each failure is written to the browser console with the error itself: Google sign-in (a closed popup is not a failure), sending or opening the email link, recording the sign-in and each retry of it, Try again, and an API request that fails (its operation, status, error code and whether a token was sent) or gets no answer. A blocked popup and a sign-out after a 401 are warnings. Nothing is sent anywhere.

## 6. Screens

Reuses the existing sign-in panel, buttons, error box and status panel styles and the design tokens. New: an "or" divider, an email field and a spinner.

### 6.1 Sign in (`/sign-in`)

```
┌─────────────────────────────────┐   While working:
│            Sign in              │   ┌─────────────────────────────┐
│  New here? This creates your    │   │ ◌ Signing in…   (disabled)  │
│  account.                       │   └─────────────────────────────┘
│  [ Continue with Google       ] │
│  ───────────── or ───────────── │
│  Email                          │
│  [ you@example.com            ] │
│  [ Email me a sign-in link    ] │
└─────────────────────────────────┘
```

- Both buttons and the field are disabled while one method is working. The one in use shows the spinner. The footer's "invite only" line is removed.
- Email checked before sending: "Enter an email address in the correct format, like name@example.com"
- Every message shows inside the sign-in box (`role="alert"`) until the next attempt. Firebase's own text and the error codes go to the browser console only (§5.7).

| Problem | Message |
|---|---|
| Google pop-up closed or replaced by you (`auth/popup-closed-by-user`, `auth/cancelled-popup-request`) | None |
| Google pop-up blocked (`auth/popup-blocked`) | None: it switches to a redirect |
| Google sign-in failed for another reason, including after a redirect | "Google sign-in didn't finish. Try again." |
| Email couldn't be sent, for a reason with no message of its own | "We couldn't send the link. Try again." |
| No connection (`auth/network-request-failed`) | "Can't connect. Check your internet connection and try again." |
| Too many attempts (`auth/too-many-requests`) | "Too many sign-in attempts. Wait a few minutes, then try again." |
| Daily email limit reached (`auth/quota-exceeded`) | "We can't send more sign-in emails right now. Use Google, or try again tomorrow." |
| Account disabled in the Firebase console (`auth/user-disabled`) | "This account has been disabled." |
| Browser blocks storage or cookies (`auth/web-storage-unsupported`) | "This browser is blocking sign-in. Allow cookies for this site, or use another browser." |
| Setup problem (`auth/unauthorized-domain`, `auth/operation-not-allowed`, `auth/internal-error`) | "Something went wrong on our side. Try again later." |
| The API refused a new sign-in (401) | "We couldn't sign you in. Try again." |
| The API refused someone already signed in (401) | "Your session has ended. Sign in again." |

### 6.2 Link sent (same panel)

```
│        Check your email         │
│  We sent a sign-in link to      │
│  you@example.com. Open it on    │
│  this device to sign in         │
│  automatically.                 │
│  [ Use a different email ]      │
```

### 6.3 Opening the link (`/sign-in/email`)

| State | Shown |
|---|---|
| Same browser | "◌ Signing in…", then the app. No click |
| Different device or browser, or no saved email | "Confirm your email": field, "Sign in" button, "Enter the email address the link was sent to." |
| Email doesn't match | "That email doesn't match the sign-in link. Enter the email the link was sent to." The field stays |
| Link old, used or broken | "This sign-in link has expired or was already used. Send yourself a new one." Button: "Get a new link" → `/sign-in` |
| No connection | "Can't connect. Check your internet connection and try again." with "Try again" |
| Another Firebase failure with its own message (§6.1) | That message; the field stays |
| The API refused the sign-in (401) | Goes to `/sign-in`, which says why |
| Already signed in | Goes to the app |

### 6.4 After sign-in fails to finish

| Screen | Text | Buttons |
|---|---|---|
| No account | "Your account isn't set up yet" / "You're signed in, but we couldn't finish creating your account. No data is shown until it's done." | Try again (with spinner), Sign out |
| Can't check | "Couldn't check your account" / the reason: "Can't connect. Check your internet connection and try again." (no answer, or none within 15 seconds), "Something went wrong on our side. Try again later." (5xx) or "Too many requests. Wait a minute, then try again." (429) | Try again, Sign out |

### 6.5 Accessibility and layout

Works at phone width. Every field has a label. Errors use `role="alert"`, progress uses `role="status"`, and busy buttons set `aria-busy`. Focus moves to the new heading when the panel changes. The spinner respects reduced motion.

## 7. Setup (owner)

1. Firebase console: turn on Google and Email link; keep one account per email; check that `localhost` is an authorized domain.
2. Frontend `.env.local`: the four public Firebase settings and the API data source.
3. Backend: the service-account key (the JSON Firebase downloads) in the `FIREBASE_SERVICE_ACCOUNT` setting (owner, 2026-12-02; replaces a key file's path). Local development needs it too: there is no bypass (v1.2).
4. Development database: back it up, stop the backend, apply `sql/0019_accounts.sql`.

Spark sends 5 sign-in emails a day, so email-link tests are limited. Automated tests don't use Firebase.

## 8. Tests and acceptance

| # | Done when | How checked |
|---|---|---|
| A1 | First sign-in creates one `users` and one `user_logins` row; later sign-ins add only logins | Backend integration test; real sign-in |
| A2 | The same sign-in sent twice, or twice at once, leaves one row of each | Integration test, concurrent |
| A3 | If the login insert fails, the account row isn't saved | Integration test |
| A4 | Without an account, every stored operation except `signIn` is refused with 403, and so is a document that puts another field beside `signIn` | Integration test with hand-made documents: aliases, fragments, inline fragments, a query named `signIn`, introspection, and `signIn` beside another field. The account check reads each operation's shape, not its name, so these cover every stored operation (owner, 2026-12-07) |
| A5 | No, broken or expired token → 401 and nothing written | Test |
| A6 | An extra ID or operator flag in the request changes nothing; SQL-like text as a uid is stored as plain text | Negative tests |
| A7 | One user can't read another's connections after the rename | Existing platform tests, updated |
| A8 | Migration 0019 keeps existing connections, and a fresh database matches | Schema check; CI builds from `sql/` |
| A9 | The button is disabled with a spinner; a double click sends one call | Frontend test |
| A10 | Retries as §5.3, then the right outcome of §2 | Frontend tests with a fake clock |
| A11 | Reload after success sends nothing; reload after a failure sends again | Frontend test |
| A12 | Email link: automatic on the same browser; asks elsewhere; wrong email, old link and daily limit show §6 messages | Frontend tests; one real run of each main path |
| A13 | Changing user, or a 401, clears cached data | Frontend tests |
| A14 | Google and email link with the same address reach one account | Real sign-in, recorded by the owner |
| A15 | A fault in the token check other than a bad token, or a failed account lookup → 500 with a generic body, not 401 (v1.2) | Backend unit test |
| A16 | No request gets through without a token, in any environment; with `NODE_ENV=production`, startup fails when `FIREBASE_AUTH_EMULATOR_HOST` is set (v1.2) | Backend unit tests |

Existing checks must also pass: backend lint, typecheck, test and audit; frontend format, lint, typecheck, test, build and audit.

## 9. Build order

Every step, with its code: [implementation plan](ff-accounts-and-sign-in-spec-implementation-plan.md).

1. **Backend:** B1 database, B2 account ID and names, B3 token check and gate, B4 sign-in call, B5 tests.
2. **Frontend:** F1 API layer, F2 helpers, F3 session, F4–F6 screens, F7 tests. The screens can start at once on sample data.
3. **Verify:** real sign-in and A1–A14.

The backend ships before the frontend (ADR-0016).

## 10. Deferred

| When | What |
|---|---|
| Before deployment | Firebase App Check, API key limits, billing alerts, role-based permissions |
| At deployment | `TRUST_PROXY`, if the host uses a proxy |
| Go-live | Firebase Blaze considered; the disconnect-and-delete choice (ADR-0034) |
| Near deployment | How long login rows are kept; whether users can delete their account |
| Hardening | A separate limit on sign-in calls; cutting off disabled accounts at once (`checkRevoked`) |
| Second backend instance | Shared store for rate limits |
| No date | 30-minute inactivity sign-out (ADR-0037) |
