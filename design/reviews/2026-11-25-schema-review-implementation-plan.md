# Implementation plan — schema principles review decisions (2026-11-25, rewritten 2026-11-27)

**Status:** Draft, written by Claude. The decisions it carries out are the owner's; the plan's steps, its route recommendation (§1) and every item marked *(build detail)* are Proposed until the owner approves them.
**Implements:** [ADR-0006](../decisions/ADR-0006-backfill-2022-2026-once-then-load-only-data-that-can-still-change.md), [ADR-0008](../decisions/ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md), [ADR-0013](../decisions/ADR-0013-keep-play-by-play-and-depth-charts-for-the-current-season-only.md), ADR-0022 to ADR-0029 (the [schema principles review](2026-11-24-schema-principles-review.md) §5.1, D1–D10).
**Database change:** one file, [`2026-11-24-schema-principles-review-migration.sql`](2026-11-24-schema-principles-review-migration.sql) (includes `sql/0014` as its step 0), added to the backend as `sql/0015_schema_review.sql`.
**Not in scope:** open question O8 (per-column `NOT NULL`); O10 (a) renames, (b) database charset script, (d) explicit `ON DELETE RESTRICT`; Sleeper (set aside; ADR-0004 applies once it is turned on).
**Code references:** `runpure-ff-backend` as read on 2026-11-25 (§10). The run-lock removal has since merged (PR #5), so line numbers may have moved by a few lines.

---

## 1. Database route: migrate the existing database *(chosen by the owner, 2026-11-27)*

Nothing is in production yet. Every NFL table can be rebuilt by downloading again from nflverse (ADR-0006); only `users` and the pipeline's run history (`ingest_ledger`, `job_run`) cannot.

| | Route M — migrate the existing database | Route R — rebuild a fresh database (recommended) |
|---|---|---|
| What runs | The migration on the current database | `sql/0001`–`0015` on an empty database, then the backfill |
| Data | Kept: values are moved to their new tables before old columns are dropped; 858 roster rows for unknown players are deleted (ADR-0024) | NFL data re-downloaded from nflverse with the new code; `users` rows copied over; run history starts fresh |
| Risk | Edge cases in the move steps on real data | None from moving data; the whole pipeline is proven end to end on clean tables |
| Proves | The migration works on real data | Fresh installs work, and the new pipeline loads everything correctly |
| Time | About 1 hour | The backfill's download and load time, plus 30 minutes |

**Chosen: Route M** (owner, 2026-11-27): run the migration file on the existing database. Claude had recommended Route R. Before the live run, the migration is trialled on a copy restored from the backup (step A5).

## 2. What changes

| Decision | ADR | Database | Pipeline | API |
|---|---|---|---|---|
| D1 Runs, retries, overlap | 0006, 0008 | `job_run.outcome` without `skipped_locked` | Download retry (3 attempts); publish retry (2 more); every failure, count and outcome stored on `job_run`; ledger written in the data's transaction | — |
| D2 What each run loads | 0006 | — | Past seasons version-checked daily; `team`, `player`, `game` never deleted | — |
| D3 Foreign keys | 0022 | 62 foreign keys | Parent-first load order (§4); warn-only reference checks removed | — |
| D4 Provider IDs | 0023 | `source`, `player_source`, `game_source`; `snap_count.source_code` | ID columns written as rows; conflicts and shared IDs logged | Snap percentage through `player_source` |
| D5 Unidentifiable players | 0024 | — | Roster exclusion; unlinked snap and depth rows counted and re-linked | — |
| D6 Lookup tables | 0025 | `stadium`, `position_group`, `position` | Lookups filled before their rows | — |
| D7 Descriptors off fact rows | 0026 | 126 columns dropped; 3 added to `game` | Column maps split into "read from file" and "write to table"; copied values kept when the file's value is empty | QB names through `player` |
| D8 Numbered player columns kept | 0027 | Foreign keys on the 22 slot player columns; none on the 14 slot team columns | — | — |
| D9 Upsert everywhere; quarterly reconciliation | 0028 | — | No load deletes rows; reconciliation job on Jan 1, Apr 1, Jul 1, Oct 1 | — |
| D10 Row timestamps | 0029 | `created_at`, `updated_at` on 19 tables | Every connection in UTC | — |
| Play-by-play, depth charts from 2026 | 0013 | — | Treated as history datasets from 2026; no season ever removed | — |

## 3. The pipeline run after the change, step by step

1. **Start:** open a `job_run` row. No lock.
2. **Datasets in this order** (§4): teams → players → schedules → rosters → weekly player stats, weekly team stats, injuries → snap counts → depth charts → play-by-play.
3. **For each piece** (dataset × season): HEAD request, up to 3 attempts on network errors, 5xx and 429. Skip the piece if its version matches the last successful load. Seasonal datasets check the current season and every past season (from 2022; from 2026 for play-by-play and depth charts).
4. **Download and stage:** stream the file into a temporary staging table that holds every column the load needs from the file, including columns the target table no longer has *(build detail: wide staging)*. Sanitize as today. Roster rows whose `gsis_id` is not in `player` are dropped and counted. An error mid-stream re-runs the piece from the HEAD request, within the same 3 attempts *(build detail)*.
5. **Publish in one transaction**, per dataset, always by upsert:
   - **players:** upsert `player`; `short_name`, `first_name`, `last_name`, `football_name`, `birth_date`, `college_name` keep their stored value when the file's value is empty *(build detail)*. Write `player_source` from the 7 ID columns: insert new pairs, update changed ones; a value held by another player or repeated in the file is skipped and logged. Before changing a PFR ID, empty `snap_count.source_code` on rows pointing at the old one *(build detail)*.
   - **schedules:** upsert `stadium` (name from the stadium's most recent season) *(build detail)*, then `game` (keeping a play-by-play stadium name already set) *(build detail)*, then `game_source`; an ID shared by two games is skipped and logged.
   - **rosters:** upsert the season's rows; fill `player_source` only where the player has no ID for that provider (a differing value is logged, not stored); fill `player` columns that are still empty *(build detail)*.
   - **weekly stats, injuries:** upsert the season's rows.
   - **snap counts:** upsert; `source_code = 'pfr'` where `player_source` knows the PFR ID, else empty.
   - **depth charts:** upsert `position_group` and `position`, then the snapshot rows; an empty `gsis_id` is filled from the ESPN ID through `player_source`.
   - **play-by-play:** upsert the season's plays; update `game.start_time`, `weather`, `home_opening_kickoff`, `stadium`; write `game_source` `nfl_api` rows.
   - **Ledger:** the piece's ledger row is marked loaded inside the same transaction.
6. **If publishing fails**, retry up to 2 more times (staging survives); a foreign-key or duplicate-key error (1452, 1062) fails at once, since a retry gives the same result *(build detail)*. Every attempt is logged.
7. **After all pieces:** re-link `snap_count.source_code` and `depth_chart.gsis_id` where a mapping now exists.
8. **Close** the `job_run` row with its outcome and stored counts: excluded roster rows, unlinked rows, skipped and conflicting IDs, retries.

**Quarterly reconciliation** (separate job, Jan 1, Apr 1, Jul 1, Oct 1, after the 06:00 run): for each loaded piece, read nflverse's current file and delete the piece's rows whose key is no longer in it, children before parents; never `team`, `player` or `game`; counts logged on its `job_run` row.

## 4. Load order and foreign keys

MySQL checks a foreign key on every statement, and temporary staging tables carry none, so every violation appears at publish and rolls back the piece.

| Order | Dataset | Why here |
|---|---|---|
| 0 | `source` | Seeded by the schema file |
| 1 | teams | Every team code references it |
| 2 | players | QB IDs, fact tables and `player_source` reference it |
| 3 | schedules | Fact tables' `game_id` references it |
| 4 | rosters | Exclusion needs `player` |
| 5 | weekly stats, injuries | Need players and games |
| 6 | snap counts | Need games and `player_source` |
| 7 | depth charts | Need players and the position lookups |
| 8 | play-by-play | Needs games and players; feeds `game` columns |

## 5. Steps, owner and done criteria

**Owner:** *You* = the project owner, by hand. *Claude* = done by Claude in the repos (code, files, tests, throwaway test databases); commits and pushes only when you ask.

### Phase A — Before code

| # | Step | Owner | Done when |
|---|---|---|---|
| A1 | Approve this plan; route chosen: migrate the existing database (§1) | You | Route recorded in §1 (done 2026-11-27); plan approved |
| A2 | Open one GitHub issue per phase B–F, linking this plan and the ADRs it implements | You (or Claude after you run `gh auth login`) | 5 issues exist; each lists its phase's done criteria |
| A3 | Create the backend branch `schema-review-build` from up-to-date `main` | Claude | Branch exists; `git status` clean; `main` matches `origin/main` |
| A4 | Back up the database: `mysqldump -u <user> -p runpure > runpure-backup-2026-11-27.sql` | You | Backup file exists and is larger than 0 bytes |
| A5 | Trial: restore the backup into a throwaway MySQL 8.4 container, run the migration, compare its counts grid with the review's §5.3 (858 roster rows removed; unlinked snap and depth rows; skipped shared IDs) | Claude, using your backup file | Migration runs without error; counts match or every difference is explained; schema check S1 passes on the result |

### Phase B — Schema files

| # | Step | Owner | Done when |
|---|---|---|---|
| B1 | Add `sql/0015_schema_review.sql` (the one file above) | Claude | File in the branch, byte-identical to the planning copy |
| B2 | Leave `sql/0001`–`0014` unchanged: a fresh database runs `0001` → `0015` in order (ADR-0011) *(Claude's proposal; the earlier plan said to rewrite `0004`–`0012`, which would make `0015` fail on a fresh install)* | Claude | A throwaway MySQL 8.4 built from `0001`–`0015` matches the target schema check (§6, check S1) |
| B3 | Update `sql/README.md`: file list and apply order | Claude | README lists `0015` and states "apply in order" |

### Phase C — Pipeline code

| # | Step | Owner | Done when |
|---|---|---|---|
| C1 | Registry: load order (§4); each column map split into file-read and table-write; derived tables declared (`player_source`, `game_source`, `stadium`, `position_group`, `position`, game columns from play-by-play); play-by-play and depth charts as history datasets from 2026 | Claude | Typecheck passes; registry unit tests assert the order and that no write map names a dropped column |
| C2 | Upsert for every dataset; delete paths removed (`load.service.ts` delete branches); wide staging; per-dataset publish steps of §3 step 5 | Claude | No `DELETE` statement in the load path (code check T7); integration tests I1–I9 pass |
| C3 | Transform: roster exclusion with a stored count; unlinked counts; warn-only reference checks and the registry `references` field removed | Claude | Integration tests I3, I4 pass; no code references `countMissingReferences` |
| C4 | Run behaviour: past-season version checks (`season.ts`); download retry (3); publish retry (2 more); ledger in the data's transaction; counts and logs stored on `job_run`; re-link pass | Claude | Unit tests U1–U3 and integration tests I5, I10, I11 pass |
| C5 | Quarterly reconciliation job (`src/jobs/reconcile.ts`) scheduled Jan 1, Apr 1, Jul 1, Oct 1 after 06:00; every connection in UTC (`src/db/pool.ts`) | Claude | Integration tests I12, I13 pass; the scheduler test lists both schedules |

### Phase D — API, tests, docs, checks

| # | Step | Owner | Done when |
|---|---|---|---|
| D1 | API: QB names through `player`; snap percentage through `player_source`; GraphQL schema unchanged | Claude | API tests A1, A2 pass; `schema.graphql` has no diff |
| D2 | Tests: fix the broken ones (`season.test.ts`, `pipeline.integration.test.ts`); add every test in §7 and the schema check S1 | Claude | `npm test` passes with `TEST_DATABASE_URL` set; every §6 row maps to a passing test or check |
| D3 | CI: add a test job (throwaway MySQL service, `sql/0001`–`0015`, `npm test`) to `.github/workflows/ci.yml` | Claude | The workflow runs on the PR and passes |
| D4 | Make CI required: in GitHub, branch protection on `main` requiring `ci` (lint, typecheck, test) and `planning-refs` | You | A PR without passing checks can't be merged |
| D5 | Docs: backend `README.md`, `docs/api-contract/02-field-mapping.md`, `sql/README.md` | Claude | No doc describes delete-and-replace, the run lock, current-season-only play-by-play, or a dropped column |

### Phase E — Planning repo, alongside the code

| # | Step | Owner | Done when |
|---|---|---|---|
| E1 | **Implementation started** lines on ADR-0022 to ADR-0029, dated to the first implementing backend commit (standing authorization, 2026-11-17) | Claude | Lines present; doc check and ADR immutability check pass |
| E2 | Scaffold kit `code-repo-kit/init-runpure-backend.ps1` matches the new backend (registry order, upsert, no lock) | Claude | A search of the kit finds no run lock, delete-and-replace or old registry order |
| E3 | Mark spec, PRD and this plan "built" where they say "not built yet" | Claude | Doc check passes; no "not built" for a step done |
| E4 | Merge the planning change before the backend PR (the backend's `planning-refs` check reads planning `main`) | You | Planning PR merged |

### Phase F — Go live

| # | Step | Owner | Done when |
|---|---|---|---|
| F1 | Backend PR: `Implements:` lists the ETL PRD, the spec, ADR-0006, 0008, 0013, 0022–0029; all checks green; reviewed | Claude writes it; You review and merge | PR merged into `main` |
| F2 | Stop the backend | You | No process serving the API or running the scheduler |
| F3 | Take a fresh backup, then run the migration file on the live database in Workbench (read timeout 600) and keep its counts grid | You | The counts grid matches the trial (A5); schema check S1 passes against the live database |
| F4 | Start the backend and run `npm run ingest` | You | The `job_run` outcome is `ok`; data checks V1–V5 (§6) pass |
| F5 | Leave the scheduler running | You | The next 06:00 run ends `ok`; the first reconciliation (next Jan 1) logs its deletion counts |

## 6. Verification: every requirement and decision has a check

A check is **enforced** when it runs automatically and blocks a merge (CI) or a go-live step. "S" = schema check (an automated test reading `information_schema`), "U"/"I"/"A" = unit, integration and API tests (§7), "T" = code check (an automated test that searches the source), "V" = data check after a load (SQL in the go-live step).

| Requirement or decision | Check | Enforced by |
|---|---|---|
| R1 primary key on every table; R14 one grain per table | S1: every table has the expected primary key | CI |
| R3, R4, R8, ADR-0022 foreign keys on every player and game reference; R5 referenced keys unique | S1: the 62 foreign keys exist with the expected columns and targets | CI |
| R6, R25 no duplicate indexes; R23 at most 64 indexes per table | S1: no two indexes with the same leading columns; `play` ≤ 64 indexes | CI |
| R7 parent-first loads; R47 staging without foreign keys | I1 a full backfill on an empty database loads with no foreign-key error | CI |
| R9–R13, R39, ADR-0026 descriptors and duplicates off fact tables | S1: none of the 126 dropped columns exists; the kept columns (weekly position, roster season facts, drive columns) exist | CI |
| R15 bridge tables; ADR-0027 numbered columns kept | S1: 22 slot player foreign keys present; slot team columns without foreign keys (recorded exception) | CI |
| R16, R38, ADR-0024 unknown players | I3 roster exclusion counted; I4 unlinked snap and depth rows loaded, counted, re-linked | CI |
| R17 weekly position | S1 `player_week_stat.position` exists | CI |
| R19 `NOT NULL` | Not checked: open question O8 | — |
| R20 numeric IDs; R33–R37, ADR-0023 provider-ID mapping | S1 mapping tables' keys and unique keys; I6 `players.csv` wins, conflicts logged, shared IDs skipped | CI |
| R22, R28, ADR-0029 timestamps in UTC | S1 `created_at`, `updated_at` on all 19 tables; I13 session time zone is UTC; I2 an unchanged row keeps its `updated_at` | CI |
| R24 indexes for player lookups | A3 the player-card queries use an index (`EXPLAIN` shows no full scan) | CI |
| R26 naming; R27 charset; R41 explicit `ON DELETE` | Not checked: O10 (a), (b), (d) out of scope | — |
| R29, ADR-0028 idempotent upsert loads | I2 loading the same file twice leaves the same rows; T7 no `DELETE` in the load path | CI |
| R30 transactions, no `LOCK TABLES`; R48 foreign-key checks never disabled | T1 no `LOCK TABLES`, no `GET_LOCK`, no `foreign_key_checks` in the source | CI |
| R32 upsert rules: no `INSERT IGNORE`; no `ON DUPLICATE KEY UPDATE` on tables with two unique keys | T2 searches for both; `player_source`, `game_source` written by explicit insert and update | CI |
| R40 matching collation | S1 every foreign key exists (MySQL refuses mismatched collations) | CI |
| R42 mapping-table columns required | S1 `player_source`, `game_source` columns `NOT NULL` | CI |
| R44 named constraints | S1 no constraint name ending in `_ibfk_<n>` | CI |
| R46 SQL mode | Left at MySQL's default (owner, 2026-11-27); not checked | — |
| R49 each load checks itself | I10 `job_run` stores counts, retries and logs | CI |
| ADR-0006 retries, ledger, past seasons | U1 download retry; I5 publish retry; I11 ledger in the data's transaction; U2 past seasons in scheduled runs | CI |
| ADR-0013 every season from 2026 kept | I9 loading a new season leaves the previous season's plays and depth charts | CI |
| ADR-0025 lookups | S1 `stadium`, `position_group`, `position` and their foreign keys; I7 a schedules reload keeps the play-by-play stadium name | CI |
| ADR-0028 reconciliation | I12 deletes only rows missing from the current file, children first, never `team`/`player`/`game` | CI |
| Go-live data | V1 every `job_run` outcome `ok`; V2 row counts per table within 1% of the counts before; V3 zero orphans (enforced by foreign keys); V4 unlinked counts logged; V5 API: a player card and a game slate load | F4, by you |

## 7. Tests

**Must be updated:** `season.test.ts` (scheduled runs now include past seasons); `pipeline.integration.test.ts` (depth rows use a player not in `player` and dropped position columns; table setup order; the overlap test now expects both loads to succeed).

**Unit:** U1 download retry: 5xx, 429, network errors retried 3 times; 404 and a disallowed host not retried. U2 `seasonsToLoad` returns past seasons for scheduled runs. U3 provider IDs normalized to text. U4 roster exclusion counted. U5 registry order and write maps.

**Integration** (throwaway MySQL from `sql/0001`–`0015`):
- I1 full backfill of a small fixture set loads with no foreign-key error.
- I2 the same file loaded twice: identical rows; `updated_at` unchanged on unchanged rows.
- I3 a roster row for an unknown player is excluded and counted.
- I4 an unknown PFR ID loads with an empty `source_code` and is counted; the re-link pass links it once the mapping exists. An empty depth-chart `gsis_id` is filled from a known ESPN ID; an unknown one stays empty and is counted.
- I5 a forced deadlock or lock-wait timeout is retried up to 2 more times, each attempt logged.
- I6 `players.csv` beats the roster; a second player claiming an ID is skipped and logged; two games sharing a legacy ID are both skipped and logged.
- I7 a schedules reload keeps the play-by-play stadium name; a players reload keeps copied names.
- I8 an unknown `player_id`, `game_id`, QB ID or slot player fails the piece and rolls back; an unknown slot team code loads.
- I9 a new season's play-by-play and depth charts load; the previous season's rows remain.
- I10 `job_run` stores counts, retries and logs.
- I11 a rolled-back publish leaves the ledger unchanged.
- I12 reconciliation deletes only rows missing from the current file, children first, never `team`, `player`, `game`.
- I13 every pooled connection reports time zone `+00:00`.

**API:** A1 game QB names come from `player`. A2 snap percentage joins through `player_source`. A3 player-card queries use indexes.

**Schema check:** S1 compares the database's tables, columns, keys, foreign keys, indexes and timestamp columns with the target (generated from the migration's end state).

**Code checks:** T1 no `LOCK TABLES`, `GET_LOCK` or `foreign_key_checks`; T2 no `INSERT IGNORE`, no `ON DUPLICATE KEY UPDATE` for `player_source`/`game_source`; T7 no `DELETE` in the load path outside the reconciliation job.

## 8. Migration test record

MySQL 8.4 in a throwaway container, seeded with every edge case: players sharing a Smart ID, games sharing a legacy ID, a roster row for an unknown player, a roster ESPN ID conflicting with `players.csv`, snap rows with known and unknown PFR IDs, depth rows with and without `gsis_id`, a play with six slot players. Latest run 2026-11-27, from `sql/0001`–`0013`: no errors; 6 tables created, 126 columns dropped, 62 foreign keys added, timestamps on 19 tables, `job_run.outcome` changed (step 0), `play` at 55 indexes. Rejected as intended: unknown PFR ID with `source_code = 'pfr'`, roster row for an unknown player, one PFR ID for two players, unknown position group, unknown slot or single-role player, unknown `posteam`, deleting a game that has plays. Accepted as intended: unknown PFR ID with an empty `source_code`; unknown slot team code; an unchanged row is not rewritten.

### Build and rehearsal record (2026-11-27)

Built on the backend branch `schema-review-build` (not committed, not merged). Steps done: A3, B1–B3, C1–C5, D1–D3, D5, E1. Open: A2 (issues), A4 (backup, skipped by the owner), D4, E2–E4, F1–F5. E2 (scaffold kit) was not done: the kit is the backend's first-day scaffold and no longer mirrors the backend; whether to regenerate or retire it is the owner's call.

- **Tests:** 66 of 66 pass (unit, integration, schema check S1, source checks T1, T2, T7) on MySQL 8.4 built from `sql/0001`–`0015`; lint and typecheck clean. Not written: API test A3 (query plans).
- **Real data, fresh database:** full backfill from nflverse, 30 of 30 files loaded, none failed. Roster rows excluded per season: 159, 162, 201, 154, 179. Snap rows unlinked: 152. Depth-chart rows with no GSIS ID: 23,910. A forced reload of players, rosters and weekly stats took 33 seconds and rewrote no unchanged row. A normal run skipped 29 of 30 unchanged files. The reconciliation compared 27 pieces and deleted 0 rows.
- **Rehearsal of the chosen route:** a database built with the pre-change code and real data (roster 15,652 rows; snap counts 121,738; plays 29,177; depth chart 850,699) was migrated with the one file in 31 seconds, without error: 855 roster rows deleted, 16 shared legacy game IDs and 23 shared ESPN game IDs skipped, 2 shared player IDs skipped in each of two providers. The new pipeline then ran on it (30 of 30 files, none failed), the schema check passed, and all 15 data, mapping and lookup tables held the same row counts as the fresh build. One position ID carries two names in the file; the lookup keeps one.
- **Found and fixed during the build:** `position` is also a MySQL function name, so the table name is quoted in SQL; the "unlink snap rows before a PFR ID changes" statement took over 10 minutes on real data and now reads the changed IDs first; `job_run.kind` gains `reconcile` (in the migration's step 0).
- **Not rehearsed:** the owner's actual database (no backup was taken, and Claude has no access to it).

## 9. Governance

| Item | Rule | Status |
|---|---|---|
| ADRs | Schema decisions need ADRs | Done: ADR-0006, 0008, 0013 revised; ADR-0022 to ADR-0029 |
| Implementation started lines | A backend PR's `Implements:` ADRs need them on planning `main` | ADR-0005, 0006, 0008, 0009, 0011, 0012, 0013 done; ADR-0022 to 0029 in step E1 |
| Work tracking | GitHub Issues (`AGENTS.md` rule 8) | Step A2 |
| Branch and PR | Never commit to `main` for code; never `--no-verify` | Steps A3, F1 |
| Baseline | Planning committed to `main` before code | Done for the decisions; step E4 for the updates |

## 10. Backend cross-check (2026-11-25)

What must change in `runpure-ff-backend`, by file, as read on 2026-11-25.

**Blockers the plan resolves**

| # | Finding | Where | Resolution |
|---|---|---|---|
| 1 | Schedules and players load after the fact tables | `datasets.ts:132-137` | New order (§4) |
| 2 | Staging copies the target table, so it can't hold columns the target loses | `load.service.ts:63` | Wide staging (§3 step 4) |
| 3 | Snap counts' season delete uses `season`, which is dropped | `load.service.ts:103-104` | No load deletes (ADR-0028); the reconciliation scopes snap rows through `game` |
| 4 | Upserts would overwrite copied names and the play-by-play stadium name | `load.service.ts:93-101`; `dataset-columns.ts:16` | Keep stored values when the file's value is empty |
| 5 | Changing a player's PFR ID is blocked by the snap foreign key | `snap_count` → `player_source` | Empty `source_code` on rows pointing at the old ID first |
| 6 | The snap reference check queries `player.pfr_id`, which is dropped | `datasets.ts:124` | Warn-only checks removed (C3) |

**By file**

- **Run behaviour:** download retry in `nflverse.service.ts:44-65` (`fetchGuarded`), `:110-112` (`headSource`), `:128-130` (`openCsv`); publish retry around `load.service.ts:91-118`; `finishJobRun` (`pipeline.model.ts:130-143`) stores only counts and warnings, and `summary.details` (`ingest.service.ts:127-129`) is never stored; past seasons in `season.ts:56`; version skip in `ingest.service.ts:65-76` compares the `ETag` only.
- **Upsert:** delete branches `load.service.ts:102-107`; upsert SQL `:93-101`; "the team table" comments `datasets.ts:14-16,69-70,132-133`, `load.service.ts:23-24,94`.
- **Column maps:** `dataset-columns.ts:13,16,19,25,28,31,34,37` serve as both the file header check and the table columns; split them.
- **Transform:** roster exclusion in `validate.service.ts:54-91` (`SanitizeStats` `:6-13`), reported at `ingest.service.ts:95-98`; remove `countMissingReferences` (`validate.service.ts:119-155`), `DatasetReference` (`datasets.ts:49-57`), `references` (`:83-84`) and its call (`ingest.service.ts:15,106`). `depth_chart.espn_id` is `INT`; its join to `source_player_id` needs a cast.
- **API:** `nfl.model.ts:111-112,126` and `nfl.service.ts:315-316` read QB names from `game`; `nfl.model.ts:208-211` joins snaps on `player.pfr_id`. `findStatPage` reads the current position (`nfl.model.ts:195,214`), not the weekly one.
- **Docs:** backend `README.md:42-44,117,146-147,149-152,156-174,194-209,230-233`; `docs/api-contract/02-field-mapping.md:30,36,59`.
- **Unaffected:** `schema.graphql` and persisted queries; `pipeline.graphql.ts`; the `headers` script.

**Found along the way, not part of these decisions:** the retry row-count bug (`ingest.service.ts:90`; fix is the review's §4 2a columns); `downloading` and `failed` status writes outside the publish transaction (`load.service.ts:32-33`); CI ran no tests or audit before step D3.
