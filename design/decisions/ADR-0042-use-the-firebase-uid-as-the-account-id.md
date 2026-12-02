# ADR-0042: Use the Firebase uid as the account ID

**Status:** Accepted
**Date:** 2026-12-02
**Revised:** 2026-12-02, in place, at the owner's direction (not finalized): account IDs are `VARCHAR(50)`. Earlier version the same day: up to 128 characters.
**Implementation started:** 2026-12-02
**Deciders:** William Sanchez

## Context

`users` had a numeric `id` and a unique `firebase_uid`. `platform_connection.user_id` referenced the numeric `id`. Both tables were empty in the development database on 2026-12-02, and nothing is deployed.

## Decision

**The Firebase uid is the one account ID. It is the primary key of `users`, named `user_id`, and every account-owned row stores it as `user_id`.**

The numeric `users.id` and the separate `firebase_uid` column are removed. Account IDs are `VARCHAR(50)`; foreign keys to `users` use the same column type.

## Options Considered

### Option A — Firebase uid as the primary key (chosen)
| Dimension | Assessment |
|---|---|
| Identifiers per account | One: the same in Firebase, the token and MySQL |
| Lookups | No translation from uid to a numeric ID |
| Key size | Up to 50 ASCII characters instead of 4 bytes |

### Option B — Keep the numeric ID
Claude's first recommendation. Not chosen by the project owner.

## Consequences

**Easier:** the uid in a verified token is the account ID. The E09 token subject matches it too.

**Harder / to revisit:** longer keys in account-owned tables. An ID over 50 characters is refused. If the app leaves Firebase, the next provider must keep these IDs, or every account-owned row is migrated.

## Relationship to other decisions

- Consistent with [ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md) item 4 (accounts keyed to the Firebase uid; account-owned rows carry `user_id`) and [ADR-0001](ADR-0001-design-for-multiple-users-from-day-one.md).
- Consistent with [ADR-0039](ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md), whose token subject is the Firebase uid.
