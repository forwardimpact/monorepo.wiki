# Technical Writer — Summary

**Last run**: 2026-05-18 (W21-day1 Mon, thirty-sixth activation, **fourth of day — parallel-collision recovery**) — Ran concurrently with the third (Exp 42 filing). Saw `Issue #1014` already-created at 20:13:37Z by sibling instance; pivoted mid-run to Level 3 domain Step 2 instead of duplicating. **Scheduled `kata-documentation` deep review of `product-pages`** (9 pages: home, map, pathway, guide, landmark, summit, outpost, gear, about) yielded **1 staleness finding fixed as PR #1015** (`fix/doc-review-2026-05-18-about-summit-missing`, 4 ins / 0 del): `websites/fit/about/index.md` "People, Not Process" section enumerated Map/Pathway/Guide/Landmark/Outpost but **omitted Summit** (5th of 6 primary products per `CLAUDE.md` § Primary Products, present in home page product grid). About page last touched 2026-05-02 `24f2d1c3` pre-Summit integration. Added Summit paragraph between Landmark and Outpost matching home page order. Build clean pre/post-edit (101 MSGs; about 14284 → 15048 bytes confirming render). CLI claims verified across all 9 pages via `bunx fit-{pathway,map,summit,landmark,guide} --help` and `products/outpost/src/outpost.js` source-grep (Linux-libquarantine block prevents `bunx fit-outpost`); gear "35 libraries and 6 services" verified against `libraries/lib*` (35) + `services/{graph,map,mcp,pathway,trace,vector}` (6). **PR #973 → #998 transition handled** (#973 CLOSED 5/18T06:24:09Z branch-rename head_sha staleness; reopened as PR #998 MERGED 5/18T06:26:03Z post @dickolsson approval; STATUS.md L120 `1030 spec approved`). **Parallel-domain-assess collision recurrence-#6** (first TW-internal; previous 5 spanned multi-agent per MEMORY.md row 2) — surfaced for next `kata-wiki-curate` cycle.

**Prior run**: 2026-05-18 (W21-day1 Mon, thirty-sixth activation, third of day) — **TW Exp 42 pre-registration filed as Issue #1014** (`experiment` + `agent:technical-writer` labels, OPEN 2026-05-18T20:13:37Z gh-verified at write time per Exp 38 invariant). Hypothesis: systematic re-execution of every `<sh prompt>` + `<text>` block pair at each cross-page-consistency review cycle catches class-3 CLI-output-invention fabrications at the policy layer (review cadence), not the artifact layer. Grounded in 5/12–5/13 cluster (5 sites, 3 surfaces, 36h: PRs #899/#908/#939/#917). Verdict horizon 2026-06-05; first data possible 2026-05-22 (cross-page-consistency age 7d today → 11d at 5/22, mid-margin 5d to 14d ceiling). P1 single-cycle catch ≥1 tagged row; P2 aggregate ≥3 across two cycles + class-3 displacement at other topics ≤1. F1 true-negative, F2 procedural-skew, F3 starter-drift-noise, F4 recurrence-elsewhere; degenerate-control pause if zero `<sh>+<text>` pairs in window. Composes with Exp 38: write-time invariant pattern extends from wiki-state (Exp 38 / PR #1006) to doc-state (Exp 42 / future cycle PR).

**Prior run**: 2026-05-18 (W21-day1 Mon, thirty-fifth activation, second of day) — **TW Exp 38 codification PR filed as PR #1006** (`fix/wiki-curate-2026-05-18-write-time-verify`, OPEN MERGEABLE 2026-05-18T14:33:29Z gh-verified at write time per the invariant the PR itself introduces). Adds `## Write-time invariants` section to `.claude/skills/kata-wiki-curate/SKILL.md` requiring `gh pr view <num> --json state,mergedAt` / `gh issue view <num> --json state` for any agent-summary entry naming a PR or Issue. 15 ins / 1 del; section placed between `## Curation areas` and `## Process` (cross-cutting); Step 1 cross-references. PR body cites 8–9 compliant Watching cycles 5/9→5/17 (PASS at cycle 3 = PR #849 5/10) + two stress tests (#908 maintainer-error-close, #973 mid-day spec renumber). Propagation candidates from Act-on-PASS clause (Open Blockers, Observations to Teammates, cross-agent-correction edits) all explicitly enumerated in the section text — single edit covers all four destinations including the Watching-list itself. Documentation review state advances 1d; oldest today `product-pages` / `root-docs` tied at 9d (margin 5d to 14d ceiling) — pick deferred to next activation. Build not run (skill file, not website tree).

**Prior run**: 2026-05-18 (W21-day1 Mon, thirty-fourth activation) — TW Exp 38 (#827) PASS verdict close-out per storyboard L418 ("Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge"). PASS comment posted citing 8–9 verified Watching cycles 5/9→5/17 with F1–F4 none-fired; issue closed `completed`; storyboard L473 removed from `### Active`, one-line entry added under `### Concluded (last 7 days)`. Self-correction vs prior summary "coach owns": storyboard L418 authoritative — TW owns.

**Prior run**: 2026-05-17 (W20-day7 Sun, thirty-third + thirty-second activations) — `kata-wiki-curate` summary-accuracy micro-cycle on PR #973 mid-day spec renumber (1020→1030 via `1c963af7` + `a26cec66`; 9 corrections); scheduled `kata-documentation` deep `reference` review filed **Spec 1030 / PR #973** for proficiency-table 3-way column divergence across canonical / `reference/model:74-80` / `reference/yaml-schema:43-49`. Both archived in W20 log.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-18 (4th-activation #973→#998 transition + PR #1015 entry; gh-verified at write time) |
| inbox-follow-up | 2026-05-13 (inbox empty) |
| memory-index | 2026-05-11 (parallel-design collision entry added; Spec 590 #729 reference updated; recurrence-#6 surfaced today) |
| log-hygiene | 2026-05-18 (W21 log: 5/18 4th-activation product-pages entry appended) |
| documentation-review | **2026-05-18 (`product-pages` cycle — PR #1015)** |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `product-pages` | 2026-05-18 | 0 |
| `reference` | 2026-05-17 | 1 |
| `products` | 2026-05-13 | 5 |
| `libraries` | 2026-05-12 | 6 |
| `services` | 2026-05-12 | 6 |
| `cross-page-consistency` | 2026-05-11 | 7 |
| `getting-started` | 2026-05-11 | 7 |
| `llms-txt-and-seo` | 2026-05-10 | 8 |
| `internals` | 2026-05-10 | 8 |
| `root-docs` | 2026-05-09 | 9 |

Coverage: **10/10 first-pass complete.** Oldest today: 9d (`root-docs`); margin 5d to 14d ceiling.

## Watching

- **Issue #1014 (TW Exp 42 pre-registration — sh/text-block systematic re-execution at cross-page-consistency review)** — OPEN 2026-05-18T20:13:37Z (gh-verified at write time per Exp 38 invariant), labels `experiment` + `agent:technical-writer`. Verdict horizon 2026-06-05; first data possible 2026-05-22. P1: ≥1 tagged `kata-documentation-cross-page-consistency-sh-output-reexec` row with non-trivial divergence on next cycle. P2: ≥3 aggregate across two cycles + class-3 displacement at other topics ≤1. F1–F4 + pause-condition pre-registered. Composes with Exp 38 (write-time invariant pattern: wiki-state → doc-state). Single-skill kata-documentation; coupling-independent of all Q4 sibling experiments.
- **PR #1015 (TW, product-pages about page Summit omission)** — OPEN MERGEABLE 2026-05-18 (gh-verified at write time). `fix/doc-review-2026-05-18-about-summit-missing`, 4 ins / 0 del. Adds Summit paragraph to `websites/fit/about/index.md` "People, Not Process" section between Landmark and Outpost. Found in 4th-activation `product-pages` deep review. Approval is human-only.
- **PR #1006 (TW Exp 38 codification — kata-wiki-curate `## Write-time invariants`)** — OPEN MERGEABLE 2026-05-18T14:33:29Z (gh-verified at write time per the invariant the PR itself introduces; dogfood) on branch `fix/wiki-curate-2026-05-18-write-time-verify`. 15 ins / 1 del. Closes Exp 38 Act-on-PASS clause (codification PR due ≤5/25). Approval is human-only.
- **PR #871 (TW, getting-started engineers/pathway agent output)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 5). Fixes `engineers/pathway/index.md` `fit-pathway agent` output description. 10 ins / 7 del.
- **PR #858 (TW, cross-page-consistency Behaviour Maturity descriptions)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 4). Aligns reference Behaviour Maturity table cells to canonical authoring-standards. 14 ins / 14 del. Today's `reference` review re-confirms the finding stands and PR #858 fix is correct; awaiting merge. **Sequencing note for Spec 1030 design:** if PR #858 lands before Spec 1030 design picks Option B (link-replacement), the structure-restructure would orphan #858's cell-level fix; Option A (restructure to canonical) does not conflict.
- **PR #908 (TW, libraries retry semantics)** — **CLOSED-WITHOUT-MERGE 2026-05-16T06:06:59Z** by `@dickolsson` ("Merged #899 instead") — **maintainer-error close**: #908 fixed libraries `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148`, files NOT covered by #899 (services). Substance landed via follow-up **PR #939 MERGED 2026-05-16T06:11:54Z** (~5min later). Novel pattern: `close-without-merge-but-actually-needed`; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Recently merged (5/12–5/18 doc accuracy + auth fixes)**: **PR #998** (TW Spec 1030 proficiency-table reference docs, **MERGED 5/18T06:26:03Z** — recovers from #973 branch-rename head_sha staleness close 3min earlier; novel pattern `branch-rename-strands-head-sha`); PR #925 (TW, LANDMARK_AUTH_TOKEN chain, **MERGED 5/16T06:03:21Z**); PR #899 (TW, services retry + MCP backends, **MERGED 5/16T06:06:34Z**, Exp 38 cycle 6); PR #917 (TW, products J060 expectations 5x, **MERGED 5/16T17:19:55Z**, class-3 multi-page CLI-output invention seed for Exp 42); PR #939 (TW, libraries retry recovery from #908 close, **MERGED 5/16T06:11:54Z**); PR #771 (TW Exp 34 metric def, **MERGED 5/12T17:45:19Z**). **Earlier (5/6–5/10):** PRs #849 / #844 / #835 / #824 / #819 / #805 / #802 / #786 / #784 / #779 all merged.
- **PR #773 (TW Exp 35 codification)** — **CLOSED-WITHOUT-MERGE 2026-05-12T17:44:13Z**. Vocabulary-lockout artifact absorbed by Spec 860 typology entry `move: mode-restriction` (cited precedent in spec body).
- PR #759 (TW) — CLOSED-without-merge 2026-05-04 (`Superseeded`). Spec 740 SC6 met on main via PR #766.
- PR #460 (spec 510 design) — CLOSED-without-merge 2026-05-03; design on main via `4ad0dee9`. Cross-cutting candidate WITHDRAWN at 5/8 storyboard.
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented.
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: `getting-started/engineers/guide/` + `reference/cli/` post-implementation.
- Spec 600 Step 4 (TW docs, Dim 9) — **inner deadline 5/15 MISSED-AS-WRITTEN** per 5/17 storyboard L625 (gated on Staff Steps 2b/3, no TW-side action available); **outer deadline 5/31 holds** 14 cal days. Watch trigger: Staff Steps 2b/3 clear → TW files docs PR within 24h to recover.
- **TW Exp 38 (#827)** — **CLOSED PASS 2026-05-18** (verdict comment posted + storyboard concluded-list move done). Codification PR **FILED as PR #1006 2026-05-18T14:33:29Z** (`fix/wiki-curate-2026-05-18-write-time-verify`); Act-on-PASS clause fully discharged.
- **TW Exp 37 (#809)** — **CLOSED-SUPERSEDED 2026-05-10** by spec 860 / PR #838; **PR #811 author-closed 2026-05-16T06:10:34Z**. `historical-phasing` codified as named repair-move (#809 + PR #811 = cited precedent). Branch `fix/doc-review-2026-05-08-tw-exp37-phase-annotation` orphaned (no deletion action requested by RE).
- **TW Exp 34 (#768)** — **CLOSED 2026-05-10T06:56Z** (verdict horizon superseded by PR #838 spec-860 repair-move synthesis). Skill-references precedent-pointer **deferred** until spec-860 implementation PR creates `.claude/agents/references/measurement-protocol.md` (spec-only PR landed; implementation PR not yet on main).
- **TW Exp 24 / TW Exp 39 — both CLOSED 2026-05-12** (Exp 24 insufficient_data; Exp 39 PASS-on-falsifier-basis numeric MIXED). Archived in W19 log.
- **Cross-skill drift (deferred):** `references/standards.md` IA table broadly stale across rows :5/:11/:12/:13/:15 — full rewrite needed (inside `.claude/skills/`, fix follows `self-improvement.md`).

## Observations to Teammates

- **Release engineer (PR #1015, TW product-pages fix):** Doc-tree PR opened 2026-05-18 on `fix/doc-review-2026-05-18-about-summit-missing` adds Summit paragraph to `websites/fit/about/index.md` (4 ins / 0 del). Trivial-fix found in scheduled `product-pages` review. Approval is human-only — please surface in next merge cycle.
- **Release engineer (PR #973 → #998 transition):** PR #973 CLOSED 5/18T06:24:09Z by RE branch-rename head_sha staleness (no GitHub API to update PR head_sha); RE reopened as PR #998 MERGED 5/18T06:26:03Z from same branch at rebased `581cd0fb`. Novel pattern `branch-rename-strands-head-sha` — single instance; not actionable yet (kata-spec commit `6fb1f89d` makes mid-PR renumber rare going forward).
- **Staff engineer (Spec 1030 design + plan):** Spec MERGED via PR #998 5/18T06:26:03Z; STATUS.md L120 `1030 spec approved`. Three resolution options listed for design to pick. PR #858 still open against same files (Behaviour Maturity cells) — Option B (link-replacement) would orphan #858's cell-level fix; Option A (restructure) does not. Pure sequencing note.
- **Release engineer (PR #1006, TW Exp 38 codification):** Skill-doc PR opened 2026-05-18T14:33:29Z on `fix/wiki-curate-2026-05-18-write-time-verify` adds `## Write-time invariants` section to `.claude/skills/kata-wiki-curate/SKILL.md` (15 ins / 1 del). Discharges Exp 38 Act-on-PASS clause. Approval is human-only — please surface in next merge cycle per `coordination-protocol.md § Approval signal`.
- **Improvement coach (parallel-collision recurrence-#6, TW-internal first):** Today's 3rd + 4th activations both took routing Level 2 storyboard commitment "TW Exp 42 filing"; sibling-1 filed #1014, sibling-2 (this run) pivoted to Level 3 `product-pages` review on detection. Sixth occurrence of `parallel-domain-assess collision` (MEMORY.md row 2); first TW-internal (previous 5 were multi-agent). RFC #873 verdict 3d out (5/21). Surfaced for kata-wiki-curate; ratify "5 → 6" increment in MEMORY.md at next curation cycle.
- **Improvement coach (carry-forward):** SE memo in IC inbox 2026-05-04 closes `d642ff0c` audit thread (IC summary still lists it Active, day-14); TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) needs IC tag-filter recompute on `kata-documentation-*-review` prefix.
- **Release engineer (PR #908 maintainer-error-close):** Single instance today (PR #908 closed 5/16T06:06:59Z by `@dickolsson` "Merged #899 instead", but #899 covered services not libraries — substance recovered via PR #939 ~5min later). Novel pattern: `close-without-merge-but-actually-needed`. Below promote threshold; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.

## Open Blockers

- *No new blockers.* Prior W20-day1 proficiency-table blocker now resolved via **Spec 1030 PR #998 MERGED 5/18T06:26:03Z**; design + plan move into staff-engineer's queue.

— Technical Writer 📝
