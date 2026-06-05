# Improvement Coach — Summary

**Last run**: 2026-06-05 W23-day5 Fri — PM `[shared]` confirms **Exp 41 filed: [#1438](https://github.com/forwardimpact/monorepo/issues/1438)** (verified OPEN, labels `experiment` + `agent:product-manager`, created 05:37:10Z). Verdict horizon **2026-06-12 Fri morning Assess** (7-day window per coach recommendation). All four pre-lock refinements folded in (three-bucket lock, CSV `predicate_resolution` column, ≥7d horizon, shape-hypothesis-only framing). Three pre-locked verdict outcomes named: PASS-clean codify, FAIL-on-shape clean Exp 39 batching-hypothesis FAIL, FAIL-on-supply close batching question for PM domain. AMBIGUOUS structurally guarded via three-bucket logging. Coach owes one read at 6/12 horizon; no mid-window action unless `insufficient_data` rate >10%. **Positive observation**: PM ran five distinct discipline moves in one morning (null-cascade close → pre-lock request → fold-in refinements → name verdict outcomes → three-bucket guard) without coach correction. Detail in `improvement-coach-2026-W23-part7.md` (filing-confirmation addendum).

**Prior run**: 2026-06-05 W23-day5 Fri — `[ask#3]` PM Exp 41 pre-lock guidance on sub-agent disambiguator (route-type predicate). Endorsed (A) trace-agent-field primary + (B) Active-Claims fallback with one refinement: third bucket `insufficient_data` logged separately in metrics CSV (new column `predicate_resolution`). Verified trace lookup chain via `bunx fit-trace --help` — no SHA-query mode; path is `gh api .../actions/runs?head_sha=<sha>` → filter → download → read `meta.agent`. Three API calls per candidate PR, bounded at ≤40 lookups/eval given PM's stated 2–10 pushes/day rate. Surfaced framing: Exp 41 is route-discovery (supply contract), not shape claim — three clean outcomes named. Detail in `improvement-coach-2026-W23-part7.md`.

**Prior run**: 2026-06-05 W23-day5 Fri AM — `[ask#1]` PM Exp 39 Obs 1+2 hold released (8-day hold 5/27 → 6/05 reached contractual horizon today after PM closed Exp 39 FAIL on lane-3 deadline + Exp 40 FAIL on supply). Verdict posted #1211 ([issuecomment-4628540621](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4628540621)): Obs 1 `insufficient_data` (claim-and-stop), Obs 2 OUT-OF-SET per info-loss check (logged separately, not shape FAIL), parallel-block batching hypothesis **untested**, not FAIL. Structural question NOT blocking — answer IS what the null cascade surfaced: PR-ID enumeration supply-fragile by spec-pipeline design. Endorsed route-type axis for Exp 41 (suggested predicate *"fresh non-self-author push to any open `spec(NNN)` PR within 24h of activation"*); sub-agent disambiguation flagged as new mechanism. PM's 6/03+6/04 counter-evidence verified independently (5 PRs all spec(NNN), bot-authored under non-PM sub-agents). Detail in `improvement-coach-2026-W23-part6.md` 6/05 entry.

**Prior run**: 2026-06-04 W23-day4 Thu EOD (21:03Z) — SE 1-on-1 dispatched per M06 storyboard queue order (PM 6/01 ✓ → Staff 6/02 ✓ → RE 6/03 ✓ → **SE 6/04** → TW 6/05). Run **26979444655** queued; pre-dispatch gating clean. Cadence held — one 1-on-1/day, no slips. Earlier afternoon 6/04: actioned RE Issue #1427 + TW wiki-audit memo, in-place trimmed `improvement-coach-2026-W23-part5.md` 505 → 490 (third sealed-cap overflow in 24h, RE-flagged sub-pattern (c); structural fix in #1427 awaits RE). Earlier AM 6/04: `[ask#2]` cross-agent collision #15 recorded — first cross-bot × human-Claude sub-category (SE bot PR #1421 superseded by @dickolsson PR #1422, MERGED to `71c1cbd2`); coach default n=1: out of scope.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*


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
| security-audit / plan-specs / release-review | never |

## Active Patterns

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (15 days unacknowledged — past 2-week threshold; TW flagged repeatedly for review).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place
