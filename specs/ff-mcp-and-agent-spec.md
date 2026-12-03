# Implementation Spec — MCP Server and Agent

**The four GraphQL reads, the seven-tool MCP server, the agent and its traces (E09.5, E09.6, E09.7), and what E09 needs from deployment (E09.9).**

**Date:** 2026-12-03 · **Version:** v1.1 · **Status:** Direction and implementation contract approved (owner, 2026-12-02). Limits marked *provisional* and the points in §0.3 are confirmed in Phase 3. Built in part, not merged; the Phase 3 exit is open (§11).
**Implements:** [`prds/feature-watch-list-and-ai-access.md`](../prds/feature-watch-list-and-ai-access.md) WA-04 to WA-09, WA-12, WA-14.
**Companions:** [watch list](ff-watch-list-spec.md), [access control](ff-mcp-access-control-spec.md), [evaluation](ff-agent-evaluation-spec.md).
**Code inspected:** backend `7522d79` (2026-12-02).

**Contents:** 0 Decisions · 1 Repository · 2 GraphQL reads · 3 Registered operations · 4 MCP server · 5 Local identity · 6 Agent · 7 Traces · 8 Tests · 9 Deployment requirements · 10 Build order · 11 Build record

## 0. Decisions

### 0.1 Owner decisions

| Source | What it means here |
|---|---|
| [ADR-0044](../design/decisions/ADR-0044-build-the-mcp-server-and-agent-in-a-separate-python-repository-over-graphql.md) (D4–D10, D24, D30) | Python, `runpure-ff-ai-mcp`, GraphQL only, SDK 2.x, HTTP, seven tools, hand-written loop |
| D15, D29, O13 | Approval once per request, over all proposed writes, enforced by the agent in code (§6) |
| [ADR-0047](../design/decisions/ADR-0047-record-agent-traces-with-opentelemetry-in-local-files.md) (D18, D19, D21, D25, D34) | Traces (§7) |
| D27; owner, 2026-12-02 | A local test account, with normal ownership checks, never the owner's list (§5) |
| Owner, 2026-12-02 | Injury changes week to week from stored data; depth charts from dated records; missing data is never "no change" (§2.4, §2.5) |
| [ADR-0007](../design/decisions/ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md) | No fantasy points from the backend or the tools |
| D33, D23 | E08 deploys; hosting is free (§9) |

### 0.2 Details approved by the owner (2026-12-02)

Proposed by Claude and approved: the tool names as listed, all argument shapes, the GraphQL contracts in §2, the registered-operations file (§3), the local identity mechanism (§5), the state machine (§6), file layouts, and every limit marked *provisional* (O5).

Routine details may be refined from implementation evidence, with this spec updated in the same change. A material change to scope, architecture or acceptance needs the owner. Use the simplest implementation that meets the requirements.

Open and not settled here: O5 final limits, O7 model, O9 production traces.

### 0.3 To validate during Phase 3, with evidence (owner, 2026-12-02)

| Point | Section |
|---|---|
| The local identity is the simplest safe way to keep account ownership, never uses the owner's account, can't be enabled in production, and comes out cleanly in Phase 6 | §5 |
| Injury and depth-chart results tell missing data, incomplete coverage and real changes apart | §2.4, §2.5 |
| Tool results stay bounded, including for a long watch list | §4.1 |
| Indexes and query performance are justified by measurement | §2 |
| Provisional tool, request and run limits are suitable | §4.3, §6.3 |
| Traces hold enough cleaned information to understand a run when labeling it | §7 |

## 1. Repository

`runpure-ff-ai-mcp`, created in Phase 3 from the code-repo kit.

| Module | Holds | Must not |
|---|---|---|
| `graphql_client` | Typed calls by operation hash; timeouts; error mapping | Build query text at run time |
| `mcp_server` | Seven tools; token checks (Phase 6); limits; request log | Import the agent, a model client or a database driver |
| `agent` | Loop, approval, run limits, command-line interface | Reach GraphQL except through MCP |
| `tracing` | OpenTelemetry setup, safe attributes, file exporter | Record headers or credentials |
| `evaluation` | Added in Phases 4–5 ([evaluation spec](ff-agent-evaluation-spec.md)) | — |
| `notebooks` | Trace reading and labeling | Hold raw traces in Git |

Python with locked dependencies, formatter/linter, type checker, tests and a dependency audit in CI; the tools are chosen when the repository is created. No secrets in the repository; `.env.example` has names only. **The repository is public, so raw traces, real identifiers and unapproved artifacts are excluded from the first commit.**

## 2. GraphQL reads (backend)

Four additions (D30), in the existing layers. Common rules: every value is a bound parameter; enum arguments map to a fixed list of SQL columns, never to text in SQL; limits are enforced by the server; authentication as for every operation.

### 2.1 Which player and team

Public IDs as in the [watch-list spec](ff-watch-list-spec.md) §3.3. IDs that don't exist are returned in `unknownIds`, not silently dropped.

### 2.2 `searchPlayers`

```graphql
searchPlayers(name: String, team: String, position: PlayerPosition, limit: Int = 20): PlayerSearchResult!
enum PlayerPosition { QB RB WR TE K DEF }
type PlayerSearchResult { items: [Player!]! truncated: Boolean! }
```

- At least one of `name`, `team`, `position`, else `BAD_INPUT`. `name` 2–64 characters; `limit` 1–50.
- Population: the current season's explorer list (existing `findSeasonPlayers` rule), plus team defenses.
- Name: partial, ignoring case and accents; `%`, `_` and `\` are escaped. Team: exact code.
- Order: exact name match, then name, then ID. `truncated` is true when more rows exist.
- `Player` is the existing type.

### 2.3 `playerStats`

```graphql
playerStats(input: PlayerStatsInput!): PlayerStatsResult!
input PlayerStatsInput {
  season: Int               # default: current
  fromWeek: Int  toWeek: Int  # both or neither, 1–18
  lastWeeks: Int            # 1–18; not together with fromWeek/toWeek
  playerIds: [ID!]          # up to 50
  positions: [PlayerPosition!]
  metrics: [StatMetric!]!   # 1–12, one family
  groupBy: StatGroup!       # WEEK or TOTAL
  sortBy: StatMetric        # must be in metrics; required without playerIds
  direction: SortDirection = DESC
  limit: Int = 10           # 1–50
}
type PlayerStatsResult {
  season: Int!  fromWeek: Int!  toWeek: Int!   # the weeks actually used
  lastWeekComplete: Boolean!                    # every game of toWeek is final
  rows: [PlayerStatRow!]!  truncated: Boolean!  unknownIds: [ID!]!
}
type PlayerStatRow {
  playerId: ID!  name: String!  position: String!  team: String
  week: Int              # null for TOTAL
  weeksPlayed: Int!      # weeks with a stat row in range
  values: [StatValue!]!
}
type StatValue { metric: StatMetric!  value: Float }
```

- **Metrics are countable stats only**, so a total always means something. Offense: targets, receptions, receiving yards and TDs, carries, rushing yards and TDs, completions, attempts, passing yards and TDs, interceptions thrown, sacks taken, fumbles, fumbles lost. Kicking: field goals made, missed and 50+, extra points made. Team defense: sacks, interceptions, fumble recoveries, TDs, safeties, points allowed, yards allowed. No shares, percentages or fantasy points.
- **Family:** all metrics come from one family; positions must fit it, else `BAD_INPUT`.
- **Regular season only**, as `statLines` is.
- **Weeks:** `lastWeeks: N` means the N most recent weeks of the season that have loaded stat rows; fewer if fewer exist. The result reports the range used, so a half-loaded week is visible through `lastWeekComplete`. With no week argument: every loaded week.
- **`TOTAL`** adds each player's values over the range **before** sorting and limiting. "The five receivers with the most targets over the last four weeks" is `positions: [WR], metrics: [TARGETS], groupBy: TOTAL, sortBy: TARGETS, lastWeeks: 4, limit: 5`.
- **Nulls:** a metric is null only when every week in range is null; nulls sort last in either direction.
- **Ties:** name, then ID. **Team:** the team of the latest week in range.
- A player with no row in range is absent, not zero.

### 2.4 `injuryHistory`

Compares stored weekly injury reports. **What the data holds:** one row per player, team and game week (the latest report wins, so changes inside a week aren't kept), regular and postseason, 2022 on. Files since 2025 carry no report date. Every week is therefore placed by **its game date**, not by when the report was filed.

```graphql
injuryHistory(playerIds: [ID!]!, since: String!, changesOnly: Boolean = false): HistoryInjuryResult!
enum InjuryListing { LISTED NOT_LISTED NO_REPORT }
enum Comparison { CHANGED SAME NOT_COMPARABLE }
type InjuryWeek {
  season: Int!  week: Int!  gameType: String!  gameDate: String  team: String!  teamInferred: Boolean!
  listing: InjuryListing!
  gameStatus: String  practiceStatus: String  primaryInjury: String
  comparison: Comparison!  previous: InjurySnapshot
}
```

- `since` is a date (`YYYY-MM-DD`), at most 365 days ago and not in the future. 1–50 player IDs.
- **Weeks returned:** the player's team's game weeks with a game date on or after `since` whose report has been loaded or whose game date has passed. A bye week has no row.
- **`LISTED`**: he is on his team's report. **`NOT_LISTED`**: his team has a report for that week and he isn't on it. **`NO_REPORT`**: no report for his team that week is stored, so his status is unknown. `NO_REPORT` is never treated as healthy or unchanged.
- **Comparison:** against the team's previous game week **in the same season** that has a report. `CHANGED` when listing, game status or practice status differs. `NOT_COMPARABLE` for the first such week of a season, for `NO_REPORT`, and when a game week in between has no report, because a change could have happened there. Seasons are never compared with each other.
- **Team for the week:** the report's team if listed; else the team on his stat row that week; else his team in the nearest earlier of those; else his current team. The last two set `teamInferred`.
- `changesOnly` returns `CHANGED` and `NOT_COMPARABLE` weeks, so unknowns are never filtered away.
- `coverage` per player: first and last week considered, and the latest loaded report week for his team.

### 2.5 `depthChartHistory`

Uses dated depth-chart snapshots: roughly daily, from 2026-03-22; every season kept ([ADR-0013](../design/decisions/ADR-0013-keep-play-by-play-and-depth-charts-for-the-current-season-only.md)).

```graphql
depthChartHistory(playerIds: [ID!]!, since: String!): HistoryDepthResult!
type DepthChange {
  observedAt: String!  previousObservedAt: String!   # the change happened between these
  before: [DepthSlot!]!  after: [DepthSlot!]!        # empty = not on the chart
}
type DepthSlot { team: String!  formation: String!  position: String!  slot: Int!  rank: Int! }
```

- Returns a baseline (the latest snapshot on or before `since`, or the first one held) and each snapshot where the player's set of slots differs from the previous snapshot **of his team**. The database compares snapshots, so the thousands of unchanged rows are not sent.
- Absent means absent from a snapshot that **includes his team**. A day with no snapshot for the team isn't evidence of anything.
- A change of team appears as slots on the new team.
- `coverage`: first and last snapshot used. If `since` is before the first snapshot, `coverage.startsAfterSince` is true. Rows with no player ID can't be matched (3.2% in the 2026 profile); `coverage.unmatchedRows` counts them for his team.
- An index on `depth_chart (gsis_id, dt)` is added if the measured query plan needs it.

### 2.6 Team defenses

`injuryHistory` and `depthChartHistory` return team-defense IDs in `notCovered`: no such data exists for them.

### 2.7 Reference reads for evaluation

Injury and depth-chart history have no existing unfiltered read, so the expected answers need an independent path (D17, D30). Two plain paged reads, `injuryReports(season, after, limit)` and `depthChartRows(season, team, after, limit)`, return stored rows as they are, with their own model code. They are **not** MCP tools, share no code with §2.4 or §2.5, and their operations load only when `EVALUATION_OPERATIONS=true`. Players and stats use the existing `players` and `statLines`.

## 3. Registered operations

- The Python repository keeps its operations as `.graphql` files. A build step writes a manifest, hash to document, copied to the backend as `persisted/mcp.json` in the same change set, like the frontend's file. `persisted/evaluation/*.graphql` holds §2.7. The backend deploys first.
- The store records which client each operation belongs to. From Phase 6, a token obtained by exchange may run only `mcp.json` operations ([access-control spec](ff-mcp-access-control-spec.md) §5).

## 4. MCP server

### 4.1 Tools

| Tool | Arguments | Backend | Annotations |
|---|---|---|---|
| `find_players` | `name?`, `team?`, `position?`, `limit` 1–50 | `searchPlayers` | read-only |
| `player_stats` | as §2.3 | `playerStats` | read-only |
| `get_watch_list` | none | `watchList` | read-only |
| `watch_list_changes` | `since?` (default 14 days ago) | `watchList`, `injuryHistory` (`changesOnly`), `depthChartHistory` | read-only |
| `add_to_watch_list` | `player_ids` 1–50 | `addToWatchList` | not read-only, not destructive, idempotent |
| `remove_from_watch_list` | `player_ids` 1–50 | `removeFromWatchList` | destructive, idempotent |
| `clear_watch_list` | none | `clearWatchList` | destructive, idempotent |

All tools: `openWorldHint: false`. These are the exact names; no other tool is exposed.

- Descriptions of the write tools state the approval guidance: ask before removing, clearing, or changing more than one entry. **Annotations and descriptions inform clients; they don't enforce anything.**
- `watch_list_changes` handles a list longer than 50 by calling in batches, and returns `injury`, `depth_chart`, `not_covered` and `coverage` as received. It adds no interpretation, news or prediction. The combined result has a maximum size (*provisional*, set in Phase 3); a result that is cut says so and names the players left out.
- Inputs and results are typed and checked. Results are bounded by the backend's limits.

### 4.2 Errors

| Cause | Tool result |
|---|---|
| Bad arguments | Error naming the argument; GraphQL not called |
| GraphQL errors, including inside HTTP 200 | Error with the backend's `code`; no internal text |
| Timeout or network failure on a read | One retry, then error |
| Timeout or network failure on a **write** | **No retry.** The server reads the list once and reports `applied`, `not_applied` or `unknown` |
| Malformed reply | Error; nothing guessed |

### 4.3 HTTP

- Listens on loopback until Phase 6. Host and Origin allowlists, as in the spike.
- **Endpoint path `/mcp-server`, configurable.** On the owner's machine the security software alters loopback replies on paths ending in `/mcp` ([research](../research/e09-phase0-feasibility-research-2026-12-01.md) §5). Don't disable it.
- Request limits: *provisional* 60 per minute per caller, 1 MB body, 30 s per request (O5).
- One log line per request: time, tool, outcome, duration, trace id. No arguments that identify a person, no headers.

## 5. Local identity (Phases 3–5 only)

The backend's existing `AUTH_MODE=disabled` uses the account ID `local-dev` ([accounts spec](ff-accounts-and-sign-in-spec.md)), with no `users` row; it is also an operator. It is **not** used: it can't own a list, and it would bypass ownership checks for everyone.

- The MCP server gets its backend credential from one interface, `BackendCredentialSource`. Phase 3 uses `LocalTestAccount`; Phase 6 replaces it with token exchange and deletes it. Tools don't change.
- `LocalTestAccount` signs a token valid for at most 5 minutes, with the issuer `runpure-local-dev`, the backend as audience and the test account as subject. The signing secret is an environment value, at least 32 random bytes, on this machine only.
- The backend accepts it only when **all** hold: `LOCAL_MCP_IDENTITY=true`; `NODE_ENV` isn't `production`; the server is bound to loopback; signature, issuer, audience and expiry are right; the subject equals the **one** configured `LOCAL_MCP_TEST_USER`; that account exists and isn't an operator. Startup refuses the setting in production. Everything after that is the normal path with normal ownership checks.
- Firebase requests are unaffected. No other account can be named.
- Automated tests use a synthetic account in a throwaway database. The manual app-and-MCP check uses the dedicated test account's own ID. The owner's personal account is never configured.
- **Removed in Phase 6** from both repositories, with a test that the backend refuses such a token.

## 6. Agent

Command line, hand-written loop, Claude API, MCP client. Model from configuration (O7 open; a development setting isn't a choice).

### 6.1 One request

A request is everything the agent proposes in response to **one user message**. Separate messages are separate requests.

```
IDLE → PLANNING → POLICY ─┬─ no writes ────────────────→ ANSWER
                          ├─ one added entry ──→ EXECUTING → VERIFYING → ANSWER
                          └─ needs approval → AWAITING_APPROVAL ─ yes → EXECUTING
                                                                └─ anything else → CANCELED
```

1. **Planning.** Read tools run at once. Write tools are **not** called: each is checked and added to the plan, and the model gets a truthful tool result: `{"status": "proposed", "executed": false}`. It is never told a write succeeded, and never shown an imagined list. Planning ends when the model ends its turn with no tool calls.
2. **Freeze.** The plan becomes an ordered, immutable list of operations, with a hash. The model can't add to it after this.
3. **Policy (D15).** Approval is needed if the plan has any removal, any clear, or adds more than one distinct entry. Five single adds in one message count as five. The same entry twice counts once. Otherwise (exactly one added entry) it proceeds.
4. **Approval.** One prompt shows the complete plan by name and ID. Only `yes` or `y` approves; anything else cancels. The reply resumes **this** request and is never read as a new one. The approval is stored with the plan's hash.
5. **Execute** exactly the plan whose hash was approved, in order. A failure stops the rest. Nothing is retried after an unclear outcome.
6. **Verify.** Read the list back and compare it with what the plan should have produced. Report what happened, including partial results.
7. **Answer.** The model writes the reply with no tools available, so it can't write again. The program adds its own outcome line, which doesn't depend on the model.

### 6.2 Ways a request ends without writing

| Case | Result |
|---|---|
| Invalid arguments for a proposed write | Error returned to the model, which may correct it; an invalid write never enters the plan |
| Model reply cut off, refused or malformed; unknown tool; model service unreachable | Plan dropped; said so |
| The model asks for a write after the plan is frozen | Not run; it would need a new request |
| A limit reached during planning | Plan dropped; "stopped at limit" |
| Declined, canceled, interrupted, or closed while waiting | Plan dropped; list unchanged, confirmed by reading it back |
| Sign-in failure during planning | Plan dropped; told to sign in |
| Sign-in failure during execution | Stop; read back if possible; report what was and wasn't applied |

### 6.3 Limits (*provisional*, O5)

Per request: 10 model calls, 20 tool calls, 120 seconds (waiting for approval excluded), 60,000 tokens, 100 planned operations. Usage is recorded on every run.

## 7. Traces

- OpenTelemetry from the first run. Root span per request; child spans for model calls, tool calls and approval events. The trace id travels to the MCP server in the standard `traceparent` header, which the server checks for form and treats as untrusted.
- **One file per run, all four kinds (WA-12).** The agent writes `traces/<date>/<trace_id>.jsonl`. GraphQL calls happen in the server, so each tool result carries a summary of them (operation, duration, outcome; no data) in its metadata, and the agent records it. This works when the server is remote. A run with none of a kind records that kind with a count of zero, so every file holds all four.
- **Enough to label from:** the model's actual replies, tool arguments and results, approval prompts and answers, errors and outcomes, all cleaned. Private model reasoning that the API doesn't return is not recorded.
- Events tell apart a **proposed**, an **approved** and an **executed** write, and record token usage, errors and durations.
- The server writes its own trace file and log line with the same trace id.
- **Safe by default (D34):** attributes come from an allowlist. Headers, tokens, keys, cookies, authorization URLs and environment values are never attributes. Exceptions are recorded by type and a cleaned message. A last filter scans each record for token-like text before writing.
- `traces/` is ignored by Git; CI fails if a trace file is tracked.
- Notebook: load a trace, show its events, save labels and notes by trace id, show progress. Failure categories are not defined in advance.
- Export of host traces (Phase 7) and their contents, privacy, retention and access: O9.

## 8. Tests and acceptance

| # | Done when | Phase |
|---|---|---|
| MA-1 | Each tool's calls, arguments and result match the equivalent direct GraphQL query | 3 |
| MA-2 | `playerStats` top-five example, ties, nulls, half-loaded week, traded player: equal to independently computed answers | 3 |
| MA-3 | Injury: changed, same, not listed, no report, gap, bye, season start, traded player; a missing report is never "same" | 3 |
| MA-4 | Depth chart: promotion, removal, team change, missing day, `since` before coverage | 3 |
| MA-5 | Team defenses reported as not covered | 3 |
| MA-6 | Limits, bad enums, SQL-like and over-long input refused; no whole-season read by any tool; `watch_list_changes` stays bounded for a 500-entry list and says when it cut the result | 3 |
| MA-7 | Exactly seven tools; annotations as §4.1; no database driver in the lock file | 3 |
| MA-8 | Each write is confirmed by reading back; a write timeout is never retried | 3 |
| MA-9 | All writes collected before any runs, in one tool call or several | 3 |
| MA-10 | Removal, clear, and two or more entries: one confirmation; five single adds: one confirmation | 3 |
| MA-11 | Declining, across several tool calls, leaves the list unchanged, read back | 3 |
| MA-12 | One add: no confirmation; single adds in separate messages are independent | 3 |
| MA-13 | A changed plan can't run under an old approval; the approval reply isn't a new request | 3 |
| MA-14 | Every row of §6.2 | 3 |
| MA-15 | One trace file per run with all four kinds; the content §7 needs for labeling; trace id in the server log | 3 |
| MA-16 | Planted fake credentials never reach a trace, including in errors; no tracked trace file | 3 |
| MA-17 | Notebook loads a trace and saves a label | 3 |
| MA-18 | Local identity: wrong account, operator, expired, wrong audience, production, non-loopback all refused | 3 |
| MA-19 | Over the request limit is refused; every request logged with its trace id | 3 |
| MA-20 | App and MCP see each other's change (WL-15). **Required for the Phase 3 exit** (owner, 2026-12-02) | 3 |
| MA-21 | Agent answers a question and completes an approved change end to end on the fixed dataset | 3 |
| MA-22 | Token checks and removal of local identity | 6, [access-control spec](ff-mcp-access-control-spec.md) |
| MA-23 | Production trace export | 7 |

## 9. Deployment requirements for E08 (E09.9)

E08 owns deployment and operations (D33); these are E09's requirements.

- **Slice:** backend with scheduler and nflverse ingestion, MySQL, authorization server, MCP server. Frontend hosting is O11. The agent stays on the owner's machine.
- **Cost: zero per month (D23).** Provider: O1, chosen by the owner from a written estimate of measured CPU, memory and network use against Oracle's published idle rules.
- HTTPS for the authorization server and MCP server at stable addresses (they are part of tokens). The backend's GraphQL endpoint keeps its own rules.
- Secrets as server-side environment configuration: signing keys, MCP server client secret, cookie keys.
- F18's Master Test & Deployment Plan and authentication before public reachability apply unchanged. Phase 6 is complete first.
- Accepted when: the estimate exists and the owner has chosen; the recorded cost is zero; a client outside the owner's network signs in and completes a tool call over HTTPS; scheduler and ingestion are verified on the host; the system has run for the host's idle window without notice; traces have been exported once under O9.
- Detailed deployment design waits for a working system and measurements.

## 10. Build order (Phase 3)

1. Backend: the four reads and §2.7, with independent reference tests.
2. Repository setup, GraphQL client, local identity.
3. MCP server; traces from the first run.
4. Agent.
5. Notebook; the local end-to-end checks, including WL-15.

Before the exit demonstration, propose the simplest way to hold the NFL data constant and name its version ([evaluation spec](ff-agent-evaluation-spec.md) §3).

## 11. Build record (2026-12-03)

"In one process" means the real HTTP application and MCP client run in one program with no network port between them. **It does not show that the network path works.**

| # | Result |
|---|---|
| MA-1, MA-8 | Pass in one process, against the real backend on real NFL data in an isolated database |
| MA-2 to MA-5 | Pass in the backend suite (212 of 212) and against independently computed answers on real data (2026-12-02) |
| MA-6, MA-7 | Pass in one process |
| MA-9 to MA-14 | Pass in one process, with a scripted model and a stand-in backend |
| MA-15, MA-16 | Pass. Trace ids match the server's log |
| MA-17 | Pass. The notebook's code was run; Jupyter itself was not |
| MA-18 | Pass: backend tests, and five wrong tokens refused by the running backend |
| MA-19 | Pass in one process |
| MA-20 (WL-15) | **NOT RUN in the app.** The app's GraphQL path and the server share one list; that check replaced the Firebase token check and used no browser |
| MA-21 | **NOT RUN.** Needs a Claude API key. A scripted model completed an approved change and a declined one on the real backend |

Python suite: 168 of 168, of which 9 use the real backend.

**Network path: not verified.** Over a loopback port, `server/discover` and `tools/list` replies sent as one JSON body arrived labeled `transfer-encoding: chunked`, with a body that had no chunk framing. A client then waits or fails. It happened on `/mcp-server` and on another path. Replies to `initialize` in the older protocol, and replies in the event-stream format, arrived intact. The cause is not established.

Details settled while building:

- **Injury comparison** uses the player's own team each week. **Depth chart:** `since` starts at 00:00 UTC.
- **An unclear write (§4.2):** `applied` when the list read back shows the change. `not_applied` when the request was never sent, or the backend answered and the list doesn't show the change. `unknown` when the write could still arrive after the read, or the read failed.
- **A confirmed write** that the list read back doesn't show is `unknown`.
- **`watch_list_changes`** holds about 30,000 characters of histories. After that, players are named in `left_out`.
- **Planned operations (§6.3)** are counted as entries; clearing counts as one. With changes planned, one model call is kept for the closing answer.
- **The model service isn't called again after a failure.** A repeated call would use tokens the limit can't see.
- **The list is read once before approval**, so the prompt can name every entry and the result can be compared with it.
- **The agent refuses a server** that doesn't offer exactly the seven tools.
- **Server traces** are in `traces/server/`, and hold no arguments or results.
