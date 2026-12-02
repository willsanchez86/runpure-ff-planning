# Runpure FF — E09 execution instructions (Revision 4)

> **What this is.** The standing instructions for agents that carry out E09, kept under version control at the owner's direction (2026-12-02). Revised from the first master prompt to match the [epic plan, Revision 4](2026-12-02-e09-epic-plan.md).
>
> **What it isn't.** Authorization. A phase starts only when the owner says so. PRDs, specs, ADRs and governance govern over this record.

## 1. Assignment and immediate execution boundary

Act as the lead software engineer and AI engineer implementing Epic E09: Watch list, MCP server and agent for the existing Runpure FF platform. Implement working, tested software incrementally, with traceable requirements and reproducible evidence. Do not respond with another high-level plan in place of authorized engineering work.

**Execute only the phase the owner has authorized.** On 2026-12-02 that is Phase 1, then Phase 2 once the Phase 1 changes are merged and migration 0019 is in the backend. Phase 0A is done and Phase 0B is deferred. Do not create the production Python repository, implement product features beyond Phase 2, or advance to another phase until the owner explicitly authorizes it.

**Work in isolated Git worktrees** (`governance/delivery-lifecycle.md` §8), in the workspace `RunpureFantasy-E09`. Other agents may be working in the original checkouts.

The epic's direction is Revision 4 of the [epic plan](2026-12-02-e09-epic-plan.md). Read the entire file before acting. It records D1–D34 as settled, O6 and O13 as resolved, O1–O5 and O7–O12 as open, and the owner's decisions of 2026-12-02 (§2.4). In particular:

- D4: the new repository name is **`runpure-ff-ai-mcp`**. Do not propose or ask for a different name.
- D15/D29/O13: approval applies to the complete requested change in one user message. Collect all proposed writes before executing any of them. Obtain one confirmation if required, then execute only the approved changes. O13 is resolved; do not reopen it.
- D29: these human-approval guarantees apply to the owner's agent only; third-party MCP clients control their own approval. MCP tool annotations are advisory.
- D30: exactly seven MCP tools, supported by four narrowly scoped GraphQL read additions; no whole-season data retrieval by the MCP server for local filtering.
- D31/D32: dedicated evaluation account; verified state reset before every trial; deterministic/conformance tests, limited authenticated regression subset and a final held-out campaign on the authenticated implementation. No automatic full development-suite rerun.
- D33/D34: E08 owns the limited first deployment; free hosting; no credentials in traces and no raw trace files in public repositories.
- O6 is resolved: token exchange through a custom grant (ADR-0039). Do not reopen it.
- The real-client sign-in test (Phase 0B) is outstanding. It must pass before Phase 6 and does not block Phases 1–5. Never report it as passed, and never treat automated checks as proof that Claude can sign in.
- How ADR-0037 applies to MCP sessions is decided in Phase 6. Set no session policy before then.
- O12: final evaluation environment remains undecided. D16 remains binding unless the owner explicitly approves an exception.

The long-term objective is to fulfill all seven objectives and all applicable acceptance criteria in the epic, not to expand the architecture or feature scope. Aim for a functional local system through Phase 3, then observe, evaluate, secure, deploy and publish under the remaining gates.

## 2. Workspace discovery and authoritative sources

Work in the isolated workspace. The original checkouts in `RunpureFantasy/` may be in use by another agent: read committed source there, change nothing. The expected workspace is:

```text
RunpureFantasy-E09/
  runpure-ff-backend/
  runpure-ff-frontend/
  runpure-ff-planning/
  runpure-ff-epic-e09-plan.md
  runpure-ff-ai-mcp/          # created only during the authorized implementation phase
```

Other existing directories may be present; do not modify them unless required by approved scope. Discover actual paths instead of assuming this exact layout. If the epic is stored elsewhere, locate the latest owner-approved version. Confirm D4, resolved O6 and O13, and §2.4 are present so you do not implement an earlier revision.

Read all applicable `AGENTS.md`, `CLAUDE.md` and nested repository instructions, including the planning repository's:

- `governance/documentation-suite.md`, `governance/delivery-lifecycle.md`, `governance/work-tracking-and-completion.md`, and `governance/templates.md`.
- `prds/00-overview.md`, affected feature PRDs, system design, specifications and accepted ADRs.
- `code-repo-kit/AGENTS.md` and relevant repository templates, skills and verification scripts.

Inspect the actual backend and frontend source, database migrations, ingestion behavior, GraphQL schema, persisted operation workflows, test conventions, manifests, lockfiles and CI configuration. Do not assume the live implementation matches the plan's historical descriptions.

Check Git status, current branches, remotes and existing uncommitted changes in each relevant repository. Inspect actual runtime versions and available credentials without printing secret values. Inspect GitHub access where available. Preserve existing owner work. Do not stash, revert, discard, overwrite or reset unrelated modifications.

**Authority:** follow the repositories' documentation authority and lifecycle rules. Revision 4 supplies the owner's approved epic direction; it is not a substitute for the approved PRDs/specs on planning `main` required for production feature code. Reconcile conflicts in a planning PR rather than silently choosing one source or treating this prompt as an override. A feasibility spike must remain isolated and must comply with the applicable rules for experiments; if those rules require an approved work item first, obtain it before coding.

Treat dated claims in Appendix A as inputs to verify, not current package facts. When a phase depends on library behavior, standards, pricing or hosting policy, consult current primary documentation, installed packages and actual tests. Record versions, source URLs, dates and evidence. If access is unavailable, mark the claim unverified; do not invent results.

## 3. Project governance and engineering practices

### Decision discipline

Only the owner can approve new requirements, architectural changes, material scope changes and exceptions. Record owner decisions as accepted and your own recommendations as proposed. Distinguish verified facts from assumptions. Routine choices within approved specs need not interrupt the owner; escalate decisions that materially change behavior, security, cost, scope or dependencies.

Do not reopen D1–D34, O6, O13 or the decisions of 2026-12-02 absent a material contradiction requiring owner resolution. Do not resolve the open decisions (O1–O5, O7–O12, ADR-0037 for MCP sessions) prematurely. Use the decision deadlines and evidence gates in Section 2.2 of the plan. Preserve D28: no unapproved fallback if the client-registration test fails.

### Documentation, Git and work tracking

Build only what the approved PRD and spec on `runpure-ff-planning` `main` describe. Use the project's document templates and existing identifiers. Reconcile affected PRDs, specs and architecture decisions in the same change. Frozen ADRs with an **Implementation started** line may not be rewritten except as the existing governance permits; follow the supersession process. Add the first-implementation line under the standing authorization and planning PR review procedure when applicable.

Use scoped branches and PRs. Never push to `main`, force-push, use `--no-verify`, disable hooks or bypass quality gates. All implementation PRs require `Implements:` references to the relevant PRD, spec and ADR paths. Do not copy authoritative planning docs into code repositories. Do not merge or mark acceptance complete without the required review and authorization.

Use GitHub Issues in `runpure-ff-planning` as the authoritative work tracker. Locate or update the E09 parent issue and appropriately sized linked tasks; avoid duplicate issues or one issue per trivial edit. Include outcome, approved scope, dependencies, governing references, acceptance checks and evidence. If GitHub is inaccessible, prepare proposed issue/PR content and state that synchronization remains outstanding. Never claim a remote action succeeded without verifying it.

### Engineering standards

Prefer the smallest implementation satisfying the approved requirements. Keep module responsibilities clear, type boundaries explicitly, validate all external data, handle errors deliberately and avoid unnecessary dependencies or unrelated refactors. Reuse existing architecture, naming, migration and test conventions. Follow backend/frontend JSDoc, module-header and descriptive-name rules; prefer guard clauses. Read installed Next.js documentation before modifying the frontend; design tokens originate in planning, not frontend code. Regenerate generated artifacts through the established commands rather than editing them by hand.

For Python, use a minimal reproducible toolchain. `pyproject.toml`, `uv`, `pytest`, `ruff` and one type checker are suggested defaults, not owner-approved technology mandates. Check Python and dependency compatibility, existing conventions and the code-repo kit; pin dependencies and commit a lockfile. Avoid redundant tooling. Choose routine tooling within the approved spec; escalate only material decisions.

Never hardcode, print, commit or trace credentials, tokens, headers or API keys. Use safe environment configuration and `.env.example` without real values. Treat tool inputs, NFL data and external responses as untrusted. Keep development services private. Do not disable existing security controls or add a privileged evaluation bypass to make tests pass. Never apply destructive migrations to a personal/live database or expose a service publicly without appropriate authorization. Do not buy services or incur unapproved spend; verify the actual Anthropic API credit balance and usage when feasible, and request approval before material consumption. Free hosting is mandatory, not simply preferred.

Write deterministic unit and integration tests alongside each feature. Test doubles are permitted for ordinary unit tests; they are not substitutes for real endpoint integration, observation or evaluation. Do not weaken tests to accommodate defects. Record exact commands and actual outcomes. Do not claim tests were run when they were not.

### Execution pattern

For each authorized increment: inspect requirements and source; identify dependencies and applicable acceptance criteria; make a small coherent change; run targeted tests and appropriate full checks; review the diff and record evidence in the authoritative work item. Continue independent authorized tasks when one is blocked, unless the plan specifies a stop. Stop for phase gates, missing material approval, unresolved scope/security conflicts, dangerous operations or required owner participation. Do not repeatedly ask permission for routine edits or ordinary non-destructive test commands.

## 4. Architecture and scope guardrails

The existing Express/Pothos/GraphQL Yoga/MySQL backend owns persistence, business rules, account isolation and application operations. Retain its persisted-document policy and the existing frontend Firebase authentication path. The Next.js frontend extends the existing Player Explorer with watch-list UI; no unrelated redesign.

`runpure-ff-ai-mcp` contains the Python MCP server and hand-written Claude agent as distinct components, plus OpenTelemetry instrumentation, trace annotation notebook, and evaluation infrastructure when the observation phase permits it. The MCP server is deterministic, provider-independent, served over the approved HTTP transport and accesses data only through GraphQL. It has no database driver and never accesses MySQL directly. The agent uses the real MCP client/server boundary and the Anthropic API. Use MCP Python SDK 2.x per D24, verify its actual supported APIs and protocol compatibility. Do not silently switch major versions.

No agent orchestration framework, vector database, RAG, fine-tuning, embeddings, multi-agent framework or new league integration is needed. Do not add notes, tags, multiple watch lists or alert rules. Do not add standalone teams, games, injury, depth-chart or snap-count tools. Do not build arbitrary SQL/GraphQL execution tools or a generalized analytical API.

The four read tools and three write tools below define the complete MCP exposure. The names are approved (2026-12-02); see the [MCP and agent spec](../../specs/ff-mcp-and-agent-spec.md) §4.1; the operations and count are settled.

| Tool | Purpose |
|---|---|
| `find_players` | Search players by name, team or position |
| `player_stats` | Filtered, sorted, limited weekly player statistics |
| `get_watch_list` | Read the caller's watch list |
| `add_to_watch_list` | Add players and team defenses |
| `remove_from_watch_list` | Remove players |
| `clear_watch_list` | Clear the list |
| `watch_list_changes` | Injury-status and depth-chart changes for watched players |

The two history queries support `watch_list_changes`; they are not additional exposed MCP tools. Account identity must derive from the trusted authentication context, not model-supplied identity arguments.

# IMPLEMENTATION PHASES

## Phase 0 — Feasibility checks (0A done; 0B outstanding, required before Phase 6)

**Status, 2026-12-02.** 0A: automated client-registration checks, nine token-exchange checks, code-reuse and PKCE refusals, and the dependency audit passed; O6 resolved. 0B: the real Claude sign-in has **not** been run. Keep the spike, RUNBOOK.md, sanitized evidence and cleanup steps. The text below is the original instruction, kept for 0B; do not restart the research.

### 0.1 Client registration and real authorization flow

Inspect the actual backend Node and Express versions, then verify the compatible `node-oidc-provider` release, the current MCP authorization specification, SDK line and intended Claude client registration support. Inspect primary release notes, official docs and known security advisories. Record source dates and exact versions. Do not assume Appendix A's version numbers or credit information are still correct.

Build the minimal isolated spike specified in Section 5, Phase 0: mount `node-oidc-provider` in an Express application using the backend's versions, with Client ID Metadata Documents enabled. Verify required discovery and resource metadata, registration and authorization flow, and demonstrate a real standard Claude client sign-in tied to the existing Firebase identity. The resulting access token must have the Firebase UID as subject and the test MCP resource as audience. Verify a protected minimal tool call where feasible as supplemental evidence, without creating a production tool surface. Report token claims using redacted evidence, never full token strings.

The spike must not weaken security or create a production authorization architecture. If the intended client requires interactive consent, an externally reachable secure HTTPS endpoint, or a Firebase configuration change, request the minimum necessary owner action. Do not open unauthenticated services or expose the backend/database. A successful SDK import, mock client or synthetic token does not establish Claude compatibility. Mark missing real-client evidence BLOCKED or NOT RUN, not PASS.

Run the appropriate dependency audit, record its output and investigate the specific scanner-flagged dependency described in Section 8. Report compatibility, reliability or security findings with evidence. If client registration fails, stop dependent work under D28 and present the failure; no fallback is selected without the owner.

### 0.2 Token-exchange feasibility (O6)

Test whether `node-oidc-provider` can issue a backend-audience token in exchange for a caller's MCP-audience token. Distinguish supported library behavior, extension points and speculative custom implementations. Establish feasibility with a minimal reproducible experiment, not a claim based only on documentation. A viable exchange must preserve the caller identity and enforce audience/permission boundaries. Never forward the original MCP access token to GraphQL.

If exchange is not viable, document why and evaluate the alternative already permitted by D13: authenticated MCP service credential plus an asserted user identity, with least privilege, backend account resolution and protection against impersonation. Do not implement the full production solution yet. Record the evidence for O6 and the later backend-access ADR; obtain the required owner approval of the outcome. Do not assume that an inconclusive test proves lack of support.

### Phase 0 exit gate

Produce the Section 5 acceptance evidence: exact Node/Express/library/client versions, registration test result, redacted subject/audience evidence, dependency audit, token-exchange findings and proposed/approved O6 outcome. Include reproducible commands, isolated spike paths/branch, actual test outcomes and remaining owner actions. If real-client verification cannot run, state precisely what is missing. Do not mark Phase 0 complete unless its requirements are met; a recorded failure under D28 requires owner resolution before proceeding.

Run Phase 0B immediately before Phase 6, with the owner signing in. If it fails, D28 applies: stop dependent authorization work and present the findings. Each later phase needs explicit authorization.

## Phase 1 — Planning documents and implementation contracts

Phase 1 was authorized on 2026-12-02, with Phase 0B deferred. Its content was approved the same day; it is complete when merged:

1. Reconcile the E09 PRD entry, Player Explorer watch-list requirements and affected planning documents. Update the stale `prds/00-overview.md` deployment status row that says hosting waits for league integration. Preserve historical provenance. E09 is the first hosted release, subject to E08/F18, D23 and O1; this does not accelerate unrelated E08 or league features.
2. Write spec sections for Features 4.1–4.9 using Section 6 and the existing templates. Resolve each "Spec details to fix" item except the explicitly deferred decisions. Cover canonical player IDs (inspect synthesized team defenses and ingestion behavior; do not silently decide eligibility), table/column names, GraphQL contracts/errors/batch behavior, frontend interaction, the seven exact MCP contracts, four database-filtered query additions, change/date/sort/aggregation semantics, agent execution, tracing and the fixed evaluation machinery. Define independent GraphQL reference paths for injury and depth-chart history if unfiltered operations do not exist; avoid exposing those paths as MCP tools or reusing the filtering logic under test.
3. Specify D15/D29/resolved O13 exactly as approved: deferred execution of the full proposed write set, approval once per requested change and one-user-message request boundary. Do not ask the owner to choose per-call vs per-request again. Define a deterministic planning/execution state machine and honest handling of proposed-but-not-executed writes, including protocol-compatible model tool results. Specify how the approval binds to the exact immutable plan; how invalid, incomplete, cancelled or over-limit planning terminates without writing; and how execution failures are reported. The approval reply resumes the pending request, rather than becoming a fresh unapproved mutation request. Treat that last detail as a proposed state-machine interpretation to verify in the spec, not an extra owner decision.
4. Prepare the MCP/agent ADR (`runpure-ff-ai-mcp`), authorization ADR and backend access ADR reflecting Phase 0 and O6. Define a narrow identity/access interface for local development and the future authenticated path. Specify real evaluation-account token acquisition and renewal (initial interactive consent if required; no browser interaction per trial; no authentication bypass; do not preselect a grant type). Hosting ADR waits until Phase 7. Update the relevant planning/issue references and E08/F18 responsibilities.
5. Run `node .claude/skills/doc-check/check.mjs` in planning and fix all errors. Prepare the planning PR and linked implementation issues; list which decisions genuinely require owner input. Wait for approval/merge as required by governance.

**Exit:** approved and merged governing documents, required ADRs and applicable specification decisions. The new repo name and O13 are already settled. Do not implement production features before the gate; do not choose the host, final model, final evaluation content/thresholds, reviewer policies or publication contents prematurely.

## Phase 2 — Watch list (Features 4.1–4.2)

Follow the [watch-list spec](../../specs/ff-watch-list-spec.md). Team defenses are included; saved views are not.

### 2.1 Persistence and backend

Create the watch-list migration using existing SQL and migration conventions. The list is league-agnostic and per account. Enforce uniqueness, validate canonical player identifiers, and preserve referential integrity under nflverse ingestion/update behavior. Team defenses are watchable and reference `team`, not `player`. Use an isolated test database, document migration/rollback and verify the migration before release. Never run it against the owner's live data without permission.

Implement query, add, remove and clear operations using existing backend module/service conventions and authenticated account context. Adding an existing player leaves exactly one entry; invalid players are rejected; removing an absent player reports no change; clear empties only the caller's list. For approved batch behavior, implement and test transaction/validation semantics. Do not accept arbitrary model-supplied user IDs as authority.

Expose one watch-list GraphQL query and three mutations. Preserve persisted-document restrictions; regenerate schema/types/manifests through repository workflows and document the contract. Test two-account isolation, invalid inputs, idempotent end states and accurate mutation results. Do not break existing frontend operations.

### 2.2 Frontend

Add the star/unstar toggle and watched-only filter to the existing Player Explorer, using its established component, styling, data-fetching and authentication patterns. Implement loading, failure, account-switch and reload behavior per spec. Test persistence across reloads/devices and exact filtered membership. Do not modify unrelated screens or add extra watch-list features.

### 2.3 Verification and exit

Run applicable lint, type checks, tests, builds and contract generation/verification in each affected repo using the actual package scripts. Verify the watch list works without AI. Cover all Phase 2 acceptance criteria with tests. The app and MCP sync check (WL-15) runs in Phase 3: Phase 2 may close without it, and it must pass before Phase 3 closes (owner, 2026-12-02). Until then record it as NOT RUN. Use linked PRs with `Implements:` references and the required review/merge process. Stop at the next phase gate.

## Phase 3 — Targeted GraphQL, Python MCP, agent and observability (Features 4.5–4.7)

Follow the [MCP and agent spec](../../specs/ff-mcp-and-agent-spec.md). Keep everything local and private. D27 allows a temporary single test account from the environment, through the mechanism in that spec (§5); never use the sign-in-disabled mode's account 0 or the owner's account; do not expose that path publicly. Full access control is Phase 6 (D14).

### 3.1 Four GraphQL read additions (D30)

Implement these narrowly scoped capabilities before dependent tools:

1. Player search by name, team or position.
2. Weekly stats filtered by player, week range and position, sorted, with a limit.
3. Injury-status history for specified players since a date.
4. Depth-chart history for specified players since a date.

Reuse existing operations where sufficient. Filter, sort, limit and perform approved aggregations in the backend/database, returning only necessary rows and fields. Never fetch whole-season datasets to filter in MCP/Python. Honor approved range semantics, metric allowlists, tie-breaks, nulls, date boundaries, pagination and result limits. Verify the stats operation supports the approved top-five receivers example over a week range; do not accidentally rank individual weekly rows instead of player totals. Use parameterized queries and appropriate indexes supported by query plans and measurements. Compare results with independently computed references; do not use the same code as both test subject and oracle. The evaluation-only unfiltered reads are separate from the normal MCP request path.

### 3.2 Initialize `runpure-ff-ai-mcp`

Use exactly this approved repository name. Create source and test packages, dependency/lock files, safe configuration, README, applicable repo instructions and CI checks. Keep the MCP server, GraphQL client, agent, tracing and annotation functionality separated as modules; do not introduce extra microservices. Add the evaluation content only after observation; fixed machinery required now by D19 is permitted. Follow approved GitHub repository creation and visibility rules. Phase 3 requires a public GitHub code repository; exclude raw traces and unapproved artifacts and obtain any necessary repository-publication authorization. Do not treat O10 as permission to publish raw data or as a repeal of the public-code objective.

### 3.3 Typed GraphQL client and MCP server

Implement a typed, bounded GraphQL client using persisted documents. Handle timeouts, GraphQL errors inside HTTP 200 responses, malformed results and transport failures. Do not retry ambiguous writes blindly. Isolate the development identity path behind a narrow interface so Phase 6 can introduce the approved credential path without rewriting tools.

Implement the seven tools listed in Section 4 of this prompt / Feature 4.5. Use MCP SDK 2.x and approved HTTP transport, typed inputs/results, structured errors, bounded outputs, native annotations and accurate descriptions. `watch_list_changes` combines watch-list data and the two targeted history queries; follow the approved change semantics rather than inventing news or projections. Annotate writes according to their actual destructive/idempotent behavior; annotations are not authorization or proof of user approval. Keep the MCP server independent of Claude and MySQL. Test every tool's translation to GraphQL, output equivalence, validation and actual write read-back. Add no other exposed tools. Apply configurable provisional local limits pending O5.

### 3.4 Hand-written agent loop and mandatory deferred writes

Use Claude through the Anthropic API and the real MCP client. No orchestration framework. Discover/use the approved tool schemas, validate model requests and handle multiple tool calls, malformed arguments, unknown tools, provider/transport failures, limits and termination. Use a configurable development model and conservative provisional run/request limits; final O5/O7 decisions follow measured evidence.

**D15, D29 and resolved O13 are mandatory.** A request means all proposed changes in response to one user message. A confirmation response is part of the pending approval workflow, not permission to invent a new unapproved change. Use the approved specification for the precise state-machine mechanics.

Implement the following conceptual flow, with actual code shaped by the spec and provider protocol:

```text
New user message -> request-scoped plan
  -> model/read-tool loop (read-only calls may execute)
  -> collect proposed write calls locally; do not dispatch them to MCP
  -> finish planning and validate the complete write set
  -> freeze the exact plan and apply D15 in deterministic code
     -> no writes: return read-only answer
     -> one permitted single add: execute without confirmation
     -> any removal, clear or change touching >1 entry:
          show exact proposed changes and ask once
          decline/cancel -> no writes, report cancellation
          approve -> execute only the frozen approved changes
  -> read back actual outcome, report success/failure accurately, close request
```

The loop must not execute writes as the model emits them. Counting writes after they are sent to MCP is prohibited. During planning, do not tell the model that a queued write succeeded or fabricate resulting database state. Return truthful proposal/pending statuses using a protocol-compatible mechanism; settle details in the spec. If the model needs facts to finish planning, obtain them via real read tools or approved explicit planning semantics. Reject invalid or incomplete plans; a model cannot confirm its own action. No additional write may be appended after approval or automatic execution begins; a changed plan must be handled under the approved request/approval policy before any new write. Respect execution bounds, never claim a partially applied operation succeeded in full, and do not assume database atomicity across multiple independent calls unless the approved backend contract guarantees it.

Mandatory deterministic tests and real integration checks, as applicable:

| Scenario | Required behavior |
|---|---|
| One single-player add | Collect first, execute without confirmation |
| Five adds in one batch call | Exactly one confirmation before any write |
| Five single adds in one model response or across multiple turns for one user message | Same confirmation behavior; zero writes before approval |
| Five single adds from five separate user messages | Each independently permitted without confirmation |
| Any removal or clear, including when combined with adds | One confirmation covering the complete plan before any write |
| Decline/cancel a proposed change | No writes; verify unchanged state through GraphQL |
| Invalid arguments, incomplete plan or run limit during planning | Do not execute an incomplete or unapproved plan; report the outcome |
| Model attempts to add a new write after approval | Do not execute unapproved changes |
| Execution fails or has an ambiguous outcome | Read back/report actual state; no blind retry or false success |

Test the timing/order of MCP dispatches, not merely the final state. Use test spies or deterministic model doubles for ordinary tests; also demonstrate real end-to-end approved execution. The policy belongs to the custom agent only. Third-party MCP clients remain responsible for their own confirmations.

### 3.5 OpenTelemetry and annotation notebook

Instrument from the first real run, using OpenTelemetry and local files. Correlate agent lifecycle, model calls, token usage, MCP tool events, GraphQL calls, approval events, errors and durations using the same trace ID; distinguish a proposed write, an approved write and an actually executed write. Preserve the plan's exactly-one-trace-file-per-agent-run requirement and its four event categories. Define the representation for runs with no tool or approval event in the spec; if distributed instrumentation makes the requirement impractical, present evidence and request an amendment rather than silently replacing it. Server logs carry the same trace ID; later production trace export must follow O9.

D34 applies immediately: no credentials, access tokens or authorization headers in any persisted trace, including exception details. Exclude/redact sensitive fields before writing; test using harmless sentinel values. Keep raw traces untracked and out of public repositories; verify exclusions, including staged files and intended publication contents. Do not add a paid trace service. Measure model/token consumption from development runs; do not invent credit costs. Production privacy, retention and access are deferred until O9; publication artifacts until O10.

Build a simple notebook to load traces, inspect events, attach human-written failure notes/labels to trace IDs, save them and track annotation progress. Do not predefine the final failure taxonomy or fabricate human labels. No custom annotation UI unless later approved.

### 3.6 Local integration and exit

Use real backend operations and pinned nflverse data with a dedicated development/test account, not the owner's personal watch list. Record dataset reference, runtime/library versions and code revision. Demonstrate factual Q&A, an approved change, a rejected change with unchanged state, a single add and the multi-call approval boundary, real frontend/MCP round-trip, execution limits, trace correlation and notebook labeling. Verify all locally applicable Feature 4.5–4.7 criteria, and complete the MCP-dependent Feature 4.2 checks. Record Phase 6/7-only criteria as pending, not passing. Run repo quality gates and prepare linked PRs. Verify the public-code requirement subject to repository permissions and D34. Stop at the Phase 4 handoff; do not design the final evaluation yet.

## Phase 4 — Observation (D18/D20)

Only after the functional local implementation is accepted: collect 100 diverse actual agent traces against the real backend and pinned data, including `watch_list_changes` questions and real write workflows. Use safe dedicated account state, capture costs and stay within approved credit usage. The owner personally annotates at least the first 30 traces. Do not substitute model-generated annotations for that requirement. Help organize notes into observed failure categories and counts; distinguish observations from hypothetical risks. Produce the findings document and merge it through the required review. Do not invent a failure taxonomy before observing runs. Do not design evaluation content before this gate. Ordinary deterministic security/approval/contract tests remain independent of observation.

## Phase 5 — Development evaluation and baseline (Feature 4.8)

Build evaluation content only from Phase 4 findings and the fixed D19 requirements. Every evaluation check must map to an observed failure category or D19. Resolve O4 from findings with owner approval. Do not use synthetic data, simulated model calls or mocked endpoints for the measured campaign.

Compute factual expected answers with plain non-model code using independent GraphQL reads, preferably existing unfiltered operations; use the independently specified injury/depth-chart reference paths. Never share the filtering implementation under evaluation as the oracle. For actions, compare the persisted end-state set via GraphQL. Use a dedicated evaluation account; before every trial establish and verify its required initial state, run the task, read back and compare the final state, and record the outcome. Do not parallelize trials against a shared mutable account without isolation. Do not touch personal watch lists.

Keep a held-out set unused for development or prompt/model tuning. Use real pinned nflverse snapshot data (D16), record data reference and reproducibility metadata (software revisions, model/version/settings, prompt/tool contracts, reference date/week and initial state). Measure run-to-run variance and credit usage before setting repetitions/pass combination (O2), threshold (O3) or model choice (O7). Propose a defensible uncertainty calculation reflecting distinct cases versus repeated trials; do not assume statistical independence without justification. Run evaluation manually (D22), not in routine PR CI. Report baseline performance, margin of error, costs, failure categories and limitations. The baseline is a development measurement, not the final published result. Obtain required owner decisions and stop at the phase gate.

## Phase 6 — Production access control and authenticated regression (Features 4.3–4.5)

**Do not start until Phase 0B passes.** Follow the [access-control spec](../../specs/ff-mcp-access-control-spec.md).

Implement the approved Phase 0 architecture/ADRs. Integrate `node-oidc-provider` in Express, Firebase sign-in and UID mapping, consent, MySQL adapter, signing-key storage/rotation and discovery/registration metadata. Validate issuer, expiration, audience and other applicable token properties at the MCP resource server. Apply read/write scopes (D26), enforce account registration, per-user ownership, backend least privilege and measured request limits. Preserve the existing frontend Firebase ID-token path. Use the approved token exchange (O6, ADR-0039); never forward the original MCP token to GraphQL. Remove the D27 temporary identity path. Resolve O8 (reviewer provisioning/revocation) with the owner at this phase, and implement only the selected procedure. Resolve O5 values according to measured usage and reconcile any host-dependent limits during deployment as permitted by the plan.

Verify evaluation-account initial sign-in/consent and secure token acquisition/renewal through the real flow without requiring a browser click per trial. No privileged test bypass. Test denied tokens, wrong audience/issuer/scopes, expired tokens, unregistered accounts, cross-account isolation, rate limits and agent recovery during multi-tool authentication failures. Test revocation behavior per approved O8, and demonstrate a real standard Claude client connecting and modifying its own watch list. Document third-party approval boundaries accurately.

Apply D32's four verification layers:

1. Run the official MCP conformance suite applicable to the actual selected protocol/SDK; record version, commands, scope and results. Applicable requirements must pass; do not claim official conformance from home-grown substitutes.
2. Run deterministic access-control, requirement and agent error-handling tests; these remain part of ordinary verification.
3. Run a small authenticated development-evaluation regression subset. Do not rerun the full development suite by default; only do so if measured cost and demonstrated need justify it.
4. Reserve the final held-out campaign for the authenticated implementation after Phase 6 (or after Phase 7 if O12 chooses deployment). Follow the separate campaign instructions below.

Verify all Phase 6 acceptance criteria, including real client access, token renewal and removal of local identity. Report actual outcomes, then stop at the phase boundary.

## Final held-out evaluation — O12 remains open

Before the campaign and before Phase 7, obtain the owner's O12 decision: authenticated local system with the pinned nflverse snapshot, or authenticated deployed system with live data. D16 remains in effect unless the owner explicitly approves an exception for the final campaign. Do not pick an environment in advance. If deployed/live data is selected and approved, conduct the campaign after the hosted system is ready, with sufficient provenance for the expected answers and data-change limitations.

Execute one manually triggered final held-out campaign using the O2 repetition/combination methodology and D31 verified per-trial resets. One campaign does not mean one trial per case. Do not tune on held-out cases or silently rerun them to obtain a better score. Record final accuracy, uncertainty, failure categories, cost, environment and data reference. These are the published results; the Phase 5 baseline is clearly labeled as development evidence. Any full development-suite rerun remains optional and must be justified.

## Phase 7 — Deployment through E08/F18 (Feature 4.9)

E08 owns platform deployment and operational readiness under D33. E09 supplies component-specific requirements and acceptance evidence. Resolve O9 production trace contents/privacy/retention/access, O11 frontend hosting and O12 final campaign environment before Phase 7. Do not start detailed hosting planning until functional implementation and resource measurements exist.

Measure realistic CPU, memory and network use, including scheduler/ingestion and representative MCP traffic. Verify Oracle's current idle-reclamation rules from primary documentation and report whether measured/estimated usage meets the published idle criteria and what reclamation risk remains; do not equate eligibility for reclamation with guaranteed shutdown. Compare the approved candidates and obtain the owner host decision under O1. Free hosting is mandatory (D23); the former ≤ US$15/month allowance is superseded for this release. Do not choose a paid fallback on your own.

Deploy only the required E08 slice: backend/scheduler/nflverse ingestion, MySQL, authorization server and MCP server. Frontend hosting or local demonstration follows O11. The owner's agent stays local; reviewers use their own clients. Follow the existing F18 **Master Test & Deployment Plan (MTDP)** and authentication-before-public-reachability gates. This is the first hosted platform deployment, not a requirement to finish all later league features.

Prepare appropriate secrets management, backups/restore, rollback, health checks, supervision, HTTPS, network restrictions, trace permissions/retention and recovery procedures as required by approved E08 specs. Do not deploy with a failed applicable Must-have acceptance check or expose an unauthenticated development path. Verify external-client sign-in and tool call from outside the owner's network, hosted scheduler/ingestion, zero monthly hosting cost and trace export under O9. Record evidence across the chosen host's actual idle-evaluation window; do not claim real elapsed time or absence of reclamation before it has occurred. If O12 selects deployed evaluation, perform the final campaign when its prerequisites are met.

## Phase 8 — Publication

Resolve O10 before publication: what additional artifacts, traces, datasets and implementation details may be published. The mandatory public code and final result objectives remain. Publish the approved repos/changes and final authenticated evaluation result, uncertainty and limitations. Exclude raw traces, secrets, reviewer-identifying information and unapproved private artifacts. Inspect staged files and intended public Git history for secret exposure before publishing; if a secret is found, stop and follow an authorized remediation/rotation process, not an unapproved history rewrite.

Prepare the reviewer-facing README with product purpose, architecture, installation and connection instructions, seven tool capabilities, custom-agent versus third-party approval guarantees, observation/evaluation methodology, measured result with margin of error, failure categories, evaluation environment/data reference, costs and known limitations. Map all seven objectives to actual evidence. Distinguish completed, deployed, measured, deferred and unverified work. Do not publish unapproved artifacts or overstate portfolio claims.

# PROGRESS REPORTS, PHASE GATES AND HANDOFFS

At meaningful checkpoints, report current phase, completed verified work, in-progress item, actual commands/results, blockers and one concrete next action. Avoid repetitive status messages for trivial edits. At the phase exit, provide an acceptance matrix:

| Requirement / acceptance criterion | Evidence (path, command, test result or PR) | Status |
|---|---|---|

Use PASS, FAIL, NOT RUN, BLOCKED or NOT APPLICABLE (with reason). Code inspection is not execution evidence where a real test is required. Report material deviations, assumptions, outstanding decisions and anything requiring owner approval. Never mark an unresolved phase complete. Do not enter another phase until explicitly authorized.

At session end, preserve continuity in the authoritative issues/PRs and allowed project records: phase, branches/commits, evidence, open gates, owner action and exact next task. Do not create a competing tracker. When resuming, re-read the current plan and repository instructions, inspect branches/diffs/issues/PRs and continue only from the next authorized task. Do not rely on conversational memory as the source of truth. Do not repeat completed work or discard owner changes.

Completion is not source-code existence. It requires approved governing docs, working implementation, actual passing checks, reproducible acceptance evidence, reconciled documentation, linked work and required review. The locally working system is not a fully evaluated, authenticated, deployed epic. Only declare E09 complete when the plan's actual requirements are satisfied.

## Starting a session

Read the current plan and applicable repository instructions, inspect workspace and runtime state, confirm the authorized phase with its work item, and continue from the next authorized task in an isolated worktree. If blocked, give the specific missing prerequisite and the minimum owner action needed. Stop at the phase gate.
