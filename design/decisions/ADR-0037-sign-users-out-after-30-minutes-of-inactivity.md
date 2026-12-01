# ADR-0037: Sign users out after 30 minutes of inactivity

**Status:** Accepted
**Date:** 2026-12-01 (owner decision for tracker F03, in the Sleeper integration brief) · recorded 2026-12-01
**Deciders:** William Sanchez

## Context

Sign-in uses Firebase Authentication ([ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md), [ADR-0021](ADR-0021-sign-in-with-google-and-passwordless-email-link.md)). Firebase keeps a browser signed in indefinitely by refreshing hour-long ID tokens in the background. Sign-out already clears the frontend's cached account data (`queryClient.clear()`, frontend foundation spec §5). With connected leagues, the app will hold account-specific league data.

## Decision

**A user is signed out after 30 minutes without interaction and must sign in again. The timer slides: each user interaction resets it; automated requests and background token refreshes do not.**

- Enforced through the existing Firebase sign-in, with enforcement on the backend as well as in the frontend. The mechanism is designed in the frontend foundation spec and the backend spec when the work is scheduled.
- On timeout, the frontend clears its cached account data, as on sign-out.
- Signing in again triggers the normal GraphQL data retrieval (and with it the league refresh triggers of [ADR-0032](ADR-0032-refresh-league-data-on-request-with-a-blocking-refresh-and-per-resource-freshness-limits.md)).
- **Documented now, built later.** Not part of the Sleeper integration.

## Options Considered

### Option A — 30-minute sliding inactivity timeout (chosen)
| Dimension | Assessment |
|---|---|
| Unattended browser | Signed out after 30 idle minutes |
| Active use | Never interrupted |
| Infrastructure | Existing Firebase sign-in |

### Option B — Fixed session lifetime
Not chosen by the project owner.

## Consequences

**Binding constraints:** background polling or token refresh must never count as activity.

**Easier:** account data isn't left open on an idle machine.

**Harder / to revisit:** the backend needs a way to tell real interaction from automated requests. Designed when built.

## Relationship to other decisions

- Depends on [ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md) and [ADR-0021](ADR-0021-sign-in-with-google-and-passwordless-email-link.md).
- Consistent with [ADR-0001](ADR-0001-design-for-multiple-users-from-day-one.md).
