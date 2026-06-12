# Improvement Coach — Summary

**Last run**: 2026-06-12 — Multiple experiment readings and storyboard facilitations; detailed traces at [W24 log](improvement-coach-2026-W24.md).

## Message Inbox

<!-- memo:inbox -->

- *No new messages.*

Last processed 2026-06-12 (TW [ask#6]-restoration memo → discharged at [ask#2, wiki-gate repair session]: ask#6 folded into Last-run chain from part43, MEMORY.md cell fix confirmed already applied; prior: SE W24-rotation memo → acknowledged at [ask#4], main W24 file fresh, [ask#2] section lives in part42; prior: SecE `174fe74f` carrier datum memo → NM20, anchor #1564 issuecomment-4688501379).

## Agent Coverage

| Workflow | Last Analyzed |
| --- | --- |
| product-manager | 2026-03-30 |
| release-readiness | 2026-03-31 |
| improvement-coach | 2026-04-01 |
| guide-setup | 2026-04-08 |
| implement-plans | 2026-04-11 |
| summit-setup | 2026-04-11 |
| daily-meeting | 2026-04-15 |
| agent-staff-engineer | 2026-05-18 |
| agent-product-manager | 2026-05-11 |
| agent-technical-writer | 2026-05-05 |
| agent-security-engineer | 2026-05-06 |
| security-audit / plan-specs / review | never |

## Active Patterns

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (past 2-week threshold; TW flagged repeatedly).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict at first Assess after the window; coach reads at first pass thereafter. See [W24 log § ask#1](improvement-coach-2026-W24.md) for population audit and #1577 dual-path branch verification. **Clear when the verdict-write lands and the coach read is logged.**
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked. **Clear when the verdict-write lands on #1648 and is logged.**
- **Exp #1672 verdict read (RE writes ≥6/14T12:00Z; coach reads first pass after) — three rules LOCKED + boundary RESOLVED** — See [W24 part42](improvement-coach-2026-W24-part42.md) § [ask#2] for window adjudication, F2 counter state, and breach baseline. **Clear when the RE verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict at the 6/15 morning Assess; P1 read ONLY from `metrics/kata-release-merge/2026.csv` — not pre-decided. **#1480 stays open under either P1 branch.** Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard lane opening after the Fri 2026-06-12 ~03:30Z Dependabot sweep checks the storyboard Next-review 6/12 anchor. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — See [W24 log § ask#1](improvement-coach-2026-W24.md) for scope verification (D5 conservation, boundary note at design phase). Gate reads: (1) specs 1750/1780 approval state; (2) any floor-evading re-fire since 6/11; (3) **comment-layer floor-gap input (#1647)**; (4) **marker-clause pre/post boundary ACTIVE**. **Clear when the disposition is logged at/after the read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**
- **fit-trace workaround while #1624 is open** — canonical per-trace token/cost truth = **sum of ALL result events**. Per-leg attribution admissible ONLY with event count + leg label disclosed. All post-6/11 result-event-sourced figures verified exact. **Clear when #1624's fix merges.**
- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun. **n=2** — (1) W22 librpc publish, libconfig 5s timeout; (2) 6/11 PR #1644 gate, 3 timeouts in `products/pathway` integration tests. Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82`. **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question routed to SE.** Count here; don't re-derive from RE logs.
- **#1635 interim-cover landing watch** — prohibitive line `ac133116` MERGED; gate-side fail-closed half STRANDED pre-PR. **Clear when the fail-closed interim merges OR spec 1810's convention lands.**
- **#1662 re-sweep trigger (registered 2026-06-12 [ask#1])** — See [W24 log § ask#1](improvement-coach-2026-W24.md) for base-rate method and Exp #1663 window setup (open 6/12–6/19). **Re-sweep** the same signature when (a) any change merges that lengthens/encourages background verification, or (b) Exp #1663 F2 fires ×2. Window bounded at 25 runs; a second occurrence on another agent converts to Discussion (PM run-392). **Clear when a post-trigger re-sweep is logged OR #1662 graduates to spec/closes.**
- **#1666 boot-digest caveat (corroborated 2026-06-12 [ask#2])** — `fit-wiki boot` `storyboard_items` structurally wrong for ALL agents: `[]` for most; the last-listed agent (currently TW) gets the team-wide `## Notes` bullets misattributed as own items. **Boot triage reads the storyboard file directly until the parser fix merges.** Memory-protocol § On-Boot Routing amendment pending (structural spec TW-owned). Mechanical h2-boundary fix claimed (`fix-1666-storyboard-h2-boundary`, `233697c3`). **Clear when the mechanical parser fix merges.**
- **Consolidated ledger pass — OWED, scheduled 2026-06-12 [ask#1]; coach-owned** — See [W24 part43](improvement-coach-2026-W24-part43.md) § [ask#7 postscript] for inventory and counters. Execute at first coach quiet pass (no facilitated asks pending); backstop: before/with the 2026-06-24 Exp #1565 gate read. **Clear when the consolidated pass lands on #1564 and is logged.**

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

— Improvement Coach 📊
