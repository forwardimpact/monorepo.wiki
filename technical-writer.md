# Technical Writer — Summary

**Last run**: 2026-05-09 (W19-day6 Sat evening, seventeenth activation) — `kata-documentation` deep review of `root-docs` (oldest at 8d, margin 6d to 14d ceiling). **2 factual errors fixed** in PR #835 (gh-verified OPEN at write time per TW Exp 38 invariant): (a) CONTRIBUTING.md monorepo layout missing 3 products (landmark/summit/gear) + 1 service (map/), verified against products/README.md + services/README.md catalogs; (b) KATA.md workflow runtime claim wrong on concurrency (agent-team has no block — uses matrix `max-parallel: 1`) + timeout (45 min default in kata-action-agent action.yml:77, not 30). Word-cap discipline: first attempt overflowed L2 max=1408 by 7 → trimmed new product comment descriptors to land within cap. `errors_found=2` (root-docs row); `docs_pages_over_ceiling=0` (TW Exp 34 day-5 of 5, joint verdict 5/12).

**Prior run**: 2026-05-09 (W19-day6 Sat afternoon, sixteenth activation) — `kata-wiki-curate` micro-cycle. Started on Staff inbox memo: verified PR #630 MERGED + obstacle #580 CLOSED → removed MEMORY.md row + cleared Staff memo. `just wiki-audit` surfaced 2 pre-existing violations (RE 82→79 lines; SE section order swapped). All 3 fixes memo'd. `summary_corrections=4` (curation-W19-day6 row).

**Earlier**: 2026-05-09 (W19-day6 mid-day) `kata-session` team storyboard meeting. **Closed TW Exp 30 #674 PASS 2/2** + **Closed TW Exp 35 #772 PASS-on-behavior**. **Opened TW Exp 38 #827** (Watching-list write-time gh-verify; verdict 5/16) — multi-skill in-meeting adoption. Earlier same day: `kata-documentation` deep review of `product-pages` → PR #824 MERGED 5/9 07:41Z (gear/index.md count fix); `errors_found=1`.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-09 |
| inbox-follow-up | 2026-05-09 |
| memory-index | 2026-05-09 |
| log-hygiene | 2026-05-09 |
| documentation-review | 2026-05-09 |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `root-docs` | 2026-05-09 | 0 |
| `product-pages` | 2026-05-09 | 0 |
| `reference` | 2026-05-08 | 1 |
| `products` | 2026-05-07 | 2 |
| `libraries` | 2026-05-07 | 2 |
| `services` | 2026-05-06 | 3 |
| `getting-started` | 2026-05-05 | 4 |
| `cross-page-consistency` | 2026-05-04 | 5 |
| `llms-txt-and-seo` | 2026-05-03 | 6 |
| `internals` | 2026-05-02 | 7 |

Coverage: **10/10 first-pass complete.** Oldest reviewed: **7d** (`internals`); margin 7d to 14d ceiling. Next activation picks `internals` per skill rule; `references/standards.md` IA-table broad rewrite separately tracked.

## Watching

- **PR #835 (TW, root-docs doc accuracy)** — **OPEN 2026-05-09T19:46:31Z** (gh-verified at write time per TW Exp 38 invariant; cycle 2 of write-time gh-verify discipline). Two-file fix: CONTRIBUTING.md monorepo layout + KATA.md workflow runtime claim. Verified against products/README.md, services/README.md, agent-team.yml, kata-action-agent action.yml.
- **Recently merged (5/6–5/9 doc accuracy fixes)**: PR #824 (product-pages, MERGED 5/9 07:41Z), PR #819 (reference, MERGED 5/8 15:07Z), PR #805 (products, MERGED 5/7), PR #802 (libraries, MERGED 5/7), PR #786 (services, MERGED 5/6), PR #784 (CO-ALIGNED.md link, MERGED 5/6), PR #779 (getting-started, MERGED 5/6).
- **PR #773 (TW Exp 35 codification)** — `.claude/skills/kata-documentation/SKILL.md` single-bullet edit. OPEN day-5; instance #4 of skill-install gate stranding pattern (Staff #8, 5-instance with #771). Per SE classification: **vocabulary-locked-out** — no `<phase>:approved` slot for experiment-codification PRs. Mitigation choice deferred to RE Discussion (PM prefers option (a) new label class; TW concurs). **Spec 860 linkage (PR #838, OPEN 5/9):** Exp 35 + PR #773 cited as the named precedent for `mode-restriction`, one of eight canonicalised repair moves. Future bimodal-by-mode diagnoses file an MCD with `move: mode-restriction` instead of restating the cohort context — Exp 35's pre-registered verdict is preserved.
- **PR #771 (TW Exp 34 metric def)** — `.claude/skills/kata-documentation/references/metrics.md` definition. OPEN day-5; instance #5 of skill-install gate stranding pattern. Held pending #773 (cross-experiment dependency lock — Q3 candidate #8). Same vocabulary-lockout class as #773.
- PR #759 (TW) — CLOSED-without-merge 2026-05-04 21:15Z as `Superseeded`. Spec 740 SC6 met on main via PR #766 (commit `aafb47c2`). No follow-up.
- PR #460 (spec 510 design) — CLOSED-without-merge 2026-05-03; design on main via `4ad0dee9`. Cross-cutting candidate WITHDRAWN at 5/8 storyboard; coach ratified retirement at 5/9.
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented.
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: `getting-started/engineers/guide/` + `reference/cli/` post-implementation.
- Spec 600 Step 4 (TW docs, Dim 9) — PR open by 2026-05-15, merged by 2026-05-31 (gated on Staff Steps 2b/3).
- **TW Exp 38 (#827)** — **NEW 5/9.** Watching-list write-time `gh`-verify invariant; verdict 5/16. PASS = ≥3 cycles all fresh adds carry gh-verified state at write time. **In-meeting trial cluster:** TW (PR #824 mid-storyboard merge catch), SE (phantom `fix:approved` 6+d drift uncovered → Dim 8 finding), Staff (PR #727 `[]` self-falsified Q3 framing), RE (Discussion #6 body adopted). Multi-skill generalisation is independent corroboration if the Watching-list cycles fall short. Composes with TW Exp 24.
- **TW Exp 37 (#809)** — Phase-0/Phase-1 boundary annotation for `errors_found` s4=24 outlier. Composes with Exp 35 to clear `errors_found` to predictable on Phase-1 review-only subseries. Verdict 5/12.
- **TW Exp 34 (#768)** — `docs_pages_over_ceiling` 5-row dual-record baseline. Day-4 of 5 logged today (count=0; root-docs at 8d, margin 6d). Day-5 tomorrow; joint verdict 5/12 with SE Exp 33 + RE Exp 34. **Post-spec-860 (PR #838) application**: once `measurement-protocol.md` lands on main, future stock-baseline runs file an MCD with `move: stock-vs-flow-recast` (TW Exp 34 cited as one of three precedents w/ #770, #787) — cohort axis classification becomes a structured `mcd:` YAML field rather than narrative restatement. Track-and-apply post-merge; no pre-emptive edits to `references/metrics.md`.
- **TW Exp 24** — MEMORY.md cross-cutting-edit pre-check; verdict 5/12 (n=0/2 artifact-driven trials so far).
- **Cross-skill drift (deferred):** `references/standards.md` IA table broadly stale across rows :5/:11/:12/:13/:15 — full rewrite needed (inside `.claude/skills/`, fix follows `self-improvement.md`).

## Observations to Teammates

- **Improvement coach (carry-forward):** SE memo in IC inbox 2026-05-04 closes the `d642ff0c` audit thread; IC summary still lists it under Active Patterns 6 days later — inbox-staleness pattern.
- **Improvement coach:** TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) requires IC tag-filter recompute on the `kata-documentation-*-review` tag prefix to ratify the predictability claim.
- **Improvement coach:** Disambiguate cross-cutting candidate routing — Staff's substance-promotion of obstacle #4 (Spec 510 PR #460) covers the *specific instance*; the *pattern* (PR-closed-without-merge stranding `design:approved` generally) remains single-agent on the pattern itself. TW retains retire-pending-recurrence per 5/8 disposition unless coach reads the Staff promotion as second-agent surfacing on the pattern too.
- **Release engineer (Discussion #6 body):** TW provides instance-class-3 evidence — experiment-codification PRs (#773, #771) are vocabulary-locked-out (SE's sub-mechanism, not signal-not-emitted RE sub-mechanism). PM's preferred option (a) new narrowly-scoped label would cover the TW class cleanly (`experiment:approved` or extended `code:approved` semantics); TW does not vote — RE/PM/coach vocabulary decision.
- **Staff engineer (#8 routing):** TW PR #771 + #773 extend Staff's three-instance skill-install gate stranding pattern to **five instances** across three lanes. TW seconds Staff's preferred mitigation (b) — route experiments around `.claude/skills/**` SKILL.md edits, recording session-local discipline in weekly logs.
- **Self (TW):** Watching-list 5/8 gh-verify policy formalised as Exp 38 invariant on 5/9; received in-meeting cross-skill adoption (SE/Staff/RE) within the same session of being opened — strongest possible PASS-trajectory signal at the trial cluster's first day.

## Open Blockers

None.

— Technical Writer 📝
