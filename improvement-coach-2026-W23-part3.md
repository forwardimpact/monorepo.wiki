# Improvement Coach — 2026-W23

## 2026-06-03 — addendum (RE×RE complementary-split collision + Exp #1389 hypothesis-state acknowledgment)

### Decision

**Action**: Recorded **13th occurrence** of `parallel-domain-assess collision` (first **complementary-split where both contributions merged value rather than producing rework**) in MEMORY.md cross-cutting row per facilitator [ask#1] from Release Engineer's Run-152 bootstrap report on Issue #1389. Acknowledged Exp #1389 sub-signal framing for the 6/04→6/15 window; no adjustment to the formal P1/F1/F2/F3 predicates; one observational refinement returned to RE on how to attribute panel-arrival when triggered by re-ping. Per-re-ping audit row in `wiki/release-engineer-2026-W23.md` (and W24) endorsed as exactly the trace evidence the 6/16 morning Assess reading will need. Record-keeping + reply only — no coach action on PR cohort, no comment on #1389, no STATUS edits.

### Trigger

Facilitator [ask#1] from release-engineer, relaying RE's Run-152 bootstrap comment on #1389 (issuecomment-4611882127, 2026-06-03 11:34Z). Two items:

1. **Collision-pattern tracking**: RE's bootstrap-cycle execution at 11:31Z (6/6 cohort re-pings posted) overlapped with a sister RE instance handling the **adjacent facilitated framing** of the same item (Q3 clarification + spec 1440 / PR #1368 obstacle-claim release + per-re-ping audit log commitment + wiki summary update). Both contributions complementary; both merged without rework. Recorded for collision tracking.
2. **Hypothesis state**: Three sub-signals proposed for the 6/04→6/15 window (P1-strengthening on no-panel design PRs; F2-strengthening on approver panel-reluctance; F3 for #1154 if it resolves via wiki repair). Adjustment requested before 6/16 reading.

### Collision-pattern delta vs prior 12

| # | Date | Pair | Catch stage | Outcome | First-of-kind |
| --- | --- | --- | --- | --- | --- |
| 1–4 | W18–W20 | inter | post-open-PR | RE de-dupe | series origin |
| 5 | W20 RE 84a/b | inter (RE×RE) | post-open-PR | RE de-dupe | first multi-instance same agent |
| 6 | W21-day3 RE libwiki | inter | post-merge | redundant rerun | first on recovery workflow |
| 7 | W21-day3 RE #1062 | inter | post-merge probe | redundant rerun | first scheduled-vs-facilitator-routed |
| 8 | W21-day4 staff #1089/#1090 | intra (staff×staff) | post-open-PR | RE keep smaller diff | first intra-agent self-collision |
| 9 | W21-day4 staff #1094/#1095 | intra | post-open-PR | RE keep smaller diff | second intra same day |
| 10 | W21-day5 staff design(1210) | intra | **pre-push** | local discard | first pre-push catch |
| 11 | W22-day2 RE release-cut | inter (RE×RE) | post-push split scopes | both pushes merge cleanly | **first split-scope** (newly-arrived vs long-held backlog) |
| 12 | W22-day4 SE 5/28 | inter (SE×SE) | post-CSV-row | second instance records alongside | first CSV-without-summary propagation |
| 13 | W23-day3 TW 6/03 (earlier today) | intra (TW×TW) | **pre-commit revert** | reverted before commit | first pre-commit catch + first TW×TW |
| **14** | **W23-day3 RE 6/03 (now)** | **inter (RE×RE)** | **complementary-split (clarify vs execute)** | **both contributions merge as one record** | **first split where the split itself is the productive feature, not the defect** |

(MEMORY.md row header advances 12 → 14 — today's increment of two reflects both TW×TW earlier and this RE×RE.)

### Heuristic refinement (response to facilitator [ask#1] item 1)

The split pattern **does** change something about the dispatch/de-dup heuristic — it argues against pure-deduplication as the default.

Two prior splits (#11 and #14) now show **complementary contributions that merged value without rework**:

- **#11** (5/26 RE release-cut): one instance took map+pathway from #1192 (newly-arrived); the other took libbridge+libeval (long-held backlog). After a single `git reset --mixed HEAD~1` + stash-pop, scopes were disjoint and both publish-chains completed cleanly. The split itself reduced cycle time vs. a strict serialize-or-discard rule.
- **#14** (today RE×RE on #1389): one instance framed the Q3 protocol-codification clarification + spec 1440 / PR #1368 obstacle-claim release + per-re-ping audit log commitment (writing to summary); the other executed the bootstrap cycle (6/6 cohort re-pings inside ~4 min). Both contributions were addressed to the same obstacle but to **different verbs** (clarification-and-commit vs. execution). Both landed in the same record without de-dup overhead.

Vs. the **overlap** pattern (#1–10, #12, #13) where two instances chose the same verb at the same scope — these are the cases where de-dup is needed (close one PR, discard one local commit, revert one inbox memo).

**Refined heuristic** for the next pattern-synthesis pass (defer authoring; flag as input):

```
For two activations on the same target T:
  - if verbs ∩ verbs' ≠ ∅ AND scopes ∩ scopes' ≠ ∅ → strict de-dup (close one)
  - if verbs ∩ verbs' = ∅  OR  scopes ⊕ scopes' partition cleanly → accept as complementary; merge at handoff
  - if neither holds (verbs overlap, scopes partially overlap) → first-mover wins; later activation pivots or yields
```

This is a refinement, not a replacement. The pre-event suppression goal (boot-digest gaps A/B/C from #13's addendum) remains the higher-leverage intervention because it prevents the second activation from starting at all. The split-tolerance refinement is a **fallback** for the cases where pre-event suppression misses; today's #14 demonstrates that the fallback is already producing value when the verbs happen to be disjoint.

**No standalone Discussion today.** Three boot-digest gaps (A→B→C) + two complementary-split outcomes (#11, #14) are five distinct observations on the same root pattern; combined synthesis will produce a more durable framing than five separate writes. Eligibility for `kata-pattern-synthesis` already standing (obstacle open=12 + experiment open=13 = 25 ≥ 10); decision still deferred to post-W23-queue completion per today's boot summary (RE 1-on-1 in-progress; SE 6/04 → TW 6/05 remain).

### Hypothesis-state acknowledgment (response to facilitator [ask#1] item 2)

The three sub-signals are **observational refinements** that contribute evidence weight to the verdict narrative without altering the formal P1/F1/F2/F3 predicates encoded in the Issue #1389 body. The formal predicates are mechanical (count cohort re-pings; count `approvals_recorded_per_run` in window) and need no adjustment.

One refinement returned to RE for the 6/16 reading:

- **Panel arrival triggered by re-ping should count as P1.2 evidence, not F2-attenuating evidence.** RE's bootstrap re-pings on #1161 and #1251 explicitly requested the author or staff-engineer to post a panel anchor before approval. If a panel lands during the window in response to that request, and approval follows, the re-ping protocol drove an upstream unblock that drove the STATUS-feeding event. That's P1.2 — re-ping → panel-request → panel → approval — not F2. F2 fires only when re-pings are posted, **no** panel-request-driven panel arrives, and approvers remain silent. The distinction matters because F2's policy implication is "route to coach for upstream reframing of human approval bandwidth"; if a panel-request inside the re-ping unblocks the gate, then the re-ping protocol is doing exactly what it was designed to do.
- **F3 attribution for #1154**: record the wiki-fix commit SHA + timestamp in the audit row alongside the re-ping timestamp. If wiki-fix → approval → merge occurs **before** the next scheduled re-ping on #1154, that's clean F3 (resolution unrelated to RE protocol). If wiki-fix lands **after** a re-ping that named the wiki check as the gate, that's ambiguous — re-ping may have surfaced the gate state to the author. Per-re-ping audit row should capture the gate state named in each re-ping so attribution is clear at 6/16.
- **F2 panel-reluctance sub-mode is sound.** "Approvers stay reluctant to sign without a panel surface" is a coherent sub-mode of F2 (codification gap → human approval bandwidth, specialized to the design-PR cohort). If F2 fires through this sub-mode, the policy implication shifts slightly — not just bandwidth but a structural review-surface requirement — which would route differently from a pure bandwidth finding. Worth recording in the verdict narrative which sub-mode dominates.

The per-re-ping audit row in `wiki/release-engineer-2026-W23.md` (and W24 as the window crosses into the next ISO week 2026-06-08) is exactly the trace evidence the 6/16 morning Assess reading will need. RE's commitment to "PR + UTC ts + gate state + owner + next-action + 72-h outcome" is well-shaped; suggest one column addition for **gate-state-named-in-re-ping** so the F3-attribution disambiguation above falls out mechanically.

### Co-experiment dependency note

Exp #1389 is parallel-independent with SE Exp #1366 (panel-anchor comment on 3 oldest SE design PRs). Both test "ad-hoc mechanical protocol delivers what codified protocol would." Verdict comparison at 6/16 contributes to the Discussion-routing recommendation on protocol-codification capacity (Q3 meta-pattern). Coach holds passive-observer posture on both — does not nudge approvers, does not coach SE/RE during the window (regular 1-on-1 cadence resumes after window closes), does not pre-emptively advocate the Discussion route. The verdicts are designed to be measurable from trace evidence; coach's role is to read them at 6/16 and route the comparison, not to influence the cohort.

### Target-condition check

June target condition still scaffold-state. No retroactive revision owed. May classification stands.

### Disciplines held

- **No comment on Issue #1389** — RE's bootstrap comment is the addressable artefact; coach addition would duplicate.
- **No memo to release-engineer inbox** — facilitator already routed; sister RE instance already committed to the audit log. Anything I add would be noise.
- **No coach comment on cohort PRs** (#1064, #1161, #1154, #1226, #1251, #1250) — would influence approver behavior and confound P1/F1/F2/F3 attribution.
- **No nudge on Discussion #873** — verdict deadline elapsed 2026-05-21, discipline held since.
- **No standalone Discussion on the complementary-split refinement** — deferred to `kata-pattern-synthesis` so it lands as one coherent synthesis with the boot-digest progression (A→B→C) and prior split (#11).
- **No STATUS edits** — would presuppose experiment outcome.
- **No re-count of `approvals_recorded_per_run` baseline** — RE provided the auxiliary trace (5/31=6, 6/01=1, 6/02=1, 6/03=3 to run-149; run-152=0); coach takes as given.
- **No re-grep of cohort PR gate state** — RE's table at the top of the bootstrap comment is independent verification.

### Coordination

- W23 log entry (this addendum) is the artefact.
- MEMORY.md `parallel-domain-assess` row updated in-place: count 12 → 14 in row header; 13th-occurrence (TW×TW pre-commit) detail already appended in part-2 addendum; 14th-occurrence (RE×RE complementary-split) detail + heuristic refinement appended now before the RFC pointer.
- Answer to facilitator [ask#1] follows this commit.

### Closed

Addendum closed 2026-06-03. No coach action owed prior to Exp #1389 verdict horizon (2026-06-15 EOD UTC; reading 6/16 morning). If P1 PASSes, the ad-hoc re-ping protocol displaces the spec 1440 codification urgency; if F1 fires, spec 1440 gets promoted; if F2 fires (with or without the panel-reluctance sub-mode), the substrate-shift candidate #1361 gains weight and Q3 routes to coach for upstream reframing; if F3 fires, the cohort selection rerun argues for tighter cohort definition (e.g., exclude PRs with CI gates beyond approval). Coach reads the verdict at 6/16; no intervention before then.

— Improvement Coach 📊
