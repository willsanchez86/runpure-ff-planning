# ADR-0032: Refresh league data on request with a blocking refresh and per-resource freshness limits; synchronize history daily on the existing scheduler

**Status:** Accepted
**Date:** 2026-12-01 (owner decisions in the Sleeper integration brief) · recorded 2026-12-01
**Implementation started:** 2026-12-01 (dated to the first implementing commit; added under the owner's standing authorization of 2026-11-17, reviewed in the planning PR; runpure-ff-backend branch platform-sleeper-client: refresh service and daily history job, commit 4c392a0)
**Deciders:** William Sanchez
**Rules out:** stale-while-revalidate; continuous polling

## Context

The Platform connections PRD set one freshness target for all league data outside games: "no more than 15 minutes old" (owner-approved 2026-11-09, uncalibrated), plus 60 seconds during games. None of the platforms push changes ([research](../../research/platform-apis-sleeper-yahoo-espn-research-2026-11-18.md) §4), so meeting that target would mean polling every connected league all the time. The backend already runs a node-cron scheduler inside its always-on process ([ADR-0008](ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md)).

## Decision

**Ordinary league data is refreshed only when the app asks for it: if the stored copy is older than its freshness limit, the request waits for a fresh read from the platform. History (completed matchups, past lineups and scores, transactions) is synchronized once a day by the existing scheduler. Nothing polls continuously.**

**Freshness limits** (checked when the data is requested; they don't keep stored data fresh on their own):

| Resource | Limit |
| --- | --- |
| Current rosters and starters | 5 minutes |
| Current matchup scores | 5 minutes |
| Standings and recent transactions | 15 minutes |
| League discovery and team membership | 30 minutes |
| League settings and scoring | 30 minutes |
| NFL season and week state | 24 hours |
| Completed historical results | 24 hours |
| Earlier current-season transactions | Daily reconciliation |
| Full player list | At most once a day, only when needed |

**Blocking refresh.** When the API is asked for a resource:
1. Check its last successful retrieval time against its limit.
2. Fresh: serve the stored copy.
3. Stale or absent: read from the platform.
4. Validate, normalize and update the store in one transaction.
5. Return the fresh data.

If the read fails, return the last good copy marked stale with the error. With no usable copy, report the resource unavailable, never an invented empty list. Serving stale data while refreshing in the background (stale-while-revalidate) is not used.

**Frontend triggers** for those requests: sign-in or re-authentication, a browser refresh, page navigation, choosing a league, the tab regaining focus, and an explicit refresh. No timed polling from the frontend.

**First import.** Usable current data comes first: league discovery and configuration, teams and managers, complete current rosters and starters, this week's matchups and transactions. Earlier weeks of the current season (matchups, past lineups, player scores, transactions) are then imported in the background and never block access to the league. No import-progress API is required.

**Daily synchronization** collects the current season's matchup results, historical scores, platform-supplied past lineups and player scores, observed transactions and corrections. It never takes independent roster or settings snapshots.

**Transaction-driven invalidation.** When a new or changed completed transaction that alters a roster is seen, that league's roster cache is marked stale at once. The next authorized roster request refreshes it, whatever its age. Seeing a transaction doesn't trigger a roster read by itself. An overlapping refresh that started before the invalidation must not mark the roster fresh again.

**Live game-day synchronization stays deferred.** The 60-second live target remains in the PRD's history, not built.

## Options Considered

### Option A — On-request blocking refresh with per-resource limits, plus a daily history job (chosen)
| Dimension | Assessment |
|---|---|
| Platform load | Proportional to use; nothing runs for leagues nobody is looking at |
| Truthfulness | A response is either fresh, explicitly stale with an error, or unavailable |
| Infrastructure | The existing scheduler and MySQL; no worker, queue or push channel |
| Latency | A stale read waits for the platform (bounded by [ADR-0033](ADR-0033-protect-platform-calls-with-short-timeouts-one-retry-a-per-platform-rate-limit-and-coalesced-requests.md)'s 12-second budget) |

### Option B — Uniform 15-minute freshness kept by continuous polling (the original PRD target)
Superseded by the owner for this slice. Polls leagues nobody is viewing.

### Option C — Stale-while-revalidate
Not chosen by the project owner.

## Consequences

**Binding constraints:** every cached resource stores its last successful retrieval and its last attempt separately. The roster cache has an invalidation marker that a refresh can't overwrite with an older result. The daily job has its own entry point that the scheduler only calls ([ADR-0008](ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md)).

**Easier:** no background traffic for idle leagues. No new infrastructure. Health states follow directly from the stored times.

**Harder / to revisit:** the first view after a stale period waits for the platform. Data can be older than the limit while nobody is looking, and the limit doesn't promise otherwise. Revisit when live game-day synchronization is scheduled, or if measured stale-request latency is a problem.

## Relationship to other decisions

- Changes the Platform connections PRD's uniform 15-minute target for this slice (the original target stays in the PRD's history) and leaves its 60-second live target deferred.
- Depends on [ADR-0008](ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md) (the in-process scheduler) and [ADR-0031](ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) (which resources are cached).
- Works with [ADR-0033](ADR-0033-protect-platform-calls-with-short-timeouts-one-retry-a-per-platform-rate-limit-and-coalesced-requests.md) (how each platform read is bounded) and [ADR-0019](ADR-0019-call-the-graphql-api-through-a-hand-written-request-layer-with-tanstack-query-for-caching.md) (the frontend triggers are TanStack Query refetches).
- Leaves decision-log open item 13 (where the live tier runs) open and deferred.
