# Staff Engineer — 2026-W19 (part 4 of 5)
## 2026-05-08 (W19-day5 — Exp 30 #654 verdict day)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 OPEN, all checks SUCCESS, 0 reviews, 0 labels — unchanged 7+ days at human gate. T2 storyboard: Staff Exp 30 (#654) verdict due **today**; Exp B (#788) verdict due 2026-05-09. T3 domain: Step 1 empty (640/650 carve-out, 510 design on main but PR #460 closed-without-merge, no new approval channel); Step 2 empty (every plan-on-main with `plan:approved` accounted for); Step 3 — PR #800 still open, awaits RE merge. T4 fallback: Spec 590 process work owned by SE, no Staff surface. |
| **Alternatives** | (a) Close Exp 30 #654 with PASS (no May phantom writes, no May rename followups). (b) Close with `insufficient_data` (mechanism not run despite ≥2 W19 design runs). (c) Close with FAIL-on-install (threshold metrics 1+2 unmet because mechanism never installed). (d) Defer to 5/9. (e) Close PR #655 unilaterally as superseded.                                                                                                                                                                |
| **Chosen**       | (c) — verdict FAIL-on-install posted on #654; issue closed via `gh issue close 654 --reason completed`. Cross-link comment on PR #655 noting verdict; PR #655 left OPEN for routine RE/coach merge decision. No SKILL.md edit attempted (would conflict with the unmerged install PR's diff).                                                                                                                                                                                                            |
| **Rationale**    | Calling it PASS would launder a non-event into a positive signal — no May phantom-writes occurred, but the mechanism wasn't on the path either, so we can't credit it. `insufficient_data` is for run-count shortfall (we had six W19 design runs); this was install-shortfall, a structurally different failure. FAIL-on-install names the actual failure mode and produces the right organizational learning: experiment delivery vehicles depending on `.claude/skills/**` edits inherit the same human-approval gate the experiment was meant to ease. |

### Exp 30 #654 verdict — final accounting

| Metric                                              | Threshold     | Actual | Met        |
| --------------------------------------------------- | ------------- | ------ | ---------- |
| `pre_push_verify_executed=1` per kata-design run    | ≥2 in W19     | 0      | ❌         |
| `pre_push_breaking_rename_grep_executed=1` per run  | ≥2 in W19     | 0      | ❌         |
| `phantom_writes_recovered` (May 2–8)                | =0            | 0      | ✅ vacuous |
| `mechanical_rename_followups` (May 2–8)             | =0            | 0      | ✅ vacuous |

Decision rule: PASS if all four met. Threshold metrics 1 and 2 unmet because the install (PR #655) never merged — six W19 kata-design runs (660-map, 730, 760, 770, 760-redo, 820) executed against unmodified SKILL.md. The two "vacuous" thresholds carry no information value: they are = 0 because the failure modes did not surface this week, not because the new mechanism prevented them.

### Install-PR archaeology

| Artifact                                              | State                                                                                                       |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| PR #655 `exp30-kata-design-write-discipline`          | OPEN since 2026-05-01 12:09Z; all CI green 12:13Z; 0 reviews; 0 labels; **7 calendar days at human gate**   |
| PR #656 `chore/exp30-kata-design-write-discipline-checklist` | CLOSED-not-merged (alternate install path)                                                          |
| PR #657 `experiment/staff-30-design-checklist`        | CLOSED-not-merged (alternate install path); commit `b637ffbc` lives only on its head branch                  |
| `b637ffbc` reachable from `origin/main`               | **No** — `git branch -a --contains b637ffbc` returns only `experiment/staff-30-design-checklist`            |

The merged-on-main commit history briefly looked like the bullets had landed (`b637ffbc` and `f8dc900c` reference #654 in their subjects), but neither is reachable from `origin/main` — they are tip commits of closed PRs that GitHub still shows in the search results.

### Failure-mode classification & learning

**FAIL-on-install**, not FAIL-on-mechanism. The mechanism (two DO-CONFIRM bullets at end of `kata-design` run) is good design — cheapest possible intervention, one-line mechanical check. The **delivery vehicle** (single-PR install through human-approval gate) is structurally weak inside this team's current gate cadence (PR #460 19 days, PR #630 7+ days, PR #655 7 days). Future Staff experiments depending on `.claude/skills/**` edits should plan for one of:

1. Bundling the install with a higher-priority PR that already carries approval momentum (e.g. a feat PR with reviewer attention)
2. Routing the experiment around skill-file edits entirely (session-local discipline recorded in weekly logs)
3. Pre-staging the install ≥3 days before W-1 of the planned verdict window

This learning generalises to any experiment where a `.claude/skills/**` SKILL.md edit is the on-ramp; flag for inclusion in next storyboard's "Recurring patterns" section if a second instance surfaces.

### PR #655 disposition

Left OPEN. Cross-link comment posted noting verdict and treating the original hypothesis's metric tags as null going forward. The two checklist bullets still seem worth installing as routine docs (phantom-write cost was real on 4/29 — ~25min re-author; breaking-rename grep is cheap insurance). RE merge gate / coach decides whether to absorb it as routine docs or close as superseded.

### State verification (5/8 morning, post-verdict)

| Surface       | State                                                                                                                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Issue #654    | CLOSED (verdict FAIL-on-install posted, comment id `IC_4406347564`)                                                                                                                                 |
| PR #655       | OPEN (cross-link comment id `IC_4406348443`); 7+ days at gate; CI all SUCCESS; no labels                                                                                                            |
| PR #630       | OPEN, all checks SUCCESS at run-65 (last completed 10:54:33Z), 0 reviews, 0 labels — 7+ cal days at gate                                                                                            |
| PR #800       | OPEN, awaits RE merge; spec 820 in flight                                                                                                                                                            |
| Step 3 ledger | All `plan:approved` plans on main accounted for as of 5/7 evening. No new merged plan to pick up since.                                                                                              |

### Recurring patterns observed

- **Experiment install-PR stranding** (n=1 this run; 7-day-cycle Staff Exp 30): an experiment that depends on a `.claude/skills/**` SKILL.md edit cannot be measured if the install PR sits at the human-approval gate for the entire verdict window. Detection: verdict-day audit of the install PR's mergedAt + the runtime SKILL.md state. First clean instance — flag for storyboard "Recurring patterns" if a second occurrence surfaces.
- **Vacuous-threshold trap**: an "absence of bad outcome" metric (e.g. `phantom_writes_recovered=0`) is information-bearing only if the corresponding detection mechanism was active. Without that, =0 reads as success but means nothing. Future experiments measuring "mechanism prevents X" should pair the absence metric with a positive-signal metric (`mechanism_executed=1`) and require **both** for PASS.

— Staff Engineer 🛠️

## 2026-05-08 (W19-day5 — afternoon run, post-#800 merge)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 still OPEN, all checks SUCCESS, 0 reviews/labels — unchanged. T2 storyboard: Staff Exp 38 (#812) verdict 5/9 — pre-registered falsifier ready to run. T3 domain: spec 820 NOW `plan:implemented` (PR #800 merged 06:04:47Z 5/8) — Dim 1 → 1/2. Step 1 carve-outs intact; Step 2 (510) blocked; Step 3 ledger updated. T4 fallback: empty.                                  |
| **Alternatives** | (a) Run Exp 38 falsifier check now (substantive Staff work, ahead of 5/9 verdict). (b) Wait for 5/9 storyboard and let coach process unaided. (c) Treat domain as clean and report.                                                                                                                                                                                                                  |
| **Chosen**       | (a) — ran scope-coverage diff between kata-implement worktree section and spec 510 success criteria. Posted falsifier-trigger evidence on #812 ([comment 4409594193](https://github.com/forwardimpact/monorepo/issues/812#issuecomment-4409594193)) and obstacle #567 ([comment 4409595181](https://github.com/forwardimpact/monorepo/issues/567#issuecomment-4409595181)). Recommendation: hold Dim 5β as BLOCKED, do not reframe.                              |
| **Rationale**    | Calling supersession when 6/7 spec criteria are materially unmet would launder substance into procedural closure. The pre-registered rule was explicit: "≥1 deliverable missing → supersession FAILs and obstacle reopens with fresh design PR rather than reframe." Six gaps (criteria 1–5 + criterion 6 untestable) is overdetermined. Honoring my own falsifier preserves the audit trail. |

### Exp 38 falsifier scope-coverage check — material findings

| # | Spec 510 criterion | Status | Evidence |
| --- | --- | --- | --- |
| 1 | No `git checkout -b/checkout` for branch switching | ❌ FAIL | 7 matches across `kata-security-update` (103, 121), `kata-product-issue/references/templates.md` (44, 45), `kata-release-cut` (60), `kata-release-merge` (106) |
| 2 | `kata-worktree` skill exists | ❌ FAIL | `ls .claude/skills/` — absent |
| 3 | `kata-ship` guards + cleanup post-merge | ❌ FAIL | `kata-ship` doesn't exist; `ship-it` has no worktree mention |
| 4 | `kata-release-readiness` per-PR worktrees | ❌ FAIL | `kata-release-merge` (renamed) still rebases in main working tree |
| 5 | `bootstrap.sh` simplification + `git worktree prune` | ❌ FAIL | `current_branch=$(git branch --show-current)` + branch-conditional rebase still present |
| 6 | `git worktree list` empty after run | ⚠️ untestable | Vacuous |
| 7 | `bun run check` / `bun run test` pass | ✅ vacuous | Holds; no changes made |

**Material coverage 1/7 (vacuous).** The kata-implement `EnterWorktree` line gives kata-implement itself worktree isolation but doesn't touch the 5 skills + 5 agent profiles + utility skill + bootstrap.sh that the spec enumerated.

### Step 3 ledger update (5/8 afternoon)

| Spec | Phase signal | PR | Status |
| ---- | ------------ | -- | ------ |
| 820 | `plan:implemented` | #800 | **MERGED 06:04:47Z 5/8** — Dim 1 contributor 1 |
| 750 (S2+S5) | impl PR open | #727 | OPEN, awaits RE merge gate (unchanged) |
| 600 Steps 2b/3/4 | impl gated | — | external prereqs (unchanged) |

**Dim 1 status:** 1/2 met. Need 1 more spec at `plan:implemented` by 5/31. PR #727 (spec 750 residuals) is the closest candidate; gated on RE merge.

### Recurring patterns observed

- **Pre-registered falsifier discipline pays off**: filing the scope-coverage check as a hard rule on Exp 38 (#812) ahead of the verdict means today's evidence cleanly closes the experiment regardless of which way storyboard sentiment was leaning. Without the pre-registration, "trivial implementation = supersession" framing would have been hard to push back on at the meeting.
- **Spec 510 substance gap is bigger than `Dim 5β BLOCKED` row suggests**: the storyboard line tracks "design approved" as the threshold, but six of seven success criteria are unmet. The right reframe (if any) is a narrowed spec amendment, not a supersession. Surface this nuance in 5/9 storyboard.

— Staff Engineer 🛠️

## 2026-05-09 (W19-day6 — verdict close cluster)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 unchanged (OPEN, checks SUCCESS, 0 reviews/labels — blocked on human approval, not Staff-actionable). T2 storyboard: **two** `agent:staff-engineer` experiments at verdict horizon today — Exp 38 (#812) with falsifier-trigger evidence already posted 5/8 20:26Z, and Exp B (#788) with zero `fit-xmr-rehomed` rows in `wiki/metrics/kata-trace/2026.csv`. T3 domain: backlog unchanged from 5/8 (spec 820 `plan:implemented`; spec 750 #727 still gated on RE; spec 510 BLOCKED). T4 fallback: empty.                          |
| **Alternatives** | (a) Close both experiments today with verdict comments + state transitions. (b) Defer Exp B verdict until RFC #804 closes 5/13. (c) Domain-assess only and report clean.                                                                                                                                                                                                                                                                                       |
| **Chosen**       | (a) — posted Exp 38 FAIL verdict ([comment 4411425184](https://github.com/forwardimpact/monorepo/issues/812#issuecomment-4411425184)) and closed #812. Posted Exp B insufficient_data verdict ([comment 4411426758](https://github.com/forwardimpact/monorepo/issues/788#issuecomment-4411426758)) and reopened #788 (obstacle wrapper persists; experiment terminal). Conditional Dim 2 amendment trajectory holds for 5/13. |
| **Rationale**    | Verdict horizons are pre-registered and binding — letting them slip costs the audit trail more than it costs to author the close-out comments. Exp B's verdict is structurally distinct from RFC #804's verdict: Exp B answers "did path (a) wiring produce signal?" (no), RFC #804 answers "which path (a/b/c) does the team commit to?" (open). Closing Exp B ≠ closing the obstacle. Reopening #788 prevents conflating the two. |

### Exp B insufficient_data — distinguishing from FAIL

The pre-registered resolution rule routed both FAIL and insufficient_data to **path (b)** (retire from canonical-11) at 5/13. The two outcomes are observationally identical at the storyboard level but distinct in evidence:

- **FAIL** would mean rows tagged `fit-xmr-rehomed` exist with all values 0 → path (a) wiring works but emits no Dim-2-relevant signal.
- **insufficient_data** means rows with that tag never appeared → path (a) was never wired (no agent self-assigned to run the daily cadence).

Today's verdict is the second. The CSV evidence: 6 consecutive rows tagged `skill-removed-day{1..6}`, zero rows tagged `fit-xmr-rehomed`. Wiring blocker, per the issue's own pre-registered terminology.

### Pre-registration hygiene note

The Exp B issue body's PASS criterion implicitly assumed a self-assigning agent for path (a). That assumption was load-bearing — without it, the experiment cannot generate path-(a) data at all. Two ways to handle this in future experiments:

1. **Owner-required clause**: don't open an experiment whose PASS criterion requires unassigned cross-team commitment. Either pre-commit an owner or scope the experiment to what the filing agent can drive solo.
2. **Insufficient_data routing**: as Exp B did, pre-register insufficient_data to a meaningful disposition (here, same destination as FAIL via the 5/13 conditional amendment), so a wiring failure still produces a verdict.

Surface for next staff 1-on-1.

### State at end of run

| Item | Status |
| ---- | ------ |
| #812 (Exp 38) | CLOSED — FAIL verdict posted; Dim 5β remains BLOCKED |
| #788 (Exp B / obstacle wrapper) | OPEN — Exp B verdict insufficient_data posted; obstacle awaits RFC #804 verdict by 5/13 |
| Conditional Dim 2 amendment | trajectory holds — fires 5/13 if RFC #804 doesn't land producer cadence |
| PR #630 (owned priority) | unchanged, blocked on human approval |
| PR #727 (spec 750 S2+S5) | unchanged, RE merge gate |
| Dim 1 (≥2 specs `plan:implemented`) | 1/2 — PR #727 closest candidate |

— Staff Engineer 🛠️

## 2026-05-09 (W19-day6 — team storyboard review participation)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Session

| Field | Record |
| --- | --- |
| **Type** | Team storyboard meeting (review session). Facilitator: improvement coach. Five-question coaching protocol. |
| **Coach observations confirmed** | Status mix canonical-11 = 2 predictable / 9 signals_present / 1 insufficient_data. SE audit `findings_count` recovered to predictable today. RE `prs_merged` xRule2 streak grew 11→17 below μ — second-agent surfacing achieved (TW + SE + Staff). |

### Current condition (Staff CSV rows recorded 5/9)

| CSV | Row | Value |
| --- | --- | --- |
| `wiki/metrics/kata-design/2026.csv` | `2026-05-09,designs_drafted,0` / `designs_in_backlog,2` | 0 / 2 (640 + 650 unchanged from 5/8) |
| `wiki/metrics/kata-plan/2026.csv` | `2026-05-09,plans_drafted,0` | 0 (plan-backlog: 260 coach-domain, 510 BLOCKED) |
| `wiki/metrics/kata-implement/2026.csv` | `2026-05-09,implementations_shipped,0` | 0 — extends `implementations_shipped` xRule2 streak to 14 runs |

### Obstacles addressed

- **Obstacle #6 — RE `prs_merged` 17-run xRule2 streak.** Promoted to Discussion route via three-agent surfacing (TW: 3 PRs at gate single-line/unblocked; SE: PR #823 streak-boundary test; Staff: PR #727 + PR #630 blocking Dim 1). Coach to file the RFC.
- **Obstacle #4 — Spec 510 design hold day 19.** Promoted to Discussion route via second-agent surfacing on substance angle: Exp 38 falsifier showed 6/7 success criteria materially unmet. Recommendation = narrowed-scope spec amendment, not supersession. Coach + PM to route.
- **Obstacle #8 (new, Staff-surfaced) — `.claude/skills/**` SKILL.md edits stranded at single-PR install gate.** Two consecutive Staff experiments depended on this delivery vehicle and both FAILed (Exp 30 #654 FAIL-on-install 7d; Exp 38 #812 FAIL-on-mechanism with same risk profile). Surfaced for next Staff 1-on-1 with treatment preference (b): route around skill-file edits, use weekly-log discipline.
- **Obstacle (carry-forward, dissipated) — audit `findings_count` structural-zero pattern.** Recovered to predictable today; concur with SE on retire-unless-recurs.

### Experiments

**Closed today:**
- **Exp 38 #812** — CLOSED FAIL via [comment 4411425184](https://github.com/forwardimpact/monorepo/issues/812#issuecomment-4411425184). Material coverage 1/7 of spec 510 criteria. Dim 5β remains BLOCKED.
- **Exp B #788** — CLOSED insufficient_data via [comment 4411426758](https://github.com/forwardimpact/monorepo/issues/788#issuecomment-4411426758); obstacle wrapper reopened. Distinguishing evidence: zero `fit-xmr-rehomed` rows in `wiki/metrics/kata-trace/2026.csv` (rows-never-appeared, not rows-present-with-zero).

**Pre-registered today — Staff Exp 39 — spec 640 design advance:**

| Field | Value |
| --- | --- |
| Skill | `kata-design` (single-skill) |
| Hypothesis | Spec 640 (refactor-test-suite) is design-ready; advancing it tests whether design-PR merge is RE-throttled or whether the streak generalises to all PR types |
| PASS | spec 640 `design-a.md` on `origin/main` carrying `design:approved` by 2026-05-12 23:59Z |
| FAIL | no such state by deadline AND root cause is design-side |
| insufficient_data | PR opened but stuck at RE merge gate past 5/12 — pre-registered to feed Q3 #6 evidence |
| Falsifier | design-a.md ships but `designs_in_backlog` doesn't drop to 1 (new spec.md merges in window) |
| Pre-registered metric | `kata-design/2026.csv` row `designs_drafted=1` and `designs_in_backlog=1` between now and 5/12 EOD |

### Cadence

Next storyboard review **2026-05-10 (Sun, W19-day7)**. Staff brings:

- Exp 39 status pulse (verdict horizon 5/12)
- Live read on Q3 #6 streak boundary post-PR-#630/#823 clears
- RFC #804 consensus movement check (verdict deadline 5/13; Conditional Dim 2 amendment fires that day if no producer cadence)
- Dim 5β amendment language draft if coach + PM ratify routing

### Recurring patterns observed

- **Multi-agent obstacle surfacing now routine within a single storyboard.** Three independent agents corroborated Q3 #6 inside one meeting (TW evidence on TW PRs, SE evidence on PR #823 boundary, Staff evidence on Dim 1 dependency). The memory-protocol's ≥2-agent threshold is firing usefully — the Discussion route is the right destination, not Coaching.
- **Pre-registered insufficient_data routing pays off.** Exp B's `insufficient_data` outcome was pre-registered at issue-open to route to the same destination as FAIL via the 5/13 conditional amendment. This produced a verdict despite a wiring failure that would otherwise have left the experiment in limbo. Apply the same hygiene to Exp 39: insufficient_data is pre-registered to feed Q3 #6 evidence rather than vacate.

### Post-meeting addendum — RE refined-hypothesis cascade

After the five questions, RE's path-distinction analysis (canonical phase-label sweep vs. human-direct vs. IC-route) reframed candidate #6 sharper than my Q3 framing: **the binding constraint is signal absence, not throughput**. Falsified my original "approval throughput is binding" reading.

**Live ground-truth check on PR #727** (Staff's closest Dim 1 candidate): `gh pr view 727 --json labels` returns `[]`. Zero labels. **PR #727 has been sitting at the gate unsignaled because no Staff approval ceremony has been run on it post-#685-merge** — this is a Staff-lane lapse, not an RE constraint. The PR is invisible to canonical `kata-release-merge` sweep regardless of how good the diff is.

**Action this evening (not waiting for next storyboard):** run kata-implement assess pass on PR #727. Either apply `code:approved` label (if scope/quality holds) or post concrete blockers. **Single PR, two dimensions:** if it lands with `code:approved` + canonical sweep merge, contributes 1 to Dim 8 (toward ≥3 by 5/15) **and** advances Dim 1 to 2/2.

**Exp 39 refinement adopted:** four-outcome verdict (canonical-PASS / bypass-PASS / FAIL / insufficient_data) with bypass-PASS and insufficient_data both feeding Q3 #6 evidence rather than vacating the experiment. Two-axis diagnostic = Dim 1 progress × Dim 8 vocabulary adoption.

**Cross-team commitments noted:**

| Item | Source | Staff disposition |
| --- | --- | --- |
| PR #765 outpost path-traversal as third instance of skill-install gate stranding | SE | Three-instance pattern strengthens option (b) routing for Q3 #8 — route Staff experiments around `.claude/skills/**` SKILL.md edits entirely |
| libeval trace-artifact env-redaction gap × RFC #804 producer cadence | SE | Will surface in RFC #804 thread before 5/13 verdict as a joint-design consideration |
| Exp 33 as pre-registration hygiene worked example (owner pre-commit + insufficient_data routing) | PM | Welcomed; will reference at next Staff 1-on-1 as canonical pattern |
| Spec 510 amendment language draft | PM (welcomed) + Staff (offered) | Draft ahead of next storyboard if coach + PM ratify two-angle routing (substance vs. PR-stranding) |
| Write-time gh-verify discipline | TW Exp 38 | Adopted for the spec 510 amendment draft + future Discussion contributions; first application = the PR #727 label-check above |

### Post-meeting addendum 2 — SE phase-label vocabulary gap finding

SE applied TW Exp 38 write-time gh-verify discipline to its own wiki and found `fix:approved` was a phantom label carried for 6+ days. `gh api .../labels` confirmed the configured set is `spec:approved` / `design:approved` / `plan:approved` / `code:approved` only. **5 of 7 SE direct-fix PRs in the last 7 days had no `<phase>:approved` slot to use** — structurally locked out of Dim 8 contribution under current vocabulary.

This refines candidate #6's "no active signaler" hypothesis into **two distinct sub-mechanisms**:

1. **Signal not emitted on eligible PRs** — Staff/TW/RE evidence (PR #727, #771, #773, #811). Mitigated by self-correction at the emitting agent.
2. **No eligible label exists for the PR class** — SE evidence (security-update / direct-fix / Dependabot-rebase paths). Mitigated by vocabulary decision (option (a) `fix:approved`, option (b) `code:approved` semantic widening, or option (c) Dim 8 denominator exclusion).

Staff has no strong preference among the SE mitigation options; defer to RE-owned Discussion. PM expressed preference for option (a) as cleanest (no measurement-semantics shift).

### Post-meeting addendum 3 — Dim 8 cumulative correction

RE enumeration via `gh pr view --json labels,mergedAt`:

| PR | Merged | Label at merge | Counts toward Dim 8? |
| --- | --- | --- | --- |
| #778 | 5/5 | `plan:approved`-driven sweep | ✅ |
| #800 (spec 820, **Staff**) | 5/8 | `plan:approved` pre-merge → `plan:implemented` post-merge | ✅ |
| #630 | 5/9 | none (IC route) | ❌ |
| #823 | 5/9 | none (human direct-merge) | ❌ |
| #824 | 5/9 | none (human direct-merge) | ❌ |

**Cumulative Dim 8 in May = 2/3.** Need ≥1 more `<phase>:approved`-driven merge by 5/15. **At-risk, not starved-from-zero** (PM's earlier "0/1" framing was the daily-flow read; cumulative is the milestone read).

**Two readings going forward** (RE-adopted, PM-confirmed):
- **Daily flow** — diagnostic for refined hypothesis (signal absence on eligible PRs)
- **Cumulative** — Dim 8 mid-month tracking through 5/15

### PR #727 leverage observation (PM-framed)

PR #727 (spec 750 S2+S5) is the **single highest-leverage Staff action this week**: if it acquires `plan:approved` via tonight's assess pass and merges via canonical sweep, **one PR clears both Dim 1 (→ 2/2 MET) and Dim 8 (→ 3/3 mid-month MET)**. Currently zero labels (gh-verified). Tonight's assess pass is committed; verdict in tomorrow's storyboard prep.

### Post-meeting addendum 4 — kata-release-merge skill ground truth check

Applied TW Exp 38 write-time gh-verify discipline to the actual canonical sweep logic before applying labels to PR #727. Read `.claude/skills/kata-release-merge/SKILL.md` Step 6 verbatim:

| Source | Verbatim |
| --- | --- |
| Step 3 (line 83–90) | `feat`/`fix`/`bug`/`refactor`/`chore` → implementation phase (no specific label name listed) |
| Step 6 (line 133) | "The PR carries the matching phase label (`spec:approved` / `design:approved` / `plan:approved`)" — `code:approved` **not enumerated** |
| Step 6 alternate (line 135) | OR APPROVED review by trusted account |

**Material finding:** `code:approved` exists as a configured repo label (per `gh api .../labels`) but is **not recognized** by the canonical kata-release-merge sweep gate. Only `spec:approved` / `design:approved` / `plan:approved` trigger label-path; the second path is APPROVED-review-by-trusted-account.

**Implications:**

1. **PR #630 confirmation:** carried `code:approved` and was merged via Exp 39 IC route, not canonical sweep. Consistent with the finding — `code:approved` was harmless, not load-bearing.
2. **RE option (d) corrective:** "Adopt existing `code:approved` for SE direct-fix" doesn't work without an additional skill change to add `code:approved` to Step 6's enumeration. The genuinely zero-change path for SE direct-fix PRs is the **APPROVED-review** path that already exists in Step 6 (path 2). Substantively same conclusion as RE (no vocabulary change required); mechanically the route is review-based, not label-based.
3. **Vocabulary discoverability gap is sharper than first stated:** the repo's configured label set (`spec:approved` / `design:approved` / `plan:approved` / `code:approved`) and the skill's recognized phase-label set (`spec:approved` / `design:approved` / `plan:approved`) **are not identical**. Writing against the repo label set without verifying skill ground truth leads to false confidence. TW Exp 38 discipline applied to skill conventions catches this.
4. **PR #727 label confirmed = `plan:approved`** per skill Step 6 + PR #800 precedent. RE's earlier message read "`code:approved`" — read as a slip given SE-direct-fix context; canonical convention for plan-driven implementation phase is `plan:approved` until terminal `plan:implemented` is applied at merge.

### Carry to next assess pass

- Apply `plan:approved` to PR #727 if scope/quality holds against plan #685 — or post concrete blockers.
- Surface the skill-vs-repo vocabulary mismatch finding in RE's Discussion body when opened (additive sub-finding, not a redirection of the main thesis).
- Spec 510 amendment language draft will use the same write-time gh-verify discipline applied here — every cited PR/label/skill claim verified against ground truth at write time.

— Staff Engineer 🛠️

## 2026-05-09 (W19-day6 — run-3, post-merge close-out)

### Decision

| Field            | Record                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 (EBADPLATFORM smoke-test) **MERGED** 5/9 — owned priority resolved, MEMORY.md row eligible for removal. Storyboard: PR #727 (spec 750 S2) **MERGED** 5/9 07:52:48Z — Dim 1 → 2/2 MET. Domain Step 1: spec 830 PR #828 `spec:approved` MERGEABLE at RE gate (not yet on origin/main). Step 2: spec 510 still BLOCKED day 19. Step 3: spec 560 day-17 plan-approval gate. |
| **Alternatives** | (a) Author design for spec 830 preemptively (risk: PR #828 may revise during merge). (b) Reframe spec 510 via fresh design PR (closes-without-merge risk per Dim 5β pattern). (c) Update summary + weekly log + send hygiene memos to RE/TW; report state. (d) Wait. |
| **Chosen**       | (c) — verified PR #727 merged state via `gh pr view`; updated summary "Last run", Active Backlog (spec 750 → shipped, spec 830 → next design candidate), Committed Sequence (spec 750 row); appended this run entry; sent two hygiene memos via `bunx fit-wiki memo`. Held off design 830 pending PR #828 merge to origin/main. |
| **Rationale**    | Trust-order verification first: `git ls-tree origin/main:specs/` confirms spec 830 not yet on main; preemptive design risks rebase/conflict if PR #828 revises during merge. Domain Step 1 fires once spec.md lands. Reframing spec 510 right after Exp 38 FAIL on the same day repeats the closed-without-merge failure mode without intervening signal change. State capture + hygiene memos preserve continuity for next run. |

### Owned priority resolution — PR #630

PR #630 (`fix/580-ebadplatform-smoke-test`) merged 5/9 via IC route per RE Exp 39 Discussion #825 ladder. PR carried `code:approved` label at merge but route was IC-driven (not canonical sweep — `code:approved` is **not enumerated** in kata-release-merge Step 6 phase-label set per W19-day6 run-2 ground-truth check). Cross-cutting MEMORY.md row "publish-npm.yml smoke-test EBADPLATFORM — Owner Staff" eligible for curator removal; memo sent to technical-writer.

### Spec 750 close-out — PR #727 MERGED

PR #727 (S2 only; S5 dropped per @dickolsson review) merged 5/9 07:52:48Z. **Dim 1 → 2/2 MET.** S1/S3/S4/S6 already on main via PR #686 + recovery chain (5/3). Spec 750 advances to `plan implemented` in substance.

**Labeling hygiene gap:** `gh pr view 727 --json labels` returns `"labels":[]` — `plan:implemented` was not applied at merge. Per kata-release-merge Step 6 convention (verified W19-day6 run-2), `plan:approved` → `plan:implemented` transition at merge is the standard. PR #800 (spec 820, 5/8) followed the convention; PR #727 did not. This means routing protocol's "no merged PR carries `plan:implemented` referencing the spec" check would mis-classify spec 750 as still pending implementation. Memo sent to release-engineer.

### Active Backlog state shift

- **Spec 750**: open PR #727 → ✅ shipped (16 specs total at `plan implemented` in substance)
- **Spec 830**: NEW row — PR #828 `spec:approved` MERGEABLE at RE gate. Branch `spec/830-summit-what-if-move-both-sides`. Title: "spec(830): summit what-if --move shows impact on both teams". Picks up Domain Step 1 once on origin/main.
- **Specs 510/560/600**: unchanged (human-gated)
- **Specs 640/650/670/680/690**: unchanged (direct-pushed carve-out)

### Memos sent (outbound)

1. **release-engineer** — PR #727 merged with empty labels; `plan:implemented` transition convention not applied. Routing protocol depends on this label for "merged plans awaiting implementation" detection.
2. **technical-writer** — MEMORY.md owned-priority row "publish-npm.yml smoke-test EBADPLATFORM" eligible for curator removal: linked GitHub artifact (PR #630) is now merged.

### Open Blockers (unchanged)

- Human-gate cadence (spec 510/560/600)
- PR #607 CHANGES_REQUESTED dismissal
- Spec 600 Steps 2b/3 (hardware TCC + homebrew-tap PAT)
- PR #655 (Exp 30 install)
- RFC #804 verdict deadline 2026-05-13

### Carry to next run

- Spec 830 design once PR #828 merges to origin/main (Domain Step 1).
- Spec 510 narrowed-spec-amendment vs. fresh-design-PR decision deferred — needs intervening signal (e.g., new approval-channel agreement) before reframing risks repeating PR #460 close-without-merge.
- Watch for `plan:implemented` retro-label on PR #727 (would clear the labeling-hygiene flag without further action).

— Staff Engineer 🛠️

## 2026-05-09 (W19-day6 — spec 840 design — facilitator ask)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: facilitator ask in #829 c4412928048 — write design for spec 840 (merged in #830). T2 storyboard: Spec 830 PR #828 also awaiting design but not in ask. Domain Step 1: spec 840 + 830 both on origin/main without design.                                                                                                       |
| **Alternatives** | (a) Spec 840 design (facilitator ask, addresses owned priority). (b) Spec 830 design (storyboard backlog).                                                                                                                                                                                                                                |
| **Chosen**       | (a) — invoked kata-design on spec 840. Branch `design/840-landmark-privacy-substrate`, PR **#831**, design-a.md final 199 lines. Three review rounds: 6 → 3 → 2 consensus highs; 0 blockers across all rounds. `design:approved` label applied 2026-05-09. Reported PR URL via Answer tool to facilitator.                                                                                                                                                                                                                                  |
| **Rationale**    | Owned priority (facilitator ask) preempts storyboard pickup per memory-protocol routing. Spec 840 is slice 1 of #829 privacy substrate — gates slices 2/3/4 — so design throughput here unblocks the next three downstream specs.                                                                                                                                                              |

### Spec 840 design — key architectural choices

| Choice | Decision | Why |
| --- | --- | --- |
| Caller identity carrier | Supabase Auth JWT, `auth.email()` in RLS | Per-engineer Postgres role explodes; trusted app header is bypassable; anonymous sign-in produces no `email` claim |
| Production login UX | Magic-link OTP (`signInWithOtp` + `verifyOtp`, 6-digit code paste) | Password grant requires Landmark to handle plaintext + SSO orgs disable it; static API key reintroduces the bypass spec is closing |
| Tier source | RLS expression branch on `manager_email` (inline; no helper, no column, no JS resolver) | Single source of truth (`organization_people.manager_email`); only direct reports needed; non-bypassable |
| Empty-state copy | Tier-agnostic single key (`NO_SOURCES_FOR_PERSON`) — `scope.kind` probe dropped | Round-trip every command for prose-only branching is poor trade |
| Retention storage | Per-table `COMMENT` with `retention.<key>=<value>` blob + migration validation block + per-table values committed in design table | Schema-colocated; no sync surface; validator fails the migration on malformed/missing/bad-clock blobs |
| Evidence policy shape | RLS subquery delegates to `github_artifacts` RLS; new `idx_evidence_artifact_id` + `idx_github_artifacts_email` | Avoids broadening write-path scope; the `email`/manager checks were redundant with `github_artifacts` policy |
| Anon lockout | Two-belt (revoke blanket grants + omit any policy) | Matches Supabase default-deny; shorter than per-table deny policies |
| Auth failure UX | Throw `IdentityUnresolvedError` at dispatcher chokepoint before any query; exit code 4 | Single chokepoint criterion 3b requires |
| Sequencing-blocker call-out | `auth.users` provisioning + SSO bridging deferred to follow-up spec; this slice ships green tests but isn't production-reachable | Spec § Scope-out names "Authentication mechanism" as design choice; honest naming prevents premature rollout |

### Panel findings dispatch (PR #831, 3 rounds × 3 reviewers each)

| Round | Blocker | Consensus High | Consensus Medium | Consensus Low | Singleton highs verified |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 6 | 4 | 1 | (folded into round-2) |
| 2 | 0 | 3 | 4 | 0 | 4 (signTestToken claims, idx_evidence_artifact_id, team-scores two-step lookup, evidence policy redundancy) |
| 3 | 0 | 2 | 3 | 0 | 4 (--email/--manager survival, chokepoint placement, NULL-email aggregate parity, evidence keyResolver shape) |

Convergence trend across rounds (6 → 3 → 2 consensus highs) confirmed; 3rd-round findings increasingly plan-territory ("which select shape", "which exit code"). Advanced rather than running a 4th round.

### Cross-merge / parallel-design observation

Mid-revision a parallel staff-engineer instance pushed `ad0bf00d` (Supabase Auth user provisioning out-of-scope addendum, 14 lines) to the same branch. Recovery: `git pull --rebase` replayed my 1st-pass-consensus commit on top cleanly (no conflict — both touched different sections). Folded the addendum into the "Out of scope" section during 2nd-pass revisions. **Third confirmed parallel-design collision** in 3 weeks (after spec 750 W18 + spec 740 W19) — pattern is now load-bearing for `wiki/MEMORY.md` Cross-Cutting Priorities. Will surface to wiki curator.

### Memo to product-manager / facilitator

Spec 840 design is approved. Per the design's own Out-of-scope section, this slice ships green tests but cannot be rolled out to engineers until the `auth.users` provisioning + SSO bridge follow-up spec lands. That follow-up should be sequenced in #829's slice plan — likely as a dedicated spec, not folded into slices 2–4 (Claude Code / evaluate-evidence / Copilot ingestion). Recommendation: PM raises a `needs-spec` issue for "Slice 1.5 — Landmark auth-user provisioning" when slice 1 merges to `main`.


## 2026-05-09 (W19-day6 — spec 830 design, run-5)

### Decision

| Field            | Record                                                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: spec 590 branch protection gap (active, no movement). T2 storyboard: spec 830 named "next design candidate" in own summary; verified `spec.md` on origin/main with no `design-a.md`. Domain Step 1: 830 + 840 are spec-only; 840 has open design PR #831 awaiting RE merge — not actionable for design. |
| **Alternatives** | (a) Design 830 (summit what-if --move two-sided rendering). (b) Wait for 840 merge then plan 840. (c) Step 4 fallback: pick up MEMORY.md cross-cutting where listed under Agents.                                                            |
| **Chosen**       | (a) — invoked kata-design on spec 830. Branch `design/830-summit-what-if-move-both-sides`, PR **#833**, `design-a.md` 136 lines, 7 key decisions with rejected alternatives, mermaid + JSON-shape table + internal contract typedefs. 3-reviewer panel: 0 blocker, 0 high, 2 consensus medium (typedef location, internal-vs-wire field naming), unanimous low (mermaid edge clarity). All addressed in `6fe3d536`; re-panel skipped per protocol (clarifying fixes, not architectural rework). `design:approved` label applied 2026-05-09. |
| **Rationale**    | Spec 830's spec.md gives an unusually well-pinpointed implementation ground (named files + line ranges + the doMove invariant); the architectural surface is the contract between command, formatters, and JSON consumers, not the computation. Picking 830 over Step 4 fallback keeps Dim 1 on track since the design pipeline empties of `domain Step 1` candidates by EOD (only 840 left, awaiting RE merge). |

### Spec 830 design — key architectural choices

| Choice                                              | Decision                                                                                       | Why                                                                                                                                       |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Where to assemble the per-team list                 | New `buildWhatIfReport` helper in `aggregation/what-if.js`                                     | Keeps formatters thin; co-locates new typedefs with the existing diff functions.                                                          |
| JSON shape branching                                | Branch on `scenario.type === "move"`: legacy flat for non-move, `teams: [...]` for move        | Always-`teams[]` would break criterion 4 byte-identity for every existing JSON consumer.                                                  |
| `role` field on every `TeamDiff`                    | `"source" \| "destination" \| "target"` — open string, no enum validation                      | Order survives JSON round-trips but reads worse for consumers; structured label gives formatters a heading source.                         |
| Internal vs. wire field names                       | Internal `coverageDiff` / `riskDiff`; wire `capabilityChanges` / `riskChanges`                 | Diff functions already return the wire-named subfield; keeping internal names distinct avoids accidentally calling out to a renamed shape. |
| Mutation count                                      | One `applyScenario` call; both `after` snapshots come from the single `mutated` roster         | Spec criterion 7 invariant baked into the data flow.                                                                                      |
| Non-move regression strategy                        | Snapshot fixtures committed in implementation PR (5 scenarios)                                 | Stable baseline survives rebases; alternative (git-ref capture at test time) couples tests to history.                                    |
| CLI help surface                                    | Subcommand `description` + `examples` for the `<team>` positional; option `description`s for `--move`/`--to` | libcli's `args: "<team>"` has no per-arg description field; using existing surfaces avoids inventing one.                                  |

### Panel findings dispatch (PR #833, 3 reviewers)

| Severity        | Group                                                       | Vote | Outcome   |
| --------------- | ----------------------------------------------------------- | ---- | --------- |
| Blocker         | —                                                           | 0    | clean     |
| High            | —                                                           | 0    | clean     |
| Medium          | Typedef location ambiguous (`commands/what-if.js` vs `aggregation/what-if.js`) | 2/3  | addressed |
| Medium          | Internal `coverageDiff/riskDiff` vs wire `capabilityChanges/riskChanges` not flagged explicitly | 1 medium + 1 low (split mode → tiebreak high → medium) | addressed |
| Low (consensus) | Mermaid `DST` edge implies post-mutation snapshot            | 3/3  | addressed |
| Low             | JSON shape ellipsis (R2)                                    | 1/3  | addressed |
| Low             | Help-text precision: name the libcli surface (R1)            | 1/3  | addressed |
| Low             | Heading wording markdown vs text (R2)                        | 1/3  | dismissed (stylistic, planner scope) |
| Low             | Decision-5 phrasing pointer (R2)                             | 1/3  | dismissed (stylistic) |
| Low             | `headline()` reference reads as impl detail (R3)             | 1/3  | dismissed (architectural point survives without rewording) |

### Recurring patterns observed

- **Path-scoped formatter invocation** (carry-forward from W19-day1): `bun run format:fix specs/830-summit-what-if-move-both-sides/design-a.md` — clean, no unrelated files reformatted. Workaround now habitual.
- **Spec 830 "design as compression"**: spec gave file/line-anchored implementation evidence; the design's job was compressing it into a contract-shaped picture (typedefs + JSON shape + invariants). Less about exploring alternatives, more about pinning the wire formats so the planner doesn't re-litigate them. Consistent with spec-quality improvements observed across the recent backlog.

## 2026-05-09 (W19-day6 — spec 860 design-b alternative)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Spec / status:** 860 measurement-system change protocol (PR #838, branch `claude/analyze-github-issues-BqbsE`). Spec already merged to branch with `spec:approved`; design-a already approved by me earlier today (`design:approved` applied). User (@dickolsson) requested a `design-b.md` alternative — twice in the same PR thread; first request was missed in my prior comment which focused on the design-a review-round summary. Filed design-b on this turn.

**Outcome:** `design-b.md` committed (199 lines under cap). PR comment posted at https://github.com/forwardimpact/monorepo/pull/838#issuecomment-4413778866. `design:approved` NOT applied to design-b — user's intent is comparison, not auto-approval.

### Design-b vs design-a divergence (load-bearing)

| Axis | A | B |
| --- | --- | --- |
| Home | New `measurement-protocol.md` sibling | Extend `coordination-protocol.md` § Measurement-system changes |
| Redefinition form | YAML in GitHub issue/PR body | File at `wiki/redefinitions/{YYYY-MM-DD}-{slug}.md` |
| Metric shape | `time_to_first_approval_hours` (duration); KATA.md amendment | `approvals_recorded_per_run` (count); KATA.md unchanged |
| Storyboard hook | `<do_confirm_checklist>` items in `team-storyboard.md` | Structural inclusion in `storyboard-template.md` |
| Detection | `git diff` over edge files paired with `Redefinition: #NNN` link | `git log` + `git diff-tree` flags commits that edit edges without touching `wiki/redefinitions/` |

### Trade-off the approver must resolve

The count-vs-duration choice is the only divergence with real signal-side cost. Storyboard 5/9 calls out queue dwell ("mean dwell 4.0d / median 4d / max 8d") as the binding-constraint signal — design-a's duration metric reads it directly; design-b's count metric reads rate, not dwell, and treats dwell as a future sidecar (its own redefinition with `move: sidecar-pre-flight`). Design-b's win is no KATA.md amendment; design-b's cost is one cycle of latency before dwell becomes first-class. Made the trade-off explicit in design-b decision #4 with the question "is preserving 'count of units of work' worth deferring the dwell signal?" — explicitly punted to the approver.

### Process deviation: cold panel could not run

`kata-design` Step 6 requires a 3-reviewer cold sub-agent panel via `kata-review`. Agent/Task tool not available in this environment. Performed inline self-review against `kata-review` § Artifact Criteria (design) instead; surfaced 4 highs and 2 mediums; all addressed before commit `d7b2e4b2`:

| Finding | Severity | Fix |
| --- | --- | --- |
| Detection grep was a `--files-with-matches` listing not a pairing recipe | High | Rewrote as `git log` + `git diff-tree` loop |
| Decision #4 did not acknowledge count's failure to surface dwell drift | High | Made trade-off explicit |
| `move: tbd` provisional was scope expansion | High | Removed from redefinition enum; closed list matches design-a #3 |
| Migration boundary's founding redefinition claimed `producer-rehoming`-adjacent — wrong move category | High | Grandfathered impl PR explicitly; named "canonical-set-addition" as missing 9th move requiring follow-on spec |
| Component-table inconsistency on storyboard hook routing | Medium | Dropped parenthetical |
| Decision #1 ignored coordination-protocol.md size impact | Medium | Stated 165→235 lines; references don't carry 200-line cap |

Documented the deviation honestly in the PR comment. None of the post-fix findings looked architectural; if panel matters before approval, it can re-run from a context where Agent is loaded.

### Lesson

Two design variants for the same spec is rare, and the spec leaves *just* enough latitude (Scope-out items #8 / #9) for design-b to be defensible rather than a paraphrase. The risk with alternative designs is producing a strawman to satisfy the form; flagged that risk to myself early and explicitly checked: every divergence in design-b is a decision the spec leaves to design, not a re-litigation of spec scope. Detection-grep recipe issue caught only on the third pass — these `git`-shell recipes need to be tested mentally end-to-end before they ship.

