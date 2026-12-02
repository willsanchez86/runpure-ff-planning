# ADR-0034: On disconnect, stop synchronizing and keep the imported data; offer deletion before public deployment

**Status:** Accepted
**Date:** 2026-12-01 (owner decision D-020, in the Sleeper integration brief) · recorded 2026-12-01
**Implementation started:** 2026-12-01 (dated to the first implementing commit; added under the owner's standing authorization of 2026-11-17, reviewed in the planning PR; runpure-ff-backend branch platform-sleeper-client: connection service with the generation guard, commit 4c392a0)
**Deciders:** William Sanchez

## Context

Decision-log open item 14 and the [2026-11-18 open-decisions review](../reviews/2026-11-18-platform-integration-open-decisions.md) OD4 asked what happens to synced league data when a user disconnects a platform. Sleeper's read path stores no credential: the connection is a public Sleeper user ID ([research](../../research/sleeper-api-docs-and-terms-verification-2026-12-01.md) §1). League data may be shared by more than one Runpure account (system design §3, row 6).

## Decision

**For the personal-use release, disconnecting stops synchronization at once, marks the connection inactive and keeps the imported data. Kept data is never presented as current. Reconnecting resumes authorized synchronization. Before the app is deployed to live users, users must be able to choose between disconnect-and-keep and disconnect-and-delete.**

- A request already in flight when the user disconnects must not make the connection active again.
- Disconnecting never removes shared NFL data or data that another authorized account relies on.
- Stored platform credentials, where a platform has them later, are deleted on disconnect (review OD4, option A, credential part). The Sleeper read path has none.
- Seasons already collected are kept in MySQL, separated by season. There is no separate archive.
- Keeping data remains subject to the platform's permission (PRD requirement PI-R16).
- **Public-deployment gate:** the disconnect-and-delete choice is built and verified before deployment to live users. It is not built in this slice.

## Options Considered

### Option A — Stop, mark inactive, keep the data (chosen for the personal-use release)
| Dimension | Assessment |
|---|---|
| Season history | Preserved for review and analytics |
| Truthfulness | Data marked not current after disconnect |
| Shared leagues | Other accounts unaffected |
| Privacy for other users | Deferred to the deletion choice required before public deployment |

### Option B — Delete synced data on disconnect (review OD4 option B)
Not chosen for the personal-use release. Becomes a user choice before public deployment.

### Option C — Keep credentials and flag the connection inactive (review OD4 option C)
Not chosen by the project owner.

## Consequences

**Binding constraints:** connection state is checked inside the same transaction that writes refreshed data, so a late result can't revive a disconnected connection. Every response from a disconnected connection says it is not current.

**Easier:** reconnecting is quick, and no history is lost. No deletion cascade is needed yet.

**Harder / to revisit:** retained data accumulates until the deletion choice exists. Deletion in shared leagues needs care (only rows no other account relies on). Revisit at the deployment-readiness review, or if the platform's terms limit retention.

## Relationship to other decisions

- Answers decision-log open item 14 for the personal-use release.
- Depends on [ADR-0031](ADR-0031-store-platform-league-data-in-mysql-by-resource-class.md) (what is stored) and [ADR-0001](ADR-0001-design-for-multiple-users-from-day-one.md) (account-scoped rows).
