# ADR-0035: Map platform player IDs to canonical players through player_source

**Status:** Accepted
**Date:** 2026-12-01 (owner decision D-021, in the Sleeper integration brief; database audit accepted 2026-11-29) · recorded 2026-12-01
**Implementation started:** 2026-12-01 (dated to the first implementing commit; added under the owner's standing authorization of 2026-11-17, reviewed in the planning PR; runpure-ff-backend branch platform-sleeper-client: identity resolution, commit e4de325)
**Deciders:** William Sanchez
**Rules out:** name-only player matching

## Context

The Platform connections PRD requires one record per real player across platforms, with unmatched players listed, never dropped. Its open question "whether that table is this crosswalk is not yet decided" referred to `player_source`, which holds each player's IDs at other providers keyed to the canonical GSIS ID ([ADR-0023](ADR-0023-store-player-and-game-ids-from-other-providers-in-mapping-tables.md)). The nflverse roster load fills Sleeper IDs in it.

A database CSV audit, accepted by the owner on 2026-11-29, found:
- 539 active, roster-linked QB/RB/WR/TE/K players;
- Sleeper IDs for 528 (98.0%), Yahoo for 354 (65.7%) and ESPN for 538 (99.8%);
- no duplicate non-null provider IDs;
- 36 team-abbreviation records for 32 franchises.

Sleeper identifies team defenses by team abbreviation, not by a player ID.

## Decision

**Platform player IDs are mapped to canonical GSIS player identities through the existing `player_source` table. No second crosswalk is built.**

- The original platform ID is always kept on the platform row, mapped or not.
- An ID with no mapping is kept and reported as unresolved. It is never dropped and never matched by name alone.
- An ID that would map to more than one player, or that conflicts with the stored mapping, is reported and left unresolved.
- Team defenses map to the canonical team through its abbreviation, including franchise aliases (the 36 abbreviations for 32 franchises).
- The remaining checks from the audit (tracker D-028: correct mappings, defense IDs, franchise aliases, conflicting IDs, unresolved players) are implementation verification, not open decisions.

## Options Considered

### Option A — Reuse `player_source` (chosen)
| Dimension | Assessment |
|---|---|
| Coverage | 98.0% of active skill and kicker players for Sleeper, per the accepted audit |
| Duplication | None; one mapping table for every provider |
| Integrity | Unique (provider, provider ID) already enforced; foreign key to `player` |

### Option B — A separate platform crosswalk
Not chosen by the project owner.

## Consequences

**Binding constraints:** every league-data path resolves players through `player_source` or the team table, and exposes unresolved IDs. No name matching.

**Easier:** one identity across nflverse stats, the player explorer and leagues. Fantasy points for league players come from the existing stats ([ADR-0007](ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md)).

**Harder / to revisit:** about 2% of active players and every inactive or newly signed player without a Sleeper ID stay unresolved until nflverse supplies one. Defense mapping needs an alias list. Revisit if the unresolved share in real leagues is material.

## Relationship to other decisions

- Depends on [ADR-0023](ADR-0023-store-player-and-game-ids-from-other-providers-in-mapping-tables.md) (the mapping table) and [ADR-0024](ADR-0024-load-unidentifiable-players-rows-unlinked-and-exclude-unknown-roster-players.md) (exact-ID linking, no name matching).
- Answers the Platform connections PRD's crosswalk question.
