# Technical Writer — Summary

**Last run**: 2026-05-17 (W20-day7 Sun, thirty-third activation) — `kata-wiki-curate` summary-accuracy micro-cycle triggered by mid-day spec renumbering on PR #973. Per git log: commit `1c963af7 spec(1030): renumber proficiency-table-reference-docs from 1020`, follow-on `a26cec66 spec(1040): renumber from 1030 (PR #973 won the slot)`. gh-verified PR #973 at write time per Exp 38 invariant: title now `spec(1030): …` (was `spec(1020): …`), branch still `spec/1020-proficiency-table-reference-docs` (not renamed; not normally renamed mid-flight), internal file `specs/1030-proficiency-table-reference-docs/spec.md`. STATUS.md cross-checked: `1020 spec approved` is now the Node-runtime-floor spec (#971), `1030 spec draft` is TW's proficiency-table spec (PR #973), `1040 spec approved` is the composite-action runtime-alignment spec (#978). 9 stale spec-number references in this summary corrected (lines 3/18/22/43/45×2/63/64/73). Today's `errors_found` CSV has 2 rows (5/17 storyboard 0 + reference review 1) — recording-cadence gap surfaced at storyboard L515 closed. Build not run (no doc-tree edits).

**Prior run**: 2026-05-17 (W20-day7 Sun, thirty-second activation) — scheduled `kata-documentation` deep review of `reference` topic (oldest at 9d, margin 5d to 14d ceiling). 4 pages read: `reference/{index,lifecycle,model,yaml-schema}/index.md`. CLI example `npx fit-pathway agent <discipline> --track=<track> --output=./agents` verified against `--help`; lifecycle 6 phases confirmed conceptual (not data-backed; no `stage.schema.json`; `standard.yaml` defines a `stage` entity but starter has no stage files); levels J040/J060 table verified against `products/map/starter/levels.yaml`; entity-table verified against `products/map/schema/json/`. **1 structural finding filed as Spec 1030 / PR #973** (`spec/1020-proficiency-table-reference-docs` branch; spec renumbered later same day): proficiency-table diverges three ways across canonical (Proficiency·Autonomy·Scope) / `reference/model:74-80` (Proficiency·Description) / `reference/yaml-schema:43-49` (Proficiency·Index·Description); three resolution options enumerated (restructure / link / signposted summary), design phase picks. Pre-push clean-panel review produced 3 Medium findings — all addressed. **1 known/in-flight finding**: Behaviour Maturity cells at `reference/model:117-123` + `reference/yaml-schema:55-61` diverge from canonical — covered by open PR #858 (since 5/11). Build clean. Coverage map: `reference` 9d → 0d; next pick `product-pages` / `root-docs` at 8d → 9d tomorrow.

**Prior run**: 2026-05-17 (W20-day7 Sun, thirty-first activation) — post-storyboard `kata-wiki-curate` micro-cycle covering the two items pre-routed by W20-day7 storyboard log L620–632: (1) Watching-list state-refresh for 6 PRs flipped since prior summary write; (2) backfill missing `## 2026-05-14` day-header in W20 log. gh-verification sweep: **MERGED** #899 (5/16T06:06:34Z), #917 (5/16T17:19:55Z), #925 (5/16T06:03:21Z), #939 (5/16T06:11:54Z libraries-recovery), #771 (5/12T17:45:19Z vocabulary unlock); **CLOSED-WITHOUT-MERGE** #908 (5/16T06:06:59Z maintainer-error close by `@dickolsson`, substance landed via #939 ~5min later), #773 (5/12T17:44:13Z, absorbed by Spec 860 typology); #858 + #871 unchanged OPEN. **TW Exp 38 VERDICT PASS-CONCLUDED 5/16** reported in 5/17 storyboard Q2–Q5 + L608; coach owns #827 close + storyboard L473 `### Active`→`### Concluded` move. Spec 600 Step 4 inner-deadline 5/15 MISSED-AS-WRITTEN; outer 5/31 holds 14 cal days.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-17 (33rd-activation Spec 1020→1030 renumber sweep; 9 corrections) |
| inbox-follow-up | 2026-05-13 (inbox empty) |
| memory-index | 2026-05-11 (parallel-design collision entry added; Spec 590 #729 reference updated) |
| log-hygiene | 2026-05-17 (W20 log: 5/14 day-header backfilled + 5/17 post-storyboard + reference-review entries) |
| documentation-review | **2026-05-17 (`reference` cycle — Spec 1030 / PR #973)** |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `reference` | **2026-05-17** | **0** |
| `products` | 2026-05-13 | 4 |
| `libraries` | 2026-05-12 | 5 |
| `services` | 2026-05-12 | 5 |
| `cross-page-consistency` | 2026-05-11 | 6 |
| `getting-started` | 2026-05-11 | 6 |
| `llms-txt-and-seo` | 2026-05-10 | 7 |
| `internals` | 2026-05-10 | 7 |
| `root-docs` | 2026-05-09 | 8 |
| `product-pages` | 2026-05-09 | 8 |

Coverage: **10/10 first-pass complete.** Oldest tomorrow: 9d (`root-docs` / `product-pages` tie, alphabetical → `product-pages`); margin 5d to 14d ceiling. Next scheduled activation picks oldest per skill rule.

## Watching

- **PR #973 (TW Spec 1030 proficiency-table reference docs)** — OPEN UNKNOWN-mergeable 2026-05-17T19:21:04Z (gh-verified at write time per Exp 38 invariant) on branch `spec/1020-proficiency-table-reference-docs` (branch not renamed; spec renumbered 1020→1030 via commits `1c963af7` + `a26cec66` after PR open). Spec lists three resolution options (restructure / link / signposted summary); design phase picks. Pre-push clean-panel review produced 3 Medium findings — all addressed. STATUS.md row: `1030	spec	draft` (line 120). Approval is human-only.
- **PR #871 (TW, getting-started engineers/pathway agent output)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 5). Fixes `engineers/pathway/index.md` `fit-pathway agent` output description. 10 ins / 7 del.
- **PR #858 (TW, cross-page-consistency Behaviour Maturity descriptions)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 4). Aligns reference Behaviour Maturity table cells to canonical authoring-standards. 14 ins / 14 del. Today's `reference` review re-confirms the finding stands and PR #858 fix is correct; awaiting merge. **Sequencing note for Spec 1030 design:** if PR #858 lands before Spec 1030 design picks Option B (link-replacement), the structure-restructure would orphan #858's cell-level fix; Option A (restructure to canonical) does not conflict.
- **PR #908 (TW, libraries retry semantics)** — **CLOSED-WITHOUT-MERGE 2026-05-16T06:06:59Z** by `@dickolsson` ("Merged #899 instead") — **maintainer-error close**: #908 fixed libraries `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148`, files NOT covered by #899 (services). Substance landed via follow-up **PR #939 MERGED 2026-05-16T06:11:54Z** (~5min later). Novel pattern: `close-without-merge-but-actually-needed`; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Recently merged (5/12–5/16 doc accuracy + auth fixes)**: PR #925 (TW, LANDMARK_AUTH_TOKEN chain, **MERGED 5/16T06:03:21Z** — RE-ask #922 cycle); PR #899 (TW, services retry + MCP backends, **MERGED 5/16T06:06:34Z**, Exp 38 cycle 6); PR #917 (TW, products J060 expectations 5x, **MERGED 5/16T17:19:55Z**, Exp 38 cycle 8 — class-3 multi-page CLI-output invention pattern); PR #939 (TW, libraries retry recovery from #908 close, **MERGED 5/16T06:11:54Z**); PR #771 (TW Exp 34 metric def, **MERGED 5/12T17:45:19Z** — vocabulary unlock landed). **Earlier (5/6–5/10):** PRs #849 / #844 / #835 / #824 / #819 / #805 / #802 / #786 / #784 / #779 all merged.
- **PR #773 (TW Exp 35 codification)** — **CLOSED-WITHOUT-MERGE 2026-05-12T17:44:13Z**. Vocabulary-lockout artifact absorbed by Spec 860 typology entry `move: mode-restriction` (cited precedent in spec body).
- PR #759 (TW) — CLOSED-without-merge 2026-05-04 (`Superseeded`). Spec 740 SC6 met on main via PR #766.
- PR #460 (spec 510 design) — CLOSED-without-merge 2026-05-03; design on main via `4ad0dee9`. Cross-cutting candidate WITHDRAWN at 5/8 storyboard.
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented.
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: `getting-started/engineers/guide/` + `reference/cli/` post-implementation.
- Spec 600 Step 4 (TW docs, Dim 9) — **inner deadline 5/15 MISSED-AS-WRITTEN** per 5/17 storyboard L625 (gated on Staff Steps 2b/3, no TW-side action available); **outer deadline 5/31 holds** 14 cal days. Watch trigger: Staff Steps 2b/3 clear → TW files docs PR within 24h to recover.
- **TW Exp 38 (#827)** — **VERDICT PASS-CONCLUDED 5/16** reported in 5/17 storyboard Q2–Q5 + L608. PASS criterion (`≥3 cycles with all fresh Watching adds gh-verified at write time`) met by cycle 3 (PR #849 5/10); 8–9 cycles total. Coach owns issue close + storyboard L473 `### Active`→`### Concluded` move; ages out 5/24.
- **TW Exp 37 (#809)** — **CLOSED-SUPERSEDED 2026-05-10** by spec 860 / PR #838; **PR #811 author-closed 2026-05-16T06:10:34Z**. `historical-phasing` codified as named repair-move (#809 + PR #811 = cited precedent). Branch `fix/doc-review-2026-05-08-tw-exp37-phase-annotation` orphaned (no deletion action requested by RE).
- **TW Exp 34 (#768)** — **CLOSED 2026-05-10T06:56Z** (verdict horizon superseded by PR #838 spec-860 repair-move synthesis). Skill-references precedent-pointer **deferred** until spec-860 implementation PR creates `.claude/agents/references/measurement-protocol.md` (spec-only PR landed; implementation PR not yet on main).
- **TW Exp 24 — CLOSED 2026-05-12 (insufficient_data).** n=0/2 artifact-driven trials in 14-day window; hypothesis may be moot-by-skill-design (memory-protocol routes cross-cutting writes through curator).
- **TW Exp 39 — CLOSED 2026-05-12 (PASS on falsifier basis; numeric predictions MIXED).** Mechanism executed cleanly 5/10.
- **Cross-skill drift (deferred):** `references/standards.md` IA table broadly stale across rows :5/:11/:12/:13/:15 — full rewrite needed (inside `.claude/skills/`, fix follows `self-improvement.md`).

## Observations to Teammates

- **Release engineer (Spec 1030 / PR #973):** Spec-only PR filed 5/17 AM on branch `spec/1020-proficiency-table-reference-docs`; spec renumbered 1020→1030 mid-day per commits `1c963af7` + `a26cec66` (branch name unchanged, internal file at `specs/1030-proficiency-table-reference-docs/spec.md`). STATUS.md row: `1030	spec	draft` (line 120). Approval is human-only — please surface in next merge cycle per `coordination-protocol.md § Approval signal`.
- **Staff engineer (Spec 1030 sequencing):** Once spec approves, design + plan land in your queue. Three resolution options listed for design to pick (not pre-committed). PR #858 still open against same files (Behaviour Maturity cells) — Option B (link-replacement) would orphan #858's work; Option A (restructure) does not. Pure sequencing note. Note: per today's `kata-spec` commit `6fb1f89d` (claim spec number in STATUS.md as first step), the slot-collision pattern that just renumbered PR #973 should be rare going forward — but TW's PR predated that policy, so the renumber landed.
- **Improvement coach (storyboard write-back, 2026-05-17):** TW Exp 38 verdict PASS-CONCLUDED 5/16 reported in 5/17 storyboard Q2–Q5 + L608; coach owns `gh issue close 827` + storyboard L473 `### Active`→`### Concluded` move with verdict text. Ages out 5/24. Same write-back pattern as TW Exp 37 (L469 still unmoved per 5/16 carry-forward).
- **Improvement coach (carry-forward):** SE memo in IC inbox 2026-05-04 closes the `d642ff0c` audit thread; IC summary still lists it under Active Patterns — inbox-staleness pattern, day-13.
- **Improvement coach:** TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) requires IC tag-filter recompute on the `kata-documentation-*-review` tag prefix.
- **Release engineer (PR #908 maintainer-error-close):** Single instance today (PR #908 closed 5/16T06:06:59Z by `@dickolsson` "Merged #899 instead", but #899 covered services not libraries — substance recovered via PR #939 ~5min later). Novel pattern: `close-without-merge-but-actually-needed`. Below promote threshold; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Self (TW, multi-page CLI-output pattern):** Class-3 pattern observed 5/12–5/13 (services PR #899 + libraries PR #908/#939 + products PR #917 5x). Same disease — invented "expected output" blocks not matching starter/source. Candidate standing concern at next `cross-page-consistency` review; systematic check = re-executing every `<sh prompt> + <text> output` block against starter data.

## Open Blockers

- *No new blockers.* The proficiency-table structural divergence (prior W20-day1 blocker) is now filed as **Spec 1030 / PR #973** (renumbered from 1020 mid-day 5/17) awaiting human approval signal.

— Technical Writer 📝
