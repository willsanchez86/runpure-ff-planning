# Platform connections

**Brings every league from Sleeper, Yahoo and ESPN into one place, and tells you exactly what the app can and can't do in each one.**

**Last updated:** 2026-12-01 · PI-R03 and PI-T09 acceptance detail from the owner's decisions on the implementation's independent review: the user's teams come from active connections only; connection limits (5 active, one connect attempt a minute). Earlier the same day: PI-T02 acceptance detail: a roster list the platform didn't send is reported as incomplete and removes nothing (owner, at the final technical approval of the implementation spec). Earlier the same day: PI-R04 reworded at the owner's direction (Q2 of the implementation spec's technical review; ADR-0031 revised in place): every scoring key and lineup position kept as rows, uninterpretable scoring keys flagged, every other field mapped or explicitly excluded. Earlier the same day: the owner's Sleeper integration decisions incorporated: the first slice's scope (PI-06, approved 2026-11-29, refined 2026-12-01); requirements PI-R01–PI-R16 and acceptance tests PI-T01–PI-T11; storage by resource class ([ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md)); on-request refresh with per-resource freshness limits, which replace the uniform 15-minute target for this slice ([ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)); call safeguards ([ADR-0033](../design/decisions/ADR-0033-protect-platform-calls-with-short-timeouts-one-retry-a-per-platform-rate-limit-and-coalesced-requests.md)); disconnect keeps data (D-020, [ADR-0034](../design/decisions/ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md)); player mapping through `player_source` (D-021, [ADR-0035](../design/decisions/ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md)); ownership calculated in the frontend ([ADR-0036](../design/decisions/ADR-0036-calculate-player-ownership-and-unrostered-players-in-the-frontend.md)); the live game-day refresh deferred; provider permission (D-018) open, with live synchronization disabled until it is settled ([research, 2026-12-01](../research/sleeper-api-docs-and-terms-verification-2026-12-01.md)). Earlier 2026-11-18 · aligned to the Overview's capability-contract and verified-platform-action terms; open-question statuses updated from the [platform API research](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) and the [2026-11-18 open-decisions review](../design/reviews/2026-11-18-platform-integration-open-decisions.md). 2026-11-12 · reviewed against ADR-0008 (no change needed). 2026-11-09 · moved from the online PRD doc. Shared platform facts and terms: [Overview](00-overview.md).

*Reconciled 2026-11-27 with ADR-0006 and ADR-0008 as revised in place (no run lock; every table upserted; past seasons version-checked; quarterly reconciliation): no change needed here.*

## At a glance

|  |  |
| --- | --- |
| **Status** | **Design** — Sleeper slice: implementation spec drafted ([ff-platform-integration-spec](../specs/ff-platform-integration-spec.md)), awaiting the owner's technical approval; no code. Yahoo and ESPN: Requirements |
| **Tracker** | Epic E04 Fantasy Platform Integration · feature F08 Platform Connections · milestone M02 Viewing. Sleeper connector: task 2.1.05 (with 2.1.04, 2.1.08, 2.1.09, 2.1.10 and 2.1.14; see Build order) |
| **Serves** | Every league-based journey. No league feature works until this does |
| **Viewing data** | Viewing phase (after Phase 1). Platform order: Sleeper → Yahoo → ESPN |
| **Making changes** | Changes phase: Yahoo first, then Sleeper |
| **Depends on** | F01 [Data ETL & storage](infra-data-etl-and-storage.md) (the nflverse `player` and `team` tables and `player_source`); F03 application foundation (Firebase sign-in, GraphQL, the frontend shell) |
| **Biggest risk** | Sleeper's Terms of Use (updated 2026-11-17) require Sleeper's written consent for automated access ([research](../research/sleeper-api-docs-and-terms-verification-2026-12-01.md) §2). Live synchronization stays off until permission is established (PI-R16). Sleeper and ESPN changes rely on unofficial methods that can break without warning |

## The problem

Your leagues are split across three apps, each with its own sign-in and its own way of describing a league. Every other feature needs them in one place.

Each platform also allows different things. Without a layer that knows those limits, the app would either show out-of-date data or offer buttons that silently fail.

## What success looks like

| Goal | Target |
| --- | --- |
| All current-season leagues on all three platforms load | 100% in the first week of use |
| Data is fresh during live games | No more than 60 seconds old — **deferred** with the live game-day refresh (owner, 2026-12-01) |
| Data is fresh the rest of the week | No more than 15 minutes old — **replaced for the Sleeper slice** by the per-resource freshness limits below (owner, 2026-12-01, [ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)) |
| A broken connection is never shown as current data | Flagged within one refresh |
| Changes you make appear in each platform's own app | Every change checked against the platform afterwards |

*Targets: **Owner-approved** (original PRD, baselined 2026-11-09; the 15-minute and 60-second rows annotated 2026-12-01) · **Uncalibrated** — no formal measurements recorded; methods and observation windows are defined at calibration.*

**Freshness limits for the Sleeper slice** (owner, 2026-12-01). Checked when the data is requested; they don't promise that stored data stays fresh while nobody is looking.

| Resource | Limit |
| --- | --- |
| Current rosters and starters; current matchup scores | 5 minutes |
| Standings and recent transactions | 15 minutes |
| League discovery and team membership; league settings and scoring | 30 minutes |
| NFL season and week state; completed historical results | 24 hours |
| Earlier current-season transactions | Daily reconciliation |
| Full Sleeper player list | At most once a day, only when needed |

*Limits: **Owner-approved** (2026-12-01) · **Uncalibrated**.*

## Not doing

| Not doing | Why not |
| --- | --- |
| Other users or shared accounts in Phase 1 | Phase 1 has one user. The design still supports multiple users from the start, per the multi-user guardrail in the system design |
| Other platforms (CBS, NFL.com, Fleaflicker) | You don't play there. The design shouldn't rule them out later |
| Commissioner actions, like editing league settings | You act as a manager here; commissioner tools stay on each platform |
| Storing any password | Sleeper uses a username (and only later, for changes, a token), Yahoo its own login page, ESPN two browser cookies |
| Importing past seasons | Current season only. Seasons already collected are kept, separated by season; default views show the current season (owner, 2026-12-01, [ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md)) |
| Connecting leagues in Phase 1 | Phase 1 recreates Sleeper's screens with no leagues connected, so it needs no platform sign-ins. This page's work starts in a later phase |
| **In the Sleeper slice (F08, owner 2026-12-01):** Yahoo and ESPN connectors | Later slices, in platform order |
| Platform writes: lineup changes, waiver claims, trades | Read-only slice; writes stay in Should have soon after |
| Private pending claims and trade inboxes | Not exposed by Sleeper's public API; never inferred |
| Independent weekly roster or settings snapshots | Not a snapshot system; the platform's own past lineups and scores are kept where available ([ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md)) |
| Specialized live game-day synchronization | Deferred; no continuous polling ([ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)) |
| Projections, recommendations and analytics dashboards | Other PRDs ([Projections & rankings](feature-projections-and-rankings.md), [Lineup management](feature-lineup-management.md), [Weekly review](feature-weekly-review-and-analytics.md)) |
| New league-management screens | The slice delivers the backend and the frontend data contract; screens come with the league features |
| Raw response archives | Not kept ([ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md)) |

## User stories

**Everyday**

- As the owner, I want to connect Sleeper by typing my username, so my leagues appear without handing over a password.
- As the owner, I want every team's roster, lineup, matchup and standing in each of my leagues, so I can see the whole league, not only my team.
- As the owner, I want to sign in to Yahoo once on Yahoo's own page, so my leagues stay connected without weekly re-entry.
- As the owner, I want to paste my ESPN cookies once, so my private ESPN leagues load.
- As the owner, I want to see what the app can do in each league, so I know when I still need the platform's own app.
- As the owner, I want my lineup and roster changes to show up in each platform's own app, so this is the only place I need.

**When something goes wrong**

- As the owner, I want a clear warning when a connection breaks or a sign-in expires, so I never act on stale data.
- As the owner, I want a league where changes aren't possible to show as view-only, not disappear.
- As the owner, I want a disconnected league's data kept but clearly marked as not current, so I keep my season history.

## Must have for launch

| Requirement | Done when |
| --- | --- |
| **One shared data model** for leagues, teams, roster slots, players, matchups, transactions, scoring rules and what each league allows (the Overview's per-capability **capability contract**) | Every screen reads from this model only, never from a platform directly; each capability carries supported / unsupported / unknown / temporarily unavailable with its last verified time |
| **Sleeper: view data** using your username and Sleeper's official public API | Typing a username loads every current-season league with rosters, matchups and settings. The full player list is fetched at most once a day. Requests stay under Sleeper's limit of 1,000 a minute. Detailed by PI-R01–PI-R16 below |
| **Yahoo: view data** through Yahoo's official sign-in | After approving access on Yahoo's page, leagues load and stay connected without asking again |
| **ESPN: view data** using your two ESPN cookies | Valid cookies load your private leagues. Expired cookies show "Reconnect needed" on the league |
| **One record per real player** across all three platforms | A player on two platforms shows once, with both rosters listed. Unmatched players are listed, never dropped. Mapping is through `player_source` ([ADR-0035](../design/decisions/ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md)) |
| **Connection health** for each platform | Each shows its last successful update and a status: OK, Out of date, Broken or Reconnect needed. Out-of-date data is visibly marked |
| **Sign-ins held by the Express backend** ([ADR-0008](../design/decisions/ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md)), per user, where a platform needs one | Sign-ins are stored encrypted, with the key outside the database (system design §3, row 4), and never sent to the browser. Sleeper's read path needs none |

### Sleeper slice: scope (PI-06)

Approved by the owner 2026-11-29 (PI-06) and refined 2026-12-01. Read-only, current season, Sleeper only:

- Connect with a Sleeper username, stored as the stable user ID.
- Discover every current-season NFL league the user can see, and identify the user's own teams.
- League settings, custom scoring and roster configuration.
- Every team, manager, current roster and starting lineup.
- Ordinary matchups, scores and standings.
- Observed current-season transactions.
- The platform's own past matchup lineups and individual player scores, where available.
- Canonical player mapping; hybrid storage, caching and on-request retrieval; authenticated GraphQL access.
- Connection health, disconnect, reconnect and structured logging.

This slice does not complete F08 (three platforms) or the M02 Viewing milestone.

### Sleeper slice: requirements (PI-R)

*Owner-approved: drafted as elaborations of the approved F08 capabilities, incorporated with the owner's 2026-12-01 refinements. Task mapping is from the owner's capability tracker.*

| ID | Requirement | Done when | Tasks |
| --- | --- | --- | --- |
| PI-R01 | Separate, account-scoped platform connections; Sleeper first | Each connection belongs to one Runpure account and one platform; another account never sees it | 2.1.05 |
| PI-R02 | Firebase sign-in is separate from platform authorization; only documented, authorized access | Linking a Sleeper username never changes who is signed in to Runpure; only documented Sleeper endpoints are called | 2.1.05, 2.1.10 |
| PI-R03 | Discover current-season leagues, teams and managers; identify the user's teams | Every league from `/user/{id}/leagues/nfl/{season}` is listed with its teams and managers; the user's teams come from roster ownership (`owner_id`, co-owners where present) through the user's active connections only (a disconnected account no longer marks a team as theirs), never from `is_owner` (which means commissioner) | 2.1.05 |
| PI-R04 | Keep custom scoring, roster configuration and relevant rules, without invented defaults | Every scoring key and lineup position the platform sends is kept as sent, in normalized rows, never restricted to known codes; a scoring key the app's scoring engine can't interpret is kept and flagged, never dropped or defaulted. Every other platform field is mapped to a typed column or explicitly excluded with a reason (implementation spec Appendix A); every rule an approved requirement depends on is mapped; a value not sent stays empty, never defaulted | 2.1.04, 2.1.05 |
| PI-R05 | Complete current rosters: ordered starters, reserves, other players, empty and unrecognized slots | Each team's starters keep their slot order; empty slots stay empty; a league's rosters are replaced together in one transaction | 2.1.05 |
| PI-R06 | Matchups, source scores, results and standings, with source and derived values kept apart | Opponents are paired by `matchup_id`; platform totals are stored as source scores; a missing score is never shown as zero or final | 2.1.05 |
| PI-R07 | Observed transactions with their actual status, parties, assets and times, de-duplicated | Repeating a sync never duplicates a transaction; pending activity is never inferred | 2.1.04, 2.1.05 |
| PI-R08 | Existing canonical player mapping, unresolved IDs and defense verification | Every platform player ID maps through `player_source` or the team table, or is listed as unresolved with its original ID | 2.1.04, 2.1.05, 2.1.08 |
| PI-R09 | Platform-neutral normalized MySQL data with account boundaries, IDs, provenance and freshness | Every stored row carries its platform IDs, provenance and timestamps; account ownership is enforced in every query | 2.1.04 |
| PI-R10 | The approved refresh policy: freshness limits, failure behaviour and health | Freshness limits above; blocking refresh; last good data on failure; no continuous polling ([ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md), [ADR-0033](../design/decisions/ADR-0033-protect-platform-calls-with-short-timeouts-one-retry-a-per-platform-rate-limit-and-coalesced-requests.md)) | 2.1.05, 2.1.09 |
| PI-R11 | Authenticated, account-scoped access through GraphQL only | Every league field is reachable only through the GraphQL API, for the signed-in account, including nested fields | 2.1.04 |
| PI-R12 | Connect, disconnect and reconnect with the approved retention | Disconnect stops synchronization, keeps the data marked not current, and a late request can't reactivate it; reconnect resumes ([ADR-0034](../design/decisions/ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md)) | 2.1.05 |
| PI-R13 | Truthful capability states with verification times; write capabilities kept separate | Each capability is supported / unsupported / unknown / temporarily unavailable with its last verified time; every write capability is unsupported in this slice | 2.1.04, 2.1.09 |
| PI-R14 | Credentials protected where they exist; no unnecessary Sleeper token | No Sleeper token or password is requested or stored; no secret is logged or returned | 2.1.10 |
| PI-R15 | Missing, empty, unknown, unsupported, forbidden, stale and failed are distinct | The API returns a different, documented state for each; null is never used for "empty" or "zero" | 2.1.04, 2.1.08, 2.1.09 |
| PI-R16 | Platform authorization and permitted use established before live activation | Real-account synchronization stays disabled until the owner records that permission for access, storage, caching and retention is established. Building and testing with synthetic or authorized, sanitized fixtures continues meanwhile (D-018) | 2.1.14 |

**Health states** (each connection): OK · Out of date · Broken · Reconnect needed. **Capability states** (each capability): Supported · Unsupported · Unknown · Temporarily unavailable. Last successful synchronization is kept apart from last attempted synchronization.

**Approved policies this slice follows** (owner, 2026-12-01): storage by resource class ([ADR-0031](../design/decisions/ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md)); on-request blocking refresh, prioritized first import, daily history synchronization and transaction-driven roster invalidation ([ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)); call safeguards ([ADR-0033](../design/decisions/ADR-0033-protect-platform-calls-with-short-timeouts-one-retry-a-per-platform-rate-limit-and-coalesced-requests.md)); disconnect retention ([ADR-0034](../design/decisions/ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md)); player mapping ([ADR-0035](../design/decisions/ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md)); ownership calculated in the frontend ([ADR-0036](../design/decisions/ADR-0036-calculate-player-ownership-and-unrostered-players-in-the-frontend.md)). Scoring reuses nflverse stats and the app's existing scoring ([ADR-0007](../design/decisions/ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md)): the app derives each player's fantasy points under the league's imported scoring rules, and Sleeper's matchup totals stay source scores. No second scoring engine.

**Frontend data contract** (documented now; no new screens). The frontend asks for league data on sign-in or re-authentication, a browser refresh, page navigation, choosing a league, the tab regaining focus, and an explicit refresh. It never polls on a timer. Ownership and unrostered players are calculated in the frontend: eligible player population minus every player rostered by any team in the league, using a Set. The result is shown as complete only when the player list and every roster are complete with compatible identities. "Unrostered" doesn't mean "can be claimed now"; waiver eligibility, locks and free-agent screens are [Lineup management](feature-lineup-management.md) work (F09).

**Structured logging** (owner, 2026-12-01): GraphQL latency, Sleeper latency, cache hits and misses, synchronization duration and outcome, errors, timeouts and retries, through the existing logging. No metrics tables. The persistent monitoring target after deployment is in the [system design](../design/system-design.md) §11.

### Sleeper slice: acceptance tests (PI-T)

Each test runs against normal, malformed, empty, partial, unauthorized, rate-limited and failed response fixtures. Platform documentation is never acceptance evidence. Results are reported separately as implemented, fixture-verified, live-verified, accepted and deployed.

| ID | Verifies |
| --- | --- |
| PI-T01 | Account connection, league discovery, own-team identification and account isolation; leagues no longer discovered keep retained access but are no longer synchronized; several connections report discovery separately, including partial failure; a league first imported by two connections at once is stored once |
| PI-T02 | Every team's manager, roster, starters, reserves and empty slots; removed co-owners and departed members no longer attached to teams; roster collection completeness reported separately from identity coverage and freshness; a roster list the platform didn't send is reported as incomplete, never as empty, and removes nothing; a dropped player or removed co-owner leaves the stored roster in the same transaction as the refresh, and a failed or malformed response removes nothing |
| PI-T03 | Custom scoring and roster configuration kept; each mapped Sleeper field is stored as sent, typed and never defaulted, and each excluded field is not stored (spec Appendix A) |
| PI-T04 | Matchup pairing, source scores, results and standings; missing scores never zero; corrections to already-finalized results picked up by the daily synchronization |
| PI-T05 | Observed transactions kept and de-duplicated across repeated synchronization; an identical repeat sync changes no row and no row timestamp; a sync never removes a transaction |
| PI-T06 | Canonical mappings, unresolved IDs, conflicts and defense aliases |
| PI-T07 | The normalized GraphQL contract, capability states, verification times and account isolation (queries, nested fields, mutations); each resource reports its own freshness (rosters and standings separately); undocumented fields stay Unknown until observed |
| PI-T08 | Sign-in and credential protection where they apply; no unnecessary Sleeper credential |
| PI-T09 | Freshness limits, blocking refresh, timeout and retry, rate limits, partial responses and fallback to stale data; forbidden, rejected, unavailable and stale reported distinctly; an account can hold at most 5 active connections and make one connect attempt a minute, and a refused attempt makes no platform call |
| PI-T10 | Disconnect stops synchronization; data is kept; reconnect works; an in-flight refresh can't reactivate a disconnected connection |
| PI-T11 | Documented permission for access, storage, caching and retention before live activation |

*Verification details added 2026-12-01 from the owner-directed technical review of the [implementation spec](../specs/ff-platform-integration-spec.md) §12, and from the owner's decisions of the same day on that review (ADR-0038; no R9 or R32 exceptions; spec §12.4); they make the approved requirements testable and add no scope.*

Also verified: concurrency safeguards, atomic roster replacement, relational integrity and schema conventions (the extended schema check), transaction-driven invalidation, prioritized import, storage separated by season, and structured logging. Cross-platform acceptance for Yahoo and ESPN is kept for their slices.

## Should have soon after

| Requirement | Done when |
| --- | --- |
| **Disconnect and delete** — a choice between disconnect-and-keep and disconnect-and-delete. **Required before deployment to live users** (owner, 2026-12-01, [ADR-0034](../design/decisions/ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md)) | Deleting removes the user's connection and the league data no other account relies on; shared NFL data is untouched |
| **Yahoo: make changes** (set lineup, add and drop players) | Follows the Overview's **verified platform action** states: after you confirm, the app sends the change, re-reads the roster from Yahoo, and shows success only on a matching read-back; ambiguous outcomes stay visibly unresolved and are never retried automatically |
| **Sleeper: make changes** using a pasted Sleeper sign-in token, behind an "Allow changes" switch | Every change shows a confirmation listing exactly what will change |
| **Change history** | Every attempted change is logged with time, league, what changed and whether it worked |

## Later

| Idea | Why it's parked |
| --- | --- |
| Live game-day refresh: during game windows, poll each connected league's live matchups and scores on all three platforms; set lock status from kickoff times; refresh game-day player status. Moved here from Data ETL & storage; target: live values no more than 60 seconds old | Deferred by the owner, 2026-12-01: no specialized game-day polling in the Sleeper slice ([ADR-0032](../design/decisions/ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)). Was a Must-have |
| ESPN: make changes | No reliable method known yet |
| More platforms | Only if you join leagues elsewhere |
| Instant updates instead of checking every 60 seconds | Only where a platform offers it |
| Importing past seasons | Not approved; seasons already collected are kept |
| Weekly team and league-settings snapshots (the Overview's historical-snapshots term) | Not part of this slice; scheduled with [Lineup management](feature-lineup-management.md) |

## How we'll measure it

| Measure | When it shows | Target |
| --- | --- | --- |
| Leagues connected | First week | All of them |
| Times out-of-date data was shown without a warning | Ongoing | Zero |
| Weeks with a connection broken for over 24 hours | Across the season | Fewer than 2 |
| Confirmed changes that matched the platform afterwards | Across the season | All of them |

*Targets: **Owner-approved** (original PRD, baselined 2026-11-09) · **Uncalibrated** — no formal measurements recorded; methods and observation windows are defined at calibration.*

## Open questions

| Question | Blocks building? | Who answers | Status |
| --- | --- | --- | --- |
| **Sleeper permission (D-018).** Do Sleeper's terms permit automated reads, storage, caching, display and retention for this app? The Terms of Use updated 2026-11-17 require "the express written consent of Sleeper" for automated access and for third-party retrieval on a user's behalf, with no carve-out for the documented API ([research, 2026-12-01](../research/sleeper-api-docs-and-terms-verification-2026-12-01.md) §2, §4). Owner, 2026-12-01: build against the public API with fixtures; the owner is pursuing Sleeper's approval separately | No for building with fixtures; **yes for live activation** (PI-R16) | You | Open — owner pursuing approval; live synchronization disabled |
| Do Sleeper's and ESPN's terms of service allow automated use of their private systems and your cookies? Read before building any way to make changes. Moved from Data ETL & storage (Q2). Terms read 2026-11-18 ([research](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §1.3, §3.4): Sleeper writes against ToS §9.2; ESPN automation prohibited on its face, no observed enforcement. The risk acceptance is now the open decision: [review](../design/reviews/2026-11-18-platform-integration-open-decisions.md) OD1/OD2, decision log 11 and 15 | Yes, answer first (for writes and ESPN) | You | Researched; decision open |
| When to file Yahoo's access application (D-019) — mandatory since mid-2026; new apps get read scope only, and only legacy write-scope credentials restore the official Yahoo write path ([research](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §2.1). Human-reviewed, no SLA | Yes, for Yahoo work | You | Open (decision log 12) |
| What happens on disconnect (D-020)? | No | You | Decided by the owner 2026-12-01 ([ADR-0034](../design/decisions/ADR-0034-on-disconnect-stop-synchronizing-and-keep-the-imported-data.md)): stop, mark inactive, keep the data, never shown as current; a keep-or-delete choice before deployment to live users |
| Which shared player-ID list is current and covers all three platforms (D-021)? Since 2026-11-25 the ETL stores provider IDs in `player_source` | Yes, answer first | You | Decided by the owner 2026-12-01 ([ADR-0035](../design/decisions/ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md)): `player_source` is the crosswalk |
| Does Yahoo's official API allow lineup changes for football leagues, or only adding and dropping players? Answered 2026-11-18: lineup changes are documented and football-confirmed, plus add/drop, FAAB claims, edit/cancel claims and full trade actions — but the write scope is not grantable to new apps ([research](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §2.4, §2.1) | No, answer during build | Engineering | Answered |
| How long do ESPN cookies last before you have to paste them again? Moved from Data ETL & storage (Q3). Answered 2026-11-18: months but revocable at any time, no official number; "sign out everywhere" invalidates them — design the 401 → re-paste flow ([research](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §3.1) | No, answer during build | Engineering | Answered |
| Where will the backend that holds sign-ins run: your own computer or a small hosted server? Answered: it's the Express backend ([ADR-0008](../design/decisions/ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md)); its host is a deployment-phase decision | No, answer during build | You | Answered |
| What are Yahoo's API rate limits, and does it expose waiver type, budget remaining and priority? Moved from Data ETL & storage (Q4). Answered 2026-11-18: no official numbers; ~1 request/second with caching is safe; waiver settings, your own pending claims and FAAB balance are exposed ([research](../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §2.3, §2.5) | Yes, answer first | Engineering | Answered |
| Where do late inactives come from on game day? Blocks the live game-day refresh, now deferred. Moved from Data ETL & storage (Q5). Candidates, none verified as timely: per-league roster reads, ESPN player news and live views, Sleeper's undocumented stats host | Not for the Sleeper slice | Engineering | Open (probe list; deferred with the live tier) |
| Does the live game-day refresh run inside the always-on Express backend ([ADR-0008](../design/decisions/ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md)) or in a separate worker? Moved from Data ETL & storage (Q6). [Review](../design/reviews/2026-11-18-platform-integration-open-decisions.md) OD3 | Not for the Sleeper slice | You | Open (decision log 13; deferred with the live tier, owner 2026-12-01) |
| How complete are Sleeper's IDs compared with nflverse's ID table? Moved from Data ETL & storage (Q7) | No | Engineering | Researched: the owner-accepted 2026-11-29 audit found Sleeper IDs for 528 of 539 active roster-linked QB/RB/WR/TE/K players (98.0%), no duplicates, and 36 team abbreviations for 32 franchises ([ADR-0035](../design/decisions/ADR-0035-map-platform-player-ids-to-canonical-players-through-player-source.md)). The remaining checks (D-028) are implementation verification under PI-T06 |

Moved here from Data ETL & storage (2026-11-08): league data from all three platforms, the live game-day refresh and connection health. That also answers who turns the three platforms' league data into one shared league model: this page's work, in the Express backend.

## Build order

1. **Sleeper: view data** (F08 slice, task 2.1.05), in the order of the [implementation spec](../specs/ff-platform-integration-spec.md): shared normalized model (2.1.04) → player identity mapping (2.1.08) → Sleeper connector and import (2.1.05) → refresh, synchronization and health (2.1.09) → backend authentication and authorization boundaries (2.1.10) → verification and reconciliation (2.1.14). Live activation waits for PI-R16
2. Yahoo: view data
3. ESPN: view data
4. Yahoo: make changes. Test during the regular season, when a failed change costs less than in the playoffs
5. Sleeper: make changes
