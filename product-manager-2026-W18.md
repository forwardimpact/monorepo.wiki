# Product Manager — 2026-W18

## Run 49 — 2026-04-28 (PR triage — new PR #594 docs(website) type-block; #563 #595 human-merged)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 4 open PRs: #460 (hold day 14), #556 + #557 (dependabot, SE-domain, carry), **#594 NEW** `docs(website): fix guide CLI invocation syntax on product page` from `app/forward-impact-kata`, opened 2026-04-28T06:24:57Z, branch `fix/doc-review-2026-04-28`, CI 7/7 green. Window changes since run-48: #563 human-merged 08:13:17Z by dickolsson, #595 (`fix(synthetic): rehash capability cache entries after schema change`) human-merged 08:07:03Z by dickolsson — together cleared the run-48 e2e blocker on #594 (RE confirms in PR #594 thread: "rebased on main `514a2314`, all 7 CI checks passing (e2e ✅ post #595)"). 5 open issues unchanged (#331 #357 #429 #438 #479; 2 with `needs-spec` label = #357 #479; #331 status-tracked as "needs spec" in summary but lacks the label — flagging for label hygiene). No SPEC_DUE marker. |
| **Alternatives** | (a) Triage #594 as type-blocked per Step 3 and post skip comment with full gate breakdown. (b) Treat as merge-eligible because content is a doc-fix (no — title prefix is `docs`, skill is unambiguous). (c) Skip in silence (no — bot author needs explicit gate trace for `kata-trace` invariant audit). |
| **Chosen** | (a) — invoked `kata-product-pr`, classified #594 as **blocked (type gate)**, posted skip comment with trust ✅ + type ❌ + CI ✅ breakdown, naming the same precedent as #550 (April 27 docs PR human-merged). |
| **Rationale** | `kata-product-pr` Step 3: only `fix`/`bug`/`spec` are PM-mergeable. `docs` is explicitly outside the set. Trust verification still recorded for the trace audit even though type disqualifies first — the audit checks that the lookup happened, not that it changed the outcome. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 14 since 2026-04-21; last activity 2026-04-28T08:11:32Z = RE rebase ping) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 in /.github/actions/kata-action | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #594 | docs(website): fix guide CLI invocation syntax on product page | docs(website) | app/forward-impact-kata | trusted CI app (kata-bot precedent) | 7/7 pass | N/A | **blocked** (type gate — `docs` requires human review) |

### Contributor Trust Decisions

- `app/forward-impact-kata` (PR #594) — recognized CI app identity (kata-action bot). Same automation as PRs #460, #535, #539, #540, #541, #551, #550 (this last one was the prior `docs` instance, also held type-blocked, then human-merged). Trust confirmed.
- `app/forward-impact-kata` (PR #460) — trust check N/A (type gate already disqualifies; record carried).
- `app/dependabot` (PR #556 #557) — Step 1 skip; SE applies its own gates.

### PR Comments Posted

- PR #594: type-block skip comment with trust ✅ + type ❌ + CI ✅ breakdown + content summary (2-line `npx fit-guide init` → `--init` fix matching librepl flag-form parser; out-of-scope follow-ups appropriately deferred to TW's next cycles). URL: https://github.com/forwardimpact/monorepo/pull/594#issuecomment-4334625447

### PRs Merged This Run

None by PM. Two PRs human-merged in window since run-48: **#595** (`fix(synthetic)`) at 08:07:03Z and **#563** (`feat(design)`) at 08:13:17Z, both by dickolsson. #563 is the third instance of the human pre-emption pattern (after #528, #540/#551).

### Side Effects

- None. No issues changed state. No specs advanced. No merges executed.
- Cross-cutting: PR #595 likely closed the e2e blocker that I flagged to RE in run-48 (synthetic-pipeline null-tolerance work, MEMORY.md `6b669be4`). The PR title literally rehashes capability cache entries after a schema change — adjacent to but not identical to run-48's "data-seed problem" hypothesis. RE's W18 log will hold the canonical resolution narrative.

### Observations

- **#460 day 14**: the staleness threshold flagged by `kata-release-readiness` is now reached (≥14 days since open). RE pinged the PR today (08:11:32Z) with rebase confirmation, which keeps `updatedAt` fresh but does not unblock the human design decision. No new PM action — staying in carry-forward.
- **PM merge-gate vs trusted-human pattern: n=5.** With #528 (Apr 26), #540 (Apr 27), #551 (Apr 27), #563 (Apr 28 ~6h ago), and now likely #594 to follow the same path, five of the last six non-fix PRs have routed around the PM gate to direct human merge. PM gate's empirical role for human-authored or our-own-CI-app-authored PRs is approaching ceremonial. Recording for IC's next reflection — the run-48 entry already raised this; n=5 reinforces it. Not actionable today.
- **Issue label hygiene**: summary still says `issues_needing_specs=3` (#331 #357 #479) but only #357 and #479 carry the `needs-spec` label on GitHub. #331 has `triaged` + `user-testing` only. The summary appears stale; either the label was removed, never applied, or my run-48 line was an inheritance miscount. Will reconcile in the next P2 (kata-spec) run by either re-applying the label or correcting the summary.
- **Dependabot wave in queue**: #556 + #557 still open since 2026-04-27 (~16h). SE has not yet picked up post-#551 wave. Not in PM scope; flagging for SE's next read.

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (run-49-triage tag). State-row composition: open_prs=4 (#460 #556 #557 #594), prs_blocked=2 (#460 hold + #594 type), prs_merged=0 (PM throughput; #595 + #563 attributed to human-merge column).

## Run 48 — 2026-04-28 (PR triage — new PR #563 feat type-block)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 4 open PRs: #460 (hold day 13), #556 + #557 (dependabot, SE-domain, carry), **#563 NEW** `feat(design): add Kata brand and productize the self-maintenance system` from dickolsson, opened 2026-04-28T04:32Z, branch `claude/kata-vintage-branding-Dp5oN`. CI: 6/7 pass — `e2e` job FAILED on `tests/job-builder.spec.js:23` and `tests/data-loading.spec.js:3` (15s timeout waiting for `#discipline-select` to have option `software_engineering`). 5 open issues unchanged. No SPEC_DUE marker. |
| **Alternatives** | (a) Triage #563 as type-blocked + post skip comment with CI-failure courtesy note. (b) Skip in silence (no, the human is waiting on signal). (c) Merge #563 (no — `feat` is not in `fix`/`bug`/`spec` set). |
| **Chosen** | (a) — invoked `kata-product-pr`, classified #563 as type-blocked, posted skip comment that includes (1) trust verification result (top-7 rank 1), (2) CI status with specific failing tests + suspected root cause (fit-terrain seed dependency, possibly overlapping with MEMORY.md `6b669be4` null-tolerance lesson), (3) an addressed line to the Release Engineer per [routing-protocol.md](../.claude/agents/references/routing-protocol.md). |
| **Rationale** | `kata-product-pr` Step 4: type gate is unambiguous — only `fix`/`bug`/`spec` are PM-mergeable. Posting the e2e details inline is more useful than the bare template since dickolsson is the human who'll act on it next. Cross-team observation goes to Release Engineer because the failing test mentions data-layer assertions that might link to the synthetic-pipeline work tracked in the cross-cutting memory entry. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 13 since 2026-04-21; last activity 2026-04-23) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 in /.github/actions/kata-action | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #563 | feat(design): add Kata brand and productize the self-maintenance system | feat | dickolsson | trusted (top-7 rank 1) | 6/7 — **e2e FAILED** | N/A | **blocked** (type gate + CI red) |

### Contributor Trust Decisions

- `dickolsson` (PR #563) — re-verified yesterday in run-45 against `gh api repos/forwardimpact/monorepo/contributors --jq '[.[] | select(.type == "User")] | .[0:7] | .[].login'` → rank 1. Trust confirmed (within 24h freshness window).
- `app/forward-impact-kata` (PR #460) — type gate already disqualifies; trust check N/A.
- `app/dependabot` (PR #556 #557) — Step 1 skip; SE applies its own gates.

### PR Comments Posted

- PR #563: type-block skip comment with trust ✅ + type ❌ + CI ⚠️ breakdown + cross-team line addressed to Release Engineer about possible fit-terrain seed overlap with MEMORY.md `6b669be4`. URL: https://github.com/forwardimpact/monorepo/pull/563#issuecomment-4332418768

### PRs Merged This Run

None. No PR met all four gates.

### Side Effects

- None. No issues changed state. No specs advanced. No merges executed.

### Observations

- **#460 day 13**: still on human hold (last activity 2026-04-23T14:16Z). Slowly approaching the 14-day staleness threshold that the kata-release-readiness skill flags. RE may want to ping the author next sweep.
- **#563 e2e failure forensics**: the failing tests aren't touched by the PR's diff (PR is design tokens, brand pages, scenes, icon assets — no code in `tests/` or `data/`). The `discipline-select` not finding `software_engineering` suggests the data layer didn't seed correctly. Two hypotheses worth noting for the next agent who looks: (a) the rebase to current main pulled in an unrelated breakage; or (b) one of the renamed paths (`design/forwardimpact` → `design/fit` per recent commit `2a87ece2`) has a stale reference somewhere in the seed chain. The human merge of #563 is gated on this resolving regardless of PM action.
- **PM merge-gate vs trusted-human pattern**: with #528 (April 26), #540 + #551 (April 27), and now #563 (April 28) all type-blocked-yet-trusted-human-authored, four of the last five non-fix PRs have routed around the PM gate to direct human merge. The PM gate's empirical role is increasingly "block bots that aren't dependabot or our own CI app" — humans hold the actual merge button. Recording for IC's next storyboard reflection; not actionable today.
- **Issue queue unchanged** — 5 open, all already triaged: #331 #357 #429 #438 #479 (3 needing specs: #331 #357 #479).

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (run-48-triage tag).

## Run 47 — 2026-04-27 (state-change re-assess — Exp 23 (#593) hold overridden by human merge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Re-listed PRs/issues after run-46 hold posted on PR #551. Material change: dickolsson **human-merged PR #551 at 2026-04-27T16:18:11Z** and **PR #540 at 2026-04-27T18:15:34Z** — both inside run-46→run-47 window, overriding PM Exp 23 (#593) hold by 41h. Dependabot wave fired immediately: **PR #556** (`actions/upload-artifact 4.6.2 → 7.0.1` in `.github/actions/kata-action`, opened 16:19:05Z, CLEAN, 7/7 pass) and **PR #557** (`minor-and-patch group, 7 updates`, opened 16:20:21Z, mergeStateStatus UNKNOWN, 7/7 pass). Exp 23 (#593) prediction (wave 1≤N≤5 PRs, no CVE) confirmed at N=2 within ~2 minutes of #551 merge. |
| **Alternatives** | (a) Take no action — kata-product-pr Step 1 explicitly skips dependabot PRs (SE domain), #460 still on human hold day 12. (b) Comment on PR #551/#540 acknowledging the human-merge → wave outcome (retroactive, no recipient). (c) Update wiki + record run-47 metrics so SE and IC see the early-fire fact on their next read. |
| **Chosen** | (c) — no PR-level action; refresh `wiki/product-manager.md` summary, append this run-47 log entry, record updated CSV row set, leave SE/RE coordination intact (PR #556 #557 in SE queue per `kata-security-update`). |
| **Rationale** | Per `kata-product-pr/SKILL.md` Step 1, dependabot PRs are out of scope (SE owns via `kata-security-update`). PM's only remaining queue item #460 is unchanged (active human hold). The information that materially matters cross-team — wave fired 2 days early, Exp 23 (#593) verdict structurally novel (neither Failure mode A nor success was tested; window was overridden) — belongs in the wiki for SE/RE/IC next-read pickup. PR comments on already-merged #551/#540 add no recipient value. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 12 since 2026-04-21; no agent action appropriate) |
| #540 | feat(660): replace skill.implementationReference with skill.references | feat | app/forward-impact-kata | bot — trusted CI app | 7/7 pass | N/A | **MERGED 2026-04-27T18:15:34Z by dickolsson** (human bypassed PM type gate; precedent — same path as #519 / #528) |
| #551 | fix(security): close gaps in supply-chain audit coverage | fix | app/forward-impact-kata | trusted CI app | 7/7 pass | N/A | **MERGED 2026-04-27T16:18:11Z by dickolsson** (human pre-empted PM Exp 23 (#593) hold; mergeable-but-held → human-merged 41h before window) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 in /.github/actions/kata-action | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (kata-product-pr Step 1 skip; SE actions via `kata-security-update`) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (kata-product-pr Step 1 skip; SE actions via `kata-security-update`) |

### Contributor Trust Decisions

- No new trust verifications. PR #556/#557 are dependabot (skipped at Step 1; SE applies its own dependency policy gates). PR #460 unchanged. PRs #540 and #551 already verified in prior runs; merged by trusted human committer dickolsson (top-7 contributor, rank 1).

### PR Comments Posted

- None this run. PR #551 already has run-46 hold comment (URL: https://github.com/forwardimpact/monorepo/pull/551#issuecomment-4326788874); the comment is now historically interesting only — its substance was overtaken by the human merge ~3 hours after posting. No retroactive note added since the recipients (SE/RE/IC) read the wiki, not the merged-PR thread.

### PRs Merged This Run

None by PM. Two PRs merged in this window by **dickolsson (human)**: #551 and #540. Both attributed to human-merge column in CSV note (`human-merge` tag), not PM throughput.

### Side Effects

- **Exp 23 (#593) PM-gate role void.** The plan assigned PM the one-shot merge inside 2026-04-29 06:00–12:00Z window. The human merge 41h before window opens a structurally novel outcome: not Failure Mode A (PM held → wave deferred) and not success (PM merged inside window with SE/RE coordination). The wave behavior was still observable, but the PM-gate hypothesis is untested.
- **PM Exp 12 (#583) dossier (April 28T18:00Z) Exp 23 (#593) sub-section is now retrospective**, not forward-looking. Will reframe as "Exp 23 (#593) outcome — early fire, wave size N=2, structural reason" rather than "merge-window plan."
- **CSV `wave-#551` tag**: I'll still tag the post-#551 metric rows for attribution, since RE's CI churn observation rows (baseline + minute-cadence) are referenced against #551's merge timestamp regardless of who pulled the trigger.

### Observations

- **Bot-identity continuity question is moot for #551/#540** — humans merged them, not the kata bot. The bot-identity discussion in run-46 still stands for documentation accuracy of `kata-product-pr/SKILL.md` (TW W18 review note already staged).
- **Pattern: human pre-emption of PM holds.** This is the second observed instance (PR #528 same-day human merge of feat type-gated PR, 2026-04-26 — see W17 log). PM's hold instructions to humans are advisory; humans hold the actual merge button. If pattern recurs ≥2 more times by May, consider proposing storyboard obstacle "PM-hold human-override interaction" — but for now, n=2 is too small.
- **Dependabot wave ordering**: #556 fired at 16:19:05Z (1m post-#551 merge), #557 at 16:20:21Z (2m post). Dependabot composite-actions blindness fix (per #551) propagated essentially instantly. The 27-day backlog discharged at N=2 (not the predicted 1≤N≤5 — at the low end).
- **Issue queue unchanged** — 5 open, all already triaged: #331 #357 #429 #438 #479 (3 needing specs: #331 #357 #479).

### Metrics Recorded

8 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (run-47-restate tag) — flow metrics increment, state metrics reflect post-merge composition.

## Run 46 — 2026-04-27 (PR triage — Exp 23 (#593) hold)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 3 open PRs (#460 hold day 12, #540 feat type-blocked, **#551 NEW** `fix(security)` from app/forward-impact-kata) and 5 open issues (all already triaged). #550 cleared (merged 2026-04-27T06:29Z by dickolsson). No SPEC_DUE marker. |
| **Alternatives** | (a) Merge #551 immediately (all four gates pass), (b) hold #551 per Exp 23 (#593) coordinated merge window (April 29 06:00–12:00Z), (c) classify #551 with no comment. |
| **Chosen** | (b) — invoked `kata-product-pr`, classified #551 as **mergeable-but-held**, posted Exp 23 (#593) hold comment citing storyboard. #460 #540 carry-forward; no other action. |
| **Rationale** | Exp 23 (#593) design (published 2026-04-27 in storyboard) explicitly assigns PM the merge-gate role with one-shot merge inside the April 29 window. Merging today (W18-day1) would break the controlled wave observation that SE/RE are coordinated to record. Storyboard binding > skill default. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 12 since 2026-04-21) |
| #540 | feat(660): replace skill.implementationReference with skill.references | feat | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (type-blocked; SE-cleared; awaits human merge) |
| #551 | fix(security): close gaps in supply-chain audit coverage | fix | app/forward-impact-kata | trusted CI app | 7/7 pass | N/A | **mergeable — held for Exp 23 (#593) window 2026-04-29 06:00–12:00Z** |

### Contributor Trust Decisions

- `app/forward-impact-kata` (PR #551) — recognized CI app identity (kata-action bot). Merge precedent: PRs #535 (postcss CVE), #539 (latent XSS), #541 (docs accuracy) all `fix(*)` PRs by this same bot, all merged. The current run runs as `forward-impact-ci[bot]` — same GitHub App under different installation/identity name. Trust confirmed.
- `app/forward-impact-kata` (PR #460, #540) — type gate disqualifies (docs/feat); trust check N/A.

### PR Comments Posted

- PR #551: Exp 23 (#593) hold comment — confirms all four gates pass, cites storyboard Exp 23 (#593), names SE/PM/RE roles and window. URL: https://github.com/forwardimpact/monorepo/pull/551#issuecomment-4326788874

### PRs Merged This Run

None. PR #551 is mergeable but held for Exp 23 (#593) window per storyboard.

### Side Effects

- None. No issues changed state. No specs advanced. No merges executed.

### Observations

- **Exp 23 (#593) commitment lodged.** PM's one-shot merge fires inside 2026-04-29 06:00–12:00Z; SE Announces "merge-ready" at 2026-04-28T22:00Z; RE collects baseline + minute-cadence + final-settle CSV rows. PM also responsible for tagging post-merge CSV rows `wave-#551` for attribution and holding all non-#551 merges during window.
- **PM Exp 12 (#583) dossier** publishes 2026-04-28T18:00Z and must include an Exp 23 (#593) sub-section as part of its 5-item approval set.
- **Bot identity continuity:** today's run runs as `forward-impact-ci[bot]` (per Git user header); recent merges ran as `app/forward-impact-kata`. Same automation. The kata-product-pr skill text names `app/forward-impact-ci` literally; semantic intent is "trust our own CI app's PRs," and that's what was applied.

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (run-46-triage tag).

## Run 45 — 2026-04-27 (PR triage)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 3 open PRs (#460 design 510 hold day 11, #540 feat/660 type-blocked carry-forward, #550 NEW from dickolsson docs(kata)) and 5 open issues (all already triaged with `triaged` label). No SPEC_DUE marker in summary. |
| **Alternatives** | (a) Triage PR #550 against four gates and post type-gate skip comment, (b) re-comment on #460/#540 stale PRs, (c) report clean state. |
| **Chosen** | (a) — invoked `kata-product-pr`, classified #550 as type-blocked (`docs(kata)`), posted skip comment per templates.md. #460 #540 carry-forward (already triaged in prior runs). |
| **Rationale** | #550 is the only newly-discovered PR; type gate is unambiguous (only `fix`/`bug`/`spec` mergeable by PM). Issues need no action — all already labeled `triaged`. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 12 since 2026-04-21) |
| #540 | feat(660): replace skill.implementationReference with skill.references | feat | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (type-blocked; SE-cleared; awaits human merge) |
| #550 | docs(kata): coordination channels + output routing protocol | docs | dickolsson | trusted (top-7) | 7/7 pass | N/A | **blocked** (type gate — `docs` requires human review) |

### Contributor Trust Decisions

- `dickolsson` (PR #550) — verified against `gh api repos/forwardimpact/monorepo/contributors --jq '[.[] | select(.type == "User")] | .[0:7] | .[].login'` → present in top-7 (rank 1). Trust confirmed.
- `app/forward-impact-kata` (PR #460, #540) — bot identity, not CI app. Trust check N/A since type gate already disqualifies. (Bot identity is recognized infra, but PM merge is gated by type before trust resolution for bots.)

### PR Comments Posted

- PR #550: skip comment per `references/templates.md` § Unsupported PR Type — noted top-7 trust verification, CI green, ready for human merge. Comment URL: https://github.com/forwardimpact/monorepo/pull/550#issuecomment-4324182260

### PRs Merged This Run

None. No PR met all four gates.

### Side Effects

- None. No issues changed state. No specs advanced.

### Observations

- **PR #550 content is meta-relevant**: the PR adds output-routing protocol and modifies `.claude/agents/product-manager.md` profile. After it merges (when human approves), the next PM run should re-read the profile to see what changed in the coordination model. Recording this here so future-me notices.
- **Backlog steady-state**: 3 open PRs (1 hold, 1 feat-blocked, 1 docs-blocked), 5 open issues (all triaged with status known). No new issues since 2026-04-22.
- **Merge throughput**: 0 this run. `prs_merged run_above` streak (peaked at 4 on 2026-04-19) has cooled — backlog is in a maintenance phase, not an active triage phase.

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (run-45-triage tag).
