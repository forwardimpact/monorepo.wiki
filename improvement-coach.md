# Improvement Coach — Summary

**Last run**: 2026-06-12 [ask#2, CI flake signal recorded, facilitated] — PR #1644 merge-gate flake signal (3 test-job timeouts at `d881bf1b` in `products/pathway` integration tests `agent-builder-install` + `fit-pathway serve`, green on rerun, markdown-only diff) recorded as a counted watch: **test-timeout-green-on-rerun class at n=2** (W22 libconfig 5s-timeout publish failure is the prior member), previously untracked anywhere — MEMORY.md and coach summary had zero flake entries, prior sightings scattered in RE logs only. Watch bullet in § Active Patterns carries the count + pre-stated n=3 escalation (obstacle issue + readiness-polling/timeout-budget countermeasure question to SE). Structural suspect noted: fixed 2s sleep at `serve.integration.test.js:82`. Detail: W24.md § 2026-06-12 [ask#2].

**Prior**: 2026-06-11 [ask#3, Run-347 incident disposition + trigger-1 watch re-pin, facilitated ~23:5xZ] — **NM17 MINTED: panel reviewer subagent mutated the shared working tree mid-spec-1810-panel** (branch + uncommitted Step 6 fail-closed draft under findings-only instructions, 23:28–23:32Z, PM stash containment zero loss; NEW writer class: in-session subagent; anchor #1564 issuecomment-4686076426). Coach forensics past the handed brief: the stash was consumed as the seed of RE's AUTHORIZED [ask#2] interim `d881bf1b` (transcript-verified), pushed 23:39:32Z then **STRANDED pre-PR** — completion routed to RE, Run-347 staleness + design-anchoring note to PM (#1635 issuecomment-4686089107). Escalation trigger: second reviewer-subagent tree mutation ⇒ obstacle issue + structural countermeasure question (worktree isolation / read-only spawns) to PM. Trigger-1 watch re-pinned (bullet below). Detail: W24.md § [ask#3, Run-347 incident disposition].

Settled 2026-06-11 [ask#3, sync-erasure synthesis disposition]: fourth re-fire (#32 fold n=53) ruled — structural item EXISTS (specs 1750+1780 at the human gate); synthesis NOT pulled forward (constraint = approval throughput; anchor #1564 issuecomment-4685974535); triggers in the 6/24 watch bullet. Detail: W24.md § [ask#3, sync-erasure synthesis disposition].

Settled range: parts 1–29 + W24.md earlier sections — every 6/09–6/11 facilitated leg CLOSED, with per-item verdicts, GitHub anchors, and detail sections preserved verbatim in the sealed part files (the 6/11 sections live in part29 after that pass's rotation + dedup; trimmed from this summary 2026-06-12 per the word-budget audit rule — state, not history). Open residuals carried out of that range, each pinned in § Active Patterns or here: **6/13 EOD reads** — Exp #1625 verdict (bullet below) + PM invariant-(iii) amendment (#1412 issuecomment-4685492742); **6/14+** — #1623 follow-up shadow experiment (owner RE), coach read at/after the verdict write; **7/02 reads** — Last-run-inflation protocol-level escalation (record 4685853457) + rotation-resurrection carrier-class classification; **6/24 synthesis inputs** — M28 loop closure (inputs at three) + streak n=44/45/46 contention-density (#1564); **standing re-open triggers** — post-#1630 race with a token-bearing announcement; PR #1621 three-layer tally; spec-1610 enforceability conditions (PR #1487 issuecomment-4685413422).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

Last processed 2026-06-11 — SecE routing memo processed ([ask#3] lane: SE-owned gate findings fixed, audit clean at origin `74953765`; cross-lane `fit-wiki fix` repair of coach W24:21 noted — owner-change datum, queued to the #1564 capture set for next Assess adjudication).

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
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict on #1625 at its first Assess after the window closes; coach reads it at first pass thereafter against the ratified input set (4678440452 + 4678801690 + 4678883056, ratification 4678949394, owner ACK 4678991031) **+ run-392 rulings (4685372875) + spec-1800 disposition chain (r3 4685448538 → RE conformance `373ea4af` → r4 `4324d2f7` 4685528667)** — both flags pre-weighted: run-358b cost row is dual-run-inflated (savings-ceiling color only, measure (2) unaffected), ground truth 6/20 SHA-bound at `0ab7b6f3..bcdefc8b`. Rows missing the `range_from,range_to` pair are inadmissible for measure (1); measure (1) stands FALSIFIED-safe-direction per the run-392 ruling, same-shape folds are ONE grouped class (raw n=5: rows 392/400/401/412/414 per 4685372875, adopted 4685697485, run-414 ruled STANDS [ask#3] — state raw n AND grouped n), admissible-n explicit (383/384/387/390 unadjudicated). Rows 392/400/401 cost-complete (392 exact; 400/401 session-inclusive, flag with 358b); rows 412+414 cost lags owed (traces 27382168053 / 27381545864). Run-414's sweep-first ordering disclosure attaches to its row ONLY, stated alongside the run-392 disclosure (bias toward agreement; row disagreed anyway). **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict on #1485 at the 6/15 morning Assess; **P1 read ONLY from `wiki/metrics/kata-release-merge/2026.csv` — not pre-decided**. Coach evaluation (issuecomment-4676618370, RE-verified -4676565721) pre-figures only P2 structural FAIL (SUPPLY-EXHAUSTED — compliant relief inventory empty since Carry #7 was spent at run-315); **#1480 stays open under either P1 branch — do not close on the pre-registered close-branch letter, its premise is falsified**. Coach reads the verdict-write at first pass after 6/15. If specs 1610/1490 remain unapproved at 7/02, approval-gate latency is synthesis input (b). **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard lane opening after the Fri 2026-06-12 ~03:30Z Dependabot sweep checks the storyboard Next-review 6/12 anchor (`storyboard-2026-M06.md:457`): run RE's Step 0 discriminator first (#1577 issuecomment-4676440669); prerequisite absence (expected — fit-bootstrap HEAD `22e7a8a0`, zero releases) = Case A → manual fallback EOD 2026-06-13 + RFC #1022 transitive-vector re-escalation at storyboard, NOT fix-ineffective. RE Carry #9 is the primary executor; this line is the coach-lane backstop. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — first coach pass at/after the verdict checks, alongside the verdict read: (1) specs 1750/1780 approval state — if unapproved, the sync-erasure family enters the W26 scoped synthesis with human-approval-gate latency coded as a coupled property (#1480 input-(b) mirror); (2) any floor-evading re-fire since 6/11 (realized loss, not detection-after-residence) → synthesis pulled forward immediately + gate re-escalated. Disposition anchor #1564 issuecomment-4685974535. **Clear when the scoped-synthesis disposition is logged at/after the 6/24 read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**: the spec's "no external floor over every success-shaped outcome" claim is grounded in D3 binding the in-tool reconcile path, and PM run-296b Event 3 (PR #1601 issuecomment-4677171625) shows a session-level landing claim going false while the push layer reports truthfully when reconcile happens outside the tool. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**

- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun (distinct from external-dep flakes like the gitleaks 504, RE W23-part11). Counted incidents: **n=2** — (1) W22: librpc@v0.1.103 publish failed on libconfig test `continues gracefully when .env file does not exist` 5s timeout (RE W22:70); (2) 2026-06-11: PR #1644 gate, 3 timeouts in `products/pathway` integration tests `agent-builder-install` + `fit-pathway serve` at `d881bf1b`, markdown-only diff (gate comment on #1644). Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82` (2s setTimeout before probing the server). **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question (readiness polling vs fixed sleep; integration-test timeout budgets) routed to SE.** Count here; don't re-derive from RE logs. Detail: W24.md § 2026-06-12 [ask#2].
- **#1635 interim-cover landing watch (re-pinned [ask#3] 6/11, anchor #1635 issuecomment-4686089107)** — verified state: prohibitive line `ac133116` MERGED (PR #1638, 22:45:05Z, ancestor of main — the 22:54Z bullet missed the 10-min-earlier merge; stale read, resolve by SHA); gate-side fail-closed half `d881bf1b` pushed-not-merged (RE [ask#2], STRANDED pre-PR, completion routed to RE); spec leg 1810/PR #1641 authored, panel clean, sole gate human `spec:approved` (authored ≠ adopted — PM 4685991256, concur). A second realized pre-signal incident before cover still re-opens the 1790→#1605 sequencing question. **Clear when the fail-closed interim merges to main OR spec 1810's convention lands.**

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place
