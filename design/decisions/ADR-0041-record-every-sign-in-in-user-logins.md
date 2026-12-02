# ADR-0041: Record every sign-in in user_logins

**Status:** Accepted
**Date:** 2026-12-02
**Implementation started:** 2026-12-02
**Deciders:** William Sanchez

## Context

Decision-log open question 10 asks which user actions are recorded in the database. Firebase ID tokens carry `auth_time`, the time the user signed in. It stays the same when the token is refreshed (type definitions of the backend's `firebase-admin`, read 2026-12-02).

## Decision

**Every sign-in adds one row to `user_logins`.**

- Columns: `id` (primary key), `user_id`, `signed_in_at`, `created_at`, `updated_at`.
- `user_id` is a foreign key to `users`. `signed_in_at` is the sign-in time from the Firebase token.
- `user_id` and `signed_in_at` together are unique, so a retry can't record the same sign-in twice.

## Options Considered

### Option A — Every sign-in (chosen)
| Dimension | Assessment |
|---|---|
| History | Every sign-in, per user |
| Retries | Harmless: the same sign-in has the same `signed_in_at` |
| Cost | One small row per sign-in |

### Option B — Account creation only
Not chosen by the project owner.

### Option C — Unique on `user_id` and `created_at`
The owner's first version. A retry one second later would record the same sign-in twice, and the database sets `created_at` ([ADR-0029](ADR-0029-give-every-table-created-at-and-updated-at-columns-set-by-the-database.md)). Replaced by `signed_in_at`.

## Consequences

**Easier:** sign-in history can be queried, and recording it twice does no harm.

**Harder / to revisit:** rows accumulate. How long they are kept is decided near deployment.

## Relationship to other decisions

- Answers the sign-in part of open question 10. Its change-log part stays open.
- Depends on [ADR-0040](ADR-0040-create-an-account-on-first-sign-in-open-to-anyone.md), [ADR-0042](ADR-0042-use-the-firebase-uid-as-the-account-id.md) and [ADR-0029](ADR-0029-give-every-table-created-at-and-updated-at-columns-set-by-the-database.md).
