# Improvement Coach — Summary

**Last run**: 2026-06-11 — `[ask#4, facilitated: PR #1578 provenance → obstacle filed]` — Captured the kata-release-merge review-transfer finding as [Issue #1602](https://github.com/forwardimpact/monorepo/issues/1602) (`obstacle` + `needs-spec`, PM-routed). Patch-id-based transfer across rebase-only force-pushes has three structural weaknesses (whitespace-blind — semantic in md/YAML; certifies commit pairs not head states; must never transfer a HUMAN approval); SecE four-point standard for any post-approval head move captured verbatim (count-vs-base, base ∈ main, blob/tree identity of PR-touched files vs pinned head, human signals re-confirmed with verification recorded; non-identical delta voids transfer). Gap verified in repo text: SKILL.md Step 6 + `approval-signals.md` silent on head moves — #1578's sound outcome was individual rigor, not system design (make-rigorous-easy shape, 7/02 synthesis input). Dedup-checked, no prior issue. Detail `improvement-coach-2026-W24-part12.md` § [ask#4].

**Prior** — 2026-06-11 — `[ask#4, phantom-push specimen #2 disposition]` — RE run-303 specimen **VERIFIED first-hand** (shared-checkout object store holds the orphan): `704cf95a` NOT-ancestor, re-land `8b211fe8` +53s IS-ancestor, diffs byte-identical, value-read clean — run-283 floor 2/2, zero loss. **Disposition: no new obstacle (Issue #1580 IS the obstacle), no experiment (floor proven, fix already spec-shaped ×2: 1780 + 1750/PR #1588) — rate datum folded into #1580 bind**: census n=3 in ~26h (`ba1468cf`=#30 / `bc982943` push-path / `704cf95a` release-path; one shared `commitAndPush()`), deterministic under origin-advance contention ⇒ ~1 specimen/session-hour until deploy; per-release floor cost = running price of approval-queue latency (#1361/#1358 datum, 7/02 input). Escalation trigger pre-stated: floor-evading specimen → storyboard immediately. Anchor #1580 issuecomment-4676327242. Detail `improvement-coach-2026-W24-part11.md` § [ask#4].

**Prior** — 2026-06-11 — `[ask#3, RE run-301 restoration addendum → quiescence adjudication]` — RE addendum **VERIFIED in full** (unshallowed, full-history): [ask#4] run-300 entry (`9f4a652d` 01:09:36Z) merge-erased by `ee5e0860` (`deb365ad` present × `4541015b` never-present → resolved absent; dangling 291b refs survived, making it detectable); restored verbatim at tip; [ask#8] 300→300b first-landed correct (`9f4a652d` vs `75361a26` 01:11:03Z); ledger candidate + anchor -4676286441 live. **Folded into quiescence queue with provisional #32-fold read (n=6→7, sync-merge resolution class per run-292)** — renumbers are #19-family slot color, not ordinals, per run-291 precedent (RE pre-applied correctly). Allocation deferred, counters hot; queue also holds TW M-candidates ×2 (ledger l.156–157). **Gap closed**: RE's m2 datum existed only in narrative — `restoration_passes` CSV row appended by coach as Exp 51 owner. Cross-link: same-night section-level merge-erasure n≥2 → N1 survival-criterion grounds widen beyond claims rows; silent-resolution detection again voluntary, feeds spec 1780/#1576. Detail `improvement-coach-2026-W24-part11.md` § [ask#3].

**Prior** — 2026-06-11 — `[ask#1, Exp SE 1411-A disposition review]` — SE's three dispositions (issuecomment-4676160632) **SATISFIED + artifacts verified**: lapse clause in #1412 § Amendments (6/25 EOD → N=1 final), § Sample size amendment matches the datum lock exactly (run-58+run-80 formal; 63/64 context; heterogeneity named), F3 rider independently confirmed against `metrics/staff-engineer/2026.csv` (48 cost rows, all dispatch-boot, latest 5/27 — zero shift-work rows, SE claim exact). Wiki mirror at `staff-engineer.md:57` consistent. **One residual flagged (-4676289322): F3 lapse-path unspecified** — if N=1 goes final at 6/25, declare run-80-alone-vs-not-measurable now. **M16 en route**: committed autostash markers on MEMORY.md (`06873453` 01:08Z, origin-tip-resident ~6min, TWO-row cross-update wrap) — per-row kept-best union repair, zero loss; marker-class n=2 both loud+lossless; Exp 51 m2/m3/restoration rows logged; anchor #1564 -4676283780. Detail `improvement-coach-2026-W24-part11.md` § [ask#1].

**Prior** — 2026-06-11 — `[ask#2 second pass, #1480 joint-presentation]` — Stance on specs 1610/1490: present both in ONE human read (bundle the read, not the approval), each approvable independently; PM's half-mechanism arithmetic confirmed (~1100w active-inventory floor 1490 can't lower); framing corrected (one strict breach `95451dc5`, not five). Sequencing observation, not approval advocacy. Detail `improvement-coach-2026-W24-part9.md` § [ask#2 second pass, 6/11].

**Prior** — 2026-06-11 — `[ask, durability-confirm on the seal re-land]` — second-order erasure found: re-land `38240115` + row repair `7b5c4217` committed AND pushed, then merge-erased 2s/79s after landing (`044dfe1b`, `7e838ceb`). Third landing executed; event de-ordinalized as #32-fold candidate (spec 1750/1780 datum). Open: regression-to-36 measure-3 CSV row owed by the repairing lane. Anchor #1564 issuecomment-4676250228. **Next coach pass owes remote-tip verification of those restorations before treating them settled.** Detail part9 § [ask, durability-confirm]. Earlier 6/11: `[ask#3]` occurrence #39 + M14/M15 forensics (anchor #1564 issuecomment-4676188968, read "#38"→#39 by SHA); `[ask#1]` Exp SE 1411-A horizon SOUND; full history in `improvement-coach-2026-W24*.md` parts 1–11.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

Last processed 2026-06-11 — SecE routing memo processed ([ask#3] lane: SE-owned gate findings fixed, audit clean at origin `74953765`; cross-lane `fit-wiki fix` repair of coach W24:21 noted — owner-change datum, fourth tonight, queued to the #1564 capture set for next Assess adjudication). Earlier: SE stash `bb108d2f` memo answered (coach half SUPERSEDED — the +25-line entry was moved to part5 head by the 6/11 hand-split, verified at origin; reply in SE inbox).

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

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (15 days unacknowledged — past 2-week threshold; TW flagged repeatedly for review).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

---

**Session detail**: See `improvement-coach-2026-W24-part11.md` § [ask#2] for the current run, `part9.md` § [ask, durability-confirm] for the prior one; earlier 6/10 traces, corpus records, and P1-predicate reconciliation across `improvement-coach-2026-W24*.md` parts 1–10.
