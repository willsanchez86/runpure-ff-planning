# ADR-0031: Store platform league data in MySQL by resource class: persisted, replaceable cache, fetched on demand or derived

**Status:** Accepted
**Date:** 2026-12-01 (owner decisions in the Sleeper integration brief) · recorded 2026-12-01
**Deciders:** William Sanchez
**Rules out:** raw response archive

## Context

Platform connections ([PRD](../../prds/infra-platform-connections.md), tracker F08) bring the owner's fantasy leagues into the app, starting with Sleeper's documented read API. Each kind of league data changes at a different rate and has a different value later. Settings change rarely. Rosters change several times a week. A completed matchup never changes once final. The full Sleeper player list is about 5 MB, and Sleeper asks that it be fetched at most once a day.

MySQL is the only store ([ADR-0005](ADR-0005-store-all-pipeline-data-in-mysql-with-no-bucket.md)). The nflverse tables already hold the canonical NFL players, teams and weekly stats ([ADR-0023](ADR-0023-store-player-and-game-ids-from-other-providers-in-mapping-tables.md), [ADR-0026](ADR-0026-keep-descriptor-and-duplicate-columns-off-fact-tables.md)). Fantasy points are calculated in the app from stored stats ([ADR-0007](ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md)).

## Decision

**Each kind of platform data gets one of five treatments: PERSIST (kept as history), CACHE (a replaceable copy in MySQL with a freshness time), FETCH (read from the platform only when needed), DERIVE (calculated, never stored) or DEFER (not built now). Full raw responses are never archived.**

| Resource | Treatment |
| --- | --- |
| Connected platform identity (Sleeper user ID) | PERSIST |
| League identity and season | PERSIST |
| League membership and team associations | PERSIST |
| Settings and scoring rules | PERSIST the normalized current values |
| Managers and teams | PERSIST the required fields |
| Current rosters and starters | CACHE: replaceable, swapped as a whole league at once |
| Current matchup scores | CACHE; completed results kept |
| Standings | Selected normalized fields |
| Completed matchup results | PERSIST |
| Platform-supplied historical lineups and per-player scores | PERSIST where available and permitted |
| Observed transactions | PERSIST incrementally, de-duplicated |
| NFL season and week state | CACHE, shared by all accounts |
| Sleeper player list | FETCH only when necessary |
| Player ownership and unrostered players | DERIVE in the frontend ([ADR-0036](ADR-0036-calculate-player-ownership-and-unrostered-players-in-the-frontend.md)) |
| Connection and synchronization metadata | PERSIST |
| Full raw responses | Not kept |

- Canonical NFL data is reused from the nflverse tables, never copied.
- Platform identifiers, relevant fields the app doesn't model, provenance and timestamps are kept.
- Unsupported custom settings are kept as the platform sent them, never replaced with invented defaults.
- A table is created only where a resource needs one, not one per concept.
- Seasons already collected are kept, separated by season. Default views show the current season only. Earlier seasons are never imported.
- The physical tables are designed in the Platform connections implementation spec and need the owner's technical approval before they are built.

## Options Considered

### Option A — Classified hybrid storage (chosen)
| Dimension | Assessment |
|---|---|
| Data the app must never lose (history, transactions, identity) | Kept as rows |
| Volatile data (rosters, live scores) | Replaceable cache with a freshness time; no history rows multiply |
| Duplication with nflverse | None; mapped through `player_source` ([ADR-0035](ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md)) |
| Storage | Small; grows with leagues and weeks, not with refreshes |

### Option B — Persist everything, including raw responses
Not chosen by the project owner.

### Option C — Read everything from the platform on every request
Not chosen by the project owner.

## Consequences

**Binding constraints:** every new platform table names its treatment. A cached resource carries its last successful retrieval time. Missing values stay missing (null), never zero.

**Easier:** past results and transactions survive platform outages and disconnects. Volatile data never builds up history rows. The frontend reads one shape for every platform.

**Harder / to revisit:** a cache needs freshness rules and invalidation ([ADR-0032](ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)). There are no independent historical roster or settings snapshots, so a past roster can't be rebuilt beyond what the platform's matchup lineups supply. Revisit when Lineup management's weekly snapshots are scheduled. Keeping data is subject to the platform's permission (PRD requirement PI-R16).

## Relationship to other decisions

- Depends on [ADR-0005](ADR-0005-store-all-pipeline-data-in-mysql-with-no-bucket.md) (MySQL only) and [ADR-0001](ADR-0001-design-for-multiple-users-from-day-one.md) (account-scoped rows).
- Consistent with [ADR-0007](ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md): platform-reported matchup totals are kept as source scores; per-player fantasy points are still calculated by the app.
- Works with [ADR-0032](ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md) (when cached data is refreshed), [ADR-0034](ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md) (retention), [ADR-0035](ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md) and [ADR-0036](ADR-0036-calculate-player-ownership-and-unrostered-players-in-the-frontend.md).
