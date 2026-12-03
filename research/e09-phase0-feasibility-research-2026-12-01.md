# E09 Phase 0 feasibility: client registration and token exchange

**Date:** 2026-12-01 (updated 2026-12-02) · **Author:** Claude (research), for William Sanchez
**Status:** Research. Decides nothing; the O6 decision it informed is [ADR-0039](../design/decisions/ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md). Evidence for E09 plan Revision 3 §5 Phase 0 (tests 1 and 2), D12, D13, D28 and O6. **Phase 0 is not fully verified.** The owner split it on 2026-12-02: **Phase 0A**, the automated checks and the token-exchange decision, is done; **Phase 0B**, the real-client sign-in (test 1 with Claude), has not been run. It is deferred and must pass before Phase 6; it no longer blocks Phases 1 to 5 (§6).
**Method:** an isolated, throwaway spike outside every repository, at `RunpureFantasy/e09-phase0-spike/` (not under version control; nothing in the backend, frontend or this repository was changed by it). Library behaviour was established by running code, not by reading documentation. Web sources were fetched on 2026-12-01 through a web-fetch tool, which passes page text through a model.

## 1. Versions tested

| Item | Version | Source |
| --- | --- | --- |
| Node.js | 24.22.3 | `node --version` (the backend requires `>=24`) |
| Express | 5.3.0 | installed in `runpure-ff-backend/node_modules`; pinned exactly in the spike |
| node-oidc-provider | **9.16.0** (published 2026-12-01) | npm registry; `latest` dist-tag; no install scripts |
| its dependencies | koa 3.3.0, jose 6.2.19, debug 4.4.3 | spike `package-lock.json` |
| Claude client | Claude Code 2.1.333 (VS Code extension binary) | its published client metadata document, fetched 2026-12-01: [claude.ai/oauth/claude-code-client-metadata](https://claude.ai/oauth/claude-code-client-metadata) |
| MCP authorization spec | revision 2026-07-28 | [modelcontextprotocol.io/specification/latest/basic/authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization) |

**Why 9.16.0 and not 9.15.1.** The 9.15.1 → 9.16.0 code diff (738 lines) is limited to scope and resource enforcement: for example, a refresh token could still mint an access token for a resource whose requested scopes were all rejected, and refresh tokens were issued when `offline_access` was requested but not granted. Both paths matter to D26 (read and write scopes) and to evaluation-account token renewal (Feature 4.3). The Client ID Metadata Document code is identical in the two versions. The diff adds no network, process, `eval` or environment access, the dependency set is unchanged, and it matches the published release notes.

**Corrections to the plan's Appendix A.** The latest node-oidc-provider is 9.16.0, not 9.13.3. Its Client ID Metadata Document support follows draft-03 (since 9.15.0) and needs an explicit `ack: 'draft-03'`. The MCP specification marks Dynamic Client Registration as deprecated from 2026-07-28 and makes Client ID Metadata Documents the recommended method; the `resource` parameter (RFC 8707) is required; an MCP server "MUST NOT pass through the token it received from the MCP client". Snyk lists no known issue for 9.16.0, and GitHub shows no published advisory for the library. MCP Python SDK 2.3.0 is still the latest release on GitHub; PyPI could not be read through the tool.

## 2. Test 1 — client registration (Client ID Metadata Documents)

**Result so far: library level PASS (tests 1.x, all pass; 21 of 21 automated checks overall); real Claude sign-in NOT RUN (Phase 0B). As of 2026-12-02: 25 of 25 overall.**

The automated checks use Claude Code's real published metadata document, which the provider fetched live over HTTPS. They complete sign-in in-process with a synthetic subject; the spike's HTTP server has no route that bypasses sign-in. They establish library behaviour on these versions. They do not establish that Claude completes sign-in or that the subject is a real Firebase uid; §6 covers that.

| Check | Outcome |
| --- | --- |
| Discovery metadata | `client_id_metadata_document_supported: true`; `none` in `token_endpoint_auth_methods_supported` (Claude selects this method only when both are present); S256 PKCE; no registration endpoint |
| Protected resource metadata and 401 challenge | Point the client at the authorization server, as the specification requires |
| **Library default, Claude Code, random loopback port** | **Refused:** `invalid_redirect_uri — redirect_uri did not match any of the client's registered redirect_uris` |
| Library default, exact registered redirect (`http://localhost/callback`) | Accepted; full flow to a token |
| With `clientDefaults.application_type = 'native'` | Full authorization-code + PKCE flow; token `typ` `at+jwt`, `aud` = the test MCP resource, `client_id` = the Claude Code metadata URL |
| Client requests the backend audience directly | Refused (`invalid_target`) |
| Tampered token, or a token from another issuer, at the resource | Refused (401) |

**Finding 1 — loopback ports.** Claude Code's metadata document lists `http://localhost/callback` and `http://127.0.0.1/callback` and omits `application_type`. Claude Code uses a different port each session. node-oidc-provider treats a client without `application_type` as `web` and matches web redirects exactly, so the random port is refused. Native clients get the RFC 8252 any-port loopback rule. Setting `clientDefaults.application_type` to `native` fixes this and is ordinary library configuration, not a fallback under D28. It applies to every client that omits the field; whether that is acceptable, or something narrower is needed, is a Phase 1 spec question.

**Finding 2 — discovery path.** The library serves `/.well-known/openid-configuration` but not the RFC 8414 path `/.well-known/oauth-authorization-server`. The spike adds a redirect; whether Claude needs it is visible in the real-client run.

**Finding 3 — revocation of JWT access tokens.** The library does not store JWT-format access tokens. Its revocation endpoint refuses them (`unsupported_token_type: Structured JWT Tokens cannot be revoked via the revocation_endpoint`). After that refusal the token still works at the resource and in the exchange until it expires. What can be revoked is the grant. This bears on O8 (reviewer revocation) and on token lifetimes (a 4.3 spec detail).

## 3. Test 2 — token exchange (O6)

**Result: feasible, by custom code on a supported extension point. The library has no built-in token exchange.**

node-oidc-provider has no RFC 8693 grant. The maintainer's only reply to a request for one ([discussion #1441](https://github.com/panva/node-oidc-provider/discussions/1441), 2026-07-29) was a link to the documentation section on custom grant types. The spike registers the grant with `provider.registerGrantType` (about 60 lines) and tests it with nine checks (2.1 to 2.5, 2.6a, 2.6b, 2.7, 2.8):

| Check | Outcome |
| --- | --- |
| Exchange by the MCP server client | Token for the same subject; `aud` = backend resource; `act.sub` = MCP server client; scope mapped one-to-one; lifetime 300 s |
| Down-scoping | Allowed |
| Asking for a scope the caller's token lacks | Refused (`invalid_scope`) |
| Subject token for another audience, or tampered | Refused (`invalid_grant`) |
| Public client (Claude's metadata URL) attempts an exchange | Refused (`unauthorized_client`) |
| MCP server client with a wrong secret | Refused (`invalid_client`) |
| Grant revoked after the token was issued | Exchange refused (`invalid_grant`) |
| Caller's MCP token presented to the backend | Fails audience validation, so passing it through would fail |
| Diagnostic log | Contains no token or secret material |

**How liveness is checked.** Because JWT access tokens are not stored (Finding 3), the exchange cannot look up the caller's token. The spike puts the grant id in the MCP token (`extraTokenClaims`) and requires that grant to still exist for the same subject and client. An alternative is opaque MCP tokens, which are stored and revocable, with the MCP server introspecting them. This is a Phase 1 design choice.

**Comparison with the D13 alternative (not built).** A service credential plus an asserted user id needs the backend to trust the MCP server to name any user. The exchange instead binds each backend call to a token the user's own sign-in produced, limits it to that token's scopes, and records the MCP server as actor. Its costs are custom grant code that the library does not maintain, and one extra token request per MCP session or token lifetime.

**O6 outcome: decided by the owner on 2026-12-01.** Token exchange through the custom grant, under D13. Recorded in [ADR-0039](../design/decisions/ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md).

## 4. Dependency audit and the scanner-flagged dependency

- `npm audit` (spike, 86 packages): **0** vulnerabilities at any severity. Output: `e09-phase0-spike/evidence/npm-audit.json`; tree: `evidence/npm-ls.txt`.
- The plan's "medium-severity open redirect in a dependency" matches koa advisory [GHSA-g8mr-fgfg-5qpc](https://github.com/advisories/GHSA-g8mr-fgfg-5qpc) (moderate; koa `>=3.0.1 <3.0.3`). Two related koa advisories also exist: [GHSA-jgmv-j7ww-jx2x](https://github.com/advisories/GHSA-jgmv-j7ww-jx2x) (low; open redirect) and [GHSA-7gcc-r8m5-44qm](https://github.com/advisories/GHSA-7gcc-r8m5-44qm) (high; Host header injection, `<3.1.2`). The installed koa 3.3.0 is outside all three ranges, and node-oidc-provider 9.16.0 requires `koa ^3.3.0`. The match to the scanner's report is inferred, since the scanner did not name the dependency. Lookup: npm's public advisory endpoint, `evidence/koa-advisories-bulk.json`.

## 5. Environment finding — local MCP traffic is altered by Norton

On the owner's machine, any loopback HTTP response whose path ends in an `mcp` segment (`/mcp`, `/v1/mcp`, `/MCP`, …) reaches the client re-labelled `transfer-encoding: chunked`. This happens even from a bare Node `http` server. Node itself writes a correct `Content-Length` response. The client sometimes cannot parse the result (`Invalid character in chunk size`). Other paths (`/mcp-spike`, `/graphql`, `/token`) are untouched. `NODE_EXTRA_CA_CERTS` points at Norton's certificate and `wsc_proxy.exe` is running, so the cause is very probably Norton's web protection. The spike serves its stub at `/mcp-spike` to keep this out of the authorization test. **It will affect Phase 3**, where the Python MCP server's default endpoint is `/mcp`. Probes: `evidence/norton-*.txt`.

**Correction (2026-12-03):** the path isn't the only trigger. A request with the header `Mcp-Protocol-Version` is affected on any path, and a reply sent in real chunks isn't. The body itself arrives unchanged. What does it was not established, so "by Norton" above is a guess, not a finding. See the [MCP and agent spec](../specs/ff-mcp-and-agent-spec.md) §4.3.

## 6. Still to run: real Claude sign-in (Phase 0B, owner action)

*Deferred by the owner on 2026-12-02 until immediately before Phase 6. The spike, runbook, evidence and cleanup steps are kept as they are.*

The real-client run needs the owner to sign in with Google. About 20 minutes including cleanup. The step-by-step procedure, covering preparation, sign-in, evidence checks and cleanup, is `RunpureFantasy/e09-phase0-spike/RUNBOOK.md`.

Pass criteria (plan §5): the client holds a token whose subject is the Firebase uid and whose audience is `http://localhost:4520/mcp-spike`. Evidence lands in `evidence/real-client-run.jsonl`. It contains no tokens, and identifiers appear only as length plus truncated SHA-256, so the Firebase uid and the token subject can be compared without recording either. `tools/check-evidence.mjs` scans for leaks. A failure stops work under D28.

Hardening added before the run (2026-12-01):
- The server parses the Firebase file in memory and keeps only the four public settings.
- The sign-in page keeps Firebase state in memory only, signs out immediately after obtaining the ID token, adds no Google scopes (the SDK default is `profile`) and forces the account chooser.
- Spike cookies are prefixed `e09spike_`.
- A key-protected, loopback-only cleanup route revokes every grant from the run.
- (2026-12-02, owner request) Host and Origin allowlists on both servers (`lib/local-guard.mjs`):
  - a Host other than `localhost`, `127.0.0.1` or `[::1]` on the server's own port gets 421, which defeats DNS rebinding;
  - a request carrying a foreign or `null` Origin gets 403;
  - native clients and browser navigations send no Origin and pass.
  Negative tests 3.1–3.5. Authorization-code lifetime raised from 60 s to 300 s for the paste-back sign-in path; codes stay single-use and PKCE-bound. The owner approved this on 2026-12-02 for the feasibility spike only, provided single-use enforcement and PKCE stay mandatory. It does not set the production token lifetime policy, which remains a Feature 4.3 spec detail.
- (2026-12-02, owner request) **Both conditions were then tested; tests 4.1 to 4.4 pass:**
  - 4.1: a used code is refused (`invalid_grant`), no token is issued, and the first token's grant stops working. The exchange succeeded before the reuse and failed after it.
  - 4.2: of two simultaneous uses of one code, one succeeded and one was refused, and no usable grant was left.
  - 4.3: a code with no PKCE verifier, or a wrong one, is refused.
  - 4.4: a request with no PKCE challenge is refused before any code exists.

  These show the library with the spike's in-memory storage. Production storage must repeat them ([access-control spec](../specs/ff-mcp-access-control-spec.md) AC-9). The tests were added to an isolated copy of the spike; the spike's own code is unchanged.

**Not covered by this spike:** claude.ai and Claude Desktop connectors. They connect from Anthropic's infrastructure and cannot reach `localhost`, so they need a public HTTPS address. Under D11 and D14 that belongs to Phase 6 and 7.

## 7. Spike limits (not production choices)

The spike uses an in-memory store, keys generated per process, plain HTTP on localhost, placeholder scope names (`spike.read`, `spike.write`; the real names are a D26 spec detail), and no rate limits. It verifies Firebase ID tokens with `jose` against Google's published keys instead of `firebase-admin`. Each of these is settled in the Phase 1 spec or the Phase 6 build.

## 8. Reproduce

From `RunpureFantasy/e09-phase0-spike/`: `npm ci --ignore-scripts`, then `node --test --test-reporter=spec tests/phase0.test.mjs` (outbound HTTPS to claude.ai needed). Recorded run of the original: `evidence/automated-run.txt` (21 pass, 0 fail, 2026-12-02). With the four added tests, from the isolated copy at `RunpureFantasy-E09/e09-phase0-spike/`: 25 pass, 0 fail, 2026-12-02; `npm audit` 0 vulnerabilities.
