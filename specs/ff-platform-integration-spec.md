# Implementation Spec — Platform Integration (Sleeper read slice)

**How the backend connects a Runpure account to Sleeper, imports and refreshes the account's current-season leagues, and serves them through GraphQL. Includes the separate F04 headshot work item.**

**Date:** 2026-12-01 · **Version:** v1.1 · **Status:** Partly approved (owner, 2026-12-01; §11): shared league storage, hand-written validation, the players-map rule, use of undocumented returned fields, the F04 headshot approach and the execution plan are approved. **Still Proposed (Claude, 2026-12-01), pending the owner's review:** the physical schema (§2) and the GraphQL contract (§6). Nothing that depends on them is built until they are approved. §0.1 lists owner decisions.
**Implements:** [`prds/infra-platform-connections.md`](../prds/infra-platform-connections.md) (Sleeper slice: PI-06, PI-R01–PI-R16, PI-T01–PI-T11); tracker E04 / F08 / M02, tasks 2.1.04, 2.1.05, 2.1.08, 2.1.09, 2.1.10, 2.1.14.
**Builds on:** [`specs/ff-data-etl-storage-spec.md`](ff-data-etl-storage-spec.md) (the `player`, `team`, `source` and `player_source` tables); [`specs/ff-frontend-foundation-spec.md`](ff-frontend-foundation-spec.md) (data layer, refresh triggers).
**Evidence:** [`research/sleeper-api-docs-and-terms-verification-2026-12-01.md`](../research/sleeper-api-docs-and-terms-verification-2026-12-01.md), [`research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md`](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §1.
**Backend inspected:** `runpure-ff-backend` at `b03017c` (2026-12-01). Latest migration `0017`; modules `account`, `health`, `nfl`, `pipeline`; Pothos with scope-auth; trusted documents; `console` logging; no validation library.

---

## 0. Decisions

### 0.1 Owner decisions this spec implements

| Source | What it means here |
|---|---|
| [ADR-0001](../design/decisions/ADR-0001-design-for-multiple-users-from-day-one.md) | Every connection row carries `user_id`. Every resolver checks the account. League data is shared by league, not copied per user (guardrail row 6) |
| [ADR-0007](../design/decisions/ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md) | The backend stores league scoring rules and platform source scores. It never calculates per-player fantasy points; the frontend engine does |
| [ADR-0008](../design/decisions/ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md) | A new `platform` module in the backend. The daily history job has its own entry point, called by the existing scheduler |
| [ADR-0010](../design/decisions/ADR-0010-map-database-rows-to-code-by-hand-without-an-orm.md), [ADR-0011](../design/decisions/ADR-0011-apply-schema-changes-by-hand-with-no-migration-tool.md) | Hand-written SQL in `sql/0018_platform_connections.sql`, applied by hand |
| [ADR-0016](../design/decisions/ADR-0016-define-the-api-contract-in-the-graphql-schema.md), [ADR-0017](../design/decisions/ADR-0017-use-graphql-for-the-backend-api.md) | Additive GraphQL fields. Authorization in services. DataLoaders for nested lookups. Trusted documents only |
| [ADR-0022](../design/decisions/ADR-0022-enforce-a-foreign-key-on-every-player-and-game-reference.md), [ADR-0029](../design/decisions/ADR-0029-give-every-table-created-at-and-updated-at-columns-set-by-the-database.md) | Every canonical player and team reference has a foreign key. Every table has `created_at` and `updated_at` |
| [ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) | Each table states its resource class (§2) |
| [ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md) | Freshness limits, blocking refresh, prioritized import, daily history job, roster invalidation (§5) |
| [ADR-0033](../design/decisions/ADR-0033-protect-platform-calls-with-short-timeouts-one-retry-a-per-platform-rate-limit-and-coalesced-requests.md) | The Sleeper client's timeouts, retry, rate limit, coalescing and cooldown (§4) |
| [ADR-0034](../design/decisions/ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md) | Disconnect, retention and reconnect; the generation guard (§5.6) |
| [ADR-0035](../design/decisions/ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md) | Player resolution through `player_source`; defenses through a team mapping (§3.4) |
| [ADR-0036](../design/decisions/ADR-0036-calculate-player-ownership-and-unrostered-players-in-the-frontend.md) | No availability table or query. Rosters expose completeness and unresolved references |
| D-018 (PRD PI-R16; owner, 2026-12-01) | Built on the public API. Live calls are off by default (`SLEEPER_LIVE_ENABLED=false`). All verification uses fixtures until the owner records permission |

### 0.2 Out of scope

Yahoo and ESPN adapters; writes of any kind; private pending claims; commissioner actions; past-season import; weekly snapshots; live game-day polling; projections; new frontend screens; the inactivity timeout (ADR-0037); disconnect-and-delete (public-deployment gate). The interfaces are platform-neutral (a `source_code` column; a per-platform adapter), but no Yahoo or ESPN code is written.

## 1. Endpoint inventory and field mapping

All calls are `GET https://api.sleeper.app/v1/...`: no credentials, redirects refused, response body capped at 8 MB (players map excluded, §1.2).

| Endpoint | Used for | Resource class | Freshness limit |
|---|---|---|---|
| `/user/{username}` | Connect: username → stable `user_id` | PERSIST (connection) | On connect and reconnect only |
| `/user/{user_id}/leagues/nfl/{season}` | League discovery for the connection | PERSIST (league identity, membership link) | 30 min |
| `/league/{league_id}` | Name, status, settings, scoring, roster positions | PERSIST (current values) | 30 min |
| `/league/{league_id}/users` | Managers: display name, team name, commissioner flag | PERSIST | 30 min |
| `/league/{league_id}/rosters` | Teams, owners, co-owners, players, starters, reserve, taxi, record | CACHE (roster slots), PERSIST (teams), standings fields | 5 min (rosters); 15 min (standings) |
| `/league/{league_id}/matchups/{week}` | Pairing, source points, starters, players, per-player points | CACHE (current week); PERSIST (completed weeks) | 5 min (current); 24 h (completed) |
| `/league/{league_id}/transactions/{round}` | Observed transactions for a week | PERSIST, de-duplicated | 15 min (current and previous week); daily (earlier weeks) |
| `/state/nfl` | Current season, week (`leg`), season type | CACHE, shared | 24 h |
| `/players/nfl` | Display name and position for unresolved Sleeper IDs only | FETCH, held in memory, never stored | At most daily, only when unresolved IDs exist (§11, item 5) |

### 1.1 Field mapping

| Sleeper field | Stored as | Notes |
|---|---|---|
| user `user_id` / `username` / `display_name` | `platform_connection.external_user_id` / `external_username` / `display_name` | IDs are strings, never numbers (snowflake IDs overflow JS numbers) |
| league `league_id`, `season`, `name`, `status`, `season_type`, `total_rosters`, `previous_league_id` | `fantasy_league` columns | `status` kept as sent (`pre_draft`, `drafting`, `in_season`, `complete`) |
| league `settings.*` | Modeled keys → `fantasy_league` columns (`playoff_week_start`, `waiver_type`, `waiver_budget`, `trade_deadline`, `reserve_slots`, `taxi_slots`, `start_week`, `last_scored_leg`); every other key → `extra_settings` JSON | Unknown keys kept, never defaulted (PI-R04) |
| league `scoring_settings` | `fantasy_league_scoring_rule` rows (`stat_key`, `points`) | Every key kept; the frontend maps known keys to its engine and reports unknown ones |
| league `roster_positions` | `fantasy_league_roster_slot` rows (`slot_index`, `slot_code`) | Order kept |
| users `user_id`, `display_name`, `metadata.team_name`, `is_owner` | `fantasy_league_member` | `is_owner` → `is_commissioner` (it means commissioner, not roster owner) |
| roster `roster_id`, `owner_id`, `co_owners` | `fantasy_team.external_roster_id`, `fantasy_team_manager` rows | Your teams = rosters whose owner or co-owner is your connected `user_id` |
| roster `starters`, `players`, `reserve`, `taxi` | `fantasy_roster_slot` rows | Starters in order, slot code from `roster_positions`; `"0"` → empty slot; bench = `players` minus starters, reserve and taxi |
| roster `settings.wins/losses/ties/fpts(+_decimal)/fpts_against(+_decimal)/waiver_position/waiver_budget_used/total_moves` | `fantasy_team` standings columns | Points combine integer and decimal parts; missing → null |
| matchup `matchup_id`, `points`, `custom_points` | `fantasy_matchup_team` | `matchup_id` null → no opponent that week (bye/unpaired) |
| matchup `starters`, `players`, `starters_points`, `players_points` | `fantasy_matchup_slot` rows | Per-player points are undocumented fields: stored when present, else null, with capability Unknown until observed |
| transaction `transaction_id`, `type`, `status`, `leg`, `created`, `status_updated`, `creator`, `settings.waiver_bid` | `fantasy_transaction` | Times are epoch ms → `DATETIME(3)` UTC |
| transaction `roster_ids`, `consenter_ids` | `fantasy_transaction_roster` (role `party` / `consenter`) | |
| transaction `adds`, `drops` | `fantasy_transaction_player` (action `add` / `drop`, roster) | |
| transaction `draft_picks`, `waiver_budget` | `fantasy_transaction_pick`, `fantasy_transaction_budget` | Trade assets |
| transaction `metadata` and other fields | `fantasy_transaction.extra` JSON | Kept as sent, not modeled |
| state `season`, `season_type`, `week`, `leg`, `display_week` | `platform_nfl_state` | |

### 1.2 Validation

Every response is checked by hand-written type guards in `src/modules/platform/sleeper/validate.ts` before anything is stored. There is no new dependency (§11, item 4). The guards check required fields and their types, IDs as non-empty strings of at most 32 ascii characters, arrays as arrays, numbers as finite, and collection sizes (≤ 64 rosters, ≤ 128 players per roster, ≤ 500 transactions per week). A response that fails is a `MALFORMED_RESPONSE` failure: nothing from it is written, and the last good copy stays. The players map (~5 MB) has its own 16 MB cap and is parsed only for `player_id`, `full_name`/`first_name`/`last_name`, `position` and `team`.

## 2. Physical schema (`sql/0018_platform_connections.sql`)

One migration, applied by hand. InnoDB, `utf8mb4`, keys `ascii_bin` like `player_source`. Every table has `created_at` and `updated_at` set by the database (ADR-0029). Foreign keys use `ON DELETE RESTRICT` unless stated.

**Sharing model.** League data is stored once per platform league (`fantasy_league` and its children), whichever account imported it (guardrail row 6). An account reaches a league only through its own connection: `platform_connection` (user) → `platform_user_league` (that platform user's discovered leagues) → `fantasy_league`. No league table carries a `user_id`. Every league query joins through that path (§6.3).

| Table | Class | Key and main columns | Constraints and indexes |
|---|---|---|---|
| `team_source` | Reference | `team_abbr` VARCHAR(4) ascii → `team`; `source_code` → `source`; `source_team_id` VARCHAR(8) ascii_bin | PK (`team_abbr`, `source_code`); UNIQUE (`source_code`, `source_team_id`). Seeded in the migration for Sleeper's 32 current defense codes. A code in neither `team_source` nor the seed is unresolved |
| `platform_connection` | PERSIST | `id` BIGINT UNSIGNED AI; `user_id` INT UNSIGNED → `users`; `source_code` → `source`; `external_user_id` VARCHAR(32); `external_username` VARCHAR(64); `display_name` VARCHAR(64) NULL; `link_method` ENUM('username'); `status` ENUM('active','inactive'); `generation` INT UNSIGNED DEFAULT 1; `connected_at`, `disconnected_at` NULL; `last_attempt_at`, `last_success_at`, `last_error_at` DATETIME(3) NULL; `last_error_code` VARCHAR(32) NULL | UNIQUE (`user_id`, `source_code`, `external_user_id`); INDEX (`source_code`, `external_user_id`, `status`) |
| `platform_nfl_state` | CACHE (shared) | `source_code` PK; `season` SMALLINT; `season_type` VARCHAR(8); `week` TINYINT; `leg` TINYINT; `display_week` TINYINT; `retrieved_at` DATETIME(3) | |
| `fantasy_league` | PERSIST | `id` BIGINT UNSIGNED AI; `source_code`; `external_league_id` VARCHAR(32); `season` SMALLINT; `name` VARCHAR(128); `status` VARCHAR(16); `season_type` VARCHAR(8); `total_rosters` TINYINT UNSIGNED; `previous_external_league_id` VARCHAR(32) NULL; modeled settings (nullable INT/VARCHAR as listed in §1.1); `extra_settings` JSON | UNIQUE (`source_code`, `external_league_id`); INDEX (`season`) |
| `platform_user_league` | PERSIST | `source_code`, `external_user_id`, `league_id` → `fantasy_league`; `discovered_at`, `last_seen_at` | PK (`source_code`, `external_user_id`, `league_id`); INDEX (`league_id`) |
| `fantasy_league_scoring_rule` | PERSIST (current) | `league_id`, `stat_key` VARCHAR(48) ascii_bin, `points` DECIMAL(12,4) | PK (`league_id`, `stat_key`); replaced as a set in the league's settings transaction |
| `fantasy_league_roster_slot` | PERSIST (current) | `league_id`, `slot_index` TINYINT UNSIGNED, `slot_code` VARCHAR(16) | PK (`league_id`, `slot_index`); replaced as a set |
| `fantasy_league_member` | PERSIST | `league_id`, `external_user_id`, `display_name` VARCHAR(64) NULL, `team_name` VARCHAR(64) NULL, `is_commissioner` BOOLEAN | PK (`league_id`, `external_user_id`) |
| `fantasy_team` | PERSIST (+ standings fields) | `id` BIGINT AI; `league_id`; `external_roster_id` INT UNSIGNED; standings: `wins`, `losses`, `ties` SMALLINT NULL; `points_for`, `points_against` DECIMAL(9,2) NULL; `waiver_position` SMALLINT NULL; `waiver_budget_used` INT NULL; `total_moves` INT NULL | UNIQUE (`league_id`, `external_roster_id`) |
| `fantasy_team_manager` | PERSIST | `team_id`, `external_user_id`, `role` ENUM('owner','co_owner') | PK (`team_id`, `external_user_id`); INDEX (`external_user_id`) |
| `fantasy_roster_slot` | CACHE (replaced per league) | `team_id`, `slot_group` ENUM('starter','bench','reserve','taxi'), `slot_index` SMALLINT UNSIGNED, `slot_code` VARCHAR(16) NULL, `external_player_id` VARCHAR(16) NULL (null = empty), `gsis_id` → `player` NULL, `team_abbr` → `team` NULL, `resolution` ENUM('player','team_defense','unresolved','empty') | PK (`team_id`, `slot_group`, `slot_index`); INDEX (`gsis_id`); CHECK that `resolution` matches which reference is set |
| `fantasy_matchup_team` | CACHE (current week) → PERSIST (final) | `league_id`, `week` TINYINT, `team_id`, `matchup_id` INT NULL, `source_points` DECIMAL(9,2) NULL, `source_custom_points` DECIMAL(9,2) NULL, `is_final` BOOLEAN | PK (`league_id`, `week`, `team_id`); INDEX (`league_id`, `week`, `matchup_id`) |
| `fantasy_matchup_slot` | as above | `league_id`, `week`, `team_id`, `slot_group` ENUM('starter','bench'), `slot_index`, `external_player_id` NULL, `gsis_id` NULL, `team_abbr` NULL, `resolution`, `source_points` DECIMAL(8,2) NULL | PK (`league_id`, `week`, `team_id`, `slot_group`, `slot_index`) |
| `fantasy_transaction` | PERSIST (incremental) | `id` BIGINT AI; `league_id`; `external_transaction_id` VARCHAR(32); `type` VARCHAR(16); `status` VARCHAR(16); `week` TINYINT; `source_created_at`, `source_status_updated_at` DATETIME(3) NULL; `creator_external_user_id` VARCHAR(32) NULL; `waiver_bid` INT NULL; `extra` JSON; `first_seen_at`, `last_seen_at` | UNIQUE (`league_id`, `external_transaction_id`); INDEX (`league_id`, `week`) |
| `fantasy_transaction_roster` | PERSIST | `transaction_id`, `external_roster_id`, `role` ENUM('party','consenter') | PK (all three) |
| `fantasy_transaction_player` | PERSIST | `transaction_id`, `action` ENUM('add','drop'), `external_player_id`, `external_roster_id`, `gsis_id` NULL, `team_abbr` NULL, `resolution` | PK (`transaction_id`, `action`, `external_player_id`) |
| `fantasy_transaction_pick` | PERSIST | `transaction_id`, `pick_season` SMALLINT, `pick_round` TINYINT, `original_roster_id`, `previous_owner_roster_id`, `owner_roster_id` | PK (`transaction_id`, `pick_season`, `pick_round`, `original_roster_id`) |
| `fantasy_transaction_budget` | PERSIST | `transaction_id`, `sender_roster_id`, `receiver_roster_id`, `amount` INT | PK (`transaction_id`, `sender_roster_id`, `receiver_roster_id`) |
| `platform_sync_state` | Sync metadata | `scope` ENUM('connection','league'), `scope_id` BIGINT UNSIGNED, `resource` VARCHAR(24), `week` TINYINT UNSIGNED DEFAULT 0; `last_attempt_at`, `last_success_at`, `last_error_at`, `last_forced_at` DATETIME(3) NULL; `last_error_code` VARCHAR(32) NULL; `invalidation_version` INT UNSIGNED DEFAULT 0; `fresh_version` INT UNSIGNED NULL | PK (`scope`, `scope_id`, `resource`, `week`) |

Plus `ALTER TABLE job_run MODIFY kind ENUM('ingest','backfill','reconcile','platform_sync')`.

All child rows of `fantasy_league` cascade on delete (`ON DELETE CASCADE`). This exists for the later disconnect-and-delete gate; nothing in this slice deletes a league. `platform_connection.user_id` → `users.id` uses `ON DELETE CASCADE`. Season separation: every league row carries its `season`; default queries filter on the current season from `platform_nfl_state`.

## 3. Backend module layout

`src/modules/platform/` follows the existing `model → service → graphql` layering and adds an adapter folder:

| Path | Holds |
|---|---|
| `sleeper/client.ts` | The only code that calls Sleeper. Shared fetch wrapper (§4); live switch; fixture transport injection for tests |
| `sleeper/validate.ts`, `sleeper/normalize.ts` | Type guards; Sleeper JSON → platform-neutral records (§1.1) |
| `model/*.model.ts` | Hand-written SQL per table group; `IN (?)` loaders for DataLoaders |
| `service/connection.service.ts` | Connect, disconnect, reconnect, health |
| `service/refresh.service.ts` | Freshness check, blocking refresh, coalescing, cooldown, invalidation guard (§5) |
| `service/import.service.ts` | Prioritized first import and background history import |
| `service/identity.service.ts` | Player and defense resolution (§3.4) |
| `service/access.service.ts` | Account → league authorization (§6.3) |
| `jobs/platform-history.job.ts` | Daily history entry point (scheduler calls it) |
| `graphql/platform.graphql.ts` | Types, queries, mutations (§6) |
| `src/lib/log.ts` | Structured log helper: one JSON line per event through the existing `console` (§7) |

### 3.4 Identity resolution

- A numeric Sleeper ID maps through `player_source` (`source_code='sleeper'`, `source_player_id`) to `gsis_id`. Resolution `player`.
- A team code maps through `team_source` to `team_abbr`. Resolution `team_defense`.
- Anything else: `unresolved`, original ID kept. No name matching. An ID matching more than one row can't happen under the unique keys; a defense code that collides with a player ID is impossible because the formats differ (digits vs letters). Both are still asserted in tests (PI-T06).
- Rows written earlier as unresolved are re-resolved on each refresh of that resource (when nflverse later supplies the ID).

## 4. The Sleeper client (ADR-0033)

- `fetch` with `AbortController`: 5 s per attempt; one retry after 500–1,000 ms with random jitter for network errors and HTTP 500/502/503/504; never for 400/401/403/404; total budget 12 s.
- HTTP 429: wait `Retry-After` if that fits the remaining budget, else fail `RATE_LIMITED` (the caller serves the stored copy).
- Rate limiter: an in-process token bucket per platform, 600 requests a minute for Sleeper (60% of the published 1,000). Requests over budget wait if they fit the budget, else fail `RATE_LIMITED`.
- Coalescing: an in-process `Map<resourceKey, Promise>`. Concurrent refreshes of the same resource await one promise.
- Live switch: `SLEEPER_LIVE_ENABLED` (default `false`). When false, every network call fails with `LIVE_DISABLED` before any socket is opened. Tests inject a fixture transport.
- Host fixed to `api.sleeper.app`; `redirect: 'manual'` and any redirect fails; user agent `runpure-ff`; no cookies or credentials.
- Error codes (exposed in GraphQL): `TIMEOUT`, `NETWORK`, `UPSTREAM_ERROR` (5xx), `RATE_LIMITED`, `NOT_FOUND` (404), `REJECTED` (other 4xx), `MALFORMED_RESPONSE`, `LIVE_DISABLED`.

## 5. Refresh, import and synchronization (ADR-0032)

### 5.1 Blocking refresh
`ensureFresh(scope, resource, week, {force})`:
1. Read `platform_sync_state`. Fresh = `last_success_at` within the limit, **and** `fresh_version = invalidation_version`.
2. Fresh and not forced: return stored data with `freshness.state = FRESH`.
3. Forced within 60 s of `last_forced_at`: no call; return stored data with `cooldownUntil`.
4. Otherwise, record `startedVersion = invalidation_version` and `last_attempt_at`, then call through the client (coalesced).
5. On success: validate, normalize, and in **one transaction** lock the state row (`SELECT … FOR UPDATE`), write the data, set `last_success_at`, and set `fresh_version = startedVersion`. A row invalidated while the call was in flight therefore stays stale (the overlapping-refresh guard).
6. On failure: record `last_error_*`; return the last good data with `STALE` and the error, or `UNAVAILABLE` with the error when nothing usable is stored.

### 5.2 Atomic roster replacement
One transaction per league: lock the league's roster state row, delete that league's `fantasy_roster_slot` rows, insert the new set, and upsert `fantasy_team` and `fantasy_team_manager`. A failed validation writes nothing.

### 5.3 Transaction-driven invalidation
When a transaction refresh inserts a new row, or changes `status`/`source_status_updated_at`, with `status = 'complete'` and any `adds`/`drops` or trade assets, the same transaction increments `invalidation_version` on that league's `rosters` state row. No roster fetch is triggered.

### 5.4 First import (on connect and reconnect)
Blocking, in order: NFL state → leagues for the season → for each league: settings, members, rosters (teams and slots), the current week's matchups, current and previous weeks' transactions. Then, not awaited (a background promise that is logged and never rejects to the caller): weeks 1…current−1 of matchups (with past lineups and player scores) and transactions, oldest first. Completed weeks (week < current `leg` during the regular season, or league `status = complete`) are marked `is_final`.

### 5.5 Daily history job
`PLATFORM_HISTORY_CRON` (default `30 6 * * *`, after the ingest), registered in `scheduledJobs()`, recorded in `job_run` with kind `platform_sync`. For each current-season league reachable from at least one **active** connection: re-read completed weeks not yet final, every week's transactions (for corrections), and the current week's matchups. Skipped entirely while `SLEEPER_LIVE_ENABLED=false` (logged).

### 5.6 Connect, disconnect, reconnect (ADR-0034)
- `connectSleeper(username)`: reject non-matching input (`^[A-Za-z0-9_]{1,32}$` after trimming); read `/user/{username}`; upsert the connection (`active`, `generation+1`); run §5.4.
- `disconnectPlatform(id)`: in one transaction, set `inactive`, `disconnected_at`, `generation+1`. Nothing is deleted.
- Every connection-status write is `… WHERE id = ? AND generation = ?`, so an in-flight import that started under an earlier generation can't reactivate the connection or record success on it.
- A league is refreshed only when the viewer reaches it through an **active** connection. Through an inactive one, stored data is returned with `freshness.state = NOT_CURRENT` and no platform call.
- `reconnectPlatform(id)`: re-reads `/user/{external_user_id}` (stable ID), sets `active`, `generation+1`, and runs §5.4.
- The dev bypass user (`AUTH_MODE=disabled`, id 0, no `users` row) can't connect: the service returns `ACCOUNT_REQUIRED`. Foreign keys are not relaxed.

### 5.7 Health (per connection)
| State | When |
|---|---|
| `RECONNECT_NEEDED` | `/user/{id}` returned 404 on the last attempt (the account is gone or renamed beyond its ID) |
| `BROKEN` | The last attempt failed and no success in 24 h, or the last failure is `MALFORMED_RESPONSE` or `LIVE_DISABLED` |
| `OUT_OF_DATE` | Any league resource the account reached is past its limit, or the last attempt failed with a success in the last 24 h |
| `OK` | Otherwise |

An inactive connection reports `status: INACTIVE` with its last health. Health is derived when read; it is not stored.

## 6. GraphQL contract (additive)

```graphql
enum PlatformCode { SLEEPER }
enum ConnectionStatus { ACTIVE INACTIVE }
enum ConnectionHealth { OK OUT_OF_DATE BROKEN RECONNECT_NEEDED }
enum CapabilityState { SUPPORTED UNSUPPORTED UNKNOWN TEMPORARILY_UNAVAILABLE }
enum FreshnessState { FRESH STALE NOT_CURRENT UNAVAILABLE }
enum PlatformErrorCode { TIMEOUT NETWORK UPSTREAM_ERROR RATE_LIMITED NOT_FOUND REJECTED MALFORMED_RESPONSE LIVE_DISABLED }
enum PlayerResolution { PLAYER TEAM_DEFENSE UNRESOLVED EMPTY }
enum LeagueResource { SETTINGS MEMBERS ROSTERS STANDINGS MATCHUPS TRANSACTIONS }

type PlatformError { code: PlatformErrorCode!  at: String! }                     # ISO-8601 UTC
type Freshness {
  state: FreshnessState!
  lastSuccessAt: String        # null = never retrieved
  lastAttemptAt: String
  error: PlatformError         # last failure, when the latest attempt failed
  cooldownUntil: String        # set when a forced refresh was refused by the 60 s cooldown
}
type Capability { name: String!  state: CapabilityState!  verifiedAt: String }

type PlatformConnection {
  id: ID!  platform: PlatformCode!  externalUserId: String!  username: String!  displayName: String
  status: ConnectionStatus!  health: ConnectionHealth!
  connectedAt: String!  disconnectedAt: String
  lastAttemptAt: String  lastSuccessAt: String  lastError: PlatformError
}

type FantasyLeague {
  id: ID!  platform: PlatformCode!  externalId: String!  season: Int!  name: String!  status: String!
  connectionStatus: ConnectionStatus!          # the viewer's connection that reaches this league
  settings: LeagueSettingsResult!
  members: LeagueMembersResult!
  rosters: LeagueRostersResult!                # every team; standings fields included
  matchups(week: Int): LeagueMatchupsResult!   # default: current week
  transactions(week: Int): LeagueTransactionsResult!
  capabilities: [Capability!]!
  unresolvedPlayers: [UnresolvedPlayerRef!]!
}
type LeagueSettingsResult { freshness: Freshness!  data: LeagueSettings }    # data null = unavailable
type LeagueSettings {
  totalRosters: Int!  seasonType: String!  playoffWeekStart: Int  waiverType: Int  waiverBudget: Int
  tradeDeadline: Int  reserveSlots: Int  taxiSlots: Int  startWeek: Int
  rosterSlots: [String!]!                       # ordered roster_positions
  scoring: [ScoringRule!]!                      # every key as sent
  extraSettingsJson: String!                    # unmodeled settings, JSON text
}
type ScoringRule { statKey: String!  points: Float! }
type LeagueMembersResult { freshness: Freshness!  data: [LeagueMember!] }
type LeagueMember { externalUserId: String!  displayName: String  teamName: String  isCommissioner: Boolean! }
type LeagueRostersResult { freshness: Freshness!  complete: Boolean!  data: [FantasyTeam!] }
type FantasyTeam {
  id: ID!  externalRosterId: Int!  isViewerTeam: Boolean!
  managers: [TeamManager!]!
  wins: Int  losses: Int  ties: Int  pointsFor: Float  pointsAgainst: Float
  waiverPosition: Int  waiverBudgetUsed: Int  totalMoves: Int
  slots: [RosterSlot!]!
}
type TeamManager { externalUserId: String!  role: String!  displayName: String }
type RosterSlot { group: String!  index: Int!  slotCode: String  player: LeaguePlayerRef }   # player null = empty slot
type LeaguePlayerRef { externalId: String!  resolution: PlayerResolution!  playerId: ID  teamAbbr: String }
type UnresolvedPlayerRef { externalId: String!  name: String  position: String  seenIn: [String!]! }
type LeagueMatchupsResult { freshness: Freshness!  week: Int!  data: [MatchupTeam!] }
type MatchupTeam {
  teamId: ID!  matchupId: Int  opponentTeamId: ID
  sourcePoints: Float  sourceCustomPoints: Float  isFinal: Boolean!
  starters: [MatchupSlot!]!  bench: [MatchupSlot!]!
}
type MatchupSlot { index: Int!  player: LeaguePlayerRef  sourcePoints: Float }
type LeagueTransactionsResult { freshness: Freshness!  week: Int  data: [LeagueTransaction!] }
type LeagueTransaction {
  id: ID!  externalId: String!  type: String!  status: String!  week: Int!
  createdAt: String  statusUpdatedAt: String  waiverBid: Int
  rosterIds: [Int!]!  consenterRosterIds: [Int!]!
  adds: [TransactionPlayer!]!  drops: [TransactionPlayer!]!
  picks: [TransactionPick!]!  budget: [TransactionBudget!]!
}
type TransactionPlayer { rosterId: Int!  player: LeaguePlayerRef! }
type TransactionPick { season: Int!  round: Int!  originalRosterId: Int!  previousOwnerRosterId: Int  ownerRosterId: Int! }
type TransactionBudget { senderRosterId: Int!  receiverRosterId: Int!  amount: Int! }

type FantasyLeaguesResult { freshness: Freshness!  season: Int!  data: [FantasyLeague!] }

extend type Query {
  platformConnections: [PlatformConnection!]!
  fantasyLeagues(season: Int): FantasyLeaguesResult!     # default: current season
  fantasyLeague(id: ID!): FantasyLeague                  # null when absent or not the viewer's
}
extend type Mutation {
  connectSleeper(username: String!): PlatformConnection!
  disconnectPlatform(connectionId: ID!): PlatformConnection!
  reconnectPlatform(connectionId: ID!): PlatformConnection!
  refreshFantasyLeague(leagueId: ID!, resources: [LeagueResource!]): FantasyLeague!   # forced; 60 s cooldown per resource
}
```

### 6.1 States (PI-R15)

| Situation | Shape |
|---|---|
| Legitimately empty (no transactions this week) | `data: []`, `freshness.state: FRESH` |
| Never retrieved and the platform failed | `data: null`, `state: UNAVAILABLE`, `error` set |
| Retrieved before, latest attempt failed | `data` = last good copy, `state: STALE`, `error` set |
| Connection disconnected | `data` = kept copy, `state: NOT_CURRENT` |
| Value the platform didn't send (a score not yet posted) | That field `null`; never `0`; `isFinal: false` |
| Feature the platform doesn't offer (writes, pending claims) | `Capability.state: UNSUPPORTED` |
| Not yet observed (per-player matchup points) | `Capability.state: UNKNOWN` until a response contains it |
| League of another account | `fantasyLeague: null`; mutations fail `NOT_FOUND` (§11, item 3) |

**Capabilities** (Sleeper): `read_rosters`, `read_settings`, `read_matchups`, `read_transactions` = SUPPORTED (verified at that resource's last success; TEMPORARILY_UNAVAILABLE while its latest attempt failed); `read_player_scores` = UNKNOWN until observed; `read_claims`, `read_pending_trades`, `set_lineup`, `add_drop`, `submit_claim`, `trade_actions` = UNSUPPORTED.

### 6.2 Errors

Mutation failures are `GraphQLError`s with `extensions.code`: `BAD_INPUT`, `NOT_FOUND`, `ACCOUNT_REQUIRED`, `PLATFORM_ERROR` (with `extensions.platformCode`), `COOLDOWN`. This is the first use of extension codes in the backend; read-side failures are values (`Freshness`), never errors. Secrets are never exposed; there are none on this path.

### 6.3 Authorization
- The account comes only from `ctx.user` (Firebase-verified). No argument carries a user ID.
- `access.service.canReadLeague(userId, leagueId)`: `EXISTS` over `platform_connection` (user) ⋈ `platform_user_league` (same platform and external user) for that league. Every league resolver, nested field loader and mutation calls it, or receives league IDs only from a query that already applied it.
- Nested DataLoaders key by `(viewerUserId, leagueId)` so a cached load can't cross accounts.
- `isViewerTeam` compares team managers with the viewer's connected external user IDs.
- Operations come only from trusted documents. No league screens exist yet, so the slice's operations ship as operator-style documents in `persisted/operator/` for local verification, and the frontend registers its own when screens are built.

## 7. Structured logging

`src/lib/log.ts`: `logEvent(event, fields)` writes one JSON line through `console.log`/`console.error`: `{ts, level, event, ...fields}`. It never includes tokens, headers or full payloads. Events: `graphql.operation` (name, ms, error count; extends the existing plugin), `sleeper.call` (resource, status, ms, attempt, retried, timedOut, rateLimited), `platform.cache` (resource, hit/miss/stale/cooldown), `platform.sync` (job, leagues, ms, outcome, counts of rows, unresolved IDs, invalidations), `platform.error`. No metrics tables.

## 8. Frontend contract (documented; no screens in this slice)

- Refetch triggers (foundation spec §6.3): sign-in or re-authentication, browser refresh, navigation, league selection, window focus (league queries only), explicit refresh (the `refreshFantasyLeague` mutation). No `refetchInterval`.
- Ownership and unrostered players (ADR-0036): `rostered = Set(slots[].player.playerId where resolution = PLAYER)` plus defenses by `teamAbbr`; unrostered = eligible players − rostered. Claim "complete" only when `rosters.complete` is true, `freshness.state` is `FRESH` or `STALE`, and `unresolvedPlayers` is empty or the UI names them.
- Every league surface shows `freshness.lastSuccessAt` and marks `STALE`, `NOT_CURRENT` and `UNAVAILABLE` visibly.

## 9. F04 — Player headshots (separate work item)

Backend (`runpure-ff-backend`): select `player.headshot` in `findSeasonPlayers`; add `headshotUrl: String` to `ContractPlayer` and the `Player` type (null unless it starts with `https://`; null for DEF rows); regenerate `schema.graphql`; add model and GraphQL tests. Frontend (`runpure-ff-frontend`): `schema:pull`; add `headshotUrl` to the `Players` query, `contract.ts`, `apiSource.ts` and the sample world (`null`); `codegen`; `persisted:copy` into the backend in the same change set; extend `Avatar` (player card hero, Compare chips) per [player explorer spec](ff-player-explorer-spec.md) §6.1: `next/image`, `remotePatterns` limited to the HTTPS headshot hosts found in the data, `minimumCacheTTL` 86,400 s, `loading="lazy"`, initials until loaded and on error. Verification: unit tests for the field mapping and the avatar fallback; a read-only coverage query on local MySQL (players with a headshot; hosts); a manual check in the running app (photo, missing photo, broken URL).

## 10. Verification and build order

**Baseline first:** `npm run lint`, `npm run typecheck` and `npm test` in the backend (with `TEST_DATABASE_URL`) and `npm run lint`, `typecheck`, `test` and `build` in the frontend, before any change.

| # | Task (tracker) | Repo | Depends on | Done when (acceptance) | Verified by |
|---|---|---|---|---|---|
| 1 | F04 headshots, backend field | backend | — | `Player.headshotUrl` served; DEF null; non-https null | model + GraphQL tests; coverage query |
| 2 | F04 headshots, frontend | frontend | 1 | Card and Compare show photos; initials fallback | Vitest avatar tests; `build`; manual check |
| 3 | Migration 0018 + models (2.1.04) | backend | — | Tables, keys, seeds as §2; applies on a fresh DB and on the current DB | CI migration step; model integration tests |
| 4 | Identity resolution (2.1.08) | backend | 3 | PI-T06 | unit + integration tests (mapped, unresolved, conflict, DEF alias, legacy codes) |
| 5 | Sleeper client + validation (2.1.05) | backend | — | §4 behaviour | fixture tests: normal, malformed, empty, partial, 404, 429 with Retry-After, 5xx then success, timeout, live switch off |
| 6 | Normalize + import + connect (2.1.05) | backend | 3–5 | PI-T01–T05, prioritized import, atomic roster swap | fixture integration tests |
| 7 | Refresh, invalidation, health, daily job (2.1.09) | backend | 6 | PI-T09, PI-T10, invalidation guard, cooldown, coalescing | integration tests incl. concurrent refresh vs invalidation |
| 8 | GraphQL + authorization (2.1.04, 2.1.10) | backend | 6–7 | PI-T07, PI-T08; cross-account tests (direct, nested, mutation) | GraphQL tests with two users |
| 9 | Logging | backend | 5–7 | §7 events emitted, no secrets | unit tests on the log helper; inspected output |
| 10 | Verification and reconciliation (2.1.14) | all | 1–9 | PI-T01–T10 fixture-verified; PI-T11 blocked until permission; docs reconciled | independent review; `npm audit`; doc check |

**Progress, 2026-12-01** (kept here only until GitHub Issues can be created; `gh` was not signed in):
- Tasks 1–2 (F04) implemented on branch `f04-player-headshots` (backend `dba9945` and `1e84ebc`, frontend `497ecf8`). Automated checks pass. Not yet verified: the database coverage query and the manual check in the app (local MySQL was down).
- Task 5 implemented and fixture-verified on backend branch `platform-sleeper-client` (`e517ff1`): 25 fixture tests. The structured log helper from task 9 is included.
- Tasks 3, 4 and 6–8 are blocked until the owner approves the schema (§2) and the GraphQL contract (§6).
- Not merged or pushed.

Every task reports implemented, fixture-verified, live-verified, accepted and deployed separately. Live verification (comparing against Sleeper's app) is blocked by D-018 until the owner records permission.

## 11. Points for the owner's technical approval

**Owner's answers, 2026-12-01:** items 1, 4, 5, 6, 8 and 9 approved (item 4: hand-written validation). Items 2 (schema) and 3 and 7 (GraphQL contract and error shape) pending the owner's review.

1. **Shared league storage** (§2): league data stored once per platform league; access only through the viewer's connection. *Recommended.* Alternative: copy per account (simpler deletes, duplicate refreshes, conflicts with guardrail row 6).
2. **Schema** (§2) as listed, including the new `team_source` mapping table seeded for Sleeper's 32 defense codes, and the `job_run` kind `platform_sync`.
3. **Another account's league reads as not found**, not forbidden (prevents ID probing). `FORBIDDEN` is reserved for platform 403s, reported as `REJECTED`.
4. **No validation library**: hand-written type guards. *Recommended* (no new dependency). Alternative: add `zod` (a new dependency that needs your approval).
5. **Sleeper players map**: fetched at most daily and only while unresolved IDs exist, held in memory to label unresolved players, never stored or used to map. *Recommended.* Alternative: never fetch it in this slice (unresolved players show only their Sleeper ID).
6. **Undocumented but returned fields** (`co_owners`, `taxi`, `starters_points`, `players_points`): used when present, capability `UNKNOWN` until seen. *Recommended.* Alternative: ignore them (no past per-player scores).
7. **GraphQL contract** (§6), including `GraphQLError` extension codes (a first for the backend) and operator-style persisted documents for local verification until screens exist.
8. **F04 headshots** (§9) through `next/image` as your brief directs. The repo's earlier team-logo change used a plain `<img>` to avoid proxying third-party images; this spec follows your brief for headshots and leaves the logos unchanged.
9. **Execution plan** (§10) and the `SLEEPER_LIVE_ENABLED=false` default.
