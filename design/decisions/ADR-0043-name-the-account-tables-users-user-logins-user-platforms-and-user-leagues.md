# ADR-0043: Name the account tables users, user_logins, user_platforms and user_leagues

**Status:** Accepted
**Date:** 2026-12-02
**Implementation started:** 2026-12-02
**Deciders:** William Sanchez

## Context

On 2026-12-02 the development database had 41 tables: 40 with singular names, and `users`. Migration 0018 created `platform_connection` (a Runpure user's platform accounts) and `platform_user_league` (the leagues a platform account is in).

## Decision

**The account tables are named `users`, `user_logins`, `user_platforms` and `user_leagues`. Every other table keeps its name.**

- `user_platforms` replaces `platform_connection`. It holds the user's ID on each connected platform, with foreign keys to `users` and to the platform account, which references the platform (`source`).
- `user_leagues` replaces `platform_user_league`. Only the name changes.
- Their keys and constraints are renamed to match.

## Options Considered

### Option A — Plural names for the account tables only (chosen)
| Dimension | Assessment |
|---|---|
| Consistency | The account tables match each other |
| Work | Two renamed tables and one new one |

### Option B — Only some plural
Not chosen by the project owner.

### Option C — Plural names for all tables
Would rename 40 tables across the data pipeline. Not chosen by the project owner.

## Consequences

**Easier:** account data is easy to spot by name.

**Harder / to revisit:**
- Two naming styles in one database.
- `user_leagues` is keyed by platform account and has no Runpure `user_id`. A user's leagues are found through `user_platforms`.

## Relationship to other decisions

- Depends on [ADR-0042](ADR-0042-use-the-firebase-uid-as-the-account-id.md).
- Consistent with [ADR-0034](ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md): the renamed tables work as before.
