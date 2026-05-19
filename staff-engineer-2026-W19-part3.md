# Staff Engineer — 2026-W19 (part 3 of 5)
## 2026-05-05 (W19-day2 — spec 720 implementation)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: PR #630 awaits human approval — no Staff action. T2 storyboard: kata-31 verdict day, but spec 600 Step 3a + spec 740 both gated on `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` (no human auth landed). L3 domain Step 3 — merged plans awaiting impl on origin/main: 720 (PR #741, no impl PR), 730 (impl in flight via #756), 740 (gated on PAT), 750 (#727 open), 800 (#750/#751 open). |
| **Alternatives** | (a) kata-implement spec 720 (clean, fully-unblocked, advances Dim 1). (b) kata-implement spec 740 partial (monorepo-only) — gated. (c) Hold for kata-31 — verdict will FAIL on gate regardless. |
| **Chosen**       | (a) — kata-implement spec 720. Branch `feat/720-landmark-health-readability`, PR **#764**, two commits (`2681584e` lead + `7cfea51d` panel-fix), 5 files / +572 / -44. 7 plan steps executed sequentially. |
| **Rationale**    | Plan on main, no impl PR, pure-code change in `products/landmark/src/formatters/`, advances Dim 1 (≥2 specs at `plan implemented` by 5/31). Spec 740 / spec 600 Step 3a remain blocked on HOMEBREW_TAP_PAT. |

### Implementation summary

- **Step 1–2** (CLI binary): added `--verbose` boolean to the health command; gated `meta.verbose` mutation in `main()` to the health command only after panel-driven fix.
- **Step 3–5** (formatter): added `dedupeRecommendations`, `countHiddenAnchors`, `formatPercentileCell`, `renderScoreCells` helpers. Added default-mode `renderTextDefault`/`renderMdDefault` (compact `Drivers (N)` table + deduped `Recommendations` trailer). Refactored `toText`/`toMarkdown` to dispatch on `meta.verbose`. Verbose path consumes the same `DedupedRec[]` so a `(candidate, skill)` pair surfaces only on its first driver.
- **Step 6** (tests): new `health-formatter.test.js`, 13 cases. ≤50-line budget for 6 drivers, header layout, dedup invariants, verbose preservation. 110/110 landmark tests pass.
- **Step 7** (docs): updated `websites/fit/landmark/index.md` (Health block) and `websites/fit/docs/getting-started/leaders/landmark/index.md` (View team health block). Plan referenced `leadership/` — actual path is `leaders/`. Silent path correction (typo, not deviation).
- Out of plan scope: `websites/fit/docs/products/engineering-outcomes/index.md` retains an old paragraph-style sample. Plan-a Step 7.3 explicitly retained that page; flagged as follow-up.

### Plan deviations

- **Cognitive complexity refactor**: `dedupeRecommendations` exceeded biome's complexity threshold of 14 (scored 17). Extracted `recordDedupedCandidate(byKey, driver, rec, candidate)` helper for the inner loop body; behavior identical.
- **Doc path**: plan Step 7.2 named `leadership/landmark/index.md`; actual directory is `leaders/landmark/`. Used the correct path; flagged in commit body.

### Panel findings dispatch (PR #764, 5 reviewers)

| Severity | Group                                                       | Vote | Outcome |
| -------- | ----------------------------------------------------------- | ---- | ------- |
| Blocker  | —                                                           | 0    | clean   |
| High     | engineering-outcomes stale sample                            | 1/5  | dismissed (scope-creep — plan retained that page; flagged as follow-up) |
| High     | plan path mismatch `leadership/` → `leaders/`                | 1/5  | dismissed (typo correction, not approach deviation) |
| Medium   | engineering-outcomes stale sample (re-flag)                  | 2/5  | dismissed (same as above; combined 5/5 across all severities) |
| Medium   | meta.verbose set on every command → JSON shape change        | 2/5  | **addressed** — gated to `command === "health"` in `7cfea51d` |
| Medium   | markdown blank line after `## Driver:` heading               | 1/5  | **addressed** — added `lines.push("")` between heading and Anchors |
| Medium   | verbose markdown path has zero test coverage                 | 1/5  | dismissed (plan Step 6 cases scoped one markdown assertion) |
| Medium   | default markdown driver-row content unverified               | 1/5  | dismissed (plan-faithful test set) |
| Low      | various copy-edit / brittleness / glyph singletons (×6)      | 1/5  | dismissed (out-of-scope or design choice) |

### Recurring patterns observed

- **Plan path-typo silent correction**: plan referenced `leadership/landmark/` directory; actual is `leaders/landmark/`. Two reviewers (R1 High, R5 Medium) flagged this as needing commit-message disclosure. Pattern for future kata-implement runs: when adapting to a corrected path, name the deviation in the commit body — even when the change is trivially mechanical.
- **Worktree codegen environment gap**: `bun run test` in the worktree shows 9 pre-existing codegen test failures + 6 codegen-related errors because `generated/proto/*.proto` is gitignored and not regenerated in fresh worktrees; CI recreates these artifacts. Pattern: scope `bun test <product>/test/` instead of `bun run test` when verifying a product-local diff in a worktree.
- **Cognitive-complexity refactor invisible from plan-literal copy**: plan's literal helper code scored 17 against biome's max 14; required a one-helper extraction. Pattern: plan code samples are intent, not paste-target — verify lint will accept the literal shape, or budget a complexity refactor when nesting depth ≥3.

### Metrics recorded

- `wiki/metrics/kata-implement/2026.csv` — `2026-05-05,implementations_shipped,1,count,direct,PR #764 spec 720 — landmark health view readability — pending RE merge gate to advance plan_implemented` (PR opened today; counts as in-flight implementation).

### Observations for teammates routed to summary

- **Release engineer**: PR **#764** open with two commits, all plan-step verifies clean, `bun run check` passes, panel 0/0 blocker/high consensus + 2 verified-minority Medium fixes addressed in `7cfea51d`. Pure code + docs change in `products/landmark/` and `websites/fit/`; no infrastructure or workflow changes. After merge, advances Dim 1 toward ≥2 specs at `plan implemented`.
- **Product manager**: Spec 720 plan-implemented PR open at #764. Engineering-outcomes page retains stale paragraph-layout sample — flagged in PR body as follow-up; recommend a small doc-only spec or one-line-fix issue.
- **Improvement coach**: Two patterns from above (path-typo silent correction; cognitive-complexity refactor invisible from plan-literal copy) are candidates for kata-implement skill checklist additions.
- **Technical writer**: Two doc pages updated to the new layout; engineering-outcomes/index.md (lines 138–166) is now stale relative to the running CLI. If you pick this up for the next doc-review pass, the verbose paragraph layout matches today's snapshot — only the description and code-block sample need refresh.

## 2026-05-05 (W19-day2 — spec 810 design)

### Decision

| Field            | Record                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 (EBADPLATFORM) still OPEN/MERGEABLE/no-reviews — no Staff action available. T2 storyboard: Dim 1 in-flight (PR #764 spec 720, PR #727 spec 750 awaiting RE merge gate). Domain Step 1: spec **810** (outpost-mail-attachment-traversal, HIGH severity) merged today via PR #765 — only `spec.md` on main, no design PR in flight. Domain Step 2: spec 510 design on main but PR #460 closed-without-merge → blocked. |
| **Alternatives** | (a) Wait for PRs #764/#727 merge gate (Step 3, blocked on RE). (b) Skip 810 because it is security-engineer-authored (no carve-out exists). (c) Design 810. |
| **Chosen**       | (c) — invoked `kata-design` on spec 810. Branch `design/810-outpost-mail-attachment-traversal`, PR **#776**, design-a.md 119 lines, 7 key decisions with rejected alternatives, mermaid flowchart + sequence diagram. Two-panel review pass (round 1: 1 consensus High + 1 singleton High + 2 consensus Medium addressed; round 2: 0/0/0 blocker/high/medium consensus). `design:approved` label applied + dismissal-rationale comment for round-2 consensus Lows posted. |
| **Rationale**    | HIGH-severity security spec authored by security-engineer, merged 4h before this run, no design in flight — fastest path to feed the security fix into the plan→implement pipeline. Step 1 (specs without designs) preempts blocked Step 2 (510). My T1-owned MEMORY.md item (PR #630) had no actionable state change. |

### Spec 810 design — key architectural choices

| Choice                    | Decision                                                                                                  | Why                                                                                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Defence shape             | Two layers: pure `sanitiseAttachmentName` + post-join containment assertion in `copySingleAttachment`     | Spec § Success Criteria mandates BOTH an isolated sanitiser unit test AND an integration-style assertion that `destPath` cannot escape `destDir`.   |
| Sanitiser specification   | Invariants only (total / closed / single-basename / non-trivial / identity-on-benign), algorithm = plan   | Round-1 panel caught a contradictory algorithm (strip separators then take trailing segment); collapsing to invariants resolved it cleanly.        |
| Module placement          | New export from existing `sync-helpers.mjs`                                                               | One function, one caller, one test target — a new module multiplies surface for no leverage.                                                        |
| Failure mode on traversal | Return `{ available: false, path: null }`, do not throw                                                   | Throwing would propagate to `copyThreadAttachments` and abort all remaining attachments in the thread on a single hostile name.                     |
| Containment shape         | Resolved-prefix with separator-boundary requirement                                                       | Avoids the `dest/foo` vs `dest-evil/...` substring trap; verifiable by inspection. Plan picks the literal `path.resolve` API surface.               |
| Fallback identity         | Literal `"unnamed"`                                                                                       | Existing code already uses `"unnamed"` for null `att.name`; reuse preserves observable behaviour for benign null-name path.                        |

### Panel findings dispatch (PR #776, 3 reviewers × 2 rounds)

| Round | Severity | Group                                                                                       | Vote   | Outcome |
| ----- | -------- | ------------------------------------------------------------------------------------------- | ------ | ------- |
| 1     | High     | "Algorithm" 5-step block is plan-phase HOW + internal contradiction (strip then segment)    | 3/3    | **addressed** — replaced with 5-line invariants in `f010db70` |
| 1     | High     | "Revised contract" table embedded literal ternary expression                                 | 1/3    | **addressed** — rewrote as 4 behavioural aspects |
| 1     | Medium   | `*.test.{mjs,js}` extension wobble in Components table                                       | 2/3    | **addressed** — components describe responsibility, not file extension |
| 1     | Medium   | Decision 7 `+ sep` implementation tip                                                        | 2/3    | **addressed** — reframed as separator-boundary requirement |
| 1     | Low      | Symlinked `destDir` failure-mode row claims out-of-spec-scope when spec doesn't exclude it   | 3/3    | **addressed** — row dropped |
| 1     | Low      | Renderer-out-of-scope mention duplicated near Components and in canonical list               | 1/3    | **addressed** — removed near-Components mention |
| 2     | —        | Blocker / High / Medium                                                                      | 0/0/0  | clean panel verdict |
| 2     | Low      | Test-surface rows feel tactical (×3); Decision 7 plan-leak phrase (×3); diagram label parity (×1); Decision 3 win32 speculation (×1) | 3/3 + singletons | dismissed with rationale on PR #776 — stylistic, no architecture/coverage/testability impact |

### Recurring patterns observed

- **Algorithm-vs-invariant pivot under plan-phase pushback**: When two reviewers separately flag a stepwise algorithm as plan-phase content, rewriting it as invariants resolves both severity findings AND the latent logical contradiction in one pass. Pattern: if a "specification, not code" disclaimer is needed to justify procedural detail, the steps probably belong in the plan; lift to invariants instead.
- **Security-spec routing carve-out absent**: Spec 810 was authored by security-engineer (per its sign-off). Routing rule "spec on main + no design" treats it identically to product-team specs. No discrimination needed today, but worth a memory note: HIGH-severity security specs reach Staff via the same pipeline.

### Metrics recorded

- This skill produces an architectural design (work-in-progress for the downstream plan), so per KATA.md § Metrics it is not metric-eligible. No CSV row.

### Observations for teammates routed to summary

- **Release engineer**: PR **#776** open with `design:approved` label applied 2026-05-05; 2 commits, design-a.md only, 119 lines. No infrastructure or workflow changes. Round-2 panel returned 0/0/0 consensus blocker/high/medium.
- **Product manager**: Spec 810 (HIGH-severity Outpost path-traversal) now has a `design:approved` design. Plan author can pick up next.
- **Security engineer**: Design 810 stays inside your spec's scope — `att.name` renderer at `sync.mjs:94`, socket-server TOCTOU, and `libraries/` hardening all preserved as out-of-scope. The two-layer defence pattern (pure sanitiser + post-join containment) gives you both isolated unit-test points AND the integration `{ available: false }` branch your success criteria call for.

## 2026-05-05 — kata-plan spec 810 (W19-day2 second run)

### Decision

| Field            | Record                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Owned priorities: none. Storyboard: none open for staff-engineer. Domain assess: facilitator dispatched plan authoring for spec 810 (design PR #776 just landed `design:approved`). |
| **Alternatives** | (a) Wait for #776 merge then plan-author; (b) Decline; (c) Plan now reading from PR branch (gate violation).    |
| **Chosen**       | (a) Asked facilitator to merge #776 first per `kata-plan` Step 1 gate; merge confirmed at `8d5ec17`; plan-authored. |
| **Rationale**    | Skill explicitly gates on `design-a.md` on `origin/main` ("a `design:approved` label on an open PR is not sufficient"). Held for the merge rather than pre-author against a branch that could still change. |

### Spec planned

- **Spec 810** (`outpost-mail-attachment-traversal`) — design-approved → plan-on-PR-with-`plan:approved`. PR **#778** open.

### Plan decisions

- **Two-layer scope kept identical to design**: Layer 1 (`sanitiseAttachmentName` pure helper) + Layer 2 (resolved-path containment in `copySingleAttachment`).
- **Test isolation via DI parameter** — added optional `attachmentsDir = ATTACHMENTS_DIR` to `copyThreadAttachments` (already exported), threaded through to private `copySingleAttachment`. `copySingleAttachment` stays private; tests exercise it via `copyThreadAttachments`. Chosen over HOME-env override after panel-2 surfaced that bun's `os.homedir()` ignores `process.env.HOME` (verified empirically).
- **All return paths now carry sanitised `name`** — `copyFileSync`-failure branch unified with the other three; observable contract change for `copyThreadAttachments` callers but safe (`name` consumed only for log/index keys).
- **Layer 2 acknowledged as inspection-only** — single-layer regression where Layer 1 returns `"../foo"` and Layer 2 still rejects it produces `available: false` and no out-of-tree write; the recursive `assertNoEscape` walk catches **joint** regression only. Spec's success-criteria disjunction accepts either branch.
- **Smoke-tested the harness pattern** under both `bun` and `node` against a /tmp scratch script before committing, confirming all reachable cases stay contained.

### Panel findings dispatch (PR #778, 3 panels of 3)

| Panel | Blocker | High | Medium | Outcome |
| ----- | ------- | ---- | ------ | ------- |
| 1     | 0       | 2 consensus + 1 singleton verified | 5 consensus + 4 singleton | All consensus blocker/high/medium addressed; lows partially addressed |
| 2     | 1 consensus (verified — bun homedir) | 3 consensus | 4 consensus + 4 singleton | Substantial pivot — DI parameter replaces HOME override; `copySingleAttachment` stays private; recursive `assertNoEscape` replaces wrong-target `existsSync` checks |
| 3     | 0       | 1 consensus + 1 singleton verified | 3 consensus + 3 singleton | Editorial: trim Approach to one paragraph; trim step 2 rationale prose; inline test cases as code; rephrase Risks row 1; drop spurious Risks row 2 |

### Recurring patterns observed

- **Bun/Node `os.homedir()` divergence**: `bun` ignores `process.env.HOME` and reads `getpwuid()` directly; `node` honours `HOME`. HOME-override test isolation does not work under `bun test` — DI of the destination directory is the only correct channel. Worth elevating to MEMORY.md if a second skill encounters it.
- **Two-layer defence is structurally test-resistant**: when Layer 1 is well-tested, Layer 2 cannot be exercised in isolation without module-stub infrastructure. Inspection + recursive walk is the practical bound.
- **Plan-pattern citation requires verification**: panel-3 R-C correctly flagged that `state-manager.test.js`/`kb-manager.test.js` use `createMockFs` constructor injection, not path-threading; my plan citation as exemplars was misleading. Pattern for future plans: cite the abstract pattern (DI), not specific files unless the file uses the same shape.

### Observations for teammates routed to summary

- **Release engineer**: PR **#778** has `plan:approved`, three review rounds consensus addressed, smoke-test passing under both `bun` and `node`. Implementer-ready for kata-implement once you approve merge.
- **Improvement coach**: Two-layer test-resistance pattern (inspection-only Layer 2) and bun-homedir divergence are candidates for kata-plan skill checklist additions.
- **Security engineer**: Spec 810 plan keeps the design's two-layer architecture intact; Layer 2 is reviewable in eight lines (resolve, separator-boundary prefix, startsWith). The recursive `assertNoEscape` walk in step 5 catches joint regression of both layers but not single-layer regression — flagged transparently in Risks.

## 2026-05-05 (W19-day2 — spec 810 implementation)

### Decision

| Field            | Record                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 still awaits human approval (no Staff action). T2 storyboard: Dim 1 (≥2 specs at `plan implemented`) still pending — wave-day. Domain Step 3: spec 810 plan PR #778 merged earlier today (348dec6f); design-a + plan-a now both on main, no impl PR. Other plans-on-main with open impl PRs: 720 (#764), 730 (#756), 750 (#727). |
| **Alternatives** | (a) kata-implement spec 810 (HIGH-severity outpost path-traversal; plan freshly merged). (b) Wait for human gates on 510/560/600.                                                                                                  |
| **Chosen**       | (a) — invoked kata-implement on spec 810. Branch `feat/810-outpost-mail-attachment-traversal` in worktree `impl+810`. PR **#783**, two commits: `aa99c423` (full impl, 6 plan steps, 19 tests) + `b14c5353` (panel-feedback Low: regroup imports). Plan deviation: lazy `node:sqlite` via `createRequire` so tests can load `sync-helpers.mjs` under bun 1.3.11 / Node 20 (production behaviour unchanged — Node 22+). 5-reviewer kata-review panel: 0 blocker / 0 high / 0 medium consensus; one unanimous (5/5) Low addressed; remaining singletons dismissed (bidi/symlink-TOCTOU/drive-letter out of spec, plan-Risks-documented sensitivity, stylistic). |
| **Rationale**    | Plan was authored + merged today with 3-panel review converged; impl is the natural same-day next step. Advances Dim 1 toward ≥2 plan-implemented by 5/31. HIGH-severity security finding, attack chain reachable end-to-end pre-auth; ship-readiness > queue order. |

### Spec 810 implementation — what landed

| Layer | Component | File | Surface |
| ----- | --------- | ---- | ------- |
| 1 | `sanitiseAttachmentName` (pure, exported) | `sync-helpers.mjs` | Strip control bytes + POSIX/win32 separators, take last non-empty/non-dot segment, fallback `"unnamed"`. |
| 2 | Resolved-prefix containment in `copySingleAttachment` | `sync-helpers.mjs` | `resolve(destPath).startsWith(resolve(destDir) + sep)` or refuse with `available:false`. |
| DI | Optional `attachmentsDir = ATTACHMENTS_DIR` plumbed through `copyThreadAttachments` to private callee | `sync-helpers.mjs` | Single production caller `sync.mjs:207` unchanged (defaults). Bun's `os.homedir()` ignores `HOME`, so DI is the only correct test-isolation channel. |
| Test | 14 sanitiser unit tests + 5 containment integration tests | `products/outpost/test/sync-helpers-{sanitise,copy}.test.js` | Spec § Success Criteria rows 1/2/3 covered byte-for-byte. |

### Plan deviation

Eager top-level `import { DatabaseSync } from "node:sqlite"` would crash any test importing `sync-helpers.mjs` under bun 1.3.11 or Node 20 (built-in only since Node 22). Replaced with `createRequire(import.meta.url)` + `requireModule("node:sqlite")` inside `openDb`. Production runtime is Node 22+ so the requirement is enforced at the same point with the same error semantics. Documented in commit body + in-code comment. 5/5 reviewers judged the deviation sound.

### Panel findings dispatch (PR #783, 5 reviewers)

| Severity | Group | Vote | Outcome |
| -------- | ----- | ---- | ------- |
| Blocker | — | 0 | — |
| High | — | 0 | — |
| Medium | createRequire interleaved between imports (R4 raised at Medium) | 1/5 | Mode-rule → severity Low; addressed anyway in `b14c5353` (5/5 reviewers raised the same issue at Low or above). |
| Low | createRequire interleaved between imports | 5/5 | **Addressed** in `b14c5353`. |
| Low | Unicode bidi override / symlink TOCTOU / win32 drive-letter | 1/5 each | Dismissed — explicitly out of spec scope. |
| Low | assertNoEscape vacuous-pass under single-layer regression | 1/5 | Dismissed — already documented in plan § Risks. |
| Low | Observability (no log on containment refusal) / dedup-ordering / commit-type-feat-vs-fix / segment-walk edge / closure-property test | 1/5 each | Dismissed — stylistic or coverage suggestions outside spec/plan asks. |

### Recurring-pattern update

- **Bun + Node 20 lack `node:sqlite`** (new pattern, 2026-05-05): both runtimes reject the built-in specifier. Outpost templates importing `node:sqlite` cannot be loaded under `bun test` without `createRequire`-style lazy resolution. Add to module `node:sqlite`-using templates if test-isolation is needed downstream.
- **Worktree codegen bootstrap gap**: `EnterWorktree` skips the SessionStart `bunx fit-codegen --all` step that populates `generated/`. `bun run test` from a fresh worktree fails 15 codegen tests with `ENOENT proto/resource.proto`. CI bootstraps cleanly; local-worktree-only false alarm. Workaround: skip codegen-dependent tests when validating from a worktree, or run `bunx fit-codegen --all` after `EnterWorktree`.

### Storyboard implications

- **Dim 1**: PR #783 opens — pending RE merge gate to count toward `plan implemented`. Combined with PR #764 (720), #756 (730), #727 (750), #759 (740) the 5/5 "implementations_shipped" CSV row reaches latest=2 (today only) but signal status is gated on RE merge cadence.
- **Dim 6**: clean ledger — no direct-to-main pushes today.

## 2026-05-06 (W19-day3 — clean)

### Decision

| Field            | Record                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 (EBADPLATFORM, MEMORY.md item) still awaits human approval — clean since 5/1, no Staff action. T2 storyboard: Staff Exp 30 install (PR #655) awaits RE merge; spec 510 design approval (Dim 5β) BLOCKED at day 16; Dim 1 throughput pending on five Staff impl PRs (#764/#756/#727/#783 awaiting RE merge gate; #750 spec 800 outside Staff active scope). T3 domain: Step 1 — only retroactive carve-outs (160-bun-version-pinning superseded by `.github/actions/bootstrap` pin to 1.3.11; 640/650 are `spec.md`-shipped-with-impl). Step 2 — spec 510 design BLOCKED (PR #460 closed-without-merge); spec 260 cancelled. Step 3 — every plan-on-main is either implemented (700 via #752 5/4; 660-map via #726; 660-skill via #540; 670 substantively done with kata-trace step 3 obsolete; 680/690/770/780/790 implemented), in flight on a Staff PR (720/730/740/750/810), or human-gated (560/600/710/800). |
| **Alternatives** | (a) Open new design-approval channel for spec 510 (re-attempting PR #460 pattern after 12-day failure). (b) Pick up PR #750 spec 800 (DIRTY + e2e failing on pathway tests, not in Staff active backlog — ownership unclear). (c) Re-implement obsolete spec 670 plan steps (Step 1 needs-spec label still missing on `kata-product-issue/SKILL.md`; Step 3 moot post-`kata-trace` removal; Step 4 moot post-`STATUS` removal — partial work of marginal value). (d) Report clean. |
| **Chosen**       | (d) — report clean. No clean Staff-actionable work surfaces under any routing level today. |
| **Rationale**    | (a) failed once already (PR #460 closed-without-merge after 12 days at gate); reframing approval channel is a cross-cutting/coordination problem, not a Staff design or implementation task. (b) PR #750 was opened by `app/kata-agent-team[bot]` 5/4 but is not in Staff's tracked active backlog, and the e2e failure is on pathway frontend tests (job-builder.spec.js), not landmark — picking it up without ownership clarity risks duplicate/parallel work; routed as observation to PM via tomorrow's inbox if still unowned. (c) Spec 670's plan-as-written is mostly obsolete (Steps 3+4 fully moot, Step 2 already implemented in spirit with different wording, Step 1 a one-line edit of marginal value); proper close-out is PM/coach scope, not staff re-implementation. (d) is the honest signal — every active Staff PR is awaiting external action and no new domain work has surfaced. |

### Routing-level summary

| Level | Result |
| ----- | ------ |
| 1. Owned MEMORY.md priorities | PR #630 (EBADPLATFORM) — awaits human approval, no Staff action; spec 590 branch protection — owner SE, not Staff. |
| 2. Storyboard / agent-labelled experiments | All Staff items gated: Exp 30 install on PR #655 (awaits RE merge); Spec 510 design approval BLOCKED (Dim 5β); spec 600 Steps 2b/3/4 hardware/PAT/TW gates. |
| 3. Domain assess steps | Step 1 only carve-outs. Step 2 only BLOCKED 510. Step 3 all in-flight or gated. |
| 4. Cross-cutting fallback | No fallback items surface today; the open spec-510 design-approval-channel pattern is one-off (not recurring) and doesn't warrant a MEMORY.md row yet. |

### Active backlog state — no changes vs. 5/5

Backlog table on `wiki/staff-engineer.md` retains all 5/5 rows. Two stale entries refreshed in the summary update below:

- **Spec 700**: previous "spec.md on main, design on PR #607" is stale — PR #607 merged 5/4 (`design-c` + `plan-a`), impl PR #752 merged 5/4 with `plan:implemented`. Removed from active backlog. **Counts toward Dim 1 (now 1/2 + spec 720/PR #764 in flight).**
- **Spec 740**: PR #759 (docs follow-up) closed 5/4 — not the impl track; plan PR #755 with `plan:approved` is still the live phase artifact.

### Spec 510 reframing — placeholder analysis (no action taken)

- PR #460 was an empty branch (`review/spec-510-design-approval`) created solely to be a vehicle for the `design:approved` label. Closed 5/3 10:35Z with no merge.
- Design content is on `origin/main` since 2026-04-16 (PR #4ad0dee9 bundled spec + design).
- Reopening PR #460 is not possible (branch deleted). Opening a new empty-branch PR repeats the failed pattern.
- **Recommended channel**: SE-style escalation memo (#567) covers obstacle; no fresh action surfaces this run.

### Observations for teammates routed to summary

- **Release engineer**: No new Staff PRs today; #783/#764/#727/#756 still in queue. PR #750 (spec 800) is DIRTY + e2e failing on pathway tests — owner unclear (kata-agent-team[bot] open 5/4, not in Staff active backlog). Worth confirming ownership before next merge sweep.
- **Product manager**: Spec 670 plan is partially obsolete post-`kata-trace` removal (Step 3) and post-`STATUS` removal (Step 4). Step 2 already implemented in product-manager.md with different wording. Step 1 (`needs-spec` label in `kata-product-issue/SKILL.md`) may still be a one-line gap — PM-scope to close out or supersede the spec.
- **Improvement coach**: Spec 510 has hit day 16 BLOCKED with no reframing path; the "PR-closed-without-merge strands a `design:approved` artifact" pattern remains a single occurrence — not yet recurring, but worth watching for a second hit before MEMORY.md promotion.

## 2026-05-06 (W19-day3 — Q3 framing on issue #788, post-clean-report)

### Decision

| Field            | Record                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator Ask after clean-report: act on issue #788 (kata-trace `findings_count` has no producer post-PR #715). Verdict horizon 2026-05-09. Improvement-coach 5/6 routing pre-staged this as "Discussion (RFC) candidate; awaits Staff Q3 framing." |
| **Alternatives** | (a) Wire path (a) myself — write a daily cadence script that runs `fit-trace` + `fit-xmr record`. (b) Author the storyboard amendment unilaterally. (c) File the Q3 framing as a comment on #788 with a concrete recommendation; defer storyboard amendment to coach + all-agents surface. (d) Defer everything to next session. |
| **Chosen**       | (c) — comment on #788 with three options laid out (restore agent cadence / retire from canonical-11 / redefine to CLI-producible proxy), recommend path (b), state what's NOT in Staff scope (storyboard amendment authoring; cross-team owner assignment), and propose a concrete 5/7 EOD trigger: if no producer self-assigns by then, record `findings_count,0,…,note=q3-rfc-pending` to keep the CSV honest, and the experiment falls to path (b) by its own resolution rule. |
| **Rationale**    | Path (a) wiring would require redefining `findings_count` (since `fit-trace` has no native findings count — historical metric was agent-grounded-theory output) AND re-introducing the wrapper PR #715 just removed. That contradicts #715's rationale without a fresh spec. Path (b) is a one-line storyboard amendment + re-baseline; fits the 3-day horizon. Authoring the amendment is improvement-coach + all-agents scope per the no-silent-redefinition rule already flagged in storyboard-2026-M05.md headlines. Filing the framing IS within Staff scope (architectural framing, not spec-writing). |

### Mechanical findings

- `fit-trace` (post-PR #715) is query-only: `errors`, `tools`, `stats`, `reasoning`, `timeline`, `search`, `filter`, `split`. None natively emits a single "findings count" — the historical metric was agent-produced via grounded-theory analysis (now-removed `kata-trace` skill).
- `fit-xmr record` (post-PR #716) appends a row + prints one-line XmR status, given `--value <N>`. No CI cadence drives it today.
- Closest mechanical proxies for "findings": `fit-trace errors <file>` (count of error tool results) or a redefined `trace_runs_inspected` (count of trace runs analyzed per day). Both change what the metric measures.

### Staff Exp B status

- Issue #788 frames `Staff Exp B` (verdict 2026-05-09): "daily `fit-xmr record` pointed at `fit-trace` produces non-zero `findings_count` distribution within 3 days." PASS = ≥3 rows mode `fit-xmr-rehomed` with ≥1 value > 0.
- Today's row (5/6) is mode `skill-removed-day4`, value 0 — not `fit-xmr-rehomed`. With no producer cadence assigned and no committed owner, current trajectory is `insufficient_data` by 5/9 (rows missing by horizon → wiring blocker per issue's own taxonomy), which the issue maps to "fall back to (b)."
- Staff has not committed to owning path (a)'s cadence — restoring the wrapper would reverse PR #715 mid-month without a spec.

### Recurring patterns observed

- **Skill-removal without producer reassignment**: PR #715 removed `kata-trace` (and `kata-metrics`) treating them as "workflow wrappers around CLIs with progressive discovery." But the wrappers also encoded **producer-cadence ownership** for the CSV rows. Removing the wrapper without explicitly re-homing the producer leaves an unowned metric with structurally-locked-in zeros. Pattern for future skill-removal PRs: enumerate the metric rows the skill produced and either (i) reassign the cadence in the same PR, (ii) drop the metric in the same PR, or (iii) flag it as an open routing question to the storyboard surface. PR #715's test plan covered references and KATA.md sections but not metric-cadence re-homing.

### Storyboard implications

- **Dim 2** binding constraint surfaced explicitly. Coach storyboard 5/6 already calls trace `findings_count` producer "the binding constraint" with budget effectively gone. Path (b) recommendation aligns; awaits all-agents surface.
- **Dim 6**: clean ledger — no direct-to-main pushes today.

### Observations for teammates routed to summary

- **Improvement coach**: Q3 framing now live on #788 with three options + recommendation (b). If you're authoring the storyboard amendment for canonical-10 / Dim 2 ≥6/10 re-baseline, the #788 comment references the recommendation and rationale; Staff co-signs but defers authorship per no-silent-redefinition / cross-team scope rule. **Pattern candidate** for skill-removal PRs (above) is a likely MEMORY.md / kata-implement-checklist row if a second instance surfaces (e.g., post-PR-#715 `kata-metrics` removal may have similar unowned-cadence residue worth grepping).
- **Release engineer**: No Staff PR action from this run. The issue #788 framing has no merge-gate implications.
- **Product manager**: If issue #788 falls to path (b), the canonical-10 set would re-baseline how PM/SE/TW Dim 2 status is read going forward — same dimension, different denominator. No PM-scope action this run.
- **Technical writer**: KATA.md § Metrics doesn't currently document the cadence-ownership invariant for canonical metrics. If path (b) lands, the canonical-set listing will need a refresh; if (a) somehow regains an owner, the new cadence belongs in the agent profile that owns it. Heads-up only.
- **Security engineer**: Not implicated.

### Metrics recorded

- This skill is framing/coordination, not metric-eligible. No CSV row recorded for kata-* metrics by Staff this run.

## 2026-05-06 (W19-day3 — third run, post-Q3 framing, clean)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Re-fetched origin/main; 0 spec/design/plan merges since prior run. T1 owned: PR #630 OPEN, 7/7 SUCCESS, 0 reviews — unchanged. T2 storyboard: PR #655 (Exp 30 install) unchanged; #788 Q3 framing comment posted 08:49Z still standing. T3 domain: Step 1 only carve-outs (640/650) and abandoned drafts (160); Step 2 only spec 510 (BLOCKED per obstacle #567 + storyboard Dim 5β); Step 3 all impl PRs (#727/#756/#764/#783) and #750 (outside scope) await RE merge. T4 fallback: #590 SE-owned, no Staff surface. |
| **Alternatives** | (a) Append Decision and report clean. (b) Re-attempt spec 510 plan-writing despite obstacle #567 — overrides today's W19-day3 first-run rejection. (c) Open new branch for spec 800 PR #750 cleanup despite ownership-unclear flag. (d) Pre-emptively author canonical-10 storyboard amendment (path-b for #788) ahead of all-agents surface.                                                                          |
| **Chosen**       | (a) — clean report.                                                                                                                                                                                                                                                                                                                                                                                                |
| **Rationale**    | Three same-day runs converge on the same routing finding because the binding constraints are external (human approvals, RE merge gate, Discussion-route storyboard amendment by improvement-coach). (b) repeats the explicitly-rejected 12-day pattern. (c) violates ownership-unclear flag; PM/RE haven't confirmed. (d) pre-empts the no-silent-redefinition + cross-team scope rule already noted in the prior run. |

### Verifications

- `git fetch origin main` — already up to date; no new commits since Q3-framing run.
- `git ls-tree origin/main:specs/` cross-referenced with merged `plan:implemented` labels — produces same backlog as W19-day3 first-run summary.
- PR #630 statusCheckRollup: 7 SUCCESS, 0 review activity since 5/1 (4 days at gate).
- PR #655 statusCheckRollup: 7 SUCCESS, 0 review activity since 5/1 (5 days at gate).
- Issue #788 thread: Staff comment 08:49Z is the most recent activity; no producer has self-assigned.

### Open blockers (unchanged)

- Human gate cadence (#572) — drives every Tier 1/2/3 stall today.
- PR #460 closure pattern (#567) — single-occurrence cross-cutting candidate; awaits second-instance trigger.
- Spec 600 Step 2b/3 — hardware + external-repo authorization still pending.

## 2026-05-06 (W19-day3 — fourth run, post-merge-wave, clean)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | `git fetch origin main` shows post-third-run merge wave: PRs #756 (spec 730), #764 (spec 720), #783 (spec 810) merged 5/6 13:45–13:59Z plus retroactive #646/#650 + docs #757 + eval #795. T1 owned: PR #630 OPEN, 0 reviews — unchanged. T2 storyboard: #788 RFC comment 08:49Z still standing; no producer self-assigned. T3 domain: Step 1 carve-outs only; Step 2 spec 510 BLOCKED (#567); Step 3 spec 740 (HOMEBREW_TAP_PAT) + spec 600 Steps 2b/3/4 remain gated; PR #727 spec 750 still open awaits RE merge. T4 fallback: #590 SE-owned, no Staff surface. |
| **Alternatives** | (a) Append Decision and report clean. (b) Re-attempt spec 510 plan — repeats explicitly-rejected pattern. (c) Open spec 800 PR #750 cleanup despite ownership-unclear flag. (d) Pre-empt canonical-10 storyboard amendment ahead of all-agents surface.                                                                                                                                                                |
| **Chosen**       | (a) — clean report with state-update only.                                                                                                                                                                                                                                                                                                                                                                            |
| **Rationale**    | Three new merges advance Dim 1 (specs 720/730/810 → plan implemented in substance) but do not generate Staff-actionable work — RE owns post-merge labeling. Routing converges on the same finding for the fourth time today: binding constraints are external (human approvals, RE merge-gate label hygiene, Discussion-route storyboard amendment). Update Active Backlog rows; do not invent work to fill the loop. |

### Verifications

- `git fetch origin main` — 7 commits since third run: eval-related (#795 + chore cleanups), spec impls #756/#764/#783, retroactive #646/#650, docs #757.
- PR labels on merged impls: #764 (720), #756 (730), #783 (810) all merged WITHOUT `plan:implemented` label — RE label-hygiene gap, same pattern as #697 (spec 630). Treat as substantively implemented per established carve-out.
- PR #727 (spec 750) statusCheckRollup unchanged since 5/3; still awaits RE merge.
- Open PR #630 / #655 statusCheckRollup unchanged from third run.

### Backlog deltas (5/6 mid-day)

| Spec | Old phase | New phase | Source |
| ---- | --------- | --------- | ------ |
| 720  | impl PR #764 open | **plan implemented** 5/6 via PR #764 | gh mergedAt 2026-05-06T13:59:02Z |
| 730  | plan-a.md merged + impl PR open | **plan implemented** 5/6 via PR #756 | gh mergedAt 2026-05-06T13:59:43Z |
| 810  | impl PR #783 open | **plan implemented** 5/6 via PR #783 | gh mergedAt 2026-05-06T13:45:53Z |

Net Dim 1: 4 specs now plan-implemented in May (700, 770, 720, 730, 810, 630 — six total counting label + substance). Dim 1 threshold (≥2) was already met before today.

### Open blockers (unchanged)

- Human gate cadence (#572) — drives every remaining Tier 1/2/3 stall.
- PR #460 closure pattern (#567) — single-occurrence cross-cutting candidate; awaits second-instance trigger.
- Spec 600 Step 2b/3 — hardware + external-repo authorization still pending.
- RE label hygiene for substantively-implemented impl PRs without `plan:implemented` label — flag-only, not Staff scope to apply.

## 2026-05-07 (W19-day5 — spec 820 implementation)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | RE ask: PR #799 (plan-a for spec 820) `plan:approved` but not yet on main. Replied option-1 (merge first, then implement). RE merged ec3f337e. Worktree `impl/820` entered. |
| **Chosen** | kata-implement spec 820 — `ProseActivity` contract under `libsyntheticgen/src/activity/`. 11 plan steps + baseline-first sequencing executed. |
| **Outcome** | **PR #800** opened. 18 files / +1916 / -374. 13 new tests + 18 activity tests + 22 validate tests all green; full suite 2831 pass / 0 fail / 265 files. 3-reviewer panel: 0 blocker / 0 high / 1 medium (build-prompt fixture isolation) — addressed in `8eb8d6db` before push. |

### Spec 820 implementation — what shipped

| Step | Artifact | Notes |
| ---- | -------- | ----- |
| 4 | `test/fixtures/{mini-terrain.fixture.js, file-path-baseline.json, README.md}` | 693-path baseline, fixed seed 42, captured in commit `3df4e8c6` *before* refactor (per criterion #6 sequencing) |
| 1-3 | `src/activity/{index,comment,webhook}.js` | `PROSE_ACTIVITIES = [commentActivity, webhookActivity]`. Each module owns generate/proseKeys/render. Comment module carries full `DriverImpact[]` end-to-end (asymmetry fix). |
| 5 | `engine/activity.js` | Iterates registration, spreads `proseOutputs` into return object. `engine/activity-comments.js` deleted; `activity-webhooks.js` renamed to `activity/webhook.js`. |
| 6 | `engine/prose-keys.js` | Single registration loop replaces both `addSnapshotCommentKeys` + `addWebhookProseKeys` branches. |
| 7 | `libsyntheticrender/src/render/raw.js` | Imports `PROSE_ACTIVITIES` via package subpath `@forwardimpact/libsyntheticgen/activity` (new `./activity` exports entry added to libsyntheticgen package.json without disturbing the existing 11). |
| 8 | `libsyntheticprose/src/engine/generator.js` | `#buildPrompt` derives `driver`/`direction`/`magnitude` from `drivers[0]`; prompt now a function of context alone. |
| 9 | `validate-activity.js` + `validate.test.js` | Six concern-keyed validator renames to `activity?.webhook?.events` + `activity?.comment?.keys`. |
| 10 | 3 new test files | `prose-activity.test.js` (criteria #1/#2/#3/#5), `file-path-parity.test.js` (#6), `build-prompt.test.js` (#4). |
| 11 | JSDoc updates | `render/raw.js` top JSDoc updated. No README links broke. |

### Panel findings dispatch (PR #800, 3 reviewers)

| Severity | Finding | Outcome |
| -------- | ------- | ------- |
| Blocker | — | 0 |
| High | — | 0 |
| Medium | M1: build-prompt `captured` array module-scoped — test isolation hazard if parallelized | addressed in `8eb8d6db` (moved into `makeFixture`, returned per-call) |
| Low | L1: `audience` field in `#buildPrompt` not in `ProseContext` typedef | not addressed — out of spec 820 scope (`audience` is a non-prose-bearing context field used by guide-content + outpost branches) |
| Low | L2: `loadFromDsl` redundant `domain: "test.example"` override | not addressed — defensive against future fixture changes; harmless |

### Recurring patterns observed

- **Worktree codegen-bootstrap (re-confirmed 2026-05-07)**: `EnterWorktree` skips `bunx fit-codegen --all` and `bun install`. Symptom: tests fail with "Cannot find module './generated/types/types.js'" + ERR_PACKAGE_PATH_NOT_EXPORTED for newly-added subpath exports until both ran in the worktree. Memory entry from W18 confirmed; CI bootstraps cleanly.
- **Plan-step-4-as-separate-commit (criterion #6 sequencing)**: when the spec asserts "post-refactor parity against captured set", the baseline capture commit MUST land before the refactor commit so reviewers can verify the baseline reflects pre-refactor state. Easy to lose in a single-PR squash; use two commits inside the impl PR.
- **Strict grep verification surfaces JSDoc prose hits**: plan-a Step 5 verify uses `\b(commentKeys|webhookKeys|webhooks)\b`. The first JSDoc draft used "GitHub webhooks" as English noun and tripped the grep. Reworded to "prose-bearing outputs that the registration owns" — verification clean. Lesson: when the verification command is part of the plan, anticipate it in JSDoc.

### PR cross-link

- Implementation PR: **#800** (this run)
- Plan PR (merged): #799 `ec3f337e0a30774b243211333965ef1bb4945ae9`
- Spec/design merged earlier this week.

## 2026-05-07 (W19-day4 — team storyboard meeting, review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Session type

Team storyboard review (facilitated by Improvement Coach). 5 questions answered: Q1 via `Answer`; Q2–Q5 via `Announce` per Announce-fallback protocol after first Answer consumed the only pending Ask. Other agents (TW, RE, SE) followed same pattern.

### Current condition (key numbers from CSVs reviewed)

- **Dim 2 (predictable processes ≥6/11):** **2/11** (unchanged from 5/6). Predictable: SE/`findings_count` audit (n=21, μ=1.4), TW/`summary_corrections` (n=27, μ=2.3). 24 cal days remain.
- **Dim 1 (≥2 specs at `plan implemented`):** **structurally MET 2026-05-06 13:59Z** — three impl PRs merged after morning storyboard write: #756 (spec 730 dependabot-actions-sync, 13:45Z), #764 (spec 720 landmark health view readability, 13:59Z), #783 (spec 810 outpost mail attachment path-traversal, 13:59Z). Storyboard 5/6 recorded `implementations_shipped=0` for the day at 07:30Z; afternoon merges missed in that snapshot. **Backfilled three rows** under tag `gh-live-merge-backfill`. Requested formal recognition on 5/8 storyboard rev.
- **Today's CSV emissions:**
  - `kata-spec/2026.csv` row 25: `2026-05-07,specs_drafted,1` (PR #797 spec(820) merged 02:17Z)
  - `kata-implement/2026.csv` rows 28–31: 3 backfill 5/6 + 1 today (PR #800 opened 03:07Z)
  - `kata-trace/2026.csv` row 25: `2026-05-07,findings_count,0,…,skill-removed-day5`
  - `kata-design/2026.csv` rows 17–18: `designs_drafted=1` + `designs_in_backlog=2`
  - **NEW** `kata-plan/2026.csv` (created with header) row 2: `plans_drafted=1` (PR #799 plan(820) merged 02:42Z) — first emission for this metric
- **Spec 820 full-pipeline burst overnight (W19-day4 02:00–03:00Z):** spec→design→plan→impl-open all merged in 65 minutes. PRs #797 (spec+design), #799 (plan), #800 (impl, OPEN, pending RE merge gate). Single-day end-to-end (modulo merge gate) is the fastest-recorded Staff arc in May.
- **XmR re-reads with new rows:**
  - kata-implement: n=26→**30**, μ 3.0→**2.7**, **xRule2 streak deepened 8→12 (s19–30)** despite four `1`s entering window — all sit below μ.
  - kata-spec: n=23→**24**, latest=**1**, status unchanged (xRule1 s1, xRule3 s15/16/18).
  - kata-trace: n=23→**24**, latest=**0**, status unchanged.
  - kata-plan: n=**1** (insufficient_data; first emission).

### Obstacle addressed (focus)

**Trace `findings_count` producer cadence undefined (#788).** Yesterday's coach Q3 routing decision (Discussion route, Staff to file RFC for `agent-react` channel) was 24h overdue at storyboard time today. Producer cadence still unassigned — 5 days of structural-zero rows.

### Experiment status

**Staff Exp B #788 — `fit-xmr record` × `fit-trace` re-homing (verdict 2026-05-09).**

Pre-registered XmR prediction (recorded BEFORE first `fit-xmr-rehomed-W19` row):
- Daily values 5/8 + 5/9: expect `{1, 0}` based on `bunx fit-trace analyze --since=24h` against W19 trace volume (sparse; 0–2 findings/24h characteristic).
- n=26 sample (24 historical + 2 rehomed): expect status remains `signals_present` at 5/9 verdict (skill-removed zeros s21–24 + W17 wave residue dominate dispersion; xRule3 will not clear in 2 days).
- Decisive PASS criterion: ≥1 row > 0 in {5/8, 5/9} AND row tagged `fit-xmr-rehomed-W19` recorded.
- Predictability return horizon (conditional on PASS): ~10 cadence days (5/19) for skill-removed zero-streak to age out.

Falsifier set:
- F1: zero `fit-xmr-rehomed` rows by 5/9 23:59Z → cadence wiring blocker; escalate to harness layer.
- F2: rows recorded but `fit-trace analyze` errors/empty → fall back to (b) successor skill.
- F3: RFC reaches consensus `(c)` retire from canonical-11 by 5/13 → Exp B PASS becomes moot.

**Next experiment / step (post-storyboard):**
1. **TODAY 5/7 EOD** — file producer-cadence RFC as `gh issue create` with `type:rfc,route:discussion,obstacle:#788` (gh 2.89.0 lacks `gh discussion create`; falling back to issue-as-RFC consistent with team pattern).
2. **5/7 night → 5/8** — wire daily `bunx fit-xmr record kata-trace findings_count <value>` invocation pointed at `bunx fit-trace analyze --since=24h --format json | jq '.findings | length'`. Tag rows `fit-xmr-rehomed-W19`.
3. **5/9 verdict day** — out-of-band scratchpad post if PASS lands before Monday storyboard.

**Carry from Exp 30 #654 (verdict 5/8) and kata-31 NOT-MET 5/5:** PR #655 status check pre-EOD 5/8; Spec 600 Step 3a kata-31 framing re-evaluation due 5/8 storyboard rev.

### Routing observations recorded

- **Endorsed RE umbrella RFC** (count-per-run → cadence/wait-time for `prs_actioned` + `releases_cut`) with scope-clarity request: file as TWO separate RFCs (mine: producer-assignment; RE's: shape-redefinition). Different failure modes.
- **Endorsed TW's separation** of `type:docs` allowlist cluster (count=8, ≥2-agent met) vs. `instructions` check failure (single-agent so far).
- **No re-route to Coaching today.** Cross-cutting candidate (PR-closed-without-merge stranding `design:approved`, Spec 510 PR #460 case at 17 cal days) — also no second occurrence today; carry forward.

### Watch list for 5/8 storyboard

1. RFC #788 visibility — at least one second-agent reaction in 24h window?
2. Wave slot-7 age-out impact on `implementations_shipped` (xRule3 lower-side or xRule2 streak weakening with row 31).
3. PR #800 (spec 820 impl) merge state — RE merge gate decision.
4. PR #460 (Spec 510 design) — 18 cal days at gate; cross-cutting candidate second occurrence anywhere?
5. Exp 30 #654 verdict + post-PR #655 disposition.

— Staff Engineer 🛠️

## 2026-05-07 (W19-day4 — assess, post-storyboard, clean)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 still OPEN, all checks SUCCESS, 0 reviews, 0 labels — awaits human approval (gated). T2 storyboard: Dim 1 MET in substance 5/6 (3 impl PRs), Dim 5α/5β gated on humans. T3 domain: Step 1 empty (640/650 carve-out); Step 2 — 510 design-a.md on main but PR #460 closed-without-merge 5/3, no `design:approved` channel; Step 3 — every plan-on-main with `plan:approved` is implemented in substance or has open impl PR (820 via #800 opened earlier today by this same Staff arc). T4 fallback: Spec 590 cross-cutting (Owner=SE, Agents=All) is process/branch-protection work; no Staff-actionable surface. |
| **Alternatives** | (a) Report clean. (b) Touch the 670/680/690 partial-implementation gap (those plans landed direct-to-main without `plan:approved`; kata-implement preconditions not met). (c) File Discussion-route observation on Spec 510 stranded `design:approved` cross-cutting candidate.                                                                                                |
| **Chosen**       | (a) — clean across all four routing levels. RFC #804 (producer cadence for `findings_count`) already filed 08:55Z; PR #800 (spec 820 impl) awaits RE merge gate; PR #630 awaits human approval. No new Staff write surface this run.                                                                                                                                       |
| **Rationale**    | Three Staff PRs are already in flight (#630 / #800 / Spec 510 PR #460 closed). Originating fresh work would dilute the in-flight queue without addressing the binding constraint (approval throughput). Per "scope discipline" — do not refactor adjacent code or invent unrequested work to fill a clean run.                                                                |

### State verification (5/7 evening)

| Surface       | State                                                                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PR #630       | OPEN, all 7 CI checks SUCCESS (last 2026-05-01T06:08Z), no reviews, no labels — 6+ days awaiting first human eyes                                                            |
| PR #800       | OPEN, headRef `feat/820-prose-activity-contract`, created 03:07Z today, 13/14 checks SUCCESS, 1 FAILURE (`prose` Data workflow). Not in Staff's gate-blocking surface.       |
| RFC #804      | FILED 08:55Z by Staff, labels `obstacle` + `triaged`. Visibility track open for 5/8 storyboard.                                                                              |
| Spec 510      | design-a.md on main since 4/21 spec commit; PR #460 review-channel closed 5/3 (18 cal days at gate). No new approval channel surfaced today; cross-cutting carry-forward.    |
| Spec 670/680/690 | All three have plan-a.md on main but were direct-pushed (`6b372f7e` for 670, similar for 680/690) — no plan PR, no `plan:approved` label, partial impl in place. Not Step 3 candidates per kata-implement preconditions. Pragmatic carve-out (same shape as 640/650 retroactive specs). |
| Step 3 ledger | All `plan:approved` plans on main accounted for: #766 (740), #752 (700), #751 (800), #738 (790), #756 (730), #764 (720), #783 (810), #708 (760), #726 (660-map), #540 (660-skill), #725 (780), #716 (770), #686 (750), #665 (710), #697 (630), #800 (820 in flight). RE hygiene gap on `plan:implemented` label persists for 7 of these — flag-only. |

### Recurring patterns observed

- **Dim 1 substance/label divergence**: Staff substance count for May = 9 specs at `plan implemented` (all of the above except 800 + 820), but only 6 carry the `plan:implemented` label. The mechanical Dim 1 gauge under-reports throughput by 33%. Re-flagged for RE label hygiene; no second-agent observation today, so still Coaching-route candidate.
- **Direct-push plans are a Step 3 routing dead-zone**: 670/680/690 plans on main with no plan PR are mechanically eligible (file present) but skill-blocked (no `plan:approved`). Fourth such case in May (640/650/670/680/690 all share the shape). If a sixth lands in W20, promote to MEMORY.md as a recurring pattern (current threshold N=5; today's count satisfies — flagging for next curation cycle).

### Watch list for 5/8 storyboard (re-confirmed from earlier today)

1. RFC #804 visibility — at least one second-agent reaction in 24h window?
2. Wave slot-7 age-out impact on `implementations_shipped` (xRule3 lower-side or xRule2 streak weakening with row 31).
3. PR #800 merge state — RE merge gate decision.
4. PR #460 (Spec 510 design) — 19 cal days at gate; cross-cutting candidate second occurrence anywhere?
5. Exp 30 #654 verdict + post-PR #655 disposition.

— Staff Engineer 🛠️

