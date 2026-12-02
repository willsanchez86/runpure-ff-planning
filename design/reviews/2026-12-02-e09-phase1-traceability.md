# E09 Phase 1 — traceability and reconciliation evidence

**Date:** 2026-12-02 · **Status:** Dated evidence for review. It sets no requirements: the linked documents do.
**Short names:** PRD = [Watch list and AI access](../../prds/feature-watch-list-and-ai-access.md) · WL = [watch-list spec](../../specs/ff-watch-list-spec.md) · MA = [MCP and agent spec](../../specs/ff-mcp-and-agent-spec.md) · AC = [access-control spec](../../specs/ff-mcp-access-control-spec.md) · EV = [evaluation spec](../../specs/ff-agent-evaluation-spec.md) · SD = [system design](../system-design.md). "Baselined" means merged to `main`.

## Settled decisions

Before this change only D13 (with O6) was recorded in this repository. All rows are written in this change. The owner approved them on 2026-12-02; they are **not baselined until merged**.

| # | Governing record | Spec section | Accepted when | Phase |
|---|---|---|---|---|
| D1 League-agnostic list | ADR-0046 | WL §2–§3 | WL-1 to WL-6 | 2 |
| D2 First-release scope | PRD Must have, Not doing; ADR-0046 | WL §1; MA §4.1 | WL-1 to WL-14; MA-7 | 2, 3 |
| D3 Frontend included | PRD WA-03; Player explorer PRD | WL §4 | WL-11 to WL-14 | 2 |
| D4 `runpure-ff-ai-mcp` | ADR-0044 | MA §1 | MA-7 | 3 |
| D5 Python | ADR-0044 | MA §1 | MA-7 | 3 |
| D6 GraphQL only | ADR-0044 | MA §1, §3 | MA-6, MA-7 | 3 |
| D7 Hand-written loop | ADR-0044 | MA §6 | MA-9 to MA-14 | 3 |
| D8 Claude, included credits | ADR-0044; EV §1 | MA §6; EV §2 | EV-8 (cost) | 3–5 |
| D9 MCP SDK | ADR-0044 | MA §4 | MA-7 | 3 |
| D10 Remote HTTP | ADR-0044 | MA §4.3 | MA-19; WA-14 | 3, 7 |
| D11 Standard clients connect | ADR-0045; PRD WA-11 | AC §1 | AC-1, AC-2 | 0B, 6 |
| D12 node-oidc-provider | ADR-0045 | AC §1 | AC-1 to AC-3 | 6 |
| D13 Backend access rule | ADR-0039 | AC §4–§5 | AC-5, AC-6, AC-8 | 6 |
| D14 Access control timing | ADR-0045; PRD Build order | AC header | AC-1 | 6 |
| D15 Approval rule | ADR-0044; PRD WA-08 | MA §6.1 | MA-9 to MA-13 | 3 |
| D16 Real, fixed data | EV §0 | EV §3 | MA-21; EV-1 | 3–5 |
| D17 Computed answers | EV §0 | EV §4; MA §2.7 | EV-5; MA-2 | 3, 5 |
| D18 Observe first | ADR-0047; EV §0 | EV §1, Part 2 | EV-1 to EV-3 | 4, 5 |
| D19 Fixed machinery | ADR-0047; EV §0 | EV Part 1 | EV-3 to EV-8 | 3–5 |
| D20 100 traces, 30 by hand | PRD WA-13 | EV §1 | EV-1 | 4 |
| D21 Local trace files | ADR-0047 | MA §7 | MA-15 | 3 |
| D22 Manual trigger | EV §0 | EV §6 | EV-9 | 5 |
| D23 Free hosting | Overview; SD §6 | MA §9 | WA-14 | 7 |
| D24 SDK 2.x | ADR-0044 | MA §0.1 | MA-7; AC-16 | 3, 6 |
| D25 Notebook first | ADR-0047 | MA §7 | MA-17 | 3 |
| D26 Two scopes | ADR-0045 | AC §1.2, §3 | AC-4 | 6 |
| D27 Local test account | MA §0.1; ADR-0045 | MA §5 | MA-18; AC-14 | 3, 6 |
| D28 No fallback | ADR-0045; PRD Open questions | AC §0.1 | AC-1 | 0B |
| D29 Who enforces approval | ADR-0044; SD §9 | MA §4.1, §6; AC §1.1 | MA-7, MA-9 to MA-13 | 3 |
| D30 Seven tools, four reads | ADR-0044; PRD WA-05, WA-06 | MA §2, §4.1 | MA-1 to MA-7 | 3 |
| D31 Evaluation account | EV §0 | EV §2; AC §2 | EV-4; AC-15 | 5, 6 |
| D32 Authenticated evaluation | EV §0 | EV §6; AC §7 | AC-16, AC-20; EV-10 | 6, after 6 or 7 |
| D33 E08 owns deployment | Overview; SD §6 | MA §9 | WA-14 | 7 |
| D34 Trace safeguards | ADR-0047; PRD WA-12 | MA §7 | MA-16 | 3 on |
| O6 Token exchange | ADR-0039 (baselined in PR #12; corrected here) | AC §4 | AC-8 | 6 |
| O13 Per request | ADR-0044; PRD WA-08 | MA §6.1 | MA-10 to MA-12 | 3 |

## Decisions of 2026-12-02

| Decision | Governing record | Spec section | Accepted when | Phase |
|---|---|---|---|---|
| Team defenses | ADR-0046; PRD WA-02 | WL §2, §3.3; MA §2.6 | WL-6; MA-5 | 2, 3 |
| Signed-out users | ADR-0046; PRD WA-01 | WL §3.2, §4.2 | WL-8, WL-14 | 2 |
| No saved views | ADR-0046; PRD Not doing | WL §4.3 | WL-12 | 2 |
| Week-to-week changes | PRD WA-07 | MA §2.4–§2.6 | MA-3 to MA-5 | 3 |
| Fixed data needs no second database | EV §0 | EV §3 | MA-21 | 3 |
| Safe local identity | MA §0.1 | MA §5 | MA-18 | 3 |
| Phase 0A and 0B | ADR-0045; PRD | AC header | AC-1 | 0B |
| ADR-0037 deferred | ADR-0039; decision log item 17 | AC §0.2 | AC-19 | 6 |
| Code single use and PKCE | Research §6 | AC §1 | Tests 4.1–4.4 passed; AC-9 | 0A, 6 |
| Worktree isolation | Delivery lifecycle §8 | — | AGENTS.md rule in each repository | now |
| ADR-0044 to ADR-0047 approved | The ADRs; decision log | — | Merged | 1 |
| Watch-list details W1–W6 approved | WL §0.2 | WL §2–§4 | WL-1 to WL-14 | 2 |
| Late replies never overwrite newer state | WL §4.2 | WL §4.2 | WL-13 | 2 |
| WL-15 moved to the Phase 3 exit | WL §5; PRD WA-04 | MA §8, §10 | MA-20 | 3 |
| Phase 3 validation points | MA §0.3 | MA §4.1, §5, §7 | MA-2 to MA-6, MA-15, MA-18, MA-19 | 3 |
| Access-control details provisional | AC §0.4 | AC §0.4 | AC-19 | 6 |
| Cached tokens, private addresses | AC §0.1 | AC §1, §4 | AC-10, AC-12 | 6 |
| Same data and reference date across comparable trials | EV §3 | EV §2, §3 | EV-4 | 5 |
| Phase 2 authorized, with conditions | PRD Build order | — | Phase 1 merged; migration 0019 in the backend | 2 |
| No external tracker | Epic plan §2.4 | — | None required anywhere in these records | now |

## Features

| Feature | Spec | Enough to implement? |
|---|---|---|
| E09.1, E09.2 | WL | Yes: approved; migration 0019 is in the backend |
| E09.3, E09.4 | AC | Direction approved; production details provisional (§0.4) and deferred items (§0.2) are settled in Phase 6; needs Phase 0B |
| E09.5, E09.6, E09.7 | MA | Yes: approved; limits provisional (O5); §0.3 validated in Phase 3 |
| E09.8 | EV | Part 1 yes: approved; Part 2 only after Phase 4 (D18) |
| E09.9 | MA §9 | Requirements yes; design waits for measurements (D33) |

## Open decisions

All are in the PRD's Open questions and decision log item 17, each with its resolution point: O1, O2, O3, O4, O5, O7, O8, O9, O10, O11, O12, and ADR-0037 for MCP sessions. None was settled here.

## Contradictions corrected

| Was | Now | Where |
|---|---|---|
| Watch list parked under Later | E09, Phase 2 | Player explorer PRD |
| Watch-list controls are stubs that need a league | Approved, no league; still disabled in the built app until Phase 2 | Player explorer and foundation specs, design brief, prototype note |
| Deployment waits for league integration | First release doesn't | Overview, SD §6 |
| US$15 a month | Free | SD §6, decision log item 4, dated notes on three hosting research files |
| Every request carries a Firebase token | Every browser request; planned MCP exception | SD §3, §5 |
| Only the web app's operations are registered | Also the operators' and, planned, the MCP server's | SD §1, §5; ADR-0044 |
| Backend has no mutations | Has four (Sleeper) | Epic plan, platform spec note |
| O6 open | Resolved | Epic plan, instructions |
| Phase 0 blocks everything | 0A done; 0B blocks Phase 6 only | Epic plan, instructions, research |
| Eight exchange checks | Nine | ADR-0039 |

Not changed on purpose: frozen ADRs, dated reviews and change logs, the accounts work's own documents, and the body of older research.

## Reconciled with the accounts work

The accounts and sign-in decisions (ADR-0040 to ADR-0043) merged to `main` as PR #13 while this was being written. E09's records were renumbered ADR-0044 to ADR-0047, and the shared files were combined. Effects on E09:

- The watch list's account key is the Firebase uid, `VARCHAR(50)`, and needs migration 0019 first (WL §2).
- Anyone can create an account, which bears on O8 (AC §1.1).
- The local bypass account is `local-dev` (MA §5).
- PR #14 and the backend and frontend accounts work merged later the same day. Migration 0019 is on the backend's `main`, and its account key matches WL §2.
