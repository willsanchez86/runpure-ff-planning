# Runpure FF — planning

![Status](https://img.shields.io/badge/Status-Active%20Development-blue)

Every planning document for Runpure FF (Fantasy Workbench): PRDs, system design, architecture decisions, implementation specs, research, templates and the rules that govern them. This repository is each document's only home. Code lives in separate repositories (`runpure-ff-backend`, `runpure-ff-frontend`, and from E09 Phase 3 `runpure-ff-ai-mcp`; ADR-0008, which still holds after its 2026-11-27 revision).

## Project Status

**Active Development**

This repository holds the requirements, architecture decisions and specifications for a fantasy football product: a web app, a data pipeline and API, and an MCP server with an AI agent. Some of the documented capabilities are built; others are still planned.

### Current Capabilities

- Product requirements for player research, NFL scores and schedules, watch lists and AI access, connected leagues, lineups, trades, projections and weekly review.
- 47 accepted architecture decision records, with a decision log and a system design.
- Implementation specifications for the data pipeline, web app, accounts, league platforms, watch list, MCP server and agent.
- An interface design brief, design language and design tokens, with prototypes on sample data.
- Governance procedures for document authority, delivery and work tracking, with automated document checks.

### Verification and Development

Automated checks compare decision records with the decision log, check references between documents, and protect decision records whose implementation has started from being rewritten. They are configured to run on every pull request and cover the documents, not the product. Product test results and their limits are recorded in the specifications, including those for the [watch list](specs/ff-watch-list-spec.md) and the [MCP server and agent](specs/ff-mcp-and-agent-spec.md).

Ongoing and planned work covers agent evaluation, sign-in and access control for AI clients, hosted deployment, connected leagues and projections. The test and deployment plan is not written, and nothing is deployed.

## Contents

| Path | What it is |
|---|---|
| `prds/` | Product requirements: the Overview, feature PRDs and technical PRDs (including Platform connections and Data ETL & storage) |
| [`design/system-design.md`](design/system-design.md) | How the parts fit together; points to the ADR behind every choice |
| [`design/architecture-decisions.md`](design/architecture-decisions.md) | Decision log: every ADR with its status, plus open questions |
| `design/decisions/` | One file per architecture decision (ADR) |
| [`design/interface-design-brief.md`](design/interface-design-brief.md), [`design/design-language.md`](design/design-language.md), [`design/tokens.css`](design/tokens.css) | The design direction (how it should look, behave and flow) and the visual system: design tokens, colour, type, accessibility |
| [`governance/documentation-suite.md`](governance/documentation-suite.md) | Document authority, ownership, approval, baselining, location and change rules |
| [`governance/delivery-lifecycle.md`](governance/delivery-lifecycle.md) | Workflow stages, handoffs, gates and document mapping (owner-approved 2026-11-19) |
| [`governance/work-tracking-and-completion.md`](governance/work-tracking-and-completion.md) | Work tracking: remaining work, blockers, status, evidence and closure (owner-approved 2026-11-19; tracker: GitHub Issues in this repo) |
| [`governance/templates.md`](governance/templates.md) | Templates for ADRs, PRDs, the system design and the test & deployment plan; ADR rules and lifecycle |
| `design/reviews/` | Dated working records: decision reviews, the Phase 1 remaining-work tracker, external PRD reviews, the E09 epic plan, execution instructions and Phase 1 traceability |
| `specs/` | Implementation specs, one per built piece (Data ETL & storage with its data dictionary, the frontend foundation, the Phase 1 screens, platform integration, accounts and sign-in; for E09: the watch list, the MCP server and agent, access control, evaluation) |
| `research/` | Research behind the decisions, with sources |
| `prototypes/` | Working mock-ups on sample data; `ff-workbench-sample-data.html` is the Weekly review & analytics working version (open it in a browser) |
| [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md) | The rules every agent follows here (CLAUDE.md imports AGENTS.md) |
| `.claude/skills/` | Claude Code skills: `adr-new`, `adr-supersede`, `doc-check` (its `check.mjs` is the doc check) |
| `.claude/settings.json`, `.claude/hooks/guard.mjs` | Claude Code hooks: block edits to frozen ADRs; run the doc check after each edit and before finishing |
| `scripts/check-adr-immutability.mjs`, `.githooks/pre-commit` | Commit check: frozen ADRs unchanged, then the doc check |
| `.github/workflows/docs.yml` | The same checks on every pull request and push to `main`; can't be skipped |
| `code-repo-kit/` | Files to copy into every code repo so their pull requests must cite planning files, and `init-runpure-backend.ps1`, which creates the backend repo |

Not written yet: the Master Test & Deployment Plan (`design/mtdp.md`), due before the first hosted deploy; implementation specs for the other PRDs, each written just before that piece is built.

## Using the documentation

Start with [`governance/documentation-suite.md`](governance/documentation-suite.md) for authority and change rules, [`governance/templates.md`](governance/templates.md) for document structure, and [`governance/delivery-lifecycle.md`](governance/delivery-lifecycle.md) for when and how work moves from an idea through verification, release and maintenance. Use the lifecycle stages relevant to the change; they are workflow handoffs, not replacements for a PRD’s SDLC status. Follow the lifecycle only once its status records explicit owner approval and baselining. The [`work-tracking procedure`](governance/work-tracking-and-completion.md) explains how to maintain a single view of remaining work and close items with evidence. Both procedures are owner-approved (2026-11-19). **The designated tracker is GitHub Issues in this repository** (owner, 2026-11-19); `design/reviews/` records are historical.

## Setup (once per clone)

Requires Git and Node.js.

```
npm install            # sets the hooks path
git update-index --chmod=+x .githooks/pre-commit
npm run check
```

On GitHub, protect `main`: require the `docs` check and your approval on every pull request.

## Rules in brief

- An architecture-significant decision is recorded in an ADR, following [`governance/templates.md`](governance/templates.md) §1, and listed in the decision log. PRDs, the system design and specs it affects are updated in the same change.
- Before an ADR's implementation starts, it is revised in place: a replacing decision is merged into it, the replacing ADR is deleted, later ADRs are renumbered and cross-references updated.
- Once implementation has started (the ADR's **Implementation started** line is set), it is never edited except for its status line. A changed decision is then a new ADR that supersedes the old one.
- Do not bypass repository checks; `AGENTS.md` prohibits agents from committing with `--no-verify` (CI still runs independently).
