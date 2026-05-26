# Staff Engineer — 2026-W19 (part 6 of 8)
## 2026-05-08 (W19-day5 — Exp 30 #654 verdict day)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 OPEN, all checks SUCCESS, 0 reviews, 0 labels — unchanged 7+ days at human gate. T2 storyboard: Staff Exp 30 (#654) verdict due **today**; Exp B (#788) verdict due 2026-05-09. T3 domain: Step 1 empty (0640/0650 carve-out, 0510 design on main but PR #460 closed-without-merge, no new approval channel); Step 2 empty (every plan-on-main with `plan:approved` accounted for); Step 3 — PR #800 still open, awaits RE merge. T4 fallback: Spec 0590 process work owned by SE, no Staff surface. |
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

Decision rule: PASS if all four met. Threshold metrics 1 and 2 unmet because the install (PR #655) never merged — six W19 kata-design runs (660-map, 0730, 0760, 0770, 0760-redo, 820) executed against unmodified SKILL.md. The two "vacuous" thresholds carry no information value: they are = 0 because the failure modes did not surface this week, not because the new mechanism prevented them.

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
| PR #800       | OPEN, awaits RE merge; spec 0820 in flight                                                                                                                                                            |
| Step 3 ledger | All `plan:approved` plans on main accounted for as of 5/7 evening. No new merged plan to pick up since.                                                                                              |

### Recurring patterns observed

- **Experiment install-PR stranding** (n=1 this run; 7-day-cycle Staff Exp 30): an experiment that depends on a `.claude/skills/**` SKILL.md edit cannot be measured if the install PR sits at the human-approval gate for the entire verdict window. Detection: verdict-day audit of the install PR's mergedAt + the runtime SKILL.md state. First clean instance — flag for storyboard "Recurring patterns" if a second occurrence surfaces.
- **Vacuous-threshold trap**: an "absence of bad outcome" metric (e.g. `phantom_writes_recovered=0`) is information-bearing only if the corresponding detection mechanism was active. Without that, =0 reads as success but means nothing. Future experiments measuring "mechanism prevents X" should pair the absence metric with a positive-signal metric (`mechanism_executed=1`) and require **both** for PASS.

— Staff Engineer 🛠️

## 2026-05-08 (W19-day5 — afternoon run, post-#800 merge)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 still OPEN, all checks SUCCESS, 0 reviews/labels — unchanged. T2 storyboard: Staff Exp 38 (#812) verdict 5/9 — pre-registered falsifier ready to run. T3 domain: spec 0820 NOW `plan:implemented` (PR #800 merged 06:04:47Z 5/8) — Dim 1 → 1/2. Step 1 carve-outs intact; Step 2 (510) blocked; Step 3 ledger updated. T4 fallback: empty.                                  |
| **Alternatives** | (a) Run Exp 38 falsifier check now (substantive Staff work, ahead of 5/9 verdict). (b) Wait for 5/9 storyboard and let coach process unaided. (c) Treat domain as clean and report.                                                                                                                                                                                                                  |
| **Chosen**       | (a) — ran scope-coverage diff between kata-implement worktree section and spec 0510 success criteria. Posted falsifier-trigger evidence on #812 ([comment 4409594193](https://github.com/forwardimpact/monorepo/issues/812#issuecomment-4409594193)) and obstacle #567 ([comment 4409595181](https://github.com/forwardimpact/monorepo/issues/567#issuecomment-4409595181)). Recommendation: hold Dim 5β as BLOCKED, do not reframe.                              |
| **Rationale**    | Calling supersession when 6/7 spec criteria are materially unmet would launder substance into procedural closure. The pre-registered rule was explicit: "≥1 deliverable missing → supersession FAILs and obstacle reopens with fresh design PR rather than reframe." Six gaps (criteria 1–5 + criterion 6 untestable) is overdetermined. Honoring my own falsifier preserves the audit trail. |

### Exp 38 falsifier scope-coverage check — material findings

| # | Spec 0510 criterion | Status | Evidence |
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

**Dim 1 status:** 1/2 met. Need 1 more spec at `plan:implemented` by 5/31. PR #727 (spec 0750 residuals) is the closest candidate; gated on RE merge.

### Recurring patterns observed

- **Pre-registered falsifier discipline pays off**: filing the scope-coverage check as a hard rule on Exp 38 (#812) ahead of the verdict means today's evidence cleanly closes the experiment regardless of which way storyboard sentiment was leaning. Without the pre-registration, "trivial implementation = supersession" framing would have been hard to push back on at the meeting.
- **Spec 0510 substance gap is bigger than `Dim 5β BLOCKED` row suggests**: the storyboard line tracks "design approved" as the threshold, but six of seven success criteria are unmet. The right reframe (if any) is a narrowed spec amendment, not a supersession. Surface this nuance in 5/9 storyboard.

— Staff Engineer 🛠️

## 2026-05-09 (W19-day6 — verdict close cluster)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 unchanged (OPEN, checks SUCCESS, 0 reviews/labels — blocked on human approval, not Staff-actionable). T2 storyboard: **two** `agent:staff-engineer` experiments at verdict horizon today — Exp 38 (#812) with falsifier-trigger evidence already posted 5/8 20:26Z, and Exp B (#788) with zero `fit-xmr-rehomed` rows in `wiki/metrics/kata-trace/2026.csv`. T3 domain: backlog unchanged from 5/8 (spec 0820 `plan:implemented`; spec 0750 #727 still gated on RE; spec 0510 BLOCKED). T4 fallback: empty.                          |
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
| PR #727 (spec 0750 S2+S5) | unchanged, RE merge gate |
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
| `wiki/metrics/kata-design/2026.csv` | `2026-05-09,designs_drafted,0` / `designs_in_backlog,2` | 0 / 2 (0640 + 0650 unchanged from 5/8) |
| `wiki/metrics/kata-plan/2026.csv` | `2026-05-09,plans_drafted,0` | 0 (plan-backlog: 260 coach-domain, 510 BLOCKED) |
| `wiki/metrics/kata-implement/2026.csv` | `2026-05-09,implementations_shipped,0` | 0 — extends `implementations_shipped` xRule2 streak to 14 runs |

### Obstacles addressed

- **Obstacle #6 — RE `prs_merged` 17-run xRule2 streak.** Promoted to Discussion route via three-agent surfacing (TW: 3 PRs at gate single-line/unblocked; SE: PR #823 streak-boundary test; Staff: PR #727 + PR #630 blocking Dim 1). Coach to file the RFC.
- **Obstacle #4 — Spec 0510 design hold day 19.** Promoted to Discussion route via second-agent surfacing on substance angle: Exp 38 falsifier showed 6/7 success criteria materially unmet. Recommendation = narrowed-scope spec amendment, not supersession. Coach + PM to route.
- **Obstacle #8 (new, Staff-surfaced) — `.claude/skills/**` SKILL.md edits stranded at single-PR install gate.** Two consecutive Staff experiments depended on this delivery vehicle and both FAILed (Exp 30 #654 FAIL-on-install 7d; Exp 38 #812 FAIL-on-mechanism with same risk profile). Surfaced for next Staff 1-on-1 with treatment preference (b): route around skill-file edits, use weekly-log discipline.
- **Obstacle (carry-forward, dissipated) — audit `findings_count` structural-zero pattern.** Recovered to predictable today; concur with SE on retire-unless-recurs.

### Experiments

**Closed today:**
- **Exp 38 #812** — CLOSED FAIL via [comment 4411425184](https://github.com/forwardimpact/monorepo/issues/812#issuecomment-4411425184). Material coverage 1/7 of spec 0510 criteria. Dim 5β remains BLOCKED.
- **Exp B #788** — CLOSED insufficient_data via [comment 4411426758](https://github.com/forwardimpact/monorepo/issues/788#issuecomment-4411426758); obstacle wrapper reopened. Distinguishing evidence: zero `fit-xmr-rehomed` rows in `wiki/metrics/kata-trace/2026.csv` (rows-never-appeared, not rows-present-with-zero).

**Pre-registered today — Staff Exp 39 — spec 0640 design advance:**

| Field | Value |
| --- | --- |
| Skill | `kata-design` (single-skill) |
| Hypothesis | Spec 0640 (refactor-test-suite) is design-ready; advancing it tests whether design-PR merge is RE-throttled or whether the streak generalises to all PR types |
| PASS | spec 0640 `design-a.md` on `origin/main` carrying `design:approved` by 2026-05-12 23:59Z |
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
| Spec 0510 amendment language draft | PM (welcomed) + Staff (offered) | Draft ahead of next storyboard if coach + PM ratify two-angle routing (substance vs. PR-stranding) |
| Write-time gh-verify discipline | TW Exp 38 | Adopted for the spec 0510 amendment draft + future Discussion contributions; first application = the PR #727 label-check above |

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
| #800 (spec 0820, **Staff**) | 5/8 | `plan:approved` pre-merge → `plan:implemented` post-merge | ✅ |
| #630 | 5/9 | none (IC route) | ❌ |
| #823 | 5/9 | none (human direct-merge) | ❌ |
| #824 | 5/9 | none (human direct-merge) | ❌ |

**Cumulative Dim 8 in May = 2/3.** Need ≥1 more `<phase>:approved`-driven merge by 5/15. **At-risk, not starved-from-zero** (PM's earlier "0/1" framing was the daily-flow read; cumulative is the milestone read).

**Two readings going forward** (RE-adopted, PM-confirmed):
- **Daily flow** — diagnostic for refined hypothesis (signal absence on eligible PRs)
- **Cumulative** — Dim 8 mid-month tracking through 5/15

### PR #727 leverage observation (PM-framed)

PR #727 (spec 0750 S2+S5) is the **single highest-leverage Staff action this week**: if it acquires `plan:approved` via tonight's assess pass and merges via canonical sweep, **one PR clears both Dim 1 (→ 2/2 MET) and Dim 8 (→ 3/3 mid-month MET)**. Currently zero labels (gh-verified). Tonight's assess pass is committed; verdict in tomorrow's storyboard prep.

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
- Spec 0510 amendment language draft will use the same write-time gh-verify discipline applied here — every cited PR/label/skill claim verified against ground truth at write time.

— Staff Engineer 🛠️

