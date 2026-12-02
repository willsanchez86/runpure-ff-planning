# Implementation Spec — Watch List

**The watch list in the backend (E09.1) and the Player explorer (E09.2): table, GraphQL operations, stars and the watched-only filter.**

**Date:** 2026-12-02 · **Version:** v1.1 · **Status:** Approved (owner, 2026-12-02). Built 2026-12-02 on the `e09-phase2-watch-list` branches, not merged (§7).
**Implements:** [`prds/feature-watch-list-and-ai-access.md`](../prds/feature-watch-list-and-ai-access.md) WA-01 to WA-04; [`prds/feature-player-explorer.md`](../prds/feature-player-explorer.md) (stars, watched-only filter).
**Builds on:** [player explorer spec](ff-player-explorer-spec.md), [frontend foundation spec](ff-frontend-foundation-spec.md) §5–§6.
**Code inspected:** backend `7522d79`, frontend `6cd2e23` (2026-12-02).

## 0. Decisions

### 0.1 Owner decisions

| Source | What it means here |
|---|---|
| [ADR-0046](../design/decisions/ADR-0046-keep-one-league-agnostic-watch-list-per-account.md) (D1–D3; owner, 2026-12-02) | One list per account; players and team defenses; no league |
| Owner, 2026-12-02 | Signed-out users get nothing; existing sign-in gates stay; no endpoint becomes public |
| Owner, 2026-12-02 | No saved-view integration of any kind |
| [ADR-0016](../design/decisions/ADR-0016-define-the-api-contract-in-the-graphql-schema.md), [ADR-0017](../design/decisions/ADR-0017-use-graphql-for-the-backend-api.md) | Additive contract; registered operations; ownership checked in services |

### 0.2 Details approved by the owner (2026-12-02)

Proposed by Claude, approved as first-release details.

| ID | Section | Detail |
|---|---|---|
| W1 | §2 | Table `user_watch_list`; a player reference or a team reference |
| W2 | §3 | Operation names; add and remove accept 1–50 IDs and are all-or-nothing |
| W3 | §3.3 | Watchable positions are those the Player explorer lists (QB, RB, WR, TE, K, DEF) |
| W4 | §3.3 | At most 500 entries per account |
| W5 | §4 | Star in the row and on the card; optimistic update; filter in the Columns & filters panel |
| W6 | §4.3 | The filter is session state: it is not remembered between visits |

## 1. Scope

**In:** one table, one query, three mutations, the star toggle, the watched-only filter.
**Out:** notes, tags, several lists, alert rules, saved views, any league feature, and a watch-list page.

## 2. Database

`sql/0020_user_watch_list.sql`, applied by hand ([ADR-0011](../design/decisions/ADR-0011-apply-schema-changes-by-hand-with-no-migration-tool.md)) after `0019_accounts.sql`. If another migration takes 0020 first, this one takes the next number.

```sql
CREATE TABLE user_watch_list (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id    VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  gsis_id    VARCHAR(10) CHARACTER SET ascii COLLATE ascii_bin NULL,
  team_abbr  VARCHAR(4)  CHARACTER SET ascii NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_user_watch_list_player (user_id, gsis_id),
  UNIQUE KEY uq_user_watch_list_team (user_id, team_abbr),
  CONSTRAINT fk_user_watch_list_user   FOREIGN KEY (user_id)   REFERENCES users (user_id) ON DELETE CASCADE,
  CONSTRAINT fk_user_watch_list_player FOREIGN KEY (gsis_id)   REFERENCES player (gsis_id)  ON DELETE RESTRICT,
  CONSTRAINT fk_user_watch_list_team   FOREIGN KEY (team_abbr) REFERENCES team (team_abbr) ON DELETE RESTRICT,
  CONSTRAINT ck_user_watch_list_one_reference CHECK ((gsis_id IS NULL) <> (team_abbr IS NULL))
) ENGINE = InnoDB;
```

- **Account key:** the Firebase uid, `VARCHAR(50)` ([ADR-0042](../design/decisions/ADR-0042-use-the-firebase-uid-as-the-account-id.md)). **Depends on** migration 0019 of the [accounts spec](ff-accounts-and-sign-in-spec.md): on the backend's `main` since 2026-12-02 (`270821c`); the key types above match it. Check them again when this migration is written.
- **Uniqueness:** MySQL allows repeated NULLs in a unique key, so each key applies only to its own kind.
- **Ingestion:** `player` and `team` are loaded by upsert and are never reconciled, so no load deletes a referenced row ([ADR-0028](../design/decisions/ADR-0028-load-every-table-by-upsert-and-reconcile-removed-rows-quarterly.md), `reconcile.service.ts`). `RESTRICT` protects against anything else.
- **Rollback:** `DROP TABLE user_watch_list`, after deploying a backend without the feature. It deletes users' lists, so back up first.
- **Verification:** build a throwaway MySQL 8.4 from `sql/` in order (as CI does), then check each key, the CHECK, and the cascade. Never against the owner's data without permission.

## 3. Backend

New module `src/modules/watchlist/` (graphql, service, model), in the existing layers.

### 3.1 Contract

```graphql
enum WatchListKind { PLAYER TEAM_DEFENSE }

"One entry of the signed-in account's watch list."
type WatchListEntry {
  playerId: ID!        # gsis_id, or DEF-<team>
  kind: WatchListKind!
  name: String!
  position: String!
  team: String
  addedAt: String!     # ISO-8601 UTC
}

type WatchListChange {
  changed: [ID!]!      # entries this call added or removed
  unchanged: [ID!]!    # already present (add) or not present (remove)
  watchList: [WatchListEntry!]!   # the list after the call
}

type Query    { watchList: [WatchListEntry!]! }
type Mutation {
  addToWatchList(playerIds: [ID!]!): WatchListChange!
  removeFromWatchList(playerIds: [ID!]!): WatchListChange!
  clearWatchList: WatchListChange!
}
```

Order: `addedAt`, then `playerId`. The list is capped (§3.3), so it isn't paged.

### 3.2 Ownership

- The account is `ctx.user.id`. No argument carries a user ID.
- Every statement has `user_id = ?` bound. All values are bound parameters.
- The local sign-in bypass account (`local-dev`) is refused writes with `ACCOUNT_REQUIRED`, as platform connections do, and reads an empty list.

### 3.3 Rules

| Case | Result |
|---|---|
| ID form | `DEF-` + 2 or 3 capital letters is a team defense; anything else is looked up as a player. 1–16 characters |
| 0 or more than 50 IDs in one call | `BAD_INPUT` |
| **Add:** any ID unknown, or a player outside the watchable positions (W3) | `NOT_FOUND` with `extensions.playerIds`; **nothing** in the call is applied |
| Adding an entry already present, or the same ID twice in a call | One entry; listed once, in `unchanged` if it was present before |
| **Remove:** an ID not on the list, including one that exists nowhere | `unchanged`; not an error |
| The list would exceed 500 | `LIMIT_REACHED`; nothing applied |
| Clear | Every entry of this account goes; `changed` lists them |

- **Add** runs in one transaction: lock the account's `users` row, validate, count, insert the missing entries. The lock makes the cap and concurrent adds correct. `ON DUPLICATE KEY UPDATE` is not used (two unique keys).
- **Remove** and **clear** are single transactions.
- Error shape: `GraphQLError` with `extensions.code`, as the platform module has.
- A player who later leaves the served list (retired, for example) stays on the watch list and stays readable.

### 3.4 Registered operations

The frontend's operations enter `persisted/frontend.json`; the backend deploys first (ADR-0016). The MCP server's copies are in the [MCP spec](ff-mcp-and-agent-spec.md) §3.

## 4. Frontend

### 4.1 Stars

- The disabled ★ in the player row (`PlayersTable.tsx`) and card hero (`PlayerCard.tsx`) become buttons with `aria-pressed` and a name: "Add {player} to watch list" / "Remove {player} from watch list". Filled means watched; shape and label carry the meaning, not color alone.
- A click never opens the card or triggers the row.
- Optimistic: the star changes at once and goes back, with a message, if the call fails. While a call for that player is running, its star ignores clicks.
- Team-defense rows work the same way. The **+** stays a disabled stub.

### 4.2 Data

- One `watchList` query through `useGql`, fetched once and updated from each mutation's reply. **A late reply never overwrites newer state:** when changes to different players overlap, an older reply, or a query started before a change, must not undo a newer one. A page refresh fetches again, which is how a change made through the MCP server appears.
- Cleared when the Firebase user changes or ends (`queryClient.clear()`, [accounts spec](ff-accounts-and-sign-in-spec.md) §5.5), so one account never sees another's list.
- If the query fails, stars and the filter are disabled with an explanation and a retry. A failed load never looks like an empty list.
- Sample mode keeps the list in memory, marked as sample.

### 4.3 Watched-only filter

- The disabled Watchlist checkbox in Columns & filters (`ColumnsModal.tsx`) becomes **Watched only**: draft and Apply as the other filters, counted in the badge, reset by Clear all.
- It combines with the other filters and follows the season shown.
- With no other filter, the table shows exactly the watched entries that are in the season's list. If some aren't, the result line adds "N watched players aren't in the {season} list", so none disappears silently.
- Nothing watched: "You haven't starred anyone yet", not the generic no-matches text.
- Session state only: not in remembered settings, not in any saved view.

## 5. Tests and acceptance

| # | Done when | Check |
|---|---|---|
| WL-1 | Two accounts never see or change each other's list, in queries and all mutations | Backend integration, two accounts |
| WL-2 | Unknown player, unknown team (`DEF-ZZZ`), non-watchable position: rejected, nothing applied | Backend integration |
| WL-3 | Adding twice, in one call or at the same time, leaves one entry | Backend integration, concurrent |
| WL-4 | Removing an absent entry changes nothing and reports it | Backend integration |
| WL-5 | Clear empties only the caller's list | Backend integration |
| WL-6 | Players and team defenses: add, read, remove by the same IDs | Backend integration |
| WL-7 | SQL-like text as an ID, over-long IDs, 0 and 51 IDs, 501 entries: refused, nothing changed | Negative tests |
| WL-8 | No token: 401. Token with no account: refused with `ACCOUNT_REQUIRED`. Bypass account: cannot write | Negative tests |
| WL-9 | A hash that isn't registered is refused; the three mutations and the query are registered | Contract test |
| WL-10 | A re-ingest of players and teams leaves the list intact | Integration |
| WL-11 | Star persists across reload and on a second session for the same account | Frontend and integration |
| WL-12 | Watched-only shows exactly the watched entries; note for those not in the season; empty state | Frontend |
| WL-13 | A failed call rolls the star back with a message; a failed load isn't shown as empty; replies arriving out of order leave the newest state | Frontend |
| WL-14 | Changing user clears the list | Frontend |
| WL-15 | An MCP change appears in the app after refresh, and the reverse (WA-04) | **Phase 3 exit** (owner, 2026-12-02): needs the MCP server |

Existing checks in both repositories must also pass.

**WL-15 (owner, 2026-12-02):** Phase 2 may close without it, because the MCP server doesn't exist yet. It has not been run. It is required, and must pass, before Phase 3 closes.

## 6. Build order

1. Backend: migration, module, tests, contract, registered operations.
2. Frontend: contract pull, stars, filter, tests.
3. Verify WL-1 to WL-14. Reconcile the [player explorer spec](ff-player-explorer-spec.md).

## 7. Build record (2026-12-02)

| What | Result |
|---|---|
| Migration 0020 | Key types match `users`, `player` and `team` after 0019. Applied only to isolated test databases |
| WL-1 to WL-11 (backend part) | Pass: backend suite 178 of 178 on a throwaway MySQL 8.4 |
| WL-11 to WL-14 (frontend) | Pass: frontend suite 113 of 113; format, lint, typecheck and build pass |
| WL-11, WL-12, WL-13 in a real browser | Pass, 9 of 9: Chrome, the built app, the real GraphQL server and SQL, real NFL data in an isolated database. Only the Firebase token check was replaced, by a synthetic account |
| With a real Firebase sign-in | NOT RUN |
| WL-15 | NOT RUN. Phase 3 exit |

Details settled while building:

- **Late replies (§4.2):** a reply changes only the IDs it names. A list read that overlapped a change is read again.
- **After a failed change (§4.1):** the saved list is loaded again, because the change may have reached the server.
- **IDs are compared exactly**, so a trailing space is a different ID. An ID that isn't 1 to 16 printable ASCII characters is `BAD_INPUT`.
- **`ClearWatchList` is registered but no screen uses it.**
- **Existing safety tests** list the new table, its three foreign keys and its delete. A test limits that delete to the account's own rows.
- **The team table holds old codes** (LAR, OAK, SD, STL), so the explorer lists those team defenses and they can be starred. Unchanged here.
