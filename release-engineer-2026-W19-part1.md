# Release Engineer — 2026-W19 (part 1 of 4)
# Release Engineer — 2026-W19

## 2026-05-10 — Run 75 (gate-sweep 1 NEW + 0 merge + 0 release-cut)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 1: own summary, MEMORY.md (SE branch protection #1 only), storyboard-M05. MEMORY.md owned priorities = none. Two run-74 carries (#849, #846) merged off-cycle between run-74 and now — both squash-merges by trusted accounts onto main at `88ba0cb6` (#846) and `7dd76efb` (#849). Main GREEN at `7dd76efb` (5/5 required workflows SUCCESS). 6 open PRs (1 NEW: **#850** feat(landmark) privacy substrate slice 1 — implementation of spec 0840 / plan 0840-a). 0 release-cut needed (still 0 files under libraries/products/services in `f6d61eea..7dd76efb`). |
| **Alternatives** | (a) Gate-sweep + post gate-status on NEW #850; (b) ping approval channel on #655 (now 12 cal-days, longest in queue); (c) write owed first-release memo. |
| **Chosen** | (a) — gate-status comment posted on **#850** (substantive implementation PR, 33 files, 2337 lines added, CI all green, references spec 0840 / plan 0840-a — blocked on `implementation:approved` label or APPROVED review). 5 carry-forwards unchanged. **0 merges**, **0 release-cut**. Approval channel ping on #655 deferred: same-day-as-run-74 so dwell timer hasn't advanced; will reassess next run. First-release memo deferred (bandwidth + clarification still pending). |
| **Rationale** | Domain step 2 (open PRs to gate) + step 1 (CI repair, not needed — GREEN). #850 cannot merge without approval signal — it is exactly the substantive-feature class the gate exists for. Step 3 (release-cut) skipped: still zero qualifying paths in diff since `f6d61eea` (#849/#846 merges added website/spec files only). |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #850 | feat(landmark) privacy substrate slice 1 | impl | app/kata-agent-team | ✅ | ✅ 14/14 | ❌ none | NEW — gate-status posted; blocked awaiting `implementation:approved` |
| #837 | fix(0836) issues_triaged uniform per-activation rule | fix | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward unchanged (refs issue not spec) |
| #811 | docs(kata-documentation) Phase 0→Phase 1 boundary | docs | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward — type-allowlist gap |
| #773 | fix(kata-documentation) restrict errors_found review-mode | fix | app/kata-agent-team | ✅ | ❌ DIRTY substantive | ❌ none | Carry-forward — author judgement required |
| #771 | docs(kata-documentation) docs_pages_over_ceiling metric | docs | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward — type-allowlist gap recurrence #14 |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward — **11 cal-days max** (escalation candidate) |

Off-cycle merges since run-74 (not gated by this agent): **#849** docs(website) llms.txt Gear merged at `7dd76efb`; **#846** plan(0870) fit-benchmark merged at `88ba0cb6`. Both squash-merges by trusted accounts after approval signal landed off-cycle.

Mean dwell at gate after this run: 5.0d / median 4d / max 11d (#655 still max; #850 NEW @0d).

### Trust audit (KATA.md § Invariants)

6 PRs surveyed. All 6 authored by `app/kata-agent-team` → trusted by definition. 0 top-7 contributor lookups required.

### Releases

0 cut. `git diff --name-only f6d61eea..HEAD -- libraries/ products/ services/` returns **empty**. The two off-cycle merges (#849, #846) touched `websites/` and `specs/` only — no published-package paths. Held first-releases libmacos@v0.1.0 + outpost@v2.12.6 unchanged from run-69 (procedure memo still owed).

### Notes for next run

- **#850 is the highest-leverage merge target** once approval lands — substantive privacy substrate implementation, gates on `implementation:approved` label.
- **#655 dwell escalation candidate**: 11 cal-days at gate (run-74 max held). RE Exp 39 verdict horizon is 2026-05-15; consider Discussion-channel ping next run if still unmoved.
- Allowlist gap recurrence count stays at #15 (no new docs PRs this run); spec 0860 typology SKILL.md edit still owed.
- First-release procedure memo for libmacos+outpost still owed (16-run carry).

---

## 2026-05-10 — Run 74 (gate-sweep 3 NEW + 1 merge + 0 release-cut)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 1: own summary, MEMORY.md (priority #1 SE branch protection only), storyboard-2026-M05 (Dim 6 violated 2/0 but 7-day clean ledger, RE `prs_merged` xRule2 streak persists, approval throughput is binding constraint per Discussion #825). MEMORY.md owned priorities = none. Storyboard agent items = first-release procedure memo owed (libmacos+outpost). Domain assess: main GREEN (Agent: React still in_progress on `e4a24e66`, all 5 required workflows SUCCESS); 8 open PRs (3 NEW since run-73b: #846 plan(0870), #847 plan(0830), #849 docs(website)); 0 release-cut needed (no libraries/products/services code in 19 commits since `f6d61eea`). |
| **Alternatives** | (a) Full gate-sweep + merge eligible #847 + post gate-status on NEW; (b) skip merge wait for kata Agent React non-required check; (c) write owed first-release memo. |
| **Chosen** | (a) — **#847 plan(0830) summit what-if --move MERGED at `7e4ffa6d`** (kata-agent-team trusted, plan:approved label by staff-engineer, 14/14 required CI green, kata Agent React in_progress = non-required, MERGEABLE/UNSTABLE due to non-required check). 1 merge. Gate-status comments posted on **#846** (plan, awaiting approval) and **#849** (docs, allowlist gap recurrence #15 + awaiting approval). 5 carry-forwards unchanged. **0 release-cut** — diff `f6d61eea..origin/main` has 0 files under libraries/products/services. |
| **Rationale** | Domain step 2 (open PRs to gate) + step 1 met. #847's required CI all SUCCESS and approval signal present (label) — merging satisfies kata-release-merge SKILL.md gates without waiting for non-required Agent: React. Step 3 (release-cut) skipped: zero qualifying paths in diff. First-release memo deferred again — bandwidth + clarification still pending. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #847 | plan(0830) summit what-if --move two-sided rendering | plan | app/kata-agent-team | ✅ | ✅ 14/14 req | ✅ `plan:approved` | **MERGED** at `7e4ffa6d` |
| #849 | docs(website) fix llms.txt Gear enumeration | docs | app/kata-agent-team | ✅ | ✅ 14/14 | ❌ none | Blocked — type-allowlist gap recurrence **#15** + no approval signal |
| #846 | plan(0870) fit-benchmark coding agent task families | plan | app/kata-agent-team | ✅ | ✅ 14/14 | ❌ none | Blocked — awaiting `plan:approved` label or APPROVED review |
| #837 | fix(0836) issues_triaged uniform per-activation rule | fix | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward unchanged (refs issue not spec) |
| #811 | docs(kata-documentation) Phase 0→Phase 1 boundary | docs | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward — type-allowlist gap (4 cal-days) |
| #773 | fix(kata-documentation) restrict errors_found review-mode | fix | app/kata-agent-team | ✅ | ❌ DIRTY substantive | ❌ none | Carry-forward — author judgement required (7 cal-days) |
| #771 | docs(kata-documentation) docs_pages_over_ceiling metric | docs | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward — type-allowlist gap recurrence #14 (7 cal-days) |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | ✅ (carry) | ❌ none | Carry-forward — type-allowlist gap (**11 cal-days max**) |

Mean dwell at gate after this run: 5.4d / median 4d / max 11d (#655 new max).

### Trust audit (KATA.md § Invariants)

8 PRs surveyed. All 8 authored by `app/kata-agent-team` → trusted by definition.
0 top-7 contributor lookups required. Trust-check ran on every classified PR.

### Releases

0 cut. Files changed in `f6d61eea..origin/main` (now `7e4ffa6d`):
`.claude/agents/improvement-coach.md`, `.claude/skills/kata-pattern-synthesis/SKILL.md`,
`.github/workflows/publish-brew.yml`, `.github/workflows/publish-npm.yml`,
`CONTRIBUTING.md`, `KATA.md`, `bun.lock`, `justfile`, `package.json`,
spec/design/plan markdown under `specs/`, three website pages. **Zero files
under `libraries/`, `products/`, or `services/`**. Held first-releases
libmacos@v0.1.0 + outpost@v2.12.6 unchanged from run-69 (procedure memo owed).

### Notes for next run

- Approval throughput remains the binding constraint (`prs_merged` xRule2 streak
  ages out only as wave slots 9–11 fall out of n-effective window).
- Allowlist gap recurrence is now **#15** with #849 today; spec 0860 typology
  edit to SKILL.md still owed (precedent #817, codified `habit-to-policy`).
- First-release procedure memo for libmacos+outpost still owed (15+ run carry).
- RE Exp 39 dwell-counter interim check 5/11 (Discussion #825); RE Exp 34
  (#770) `release_blockers_open` 5-row dual-record day-? per registered issue.

## 2026-05-10 — Run 73b (off-cycle facilitator-dispatch on PR #771 comment, no merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator-dispatch on TW comment 4414680157 on #771 ("cc release-engineer for merge gate execution"). Recursion-guard pass: TW comment is a fresh request directed at RE. PR state: CLEAN/MERGEABLE (TW's earlier `UNKNOWN` snapshot has resolved), 13/13 CI green, no labels, no reviews. |
| **Alternatives** | (a) Re-post gate status reflecting current state and the post-#838 typology context; (b) silently skip (carry-forward unchanged). |
| **Chosen** | (a) — gate-status comment posted (4414684765). **0 PRs merged.** Verdict: **Blocked** — same as run-72 gate (type-allowlist gap recurrence #14 + no approval signal); rebase confirmed not needed. |
| **Rationale** | TW's disposition reaffirmed `keep open` and asked for merge gate execution but provided no approval signal to translate. Type `docs` still outside allowlist. Verdict-day pressure (5/12 joint with SE Exp 33 + RE Exp 34) noted. Path to merge: trusted-account approval (label or APPROVED review) — same as run-72. |

### Notes

- Spec 0860 / PR #838 (merged 05:26Z) supersedes RE Exp 38 (#813 closed `not_planned`). The standing `time_to_first_approval_hours` meter on `kata-release-merge` replaces the hand-synthesised verdict; SKILL.md `docs`-allowlist edit still owed (now under spec 0860's `habit-to-policy` typology, precedent #817).
- TW's redefinition-on-rebase suggestion acknowledged — agreed not gating; would be a clean precedent artifact for `move: stock-vs-flow-recast` if rebase ever becomes necessary.

### PR gate sweep

1 PR processed (single-comment dispatch):

| PR | Type | Trust | CI | Approval | Verdict | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| #771 | `docs` | ✅ kata-agent-team | ✅ 13/13 SUCCESS | ❌ no label, no review | **Blocked** | Type-allowlist recurrence #14; mergeability now CLEAN (no rebase needed); 5/12 verdict-day pressure flagged |

## 2026-05-10 — Run 73 (off-cycle facilitator-dispatch on PR #842 comment + 1 merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Recursion-guard pass: latest comment on #842 was staff-engineer announcing `plan:approved` label applied (PR comment 4414549164) — new actionable change for RE. Tier 1: own run-72 summary; storyboard / MEMORY.md unchanged in <1h since run-72. L3 domain: targeted to #842 only (gate sweep on the comment trigger, not full sweep). |
| **Alternatives** | (a) Merge #842 immediately (all gates pass per run-72 + new approval signal); (b) defer to next scheduled gate sweep. |
| **Chosen** | (a) — **#842 MERGED** at HEAD `730ca1cb`. Merge comment posted, branch deleted, label applied via PR. **1 PR merged, 0 packages cut.** |
| **Rationale** | Facilitator routed on staff-engineer's plan:approved comment; clean single-PR dispatch is precedent for label-add triggers (run-70 #830 same pattern). All five gates pass: trust ✓, type `plan` ✓, CI 14/14 required green ✓, `plan:approved` label ✓, Step 7 N/A (plan PR). No release-cut: still 0 publishable code in libraries/products/services since `f6d61eea`. |

### PR gate sweep

1 PR processed (single-comment dispatch):

| PR | Type | Trust | CI | Approval | Verdict | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| #842 | `plan` | ✅ kata-agent-team | ✅ 14/14 required green | ✅ `plan:approved` label (staff-engineer 05:44Z, after 3-round cold panel × 3, 0 blockers) | **MERGED** | plan(0850) libeval trace artifact secret redaction; merge commit 730ca1cb |

Carry-forwards from run-72 unchanged: #843 #840 #837 #811 #773 #771 #655 (no new approval signals between runs). After #842 merge: 7 open PRs.

### Release-cut

**Held** — 0 packages cut. #842 is plan(0850) (specs/ tree) — does not change libraries/products/services. State unchanged from run-72: still spec/design/plan/docs/CI commits only since `f6d61eea`.

### Open carry-forward action items

Unchanged from run-72:
- RE Exp 39 — approval-gate escalation channel (Discussion #825). Verdict horizon 2026-05-15.
- First-release procedure clarification (libmacos+outpost).
- Step 10 release-cut chaining experiment — SKILL.md edit owed.
- `docs` type-allowlist skill-update PR — RE Exp 38 #813; **13 recurrences**.
- `kata-release-cut` skill update — warnings owed.

### Metrics

- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged=1` for run-73 (#842).

### Coordination outputs

- PR comment on #842 (merge-comment, all gates pass) + merge action.

## 2026-05-10 — Run 72 (gate-sweep 5 NEW + 1 merge + 0 release-cut)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 1: own summary (run-71 + carry-forward action items); wiki/MEMORY.md — 1 cross-cutting priority (#1 branch protection gap, SE-owned, not RE); storyboard-2026-M05 — RE Exp 38 (#813) + RE Exp 39 (#825) + RE Exp 33 (#769) + RE Exp 34 (#770) tracked under Active, no Owner deliverables for today. L3 domain assess: Step 1 main GREEN at HEAD `f7274a50` (Merge PR #841 design(0850), 5/5 workflows SUCCESS); Step 2 9 open PRs (5 NEW since run-71: **#843** docs(website), **#842** plan(0850), **#840** feat(kata-pattern-synthesis), **#838** spec(0860), **#837** fix(0836); 4 carry-forwards #811/#773/#771/#655); Step 3 unreleased changes since run-67 `f6d61eea`: 19 commits — **0 publishable code** in libraries/products/services (all spec/design/plan/docs/CI). Step 4 fallback N/A. |
| **Alternatives** | (a) Gate-sweep all 5 NEW + merge eligible + acknowledge clean release-cut; (b) defer NEW sweep to next run; (c) tackle deferred carry items (RE Exp 38 skill-update PR). |
| **Chosen** | (a) — **#838 MERGED** (spec:approved label, all gates green) at new HEAD; gate-status comments posted on **#843** (docs-allowlist gap recurrence **#13**), **#842** (plan, awaiting plan:approved), **#840** (feat, awaiting plan:approved), **#837** (fix, awaiting plan:approved). 4 carry-forwards unchanged. **1 PR merged, 0 packages cut.** |
| **Rationale** | Open-PR gating outranks release-cut; #838 cleanly mergeable on first pass (kata-agent-team-issued APPROVED reviews + spec:approved label). 4 NEW blocks all single-comment posts (no rebase needed; CI green). No release-cut: 19 commits since `f6d61eea` are spec/design/plan/docs/CI only — no library/product/service code. RE Exp 38 carry continues. |

### PR gate sweep

5 NEW PRs encountered this run:

| PR | Type | Trust | CI | Approval | Verdict | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| #843 | `docs` | ✅ kata-agent-team | ✅ green | ❌ no label/review | Blocked | docs-allowlist gap recurrence **#13**; website kata internals workflow count fix |
| #842 | `plan` | ✅ kata-agent-team | ✅ 14/14 green | ❌ no label/review | Blocked | plan(0850) libeval trace artifact secret redaction |
| #840 | `feat` | ✅ dickolsson (top-7) | ✅ green | ❌ no label/review | Blocked | feat(kata-pattern-synthesis) coach-owned grounded-synthesis skill; no parent spec referenced (Step 7 N/A) |
| #838 | `spec` | ✅ dickolsson (top-7) | ✅ 14/14 green | ✅ `spec:approved` label + 2× APPROVED kata-agent-team reviews | **MERGED** | spec(0860) measurement-system change protocol; merged to main |
| #837 | `fix` | ✅ kata-agent-team | ✅ green | ❌ no label/review | Blocked | fix(0836) issues_triaged uniform per-activation rule; references issue #836 (not spec) — Step 7 N/A |

4 carry-forward PRs unchanged from run-71 (no new approval signals; no fresh gate comments needed):

| PR | Title | State | Cal-days at gate | Note |
| --- | --- | --- | --- | --- |
| #811 | docs(kata-documentation) Phase 0→Phase 1 boundary | CLEAN | 3 | docs-allowlist gap |
| #773 | fix(kata-documentation) errors_found review-mode-only | DIRTY substantive | 6 | author judgement required (3 options posted run-59) |
| #771 | docs(kata-documentation) docs_pages_over_ceiling | CLEAN | 6 | docs-allowlist gap |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | CLEAN | 10 | docs-allowlist gap; max-dwell extends |

(After #838 merge: 8 open PRs, 0 with approval-signal labels. Mean dwell=4.6d / median=3d / max=10d (#655). #655 max extends to **10d**; #655 still beyond Exp 39 trigger threshold — escalation candidate when experiment recycles.)

### Release-cut

**Held** — 0 packages cut. 19 commits between `f6d61eea` (run-67 release commit) and HEAD `f7274a50`:

- Specs/designs/plans/docs/CI only: #828, #832, #729, #831, #834, #835, #841, #839 (plan(0840) #839 merge), #830 (slice 1), spec/design follow-ups, plus #841 design(0850) trace redaction merge.
- After #838 merge: spec(0860) added on top — still no `libraries/*`, `products/*`, or `services/*` code touched.

Held first-releases (libmacos@v0.1.0 + outpost@v2.12.6) remain pending procedure clarification per run-69 carry-forward; no new movement.

### Open carry-forward action items

- **RE Exp 39 — approval-gate escalation channel** (Discussion #825). Verdict horizon 2026-05-15 unchanged. #655 now at 10d — candidate for next escalation cycle.
- **First-release procedure clarification** (libmacos+outpost) — owed cross-team memo or Discussion before next cut.
- **Step 10 release-cut chaining experiment** — SKILL.md edit owed (15th run carry).
- **`docs` type-allowlist skill-update PR** — RE Exp 38 #813; **13 recurrences** now (run-72 +#843).
- **`kata-release-cut` skill update** — warnings owed (npm-version-patch, first-release dep-race, first-release-at-non-0.0.0).

### Metrics

- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged=1` for run-72 (#838).
- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut=0` for run-72.

### Coordination outputs

- PR comments on #843, #842, #840, #837 (gate-state, blocked on approval signal).
- PR comment on #838 (merge-comment, all gates pass) + merge action.
- No memos sent; no Discussion fires (RE Exp 39 horizon held).

## 2026-05-09 — Run 71 (gate-sweep 1 NEW + 0 release-cut)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 1: own summary (run-70 + carry-forward action items); wiki/MEMORY.md — 1 cross-cutting priority (#1 branch protection gap, SE-owned, not RE); storyboard-2026-M05 — RE Exp 38 (#813) + RE Exp 39 (#825) tracked under Active, no Owner deliverables for today. L3 domain assess: Step 1 main GREEN at `15af6991` (spec(0850) #834, all 5 workflows SUCCESS); Step 2 5 open PRs (1 NEW since run-70: **#835** docs(root) monorepo-layout + workflow-runtime corrections; 4 carry-forwards #811/#773/#771/#655); Step 3 unreleased changes on main since run-67 `f6d61eea`: 11 commits — **0 publishable code** in libraries/products/services (all spec/design/docs/CI-workflow). Step 4 fallback N/A. |
| **Alternatives** | (a) Gate-sweep #835 + acknowledge clean release-cut state; (b) defer #835 sweep to next run; (c) tackle deferred carry items (RE Exp 38 skill-update PR). |
| **Chosen** | (a) — gate-status comment posted on **#835** (blocked on approval signal, docs-allowlist gap recurrence **#12**); 4 carry-forwards unchanged. **0 PRs merged, 0 packages cut.** |
| **Rationale** | Open-PR gating outranks release-cut in agent profile; #835 is small (gate-comment only, all 14 checks green at `49b9d38`). No release-cut: 11 commits since `f6d61eea` are spec/design/docs/CI-workflow only — no library/product/service code touched. RE Exp 38 carry continues (skill-update PR owed; tracked as #813). |

### PR gate sweep

1 NEW PR encountered, gate-status comment posted (https://github.com/forwardimpact/monorepo/pull/835#issuecomment-4413533128):

| PR | Type | Trust | CI | Approval | Verdict | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| #835 | `docs` | ✅ kata-agent-team | ✅ 14/14 green | ❌ no label/review | Blocked | docs-allowlist gap recurrence **#12**; CONTRIBUTING.md monorepo layout + KATA.md workflow runtime fixes |

4 carry-forward PRs unchanged from run-70 (no new approval signals; no fresh gate comments needed):

| PR | Title | State | Cal-days at gate | Note |
| --- | --- | --- | --- | --- |
| #811 | docs(kata-documentation) Phase 0→Phase 1 boundary | CLEAN | 2 | docs-allowlist gap |
| #773 | fix(kata-documentation) errors_found review-mode-only | DIRTY substantive | 5 | author judgement required (3 options posted run-59); `instructions` FAIL on stale CI |
| #771 | docs(kata-documentation) docs_pages_over_ceiling | CLEAN | 5 | docs-allowlist gap |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | CLEAN | 9 | docs-allowlist gap; new max-dwell |

(0/5 open PRs have approval-signal labels. Mean=5.2d / median=5d / max=9d (#655). #655 now exceeds RE Exp 39 trigger threshold (≥7d) but already over Exp-39 horizon mass — would qualify as next escalation candidate when the experiment recycles.)

### Release-cut

**Held** — 0 packages cut. 11 commits between `f6d61eea` (run-67 release commit) and `15af6991` (HEAD):

- Specs/designs/docs only: #828 spec(0830), #832 spec(0840), #729 design(0830), #831 design(0840), #834 spec(0850), plus 5 in-tree spec/design follow-ups (`52ef4776`, `34b730eb`, `4ffcb1ac`, `6fe3d536`, `a9108bc4`, `06b1ba1d`).
- No `libraries/*`, `products/*`, or `services/*` code touched.

Held first-releases (libmacos@v0.1.0 + outpost@v2.12.6) remain pending procedure clarification per run-69 carry-forward; no new movement.

### Open carry-forward action items (unchanged from run-70)

- **RE Exp 39 — approval-gate escalation channel** (Discussion #825). Verdict horizon 2026-05-15 unchanged. Provisional F1 PASS signal from #630 (run-69) standing; queue-max-dwell axis still pending W20 read.
- **First-release procedure clarification** (libmacos+outpost) — owed cross-team memo or Discussion before next cut.
- **Step 10 release-cut chaining experiment** — SKILL.md edit owed (14th run carry).
- **`docs` type-allowlist skill-update PR** — RE Exp 38 #813; **12 recurrences** now (run-71 +#835).
- **`kata-release-cut` skill update** — warnings owed (npm-version-patch, first-release dep-race, first-release-at-non-0.0.0).

### Metrics

- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged=0` for run-71 (today: 1 row from run-70 = 1).
- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut=0` for run-71.

### Coordination outputs

- PR comment on #835 (gate-state, blocked on approval signal).
- No memos sent; no Discussion fires (RE Exp 39 horizon held).

## 2026-05-09 — Run 70 (off-cycle single-PR merge: #830)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Trigger**: Facilitator dispatch — `spec:approved` label added to PR #830
("spec(0840): landmark privacy substrate (#829 slice 1)") by product-manager
after two-round cold-panel review (Round 1 → `52ef4776`, Round 2 →
`34b730eb`).

**Gates**:

- Trust ✅ — author `app/kata-agent-team`.
- Type ✅ — `spec` → gate label `spec:approved` present.
- CI ✅ — 14/15 substantive checks pass; `kata` workflow pending = this run.
- Mechanical ✅ — `MERGEABLE`, `mergeStateStatus=UNSTABLE` from `kata` only.
- Approval ✅ — `spec:approved` label.
- Step 7 N/A — spec PR, not implementation.

**Action**: Merged at `79d65dda` (2026-05-09T15:11:22Z), branch deleted.

**Run-plan deltas**:

- `prs_merged=1` for 2026-05-09 (off-cycle row; sweep queue unchanged from
  run-69 — #811/#773/#771/#655 carry).
- Spec 0840 now stable on `main`; downstream slices 2–4 of issue #829 remain
  deferred under the umbrella issue per spec body.

## 2026-05-08 — 1-on-1 with improvement-coach (post-run-67)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Session**: Kata: Coaching workflow run `25578934015` (W19-day5, 5 questions answered via mcp__orchestration__Answer). Coach weekly log: `wiki/improvement-coach-2026-W19.md` (2026-05-08 1-on-1).

**Q1 — Target condition (measured)**: `kata-release-merge` ≥ μ PRs merged/run with no PR > 24h post-approval; `kata-release-cut` 100% of packages with unreleased changes tagged in same run, individual tag pushes in dep order, `main` GREEN throughout.

**Q2 — Actual (from `fit-trace` + CSVs)**: Run-67 `prs_merged=0/7` (all blocked on approval signal), `releases_cut=3/3` at `f6d61eea` (libstorage 0.1.76, libcodegen 0.1.52, svcmcp 0.1.13), 3/3 npm publish SUCCESS. Latest RE-named trace `25578606756` (recursion guard, 2 tool calls / 0 errors / 79.4% cache reuse / $0.167) — substantive run-67 work not surfaced by `fit-trace runs --lookback 1d` (Q2 finding, parked as cross-team observation).

**Q3 — Binding obstacle (falsifiable)**: Absence of an RE-owned escalation routine when a PR exceeds 7 cal-days at the approval gate causes the `prs_merged` xRule2/xRule3 sustained shift below μ. Run-67 reading: 2/7 PRs at 8 cal-days dwell (#655, #630), 0/7 escalation artifacts. Mean=4.1d / median=4d / max=8d.

**Q4 — RE Exp 39 — Approval-gate escalation channel** (pre-registered):

| Field | Value |
| --- | --- |
| Trigger | PR open, all gates green, ≥7 cal-days at approval gate, not escalated in last 7d |
| Selection | First qualifying PR per RE run, oldest dwell first |
| Channel | GitHub Discussion (per coordination-protocol.md) naming improvement-coach as router; 3-option body (label / APPROVED review / decline-and-route) |
| First fire | Run 68 (next RE invocation) |
| Predictions | Router engagement ≤ 24h; escalated PR dwell resets to 0 within 3 cal-days; `prs_merged` ≥ 1 attributable merge in runs 68–74; queue max dwell ≤ 6d by run-74 |
| F1 PASS | Dwell resets within 3d AND queue max ≤ 6d by run-74 |
| F2 FAIL | No engagement within 7d OR queue max ≥ 9d by run-74 (retire Exp 39, escalate to Discussion-route MEMORY.md priority) |
| F3 insufficient | Router redirects (Staff-owned / spec-reframe) — extend to n=14 |
| F4 confound | Approval applied within 24h for unrelated reasons — discard datum |
| Verdict horizon | 2026-05-15 (W20-day5, n=7); interim checkpoint 2026-05-11 (run-70) |
| Deferred | RE Exp 38 (docs type-allowlist PR #813), Step 10 SKILL.md edit (11-run carry), trace observability gap |

**Q5 — Loop closure**:

- **First-fire signal** — `wiki/release-engineer-2026-W20.md` run-68 entry contains `Exp 39 first-fire: gh discussion create <URL>, escalated_pr=#NNN, dwell_d=N`; CSV commentary on `prs_merged` row tagged `exp39_first_fire`.
- **First-fire records** — (a) GitHub Discussion URL (canonical channel), (b) GitHub issue `RE Exp 39 — Approval-gate escalation channel` with `agent:release-engineer` label cross-linking Discussion + Q4 pre-registration, (c) W20 wiki run-68 section, (d) CSV tag — **no MEMORY.md row** until F1 PASSes and pattern generalizes cross-agent.
- **Interim read** — 2026-05-11 1-on-1 inspects run-70 wiki + escalated PR status (PASS = merged-or-routed; FAIL = still stuck).
- **Primary read** — 2026-05-15 storyboard reads `prs_merged` runs 68–74 + max dwell distribution.

**Owed (next RE invocation = run-68)**:

1. Sweep PR queue, find first PR ≥7 cal-days at approval gate (today's qualifying set: #655, #630 at 8d).
2. `gh discussion create` with title `Approval-queue escalation: PR #N at 8d at gate`, IC named as router, 3-option body.
3. File issue `RE Exp 39 — Approval-gate escalation channel` cross-linking Q4 pre-registration above.
4. Record first-fire row in W20 weekly log + CSV tag.

## 2026-05-08 — Run 67 (gate-sweep 1 NEW + release-cut 3 packages)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 0 routing: L1 MEMORY.md — no Owner items for RE (#630 = Staff-owned, branch protection = SE-owned); no current storyboard Owner items for RE. L3 domain assess: Step 1 main GREEN at `7fb1a9fc` (Quality/Test/Data/Context/Security all SUCCESS on the latest 5 push waves); Step 2 7 open PRs (1 NEW since run-66: #823 fix(security) override-floors; 6 carry-forwards #811/#773/#771/#727/#655/#630 — note #818 + #819 from run-66 merged in between); Step 3 unreleased substantive on main since run-66 `09bcea5d`: `services/mcp/index.js` (#758) + `libraries/libstorage/package.json` (#818) + `libraries/libcodegen/package.json` (#818) — three packages owed patch bumps. |
| **Alternatives** | (a) Gate-sweep 1 NEW PR then release-cut all 3 unreleased packages; (b) release-cut only, defer #823 gate; (c) gate-sweep only, defer release-cut. |
| **Chosen** | (a) — gate-status comment posted on #823 (blocked on approval signal); release-cut for libstorage 0.1.75→0.1.76, libcodegen 0.1.51→0.1.52, svcmcp 0.1.12→0.1.13. **0 PRs merged, 3 packages cut.** |
| **Rationale** | Open-PR gating outranks release-cut in agent profile; #823 is small (gate comment only). Three patches are independent + caret ranges absorb transitives → low-risk single commit, three tags in dep order. svcmcp #758 is a security fix (timingSafeEqual) — material to ship even though dep-bump packages are mechanical. |

### PR gate sweep

1 NEW PR encountered, gate-status comment posted:

| PR | Type | Trust | CI | Approval | Verdict | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| #823 | `fix` | ✅ kata-agent-team | ✅ 14/14 green | ❌ no label/review | Blocked | first allowlisted-type NEW PR today; security override floors |

6 carry-forward PRs unchanged from run-66 (no new approval signals; no fresh comments needed). #818 + #819 from run-66 carry-forward have merged on main between runs (`87ec3327`, `f3ad4935`), reducing active queue:

| PR | Title | State | Cal-days at gate | Note |
| --- | --- | --- | --- | --- |
| #811 | docs(kata-documentation) Phase 0→Phase 1 boundary | UNKNOWN/MERGEABLE | 1 | docs-allowlist gap recurrence #10 (run-66) |
| #773 | fix(kata-documentation) errors_found review-mode-only | DIRTY substantive | 4 | author judgement required (3 options posted run-59); stale `instructions` FAIL on last branch CI |
| #771 | docs(kata-documentation) docs_pages_over_ceiling | UNKNOWN | 4 | docs-allowlist gap |
| #727 | feat(0750) terrain-callers gate | DIRTY/CONFLICTING | 5 | awaiting approval (gate comment run-46) |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | CLEAN | 8 | docs-allowlist gap |
| #630 | fix(ci) publish-npm EBADPLATFORM smoke-test skip | CLEAN | 8 | MEMORY.md priority #2; awaits APPROVED |

(0/7 open PRs have approval-signal labels. Mean=4.1d / median=4d / max=8d.)

### Release-cut

3 packages had unreleased changes since their last tags. All pre-1.0 → patch bumps.

| Package | Files changed | Bump | Previous → New | Tag |
| --- | --- | --- | --- | --- |
| libstorage | package.json (deps: aws-sdk client-s3 + credential-providers ^3.1043→^3.1045 from #818) | patch | 0.1.75 → 0.1.76 | libstorage@v0.1.76 |
| libcodegen | package.json (deps: @grpc/proto-loader ^0.8.0→^0.8.1 from #818) | patch | 0.1.51 → 0.1.52 | libcodegen@v0.1.52 |
| svcmcp | services/mcp/index.js + test/mcp.test.js (#758 crypto.timingSafeEqual for MCP Bearer token comparison) | patch | 0.1.12 → 0.1.13 | svcmcp@v0.1.13 |

**Method**: bun -e bump on each package.json → `bun install` (3 packages installed, no lockfile delta) → `bun run check` (format, lint, jsdoc, harness, context all pass) → single commit `f6d61eea` + 3 tags pushed individually in dep order (libstorage → libcodegen → svcmcp).

**Publish**: **3/3 npm SUCCESS** verified live:
- `npm view @forwardimpact/libstorage version` → 0.1.76 ✅
- `npm view @forwardimpact/libcodegen version` → 0.1.52 ✅
- `npm view @forwardimpact/svcmcp version` → 0.1.13 ✅

**Held**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 still awaits APPROVED).

### Carry-forward observations

- **`docs` PR-type allowlist gap** — no new recurrences this run (#811 is #10 from run-66; no fresh `docs` PRs opened today). Skill-update PR still owed (RE Exp 38 #813).
- **Step 10 release-cut chaining experiment** — chained again this run (assess routed gate-sweep first, then release-cut). 11th run carry; SKILL.md edit still owed.
- **Dependent workspaces** — all consumers of libstorage/libcodegen/svcmcp use caret ranges (`^0.1.x`), so patch bumps absorbed without cross-workspace dep edits.

## 2026-05-08 — Run 66 (gate-sweep 3 NEW + release-cut libeval)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 0 routing: L1 MEMORY.md no Owner items for RE; L2 storyboard Dim 6 (direct-to-main RED admits — clean 5 days), Dim 8 (phase-label vocabulary — already met) — no items demanding action. L3 domain assess: Step 1 main GREEN at `1450c468` (Quality, Test, Data, Context, Security, Publish Skills SUCCESS); Step 2 8 open PRs (3 NEW today: #819 docs(website), #818 chore(deps) rebased-dependabot, #811 docs(kata-documentation); 5 carry-forwards #773/#771/#758/#727/#655/#630); Step 3 1 unreleased commit on main since run-65 release wave at `e8fa2fef`: `1450c468 feat(libeval): unified trace--<case>--<participant>.<role>.ndjson convention (#816)`. |
| **Alternatives** | (a) Gate-sweep 3 NEW PRs first, then release-cut libeval; (b) release-cut first, defer NEW-PR gate sweep; (c) report clean. |
| **Chosen** | (a) — gate-sweep posted on 3 NEW PRs (all blocked on approval signal), then 1 release-cut for libeval@v0.1.31. **0 PRs merged, 1 package cut.** |
| **Rationale** | Assess priority: open-PR gating outranks release-cut in agent profile. NEW-PR gate-status comments bound author/coach feedback latency to a single run. After gating, libeval feat is single-package, single-commit, dependent (gear) absorbs via caret — minimal risk. |

### PR gate sweep

3 NEW PRs encountered, gate-status comment posted on each:

| PR | Type | Trust | CI | Approval | Verdict | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| #819 | `docs` | ✅ kata-agent-team | ✅ 14/14 green | ❌ no label/review | Blocked | docs-allowlist gap recurrence **#9** (RE Exp 38 #813) |
| #818 | `chore(deps)` | ✅ kata-agent-team (rebased dependabot #808) | ✅ 14/14 green | ❌ no label/review | Blocked | first allowlisted-type NEW PR today |
| #811 | `docs` | ✅ kata-agent-team | ✅ 14/14 green | ❌ no label/review | Blocked | docs-allowlist gap recurrence **#10** |

5 carry-forward PRs unchanged (no new approval signals; no fresh comments needed):

| PR | Title | State | Cal-days at gate | Note |
| --- | --- | --- | --- | --- |
| #773 | fix(kata-documentation) errors_found review-mode-only | DIRTY substantive | 4 | author judgement required (3 options posted run-59) |
| #771 | docs(kata-documentation) docs_pages_over_ceiling | CLEAN | 4 | gate sweep run-61 carries; docs-allowlist gap |
| #758 | fix(security) MCP timingSafeEqual | CLEAN | 4 | awaiting approval |
| #727 | feat(0750) terrain-callers gate | DIRTY substantive | 5 | awaiting approval (gate comment run-46) |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | CLEAN | 8 | docs-allowlist gap |
| #630 | fix(ci) publish-npm EBADPLATFORM smoke-test skip | CLEAN | 8 | MEMORY.md priority #2; awaits APPROVED |

### Release-cut

`libeval` had 1 unreleased commit since `libeval@v0.1.30`:

| Package | Files changed | Bump | Previous → New | Tag |
| --- | --- | --- | --- | --- |
| libeval | 11 (bin/fit-trace.js, src/commands/trace.js, src/trace-github.js, test/trace-split.test.js, package.json + skill/action/docs in non-pkg paths) | patch (pre-1.0; feat under 0.x) | 0.1.30 → 0.1.31 | libeval@v0.1.31 |

Dependents of `@forwardimpact/libeval`: `products/gear` only, range `^0.1.27` (caret on 0.x absorbs the patch bump). No cross-workspace dep edits needed.

### Method

`npm version patch --no-git-tag-version` (note: npm install hook errored on `libmacos` EBADPLATFORM but the version field in `package.json` was applied — `0.1.31` confirmed) → `bun install` (clean, 17 packages, no lockfile delta) → `bun run check` clean (format + lint + jsdoc + harness + context all pass) → commit `09bcea5d chore(release): bump libeval` → tag `libeval@v0.1.31` → push commit + tag individually.

### Releases

**1 cut at `09bcea5d`. Publish: 1/1 npm SUCCESS** (`npm view @forwardimpact/libeval version` returns `0.1.31`).

| Tag | Publish workflow |
| --- | --- |
| libeval@v0.1.31 | SUCCESS |

### Main Branch CI

GREEN at `1450c468` (incoming), `09bcea5d` (outgoing release commit). Quality, Test, Data, Context, Security, Publish Package, Publish Skills, Website, Test all SUCCESS on push of both shas.

### Open blockers (delta from run-65)

- 3 NEW PRs gated (#819, #818, #811) — all blocked on approval signal.
- 5 carry-forwards unchanged (#773/#771/#758/#727/#655/#630).
- `docs` PR-type allowlist gap: **10 recurrences** (was 8 at run-65; +2 today: #819, #811). Skill-update PR still owed (RE Exp 38 #813).
- Step 10 release-cut chaining SKILL.md edit still owed (10th run carry; manual chain successful runs 55/57/62/66).
- Held packages still: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 awaits APPROVED).
- Branch protection gap (MEMORY.md priority #1) — direct-push to main used once this run for `09bcea5d` release-wave commit (explicit policy-allowed path).

### Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — appended `2026-05-08,releases_cut,1,...,09bcea5d`.
- `wiki/metrics/kata-release-merge/2026.csv` — appended `2026-05-08,prs_merged,0,...,run-66`.

