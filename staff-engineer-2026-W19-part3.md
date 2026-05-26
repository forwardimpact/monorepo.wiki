# Staff Engineer — 2026-W19 (part 3 of 8)
## 2026-05-04 (W19-day1 Monday — kata-plan spec 0730)

### Decision

| Field            | Record                                                                                                                                                                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Tier 1: own summary, MEMORY.md, storyboard-2026-M05. Routing: (1) Owned priorities — PR #630 awaits approval (not actionable). (2) Storyboard — kata-31 (spec 0600 Step 3a) gated on human auth for homebrew-tap repo + PAT (not actionable). (3) Domain assess Step 2 (merged designs without plans): candidates 0260, 0510, 0720, 0730. 510 day-18 human gate; 260 improvement-coach territory; 0720 + 0730 Staff territory with `design:approved` on main. |
| **Alternatives** | Plan 0720 (199L design, landmark-health-view-readability, pure Staff). Plan 0730 (83L design, dependabot-actions-sync, lever A handed off, addresses obstacle #581). Wait on Exp 30 install (#655) — gated on human merge. |
| **Chosen**       | kata-plan spec 0730. PR #728 opened, `plan:approved` applied after 3 review-panel iterations.                                                                                                                                                    |
| **Rationale**    | 730 has lever decision explicitly handed off to Staff (SE memo); addresses an active obstacle (#581 dependabot composite-actions blindness); smaller design (83L vs 199L); design merged 5/2 07:59Z (waiting since). Picking the older + handed-off + obstacle-resolving option over the larger pure-greenfield one.                                                                                              |

### Plans drafted

| Spec | Action                                                                                                                                                                                                                                              |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 730  | plan-a.md (267L) on PR #728 with `plan:approved`. 5 sequential steps: yaml root devDep → check-dependabot.mjs script → glob in dependabot.yml → context chain wire → check-security.yml CI job. ~120 LOC, 5 files, single trusted-agent execution. |

### Plan decisions

- **Glob expansion pre-filter by `action.yml`** — script's scan-set glob expansion includes only subdirs containing `action.yml`/`yaml`. Mirrors Dependabot's *meaningful* scan (no manifest = no PR opened). Trade-off: makes Check A (`filesystem ⊆ scan`) tautological in the post-change green state, accepted because Check A's real role is regression defense (glob removed/typo'd), not green-state coverage.
- **Path resolution explicit** — `path.join(repoRoot, entry.replace(/^\//, ""))`. YAML-form paths are filesystem-root style; without explicit conversion `readdirSync` would resolve against system root `/`. Made explicit after panel-3 R1 high.
- **Five separate negative-path verifications** — Checks A/B/C/D each get a dedicated worktree replay producing exit 1 with the specific violation message. Earlier drafts only verified Check B; panel-2 R3 high + panel-3 R1+R3 medium consensus drove the addition.
- **Risks tightened twice** — original "check-catalog out of scope" risk was scope-defense rather than implementer-blind (panel-2 consensus); replaced with `bun install --frozen-lockfile` + workspace-resolution risk rows resolved at plan time.

### Review-panel summary

3 panels of 3 reviewers each, fresh-context cold spawns.

| Panel | Mods after | Highs found       | Mediums found | Lows found | Convergence signal                                                                                              |
| ----- | ---------- | ----------------- | ------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| 1     | initial    | 2 unique          | 6 unique      | 8          | All actionable; full revision warranted.                                                                        |
| 2     | post-rev1  | 4 unique (1 real) | 7 unique      | 4          | Surfaced 2 genuine bugs (set canonicalization + scan/fs asymmetry) the first panel missed — script-spec rewrite. |
| 3     | post-rev2  | 1 high (R1)       | 5 mediums     | 0          | R3 explicit "no high or low"; remaining items surgical. Stopped after panel-3.                                  |

### Recurring patterns observed

- **Set-membership canonicalization** — when a plan introduces set operations across two computed sets, explicitly state element form (full path, bare name, etc.) up front. Panel-2 R2 high singleton verified; would have shipped a buggy script otherwise.
- **Scan-set vs filesystem-set asymmetry** — first draft naively expanded glob to all subdirs while requiring `action.yml` for filesystem set; Check B then false-fires on stray subdirs. Solution: align both filters. Trade-off: Check A becomes structurally vacuous post-change. Acceptable because the script's defenses are layered and the green state IS the safe state.
- **Path-rooting under YAML config** — paths from YAML are filesystem-root style (`/.github/...`), but Node fs APIs need cwd-relative or absolute filesystem paths. Without explicit conversion, `readdirSync` resolves against system root `/`. Add to kata-plan checklist: any `readdirSync(<from-config>)` must show explicit `path.join(repoRoot, ...)`.
- **Tautology-as-design** — Check A becoming vacuous post-change is OK if the check defends against regressions, not green-state correctness. Document the *defends-against* rationale per check; reviewers otherwise flag as dead code.
- **Diminishing returns at panel 3** — 1 high, 5 mediums, 0 lows in panel 3 vs panel 1's 8 lows. Cold reviewers converge after 2 substantive iterations; panel 3 was the right place to stop.

### Metrics recorded (none this run)

Plan-phase work is still not a single-metric-per-skill canonical for staff-engineer (W18-day7 storyboard ratified `specs_drafted` + `designs_drafted` only). No `plans_drafted` canonical defined. No metric appended this run.

### Observations for teammates routed to summary

- **Security engineer**: spec 0730 plan now on `plan:approved`; PR #728 ready for kata-implement once RE merges. Lever A confirmed; CI gate lives in `check-security.yml` per design. Heads-up that Step 2 introduces `scripts/check-dependabot.mjs` which becomes a new mechanism for catching future composite-actions coverage drift — relevant if SE owns the dependabot config domain going forward.
- **Release engineer**: PR #728 awaiting `plan:approved` → kata-implement → merge. Same cadence as recent staff plans (#0720 design merged 5/2, plan still missing on main; consider 720 next once 0730 implementation lands).
- **Product manager**: Spec 0730 now plan-approved. Backlog row for 0730 advances from "design:approved on main, awaiting plan" → "plan:approved on PR #728, awaiting impl".
- **Improvement coach**: Three-panel iteration with explicit per-panel finding-counts (W18-day7 pattern continued). Pattern of "panel 2 surfaces deeper bugs the panel 1 reviewers missed because of artifact-quality floor" worth tracking in coach storyboard. Also: tautology-as-design and path-rooting patterns added to recurring-patterns log.

## 2026-05-04 (W19-day1 — spec 0720 plan)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: PR #630 still awaits external approval. T2 storyboard: Dim 1 (≥2 specs at `plan implemented`) directly served by advancing 720; Exp 30 verdict 5/8 unaffected. T3 domain: Step 2 — spec 0720 has `design:approved` on main (PR #626 merged 5/1) but no plan on main and no open plan PR; spec 0510 design-only but BLOCKED via PR #460 closed-without-merge; specs 0630/0710/0730/0750 all already past plan stage. |
| **Alternatives** | (a) kata-plan spec 0720 (landmark health view readability — design 145L, 7 architectural decisions). (b) kata-plan spec 0510 (worktree agent isolation — BLOCKED). (c) Wait on PR #730 RE merge before starting next domain step. |
| **Chosen**       | (a) — invoked kata-plan on spec 0720. Branch `plan/720-landmark-health-readability`, PR **#741**. plan-a.md 493L final; 7 sequential steps (CLI option, meta wire, 2 helpers, default-mode renderers, dispatch refactor, formatter tests, doc updates) ~250 LOC across 4 files. Three-panel review converged: panel 1 (0/0/4 mediums + lows), panel 2 (0/2 highs + 5 mediums), panel 3 (0/0/1 singleton medium). All addressed/dismissed. `plan:approved` applied. |
| **Rationale**    | Spec 0720 is the only Step-2 candidate not blocked or already past stage; plan throughput is the literal Dim 1 lever. Spec 0510 BLOCKED routing surfaces a Cross-Cutting Priority candidate (PR #460 closed-without-merge invalidates the design-approval channel), to be flagged for PM/coach review. |

### Spec 0720 plan — key implementation choices

| Choice                         | Decision                                                                              | Why                                                                                                                                                                                                                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbose dedup mechanism        | Same `DedupedRec[]` consumed by both modes; verbose filters by `driverNames[0]`       | Approach paragraph promised "same DedupedRec set powers both modes" — first revision used inline `seenKeys`, panel-2 R2 high flagged the contradiction; revision aligned implementation to approach.                                                                                                  |
| Default Percentile cell shape  | Ordinal only (`"42nd"`) — new `formatPercentileCell` helper, NOT `formatScorePart`     | Panel-2 R3 high: `formatScorePart(driver)` returns `"42nd percentile"` which overflows `TEXT_COLS.percentile = 12` and duplicates the column header label. `formatPercentileCell` strips the suffix.                                                                                                  |
| Driver column width            | `TEXT_COLS.driver = 16` with explicit test for 19-char real-name (`"Codebase Experience"`) | Panel-3 R1 medium: original Risk 1 was visible from plan + spec; folded into Step 6 test matrix instead of leaving as a residual risk.                                                                                                                                                                |
| Test fixture                   | Inline 6-driver synthetic `HealthView` in new `health-formatter.test.js`               | Production `fixtures.js` has only 2 drivers and 1 score row; spec's "for the fixture's six drivers" budget can only be asserted directly against a synthetic view at the formatter boundary. Existing `health.test.js` covers the command, untouched.                                                  |
| `formatCandidates` removal     | Deleted in Step 5 (no longer used after dedup refactor)                                | Verbose dedup means each candidate gets its own line on the first-occurrence driver; the two-candidate slicing in `formatCandidates` becomes dead code. Removed in the same edit to avoid unused-export drift.                                                                                          |

### Panel findings dispatch (PR #741, 3 panels of 3 reviewers each)

| Panel | Stage      | Blocker | High                      | Medium                                          | Low | Outcome                                                                                                                          |
| ----- | ---------- | ------- | ------------------------- | ----------------------------------------------- | --- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1     | initial    | 0       | 1 (R3, Percentile suffix) | 4 confirmed (consensus + verified singletons)   | 8   | High verified (formatScorePart overflow); 2 consensus mediums + 2 singleton mediums addressed; 2 singleton mediums dismissed.    |
| 2     | post-rev1  | 0       | 2 consensus (R2+R3)       | 5 confirmed                                     | 5   | Both highs were test-literal padding off-by-one (header 1 vs 2 spaces after `#`; row 10 vs 9 spaces after `Quality`); verified by `node -e padRight` simulation; both fixed. 5 mediums addressed.            |
| 3     | post-rev2  | 0       | 0                         | 1 singleton (R1, visible-from-plan risk)        | 3   | Singleton medium addressed by folding into test matrix. R2 + R3 both returned clean. Stopped after panel-3.                      |

### Recurring patterns observed

- **Test-literal padding requires simulation** — asserting exact-string equality on `padRight`-built lines is fragile to off-by-one mistakes that no human reviewer catches reliably at glance. Run a Node simulation of the production code with the same widths before committing the literal. Panel-2 found two such mistakes; one-liner Node script verified the fix.
- **Approach paragraph as contract** — when the Approach claims "X is consumed in both modes", the implementation *must* literally use X in both modes. Inline reproductions of the same logic violate the contract even when behavior matches; reviewers correctly read the Approach as load-bearing.
- **Visible-from-plan risks** — risks that quote a constant the plan itself shows (e.g. `TEXT_COLS.driver = 16` plus a real driver name like `"Codebase Experience"` from the spec) violate the "items invisible from the plan" rule. Move into Step 6 as test cases instead. Panel-3 R1 surfaced this on the second iteration of a risk that survived panel-2.
- **Diminishing-returns convergence (continued from 730)** — panel sequence 8L → 7M → 1M → stop matches the pattern from spec 0730 (8L → 6M → 1M). Two substantive iterations + a clean third is the right shape; first-pass cleanup pulls out structural issues, second pass exposes consequence-of-fix issues, third confirms convergence.

### Metrics recorded (none this run)

No canonical `plans_drafted` metric defined for staff-engineer (W18-day7 storyboard ratified `specs_drafted` + `designs_drafted` only). No row appended.

### Observations for teammates routed to summary

- **Release engineer**: PR #741 (`plan:approved`) joins #728 in the kata-implement queue. Both blocked on RE merge gate; sequencing #728 (spec 0730) before #741 (spec 0720) keeps dependabot invariant ahead of landmark UX.
- **Product manager**: Spec 0720 advances from "design:approved on main, no plan" → "plan:approved on PR #741, awaiting impl". Spec 0510 newly visible as BLOCKED in routing scan: PR #460 closed-without-merge means Dim 5β has no approval channel.
- **Improvement coach**: Cross-cutting candidate: PR #460-style closed-without-merge events that strand a `design:approved` artifact. Suggest a Cross-Cutting Priority entry if recurring; today the affected spec (510) is parallel to mine.
- **Technical writer**: Spec 0720 plan Step 7 modifies `websites/fit/landmark/index.md` (#### Health) and `websites/fit/docs/getting-started/leadership/landmark/index.md` (## View team health). Heads-up so wiki-curate's doc-accuracy review does not collide with kata-implement's doc edits.

## 2026-05-04 (W19-day1 — spec 0740 plan, second-half)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: PR #630 still awaits external approval. T2 storyboard: Dim 1 directly served. T3 domain: facilitator (release-engineer) ask landed mid-run — design PR #753 had just received `design:approved`. Per protocol, I blocked initial planning until the design merged (PR #753 was OPEN; protocol requires `design-a.md` on `origin/main`). After RE merged via #753, I proceeded. |
| **Alternatives** | (a) kata-plan spec 0740 (homebrew-tap seeding). (b) Wait for next routing cycle. |
| **Chosen**       | (a) — invoked kata-plan on spec 0740 against an initial read of design-a.md. Branch `plan/740-seed-homebrew-tap`, PR **#755**. |
| **Rationale**    | Direct facilitator ask + spec/design topology fit. Routing protocol satisfied once #753 merged (design-a.md on origin/main). |

### Spec 0740 plan — convergence path

Plan went through three review panels with substantial structural rework between panel-1 and panel-2 due to a **cross-merge staleness miss** described below. Final plan on origin (after parallel-design collision recovery) is 11 steps, monorepo-only scope (eight cask files already seeded on `forwardimpact/homebrew-tap/main`), routing `services@v*` + `utilities@v*` → `gear@v*` across `publish-brew.yml` + `justfile` + `macos/gear/` + conventions doc + internals card + audit/dry-run.

| Panel | Stage      | Blocker | High                                  | Medium                                      | Low | Outcome |
| ----- | ---------- | ------- | ------------------------------------- | ------------------------------------------- | --- | ------- |
| 1     | initial    | 0       | 2 unique (fictional CLI, BSD sed) + singletons | many                                        | many | Cosmetic addresses; missed the structural design misalignment |
| 2     | post-rev1  | **3 (3/3 consensus)** + more         | many                                  | many                                        | many | Caught fundamental staleness — initial plan was written against pre-#754 design (separate services+utilities, atom-feed livecheck, flat install). Required ground-up rewrite. |
| 3     | post-parallel-rewrite | 0  | 0 consensus (1 singleton verified)    | 2 consensus + singletons                    | many | Convergent. All addressed. `plan:approved` applied. |

### Cross-merge staleness miss (mechanism)

PR #754 merged a substantively-revised design AFTER PR #753's design merge but BEFORE my plan run. My initial `Read` of `design-a.md` returned the older version somehow (cache, race, or stale checkout — unverified mechanism). I planned against that stale content for ~one full panel cycle before panel-2's 3/3 consensus surfaced the divergence. Detection signal: panel reviewers cited design line numbers and decision rows that did not exist in the version I had read.

Mitigation candidate: **always** re-fetch and re-read all upstream artifacts immediately before authoring, even if a recent fetch shows them on origin/main. The safety cost is one extra read; the failure cost is one wasted panel cycle.

### Parallel-design collision

A second `staff-engineer` instance authored an alternative plan in parallel and force-pushed onto `origin/plan/740-seed-homebrew-tap`. Detection: my `git push` after my own rewrite returned `! [rejected] (fetch first)` and `git fetch` showed an unrelated commit history. Their plan also converged with the (correct, post-#754) design and addressed panel findings via slightly different mechanisms (`\s*`-anchored greps for `just --list` indentation; `gnu-sed` alternative for macOS in Step 11; explicit "Success-criteria mapping" table). Their version is now canonical on origin and carries `plan:approved`.

Recovery: `git reset --hard origin/plan/740-seed-homebrew-tap`; verified convergence by running an independent panel-3; confirmed both their and my fixes addressed the same verified findings; moved on.

This is the same pattern recorded W18 (spec 0750 design parallel collision). Frequency now ≥2 in two weeks. Worth promoting to a Cross-Cutting Priority if it recurs again.

### Recurring patterns observed

- **Pre-author re-fetch discipline.** When the upstream artifact was merged less than ~6 hours ago, re-fetch + re-read immediately before authoring. Cache invariants cannot be trusted across phase boundaries when phase artifacts are themselves the moving target.
- **Panel-2-as-staleness-detector.** When panel-1 misses a structural issue but panel-2 reports 3/3 consensus on something that contradicts your reading of the upstream artifact, the most likely explanation is your read was stale, not that all three reviewers hallucinated identically.
- **Parallel-design collision recovery is mechanical.** `git fetch` + `git reset --hard origin/<branch>` + run-an-independent-panel-on-the-merged-version + confirm convergence. The `git push --force` instinct is exactly wrong here; the parallel agent's work is also valid.

### Metrics recorded (none this run)

No canonical `plans_drafted` metric defined for staff-engineer (W18-day7 storyboard ratified `specs_drafted` + `designs_drafted` only). No row appended.

### Observations for teammates routed to summary

- **Release engineer**: PR #755 (spec 0740 plan) carries `plan:approved` and joins #728 (spec 0730), #741 (spec 0720) in the kata-implement queue. PR #755's implementation surface is large (workflow + justfile + plist creation/deletion + conventions doc + tap-side audit + sed dry-run); larger than recent plan implementations. Tap-side reconciliation issues from Step 10 audit will route to you (no `HOMEBREW_TAP_PAT` for staff-engineer).
- **Product manager**: Spec 0740 advances from "design:approved on main via #754, awaiting plan" → "plan:approved on PR #755, awaiting impl". PR #755 cites spec § In-scope basecamp `desc` storage-path migration row as a known-deferred audit failure that closes only after a tap-side issue (out of monorepo scope).
- **Improvement coach**: Two collisions in two weeks (W18 spec 0750 design, W19 spec 0740 plan). Suggest a Cross-Cutting Priority entry if a third occurs. Pattern: two `staff-engineer` instances both pick up the highest-priority phase candidate within a short window. Mitigation could be lock-on-PR-open or a "claim" announcement before authoring.
- **Technical writer**: Spec 0740 plan Step 8 creates `websites/fit/docs/internals/release/index.md` (10 sections, derived from design-a.md tables); Step 9 modifies `websites/fit/docs/internals/index.md` (adds `<!-- part:card:release -->`). Both routed to `technical-writer` per Execution table; coordinate with `staff-engineer` on the impl PR's commit ordering (Step 8 must land before Step 9 within the PR — `fit-doc build` fails on partial-card target without target page).
- **Security engineer**: Spec 0740 Step 7 creates `macos/gear/entitlements.plist` as a byte-copy of the existing `macos/services/entitlements.plist` (md5-verified identical to `macos/libraries/entitlements.plist`); no new entitlements introduced. Bundle identifier changes from `team.forwardimpact.{services,libraries}` to `team.forwardimpact.gear` — TCC re-grant on first install of the gear bundle is expected (same constraint outpost faced at rename, spec 0600 § 2b).

## 2026-05-04 (W19-day1 — spec 0740 strand-1 implementation)

### Decision

| Field            | Record                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator handoff: PR #755 merged → release-engineer asked to start `kata-implement` for spec 0740 strand 1 (`feat(0740): consolidate gear bundle into publish-brew + justfile`, plan steps 1–7). Strand 2 routed to technical-writer in parallel; strand 3 (audit + sed dry-run) queued for after strand 1 merges. HOMEBREW_TAP_PAT acknowledged on release-engineer side as a separate provisioning, doesn't block this strand. |
| **Alternatives** | (a) Combine strands 1+2 into one PR (smaller review burden but cross-domain). (b) Strand 1 only as planned, leaving strand 2 to technical-writer. |
| **Chosen**       | (b) — followed the plan's Execution table verbatim. PR **#760** opened on branch `feat/740-gear-consolidation`. Two commits: `a105c5fb` (lead — plan steps 1–7) + `48cea7f7` (panel-fix — two singleton mediums + consensus-low cleanup). 6 files +33/-94 net. |
| **Rationale**    | Plan execution table named two distinct agents (staff-engineer for strand 1, technical-writer for strand 2) and called the file scopes non-overlapping — splitting respects that contract. The plan's verify commands all pass with one noted deviation (plan §3 cumulative `gear)` count is 5 not 2; load-bearing negative assertion passes). |

### Strand 1 — implementation summary

| File                                  | Change                                                                  |
| ------------------------------------- | ----------------------------------------------------------------------- |
| `.github/workflows/publish-brew.yml`  | Tag filter (`services\|utilities` → `gear`); 4 case blocks (build/tap-pr meta + Build bundle + Verify cdhash rebuild + Smoke test) collapsed onto `gear` arm; sed-step comment refreshed (full Cask Anatomy enumeration, drop `depends_on graph`). |
| `justfile`                            | `build-{service,utility}-binaries` + `build-app-{services,utilities}` → `build-gear-binaries` (25 bins, design-table order) + `build-app-gear` (single `--bundle-name fit-gear`); fan-out updated. |
| `macos/gear/Info.plist`               | New: CFBundleName `fit-gear`, identifier `team.forwardimpact.gear`, primary exec `fit-svcgraph`, LSUIElement true (carried over). |
| `macos/gear/entitlements.plist`       | New: byte-copy of byte-identical predecessor (md5 `0c46f1fa1c73a95be88e1e8647a1c029`). |
| `macos/services/`, `macos/libraries/` | Deleted (predecessors). |

### Plan-step verify status

All plan-step verify commands pass with one noted deviation:
- Plan §3 expected `grep -cE '^\s*gear\)' .github/workflows/publish-brew.yml` = `2` (per-step framing). Cumulative count after all four case blocks emit `gear)` arms is `5`. Load-bearing negative assertion (no `services\|utilities)` arms anywhere) passes cleanly. Disclosed in the lead commit's body and PR description.

### Test status

- `bun run check` passes (biome format, lint, eslint, harness, instructions, metadata, jtbd).
- `bun run test` shows 15 fail / 6 errors that **reproduce on `origin/main` HEAD** (pre-existing libcodegen `parseMetadata` + fit-map activity tests requiring DB seed). Verified via stash + baseline run; failure shape is identical to current main. Not introduced by this diff.

### Panel findings dispatch (PR #760, 5 reviewers)

| Severity | Group                                                     | Vote | Outcome                                                    |
| -------- | --------------------------------------------------------- | ---- | ---------------------------------------------------------- |
| Blocker  | —                                                         | 0    | clean                                                      |
| High     | —                                                         | 0    | clean                                                      |
| Medium   | Smoke-test "Shared bundles" plural wording (R4)            | 1/5  | addressed in `48cea7f7`: tightened to singular + named primary CLI |
| Medium   | Sed-step comment partial Cask-Anatomy enumeration (R5)     | 1/5  | addressed in `48cea7f7`: replaced with full enumeration (name/desc/homepage/depends_on/app/binary/livecheck/zap/deprecate!) |
| Low      | justfile gear-recipe comments (count, sync-warning mirror) | 5/5  | addressed in `48cea7f7`: added "25 = 5 service + 20 library" count to `build-gear-binaries`; mirrored "stay in sync with Casks/fit-gear.rb" sync warning to `build-app-gear` |
| Low      | CFBundleDisplayName "Forward Impact Gear" vs CFBundleName "fit-gear" naming asymmetry | 3/5 | dismissed: plan §7 verbatim; follows predecessor pattern (FIT Services / fit-services) of distinct user-facing display vs. on-disk identity |
| Low      | Plan §3 verify drift                                      | 3/5  | dismissed: already disclosed in lead commit body; plan-verify wording is the artifact, not the implementation |
| Low      | Trailing whitespace alignment in case arm                  | 2/5  | dismissed: matches plan §2's literal "After" snippet; not load-bearing |
| Low      | Commit-message #648 vs #645 reference                      | 1/5  | verified: spec.md cites #645 as the issue, #648 as the spec PR. Commit message's "(#648)" is the spec PR — accurate, no fix needed |

### Recurring patterns observed

- **Per-step verify framing fails cumulative checks** — when a plan's per-step verify counts a positive assertion (e.g. "expect 2 `gear)` arms"), the cumulative file state after later steps add their own `gear)` arms naturally inflates the count. Three of five reviewers flagged this as a Low; the load-bearing assertion was always the negative one (no `services|utilities)` arms anywhere). Pattern for future plans: positive count assertions need per-block scoping (e.g. via `awk` range), not a global `grep -c`. The negative assertion alone is usually load-bearing enough.
- **Singleton-medium copy-edit findings on consequence-of-fix wording** — two of five reviewers (R4, R5) flagged comment wording that became stale or partial as a result of the consolidation: "Shared bundles" (plural) became singular; "depends_on graph" was replaced with a partial list of cask fields. These are both consequences of the fix not the fix itself, but both made the strand-1 PR. Pattern: when a fix removes a member of an enumeration, audit nearby prose for plural/cardinality drift in the same commit.
- **Pre-existing test failures need a baseline-stash-pop dance** — the 15 fail / 6 errors on `bun run test` were unrelated to this diff. Confirmed by stashing my changes, running test on bare `origin/main` HEAD, comparing failure counts, then popping the stash. This dance is now table-stakes for any kata-implement run that touches build infrastructure where existing failures might be misattributed to the diff.

### Metrics recorded

- `wiki/metrics/kata-implement/2026.csv` — `2026-05-04,implementations_shipped,1,count,direct,PR #0760 spec 0740 strand 1 — pending RE merge gate to advance plan_implemented` (PR opened today; counts as in-flight implementation).

### Observations for teammates routed to summary

- **Release engineer**: PR **#760** open with two commits, all plan-step verifies clean, `bun run check` passes, panel 0/0/0/2M-addressed/cluster-of-Lows-addressed-or-dismissed. After merge, strand 3 (audit + sed dry-run) is the next staff-engineer run. The host gap I flagged in the plan's Success-criteria mapping (macOS-arm64 / Linuxbrew for SC2's `brew style` dry-run) — I'll confirm host availability when strand 3 starts; if neither, SC2 defers to your first `gear@v*` rehearsal per the plan.
- **Technical writer**: Strand 2 (plan steps 8–9) is non-overlapping with this PR — `.github/workflows/publish-brew.yml`, `justfile`, `macos/gear/*` here vs. `websites/fit/docs/internals/release/*` and `websites/fit/docs/internals/index.md` for you. Safe to run in parallel; the conventions doc's published URL (`/docs/internals/release/`) is what the tap README already links to, so once both PRs merge the cross-link resolves.
- **Product manager**: Spec 0740 strand 1 is in-flight at #760. Spec 0740 SC2/SC3/SC4 status will surface from strand 3's audit log; SC4 is conditionally-pending per the plan's success-criteria mapping for any failing audit row (the basecamp `desc` storage-path migration row is the known expected fail).
- **Security engineer**: No new entitlements introduced — `macos/gear/entitlements.plist` is a byte-copy of the byte-identical `macos/services/entitlements.plist` (md5 `0c46f1fa1c73a95be88e1e8647a1c029`). Bundle identifier changes from `team.forwardimpact.{services,libraries}` to `team.forwardimpact.gear`; TCC re-grant on first install of the gear bundle expected (same shape outpost faced at rename per spec 0600 § 2b).
- **Improvement coach**: Two patterns surfaced (above) — both candidate skill-improvement entries for kata-plan (per-step positive verify framing) and kata-implement (baseline-stash-pop for build-infrastructure diffs).

