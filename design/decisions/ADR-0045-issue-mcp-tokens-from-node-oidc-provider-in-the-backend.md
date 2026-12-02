# ADR-0045: Issue MCP tokens from node-oidc-provider in the backend

**Status:** Accepted
**Date:** 2026-12-01 (E09 plan Revision 3: D11, D12, D14, D26, D28); Phase 0B gate decided 2026-12-02 · recorded and text approved 2026-12-02
**Deciders:** William Sanchez

## Context

The MCP server will be reachable from the internet, and every watch-list operation belongs to one account. The MCP authorization specification (revision 2026-07-28) makes a protected MCP server an OAuth resource server that accepts only tokens issued for it. Users already sign in with Firebase ([ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md)).

The automated feasibility checks passed on 2026-12-01 and 2026-12-02 (node-oidc-provider 9.16.0, Express 5.3.0, Node 24.22.3), using a synthetic subject. **Sign-in by a real Claude client has not been run** ([research](../../research/e09-phase0-feasibility-research-2026-12-01.md)).

## Decision

**MCP access tokens are issued by node-oidc-provider, mounted in the Express backend. Users sign in through Firebase, and a token's subject is the Firebase uid.**

1. The owner's agent and standard clients such as Claude must be able to connect (D11).
2. Each token is issued for the MCP server and refused elsewhere.
3. There are two scopes, read and write. A write with a read-only token is refused (D26).
4. Access control is built after the components and before deployment, in Phase 6 (D14).
5. The real-client sign-in test (Phase 0B) must pass before Phase 6 starts (owner, 2026-12-02). If it fails, dependent work stops and a method is worked out with the owner; no fallback is chosen in advance (D28).

Token format, lifetimes, client-registration settings, key storage and evaluation-account renewal are proposals in the [access-control spec](../../specs/ff-mcp-access-control-spec.md), provisional until Phase 6.

## Options Considered

### Option A — node-oidc-provider in the backend (chosen)
| Dimension | Assessment |
|---|---|
| Cost and control | Open source, free, no third party |
| Users | No second set of user records |
| Standards | Client ID Metadata Documents, marked experimental in the library; resource indicators |
| Maintenance | One maintainer |

### Option B — Firebase as the authorization server
Firebase Authentication does not appear able to act as one; the evidence is thin (E09 plan, Appendix A).

## Consequences

**Binding constraints:** the frontend's Firebase ID-token path does not change. The local development identity never ships (D27).

**Easier:** one account per person across the app and MCP clients.

**Harder / to revisit:**
- The backend gains an internet-facing sign-in and token service, and secrets to keep and rotate.
- Passing automated checks does not show that Claude can sign in. Revisit this ADR if Phase 0B fails.
- Pin the library version, and rerun the authorization tests before any upgrade.

## Relationship to other decisions

- **Depends on** [ADR-0015](ADR-0015-authenticate-users-with-firebase-authentication.md) and [ADR-0021](ADR-0021-sign-in-with-google-and-passwordless-email-link.md) for sign-in, and [ADR-0040](ADR-0040-create-an-account-on-first-sign-in-open-to-anyone.md) for accounts.
- **Paired with** [ADR-0039](ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md), which exchanges these tokens for backend tokens.
- **Leaves open** how [ADR-0037](ADR-0037-sign-users-out-after-30-minutes-of-inactivity.md) applies to MCP sessions (Phase 6).
