# ADR-0046: Keep one league-agnostic watch list per account

**Status:** Accepted
**Date:** 2026-12-01 (E09 plan Revision 3: D1–D3); team defenses and signed-out access decided 2026-12-02 · recorded and text approved 2026-12-02
**Implementation started:** 2026-12-02
**Deciders:** William Sanchez

## Context

Users want to star players in the Player explorer and reach the same list through AI clients. Players are rows of `player`. Team defenses are not: the API builds them from `team`, with IDs such as `DEF-KC`. The platform tables already store a reference to either kind as two nullable foreign keys (`fantasy_roster_slot.gsis_id` and `team_abbr`, migration 0018).

## Decision

**Each account has one watch list, independent of any league, that can hold players and team defenses.**

1. The list belongs to the signed-in account and is stored in MySQL. The app and the MCP server use the same backend operations.
2. An entry refers to a player **or** a team defense. Foreign keys keep it valid, and an account holds each entry once. The public ID is the existing one (`gsis_id` or `DEF-<team>`).
3. Signed-out users have no access to it.
4. Notes, tags, several lists, alert rules and saved views are not part of it.

Columns and operations are in the [watch-list spec](../../specs/ff-watch-list-spec.md).

## Options Considered

### Option A — One table with a player reference or a team reference (chosen)
| Dimension | Assessment |
|---|---|
| Referential integrity | Foreign keys on both kinds |
| Fit | The pattern `fantasy_roster_slot` already uses |
| Size of change | One table |

The owner directed the simplest design that supports both kinds. The two-column form was Claude's proposal under that direction; the owner approved it (2026-12-02).

### Option B — A generalized entity table
Ruled out by the owner unless existing requirements need one (2026-12-02). They don't.

### Option C — The public ID stored as text
No foreign key could keep it valid, which the owner's direction requires.

## Consequences

**Binding constraints:** every read and write is limited to the signed-in account.

**Easier:** the list works with no league connected, and later league features can use it.

**Harder / to revisit:** a third kind of watchable thing would need a new column.

## Relationship to other decisions

- **Consistent with** [ADR-0001](ADR-0001-design-for-multiple-users-from-day-one.md) (account-owned rows), [ADR-0022](ADR-0022-enforce-a-foreign-key-on-every-player-and-game-reference.md) (a foreign key on every player reference) and [ADR-0029](ADR-0029-give-every-table-created-at-and-updated-at-columns-set-by-the-database.md).
- **Depends on** [ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md), [ADR-0017](ADR-0017-use-graphql-for-the-backend-api.md) and [ADR-0042](ADR-0042-use-the-firebase-uid-as-the-account-id.md) (the account ID).
