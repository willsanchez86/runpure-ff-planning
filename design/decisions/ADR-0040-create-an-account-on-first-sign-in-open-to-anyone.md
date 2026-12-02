# ADR-0040: Create an account on first sign-in, open to anyone

**Status:** Accepted
**Date:** 2026-12-02
**Implementation started:** 2026-12-02
**Deciders:** William Sanchez

## Context

Accounts existed only when someone inserted a `users` row by hand. [ADR-0021](ADR-0021-sign-in-with-google-and-passwordless-email-link.md) deferred how accounts are created to the real-league-integration phase (decision-log open question 10), which has now started.

Facts on 2026-12-02, from the code:
- The backend answers 403 to a valid Firebase token that has no `users` row (`src/middleware/auth.ts`).
- The frontend shows that 403 as "Couldn't check your account" with a Retry button, so its "account isn't set up" screen can't be reached.

## Decision

**The first sign-in creates the account, and sign-up is open to anyone.**

1. The frontend calls the backend on every sign-in and sends only the Firebase ID token.
2. The backend verifies the token with the Firebase Admin SDK ([ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md)) and takes the user ID from it. Nothing else the frontend sends sets an ID or a permission.
3. The backend decides who is new by looking in the database. A new user gets an account row and a login row, both or neither. An existing user gets a login row only ([ADR-0041](ADR-0041-record-every-sign-in-in-user-logins.md)).
4. The frontend redirects after the backend succeeds, and retries automatically if the call fails. The sign-in button is disabled and shows that work is in progress.
5. The "account isn't set up" screen appears only when registration failed, and lets the user try again. If the call failed but the account exists, the user goes in and the login is recorded later.
6. A signed-in person with no account is refused everything except the sign-in call.

The call is a GraphQL operation, which follows from [ADR-0017](ADR-0017-use-graphql-for-the-backend-api.md).

**Protections**
- **Now:** items 2, 3 and 6, and database keys that block duplicates.
- **Before deployment:** Firebase App Check, API key limits, billing alerts and role-based permissions.
- **Hardening phase:** a separate limit on sign-in calls, and cutting off disabled accounts at once.
- **Not adopted:** a daily cap on new accounts, a verified-email check, and a wait between sign-in emails.

## Options Considered

### Option A — Open sign-up, created on first sign-in (chosen)
| Dimension | Assessment |
|---|---|
| Steps for the user | Sign in once |
| Manual work for the owner | None |
| Half-finished sign-up | Repaired by the next sign-in call, because the database decides who is new |
| Abuse exposure | Anyone can create an account; the protections above apply |

### Option B — Single-use invite links
Not chosen by the project owner.

### Option C — Email allowlist
Would store emails in MySQL, which ADR-0021 excludes. Not chosen by the project owner.

### Option D — The frontend decides who is new
The owner's first version. Firebase reports an account as new only once, so closing the tab between Firebase sign-up and the backend call would leave a user who could never register. Replaced by item 3.

## Consequences

**Binding constraints:** every operation except the sign-in call stays refused for a token with no account.

**Easier:** no manual SQL; the owner uses the same path as everyone else.

**Harder / to revisit:**
- Anyone can create rows in `users`. For now the only backend limit is the general one: 300 requests per minute per IP address.
- The protections cover our database. Someone can still create a Firebase account without calling the backend.
- Firebase's free Spark plan sends 5 sign-in emails a day. Moving to Blaze is considered at go-live.
- Revisit on signs of abuse, and at the deployment-readiness review.

## Relationship to other decisions

- Answers the account-creation part of open question 10.
- Depends on [ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md) and [ADR-0017](ADR-0017-use-graphql-for-the-backend-api.md).
- [ADR-0021](ADR-0021-sign-in-with-google-and-passwordless-email-link.md) is revised in place: account creation is no longer manual.
- Consistent with [ADR-0001](ADR-0001-design-for-multiple-users-from-day-one.md) and [ADR-0034](ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md), whose deletion choice is still required before live users.
- Consistent with [ADR-0039](ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md), whose token subject is the Firebase uid.

## Sources

- [Firebase: Authentication limits](https://firebase.google.com/docs/auth/limits) (read 2026-12-02): 5 sign-in emails a day on Spark, 25,000 on Blaze.
