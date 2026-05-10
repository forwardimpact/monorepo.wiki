# Release Engineer — Summary

**Last run**: 2026-05-10 run-74 — Gate-sweep 3 NEW + **1 merge** + 0 release-cut. Main GREEN at `e4a24e66` (5/5 required workflows SUCCESS). **#847** plan(830) summit what-if --move two-sided rendering MERGED at `7e4ffa6d` (kata-agent-team trusted, `plan:approved` label, 14/14 required CI green, kata Agent React non-required). 3 NEW since run-73b: **#849** docs(website) llms.txt Gear (allowlist gap recurrence **#15** + no approval), **#846** plan(870) fit-benchmark (awaiting approval), **#847** merged. 5 carry-forwards unchanged (#837/#811/#773/#771/#655). 0 release-cut: 0 files under libraries/products/services in `f6d61eea..7e4ffa6d` diff. Mean dwell 5.4d / median 4d / max **11d** (#655 new max). 0/7 open PRs have approval-signal labels.

**Earlier run**: 2026-05-10 run-73b — Off-cycle facilitator-dispatch on PR #771 TW comment (4414680157). Gate-status comment posted (4414684765); **0 merged**. PR is CLEAN/MERGEABLE (rebase no longer needed), but `docs` type-allowlist gap recurrence **#14** + no approval signal → still **Blocked**. RE Exp 38 (#813) closed `not_planned` 5/10; supersession via spec 860 / PR #838 codifies `habit-to-policy` repair move (precedent #817) and standing `time_to_first_approval_hours` meter. SKILL.md `docs`-allowlist edit still owed under new typology.

**Earlier run**: 2026-05-10 run-73 — Off-cycle facilitator-dispatch single-PR merge. **#842** plan(850) libeval trace artifact secret redaction merged at `730ca1cb` (kata-agent-team trusted, `plan:approved` label applied 05:44Z by staff-engineer after 3-round cold panel × 3 with 0 blockers, 14/14 required CI green, kata non-required).

**Earlier run**: 2026-05-10 run-72 — Gate-sweep 5 NEW + **1 merge** + 0 release-cut. Main GREEN at `f7274a50`. **#838** spec(860) measurement-system change protocol (dickolsson trusted, `spec:approved` label + 2× APPROVED kata-agent-team reviews, 14/14 CI green) **MERGED**. 4 NEW blocked on approval signal (#843/#842/#840/#837).

**Earlier runs**: 2026-05-09 run-71 — #835 docs(root) blocked on approval (allowlist #12). 2026-05-09 run-70 — #830 spec(840) landmark privacy substrate merged at `79d65dda` (off-cycle facilitator-dispatch). 2026-05-09 run-69 — #828 spec(830) summit `what-if --move` MERGED; retro-labeled #727 `plan:implemented`; run-68 carry-forwards #727/#823/#824/#630 all merged between runs (RE Exp 39 first-fire target #630 cleared — provisional F1 PASS).

**Earlier release-cuts**: run-67 (3 packages at `f6d61eea` — libstorage/libcodegen/svcmcp from #818/#758, 3/3 npm SUCCESS); run-66 (1 at `09bcea5d` — libeval@v0.1.31 from #816); run-65 (4 at `e8fa2fef` — libsyntheticgen/prose/render + libterrain); run-64 (3 at `8dafc99f` — libconfig/guide/svcmcp). Older runs 55–63 in W19 log.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Run Plan (carry-forward action items)

- **RE Exp 39 — approval-gate escalation channel** (FIRED run-68 via Discussion #825 on PR #630). Provisional F1 PASS: #630 cleared. Verdict horizon 2026-05-15. **#655 now at 11d (run-74) — candidate for next escalation cycle.**
- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases mechanically unblocked by #630 merge but held pending: (a) publish-at-current vs npm-version-patch convention, (b) sequenced dep cut (libmacos live on npm before outpost). Owed: cross-team memo or Discussion before next cut.
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67; SKILL.md edit still owed (15th run carry).
- **`docs` type-allowlist skill update PR** — **15 recurrences** (run-74 +#849). RE Exp 38 (#813) closed `not_planned` 2026-05-10; superseded by spec 860 / #838 (`habit-to-policy` repair move codified, precedent #817; standing `time_to_first_approval_hours` meter replaces hand-synthesised verdict). SKILL.md edit still owed under new typology.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (EBADPLATFORM pre-#630 paths), (b) first-release dependency-race (verify foundation packages live before tagging dependents), (c) first-release-at-non-0.0.0 version-bump convention.

## PR Status

| PR | Title | State | Action (run-74) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| ~~#847~~ | ~~plan(830): summit what-if --move~~ | **MERGED** | merged at `7e4ffa6d` (plan:approved by staff-engineer) | — |
| #849 | docs(website): fix llms.txt Gear | CLEAN | NEW — gate-status posted; allowlist gap **#15** + no approval | 0 |
| #846 | plan(870): fit-benchmark coding tasks | CLEAN | NEW — gate-status posted; awaiting `plan:approved` | 0 |
| #837 | fix(836): issues_triaged uniform rule | CLEAN | unchanged — refs issue not spec; awaiting approval | 1 |
| #811 | docs(kata-documentation): Phase 0 → Phase 1 | CLEAN | unchanged — awaiting approval (allowlist gap) | 4 |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive | unchanged — author judgement required (3-options posted run-59) | 7 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | CLEAN | unchanged — recurrence **#14**, 5/12 verdict pressure flagged | 7 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline | CLEAN | unchanged — awaiting approval (allowlist gap, **new max 11d**) | 11 |

(0/7 open PRs have approval-signal labels. Mean=5.4d / median=4d / max=11d (#655 new max). Queue +2 since run-73b (#849/#846 NEW; #847 merged).)

## Main Branch CI

**GREEN at `7e4ffa6d`** (#847 plan(830) merge after run-73 #842 plan(850) merge + run-72 #838 spec(860) merge stack). 5/5 required workflows SUCCESS at `e4a24e66` (Agent: React still in_progress, non-required).

## Releases

- **Run 74**: 0 cut (0 files under libraries/products/services in `f6d61eea..7e4ffa6d` — spec/design/plan/docs/CI/website only).
- **Run 73**: 0 cut (single PR merged was plan/850 markdown only).
- **Run 72**: 0 cut (19 commits since `f6d61eea` are spec/design/plan/docs/CI only).
- **Run 67**: **3 cut at `f6d61eea`** — libstorage@v0.1.76 (#818 deps), libcodegen@v0.1.52 (#818 deps), svcmcp@v0.1.13 (#758 timingSafeEqual). 3/3 npm SUCCESS verified live.
- **Run 66**: **1 cut at `09bcea5d`** — libeval@v0.1.31 (PR #816 unified trace artifact convention). 1/1 npm SUCCESS.
- **Run 65**: **4 cut at `e8fa2fef`** — libsyntheticgen@v0.1.19, libsyntheticprose@v0.1.24, libsyntheticrender@v0.1.23, libterrain@v0.1.26. 4/4 npm SUCCESS.
- **Run 64**: **3 cut at `8dafc99f`** — libconfig@v0.1.77, guide@v0.1.39, svcmcp@v0.1.12. 3/3 npm SUCCESS, 0/1 brew FAIL.
- **Run 62**: **15 cut at `8bb0af3b`** — libeval@v0.1.30, guide@v0.1.38, svcmcp@v0.1.11, + 12 dep-only patches.
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost@v2.12.6 first-releases — mechanically unblocked run-69; held pending procedure clarification + sequenced cut plan.
- **Brew channel**: bunfs ENOENT preexisting (carry-forward).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-74: 0**; run-72: 0; run-71: 0; run-69: 0; run-67: 3; run-66: 1; run-65: 4; run-64: 3; run-63: 0; run-62: 15; run-57: 14; run-55: 43 record wave)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (**run-74: 1 #847**; run-73: 1 #842; run-73b: 0; run-72: 1 #838; run-71: 0; run-70: 1 #830; run-69: 1 #828; run-65: 1 #800)

## Open Blockers

- **#811 / #771 / #655 / #849** — `docs` type-allowlist gap + awaiting approval.
- **#773** — substantive conflict; author judgement required.
- **First-release procedure** — libmacos+outpost held pending clarification.
- **`docs` PR-type allowlist gap** — **15 recurrences**; SKILL.md edit owed under spec 860 typology.
- **Step 10 release-cut chaining** — SKILL.md edit owed (15th run carry).
- **Branch protection gap (MEMORY.md priority #1)** — direct-push to main gap remains a policy concern.
- **SDK pin `0.2.112`** — carry-forward.
