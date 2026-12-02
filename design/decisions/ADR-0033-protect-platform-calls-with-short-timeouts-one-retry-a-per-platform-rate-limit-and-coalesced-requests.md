# ADR-0033: Protect platform calls with short timeouts, one retry, a per-platform rate limit and coalesced duplicate requests

**Status:** Accepted
**Date:** 2026-12-01 (owner decisions in the Sleeper integration brief) · recorded 2026-12-01
**Implementation started:** 2026-12-01 (dated to the first implementing commit; added under the owner's standing authorization of 2026-11-17, reviewed in the planning PR; runpure-ff-backend branch platform-sleeper-client)
**Deciders:** William Sanchez
**Rules out:** distributed lock; circuit breaker; persistent retry queue

## Context

The blocking refresh ([ADR-0032](ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)) makes a user's request wait for the platform, so each platform call needs a firm time limit. Sleeper asks callers to stay under 1,000 requests a minute or risk an IP block ([research](../../research/sleeper-api-docs-and-terms-verification-2026-12-01.md) §1). The system design's guardrail row 8 requires one rate-limit budget per platform, not one per request or per user. Row 5 keeps state that matters out of process memory. The backend runs as one always-on process ([ADR-0008](ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md)), and its existing GraphQL rate limiter already counts in memory, with "keep rate-limit counts in a shared store" listed for when a second instance is added (system design §7).

## Decision

**Every platform call has a 5-second timeout per attempt, at most one automatic retry after about 500–1,000 ms with jitter, and a 12-second total budget. Calls pass through one per-platform rate limiter, and identical concurrent requests share one call. Both live in the backend process.**

- **Retry:** only transient network failures and HTTP 500, 502, 503 and 504. HTTP 400, 401, 403 and 404 are never retried.
- **HTTP 429:** honour `Retry-After`. If waiting would exceed the budget, fall back to the stored copy.
- **Coalescing:** concurrent requests for the same resource share one platform call.
- **Forced refresh cooldown:** at least 60 seconds between forced refreshes of the same resource.
- **Rate limit:** one budget per platform, below the platform's published limit.
- **On failure:** the last good data is kept. Database updates are atomic.
- **Logging:** structured log lines for each call's latency, retries, timeouts and outcome.
- Existing HTTP, transaction and logging code is reused where it fits.
- **Single instance:** the coalescing registry and the rate limiter live in process memory. This isn't an exception to guardrail row 5. Losing them on restart loses no data: freshness times, invalidation markers and cooldown times are kept in MySQL. When a second backend instance is added, the rate-limit budget moves to a shared store (guardrail row 8; system design §11).

## Options Considered

### Option A — Lightweight in-process safeguards (chosen)
| Dimension | Assessment |
|---|---|
| Worst-case wait for a user | 12 seconds, then the stored copy or "unavailable" |
| Platform protection | One budget per platform; no retry storms (one retry, none on client errors) |
| Infrastructure | None added |
| Multi-instance | Budget must move to a shared store at the second instance (a deploy change, not a redesign) |

### Option B — Distributed locks, circuit breakers and a persistent retry queue
Not chosen by the project owner: not needed for one instance and one user.

## Consequences

**Binding constraints:** no platform call is made outside the shared client. A coalesced result counts once against the budget.

**Easier:** predictable request latency. Simple to test with fixtures that simulate timeouts, 5xx, 429 and malformed bodies.

**Harder / to revisit:** with more than one instance, each counts its own budget until the shared store exists. Revisit when a second instance or a worker process is added, or if the platform starts returning 429 in normal use.

## Relationship to other decisions

- Serves [ADR-0032](ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md).
- Consistent with [ADR-0001](ADR-0001-design-for-multiple-users-from-day-one.md) and the system design's guardrail rows 5 and 8, as stated above.
- Depends on [ADR-0008](ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md) (one always-on process).
