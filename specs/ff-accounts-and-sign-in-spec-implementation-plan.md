# Accounts and Sign-in — Implementation Plan

**Date:** 2026-12-02 · **Status:** Approved (owner, 2026-12-02), with [the spec](ff-accounts-and-sign-in-spec.md) it builds. Built 2026-12-02 on the `auth` branches (backend `c83824c`, frontend `36b71eb`) and merged (backend PR #11, frontend PR #2). **This plan is a record of that build, not of the current code.** Later changes the code below doesn't show: since 2026-12-02 (owner) the Firebase key comes from `FIREBASE_SERVICE_ACCOUNT` instead of a key file's path; since spec v1.2 (owner, 2026-12-06) `AUTH_MODE`, `LOCAL_DEV_USER` and the frontend's sample session are removed, and server faults in the token check answer 500. Where this plan and the spec differ, the spec wins. Section V and the browser check (F7 step 3) are not done.
**Branch:** `auth` in each repo · **Acceptance:** A1–A14, spec §8.

**This code has been run.** On 2026-12-02 it was built in throwaway copies of backend `7522d79` and frontend `6cd2e23`, outside the repos.

| Check | Result |
|---|---|
| Backend type check and lint | Pass |
| Backend tests, on a throwaway database built from `sql/0001`–`0019` | 165 of 165 pass |
| Migration 0019 with data already in the tables | Data kept |
| Frontend type check, lint, formatting, production build | Pass |
| Frontend tests | 100 of 100 pass |
| Real Google and email-link sign-in | Not run. Needs the Firebase setup (§V) |

**How to use it:** do the steps in order. Each gives the file, what to do, and the code (click to open). `Changes` blocks show lines to remove (`-`) and add (`+`).

**What gets built**

| Decision | Steps |
|---|---|
| Firebase ID is the account ID, `VARCHAR(50)`; table names | B1, B2 |
| No account means blocked, except the sign-in call | B3 |
| Every sign-in calls the backend; it creates the account and records the login | B4 |
| Retries; failed sign-ins sent again | F2, F3 |
| Bad token signs out; saved data cleared when the user changes | F1, F3 |
| Disabled button with spinner | F4, F5 |
| Email link: automatic in the same browser, asks for the email elsewhere | F2, F6 |
| "Account isn't set up" and "Couldn't check your account" | F4 |

---

# Backend

## B1 — Database

- [x] **1.** Create `sql/0019_accounts.sql` with this script.

<details><summary>Script: <code>sql/0019_accounts.sql</code></summary>

```sql
-- 1. user_platforms.user_id becomes the Firebase uid (rows kept).
ALTER TABLE platform_connection
  ADD COLUMN firebase_user_id VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NULL AFTER user_id;
UPDATE platform_connection c JOIN users u ON u.id = c.user_id SET c.firebase_user_id = u.firebase_uid;
ALTER TABLE platform_connection
  DROP FOREIGN KEY fk_platform_connection_user,
  DROP FOREIGN KEY fk_platform_connection_platform_user,
  DROP CHECK ck_platform_connection_disconnected,
  DROP INDEX uq_platform_connection_account,
  DROP COLUMN user_id;

-- 2. users: the Firebase uid is the primary key.
ALTER TABLE users
  MODIFY COLUMN id INT UNSIGNED NOT NULL,
  DROP PRIMARY KEY,
  DROP INDEX uq_users_firebase_uid;
ALTER TABLE users
  DROP COLUMN id,
  CHANGE COLUMN firebase_uid user_id VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NOT NULL FIRST,
  MODIFY COLUMN created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ADD PRIMARY KEY (user_id);

-- 3. platform_connection -> user_platforms.
RENAME TABLE platform_connection TO user_platforms;
ALTER TABLE user_platforms
  CHANGE COLUMN firebase_user_id user_id VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NOT NULL AFTER id,
  RENAME INDEX ix_platform_connection_platform_user TO ix_user_platforms_platform_user,
  ADD UNIQUE KEY uq_user_platforms_account (user_id, source_code, source_user_id),
  ADD CONSTRAINT fk_user_platforms_user FOREIGN KEY (user_id) REFERENCES users (user_id) ON DELETE CASCADE,
  ADD CONSTRAINT fk_user_platforms_platform_user FOREIGN KEY (source_code, source_user_id)
    REFERENCES platform_user (source_code, source_user_id) ON DELETE RESTRICT,
  ADD CONSTRAINT ck_user_platforms_disconnected CHECK ((status = 'inactive') = (disconnected_at IS NOT NULL));

-- 4. platform_user_league -> user_leagues (name only).
RENAME TABLE platform_user_league TO user_leagues;
ALTER TABLE user_leagues
  DROP FOREIGN KEY fk_platform_user_league_platform_user,
  DROP FOREIGN KEY fk_platform_user_league_league;
ALTER TABLE user_leagues
  RENAME INDEX ix_platform_user_league_league TO ix_user_leagues_league,
  ADD CONSTRAINT fk_user_leagues_platform_user FOREIGN KEY (source_code, source_user_id)
    REFERENCES platform_user (source_code, source_user_id) ON DELETE RESTRICT,
  ADD CONSTRAINT fk_user_leagues_league FOREIGN KEY (league_id, source_code)
    REFERENCES fantasy_league (id, source_code) ON DELETE CASCADE;

-- 5. user_logins: one row per sign-in.
CREATE TABLE user_logins (
  id           BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id      VARCHAR(50) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  signed_in_at DATETIME NOT NULL,
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_user_logins_sign_in (user_id, signed_in_at),
  CONSTRAINT fk_user_logins_user FOREIGN KEY (user_id) REFERENCES users (user_id) ON DELETE CASCADE
) ENGINE = InnoDB;
```

</details>

- [x] **2.** In `sql/README.md`, add after the `0017` paragraph:

> `0018_platform_connections.sql` adds the platform tables. `0019_accounts.sql` makes the Firebase uid the account ID, renames two platform tables and adds `user_logins` (ADR-0041 to ADR-0043). The old code can't run on the new tables: stop the backend, take a backup, run `0019`, then start the new backend.

## B2 — Account ID and table names

- [x] **1.** In `src/modules/platform/`, rename `platform_connection` to `user_platforms`, and `platform_user_league` to `user_leagues`.
- [x] **2.** In the same files, make every Runpure `userId` a `string`. Lock `users` by `user_id`.
- [x] **3.** In `connection.service.ts`, compare the user with the local bypass user instead of ID `0`.

<details><summary>Changes: <code>src/modules/platform/model/connection.model.ts</code></summary>

```diff
@@ -1,2 +1,2 @@
-/** platform_connection reads and writes (planning spec ff-platform-integration-spec §2.2, §2.3, §5.6;
+/** user_platforms reads and writes (planning spec ff-platform-integration-spec §2.2, §2.3, §5.6;
  * ADR-0034). The table has two unique keys, so it is written by explicit insert and update after a locking
@@ -8,3 +8,3 @@
   id: number;
-  userId: number;
+  userId: string;
   sourceCode: string;
@@ -26,3 +26,3 @@
   id: number;
-  user_id: number;
+  user_id: string;
   source_code: string;
@@ -44,3 +44,3 @@
        c.sync_attempt_at, c.sync_success_at, c.sync_error_at, c.sync_error_code, c.sync_season, u.username, u.display_name
-  FROM platform_connection c JOIN platform_user u ON u.source_code = c.source_code AND u.source_user_id = c.source_user_id`;
+  FROM user_platforms c JOIN platform_user u ON u.source_code = c.source_code AND u.source_user_id = c.source_user_id`;
 
@@ -68,3 +68,3 @@
 /** The viewer's connections, active and inactive (authorization: by user_id only). */
-export async function findConnectionsForUser(db: Pool | PoolConnection, userId: number): Promise<ConnectionRecord[]> {
+export async function findConnectionsForUser(db: Pool | PoolConnection, userId: string): Promise<ConnectionRecord[]> {
   const [rows] = await db.query<ConnectionRow[]>(`${SELECT} WHERE c.user_id = ? ORDER BY c.id`, [userId]);
@@ -74,3 +74,3 @@
 /** One of the viewer's connections; undefined when absent or another account's (spec §6.5). */
-export async function findConnectionForUser(db: Pool | PoolConnection, connectionId: number, userId: number, lock = false): Promise<ConnectionRecord | undefined> {
+export async function findConnectionForUser(db: Pool | PoolConnection, connectionId: number, userId: string, lock = false): Promise<ConnectionRecord | undefined> {
   const [rows] = await db.query<ConnectionRow[]>(`${SELECT} WHERE c.id = ? AND c.user_id = ?${lock ? ' FOR UPDATE' : ''}`, [connectionId, userId]);
@@ -82,3 +82,3 @@
   const [rows] = await db.query<ConnectionRow[]>(
-    `${SELECT} JOIN platform_user_league pul ON pul.source_code = c.source_code AND pul.source_user_id = c.source_user_id
+    `${SELECT} JOIN user_leagues pul ON pul.source_code = c.source_code AND pul.source_user_id = c.source_user_id
       WHERE pul.league_id = ? AND pul.left_at IS NULL AND c.status = 'active'`,
@@ -101,3 +101,3 @@
   connection: PoolConnection,
-  userId: number,
+  userId: string,
   sourceCode: string,
@@ -107,3 +107,3 @@
   const [found] = await connection.query<ExistingRow[]>(
-    'SELECT id, generation FROM platform_connection WHERE user_id = ? AND source_code = ? AND source_user_id = ? FOR UPDATE',
+    'SELECT id, generation FROM user_platforms WHERE user_id = ? AND source_code = ? AND source_user_id = ? FOR UPDATE',
     [userId, sourceCode, sourceUserId],
@@ -113,3 +113,3 @@
     const [result] = await connection.query<ResultSetHeader>(
-      `INSERT INTO platform_connection (user_id, source_code, source_user_id, link_method, status, generation, connected_at)
+      `INSERT INTO user_platforms (user_id, source_code, source_user_id, link_method, status, generation, connected_at)
        VALUES (?, ?, ?, 'username', 'active', 1, ?)`,
@@ -121,3 +121,3 @@
   await connection.query(
-    "UPDATE platform_connection SET status = 'active', generation = ?, connected_at = ?, disconnected_at = NULL WHERE id = ? AND generation = ?",
+    "UPDATE user_platforms SET status = 'active', generation = ?, connected_at = ?, disconnected_at = NULL WHERE id = ? AND generation = ?",
     [generation, at, existing.id, existing.generation],
@@ -136,6 +136,6 @@
  */
-export async function lockAccountConnections(connection: PoolConnection, userId: number, sourceCode: string): Promise<string[]> {
-  await connection.query('SELECT id FROM users WHERE id = ? FOR UPDATE', [userId]);
+export async function lockAccountConnections(connection: PoolConnection, userId: string, sourceCode: string): Promise<string[]> {
+  await connection.query('SELECT user_id FROM users WHERE user_id = ? FOR UPDATE', [userId]);
   const [rows] = await connection.query<ActiveRow[]>(
-    "SELECT source_user_id FROM platform_connection WHERE user_id = ? AND source_code = ? AND status = 'active'",
+    "SELECT source_user_id FROM user_platforms WHERE user_id = ? AND source_code = ? AND status = 'active'",
     [userId, sourceCode],
@@ -146,5 +146,5 @@
 /** The number of the account's active connections on a platform (the pre-check before any outbound call). */
-export async function countActiveConnections(db: Pool | PoolConnection, userId: number, sourceCode: string): Promise<number> {
+export async function countActiveConnections(db: Pool | PoolConnection, userId: string, sourceCode: string): Promise<number> {
   const [rows] = await db.query<RowDataPacket[]>(
-    "SELECT COUNT(*) AS n FROM platform_connection WHERE user_id = ? AND source_code = ? AND status = 'active'",
+    "SELECT COUNT(*) AS n FROM user_platforms WHERE user_id = ? AND source_code = ? AND status = 'active'",
     [userId, sourceCode],
@@ -155,5 +155,5 @@
 /** Disconnects under the generation guard (spec §5.6): inactive, disconnected_at, generation + 1. Nothing deleted. */
-export async function deactivateConnection(connection: PoolConnection, connectionId: number, userId: number, generation: number, at: Date): Promise<boolean> {
+export async function deactivateConnection(connection: PoolConnection, connectionId: number, userId: string, generation: number, at: Date): Promise<boolean> {
   const [result] = await connection.query<ResultSetHeader>(
-    "UPDATE platform_connection SET status = 'inactive', disconnected_at = ?, generation = generation + 1 WHERE id = ? AND user_id = ? AND generation = ?",
+    "UPDATE user_platforms SET status = 'inactive', disconnected_at = ?, generation = generation + 1 WHERE id = ? AND user_id = ? AND generation = ?",
     [at, connectionId, userId, generation],
@@ -172,3 +172,3 @@
     ? await db.query<ResultSetHeader>(
-        'UPDATE platform_connection SET sync_attempt_at = ?, sync_error_at = ?, sync_error_code = ?, sync_season = ? WHERE id = ? AND generation = ?',
+        'UPDATE user_platforms SET sync_attempt_at = ?, sync_error_at = ?, sync_error_code = ?, sync_season = ? WHERE id = ? AND generation = ?',
         [outcome.attemptAt, outcome.attemptAt, outcome.errorCode, outcome.season, connectionId, generation],
@@ -176,3 +176,3 @@
     : await db.query<ResultSetHeader>(
-        'UPDATE platform_connection SET sync_attempt_at = ?, sync_success_at = ?, sync_error_at = NULL, sync_error_code = NULL, sync_season = ? WHERE id = ? AND generation = ?',
+        'UPDATE user_platforms SET sync_attempt_at = ?, sync_success_at = ?, sync_error_at = NULL, sync_error_code = NULL, sync_season = ? WHERE id = ? AND generation = ?',
         [outcome.attemptAt, outcome.successAt ?? outcome.attemptAt, outcome.season, connectionId, generation],
```

</details>

<details><summary>Changes: <code>src/modules/platform/model/league.model.ts</code></summary>

```diff
@@ -225,3 +225,3 @@
       connection,
-      'platform_user_league',
+      'user_leagues',
       ['source_code', 'source_user_id', 'league_id', 'left_at'],
@@ -232,3 +232,3 @@
   const [stale] = await connection.query<LinkRow[]>(
-    `SELECT pul.league_id FROM platform_user_league pul JOIN fantasy_league fl ON fl.id = pul.league_id
+    `SELECT pul.league_id FROM user_leagues pul JOIN fantasy_league fl ON fl.id = pul.league_id
       WHERE pul.source_code = ? AND pul.source_user_id = ? AND fl.season = ? AND pul.left_at IS NULL`,
@@ -239,3 +239,3 @@
   if (departed.length > 0) {
-    await connection.query('UPDATE platform_user_league SET left_at = ? WHERE source_code = ? AND source_user_id = ? AND league_id IN (?)', [
+    await connection.query('UPDATE user_leagues SET left_at = ? WHERE source_code = ? AND source_user_id = ? AND league_id IN (?)', [
       at,
```

</details>

<details><summary>Changes: <code>src/modules/platform/model/read.model.ts</code></summary>

```diff
@@ -72,3 +72,3 @@
 /** Every link from the viewer's connections to leagues (optionally of one season, or one league). */
-export async function readLinksForUser(db: Db, userId: number, filter: { season?: number; leagueId?: number } = {}): Promise<LeagueLink[]> {
+export async function readLinksForUser(db: Db, userId: string, filter: { season?: number; leagueId?: number } = {}): Promise<LeagueLink[]> {
   const conditions = ['c.user_id = ?'];
@@ -85,4 +85,4 @@
     `SELECT pul.league_id, c.id AS connection_id, c.status, pul.left_at, fl.season
-       FROM platform_connection c
-       JOIN platform_user_league pul ON pul.source_code = c.source_code AND pul.source_user_id = c.source_user_id
+       FROM user_platforms c
+       JOIN user_leagues pul ON pul.source_code = c.source_code AND pul.source_user_id = c.source_user_id
        JOIN fantasy_league fl ON fl.id = pul.league_id
@@ -104,4 +104,4 @@
     `SELECT DISTINCT pul.league_id
-       FROM platform_user_league pul
-       JOIN platform_connection c ON c.source_code = pul.source_code AND c.source_user_id = pul.source_user_id AND c.status = 'active'
+       FROM user_leagues pul
+       JOIN user_platforms c ON c.source_code = pul.source_code AND c.source_user_id = pul.source_user_id AND c.status = 'active'
        JOIN fantasy_league fl ON fl.id = pul.league_id
```

</details>

<details><summary>Changes: <code>src/modules/platform/service/connection.service.ts</code></summary>

```diff
@@ -5,2 +5,3 @@
 import { logEvent } from '../../../lib/log.js';
+import { LOCAL_DEV_USER } from '../../../middleware/auth.js';
 import type { AppUser } from '../../account/model/user.model.js';
@@ -54,3 +55,3 @@
  * process can't both pass; entries older than the cooldown are dropped as the map is used. */
-const connectAttempts = new Map<number, number>();
+const connectAttempts = new Map<string, number>();
 
@@ -60,3 +61,3 @@
  */
-function claimConnectAttempt(userId: number, nowMs: number): void {
+function claimConnectAttempt(userId: string, nowMs: number): void {
   for (const [account, at] of connectAttempts) if (nowMs - at >= CONNECT_COOLDOWN_MS) connectAttempts.delete(account);
@@ -86,5 +87,5 @@
 
-/** The dev bypass user (AUTH_MODE=disabled) has id 0 and no users row, so it can't connect (spec §5.6). */
+/** The dev bypass user (AUTH_MODE=disabled) has no users row, so it can't connect (spec §5.6). */
 function requireAccount(user: AppUser): void {
-  if (user.id === 0) throw new PlatformMutationError('ACCOUNT_REQUIRED', 'connecting a platform needs a signed-in account');
+  if (user.id === LOCAL_DEV_USER.id) throw new PlatformMutationError('ACCOUNT_REQUIRED', 'connecting a platform needs a signed-in account');
 }
```

</details>

<details><summary>Changes: <code>src/modules/platform/service/league-view.service.ts</code></summary>

```diff
@@ -44,3 +44,3 @@
   access: Exclude<LeagueAccess, 'NONE'>;
-  viewerUserId: number;
+  viewerUserId: string;
 }
@@ -55,3 +55,3 @@
 /** Resolves the viewer's access to a league; undefined when absent or unreachable (reads as not found). */
-export async function viewLeague(deps: ViewDeps, userId: number, leagueId: number): Promise<LeagueView | undefined> {
+export async function viewLeague(deps: ViewDeps, userId: string, leagueId: number): Promise<LeagueView | undefined> {
   const links = await readLinksForUser(deps.pool, userId, { leagueId });
@@ -107,4 +107,4 @@
 /** The viewer's platform user IDs through ACTIVE connections only, for isViewerTeam (spec §6.5; owner, 2026-12-01). */
-async function viewerSourceUserIds(deps: ViewDeps, userId: number): Promise<Set<string>> {
-  const [rows] = await deps.pool.query<RowDataPacket[]>("SELECT source_user_id FROM platform_connection WHERE user_id = ? AND status = 'active'", [userId]);
+async function viewerSourceUserIds(deps: ViewDeps, userId: string): Promise<Set<string>> {
+  const [rows] = await deps.pool.query<RowDataPacket[]>("SELECT source_user_id FROM user_platforms WHERE user_id = ? AND status = 'active'", [userId]);
   return new Set(rows.map((row) => String(row.source_user_id)));
```

</details>

- [x] **4.** Update the tests for the new names and IDs. `schema.integration.test.ts` now expects `user_logins` and 128 foreign keys.

<details><summary>Changes: <code>src/modules/platform/platform.integration.test.ts</code></summary>

```diff
@@ -34,3 +34,3 @@
   'fantasy_matchup_slot', 'fantasy_matchup_team', 'fantasy_roster_slot', 'fantasy_team_co_owner', 'fantasy_team', 'fantasy_league_member',
-  'fantasy_league_scoring_rule', 'fantasy_league_position', 'fantasy_league_sync', 'fantasy_league_capability', 'platform_user_league',
+  'fantasy_league_scoring_rule', 'fantasy_league_position', 'fantasy_league_sync', 'fantasy_league_capability', 'user_leagues',
 ];
@@ -131,7 +131,7 @@
     if (leagues.length > 0) for (const table of PLATFORM_TABLES) await pool.query(`DELETE FROM ${table} WHERE league_id IN (?)`, [leagues]);
-    await pool.query("DELETE FROM platform_user_league WHERE source_user_id LIKE 'zy\\_%'");
-    await pool.query("DELETE FROM platform_connection WHERE source_user_id LIKE 'zy\\_%'");
+    await pool.query("DELETE FROM user_leagues WHERE source_user_id LIKE 'zy\\_%'");
+    await pool.query("DELETE FROM user_platforms WHERE source_user_id LIKE 'zy\\_%'");
     if (leagues.length > 0) await pool.query('DELETE FROM fantasy_league WHERE id IN (?)', [leagues]);
     await pool.query("DELETE FROM platform_user WHERE source_user_id LIKE 'zy\\_%'");
-    await pool.query("DELETE FROM users WHERE firebase_uid LIKE 'zy-test-%'");
+    await pool.query("DELETE FROM users WHERE user_id LIKE 'zy-test-%'");
     await pool.query('DELETE FROM player_source WHERE gsis_id IN (?)', [PLAYERS]);
@@ -152,6 +152,5 @@
     await pool.query("INSERT INTO player_source (gsis_id, source_code, source_player_id) VALUES ('ZY-0000001', 'sleeper', 'zy_4046'), ('ZY-0000002', 'sleeper', 'zy_5000')");
-    await pool.query("INSERT INTO users (firebase_uid) VALUES ('zy-test-a'), ('zy-test-b')");
-    const users = await rows("SELECT id, firebase_uid FROM users WHERE firebase_uid LIKE 'zy-test-%' ORDER BY firebase_uid");
-    accountA = { id: Number(users[0]!.id), firebaseUid: 'zy-test-a', isOperator: false };
-    accountB = { id: Number(users[1]!.id), firebaseUid: 'zy-test-b', isOperator: false };
+    await pool.query("INSERT INTO users (user_id) VALUES ('zy-test-a'), ('zy-test-b')");
+    accountA = { id: 'zy-test-a', isOperator: false };
+    accountB = { id: 'zy-test-b', isOperator: false };
   });
@@ -162,4 +161,4 @@
     if (leagues.length > 0) for (const table of PLATFORM_TABLES) await pool.query(`DELETE FROM ${table} WHERE league_id IN (?)`, [leagues]);
-    await pool.query("DELETE FROM platform_user_league WHERE source_user_id LIKE 'zy\\_%'");
-    await pool.query("DELETE FROM platform_connection WHERE source_user_id LIKE 'zy\\_%'");
+    await pool.query("DELETE FROM user_leagues WHERE source_user_id LIKE 'zy\\_%'");
+    await pool.query("DELETE FROM user_platforms WHERE source_user_id LIKE 'zy\\_%'");
     if (leagues.length > 0) await pool.query('DELETE FROM fantasy_league WHERE id IN (?)', [leagues]);
@@ -323,3 +322,3 @@
     await refresh.discover(connection!, SEASON, { force: true });
-    const left = await rows('SELECT pul.left_at, fl.source_league_id FROM platform_user_league pul JOIN fantasy_league fl ON fl.id = pul.league_id WHERE pul.source_user_id = ? ORDER BY fl.source_league_id', [USER_A]);
+    const left = await rows('SELECT pul.left_at, fl.source_league_id FROM user_leagues pul JOIN fantasy_league fl ON fl.id = pul.league_id WHERE pul.source_user_id = ? ORDER BY fl.source_league_id', [USER_A]);
     assert.deepEqual(left.map((row) => [row.source_league_id, row.left_at === null]), [[LEAGUE, false], [OTHER_LEAGUE, true]]);
@@ -329,3 +328,3 @@
     await refresh.discover(current!, SEASON, { force: true });
-    const back = await rows('SELECT left_at FROM platform_user_league WHERE source_user_id = ? AND league_id = ?', [USER_A, await leagueId()]);
+    const back = await rows('SELECT left_at FROM user_leagues WHERE source_user_id = ? AND league_id = ?', [USER_A, await leagueId()]);
     assert.equal(back[0]!.left_at, null);
@@ -340,3 +339,3 @@
     assert.deepEqual(results.map((connection) => connection.status), ['active', 'active'], 'both connects succeeded');
-    const links = await rows('SELECT source_user_id FROM platform_user_league WHERE league_id = ? ORDER BY source_user_id', [await leagueId()]);
+    const links = await rows('SELECT source_user_id FROM user_leagues WHERE league_id = ? ORDER BY source_user_id', [await leagueId()]);
     assert.deepEqual(links.map((row) => row.source_user_id), [USER_A, USER_B], 'both accounts linked to the one league');
@@ -367,3 +366,3 @@
     assert.equal(league.settings.freshness.state, 'NOT_CURRENT');
-    const dev = await graphql({ schema, source: 'mutation { connectSleeper(username: "zy_a") { id } }', contextValue: { user: { id: 0, firebaseUid: 'dev', isOperator: false } } });
+    const dev = await graphql({ schema, source: 'mutation { connectSleeper(username: "zy_a") { id } }', contextValue: { user: { id: 'local-dev', isOperator: false } } });
     assert.equal(dev.errors?.[0]?.extensions?.code, 'ACCOUNT_REQUIRED');
@@ -403,3 +402,3 @@
     await pool.query(
-      'INSERT INTO platform_connection (user_id, source_code, source_user_id, link_method, status, connected_at) VALUES ?',
+      'INSERT INTO user_platforms (user_id, source_code, source_user_id, link_method, status, connected_at) VALUES ?',
       [extra.map((id) => [accountA.id, 'sleeper', id, 'username', 'active', now()])],
@@ -415,3 +414,3 @@
     await pool.query(
-      'INSERT INTO platform_connection (user_id, source_code, source_user_id, link_method, status, connected_at) VALUES ?',
+      'INSERT INTO user_platforms (user_id, source_code, source_user_id, link_method, status, connected_at) VALUES ?',
       [extra.map((id) => [accountA.id, 'sleeper', id, 'username', 'active', now()])],
@@ -423,3 +422,3 @@
       await pool.query(
-        "INSERT INTO platform_connection (user_id, source_code, source_user_id, link_method, status, connected_at) VALUES (?, 'sleeper', 'zy_extra_5', 'username', 'active', ?)",
+        "INSERT INTO user_platforms (user_id, source_code, source_user_id, link_method, status, connected_at) VALUES (?, 'sleeper', 'zy_extra_5', 'username', 'active', ?)",
         [accountA.id, now()],
@@ -428,3 +427,3 @@
     await rejectsCode(connectSleeper(deps(), accountA, 'zy_a'), 'CONNECTION_LIMIT');
-    assert.equal(Number((await rows("SELECT COUNT(*) AS n FROM platform_connection WHERE user_id = ? AND status = 'active'", [accountA.id]))[0]!.n), MAX_ACTIVE_CONNECTIONS);
+    assert.equal(Number((await rows("SELECT COUNT(*) AS n FROM user_platforms WHERE user_id = ? AND status = 'active'", [accountA.id]))[0]!.n), MAX_ACTIVE_CONNECTIONS);
   });
```

</details>

<details><summary>Changes: <code>src/modules/platform/service/access.service.test.ts</code></summary>

```diff
@@ -82,3 +82,3 @@
 const connection = (overrides: Partial<ConnectionRecord>): ConnectionRecord => ({
-  id: 1, userId: 1, sourceCode: 'sleeper', sourceUserId: 'u', status: 'active', generation: 1, connectedAt: at(100), disconnectedAt: null,
+  id: 1, userId: 'a', sourceCode: 'sleeper', sourceUserId: 'u', status: 'active', generation: 1, connectedAt: at(100), disconnectedAt: null,
   syncAttemptAt: at(1), syncSuccessAt: at(1), syncErrorAt: null, syncErrorCode: null, syncSeason: 2026, username: 'x', displayName: null,
```

</details>

<details><summary>Changes: <code>src/modules/pipeline/graphql/pipeline.graphql.test.ts</code></summary>

```diff
@@ -17,3 +17,3 @@
 const QUERY = '{ pipelineRuns(limit: 5) { id outcome } ingestLedger { dataset season } }';
-const context = (isOperator: boolean): unknown => ({ user: { id: 1, firebaseUid: 'test', isOperator } });
+const context = (isOperator: boolean): unknown => ({ user: { id: 'test', isOperator } });
 
```

</details>

<details><summary>Changes: <code>src/modules/pipeline/service/pipeline.rules.test.ts</code></summary>

```diff
@@ -166,3 +166,3 @@
     // platform spec §2.3: written by explicit insert and update (owner, 2026-12-01)
-    assert.ok(!/INSERT INTO (fantasy_league|platform_connection|team_source)\b[^;`]*ON DUPLICATE KEY/is.test(text), path);
+    assert.ok(!/INSERT INTO (fantasy_league|user_platforms|user_logins|team_source)\b[^;`]*ON DUPLICATE KEY/is.test(text), path);
   }
```

</details>

<details><summary>Changes: <code>src/modules/pipeline/service/schema.integration.test.ts</code></summary>

```diff
@@ -15,4 +15,4 @@
 /** The 21 platform tables of migration 0018 (platform integration spec §2.2). */
-const PLATFORM_TABLES = ['team_source', 'platform_user', 'platform_connection', 'platform_nfl_state', 'fantasy_league',
-  'platform_user_league', 'fantasy_league_scoring_rule', 'fantasy_league_position', 'fantasy_league_member', 'fantasy_team',
+const PLATFORM_TABLES = ['team_source', 'platform_user', 'user_platforms', 'platform_nfl_state', 'fantasy_league',
+  'user_leagues', 'fantasy_league_scoring_rule', 'fantasy_league_position', 'fantasy_league_member', 'fantasy_team',
   'fantasy_team_co_owner', 'fantasy_roster_slot', 'fantasy_matchup_team', 'fantasy_matchup_slot', 'fantasy_transaction',
@@ -24,3 +24,3 @@
   'snap_count', 'depth_chart', 'play', 'source', 'player_source', 'game_source', 'stadium', 'position_group',
-  'position', 'roster_status', 'ingest_ledger', 'job_run', 'users', ...PLATFORM_TABLES];
+  'position', 'roster_status', 'ingest_ledger', 'job_run', 'users', 'user_logins', ...PLATFORM_TABLES];
 
@@ -41,5 +41,5 @@
   // platform tables: composite keys prove a child belongs to the same league and platform (R5, R8)
-  'team_source.team_abbr -> team.team_abbr', 'platform_connection.user_id -> users.id',
-  'platform_connection.source_code+source_user_id -> platform_user.source_code+source_user_id',
-  'platform_user_league.league_id+source_code -> fantasy_league.id+source_code',
+  'team_source.team_abbr -> team.team_abbr', 'user_platforms.user_id -> users.user_id', 'user_logins.user_id -> users.user_id',
+  'user_platforms.source_code+source_user_id -> platform_user.source_code+source_user_id',
+  'user_leagues.league_id+source_code -> fantasy_league.id+source_code',
   'fantasy_league_member.league_id+source_code -> fantasy_league.id+source_code',
@@ -92,3 +92,3 @@
     assert.deepEqual(REQUIRED_FOREIGN_KEYS.filter((key) => !present.has(key)), []);
-    assert.equal(rows.length, 127); // 86 before migration 0018, which adds 41
+    assert.equal(rows.length, 128); // 86 before 0018, which adds 41; 0019 adds user_logins -> users
     assert.deepEqual(rows.filter((row) => /_ibfk_\d+$/.test(row.name)).map((row) => row.name), []);
```

</details>

<details><summary>Changes: <code>src/jobs/spike-yoga.ts</code></summary>

```diff
@@ -12,3 +12,4 @@
 function standInUser(req: Request, _res: Response, next: NextFunction): void {
-  req.user = { id: 0, firebaseUid: 'spike', isOperator: false };
+  req.identity = { uid: 'spike', authTime: 0 };
+  req.user = { id: 'spike', isOperator: false };
   next();
@@ -34,3 +35,3 @@
   const body = (await res.json()) as { data?: { me?: { id: string } }; errors?: unknown };
-  if (res.status === 200 && body.data?.me?.id === '0') {
+  if (res.status === 200 && body.data?.me?.id === 'spike') {
     console.log('SPIKE PASSED: GraphQL Yoga answered through Express 5.', JSON.stringify(body));
```

</details>

## B3 — Token check and gate

- [x] **1.** Replace `src/middleware/auth.ts`. It verifies the token with the Firebase Admin SDK, saves who is calling, and looks up their account. A missing account no longer stops the request here; the gate does that.

<details><summary>Code: <code>src/middleware/auth.ts</code></summary>

```ts
/** Firebase ID-token check in front of the GraphQL endpoint (ADR-0015, ADR-0040; ADR-0017 item 2). */
import type { NextFunction, Request, RequestHandler, Response } from 'express';
import { applicationDefault, getApps, initializeApp } from 'firebase-admin/app';
import { getAuth } from 'firebase-admin/auth';
import { env } from '../config/env.js';
import { getPool } from '../db/pool.js';
import { findUser, type AppUser } from '../modules/account/model/user.model.js';

/** Who the verified token says is calling. */
export interface Identity {
  uid: string;
  /** When the person signed in, in seconds since 1970 (the token's auth_time). */
  authTime: number;
}

declare global {
  namespace Express {
    interface Request {
      /** Set for every verified token. */
      identity?: Identity;
      /** Set only when the caller has an account. */
      user?: AppUser;
    }
  }
}

/** The stand-in user of AUTH_MODE=disabled. It has no users row. */
export const LOCAL_DEV_USER: AppUser = { id: 'local-dev', isOperator: true };

/** What the middleware needs; tests pass their own, so none needs Firebase. */
export interface AuthDeps {
  authDisabled: boolean;
  verifyToken: (token: string) => Promise<Identity>;
  findAccount: (uid: string) => Promise<AppUser | undefined>;
}

const defaults: AuthDeps = {
  authDisabled: env.authDisabled,
  verifyToken: async (token) => {
    // Credentials come from GOOGLE_APPLICATION_CREDENTIALS, a key file outside the repo (ADR-0015).
    if (getApps().length === 0) initializeApp({ credential: applicationDefault() });
    const decoded = await getAuth().verifyIdToken(token);
    return { uid: decoded.uid, authTime: decoded.auth_time };
  },
  findAccount: (uid) => findUser(getPool(), uid),
};

/**
 * Verifies the token, then looks up the account. No valid token: 401. No account: the request goes on
 * with no `user`, and the account gate allows only signIn (src/graphql/account-gate.ts).
 */
export function createAuthenticate(deps: AuthDeps = defaults): RequestHandler {
  return async (req: Request, res: Response, next: NextFunction) => {
    if (deps.authDisabled) {
      req.identity = { uid: LOCAL_DEV_USER.id, authTime: 0 };
      req.user = LOCAL_DEV_USER;
      next();
      return;
    }
    const match = /^Bearer (.+)$/.exec(req.get('authorization') ?? '');
    if (!match) {
      res.status(401).json({ error: 'missing bearer token' });
      return;
    }
    try {
      req.identity = await deps.verifyToken(match[1]);
    } catch {
      res.status(401).json({ error: 'invalid token' });
      return;
    }
    req.user = await deps.findAccount(req.identity.uid);
    next();
  };
}
```

</details>

- [x] **2.** Create `src/graphql/account-gate.ts`. With no account, it lets through only a mutation whose single field is `signIn`. Anything else gets 403 `ACCOUNT_REQUIRED`.

<details><summary>Code: <code>src/graphql/account-gate.ts</code></summary>

```ts
/** Refuses everything except signIn to a caller with no account (ADR-0040 item 6). */
import { GraphQLError, Kind, type DocumentNode } from 'graphql';
import type { Plugin } from 'graphql-yoga';
import type { GraphQLContext } from './builder.js';

/** The refusal: HTTP 403 with the code the frontend reads. */
export function accountRequired(): GraphQLError {
  return new GraphQLError('This sign-in has no account yet.', {
    extensions: { code: 'ACCOUNT_REQUIRED', http: { status: 403 } },
  });
}

/** True only for one mutation whose single top-level selection is the field signIn. */
export function isSignInOnly(document: DocumentNode): boolean {
  const [operation, ...others] = document.definitions;
  if (others.length > 0 || operation?.kind !== Kind.OPERATION_DEFINITION || operation.operation !== 'mutation') return false;
  const [selection, ...rest] = operation.selectionSet.selections;
  return rest.length === 0 && selection?.kind === Kind.FIELD && selection.name.value === 'signIn';
}

/** Runs before every operation. */
export const accountGate: Plugin<GraphQLContext> = {
  onExecute({ args, setResultAndStopExecution }) {
    const { user } = args.contextValue as GraphQLContext;
    if (user || isSignInOnly(args.document)) return;
    setResultAndStopExecution({ errors: [accountRequired()] });
  },
};
```

</details>

- [x] **3.** Create `src/graphql/viewer.ts`. Resolvers use it to get the account, and it refuses if there is none. This is a second lock.

<details><summary>Code: <code>src/graphql/viewer.ts</code></summary>

```ts
/** The caller's account, for resolvers. The account gate already refused callers without one; this is the second lock. */
import { accountRequired } from './account-gate.js';
import type { GraphQLContext } from './builder.js';
import type { AppUser } from '../modules/account/model/user.model.js';

/** Returns the account, or throws ACCOUNT_REQUIRED. */
export function viewer(ctx: GraphQLContext): AppUser {
  if (!ctx.user) throw accountRequired();
  return ctx.user;
}
```

</details>

- [x] **4.** Connect them: `builder.ts` (context), `server.ts` (gate), `routes/index.ts` (token check), and the platform resolvers (`viewer(ctx)` instead of `ctx.user`).

<details><summary>Changes: <code>src/graphql/builder.ts</code></summary>

```diff
@@ -3,2 +3,3 @@
 import ScopeAuthPlugin from '@pothos/plugin-scope-auth';
+import type { Identity } from '../middleware/auth.js';
 import type { AppUser } from '../modules/account/model/user.model.js';
@@ -7,4 +8,6 @@
 export interface GraphQLContext {
-  /** Set by the token middleware before the request reaches GraphQL (ADR-0017 item 2). */
-  user: AppUser;
+  /** The verified token's uid and sign-in time (ADR-0017 item 2). */
+  identity: Identity;
+  /** The caller's account; null until signIn creates it. Read it through viewer(). */
+  user: AppUser | null;
 }
@@ -21,3 +24,3 @@
   scopeAuth: {
-    authScopes: async (ctx) => ({ operator: ctx.user.isOperator }),
+    authScopes: async (ctx) => ({ operator: ctx.user?.isOperator ?? false }),
   },
```

</details>

<details><summary>Changes: <code>src/graphql/server.ts</code></summary>

```diff
@@ -5,2 +5,3 @@
 import { env } from '../config/env.js';
+import { accountGate } from './account-gate.js';
 import type { GraphQLContext } from './builder.js';
@@ -35,3 +36,3 @@
 
-/** GraphQL Yoga mounted on Express (ADR-0017 item 7). Expects req.user to be set. */
+/** GraphQL Yoga mounted on Express (ADR-0017 item 7). Expects req.identity to be set. */
 export function createGraphQLServer(options: GraphQLServerOptions = {}) {
@@ -49,4 +50,4 @@
     context: ({ req }) => {
-      if (!req.user) throw new Error('GraphQL reached without a signed-in user');
-      return { user: req.user };
+      if (!req.identity) throw new Error('GraphQL reached without a verified token');
+      return { identity: req.identity, user: req.user ?? null };
     },
@@ -58,2 +59,3 @@
       logOperations,
+      accountGate,
     ],
```

</details>

<details><summary>Changes: <code>src/routes/index.ts</code></summary>

```diff
@@ -6,3 +6,3 @@
 import { createGraphQLServer } from '../graphql/server.js';
-import { requireUser } from '../middleware/auth.js';
+import { createAuthenticate } from '../middleware/auth.js';
 import { healthRoutes } from '../modules/health/routes/health.routes.js';
@@ -25,3 +25,3 @@
     rateLimit({ windowMs: 60_000, limit: env.rateLimitPerMinute }),
-    requireUser,
+    createAuthenticate(),
     graphql,
```

</details>

<details><summary>Changes: <code>src/modules/platform/graphql/platform.graphql.ts</code></summary>

```diff
@@ -7,2 +7,3 @@
 import { builder, type GraphQLContext } from '../../../graphql/builder.js';
+import { viewer } from '../../../graphql/viewer.js';
 import type { MemberRecord, SlotRecord, TeamRecord, TransactionRecord } from '../model/read.model.js';
@@ -556,3 +557,3 @@
   const services = deps();
-  const connections = await findConnectionsForUser(services.pool, ctx.user.id);
+  const connections = await findConnectionsForUser(services.pool, viewer(ctx).id);
   if (season === currentSeasonValue) {
@@ -562,3 +563,3 @@
   }
-  const current = await findConnectionsForUser(services.pool, ctx.user.id);
+  const current = await findConnectionsForUser(services.pool, viewer(ctx).id);
   return Promise.all(current.map((connection) => viewConnection(services, connection, season)));
@@ -579,3 +580,3 @@
       const services = deps();
-      const connections = await findConnectionsForUser(services.pool, ctx.user.id);
+      const connections = await findConnectionsForUser(services.pool, viewer(ctx).id);
       // only a viewer with an active connection may cause a platform call (spec §5.6)
@@ -591,3 +592,3 @@
       const requested = seasonArg(args.season);
-      const hasActive = (await findConnectionsForUser(services.pool, ctx.user.id)).some((connection) => connection.status === 'active');
+      const hasActive = (await findConnectionsForUser(services.pool, viewer(ctx).id)).some((connection) => connection.status === 'active');
       const thisSeason = await currentSeason(services.refresh, { call: hasActive });
@@ -595,3 +596,3 @@
       const discovery = await viewerConnections(ctx, season, thisSeason);
-      const links = await readLinksForUser(services.pool, ctx.user.id, { season });
+      const links = await readLinksForUser(services.pool, viewer(ctx).id, { season });
       const usable = links.length > 0 || discovery.some((view) => view.discovery.lastSuccessAt !== null);
@@ -602,3 +603,3 @@
         const active = mine.some((link) => link.connectionActive && link.leftAt === null);
-        return { league, access: active ? 'ACTIVE' : 'RETAINED', viewerUserId: ctx.user.id };
+        return { league, access: active ? 'ACTIVE' : 'RETAINED', viewerUserId: viewer(ctx).id };
       });
@@ -617,3 +618,3 @@
       if (leagueId === undefined) return null;
-      return (await viewLeague(deps(), ctx.user.id, leagueId)) ?? null;
+      return (await viewLeague(deps(), viewer(ctx).id, leagueId)) ?? null;
     },
@@ -642,3 +643,3 @@
       try {
-        return await describe(await connectSleeper(platformServices(), ctx.user, args.username));
+        return await describe(await connectSleeper(platformServices(), viewer(ctx), args.username));
       } catch (error) {
@@ -655,3 +656,3 @@
       try {
-        return await describe(await disconnectPlatform(platformServices(), ctx.user, connectionId));
+        return await describe(await disconnectPlatform(platformServices(), viewer(ctx), connectionId));
       } catch (error) {
@@ -668,3 +669,3 @@
       try {
-        return await describe(await reconnectPlatform(platformServices(), ctx.user, connectionId));
+        return await describe(await reconnectPlatform(platformServices(), viewer(ctx), connectionId));
       } catch (error) {
@@ -681,3 +682,3 @@
       const services = deps();
-      const view = leagueId === undefined ? undefined : await viewLeague(services, ctx.user.id, leagueId);
+      const view = leagueId === undefined ? undefined : await viewLeague(services, viewer(ctx).id, leagueId);
       if (!view) throw notFound();
```

</details>

## B4 — The sign-in call

- [x] **1.** Replace `src/modules/account/model/user.model.ts`: find an account, add an account, add a login. All values are bound parameters.

<details><summary>Code: <code>src/modules/account/model/user.model.ts</code></summary>

```ts
/** Queries on users and user_logins (ADR-0040 to ADR-0043). */
import type { Pool, PoolConnection, RowDataPacket } from 'mysql2/promise';

/** An app account. `id` is the Firebase uid (ADR-0042). */
export interface AppUser {
  id: string;
  isOperator: boolean;
}

interface UserRow extends RowDataPacket {
  user_id: string;
  is_operator: number;
}

/** Finds an account; undefined when there is none. */
export async function findUser(db: Pool | PoolConnection, userId: string): Promise<AppUser | undefined> {
  const [rows] = await db.query<UserRow[]>('SELECT user_id, is_operator FROM users WHERE user_id = ?', [userId]);
  const row = rows[0];
  return row && { id: row.user_id, isOperator: Number(row.is_operator) === 1 };
}

/** Adds the account if it is missing. The primary key is the only unique key, so R32 allows the upsert. */
export async function insertUserIfMissing(connection: PoolConnection, userId: string): Promise<void> {
  await connection.query('INSERT INTO users (user_id) VALUES (?) ON DUPLICATE KEY UPDATE user_id = user_id', [userId]);
}

/** Adds the sign-in. One already recorded (same user, same sign-in time) is left as it is. */
export async function insertLogin(connection: PoolConnection, userId: string, signedInAt: Date): Promise<void> {
  try {
    await connection.query('INSERT INTO user_logins (user_id, signed_in_at) VALUES (?, ?)', [userId, signedInAt]);
  } catch (error) {
    const { errno, message } = error as { errno?: number; message?: string };
    if (errno !== 1062 || !message?.includes('uq_user_logins_sign_in')) throw error;
  }
}
```

</details>

- [x] **2.** Move the transaction helper to `src/db/transaction.ts` so accounts can use it. The platform module keeps its own settings in `model/db.ts`.

<details><summary>Code: <code>src/db/transaction.ts</code></summary>

```ts
/** Runs work in one transaction, with one retry (R30). */
import type { Pool, PoolConnection } from 'mysql2/promise';
import { logEvent } from '../lib/log.js';

/** MySQL errors that end a concurrent first import: deadlock (1213) and duplicate key (1062). */
const DEADLOCK = 1213;
const DUPLICATE_KEY = 1062;

/** True for an error MySQL raised with the given number. */
function hasErrno(error: unknown, errno: number): boolean {
  return typeof error === 'object' && error !== null && (error as { errno?: number }).errno === errno;
}

/** True when a duplicate-key error names one of the given natural keys (spec §2.3 step 4). */
function isNaturalKeyRace(error: unknown, naturalKeys: readonly string[]): boolean {
  if (hasErrno(error, DEADLOCK)) return true;
  if (!hasErrno(error, DUPLICATE_KEY)) return false;
  const message = error instanceof Error ? error.message : '';
  return naturalKeys.some((key) => message.includes(key));
}

/**
 * Runs `work` in one transaction (R30). A deadlock, or a duplicate on one of `naturalKeys`, rolls the whole
 * transaction back and runs it once more from the start (spec §2.3 step 4); any other error, or a second
 * failure, rolls back and is rethrown.
 */
export async function inTransaction<T>(
  pool: Pool,
  work: (connection: PoolConnection) => Promise<T>,
  naturalKeys: readonly string[] = [],
  retryEvent = 'db.retry',
): Promise<T> {
  for (let attempt = 1; ; attempt += 1) {
    const connection = await pool.getConnection();
    try {
      await connection.beginTransaction();
      const result = await work(connection);
      await connection.commit();
      return result;
    } catch (error) {
      await connection.rollback();
      if (attempt === 1 && isNaturalKeyRace(error, naturalKeys)) {
        logEvent(retryEvent, { reason: hasErrno(error, DEADLOCK) ? 'deadlock' : 'duplicate_natural_key' }, 'warn');
        continue;
      }
      throw error;
    } finally {
      connection.release();
    }
  }
}
```

</details>

<details><summary>Changes: <code>src/modules/platform/model/db.ts</code></summary>

```diff
@@ -4,7 +4,3 @@
 import type { Pool, PoolConnection, ResultSetHeader } from 'mysql2/promise';
-import { logEvent } from '../../../lib/log.js';
-
-/** MySQL errors that end a concurrent first import: deadlock (1213) and duplicate key (1062). */
-const DEADLOCK = 1213;
-const DUPLICATE_KEY = 1062;
+import { inTransaction as runInTransaction } from '../../../db/transaction.js';
 
@@ -13,43 +9,5 @@
 
-/** True for an error MySQL raised with the given number. */
-function hasErrno(error: unknown, errno: number): boolean {
-  return typeof error === 'object' && error !== null && (error as { errno?: number }).errno === errno;
-}
-
-/** True when a duplicate-key error names one of the given natural keys (spec §2.3 step 4). */
-function isNaturalKeyRace(error: unknown, naturalKeys: readonly string[]): boolean {
-  if (hasErrno(error, DEADLOCK)) return true;
-  if (!hasErrno(error, DUPLICATE_KEY)) return false;
-  const message = error instanceof Error ? error.message : '';
-  return naturalKeys.some((key) => message.includes(key));
-}
-
-/**
- * Runs `work` in one transaction (R30). A deadlock, or a duplicate on one of `naturalKeys`, rolls the whole
- * transaction back and runs it once more from the start (spec §2.3 step 4); any other error, or a second
- * failure, rolls back and is rethrown.
- */
-export async function inTransaction<T>(
-  pool: Pool,
-  work: (connection: PoolConnection) => Promise<T>,
-  naturalKeys: readonly string[] = ['uq_fantasy_league_source', 'uq_platform_connection_account'],
-): Promise<T> {
-  for (let attempt = 1; ; attempt += 1) {
-    const connection = await pool.getConnection();
-    try {
-      await connection.beginTransaction();
-      const result = await work(connection);
-      await connection.commit();
-      return result;
-    } catch (error) {
-      await connection.rollback();
-      if (attempt === 1 && isNaturalKeyRace(error, naturalKeys)) {
-        logEvent('platform.retry', { reason: hasErrno(error, DEADLOCK) ? 'deadlock' : 'duplicate_natural_key' }, 'warn');
-        continue;
-      }
-      throw error;
-    } finally {
-      connection.release();
-    }
-  }
+/** A platform transaction: retried once on a deadlock or a duplicate of either natural key (spec §2.3 step 4). */
+export function inTransaction<T>(pool: Pool, work: (connection: PoolConnection) => Promise<T>): Promise<T> {
+  return runInTransaction(pool, work, ['uq_fantasy_league_source', 'uq_user_platforms_account'], 'platform.retry');
 }
```

</details>

- [x] **3.** Create `src/modules/account/service/sign-in.service.ts`. Both rows save, or neither does. A failure logs only the database error number, because the full error would hold the user's ID.

<details><summary>Code: <code>src/modules/account/service/sign-in.service.ts</code></summary>

```ts
/** Records a sign-in, creating the account on the first one (ADR-0040, ADR-0041). */
import { GraphQLError } from 'graphql';
import type { Pool } from 'mysql2/promise';
import { inTransaction } from '../../../db/transaction.js';
import { logEvent } from '../../../lib/log.js';
import type { Identity } from '../../../middleware/auth.js';
import { findUser, insertLogin, insertUserIfMissing, type AppUser } from '../model/user.model.js';

/** Both rows or neither. Safe to call twice for the same sign-in. */
export async function signIn(pool: Pool, identity: Identity): Promise<AppUser> {
  try {
    return await inTransaction(pool, async (connection) => {
      await insertUserIfMissing(connection, identity.uid);
      await insertLogin(connection, identity.uid, new Date(identity.authTime * 1000));
      const user = await findUser(connection, identity.uid);
      if (!user) throw new Error('account missing after it was added');
      return user;
    });
  } catch (error) {
    // a database error carries the SQL, and so the uid: log only its number
    logEvent('account.sign_in_failed', { errno: (error as { errno?: number }).errno ?? null }, 'error');
    throw new GraphQLError('Sign-in could not be recorded.', { extensions: { code: 'SIGN_IN_FAILED', http: { status: 500 } } });
  }
}
```

</details>

- [x] **4.** Replace `src/modules/account/graphql/account.graphql.ts`: adds `signIn`.

<details><summary>Code: <code>src/modules/account/graphql/account.graphql.ts</code></summary>

```ts
/** `me` and `signIn` (ADR-0015, ADR-0040). */
import { builder } from '../../../graphql/builder.js';
import { viewer } from '../../../graphql/viewer.js';
import { getPool } from '../../../db/pool.js';
import { LOCAL_DEV_USER } from '../../../middleware/auth.js';
import type { AppUser } from '../model/user.model.js';
import { signIn } from '../service/sign-in.service.js';

const User = builder.objectRef<AppUser>('User').implement({
  description: 'The signed-in account.',
  fields: (fieldBuilder) => ({
    id: fieldBuilder.exposeID('id'),
    isOperator: fieldBuilder.exposeBoolean('isOperator'),
  }),
});

builder.queryField('me', (fieldBuilder) =>
  fieldBuilder.field({
    type: User,
    description: 'The account making this request.',
    resolve: (_root, _args, ctx) => viewer(ctx),
  }),
);

builder.mutationField('signIn', (fieldBuilder) =>
  fieldBuilder.field({
    type: User,
    nullable: false,
    description: 'Records this sign-in, creating the account on the first one.',
    // the local bypass has no account to record
    resolve: (_root, _args, ctx) => (ctx.user === LOCAL_DEV_USER ? ctx.user : signIn(getPool(), ctx.identity)),
  }),
);
```

</details>

- [x] **5.** Run `npm run schema`. The only change to `schema.graphql` is:

```graphql
  """Records this sign-in, creating the account on the first one."""
  signIn: User!
```

## B5 — Tests and finish

- [x] **1.** Create `src/modules/account/sign-in.integration.test.ts`. It covers: first and later sign-ins, 8 at once, a failed save, everything blocked without an account, bad tokens, chosen IDs, SQL in an ID, an ID over 50 characters, and no ID in the log.

<details><summary>Tests: <code>src/modules/account/sign-in.integration.test.ts</code></summary>

```ts
/**
 * Sign-in over HTTP: token check, account gate, signIn (ADR-0040 to ADR-0042; accounts spec §8).
 * Tokens are faked; the database is the test database. Uses uids zz-*, removed afterwards.
 */
import test, { after, before, beforeEach, describe } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync, readdirSync } from 'node:fs';
import type { AddressInfo } from 'node:net';
import type { Server } from 'node:http';
import express, { type Request, type Response } from 'express';
import type { RowDataPacket } from 'mysql2/promise';
import { createGraphQLServer } from '../../graphql/server.js';
import { createAuthenticate } from '../../middleware/auth.js';
import { closePool, getPool } from '../../db/pool.js';
import { findUser } from './model/user.model.js';
import { signIn } from './service/sign-in.service.js';

const testUrl = process.env.TEST_DATABASE_URL;
const onTestDb = Boolean(testUrl) && process.env.DATABASE_URL === testUrl;
const AUTH_TIME = 1_790_000_000;

describe('sign-in', { skip: onTestDb ? false : 'set DATABASE_URL=TEST_DATABASE_URL to run' }, () => {
  let server: Server;
  let url: string;

  const count = async (table: 'users' | 'user_logins'): Promise<number> => {
    const [rows] = await getPool().query<RowDataPacket[]>(`SELECT COUNT(*) AS n FROM ${table} WHERE user_id LIKE 'zz-%'`);
    return Number(rows[0]!.n);
  };
  const clean = async (): Promise<void> => void (await getPool().query("DELETE FROM users WHERE user_id LIKE 'zz-%'"));
  const send = async (query: string, token?: string): Promise<{ status: number; body: any }> => {
    const res = await fetch(url, {
      method: 'POST',
      headers: { 'content-type': 'application/json', ...(token ? { authorization: `Bearer ${token}` } : {}) },
      body: JSON.stringify({ query }),
    });
    return { status: res.status, body: await res.json() };
  };

  before(async () => {
    const app = express();
    const yoga = createGraphQLServer({ allowArbitraryOperations: true });
    const authenticate = createAuthenticate({
      authDisabled: false,
      verifyToken: (token) => (token.startsWith('zz-') ? Promise.resolve({ uid: token, authTime: AUTH_TIME }) : Promise.reject(new Error('bad'))),
      findAccount: (uid) => findUser(getPool(), uid),
    });
    app.use(yoga.graphqlEndpoint, authenticate, async (req: Request, res: Response) => {
      await yoga(req, res);
    });
    server = app.listen(0);
    await new Promise<void>((resolve) => server.once('listening', () => resolve()));
    url = `http://127.0.0.1:${String((server.address() as AddressInfo).port)}${yoga.graphqlEndpoint}`;
  });
  beforeEach(clean);
  after(async () => {
    server.close();
    await clean();
    await closePool();
  });

  test('the first sign-in adds one account and one login; a new sign-in adds only a login', async () => {
    const first = await send('mutation { signIn { id isOperator } }', 'zz-a');
    assert.equal(first.status, 200, JSON.stringify(first.body));
    assert.deepEqual(first.body.data.signIn, { id: 'zz-a', isOperator: false });
    await signIn(getPool(), { uid: 'zz-a', authTime: AUTH_TIME + 60 });
    assert.deepEqual([await count('users'), await count('user_logins')], [1, 2]);
    const [rows] = await getPool().query<RowDataPacket[]>("SELECT signed_in_at FROM user_logins WHERE user_id = 'zz-a' ORDER BY signed_in_at");
    assert.equal((rows[0]!.signed_in_at as Date).getTime(), AUTH_TIME * 1000);
  });

  test('the same sign-in sent 8 times at once leaves one account and one login', async () => {
    const results = await Promise.all(Array.from({ length: 8 }, () => send('mutation { signIn { id } }', 'zz-b')));
    assert.ok(results.every((result) => result.status === 200), JSON.stringify(results.map((result) => result.body)));
    assert.deepEqual([await count('users'), await count('user_logins')], [1, 1]);
  });

  test('a failed login insert leaves no account', async () => {
    await assert.rejects(signIn(getPool(), { uid: 'zz-c', authTime: Number.NaN }));
    assert.deepEqual([await count('users'), await count('user_logins')], [0, 0]);
  });

  test('with no account, only signIn runs', async () => {
    const stored = readdirSync('persisted/operator').map((file) => readFileSync(`persisted/operator/${file}`, 'utf8'));
    const crafted = [
      '{ me { id } }',
      'query signIn { me { id } }',
      '{ __schema { types { name } } }',
      'mutation { signIn { id } disconnectPlatform(connectionId: "1") { id } }',
      'mutation { signIn: disconnectPlatform(connectionId: "1") { id } }',
      'mutation { ...f } fragment f on Mutation { signIn { id } }',
      'mutation { ... on Mutation { signIn { id } } }',
    ];
    for (const query of crafted) {
      const { status, body } = await send(query, 'zz-d');
      assert.equal(status, 403, `${query} -> ${JSON.stringify(body)}`);
      assert.equal(body.errors[0].extensions.code, 'ACCOUNT_REQUIRED');
    }
    for (const query of stored) {
      // variables are missing, so validation may refuse first; nothing may return data
      const { body } = await send(query, 'zz-d');
      assert.ok(body.errors?.length, query);
      assert.equal(body.data ?? null, null);
    }
    assert.deepEqual([await count('users'), await count('user_logins')], [0, 0]);
  });

  test('no token or a bad token is 401 and writes nothing', async () => {
    assert.equal((await send('mutation { signIn { id } }')).status, 401);
    assert.equal((await send('mutation { signIn { id } }', 'forged')).status, 401);
    assert.equal(await count('users'), 0);
  });

  test('a request cannot choose its ID or become an operator; SQL in a uid is plain text', async () => {
    const extra = await send('mutation { signIn(id: "zz-other", isOperator: true) { id } }', 'zz-e');
    assert.ok(extra.body.errors?.length);
    assert.equal(await count('users'), 0);
    const hostile = "zz-'; DROP TABLE users; --";
    const { body } = await send('mutation { signIn { id isOperator } }', hostile);
    assert.deepEqual(body.data.signIn, { id: hostile, isOperator: false });
  });

  test('a uid over 50 characters is refused, never cut short', async () => {
    const uid = `zz-${'x'.repeat(48)}`;
    const lines: string[] = [];
    const original = { log: console.log, warn: console.warn, error: console.error };
    const capture = (...parts: unknown[]): void => void lines.push(parts.map((part) => (part instanceof Error ? `${part.stack ?? ''}${JSON.stringify(part)}` : typeof part === 'string' ? part : JSON.stringify(part))).join(' '));
    Object.assign(console, { log: capture, warn: capture, error: capture });
    try {
      const { status, body } = await send('mutation { signIn { id } }', uid);
      assert.equal(status, 500);
      assert.equal(body.errors[0].extensions.code, 'SIGN_IN_FAILED');
    } finally {
      Object.assign(console, original);
    }
    assert.ok(lines.some((line) => line.includes('account.sign_in_failed')), lines.join('|'));
    assert.ok(!lines.some((line) => line.includes(uid)), 'the log must not hold the uid');
    assert.equal(await count('users'), 0);
  });

  test('with an account, other operations run', async () => {
    await send('mutation { signIn { id } }', 'zz-f');
    assert.deepEqual((await send('{ me { id } }', 'zz-f')).body.data, { me: { id: 'zz-f' } });
  });
});
```

</details>

- [x] **2.** In `README.md`, update the auth lines: any verified sign-in can call `signIn`; everything else needs an account, or gets 403 `ACCOUNT_REQUIRED`.
- [x] **3.** Run `npm run lint`, `npm run typecheck`, `npm test` and `npm audit --omit=dev`.
- [x] **4.** Commit B1 to B5 as one change, staging files by name. The parts don't work without each other.

---

# Frontend

## F1 — API layer

- [x] **1.** Run `npm run schema:pull`.
- [x] **2.** Create `graphql/signIn.graphql`, then run `npm run codegen` and `npm run persisted:copy`. Commit the backend's `persisted/frontend.json` in the backend.

<details><summary>Code: <code>graphql/signIn.graphql</code></summary>

```graphql
mutation SignIn {
  signIn {
    id
    isOperator
  }
}
```

</details>

- [x] **3.** Create `src/lib/api/authEvents.ts`: how the API layer reports a refused token or a missing account.

<details><summary>Code: <code>src/lib/api/authEvents.ts</code></summary>

```ts
/** Tells the auth provider when the API refuses a token or an account. A small
 * event list, so the request layer doesn't import React code. */
export type AuthEvent = "unauthorized" | "accountRequired";

type Listener = (event: AuthEvent) => void;

const listeners = new Set<Listener>();

/** Adds a listener; returns the function that removes it. */
export function onAuthEvent(listener: Listener): () => void {
  listeners.add(listener);
  return () => {
    listeners.delete(listener);
  };
}

/** Called by the request layer. */
export function emitAuthEvent(event: AuthEvent): void {
  for (const listener of listeners) listener(event);
}
```

</details>

- [x] **4.** Update the API files: error status and code, a timeout, the `signIn` call, and no retry on 4xx.

<details><summary>Changes: <code>src/lib/api/gql.ts</code></summary>

```diff
@@ -5,2 +5,3 @@
 import { getFirebaseAuth, isFirebaseConfigured } from "@/lib/auth/firebase";
+import { emitAuthEvent } from "./authEvents";
 
@@ -9,2 +10,3 @@
   message: string;
+  extensions?: { code?: string };
 }
@@ -16,3 +18,12 @@
   readonly operation: string;
-  constructor(operation: string, message: string) {
+  /** HTTP status; null when no response arrived. */
+  readonly status: number | null;
+  /** The API's error code, when it sent one. */
+  readonly code: string | null;
+  constructor(
+    operation: string,
+    message: string,
+    status: number | null = null,
+    code: string | null = null,
+  ) {
     super(message);
@@ -20,2 +31,4 @@
     this.operation = operation;
+    this.status = status;
+    this.code = code;
   }
@@ -48,2 +61,12 @@
 
+/** The first error code in a failed response; null when there is none. */
+async function errorCode(res: Response): Promise<string | null> {
+  try {
+    const body = (await res.json()) as { errors?: GraphQLErrorShape[] };
+    return body.errors?.[0]?.extensions?.code ?? null;
+  } catch {
+    return null;
+  }
+}
+
 async function idToken(): Promise<string | null> {
@@ -63,2 +86,3 @@
   variables?: TVariables,
+  options: { timeoutMs?: number } = {},
 ): Promise<TData> {
@@ -74,2 +98,5 @@
     method: "POST",
+    ...(options.timeoutMs === undefined
+      ? {}
+      : { signal: AbortSignal.timeout(options.timeoutMs) }),
     headers: {
@@ -85,3 +112,11 @@
   if (!res.ok) {
-    throw new GqlError(op, `API responded ${String(res.status)}.`);
+    const code = await errorCode(res);
+    if (res.status === 401) emitAuthEvent("unauthorized");
+    if (code === "ACCOUNT_REQUIRED") emitAuthEvent("accountRequired");
+    throw new GqlError(
+      op,
+      `API responded ${String(res.status)}.`,
+      res.status,
+      code,
+    );
   }
@@ -94,3 +129,8 @@
     console.error(`GraphQL errors in ${op}:`, envelope.errors);
-    throw new GqlError(op, envelope.errors[0]?.message ?? "Request failed.");
+    throw new GqlError(
+      op,
+      envelope.errors[0]?.message ?? "Request failed.",
+      res.status,
+      envelope.errors[0]?.extensions?.code ?? null,
+    );
   }
```

</details>

<details><summary>Changes: <code>src/lib/api/queryClient.ts</code></summary>

```diff
@@ -4,2 +4,10 @@
 import { QueryClient } from "@tanstack/react-query";
+import { GqlError } from "./gql";
+
+/** One retry, except when the API refused the request (4xx). */
+function retryOnce(failureCount: number, error: Error): boolean {
+  const status = error instanceof GqlError ? error.status : null;
+  const refused = status !== null && status >= 400 && status < 500;
+  return !refused && failureCount < 1;
+}
 
@@ -11,3 +19,3 @@
       refetchOnWindowFocus: false,
-      retry: 1,
+      retry: retryOnce,
     },
```

</details>

<details><summary>Changes: <code>src/lib/api/contract.ts</code></summary>

```diff
@@ -229,2 +229,4 @@
   me: () => Promise<Me | null>;
+  /** Records the current sign-in; creates the account on the first one (ADR-0040). */
+  signIn: () => Promise<Me>;
   seasonData: (season: number) => Promise<SeasonData>;
```

</details>

<details><summary>Changes: <code>src/lib/api/apiSource.ts</code></summary>

```diff
@@ -19,2 +19,3 @@
   PlayersDocument,
+  SignInDocument,
   StatLinesDocument,
@@ -249,2 +250,8 @@
   },
+  signIn: async () => {
+    const data = await gqlRequest(SignInDocument, undefined, {
+      timeoutMs: 10_000,
+    });
+    return data.signIn as Me;
+  },
   seasonData: fetchSeason,
```

</details>

<details><summary>Changes: <code>src/lib/api/sources.ts</code></summary>

```diff
@@ -22,2 +22,3 @@
   me: () => Promise.resolve({ id: "sample", isOperator: false }),
+  signIn: () => Promise.resolve({ id: "sample", isOperator: false }),
   seasonData: (season: number) =>
```

</details>

## F2 — Sign-in helpers

- [x] **1.** Create `src/lib/auth/recordSignIn.ts`: sends `signIn`, with 3 retries after 1, 2 and 4 seconds.

<details><summary>Code: <code>src/lib/auth/recordSignIn.ts</code></summary>

```ts
/** Sends signIn with automatic retries (accounts spec §5.3). */
import type { Me } from "@/lib/api/contract";
import { GqlError } from "@/lib/api/gql";
import { dataSource } from "@/lib/api/sources";

const WAITS_MS = [1_000, 2_000, 4_000];

/** Network failures, timeouts and 5xx are worth retrying; refusals are not. */
function canRetry(error: unknown): boolean {
  if (!(error instanceof GqlError) || error.status === null) return true;
  return error.status >= 500;
}

const wait = (ms: number) =>
  new Promise<void>((resolve) => {
    setTimeout(resolve, ms);
  });

async function attempt(): Promise<Me> {
  for (let tries = 0; ; tries += 1) {
    try {
      return await dataSource.signIn();
    } catch (error) {
      const ms = WAITS_MS.at(tries);
      if (ms === undefined || !canRetry(error)) throw error;
      await wait(ms);
    }
  }
}

let running: Promise<Me> | null = null;

/** One call at a time: a second caller gets the first caller's result. */
export function recordSignIn(): Promise<Me> {
  running ??= attempt().finally(() => {
    running = null;
  });
  return running;
}
```

</details>

- [x] **2.** Create `src/lib/auth/signInRecord.ts`: remembers which sign-in the backend confirmed, so a reload doesn't send it again and a failed one does.

<details><summary>Code: <code>src/lib/auth/signInRecord.ts</code></summary>

```ts
/** Remembers the last sign-in the backend confirmed, so a reload isn't a new
 * sign-in and a failed one is sent again (accounts spec §5.2). Storage may be
 * blocked; then every load sends, and the database ignores repeats. */
const KEY = "ffw-confirmed-sign-in";

/** One sign-in: who, and when (the token's auth_time). */
export interface SignInKey {
  uid: string;
  authTime: string;
}

const asText = (key: SignInKey): string => `${key.uid}|${key.authTime}`;

/** True when the backend has confirmed this sign-in. */
export function isConfirmed(key: SignInKey): boolean {
  try {
    return localStorage.getItem(KEY) === asText(key);
  } catch {
    return false;
  }
}

/** Saves a confirmed sign-in. */
export function saveConfirmed(key: SignInKey): void {
  try {
    localStorage.setItem(KEY, asText(key));
  } catch {
    // blocked storage: the next load sends again
  }
}
```

</details>

- [x] **3.** Create `src/lib/auth/emailLink.ts`: send a link, save the email, finish the link.

<details><summary>Code: <code>src/lib/auth/emailLink.ts</code></summary>

```ts
/** Email-link sign-in (ADR-0021; accounts spec §5.4). The email is never in
 * the link; the browser that asked for it keeps the email. */
import { getFirebaseAuth } from "./firebase";

const KEY = "ffw-email-for-sign-in";

/** The email this browser asked a link for; null when there is none. */
export function savedEmail(): string | null {
  try {
    return localStorage.getItem(KEY);
  } catch {
    return null;
  }
}

/** Forgets the saved email. */
export function forgetEmail(): void {
  try {
    localStorage.removeItem(KEY);
  } catch {
    // blocked storage: nothing was saved
  }
}

/** Emails a sign-in link, then saves the address in this browser. */
export async function sendLink(email: string): Promise<void> {
  const auth = await getFirebaseAuth();
  const { sendSignInLinkToEmail } = await import("@firebase/auth");
  await sendSignInLinkToEmail(auth, email, {
    url: `${window.location.origin}/sign-in/email`,
    handleCodeInApp: true,
  });
  try {
    localStorage.setItem(KEY, email);
  } catch {
    // blocked storage: the link page asks for the email
  }
}

/** True when this address is a Firebase sign-in link. */
export async function isLink(href: string): Promise<boolean> {
  const auth = await getFirebaseAuth();
  const { isSignInWithEmailLink } = await import("@firebase/auth");
  return isSignInWithEmailLink(auth, href);
}

/** Finishes sign-in, then forgets the email and the link's code. */
export async function finishLink(email: string, href: string): Promise<void> {
  const auth = await getFirebaseAuth();
  const { signInWithEmailLink } = await import("@firebase/auth");
  await signInWithEmailLink(auth, email, href);
  forgetEmail();
  window.history.replaceState(null, "", "/sign-in/email");
}
```

</details>

- [x] **4.** Create `src/lib/auth/authErrors.ts`: turns Firebase errors into messages.

<details><summary>Code: <code>src/lib/auth/authErrors.ts</code></summary>

```ts
/** Firebase error → what the person reads (accounts spec §6). */
function codeOf(error: unknown): string {
  return typeof error === "object" && error !== null && "code" in error
    ? String(error.code)
    : "";
}

const OFFLINE = "Can't connect. Check your internet and try again.";

/** True when the person closed the Google pop-up themselves. */
export function isCancelled(error: unknown): boolean {
  const code = codeOf(error);
  return (
    code === "auth/popup-closed-by-user" ||
    code === "auth/cancelled-popup-request"
  );
}

/** True when the browser refused the pop-up. */
export function isPopupBlocked(error: unknown): boolean {
  return codeOf(error) === "auth/popup-blocked";
}

/** Google sign-in failed. */
export function googleMessage(error: unknown): string {
  return codeOf(error) === "auth/network-request-failed"
    ? OFFLINE
    : "Google sign-in didn't finish. Try again.";
}

/** The sign-in email couldn't be sent. */
export function sendMessage(error: unknown): string {
  switch (codeOf(error)) {
    case "auth/network-request-failed":
      return OFFLINE;
    case "auth/invalid-email":
      return "Enter a valid email address.";
    case "auth/quota-exceeded":
    case "auth/too-many-requests":
      return "We can't send more sign-in emails right now. Use Google, or try again tomorrow.";
    default:
      return "We couldn't send the link. Try again.";
  }
}

/** What the email-link page shows after a failure. */
export type LinkProblem = "wrongEmail" | "expired" | "offline";

/** Why a link couldn't be finished. */
export function linkProblem(error: unknown): LinkProblem {
  switch (codeOf(error)) {
    case "auth/invalid-email":
      return "wrongEmail";
    case "auth/network-request-failed":
      return "offline";
    default:
      return "expired";
  }
}
```

</details>

## F3 — Session

- [x] **1.** Replace `src/lib/auth/AuthProvider.tsx`.

| When | What it does |
|---|---|
| New sign-in | Waits for the backend, then opens the app |
| Reload, sign-in confirmed | Opens the app; sends nothing |
| Reload, not confirmed | Sends it again in the background |
| Different user, or signed out | Clears saved data |
| API refuses the token | Signs out |

<details><summary>Code: <code>src/lib/auth/AuthProvider.tsx</code></summary>

```tsx
/** Auth context (foundation spec §5; accounts spec §5): Google and email-link
 * sign-in via Firebase, then the backend's signIn call. A labelled stub session
 * stands in when Firebase env is absent (local sample mode, spec §6.4). */
"use client";

import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useMemo,
  useRef,
  useState,
  type ReactNode,
} from "react";
import type { User } from "@firebase/auth";
import { onAuthEvent } from "@/lib/api/authEvents";
import { clearSessionCache, queryClient } from "@/lib/api/queryClient";
import { isPopupBlocked } from "./authErrors";
import { forgetEmail } from "./emailLink";
import { getFirebaseAuth, isFirebaseConfigured } from "./firebase";
import { recordSignIn } from "./recordSignIn";
import { isConfirmed, saveConfirmed } from "./signInRecord";

/** The signed-in account as the shell displays it. */
export interface AuthUser {
  name: string;
  email: string;
}

/** loading: not known yet. registering: signed in to Firebase, backend call running. */
export type AuthStatus = "loading" | "signedOut" | "registering" | "signedIn";

interface Session {
  status: AuthStatus;
  user: AuthUser | null;
  /** True while signIn is being sent in the background (after a reload). */
  recording: boolean;
}

interface AuthContextValue extends Session {
  /** False in sample mode (no Firebase env); the sign-in screen says so. */
  configured: boolean;
  signInWithGoogle: () => Promise<void>;
  /** Sends signIn again (the "Try again" button). */
  retrySignIn: () => Promise<void>;
  signOutUser: () => Promise<void>;
}

const AuthContext = createContext<AuthContextValue | null>(null);

const STUB_KEY = "ffw-stub-session";
const STUB_USER: AuthUser = { name: "Sample Owner", email: "sample@local" };
const SIGNED_OUT: Session = {
  status: "signedOut",
  user: null,
  recording: false,
};
const STUB_SESSION: Session = {
  status: "signedIn",
  user: STUB_USER,
  recording: false,
};

const displayOf = (user: User): AuthUser => ({
  name: user.displayName ?? user.email ?? "Account",
  email: user.email ?? "",
});

/** Records the sign-in and fills the `me` cache, unless the user changed meanwhile. */
async function register(user: User, isCurrent: () => boolean): Promise<void> {
  const { authTime } = await user.getIdTokenResult();
  const me = await recordSignIn();
  if (!isCurrent()) return;
  saveConfirmed({ uid: user.uid, authTime });
  queryClient.setQueryData(["me"], me);
}

/** Mounts once in the root layout; every screen reads auth through useAuth(). */
export function AuthProvider({ children }: { children: ReactNode }) {
  const [session, setSession] = useState<Session>({
    status: "loading",
    user: null,
    recording: false,
  });
  const current = useRef<User | null>(null);

  const onUser = useCallback(async (user: User | null, first: boolean) => {
    // a different user, or none: the last one's data must not stay (ADR-0001)
    if (current.current && current.current.uid !== user?.uid)
      clearSessionCache();
    current.current = user;
    if (!user) {
      setSession(SIGNED_OUT);
      return;
    }
    const display = displayOf(user);
    const isCurrent = () => current.current?.uid === user.uid;
    const { authTime } = await user.getIdTokenResult();
    if (!isCurrent()) return;
    const confirmed = isConfirmed({ uid: user.uid, authTime });
    // a reload opens the app at once; only a fresh sign-in waits for the backend
    setSession({
      status: confirmed || first ? "signedIn" : "registering",
      user: display,
      recording: !confirmed,
    });
    if (confirmed) return;
    try {
      await register(user, isCurrent);
    } catch {
      // AccountGate asks for `me` and shows what went wrong
    }
    if (isCurrent())
      setSession({ status: "signedIn", user: display, recording: false });
  }, []);

  const signOutUser = useCallback(async () => {
    // A second account in this browser must never see this one's data
    // (ADR-0001; foundation spec §6.3).
    clearSessionCache();
    forgetEmail();
    if (!isFirebaseConfigured) {
      sessionStorage.removeItem(STUB_KEY);
      setSession(SIGNED_OUT);
      return;
    }
    const auth = await getFirebaseAuth();
    const { signOut } = await import("@firebase/auth");
    await signOut(auth);
  }, []);

  useEffect(() => {
    // Subscription-style resolution: state updates happen in async callbacks,
    // never synchronously in the effect body (react-hooks/set-state-in-effect).
    const flags = { cancelled: false };
    let unsubscribe = () => {};
    void (async () => {
      if (!isFirebaseConfigured) {
        // stub mode: a session flag stands in for Firebase until config exists
        const hasStub = sessionStorage.getItem(STUB_KEY) === "1";
        await Promise.resolve();
        if (!flags.cancelled) {
          setSession(hasStub ? STUB_SESSION : SIGNED_OUT);
        }
        return;
      }
      const auth = await getFirebaseAuth();
      const { onAuthStateChanged } = await import("@firebase/auth");
      if (flags.cancelled) return;
      let first = true;
      unsubscribe = onAuthStateChanged(auth, (user) => {
        void onUser(user, first);
        first = false;
      });
    })();
    return () => {
      flags.cancelled = true;
      unsubscribe();
    };
  }, [onUser]);

  useEffect(
    () =>
      onAuthEvent((event) => {
        // the API refused the token: sign out, which leads to /sign-in
        if (event === "unauthorized") void signOutUser();
        // the API has no account: let AccountGate ask again and show its screen
        else if (queryClient.getQueryState(["me"])?.status === "success")
          void queryClient.resetQueries({ queryKey: ["me"] });
      }),
    [signOutUser],
  );

  const signInWithGoogle = useCallback(async () => {
    if (!isFirebaseConfigured) {
      sessionStorage.setItem(STUB_KEY, "1");
      setSession(STUB_SESSION);
      return;
    }
    const auth = await getFirebaseAuth();
    const { GoogleAuthProvider, signInWithPopup, signInWithRedirect } =
      await import("@firebase/auth");
    const google = new GoogleAuthProvider();
    try {
      await signInWithPopup(auth, google);
    } catch (error) {
      if (!isPopupBlocked(error)) throw error;
      await signInWithRedirect(auth, google);
    }
  }, []);

  const retrySignIn = useCallback(async () => {
    const user = current.current;
    if (user) await register(user, () => current.current?.uid === user.uid);
  }, []);

  const value = useMemo(
    () => ({
      ...session,
      configured: isFirebaseConfigured,
      signInWithGoogle,
      retrySignIn,
      signOutUser,
    }),
    [session, signInWithGoogle, retrySignIn, signOutUser],
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

/** Reads the auth context; throws outside AuthProvider (a wiring bug). */
export function useAuth(): AuthContextValue {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside <AuthProvider>");
  return ctx;
}
```

</details>

## F4 — Spinner and failure screens

- [x] **1.** Create `src/components/Spinner.tsx` and its styles.

<details><summary>Code: <code>src/components/Spinner.tsx</code></summary>

```tsx
import styles from "./Spinner.module.css";

/** A small busy mark; always shown beside words, so it is hidden from readers. */
export function Spinner() {
  return <span className={styles.spinner} aria-hidden />;
}
```

</details>

<details><summary>Code: <code>src/components/Spinner.module.css</code></summary>

```css
.spinner {
  display: inline-block;
  width: 14px;
  height: 14px;
  border: 2px solid var(--line-2);
  border-top-color: var(--accent);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media (prefers-reduced-motion: reduce) {
  .spinner {
    animation-duration: 4s;
  }
}
```

</details>

- [x] **2.** Replace `src/lib/auth/AccountGate.tsx`: "Signing in…", "Your account isn't set up yet" and "Couldn't check your account", with Try again and Sign out.

<details><summary>Code: <code>src/lib/auth/AccountGate.tsx</code></summary>

```tsx
/** Shown when sign-in couldn't finish (accounts spec §6.4): no account yet, or
 * the account couldn't be checked. No data is fetched behind it. */
"use client";

import { useState, type ReactNode } from "react";
import { Spinner } from "@/components/Spinner";
import { GqlError } from "@/lib/api/gql";
import { useMe } from "@/lib/api/hooks";
import { useAuth } from "./AuthProvider";
import styles from "./AccountGate.module.css";

/** Sits inside RequireAuth, around the app shell's content. */
export function AccountGate({ children }: { children: ReactNode }) {
  const me = useMe();
  const { recording, retrySignIn, signOutUser } = useAuth();
  const [busy, setBusy] = useState(false);

  if (me.data) return <>{children}</>;
  // no flash of content while the account check runs
  if (me.isLoading && !busy) return null;
  // signIn is still being sent: wait for it before saying anything is wrong
  if (recording) {
    return (
      <div className={styles.wrap}>
        <p role="status">
          <Spinner /> Signing in…
        </p>
      </div>
    );
  }

  const noAccount =
    me.error instanceof GqlError && me.error.code === "ACCOUNT_REQUIRED";

  const tryAgain = async () => {
    setBusy(true);
    try {
      await retrySignIn();
    } catch {
      await me.refetch();
    }
    setBusy(false);
  };

  return (
    <div className={styles.wrap}>
      <div className={styles.panel} role="alert">
        <h1>
          {noAccount
            ? "Your account isn't set up yet"
            : "Couldn't check your account"}
        </h1>
        <p>
          {noAccount
            ? "You're signed in, but we couldn't finish creating your account. No data is shown until it's done."
            : "The app can't reach the server."}
        </p>
        <button
          type="button"
          className={styles.btn}
          disabled={busy}
          aria-busy={busy}
          onClick={() => {
            void tryAgain();
          }}
        >
          {busy ? (
            <>
              <Spinner /> Trying again…
            </>
          ) : (
            "Try again"
          )}
        </button>{" "}
        <button
          type="button"
          className={styles.btn}
          disabled={busy}
          onClick={() => {
            void signOutUser();
          }}
        >
          Sign out
        </button>
      </div>
    </div>
  );
}
```

</details>

## F5 — Sign-in page

- [x] **1.** Create `src/app/sign-in/SignInFrame.tsx`: the box both sign-in pages use.

<details><summary>Code: <code>src/app/sign-in/SignInFrame.tsx</code></summary>

```tsx
import type { ReactNode } from "react";
import styles from "./page.module.css";

/** The centered box both sign-in pages share. */
export function SignInFrame({ children }: { children: ReactNode }) {
  return (
    <div className={styles.signin}>
      <div className={styles.box}>
        <div className={styles.brand}>
          <span className={styles.mark} aria-hidden>
            FW
          </span>
          <span>
            <b>Fantasy Workbench</b>
            <span className={styles.brandSub}>Runpure FF · Phase 1</span>
          </span>
        </div>
        <div className={styles.panel}>{children}</div>
      </div>
    </div>
  );
}
```

</details>

- [x] **2.** Replace `src/app/sign-in/page.tsx`: Google, email form, spinner, "Check your email". The invite-only line is gone.

<details><summary>Code: <code>src/app/sign-in/page.tsx</code></summary>

```tsx
/** Sign-in screen (accounts spec §6.1, §6.2): Google or an email link. Sample
 * mode (no Firebase env) starts a labelled stub session instead. */
"use client";

import { useRouter } from "next/navigation";
import { useEffect, useRef, useState, type SyntheticEvent } from "react";
import { Spinner } from "@/components/Spinner";
import { useAuth } from "@/lib/auth/AuthProvider";
import { googleMessage, isCancelled, sendMessage } from "@/lib/auth/authErrors";
import { forgetEmail, sendLink } from "@/lib/auth/emailLink";
import { SignInFrame } from "./SignInFrame";
import styles from "./page.module.css";

type Busy = "google" | "email" | null;

/** Renders signed out; goes to the app once sign-in is done. */
export default function SignInPage() {
  const { status, configured, signInWithGoogle } = useAuth();
  const router = useRouter();
  const [busy, setBusy] = useState<Busy>(null);
  const [error, setError] = useState<string | null>(null);
  const [email, setEmail] = useState("");
  const [sentTo, setSentTo] = useState<string | null>(null);
  const heading = useRef<HTMLHeadingElement>(null);

  useEffect(() => {
    if (status === "signedIn") router.replace("/players");
  }, [status, router]);

  useEffect(() => {
    if (sentTo !== null) heading.current?.focus();
  }, [sentTo]);

  if (status === "loading" || status === "signedIn") return null;

  const working: Busy = status === "registering" ? (busy ?? "google") : busy;

  const onGoogle = () => {
    setBusy("google");
    setError(null);
    signInWithGoogle()
      .catch((err: unknown) => {
        if (!isCancelled(err)) setError(googleMessage(err));
      })
      .finally(() => {
        setBusy(null);
      });
  };

  const onEmail = (event: SyntheticEvent) => {
    event.preventDefault();
    const address = email.trim();
    setError(null);
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(address)) {
      setError("Enter a valid email address.");
      return;
    }
    setBusy("email");
    sendLink(address)
      .then(() => {
        setSentTo(address);
      })
      .catch((err: unknown) => {
        setError(sendMessage(err));
      })
      .finally(() => {
        setBusy(null);
      });
  };

  if (sentTo !== null) {
    return (
      <SignInFrame>
        <h1 ref={heading} tabIndex={-1}>
          Check your email
        </h1>
        <p className={styles.lede}>
          We sent a sign-in link to <b>{sentTo}</b>. Open it on this device to
          sign in automatically.
        </p>
        <button
          type="button"
          className={styles.provider}
          onClick={() => {
            forgetEmail();
            setSentTo(null);
          }}
        >
          Use a different email
        </button>
      </SignInFrame>
    );
  }

  return (
    <SignInFrame>
      <h1>Sign in</h1>
      <p className={styles.lede}>New here? This creates your account.</p>
      <button
        type="button"
        className={styles.provider}
        onClick={onGoogle}
        disabled={working !== null}
        aria-busy={working === "google"}
      >
        {working === "google" ? (
          <>
            <Spinner /> Signing in…
          </>
        ) : configured ? (
          "Continue with Google"
        ) : (
          "Continue (sample mode)"
        )}
      </button>
      {configured ? (
        <form onSubmit={onEmail} noValidate>
          <p className={styles.or}>or</p>
          <label className={styles.label} htmlFor="email">
            Email
          </label>
          <input
            id="email"
            className={styles.input}
            type="email"
            autoComplete="email"
            value={email}
            disabled={working !== null}
            onChange={(event) => {
              setEmail(event.target.value);
            }}
          />
          <button
            type="submit"
            className={styles.provider}
            disabled={working !== null}
            aria-busy={working === "email"}
          >
            {working === "email" ? (
              <>
                <Spinner /> Sending…
              </>
            ) : (
              "Email me a sign-in link"
            )}
          </button>
        </form>
      ) : (
        <p className={styles.hint}>
          Firebase isn&apos;t configured in this build; a labelled sample
          session is used instead (see .env.example).
        </p>
      )}
      {error && (
        <p className={styles.err} role="alert">
          {error}
        </p>
      )}
    </SignInFrame>
  );
}
```

</details>

- [x] **3.** Add the styles to `page.module.css`.

<details><summary>Changes: <code>src/app/sign-in/page.module.css</code></summary>

```diff
@@ -124 +124,34 @@
 }
+
+.or {
+  color: var(--muted);
+  font-size: 12px;
+  text-align: center;
+  margin: 16px 0;
+}
+
+.label {
+  display: block;
+  font-size: 12.5px;
+  font-weight: 600;
+  margin-bottom: 6px;
+}
+
+.input {
+  width: 100%;
+  background: var(--panel-2);
+  border: 1px solid var(--line);
+  border-radius: 9px;
+  color: var(--text);
+  font-size: 16px;
+  padding: 10px 12px;
+  margin-bottom: 12px;
+}
+
+.working {
+  display: flex;
+  align-items: center;
+  justify-content: center;
+  gap: 9px;
+  font-size: 13.5px;
+}
```

</details>

## F6 — Email link page

- [x] **1.** Create `src/app/sign-in/email/page.tsx`: signs in automatically, or asks for the email; handles a wrong email, an old link and no connection.

<details><summary>Code: <code>src/app/sign-in/email/page.tsx</code></summary>

```tsx
/** Finishes an email link (accounts spec §6.3): automatic in the browser that
 * asked for it; anywhere else it asks for the email. */
"use client";

import Link from "next/link";
import { useRouter } from "next/navigation";
import { useEffect, useRef, useState, type SyntheticEvent } from "react";
import { Spinner } from "@/components/Spinner";
import { useAuth } from "@/lib/auth/AuthProvider";
import { linkProblem, type LinkProblem } from "@/lib/auth/authErrors";
import { finishLink, isLink, savedEmail } from "@/lib/auth/emailLink";
import { SignInFrame } from "../SignInFrame";
import styles from "../page.module.css";

type View = "working" | "ask" | "expired";

/** Opened from the emailed link; goes to the app once sign-in is done. */
export default function EmailLinkPage() {
  const { status, configured } = useAuth();
  const router = useRouter();
  const [view, setView] = useState<View>("working");
  const [problem, setProblem] = useState<LinkProblem | null>(null);
  const [email, setEmail] = useState("");
  const started = useRef(false);

  useEffect(() => {
    if (status === "signedIn") router.replace("/players");
    if (status === "signedOut" && !configured) router.replace("/sign-in");
  }, [status, configured, router]);

  const finish = async (address: string) => {
    setView("working");
    setProblem(null);
    try {
      await finishLink(address, window.location.href);
    } catch (error) {
      const why = linkProblem(error);
      setProblem(why);
      setView(why === "expired" ? "expired" : "ask");
      setEmail(address);
    }
  };

  useEffect(() => {
    // once only: a link works a single time
    if (status !== "signedOut" || !configured || started.current) return;
    started.current = true;
    void (async () => {
      if (!(await isLink(window.location.href))) {
        setView("expired");
        return;
      }
      const address = savedEmail();
      if (address === null) setView("ask");
      else await finish(address);
    })();
  }, [status, configured]);

  if (status === "loading" || status === "signedIn") return null;

  if (view === "expired") {
    return (
      <SignInFrame>
        <h1>Link not valid</h1>
        <p className={styles.lede}>
          This link has expired or was already used.
        </p>
        <Link className={styles.provider} href="/sign-in">
          Get a new link
        </Link>
      </SignInFrame>
    );
  }

  if (view === "working" || status === "registering") {
    return (
      <SignInFrame>
        <p className={styles.working} role="status">
          <Spinner /> Signing in…
        </p>
      </SignInFrame>
    );
  }

  return (
    <SignInFrame>
      <h1>Confirm your email</h1>
      <p className={styles.lede}>
        Enter the email address the link was sent to.
      </p>
      <form
        noValidate
        onSubmit={(event: SyntheticEvent) => {
          event.preventDefault();
          void finish(email.trim());
        }}
      >
        <label className={styles.label} htmlFor="email">
          Email
        </label>
        <input
          id="email"
          className={styles.input}
          type="email"
          autoComplete="email"
          value={email}
          onChange={(event) => {
            setEmail(event.target.value);
          }}
        />
        <button type="submit" className={styles.provider}>
          {problem === "offline" ? "Try again" : "Sign in"}
        </button>
      </form>
      {problem !== null && (
        <p className={styles.err} role="alert">
          {problem === "wrongEmail"
            ? "That isn't the email this link was sent to."
            : "Can't connect. Check your internet and try again."}
        </p>
      )}
    </SignInFrame>
  );
}
```

</details>

## F7 — Tests and finish

- [x] **1.** Add and update the tests.

| File | Covers |
|---|---|
| `recordSignIn.test.ts` | Retry timing, when it stops, no double calls |
| `AuthProvider.test.tsx` | New sign-in, reload, failed sign-in, changed user, refused token |
| `AccountGate.test.tsx` | Both failure screens |
| `emailLink.test.ts` | No email in the link; email and code removed afterward |
| `page.live.test.tsx` | Double click, spinner, messages, sending a link |
| `email/page.test.tsx` | Automatic sign-in, asking for the email, old link |
| `gql.test.ts`, `page.test.tsx` | 401 and 403; invite-only line gone |

<details><summary>Code: <code>src/lib/auth/recordSignIn.test.ts</code></summary>

```ts
import { afterEach, beforeEach, expect, test, vi } from "vitest";
import { GqlError } from "@/lib/api/gql";
import { recordSignIn } from "./recordSignIn";

const signIn = vi.hoisted(() => vi.fn());
vi.mock("@/lib/api/sources", () => ({ dataSource: { signIn } }));

const me = { id: "u", isOperator: false };
const down = new TypeError("network");

beforeEach(() => {
  vi.useFakeTimers();
  signIn.mockReset();
});
afterEach(() => {
  vi.useRealTimers();
});

test("retries after 1, 2 and 4 seconds, then succeeds", async () => {
  signIn.mockRejectedValueOnce(down).mockRejectedValueOnce(down);
  signIn.mockRejectedValueOnce(new GqlError("SignIn", "x", 503));
  signIn.mockResolvedValueOnce(me);
  const result = recordSignIn();
  await vi.advanceTimersByTimeAsync(999);
  expect(signIn).toHaveBeenCalledTimes(1);
  await vi.advanceTimersByTimeAsync(1);
  expect(signIn).toHaveBeenCalledTimes(2);
  await vi.advanceTimersByTimeAsync(2_000);
  expect(signIn).toHaveBeenCalledTimes(3);
  await vi.advanceTimersByTimeAsync(4_000);
  await expect(result).resolves.toEqual(me);
});

test("stops after 3 retries", async () => {
  signIn.mockRejectedValue(down);
  const result = recordSignIn();
  const failed = expect(result).rejects.toBe(down);
  await vi.advanceTimersByTimeAsync(60_000);
  await failed;
  expect(signIn).toHaveBeenCalledTimes(4);
});

test.each([401, 403, 429])("does not retry %i", async (status) => {
  signIn.mockRejectedValue(new GqlError("SignIn", "no", status));
  await expect(recordSignIn()).rejects.toBeInstanceOf(GqlError);
  expect(signIn).toHaveBeenCalledTimes(1);
});

test("a second call while one runs shares it", async () => {
  signIn.mockResolvedValue(me);
  await Promise.all([recordSignIn(), recordSignIn()]);
  expect(signIn).toHaveBeenCalledTimes(1);
});
```

</details>

<details><summary>Code: <code>src/lib/auth/AuthProvider.test.tsx</code></summary>

```tsx
/** Session behavior (accounts spec §5), with Firebase and the API faked. */
import { act, render, screen, waitFor } from "@testing-library/react";
import { beforeEach, expect, test, vi } from "vitest";
import { emitAuthEvent } from "@/lib/api/authEvents";
import { queryClient } from "@/lib/api/queryClient";
import { AuthProvider, useAuth } from "./AuthProvider";

const fake = vi.hoisted(() => ({
  listener: null as null | ((user: unknown) => void),
  signOut: vi.fn(),
  record: vi.fn(),
}));
vi.mock("./firebase", () => ({
  isFirebaseConfigured: true,
  getFirebaseAuth: () => Promise.resolve({}),
}));
vi.mock("@firebase/auth", () => ({
  onAuthStateChanged: (_auth: unknown, listener: (user: unknown) => void) => {
    fake.listener = listener;
    return () => {};
  },
  signOut: fake.signOut,
}));
vi.mock("./recordSignIn", () => ({ recordSignIn: fake.record }));

const person = (uid: string, authTime = "t1") => ({
  uid,
  displayName: uid,
  email: `${uid}@x.test`,
  getIdTokenResult: () => Promise.resolve({ authTime }),
});

function Status() {
  return <p>{useAuth().status}</p>;
}

async function start(firstUser: unknown) {
  render(
    <AuthProvider>
      <Status />
    </AuthProvider>,
  );
  await waitFor(() => {
    expect(fake.listener).not.toBeNull();
  });
  await change(firstUser);
}
async function change(user: unknown) {
  await act(async () => {
    fake.listener?.(user);
    await Promise.resolve();
  });
}

beforeEach(() => {
  fake.listener = null;
  fake.signOut.mockReset();
  fake.record.mockReset().mockResolvedValue({ id: "a", isOperator: false });
  localStorage.clear();
  queryClient.clear();
});

test("a fresh sign-in waits for the backend, then is signed in", async () => {
  let done: (me: unknown) => void = () => {};
  fake.record.mockReturnValue(
    new Promise((resolve) => {
      done = resolve;
    }),
  );
  await start(null);
  expect(screen.getByText("signedOut")).toBeInTheDocument();
  await change(person("a"));
  await screen.findByText("registering");
  act(() => {
    done({ id: "a", isOperator: false });
  });
  await screen.findByText("signedIn");
  expect(queryClient.getQueryData(["me"])).toEqual({
    id: "a",
    isOperator: false,
  });
});

test("a reload after success sends nothing; a new sign-in sends again", async () => {
  await start(person("a"));
  await waitFor(() => {
    expect(fake.record).toHaveBeenCalledTimes(1);
  });
  await change(person("a"));
  expect(fake.record).toHaveBeenCalledTimes(1);
  await change(person("a", "t2"));
  await waitFor(() => {
    expect(fake.record).toHaveBeenCalledTimes(2);
  });
});

test("a reload after a failure opens the app and sends again", async () => {
  fake.record.mockRejectedValue(new Error("down"));
  await start(person("a"));
  await screen.findByText("signedIn");
  await waitFor(() => {
    expect(fake.record).toHaveBeenCalledTimes(1);
  });
  expect(localStorage.length).toBe(0);
});

test("changing user clears the last user's data", async () => {
  await start(person("a"));
  queryClient.setQueryData(["private"], "a's data");
  await change(person("b"));
  expect(queryClient.getQueryData(["private"])).toBeUndefined();
});

test("a refused token signs out and clears data", async () => {
  await start(person("a"));
  queryClient.setQueryData(["private"], "a's data");
  act(() => {
    emitAuthEvent("unauthorized");
  });
  await waitFor(() => {
    expect(fake.signOut).toHaveBeenCalledOnce();
  });
  expect(queryClient.getQueryData(["private"])).toBeUndefined();
});
```

</details>

<details><summary>Code: <code>src/lib/auth/AccountGate.test.tsx</code></summary>

```tsx
/** What shows when sign-in couldn't finish (accounts spec §6.4). */
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { beforeEach, expect, test, vi } from "vitest";
import { GqlError } from "@/lib/api/gql";
import { AccountGate } from "./AccountGate";

type Fake = Record<"me" | "auth", Record<string, unknown>>;
const fake = vi.hoisted((): Fake => ({ me: {}, auth: {} }));
vi.mock("@/lib/api/hooks", () => ({ useMe: () => fake.me }));
vi.mock("./AuthProvider", () => ({ useAuth: () => fake.auth }));

const show = () =>
  render(
    <AccountGate>
      <p>the app</p>
    </AccountGate>,
  );

beforeEach(() => {
  fake.me = { isLoading: false, refetch: vi.fn() };
  fake.auth = { recording: false, retrySignIn: vi.fn(), signOutUser: vi.fn() };
});

test("an account opens the app", () => {
  fake.me.data = { id: "a", isOperator: false };
  show();
  expect(screen.getByText("the app")).toBeInTheDocument();
});

test("no account: says so, hides the app, and Try again sends signIn", async () => {
  fake.me.error = new GqlError("Me", "x", 403, "ACCOUNT_REQUIRED");
  show();
  expect(
    screen.getByRole("heading", { name: "Your account isn't set up yet" }),
  ).toBeInTheDocument();
  expect(screen.queryByText("the app")).toBeNull();
  await userEvent.click(screen.getByRole("button", { name: "Try again" }));
  expect(fake.auth.retrySignIn).toHaveBeenCalledOnce();
});

test("server unreachable: says the account couldn't be checked", () => {
  fake.me.error = new TypeError("network");
  show();
  expect(
    screen.getByRole("heading", { name: "Couldn't check your account" }),
  ).toBeInTheDocument();
});

test("while signIn is being sent, no problem is shown yet", () => {
  fake.me.error = new GqlError("Me", "x", 403, "ACCOUNT_REQUIRED");
  fake.auth.recording = true;
  show();
  expect(screen.getByRole("status")).toHaveTextContent("Signing in…");
  expect(screen.queryByRole("alert")).toBeNull();
});
```

</details>

<details><summary>Code: <code>src/lib/auth/emailLink.test.ts</code></summary>

```ts
/** Email-link rules (accounts spec §5.4), with Firebase faked. */
import { beforeEach, expect, test, vi } from "vitest";
import { finishLink, savedEmail, sendLink } from "./emailLink";

const fire = vi.hoisted(() => ({
  sendSignInLinkToEmail: vi.fn(),
  signInWithEmailLink: vi.fn(),
}));
vi.mock("./firebase", () => ({ getFirebaseAuth: () => Promise.resolve({}) }));
vi.mock("@firebase/auth", () => fire);

beforeEach(() => {
  localStorage.clear();
  fire.sendSignInLinkToEmail.mockReset().mockResolvedValue(undefined);
  fire.signInWithEmailLink.mockReset().mockResolvedValue(undefined);
});

test("the link never holds the email; this browser keeps it", async () => {
  await sendLink("a@x.test");
  const settings = fire.sendSignInLinkToEmail.mock.calls[0]?.[2] as {
    url: string;
  };
  expect(settings.url).toBe(`${window.location.origin}/sign-in/email`);
  expect(savedEmail()).toBe("a@x.test");
});

test("nothing is saved when the email couldn't be sent", async () => {
  fire.sendSignInLinkToEmail.mockRejectedValue(new Error("no"));
  await expect(sendLink("a@x.test")).rejects.toThrow();
  expect(savedEmail()).toBeNull();
});

test("finishing forgets the email and removes the code from the address", async () => {
  await sendLink("a@x.test");
  window.history.replaceState(null, "", "/sign-in/email?oobCode=secret");
  await finishLink("a@x.test", window.location.href);
  expect(savedEmail()).toBeNull();
  expect(window.location.href).not.toContain("oobCode");
});
```

</details>

<details><summary>Code: <code>src/app/sign-in/page.live.test.tsx</code></summary>

```tsx
/** Sign-in page with Firebase configured (accounts spec §6.1, §6.2). */
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { beforeEach, expect, test, vi } from "vitest";
import SignInPage from "./page";

const fake = vi.hoisted(() => ({
  google: vi.fn(),
  send: vi.fn(),
  status: "signedOut",
}));
vi.mock("next/navigation", () => ({ useRouter: () => ({ replace: vi.fn() }) }));
vi.mock("@/lib/auth/AuthProvider", () => ({
  useAuth: () => ({
    status: fake.status,
    configured: true,
    signInWithGoogle: fake.google,
  }),
}));
vi.mock("@/lib/auth/emailLink", () => ({
  sendLink: fake.send,
  forgetEmail: vi.fn(),
}));

beforeEach(() => {
  fake.status = "signedOut";
  fake.google.mockReset().mockReturnValue(new Promise(() => {}));
  fake.send.mockReset().mockResolvedValue(undefined);
});

const google = () =>
  screen.getByRole("button", { name: /Continue with Google|Signing in/ });

test("a double click signs in once; the button is disabled and busy", async () => {
  render(<SignInPage />);
  await userEvent.dblClick(google());
  expect(fake.google).toHaveBeenCalledOnce();
  expect(google()).toBeDisabled();
  expect(google()).toHaveTextContent("Signing in…");
  expect(screen.getByLabelText("Email")).toBeDisabled();
});

test("the button stays busy while the backend registers the sign-in", () => {
  fake.status = "registering";
  render(<SignInPage />);
  expect(google()).toBeDisabled();
});

test("closing the pop-up is not an error; a failure is", async () => {
  fake.google.mockRejectedValueOnce({ code: "auth/popup-closed-by-user" });
  render(<SignInPage />);
  await userEvent.click(google());
  expect(screen.queryByRole("alert")).toBeNull();
  fake.google.mockRejectedValueOnce({ code: "auth/internal-error" });
  await userEvent.click(google());
  expect(screen.getByRole("alert")).toHaveTextContent(
    "Google sign-in didn't finish. Try again.",
  );
});

test("sends a link, then says to check the email", async () => {
  render(<SignInPage />);
  await userEvent.type(screen.getByLabelText("Email"), " a@x.test ");
  await userEvent.click(
    screen.getByRole("button", { name: "Email me a sign-in link" }),
  );
  expect(fake.send).toHaveBeenCalledWith("a@x.test");
  expect(
    screen.getByRole("heading", { name: "Check your email" }),
  ).toBeInTheDocument();
});

test("a bad address is never sent; the daily limit is explained", async () => {
  render(<SignInPage />);
  const button = screen.getByRole("button", {
    name: "Email me a sign-in link",
  });
  await userEvent.type(screen.getByLabelText("Email"), "nope");
  await userEvent.click(button);
  expect(fake.send).not.toHaveBeenCalled();
  expect(screen.getByRole("alert")).toHaveTextContent(
    "Enter a valid email address.",
  );
  fake.send.mockRejectedValue({ code: "auth/quota-exceeded" });
  await userEvent.type(screen.getByLabelText("Email"), "@x.test");
  await userEvent.click(button);
  expect(screen.getByRole("alert")).toHaveTextContent(
    "We can't send more sign-in emails right now.",
  );
});
```

</details>

<details><summary>Code: <code>src/app/sign-in/email/page.test.tsx</code></summary>

```tsx
/** Email-link page (accounts spec §6.3). */
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { beforeEach, expect, test, vi } from "vitest";
import EmailLinkPage from "./page";

const link = vi.hoisted(() => ({
  isLink: vi.fn(),
  savedEmail: vi.fn(),
  finishLink: vi.fn(),
}));
vi.mock("@/lib/auth/emailLink", () => link);
vi.mock("next/navigation", () => ({ useRouter: () => ({ replace: vi.fn() }) }));
vi.mock("@/lib/auth/AuthProvider", () => ({
  useAuth: () => ({ status: "signedOut", configured: true }),
}));

beforeEach(() => {
  link.isLink.mockReset().mockResolvedValue(true);
  link.savedEmail.mockReset().mockReturnValue(null);
  link.finishLink.mockReset().mockResolvedValue(undefined);
});

test("the same browser finishes with no click", async () => {
  link.savedEmail.mockReturnValue("a@x.test");
  render(<EmailLinkPage />);
  await waitFor(() => {
    expect(link.finishLink).toHaveBeenCalledWith(
      "a@x.test",
      expect.any(String),
    );
  });
  expect(link.finishLink).toHaveBeenCalledOnce();
  expect(screen.getByRole("status")).toHaveTextContent("Signing in…");
});

test("another browser asks for the email; a wrong one is refused", async () => {
  link.finishLink.mockRejectedValueOnce({ code: "auth/invalid-email" });
  render(<EmailLinkPage />);
  await userEvent.type(await screen.findByLabelText("Email"), "b@x.test");
  await userEvent.click(screen.getByRole("button", { name: "Sign in" }));
  expect(await screen.findByRole("alert")).toHaveTextContent(
    "That isn't the email this link was sent to.",
  );
  expect(screen.getByLabelText("Email")).toHaveValue("b@x.test");
});

test("an old link offers a new one", async () => {
  link.savedEmail.mockReturnValue("a@x.test");
  link.finishLink.mockRejectedValue({ code: "auth/invalid-action-code" });
  render(<EmailLinkPage />);
  expect(
    await screen.findByRole("link", { name: "Get a new link" }),
  ).toHaveAttribute("href", "/sign-in");
});
```

</details>

<details><summary>Changes: <code>src/lib/api/gql.test.ts</code></summary>

```diff
@@ -4,2 +4,3 @@
 import { MeDocument } from "../../../generated/graphql";
+import { onAuthEvent } from "./authEvents";
 import { gqlRequest, GqlError } from "./gql";
@@ -50 +51,25 @@
 });
+
+test.each([
+  [401, {}, "unauthorized"],
+  [
+    403,
+    { errors: [{ message: "x", extensions: { code: "ACCOUNT_REQUIRED" } }] },
+    "accountRequired",
+  ],
+])("HTTP %i tells the auth provider", async (status, body, event) => {
+  vi.stubGlobal(
+    "fetch",
+    vi.fn(() =>
+      Promise.resolve(new Response(JSON.stringify(body), { status })),
+    ),
+  );
+  const heard = vi.fn();
+  const stop = onAuthEvent(heard);
+  const error = await gqlRequest(MeDocument, undefined).catch(
+    (err: unknown) => err,
+  );
+  stop();
+  expect(error).toMatchObject({ status });
+  expect(heard).toHaveBeenCalledExactlyOnceWith(event);
+});
```

</details>

<details><summary>Changes: <code>src/app/sign-in/page.test.tsx</code></summary>

```diff
@@ -21,5 +21,3 @@
   });
-  expect(
-    screen.getByText(/Invite only — accounts are created by the owner/),
-  ).toBeInTheDocument();
+  expect(screen.queryByText(/Invite only/)).toBeNull();
   await userEvent.click(button);
```

</details>

- [x] **2.** Run `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build` and `npm audit --omit=dev --audit-level=high`.
- [ ] **3.** In the browser: check phone and desktop width, keyboard only, and focus (spec §6.5).
- [x] **4.** Commit, staging files by name: F1; F2 and F3; F4 to F6; each with its tests.

---

# V — Verify with real accounts

**Set up (owner)**
- [ ] **1.** Firebase: turn on Google and Email link; keep one account per email; check `localhost` is allowed.
- [ ] **2.** Frontend `.env.local`: the four Firebase settings, and the API as the data source.
- [ ] **3.** Backend: service-account key in `FIREBASE_SERVICE_ACCOUNT`, sign-in bypass off.
- [ ] **4.** Back up the database, stop the backend, run `0019`, start the new backend.

**Check**
- [ ] **5.** First Google sign-in: one account row and one login row. Reload: no new row. Sign out and in: one more login row.
- [ ] **6.** Email link: same browser needs no click; another browser asks for the email. Spark sends 5 emails a day.
- [ ] **7.** Same address by Google and by email link: one account.
- [ ] **8.** Pop-up blocked: the redirect works.
- [ ] **9.** Backend stopped during sign-in: retries, then "Couldn't check your account". Start it: Try again works.
- [ ] **10.** Account row missing and sign-in failing: "Your account isn't set up yet". Try again creates it.

**Close**
- [ ] **11.** Independent security review; fix what it finds.
- [ ] **12.** Record evidence for A1–A14. Mark the specs built. Add **Implementation started** to ADR-0021 and ADR-0040 to ADR-0043.
- [ ] **13.** The owner opens and merges the pull requests: backend first, then frontend. Each lists the spec under `Implements:`.
