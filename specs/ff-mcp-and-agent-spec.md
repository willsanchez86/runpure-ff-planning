# Implementation Spec — MCP Server and Agent

**The four GraphQL reads, the seven-tool MCP server, the agent and its traces (E09.5, E09.6, E09.7), and what E09 needs from deployment (E09.9).**

**Date:** 2026-12-03 · **Version:** v1.2 · **Status:** Direction and implementation contract approved (owner, 2026-12-02). Limits marked *provisional* and the points in §0.3 are confirmed in Phase 3. Built in part, not merged; the Phase 3 exit is open (§11). v1.2: fixes 1–4 approved by the owner (2026-12-03): failure reports, approval recheck, budgets, replies over a port. v1.3 (2026-12-06): §5 notes that `AUTH_MODE=disabled` is removed (accounts spec v1.2); the text awaits the owner's review.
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
| The server fails without a code | The agent treats a change as unclear, never as refused: the failure may have come after the change was saved |
| A trace can't be saved | No effect on the result (§7) |

### 4.3 HTTP

- Listens on loopback until Phase 6. Host and Origin allowlists, as in the spike.
- **Endpoint path `/mcp-server`, configurable.**
- **Replies are sent in chunks** (standard HTTP/1.1): the application leaves out `Content-Length` and the web server frames the body. Replies that can't have a body (HEAD, 204, 304) keep their headers.
  - **Why (observed on the owner's machine, 2026-12-03):** a reply with `Content-Length` arrives labeled `transfer-encoding: chunked` with an unchanged, unchunked body, so clients wait or fail. It happens when the path is `/mcp`, or on any path when the request has the header `Mcp-Protocol-Version`. A small server with none of our code and no MCP library shows the same. A reply sent in real chunks arrived unchanged.
  - **What changes the replies is not established.** The earlier note that it depends on the path only, and that security software does it ([research](../research/e09-phase0-feasibility-research-2026-12-01.md) §5), is not supported by this evidence. No security setting was changed.
  - **Not covered:** errors the web server makes itself, before or outside the application, still carry a length.
- Request limits: *provisional* 60 per minute per caller, 1 MB body, 30 s per request (O5).
- One log line per request: time, tool, outcome, duration, trace id. No arguments that identify a person, no headers.

## 5. Local identity (Phases 3–5 only)

The backend's former `AUTH_MODE=disabled` (account ID `local-dev`, no `users` row, an operator) was never used here, and is removed in the [accounts spec](ff-accounts-and-sign-in-spec.md) v1.2.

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
5. **Recheck.** After a yes, the list is read again and compared with the one read before the prompt. If it changed in a way that matters, the approval ends, nothing is changed, and the person is told what changed and asked to start again. **What matters:** with a clear in the plan, any entry added or removed; otherwise, any entry the plan names. Other changes don't end the approval. If the list can't be read, nothing is changed. A single add, which needs no approval, has no recheck: the list was read just before it.
6. **Execute** exactly the plan whose hash was approved, in order. A failure stops the rest. Nothing is retried after an unclear outcome.
7. **Verify.** Read the list back and compare it with what the plan should have produced. Report what happened, including partial results.
8. **Answer.** The model writes the reply with no tools available, so it can't write again. The program adds its own outcome line, which doesn't depend on the model.

**The recheck is not a lock.** The backend offers no way to make a change only if the list is still the same, so a change made between the recheck and the write, or between two writes, isn't prevented:

| What happens in that gap | Result |
|---|---|
| An entry is added just before a clear | **It is removed without being shown, and the report doesn't mention it** |
| Another program changes other entries during an add or a removal | The read-back doesn't match; reported as `unknown` |
| Another program makes the same change first | No harm: adds and removals are safe to repeat |

The gap is one round trip to the backend before the first write, and grows with each further write in the plan.

### 6.2 Ways a request ends without writing

| Case | Result |
|---|---|
| Invalid arguments for a proposed write | Error returned to the model, which may correct it; an invalid write never enters the plan |
| Model reply cut off, refused or malformed; unknown tool; model service unreachable | Plan dropped; said so |
| The model asks for a write after the plan is frozen | Not run; it would need a new request |
| A limit reached before the first change | Plan dropped; "stopped at limit" (§6.3) |
| The list changed in a way that matters while the person decided, or can't be read again | Plan dropped; told what changed, or that it couldn't be read |
| An unexpected error before the first change | Plan dropped; the kind of error is named |
| Declined, canceled, interrupted, or closed while waiting | Plan dropped; list unchanged, confirmed by reading it back |
| Sign-in failure during planning | Plan dropped; told to sign in |
| Sign-in failure during execution | Stop; read back if possible; report what was and wasn't applied |

### 6.3 Limits (*provisional*, O5)

Per request: 10 model calls, 20 tool calls the model asks for, 120 seconds (waiting for approval excluded), 60,000 tokens, 100 planned entries. 30 of the seconds are kept for making changes. One model call is kept for the closing answer once changes are planned.

**What counts**

| Call | Counted as | Limit |
|---|---|---|
| A tool the model asks for: a read, or a proposed change | Tool call | 20 together |
| A change the plan makes | Execution call | At most one per proposal, so within the same 20 |
| The program reading the list: before the prompt, recheck, verify, confirm | Check call | No number; at most four in one request |
| A model call, also one that fails | Model call | 10. A failed call's tokens can't be known; such calls are counted separately |

So one request sends at most 24 calls to the server. Every run records all four counts, the proposals and the tokens, and a limit that was reached. Listing the tools when the program connects belongs to no request.

**Checked before the call, where possible**

- Calls and time: before every call. A model call or planning read is stopped when its time runs out.
- Tokens: before each model call its input is estimated (what the last call reported, plus half of the bytes added since). The call isn't made unless 512 more fit, and its longest reply is limited to what is left, at most 8,000. **This is an estimate, so the limit can still be passed by one call**; that is recorded, and during planning it stops the request.

**When a limit is reached**

| When | What happens |
|---|---|
| **Before any change** | The plan is dropped and nothing changes. The person isn't asked, and changes aren't started, unless the 30 seconds are left |
| **During the changes** | A change in progress is never cut off (the tool's own limit is 35 s). No new change starts. The rest are reported as not tried, with the limit's name |
| **After the changes** | The list is always read back, whatever was used up. The program's own outcome line needs no model. The model's closing answer is left out if it doesn't fit |

### 6.4 Unexpected errors and interruptions

- An error before the first change: "nothing was changed".
- An error once changes have started: the change in progress is **unclear**, the list is read back, and the report says what was done, what is unclear, what wasn't tried and what the list holds. If it can't be read, the outcome is `unknown`.
- An interruption is reported the same way. **Known gap:** a second interruption, or an unexpected error, during the read-back that follows an interruption ends the request without a report. So does an interruption during the read-back that follows an unexpected error.

## 7. Traces

- OpenTelemetry from the first run. Root span per request; child spans for model calls, tool calls and approval events. The trace id travels to the MCP server in the standard `traceparent` header, which the server checks for form and treats as untrusted.
- **One file per run, all four kinds (WA-12).** The agent writes `traces/<date>/<trace_id>.jsonl`. GraphQL calls happen in the server, so each tool result carries a summary of them (operation, duration, outcome; no data) in its metadata, and the agent records it. This works when the server is remote. A run with none of a kind records that kind with a count of zero, so every file holds all four.
- **Enough to label from:** the model's actual replies, tool arguments and results, approval prompts and answers, errors and outcomes, all cleaned. Private model reasoning that the API doesn't return is not recorded.
- Events tell apart a **proposed**, an **approved** and an **executed** write, and record token usage, errors and durations.
- The server writes its own trace file and log line with the same trace id.
- **Safe by default (D34):** attributes come from an allowlist. Headers, tokens, keys, cookies, authorization URLs and environment values are never attributes. Exceptions are recorded by type and a cleaned message. A last filter scans each record for token-like text before writing.
- `traces/` is ignored by Git; CI fails if a trace file is tracked.
- Notebook: load a trace, show its events, save labels and notes by trace id, show progress. Failure categories are not defined in advance.
- **A trace that can't be saved never changes an outcome or its report.** The agent shows that the trace wasn't saved and why (the kind of error only); both programs log it; the server's request line carries `trace_not_saved`. That run then has no complete trace file.
- **Local retention is an open owner decision** (O14): nothing deletes local traces, and they hold what the person typed and what the tools returned. Not settled here.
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
| MA-14 | Every row of §6.2 and §6.4 | 3 |
| MA-15 | One trace file per run with all four kinds; the content §7 needs for labeling; trace id in the server log | 3 |
| MA-16 | Planted fake credentials never reach a trace, including in errors; no tracked trace file | 3 |
| MA-17 | Notebook loads a trace and saves a label | 3 |
| MA-18 | Local identity: wrong account, operator, expired, wrong audience, production, non-loopback all refused | 3 |
| MA-19 | Over the request limit is refused; every request logged with its trace id | 3 |
| MA-20 | App and MCP see each other's change (WL-15). **Required for the Phase 3 exit** (owner, 2026-12-02) | 3 |
| MA-21 | Agent answers a question and completes an approved change end to end on the fixed dataset | 3 |
| MA-22 | Token checks and removal of local identity | 6, [access-control spec](ff-mcp-access-control-spec.md) |
| MA-23 | Production trace export | 7 |
| MA-24 | A trace that can't be saved, in the agent or the server, changes no outcome or report, and is visible | 3 |
| MA-25 | A change that matters while the person decides ends the approval with nothing changed; other changes don't. The remaining gap (§6.1) is shown by a test, not hidden | 3 |
| MA-26 | Every real call is counted by purpose; limits before, during and after changes behave as §6.3 | 3 |
| MA-27 | An unexpected error or an error without a code is never reported as "not done", and the list is read back | 3 |
| MA-28 | The MCP client, server and agent work over a real local port, and replies are framed as labeled | 3 |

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

"In one process" means the client and server run in one program with no network port between them. "Over a port" means a real local port. "Port + program" means the server also runs as its own program, against the real backend.

| # | State | Evidence |
|---|---|---|
| MA-1, MA-8 | **Passed** | Real backend, real NFL data, isolated database, in one process. Port + program: a search, an approved add, a declined clear and a changes read |
| MA-2 to MA-5 | **Passed** | Backend suite (212 of 212) and independently computed answers on real data, 2026-12-02; not rerun on 2026-12-03, as the backend is unchanged |
| MA-6, MA-7 | **Passed** | In one process |
| MA-9 to MA-13 | **Passed** | In one process, scripted model, stand-in backend |
| MA-14 | **Passed, except one case** | As above. The known gap in §6.4 is documented, not fixed |
| MA-15, MA-16 | **Passed** | Trace ids match the server's log, also port + program |
| MA-17 | **Passed for the notebook's code** | Jupyter itself: unverified |
| MA-18 | **Passed** | Backend tests; five wrong tokens refused by the running backend |
| MA-19 | **Passed** | In one process; the refusal also over a port |
| MA-20 (WL-15) | **Unverified** | Needs the app in a browser with Firebase sign-in. Only the app's GraphQL path was checked, with the Firebase check replaced |
| MA-21 | **Blocked** | Needs a Claude API key. A scripted model completed an approved change and a declined one, also port + program |
| MA-24 to MA-27 | **Passed** | `tests/test_failures.py`, scripted model, stand-in backend |
| MA-28 | **Passed on the owner's machine** | `tests/test_network.py` (both protocol versions, raw bytes) and port + program. Other machines: unverified |
| CI in `runpure-ff-ai-mcp` | **Unverified** | Written and committed locally; it has never run on GitHub. Its format, lint, type, lock-file, trace and planning checks pass locally |


**No criterion is failing.** Python suite: 216 of 216 with the real backend, of which 10 use it. Undoing each of 15 parts of the fixes made at least one test fail. Style and strict type checks pass; tests are type-checked again (they had been left out, for no technical reason).

**Scope of the network result:** plain HTTP on this one machine. What alters the replies is unknown, so it could change. HTTPS, a proxy and other clients are not tested.

Details settled while building:

- **Injury comparison** uses the player's own team each week. **Depth chart:** `since` starts at 00:00 UTC.
- **An unclear write (§4.2):** `applied` when the list read back shows the change. `not_applied` when the request was never sent, or the backend answered and the list doesn't show the change. `unknown` when the write could still arrive after the read, or the read failed.
- **A confirmed write** that the list read back doesn't show is `unknown`.
- **`watch_list_changes`** holds about 30,000 characters of histories. After that, players are named in `left_out`.
- **Planned entries (§6.3):** clearing counts as one.
- **The model service isn't called again after a failure.** A repeated call would use tokens the limit can't see.
- **The list is read once before approval**, so the prompt can name every entry and the result can be compared with it.
- **The agent refuses a server** that doesn't offer exactly the seven tools.
- **Server traces** are in `traces/server/`, and hold no arguments or results.
