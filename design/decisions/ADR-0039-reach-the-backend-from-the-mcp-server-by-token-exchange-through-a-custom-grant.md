# ADR-0039: Reach the backend from the MCP server by token exchange through a custom grant

**Status:** Accepted
**Date:** 2026-12-01 (owner decision resolving E09 open decision O6) · recorded 2026-12-01
**Revised:** 2026-12-02, in place, at the owner's direction (not finalized): the open question on how ADR-0037's inactivity sign-out applies to MCP sessions is deferred to E09 Phase 6 as an unresolved access-control specification detail; no session policy is set. Earlier version: 2026-12-01 (question left open with no phase). Corrected 2026-12-02: nine token-exchange checks ran, not eight; links to the plan and specification. The decision is unchanged.
**Deciders:** William Sanchez

## Context

Epic E09 (watch list, MCP server and agent; epic plan Revision 3, owner-approved 2026-12-01; [Revision 4](../reviews/2026-12-02-e09-epic-plan.md) is in this repository) adds a Python MCP server that reaches data only through the backend's GraphQL API (plan D6). Its users sign in through an authorization server, node-oidc-provider mounted in the backend, whose token subject is the user's Firebase uid (plan D12). Plan D13 sets the rule for how the MCP server calls the backend as that user: token exchange if the issuer supports it, otherwise a service credential for the MCP server plus a user id it asserts. The plan left the choice open as O6 until a Phase 0 check.

Facts established on 2026-12-01 ([`research/e09-phase0-feasibility-research-2026-12-01.md`](../../research/e09-phase0-feasibility-research-2026-12-01.md) §3; spike code and run log kept outside the repositories at `RunpureFantasy/e09-phase0-spike/`):
- The MCP authorization specification (revision 2026-07-28) says an MCP server "MUST NOT pass through the token it received from the MCP client".
- node-oidc-provider 9.16.0 has no built-in OAuth 2.0 Token Exchange (RFC 8693) grant. The maintainer's only reply to a request for one ([discussion #1441](https://github.com/panva/node-oidc-provider/discussions/1441), 2026-07-29) links the documentation section on custom grant types. The library exposes `provider.registerGrantType` for that purpose.
- A spike exchange grant built on that hook passed all nine of its automated checks on Node 24.22.3 and Express 5.3.0, with a synthetic test subject (`evidence/automated-run.txt`, 2026-12-01; rerun 2026-12-02):
  - the issued token keeps the caller's subject, targets the backend audience and names the MCP server as actor;
  - it can narrow scope but never widen it;
  - it refuses tokens for other audiences, tampered tokens, public clients, wrong client secrets and revoked grants.
- The library does not store JWT-format access tokens and cannot revoke one individually: its revocation endpoint answers `unsupported_token_type`. Grants can be revoked.

## Decision

**The MCP server calls the backend as the signed-in user by exchanging the caller's access token for a backend token (OAuth 2.0 Token Exchange, RFC 8693), implemented as a custom grant registered with node-oidc-provider's `provider.registerGrantType`.** This resolves E09 open decision O6 under plan D13. The service-credential alternative is not used.

Detail set in the [access-control spec](../../specs/ff-mcp-access-control-spec.md), not here: the grant's parameters and error responses, token lifetimes, how the exchange checks that the caller's grant is still live (a grant id carried in the MCP token, or opaque MCP tokens with introspection), and the backend's verification of the exchanged token.

## Options Considered

### Option A — Token exchange through a custom grant (chosen)
| Dimension | Assessment |
|---|---|
| Identity binding | Each backend call carries a token derived from the user's own sign-in; the MCP server cannot name an arbitrary user |
| Least privilege | Exchanged scope is a subset of the caller's token; the backend audience is reachable only through the exchange, by the MCP server's own client |
| Specification fit | The caller's token never reaches the backend (no passthrough) |
| Library support | No built-in grant; a supported extension point; about 60 lines in the spike |
| Cost | One extra token request per MCP session or token lifetime |

### Option B — Service credential plus an asserted user id
Not chosen by the project owner.

## Consequences

**Binding constraints:**
- The MCP server never forwards the caller's token to GraphQL; it presents only an exchanged token (plan Feature 4.4; specification above).
- Only the MCP server's own client may use the exchange grant, and the backend audience must not be obtainable through any other grant.

**Easier:** the backend authorizes MCP calls with the same per-user ownership rules as frontend calls, because every exchanged token names one user. The exchanged token records the MCP server as actor, which helps request logging.

**Harder / to revisit:**
- **Project-maintained security code.** The grant is not part of the library, so it is owned and tested here. It needs negative tests in the backend suite (wrong audience, tampering, scope widening, other clients, revoked grants), and a review whenever node-oidc-provider changes its grant, token or resource-indicator internals. The library has a single maintainer (plan §8).
- **Library upgrades.** The custom grant uses internal model APIs (`AccessToken`, `Grant`, `ResourceServer`). Pin the version and re-run the grant's tests before any upgrade. Revisit if the library adds a built-in exchange grant.
- **Revocation is per grant, not per token.** A JWT access token stays usable until it expires. Short lifetimes limit the exposure; this affects reviewer revocation (E09 O8).
- **Second backend credential.** The backend will accept exchanged tokens as well as Firebase ID tokens. The frontend's Firebase path is unchanged (plan Feature 4.4).
- **Inactivity sign-out — deferred to E09 Phase 6 (owner, 2026-12-02).** How [ADR-0037](ADR-0037-sign-users-out-after-30-minutes-of-inactivity.md)'s inactivity sign-out applies to MCP sessions is an unresolved access-control specification detail, settled with Phase 6 (plan Features 4.3–4.5). No session policy is set until then.
- **Revisit trigger:** a failed exchange test after a library upgrade, or the library gaining a built-in exchange grant.

## Relationship to other decisions

- **Changes an assumption in** [ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md): the backend gains a second accepted credential, used only by the MCP server. Firebase ID-token verification for the frontend is unchanged. The subject is still the Firebase uid, so the `users` mapping of ADR-0015 item 4 still applies.
- **Consistent with** [ADR-0017](ADR-0017-use-graphql-for-the-backend-api.md): the MCP server reaches data only through the GraphQL API.
- **Leaves open** how [ADR-0037](ADR-0037-sign-users-out-after-30-minutes-of-inactivity.md) applies to MCP sessions; deferred to E09 Phase 6 (see Consequences).
