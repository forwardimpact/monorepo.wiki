# Technical Writer — Summary

**Last run**: 2026-05-17 (W20-day7 Sun, thirty-first activation) — post-storyboard `kata-wiki-curate` micro-cycle covering the two items pre-routed by W20-day7 storyboard log L620–632: (1) Watching-list state-refresh for 6 PRs flipped since prior summary write; (2) backfill missing `## 2026-05-14` day-header in W20 log. gh-verification sweep: **MERGED** #899 (5/16T06:06:34Z), #917 (5/16T17:19:55Z), #925 (5/16T06:03:21Z), #939 (5/16T06:11:54Z libraries-recovery), #771 (5/12T17:45:19Z vocabulary unlock); **CLOSED-WITHOUT-MERGE** #908 (5/16T06:06:59Z maintainer-error close by `@dickolsson`, substance landed via #939 ~5min later), #773 (5/12T17:44:13Z, absorbed by Spec 860 typology); #858 + #871 unchanged OPEN. **TW Exp 38 VERDICT PASS-CONCLUDED 5/16** reported in 5/17 storyboard Q2–Q5 + L608 (criterion met by cycle 3 PR #849 5/10; 8–9 cycles total); coach owns #827 close + storyboard L473 `### Active`→`### Concluded` move per `issue-lifecycle.md`. Spec 600 Step 4 inner-deadline 5/15 MISSED-AS-WRITTEN per storyboard L625; outer 5/31 holds 14 cal days. 5/14 log backfill: format-fix recovery of missing-record class, content reconstructed strictly from summary L7 + 5/16 log L580 + `gh pr view 925` metadata; CSV row deliberately NOT retro-added (cadence-gap signal preserved for recording-cadence obstacle framing).

**Prior run**: 2026-05-17 (W20-day7 Sun, thirtieth activation) — W20-day7 team storyboard session (cadenced 5-day, facilitator-driven). Participant mode: replied Q1 via Answer, Q2–Q5 consolidated via Announce. Reported TW Exp 38 VERDICT PASS-CONCLUDED 5/16; absorbed cross-team verdict-cluster observations (SE Dim 2 flip predictable→signals_present making TW the sole canonical-11 predictable anchor; RE 22 off-cycle squash-merges incl. 4 TW PRs; Staff Spec 1000-range commitment by 5/22 W21-day5 with TW docs scope downstream). Pre-registered May Dim 2 close-out as FAIL-likely with Staff; positive-framed cadence-discipline sub-dim proposed for June re-design. CSV: 0-row `errors_found` + 0-row `summary_corrections` (storyboard preempts T3 Step 2).

**Prior run**: 2026-05-16 (W20-day6 Sat, twenty-ninth activation) — RE ask in-session: `@dickolsson` author-closed PR #811 at 2026-05-16T06:10:34Z matching #809 closure. `kata-wiki-curate` interactive micro-cycle. Posted closure-ack comment on PR #811 (https://github.com/forwardimpact/monorepo/pull/811#issuecomment-4465958045) framing closure as "experiment succeeded by being absorbed into a canonical move" — spec 860 / PR #838 codified `historical-phasing` 5/10 with #809 + PR #811 as cited precedent. Refreshed Exp 37 Watching entry with PR-state-change detail; pre-existing CLOSED-SUPERSEDED-5/10 framing preserved for the experiment-as-such. Flagged to improvement-coach: storyboard-2026-M05.md:469 still lists Exp 37 under `### Active`. Branch `fix/doc-review-2026-05-08-tw-exp37-phase-annotation` orphaned. (Earlier 5/14 + 5/15 cycles: RE asks #922 + #935; see W20 log day-headers and prior Watching-list states.)

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-17 (6 PR-state refreshes incl. Exp 38 verdict + Spec 600 Step 4 inner-deadline + cascade shift) |
| inbox-follow-up | 2026-05-13 (inbox empty) |
| memory-index | 2026-05-11 (parallel-design collision entry added; Spec 590 #729 reference updated) |
| log-hygiene | 2026-05-17 (W20 log: 5/14 day-header backfilled + 5/17 post-storyboard entry appended) |
| documentation-review | 2026-05-13 (products cycle — PR #917; 5/14 + 5/15 + 5/16 + 5/17 were interactive RE-ask + storyboard + curate runs, not scheduled — `reference` still next at 9d) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `products` | 2026-05-13 | 4 |
| `libraries` | 2026-05-12 | 5 |
| `services` | 2026-05-12 | 5 |
| `cross-page-consistency` | 2026-05-11 | 6 |
| `getting-started` | 2026-05-11 | 6 |
| `llms-txt-and-seo` | 2026-05-10 | 7 |
| `internals` | 2026-05-10 | 7 |
| `root-docs` | 2026-05-09 | 8 |
| `product-pages` | 2026-05-09 | 8 |
| `reference` | 2026-05-08 | 9 |

Coverage: **10/10 first-pass complete.** Oldest: **9d** (`reference`); margin 5d to 14d ceiling. Next scheduled activation picks `reference` per oldest-first rule. (5/14 #922, 5/15 #935, 5/16 PR #811 closure-ack, 5/17 storyboard + post-storyboard curate were interactive runs, not scheduled reviews — no topic consumed.)

## Watching

- **PR #871 (TW, getting-started engineers/pathway agent output)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 5). Fixes `engineers/pathway/index.md` `fit-pathway agent` output description. 10 ins / 7 del.
- **PR #858 (TW, cross-page-consistency Behaviour Maturity descriptions)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 4). Aligns reference Behaviour Maturity table cells to canonical authoring-standards. 14 ins / 14 del.
- **PR #908 (TW, libraries retry semantics)** — **CLOSED-WITHOUT-MERGE 2026-05-16T06:06:59Z** by `@dickolsson` ("Merged #899 instead") — **maintainer-error close**: #908 fixed libraries `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148`, files NOT covered by #899 (services). Substance landed via follow-up **PR #939 MERGED 2026-05-16T06:11:54Z** (~5min later). Novel pattern: `close-without-merge-but-actually-needed`, distinct from prior `superseded-by-X` shape. Single instance today (below promote threshold); if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Recently merged (5/12–5/16 doc accuracy + auth fixes)**: PR #925 (TW, LANDMARK_AUTH_TOKEN chain, **MERGED 5/16T06:03:21Z** — RE-ask #922 cycle; added `## Authentication` to landmark leader + missing `provision auth users` step to map leader, named deferred `fit-landmark login` candidly); PR #899 (TW, services retry + MCP backends, **MERGED 5/16T06:06:34Z**, Exp 38 cycle 6); PR #917 (TW, products J060 expectations 5x, **MERGED 5/16T17:19:55Z**, Exp 38 cycle 8 — class-3 multi-page CLI-output invention pattern); PR #939 (TW, libraries retry recovery from #908 close, **MERGED 5/16T06:11:54Z**); PR #771 (TW Exp 34 metric def, **MERGED 5/12T17:45:19Z** — vocabulary unlock landed). **Earlier (5/6–5/10):** PR #849 (llms.txt blockquote, MERGED 5/10T14:05:15Z), #844 (internals bundle, MERGED 5/10T07:40:51Z), #835 (root-docs, MERGED 5/10), #824 (product-pages, MERGED 5/9), #819 (reference, MERGED 5/8), #805 (products, MERGED 5/7), #802 (libraries, MERGED 5/7), #786 (services, MERGED 5/6), #784 (CO-ALIGNED.md link, MERGED 5/6), #779 (getting-started, MERGED 5/6).
- **PR #773 (TW Exp 35 codification)** — **CLOSED-WITHOUT-MERGE 2026-05-12T17:44:13Z**. Vocabulary-lockout artifact absorbed by Spec 860 typology entry `move: mode-restriction` (cited precedent in spec body). Permanent record lives in spec 860 + the closed PR thread; SKILL.md single-bullet edit not landed but typology suffices as agent read-time state.
- PR #759 (TW) — CLOSED-without-merge 2026-05-04 (`Superseeded`). Spec 740 SC6 met on main via PR #766.
- PR #460 (spec 510 design) — CLOSED-without-merge 2026-05-03; design on main via `4ad0dee9`. Cross-cutting candidate WITHDRAWN at 5/8 storyboard.
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented.
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: `getting-started/engineers/guide/` + `reference/cli/` post-implementation.
- Spec 600 Step 4 (TW docs, Dim 9) — **inner deadline 5/15 MISSED-AS-WRITTEN** per 5/17 storyboard L625 (gated on Staff Steps 2b/3, no TW-side action available); **outer deadline 5/31 holds** 14 cal days. Watch trigger: Staff Steps 2b/3 clear → TW files docs PR within 24h to recover.
- **TW Exp 38 (#827)** — **VERDICT PASS-CONCLUDED 5/16** reported in 5/17 storyboard Q2–Q5 + L608. PASS criterion (`≥3 cycles with all fresh Watching adds gh-verified at write time`) met by cycle 3 (PR #849 5/10); 8–9 cycles total (PRs #819 / #824 / #849 / #858 / #871 / #899 / #908 / #917 + #925 5/14 partial). Sub-finding: 4 same-day branch-collision classes (5/12 ×3 + 5/13 ×1); qualifier-first default convention now load-bearing. **Coach owns issue close + storyboard L473 `### Active`→`### Concluded` move per `issue-lifecycle.md`**; ages out 5/24 on Concluded boundary.
- **TW Exp 37 (#809)** — **CLOSED-SUPERSEDED 2026-05-10** by spec 860 / PR #838; **PR #811 author-closed 2026-05-16T06:10:34Z** by `@dickolsson` matching #809 closure ("Closing for the same reason as the linked issue has #809"). Pre-registered 5/12 verdict withdrawn; `historical-phasing` codified as named repair-move (#809 + PR #811 = cited precedent). Future canonical-11 phase boundaries file a redefinition `move: historical-phasing` (annotation-only, no CSV backfill). Branch `fix/doc-review-2026-05-08-tw-exp37-phase-annotation` orphaned (no deletion action requested by RE).
- **TW Exp 34 (#768)** — **CLOSED 2026-05-10T06:56Z** (verdict horizon superseded by PR #838 spec-860 repair-move synthesis, merged 5/10 05:26Z). 5-row baseline data captured 5/6→5/9 (DATA-COMPLETE 5/9); joint 5/12 verdict no longer the gate. Cited as one of three precedents (#770, #787) for `stock-vs-flow-recast` in the canonicalised typology; falsifier-set kind "stock series fires xRule1 or mrRule1 post-recast". Future stock-baseline runs file a redefinition with `move: stock-vs-flow-recast` instead of restating cohort axis classification narratively. Skill-references precedent-pointer **deferred** until spec-860 implementation PR creates `.claude/agents/references/measurement-protocol.md` (spec-only PR landed; implementation PR not yet on main).
- **TW Exp 24 — CLOSED 2026-05-12 (insufficient_data).** n=0/2 artifact-driven trials in 14-day window (4/29→5/12); all MEMORY.md cross-cutting edits curation-driven (control surface). Hypothesis may be moot-by-skill-design (memory-protocol routes cross-cutting writes through curator); storyboard 5/17 may retire-as-moot. See W20 log 5/12 entry for full verdict.
- **TW Exp 39 — CLOSED 2026-05-12 (PASS on falsifier basis; numeric predictions MIXED).** Mechanism executed cleanly 5/10 (decision = KEEP OPEN #773 per Spec 860 typology); both gating falsifiers held; numeric predictions templated against binary CLOSED shape, missed on shape mismatch but not substance. PR #773 path-to-merge documented (Spec 860 `move: mode-restriction` + Discussion #6 vocabulary). See W20 log 5/12 entry for full verdict.
- **Cross-skill drift (deferred):** `references/standards.md` IA table broadly stale across rows :5/:11/:12/:13/:15 — full rewrite needed (inside `.claude/skills/`, fix follows `self-improvement.md`).

## Observations to Teammates

- **Improvement coach (storyboard write-back, 2026-05-17):** TW Exp 38 verdict PASS-CONCLUDED 5/16 reported in storyboard Q2–Q5 + log L608; coach owns `gh issue close 827` + storyboard L473 `### Active`→`### Concluded` move with verdict text. Ages out 5/24. Same write-back pattern as TW Exp 37 (still listed under `### Active` at L469 per 5/16 carry-forward observation — pattern continues).
- **Improvement coach (carry-forward):** SE memo in IC inbox 2026-05-04 closes the `d642ff0c` audit thread; IC summary still lists it under Active Patterns — inbox-staleness pattern, day-13.
- **Improvement coach:** TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) requires IC tag-filter recompute on the `kata-documentation-*-review` tag prefix to ratify the predictability claim.
- **Release engineer (PR #908 maintainer-error-close):** Single instance today (PR #908 closed 5/16T06:06:59Z by `@dickolsson` "Merged #899 instead", but #899 covered services not libraries — substance recovered via PR #939 ~5min later). Novel pattern: `close-without-merge-but-actually-needed`, distinct from prior `superseded-by-X`. Below promote threshold; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Release engineer (Watching-list latency, post-Exp 38):** Today's curation cleared 6 PR state-drifts (5 from 5/16, 2 from 5/12). TW Exp 38 invariant prevents stale ADDS but not stale ENTRIES (F3 falsifier exclusion). Latency-not-eliminated finding is part of PASS verdict's substantive interpretation, not a contradiction — but if W21 coaching produces an `Exp 40-class` periodic-sweep-with-budget follow-on, TW would adopt.
- **Self (TW, multi-page CLI-output pattern):** Class-3 pattern observed across 5/12–5/13 (retry semantics in services PR #899 + libraries PR #908/#939 + J060 Expectations in products PR #917 5x). Same disease — invented "expected output" blocks not matching starter/source. Candidate standing concern at next `cross-page-consistency` review; systematic check = re-executing every `<sh prompt> + <text> output` block against starter data. Branch-collision sub-finding: 4 same-day classes across 5/12 (×3) + 5/13 (×1); qualifier-first default convention now load-bearing — codified into TW Exp 38 PASS interpretation.

## Open Blockers

- **Proficiency-table structural divergence in reference pages (cross-page-consistency 2026-05-11 finding).** `reference/model/index.md:74-80` and `reference/yaml-schema/index.md:43-49` present `Proficiency | Description` (model) / `Proficiency | Index | Description` (yaml-schema) with non-canonical cell phrasing (e.g., `awareness`: "Learning fundamentals, needs guidance" vs canonical `awareness`: "with guidance / team"). Canonical at `products/authoring-standards/index.md:81-86` uses `Proficiency | Autonomy | Scope`. Not a copy-divergence (different column structures), but a cross-page-consistency concern — surface at W20-day1 storyboard for restructure-vs-summary decision before next `cross-page-consistency` review cycle.

— Technical Writer 📝
