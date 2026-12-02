# Sleeper API docs and terms: verification for the read-only integration

**Date:** 2026-12-01 · **Author:** Claude (research), for William Sanchez
**Status:** Final (research). Decides nothing. Evidence for the provider-permission question (tracker D-018; Platform connections PRD requirement PI-R16 and acceptance test PI-T11). Updates [`platform-apis-sleeper-yahoo-espn-research-2026-11-18.md`](platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §1 for the read path; that note stays as written.
**Method:** the three pages below were fetched on 2026-12-01 through a web-fetch tool, which passes page text through a model. Quotes are as the tool returned them, kept short. They were not checked against the raw HTML. Characters 119,769–139,923 of the Terms (end of §15.4, start of §16) were not read word for word. None of this is legal advice.

| Page | Last updated (as shown) |
| --- | --- |
| [docs.sleeper.com](https://docs.sleeper.com/) | No date shown |
| [General Terms of Use](https://support.sleeper.com/en/articles/5486620-general-terms-of-use) | "November 17, 2026" |
| [Privacy Notice](https://support.sleeper.com/en/articles/5486618-privacy-notice) | "June 8, 2026" |

## 1. API documentation (docs.sleeper.com)

**Use and access**
- "The Sleeper API is a read-only HTTP API that is free to use for **non-commercial purposes**". Commercial use requires contacting Sleeper for a license.
- "No API Token is necessary, as you cannot modify contents via this API." The API performs no authentication.
- Rate: "stay under 1000 API calls per minute, otherwise, you risk being IP-blocked." HTTP 429 is listed as an error.
- `user_id` is the stable key: "the `username` of a user can change over time, so if you are storing information, you'll want to hold onto the user_id."
- Players map (`/players/nfl`, ~5 MB): "intended only to be used once per day at most"; "save this information on your own servers".
- Attribution is requested for trending data only. Storage, caching and retention of league data are not addressed.

**Documented response fields (examples, not formal schemas)**

| Endpoint | Documented fields |
| --- | --- |
| `GET /user/{username}` and `/user/{user_id}` | `username`, `user_id`, `display_name`, `avatar` |
| `GET /user/{user_id}/leagues/nfl/{season}` and `GET /league/{league_id}` | `league_id`, `name`, `season`, `season_type`, `status` (`pre_draft`, `drafting`, `in_season`, `complete`), `sport`, `settings`, `scoring_settings`, `roster_positions`, `previous_league_id`, `total_rosters`, `draft_id`, `avatar` |
| `GET /league/{league_id}/users` | `user_id`, `username`, `display_name`, `avatar`, `metadata` (`team_name`), `is_owner` ("is commissioner (there can be multiple commissioners)") |
| `GET /league/{league_id}/rosters` | `roster_id`, `owner_id`, `league_id`, `players`, `starters`, `reserve`, `settings` (`wins`, `losses`, `ties`, `fpts`, `fpts_decimal`, `fpts_against`, `fpts_against_decimal`, `waiver_position`, `waiver_budget_used`, `total_moves`) |
| `GET /league/{league_id}/matchups/{week}` | `roster_id`, `matchup_id`, `points`, `custom_points`, `starters`, `players` |
| `GET /league/{league_id}/transactions/{round}` (round = week) | `transaction_id`, `type` (`trade`, `free_agent`, `waiver`), `status` (only `complete` shown), `roster_ids`, `adds`, `drops`, `draft_picks`, `waiver_budget`, `settings.waiver_bid`, `metadata`, `leg`, `creator`, `consenter_ids`, `created`, `status_updated` |
| `GET /state/nfl` | `season`, `season_type`, `week`, `leg`, `display_week`, `previous_season`, `season_start_date`, `league_season`, `league_create_season` |
| `GET /players/nfl` | `player_id`, `position`, `fantasy_positions`, `team`, `status`, `injury_status`, `espn_id`, `yahoo_id`, `sportradar_id`, `stats_id`, `rotowire_id`, `fantasy_data_id`, and more |

**Not in the documentation (community-observed, 2026-11-18 research §1.4; verify against fixtures):** roster `co_owners` and `taxi`; matchup `starters_points` and `players_points`; `gsis_id` on players; empty starter slots as `"0"`; status values other than `complete`. Team defenses appear as team abbreviations in `players`/`starters` (for example `"DET"`), with no explanatory text. The losers-bracket request line is misspelled ("loses_bracket").

## 2. General Terms of Use (updated 2026-11-17)

| Section | Text (short quotes) |
| --- | --- |
| §9.2 License | "a limited, personal, revocable, non-transferable and non-exclusive right and license to access and use the Services" … "for your personal and non-commercial use, as the Services were intended to be used." |
| §9.2 Approved Integration | Connecting an account to an "Approved Integration Partner" "is a permitted use". A partner is defined in §2.9 as a product with "a separate written agreement with Sleeper … (or otherwise been approved by Sleeper)" |
| §11.1 Scraping | "Crawl or scrape the Services in any way, shape, or form, for any purpose whatsoever," … "without the express written consent of Sleeper" |
| §11.1 Automated access | "Access, query, extract, or receive any data or content from the Services through any automated means, bot, script, spider, robot, and/or other technology" … "without the express written consent of Sleeper" |
| §11.1 Third parties | Do not "authorize, enable, or permit any third-party (including any application, platform, service, or tool not developed or expressly authorized by Sleeper)" "to access, connect to, log into, or retrieve data from your account or the Services on your behalf" without written consent |
| §11.1 Stored or displayed data | Do not connect an account to a third-party product "that accesses, syncs, retrieves, aggregates, stores, or displays data from the Services" "for that third-party's commercial or business purposes" without written consent |
| §11.1 Commercial | Do not "Use our Services for any commercial or business purpose or for the benefit of any third-party" |
| §11.3 | "No third-party is authorized to access, use, scrape, crawl, query, or retrieve any data or content from the Services" "except pursuant to a separate written agreement executed by Sleeper" "or other approval given by Sleeper, expressly authorizing that access." |
| §11.2 | Possible consequences include "suspend or terminate your account" |

Sections 9 to 11 do not mention the API, developer tools, or docs.sleeper.com. No clause exempts the documented API. The Terms do not address storing, caching or retaining copies of league data.

## 3. Privacy Notice (updated 2026-06-08)

- League information ("league memberships, roster compositions, matchup results, transaction/trade histories … waiver activity") is collected as "Services engagement information" (§1).
- Username, display name, avatar, team name and league participation "may be included in data that other users share or make accessible … including when other users in your league link their accounts to third-party platforms" (§3).
- Retention (§11) covers Sleeper and platforms linked through Sleeper. It does not cover an unaffiliated reader of the public API.

## 4. What this means for the open question (facts, not a decision)

- **The docs say:** reads are free for non-commercial use, need no token, must stay under 1,000 calls a minute, and the players map should be stored and fetched at most daily.
- **The Terms say:** automated access to "data or content from the Services" needs Sleeper's express written consent (§11.1, §11.3). An app not "expressly authorized by Sleeper" must not retrieve data on a user's behalf.
- **The documents do not say:** whether the API docs count as Sleeper's "approval … expressly authorizing that access", whether "Services" includes the documented API, or whether storing, caching or retaining league data is allowed.
- The 2026-11-18 research read the earlier Terms as allowing official reads for personal, non-commercial use. The 2026-11-17 Terms, read word for word here, are stricter. That earlier reading no longer holds without Sleeper's consent or an owner risk decision.
- Ways to close the question (for the owner): ask Sleeper for written consent covering automated reads, storage, caching and retention (the docs name a contact address for licensing questions); or make and record an explicit decision about the risk. Until then, D-018 says real-account synchronization stays disabled.
- **Owner direction, 2026-12-01 (recorded after this research):** the integration is still built on Sleeper's public API; the owner is working through Sleeper's approval path separately. Live synchronization stays disabled until the owner records the outcome.
