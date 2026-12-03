# System Design — Fantasy Workbench (Runpure FF)

**Status:** Draft v2.19 · **Owner:** William Sanchez · **Date:** 2026-12-03
**Purpose:** how the system is put together: components, boundaries, data flow, and how the multi-user guardrail is met. Each choice is decided in an ADR (`design/decisions/`); this document puts them in one picture and cites them inline. It decides nothing itself.
**Inputs:** PRDs (`prds/`), [`specs/ff-data-etl-storage-spec.md`](../specs/ff-data-etl-storage-spec.md), decision log [`design/architecture-decisions.md`](architecture-decisions.md). The change log is at the end (§12).

## Contents

1. [System overview](#1-system-overview) — what it is, the diagram, components, data flow
2. [Requirements](#2-requirements) — functional, non-functional, constraints, load
3. [Design guardrail: multi-user ready, no rework](#3-design-guardrail-multi-user-ready-no-rework)
4. [Technology decisions](#4-technology-decisions) — every decided question, and what is not decided
5. [Data ownership and API design](#5-data-ownership-and-api-design)
6. [Hosting and deployment requirements](#6-hosting-and-deployment-requirements)
7. [Reliability and operations](#7-reliability-and-operations) — failure handling, and the pre-deployment hardening list
8. [Repositories and shared artifacts](#8-repositories-and-shared-artifacts)
9. [Trade-offs accepted](#9-trade-offs-accepted) — closed: consciously given up
10. [Risks and technical debt](#10-risks-and-technical-debt) — open: known risks and owed work
11. [Growth triggers](#11-growth-triggers)
12. [Change log](#12-change-log)

## 1. System overview

Fantasy Workbench is a personal web app for managing fantasy-football leagues on Sleeper, Yahoo and ESPN from one place. It is three deployable pieces plus two outside services: a **Next.js frontend** in the browser, a **single always-on Node process** (the Express backend: GraphQL API + data pipeline + scheduler), and **MySQL** as the only store — with **nflverse** supplying public NFL data and **Firebase Authentication** supplying sign-in. One user at launch; designed so more users never require rework (§3).

**In build, not deployed (epic E09; the authorization server is not built):** a fourth deployable, a Python **MCP server** that offers the watch list and stored NFL data to AI clients, and an **authorization server** inside the backend that signs those clients' users in. An **agent** runs on the owner's machine as one client of the MCP server (ADR-0044, ADR-0045).

```mermaid
flowchart LR
  nfl["<b>nflverse</b><br/>public release files"]
  fb["<b>Firebase Authentication</b>"]
  slp["<b>Sleeper public API</b><br/>(designed; live use waits for permission)"]
  ai["<b>AI clients</b><br/>owner's agent, Claude (E09, planned)"]
  mcp["<b>MCP server</b><br/>Python (E09, planned)"]
  web["<b>Next.js frontend</b><br/>(browser)"]
  subgraph be["Express backend — one always-on Node process"]
    direction TB
    gql["GraphQL endpoint (Yoga)<br/>resolvers → services → models"]
    as["Authorization server<br/>(E09 Phase 6, planned)"]
    sched["Scheduler (node-cron)"]
    pipe["Pipeline jobs<br/>ingest · backfill (CLI) · headers (CLI)"]
  end
  db[("<b>MySQL</b><br/>app tables · ledger · job_run · users")]

  web -->|"sign in"| fb
  web -->|"GraphQL over HTTPS<br/>+ ID token"| gql
  gql -->|"verify token"| fb
  gql <--> db
  ai -->|"sign in, get token"| as
  as -->|"user signs in"| fb
  as <--> db
  ai -->|"tool calls + token<br/>for the MCP server"| mcp
  mcp -->|"exchange token"| as
  mcp -->|"registered GraphQL operations<br/>+ exchanged token"| gql
  sched --> pipe
  nfl -->|"HTTPS GET, CSV"| pipe
  pipe --> db
  gql -->|"HTTPS GET, JSON<br/>on request; daily history job"| slp

  classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#444441
  classDef host fill:#EEEDFE,stroke:#534AB7,color:#3C3489
  class nfl,fb,web,db,slp,ai,mcp ext
  class gql,sched,pipe,as host
  style be fill:#F7F6FE,stroke:#534AB7,color:#3C3489
```

Purple: the backend process · Gray: outside services, the database, the browser. GitHub renders this diagram in the repo.

**Components**

| Component | What it does | Decided in |
|---|---|---|
| Next.js frontend | The screens. Calls the backend directly from the browser, with the user's Firebase ID token on every request | ADR-0002, ADR-0014 |
| Firebase Authentication | Sign-in (Google + passwordless email link). The backend verifies each ID token with the Firebase Admin SDK; the first sign-in creates the account | ADR-0015, ADR-0021, ADR-0040 |
| Express backend | One always-on Node process, built as a layered modular monolith (routes, middleware, controllers/resolvers, services, models). Holds the API, the pipeline, its scheduler and the backfill command | ADR-0008 |
| GraphQL endpoint | GraphQL Yoga mounted on Express; schema written code-first with Pothos; only registered operations are accepted: the web app's, the operators', and (E09 Phase 3, built; not merged) the MCP server's; per-request DataLoaders batch lookups | ADR-0017, ADR-0016, ADR-0044 |
| Pipeline | Streams nflverse CSV files, maps columns by hand, loads staging tables and swaps each piece in one transaction | ADR-0006, ADR-0009, ADR-0012; ETL spec |
| MySQL | The only store: app tables, the ingest ledger, run records, users and account-owned rows. No raw files are kept | ADR-0005, ADR-0010, ADR-0011 |
| Watch list (E09 Phase 2, built) | One league-agnostic list per account, holding players and team defenses; used by the app and the MCP server | ADR-0046; [watch-list spec](../specs/ff-watch-list-spec.md) |
| Authorization server (E09 Phase 6, planned) | node-oidc-provider in the backend process. Signs MCP clients' users in through Firebase and issues tokens for the MCP server; exchanges them for backend tokens. Production details are provisional until Phase 6 | ADR-0045, ADR-0039; [access-control spec](../specs/ff-mcp-access-control-spec.md) |
| MCP server (E09 Phase 3, built; works over a local port) | Python, no model, no database driver. Seven tools, each a set of registered GraphQL operations. Checks each caller's token from Phase 6 | ADR-0044; [MCP and agent spec](../specs/ff-mcp-and-agent-spec.md) |
| Agent (E09 Phase 3, built; not run with a real model) | Python, on the owner's machine. Holds the model, asks for approval in code, writes traces to local files | ADR-0044, ADR-0047 |
| Platform connections (Sleeper slice designed, not built) | Reads the user's Sleeper leagues through the documented public API when the app asks and the stored copy is past its freshness limit; a daily job synchronizes history; one per-platform rate limiter | ADR-0031 to ADR-0036; [Platform connections spec](../specs/ff-platform-integration-spec.md) |

**The boundary rule:** the pipeline handles league-agnostic data that needs no sign-in to any account (nflverse now; the snapshot archiver later). Everything tied to a user's accounts and leagues belongs to platform connections, also inside the backend (ETL spec D15).

**The AI boundary rule (E09):** AI clients reach data only through the MCP server, and the MCP server only through GraphQL (ADR-0044). The caller's token stops at the MCP server (ADR-0039). Approval is enforced by the owner's agent; another client's approval is its own.

**Data flow**

1. At 06:00 Eastern each day, the scheduler starts an ingest run. It checks each nflverse file's published version against the ledger and loads only changed pieces, marking each piece's ledger row in the same transaction as its swap (ADR-0006; ETL spec §5, §9).
2. Each piece streams into a staging table and replaces the live rows in one transaction; the ledger and `job_run` record the result (ETL spec §5.3).
3. The browser signs in with Firebase and sends the backend one sign-in call, which creates the account if it's new and records the sign-in (ADR-0040, ADR-0041). It then sends GraphQL queries with the ID token. The backend verifies the token, resolves the query through services and models with hand-written SQL, and returns only the fields asked for (ADR-0014, ADR-0015, ADR-0017, ADR-0010).
4. Fantasy points are calculated in the app for the scoring format the user selects; they are never stored (ADR-0007).
5. Operators read run history through the GraphQL fields `pipelineRuns` and `ingestLedger` (ADR-0017).
6. *Planned (E09):* an AI client signs its user in at the authorization server and calls an MCP tool with the token. The MCP server checks the token, exchanges it for a backend token for the same user, and runs registered GraphQL operations. Ownership checks are the same as for the app (ADR-0039, ADR-0044 to ADR-0046).

## 2. Requirements

**Functional** (from the PRDs): browse every NFL player; NFL scores and schedule; connect Sleeper, Yahoo and ESPN; lineup management (game-day problem list and live board, waivers, adds/drops, weekly team and settings snapshots); trades (evaluator, buy/sell list, proposals); weekly review analytics; news and forecast-weather surfaces (unscheduled); the app's own projections and rankings model (Projections phase); a watch list, and AI access to it and to NFL data (E09).

**Phase 1** (Overview PRD): the player list, player card, and NFL scores and schedule, with nflverse data and no leagues connected.

**Non-functional**

| Requirement | Target | Source |
|---|---|---|
| Users | 1 at launch; many without rework (§3) | PRDs; ADR-0001 |
| Player list and stats freshness | ≤ 24 h; one pipeline run a day at 06:00 Eastern | Player explorer PRD; ETL spec D7 |
| League data freshness (later phase) | Per-resource limits checked on request: rosters and scores 5 min, standings and recent transactions 15 min, leagues, membership and settings 30 min, NFL state and completed results 24 h (owner, 2026-12-01). Replaces the original ≤ 15 min outside games for the Sleeper slice; ≤ 60 s during games is deferred with the live tier | Platform connections PRD; ADR-0032 |
| Changes on platforms (later phase) | Confirmed, then verified by re-reading the platform | Platform connections PRD |
| Sign-ins to platforms (later phase) | Encrypted at rest, never in the browser or in logs | Platform connections PRD |
| Rebuild | Every pipeline table can be rebuilt by downloading again (backfill) | ADR-0005, ADR-0006 |
| Cost | Low; personal project. Hosting of the first release: zero a month (owner, E09 D23) | Assumption; Watch list and AI access PRD |
| AI access (E09) | A user's AI client acts only as that user; the agent never changes more than was approved | Watch list and AI access PRD |

**Constraints:** one developer; TypeScript for the backend (ADR-0008, ADR-0009), on Node 24 (ADR-0017); Next.js for the frontend (ADR-0002); Python for the MCP server and agent (ADR-0044); MySQL only (ADR-0005).

**Load estimate:** one user. Phase 1 data is about 235 MB of CSV and about 410 MB in MySQL (ETL spec §7.3). The API serves about 6,900 player rows per season (measured 2026-11-17 on the live contract after the PE5 population tightening; the on-screen list shows fewer once filters apply — the earlier ~1,250 figure was a pre-build estimate of list-visible rows); weekly player stats about 19,400 rows a season in MySQL. Launch load doesn't size anything; simplicity and reliability do. Multi-user readiness is a design driver (§3).

## 3. Design guardrail: multi-user ready, no rework

Firm, from ADR-0001. **Rule:** the app launches with one user (you), but no design decision may require significant rework to serve many users. Start with a small deployment (one host, one instance) but never a single-user design. Growing to more users should mean adding resources (more instances, a bigger database, a separate worker), never changing the data model, the component boundaries or the code structure.

| # | Requirement | Why it avoids rework | How it's met |
|---|---|---|---|
| 1 | **A `users` table, and every account-owned row carries a `user_id`**: platform connections, sign-ins, leagues followed, settings, change log, preferences, watch list (E09). You are user 1 | Adding ownership to every table and query later is the most expensive retrofit there is | `users` table in MySQL; the Firebase `uid` is its primary key and every account-owned row's `user_id` (ADR-0015, ADR-0042, ADR-0005) |
| 2 | **Real user accounts and login**, even with one account. No shared password or "access restricted to me" shortcut | Replacing an auth shortcut touches every endpoint | Firebase Authentication; every browser request carries an ID token (ADR-0015, ADR-0014). Planned (E09): MCP server requests carry an exchanged token for the same account (ADR-0039) |
| 3 | **Every API request is scoped to the signed-in user.** No endpoint returns data without checking ownership | Retrofitting authorization means auditing every query | Token middleware puts the user in the GraphQL context; authorization lives in the services (ADR-0015, ADR-0017). The same services serve the MCP server |
| 4 | **Sign-ins stored per user, encrypted**, with the key outside the database | Per-user credentials are already the shape multi-user needs | Applies when platform connections are built (later phase). The Sleeper read path stores no credential (ADR-0034) |
| 5 | **Stateless app server:** sessions, caches that matter and job state live in the database, never in process memory or on local disk | Lets a second instance run behind a load balancer with no code change | MySQL only, no bucket (ADR-0005). Job state in `ingest_ledger` and `job_run` (ADR-0006). League caches, freshness times, invalidation markers and refresh cooldowns are in MySQL; the in-process request-coalescing registry and platform rate limiter hold nothing that matters (ADR-0033) |
| 6 | **Background work (league sync, live poller) runs as jobs separate from the web request path**, keyed by league rather than by user, so a league shared by two users is polled once | The worker can move to its own process or machine without a rewrite | Each job has its own entry point that the scheduler only calls, so jobs can move to a worker (ADR-0008) |
| 7 | **The serving database must handle concurrent writes from more than one process and machine** | Required by rows 5 and 6 once there is more than one instance | MySQL (ADR-0005) |
| 8 | **Platform calls go through one rate-limit budget per platform**, not per request or per user | Prevents more users from turning into blocked accounts | Platform connections: one in-process limiter per platform while there is one instance; moves to a shared store at the second instance (ADR-0033) |
| 9 | **Shared data is computed once for everyone:** NFL data is league-agnostic; league scoring is cached per league | Cost grows with leagues, not with users × screens | nflverse tables are shared reference data (ETL spec §0.1); points are calculated in the app from stored stats (ADR-0007) |
| 10 | **Schema changes only through migrations; contracts (schemas, API responses) are versioned** | Changes can roll out without breaking running instances or other users | Changed how it's met, not whether. Database: hand-applied statements kept in order in `sql/`, not a migration tool (ADR-0011). API: no version numbers; GraphQL schema evolution with `@deprecated` and a breaking-change check in CI (ADR-0016, ADR-0017) |

**What can stay small at launch** (scale the deployment, not the design): one backend host and one instance; the jobs inside the backend process; no load balancer; small database size; Firebase on its free Spark plan (owner, 2026-12-02). These are allowances the guardrail permits, not decisions. Accounts are created on first sign-in, open to anyone (ADR-0040).

**Exceptions:** any decision that breaks a row above is recorded in an ADR with the rework it would cost and why it's still accepted (ADR-0001). None so far. ADR-0011 and ADR-0017 change *how* row 10 is met, not whether.

## 4. Technology decisions

| Question | Answer | ADR |
|---|---|---|
| One app, or a separate frontend and backend? | Separate: Next.js frontend, Express backend | ADR-0002, ADR-0008 |
| Backend structure | Layered modular monolith in one always-on Node process; jobs can move to a worker later | ADR-0008 |
| Language | TypeScript on Node | ADR-0008, ADR-0009 |
| Storage | MySQL only, no bucket, no raw files | ADR-0005 |
| Data sources | nflverse as the base; Sleeper's documented player list for injuries and depth (set aside for Phase 1) | ADR-0003, ADR-0004 |
| Loading | Backfill 2022–2026 once, then incremental; every load an upsert, with a quarterly reconciliation of removed rows; play-by-play and depth charts recorded from 2026 on | ADR-0006, ADR-0013, ADR-0028 |
| Data access | Hand-written SQL with mysql2; no ORM; schema changes by hand; no transform library | ADR-0010, ADR-0011, ADR-0012 |
| Scoring | Calculated in the app from stored stats | ADR-0007 |
| Frontend to API | The browser calls the API directly over public HTTPS; CORS limited to the frontend's origin | ADR-0014 |
| Sign-in | Firebase Authentication; providers: Google + passwordless email link | ADR-0015, ADR-0021 |
| Accounts | Created on first sign-in, open to anyone; the Firebase `uid` is the account ID (`VARCHAR(50)`); every sign-in is recorded | ADR-0040, ADR-0041, ADR-0042 |
| Account table names | `users`, `user_logins`, `user_platforms`, `user_leagues` | ADR-0043 |
| API style and contract | GraphQL (Yoga, Pothos, trusted documents); the GraphQL schema is the contract | ADR-0017, ADR-0016 |
| Frontend styling | CSS Modules per component over the shared `design/tokens.css`; no styling framework | ADR-0018 |
| Frontend API client | Hand-written request layer (fetch, token, persisted hash); TanStack Query for caching; no GraphQL client library | ADR-0019 |
| Frontend player table | Hand-rolled, with fixed-height row virtualization; no table library | ADR-0020 |
| Who reads league data from the platforms (later phase) | The backend's platform connections, not the pipeline | ETL spec D15 |
| How league data is stored | By resource class: persisted, replaceable MySQL cache, fetched on demand, or derived; no raw responses. Every platform field is mapped to a typed column or row, or excluded with a reason; no JSON or key-value storage; every scoring key and lineup position kept. Cache tables are upserted and drop rows absent from a fully validated response in the same transaction; transactions, final results and membership are never removed by a sync | ADR-0031, ADR-0038 |
| When league data is refreshed | On request, blocking, against per-resource freshness limits; history daily on the existing scheduler; no continuous polling | ADR-0032 |
| How platform calls are bounded | 5 s per attempt, one retry, 12 s budget, per-platform rate limit, coalesced duplicates | ADR-0033 |
| Disconnect | Stop synchronizing, keep data marked not current; delete option before public deployment | ADR-0034 |
| Platform player identity | Through `player_source`; no name matching | ADR-0035 |
| League ownership and unrostered players | Calculated in the frontend | ADR-0036 |
| Inactivity sign-out | 30 minutes, sliding; documented, not built. How it applies to MCP sessions is open (E09 Phase 6) | ADR-0037 |
| AI access: where it lives and how it reaches data | MCP server and agent in `runpure-ff-ai-mcp` (Python), GraphQL only, seven tools | ADR-0044 |
| Who issues MCP tokens | node-oidc-provider in the backend; Firebase sign-in | ADR-0045 |
| How the MCP server calls the backend as a user | Token exchange through a custom grant | ADR-0039 |
| Watch list | One per account, league-agnostic, players and team defenses | ADR-0046 |
| Agent traces | OpenTelemetry to local files | ADR-0047 |

**Not decided (tracked elsewhere):** what per-user data is stored beyond settings and platform connections, whether a change log is recorded, how long login rows are kept, and account deletion (decision log, open question 10); hosting provider for the backend, the frontend and MySQL (decision log, open item 4; E09 O1, chosen in Phase 7 — see §6); E09's open decisions (decision log, open item 17); backup and recovery (ETL spec D16); monitoring and alerting (decision log, open item 7; its own PRD later); where projections come from is decided: our own model (the Projections & rankings PRD); its approach and error metric are open there, and the Overview's placeholder formula is used until it ships.

## 5. Data ownership and API design

**Data ownership**

| Data | Owner | Store |
|---|---|---|
| nflverse tables (players, games, weekly stats, rosters, injuries, snaps, depth charts, play-by-play, teams) | Pipeline | MySQL (ETL spec §7.2) |
| Ingest ledger, run records | Pipeline | MySQL |
| Users, sign-in records and account-owned rows | API | MySQL, keyed to the Firebase `uid` (ADR-0041, ADR-0042) |
| Watch list (E09) | API | MySQL, account-owned |
| MCP sign-in state: grants, codes, sessions (E09 Phase 6, planned) | Authorization server | MySQL, identifiers hashed; signing keys in secret configuration |
| Agent and MCP server traces (E09, planned) | Agent; MCP server | Local files on each machine; never published raw (production policy open, O9) |
| Leagues, rosters, matchups, transactions, platform sign-ins (later phase) | Platform connections, in the backend | MySQL, by resource class (ADR-0031); sign-ins encrypted, key outside the database (guardrail row 4, §3) |
| Live scores and lock status (later phase) | Platform connections' live tier — deferred (owner, 2026-12-01) | MySQL, disposable |
| Weekly team snapshots and league-settings snapshots (later phase; the Overview's historical-snapshots term) | Platform connections, recorded for Lineup management and Trades; not part of the Sleeper slice (owner, 2026-12-01) | MySQL, append-only history with capture timestamps |

**API** (ADR-0014 to ADR-0017):
- One GraphQL endpoint over public HTTPS. CORS allows only the frontend's origin. Every browser request carries a Firebase ID token in the `Authorization` header (today the browser is the only kind of caller), and a request without a valid token is rejected. A valid token with no account is refused everything except the sign-in call (ADR-0040). Planned exception (E09 Phase 6): the MCP server's calls carry a backend token obtained by token exchange instead, never the caller's own token (ADR-0039); it may run only the MCP server's registered operations. Until Phase 6 a local-only test identity stands in, refused in production ([MCP and agent spec](../specs/ff-mcp-and-agent-spec.md) §5). The browser path is unchanged.
- The schema is written code-first with Pothos, printed to `schema.graphql` and committed. The frontend generates its types with GraphQL Code Generator.
- Only operations registered at build time are accepted (persisted operations): the web app's, the operators', and, planned, the MCP server's (ADR-0016, ADR-0044). Lists are paginated with caps, request bodies are capped, and requests are rate-limited.
- Changes are additive. A field is marked `@deprecated` before it's removed, and CI fails on breaking schema changes.
- The live board polls every 30–60 seconds at launch. Server-sent events are the upgrade path.
- Logs record each request's operation name and its `errors` array, because GraphQL can report failures inside an HTTP 200.

**Error handling**
- Pipeline: a failed piece leaves the live table untouched; its publishing transaction is retried up to 2 more times within the run (schema review D1, not built), and a piece still failing is retried on the next run; structural problems block a load, value problems only warn (ETL spec §5.3, §8).
- Platform reads (Sleeper slice): on failure the last good copy is returned marked stale with its error; with no usable copy the resource is reported unavailable, never as an empty list (ADR-0032, ADR-0033).
- MCP tools (E09, planned): a failed or unclear write is never retried; the list is read back and the real outcome reported.
- Platform changes (later phase): confirm → send → re-read → mark done only if the platform matches; log every attempt (Platform connections PRD).

## 6. Hosting and deployment requirements

Consolidated 2026-11-19, now that the hosting decision is active. What any hosting option must satisfy, assembled from §1–§2, the ADRs and the ETL spec. The current evaluation lives in [`research/hosting-options-research-2026-11-19.md`](../research/hosting-options-research-2026-11-19.md); a self-contained, provider-neutral hand-off copy is [`research/hosting-requirements-brief-2026-11-19.md`](../research/hosting-requirements-brief-2026-11-19.md).

**Stack:** Next.js (App Router) frontend · Node 24 + Express 5 backend (GraphQL Yoga/Pothos) in **one always-on process** that also runs the pipeline and its node-cron scheduler (ADR-0008) · MySQL 8 (ADR-0005) · Firebase Authentication (external; ADR-0015, ADR-0021).

**Deployables:** four — frontend (static-capable Next.js app), backend (single Node process; Docker-ready; from E09 Phase 6 also the authorization server), MySQL, and the MCP server (Python; E09). The browser calls the backend directly over public HTTPS (ADR-0014).

**First hosted release (owner, E09 D33):** backend with scheduler and ingestion, MySQL, authorization server, MCP server. Frontend hosting is open (O11). E08 owns deployment; E09's requirements are in the [MCP and agent spec](../specs/ff-mcp-and-agent-spec.md) §9. It doesn't wait for league integration.

**Hard requirements (architecture-derived):**
1. **Always-on backend** — no sleeping, no scale-to-zero: an in-process scheduler fires the 06:00 ET ingest (multi-minute runs, streamed CSV downloads from GitHub over HTTPS), and the platform-connections daily history job runs on the same scheduler (ADR-0032). The live game-day tier (≥60 s polling) is deferred (owner, 2026-12-01).
2. **Real MySQL 8 semantics** — session `TEMPORARY` tables (staging loads), foreign keys, transactions. MySQL-compatible engines must prove these specifically.
3. **Backend ↔ MySQL low-latency/private networking preferred**; MySQL over TLS in production (§7).
4. **Outbound egress** to nflverse GitHub releases (ingest), Firebase (token verification) and, for platform connections, `api.sleeper.app` (HTTPS); inbound HTTPS from the browser with CORS pinned to the frontend origin.
5. **Secrets** (DB credentials, Firebase admin key) held server-side as environment configuration, never in the repo or browser.
6. **Backups** for MySQL (ETL spec D16): nflverse tables are rebuildable by backfill; user-owned rows are not.
7. **For E09:** stable public HTTPS addresses for the authorization server and the MCP server, which are part of every token; a Python runtime beside Node; secret storage for signing keys.

**Workload profile (measured where stated):** ~410 MB in MySQL today (ETL spec §7.3), growing modestly per season; ~6,900 player rows served per season (measured 2026-11-17); one user at launch, multi-user-ready design (§3); near-idle outside the daily ingest and game windows.

**Owner constraints:** the first hosted release must be **free** (E09 D23), which replaces the 2026-11-19 limit of $15 a month. The provider is chosen by the owner in Phase 7, after real use is measured and compared with Oracle's idle rules (O1). Still in force from 2026-11-19: one provider preferred. The first deploy follows E09 Phase 6. Deploy gates unchanged: MTDP before the first hosted deploy; auth milestone before public reachability (the backend refuses production with auth disabled); the §7 hardening list.

## 7. Reliability and operations

**Failure handling and recovery**

- **One backend host is a single point of failure.** Acceptable for one user. The pipeline can always be rebuilt from nflverse by running the backfill again (ADR-0005).
- **Overlap and restarts:** runs are not coordinated (no lock). Loads are idempotent (every table upserted; rows nflverse removed deleted only by the quarterly reconciliation, ADR-0028), each piece's ledger row commits with its swap, and a failed publishing transaction is retried up to 2 more times in the run, each attempt logged (schema review D1, D2; retries not built). Accepted risk (owner, 2026-11-25): if an older copy of a file commits last, the next run sees the changed version and reloads it. Cost: duplicate work; on shutdown the scheduler stops starting runs and an interrupted run is redone safely (ADR-0006, ADR-0008).
- **Monitoring:** out of scope for now; a failure is visible in `job_run` and the logs (ETL spec D8).
- **Backups:** a deployment-phase decision (ETL spec D16). Research: [`research/mysql-hosting-options-research-2026-11-08.md`](../research/mysql-hosting-options-research-2026-11-08.md).

**Before the first deployment** (production hardening; none of it is needed locally):

- Production settings: `NODE_ENV=production`; startup refuses a missing `FRONTEND_ORIGIN`; a `TRUST_PROXY` setting for the number of proxies in front of the API, without which every client shares one rate limit.
- Response headers: HSTS, and `Cache-Control: no-store` on account data.
- Database: connect to MySQL over TLS; give the app a user limited to its own schema (it still needs DDL there, because the pipeline creates and drops staging tables).
- Abuse protection: Firebase App Check in front of the API, Firebase API key limits and billing alerts (ADR-0040).
- Role-based permissions (owner, 2026-12-02): designed before deployment.
- Sign-in (hardening phase, with a separate limit on sign-in calls; ADR-0040): decide whether the token check uses `checkRevoked`, which costs a Firebase call per request, so a disabled account is refused before its token expires (up to an hour).
- More than one backend instance: keep rate-limit counts in a shared store; in memory, each instance counts separately.
- Platform connections: the disconnect-and-delete choice is built and verified before deployment to live users (ADR-0034); Sleeper live synchronization stays disabled until permission is recorded (Platform connections PI-R16).
- MCP access (E09): the [access-control spec](../specs/ff-mcp-access-control-spec.md) §7 passes, the local test identity is removed, and production trace rules are decided (O9).
- Dependency updates: Dependabot, which opens update pull requests on GitHub, or `npm outdated` and `npm audit` run by hand on a schedule.

## 8. Repositories and shared artifacts

| Repository | Holds | Deploys |
|---|---|---|
| `runpure-ff-planning` (this one) | PRDs, system design, ADRs, specs, research, templates, doc checks | Nothing |
| `runpure-ff-backend` | Express server: GraphQL API, pipeline, scheduler, backfill, `sql/` schema statements, `schema.graphql` | The backend process |
| `runpure-ff-frontend` | Next.js app; generated GraphQL types; the list of registered queries, copied to the backend with every query change (ADR-0016) | The frontend |
| `runpure-ff-ai-mcp` (E09 Phase 3; local only, not on GitHub yet) | Python MCP server, agent, tracing, evaluation; its registered operations, copied to the backend with every change (ADR-0044) | The MCP server. The agent stays on the owner's machine |

The backend and frontend are separate apps in separate repos (ADR-0008). The GraphQL schema file and the registered-operations files are the only artifacts shared between the code repos (ADR-0016, ADR-0044). The backend deploys first.

## 9. Trade-offs accepted

| Choice | Gives up | ADR |
|---|---|---|
| MySQL only, no raw files | Re-parsing an old download without fetching it again | ADR-0005 |
| One always-on backend process for API and jobs | Isolation between a heavy job and API response times, until jobs move to a worker | ADR-0008 |
| Hand-written SQL, no ORM, schema changes by hand | Generated types and automated migrations | ADR-0010, ADR-0011 |
| Browser calls the API directly | A private backend address; the API is public and must check every token | ADR-0014 |
| GraphQL | Simpler REST for Phase 1, free HTTP caching, status-code monitoring | ADR-0017 |
| Play-by-play and depth charts start in 2026 (no backfill) | Play-by-play analytics before 2026 | ADR-0013 |
| Placeholder projections | Trade-tool quality until the model ships | Projections & rankings PRD |
| Approval enforced only in the owner's agent | Third-party AI clients decide for themselves whether to ask before changing the watch list; reconsidered before league transactions | ADR-0044 |
| Own authorization server with a single-maintainer library | A hosted identity service's maintenance | ADR-0045 |

## 10. Risks and technical debt

The open register — distinct from §9's *accepted* trade-offs. Each item names its impact, the trigger to act, and where it is tracked. Execution lives in the designated tracker (GitHub Issues), never here.

| Item | Type | Impact | Mitigation / measure | Trigger to act · tracked where |
|---|---|---|---|---|
| MySQL backup approach undecided (ETL spec D16) | Risk and debt | User-owned rows are unrecoverable until solved; nflverse tables rebuild by backfill | Decide backups with the hosting pick; until then, local copies exist only on the dev machine | Closes with the hosting decision, now active · decision log item 4 |
| Platform write paths rely on unofficial APIs (Sleeper GraphQL, ESPN) and a gated Yahoo write scope | Risk (later phases) | Changes-phase features may be blocked, break without notice, or carry ToS exposure | Capability contract degrades to link-out, fail closed; write-gate suite before any platform write | Owner decisions open · decision log items 11, 12, 15; [2026-11-18 open-decisions review](reviews/2026-11-18-platform-integration-open-decisions.md) |
| One backend host is a single point of failure | Risk (accepted for one user) | Outage until restart; no data loss given backups above | Stateless process + MySQL job state make a second instance a deploy, not a rewrite (§3 rows 5–7) | Revisit at deployment and if users grow · §7 |
| Placeholder projection formula behind PROJ and ranks | Debt (decided interim) | Weak numbers until the model ships | Labeled as placeholder on every surface (Overview shared term) | Retired by the Projections phase · Projections & rankings PRD |
| A real Claude client has never signed in (only automated checks with a made-up user) | Risk (E09) | Phase 6 can't start; sign-in and exchange may need rework | Phase 0B test before Phase 6; D28 if it fails | Before E09 Phase 6 · Watch list and AI access PRD |
| JWT access tokens can't be revoked one at a time | Risk (E09 Phase 6) | Access can outlive a revocation by one backend-token lifetime | Short lifetimes; revoke the grant | Reviewer revocation, O8 · access-control spec §1.2 |
| On the owner's machine, replies with a length to MCP requests arrive with wrong framing: path `/mcp`, or any request with `Mcp-Protocol-Version` (2026-12-03). What does it is unknown | Risk (E09, local; worked around) | Local MCP traffic over a port could fail again | The MCP server sends chunked replies, which arrive intact; security software is never disabled | If it fails again, or another client or machine is used · MCP and agent spec §4.3 |
| The approval recheck isn't a lock: an entry added just before an approved clear is removed unseen | Risk (E09) | One entry lost without a report | Recheck after approval narrows the gap | A conditional write in the backend, if the owner asks · MCP and agent spec §6.1 |
| Injury history keeps one report per game week, with no report date since 2025 | Debt (data) | Changes inside a week can't be seen | Compare week to week and report gaps (owner, 2026-12-02) | Only if the owner asks for daily history · MCP and agent spec §2.4 |
| PRD targets largely Uncalibrated | Debt | Success measures unvalidated against real use | Two-label rule keeps the gap visible (templates §2) | Calibrate at the first live integration |
| Sleeper's Terms of Use (updated 2026-11-17) require written consent for automated access | Risk (Sleeper slice) | Live synchronization can't be enabled; account action is possible if used without consent | Build and test on fixtures; live switch off by default; owner pursuing Sleeper's approval | Owner records the outcome · Platform connections PRD, PI-R16 (D-018) |
| Frontend nav labels still read "Game day / Waivers & trades" | Debt | Built UI lags the 2026-11-18 PRD restructure | Two-line Nav change, already specified | Next frontend change · GitHub issue (nav labels) |

## 11. Growth triggers

- Second backend instance → the platform rate-limit budget moves to a shared store (ADR-0033, guardrail row 8).
- After the first hosted deployment → persistent, queryable monitoring (owner-approved target, 2026-12-01): frontend load and navigation times, time until data is visible, GraphQL and MySQL performance, platform latency and volume, caching, freshness, synchronization history and trends. Until then, structured application logs only, with no metrics tables (decision log item 7).
- More users → no redesign (§3): add backend instances, move jobs to a separate worker (ADR-0008's upgrade trigger), enlarge the database. Sign-up is already open (ADR-0040).
- Live board latency → server-sent-event subscriptions instead of polling (ADR-0017).
- Outside API clients → add depth, alias and cost limits alongside trusted documents (ADR-0017).
- Projections → the Projections & rankings model (its own phase, decided 2026-11-18); a separate modeling component if its compute outgrows the backend.

## 12. Change log

- **v2.19 (2026-12-03):** the MCP server sends chunked replies and works over a local port; the reply risk is restated, and the approval recheck's remaining gap is listed.
- **v2.18 (2026-12-03):** implementation started on ADR-0044 and ADR-0047: the four reads, MCP server, agent, traces and notebook are built, not merged and not deployed. The local-reply risk is restated from new evidence.
- **v2.17 (2026-12-02):** implementation started on ADR-0046: the watch list is built in the backend and frontend (E09 Phase 2), not merged.
- **v2.16 (2026-12-02):** E09 Phase 1: MCP server, agent, authorization server and watch list added throughout as planned (ADR-0039, ADR-0044 to ADR-0047). "Every request carries a Firebase token" now says browser requests (§3 row 2, §5). Registered operations come from more than the web app. First hosted release: free, and not waiting for league integration (§6). Risks and trade-offs added. The owner approved ADR-0044 to ADR-0047 the same day; token forms, lifetimes and key handling are provisional until Phase 6 (access-control spec §0.4).
- **v2.15 (2026-12-02):** implementation started on ADR-0021 and ADR-0040 to ADR-0043 (accounts and sign-in, built on the `auth` branches, not merged).
- **v2.14 (2026-12-02):** the owner's account decisions (ADR-0040 to ADR-0043): guardrail row 1, small-at-launch note, decisions table, not-decided list, data ownership, API access rule and pre-deployment list.
- **v2.13 (2026-12-01):** ADR-0039: the planned E09 MCP server reaches the backend with exchanged tokens; the browser's Firebase ID-token path is unchanged (API section).
- **v2.12 (2026-12-01):** ADR-0031 revised in place: explicit field mapping with no JSON or key-value storage; every scoring key and lineup position kept as rows, uninterpretable scoring keys flagged (league storage row).
- **v2.11 (2026-12-01):** ADR-0038: ADR-0028's load rules apply to the nflverse pipeline; platform cache tables remove obsolete rows after a fully validated response (decisions table, league storage row).
- **v2.10 (2026-12-01):** the owner's Sleeper integration decisions (ADR-0031 to ADR-0037): platform connections component and the Sleeper API in the diagram; per-resource freshness limits replace the 15-minute league target for the Sleeper slice, live tier deferred; guardrail rows 4, 5 and 8 say how platform connections meet them; decisions table, data ownership, error handling, egress, pre-deployment list, risk register and growth triggers (shared rate-limit store, post-deployment monitoring target) updated.

- **v2.9 (2026-11-27):** every table loaded by upsert with a quarterly reconciliation (ADR-0028); play-by-play and depth charts recorded from 2026 on, every season kept (ADR-0013 corrected). Loading row of §3 and the trade-off register updated.
- **v2.8 (2026-11-25):** the schema principles review's decisions (D1–D8, owner, 2026-11-23 to 2026-11-25) reflected: overlapping runs an accepted risk with in-run retries of the publishing transaction (§6 overlap note, guardrail list). The table-level changes (foreign keys, mapping and lookup tables, descriptor columns) are in the ETL spec v2.27, §7.2, which this document does not repeat.
- **v2.7 (2026-11-23):** at the owner's direction, pipeline runs are no longer coordinated; overlapping runs are handled by idempotent piece loads and next-run retry (ADR-0006, revised in place). *Claude's proposal, not confirmed by the owner:* each piece's ledger row written in its swap transaction. §5 data flow, §6 hard requirement 2, §6 overlap note and the guardrail table row updated.
- **v2.6 (2026-11-19):** §10 "Risks and technical debt" added (owner-approved, from the arc42 gap analysis in `research/sadd-template-best-practices-research-2026-11-19.md`, with the register's form matching arc42 §11 (prioritized, mitigation per item)); growth triggers and the change log renumbered to §11/§12; the SADD template in `governance/templates.md` §3 rewritten the same day with per-section include/exclude rules.
- **v2.5 (2026-11-19):** restructured as a standalone engineer reference at the owner's direction — table of contents added; change log moved here; sections reordered and renumbered (overview first, guardrail after requirements, hosting requirements and the pre-deployment hardening list under operations); internal references updated across the planning repo (frozen ADRs are never edited — their citations use the old numbering: old §0 → §3, old §3 → §4, old §4 → §5, old §5.5 → §6, old §6 → §8, old §8's pre-deployment list → §7). No decision or content change.
- **v2.4 (2026-11-19):** hosting and deployment requirements consolidated into their own section (now §6) — stack, deployables, hard runtime requirements, workload profile, owner constraints — assembled now that the hosting decision is active (owner, 2026-11-19); previously these facts sat scattered across the requirements, overview and the ETL spec.
- **v2.3 (2026-11-18):** aligned to the owner's PRD restructure: functional list uses the new feature set (Lineup management, Trades, News, Weather, Projections & rankings); snapshots row added to data ownership; sign-in cites ADR-0021; account-creation deferral cites decision-log open question 10; the projections growth trigger reflects the decided Projections phase; the load estimate's player-row figure replaced with the 2026-11-17 measurement (~6,900 served vs. the ~1,250 pre-build estimate).
- **v2.2 (2026-11-16):** frontend construction decisions added to the decisions table (ADR-0018 to ADR-0020, from the frontend specs `specs/ff-frontend-foundation-spec.md`, `specs/ff-player-explorer-spec.md`, `specs/ff-nfl-scores-and-schedule-spec.md`).
- **v2.1 (2026-11-10):** the pre-deployment hardening list added, from the 2026-11-10 security review of the backend setup script (owner: defer to the deployment phase).
- **v2.0 (2026-11-09):** rewritten to match the accepted ADRs (ADR-0001 to ADR-0017). Removed: DuckDB, the storage bucket and its snapshot layout, Parquet and mart files, GitHub Actions as the pipeline host, Postgres and SQLite, the single repository, and the medallion layer names. The guardrail's ten requirements are kept word for word as the owner set them; a new column says how each is met now.
- **v1.0–v1.4 (2026-11-05):** first drafts, written before the ADRs; superseded by v2.0.
