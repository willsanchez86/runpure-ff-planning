# Implementation Spec — Platform Integration: Appendix A, Sleeper field mapping

Part of [`ff-platform-integration-spec.md`](ff-platform-integration-spec.md), §1. **Status:** Accepted (owner, 2026-12-01: final technical approval of spec v1.4, with implementation directives recorded in spec §12.7). Written after the owner rejected the JSON-column departure from R9 (2026-12-01) and revised after the owner's answer to Q2 the same day (every scoring key and lineup position kept; excluded settings re-checked against downstream requirements): every Sleeper field is either **mapped** to a typed column or row, or **excluded** with a reason. No JSON, generic key-value or entity-attribute-value structure is used. The same discipline as the nflverse [data dictionary](ff-data-etl-storage-spec-data-dictionary.md).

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
2. **Relevance test.** A field is mapped when a requirement of this slice (PRD PI-R01–PI-R16), or an approved requirement of a feature that reads league data through this integration (Lineup management, Trades, Weekly review), uses it or depends on it. A field is never excluded to simplify the schema (owner, 2026-12-01). It is excluded only when no approved requirement depends on it and it is a duplicate or derivable value (R39), Sleeper bookkeeping, presentation, or personal data the app doesn't need (data minimization). A relevant field whose encoding Sleeper doesn't document is still mapped, stored as sent, and marked *meaning unverified*: no feature presents it as fact until fixtures confirm it (Lineup management's rule that flags fire on verified data only).
3. **Fields outside this list** (a key Sleeper adds later): not stored. The field's path (never its value) is logged as `platform.unmapped_field` with the endpoint, at most once per league, endpoint and day, so the mapping can be reviewed. Scoring keys and lineup positions are the exception: every one is kept as sent (§A4, §A5; [ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) as revised 2026-12-01; PRD PI-R04).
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

**40 mapped** to `fantasy_league` columns, **7 excluded**. Every key was checked against this slice's requirements and the approved Lineup management, Trades and Weekly review PRDs (2026-12-01). Numeric codes are stored as sent; the frontend labels only codes whose meaning is documented here. A boolean column accepts 0 or 1 only; any other value rejects the response (rule A0.4).

**Mapped: season frame and format**

| Key | Meaning | Column | Type | Depends on it |
|---|---|---|---|---|
| `type` | League format: 0 redraft, 1 keeper, 2 dynasty (*inferred*, from the nflverse ffscrapr package) | `league_type` | `TINYINT UNSIGNED` NULL | PI-R03 (format shown with each league); taxi rules apply to dynasty leagues |
| `best_ball` | 1 = best-ball league: the platform picks the scoring lineup | `is_best_ball` | `BOOLEAN` NULL | PI-R05 (stored starters are the platform's choice); Lineup management (no start/sit problems) |
| `start_week` | First scored week | `start_week` | `TINYINT UNSIGNED` NULL | Spec §5.5 (first week synchronized) |
| `last_scored_leg` | Last week with final scores | `last_scored_week` | `TINYINT UNSIGNED` NULL | Spec §5.5 (weeks marked final) |
| `league_average_match` | Teams also play the week's league average (*inferred*: 0 off, 1 on); a code, because only 0 is observed | `league_average_match` | `TINYINT UNSIGNED` NULL | PI-T04 (records that differ from head-to-head results); Weekly review (all-play, luck) |
| `playoff_week_start` | First playoff week | `playoff_week_start` | `TINYINT UNSIGNED` NULL | PI-T04 (regular-season and playoff matchups) |
| `playoff_teams` | Number of playoff teams | `playoff_teams` | `TINYINT UNSIGNED` NULL | PI-T04 (which teams play on in playoff weeks); Weekly review (place in the standings) |
| `playoff_type`, `playoff_round_type`, `playoff_seed_type` | Playoff format, round length and seeding codes (*meaning unverified*) | `playoff_type`, `playoff_round_type`, `playoff_seed_type` | `TINYINT UNSIGNED` NULL each | PI-T04 (a round may span more than one week, which changes how a playoff week's pairs are read); Weekly review (place) |

**Mapped: roster and lineup rules** (Lineup management: problem list, locked players, legal-action validation of "the league's actual rules" and "roster limits")

| Key | Meaning | Column | Type |
|---|---|---|---|
| `reserve_slots` | Injured-reserve slots per team | `reserve_slots` | `TINYINT UNSIGNED` NULL (also PI-R04, PI-R05) |
| `reserve_allow_out`, `reserve_allow_doubtful`, `reserve_allow_sus`, `reserve_allow_na`, `reserve_allow_dnr`, `reserve_allow_cov` | Whether a player with that status may use a reserve slot: out, doubtful, suspended, and three codes whose statuses are *inferred* (`na` not active, `dnr` did not report, `cov` COVID list) | `reserve_allows_out`, `reserve_allows_doubtful`, `reserve_allows_suspended`, `reserve_allows_na`, `reserve_allows_dnr`, `reserve_allows_covid` | `BOOLEAN` NULL each |
| `taxi_slots` | Taxi-squad slots per team | `taxi_slots` | `TINYINT UNSIGNED` NULL (also PI-R04, PI-R05) |
| `taxi_years` | Most seasons of experience a taxi player may have (*inferred*) | `taxi_years` | `TINYINT UNSIGNED` NULL |
| `taxi_allow_vets` | Whether veterans may be placed on the taxi squad | `taxi_allows_veterans` | `BOOLEAN` NULL |
| `taxi_deadline` | Week after which taxi moves are locked; 0 = none (*inferred*) | `taxi_deadline_week` | `TINYINT UNSIGNED` NULL |
| `bench_lock` | Whether bench players lock when their game starts | `bench_lock` | `BOOLEAN` NULL |
| `capacity_override` | *Meaning unverified*; by its name, an override of the roster capacity limit | `capacity_override` | `TINYINT UNSIGNED` NULL (a code, not a boolean, until verified) |

**Mapped: adds and waivers** (Lineup management: free-agent finder, waiver calendar "actual run schedule", legal-action validation of budget, priority and deadline)

| Key | Meaning | Column | Type |
|---|---|---|---|
| `disable_adds` | 1 = free-agent adds disabled | `adds_disabled` | `BOOLEAN` NULL (also ADR-0036) |
| `offseason_adds` | Whether adds are allowed in the offseason (a current-season league can be `pre_draft` or `complete`) | `offseason_adds_allowed` | `BOOLEAN` NULL |
| `waiver_type` | Waiver method code; 2 = bidding budget (FAAB) (*inferred*) | `waiver_type` | `TINYINT UNSIGNED` NULL |
| `waiver_budget` | Season bidding budget per team; with roster `waiver_budget_used` gives the remaining budget | `waiver_budget` | `MEDIUMINT UNSIGNED` NULL |
| `waiver_bid_min` | Minimum bid | `waiver_bid_min` | `MEDIUMINT UNSIGNED` NULL |
| `waiver_clear_days` | Days a dropped player stays on waivers | `waiver_clear_days` | `TINYINT UNSIGNED` NULL |
| `waiver_day_of_week` | Day waivers run (*meaning unverified*: day numbering not documented) | `waiver_day_of_week` | `TINYINT UNSIGNED` NULL |
| `daily_waivers` | Whether waivers run daily | `daily_waivers` | `BOOLEAN` NULL |
| `daily_waivers_hour` | Hour daily waivers run (*meaning unverified*: time zone not documented) | `daily_waivers_hour` | `TINYINT UNSIGNED` NULL |
| `daily_waivers_days` | Days daily waivers run, as a packed code (5461 in the capture; *encoding unverified*) | `daily_waivers_days_code` | `INT UNSIGNED` NULL. Stored as one value only until its encoding is verified; the Lineup management spec then decodes it into one row per day (R9) |
| `daily_waivers_last_ran` | When daily waivers last ran (15 in the capture; *meaning unverified*) | `daily_waivers_last_ran` | `SMALLINT UNSIGNED` NULL |

**Mapped: trades** (Trades PRD: verified deadline; proposal lifecycle including "awaiting league review" and "vetoed"; draft-pick trades, its open question)

| Key | Meaning | Column | Type |
|---|---|---|---|
| `trade_deadline` | Last week trades are allowed (*inferred*; large values mean no deadline) | `trade_deadline_week` | `TINYINT UNSIGNED` NULL |
| `disable_trades` | 1 = trades disabled | `trades_disabled` | `BOOLEAN` NULL |
| `trade_review_days` | Days an accepted trade waits for league review | `trade_review_days` | `TINYINT UNSIGNED` NULL |
| `veto_votes_needed` | Votes that veto a trade | `veto_votes_needed` | `TINYINT UNSIGNED` NULL |
| `veto_auto_poll` | Whether a veto poll opens automatically for each trade (*inferred*) | `veto_auto_poll` | `BOOLEAN` NULL |
| `pick_trading` | Whether draft picks may be traded | `pick_trading_allowed` | `BOOLEAN` NULL |

Validation for every mapped integer: whole number within the column's range (`TINYINT UNSIGNED` 0–255, `SMALLINT UNSIGNED` 0–65,535, `MEDIUMINT UNSIGNED` 0–16,777,215, `INT UNSIGNED` 0–4,294,967,295); weeks 0–22 where the column is a week.

**Excluded (7), each checked against the approved requirements**

| Key | Reason |
|---|---|
| `num_teams` | Duplicates top-level `total_rosters` (R39) |
| `leg` | The league's current week; duplicates `platform_nfl_state.leg` (R39) |
| `max_keepers`, `draft_rounds` | Keepers and drafts: no approved PRD has a keeper or draft requirement (drafts are out of scope, spec §0.2) |
| `veto_show_votes` | Whether Sleeper's own app shows who voted; no requirement shows or uses individual votes |
| `commissioner_direct_invite` | League administration; no requirement |
| `last_report` | *Meaning unverified*; by its name, Sleeper's weekly report marker. No requirement depends on it; re-checked at fixture verification |

## A4. League `scoring_settings`

An object whose keys are Sleeper stat codes and whose values are points per unit of that stat (`pass_yd: 0.04` = 0.04 points per passing yard). The key set varies by league: the capture shows 64 distinct keys across its leagues, all listed below.

| Decision | Transformation and validation |
|---|---|
| → one `fantasy_league_scoring_rule` row per key: `stat_key`, `points`. **Every key is kept**, including keys the app's scoring engine can't interpret ([ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) as revised; PRD PI-R04; owner, 2026-12-01) | Key `^[A-Za-z0-9_]{1,64}$` → `VARCHAR(64) ascii_bin`; value a finite number with at most 4 decimal places and absolute value below 100,000,000 → `DECIMAL(12,4)`; `null` → `NULL` (the key is kept; the rule has no value). Any other value rejects the response. A league's rules are replaced as a set after a validated response (ADR-0038) |

Each row is one rule: one attribute (points per unit) of one type and one meaning, identified by the stat it scores. It is a relation of rules, not a store of assorted attributes. The table is not restricted to a list of known codes (owner, 2026-12-01).

**Interpretation flag.** The app's scoring engine runs in the frontend (ADR-0007). It maps the stat codes it can interpret; every other rule (and a rule with no value) is flagged as **not applied**, shown with the league's scoring, and makes that league's calculated points **incomplete** until the engine learns the code (spec §8). The backend returns every rule and computes no flag, so the engine's list of supported codes lives in one place.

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
| → one `fantasy_league_position` row per element: `slot_index` (array position from 0), `slot_code` | Code `^[A-Za-z0-9_]{1,16}$`; at most 64 elements. Codes are stored as sent; unknown codes are kept (PI-R04). Starter `i` of a roster takes the code of the `i`-th non-`BN` position |

## A6. League `metadata` (C)

Keys seen: `auto_continue`, `continued`, `keeper_deadline`, `latest_league_winner_roster_id`, `division_<n>`, `division_<n>_avatar`, `trophy_loser`, `trophy_loser_background`, `trophy_loser_banner_text`, `trophy_winner`, `trophy_winner_background`, `trophy_winner_banner_text`. **All excluded**, each checked against the approved requirements:

| Keys | Reason |
|---|---|
| `trophy_*`, `division_<n>_avatar` | Decoration |
| `auto_continue`, `continued` | Sleeper's season rollover bookkeeping; past seasons are never imported |
| `latest_league_winner_roster_id` | A past season's winner; past seasons are never imported |
| `keeper_deadline` | Keepers: no approved requirement |
| `division_<n>` (division names) | No requirement groups standings by division, and the evidence holds no team-to-division assignment (no roster key in the docs or the capture), so names alone could place no team. Mapped together with the team assignment if a fixture shows it and a requirement needs it |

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
| `co_owners` | O | Co-managers | → `fantasy_team_co_owner` rows | Array of IDs, or `null` (none). **Absent** (key missing): not supplied; the stored co-owners stay (spec §2.3). Records the `co_owners` capability observation (spec §6.4) |
| `league_id` | D | The league | Not stored: must equal the requested league | ID rule |
| `starters` | D | Lineup in slot order | → `fantasy_roster_slot` rows, group `starter`, `slot_index` = array position | Array of IDs; `"0"` → empty slot (O); at most 64. Absent, or `null` outside `pre_draft` / `drafting`: not supplied (rows kept, `lists_supplied` 0) |
| `players` | D | Every rostered player | → bench rows: `players` minus starters, reserve and taxi, in `players` order | Array of IDs, at most 128. Absent, or `null` outside `pre_draft` / `drafting`: not supplied, never treated as empty (bench rows kept, `lists_supplied` 0, collection `INCOMPLETE`, spec §6.3) |
| `reserve` | D | Injured-reserve players | → rows, group `reserve` | Array or `null` (none). Absent: not supplied (rows kept, `lists_supplied` 0) |
| `taxi` | O | Taxi-squad players | → rows, group `taxi` | Array or `null` (none). Absent: not supplied (rows kept, `lists_supplied` 0; stored taxi players still in `players` stay taxi). Records the `taxi` capability observation |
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
| `starters` | D | Lineup in slot order | → `fantasy_matchup_slot` rows, group `starter` | Array of IDs; `"0"` → empty slot. Absent or `null`: not supplied; stored starter slots stay (spec §2.3; review R1) |
| `players` | D | Every player on the team that week | → bench rows: `players` minus starters | Array of IDs. Absent or `null`, or `starters` not supplied: the bench isn't derived and stored bench slots stay |
| `starters_points` | C | Points per starter, aligned with `starters` | → starter rows' `source_points` | Array of finite numbers, same length as `starters`; `null` element → `NULL`. Absent: not supplied; a stored value is kept, never overwritten with `NULL` (spec §2.3); a new row gets `NULL`. Records the `player_scores` capability observation |
| `players_points` | C | Points per player, keyed by player ID | → bench rows' `source_points` (and starters' when `starters_points` is absent) | Object of ID → finite number. Absent: as `starters_points` |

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

## A13. Live verification register (owner, 2026-12-01)

Every meaning or shape below rests on inference or the 2023 capture. Each is checked against recorded fixtures of real responses as the first step of live verification (task 10, PI-T11), once the owner records permission (D-018). Until then, no feature presents these as fact. Status changes only with fixture evidence; a disproved meaning is a spec change.

| # | Field | What is unverified | Status |
|---|---|---|---|
| 1 | `settings.type` | Codes 0 redraft, 1 keeper, 2 dynasty | Unverified |
| 2 | `settings.league_average_match` | 0 off, 1 on; other codes | Unverified |
| 3 | `settings.playoff_type`, `playoff_round_type`, `playoff_seed_type` | Every code's meaning | Unverified |
| 4 | `settings.reserve_allow_na`, `_dnr`, `_cov` | Which statuses `na`, `dnr`, `cov` are | Unverified |
| 5 | `settings.taxi_years`, `taxi_deadline` | Experience limit; deadline week, 0 = none | Unverified |
| 6 | `settings.capacity_override` | Meaning, and whether it is a boolean | Unverified |
| 7 | `settings.waiver_type` | Codes; 2 = bidding budget | Unverified |
| 8 | `settings.waiver_day_of_week` | Day numbering | Unverified |
| 9 | `settings.daily_waivers_hour` | Time zone | Unverified |
| 10 | `settings.daily_waivers_days` | Packed encoding (5461 in the capture) | Unverified |
| 11 | `settings.daily_waivers_last_ran` | Meaning and unit | Unverified |
| 12 | `settings.trade_deadline` | Week meaning; which values mean no deadline | Unverified |
| 13 | `settings.veto_auto_poll` | Meaning | Unverified |
| 14 | Every mapped `settings` boolean | Only 0 and 1 sent (a boolean column rejects anything else) | Unverified |
| 15 | `previous_league_id` `"0"` | Means none | Unverified |
| 16 | Roster `co_owners`, `taxi`; matchup `starters_points`, `players_points` | Presence, `null` versus absent, and shape (evidence O or C) | Unverified |
| 17 | Starter `"0"` | Marks an empty slot | Unverified |
| 18 | Roster `players` / `starters` `null` | Occurs only before or during the draft | Unverified |
| 19 | Excluded `settings.last_report` | Meaning; confirm no requirement needs it | Unverified |
| 20 | Settings, scoring and metadata key lists | Current key sets match the 2023 capture; new keys reported by `platform.unmapped_field` | Unverified |
| 21 | Matchup `points`, `custom_points`, `starters_points`, `players_points` | At most 2 decimals as sent (a floating-point artifact such as 98.34000000000002 would reject the week, since values are never rounded) | Unverified |
| 22 | `settings.trade_deadline`, `taxi_deadline` | Values above 22 (the inferred "no deadline" values): the approved week range 0–22 rejects them; confirm the range at fixture verification | Unverified |
