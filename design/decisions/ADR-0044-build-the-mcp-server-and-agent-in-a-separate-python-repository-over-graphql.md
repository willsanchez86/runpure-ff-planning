# ADR-0044: Build the MCP server and agent in a separate Python repository over GraphQL

**Status:** Accepted
**Date:** 2026-12-01 (E09 plan Revision 3: D4–D10, D15, D24, D29, D30, O13) · recorded and text approved 2026-12-02
**Implementation started:** 2026-12-02
**Deciders:** William Sanchez

## Context

Epic E09 makes Runpure FF usable by AI agents: an MCP server offers the watch list and stored NFL data to AI clients, and an agent built for the epic uses that server. The owner's objectives include Python, a public repository and the least that meets the goals. The backend is TypeScript ([ADR-0008](ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md)) and its GraphQL endpoint runs only registered operations ([ADR-0017](ADR-0017-use-graphql-for-the-backend-api.md) item 9). The frontend was the only client until now.

## Decision

**The MCP server and the agent are two separate programs in one new Python repository, `runpure-ff-ai-mcp`, and reach data only through the backend's GraphQL API.**

1. **No database access.** The repository has no database driver (D6).
2. **MCP server:** plain code with no model in it, built on the MCP Python SDK 2.x (D9, D24), served over HTTP locally and when deployed (D10). It offers exactly seven tools (D30). Each tool becomes GraphQL operations that filter, sort and limit in the backend.
3. **Agent:** a hand-written loop (D7) using Claude (D8). No agent framework, retrieval system, embeddings, vector database, fine-tuning or multi-agent design.
4. **Approval** is enforced by the agent in deterministic code, once per user request over the complete set of proposed writes (D15, D29, O13). The MCP server publishes tool annotations and guidance, which are not enforcement. Third-party clients manage their own approval.
5. **Registered operations:** the MCP server is a second GraphQL client and runs only operations registered with the backend, as ADR-0017 item 9 requires. The existing ways the frontend and the operators register their operations do not change.

## Options Considered

### Option A — Separate Python repository over GraphQL (chosen)
| Dimension | Assessment |
|---|---|
| Objectives | Meets the Python and public-repository objectives |
| Data rules | One owner of validation, ownership and SQL: the backend |
| Replaceable client | A reviewer's own compatible MCP client can replace the agent |
| Cost | A second language, and a second list of registered operations to keep in step |

### Option B — An orchestration framework for the agent
Not chosen by the project owner (D7).

### Option C — MCP SDK 1.x
It receives security fixes only; 2.x targets the current protocol revision (D24).

## Consequences

**Binding constraints:**
- The MCP server never retrieves whole-season data to filter it locally.
- Account identity comes from the verified credential, never from a tool argument.
- No tool beyond the seven is exposed without a new owner decision.

**Easier:** compatible MCP clients can connect (only the ones tested are known to work); the watch list works in the app with no AI involved.

**Harder / to revisit:**
- Operations must be registered in the backend before the MCP server that uses them is released.
- Approval is not enforced for third-party clients. Revisit before league transactions (D29).

## Relationship to other decisions

- **Changes an assumption in** [ADR-0016](ADR-0016-define-the-api-contract-in-the-graphql-schema.md) item 3 and [ADR-0017](ADR-0017-use-graphql-for-the-backend-api.md): registered operations come from two clients, not only the web app. Everything else in both still holds.
- **Depends on** [ADR-0039](ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md) for how it reaches the backend as a user.
- **Consistent with** [ADR-0008](ADR-0008-run-the-api-and-pipeline-in-a-separate-express-backend.md): the backend keeps business rules and persistence.
