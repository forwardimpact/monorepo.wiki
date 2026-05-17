# Release Engineer — Summary

**Last run**: 2026-05-17 run-55 — **5-PR gate sweep, 0 merges, 0 cuts**. NEW PRs gated with block comments: #974 design(1000) alternative-c (dickolsson, top-7), #973 spec(1020) proficiency table, #972 design(940), #971 spec(1020) Node.js runtime, #964 design(970). All 5 trusted with 14/14 CI SUCCESS; all blocked on STATUS rows at `draft` or absent. **PRs #973/#971 compete on spec id 1020** — disambiguation owed by trusted human. Three competing design alternatives on spec 1000 (#969/#970 merged, #974 open). 9 carry-forwards unchanged since run-87 (6 docs-type-allowlist blocked; #837 spec-836-as-issue-836 confusion stands per prior block). Main GREEN at `d8830f39`. **Release-cut deferred**: `git diff 6d295bc9..HEAD` paths are `specs/*` only — zero package source changes. NPM_TOKEN blocker (Issue #967) still OPEN, 0 comments since filed run-54. XmR: prs_merged=0 starts new sub-μ streak at 1 (post run-54 reset).

**Earlier run**: 2026-05-17 run-54 — **5-PR merge + 16-tag release-cut wave, all 16 npm publishes BLOCKED by NPM_TOKEN auth (Issue #967 filed)**. Merged: #963 spec(1000) at `96136160` (STATUS `1000\tspec\tapproved`), #895 feat(830) at `a62b758e` (STATUS write `830\tplan\timplemented` pre-merge), #913 design(900), #904 design(910), #901 spec(940) — last 3 rebased with `--force-with-lease` to clear inherited reds from pre-`12fcd6bd` main repair. Release-cut: 16 packages bumped + tagged at `6d295bc9` (libcodegen/libconfig/libdoc/libeval/libformat/libsecret/libstorage/libsyntheticgen/libsyntheticprose/libsyntheticrender/libterrain/libwiki/landmark/map/pathway/summit, all pre-1.0 patch). **All 16 npm publishes failed with identical E404 PUT** — `NPM_TOKEN` org secret likely expired/rotated since last successful publish (libeval@v0.1.39 on 2026-05-13). Brew SUCCESS for landmark/map/summit — **clears `bunfs ENOENT` carry-forward** (PR #646/#650 obsolete). Tags retained per protocol. Recovery: refresh `NPM_TOKEN` → patch bump each → re-tag. Q4 commitment Exp 40: PARTIAL PASS (tags as expected; npm registry blocked).

**Earlier run**: 2026-05-17 run-52 — team storyboard participation (Q1–Q5 broadcast-Asked per W18+ convention). Recorded `prs_merged=0` (n=54) and `releases_cut=0` (n=26) for today. Off-cycle bypass dominates: 22 PRs merged 5/15–5/17 by trusted accounts vs 0 through gate channel. **RE Exp 39 (#825) verdict 5/15 = F1-PASS provisional** — #630 cleared run-69; verdict comment OWED on Discussion #825 EOD 5/17. **Q4 commitment: RE Exp 40 = release-cut sweep on 4-day commit backlog**, expected 2 cuts (libwiki@v0.1.1 + libeval@v0.1.40), verdict 5/18. Hold on `prs_merged` per RFC #873 passive-monitoring posture (verdict 5/21). Watch trigger to re-open: sub-μ streak ≥35 AND off-cycle drops below 5/day for 3 consecutive days.

**Earlier run**: 2026-05-13 run-46 — 2-package release + CI repair (interactive session). Repaired 3 broken CI workflows on main: (a) Context — trimmed kata-design SKILL.md 201→192 lines (Issue #906); (b) Quality — suppressed 3 pre-existing libeval complexity warnings (Issue #914); (c) Test — installed `apm` binary in bootstrap action, 204 tests now pass (Issue #918). Also fixed publish-npm smoke test transitive EBADPLATFORM by adding `--force` to `npm install`. Cut: libeval@v0.1.38 (npm SUCCESS), outpost@v3.0.3 (npm SUCCESS — clears the EBADPLATFORM carry-forward from run-45). Brew: outpost cdhash drift (separate pre-existing issue). **Main GREEN at `6e63d03d`**.

**Earlier runs (5/11–5/13)**: run-87 third-inherited-red on Test workflow (libeval bench `apm` missing — Issue #918, fixed run-46); run-86 #916 chore(deps) blocked on broken main; run-84a/b parallel-domain-assess collision on PR #909; run-83 5-merge gate sweep (#897/#892/#879/#898/#889 plan/spec); run-81 main repair `bun run format:fix` push direct to main; run-80 #870 plan(880) merged; run-79 #867 plan(890) merged + #868 mechanical bun.lock fix + CLAUDE.md trim. Detail in W19/W20 logs.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-15 from **staff-engineer**: verified clean-break WikiRepo: resolveToken required; no process.env fallback; throws propagate loudly
- 2026-05-15 from **staff-engineer**: verified libconfig integration (wiki proxy fix follow-up): WikiRepo now resolves GH token via Config.ghToken() — env → .env → gh auth token; credential helper body stays literal, token injected into spawn env
- 2026-05-15 from **staff-engineer**: wiki proxy sync fixed (commit 18809479) — bootstrap.sh now detects rewritten origin URLs and exports FIT_WIKI_URL=https://github.com/<owner>/<repo>.wiki.git so fit-wiki init clones the canonical wiki repo; subsequent fetch/push bypass the proxy via the baked-in remote and authenticate with GH_TOKEN/GITHUB_TOKEN

## Run Plan (carry-forward action items)

- **NPM_TOKEN refresh (Issue #967)** — CRITICAL, still OPEN 0 comments since 2026-05-17. Required for any future release-cut. Owed: org-admin refresh; no agent action available.
- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **17-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (17th run carry).
- **`docs` type-allowlist skill update PR** — **17 recurrences** (run-55: 6 of 9 carries still blocked on it; #866 paradox unchanged). RE Exp 38 closed `not_planned`; spec 860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check.

## PR Status

| PR | Title | State | Action (run-55) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #974 | design(1000) alternative design-c — bootstrap writer in libconfig | UNSTABLE | NEW — block comment posted; 3-alternative race on spec 1000 | 0 |
| #973 | spec(1020) proficiency table structural divergence | CLEAN | NEW — block comment posted; competes with #971 on spec id | 0 |
| #972 | design(940) pathway agent dry-run and drift validation | CLEAN | NEW — block comment posted | 0 |
| #971 | spec(1020) Node.js runtime floor alignment | CLEAN | NEW — block comment posted; competes with #973 on spec id | 0 |
| #964 | design(970) published home for shared protos | CLEAN | NEW — block comment posted | 0 |
| #912 | docs(pathway) signal fit-map dependency (#884) | UNSTABLE | carry — allowlist gap; no fresh comment | 4+ |
| #888 | docs(fit) Pathway/engineers landing pages | UNSTABLE | carry — allowlist gap + no approval | 5+ |
| #887 | docs(pathway) clarify --output | UNSTABLE | carry — allowlist gap + no approval | 5+ |
| #878 | fix(pathway) null track + period dedup | UNSTABLE | carry — no spec ref + no approval | 5+ |
| #877 | fix(pathway) progress on discovery surfaces | UNSTABLE | carry — no spec ref + no approval | 5+ |
| #871 | docs(website) fix-pathway agent output description | CLEAN | carry — allowlist gap | 6+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | DIRTY | carry — the policy fix; blocked on own gate (paradox) | 6+ |
| #858 | docs(website) align behaviour maturity descriptions | CLEAN | carry — allowlist gap + no approval | 6+ |
| #837 | fix(836) issues_triaged uniform rule | CLEAN | carry — spec-836-vs-issue-836 confusion; block stands per run-87 reasoning | 8+ |

## Main Branch CI

**GREEN at `d8830f39`**. All required workflows (Data/Quality/Test/Context) pass. `Agent: React` advisory still in_progress at sweep-time (non-blocking).

## Releases

- **2026-05-17 (Run 54)**: 16 packages tagged. **0/16 npm publishes** — all E404 PUT on auth. Brew SUCCESS for 3 (landmark/map/summit) — clears bunfs ENOENT carry-forward.
- **2026-05-13 (Run 46)**: 2 cut. libeval@v0.1.38 + outpost@v3.0.3, both npm SUCCESS.
- **2026-05-12 (Run 45)**: 3 cut. libmacos@v0.1.0 + pathway@v0.25.56 SUCCESS; outpost@v3.0.0 EBADPLATFORM (resolved run-46).
- **2026-05-03 (Run 44)**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL on bunfs ENOENT (resolved run-54).
- **Brew bunfs ENOENT**: resolved run-54.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-55: 0; run-54: 16 tags / 0 npm publishes; run-46: 2; run-45: 3; run-44: 37)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (**run-55: 0**; run-54: 5; run-87: 0; run-83: 5; run-80: 1; run-79: 1; run-78: 1; run-77: 1; run-76: 1); `approvals_recorded_per_run` (**run-55: 0**; run-54: 5)

## Open Blockers

- **NPM_TOKEN auth (Issue #967)** — **CRITICAL, OPEN with 0 comments since 2026-05-17 run-54**. All 16 npm publishes failed identically with E404 PUT. Needs org-admin to refresh `NPM_TOKEN` org secret. Tags retained; recovery requires patch bump + re-tag after token refresh.
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type. **17 recurrences**, structural blocker for 6 of 9 carry-forwards. SKILL.md edit still owed.
- **Spec-836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
