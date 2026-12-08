# Data ETL & storage

**Loads nflverse's NFL data into MySQL tables that the Phase 1 screens read, keeps them current, and can rebuild every table from the source with one command.**

**Last updated:** 2026-12-07 · spec v2.31: the schema principles review work is built and merged (backend PR #6, 2026-11-28); "not built" flags cleared except the content-hash fallback when no `ETag` is returned, the `Retry-After` wait on HTTP 429, and the odd-value and stale-data warnings. Earlier 2026-11-27 · spec v2.30: the decisions below marked "not built" are built and tested on the backend branch `schema-review-build`, not yet merged or applied to the live database. spec v2.29: every table loaded by upsert, with a quarterly reconciliation of rows nflverse removed (ADR-0028); `created_at`/`updated_at` on every table (ADR-0029); play-by-play and depth charts recorded from 2026 on, every season kept (ADR-0013 corrected); not built. spec v2.28: `play` keeps its numbered player columns, each player column with a foreign key; no `play_participant` table (ADR-0027 revised; not built). spec v2.27: the schema principles review's decisions (review D1–D8; not built): foreign keys on every player and game reference; provider IDs in `player_source` / `game_source`; unidentifiable players loaded with an empty reference and counted, roster rows for players missing from `players.csv` excluded; lookup tables `stadium`, `position_group`, `position`; descriptor columns off fact rows; past-season files version-checked every run; failed publishing transactions retried in the run. spec v2.25: descriptor columns off fact rows; no row-hash detection (owner; not built yet). spec v2.24: `player` and `game` load by upsert and keep rows absent from later files (owner; ADR-0006; not built yet); schema principles review filed (decision-log item 16). spec v2.23: transient request failures retried within the run (owner, 2026-11-24; not built yet). Earlier 2026-11-23 · spec v2.21: unbuilt checks and fallback marked (spec §4.2, §8); overlapping runs no longer prevented; expected to be safe, not yet tested (ADR-0006). Earlier 2026-11-18 · consensus-rankings Later item dropped (owner: no third-party projection data; Q11 closed); governance correction: D10 and D12, closed on Claude's recommendation without explicit approval, ratified by the owner (statuses below). Earlier 2026-11-10 · Technical PRD, draft v2.2 · Owner: William Sanchez · v2.2: history starts in 2022 (ADR-0006, owner, 2026-11-10); build order matches the updated backend setup script. v2.1: moved from the online PRD doc; run history exposed through GraphQL (ADR-0017).

Its implementation spec is [`specs/ff-data-etl-storage-spec.md`](../specs/ff-data-etl-storage-spec.md), and the decisions behind it are ADR-0001 to ADR-0013 and ADR-0022 to ADR-0029 ([decision log](../design/architecture-decisions.md)). The API that reads its tables is GraphQL ([ADR-0017](../design/decisions/ADR-0017-use-graphql-for-the-backend-api.md)).

## At a glance

|  |  |
| --- | --- |
| **Status** | **In use (local)** — pipeline operational: 2022 → current backfill loaded, daily ingest scheduled, spec at v2.27 ([ff-data-etl-storage-spec](../specs/ff-data-etl-storage-spec.md)) |
| **Serves** | The Phase 1 screens (Player list, Player card, NFL scores and schedule) through the Express API, plus you as the operator |
| **Viewing data** | Everything else reads from it. It's specified and built first |
| **Making changes** | None. It only reads from nflverse |
| **Depends on** | nflverse's public release files (HTTPS, no sign-in) |
| **Biggest risk** | A load leaves partial or wrong data. Handled by staging each piece and swapping it in one transaction, and by checks that run before a piece counts as loaded |

## The problem

Every Phase 1 screen is only as good as the data under it. This layer turns nflverse's published files into clean, typed MySQL tables: one row per player-week, team-week, game, roster entry, injury report, snap count, depth-chart slot and play. Fantasy points are calculated in the app from the stored stats (ADR-0007), so this layer stores stat lines only.

If this layer is wrong, every screen above it is silently wrong. It also has to keep the player list and stats no more than 24 hours old during the season.

## Scope

**In scope (Phase 1)**

- Seven nflverse datasets for 2022–2026: weekly player stats, weekly team stats, schedules, players, season rosters, injuries and snap counts, plus nflverse's team file for team names, colors and logos
- Play-by-play and depth charts recorded from the 2026 season on, every season kept (ADR-0013); play-by-play is kept to enable analytics later
- Kickers, team defenses and individual defensive players; practice-squad players only once they play (a weekly stats row)
- A one-time backfill, then scheduled runs that load only data that can still change (ADR-0006)
- Typed MySQL tables with natural keys, as designed in the spec (§7.2 and Appendix A). MySQL is the only store; raw downloads aren't kept (ADR-0005)
- An ingest ledger that commits with each load (ADR-0006), and a run history (spec §5.3)
- Checks that run before a load is marked done

**Where it stops:** at the MySQL tables. The API, the scoring and the screens sit outside it.

## Who it serves

| User | What they need |
| --- | --- |
| Operator (you) | Run the backfill and loads; see each run's outcome in the run history and the ledger; rebuild by downloading again |
| The Express API | Stable table and column contracts (spec §7.2 and Appendix A) |
| Phase 1 screens, through the API | Player list, Player card, NFL scores and schedule, with the player list and stats no more than 24 hours old |

## Sources

| Source | What it provides | Access | Decision |
| --- | --- | --- | --- |
| nflverse | Weekly player and team stats, schedules, players, season rosters, injuries, snap counts, teams; current-season play-by-play and depth charts | Public GitHub release files over HTTPS, no sign-in | Decided |
| Sleeper player list | Injury status, practice participation, depth-chart order | Documented public API | Set aside 2026-11-06; not in Phase 1 |

## What success looks like

| Goal | Target |
| --- | --- |
| Full backfill, 2022–2026, with one command | Completes; resumes where it stopped; every piece recorded in the ledger |
| Scheduled runs | Load the current season's files and the single-file datasets, and version-check every past-season file, reloading it when changed (spec v2.27); unchanged files are skipped; every load is an upsert, and rows nflverse removed are deleted by a reconciliation run on Jan 1, Apr 1, Jul 1 and Oct 1 (ADR-0028) |
| Freshness | Player list and stats no more than 24 hours old in season |
| Safe re-runs | Loading the same piece twice gives identical tables; a run killed midway leaves the previous data intact |
| Rebuild | Every table can be rebuilt by running the backfill again |

*Targets: **Owner-approved** (the owner's D6/D7 decisions and the baselined PRD) · **Uncalibrated** — no formal measurements recorded; methods and observation windows are defined at calibration. The ledger and `job_run` instrument these, but instrumentation is not calibration.*

## Not doing

| Not doing | Where it lives instead, or why |
| --- | --- |
| Fantasy-point columns | The app calculates points from stored stats (ADR-0007) |
| Keeping raw downloads, or an object storage bucket | MySQL is the only store; a bad load is fixed by downloading again (ADR-0005) |
| Play-by-play and depth charts before 2026 | Not backfilled; recording starts with 2026 and every later season is kept (ADR-0013) |
| Weekly rosters | No Phase 1 requirement needs them |
| Reconciling play-by-play against weekly stats | nflverse already computes weekly stats from play-by-play (ADR-0013) |
| League data from Sleeper, Yahoo and ESPN; the live game-day tier; source health | [Platform connections](infra-platform-connections.md) |
| Monitoring and alerting | Its own PRD in a later phase; a failed run shows in the run history and the logs |
| Making changes on any platform | Platform connections |

## User stories

- As the operator, I want one command that loads 2022–2026, so the tables are complete before the screens are built.
- As the operator, I want each day's run to load only what changed, so runs stay short and never duplicate rows.
- As the operator, I want each run's outcome and each file's load recorded, so I can see what loaded, what was skipped and what failed.
- As the owner, I want the player list and stats no more than 24 hours old in season, so the Phase 1 screens are current.

## Must have for launch

| Requirement | Done when |
| --- | --- |
| Every Phase 1 dataset loaded into its table (spec §7.2) | For each dataset: header read, table created, columns mapped, first load passes |
| Backfill command | `npm run backfill -- --from 2022 --to 2026` loads every piece; a stopped backfill resumes |
| Scheduled runs inside the Express backend's always-on process (ADR-0008) | Each run loads the current season's files and the single files, and version-checks past-season files; a file whose published version hasn't changed is skipped |
| Ledger and run history | One ledger row per dataset × season; no run lock; a failed publishing transaction is retried up to 2 more times in the run, each attempt logged; every run is recorded |
| Staging, then swap | A piece's rows are replaced in one transaction; a crash leaves the live table untouched |
| Missing is never zero | Empty fields load as NULL; a stat that doesn't apply stays NULL |
| Checks before a piece is marked loaded | A bad header, a repeated or empty key, a sharp drop in row count, or a team code with no row in `team` blocks the load; player and game references block through foreign keys; unidentifiable snap and depth-chart rows load with an empty reference and are counted; roster rows for players missing from `players.csv` are excluded and counted (spec §8). Odd values and stale data are to warn; those warnings are not built yet |

## Should have soon after

None. Monitoring and alerting get their own PRD in a later phase (decision log, open item 7); later data sources are under Later.

## Later

| Idea | Why it's parked |
| --- | --- |
| Odds: game lines and player props | Vendor not chosen |
| Snapshot archiver | Not in Phase 1. When it starts, snapshots are stored as MySQL rows, as ADR-0005 does for other dated copies |
| Sleeper player list | Set aside; once enabled, ADR-0004 records injury and depth-chart status changes as history in MySQL |
| Charting and tracking data (Next Gen Stats, FTN, participation, PFR advanced), coaching, weather | Not among the Phase 1 datasets |

## What it hands to other parts

| Output | Contents |
| --- | --- |
| Entity tables | `player`, `game`, `team`, `stadium`; lookups `source`, `position_group`, `position`, and mapping tables `player_source`, `game_source` |
| Fact tables | `player_week_stat`, `team_week_stat`, `roster`, `injury_report`, `snap_count`; `depth_chart` and `play` from 2026 on |
| Bookkeeping | `ingest_ledger` and `job_run`, exposed to operator accounts as the GraphQL fields `ingestLedger` and `pipelineRuns` (ADR-0017) |

Freezing these table contracts is what lets the API and screens build against them before every load is finished.

## Risks

| Risk | How it's handled |
| --- | --- |
| A load leaves partial data | Staging, then one transaction; a piece is marked loaded only after its checks pass |
| nflverse changes a file's columns (injuries did in 2025) | Each file's header is read before mapping; a dataset without a mapping is skipped and reported |
| A momentary network or server fault during a download | Retried within the run: up to 3 attempts with backoff for network errors, 5xx and 429; other 4xx fail at once (spec §4.2) |
| GitHub's download host may not return version headers | Fall back to the file size plus a content hash recorded in the ledger. Not built: without an `ETag` the file reloads every run (spec §4.2) |
| Jobs share the API's single Node process | Files are streamed and inserted in batches (ADR-0008) |
| Snap counts identify players by Pro Football Reference ID | 99.91% of rows map to a player through the player's PFR ID in `player_source`; the rest load with an empty player reference and are counted |
| Two runs overlap and an older copy of a file commits last | Accepted risk (owner, 2026-11-25): the next run sees the changed version and reloads it; no lock, no version check before publishing (spec §5.3) |
| A rebuild returns today's published data, not an earlier copy | Accepted: nflverse corrects and republishes its files |
| Point-in-time data that isn't captured is gone | The archiver isn't in Phase 1; nflverse's dated depth charts since 2025 cover part of it |

## How we'll measure it

| Measure | When it shows | Target |
| --- | --- | --- |
| Age of the player list and stats | Each run (`job_run`, ledger) | Never more than 24 hours old in season |
| Scheduled runs that finish without a failed piece | Each run (`job_run`) | Every run; a failed publishing transaction is retried up to 2 more times in the run, and a piece still failing is retried on the next run |
| Backfill completeness | After the backfill | One `loaded` ledger row per dataset × season |

*Targets: **Owner-approved** (the owner's D6/D7 decisions and the baselined PRD) · **Uncalibrated** — no formal measurements recorded; methods and observation windows are defined at calibration. The ledger and `job_run` instrument these, but instrumentation is not calibration.*

## Open questions

The "Ref" column: D labels are the implementation spec's §0.2 decisions; Q labels are this PRD's own question numbers, which the spec's §11 also cites.

| Question | Ref | Blocks building? | Who answers | Status |
| --- | --- | --- | --- | --- |
| Which season counts as "current", including the off-season? | D6 | Yes, before runs are left unattended | You | Answered: the season in progress on today's date; between seasons, rosters switch March 15 and everything else the Wednesday after Labor Day |
| When do scheduled runs happen? | D7 | Yes, before runs are left unattended | You | Answered: once a day at 06:00 Eastern |
| Load a team table, for team names and foreign keys? | D9a | No, answer during build | You | Answered: yes, nflverse's team file is loaded as `team` |
| Which checks block a load, and which only warn? | D10 | Yes, answer first | You | Approved (owner, 2026-11-18), ratifying Claude's 2026-11-08 proposal: structural checks block, value checks warn |
| Scheduler library: node-cron or node-schedule? | D12 | No, answer during build | You | Approved (owner, 2026-11-18), ratifying Claude's proposal: node-cron, already in the scaffold |
| How soon after games does nflverse publish player stats? Sets the real freshness | Q8 | No, answer during build | Engineering | Open |
| Has the snapshot archiver run yet? | Q1 | — | You | Answered: it doesn't run in Phase 1 |
| Where are raw files and snapshots stored? | Q12 | — | You | Answered: no raw files are kept; MySQL is the only store (ADR-0005) |
| Which odds vendor: The Odds API or SportsGameOdds? | Q10 | Later phase | You | Open |
| Consensus rankings: FantasyPros key or the free path? | Q11 | — | You | Dropped (owner, 2026-11-18): no third-party projection data is fetched — rankings come from our own model ([Projections & rankings](../prds/feature-projections-and-rankings.md)) |
| Terms of service (Q2), ESPN cookies (Q3), Yahoo limits (Q4), late inactives (Q5), where the live tier runs (Q6), Sleeper ID fields (Q7), shared league model (Q9) | — | — | — | Moved to [Platform connections](infra-platform-connections.md) |

## Build order

The implementation spec's sequencing, [`specs/ff-data-etl-storage-spec.md`](../specs/ff-data-etl-storage-spec.md) §13:

1. Run the backend setup script and the Yoga-on-Express-5 check, then apply the bookkeeping and users tables (`sql/0001_pipeline_tables.sql`, `sql/0002_users.sql`)
2. Map each Phase 1 dataset: header, `CREATE TABLE`, mapping, first load
3. Add the checks that block or warn on a load
4. Run the backfill
5. Confirm the D6 switch dates and the 06:00 Eastern schedule
