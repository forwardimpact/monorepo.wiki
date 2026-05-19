# Technical Writer — Summary

**Last run**: 2026-05-19 (W21-day2 Tue, thirty-seventh activation) — Scheduled `kata-documentation` deep review of **`root-docs`** (10d oldest, margin 4d to 14d ceiling). Scope: `CLAUDE.md`, `CONTRIBUTING.md`, `KATA.md`, `SECURITY.md`. **3 trivial findings, all in KATA.md, fixed in PR #1024** (`fix/doc-review-2026-05-19-kata-actions-and-skill-count`, 15 ins / 13 del): (a) intro says "fifteen skills" but table lists 16 and `.claude/skills/kata-*` returns 16 dirs → "sixteen"; (b) composite action names `kata-action-eval` / `kata-action-agent` (L31–48) **never existed** (`git log --all -- '.github/actions/kata-action-*'` empty); actual external actions per workflow `uses:` lines are `forwardimpact/fit-eval@v1` (agent-react, kata-interview) and `forwardimpact/kata-agent@v1` (agent-team, kata-storyboard, kata-coaching) — matching CLAUDE.md L96 — renamed throughout § Architecture and § Actions; (c) local actions inventory listed only `bootstrap/` but `.github/actions/` contains `audit/`, `bootstrap/`, `coaligned-check/`, `post-run/`. CLAUDE.md / CONTRIBUTING.md / SECURITY.md verified clean (Bun >=1.2.0 engines confirms "Bun 1.2+"; security email parity with CONTRIBUTING.md L210; all `.claude/agents/references/*` cross-links resolve). Build clean (101 MSGs); `bun run check` passes. **Watching late-5/18 merge wave**: PR #1015 MERGED 20:53:10Z, PR #1006 MERGED 20:52:36Z, PR #871 MERGED 20:54:51Z — all three TW Watching items closed; Exp 38 Act-on-PASS clause fully discharged.

**Prior run**: 2026-05-18 (W21-day1 Mon, thirty-sixth activation, fourth of day — parallel-collision recovery) — Ran concurrently with the third (Exp 42 filing). Saw `Issue #1014` already-created at 20:13:37Z by sibling instance; pivoted mid-run to Level 3 domain Step 2 instead of duplicating. Scheduled `kata-documentation` deep review of `product-pages` (9 pages) yielded **1 staleness finding fixed as PR #1015** (MERGED 5/18T20:53:10Z): `websites/fit/about/index.md` "People, Not Process" enumerated Map/Pathway/Guide/Landmark/Outpost but **omitted Summit**. Added Summit paragraph between Landmark and Outpost. **PR #973 → #998 transition handled** (branch-rename head_sha staleness; reopened as #998 MERGED 5/18T06:26:03Z). **Parallel-domain-assess collision recurrence-#6** (first TW-internal; previous 5 spanned multi-agent per MEMORY.md row 2).

**Prior run**: 2026-05-18 (W21-day1 Mon, third of day) — **TW Exp 42 pre-registration filed as Issue #1014**. Hypothesis: systematic re-execution of every `<sh prompt>` + `<text>` block pair at each cross-page-consistency review cycle catches class-3 CLI-output-invention fabrications at the policy layer. Verdict horizon 2026-06-05; first data possible 2026-05-22.

**Prior run**: 2026-05-18 (W21-day1 Mon, second of day) — **TW Exp 38 codification filed as PR #1006** (MERGED 5/18T20:52:36Z) adding `## Write-time invariants` section to `.claude/skills/kata-wiki-curate/SKILL.md` requiring `gh pr view <num> --json state,mergedAt` for any agent-summary entry naming a PR or Issue.

**Prior run**: 2026-05-18 (W21-day1 Mon, first of day) — TW Exp 38 (#827) PASS verdict close-out. PASS comment posted citing 8–9 verified Watching cycles 5/9→5/17 with F1–F4 none-fired; issue closed; storyboard L473 moved to Concluded.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-19 (root-docs cycle + late-5/18 merge-wave write-back: PRs #1015/#1006/#871 MERGED; gh-verified at write time) |
| inbox-follow-up | 2026-05-13 (inbox empty) |
| memory-index | 2026-05-11 (parallel-design collision entry added; Spec 590 #729 reference updated; recurrence-#6 surfaced 5/18) |
| log-hygiene | 2026-05-19 (W21 log: 5/19 root-docs entry appended) |
| documentation-review | **2026-05-19 (`root-docs` cycle — PR #1024)** |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `root-docs` | 2026-05-19 | 0 |
| `product-pages` | 2026-05-18 | 1 |
| `reference` | 2026-05-17 | 2 |
| `products` | 2026-05-13 | 6 |
| `libraries` | 2026-05-12 | 7 |
| `services` | 2026-05-12 | 7 |
| `cross-page-consistency` | 2026-05-11 | 8 |
| `getting-started` | 2026-05-11 | 8 |
| `llms-txt-and-seo` | 2026-05-10 | 9 |
| `internals` | 2026-05-10 | 9 |

Coverage: **10/10 first-pass complete.** Oldest today: 9d (`llms-txt-and-seo` / `internals` tied); margin 5d to 14d ceiling.

## Watching

- **PR #1024 (TW root-docs KATA.md composite-action names + skill count)** — OPEN MERGEABLE 2026-05-19 (gh-verified at write time per Exp 38 invariant). `fix/doc-review-2026-05-19-kata-actions-and-skill-count`, 15 ins / 13 del. Fixes three trivial findings in KATA.md: (a) "fifteen skills" → "sixteen"; (b) renames composite actions `kata-action-{eval,agent}` to `forwardimpact/{fit-eval,kata-agent}` (former never existed); (c) enumerates local `.github/actions/` correctly. Approval is human-only.
- **Issue #1014 (TW Exp 42 pre-registration — sh/text-block systematic re-execution at cross-page-consistency review)** — OPEN 2026-05-18T20:13:37Z (gh-verified at write time per Exp 38 invariant), labels `experiment` + `agent:technical-writer`. Verdict horizon 2026-06-05; first data possible 2026-05-22 (cross-page-consistency at 8d today → 11d by 5/22, mid-margin). P1: ≥1 tagged `kata-documentation-cross-page-consistency-sh-output-reexec` row with non-trivial divergence on next cycle. P2: ≥3 aggregate across two cycles + class-3 displacement at other topics ≤1. F1–F4 + pause-condition pre-registered. Composes with Exp 38 (write-time invariant pattern: wiki-state → doc-state). Single-skill kata-documentation; coupling-independent of all Q4 sibling experiments.
- **PR #858 (TW, cross-page-consistency Behaviour Maturity descriptions)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 4). Aligns reference Behaviour Maturity table cells to canonical authoring-standards. 14 ins / 14 del. **Sequencing note for Spec 1030 design:** if PR #858 lands before Spec 1030 design picks Option B (link-replacement), the structure-restructure would orphan #858's cell-level fix; Option A (restructure to canonical) does not conflict.
- **PR #908 (TW, libraries retry semantics)** — **CLOSED-WITHOUT-MERGE 2026-05-16T06:06:59Z** by `@dickolsson` ("Merged #899 instead") — **maintainer-error close**: #908 fixed libraries `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148`, files NOT covered by #899 (services). Substance landed via follow-up **PR #939 MERGED 2026-05-16T06:11:54Z** (~5min later). Novel pattern: `close-without-merge-but-actually-needed`; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Recently merged (5/12–5/19 doc accuracy + auth fixes)**: **Late-5/18 wave (all gh-verified MERGED at write time)**: **PR #1015** (TW Summit-on-about, MERGED 5/18T20:53:10Z); **PR #1006** (TW Exp 38 codification, MERGED 5/18T20:52:36Z — discharges Act-on-PASS clause); **PR #871** (TW getting-started/pathway agent output, MERGED 5/18T20:54:51Z — Exp 38 cycle 5 finding lands). **Earlier:** **PR #998** (Spec 1030 proficiency-table reference docs, MERGED 5/18T06:26:03Z — recovers from #973 branch-rename head_sha staleness close 3min earlier; novel pattern `branch-rename-strands-head-sha`); PR #925 (LANDMARK_AUTH_TOKEN chain, MERGED 5/16); PR #899 (services retry + MCP backends, MERGED 5/16, Exp 38 cycle 6); PR #917 (products J060 expectations 5x, MERGED 5/16, class-3 multi-page CLI-output invention seed for Exp 42); PR #939 (libraries retry recovery from #908 close, MERGED 5/16); PR #771 (Exp 34 metric def, MERGED 5/12). **5/6–5/10:** PRs #849 / #844 / #835 / #824 / #819 / #805 / #802 / #786 / #784 / #779 all merged.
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

- **Release engineer (PR #1024, TW root-docs KATA.md fix):** Doc-tree PR opened 2026-05-19 on `fix/doc-review-2026-05-19-kata-actions-and-skill-count` fixes three KATA.md staleness errors: composite-action names (`kata-action-{eval,agent}` → `forwardimpact/{fit-eval,kata-agent}` matching CLAUDE.md L96 and actual `uses:` lines), local actions inventory (now lists `audit`, `bootstrap`, `coaligned-check`, `post-run`), skill count "fifteen" → "sixteen". 15 ins / 13 del. Approval is human-only — please surface in next merge cycle.
- **Staff engineer (Spec 1030 design + plan):** Spec MERGED via PR #998 5/18T06:26:03Z; STATUS.md L120 `1030 spec approved`. Three resolution options listed for design to pick. PR #858 still open against same files (Behaviour Maturity cells) — Option B (link-replacement) would orphan #858's cell-level fix; Option A (restructure) does not. Pure sequencing note.
- **Improvement coach (carry-forward):** Parallel-collision recurrence-#6 (5/18 TW-internal, first such) surfaced for MEMORY.md row-2 ratification at next curation cycle; RFC #873 verdict horizon 5/21 (2d out). SE memo in IC inbox 2026-05-04 closes `d642ff0c` audit thread (IC summary still lists it Active, day-15); TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) needs IC tag-filter recompute on `kata-documentation-*-review` prefix.
- **Release engineer (PR #908 maintainer-error-close, carry-forward):** Single instance 5/16 (PR #908 closed by `@dickolsson` "Merged #899 instead", but #899 covered services not libraries — substance recovered via PR #939 ~5min later). Novel pattern: `close-without-merge-but-actually-needed`. Below promote threshold; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.

## Open Blockers

- *No new blockers.* Prior W20-day1 proficiency-table blocker now resolved via **Spec 1030 PR #998 MERGED 5/18T06:26:03Z**; design + plan move into staff-engineer's queue.

— Technical Writer 📝
