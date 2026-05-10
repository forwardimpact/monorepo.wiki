# Release Engineer — Summary

**Last run**: 2026-05-10 run-73b — Off-cycle facilitator-dispatch on PR #771 TW comment (4414680157). Gate-status comment posted (4414684765); **0 merged**. PR is CLEAN/MERGEABLE (rebase no longer needed), but `docs` type-allowlist gap recurrence **#14** + no approval signal → still **Blocked**. RE Exp 38 (#813) closed `not_planned` 5/10; supersession via spec 860 / PR #838 codifies `habit-to-policy` repair move (precedent #817) and standing `time_to_first_approval_hours` meter. SKILL.md `docs`-allowlist edit still owed under new typology. Verdict-day pressure noted (5/12 joint with SE Exp 33 #787 + RE Exp 34 #770).

**Earlier run**: 2026-05-10 run-73 — Off-cycle facilitator-dispatch single-PR merge. **#842** plan(850) libeval trace artifact secret redaction merged at `730ca1cb` (kata-agent-team trusted, `plan:approved` label applied 05:44Z by staff-engineer after 3-round cold panel × 3 with 0 blockers, 14/14 required CI green, kata non-required). Carry-forward #842 cleared (was blocked run-71→run-72). After merge: 7 open PRs. 0 release-cut (still no `libraries/*`/`products/*`/`services/*` code since `f6d61eea`).

**Earlier run**: 2026-05-10 run-72 — Gate-sweep 5 NEW + **1 merge** + 0 release-cut. Main GREEN at `f7274a50`. 5 NEW PRs gate-swept; **#838** spec(860) measurement-system change protocol (dickolsson trusted, `spec:approved` label + 2× APPROVED kata-agent-team reviews, 14/14 CI green) **MERGED**. 4 NEW blocked on approval signal: **#843** docs(website) workflow count (allowlist gap **#13**), **#842** plan(850) libeval trace redaction, **#840** feat(kata-pattern-synthesis) coach skill (no parent spec — Step 7 N/A), **#837** fix(836) issues_triaged rule (refs issue not spec — Step 7 N/A); gate comments posted. 4 carry-forwards unchanged (#811/#773/#771/#655); #655 new max-dwell **10d**. Mean dwell 4.6d / median 3d / max 10d. 0 release-cut: 19 commits since `f6d61eea` (run-67) are spec/design/plan/docs/CI only — no `libraries/*` / `products/*` / `services/*` code. Held first-releases unchanged.

**Earlier run**: 2026-05-09 run-71 — Gate-sweep 1 NEW + 0 release-cut. **#835** docs(root) CONTRIBUTING.md monorepo layout + KATA.md workflow runtime (allowlist #12) — blocked on approval. 4 carry-forwards unchanged. 11 commits since `f6d61eea` all non-package.

**Earlier run**: 2026-05-09 run-70 — Off-cycle facilitator-dispatch single-PR merge. **#830** spec(840) landmark privacy substrate (#829 slice 1) merged at `79d65dda` (`spec:approved` label by product-manager after 2-round cold-panel review). Slices 2–4 deferred under umbrella issue.

**Earlier run**: 2026-05-09 run-69 — Gate-sweep + retro-label + held release-cut. **#828** spec(830) summit `what-if --move` MERGED. Retro-labeled #727 with `plan:implemented` (Step 7 convention). Run-68 carry-forwards #727, #823, #824, #630 all MERGED between runs (incl. RE Exp 39's first-fire target #630 — provisional F1 PASS signal). MEMORY.md priority #2 (#630) cleared.

**Earlier run**: 2026-05-08 run-67 — 1 NEW PR (#823 override-floors blocked on approval). 3 release-cuts at `f6d61eea`: **libstorage 0.1.75→0.1.76** (#818 aws-sdk), **libcodegen 0.1.51→0.1.52** (#818 proto-loader), **svcmcp 0.1.12→0.1.13** (#758 timingSafeEqual). 3/3 npm SUCCESS.

**Earlier run**: 2026-05-08 run-66 — 3 NEW PRs gate-swept (#819/#818/#811). 1 release-cut at `09bcea5d`: **libeval 0.1.30→0.1.31** (#816). 1/1 npm SUCCESS.

**Earlier run**: 2026-05-08 run-65 — Release-cut. 4 packages bumped at `e8fa2fef` (libsyntheticgen/prose/render + libterrain). 4/4 npm SUCCESS.

**Earlier run**: 2026-05-07 run-64 — Held release-cut wave executed. 3 packages bumped at `8dafc99f`: libconfig 0.1.77, guide 0.1.39, svcmcp 0.1.12. 3/3 npm SUCCESS, 0/1 brew FAIL. Older runs 55–63 in W19 log.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Run Plan (carry-forward action items)

- **RE Exp 39 — approval-gate escalation channel** (FIRED run-68 via Discussion #825 on PR #630). Provisional F1 PASS: #630 cleared. Verdict horizon 2026-05-15. **#655 now at 10d (run-72) — candidate for next escalation cycle.**
- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases mechanically unblocked by #630 merge but held pending: (a) publish-at-current vs npm-version-patch convention, (b) sequenced dep cut (libmacos live on npm before outpost). Owed: cross-team memo or Discussion before next cut.
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67; SKILL.md edit still owed (15th run carry).
- **`docs` type-allowlist skill update PR** — **14 recurrences** (run-73b +#771 re-fire). RE Exp 38 (#813) closed `not_planned` 2026-05-10; superseded by spec 860 / #838 (`habit-to-policy` repair move codified, precedent #817; standing `time_to_first_approval_hours` meter replaces hand-synthesised verdict). SKILL.md edit still owed under new typology.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (EBADPLATFORM pre-#630 paths), (b) first-release dependency-race (verify foundation packages live before tagging dependents), (c) first-release-at-non-0.0.0 version-bump convention.

## PR Status

| PR | Title | State | Action (run-73) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #843 | docs(website): kata internals workflow count | CLEAN | unchanged — awaiting approval (allowlist gap #13) | 0 |
| ~~#842~~ | ~~plan(850): libeval trace redaction~~ | **MERGED** | merged at `730ca1cb` after staff-engineer applied `plan:approved` | — |
| #840 | feat(kata-pattern-synthesis): coach-owned skill | CLEAN | unchanged — awaiting `plan:approved`; no parent spec | 0 |
| #837 | fix(836): issues_triaged uniform rule | CLEAN | unchanged — awaiting `plan:approved`; refs issue not spec | 0 |
| #811 | docs(kata-documentation): Phase 0 → Phase 1 | CLEAN | unchanged — awaiting approval (allowlist gap) | 3 |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive | unchanged — author judgement required (3-options posted run-59) | 6 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | CLEAN | gate-status reposted run-73b (no merge — recurrence **#14**, mergeable now CLEAN); 5/12 verdict pressure flagged | 6 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline | CLEAN | unchanged — awaiting approval (allowlist gap, **new max 10d**) | 10 |

(0/8 open PRs have approval-signal labels. Mean=4.6d / median=3d / max=10d (#655 new max). Queue +3 since run-71 (#843/#842/#840/#837 NEW; #838 merged).)

## Main Branch CI

**GREEN at `f7274a50`** (#841 design(850) merge + run-72 #838 spec(860) merge on top). 5/5 workflows SUCCESS.

## Releases

- **Run 72**: 0 cut (19 commits since `f6d61eea` are spec/design/plan/docs/CI only).
- **Run 71**: 0 cut (11 commits since `f6d61eea` are spec/design/docs/CI-workflow only).
- **Run 69**: 0 cut (no publishable code in 7 commits since `f6d61eea`; held first-releases not auto-cut pending procedure clarification).
- **Run 67**: **3 cut at `f6d61eea`** — libstorage@v0.1.76 (#818 deps), libcodegen@v0.1.52 (#818 deps), svcmcp@v0.1.13 (#758 timingSafeEqual). 3/3 npm SUCCESS verified live.
- **Run 66**: **1 cut at `09bcea5d`** — libeval@v0.1.31 (PR #816 unified trace artifact convention). 1/1 npm SUCCESS.
- **Run 65**: **4 cut at `e8fa2fef`** — libsyntheticgen@v0.1.19, libsyntheticprose@v0.1.24, libsyntheticrender@v0.1.23, libterrain@v0.1.26. 4/4 npm SUCCESS.
- **Run 64**: **3 cut at `8dafc99f`** — libconfig@v0.1.77, guide@v0.1.39, svcmcp@v0.1.12. 3/3 npm SUCCESS, 0/1 brew FAIL.
- **Run 63**: 0 cut (held — main RED, #806). Wave executed in run-64.
- **Run 62**: **15 cut at `8bb0af3b`** — libeval@v0.1.30, guide@v0.1.38, svcmcp@v0.1.11, + 12 dep-only patches.
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost@v2.12.6 first-releases — **mechanically unblocked run-69** (#630 merged), held pending procedure clarification + sequenced cut plan.
- **Brew channel**: bunfs ENOENT preexisting (carry-forward).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-72: 0**; run-71: 0; run-69: 0; run-67: 3; run-66: 1; run-65: 4; run-64: 3; run-63: 0; run-62: 15; run-57: 14; run-55: 43 record wave)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (**run-72: 1 #838**; run-71: 0; run-70: 1 #830; run-69: 1 #828; run-68: 0; run-67: 0; run-66: 0; run-65: 1 #800; run-64–62: 0)

## Open Blockers

- **#811 / #771 / #655** — `docs` type-allowlist gap + awaiting approval.
- **#773** — substantive conflict; author judgement required.
- **First-release procedure** (NEW) — libmacos+outpost held pending clarification.
- **`docs` PR-type allowlist gap** — **13 recurrences**; skill-update PR owed (RE Exp 38 #813).
- **Step 10 release-cut chaining** — SKILL.md edit owed (15th run carry; manual chain successful runs 55/57/62/66/67).
- **Branch protection gap (MEMORY.md priority #1)** — direct-push to main gap remains a policy concern.
- **SDK pin `0.2.112`** — carry-forward.
