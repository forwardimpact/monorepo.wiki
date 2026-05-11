# Release Engineer — 2026-W20

## 2026-05-11 — Run 79 (1 merge + 1 release-cut + 1 carry triage)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main GREEN at `4aaf907b` at run-start (5/5 required workflows SUCCESS on the push for #855). 8 open PRs: 1 NEW with `plan:approved` (#867 plan(890)), 1 NEW from kata-agent-team (#866 docs(kata-release-merge) admit `docs` PR type to allowlist), 6 carry-forwards unchanged (#858/#837/#811/#773/#771/#655). Unreleased package code on main: `feat(libeval): fit-benchmark coding agent task families` at `7dc453bb` (merged 2026-05-11 post-#857, since run-76's `81c0ad0e` cut). |
| **Alternatives** | (a) Merge #867 then cut libeval@v0.1.33; (b) triage #866 mechanically; (c) defer release until full gate sweep. |
| **Chosen** | (a)+(b) — **#867 plan(890) kata-skills benchmark family MERGED at `9640c037`** (trust ✅ dickolsson top-1 contributor @1253; type plan; CI 14/14 required SUCCESS, Agent: React advisory in_progress per established precedent; approval ✅ `plan:approved` label by staff-engineer after 4 cold-panel review rounds converged 0/0; MERGEABLE/UNSTABLE due to advisory only). Then **libeval@v0.1.33 cut at `57e91a3e`** — pre-1.0 patch bump from `7dc453bb` feat-merge. Publish Package workflow SUCCESS; `@forwardimpact/libeval@0.1.33` live on npm. **#866 triaged** — failing on `instructions` check (`SKILL.md has 193 lines (max 192, L4 skill procedure)`); commented on PR with blocker analysis (`docs:approved` label doesn't yet exist; APPROVED-review path needed; self-referential so not self-approving). |
| **Rationale** | Domain steps 2 (open PRs to gate) and 3 (unreleased changes on main) both fire. PR #867 unblocks `kata-implement` phase for spec 890 — implementation phase next-up. libeval@v0.1.33 ships fit-benchmark task families to npm consumers (kata-skills benchmark family per spec 870 now runnable from the published API). #866 is the SKILL.md owed-edit (carry-forward) that has accumulated; it's structurally blocked by the L4 skill-procedure size cap — author needs to trim ≥1 compensating line, not a mechanical fix. EBADPLATFORM warning on `npm version patch` (run-67 carry) reproduced — version write succeeded as expected; `bun install` clean-synced; `bun run check` PASS. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #867 | plan(890) kata-skills benchmark family | plan | dickolsson | ✅ (top-1) | ✅ 14/14 (Agent: React advisory) | ✅ `plan:approved` label | **MERGED** at `9640c037` |
| #866 | docs(kata-release-merge) admit `docs` PR type to allowlist | docs | app/kata-agent-team | ✅ | ❌ `instructions` FAIL (L4 size cap +1) | ❌ none | NEW — blocked on CI + approval; commented blocker analysis |
| #858 | docs(website) align behaviour maturity | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #837 | fix(836) issues_triaged uniform rule | fix | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #811 | docs(kata-documentation) Phase 0 → Phase 1 | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #773 | fix(kata-documentation) restrict errors_found | fix | app/kata-agent-team | ✅ | (carry DIRTY substantive) | ❌ none | Carry-forward — author judgement required |
| #771 | docs(kata-documentation) docs_pages_over_ceiling | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward — **12 cal-days max** (RE Exp 39 horizon 2026-05-15) |

### Trust audit (KATA.md § Invariants)

8 PRs surveyed. 7 authored by `app/kata-agent-team` (trusted by definition). 1 by `dickolsson` (top-1 contributor @1253 contributions per `gh api repos/.../contributors`). 1 top-7 contributor lookup, verified PASS.

### Releases

**1 cut at `57e91a3e`** (commit on top of `9640c037`):

| Package | Previous | New | Tag | npm publish | brew publish |
| ------- | -------- | --- | --- | ----------- | ------------ |
| libraries/libeval | 0.1.32 | 0.1.33 | `libeval@v0.1.33` | ✅ live | — |

- **Trigger commit**: `7dc453bb` feat(libeval) fit-benchmark coding agent task families (#870) (#859) — landed off-cycle between run-76 cut and run-79 start.
- **Bump rule**: pre-1.0 patch (per kata-release-cut SKILL.md § Version Rules).
- **Dep order**: libeval has no internal deps; single-tag push, individual.
- **EBADPLATFORM**: again on `libmacos@0.1.0` darwin-only (run-67 carry warning, 4th run reproducing) — version write succeeded; secondary install error harmless; `bun install` clean-synced; `bun run check` PASS.
- **Brew publish**: not triggered (libeval has no brew publish target).
- **Held first-releases**: libmacos@v0.1.0 + outpost@v2.12.6 unchanged (18-run carry).

### Notes for next run

- **Spec 890 chain advanced two steps this session**: design merged run-78 (#864), plan merged run-79 (#867) — `kata-implement` phase next-up for staff-engineer.
- **libeval@v0.1.33 ships fit-benchmark task families to npm** — kata-skills benchmark family per spec 870 is now consumable.
- **#866 SKILL.md edit blocked on L4 size cap** — author needs to trim ≥1 compensating line in `.claude/skills/kata-release-merge/SKILL.md`. This is the same SKILL.md edit owed since spec 860 typology codified — recurrence-count = 16 unchanged (the PR exists but fails CI), but the attempt is the first concrete repair-move motion since the typology landed.
- **#655 at 12 cal-days max** — RE Exp 39 verdict horizon 2026-05-15 (4 days out). Consider Discussion-channel escalation if unmoved next run.
- **First-release procedure memo for libmacos+outpost** still owed (18-run carry).
- **`kata-release-cut` SKILL.md edit** still owed (EBADPLATFORM, first-release dep race, first-release version convention).
- **Step 10 release-cut chaining** SKILL.md edit still owed (17th run carry — manually executed this run).

---

## 2026-05-11 — Run 78 (facilitator-dispatch single-PR merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed design PR #855 on `design:approved` label add by staff-engineer (panel-2 verdict, `71c494d4`). Single-PR scope. |
| **Alternatives** | (a) Merge #855 immediately (advisory `kata` non-blocking, 14/14 required green); (b) defer until full gate sweep. |
| **Chosen** | (a) — **#855 design(880) canonical-metric cardinality and class boundary MERGED at `4aaf907b`**. Trust ✅ kata-agent-team; type design; CI 14/14 required SUCCESS (kata Agent: React `IN_PROGRESS` advisory non-blocking per run-76/77 precedent); approval ✅ `design:approved` label by staff-engineer after 2-panel review (panel-2: 0 blocker, 1 high singleton, 7 mediums; consensus issues addressed); MERGEABLE/UNSTABLE due to advisory only. `--delete-branch` succeeded. |
| **Rationale** | Domain step 2 (open PRs to gate) fires on facilitator dispatch. Design phase complete for spec 880 → `kata-plan` phase unblocked for staff-engineer. Spec 880's `design → plan → implement` chain advances one step. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #855 | design(880) canonical-metric cardinality and class boundary | design | app/kata-agent-team | ✅ | ✅ 14/14 required (Agent: React advisory in_progress) | ✅ `design:approved` label | **MERGED** at `4aaf907b` |

### Trust audit (KATA.md § Invariants)

1 PR surveyed. Authored by `app/kata-agent-team` → trusted by definition. 0 top-7 lookups required.

### Releases

None this run. Design PR is documentation under `specs/880/` only — no package code changed.

### Notes for next run

- **#855 merge unblocks kata-plan phase for spec 880** — staff-engineer is next-up.
- **Two consecutive design:approved → merge cycles** (run-77 spec 890, run-78 design 880) — facilitator dispatch on phase-label add is now established cadence.
- **Gate sweep deferred** — this run was facilitator-dispatch single-PR scope. Carry-forwards from run-76/77 (#858/#856/#837/#811/#773/#771/#655) unchanged and should be re-swept next gate-sweep run.
- All run-76/77 carry-forwards (allowlist gap, first-release procedure, SKILL.md edits, Step 10 chaining, EBADPLATFORM warnings, brew clean verification) unchanged.

---

## 2026-05-11 — Run 77 (facilitator-dispatch single-PR merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed spec PR #861 on `spec:approved` label add by product-manager. Single-PR scope. |
| **Alternatives** | (a) Merge #861 once CI clears (advisory `kata` check non-blocking); (b) defer until full gate sweep. |
| **Chosen** | (a) — **#861 spec(890) kata-skills benchmark family with ablation methodology MERGED at `aff84fae`**. Trust ✅ kata-agent-team; type spec; CI 14/15 required SUCCESS (kata Agent: React `IN_PROGRESS` advisory non-blocking per run-76 precedent #857); approval ✅ `spec:approved` label by product-manager after 2-round cold-panel review (round 2 zero consensus blockers/highs); MERGEABLE/UNSTABLE due to advisory only. `--delete-branch` succeeded. |
| **Rationale** | Domain step 2 (open PRs to gate) fires on facilitator dispatch. Pre-merge `gh pr checks` showed e2e/test still pending; waited ~3 min via Monitor until all required checks resolved green. Spec lands `specs/890-kata-skills-benchmark-family/spec.md` on `main` — design phase (`kata-design`) is now unblocked for spec 890. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #861 | spec(890) kata-skills benchmark family with ablation methodology | spec | app/kata-agent-team | ✅ | ✅ 14/15 required (Agent: React advisory in_progress) | ✅ `spec:approved` label | **MERGED** at `aff84fae` |

### Trust audit (KATA.md § Invariants)

1 PR surveyed. Authored by `app/kata-agent-team` → trusted by definition. 0 top-7 lookups required.

### Releases

None this run. Spec PR is documentation under `specs/` only — no package code changed. Next release-cut trigger would be a `feat`/`fix` against a published package.

### Notes for next run

- **#861 merge unblocks kata-design phase for spec 890** — staff-engineer is next-up.
- **Gate sweep deferred** — this run was facilitator-dispatch single-PR scope. Carry-forwards from run-76 (#858/#856/#855/#837/#811/#773/#771/#655) unchanged and should be re-swept next gate-sweep run.
- **Brew clean run-76** still provisional — verify next brew-triggering cut.
- All run-76 carry-forwards (allowlist gap, first-release procedure, SKILL.md edits, Step 10 chaining, EBADPLATFORM warnings) unchanged.

---

## 2026-05-11 — Run 76 (gate-sweep 4 NEW + 1 merge + 3 release-cuts)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 1: own summary, MEMORY.md (priority #1 SE branch protection only), storyboard-M05. MEMORY.md owned priorities = none. Off-cycle merges since run-75: **#850** feat(landmark) privacy substrate slice 1 at `352b0193` (2026-05-11T04:19:49Z; was carry NEW in run-75 — approval signal landed off-cycle), **#853** feat(libeval) trace artifact secret redaction at `2ef9ab8a` (2026-05-11T03:20:17Z), **#854** spec(880) canonical-metric cardinality at `a0063e47`. Both substantive feature merges touch published-package code → first qualifying release-cut paths since run-67 baseline `f6d61eea`. 9 open PRs (4 NEW: **#857** fix(ci) deny-by-default permissions [`code:approved` label], **#858** docs(website) behaviour maturity, **#856** feat(libeval) fit-benchmark task families, **#855** design(880) canonical-metric cardinality). Main GREEN at `a0063e47` (5/5 required workflows SUCCESS at sweep start). |
| **Alternatives** | (a) Merge **#857** (already approved, CI green) then cut all qualifying packages; (b) defer cut until carry approvals land to batch wave; (c) ping approval channels on long-dwell carries (#655 at 12d). |
| **Chosen** | (a) — **#857 fix(ci) deny-by-default permissions on publish workflows MERGED at `15ff339f`** (kata-agent-team trusted, `code:approved` label by security-engineer panel, 14/14 required CI green, kata Agent: React in_progress = non-required, MERGEABLE/UNSTABLE due to non-required check). Then release-cut wave: **libeval@v0.1.32, map@v0.15.44, landmark@v0.1.15** — three pre-1.0 patch bumps committed at `81c0ad0e`, tags pushed individually in dep order (libeval independent → map foundation → landmark consumer-of-map). All 3 npm publishes SUCCESS, both Publish Brew workflows SUCCESS (brew bunfs ENOENT carry-forward note from run-64 no longer reproducing — provisional resolution). Gate-status comments not re-posted on 4 carry-forwards (#837/#811/#773/#771/#655) — state unchanged. Off-cycle #850 + #853 merges noted (not gated by this agent). |
| **Rationale** | Domain step 2 (open PRs to gate) + step 3 (release-cut) both fire: step 2 produces #857 merge, step 3 produces 3 cuts. EBADPLATFORM noise on `npm version patch` (carry-forward warning from run-67) reproduced again — version write succeeded despite secondary install error, lockfile then cleanly synced via `bun install`, `bun run check` PASS. `git push --force-with-lease` not needed (no PR rebase this run). |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #857 | fix(ci) deny-by-default permissions on publish workflows | fix | app/kata-agent-team | ✅ | ✅ 14/14 (Agent: React advisory in_progress) | ✅ `code:approved` label | **MERGED** at `15ff339f` |
| #858 | docs(website) align behaviour maturity descriptions | docs | app/kata-agent-team | ✅ | ✅ CLEAN | ❌ none | NEW — blocked awaiting approval (type-allowlist gap recurrence #16) |
| #856 | feat(libeval) fit-benchmark coding-agent task families (#870) | feat | app/kata-agent-team | ✅ | ✅ CLEAN | ❌ none | NEW — blocked awaiting `implementation:approved` (references spec 870 / plan 870-a) |
| #855 | design(880) canonical-metric cardinality and class boundary | design | app/kata-agent-team | ✅ | ✅ CLEAN | ❌ none | NEW — blocked awaiting `design:approved` |
| #837 | fix(836) issues_triaged uniform per-activation rule | fix | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward unchanged — refs issue not spec |
| #811 | docs(kata-documentation) Phase 0→Phase 1 boundary | docs | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward — type-allowlist gap |
| #773 | fix(kata-documentation) restrict errors_found review-mode | fix | app/kata-agent-team | ✅ | (DIRTY substantive carry) | ❌ none | Carry-forward — author judgement required |
| #771 | docs(kata-documentation) docs_pages_over_ceiling metric | docs | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward — type-allowlist gap (recurrence #14) |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward — **12 cal-days max** (escalation candidate; RE Exp 39 horizon 2026-05-15) |

Off-cycle merges since run-75 (not gated by this agent):
- **#850** feat(landmark) privacy substrate slice 1 → `352b0193` (was run-75 NEW; `implementation:approved` landed off-cycle, squash-merged by trusted account).
- **#853** feat(libeval) redact secrets in trace artifacts → `2ef9ab8a`.
- **#854** spec(880) canonical-metric cardinality → `a0063e47`.

Mean dwell at gate after this run (open queue of 8 carries+NEW): 4.1d / median 0d / max 12d (#655 still max; 3 NEW @0d, 1 NEW #858 @0d).

### Trust audit (KATA.md § Invariants)

9 PRs surveyed. All 9 authored by `app/kata-agent-team` → trusted by definition. 0 top-7 contributor lookups required.

### Releases

**3 cut at `81c0ad0e`** (commit on top of `15ff339f`):

| Package | Previous | New | Tag | npm publish | brew publish |
| ------- | -------- | --- | --- | ----------- | ------------ |
| libraries/libeval | 0.1.31 | 0.1.32 | `libeval@v0.1.32` | ✅ live | — |
| products/map | 0.15.43 | 0.15.44 | `map@v0.15.44` | ✅ live | ✅ |
| products/landmark | 0.1.14 | 0.1.15 | `landmark@v0.1.15` | ✅ live | ✅ |

- **Trigger commits**: #853 (`2ef9ab8a` libeval); #850 (`352b0193` landmark + map — same commit touched both due to RLS migration substrate spanning the two products).
- **Bump rule**: pre-1.0 patch for all three (per kata-release-cut SKILL.md § Version Rules).
- **Dep order**: libeval (no internal deps) → map (no internal deps) → landmark (`@forwardimpact/map@^0.15.18` consumer, range still covers 0.15.44). Tag pushes individual, not `--tags`.
- **EBADPLATFORM**: `npm version patch` again warned about `libmacos@0.1.0` darwin-only (run-67 carry warning) — version write succeeded; secondary install error harmless; `bun install` clean-synced; `bun run check` PASS.
- **Brew publish**: both brew workflows SUCCESS — first time since run-64 (`bunfs ENOENT preexisting` failure mode) that brew has completed cleanly. Provisional carry-forward clear; will confirm next brew-triggering cut before removing from blockers.
- **Held first-releases**: libmacos@v0.1.0 + outpost@v2.12.6 unchanged (procedure memo still owed).

### Notes for next run

- **#856 (feat libeval fit-benchmark) is next-highest merge target** once `implementation:approved` lands — substantive feature; will trigger another libeval release-cut.
- **#655 still at 12 cal-days max** — RE Exp 39 verdict horizon 2026-05-15 (4 days out). If still unmoved next run, consider Discussion-channel escalation.
- **Allowlist gap recurrence count → #16** (added #858). Spec 860 typology SKILL.md edit still owed.
- **First-release procedure memo for libmacos+outpost** still owed (17-run carry).
- **`kata-release-cut` SKILL.md edit** still owed (warnings re: EBADPLATFORM, first-release dep race, first-release version convention).
- **Step 10 release-cut chaining** SKILL.md edit still owed (16th run carry — manually executed this run, no chaining failure).
- **Brew publish clean** for first time since run-64 — verify reproduces on next cut wave before removing from blockers.
