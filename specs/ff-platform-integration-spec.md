# Implementation Spec — Platform Integration (Sleeper read slice)

**How the backend connects a Runpure account to Sleeper, imports and refreshes the account's current-season leagues, and serves them through GraphQL. Includes the separate F04 headshot work item.**

**Date:** 2026-12-06 · **Version:** v1.8 · **Status:** Approved (owner, 2026-12-01). v1.8 (2026-12-06) removes the dev bypass user from §5.6, as the owner decided (accounts spec v1.2); the text awaits the owner's review. v1.7 (2026-12-02) changes two table names and one column type, as the owner decided: `platform_connection` is now `user_platforms`, `platform_user_league` is now `user_leagues` (ADR-0043), and `user_id` is the Firebase uid (ADR-0042). The change is migration 0019 in the [accounts and sign-in spec](ff-accounts-and-sign-in-spec.md) (built 2026-12-02 on the backend `auth` branch, not merged); until it merges, `main` has the old names, and §12 keeps them as history. v1.6 adds the owner's decisions on the independent review: connection limits (§5.6) and `isViewerTeam` for active connections only (§6.5), with the review's findings and their remediation in §12.8. The owner approved v1.4 for implementation, including the physical schema (§2), the GraphQL contract (§6), the field mapping ([Appendix A](ff-platform-integration-spec-sleeper-field-mapping.md)) and the frontend scoring interpretation under ADR-0007 (§8). v1.5 records the owner's implementation directives of the same day and the one schema addition the owner chose for them (`fantasy_team.lists_supplied`, §12.7). §0.1 lists owner decisions.
**Implements:** [`prds/infra-platform-connections.md`](../prds/infra-platform-connections.md) (Sleeper slice: PI-06, PI-R01–PI-R16, PI-T01–PI-T11); tracker E04 / F08 / M02, tasks 2.1.04, 2.1.05, 2.1.08, 2.1.09, 2.1.10, 2.1.14.
**Builds on:** [`specs/ff-data-etl-storage-spec.md`](ff-data-etl-storage-spec.md) (the `player`, `team`, `source` and `player_source` tables); [`specs/ff-frontend-foundation-spec.md`](ff-frontend-foundation-spec.md) (data layer, refresh triggers).
**Evidence:** [`research/sleeper-api-docs-and-terms-verification-2026-12-01.md`](../research/sleeper-api-docs-and-terms-verification-2026-12-01.md), [`research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md`](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §1; database principles R1–R50 from the [schema principles review](../design/reviews/2026-11-24-schema-principles-review.md) §1.
**Backend inspected:** `runpure-ff-backend` at `b03017c` (2026-12-01). Latest migration `0017`; modules `account`, `health`, `nfl`, `pipeline`; Pothos with scope-auth; no `Mutation` type yet; timestamps served as ISO-8601 `String`; trusted documents; `console` logging; no validation library; schema check `src/modules/pipeline/service/schema.integration.test.ts`.

---

## 0. Decisions

### 0.1 Owner decisions this spec implements

| Source | What it means here |
|---|---|
| [ADR-0001](../design/decisions/ADR-0001-design-for-multiple-users-from-day-one.md) | Every connection row carries `user_id`. Every resolver checks the account. League data is shared by league, not copied per user (guardrail row 6) |
| [ADR-0007](../design/decisions/ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md) | The backend stores league scoring rules and platform source scores. It never calculates per-player fantasy points; the frontend engine does |
| [ADR-0008](../design/decisions/ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md) | A new `platform` module in the backend. The daily history job has its own entry point, called by the existing scheduler |
| [ADR-0010](../design/decisions/ADR-0010-map-database-rows-to-code-by-hand-without-an-orm.md), [ADR-0011](../design/decisions/ADR-0011-apply-schema-changes-by-hand-with-no-migration-tool.md) | Hand-written SQL in `sql/0018_platform_connections.sql`, applied by hand |
| [ADR-0016](../design/decisions/ADR-0016-define-the-api-contract-in-the-graphql-schema.md), [ADR-0017](../design/decisions/ADR-0017-use-graphql-for-the-backend-api.md) | Additive GraphQL fields. Authorization in services. Per-request DataLoaders. Trusted documents only |
| [ADR-0022](../design/decisions/ADR-0022-enforce-a-foreign-key-on-every-player-and-game-reference.md), [ADR-0024](../design/decisions/ADR-0024-load-unidentifiable-players-rows-unlinked-and-exclude-unknown-roster-players.md), [ADR-0029](../design/decisions/ADR-0029-give-every-table-created-at-and-updated-at-columns-set-by-the-database.md) | Every canonical player and team reference has a foreign key. An unidentified player is kept with an empty (NULL) reference and its own ID, never name-matched. Every table has database-set `created_at` and `updated_at` |
| [ADR-0028](../design/decisions/ADR-0028-load-every-table-by-upsert-and-reconcile-removed-rows-quarterly.md) | Applies to the nflverse pipeline only ([ADR-0038](../design/decisions/ADR-0038-scope-adr-0028-to-the-nflverse-pipeline-and-remove-obsolete-platform-cache-rows-after-a-validated-response.md)) |
| [ADR-0038](../design/decisions/ADR-0038-scope-adr-0028-to-the-nflverse-pipeline-and-remove-obsolete-platform-cache-rows-after-a-validated-response.md) | Platform tables are upserted; cache tables remove rows absent from a fully validated response in the same transaction; transactions, final results and membership are never removed by a sync (§2.3) |
| [ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) as revised 2026-12-01 (Q2) | Every scoring key and lineup position kept as sent, as rows; scoring keys the engine can't interpret kept and flagged (Appendix A §A4, §8); every other field mapped or excluded |
| Schema principles R9 and R32 (owner, 2026-12-01) | No exceptions: no JSON or key-value catch-all (every field mapped or excluded, Appendix A); no `ON DUPLICATE KEY UPDATE` on a table with more than one unique key (§2.3) |
| [ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) | Each table states its resource class (§2) |
| [ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md) | Freshness limits, blocking refresh, prioritized import, daily history job (including corrections), roster invalidation (§5) |
| [ADR-0033](../design/decisions/ADR-0033-protect-platform-calls-with-short-timeouts-one-retry-a-per-platform-rate-limit-and-coalesced-requests.md) | The Sleeper client's timeouts, retry, rate limit, coalescing and cooldown (§4) |
| [ADR-0034](../design/decisions/ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md) | Disconnect, retention and reconnect; the generation guard (§5.6) |
| [ADR-0035](../design/decisions/ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md) | Player resolution through `player_source`; defenses through `team_source` (§3.4) |
| [ADR-0036](../design/decisions/ADR-0036-calculate-player-ownership-and-unrostered-players-in-the-frontend.md) | No availability table or query. Rosters expose collection completeness, identity coverage and freshness separately |
| Owner approval of v1.4 and implementation directives (2026-12-01; §12.7) | A roster list the platform didn't send is told apart from an empty one (`fantasy_team.lists_supplied`, §6.3); a field that is absent never removes or blanks cached records (§2.3); every inferred or unverified meaning is tracked for live verification (Appendix A §A13); R9 and every approved database principle apply without exception |
| D-018 (PRD PI-R16; owner, 2026-12-01) | Built on the public API. Live calls are off by default (`SLEEPER_LIVE_ENABLED=false`). All verification uses fixtures until the owner records permission |

### 0.2 Out of scope

Yahoo and ESPN adapters; writes of any kind; private pending claims; commissioner actions; past-season import; weekly snapshots; live game-day polling; projections; new frontend screens; a player-availability query or engine; an import-progress interface; the inactivity timeout (ADR-0037); disconnect-and-delete (public-deployment gate). The interfaces are platform-neutral (a `source_code` column; a per-platform adapter), but no Yahoo or ESPN code is written.

## 1. Endpoint inventory and field mapping

All calls are `GET https://api.sleeper.app/v1/...`: no credentials, redirects refused, response body capped at 8 MB (16 MB for the players map).

| Endpoint | Used for | Resource class | Freshness limit |
|---|---|---|---|
| `/user/{username}` | Connect: username → stable `user_id` | PERSIST (platform user, connection) | On connect and reconnect only |
| `/user/{user_id}/leagues/nfl/{season}` | League discovery for one connection | PERSIST (league identity, membership link) | 30 min |
| `/league/{league_id}` | Name, status, settings, scoring, roster positions | PERSIST (current values) | 30 min (`settings`) |
| `/league/{league_id}/users` | Members: display name, team name, commissioner flag | PERSIST | 30 min (`members`) |
| `/league/{league_id}/rosters` | Teams, owner, co-owners, players, starters, reserve, taxi, record | CACHE (roster slots, co-owners); standings fields | 5 min (`rosters`); 15 min (`standings`). One read refreshes both (§5.1) |
| `/league/{league_id}/matchups/{week}` | Pairing, source points, starters, players, per-player points | CACHE (current week); PERSIST (completed weeks, re-checked daily) | 5 min (current week); 24 h (completed weeks) |
| `/league/{league_id}/transactions/{round}` | Observed transactions for a week | PERSIST, de-duplicated | 15 min (current and previous week); daily (all weeks) |
| `/state/nfl` | Current season, week (`leg`), season type | CACHE, shared | 24 h |
| `/players/nfl` | Display name and position for unresolved Sleeper IDs only | FETCH, held in memory, never stored | At most daily, only when unresolved IDs exist |

### 1.1 Field mapping

Every field of every endpoint, with its evidence, meaning, destination or reason for exclusion, transformation and validation, is in **[Appendix A](ff-platform-integration-spec-sleeper-field-mapping.md)**. R9 applies without exception (owner, 2026-12-01): no JSON column and no key-value catch-all. Summary:

| Endpoint | Mapped to | Excluded (full list and reasons in Appendix A) |
|---|---|---|
| User | `platform_user` | Avatar |
| League | `fantasy_league` (identity, status and 40 settings columns), `fantasy_league_scoring_rule` (every key), `fantasy_league_position` (every position) | Draft, chat, bracket, avatar and internal fields; 7 of the 47 settings keys; all league metadata |
| League users | `platform_user`, `fantasy_league_member` | Avatars, notification preferences and other metadata |
| Rosters | `fantasy_team`, `fantasy_team_co_owner`, `fantasy_roster_slot` | Roster metadata |
| Matchups | `fantasy_matchup_team`, `fantasy_matchup_slot` | None |
| Transactions | `fantasy_transaction` and its four child tables | Metadata (free-text notes) |
| NFL state | `platform_nfl_state` | Season start date, previous season, league-season markers |
| Players map | Never stored | Everything but labels |

Column names follow the existing convention: a provider's own identifier is `source_<thing>_id`, as in `player_source.source_player_id` (R26, R34).

### 1.2 Validation

Every response is checked by hand-written type guards in `src/modules/platform/sleeper/validate.ts` before anything is stored (owner-approved). The guards check every mapped field's type and range as listed in Appendix A, IDs as strings of 1–64 ascii word characters, arrays as arrays, numbers as finite, and collection sizes (≤ 64 rosters, ≤ 128 players per roster, ≤ 500 transactions per week). A response that fails is a `MALFORMED_RESPONSE` failure: nothing from it is written or removed, and the last good copy stays. Values are never truncated or rounded to fit. A response is validated whole, so a partial body never reaches the database. Fields outside Appendix A are not stored; their paths (never values) are logged as `platform.unmapped_field` (Appendix A rule 3). The players map is parsed only for the requested IDs.

## 2. Physical schema (`sql/0018_platform_connections.sql`)

### 2.1 Conventions (from migrations 0001–0017 and R1–R50)

- InnoDB. Text columns inherit the database character set (the existing convention; the explicit database charset script is open item O10 b of the schema review). Identifier and code columns are `CHARACTER SET ascii COLLATE ascii_bin` like `player_source`. `team_abbr` columns are `VARCHAR(4) CHARACTER SET ascii`, matching `team.team_abbr` exactly (R40).
- Provider identifiers are `VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin`, the length of `player_source.source_player_id` (R34). `source_code` is `VARCHAR(16) ascii_bin` with a foreign key to `source` (R33).
- Event times from the platform or the sync are `DATETIME(3)` UTC; the pool already sets `time_zone = '+00:00'` (R22).
- Every table: `created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP` and `updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`, exactly as migration 0015 adds them; no application code writes either (ADR-0029). `created_at` is therefore the first-observed time; no separate `first_seen_at` / `last_seen_at` columns are kept (they would duplicate it, R39, or rewrite unchanged rows on every sync, R28).
- Constraint names: `fk_<table>_<target>`, `uq_<table>_<what>`, `ck_<table>_<what>`, `ix_<table>_<what>` (R44; existing `fk_player_source_player`, `uq_player_source_id`). Every foreign key states `ON DELETE` (R41): `CASCADE` where the child is part of the parent, `RESTRICT` otherwise.
- Columns in a key or foreign key are `NOT NULL` unless a NULL deliberately means "no reference" (R42): unresolved players (ADR-0024), an empty slot, a team without an owner, a pick with no previous owner, a transaction without a known creator.
- `CHECK` constraints only for single-row rules, always on `NOT NULL`-safe expressions (R8, R43).
- Integer types are the smallest that hold the data (R18): weeks and slot indexes `TINYINT UNSIGNED`, roster IDs `SMALLINT UNSIGNED`, seasons `SMALLINT UNSIGNED`, FAAB amounts `MEDIUMINT UNSIGNED`.
- `ENUM` only for closed sets this application defines (R21). Sleeper's open vocabularies (league status, transaction type and status, slot codes) are `VARCHAR`.
- No `JSON` column and no generic key-value or entity-attribute-value table (R9; owner, 2026-12-01). Every Sleeper field is a typed column or row, or excluded (Appendix A).
- `INSERT … ON DUPLICATE KEY UPDATE` only on tables whose primary key is their only unique key; never `INSERT IGNORE` (R32; owner, 2026-12-01). §2.3.

### 2.2 Tables

21 tables (v1.0 had 19). Changes and their reasons are in §12.1.

**Identity and connections**

| Table | Class | Columns | Keys and constraints |
|---|---|---|---|
| `team_source` | Reference (mapping) | `team_abbr` VARCHAR(4) ascii; `source_code`; `source_team_id` VARCHAR(64) | PK (`team_abbr`, `source_code`); `uq_team_source_id` (`source_code`, `source_team_id`); `fk_team_source_team` → `team` CASCADE; `fk_team_source_source` → `source` RESTRICT. Same shape as `player_source` and `game_source` (ADR-0023). Seeded in the migration for Sleeper's 32 current defense codes, mapped to the `team_abbr` the current season's nflverse data uses (expected identical except Sleeper `LAR` → `LA`; verified against the data before the seed is committed, PI-T06). Legacy abbreviations (36 `team` rows for 32 franchises, grouped by `team.team_id`) get no mapping |
| `platform_user` | PERSIST | `source_code`; `source_user_id`; `username` VARCHAR(64) NULL; `display_name` VARCHAR(64) NULL | PK (`source_code`, `source_user_id`); `fk_platform_user_source` → `source` RESTRICT. One row per platform account, so a user's display name is stored once (3NF, R11), not per league |
| `user_platforms` | PERSIST | `id` BIGINT UNSIGNED AUTO_INCREMENT; `user_id` VARCHAR(50) (the Firebase uid, ADR-0042); `source_code`; `source_user_id`; `link_method` ENUM('username'); `status` ENUM('active','inactive'); `generation` INT UNSIGNED DEFAULT 1; `connected_at` DATETIME(3); `disconnected_at` DATETIME(3) NULL; discovery state: `sync_attempt_at`, `sync_success_at`, `sync_error_at` DATETIME(3) NULL, `sync_error_code` VARCHAR(24) ascii NULL, `sync_season` SMALLINT UNSIGNED NULL | PK (`id`); `uq_user_platforms_account` (`user_id`, `source_code`, `source_user_id`); `fk_user_platforms_user` → `users` CASCADE; `fk_user_platforms_platform_user` (`source_code`, `source_user_id`) → `platform_user` RESTRICT; `ck_user_platforms_disconnected`: `(status = 'inactive') = (disconnected_at IS NOT NULL)`; `ix_user_platforms_platform_user` (`source_code`, `source_user_id`, `status`) for the authorization and daily-job joins (it also serves the foreign key, R6) |
| `platform_nfl_state` | CACHE (shared) | `source_code`; `season` SMALLINT UNSIGNED; `season_type` VARCHAR(16); `week` TINYINT UNSIGNED; `leg`, `display_week` TINYINT UNSIGNED NULL; `retrieved_at` DATETIME(3); `attempt_at`, `error_at` DATETIME(3) NULL; `error_code` VARCHAR(24) NULL | PK (`source_code`); `fk_platform_nfl_state_source` → `source` RESTRICT |

**Leagues and membership**

| Table | Class | Columns | Keys and constraints |
|---|---|---|---|
| `fantasy_league` | PERSIST | `id` BIGINT UNSIGNED AUTO_INCREMENT; `source_code`; `source_league_id`; `season` SMALLINT UNSIGNED; `name` VARCHAR(128); `status` VARCHAR(16) ascii; `season_type` VARCHAR(16) NULL; `total_rosters` TINYINT UNSIGNED; `previous_source_league_id` VARCHAR(64) NULL; 40 settings columns, each `NULL` when not sent (names, types and meanings in Appendix A §A3): 21 `TINYINT UNSIGNED` (format, weeks, slot counts, playoff, waiver, taxi and trade-review values, and the codes `league_type`, `waiver_type`, `playoff_type`, `playoff_round_type`, `playoff_seed_type`, `league_average_match`, `capacity_override`, `waiver_day_of_week`), 15 `BOOLEAN` (best ball, adds, trades, bench lock, offseason adds, daily waivers, veto poll, pick trading, taxi veterans, six reserve-status permissions), `waiver_budget` and `waiver_bid_min` `MEDIUMINT UNSIGNED`, `daily_waivers_last_ran` `SMALLINT UNSIGNED` and `daily_waivers_days_code` `INT UNSIGNED`. No JSON column | PK (`id`); `uq_fantasy_league_source` (`source_code`, `source_league_id`); `uq_fantasy_league_platform` (`id`, `source_code`), the target for children that must share the league's platform (R5, R8); `fk_fantasy_league_source` → `source` RESTRICT. `previous_source_league_id` has no foreign key: past seasons are never imported, so its target usually doesn't exist (recorded departure from R3, R31) |
| `user_leagues` | PERSIST | `source_code`; `source_user_id`; `league_id`; `left_at` DATETIME(3) NULL | PK (`source_code`, `source_user_id`, `league_id`); `fk_user_leagues_platform_user` (`source_code`, `source_user_id`) → `platform_user` RESTRICT; `fk_user_leagues_league` (`league_id`, `source_code`) → `fantasy_league` (`id`, `source_code`) CASCADE; `ix_user_leagues_league` (`league_id`) for the daily job. `left_at` is set when discovery for that league's season no longer returns it: access is kept (retention), synchronization through that user is not (§5.6) |
| `fantasy_league_scoring_rule` | PERSIST (current) | `league_id`; `stat_key` VARCHAR(64) ascii_bin; `points` DECIMAL(12,4) NULL (NULL = the key was sent without a value) | PK (`league_id`, `stat_key`); `fk_fantasy_league_scoring_rule_league` → `fantasy_league` CASCADE |
| `fantasy_league_position` | PERSIST (current) | `league_id`; `slot_index` TINYINT UNSIGNED; `slot_code` VARCHAR(16) ascii | PK (`league_id`, `slot_index`); `fk_fantasy_league_position_league` CASCADE. Renamed from `fantasy_league_roster_slot` so one name doesn't mean two things (R26) |
| `fantasy_league_member` | PERSIST | `league_id`; `source_code`; `source_user_id`; `team_name` VARCHAR(64) NULL; `is_commissioner` BOOLEAN; `left_at` DATETIME(3) NULL | PK (`league_id`, `source_user_id`); `fk_fantasy_league_member_league` (`league_id`, `source_code`) → `fantasy_league` (`id`, `source_code`) CASCADE; `fk_fantasy_league_member_platform_user` (`source_code`, `source_user_id`) → `platform_user` RESTRICT. A member who leaves keeps the row with `left_at` set, because owners and transaction creators reference it |

**Teams and rosters**

| Table | Class | Columns | Keys and constraints |
|---|---|---|---|
| `fantasy_team` | PERSIST (+ standings fields) | `league_id`; `roster_id` SMALLINT UNSIGNED; `owner_source_user_id` VARCHAR(64) NULL; standings: `wins`, `losses`, `ties` SMALLINT UNSIGNED NULL; `points_for`, `points_against` DECIMAL(7,2) NULL; `waiver_position` SMALLINT UNSIGNED NULL; `waiver_budget_used` MEDIUMINT UNSIGNED NULL; `total_moves` SMALLINT UNSIGNED NULL; `lists_supplied` BOOLEAN NOT NULL (v1.5, owner 2026-12-01): 1 when the latest validated roster read listed this team with every roster list supplied (`players`, `starters`, `reserve`, `taxi`), 0 when any list was missing or the team was absent. It records an observation, like `is_final`; it is not derivable from the slot rows, because a missing list keeps that group's earlier rows (§2.3) | PK (`league_id`, `roster_id`), the platform's own key, so every child's composite foreign key proves it belongs to the same league (R8); `fk_fantasy_team_league` CASCADE; `fk_fantasy_team_owner` (`league_id`, `owner_source_user_id`) → `fantasy_league_member` RESTRICT. One owner per team by structure, so no second unique key is needed |
| `fantasy_team_co_owner` | CACHE (reconciled with rosters) | `league_id`; `roster_id`; `source_user_id` | PK (`league_id`, `roster_id`, `source_user_id`); `fk_fantasy_team_co_owner_team` → `fantasy_team` CASCADE; `fk_fantasy_team_co_owner_member` (`league_id`, `source_user_id`) → `fantasy_league_member` RESTRICT. Replaces `fantasy_team_manager` |
| `fantasy_roster_slot` | CACHE (reconciled per league) | `league_id`; `roster_id`; `slot_group` ENUM('starter','bench','reserve','taxi'); `slot_index` TINYINT UNSIGNED; `source_player_id` VARCHAR(64) NULL (NULL = empty slot); `gsis_id` VARCHAR(10) ascii_bin NULL; `team_abbr` VARCHAR(4) ascii NULL | PK (`league_id`, `roster_id`, `slot_group`, `slot_index`); `fk_fantasy_roster_slot_team` → `fantasy_team` CASCADE; `fk_fantasy_roster_slot_player` → `player` RESTRICT; `fk_fantasy_roster_slot_team_defense` → `team` RESTRICT; `ck_fantasy_roster_slot_reference`: not both `gsis_id` and `team_abbr`, and neither without `source_player_id`. The separate `resolution` and `slot_code` columns of v1.0 are removed: both were derivable (R11, R39) |

**Matchups**

| Table | Class | Columns | Keys and constraints |
|---|---|---|---|
| `fantasy_matchup_team` | CACHE (current week) → PERSIST (completed weeks) | `league_id`; `week` TINYINT UNSIGNED; `roster_id`; `matchup_id` SMALLINT UNSIGNED NULL; `source_points`, `source_custom_points` DECIMAL(6,2) NULL; `is_final` BOOLEAN | PK (`league_id`, `week`, `roster_id`); `fk_fantasy_matchup_team_team` (`league_id`, `roster_id`) → `fantasy_team` CASCADE. Opponents are derived by equal `matchup_id` (no stored opponent column, R39). `is_final` records that the week was complete when last read; it never stops a re-read (§5.5) |
| `fantasy_matchup_slot` | as above | `league_id`; `week`; `roster_id`; `slot_group` ENUM('starter','bench'); `slot_index` TINYINT UNSIGNED; `source_player_id` NULL; `gsis_id` NULL; `team_abbr` NULL; `source_points` DECIMAL(5,2) NULL | PK (`league_id`, `week`, `roster_id`, `slot_group`, `slot_index`); `fk_fantasy_matchup_slot_matchup_team` → `fantasy_matchup_team` CASCADE; player and team foreign keys RESTRICT; `ck_fantasy_matchup_slot_reference` as for roster slots |

**Transactions**

| Table | Class | Columns | Keys and constraints |
|---|---|---|---|
| `fantasy_transaction` | PERSIST (incremental) | `league_id`; `source_transaction_id`; `type`, `status` VARCHAR(16) ascii; `week` TINYINT UNSIGNED NULL; `source_created_at`, `source_status_updated_at` DATETIME(3) NULL; `creator_source_user_id` VARCHAR(64) NULL; `waiver_bid` MEDIUMINT UNSIGNED NULL. No JSON column: `metadata` and unlisted fields are excluded (Appendix A §A10) | PK (`league_id`, `source_transaction_id`), so the platform key de-duplicates (no surrogate, one unique key, R32); `fk_fantasy_transaction_league` CASCADE; `fk_fantasy_transaction_creator` (`league_id`, `creator_source_user_id`) → `fantasy_league_member` RESTRICT; `ix_fantasy_transaction_week` (`league_id`, `week`) |
| `fantasy_transaction_roster` | PERSIST | `league_id`; `source_transaction_id`; `roster_id`; `role` ENUM('party','consenter') | PK (all four); `fk_fantasy_transaction_roster_transaction` CASCADE; `fk_fantasy_transaction_roster_team` (`league_id`, `roster_id`) → `fantasy_team` RESTRICT |
| `fantasy_transaction_player` | PERSIST | `league_id`; `source_transaction_id`; `action` ENUM('add','drop'); `source_player_id`; `roster_id`; `gsis_id` NULL; `team_abbr` NULL | PK (`league_id`, `source_transaction_id`, `action`, `source_player_id`); transaction CASCADE; team (`league_id`, `roster_id`) RESTRICT; player and team-defense RESTRICT; `ck_fantasy_transaction_player_reference` (not both) |
| `fantasy_transaction_pick` | PERSIST | `league_id`; `source_transaction_id`; `pick_season` SMALLINT UNSIGNED; `pick_round` TINYINT UNSIGNED; `original_roster_id`; `previous_owner_roster_id` NULL; `owner_roster_id` | PK (`league_id`, `source_transaction_id`, `pick_season`, `pick_round`, `original_roster_id`); transaction CASCADE; each of the three roster columns (`league_id`, …) → `fantasy_team` RESTRICT |
| `fantasy_transaction_budget` | PERSIST | `league_id`; `source_transaction_id`; `sender_roster_id`; `receiver_roster_id`; `amount` MEDIUMINT UNSIGNED | PK (`league_id`, `source_transaction_id`, `sender_roster_id`, `receiver_roster_id`); transaction CASCADE; both roster columns → `fantasy_team` RESTRICT; `ck_fantasy_transaction_budget_parties`: sender ≠ receiver |

**Synchronization and capability metadata**

| Table | Class | Columns | Keys and constraints |
|---|---|---|---|
| `fantasy_league_sync` | Sync metadata | `league_id`; `resource` ENUM('settings','members','rosters','standings','matchups','transactions'); `week` TINYINT UNSIGNED NOT NULL DEFAULT 0 (0 = not weekly); `attempt_at`, `success_at`, `error_at`, `forced_at` DATETIME(3) NULL; `error_code` VARCHAR(24) ascii NULL; `invalidation_version` INT UNSIGNED DEFAULT 0; `fresh_version` INT UNSIGNED NULL | PK (`league_id`, `resource`, `week`); `fk_fantasy_league_sync_league` CASCADE. Replaces the polymorphic `platform_sync_state`, whose `scope_id` could not carry a foreign key (R3, R4). Connection-level (discovery) state moved to `user_platforms`'s `sync_*` columns |
| `fantasy_league_capability` | Observation metadata | `league_id`; `capability` ENUM('player_scores','co_owners','taxi'); `checked_at` DATETIME(3); `observed_at` DATETIME(3) NULL | PK (`league_id`, `capability`); `fk_fantasy_league_capability_league` CASCADE. Records when an undocumented optional field was last looked for and last present (§6.4) |

**`job_run`:** `ALTER TABLE job_run MODIFY COLUMN kind ENUM('ingest','backfill','reconcile','platform_sync') NOT NULL;` keeps the existing `NOT NULL` (v1.0 omitted it, which would have made the column nullable).

**Deletion actions:** a league's child rows cascade from `fantasy_league`, for the later disconnect-and-delete gate; nothing in this slice deletes a league. Platform users and members are never deleted by a sync (`RESTRICT` from their referrers). Canonical `player` and `team` rows are never deleted (ADR-0028), so `RESTRICT` to them never blocks.

### 2.3 Load method (R32; ADR-0028 as scoped by ADR-0038)

- **Tables whose only unique key is the primary key** (every table except `fantasy_league`, `user_platforms` and `team_source`): `INSERT … ON DUPLICATE KEY UPDATE` on the primary key, with only data columns in the update list. MySQL leaves a row whose values are unchanged unwritten (affected rows 0), so `updated_at` moves only on a real change and the counts show what changed (ADR-0029, R28, R29, R32). Nothing is deleted and re-inserted.
- **Tables with more than one unique key:** `fantasy_league` (primary key `id`, `uq_fantasy_league_source`, `uq_fantasy_league_platform`) and `user_platforms` (primary key `id`, `uq_user_platforms_account`). Never `ON DUPLICATE KEY UPDATE` (R32; the owner rejected an exception, 2026-12-01). They are written by explicit insert and update, the pattern `player_source` and `game_source` already use:
  1. Inside the resource's transaction, a locking read on the natural key: `SELECT id, … FROM fantasy_league WHERE source_code = ? AND source_league_id = ? FOR UPDATE` (for a connection: `WHERE user_id = ? AND source_code = ? AND source_user_id = ?`).
  2. No row: `INSERT` without `id`; the new key is the statement's insert ID.
  3. A row: `UPDATE … WHERE id = ?` (a connection also `AND generation = ?`, §5.6). An update that sets the current values changes nothing, so the row's timestamps stay.
  4. **Concurrency:** two first imports of the same league (two accounts, or two requests) can both find no row. The locking read takes a gap lock on `uq_fantasy_league_source`, so the second `INSERT` waits, and InnoDB ends the pair with a deadlock (error 1213) or, once the first commits, a duplicate key (1062) on the natural key. Either error rolls the whole transaction back, and it is retried once from step 1, which then finds the row and updates it. A duplicate on any other key, or a second failure, is logged as `platform.error`, and the resource keeps its last good data. Coalescing of identical platform calls (ADR-0033) makes this rare within one process.
  5. `AUTO_INCREMENT` gaps from rolled-back inserts are expected (R45).
- `team_source` is seeded once by the migration and never written by a sync. `INSERT IGNORE` is never used.
- **Removing obsolete rows** ([ADR-0038](../design/decisions/ADR-0038-scope-adr-0028-to-the-nflverse-pipeline-and-remove-obsolete-platform-cache-rows-after-a-validated-response.md)): only after the whole response for the scope has passed validation, and in the same transaction as its upsert.

| Table | Scope | A row the validated response no longer contains |
|---|---|---|
| `fantasy_league_scoring_rule` | League | Deleted |
| `fantasy_league_position` | League | Deleted (`slot_index` beyond the new length) |
| `fantasy_team_co_owner`, `fantasy_roster_slot` | League (all rosters) | Deleted |
| `fantasy_matchup_team`, `fantasy_matchup_slot` | League and week, while the week is not final | Deleted |
| The same, once the week is final | League and week | Kept; logged as `platform.anomaly` (historical record) |
| `fantasy_transaction` and its four child tables | League and week | Kept; logged as `platform.anomaly` (historical record) |
| `fantasy_league_member`, `user_leagues` | League; connection and season | Kept, with `left_at` set (§5.6) |
| `fantasy_team`, `fantasy_league`, `platform_user` | — | Kept; an absent team is logged as `platform.anomaly` |
| `fantasy_league_sync`, `fantasy_league_capability`, `platform_nfl_state` | — | Metadata; upserted only |

- **Absent is not empty** (owner, 2026-12-01). A removal runs only for a list or object the validated response actually supplied. A roster list whose key is absent, or a `players` / `starters` list that is `null` while the league is not `pre_draft` or `drafting`, removes nothing from that team's group: its earlier rows stay, and the team's `lists_supplied` becomes 0. An absent undocumented field (`co_owners`, `taxi`, `starters_points`, `players_points`) never removes rows or overwrites a stored value with `NULL`: the stored records stay, and the capability observation records the absence (§6.4). A `null` that Appendix A defines as "none" (`reserve`, `taxi`, `co_owners`) is a supplied empty list. While a team's `taxi` list is missing, players already in its stored taxi rows and still in `players` stay taxi rather than becoming bench. A team absent from the response keeps its rows, gets `lists_supplied = 0`, and is logged as an anomaly.
- **Atomicity:** each resource refresh is one transaction (R30): lock the league's sync row (`SELECT … FOR UPDATE`), write, remove, record success, commit. A failed validation writes and removes nothing.
- **Referenced members first:** before a roster or transaction write, any owner, co-owner or creator ID without a member row triggers one members read for that league (only then). An ID still missing afterwards gets a minimal `platform_user` and member row with `left_at` set, and is logged as an anomaly. The write never drops the reference.

### 2.4 Access paths and indexes (R24, R25, R6)

| Access path | Served by |
|---|---|
| A viewer's connections | `uq_user_platforms_account` (leftmost `user_id`) |
| Leagues a viewer can reach (authorization) | `user_platforms` (`user_id`) → `user_leagues` PK (`source_code`, `source_user_id`, `league_id`) |
| Leagues with an active connection (daily job) | `ix_user_leagues_league` → `ix_user_platforms_platform_user` |
| A league's teams, slots, co-owners, members, rules, positions, sync rows | Each PK, leftmost `league_id` |
| A week's matchups | `fantasy_matchup_team` / `fantasy_matchup_slot` PK (`league_id`, `week`) |
| A week's transactions | `ix_fantasy_transaction_week` (`league_id`, `week`) |
| Foreign keys to `player`, `team`, `users`, `source`, members | The engine's own foreign-key indexes; none duplicated |

The v1.0 indexes `fantasy_league (season)`, `fantasy_matchup_team (league_id, week, matchup_id)` and `fantasy_team_manager (source_user_id)` are dropped: no query starts from them.

## 3. Backend module layout

`src/modules/platform/` follows the existing `model → service → graphql` layering and adds an adapter folder:

| Path | Holds |
|---|---|
| `sleeper/client.ts` | The only code that calls Sleeper (built, task 5) |
| `sleeper/validate.ts`, `sleeper/normalize.ts` | Type guards (built, task 5); Sleeper records → platform-neutral rows (§1.1) |
| `model/*.model.ts` | Hand-written SQL per table group; `IN (?)` loaders for DataLoaders |
| `service/connection.service.ts` | Connect, disconnect, reconnect, health, discovery reconciliation |
| `service/refresh.service.ts` | Freshness, blocking refresh, cooldown, invalidation guard (§5) |
| `service/import.service.ts` | Prioritized first import and background history import |
| `service/identity.service.ts` | Player and defense resolution (§3.4) |
| `service/access.service.ts` | Viewer → league access: NONE, RETAINED or ACTIVE (§6.5) |
| `service/capability.service.ts` | Capability states (§6.4) |
| `jobs/platform-history.job.ts` | Daily history entry point (scheduler calls it) |
| `graphql/platform.graphql.ts` | Types, queries, the first `Mutation` type (§6) |
| `src/lib/log.ts` | Structured log helper (built, task 5) |

### 3.4 Identity resolution

- A Sleeper player ID maps through `player_source` (`source_code = 'sleeper'`, `source_player_id`) to `gsis_id` (R36).
- A team code maps through `team_source` to `team_abbr`.
- Anything else is unresolved: the original ID is kept, both references stay NULL (ADR-0024). No name matching.
- Unresolved rows are re-resolved whenever their resource is refreshed. A mapping that changes rewrites only the affected rows (upsert), so `updated_at` shows when.
- Resolution kind is derived when read: empty (no source ID), player, team defense, or unresolved.

## 4. The Sleeper client (ADR-0033; built, task 5)

- `fetch` with an abort timer and a race that holds even if a transport ignores the abort signal: 5 s per attempt; one retry after 500–1,000 ms with jitter for network errors, timeouts and HTTP 500/502/503/504; never for other statuses; total budget 12 s.
- HTTP 429: wait `Retry-After` if that fits the budget, else `RATE_LIMITED`.
- In-process rate limit of 600 requests a minute; coalescing of identical concurrent requests.
- Live switch `SLEEPER_LIVE_ENABLED` (default `false`) → `LIVE_DISABLED` before any socket opens.
- Host fixed to `api.sleeper.app`; redirects refused; no credentials.
- **Error codes** (exposed in GraphQL): `TIMEOUT`, `NETWORK`, `UPSTREAM_ERROR` (5xx), `RATE_LIMITED` (429 or local budget), `NOT_FOUND` (404, or a `null` user body), `FORBIDDEN` (401, 403), `REJECTED` (400, other 4xx, any redirect), `MALFORMED_RESPONSE`, `LIVE_DISABLED`. v1.0 grouped 401/403 under `REJECTED`; the built client is corrected in task 5b (§10).

## 5. Refresh, import and synchronization (ADR-0032)

### 5.1 Blocking refresh

`ensureFresh(league, resource, week, {force})`:
1. Read the `fantasy_league_sync` row. **Fresh** = `success_at` within the resource's limit and `fresh_version = invalidation_version`.
2. Fresh and not forced: serve stored data.
3. Forced within 60 s of `forced_at`: no call; serve stored data with `cooldownUntil`.
4. Otherwise record `startedVersion = invalidation_version` and `attempt_at`, then call the client (coalesced).
5. On success: in **one transaction**, lock the sync row, upsert the data (§2.3), set `success_at` and `fresh_version = startedVersion`, clear `error_*`. A row invalidated while the call was in flight stays stale.
6. On failure: record `error_at` and `error_code`; serve the last good data as `STALE` with the error, or `UNAVAILABLE` when nothing usable is stored.

**Rosters and standings share one endpoint.** A successful `/rosters` read records success on both the `rosters` and `standings` rows in the same transaction; each is then judged against its own limit (5 min, 15 min). A stale `standings` row triggers a `/rosters` read only when the `rosters` row is not fresh enough to vouch for it (its `success_at` within 15 min). Transaction-driven invalidation bumps only `rosters`. So each resource reports its own freshness without extra requests.

### 5.2 Roster reconciliation

One transaction per league: lock the `rosters` sync row; ensure referenced members (§2.3); upsert `fantasy_team` (owner, standings, `lists_supplied`), `fantasy_team_co_owner` and `fantasy_roster_slot`; remove co-owner and slot rows absent from the validated response, only for lists the response supplied (ADR-0038, §2.3 "Absent is not empty"); record success on `rosters` and `standings`.

### 5.3 Transaction-driven invalidation

When a transaction write inserts a row, or changes `status` or `source_status_updated_at`, with `status = 'complete'` and any adds, drops, picks or budget, the same transaction increments `invalidation_version` on that league's `rosters` row. No roster read is triggered.

### 5.4 First import (on connect and reconnect)

Blocking, in order: NFL state → discovery for the current season → for each league: settings, members, rosters (teams, slots, standings), the current week's matchups, current and previous weeks' transactions. Then, not awaited (a logged background promise): weeks 1 … current − 1 of matchups and every week's transactions, oldest first. Access to a league never waits for it.

### 5.5 Daily history synchronization (corrected)

`PLATFORM_HISTORY_CRON` (default `30 6 * * *`), registered in `scheduledJobs()`, recorded in `job_run` (kind `platform_sync`). Once a day, for each current-season league reachable through at least one **active** connection whose membership has no `left_at`:
- re-read **every** week from the league's first week up to the current week, **finalized or not**, for matchups (team points, lineups, per-player points);
- re-read every week's transactions;
- upsert, so an unchanged week writes nothing and a correction updates only the changed rows (`updated_at` shows when) and is logged as `platform.correction` with league, week and counts;
- set `is_final` for weeks before the current `leg` (or all weeks once the league is `complete`); `is_final` never goes back from 1 to 0, so a week once final is never pruned, even if the platform's current week moves backwards;
- count a week as synchronized only when both reads succeed; a failed or refused read counts as failed in `job_run`;
- never remove a final week's rows or any transaction: a row missing from a later read is kept and logged as `platform.anomaly` (ADR-0038).

Bounded cost: about 2 × 18 requests per league a day, once a day, inside the 600-a-minute limit. No additional polling. Skipped entirely while `SLEEPER_LIVE_ENABLED=false` (logged).

### 5.6 Connections, discovery, membership and retention (ADR-0034)

- **Connect** `connectSleeper(username)`: validate `^[A-Za-z0-9_]{1,32}$` (trimmed); read `/user/{username}`; upsert `platform_user`; upsert the connection (`active`, `generation + 1`, `connected_at`); run §5.4.
- **Connection limits** (owner, 2026-12-01), enforced server-side before any outbound platform call:
  - At most **5 active Sleeper connections per account**. Inactive connections don't count: they make no platform calls, and they can't be deleted in this slice. A reconnect that would make a sixth active connection is refused too. The count is checked before the platform call, then again inside the activation transaction under a lock on the account's `users` row, so concurrent requests (from any process) can't exceed it. Refusal: `CONNECTION_LIMIT`.
  - At most **one `connectSleeper` attempt per account every 60 seconds**. Every attempt counts, including one that fails (bad input, unknown user, platform error). The attempt is claimed synchronously before any `await`, so two concurrent requests in the process can't both pass. Refusal: `CONNECT_COOLDOWN` with `extensions.retryAt`. The cooldown is held in process memory, like the platform rate budget (ADR-0033). One backend process runs today (ADR-0008); a deployment with several processes would need the cooldown moved to shared storage.
- **Discovery reconciliation** (per connection, per season, one transaction, only from a fully validated response): upsert `fantasy_league` and `user_leagues` rows (clearing `left_at` for a league seen again); set `left_at` on that user's links to leagues **of the same season** that the response no longer lists. Other seasons' links are untouched.
- **Access levels** (`access.service`): `ACTIVE` = the viewer has an active connection whose user–league link has no `left_at`; `RETAINED` = the viewer has any connection with any link to the league (inactive connection, or `left_at` set); `NONE` otherwise. `RETAINED` reads stored data marked `NOT_CURRENT` and never triggers a platform call, including the NFL state read for the current week (a stored copy is used). A viewer with no active connection also triggers none. After a failed NFL state read, no new read is tried for 5 minutes. Only `ACTIVE` viewers' requests, and the daily job, refresh a league.
- **Disconnect** `disconnectPlatform(id)`: one transaction: `inactive`, `disconnected_at`, `generation + 1`. Nothing is deleted.
- **Generation guard:** every connection-state write is `… WHERE id = ? AND generation = ?`, so an in-flight import that started under an earlier generation can't reactivate the connection or record success on it. Shared league rows may still be written by that in-flight call; they are correct data, and other accounts may rely on them.
- **Reconnect** `reconnectPlatform(id)`: re-reads `/user/{source_user_id}` (stable ID), sets `active`, `generation + 1`, clears `disconnected_at`, runs §5.4. Within 60 s of the last attempt it returns the current state without calls.
- **Shared leagues:** a league reached by several accounts is stored once. Freshness is computed per viewer: data refreshed by another account's active connection is still `NOT_CURRENT` for a `RETAINED` viewer.
- **A caller without a `users` row** can't connect: the account gate refuses it with `ACCOUNT_REQUIRED` ([accounts spec](ff-accounts-and-sign-in-spec.md) §4.2). Foreign keys are not relaxed. The dev bypass user of earlier versions is removed (accounts spec v1.2).

### 5.7 Health (per connection)

| State | When |
|---|---|
| `RECONNECT_NEEDED` | The last user read returned `NOT_FOUND` |
| `BROKEN` | The last discovery or league attempt failed and nothing succeeded in 24 h; or the last failure is `MALFORMED_RESPONSE`, `FORBIDDEN` or `LIVE_DISABLED` |
| `OUT_OF_DATE` | Any league resource the connection reaches is past its limit, or the last attempt failed with a success in the last 24 h |
| `OK` | Otherwise |

An inactive connection reports `status: INACTIVE` with its last health. Health is derived when read.

## 6. GraphQL contract (additive)

### 6.1 Schema

The backend had no `Mutation` type when this was written; this adds the first (built, backend `74f8d9a`; later features such as the E09 watch list extend it) (Pothos `builder.mutationType`). Timestamps are ISO-8601 UTC `String`s, as `DataFreshness` and `JobRun` already use. New type names don't collide with existing ones (`DataFreshness`, `Team`, `Player`, `User`).

```graphql
enum PlatformCode { SLEEPER }
enum ConnectionStatus { ACTIVE INACTIVE }
enum ConnectionHealth { OK OUT_OF_DATE BROKEN RECONNECT_NEEDED }
enum LeagueAccess { ACTIVE RETAINED }
enum FreshnessState { FRESH STALE NOT_CURRENT UNAVAILABLE }
enum PlatformErrorCode { TIMEOUT NETWORK UPSTREAM_ERROR RATE_LIMITED NOT_FOUND FORBIDDEN REJECTED MALFORMED_RESPONSE LIVE_DISABLED }
enum CapabilityName {
  READ_LEAGUE READ_MEMBERS READ_ROSTERS READ_STANDINGS READ_MATCHUPS READ_TRANSACTIONS
  READ_PLAYER_SCORES READ_CO_OWNERS READ_TAXI
  READ_PENDING_CLAIMS READ_PENDING_TRADES SET_LINEUP ADD_DROP SUBMIT_CLAIM TRADE_ACTIONS
}
enum CapabilityState { SUPPORTED UNSUPPORTED UNKNOWN TEMPORARILY_UNAVAILABLE }
enum CapabilityBasis { DOCUMENTED OBSERVED }
enum RosterCollection { COMPLETE INCOMPLETE }
enum SlotGroup { STARTER BENCH RESERVE TAXI }
enum PlayerResolution { PLAYER TEAM_DEFENSE UNRESOLVED }
enum LeagueResource { SETTINGS MEMBERS ROSTERS STANDINGS MATCHUPS TRANSACTIONS }

type PlatformError { code: PlatformErrorCode!  at: String! }
type ResourceFreshness {
  state: FreshnessState!
  maxAgeSeconds: Int!          # the resource's approved limit
  lastSuccessAt: String        # null = never retrieved
  lastAttemptAt: String
  error: PlatformError         # set while the latest attempt failed
  cooldownUntil: String        # set when a forced refresh was refused by the 60 s cooldown
}
type Capability {
  name: CapabilityName!  state: CapabilityState!  basis: CapabilityBasis!
  verifiedAt: String           # when the state was last established (documentation review, or the last observation)
  checkedAt: String            # OBSERVED only: when it was last looked for
}

type PlatformConnection {
  id: ID!  platform: PlatformCode!  sourceUserId: String!  username: String  displayName: String
  status: ConnectionStatus!  health: ConnectionHealth!
  connectedAt: String!  disconnectedAt: String
  discovery: ResourceFreshness!          # this connection's league discovery
}

type FantasyLeaguesResult {
  season: Int!
  discovery: [ConnectionDiscovery!]!     # one per viewer connection (active and inactive)
  complete: Boolean!                     # true only when every ACTIVE connection's discovery is FRESH
  data: [FantasyLeague!]                 # union over the viewer's connections, de-duplicated; null when no connection has usable discovery data; [] when discovery succeeded and found none
}
type ConnectionDiscovery { connection: PlatformConnection!  freshness: ResourceFreshness! }

type FantasyLeague {
  id: ID!  platform: PlatformCode!  sourceLeagueId: String!  season: Int!  name: String!  status: String!
  access: LeagueAccess!
  settings: LeagueSettingsResult!
  members: LeagueMembersResult!
  rosters: LeagueRostersResult!
  standings: LeagueStandingsResult!
  matchups(week: Int): LeagueMatchupsResult!            # default: current week
  transactions(week: Int): LeagueTransactionsResult!    # default: current week
  capabilities: [Capability!]!
  unresolvedPlayers: [UnresolvedPlayerRef!]!
}

type LeagueSettingsResult { freshness: ResourceFreshness!  data: LeagueSettings }   # data null = unavailable
type LeagueSettings {
  totalRosters: Int!  seasonType: String  leagueType: Int  bestBall: Boolean
  startWeek: Int  lastScoredWeek: Int  leagueAverageMatch: Int
  addsDisabled: Boolean  offseasonAddsAllowed: Boolean  benchLock: Boolean  capacityOverride: Int
  waivers: WaiverRules!  trades: TradeRules!  reserve: ReserveRules!  taxi: TaxiRules!  playoffs: PlayoffRules!
  positions: [String!]!                 # ordered roster_positions, every code as sent
  scoring: [ScoringRule!]!              # every key as sent; the frontend engine flags keys it can't interpret (§8)
}                                       # every scalar: null = not sent; codes as sent, meanings in Appendix A §A3
type WaiverRules { type: Int  budget: Int  bidMin: Int  clearDays: Int  dayOfWeek: Int  daily: Boolean  dailyHour: Int  dailyDaysCode: Int  dailyLastRan: Int }
type TradeRules { deadlineWeek: Int  disabled: Boolean  pickTradingAllowed: Boolean  reviewDays: Int  vetoVotesNeeded: Int  vetoAutoPoll: Boolean }
type ReserveRules { slots: Int  allowsOut: Boolean  allowsDoubtful: Boolean  allowsSuspended: Boolean  allowsNa: Boolean  allowsDnr: Boolean  allowsCovid: Boolean }
type TaxiRules { slots: Int  years: Int  allowsVeterans: Boolean  deadlineWeek: Int }
type PlayoffRules { weekStart: Int  teams: Int  type: Int  roundType: Int  seedType: Int }
type ScoringRule { statKey: String!  points: Float }     # points null = sent without a value

type LeagueMembersResult { freshness: ResourceFreshness!  data: [LeagueMember!] }
type LeagueMember { sourceUserId: String!  displayName: String  teamName: String  isCommissioner: Boolean!  current: Boolean! }

type LeagueRostersResult {
  freshness: ResourceFreshness!
  collection: RosterCollection          # null when data is null
  identity: IdentityCoverage            # null when data is null
  data: [FantasyTeam!]
}
type IdentityCoverage { references: Int!  resolved: Int!  unresolved: Int!  complete: Boolean! }
type FantasyTeam {
  id: ID!  rosterId: Int!  isViewerTeam: Boolean!
  owner: LeagueMember  coOwners: [LeagueMember!]!
  slots: [RosterSlot!]!
}
type RosterSlot { group: SlotGroup!  index: Int!  slotCode: String  player: LeaguePlayerRef }   # player null = empty slot
type LeaguePlayerRef { sourcePlayerId: String!  resolution: PlayerResolution!  playerId: ID  teamAbbr: String }
type UnresolvedPlayerRef { sourcePlayerId: String!  name: String  position: String  seenIn: [LeagueResource!]! }

type LeagueStandingsResult { freshness: ResourceFreshness!  data: [TeamStanding!] }
type TeamStanding {
  teamId: ID!  rosterId: Int!
  wins: Int  losses: Int  ties: Int  pointsFor: Float  pointsAgainst: Float
  waiverPosition: Int  waiverBudgetUsed: Int  totalMoves: Int
}

type LeagueMatchupsResult { freshness: ResourceFreshness!  week: Int!  data: [MatchupTeam!] }
type MatchupTeam {
  teamId: ID!  rosterId: Int!  matchupId: Int  opponentTeamId: ID
  sourcePoints: Float  sourceCustomPoints: Float  isFinal: Boolean!
  starters: [MatchupSlot!]!  bench: [MatchupSlot!]!
}
type MatchupSlot { index: Int!  player: LeaguePlayerRef  sourcePoints: Float }

type LeagueTransactionsResult { freshness: ResourceFreshness!  week: Int!  data: [LeagueTransaction!] }
type LeagueTransaction {
  id: ID!  sourceTransactionId: String!  type: String!  status: String!  week: Int
  createdAt: String  statusUpdatedAt: String  waiverBid: Int  creator: LeagueMember
  rosterIds: [Int!]!  consenterRosterIds: [Int!]!
  adds: [TransactionPlayer!]!  drops: [TransactionPlayer!]!
  picks: [TransactionPick!]!  budget: [TransactionBudget!]!
}
type TransactionPlayer { rosterId: Int!  player: LeaguePlayerRef! }
type TransactionPick { season: Int!  round: Int!  originalRosterId: Int!  previousOwnerRosterId: Int  ownerRosterId: Int! }
type TransactionBudget { senderRosterId: Int!  receiverRosterId: Int!  amount: Int! }

extend type Query {
  platformConnections: [PlatformConnection!]!
  fantasyLeagues(season: Int): FantasyLeaguesResult!    # default: current season
  fantasyLeague(id: ID!): FantasyLeague                 # null when absent or not reachable by the viewer
}
type Mutation {
  connectSleeper(username: String!): PlatformConnection!
  disconnectPlatform(connectionId: ID!): PlatformConnection!
  reconnectPlatform(connectionId: ID!): PlatformConnection!
  refreshFantasyLeague(leagueId: ID!, resources: [LeagueResource!]): FantasyLeague!   # forced; 60 s cooldown per resource; RETAINED access refreshes nothing
}
```

v1.3 removed `extraSettingsJson`: no unmodeled settings are stored (Appendix A). v1.4 groups the 40 settings into waiver, trade, reserve, taxi and playoff rule objects; fields marked *meaning unverified* in Appendix A are served as sent and are never presented as fact until fixtures confirm them. IDs: `FantasyLeague.id` is the database key; `FantasyTeam.id` is `<league id>:<roster id>`; `LeagueTransaction.id` is `<league id>:<source transaction id>`. Provider vocabularies (`status`, `type`, `slotCode`) stay `String`, documented as "as sent".

### 6.2 States (PI-R15)

| Situation | Shape |
|---|---|
| Legitimately empty (no transactions that week; no leagues found) | `data: []`, `state: FRESH` |
| Never retrieved and the platform failed | `data: null`, `state: UNAVAILABLE`, `error` set |
| Retrieved before, latest attempt failed | `data` = last good copy, `state: STALE`, `error` set |
| Viewer's access is retained only | `data` = kept copy, `state: NOT_CURRENT`, `access: RETAINED` |
| A value the platform didn't send (score not posted) | That field `null`; never `0`; `isFinal: false` |
| The platform refused (401/403) | `error.code: FORBIDDEN`; read capability `TEMPORARILY_UNAVAILABLE` |
| The platform rejected the request (400, other 4xx) | `error.code: REJECTED` |
| Platform has no such capability (writes, pending claims) | `Capability.state: UNSUPPORTED`, basis `DOCUMENTED` |
| Undocumented field not yet observed | `Capability.state: UNKNOWN` |
| League of another account; unknown ID | `fantasyLeague: null`; mutations `NOT_FOUND` |

### 6.3 Completeness, identity and freshness (three separate facts)

- **`collection`** (roster collection completeness): `COMPLETE` when the league has `total_rosters` teams and every one has `lists_supplied = 1`, that is, the latest validated response listed every team with every roster list supplied (a `null` `players` or `starters` list counts as supplied and empty only while the league is `pre_draft` or `drafting`). Otherwise `INCOMPLETE`. A missing list is never reported as an empty one (owner, 2026-12-01).
- **`identity`** (canonical mapping coverage): counts of non-empty roster references and how many resolved to a player or team defense. `complete` only when `unresolved = 0`. Naming unresolved players (`unresolvedPlayers`) never makes identity complete.
- **`freshness`**: as §5.1.
- **Current ownership** may be shown as current only when `collection = COMPLETE`, `identity.complete`, `freshness.state = FRESH` and `access = ACTIVE`. Any other combination is shown as of `lastSuccessAt`, with the gap named (frontend rule, §8). The backend reports the three facts; it does not compute availability (ADR-0036).

### 6.4 Capabilities

| Capabilities | Basis | How the state is set | Retained in |
|---|---|---|---|
| `READ_LEAGUE`, `READ_MEMBERS`, `READ_ROSTERS`, `READ_STANDINGS`, `READ_MATCHUPS`, `READ_TRANSACTIONS` (documented endpoints) | `OBSERVED` | `UNKNOWN` until the league's first attempt; `SUPPORTED` after a validated success (`verifiedAt` = its `success_at`); `TEMPORARILY_UNAVAILABLE` while the latest attempt failed (with the error on the resource's freshness) | `fantasy_league_sync` (derived; not stored twice) |
| `READ_PLAYER_SCORES`, `READ_CO_OWNERS`, `READ_TAXI` (undocumented fields) | `OBSERVED` | `UNKNOWN` until a validated response contains the field with a value; then `SUPPORTED`, `verifiedAt` = last observation, `checkedAt` = last look. Never `SUPPORTED` before observation | `fantasy_league_capability` |
| `READ_PENDING_CLAIMS`, `READ_PENDING_TRADES`, `SET_LINEUP`, `ADD_DROP`, `SUBMIT_CLAIM`, `TRADE_ACTIONS` | `DOCUMENTED` | `UNSUPPORTED` per platform: the API is read-only and exposes no pending activity; `verifiedAt` = the documentation review date (2026-12-01, [research](../research/sleeper-api-docs-and-terms-verification-2026-12-01.md)) | A versioned constant per platform in `capability.service.ts`; changed only with a new documentation review |

### 6.5 Authorization

- The account comes only from `ctx.user` (Firebase-verified). No argument carries a user ID.
- `fantasyLeague(id)` and every mutation resolve access first (`NONE` → `null` / `NOT_FOUND`, the same answer as a missing ID, so IDs can't be probed). `fantasyLeagues` lists only leagues reached through the viewer's own connections.
- Nested resolvers receive the parent `FantasyLeague` object, which carries the viewer's resolved access. Nested fields never accept a league ID from arguments. DataLoaders are created per request in the GraphQL context (ADR-0017), so cached loads never cross requests or accounts.
- Connection mutations match `WHERE id = ? AND user_id = ?`.
- `isViewerTeam` compares the team's owner and co-owners with the `source_user_id`s of the viewer's **active** connections only (owner, 2026-12-01); a disconnected account doesn't count.
- Linking a Sleeper username proves nothing about who owns that Sleeper account (approved design: public data, PI-R02). Another account linking the same username sees the same public leagues, stored once.

### 6.6 Errors

Mutation failures are `GraphQLError`s with `extensions.code`: `BAD_INPUT`, `NOT_FOUND`, `ACCOUNT_REQUIRED`, `PLATFORM_ERROR` (with `extensions.platformCode`), `CONNECTION_LIMIT`, `CONNECT_COOLDOWN` (with `extensions.retryAt`, ISO-8601) (§5.6). These are the backend's first extension codes; existing queries are unchanged. Read-side failures are values (`ResourceFreshness`), never errors. No secrets exist on this path. Trusted documents: the slice ships its operations as operator-style documents in `persisted/operator/` for local verification; the frontend registers its own when screens are built. The changes are additive, so existing clients are unaffected.

## 7. Structured logging

`src/lib/log.ts` (built): `logEvent(event, fields)` writes one JSON line through `console`. Never tokens, headers, usernames or payloads. Events: `graphql.operation`, `sleeper.call` (resource, outcome, status, attempts, retried, ms), `platform.cache` (resource, fresh/stale/miss/cooldown), `platform.sync` (job, leagues, ms, outcome, rows changed, unresolved, invalidations), `platform.correction`, `platform.anomaly`, `platform.unmapped_field` (field paths only), `platform.error`, `platform.retry` (a deadlock or natural-key duplicate retried once, §2.3 step 4; added during the build). No metrics tables.

## 8. Frontend contract (documented; no screens in this slice)

- Refetch triggers (foundation spec §6.3): sign-in or re-authentication, browser refresh, navigation, league selection, window focus (league queries only), explicit refresh (`refreshFantasyLeague`). No timed polling.
- Ownership and unrostered players (ADR-0036): rostered = the set of `slots[].player.playerId` (resolution `PLAYER`) plus `teamAbbr` (resolution `TEAM_DEFENSE`); unrostered = eligible players − rostered. Shown as current only under §6.3's four conditions; otherwise labelled with what is missing (incomplete rosters, unresolved players, stale or not-current data).
- Every league surface shows each resource's own `freshness.lastSuccessAt`.
- **Scoring interpretation (owner, 2026-12-01; ADR-0031 as revised):** the frontend scoring engine maps each `scoring[].statKey` it can interpret. Every other rule, and any rule with `points: null`, is kept, shown with the league's scoring flagged **not applied by our engine**, and makes that league's calculated points **incomplete** until the engine learns the code. The flag is computed where the engine is (ADR-0007), so the list of supported codes lives in one place; the backend never drops or filters a rule.

## 9. F04 — Player headshots (separate work item; built)

Built per [player explorer spec](ff-player-explorer-spec.md) §6.1 and §9.1. Remaining: the database coverage query and the manual check in the app.

## 10. Verification and build order

**Baseline first:** backend `lint`, `typecheck`, `test` (with `TEST_DATABASE_URL`); frontend `format:check`, `lint`, `typecheck`, `test`, `build`.

| # | Task (tracker) | Repo | Depends on | Done when | Verified by |
|---|---|---|---|---|---|
| 1–2 | F04 headshots | backend, frontend | — | Built | Coverage query; manual check |
| 3 | Migration 0018 + models (2.1.04) | backend | approval | §2 as approved | **Extended schema check**: `ALL_TABLES` and the foreign-key count include the 21 tables; required composite foreign keys listed; every constraint named per §2.1; no `_ibfk_` names; every new table has database-set `created_at`/`updated_at`; `job_run.kind` still `NOT NULL`; provider ID columns `VARCHAR(64) ascii_bin`; `team_abbr` columns match `team`; strict `sql_mode` asserted (R46); **no `JSON` column in a platform table** (R9); the existing R32 source check extended to `fantasy_league` and `user_platforms` (no `ON DUPLICATE KEY UPDATE`; no `INSERT IGNORE` anywhere) |
| 4 | Identity resolution (2.1.08) | backend | 3 | PI-T06 | mapped, unresolved, conflicting, DEF alias, legacy codes; re-resolution after a mapping arrives |
| 5 | Sleeper client + validation (2.1.05) | backend | — | Built and fixture-verified | 25 fixture tests |
| 5b | Client corrections from v1.2 and v1.3 | backend | 5 | 401/403 → `FORBIDDEN`; `players: null` kept as "not supplied"; ID length 64; league `settings` parsed into the 40 mapped fields, no pass-through object; every roster list and undocumented field reported as absent, `null` or supplied, never collapsed to an empty list (v1.5); transaction `extra` removed; `team_name` rejected when too long, never truncated (built code slices it to 64); a `null` scoring value kept as `NULL`, not dropped; scoring keys up to 64 characters, any case; slot codes may contain digits; unmapped field paths reported for logging | fixture tests, one per mapped field and one per exclusion rule |
| 6 | Normalize, import, connect, discovery (2.1.05) | backend | 3–5b | PI-T01–T05; prioritized import | fixture integration tests incl. **discovery reconciliation** (`left_at` set and cleared, other seasons untouched); **field mapping** (each mapped field fixture → column; excluded and unlisted fields not stored, unlisted paths logged; a wrong-typed mapped field writes nothing); **concurrent first import** of one league from two connections (one row; deadlock or duplicate retried once) |
| 7 | Refresh, reconciliation, invalidation, health, daily job (2.1.09) | backend | 6 | PI-T04, PI-T09, PI-T10 | **idempotency** (second identical sync writes nothing; `updated_at` unchanged); **obsolete-row removal** (a dropped player, co-owner, scoring key or position removed in the same transaction; a failed or malformed response removes nothing; final weeks and transactions never removed); **co-owner and member reconciliation**; **independent roster/standings freshness**; invalidation guard; cooldown; **finalized-week corrections** (changed points after `is_final` are updated and logged); partial and failed responses keep last good data; **absent is not empty** (a missing roster list removes nothing and makes `collection` `INCOMPLETE`; an absent `co_owners`, `taxi` or per-player points field keeps the stored records) |
| 8 | GraphQL + authorization (2.1.04, 2.1.10) | backend | 6–7 | PI-T07, PI-T08 | GraphQL tests with two accounts: direct, nested and mutation isolation (`NOT_FOUND`); `ACTIVE` vs `RETAINED` access; disconnect/reconnect generation guard; completeness, identity and freshness reported independently; multi-connection discovery with one failing connection; capability states before and after observation |
| 9 | Logging | backend | 5–7 | §7 events, no secrets | log helper tests; inspected output |
| 10 | Verification and reconciliation (2.1.14) | all | 1–9 | PI-T01–T10 fixture-verified; PI-T11 blocked until permission | independent review; `npm audit`; doc check |

**Progress, 2026-12-01** (kept here only until GitHub Issues are in use):
- Tasks 1–2 (F04) are built on branch `f04-player-headshots` (backend `dba9945` and `1e84ebc`, frontend `497ecf8`), and the automated checks pass. Still to verify: the database coverage query and the manual check in the app (local MySQL was down).
- Task 5 is built and fixture-verified on backend branch `platform-sleeper-client` (`e517ff1`), with 25 fixture tests. It includes the structured log helper from task 9.
- The owner approved v1.4 for implementation (2026-12-01). Built on backend branch `platform-sleeper-client`, lint, type-check and 96 unit and fixture tests passing:
  - Task 5b `5b3a84f`: validator per Appendix A (40 typed settings, every scoring key and position, null kept, 64-character IDs, no truncation, absent versus null versus empty lists, unmapped field paths), 401/403 → `FORBIDDEN`.
  - Task 3 `376f165` (seed revised in `3a5266b`): migration 0018 and the extended schema check. The `team_source` seed inserts the 32 codes `team` holds, so an empty database (CI) applies cleanly; the migration's pre-check lists missing codes, and the seed is re-run after the first teams load on a fresh install.
  - Task 4 `e4de325`: identity resolution.
  - Normalization `7511a7b`; tasks 6–7 `4c392a0`: models, refresh, removal (only for supplied lists), referenced members, discovery, capabilities, health, first import, daily job (registered at 06:30; skipped while live calls are off).
  - Task 8 `3a5266b`: GraphQL contract; the printed schema matches §6.1 exactly (types, fields, arguments, nullability, enums). Per-request loading uses a memo keyed by the request context instead of the DataLoader package (no new dependency); cached loads never cross requests or accounts.
- **Database checks run, 2026-12-01:** `runpure_test` built from `sql/0001`–`0018` in a local MySQL 8.4 (migration 0018 applied without error), then the full suite: **135 tests, all passing**, including the extended schema check, the platform integration tests (PI-T01–T05, PI-T07, PI-T08 and the §5.5 corrections on fixtures) and the GraphQL two-account tests. They found one defect, fixed in backend `09559e9`: GraphQL judged freshness on the wall clock instead of the services' clock. Test files now run one at a time so suites sharing the test database don't interfere. Task 9: the log carried only the §7 events and `platform.retry`; no tokens, headers, usernames or payloads. Still open: task 10's independent review; PI-T11 blocked (D-018); migration 0018 not applied to the dev database.
- `npm audit --omit=dev`: 2 critical and 6 moderate advisories in transitive dependencies, unchanged from `main` (the lockfile is not touched by this work).
- Nothing is merged or pushed.

Every task reports implemented, fixture-verified, live-verified, accepted and deployed separately. Live verification is blocked by D-018 until the owner records permission.

## 11. Points for the owner's technical approval

**Owner's answers, 2026-12-01:** items 1, 4, 5, 6, 8 and 9 approved (item 4: hand-written validation). Items 2, 3 and 7 approved with v1.4 (final technical approval, 2026-12-01; §12.7).

1. **Shared league storage** (§2): approved.
2. **Schema** (§2) and **field mapping** (Appendix A), revised in v1.4.
3. **Another account's league reads as not found** (§6.5).
4. **No validation library**: approved.
5. **Sleeper players map** for labels only: approved.
6. **Undocumented but returned fields**: approved; reported `UNKNOWN` until observed (§6.4).
7. **GraphQL contract** (§6), revised in v1.4.
8. **F04 headshots** through `next/image`: approved.
9. **Execution plan** (§10) and `SLEEPER_LIVE_ENABLED=false`: approved.

## 12. Technical review, 2026-12-01 (owner-directed)

### 12.1 Confirmed defects, corrected in v1.2

| # | Defect (checked against) | Correction |
|---|---|---|
| D1 | `job_run` ALTER dropped `NOT NULL` (migration 0015 line 35 declares `… NOT NULL`) | ALTER repeats `NOT NULL` |
| D2 | Polymorphic `platform_sync_state.scope_id` had no foreign key (R3, R4, R8) | Split: `fantasy_league_sync` with a cascading foreign key; connection state on `platform_connection` |
| D3 | Delete-and-reinsert roster replacement reset `created_at`/`updated_at` on unchanged rows (ADR-0029 intent, R28) and contradicted ADR-0028's upsert method | Upsert on the primary key everywhere; removal of absent rows per ADR-0038 (v1.3) |
| D4 | Surrogate team and transaction keys let child rows point at another league's team (R8) | Natural keys (`league_id`, `roster_id`) and (`league_id`, `source_transaction_id`); every child uses composite foreign keys |
| D5 | `fantasy_team_manager` stored owner and co-owners in one table, with no rule of one owner per team and no reconciliation of removed co-owners | Owner is a `fantasy_team` column (structurally one); co-owners in `fantasy_team_co_owner`, reconciled with each roster read |
| D6 | `platform_user_league` never recorded leagues that discovery stopped returning, so access and synchronization rights were indistinguishable | `left_at`; access levels `ACTIVE` / `RETAINED` / `NONE` (§5.6) |
| D7 | Display names stored per league member: a fact about the platform user (3NF, R11) | `platform_user` table |
| D8 | Members had no foreign key to their league's platform, and owners/creators had none to members (R3, R8) | Composite foreign keys via `uq_fantasy_league_platform`; members kept with `left_at` so references hold |
| D9 | Derived columns stored: `resolution`, roster `slot_code`, `first_seen_at`/`last_seen_at` (R11, R39, R28) | Removed; derived when read, or from `created_at`/`updated_at` |
| D10 | Provider ID columns were 32 characters and named `external_*`, unlike `player_source.source_player_id VARCHAR(64)` (R26, R34) | `source_*_id VARCHAR(64) ascii_bin` |
| D11 | Constraint names, `ON DELETE` actions and `CHECK`/`NOT NULL` pairing not specified (R41–R44) | §2.1 conventions; every constraint named |
| D12 | Unused or redundant indexes (R24) | Dropped (§2.4) |
| D13 | `fantasy_league_roster_slot` and `fantasy_roster_slot`: one word, two concepts (R26) | `fantasy_league_position` |
| D14 | Roster and standings shared one freshness object despite 5- and 15-minute limits | Separate `standings` field and sync row; one `/rosters` read refreshes both (§5.1) |
| D15 | `complete` mixed collection completeness with identity; the `null` players list was lost in validation | `collection`, `identity` and `freshness` reported separately (§6.3); validator fix in task 5b |
| D16 | HTTP 401/403 grouped as `REJECTED` | `FORBIDDEN` |
| D17 | Capability states had no defined source; undocumented fields were listed `UNKNOWN` but with no retained observation | §6.4 rules; `fantasy_league_capability` |
| D18 | One freshness object for leagues across several connections hid partial failures | `FantasyLeaguesResult.discovery` per connection and `complete` |
| D19 | `extend type Mutation` assumed a `Mutation` type the backend doesn't have; `TeamManager.role` and slot `group` were strings | `type Mutation`; `SlotGroup` enum; owner/co-owners as members |
| D20 | Daily sync re-read only weeks "not yet final", so finalized results were never re-checked for corrections | Every week re-read daily, finalized or not (§5.5) |
| D21 | The verification plan didn't extend the existing schema check, whose table list and foreign-key count (86) would fail on migration 0018 | Task 3 extends it; tasks 6–8 add the listed tests |

### 12.2 Reviewed and kept (with reasons)

| Item | Reason |
|---|---|
| `AUTO_INCREMENT` keys on `fantasy_league` and `platform_connection` alongside a natural unique key | Short durable key for many children (R2, R37); gaps expected (R45). Since v1.3 written by explicit insert and update, so R32 holds without exception (§2.3) |
| `gsis_id` / `team_abbr` stored next to `source_player_id` | R36 (store the master key) plus ADR-0024 (keep the original ID when unresolved); provenance is a PRD requirement |
| `previous_source_league_id` without a foreign key | Its target is a past-season league, which is never imported |
| `week = 0` for non-weekly sync rows | Keeps the key `NOT NULL` (R42) |
| `team_source` as a new mapping table | No team-level provider mapping exists; it mirrors `player_source` and `game_source` (ADR-0023). Franchise grouping stays on `team.team_id`. Not a duplicate |
| `NOT_FOUND` for another account's league | As proposed in v1.0 |
| Text columns inherit the database character set | Existing convention; the database charset script is the schema review's open item O10 b, not changed here |

### 12.3 Q1 — answered by the owner, 2026-12-01: Option A ([ADR-0038](../design/decisions/ADR-0038-scope-adr-0028-to-the-nflverse-pipeline-and-remove-obsolete-platform-cache-rows-after-a-validated-response.md))

**Does ADR-0028's "no load statement deletes rows" constraint cover platform caches?**

- **Why it matters:** a dropped player must leave the current roster, and a removed co-owner, scoring key or withdrawn matchup row must disappear. ADR-0028's own text is written for the pipeline (its context is "the pipeline loads nflverse's files"; its reconciliation reads "nflverse's current file"), but its title and binding constraint say "every table" and "no load". ADR-0028 is frozen (Implementation started 2026-11-27), so a different rule for platform caches needs a new ADR, not an edit.
- **Constraints:** ADR-0031 calls rosters a replaceable cache, swapped as a whole league at once; PI-R05 requires complete, current rosters; ADR-0029 requires timestamps that show real changes.
- **Option A (recommended):** a new ADR scoping ADR-0028 to the nflverse pipeline. Platform caches upsert, then delete the rows the platform's latest fully validated response no longer contains, in the same transaction. Membership and user–league rows use `left_at` instead. Simple reads, correct current data, unchanged rows keep their timestamps.
- **Option B:** ADR-0028 applies to platform tables too. No sync deletes rows: absent rows get a `removed_at` column, every read filters on it, and a quarterly job purges them. Works, but adds a column and a filter to six tables, and keeps removed players in the tables for up to three months.
- **Impact:** A adds one ADR and no schema change beyond §2. B adds `removed_at` to `fantasy_team_co_owner`, `fantasy_roster_slot`, `fantasy_matchup_slot`, `fantasy_league_scoring_rule`, `fantasy_league_position` and `fantasy_matchup_team`, plus a quarterly platform purge job.

### 12.4 Owner decisions of 2026-12-01 (second round) and the v1.3 changes

| Decision | Change in v1.3 |
|---|---|
| **Q1: A.** ADR-0028 scoped to the nflverse pipeline; platform caches remove obsolete rows after a fully validated response, preserving unchanged rows, timestamps, historical records and `left_at` | [ADR-0038](../design/decisions/ADR-0038-scope-adr-0028-to-the-nflverse-pipeline-and-remove-obsolete-platform-cache-rows-after-a-validated-response.md); §2.3 removal table; §5.2, §5.5; task 7 tests |
| **R32 exception rejected.** Explicit inserts and updates with concurrency safeguards | §2.3: locking read, insert or update, one retry on deadlock or duplicate; the `LAST_INSERT_ID(id)` upsert removed; schema check extended (task 3); concurrency test (task 6) |
| **R9 exception rejected.** Field-by-field mapping; relevant fields normalized, the rest excluded; no JSON, key-value or EAV substitute | [Appendix A](ff-platform-integration-spec-sleeper-field-mapping.md); `fantasy_league.extra_settings` and `fantasy_transaction.extra` removed; 15 typed settings columns; GraphQL `extraSettingsJson` removed and 8 settings fields added; validator corrections (task 5b); mapping tests (task 6) |

Found while doing this (confirmed against the built client `e517ff1`): the validator truncates `team_name` to 64 characters, drops `null` scoring values, and passes league `settings` and transaction `metadata` through untyped. Each contradicts the mapping rules; all four are in task 5b.

Concerns, not defects: Appendix A's evidence for undocumented keys is a 2023 community capture, so the key lists are re-checked against fixtures from real responses once permission exists. Sleeper's `league_season` "flips in December", before the NFL season ends; discovery uses `season`, which is right in season, and is revisited before the offseason rollover.

### 12.5 Q2 — answered by the owner, 2026-12-01: Option A, with every unknown scoring key retained and flagged (§12.6)

**How do ADR-0031 and PRD requirement PI-R04 apply now that JSON storage is rejected?**

- **Why it matters:** ADR-0031 says "relevant fields the app doesn't model … are kept" and "unsupported custom settings are kept as the platform sent them". PI-R04's acceptance says "unknown keys are preserved as sent". A key Sleeper adds later can't be kept without a JSON or key-value column, which the owner has ruled out. ADR-0031 has no Implementation started line, so it can be revised in place; PI-R04 is an approved requirement.
- **Option A (recommended):** every scoring key and every roster position is kept as sent, as rows (`fantasy_league_scoring_rule`: one rule per row, one value of one type and one meaning, points per unit of a stat; not a catch-all). Every other field is mapped or excluded per Appendix A; a field outside it is not stored, is logged by name, and is mapped later by a spec change. ADR-0031's two bullets and PI-R04's acceptance are reworded to say this.
- **Option B:** scoring keys are also limited to a documented list: a seeded reference table of Sleeper stat codes with a foreign key from each rule. An unlisted scoring key is not stored; the league's scoring is reported as incomplete and the key logged. Same rewording, and PI-R04 no longer keeps every scoring key.
- **Impact:** A changes no table in §2. B adds one reference table (64 seeded codes), a foreign key, an `incomplete` flag on scoring in GraphQL, and a seed update whenever Sleeper adds a stat.

### 12.6 Owner decisions of 2026-12-01 (third round) and the v1.4 changes

| Decision | Change in v1.4 |
|---|---|
| **Q2: A.** Every scoring key and lineup position preserved as normalized rows; scoring not restricted to known codes; unknown scoring keys retained and flagged when the engine can't interpret them | [ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) revised in place (it had no Implementation started line); PRD PI-R04 reworded; Appendix A §A4, §A5; `stat_key` 64 characters of any case; `points` may be `NULL`; GraphQL `ScoringRule.points` nullable; frontend flag (§8) |
| **Verify the 32 excluded settings against approved requirements and downstream features; never exclude to simplify** | Each key was checked against PI-R01–PI-R16 and the approved Lineup management, Trades and Weekly review PRDs. **25 moved to mapped**, giving 40 settings columns; **7 stay excluded**, each with its reason (Appendix A §A3). GraphQL settings grouped into rule objects |

**The 25 settings moved to mapped, and what depends on them:**

| Settings | Approved requirement that depends on them |
|---|---|
| `reserve_allow_out`, `_doubtful`, `_sus`, `_na`, `_dnr`, `_cov`; `taxi_years`, `taxi_allow_vets`, `taxi_deadline`; `bench_lock`; `capacity_override`; `offseason_adds` | Lineup management: problem list (injured reserve, locked), legal-action validation ("the league's actual rules", "roster limits and transaction rules") |
| `waiver_day_of_week`, `daily_waivers`, `daily_waivers_hour`, `daily_waivers_days`, `daily_waivers_last_ran` | Lineup management: waiver calendar ("the league's actual run schedule") |
| `trade_review_days`, `veto_votes_needed`, `veto_auto_poll`, `pick_trading` | Trades: proposal lifecycle ("awaiting league review", "vetoed"); draft-pick trades (its open question) |
| `playoff_teams`, `playoff_type`, `playoff_round_type`, `playoff_seed_type` | PI-T04 (pairing in playoff weeks, where a round can span weeks); Weekly review (place in the standings) |

**Still excluded (7):** `num_teams` and `leg` (duplicates, R39); `max_keepers` and `draft_rounds` (no approved keeper or draft requirement); `veto_show_votes` (only how Sleeper's own app displays votes); `commissioner_direct_invite` (league administration); `last_report` (meaning unverified, no dependent requirement; re-checked at fixture verification). League metadata stays excluded; division names wait for a team-to-division assignment in the evidence (Appendix A §A6).

**Concerns, not defects:** 18 mapped settings carry *inferred* or *unverified* meanings (Appendix A marks each); they are stored as sent and not presented as fact until fixtures confirm them. `daily_waivers_days` is a packed code stored as one value until its encoding is verified, when the Lineup management spec decodes it into one row per day (R9). A boolean column rejects any value other than 0 or 1, so an unexpected code fails the whole league response rather than being stored wrongly; fixture verification confirms the boolean set first.

### 12.7 Owner decisions of 2026-12-01 (fourth round): final approval and implementation directives

| Decision | Change in v1.5 |
|---|---|
| **v1.4 approved**, including the frontend scoring interpretation under ADR-0007 (§8) | Status Approved; §11 items 2, 3 and 7 approved; Appendix A Accepted |
| **Missing roster collections distinguishable from empty ones** | Owner chose the team column (asked 2026-12-01; options were a team column, a league-level sync column, or rejecting such responses): `fantasy_team.lists_supplied` (§2.2); `collection` defined from it (§6.3); Appendix A §A8 |
| **Absent undocumented fields never trigger deletion of valid cached records** | §2.3 "Absent is not empty"; Appendix A §A8, §A9; task 7 tests |
| **Strict compliance with R9 and every approved database principle** | Unchanged rules (§2.1); the new column is a typed observation, written only when it changes (R28) |
| **Unverified field meanings tracked for live verification** | Appendix A §A13 register; checked first at live verification (task 10, PI-T11) |

Interpretation, stated for the owner: "absent" means the key is missing from the response. A `null` that Appendix A already defines as "none" (`reserve`, `taxi`, `co_owners`) is a supplied empty list, as approved. Absent league `settings` keys keep Appendix A rule 5 (stored as `NULL`): they are values of the league row, not cached records.

### 12.8 Independent review, 2026-12-01 (task 10), and the owner's decisions on it

Two reviewers, independent of the implementation, read the code against this spec: one for data integrity and spec conformance, one for security and the GraphQL contract. Each finding was checked against the code before it was accepted. Every finding below is fixed in backend `9be5445` and verified on MySQL 8.4 (`runpure_test`, `sql/0001`–`0018`): **155 tests pass**, with lint and type-check clean and the printed schema unchanged.

**Owner decisions (2026-12-01):** connection limits of 5 active connections and one connect attempt per minute, enforced before any outbound call, safe under concurrent requests, failed attempts included (§5.6); `isViewerTeam` counts active connections only (§6.5).

| # | Finding (severity) | Remediation | Verified by |
|---|---|---|---|
| R1 | Absent or `null` matchup `starters` / `players` became empty lists and deleted the week's stored slots (important) | Treated as not supplied: that group is neither written nor pruned (Appendix A §A9) | Unit: validator and normalizer tests; DB: "absent matchup lists keep the stored lineup" |
| R2 | A placeholder member overwrote a known user's display name with `NULL` (important) | The placeholder insert never updates an existing `platform_user` | DB: "a placeholder member never blanks a known user's display name" |
| R3 | The daily job reported `ok` when every read failed (important) | `ensureFresh` returns its outcome; a week counts only when both reads succeed | DB: "the daily job counts failed weeks" |
| R4 | `is_final` could go back to 0, after which a final week's rows could be pruned (important) | `is_final = GREATEST(stored, new)` | DB: "a final week stays final when the current week goes backwards" |
| R5 | Transactions and rosters writes took locks in opposite orders (deadlock risk) (minor) | A transactions write locks the rosters sync row first | Covered by the full DB suite; no deadlock observed |
| R6 | `leg: null` and `roster_ids: null` accepted; out-of-range times reached the database (minor) | Both required (Appendix A §A10); times bounded to 2100; change detection by transaction ID | Unit: validator tests; DB: "invalidation … an unchanged re-read does not" |
| R7 | Deleting a populated league fails (1451): team-referencing children and member references are `RESTRICT` (minor; spec-level) | **Not changed.** Nothing in this slice deletes a league. Confirmed on MySQL. To decide with the disconnect-and-delete gate: cascade those foreign keys, or delete in dependency order | Ad-hoc SQL on `runpure_test` (rolled back) |
| R8 | Weak tests: concurrent import asserted only one league row (minor) | Asserts both connects succeed and both links exist; added tests for invalidation, placeholders, the daily job, absent matchup lists and `is_final` | DB tests above |
| S1 | `connectSleeper` had no limit or cooldown, so one account could drain the shared rate budget (important) | Owner-approved limits (§5.6) | DB: four connect-limit tests (cooldown including a failed attempt, no call while refused, concurrent attempts, sixth connection refused, re-check under the account lock) |
| S2 | `fantasyLeagues(season)` for another season called discovery and overwrote the current season's state (important) | Another season is read from storage only; `complete` is false for it | DB: "another season is read from storage" |
| S3 | RETAINED viewers and accounts without connections triggered NFL state reads; no backoff after a failure (important) | Stored state only for them; 5-minute backoff; current week resolved once per request | DB: "RETAINED access makes no platform call at all" |
| S4 | A failed attempt inside the limit reported `FRESH` (minor) | `STALE` with the error (§6.2) | Unit: access service test |
| S5 | A forced refresh of every resource read `/rosters` twice (minor) | Standings dropped when rosters is in the same request (§5.1) | DB: "reads /rosters once" |
| S6 | Bodies of non-200 responses were never released (minor) | Released before the status is handled | Unit: client test; real-HTTP test of the body cap and redirect refusal |
| S7 | Two in-memory maps grew without limit (minor) | Unmapped-field keys cleared daily; player labels capped at 5,000 | Code review |
| S8 | Missing negative tests (important) | Malformed and probing IDs, out-of-range week and season, unsafe usernames, another account's reconnect and lists, missing ID answered the same as another account's | DB: "negative GraphQL cases" |

Two of these were found by the database tests before the review, not by it: GraphQL freshness used the wall clock (fixed in `09559e9`), and test files interfered when run in parallel.

**Still open:** R7 (decide with the delete gate); `npm audit` reports 2 critical and 6 moderate advisories in transitive dependencies, already on `main` and not part of this work; live verification blocked (D-018); migration 0018 not applied to the dev database.
