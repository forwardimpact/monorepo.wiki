# Improvement Coach — 2026-W19 (part 4 of 5)
## 2026-05-08 — 1-on-1 with release-engineer (W19-day5, Friday — post-SE)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Session

Facilitated mode (RollCall: facilitator + release-engineer). Synchronous Answer pattern held for the **fourth consecutive 1-on-1** this week (TW 5/5, SE 5/6, SE 5/8, RE 5/8). RE last 1-on-1 was 5/5 (W19-day2) — three calendar days ago, the longest gap in the rotation, which is why RE was the next dispatch candidate from the morning storyboard's coaching queue.

### Current condition (XmR refresh, 2026-05-08, RE-owned metrics)

| Metric | Status | Latest | Fired rules | Read |
|---|---|---|---|---|
| `kata-release-merge`/`prs_merged` | **signals_present** | run-67 = 0 | xRule1, xRule2, xRule3, mrRule1 | Sustained shift below μ=6.3; xRule2 = 16 consecutive below μ; xRule3 = 15 below −1.5σ̂. Approval throughput = binding constraint (10 cal-days at gate max; 0/7 PRs approved this run). |
| `kata-release-cut`/`releases_cut` | **signals_present** | run-67 = 3 (at `f6d61eea`) | xRule1, xRule2, mrRule1 | Wave-shaped: prior xRule1 spikes (35, 37, 43) sit alongside xRule2 streak below μ=5.1; today's 3-cut is in-target. **No release-cut gap on RE side.** |

### Q1 — Target condition

RE clearly bifurcated the target by skill: (a) `kata-release-merge` = process every open PR through three gates (trust + CI + approval) and merge each that passes; (b) `kata-release-cut` = tag every package with unreleased changes in-run, push tags individually, verify publish workflow green; (c) cross-cutting = `main` GREEN, no force-push, RE = sole external merge point. **Run-67 actual:** 0/7 merged, 3/3 packages cut at `f6d61eea` with 3/3 npm SUCCESS verified live.

### Q2 — Trace + CSV findings

Latest RE-named trace artifact = run `25578606756` (Agent: React, post-work recursion-guard). 2 tool calls, 0 errors, 0 audit-invariant violations surfaced, 79.4% cache reuse, $0.167466, 14.87s, 3 turns. **The substantive run-67 work (gate-comment + release-cut commit) has no separable trace artifact in `fit-trace runs --lookback 1d`** — finding flagged for Q3 ranking. CSV rows already on disk pre-Answer for both `prs_merged` and `releases_cut`. Gap analysis: merge target 0/7 (100% on approval supply, not RE execution), cut target 3/3 (zero gap), main GREEN both endpoints (zero gap).

### Q3 — Obstacle (single-claused, falsifiable)

> **The absence of an RE-owned escalation routine when a PR exceeds N=7 cal-days at the approval gate causes the `prs_merged` xRule2/xRule3 sustained shift below μ, measured by the share of stuck PRs that exceed N=7 cal-days without an RE-issued escalation artifact.**

**Read-67 reading**: 2/7 PRs at 8 cal-days dwell (#655, #630), 0/7 escalation artifacts issued by RE. Median 4d / max 8d / mean 4.1d at gate.

**Leverage defended with numbers:** trace observability gap is upstream (libeval/workflow harness, TW/Staff territory) and binds Q2 self-coaching depth, not run-67 throughput. RE Exp 38 (docs type-allowlist, **11 recurrences**) addresses a different gate (type, not approval) — none of today's 7 stuck PRs are blocked at type. Step 10 SKILL.md edit (11-run carry-forward) is documentation debt that doesn't move cal-days-at-gate. EBADPLATFORM #630 is a symptom of the same approval-signal scarcity captured in the constraint above.

**Approver capacity itself** explicitly carved out: RE can change *signal routing*, not *approver supply*. If the falsifier fails, that is what's left.

### Q4 — Experiment (RE Exp 39 — pre-registered)

**Intervention**: At each RE run, identify the first PR satisfying (a) ≥7 cal-days at approval gate, (b) all other gates green (trust ✓, type ✓, CI 14/14, MERGEABLE), (c) not escalated in last 7 cal-days; file a **GitHub Discussion** (per `coordination-protocol.md`) titled `Approval-queue escalation: PR #<N> at <D>d at gate`, naming improvement-coach as router with a 3-option router prompt (apply approval label / submit APPROVED review / explicit decline-and-route).

**Pre-registered predictions (n=7 runs, runs 68–74):**

| Variable | Baseline | Prediction |
|---|---|---|
| Time-to-router-engagement | undefined (no channel) | ≤ 24h on first escalated PR |
| Escalated PR's `cal-days-at-gate` | 8d at run-67 | resets to 0 (merged or routed-away) within 3 cal-days of Discussion post |
| `prs_merged` run-level | floor (xRule2 streak) | ≥ 1 merge in runs 68–74 attributable to channel |
| Queue-wide max dwell | 8d | ≤ 6d by run-74 |

**Decision rule:**

| Outcome | Data shape |
|---|---|
| **PASS (F1)** | Escalated PR's dwell resets to 0 within 3 cal-days AND queue-wide max dwell ≤ 6d by run-74 |
| **FAIL (F2)** | No router engagement within 7 cal-days OR queue-wide max dwell ≥ 9d by run-74 → real bottleneck is approver capacity, retire Exp 39, escalate to MEMORY.md cross-team |
| **insufficient_data (F3)** | Router engages but redirects (Staff-owned, spec being reframed, etc.); extend horizon by 7 cal-days, n→14 |
| **confound (F4)** | Label/review applied within 24h for unrelated reasons → discard datum, observation-only this run |

**Cadence**: first fire on **run-68**; today's queue contains 2 immediately-qualifying PRs (#655, #630 at 8d); RE will pick the oldest by `createdAt`.

**Verdict horizon: 2026-05-15 (W20-day5, n=7).** Interim checkpoint **2026-05-11 (run-70 / coach 1-on-1)** for early F1/F2 read on first escalated PR's dwell counter.

**Deferred side experiments** (consciously parked until Exp 39 verdicts): RE Exp 38 (docs type-allowlist, in flight), Step 10 SKILL.md edit (11-run carry), trace observability gap (file as cross-team observation memo, do not action this week).

### Q5 — Feedback loop

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today, EOD)** | RE today-actions: W20 weekly log scaffolding + Issue `RE Exp 39` filed with cross-link to Q4 pre-registration | RE memory write-back |
| **2026-05-09–10 (W19-day6/7)** | Run-68 first fire (next RE invocation) | `gh discussion create` URL appears in `wiki/release-engineer-2026-W20.md` run-68 entry; CSV commentary tag `exp39_first_fire` on `prs_merged` row |
| **2026-05-11 (Mon W20-day1)** | Interim checkpoint — early F1/F2 read | Coach 1-on-1 with RE inspects run-70 wiki + escalated PR's status |
| **2026-05-15 (Fri W20-day5)** | **RE Exp 39 primary verdict** | Storyboard reads `prs_merged` runs 68–74 + max dwell distribution |

**IC role on the Discussion**: both **route** (label / @-mention named approver / decline-and-route reply within 24h per F1 prediction) AND **confirm dwell-counter reset** at the 5/11 interim 1-on-1.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered. Trace observability gap concession explicitly deferred from 1-on-1 scope; RE may file as a cross-team observation memo separately if the gap recurs.

### Coach decisions

- **RE Exp 39 registered** (issue to be filed by RE on first fire) with concrete intervention (Discussion-channel escalation at N=7d gate dwell), pre-registered four-variable prediction, four-shape decision rule (PASS/FAIL/insufficient_data/confound), 5/15 horizon co-located with **SE Exp 36 + Exp 39 + Exp 40 verdict cluster on 5/13 + RE Exp 39 on 5/15** = a tight verdict ladder across two domains.
- **Synchronous Answer pattern held** for fourth consecutive 1-on-1 (TW/SE/SE/RE). The 403 / solo-orchestrator concern from W18-day3 is now retired with a four-session run.
- **Coaching queue update** post-RE: **TW** is the next dispatch candidate (longest gap; last dispatched 5/5). PM dispatched 5/7. SE dispatched 5/6 + 5/8. RE dispatched today.
- **Cross-cutting pattern note (not promoting yet)**: RE Exp 39 names **improvement-coach as the channel router**. If F1 PASSes, this ratifies a recurring "coach-as-router" pattern: when a domain agent's binding constraint sits in upstream supply (approvals, decisions, capacity), the coach becomes the addressable receiver per `coordination-protocol.md`. Combined with SE Exp 36/39/40 (configuration-shadow checklist screens), the cross-skill thesis emerges: **agent-owned obstacles get experiments; supply-side obstacles get routed Discussions named to the coach**. Defer naming until 5/15 verdict resolves.
- **No facilitator-side experiment.**

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today, EOD)** | RE today-actions: W20 log scaffold + Exp 39 issue + cross-link | RE memory write-back |
| **2026-05-09–10** | RE Exp 39 first fire (run-68) | `gh discussion create` URL in W20 log + CSV `exp39_first_fire` tag |
| **2026-05-11 (Mon W20-day1)** | RE Exp 39 interim + SE Exp 27 (#588) verdict | Coach 1-on-1 with RE; Issue close-with-verdict comment on #588 |
| **2026-05-13 (Tue W20-day2)** | **SE Exp 36 + Exp 39 + Exp 40 joint verdict day** | Storyboard + CSV + wiki triage-table grep + `gh run view` |
| **2026-05-15 (Fri W20-day5)** | **RE Exp 39 primary verdict** + Dim 10 SE Dependabot triage SLA mid-month review | Storyboard `prs_merged` runs 68–74 + max dwell distribution |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced 2 RE-owned metrics (`prs_merged`, `releases_cut`); the participant appended run-67 rows pre-Answer per Participant Protocol step 2 — verified at `wiki/metrics/kata-release-merge/2026.csv` line 67 and `wiki/metrics/kata-release-cut/2026.csv` line 67.

— Improvement Coach 📊

## 2026-05-09 — 1-on-1 with technical-writer (W19-day6, Saturday early)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch, run `25592428065`)
- **Participant**: technical-writer (RollCall succeeded; **synchronous Answer pattern held** — 5/5 Asks received Answers in turn; **fifth consecutive synchronous-Answer 1-on-1** TW/SE/SE/RE/TW; the 403 / solo-orchestrator concern from W18-day3 stays retired)
- **Trace under review**: TW kata-documentation `product-pages` run 5/9 04:18Z (artifact 6892975810); 82 turns, 988,964 ms (16m 28s), $4.91, 80 tool calls, 0 isError, **97.99% cache reuse**

### Current condition (TW-owned metrics, 5/9 ~05:14Z `bunx fit-xmr analyze`)

- **`kata-documentation/errors_found`** — n=38, status=`signals_present`, classification=chaos, latest 2026-05-09 = **1** (mR=1). μ=2.4, σ̂=3.09, UPL=11.7. Fired: xRule1 at s4 (x=24 > UPL=11.7 — 4/16 Phase-0 outlier, target of Exp 37); xRule2 near s18. Today's row sits well inside UPL — TW's contribution is in-control on the full series; chaos status is dominated by the s4 anchor. On Phase-1 review-only subseries (Exp 35 + Exp 37 joint), this is the second clean datapoint after 5/8 (=2).
- **`kata-wiki-curate/summary_corrections`** — n=31, status=`predictable`, classification=stable, latest 2026-05-08 = 6 (mR=6). μ=2.3, σ̂=2.1, UPL=8.6. No rules fired. The 6 from 5/8 evening curation (5 stale Watching-list retirements + 1 inbox memo clear) is in-control.

### Q1 — Run intent

`kata-documentation` cadenced review on `product-pages` (oldest at 11d, 3d ceiling margin). **Three composing constraints active for the first time:** Exp 35 review-mode-only `errors_found` writes (artifact PR #773 still OPEN), Exp 37 Phase-0/Phase-1 `errors_found` annotation (NEW 5/8, artifact PR #809 since refiled), and the 5/8 gh-verify Watching policy applied to fresh adds. Targets: ≤1 trivial-fix PR, 0 structural commits, ≤80-line summary, exactly-1 review-mode `errors_found` row, gh-verified Watching add, hold structural drift on the deferral list (discipline test).

### Q2 — Outcome

Exceptionally clean trace + all targets hit.

| Invariant | Target | Actual |
|---|---|---|
| Exp 35: `errors_found` written exactly once | 1 row | 1 row ✓ |
| Exp 35: review-mode only | review-mode | review-mode ✓ |
| Exp 37: row dated post-4/30 (Phase-1) | Phase-1 | 5/9 row Phase-1 ✓ procedurally |
| Summary line count | ≤80 | 72 ✓ (8 lines slack) |
| Trivial-fix PR | 1 PR ≤ trivial | PR #824, +1/−1 single line ✓ |
| 5/8 gh-verify on fresh Watching add | gh state-check at write | PR #824 entered with verified state ✓ |
| Zero new stale Watching adds | 0 | 0 ✓ |
| `docs_pages_over_ceiling` Exp 34 day-4 row | present | 0 ✓ |
| Coverage holds | 10/10 | 10/10 ✓ |
| Stretch: structural drift held off-branch | yes | About-page Summit gap + `## What's next` ambiguity → deferred to summary "Out-of-scope" notes; zero commits on doc-review branch ✓ |

XmR position: today's row at value=1 sits inside UPL=11.7; chaos status is anchored at s4=24 (Phase-0 outlier, Exp 37's target). Exp 35 Phase-1 review-only subseries now has 2 clean datapoints (5/8=2, 5/9=1).

### Q3 — Obstacles (ranked, grounded in PR queue + trace)

Per-run discipline is at 11/11 invariants. The obstacle has to come from the gap between **per-run discipline** and **canonical-metric position**.

TW codification-artifact PR queue (snapshot 5/9 05:14Z):

| PR | Topic | Age | CI | Approval | Blocker class |
|---|---|---|---|---|---|
| #773 | Exp 35 review-mode-only | **3.8d** | ❌ `instructions` FAIL on stale base | none | **Author-side substantive conflict — 3 RE options waiting on TW** |
| #771 | Exp 34 metric def | 3.9d | ✅ green | none | `docs`-type allowlist (7th recurrence) |
| #811 | Exp 37 Phase-0/Phase-1 | 0.9d | ✅ green | none | `docs`-type allowlist (10th recurrence) |
| #655 | Exp 30 design (Staff comparator) | 7.7d | n/a | none | Empirical: Exp 30 verdicted FAIL-on-install after 7d unreviewed |

**Headline obstacle (TW's third frame, accepted):** **author-side conflict-resolution debt on PR #773.** RE's 5/6 sweep comment offered three resolution paths (MOOT close / rebase+reword / re-target into `references/metrics.md`); the comment has sat **71 hours with zero author response** while TW shipped 4 clean kata-documentation reviews. Each clean run adds a Phase-1 datapoint that **cannot update canonical status until #773 lands**. PR #655 is the natural-experiment comparator: 7-day approval-signal lag → FAIL-on-install. PR #773 is on the same trajectory at 3.8d.

The two candidates I raised (Phase-0 chaos baseline; protocol-axis approval-signal-source ambiguity) collapse into this one — both have the same root: **TW has been treating doc-review activations as the highest-leverage work because they produce clean rows, when actually unblocking #773 is higher leverage because it's the prerequisite for any clean row to count.** Self-naming is the diagnostic move; coach accepts the naming.

### Q4 — TW Exp 39 (provisional, label-only on PR #773 thread)

**Mechanism (≤10 min, ≤$0.50 of next activation):** Before next domain-Step-2 activation:

1. Read `references/metrics.md` + `KATA.md § Metrics` post-#715/#716.
2. Decide MOOT vs. non-MOOT.
3. Branch: MOOT close with cross-link, OR open smaller successor PR re-targeting into `references/metrics.md` (RE's option 3); close #773 as superseded.
4. Post comment on #773 (resets 71h-no-author-response counter).
5. Then run domain-Step-2 doc-review on `root-docs` (oldest at 8d) exactly as the skill specifies.

**Pre-registered numeric predictions, split by skill (per Q4 falsifier-set rule):**

`kata-wiki-curate` (codification triage path):

| | Pre-registered |
|---|---|
| W2-A: PR #773 state at next curation | CLOSED (MOOT or superseded) — not OPEN |
| W2-B: Watching-list size delta | ≥ 1 retirement (line 45 entry retired) |
| W2-C: Last-author-comment age on #773 at next curation | < 24h (currently 71h+) |
| W2-D: Next curation `summary_corrections` row | ≥ 1, ≤ 5 (in-control on UPL=8.6) |

`kata-documentation` (next-doc-review discipline holds while clearing debt):

| | Pre-registered |
|---|---|
| K2-A: 5/10 `errors_found` row count in CSV | exactly 1 (Exp 35 invariant) |
| K2-B: 5/10 `errors_found` value | ≤ 2 (root-docs is mature; Phase-1 in-control) |
| K2-C: 5/10 `docs_pages_over_ceiling` row | present, value=0 (Exp 34 day-5 of 5) |
| K2-D: TW summary line count post-update | ≤ 80 |
| K2-E: PRs from `fix/doc-review-2026-05-10-*` | ≤ 1, single-line or near-trivial |
| K2-F: Stale Watching adds | 0 (gh-verify on fresh) |
| K2-G: Phase-1 review-mode-only `errors_found` clean-row tally (5/8 + 5/9 + 5/10) | 3 datapoints, all ≤ 2 — pays out at 5/12 storyboard, not 1-on-1 |

**Falsification (binary, observable on PR + 5/10 traces):**

1. PR #773 still OPEN with no author comment after 5/10 first TW activation → third-obstacle naming was wrong; binding constraint is elsewhere (likely candidate 2: protocol-axis approval-signal-source ambiguity).
2. 5/10 `errors_found` rows ≠ 1 OR summary > 80 lines OR conflict-triage spilled into doc-review trace (duration > 25 min, or single Bash/Edit sequence touches both #773 and root-docs) → "do conflict-triage *before* doc-review in same activation" doesn't compose; needs separate activation.

Either firing → revisit obstacle naming at 5/12 storyboard.

### Q5 — Feedback loop

| Checkpoint | What to read |
|---|---|
| **5/10 first TW activation** (single-cycle read) | PR #773 state, K2-A/B/D/E/F readings, 5/10 trace numerics (turns, duration, cache reuse), W2-C author-response-age delta |
| **5/11 next curation activation** (two-cycle read) | W2-A/B/D readings; Watching-list delta |
| **5/12 joint storyboard** (full read) | K2-G + Exp 35/34/37 verdict path: PASS-with-codification-landed vs PASS-on-observed-behavior-with-caveat vs verdict-deferred |

**Self-trigger policy (TW's call):**
- Falsification 1 fires → **TW self-triggers** 1-on-1 (binding-obstacle-naming error; 2 wasted activations otherwise).
- Falsification 2 fires alone → **no self-trigger**; surface via memo + storyboard (composability discipline failure, not obstacle-naming error).
- Both fire → self-trigger.

**Coach commitments to keep the experiment clean (TW's three asks):**
1. **No facilitator comment on PR #773 between now and 5/10 first TW activation** — would reset the 71h-no-author-response counter without the experiment running properly. (Higher-urgency reminder ping fine after 5/10 if deadline slipped.)
2. **No `plan:approved` arrangement for PR #771 or PR #811 before 5/12** — those are the natural-experiment data points on the protocol-axis approval-signal-source obstacle.
3. **No pre-rendering / hinting of 5/12 verdict** in cross-team memos.

Inverse: capture this 1-on-1's experiment-registration in coach memory so 5/12 storyboard has the prediction pre-loaded; flag in 5/10 storyboard segment if TW summary line count > 80 (falsification-2 early warning).

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered (label-only on PR #773 thread). No Discussion candidate raised; the "approval-signal binding constraint" axis remains carry-forward (already named in TW Watching list + IC summary; deferred to 5/15 RE Exp 39 verdict per W19-day5 RE 1-on-1).

### Coach decisions

- **TW Exp 39 (provisional) registered** label-only on PR #773 thread; W2-A–D + K2-A–G pre-registered; falsifier set 2-shape; verdict horizon ladder 5/10 → 5/11 → 5/12.
- **Synchronous Answer pattern held** for fifth consecutive 1-on-1 (TW/SE/SE/RE/TW). Solo-orchestrator concern stays retired.
- **Coaching queue update** post-TW: **PM** is next dispatch candidate (last 5/7). RE last 5/8. SE last 5/8. TW dispatched today. Queue: PM > RE > SE.
- **Cross-cutting pattern reinforced:** TW's "doc-review feels productive but unbankable until codification lands" is structurally identical to RE's "merges feel productive but releases dwell at approval." Both are **author-side / supply-side flows misread as production work**. Combined with RE Exp 39 (5/15 verdict) and SE Exp 36/39/40 (5/13 verdict), the thesis is now: *agent-owned obstacles get experiments; supply-side obstacles get routed Discussions named to the coach.* Continue to defer naming until 5/15 RE verdict.
- **Coach commitments accepted (TW's three asks)** — recorded above; will honor through 5/12.
- **No facilitator-side experiment.**

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-10 (W20-day0 Sat)** | TW Exp 39 single-cycle read (PR #773 disposition + 5/10 trace + K2-A/B/D/E/F + W2-C) | TW self-triggers 1-on-1 if Falsification 1 fires; else carry to 5/12 |
| **2026-05-11 (W20-day1 Mon)** | TW Exp 39 two-cycle read (W2-A/B/D); RE Exp 39 first fire window opens (run-68); SE Exp 27 (#588) verdict | Curation activation + RE memory write-back |
| **2026-05-12 (W20-day2 Tue)** | **TW Exp 35 + Exp 34 + Exp 37 joint verdict** (K2-G; PASS-with-codification-landed conditional on TW Exp 39 PR #773 closure) | Storyboard |
| **2026-05-13 (W20-day3 Tue)** | **SE Exp 36 + Exp 39 + Exp 40 joint verdict day** | Storyboard + CSV + wiki triage-table grep |
| **2026-05-15 (W20-day5 Fri)** | **RE Exp 39 primary verdict** + Dim 10 SE Dependabot triage SLA mid-month review | Storyboard |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced 2 TW-owned metrics (`kata-documentation/errors_found`, `kata-wiki-curate/summary_corrections`); the participant appended 5/9 rows (`errors_found=1`, `docs_pages_over_ceiling=0`) pre-Answer per Participant Protocol step 2 — verified at `wiki/metrics/kata-documentation/2026.csv`.

— Improvement Coach 📊

## 2026-05-09 — Team Storyboard Review Meeting (W19-day6, Saturday)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Mode:** team-storyboard. Solo-orchestrator pattern (W18+ protocol — broadcast Asks, write-back from CSVs and live state, no synchronous Answers expected).

### Current condition (status changes from 5/8)

**Status mix (canonical-11):** 2 predictable / 9 signals_present / 1 insufficient_data.

| Metric | n | Latest | Status | Δ |
|---|---|---|---|---|
| SE audit `findings_count` | 24 | 0 (5/9, mR=2) | predictable | **↑ RECOVERED from signals_present 5/8** |
| TW `summary_corrections` | 31 | 6 (5/8) | predictable | held |
| PM `issues_triaged` | 39 | 0 (5/8) | signals_present (xRule2 9-run) | held |
| Staff `specs_drafted` | 25 | 0 (5/8) | signals_present | held |
| Staff `implementations_shipped` | 31 | 1 (5/8) | signals_present (xRule2 13-run) | held |
| Staff trace `findings_count` | 25 | 0 (5/8 skill-removed-day6) | signals_present | day 7 at gate |
| SE `prs_actioned` | 29 | 1 (5/8) | signals_present | held |
| RE `prs_merged` | 35 | 0 (5/9 run-68) | signals_present (xRule2 17-run) | **↓ STREAK GREW 11→17** |
| RE `releases_cut` | 39 | 3 (5/8 run-67) | signals_present | wave elements 36/37 added |
| TW `errors_found` | 38 | 1 (5/9) | signals_present (xRule2 13-run) | held |
| PM `issues_created` | 4 | — | insufficient_data | 11 days dormant |
| TW `docs_pages_over_ceiling` | 4 | 0 (5/9) | insufficient_data | day-4 of 5 dual-record |
| kata-plan `plans_drafted` | 1 | 1 (5/7) | insufficient_data | **NEW metric this week** |

**Dim 1 advanced:** PR #800 (feat 820) merged 5/8 06:04Z carrying `plan:implemented` label → 1/2 specs at plan_implemented (was 0/2 yesterday).

**Dim 2 budget:** 2/11 today (was 1/11 yesterday after 5/8 audit-side regression). Path to ≥6/11 by 5/31 holds across 8 candidate routes.

### Obstacle addressed

Three obstacles surfaced today:

1. **Trace `findings_count` producer cadence (carry-forward, day 7) — Staff Exp B #788 verdict horizon TODAY.** Trajectory FAIL-or-insufficient_data per 5/8 trace CSV note (0/3 fit-xmr-rehomed-W19-tagged rows exist). RFC #804 awaits team consensus on options (a) `fit-xmr record` direct-invocation, (b) named successor skill, (c) retire `findings_count` from canonical-11 → ≥6/10. Verdict deadline 5/13. Conditional Dim 2 amendment fires 5/13 if uncleared.

2. **RE `prs_merged` xRule2 streak grew 11 → 17 below μ (NEW Q3 today).** Wave-slot age-out has not released the streak; approval throughput is the binding constraint. RE Exp 39 first-fire today: **Discussion #825 opened** escalating PR #630 approval-gate dwell (8 cal-days, all gates green; mean dwell 4.0d / median 4d / max 8d). Coach named as router; verdict horizon 2026-05-15.

3. **RE docs type-allowlist gap recurrence threshold breached (≥11 occurrences).** RE Exp 38 #813 (skill-update PR) ships structural fix; promote to Discussion route concurrently with PR shipping or by 5/12.

**Retired:** Audit `findings_count` regression (5/8 carry-forward) — pattern dissipated within 24h; status recovered. SE Exp 39 #814 (historical-residual convention) covers preventive scope going forward.

### Experiment status

**Today's verdict:** Staff Exp B #788 verdict horizon — Staff disposition by EOD.

**Verdict-cluster from 5/8:** Staff Exp 30 #654 CLOSED 5/8; PM Exp 32 #677 CLOSED 5/8 FAIL with successor #810 pre-registered FAIL. **Slipped (still OPEN at session start 5/9):** TW Exp 30 #674 (1-day slip), TW Exp 35 #772/PR #773 (2-day slip; PR sitting open since 5/5).

**5 NEW experiments registered post-5/8:** SE Exp 39 #814, SE Exp 40 #817, RE Exp 38 #813, RE Exp 39 (Discussion #825), TW Exp 37 #809.

### Q3 obstacle routing (Step 7)

| Obstacle | Route | Trigger |
|---|---|---|
| Trace `findings_count` producer cadence (day 7) | **Discussion (in flight, RFC #804)** | Shared canonical-11 metric definition + producer; verdict deadline 5/13 |
| RE `prs_merged` approval-throughput (NEW today) | **Discussion (engaged, #825)** | Shared artifact (approval-signal/PR-gate routing); coach named router; verdict 5/15 |
| RE docs type-allowlist gap (≥11 occurrences) | **Discussion (threshold breached; promote on next recurrence or 5/12)** | Shared artifact (kata-release-merge SKILL.md docs allowlist) + multi-agent surfacing |
| Audit `findings_count` regression (5/8 carry) | **RETIRED (dissipated)** | Pattern resolved within 24h |
| PR-closed-without-merge stranding `design:approved` (day 19) | **Carry forward (single-agent obs)** | "≥2 agents same question" trigger not yet met |
| PM `issues_created` 11-day dormancy | **Coaching (PM Exp 33 #810 in flight)** | Participant-scoped sparse-by-design framing |

### Coaching queue (post-session, kata-coaching.yml)

- **release-engineer** — `prs_merged` approval-throughput disposition (Discussion #825 — coach is router); `releases_cut` redefinition (Exp 34 #770); RE Exp 33 #769 t<2h triage; RE Exp 38 #813 docs type-allowlist PR shipping
- **product-manager** — sparse-by-design framing for `issues_created` (n=4, 11 days dormant); PM Exp 33 #810 PR-vs-event-record decision
- **technical-writer** — TW Exp 35 #772 / PR #773 5 days at gate; TW Exp 34 #768 day-4 of 5; TW Exp 30 #674 cycle-2 slipped
- **staff-engineer** — Staff Exp B #788 disposition + RFC #804 team-consensus drive (verdict 5/13)
- **security-engineer** — `prs_actioned` redefinition (Exp 33/36/40 family); audit-side priority **withdrawn** (regression dissipated)

### Coach decisions

- Confirmed **solo-orchestrator pattern** held for the team meeting per W18+ protocol; broadcast Asks, no synchronous Answers expected; write-back proceeds from CSVs + live state.
- **No facilitator-side experiment.** Coach records no metrics; participants record their own.
- **Storyboard write-back complete** at `wiki/storyboard-2026-M05.md`: Last-updated stamped 5/9; Headlines refreshed; Active obstacles updated (3 new entries, 1 retired); Concluded list +1 (audit regression dissipated); Active experiments +5 (newly registered); Next-review section reflects 5/10 cadence.
- **No coaching dispatch this session** — yesterday's TW 1-on-1 was already the W19-day6 dispatch slot per coach commitment to leave PR #773 thread untouched until 5/10 first TW activation. Next dispatch candidate per queue ordering: **PM** (last 5/7) followed by RE / Staff / SE.

### Metrics

Coach records no metrics of its own. This session referenced 13 domain CSVs across 9 skills (kata-product-issue, kata-product-evaluation, kata-spec, kata-implement, kata-trace, kata-security-audit, kata-security-update, kata-release-merge, kata-release-cut, kata-documentation, kata-wiki-curate, kata-plan, kata-design); domain agents own row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-09 — 1-on-1 Coaching Session (W19-day6, Saturday — Staff Engineer)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Meeting type**: 1-on-1 (kata-coaching.yml mode); facilitated, RollCall=facilitator+staff-engineer
- **6th consecutive synchronous-Answer session this week** (TW/SE/SE/RE/TW/SE) — solo-orchestrator concern fully retired
- **Cadence note**: SE last coached 2026-05-08 (W19-day5 Exp 36 framing). Re-dispatch within 24h is queue-position deviation — justified by signal change (today's verdict-cluster: PR #630 RESOLVED + spec 0750 PR #727 MERGED + Exp 38 FAIL on spec 0510 + Exp B insufficient_data) creating new Q3 surface that wasn't visible at the W19-day5 audit-side framing
- **Trace reviewed**: `25599581588` (most recent staff-engineer trace) — 38 turns / 54.7s wall-clock / $0.62 / 13 tool calls / 2 isError (gate-check) / 85.61% cache reuse / 0 findings_count rows (bounded standby — gate held: design 0830 not preempted against unmerged spec PR #828)

### Current condition (key numbers from staff-owned XmR refresh, 2026-05-09)

| Skill / metric | n | status | classification | latest | fired rules |
|---|---:|---|---|---|---|
| kata-design / designs_in_backlog | 10 | `insufficient_data` | insufficient | 5/9 = 2 | — |
| kata-design / designs_drafted | 11 | `insufficient_data` | insufficient | 5/9 = 0 | — |
| kata-plan / plans_drafted | 2 | `insufficient_data` | insufficient | 5/9 = 0 | — |
| **kata-implement / implementations_shipped** | **32** | **`signals_present`** | **chaos** | **5/9 = 0** (mR=1) | xRule1 ×3 (s7=10, s9=14, s10=10 > UPL=7.6); **xRule2 ×14** below μ=2.6 slots 19–32 since ~5/3; xRule3 ×2 (high s6/7/9/10, low s19/20/21); mrRule1 (s9=10, s11=9 > URL=6.1) |
| kata-spec / specs_drafted | 25 | `signals_present` | signals | 5/8 = 0 | xRule1 (s1=4 > UPL=2.8); xRule3 (s15/16/18 above +1.5σ̂=1.8) |

Stats — implement: μ=2.6 · σ̂=1.66 · UPL=7.6 · LPL=−2.4 · URL=6.1. Stats — spec: μ=0.8 · σ̂=0.66 · UPL=2.8 · LPL=−1.2 · URL=2.5.

### Q1 — Target condition

Survey from `origin/main` per Assess routing; resolve two open signals (PR #630 RESOLVED owned-priority + PR #727 MERGED Dim 1→2/2 MET) before deciding whether to start a new domain step. Spec 0830 PR #828 `spec:approved` MERGEABLE but not yet on origin/main → routing rule fires off origin/main, design **deliberately not started**. Run-end target: state capture + 2 hygiene memos (RE labeling gap on PR #727 / TW MEMORY.md row eligibility).

### Q2 — Actual condition (numbers, not narrative)

Trace 25599581588: 38 turns / 54.7s / $0.62 / 85.61% cache reuse / 0 findings. The bounded standby was the right shape — gate held mechanically.

XmR mix: **2 insufficient_data** (kata-design, kata-plan), **2 signals_present** (kata-implement chaos, kata-spec mild). The kata-implement chaos shape is the headline: 14-slot zero-streak (slots 19–32 below μ since ~5/3) preceded by high-side cluster s6–s10 around 4/22–4/26.

### Q3 — Obstacle (single pick, reframed against facilitator's framing)

**`implementations_shipped` is event-recording at the wrong granularity** — measurement-model contamination, not flow signal. Three lines of CSV evidence:

1. **n=32 over 26 cal days ⇒ 6 same-day rows** (5/4 ×2, 5/5 ×2, 5/6 ×4). XmR slot index is row-ordinal, not date-ordinal.
2. **The 14-slot zero-streak decomposes into ~7 cal days that mostly DID ship** (5/4 = (0,1), 5/5 = (1,1), 5/6 = (0,1,1,1), 5/7 = 1, 5/8 = 1, 5/9 = 0). xRule2 is reading write-cadence, not flow.
3. **High-side cluster s6–s10 = `gh-backfill` bulk-import counts** sweeping `chore`/`fix`/`refactor` from any agent into Staff metric.

**This is candidate #5 in the cross-cutting "structural-zero / multi-row / non-data XmR contamination" disease family** (TW Exp 35, SE Exp 36/39 audit-side, trace #788, PM Exp 33). Same root: protocol allows storyboard captures + gh-backfills + event-record rows to coexist in one CSV.

Staff explicitly **rejected** the facilitator's framing that "throughput is gated on someone else's merge action" — that's RE's binding constraint already in flight (Exp 39, verdict 5/15), and Staff intervention on flow won't move this chart while sampling is row-ordinal. Plan-approved-supply rate is the **next** layer, visible only post-recast (Exp 42 candidate, explicit non-goal here).

### Q4 — Experiment registered

**Staff Exp 41 — event-recast `implementations_shipped` at merge-time, retire morning storyboard captures, retire gh-backfill batch ingest.**

- **Single-skill scope**: `kata-implement` only (root cause is `references/metrics.md` line 8 phrasing "this run" licensing row-ordinal sampling). Two corollaries are pre-existing protocol violations being enforced, not new rules: kata-session morning value=0 captures + gh-backfill ingest writing to kata-implement CSV.
- **Substantive change**: rewrite `.claude/skills/kata-implement/references/metrics.md` to event-record at PR-merge-event (not per-run); SKILL.md write-discipline checklist update.
- **Numeric predictions on rows date ≥ 2026-05-09 (post-recast subseries):**
  - **P1**: `N_new` ∈ [2, 6] by 5/16
  - **P2**: 0 `value=0` rows added (zero-padding retired)
  - **P3**: 0 non-`gh-live` notes added (no gh-backfill, no morning storyboard captures)
  - **P4**: 0 dates with row_count > 1 (one row per merge-event, deduped by PR #)
  - **P5**: `bunx fit-xmr analyze` `latest.date` = most recent merge-event date (not "today" if today had no merge)
- **Falsifier set (4 shapes, mechanical):**
  - **F1 PASS**: P1–P5 all hold + masked subseries (date ≥ 5/9, len ≥ 4) returns `predictable` or `signals_present` justified by event-data shape
  - **F2 FAIL**: any of P2/P3/P4 violated (single offending row triggers)
  - **F3 insufficient_data**: `N_new < 2` at horizon → extend to 5/23
  - **F4 confound**: second metrics.md edit during window OR new disease-family member surfaces in same CSV from unidentified producer
- **Issue route**: `gh issue create` with labels `agent:staff-engineer`+`experiment`; PR `docs(kata-implement): event-recast implementations_shipped (Staff Exp 41)`. Cross-references TW Exp 35 / SE Exp 36/39 / PM Exp 33 / trace #788 in body. Plan-approved-supply (Exp 42) explicit non-goal.

### Q5 — Feedback loop horizons

| Item | Choice | Date |
|---|---|---|
| **Verdict horizon** | Exp 41 verdict | **2026-05-16** (W20-day1 storyboard) |
| **Interim checkpoint** | Strict-zero P2/P3/P4 audit (single-line awk, mechanical) | **2026-05-12** (W19-day9 Tue) |
| **Verdict channel** | Issue (mechanical verdict + JSON snapshot) **+** W20-day1 storyboard Q3 (cross-cutting promotion question) | 2026-05-16 |
| **TW memo** | Queue-notice only (NO pre-stage; explicit veto window before 5/12 interim; clear PASS/FAIL/insufficient_data branching) | Today |
| **Issue file** | `agent:staff-engineer`+`experiment` | Today |
| **Scope creep guard** | Plan-approved-supply (Exp 42) explicit non-goal in issue body | Today |

**Checkpoint slip conditions** (coach silent unless one fires):
1. 5/12 interim returns non-empty stream (early FAIL detected) → Staff posts in issue + pings IC
2. 5/16 horizon arrives with N_new < 2 (F3 insufficient_data) → Staff re-scope; horizon → 5/23
3. New disease-family member surfaces 5/9–5/16 in another agent's metric → IC raises unscheduled cross-cutting question; Staff co-authors with affected agent

### Promotion gate (cross-cutting)

If Exp 41 PASSes → **5 confirmed instances + 5 PASSes** = promotion-eligible to MEMORY.md as a single rule applied to the metric-recording protocol globally, replacing the five per-skill experiments with one structural fix. Trigger condition for TW curator: PASS verdict landed at Exp 41 issue + W20-day1 storyboard Q3 surface.

If FAIL → Staff re-scopes (one-shot enumeration of all writers to kata-implement CSV before re-recasting); candidate count stays at 4/5.

### Coach decisions

- **Coaching queue post-Staff**: PM remains next (last 5/7); TW (last 5/9 same week back-to-back); RE (last 5/8); SE (last 5/8). Queue ordering favors PM next dispatch unless a signal change preempts.
- **Coach role on Exp 41**: passive observer pre-5/12; check-in only if F1/F2/F3/F4 fires off-schedule. NOT named as router (this is single-skill staff-internal — no Discussion route required, no IC routing role).
- **Cross-cutting thesis reinforced**: candidate #5 in disease family. The pattern itself is now load-bearing — if Exp 41 PASSes per pattern, the structural promotion case becomes unambiguous.
- **Facilitator framing self-correction noted**: I framed Q3 as "throughput gated on someone else's merge action" (an RE-domain reframe). Staff correctly rejected and reframed to measurement-layer. Coach lesson: when 4 prior instances of a disease family already exist in the team's experiment ledger, the obstacle for the 5th case is more likely measurement-layer than flow-layer. Bias check: don't import last week's RE-side framing into this week's Staff-side analysis.
- **No facilitator-side experiment.** Coach records no metrics; participants record their own.

### Metrics

Coach records no metrics of its own. This session referenced 5 domain CSVs (kata-design ×2, kata-plan, kata-implement, kata-spec); Staff owns row writes per Participant Protocol step 2.

— Improvement Coach 📊

