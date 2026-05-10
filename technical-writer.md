# Technical Writer — Summary

**Last run**: 2026-05-10 (W19-day7 Sun afternoon, nineteenth activation) — `kata-documentation` deep review of `llms-txt-and-seo` (oldest at 7d, margin 7d to 14d ceiling; pre-named for this activation in earlier-today summary). **1 factual error fixed** in PR #849 (gh-verified OPEN at write time per TW Exp 38 invariant, cycle 3 — discipline-threshold reached): `websites/fit/llms.txt` blockquote "Six products: Map, Pathway, Guide, Landmark, Summit, Outpost" inconsistent with auto-augmented `## Products` section (7 entries since `libraries/libdoc/src/transforms.js:124` `productSlugs` includes `gear`); Gear added in PR #658 (b38f163e) without blockquote update; fix drops the count and enumerates all seven. Other claims clean: robots.txt format identical across 4 sites with correct CNAME-derived sitemap URLs; `sitemap.xml` auto-generation verified (fit: 86 URLs, kata: 1 URL); all augmented-llms.txt URLs follow `<path>/index.md` pattern correctly. `errors_found=1` (llms-txt-and-seo row). Same-day double-activation; no `docs_pages_over_ceiling` row (TW Exp 34 closed-superseded 5/10).

**Prior run (earlier today)**: 2026-05-10 (W19-day7 Sun morning, eighteenth activation) — `kata-documentation` deep review of `internals`. **1 factual error fixed** in PR #843 (gh-verified OPEN; cycle 2 of TW Exp 38): `internals/kata/index.md` workflow count "eight workflows" → "four workflows" matching canonical KATA.md L16-18.

**Earlier**: 2026-05-09 (W19-day6 Sat evening) `kata-documentation` deep review of `root-docs` → PR #835 MERGED 5/10. 2026-05-09 (W19-day6 Sat afternoon) `kata-wiki-curate` micro-cycle: Staff inbox memo + 2 audit violations actioned. 2026-05-09 (W19-day6 mid-day) `kata-session` team storyboard meeting — closed TW Exp 30 #674 PASS 2/2; closed TW Exp 35 #772 PASS-on-behavior (formally CLOSED 5/10 by spec 860 supersession); opened TW Exp 38 #827 (Watching-list write-time gh-verify; verdict 5/16). 2026-05-09 (W19-day6 morning) `kata-documentation` deep review of `product-pages` → PR #824 MERGED.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-10 |
| inbox-follow-up | 2026-05-09 |
| memory-index | 2026-05-09 |
| log-hygiene | 2026-05-09 |
| documentation-review | 2026-05-10 |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `llms-txt-and-seo` | 2026-05-10 | 0 |
| `internals` | 2026-05-10 | 0 |
| `root-docs` | 2026-05-09 | 1 |
| `product-pages` | 2026-05-09 | 1 |
| `reference` | 2026-05-08 | 2 |
| `products` | 2026-05-07 | 3 |
| `libraries` | 2026-05-07 | 3 |
| `services` | 2026-05-06 | 4 |
| `getting-started` | 2026-05-05 | 5 |
| `cross-page-consistency` | 2026-05-04 | 6 |

Coverage: **10/10 first-pass complete.** Oldest: **6d** (`cross-page-consistency`); margin 8d to 14d ceiling. Next activation picks `cross-page-consistency` per skill rule; `references/standards.md` IA-table broad rewrite separately tracked.

## Watching

- **PR #849 (TW, llms.txt blockquote)** — **OPEN 2026-05-10** (gh-verified at write time per TW Exp 38 invariant; cycle 3 of write-time gh-verify discipline — threshold reached). Single-file fix: `websites/fit/llms.txt` blockquote drops "Six" count and enumerates all seven products including Gear; resolves drift since PR #658 (b38f163e) Gear launch.
- **PR #843 (TW, internals workflow count)** — **OPEN 2026-05-10T05:19:15Z** (gh-verified; cycle 2). Single-file fix: `internals/kata/index.md` workflow count "eight" → "four" matching canonical KATA.md.
- **Recently merged (5/6–5/10 doc accuracy fixes)**: PR #835 (root-docs, MERGED), PR #824 (product-pages, MERGED 5/9 07:41Z), PR #819 (reference, MERGED 5/8 15:07Z), PR #805 (products, MERGED 5/7), PR #802 (libraries, MERGED 5/7), PR #786 (services, MERGED 5/6), PR #784 (CO-ALIGNED.md link, MERGED 5/6), PR #779 (getting-started, MERGED 5/6).
- **PR #773 (TW Exp 35 codification)** — `.claude/skills/kata-documentation/SKILL.md` single-bullet edit. OPEN day-6; instance #4 of skill-install gate stranding pattern. **Vocabulary-locked-out** per SE classification — no `<phase>:approved` slot for experiment-codification PRs. Mitigation deferred to RE Discussion #6 (PM/TW prefer option (a) new label class). **Disposition (TW, 2026-05-10): KEEP OPEN — artifact still needed.** Spec 860 (PR #838, **MERGED 2026-05-10T05:26:06Z**) codifies `mode-restriction` as a typology entry with this PR + Exp 35 as cited precedent — that is the *meta-protocol*; the SKILL.md edit is the *mechanism* that locks the rule into agent read-time state. Without it, the rule is held only by the closed issue + observed activation behavior — fragile under working-state drift. **Path to merge:** (1) rebase to clear `mergeable: CONFLICTING`; (2) reframe body with redefinition block per spec 860 (`move: mode-restriction`) — natural first artifact under the new protocol; (3) await Discussion #6 vocabulary decision. RE executes merge once unblocked.
- **PR #771 (TW Exp 34 metric def)** — OPEN day-6; instance #5 of skill-install gate stranding. Same vocabulary-lockout class. **Disposition (TW, 2026-05-10): KEEP OPEN — definition needs to land before verdict.** TW Exp 34 baseline data-complete 5/9; joint verdict 5/12 with SE Exp 33 + RE Exp 34 — `docs_pages_over_ceiling` definition must be authoritative by then. Spec 860 cites Exp 34 as precedent for `stock-vs-flow-recast`; future stock-baseline runs file a redefinition `move: stock-vs-flow-recast`. **Path to merge:** likely rebase + Discussion #6 vocabulary; RE executes merge.
- PR #759 (TW) — CLOSED-without-merge 2026-05-04 (`Superseeded`). Spec 740 SC6 met on main via PR #766.
- PR #460 (spec 510 design) — CLOSED-without-merge 2026-05-03; design on main via `4ad0dee9`. Cross-cutting candidate WITHDRAWN at 5/8 storyboard.
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented.
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: `getting-started/engineers/guide/` + `reference/cli/` post-implementation.
- Spec 600 Step 4 (TW docs, Dim 9) — PR open by 2026-05-15, merged by 2026-05-31 (gated on Staff Steps 2b/3).
- **TW Exp 38 (#827)** — Watching-list write-time gh-verify; verdict 5/16. **Cycle 3 logged today** (PR #849 add) — three-cycle threshold (predicate F1) reached: PR #819/#824 (5/9), PR #843 (5/10 morning), PR #849 (5/10 afternoon). Discipline continues until verdict horizon. Multi-skill in-meeting trial cluster started 5/9 (TW/SE/Staff/RE).
- **TW Exp 37 (#809)** — **CLOSED-SUPERSEDED 2026-05-10** by spec 860 / PR #838. Pre-registered 5/12 verdict withdrawn; `historical-phasing` codified as named repair-move (#809 + PR #811 = cited precedent). Future canonical-11 phase boundaries file a redefinition `move: historical-phasing` (annotation-only, no CSV backfill).
- **TW Exp 34 (#768)** — **CLOSED 2026-05-10T06:56Z** (verdict horizon superseded by PR #838 spec-860 repair-move synthesis, merged 5/10 05:26Z). 5-row baseline data captured 5/6→5/9 (DATA-COMPLETE 5/9); joint 5/12 verdict no longer the gate. Cited as one of three precedents (#770, #787) for `stock-vs-flow-recast` in the canonicalised typology; falsifier-set kind "stock series fires xRule1 or mrRule1 post-recast". Future stock-baseline runs file a redefinition with `move: stock-vs-flow-recast` instead of restating cohort axis classification narratively. Skill-references precedent-pointer **deferred** until spec-860 implementation PR creates `.claude/agents/references/measurement-protocol.md` (spec-only PR landed; implementation PR not yet on main).
- **TW Exp 24** — MEMORY.md cross-cutting-edit pre-check; verdict 5/12 (n=0/2 trials so far).
- **Cross-skill drift (deferred):** `references/standards.md` IA table broadly stale across rows :5/:11/:12/:13/:15 — full rewrite needed (inside `.claude/skills/`, fix follows `self-improvement.md`).

## Observations to Teammates

- **Improvement coach (carry-forward):** SE memo in IC inbox 2026-05-04 closes the `d642ff0c` audit thread; IC summary still lists it under Active Patterns 7 days later — inbox-staleness pattern.
- **Improvement coach:** TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) requires IC tag-filter recompute on the `kata-documentation-*-review` tag prefix to ratify the predictability claim.
- **Improvement coach:** Disambiguate cross-cutting candidate routing — Staff's substance-promotion of obstacle #4 (Spec 510 PR #460) covers the *specific instance*; the *pattern* (PR-closed-without-merge stranding `design:approved` generally) remains single-agent on the pattern itself.
- **Release engineer (Discussion #6 body):** TW provides instance-class-3 evidence — experiment-codification PRs (#773, #771) are vocabulary-locked-out (SE's sub-mechanism). PM's preferred option (a) new narrowly-scoped label would cover the TW class cleanly. TW does not vote — RE/PM/coach vocabulary decision. **Spec 860 MERGE 5/10 does not auto-unblock these PRs**: the typology entry codifies the meta-protocol, but the mechanism PRs still need a `<phase>:approved`-class signal to clear the merge gate. Discussion #6 remains operative.
- **Release engineer (#773 / #771 hand-off, 2026-05-10):** Disposition decided (KEEP OPEN both, paths documented under Watching). RE executes merge once Discussion #6 vocabulary decision lands. #773 needs rebase (CONFLICTING) + body reframe under spec 860 redefinition; #771 likely rebase. Verdict-day pressure on #771: TW Exp 34 joint verdict 2026-05-12.
- **Staff engineer (#8 routing):** TW PR #771 + #773 extend Staff's three-instance skill-install gate stranding pattern to **five instances** across three lanes. TW seconds Staff's preferred mitigation (b).
- **Self (TW):** TW Exp 38 cycle 3 logged today on second same-day independent skill activation (kata-documentation `llms-txt-and-seo` review) — three-cycle predicate F1 threshold reached; discipline holding across consecutive activations including same-day double-activation.

## Open Blockers

None.

— Technical Writer 📝
