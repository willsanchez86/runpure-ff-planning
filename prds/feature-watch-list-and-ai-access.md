# Watch list and AI access

**Star players in the app, then ask an AI agent about them or have it change the list with your approval. How often the agent is right is measured on real data and published.**

**Last updated:** 2026-12-03 · Phase 3 build state recorded; WA-08, WA-09 and WA-12 made explicit (fixes approved by the owner); O14 listed. 2026-12-02: requirements WA-01 to WA-14, first-release scope and exclusions approved by the owner; WA-04 moved to the Phase 3 exit. First version the same day (plan Revision 3, 2026-12-01; decisions of 2026-12-02)

## At a glance

|  |  |
| --- | --- |
| **Status** | **Build** — requirements and scope approved (owner, 2026-12-02). Specs approved the same day, except the access-control production details (provisional until Phase 6) and evaluation Part 2 (not written until after Phase 4). The watch list (Phase 2) is merged and automatically verified, not accepted ([build record](../specs/ff-watch-list-spec.md)). Phase 3 is built in part and not merged; its exit is open ([build record](../specs/ff-mcp-and-agent-spec.md)). Nothing is deployed. Phase 3 and collecting the Phase 4 traces are authorized (owner, 2026-12-02); Phase 5 is not. Automated feasibility checks passed (Phase 0A); the real Claude sign-in test (Phase 0B) has **not** been run and must pass before Phase 6 |
| **Serves** | Keeping track of players you care about, in the app and through an AI client |
| **Viewing data** | Needs no league. App: Phase 2. AI clients: Phase 3 locally, Phase 7 hosted |
| **Making changes** | Your own watch list only. Nothing on any fantasy platform |
| **Depends on** | [Player explorer](feature-player-explorer.md) (the stars and the filter appear there), [Data ETL & storage](infra-data-etl-and-storage.md), Firebase sign-in (F03). Deployment: E08 |
| **Epic** | E09. Features E09.1 to E09.9, below |

| Feature | What it is | Plan | Phase | Spec |
| --- | --- | --- | --- | --- |
| E09.1 | Watch list: backend | 4.1 | 2 | [Watch list](../specs/ff-watch-list-spec.md) |
| E09.2 | Watch list: frontend | 4.2 | 2 | [Watch list](../specs/ff-watch-list-spec.md) |
| E09.3 | Authorization server | 4.3 | 6 | [Access control](../specs/ff-mcp-access-control-spec.md) |
| E09.4 | Backend access for the MCP server | 4.4 | 6 | [Access control](../specs/ff-mcp-access-control-spec.md) |
| E09.5 | MCP server | 4.5 | 3, 6 | [MCP server and agent](../specs/ff-mcp-and-agent-spec.md) |
| E09.6 | Agent | 4.6 | 3 | [MCP server and agent](../specs/ff-mcp-and-agent-spec.md) |
| E09.7 | Observability | 4.7 | 3, 7 | [MCP server and agent](../specs/ff-mcp-and-agent-spec.md) |
| E09.8 | Evaluation | 4.8 | 4, 5, after 6 or 7 | [Evaluation](../specs/ff-agent-evaluation-spec.md) |
| E09.9 | Deployment requirements for E08 | 4.9 | 7 | [MCP server and agent](../specs/ff-mcp-and-agent-spec.md) §9 |

The epic's direction and phase order: [epic plan, Revision 4](../design/reviews/2026-12-02-e09-epic-plan.md). Where this PRD, a spec or an ADR covers something, that document governs, not the plan.

## The problem

You can look up any player, but you can't keep a list of the ones you care about. And the data the app holds can't be reached by the AI tools people now use to ask questions.

## What success looks like

| Goal | Target |
| --- | --- |
| A starred player stays starred | On every device, for the same account |
| AI and app agree | The same list, whichever one changed it |
| The agent never changes more than you approved | Every time: deterministic code and tests, not the model |
| You know how often the agent is right | A published result with its margin of error |
| Cost of hosting | Zero per month |

*Targets: **Owner-approved** (plan Revision 3) · **Uncalibrated**. The accuracy threshold is not set (O3, Phase 5).*

## Not doing

| Not doing | Why not |
| --- | --- |
| Notes, tags, several lists, alert rules | Not in this release (D2) |
| Saved views | Outside this epic (owner, 2026-12-02). The [Player explorer](feature-player-explorer.md) keeps them for later |
| More than seven tools, or open-ended queries | Scope fixed by D30 |
| Agent frameworks, retrieval systems, embeddings, fine-tuning, several agents | Fixed by [ADR-0044](../design/decisions/ADR-0044-build-the-mcp-server-and-agent-in-a-separate-python-repository-over-graphql.md) |
| Daily injury snapshots | Week-to-week comparison of what is already stored (owner, 2026-12-02) |
| Enforcing approval inside someone else's AI client | That client decides (D29) |
| Fantasy points from the AI tools | The app calculates points; the backend serves raw stats ([ADR-0007](../design/decisions/ADR-0007-calculate-fantasy-points-in-the-app-from-stored-stats.md)) |

## User stories

- As a signed-in user, I want to star a player or a team defense, so I can find it again.
- As a signed-in user, I want to see only the players I starred.
- As a user of the agent, I want to ask about players, weekly stats, my list, and what changed for the players on it.
- As a user of the agent, I want it to ask me first before it removes, clears, or changes more than one entry.
- As a user of another AI client, I want to sign in with my Runpure FF account and use the same tools.
- As a reviewer, I want to see how often the agent is right, with the margin of error and the kinds of failure found.

## Must have for launch

| ID | Requirement | Done when |
| --- | --- | --- |
| WA-01 | **Watch list per account** (E09.1) | A user reads and changes only their own list. Adding something that doesn't exist is rejected; adding an existing entry leaves exactly one; removing an absent one changes nothing and says so; clearing empties the list. Signed-out requests are refused |
| WA-02 | **Players and team defenses** (E09.1) | Both can be added, removed and read by the same ID in the app, the API and the tools (`00-00…` or `DEF-KC`) |
| WA-03 | **Stars and the watched-only filter** (E09.2) | As the [Player explorer PRD](feature-player-explorer.md) states |
| WA-04 | **App and AI share one list** (E09.2, E09.5) | A change made through the MCP server appears in the app after a refresh, and the reverse. Checked at the Phase 3 exit (owner, 2026-12-02) |
| WA-05 | **Exactly seven tools** (E09.5) | `find_players`, `player_stats`, `get_watch_list`, `watch_list_changes`, `add_to_watch_list`, `remove_from_watch_list`, `clear_watch_list`. Each read returns the same data as the equivalent direct query; each write is confirmed by reading the list back |
| WA-06 | **Filtering happens in the backend** (E09.5) | No tool fetches a whole season to filter it. The Python repository has no database driver |
| WA-07 | **What changed for my players** (E09.5) | Injury status compared week to week; depth-chart position from dated records. Where data is missing the answer says so; missing data is never shown as "no change". Team defenses are reported as not covered |
| WA-08 | **Approval per request** (E09.6) | All writes proposed for one message are collected before any runs. A removal, a clear, or a change to more than one entry gets one confirmation. Declining changes nothing. One added entry needs no confirmation. Separate messages are judged separately. If the list changes in a way that matters while the person decides, the approval ends and nothing changes |
| WA-09 | **Run limits** (E09.6) | A run that reaches a limit stops, says so, and writes nothing that was not approved. If changes have started, the list is read back and the report says what was and wasn't made |
| WA-10 | **Access control** (E09.3, E09.4, E09.5) | No token, a token for another audience, an expired token, or a write with a read-only token is refused. A valid token works only as its own user. The caller's own token never reaches the backend. The frontend's sign-in is unchanged |
| WA-11 | **Standard clients can connect** (E09.3) | A real Claude client signs in and changes its own list |
| WA-12 | **Traces** (E09.7) | Each agent run writes one trace file covering model calls, tool calls, GraphQL calls and approvals. Its trace id is in the server's log. No credential is ever written; no raw trace is published. A trace that can't be saved never changes or hides what happened |
| WA-13 | **Measured results** (E09.8) | 100 real traces, at least the first 30 labeled by the owner; then a development baseline; then one final held-out campaign on the authenticated system, with margin of error, failure categories, environment, data reference and cost |
| WA-14 | **Hosted for free** (E09.9) | E08 deploys the backend with its scheduler and ingestion, MySQL, the authorization server and the MCP server at zero monthly cost, after the F18 release gates pass. A client outside the owner's network signs in and completes a tool call over HTTPS |

## Should have soon after

None.

## Later

| Idea | Why it's parked |
| --- | --- |
| Alert rules, notes, tags, several lists | Candidates only; each needs its own decision |
| Roster-aware suggestions; approval-gated roster proposals | Need connected leagues. Reconsider server-enforced approval first (D29) |
| Proposals that react to news | Need a news source |

## How we'll measure it

| Measure | When it shows | Target |
| --- | --- | --- |
| Agent accuracy with margin of error | Development baseline (Phase 5); final campaign | Set by the owner in Phase 5 (O3) |
| API credit used per evaluation run | Phase 5 | Reported; not a target |
| Monthly hosting cost | Phase 7 | Zero |

*Targets: **Owner-approved** where a number is given · **Uncalibrated**.*

## Open questions

| Question | Blocks building? | Who answers | Status |
| --- | --- | --- | --- |
| O1 Hosting provider (free is required) | Phase 7 | You, from the usage estimate | Open |
| O2 Runs per case and how they combine | Phase 5 results | You, from measured variance | Open |
| O3 Accuracy threshold | Phase 5 exit | You, from the baseline | Open |
| O4 Evaluation content | Phase 5 | You, from observed failures | Open |
| O5 Request and run limits (provisional values until measured) | No | You, Phases 3 and 6 | Open |
| O7 The agent's Claude model | Phase 5 exit | You, from baseline cost | Open |
| O8 Reviewer accounts: creating, onboarding, revoking | Phase 6 | You | Open |
| O9 Production traces: contents, privacy, retention, access | Phase 7 | You | Open |
| O14 Local traces: how long they are kept, and how they are deleted | Before the 100 traces, recommended | You | Open |
| O10 What else is published | Phase 8 | You | Open |
| O11 Is the frontend hosted? | Phase 7 | You | Open |
| O12 Final campaign: local with the fixed dataset, or deployed with live data | Final campaign; decide before Phase 7 | You | Open |
| How the 30-minute inactivity sign-out ([ADR-0037](../design/decisions/ADR-0037-sign-users-out-after-30-minutes-of-inactivity.md)) applies to MCP sessions | Phase 6 | You | Open (deferred by the owner, 2026-12-02) |
| Does a real Claude client complete sign-in? (Phase 0B) | Phase 6 | You run the test; if it fails, D28 applies | Not run |
| O6 Backend access path: token exchange ([ADR-0039](../design/decisions/ADR-0039-reach-the-backend-from-the-mcp-server-by-token-exchange-through-a-custom-grant.md)) | No | You | Answered (owner, 2026-12-01) |
| O13 Approval is per request, not per tool call | No | You | Answered (owner; plan Revision 3) |

## Build order

1. **Phase 0A** — automated feasibility checks: done.
2. **Phase 1** — planning documents: this change.
3. **Phase 2** — watch list in the backend and frontend. Built 2026-12-02 and merged.
4. **Phase 3** — the four GraphQL reads, MCP server, agent and traces, local only. WA-04 must pass before it closes. Authorized (owner, 2026-12-02). Built in part, not merged.
5. **Phase 4** — observation: 100 traces, the owner labels at least the first 30. Collecting the traces is authorized (owner, 2026-12-02).
6. **Phase 5** — evaluation design and development baseline.
7. **Phase 0B** — real Claude sign-in test. Must pass before Phase 6.
8. **Phase 6** — access control. The final held-out campaign follows this phase or Phase 7 (O12).
9. **Phase 7** — deployment through E08. **Phase 8** — publication.

Every later phase starts only when the owner authorizes it.
