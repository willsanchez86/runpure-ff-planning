# Implementation Spec — Agent Evaluation

**How the agent is observed and measured (E09.8). Part 1, the fixed machinery, is written now. Part 2, the content, is written after Phase 4 from what observation finds.**

**Date:** 2026-12-02 · **Version:** v1.0 · **Status:** Part 1 approved (owner, 2026-12-02). Part 2 not written (after Phase 4). No code exists.
**Implements:** [`prds/feature-watch-list-and-ai-access.md`](../prds/feature-watch-list-and-ai-access.md) WA-13.

## 0. Owner decisions

| Source | What it means here |
|---|---|
| D16; owner, 2026-12-02 | Real data through the real backend on a fixed nflverse dataset. Nothing synthetic. A second database isn't required |
| D17, D30 | Expected answers come from plain code through GraphQL, independent of the operations being tested |
| D18, D20 | Observe first: 100 diverse traces; the owner labels at least the first 30 |
| D19 | Machinery fixed now; content left to the findings |
| D22 | Manual trigger only |
| D31 | Dedicated account; its list is reset and checked before every trial |
| D32 | Conformance suite, deterministic tests, small authenticated subset, one final held-out campaign |

Open: O2, O3, O4, O7 (Phase 5); O10 (Phase 8); O12 (before the final campaign and Phase 7). Nothing below settles them.

Sections 1–6 elaborate these decisions; the owner approved them as the fixed machinery (2026-12-02). Methods, thresholds and the model stay open as listed.

## Part 1 — Fixed machinery

### 1. Observation (Phase 4)

1. Collect 100 traces from real questions and actions through the real agent, MCP server and backend, on the fixed dataset and the dedicated account. Include every tool, reads and writes, approvals and refusals, and "what changed for my watched players".
2. The owner labels at least the first 30 by hand. Model-written labels never count.
3. Group the notes into failure categories and count them. Categories come from the notes, not from a list made in advance.
4. Merge a findings document into `runpure-ff-ai-mcp`. It contains no raw traces.

Credit use is recorded; collection stays within approved use.

### 2. Trial

One trial: reset → verify → run → read back → grade → record.

- **Reset** through GraphQL: clear the dedicated account's list, add the case's starting entries.
- **Verify** by reading it back. If it isn't exactly right, the trial is void, not failed, and the campaign stops if it repeats.
- **Never** the owner's personal account. Trials on one account don't run at the same time.
- **Actions** are graded on the saved list: the exact expected set.
- **Questions** are graded against the expected answer from code.
- Scripted approval answers are part of the case, given through the agent's normal approval step.
- **Record:** case, trial number, outcome, trace id, model and settings, prompt and tool-contract versions, code revisions of every repository, dataset reference, season and week, reference date, starting state, tokens and cost. No credentials.

### 3. Fixed dataset

Why: if new stats load between two runs, a changed answer could come from the data instead of the agent.

Requirement: across all trials that are compared with each other, not only inside one tool call, the NFL data doesn't change, its version can be named, and another person can tell whether they have the same data.

**Dates (owner, 2026-12-02):** a question such as "the last 14 days" must mean the same dates in every comparable trial. Each trial records a fixed reference date or equivalent, and the question, the tools and the expected answer all use it.

Candidates, **none chosen** (no second database, new ingestion pipeline or extra storage is assumed): pause ingestion during a controlled run; record the ingest ledger's source versions as the reference; an isolated database copy, if truly needed. The simplest reliable one is proposed to the owner near the Phase 3 exit. Phases 1 and 2 need none of this.

### 4. Expected answers

- Plain code, no model, through GraphQL.
- Players and stats: existing unfiltered `players` and `statLines`, filtered and added up in the evaluation code.
- Injury and depth chart: the reference reads in the [MCP spec](ff-mcp-and-agent-spec.md) §2.7.
- Never the operations under test or their code.

### 5. Repeats and margin of error

- Each case runs several times; the number and how runs combine are O2, after variance is measured.
- Cases and repeated runs of one case are different things. Runs of one case are not counted as independent cases; the margin of error is computed over cases, with a method proposed in Phase 5 and its assumptions stated.

### 6. Held-out set and campaigns

- The held-out set is fixed before the baseline and is not used for prompts, tools, model choice or debugging. Who can read it and when it was opened are recorded.
- **Development baseline (Phase 5):** development cases; result, margin of error, cost, failures, limits. Labeled development evidence.
- **Authenticated regression (Phase 6):** a small subset. A full rerun only if cost and need justify it.
- **Final campaign (after Phase 6, or 7 under O12):** one manual campaign on the held-out set, on the authenticated system. No tuning on it and no silent reruns. If live data is approved under O12, the source of every expected answer is recorded. **These are the published results.**
- Held-out cases run once as a campaign; repeats inside it follow O2.

## Part 2 — Content

Not written. After Phase 4 it states, with the owner's approval (O4): question categories, mix, and whether grounding checks, rephrasings or rule-breaking attempts are included. **Each check names the observed failure category, or the D19 item, it comes from.** A check with neither is not added.

## 7. Acceptance

| # | Done when | Phase |
|---|---|---|
| EV-1 | 100 traces through the real backend; at least the first 30 labeled by the owner | 4 |
| EV-2 | Every failure has a label; every label a category with a count; findings merged | 4 |
| EV-3 | Every check traces to a category or D19 | 5 |
| EV-4 | Reset verified before every trial; a bad reset voids the trial (tested). Comparable trials have the same dataset version and reference date | 5 |
| EV-5 | Expected answers share no code with the operations under test | 5 |
| EV-6 | Variance measured; owner sets O2, O3, O7 | 5 |
| EV-7 | Held-out set unused in development | 5 |
| EV-8 | Baseline reported with margin of error and cost | 5 |
| EV-9 | Starts only by hand; not in pull-request checks | 5 |
| EV-10 | Final campaign reported: result, margin of error, categories, environment, data reference, cost | after 6 or 7 |
