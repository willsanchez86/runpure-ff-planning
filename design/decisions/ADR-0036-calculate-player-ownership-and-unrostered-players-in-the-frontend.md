# ADR-0036: Calculate player ownership and unrostered players in the frontend

**Status:** Accepted
**Date:** 2026-12-01 (owner decision in the Sleeper integration brief) · recorded 2026-12-01
**Implementation started:** 2026-12-01 (dated to the first implementing commit; added under the owner's standing authorization of 2026-11-17, reviewed in the planning PR; runpure-ff-backend branch platform-sleeper-client: GraphQL contract reporting collection, identity and freshness separately, with no availability query, commit 3a5266b)
**Deciders:** William Sanchez
**Rules out:** availability table

## Context

League features need to know who rosters each player in a league and which players nobody rosters. The frontend already holds the full canonical player list (Player explorer) and calculates fantasy points itself (frontend foundation spec §11, under [ADR-0007](ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md)). Platform connections will supply every team's complete roster.

## Decision

**The frontend calculates ownership and unrostered players: the eligible player population minus every player rostered by any team in that league. The backend supplies canonical players, complete league rosters, canonical and source IDs, team associations, and freshness and completeness information. It keeps no availability table, no availability query and no second availability engine.**

- A Set (or another constant-time lookup) of rostered canonical IDs is used.
- Availability is claimed only when the player population and every roster in the league are complete and their identities are compatible. Unresolved IDs and incomplete rosters must prevent a false "available" claim.
- "Unrostered" doesn't mean "can be claimed now". Waiver eligibility, acquisition restrictions, locks, rankings and free-agent finder screens belong to Lineup management (tracker F09).
- In this slice, the frontend contract is documented only. No screen is built.

## Options Considered

### Option A — Frontend calculation (chosen)
| Dimension | Assessment |
|---|---|
| Duplication | None; one roster source and one player list |
| Freshness | As fresh as the rosters, which carry their own freshness |
| Backend load | None beyond the roster read |

### Option B — A backend availability table or query
Not chosen by the project owner.

## Consequences

**Binding constraints:** the roster contract exposes completeness and unresolved player references, so the frontend can refuse a false availability claim.

**Easier:** no extra tables to keep in step. Ownership follows directly from the rosters on screen.

**Harder / to revisit:** every client must apply the same completeness rules. Revisit if a non-browser client or server-side recommendations need availability.

## Relationship to other decisions

- Consistent with [ADR-0007](ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md) (calculation in the app) and [ADR-0031](ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) (DERIVE treatment).
- Depends on [ADR-0035](ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md) for compatible identities.
