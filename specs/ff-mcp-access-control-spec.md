# Implementation Spec — MCP Access Control

**Sign-in for AI clients (E09.3), how the MCP server reaches the backend as a user (E09.4), and the token checks in the MCP server (part of E09.5). Built in Phase 6.**

**Date:** 2026-12-02 · **Version:** v0.2 · **Status:** Direction approved (owner, 2026-12-02). **The production details in §0.4 are provisional until Phase 6; merging this document doesn't approve them.** No code exists. **Phase 6 can't start until the real-client test (Phase 0B) passes.**
**Implements:** [`prds/feature-watch-list-and-ai-access.md`](../prds/feature-watch-list-and-ai-access.md) WA-10, WA-11.
**Evidence:** [Phase 0 research](../research/e09-phase0-feasibility-research-2026-12-01.md).

## 0. Decisions

### 0.1 Owner decisions

| Source | What it means here |
|---|---|
| [ADR-0045](../design/decisions/ADR-0045-issue-mcp-tokens-from-node-oidc-provider-in-the-backend.md) (D11, D12, D14, D26, D28) | node-oidc-provider in the backend; subject is the Firebase uid; two scopes; Phase 6 |
| [ADR-0039](../design/decisions/ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md) (D13, O6) | Token exchange through a custom grant |
| Owner, 2026-12-02 | Security requirements marked "required" in §1 and §4, and the checks in §7; consent wording accepted as a starting point |
| Owner, 2026-12-02 | Phase 0B is required before Phase 6. The spike's 300 s code lifetime is not production policy |
| D27 | Local identity is removed in this phase |

### 0.2 Deferred to Phase 6 by the owner

| Item | Why here |
|---|---|
| How ADR-0037's inactivity sign-out applies to MCP sessions | **No session policy is set.** Session, grant and refresh-token lifetimes depend on it |
| O8 reviewer accounts | Creating, onboarding and revoking |
| O5 request limits | From measured use |

### 0.3 What the spike showed, and what it didn't

| Shown by automated checks (synthetic user) | Not shown |
|---|---|
| Discovery, protected-resource metadata, PKCE, token for the right audience | A real Claude client signing in |
| Exchange: subject kept, actor recorded, scope can only narrow; wrong audience, tampering, other clients and revoked grants refused | Anything on production storage, keys, HTTPS or load |
| A used authorization code is refused, and the reuse also ends the grant; missing or wrong PKCE verifier refused (tests 4.1–4.4, 2026-12-02) | The same under MySQL storage with concurrent requests |
| Library default refuses Claude Code's random loopback port | Whether Claude needs the older discovery path |
| JWT access tokens can't be revoked one at a time; grants can | Connectors that run from Anthropic's servers, which need public HTTPS |

### 0.4 Provisional until Phase 6 (owner, 2026-12-02)

These are Claude's proposals. They are confirmed or changed in Phase 6, after the Phase 0B result, with the owner's approval:

- Authorization-code and token lifetimes; JWT or another token form.
- Client-registration settings.
- Signing-key rotation procedures.
- Session, grant and refresh-token behavior; inactivity sign-out.
- Evaluation-account renewal; reviewer provisioning and revocation.
- The final consent wording and behavior.

## 1. Authorization server (E09.3)

- node-oidc-provider mounted in the backend process, its own path prefix and cookies. Version: the one tested in Phase 0B, pinned exactly; the full authorization suite reruns before any upgrade. A dependency audit is run on install and recorded, including the koa advisories in the research note.
- **Publishes** the discovery metadata the MCP specification requires, including the RFC 8414 path.
- **Clients:** Client ID Metadata Documents (draft acknowledged explicitly). No Dynamic Client Registration. Metadata is fetched over HTTPS only, with size and time limits. **Required:** it can never reach a private network address, including through a redirect or a DNS answer (the address is checked when the connection is made).
- **Loopback ports:** Claude Code's document has no `application_type`, so the library default refuses it. Requirement: any-port matching for loopback redirects only; every other redirect matches exactly over HTTPS. The spike's setting (`native` for every client that omits the field) is **not** adopted as is; Phase 6 uses the narrowest setting that meets the requirement, tested both ways.
- **Grants:** authorization code with PKCE S256 for everyone. Codes are single-use: consuming a code is one atomic database update, so two requests at once can't both succeed; reuse revokes the grant.
- **Resource:** the MCP server's address is the only resource a client can ask for. The backend's is reachable only through the exchange.

### 1.1 Sign-in and consent

1. The sign-in page uses the existing Firebase sign-in (Google and email link). Firebase state stays in page memory; the page signs out of Firebase after getting the ID token.
2. The backend verifies the ID token with the Firebase Admin SDK. The subject is its `uid`.
3. The uid must have an account. Anyone can create one by signing in to the app ([ADR-0040](../design/decisions/ADR-0040-create-an-account-on-first-sign-in-open-to-anyone.md)). The authorization server **never creates accounts**; someone without one is told to sign in to the app first. Whether having an account is enough to connect a client, or reviewers need approval too, is O8.
4. **Consent wording (starting point):** "{client name} wants to use your Runpure FF account. **Read:** see players, stats and your watch list. **Change your watch list:** add, remove and clear entries. {client} decides whether to ask you before each change. Runpure FF can't make it ask." Buttons: Allow, Cancel. The client's web address is shown next to its name, because the name is whatever the client says it is. Write can be declined on its own.
5. State-changing pages are protected against cross-site requests and framing.

### 1.2 Tokens

| Item | Proposal (provisional, §0.4) |
|---|---|
| Scopes (D26) | `runpure.read`, `runpure.write` |
| Authorization code | 60 s (the library default). The spike's 300 s was for pasting a code by hand |
| MCP access token | JWT `at+jwt`, 15 minutes, audience = MCP server, with the grant's id |
| Backend token (exchange) | JWT `at+jwt`, 2 minutes, audience = backend, with the actor |
| Session, grant, refresh | **Not set** (§0.2) |

JWT access tokens can't be revoked one at a time. Revoking a grant stops the next exchange, so access ends when the current backend token expires: at most 2 minutes. If O8 needs faster cut-off, opaque tokens with a lookup are the alternative.

### 1.3 Storage and keys

- A MySQL adapter with expiry; identifiers stored as hashes; expired rows deleted by a scheduled job. Table migration by hand (ADR-0011).
- Signing keys come from server-side secret configuration, never the database or repository: one current, one next, both published.
- **Rotation:** add the new key as next and publish; wait longer than the caches live; make it current; keep the old one published until its last token expires; remove it. Emergency: replace at once, which ends every token. Written as a runbook and rehearsed once.
- Cookie keys and the MCP server's client secret: same storage, same rehearsal.

## 2. Evaluation account (D31, plan 4.3)

- The dedicated account signs in **once** by hand through the real flow, with consent.
- Later trials get valid tokens from the authorization server's own token endpoint with no browser per trial, using whatever renewal the server issues to that client. **The grant is not chosen here**; it is fixed with the session policy (§0.2) and proven in Phase 6.
- The renewal credential is kept outside the repository in the operating system's protected storage, never traced or printed. Revoking the account's grant ends it.
- No bypass, no test-only endpoint, no operator rights.

## 3. Token checks in the MCP server

In order: token present → signature by a known key and allowed algorithm → `typ` → issuer → **audience is this server** (off by default in the SDK; turned on and tested) → expiry → scope for the tool. Write tools need `runpure.write`.

| Failure | Reply |
|---|---|
| No token or an invalid one | 401 with a pointer to the protected-resource metadata |
| Scope missing | 403 `insufficient_scope` |
| Over the limit | 429 with a retry time |

## 4. Exchange (E09.4)

As ADR-0039, hardened for production:

1. Only the MCP server's own confidential client. 2. Subject token: right type, issuer, audience, signature, unexpired. 3. Its grant still exists for the same user and client. 4. The account still exists. 5. Scope: same or narrower; `runpure.read` → `backend.read`, `runpure.write` → `backend.write`. 6. Read tools ask only for `backend.read`. 7. Exchanged tokens can't be exchanged again.

The MCP server caches a backend token in memory per caller token until shortly before it expires, keyed by a hash. **Required:** a cached token never outlives the caller's own token, and a revoked grant ends access within the approved limit. It never sends the caller's token to GraphQL; a test inspects the outgoing request.

## 5. Backend acceptance

- The GraphQL middleware accepts **either** a Firebase ID token (unchanged) **or** an exchanged token (issuer, audience, `typ`, expiry, actor = MCP server). Never both meanings for one token; unknown issuers are refused.
- An exchanged token runs only operations from `mcp.json`. Mutations need `backend.write`. Operator fields are refused.
- The user is the subject's account; ownership checks are the existing ones.
- Logs: operation, outcome, actor. No tokens, no uid.

## 6. Limits

Per user, per client and per address on the sign-in, token and metadata endpoints; per user on tools. Values: O5.

## 7. Tests and acceptance

| # | Done when |
|---|---|
| AC-1 | **Phase 0B passed** before any Phase 6 code: a real Claude client held a token whose subject is the Firebase uid and whose audience is the test server |
| AC-2 | Claude connects, signs in, reads, and changes its own list |
| AC-3 | No token, wrong audience, wrong issuer, expired, tampered, wrong algorithm: refused |
| AC-4 | Write with a read-only token refused; consent without write gives a read-only token |
| AC-5 | Two accounts through the MCP server never see each other's list |
| AC-6 | The caller's token never reaches the backend |
| AC-7 | The frontend's Firebase path: existing tests pass unchanged |
| AC-8 | Exchange: every refusal in §4, and second exchange refused |
| AC-9 | Code reuse refused, also with two requests at once on MySQL; PKCE missing or wrong refused |
| AC-10 | Redirects: any loopback port; other redirects exact; non-HTTPS and private metadata addresses refused, also when reached through a redirect or a changing DNS answer |
| AC-11 | Exchanged token can't run frontend or operator operations |
| AC-12 | Account missing or removed: refused. Revoked grant: no access after at most one backend-token lifetime, with caching on. A cached backend token is not used after the caller's token expires |
| AC-13 | Key rotation rehearsed, normal and emergency |
| AC-14 | Local identity removed from both repositories; its tokens refused |
| AC-15 | Evaluation account renews through the real flow with no browser per trial |
| AC-16 | Official MCP conformance suite for the chosen protocol and SDK: version, commands and results recorded; applicable requirements pass |
| AC-17 | Agent handles sign-in failures, including in the middle of several tools |
| AC-18 | Dependency audit recorded; no secret in repository, logs or traces |
| AC-19 | O5, O8 and the ADR-0037 question decided; the chosen procedures verified |
| AC-20 | Small authenticated regression subset passes (D32) |
