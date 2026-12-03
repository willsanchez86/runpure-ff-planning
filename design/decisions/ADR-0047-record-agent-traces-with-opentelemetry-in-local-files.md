# ADR-0047: Record agent traces with OpenTelemetry in local files

**Status:** Accepted
**Date:** 2026-12-01 (E09 plan Revision 3: D18, D19, D21, D25, D34) · recorded and text approved 2026-12-02
**Implementation started:** 2026-12-03
**Deciders:** William Sanchez

## Context

The evaluation's content comes from reading real agent runs first (D18), so runs must be recorded from the beginning. The owner requires a free store with no third-party service (D21).

## Decision

**Every agent run is traced with OpenTelemetry from the first run, and traces are written to local files.**

1. One trace per run, in one agent trace file, covers model calls, tool calls, GraphQL calls and approval events. The MCP server's logs carry the same trace id.
2. Credentials, access tokens and authorization headers are never written to a trace, and raw trace files are never published (D34).
3. Traces are read and labeled in a notebook first (D25).

Production trace contents, privacy, retention and access are not decided (E09 O9, before Phase 7).

## Options Considered

### Option A — OpenTelemetry to local files (chosen)
| Dimension | Assessment |
|---|---|
| Cost | Free, no third party |
| Standard | Same instrumentation locally and on the host |
| Reading | Notebook; no dashboard |

### Option B — A hosted trace service
Not chosen by the project owner: the store must be free with no third-party service.

## Consequences

**Binding constraints:** tests prove that credentials don't reach trace files and that Git tracks no raw trace file.

**Easier:** observation, debugging and evaluation use the same records.

**Harder / to revisit:**
- Local files have no search or access control of their own. Revisit under O9.
- A reviewer's own client keeps its model's reasoning, so server-side traces are partial.

## Relationship to other decisions

- **Depends on** [ADR-0044](ADR-0044-build-the-mcp-server-and-agent-in-a-separate-python-repository-over-graphql.md).
- **Consistent with** decision-log item 7: no monitoring platform is added.
