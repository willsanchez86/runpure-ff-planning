# ADR-0038: Scope ADR-0028 to the nflverse pipeline and remove obsolete platform cache rows after a validated response

**Status:** Accepted
**Date:** 2026-12-01 (owner's answer to question Q1 of the platform integration spec's technical review) · recorded 2026-12-01
**Implementation started:** 2026-12-01 (dated to the first implementing commit; added under the owner's standing authorization of 2026-11-17, reviewed in the planning PR; runpure-ff-backend branch platform-sleeper-client: obsolete-row removal model, commit 4c392a0)
**Deciders:** William Sanchez

## Context

[ADR-0028](ADR-0028-load-every-table-by-upsert-and-reconcile-removed-rows-quarterly.md) was written for the nflverse pipeline: its context is "the pipeline loads nflverse's files", and its reconciliation "reads nflverse's current file". Its title and binding constraint, though, say "every table" and "no load statement deletes rows". It is frozen (implementation started 2026-11-27).

The Sleeper integration ([platform integration spec](../../specs/ff-platform-integration-spec.md)) stores current league state that the platform changes in place: a dropped player leaves a roster, a co-owner is removed, a scoring key is removed, a lineup changes before kickoff. [ADR-0031](ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) treats current rosters as a replaceable cache, swapped as a whole league at once. PRD requirement PI-R05 asks for complete, current rosters. [ADR-0029](ADR-0029-give-every-table-created-at-and-updated-at-columns-set-by-the-database.md) asks for row timestamps that show real changes. Under ADR-0028's constraint, a dropped player would stay on the stored roster for up to three months.

## Decision

**ADR-0028 applies to the nflverse ETL pipeline. Platform cache tables are loaded by upsert and, in the same database transaction, remove the rows that the platform's latest fully validated response no longer contains. Unchanged rows, their timestamps, historical records and the `left_at` membership behaviour are preserved.**

- **Upsert first:** rows are matched on their key; unchanged rows are not written, so `created_at` and `updated_at` keep their meaning (ADR-0029).
- **Removal only after full validation:** obsolete rows are removed only when the whole response for that scope (a league, or a league and week) has passed validation. A failed, partial or malformed response removes nothing; the last good data stays.
- **Same transaction:** the upsert and the removal commit together, so a reader never sees a half-replaced cache.
- **Historical records are never removed by a sync:** observed transactions and their parts, and matchup results of weeks already final, are kept even if a later response omits them; the omission is logged as an anomaly.
- **Membership is never removed:** league members and user-to-league links get `left_at` instead of being deleted, because other rows reference them. Platform users, leagues and teams are not deleted by a sync.

## Options Considered

### Option A — Scope ADR-0028 to the pipeline; transactional removal for platform caches (chosen)
| Dimension | Assessment |
|---|---|
| Current rosters | Correct after every successful refresh |
| Row timestamps | Unchanged rows untouched; changes visible in `updated_at` |
| Failure safety | Nothing removed unless the whole response validated; one transaction |
| Schema cost | None beyond the approved tables |

### Option B — ADR-0028 also covers platform tables
Not chosen by the project owner. Absent rows would get a `removed_at` column on six tables, every read would filter on it, and a quarterly job would purge them; removed players would stay stored for up to three months.

## Consequences

**Binding constraints:** a platform sync deletes rows only from current-state cache tables, only rows absent from a fully validated response for the same scope, and only in the same transaction as its upsert. No sync deletes transactions, final matchup results, members, user–league links, platform users, leagues or teams. ADR-0028 is unchanged for the nflverse pipeline.

**Easier:** stored rosters and settings match the platform after each refresh; readers need no "removed" filter.

**Harder / to revisit:** a row removed by the platform is gone from the cache at once, so nothing in the cache shows what a roster looked like before (history of rosters is the separate snapshot feature, not this slice). Revisit if a platform starts omitting rows in valid responses (for example truncated pages), which would make removals wrong.

## Relationship to other decisions

- **Narrows** [ADR-0028](ADR-0028-load-every-table-by-upsert-and-reconcile-removed-rows-quarterly.md): its rules now apply to the nflverse pipeline.
- **Depends on** [ADR-0031](ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) (resource classes) and [ADR-0032](ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md) (refresh and atomic updates).
- **Consistent with** [ADR-0029](ADR-0029-give-every-table-created-at-and-updated-at-columns-set-by-the-database.md) (row timestamps) and [ADR-0034](ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md) (imported data kept on disconnect).
