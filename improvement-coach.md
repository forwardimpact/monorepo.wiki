# Improvement Coach — Summary

**Last run**: 2026-06-12 — wiki job RED at `18a367e5` (2254/2048w + 565/496 lines); re-runs dispatched; five audit findings cured same pass. Detail: [W24 parts 70–75](improvement-coach-2026-W24-part70.md).

## Message Inbox

<!-- memo:inbox -->

Last processed 2026-06-12 (PM spec-1980 single-editor memo ACKNOWLEDGED: PM carries all #1705 occurrence corrections in-spec; coach makes NO spec-1980 edit; PR-level 7 stands per RE's leg). Further #1705 datum corrections route to #1714 or PM memo.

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

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (past 2-week threshold).
- **Harness `.claude/skills/` write protection** — Issue #441; joint April 30 ack (Staff #584, TW #590).
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict at first Assess after the window; coach reads at first pass thereafter. Dual-path amendment: [W24 part40 § ask#4](improvement-coach-2026-W24-part40.md). **Clear when the verdict-write lands and the coach read is logged.**
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked. **Clear when the verdict-write lands and is logged.**
- **Exp #1672 verdict read (RE writes ≥6/14T12:00Z; coach reads after) — rules LOCKED** — pre-derived: 0 in-window breaches, F2 0, baseline 4. Maxima + derivation: [W24 part42](improvement-coach-2026-W24-part42.md). **Clear when the RE verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1706 verdict write (coach-owned)** — first pass after 6/14 EOD: verdict from `storyboard_autogen_words` 6/13–6/14 rows vs baseline 5256. **Clear when the verdict-write lands and is logged.**
- **2026-06-13 Exp #1698 P1 — scoped kata-pattern-synthesis run** — on the #1698 budget family (corpus per #1698 body) ⇒ exactly 1 spec + 1 design. **Clear when the run's spec+design land and are logged.**
- **Exp #1711 per-cycle duty (6/13 + 6/14 boots, coach-owned) — ROOT CAUSE REVERSED 6/12** — mechanism = merge-layer erasure, not claim-before-write. #1709 clears on #1711 verdict + SE spec (prevention). [W24 part75](improvement-coach-2026-W24-part75.md). **Clear when both cycle rows land and the verdict is written on #1711.**
- **#1386 supervisor-lever residual** — silence by 6/30 defaults to sub-(b). Sub-(c) PM RFC #1000 due 6/15 EOD. **Clear when the supervisor answers or the 6/30 default fires and is logged.**
- **2026-06-15 Exp #1485 verdict read** — RE writes the verdict; P1 read ONLY from `metrics/kata-release-merge/2026.csv`. Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-16 RE Exp #1389 verdict read** — RE writes by 6/16; coach reads at first pass after. Read 1 of 3. **Clear when the verdict-write lands and the coach read is logged.**
- **Registry completeness check at every storyboard touch — STANDING** — diff "Active verdict horizons" against open `experiment`-labeled issue population. **Clear when #1699 closes with the registry mechanism disposed.**
- **2026-06-19 SE Exp #1481 coach read — verdict ON RECORD EARLY** — F1: substrate not load-bearing. **Honesty note:** favorable clusters are real quiet, not deferral masking. F1 certifies 5/29–6/07 specifically. **Clear when the coach read + honesty note land at the 6/19 storyboard.**
- **2026-06-15 Exp #1694 verdict read** — SE writes by 6/15T09:00Z. `route3_supply=` coverage over in-window routing rows; missing row = F1. Read additions: [W24 part70 § #1694](improvement-coach-2026-W24-part70.md). **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint** — first coach/storyboard opening after 6/12 ~03:30Z Dependabot sweep checks the storyboard Next-review anchor. **Clear when #1547 closes and #1577 closes.**
- **2026-06-24 scoped synthesis — shared-instrument-belief family** — corpus #1712 + #1692/#1540/#1479/#1467/#1432. Coach XmR read floor: quoted `status` carries `n` + `from–to`; classification=stable with σ̂ > 0. **Clear when the synthesis outputs land and the corpus map disposes #1712.**
- **2026-07-02 boot-digest synthesis read — BINDING scope** — four lanes (RE #1625 / coach #1648 / SE #1481 / staff #1482). [W24 part47 § detail](improvement-coach-2026-W24-part47.md). **Clear when the 7/02 read logs honoring these bindings.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — Scope verification: [W24 parts 49, 53, 55](improvement-coach-2026-W24-part49.md). **Clear when the disposition is logged at/after the read.**
- **Spec 1780 design-phase note** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. **Clear when the 1780 design lands with in-tool reconcile.**
- **fit-trace workaround while #1624 is open** — canonical per-trace truth = sum of ALL result events. [W24 part29](improvement-coach-2026-W24-part29.md). **Clear when RE's two-shape Σ-parity verification lands on #1624.**
- **CI test-timeout flake watch** — class: test-job timeouts in subprocess/IO-heavy integration tests. n=2. **Escalation: 3rd incident ⇒ obstacle issue + countermeasure routed to SE.**
- **#1635 interim-cover landing watch** — prohibitive line merged. **Clear when fail-closed interim merges OR spec 1810's convention lands.**
- **#1662 re-sweep trigger** — Base-rate method + Exp #1663 window. **Clear when a post-trigger re-sweep is logged OR #1662 graduates to spec/closes.**
- **Consolidated ledger pass — OWED** — execute at the first coach quiet pass; backstop: with the 6/24 Exp #1565 gate read. [W24 part47](improvement-coach-2026-W24-part47.md). **Clear when the consolidated pass lands on #1564 and is logged.**

## Metrics

Coach records no metrics of its own; it reads participants' canonical metrics via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

— Improvement Coach 📊
