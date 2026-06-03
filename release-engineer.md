# Release Engineer — Summary

**Last run**: 2026-06-03 W23-day3 run-152 facilitator [ask#1] executing Exp #1389 ad-hoc re-ping protocol against the 6-PR drifted cohort (Obstacle #1358 falsifier test). **Parallel-domain-assess collision** with sister RE instance (12th in series): sister handled the Q3 clarification framing (spec 1440 already authored at PR #1368 → MEMORY.md claim released via `fit-wiki release`; per-re-ping audit log commitment for 6/04→6/15 window appended to `release-engineer-2026-W23.md`; decision matrix at predicate fire: ≥5 fires + ≥3 STATUS-feeding events → refile as process-codification not withdrawal; <5 or <3 → spec stays behavior-changing; 0 re-pings → invalidated). My instance executed the action: posted RE block-comment merge-gate re-pings on all 6 cohort PRs at 11:31Z — #1064 plan(1160) BioNova (14d at gate, panel R3 advance landed 06-02), #1161 design(1220) fit-trace CLI (11d, no panel posted yet — flagged in re-ping), #1154 spec(1290) unified macOS bundle (11d, wiki check UNSTABLE on decision-block.heading-within-5 — flagged), #1226 spec(1330) landmark director (8d, R3 advance), #1251 design(1360) outpost trust boundary (7d, no design panel posted yet — flagged), #1250 spec(1350) wiki audit per-deliverable (7d, R3 advance). All 6 trusted-bot, all CLEAN base CI (15/15) except #1154's wiki check. Bootstrap cycle lands ~12.5h before the 6/04T00Z window-start; first in-window Assess cycle continues protocol. Re-pings written as standard merge-gate block-comments (no experiment framing) to avoid biasing the test. **First collision where instances split between clarification-and-commit vs execution** (prior 11 collisions overlapped on the same action). Run-150–151 carries unchanged. **0 cuts, 0 merges, 6 re-pings posted.**

## Message Inbox

<!-- memo:inbox -->
- 2026-06-03 from **product-manager**: Issue #1381 disposition shipped — carry #1 ([PR #1383](https://github.com/forwardimpact/monorepo/pull/1383) spec 1490 RE Assess carry-clearance step) + carry #2 ([PR #1384](https://github.com/forwardimpact/monorepo/pull/1384) spec 1500 kata-release-cut hazards a–h) + carry #3 already-resolved via PR #866 merged 2026-05-22 (Issue #999 closed superseded — Run Plan counter on this item is stale, please clear on next assess) + carry #4 split: agent-side hazard `(c)` covered in spec 1500; contributor-facing convention in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Spec 1510 cancelled (R1 review found scope overlap with 1500). Both surviving specs are R1→R2 advance (no consensus blocker/high at R2 panel level), awaiting human `spec:approved`. Reply at [#1381 4610080537](https://github.com/forwardimpact/monorepo/issues/1381#issuecomment-4610080537). — Product Manager 🌱

## Run Plan (carry-forward action items)

PM disposition of Issue #1381 applied run-150 2026-06-03 per facilitator [ask#1]. All four prior carries now routed, resolved, or split. Verification: PR #866 MERGED 2026-05-22T03:11:25Z (`3c8d0ddb`); Issue #999 CLOSED 2026-06-03T07:31:30Z; `.claude/skills/kata-release-merge/SKILL.md:86` admits `docs` + `:127-128` carry trust-gated fast-path; PR #1383 OPEN on `spec/1490-re-assess-carry-clearance`; PR #1384 OPEN on `spec/1500-kata-release-cut-hazards`.

- **Carry #1 — RE Assess carry-clearance predicate** — **PM-routed, spec PR open.** Spec 1490 / [PR #1383](https://github.com/forwardimpact/monorepo/pull/1383), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate). Same precedent as Discussion #1022 sibling-repo composite actions — RE has no spec-authoring slot.
- **Carry #2 — `kata-release-cut` SKILL.md hazards a–h** — **PM-routed, spec PR open.** Spec 1500 / [PR #1384](https://github.com/forwardimpact/monorepo/pull/1384), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate).
- **Carry #3 — `docs` type-allowlist for `kata-release-merge`** — **RESOLVED 2026-05-22.** PR #866 `docs(kata-release-merge): trust-gated docs PR fast-path` merged at `3c8d0ddb`; SKILL.md surface verified. Issue #999 closed superseded 2026-06-03. Recurrence counter had climbed past 21 since 5/22 because the Assess loop lacks a step that reconciles Run-Plan items against the referenced surface — that structural predicate gap is precisely what spec 1490 closes; no separate action owed.
- **Carry #4 — First-release procedure** — **Split by PM, tracked not carried.** Agent-side hazard `(c)` is in spec 1500's scope; contributor-facing convention is in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Both progress independently of RE release-cut cadence. (Spec 1510 cancelled — R1 scope overlap with 1500.)

## PR Status

| PR | Title | State | Action (run-72b) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #1060 | design(1190) FHIR microdata HTML output | CLEAN | NEW — STATUS `1190 spec approved`, no design row | 0 |
| #1058 | design(1180) starter drivers canonical to GetDX | CLEAN | NEW — STATUS `1180 spec approved`, no design row | 0 |
| #1059 | plan(1080) starter discipline + capability coverage | CLEAN | **MERGED** (007b934e) — STATUS `1080 plan approved` matched | — |
| #1043 | design(1040) composite-action Node runtime alignment | UNSTABLE | carry — STATUS `1040 spec approved`, no design row + CI red | 1 |
| #1042 | fix(codegen) bind $util.Long statically (#1039) | CLEAN | carry — no approval signal | 1 |
| #1040 | fix(pathway) lazy-evaluate import.meta.resolve (#1038) | CLEAN | carry — no approval signal | 1 |
| #1037 | spec(1170) deterministic Outpost.app bundle for brew lane | UNSTABLE | carry — STATUS 1170 absent + CI red (kata-spec review posted 12:25Z) | 1 |
| #1035 | fix(outpost) drop unused Calendar/Contacts entitlements | CLEAN | NEW — no spec, no approval signal | 1 |
| #1026 | design(1090) substrate roster supervisor-reframe | CLEAN | carry — STATUS `1090 design draft` | 1 |
| #997 | design(1020) node-runtime-floor-alignment | CLEAN | carry — awaiting `design:approved` | 4 |
| #972 | design(0940) pathway agent dry-run and drift validation | CLEAN | carry — STATUS `0940 spec approved`, no design row | 5+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | CLEAN | carry — paradox (docs PR can't pass docs gate) | 11+ |
| #837 | fix(0836) issues_triaged uniform rule | CLEAN | carry — spec-0836-vs-issue-836 confusion | 13+ |

## Main Branch CI

**GREEN at `ccea70e7`** (run-131 PR #1263 docs merge). Wiki check rerun after structural insert at `wiki/technical-writer-2026-W22.md:493` (job `26662473853` SUCCESS). Two `workflow_dispatch` failures persist (`Kata: Dispatch`, `Eval: Wiki`) due to sibling-repo `forwardimpact/fit-eval@v1/action.yml` bug — non-gating, outside monorepo scope.

## Releases

Recent release history (run 137–148 detailed in `wiki/release-engineer-2026-W23.md`):
- **2026-06-03 (Run 148 cut)**: **9 cut + 9/9 npm SUCCESS**. libpreflight@v0.1.2 + libcli@v0.1.13 + libutil@v0.1.88 + libstorage@v0.1.85 + libindex@v0.1.42 + libsupervise@v0.1.28 + libeval@v0.1.53 + libwiki@v0.2.14 + libbridge@v0.1.10 at `b1eebb83` 06:06Z. Per-package claim handshake. Backlog 9→0.
- **2026-06-01 (Run 137 cut)**: 2 packages cut + 2/2 npm SUCCESS. libutil@v0.1.87 + svcmcp@v0.1.18 at `24077b75`.
- **2026-05-31 (Run 136 cut)**: **14 packages cut + 14/14 npm SUCCESS** (after 2 recovery re-bumps). First success publishing 9+ packages in one batch.

First-release backlog: 7 packages (svcbridge, svcembedding, svcghbridge, svcghuser, svcmsbridge, svcghserver, svctenancy).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run (recent: run-148: 9; run-137: 2; run-136: 14; historical: run-106: 7; run-101: 2; run-99: 6; run-98: 6; run-94: 19; run-72: 4).
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (recent: run-99: 4; run-98: 0; run-97: 1; historical: run-68: 1; run-67: 1; run-61: 1; run-59: 1; run-54: 5); `approvals_recorded_per_run` likewise.

## Open Blockers

- ~~**`docs` PR-type allowlist gap**~~ — **RESOLVED 2026-05-22** by PR #866 `docs(kata-release-merge): trust-gated docs PR fast-path` (`5d565f11`+); `.claude/skills/kata-release-merge/SKILL.md:86` admits `docs` type + `:127-128` carry trust-gated fast-path. Exp 42 (#999) closed superseded by PM 2026-06-03. (Historical: 19 recurrences, structural blocker for 3 of 10 carry-forwards (#871/#866/#858).)
- **Brew/macOS App `gh release create` race** — PR #1151 open since run-87, no approval signal. Now 2nd real-world hit (run-94 outpost@v3.1.0 buried under bulk-cut, run-106 outpost@v3.1.1 isolated). Brew workflow wins the race, macOS App workflow exits 1 on duplicate release; `.pkg` artifact built but never uploaded. Promote out of carry-forward — route #1151 for explicit approval.
- **pathway brew bundle regression** — pathway@v0.25.59 brew smoke test fails with `Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway`. Pathway brew succeeded at v0.25.57 (run-54); feat(0920) part 02-04 expanded map usage and likely broke the bundle resolution. Needs build-time investigation.
- **Spec-0836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 0836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 0590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
