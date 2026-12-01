# Implementation Spec — Platform Integration: Appendix A, Sleeper field mapping

Part of [`ff-platform-integration-spec.md`](ff-platform-integration-spec.md), §1. **Status:** Proposed (Claude, 2026-12-01), for the owner's technical approval together with the spec's §2 and §6. Written after the owner rejected the JSON-column departure from R9 (2026-12-01): every Sleeper field is either **mapped** to a typed column or row, or **excluded** with a reason. No JSON, generic key-value or entity-attribute-value structure is used. The same discipline as the nflverse [data dictionary](ff-data-etl-storage-spec-data-dictionary.md).

## A0. Evidence and rules

**Evidence.** Unlike the nflverse dictionary, these fields can't be profiled yet: live Sleeper calls stay off until permission is recorded (D-018). Each field carries its evidence level:

| Mark | Source | Reliability |
|---|---|---|
| **D** | [docs.sleeper.com](https://docs.sleeper.com/), read 2026-12-01 ([research](../research/sleeper-api-docs-and-terms-verification-2026-12-01.md) §1). The docs don't expand league `settings`, `scoring_settings` or `roster_positions` | Documented example |
| **C** | Response literals in the open-source `joeyagreco/sleeper` library ([`test/integration/test_api/constants.py`](https://github.com/joeyagreco/sleeper/blob/main/test/integration/test_api/constants.py)), which that project's integration tests compare against the live API. Timestamps in them date the capture to August–September 2023. Read 2026-12-01 through a web-fetch tool | Real responses, about three years old, unverified against today's API |
| **O** | Community observations recorded in the [2026-11-18 research](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §1.4 | Unverified |

Meanings Sleeper doesn't define are marked *inferred*. Types and ranges below are **validation limits**, not profiles. They are re-checked against recorded fixtures of real responses as the first step once permission exists (task 10, PI-T11).

**Rules.**
1. **Mapped or excluded.** Every field below is one or the other. A mapped field has one destination; an excluded field is never stored.
2. **Relevance test.** A field is mapped when a requirement of this slice (PRD PI-R01–PI-R16) or a decision it implements uses it, and its meaning is known well enough to document. Otherwise it is excluded: out of scope, a duplicate or derivable value (R39), Sleeper bookkeeping, presentation, or personal data the app doesn't need (data minimization). A later feature that needs an excluded field adds it through a spec change and a migration.
3. **Fields outside this list** (a key Sleeper adds later): not stored. The field's path (never its value) is logged as `platform.unmapped_field` with the endpoint, at most once per league, endpoint and day, so the mapping can be reviewed. *How this rule meets ADR-0031 and PRD PI-R04 is question Q2 (spec §12.5).*
4. **Validation.** Every mapped field is checked for type and range whenever present. A failure rejects the whole response as `MALFORMED_RESPONSE`: nothing is written, nothing is removed, and the last good data stays (spec §1.2). Values are never truncated or rounded to fit.
5. **Missing values.** An optional mapped field that is absent or `null` is stored as `NULL`, never defaulted (PI-R04). The only exception is stated per field (`is_owner`).
6. **ID rule.** Sleeper IDs are strings of 1–64 characters from `[0-9A-Za-z_]`, stored as `VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin` and never converted to numbers (snowflake IDs exceed JavaScript's safe integers).

## A1. User — `GET /user/{username}` and `GET /user/{user_id}`

A `null` body means the user doesn't exist (`NOT_FOUND`).

| Field | Ev. | Meaning | Decision | Transformation and validation |
|---|---|---|---|---|
| `user_id` | D | Stable account ID; Sleeper says to store it rather than the username | → `platform_user.source_user_id`; `platform_connection.source_user_id` | ID rule; required |
| `username` | D | Login handle; can change | → `platform_user.username` | String, 1–64 characters; optional |
| `display_name` | D | Name shown in Sleeper | → `platform_user.display_name` | String, ≤ 64 characters; optional |
| `avatar` | D | Avatar image hash | Excluded: a picture of a person; no requirement uses it | — |

## A2. League — `GET /league/{league_id}`, and each element of `GET /user/{user_id}/leagues/nfl/{season}`

Both endpoints return the same object; both write `fantasy_league` the same way (spec §2.3).

| Field | Ev. | Meaning | Decision | Transformation and validation |
|---|---|---|---|---|
| `league_id` | D | League ID | → `fantasy_league.source_league_id` | ID rule; required; for `/league/{id}`, must equal the requested ID |
| `name` | D | League name | → `fantasy_league.name` | String, 1–128 characters; required |
| `season` | D | Season, as text (`"2018"`) | → `fantasy_league.season` | Four digits → `SMALLINT UNSIGNED`; for discovery, must equal the requested season |
| `season_type` | D | `regular` in the examples | → `fantasy_league.season_type` | `^[a-z_]{1,16}$`; optional |
| `status` | D | `pre_draft`, `drafting`, `in_season`, `complete` | → `fantasy_league.status` | `^[a-z_]{1,16}$`; required. Other values stored as sent and logged as `platform.anomaly` |
| `sport` | D | `nfl` | Not stored: implied by the endpoint | Must equal `nfl` |
| `total_rosters` | D | Number of teams | → `fantasy_league.total_rosters` | Integer 1–64; required |
| `previous_league_id` | D | The same league's previous season | → `fantasy_league.previous_source_league_id` | `null` or `"0"` → `NULL` (C: `"0"` means none); else ID rule |
| `settings` | D (keys C) | League rules | Per key, §A3 | Object; required |
| `scoring_settings` | D (keys C) | Points per unit of each stat | §A4 | Object; required |
| `roster_positions` | D (values C) | Ordered lineup slots | §A5 | Array; required |
| `metadata` | C | League decoration and history | §A6 (all excluded) | — |
| `draft_id` | D | The league's draft | Excluded: drafts are out of scope (spec §0.2) | — |
| `avatar` | D | League image hash | Excluded: presentation | — |
| `company_id`, `shard`, `group_id` | C | Sleeper internals, undocumented | Excluded: bookkeeping | — |
| `last_message_id`, `last_message_time`, `last_message_text_map`, `last_message_attachment`, `last_author_id`, `last_author_avatar`, `last_author_display_name`, `last_author_is_bot`, `last_pinned_message_id`, `last_read_id` | C | League chat activity | Excluded: chat content and its authors are personal data no requirement uses | — |
| `bracket_id`, `bracket_overrides_id`, `loser_bracket_id`, `loser_bracket_overrides_id` | C | Playoff bracket references | Excluded: the bracket endpoints aren't read in this slice | — |
| `display_order` (league list only) | C | The user's own ordering of leagues | Excluded: a per-user display preference | — |
| `last_transaction_id` (league list only) | C | Latest transaction, undocumented | Excluded: not used | — |

## A3. League `settings` (47 keys in the capture)

15 mapped to `fantasy_league` columns, 32 excluded. Numeric codes are stored as sent; the frontend labels only codes whose meaning is documented here.

**Mapped**

| Key | Meaning | Column | Type | Validation and reason |
|---|---|---|---|---|
| `type` | League format: 0 redraft, 1 keeper, 2 dynasty (*inferred*, from the nflverse ffscrapr package's reading of it) | `league_type` | `TINYINT UNSIGNED` NULL | Integer 0–255. Identifies the format shown with each league (PI-R03); taxi applies to dynasty leagues |
| `best_ball` | 1 = best-ball league: the platform picks the scoring lineup | `is_best_ball` | `BOOLEAN` NULL | 0 or 1. Stored starters are then the platform's choice, not the manager's (PI-R05) |
| `start_week` | First scored week | `start_week` | `TINYINT UNSIGNED` NULL | Integer 0–22. First week the history sync reads (spec §5.5) |
| `playoff_week_start` | First playoff week | `playoff_week_start` | `TINYINT UNSIGNED` NULL | Integer 0–22. Splits regular-season and playoff matchups |
| `last_scored_leg` | Last week with final scores | `last_scored_week` | `TINYINT UNSIGNED` NULL | Integer 0–22. Marks weeks final (spec §5.5) |
| `trade_deadline` | Last week trades are allowed (*inferred*; large values mean no deadline) | `trade_deadline_week` | `TINYINT UNSIGNED` NULL | Integer 0–255. A relevant rule (PI-R04); the Trades PRD shows a verified deadline |
| `disable_trades` | 1 = trades disabled | `trades_disabled` | `BOOLEAN` NULL | 0 or 1. Relevant rule (PI-R04) |
| `disable_adds` | 1 = free-agent adds disabled | `adds_disabled` | `BOOLEAN` NULL | 0 or 1. Qualifies unrostered players (ADR-0036) |
| `waiver_type` | Waiver method code; 2 = bidding budget (FAAB) (*inferred*) | `waiver_type` | `TINYINT UNSIGNED` NULL | Integer 0–255. Relevant rule (PI-R04) |
| `waiver_budget` | Season bidding budget per team | `waiver_budget` | `MEDIUMINT UNSIGNED` NULL | Integer 0–16,777,215. With roster `waiver_budget_used`, gives the remaining budget |
| `waiver_bid_min` | Minimum bid | `waiver_bid_min` | `MEDIUMINT UNSIGNED` NULL | Integer, same range. Relevant rule |
| `waiver_clear_days` | Days a dropped player stays on waivers | `waiver_clear_days` | `TINYINT UNSIGNED` NULL | Integer 0–255. Relevant rule |
| `reserve_slots` | Injured-reserve slots per team | `reserve_slots` | `TINYINT UNSIGNED` NULL | Integer 0–64. Roster configuration (PI-R04, PI-R05) |
| `taxi_slots` | Taxi-squad slots per team | `taxi_slots` | `TINYINT UNSIGNED` NULL | Integer 0–64. Roster configuration |
| `league_average_match` | Teams also play the week's league average (*inferred*: 0 off, 1 on) | `league_average_match` | `TINYINT UNSIGNED` NULL | Integer 0–255 (a code, not a boolean, because only 0 is observed). Explains records that differ from head-to-head results (PI-T04) |

**Excluded**

| Keys | Reason |
|---|---|
| `num_teams` | Duplicates top-level `total_rosters` (R39) |
| `leg` | The league's current week; duplicates `platform_nfl_state.leg` (R39) |
| `waiver_day_of_week`, `daily_waivers`, `daily_waivers_hour`, `daily_waivers_days`, `daily_waivers_last_ran` | Waiver run schedule. Encodings undocumented (`daily_waivers_days` is a packed day mask, value 5461 in the capture). Mapped by the Lineup management spec (F09) once verified; that PRD's open question covers it |
| `reserve_allow_out`, `reserve_allow_doubtful`, `reserve_allow_sus`, `reserve_allow_na`, `reserve_allow_dnr`, `reserve_allow_cov` | Which injury statuses may use a reserve slot. Lineup legality is F09, not this slice; `na`, `dnr`, `cov` undocumented |
| `taxi_years`, `taxi_allow_vets`, `taxi_deadline` | Taxi eligibility rules; lineup legality (F09) |
| `bench_lock` | Lineup locking rule (F09) |
| `veto_votes_needed`, `veto_auto_poll`, `veto_show_votes`, `trade_review_days` | Trade review process; the Trades feature, Changes phase |
| `pick_trading` | Whether picks are tradable; trade actions are out of scope (pick trades that happen are stored from transactions, §A10) |
| `playoff_teams`, `playoff_type`, `playoff_round_type`, `playoff_seed_type` | Playoff format; the playoff picture belongs to Weekly review (deferred) |
| `max_keepers`, `draft_rounds` | Keepers and drafts are out of scope |
| `offseason_adds` | Offseason rule; this slice is the current season |
| `commissioner_direct_invite` | League administration |
| `capacity_override`, `last_report` | Undocumented Sleeper internals |

## A4. League `scoring_settings`

An object whose keys are Sleeper stat codes and whose values are points per unit of that stat (`pass_yd: 0.04` = 0.04 points per passing yard). The key set varies by league: the capture shows 64 distinct keys across its leagues, all listed below.

| Decision | Transformation and validation |
|---|---|
| → one `fantasy_league_scoring_rule` row per key: `stat_key`, `points` (*pending Q2, spec §12.5*) | Key `^[a-z0-9_]{1,48}$`; value a finite number with at most 4 decimal places and absolute value below 100,000,000 → `DECIMAL(12,4)`. A league's rules are replaced as a set after a validated response (ADR-0038) |

Each row is one rule with one attribute of one type and one meaning (points for one unit of one stat), so the table is a relation of rules, not a store of assorted attributes. The stat codes' meanings are the frontend scoring engine's concern (ADR-0007): it maps the codes it supports and reports the rest. Key families seen in the capture:

| Family | Codes seen (C) |
|---|---|
| Passing | `pass_yd`, `pass_td`, `pass_int`, `pass_2pt`, `pass_sack` (ffscrapr also reads `pass_fd`) |
| Rushing | `rush_yd`, `rush_td`, `rush_2pt`, `rush_fd`, `rush_att` |
| Receiving | `rec`, `rec_yd`, `rec_td`, `rec_2pt`, `rec_fd`, `bonus_rec_te`, `rec_0_4`, `rec_5_9`, `rec_10_19`, `rec_20_29`, `rec_30_39` |
| Fumbles | `fum`, `fum_lost`, `fum_rec`, `fum_rec_td` |
| Kicking | `fgm`, `fgm_0_19`, `fgm_20_29`, `fgm_30_39`, `fgm_40_49`, `fgm_50p`, `fgm_yds`, `fgm_yds_over_30`, `fgmiss`, `fgmiss_0_19`, `fgmiss_20_29`, `fgmiss_30_39`, `fgmiss_40_49`, `fgmiss_50p`, `xpm`, `xpmiss` |
| Team defense | `def_td`, `def_st_td`, `def_st_ff`, `def_st_fum_rec`, `def_4_and_stop`, `sack`, `int`, `ff`, `safe`, `blk_kick`, `tkl_loss`, `pts_allow_0`, `pts_allow_1_6`, `pts_allow_7_13`, `pts_allow_14_20`, `pts_allow_21_27`, `pts_allow_28_34`, `pts_allow_35p` |
| Special teams | `st_td`, `st_ff`, `st_fum_rec`, `kr_yd`, `pr_yd` |

## A5. League `roster_positions`

An ordered array of lineup slot codes, one per slot, bench slots as `BN`. Codes seen: `QB`, `RB`, `WR`, `TE`, `FLEX`, `K`, `DEF`, `BN` (C); `SUPER_FLEX`, `DL`, `LB`, `DB`, `IDP_FLEX` are read by ffscrapr.

| Decision | Transformation and validation |
|---|---|
| → one `fantasy_league_position` row per element: `slot_index` (array position from 0), `slot_code` | Code `^[A-Z_]{1,16}$`; at most 64 elements. Codes are stored as sent; unknown codes are kept (PI-R04). Starter `i` of a roster takes the code of the `i`-th non-`BN` position |

## A6. League `metadata` (C)

Keys seen: `auto_continue`, `continued`, `keeper_deadline`, `latest_league_winner_roster_id`, `division_<n>`, `division_<n>_avatar`, `trophy_loser`, `trophy_loser_background`, `trophy_loser_banner_text`, `trophy_winner`, `trophy_winner_background`, `trophy_winner_banner_text`. **All excluded:** league decoration, past winners and keeper deadlines are not used by this slice. Division names are excluded because standings in this slice are not grouped by division (the playoff picture is Weekly review).

## A7. League users — `GET /league/{league_id}/users`

| Field | Ev. | Meaning | Decision | Transformation and validation |
|---|---|---|---|---|
| `user_id` | D | Member's account ID | → `fantasy_league_member.source_user_id`; `platform_user.source_user_id` | ID rule; required |
| `username` | D (absent in C) | Login handle | → `platform_user.username` when sent; otherwise the stored value stays | As §A1 |
| `display_name` | D | Name shown in Sleeper | → `platform_user.display_name` | As §A1 |
| `is_owner` | D | **Commissioner**, not team owner ("there can be multiple commissioners") | → `fantasy_league_member.is_commissioner` | `true` → 1; `false`, `null` or absent → 0. Absence means "not a commissioner", so this is the field's meaning, not an invented default |
| `metadata.team_name` | D | Team nickname | → `fantasy_league_member.team_name` | String ≤ 64 characters; optional |
| `metadata.*` other keys: `allow_pn`, `allow_sms`, `mention_pn`, `archived`, `show_mascots`, `avatar`, `mascot_item_type_id_leg_<n>`, `mascot_message_emotion_leg_<n>` | C | Notification preferences and decoration | Excluded: personal settings no requirement uses | — |
| `avatar` | D | Avatar hash | Excluded: as §A1 | — |
| `is_bot` | C | Sleeper bot account | Excluded: not used | — |
| `league_id` | C | The league | Not stored: must equal the requested league | ID rule |
| `settings` | C | `null` for every user in the capture; undocumented | Excluded | — |

## A8. Rosters — `GET /league/{league_id}/rosters`

| Field | Ev. | Meaning | Decision | Transformation and validation |
|---|---|---|---|---|
| `roster_id` | D | Team number within the league | → `fantasy_team.roster_id` | Integer 1–64; required; unique in the response |
| `owner_id` | D | The team's owner | → `fantasy_team.owner_source_user_id` | `null` → no owner; else ID rule |
| `co_owners` | O | Co-managers | → `fantasy_team_co_owner` rows | Array of IDs or absent/`null` (none). Records the `co_owners` capability observation (spec §6.4) |
| `league_id` | D | The league | Not stored: must equal the requested league | ID rule |
| `starters` | D | Lineup in slot order | → `fantasy_roster_slot` rows, group `starter`, `slot_index` = array position | Array of IDs; `"0"` → empty slot (O); at most 64 |
| `players` | D | Every rostered player | → bench rows: `players` minus starters, reserve and taxi, in `players` order | Array of IDs, at most 128; `null` kept as "not supplied" (collection `INCOMPLETE`, spec §6.3) |
| `reserve` | D | Injured-reserve players | → rows, group `reserve` | Array or `null` (none) |
| `taxi` | O | Taxi-squad players | → rows, group `taxi` | Array or absent/`null` (none); records the `taxi` capability observation |
| `settings.wins`, `.losses`, `.ties` | D | Season record | → `fantasy_team.wins`, `losses`, `ties` | Integer 0–65,535; absent → `NULL` |
| `settings.fpts` + `settings.fpts_decimal` | D | Points for: whole part and hundredths | → `fantasy_team.points_for` | `fpts + fpts_decimal / 100` → `DECIMAL(7,2)`; `fpts_decimal` 0–99; both absent → `NULL` |
| `settings.fpts_against` + `settings.fpts_against_decimal` | D | Points against | → `fantasy_team.points_against` | As above |
| `settings.waiver_position` | D | Waiver priority | → `fantasy_team.waiver_position` | Integer 0–65,535 |
| `settings.waiver_budget_used` | D | Bidding budget spent | → `fantasy_team.waiver_budget_used` | Integer 0–16,777,215 |
| `settings.total_moves` | D | Moves made | → `fantasy_team.total_moves` | Integer 0–65,535 |
| `settings.*` other keys | — | Not documented and not in the evidence | Rule A0.3 | — |
| `metadata` | — | Undocumented; not in the evidence | Excluded; its keys are logged by name (rule A0.3) until its contents are known | — |

Player IDs in all lists follow the ID rule, except team-defense codes (for example `"DET"`), which are resolved through `team_source` (spec §3.4).

## A9. Matchups — `GET /league/{league_id}/matchups/{week}`

| Field | Ev. | Meaning | Decision | Transformation and validation |
|---|---|---|---|---|
| `roster_id` | D | The team | → `fantasy_matchup_team.roster_id` | Integer 1–64; must exist in `fantasy_team` |
| `matchup_id` | D | Teams with the same value play each other | → `fantasy_matchup_team.matchup_id` | Integer 1–65,535 or `null` (no opponent that week) |
| `points` | D | Team points under league settings | → `source_points` | Finite number, absolute value < 10,000, ≤ 2 decimals → `DECIMAL(6,2)`; `null` → `NULL`, never 0 |
| `custom_points` | D | Commissioner's manual override | → `source_custom_points` | As `points` |
| `starters` | D | Lineup in slot order | → `fantasy_matchup_slot` rows, group `starter` | As rosters; `"0"` → empty slot |
| `players` | D | Every player on the team that week | → bench rows: `players` minus starters | As rosters |
| `starters_points` | C | Points per starter, aligned with `starters` | → starter rows' `source_points` | Array of finite numbers, same length as `starters`; absent → `NULL` per slot. Records the `player_scores` capability observation |
| `players_points` | C | Points per player, keyed by player ID | → bench rows' `source_points` (and starters' when `starters_points` is absent) | Object of ID → finite number; absent → `NULL` |

## A10. Transactions — `GET /league/{league_id}/transactions/{round}` (round = week)

| Field | Ev. | Meaning | Decision | Transformation and validation |
|---|---|---|---|---|
| `transaction_id` | D | Transaction ID | → `fantasy_transaction.source_transaction_id` | ID rule; required |
| `type` | D | `trade`, `free_agent`, `waiver` (C adds none) | → `type` | `^[a-z_]{1,16}$`; other values stored as sent |
| `status` | D | `complete` in the examples | → `status` | `^[a-z_]{1,16}$` |
| `leg` | D | The week | → `week` | Integer 0–22 |
| `created`, `status_updated` | D | Epoch milliseconds | → `source_created_at`, `source_status_updated_at` | Integer → `DATETIME(3)` UTC; `null` → `NULL` |
| `creator` | D | User who made it | → `creator_source_user_id` | ID rule or `null` |
| `roster_ids` | D | Teams involved | → `fantasy_transaction_roster` rows, role `party` | Array of integers 1–64 |
| `consenter_ids` | D | Teams that agreed | → rows, role `consenter` | Array of integers or `null` |
| `adds`, `drops` | D | Player ID → receiving or releasing roster | → `fantasy_transaction_player` rows, action `add` / `drop` | Object of ID → integer 1–64, or `null` |
| `draft_picks[]` `.season`, `.round`, `.roster_id`, `.previous_owner_id`, `.owner_id` | D | Traded pick: season, round, original owner's roster, previous owner's roster, new owner's roster | → `fantasy_transaction_pick` (`pick_season`, `pick_round`, `original_roster_id`, `previous_owner_roster_id`, `owner_roster_id`) | Season four digits; round 1–255; rosters 1–64 (`previous_owner_id` may be `null`) |
| `waiver_budget[]` `.sender`, `.receiver`, `.amount` | D | Bidding budget traded between teams | → `fantasy_transaction_budget` | Rosters 1–64, sender ≠ receiver; amount 0–16,777,215 |
| `settings.waiver_bid` | D | Winning bid on a bidding waiver | → `waiver_bid` | Integer 0–16,777,215; `settings: null` → `NULL` |
| `settings.*` other keys | — | Undocumented | Rule A0.3 | — |
| `metadata` | D | "can contain notes in waivers like why it didn't go through" | Excluded: free text; no requirement uses it | — |

## A11. NFL state — `GET /state/nfl`

| Field | Ev. | Meaning | Decision | Transformation and validation |
|---|---|---|---|---|
| `season` | D | Current NFL season, as text | → `platform_nfl_state.season` | Four digits → `SMALLINT UNSIGNED` |
| `season_type` | D | `pre`, `regular`, `post` | → `season_type` | `^[a-z_]{1,16}$` |
| `week` | D | Current week | → `week` | Integer 0–22 |
| `leg` | D | "week of regular season" | → `leg` | Integer 0–22 or `null` |
| `display_week` | D | Week to display; can differ from `week` | → `display_week` | Integer 0–22 or `null` |
| `season_start_date` | D | Season start date | Excluded: NFL dates come from the nflverse schedule (ADR-0003) | — |
| `previous_season` | D | Previous season | Excluded: derivable as `season − 1` (R39) | — |
| `league_season`, `league_create_season` | D | Season Sleeper uses for leagues, which "flips in December" | Excluded: discovery uses `season` (spec §5.4). Revisit before the offseason rollover | — |

## A12. Players map — `GET /players/nfl` (never stored)

Approved use: labels for unresolved Sleeper IDs only, held in memory (spec §1). Read per requested ID: `full_name` (or `first_name` and `last_name`), `position`, `team`. Nothing from it is written to the database; every other field is ignored.
