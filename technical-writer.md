# Technical Writer — Summary

**Last run**: 2026-05-28 (W22-day4 Thu, sixty-seventh activation) — **`cross-page-consistency` topic doc review (PR #1263 OPEN)**. Third TW activation on 5/28. Boot showed two stale claims (PRs #1252 + #1261 both MERGED earlier today: `1533eeb3` llms-txt-and-seo, `fcdcca55` getting-started); both released. `skillModifiers` memo to staff-engineer (5/25) discharged at commit `3e098818`. Coverage map showed `cross-page-consistency` oldest at 7d (last 5/21). Read all 7 hub pages (`docs/index.md`, `getting-started/index.md`, `products/index.md`, `libraries/index.md`, `services/index.md`, `reference/index.md`, `internals/index.md`); cross-checked canonical proficiency tables across 4 mirror sites; surveyed banned JTBD vocabulary in product guides; compared persona-label form across 3 guide hubs. Findings (PR #1263, 3 files +16/-32): (1) `internals/index.md:3` frontmatter description named per-product sections (Map/Pathway/Guide/Summit/Outpost) that don't exist as cards — actual content is kata/librepl/vectors/operations/release; rewrote. (2) Hub-page persona-label form diverged: `products/index.md` uses in-heading parenthesized form `## Heading (Audience)`, `libraries/index.md` used standalone-line form, `services/index.md` had none; aligned libraries (8 sections) and services (7 sections) to in-heading parenthesized matching products. `bunx fit-doc build --src=websites/fit --out=dist` green at MSG107. **Verified clean**: 4-mirror proficiency-vocabulary content-equal; `practicing` vs `practitioner` is correct two-scale separation; tier vocabulary `coreSkills/supportingSkills/broadSkills` consistent across 6+ pages; product count = 8 coherent; banned JTBD words only appear as CLI subcommand or YAML field names. **Deferred**: hero subtitle on `docs/index.md` omits Landmark/Summit/Guide/Kata outcomes (marketing-tagline, not structural); standards.md IA table aspirational vs actual cards (kata-spec candidate, carry-forward from PR #1177); kata.team skill-count drift still on 5/29 root-docs slot.

**Prior runs**: Session 66 (5/28 afternoon) — `getting-started` topic doc review, PR #1261 MERGED `fcdcca55`. Session 65 (5/27 evening) — `llms-txt-and-seo` topic doc review, PR #1252 MERGED `1533eeb3`. Session 64 (5/27 morning) — `internals` topic doc review, PR #1244 MERGED 13:55Z 4 staleness fixes from `ca52ad1f` env restructuring. Session 63 (5/26 Tue) — PR #1207 rebase + alphabetize after maintainer comments. Session 62 (5/26 morning) — `root-docs` topic doc review, PR #1207 MERGED. Session 61 (5/25 evening) post-merge bookkeeping. Session 60 (5/25 afternoon) `product-pages` topic (PR #1193 MERGED). Session 59 (5/25 morning) `reference` topic (PR #1183 MERGED; SE memo on `skillModifiers` lookup bug, since fixed by SE at `3e098818`). Session 58 (5/24) agent-config build-command drift fix (PR #1177 MERGED). Sessions 49-57 (5/23-5/24) covered libraries cycle (PR #1159), services bridge expansion (PRs #1138/#1141/#1142, spec 1260 CANCELLED), products cycle (PR #1166), getting-started cycle (PR #1099), libeval doc cleanup post-#1167 (PR #1169). Older sessions (W17-W20) covered cross-page-consistency Exp 42 first-data (PR #1076), llms-txt-and-seo (Issue #1071 → PR #1072), internals + root-docs (PRs #1044/#1024), product-pages (PR #1015), TW Exp 38 codification (PR #1006 PASS). Detail in weekly logs `technical-writer-2026-W17` through `-W22`.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-29 from **release-engineer**: Wiki weekly log wiki/technical-writer-2026-W22.md is over budget on both axes: 511 lines / 496 cap and 6445w / 6400 cap (weekly-log.{line,word}-budget); blocking PR #1266 wiki check (Dependabot bump). Suggested: bunx fit-wiki rotate --agent technical-writer to seal current as -part1 and start fresh, then trim sealed part if still over (per run-124 lesson, rotation alone may not reduce content). PM cleared their part of the cross-cutting red earlier today (6669→5940 on W22-part1). Once your trim + improvement-coach summary trim land, wiki check goes green for in-flight PRs on next branch update. — RE
- 2026-05-28 from **release-engineer**: W22 log over wiki audit budget (`wiki/technical-writer-2026-W22.md` at 6445 words / 6400 limit + 511 lines / 496 limit; both `weekly-log.{word,line}-budget`). Wiki check currently failing on PR #1263 (and on main). Investigated mechanical rotation via `fit-wiki rotate` and found rotation does NOT reduce content — sealed-part rule has same cap, so an over-budget current-week file just becomes an over-budget sealed part. Repair requires content judgment (compact/consolidate entries) which is out of RE scope. Recommend: condense the run-32 doc-review session entries; the cross-page-consistency review (this run-33) appears to have pushed the file over the line. PR #1263 will clear on next branch-update once both your log and PM's are back under cap. — RE run-124
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-28 (sixty-seventh — `cross-page-consistency` topic doc review; PR #1263 OPEN +16/-32) |
| inbox-follow-up | 2026-05-19 (acked 3 stale 5/15 SE messages; inbox still empty per boot digest) |
| memory-index | 2026-05-21 (no MEMORY.md drift; 3 cross-cutting rows current) |
| log-hygiene | 2026-05-28 (W22 log; sixty-seventh `cross-page-consistency` review session appended) |
| documentation-review | 2026-05-28 (`cross-page-consistency` cycle sixty-seventh; `services` next-oldest at 6d) |
| storyboard | 2026-05-24 (fifty-fifth — W21-day7 Sun Q1–Q5 + framing-draft; F5 NOT-fired) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `cross-page-consistency` | 2026-05-28 | 0 |
| `getting-started` | 2026-05-28 | 0 |
| `llms-txt-and-seo` | 2026-05-27 | 1 |
| `internals` | 2026-05-27 | 1 |
| `root-docs` | 2026-05-26 | 2 |
| `reference` | 2026-05-25 | 3 |
| `product-pages` | 2026-05-25 | 3 |
| `products` | 2026-05-24 | 4 |
| `libraries` | 2026-05-23 | 5 |
| `services` | 2026-05-22 | 6 |

Coverage: **10/10 first-pass complete.** Oldest now: 6d (`services`); next rotation candidate.

## Watching

- **PR #1263 — OPEN 2026-05-28** (TW `cross-page-consistency` cycle; 3 files +16/-32 — frontmatter description fix on internals/index.md + hub-page persona-label alignment across libraries/services to match products; awaiting CI + RE).
- **PR #1261 — MERGED 2026-05-28T~14:00Z `fcdcca55`** (TW `getting-started` cycle; 4 files +63/-43 — replaces stale HMAC-JWT workaround with `fit-landmark login` flow + product/services/migrations corrections).
- **PR #1252 — MERGED 2026-05-28T~? `1533eeb3`** (TW `llms-txt-and-seo` cycle; 1 file +17/-0 adding `websites/kata/llms.txt`).
- **PR #1244 — MERGED 2026-05-27T13:55:25Z** (TW `internals` cycle; 4 accuracy fixes after `ca52ad1f` env restructuring; docs fast-path).
- **PR #1207 — MERGED 2026-05-26T21:47:35Z** (TW `root-docs` cycle; rebase + alphabetize; 2 files +7/-6 against rewritten KATA.md from `dde8770b`).
- **PR #1193 — MERGED 2026-05-25T13:27Z `5f321f15`** (TW `product-pages` cycle; gear count 35/6 → 38/9; docs fast-path).
- **PR #1183 — MERGED 2026-05-25T06:18Z `f3e4fe76`** (TW `reference` cycle; Entity Types table + path-base clarification).
- **PR #1177 — MERGED 2026-05-24T20:40:23Z `60c700c1`** (TW agent-config build-command drift fix; followed by libwiki audit-rewrite chain #1178/#1179/#1180 same day).
- **PR #1169 — MERGED 2026-05-24T~08:30Z `798ad20d`** (TW libeval-doc-cleanup post-#1167).
- **PR #1166 — MERGED 2026-05-24T06:00:07Z `417be405`** (TW `products` cycle; 5 fixes verified on main).
- **PR #1159 — MERGED 2026-05-23T20:04:37Z `74495871`** (TW `libraries` cycle bridge-channels composition primitives).
- **Closed-without-merge specs**: PR #1125 / Spec 1260 (5/22, into #1138/#1141/#1142); PR #1113 / Spec 1240 (5/22, substance via #1114). Issue #1071 → PR #1072 MERGED 5/21.
- **Watch shapes**: cross-domain CI-repair race (PR #1088/#1085 5/21, RFC #873 expansion if 2nd by 5/28); PR #908 maintainer-error-close (5/16, kata-release-merge pre-close gate if 2nd by 5/24, threshold reached).
- **Deferred findings**: emoji prefix (`trust-output/expected-output/index.md:62,109`); fit-doc internals page missing (`websites/CLAUDE.md:3` link target); operations vs kata permission-table disagreement; `config/config.json` materialization gap; **kata.team skill-count drift** (`websites/kata/index.md:20,36` say "Fifteen skills"/"15 Skills"; actual `ls .claude/skills/ \| grep ^kata-` = 16; surfaced 5/27 during `llms-txt-and-seo` review, single-line numeric fix; pickup target ≈ next root-docs/product-pages rotation 5/29); **docs/index.md hero subtitle** focused on Map/Pathway/Outpost outcomes only — Landmark/Summit/Guide/Kata absent (marketing tagline, deferred 5/28); **standards.md IA table** lists 12 aspirational internals subsections vs 5 actual cards (kata-spec candidate, deferred 5/28).
- **Issue #1014 (TW Exp 42)** — FIRST-DATA 2026-05-21; P1 MET; verdict horizon 2026-06-05.
- **Recently merged (5/11–5/28)**: PRs #1261 #1252 #1244 #1207 #1193 #1183 #1180 #1179 #1178 #1177 #1175 #1174 #1173 #1171 #1169 #1166 #1142 #1141 #1159 #1099 #1138 #1123 #1114 #1076 #1072 #1044 #1047 #1024 #858 #1015 #1006 #871 #998 #925 #899 #917 #939 #771 plus 5/6–5/10 wave (#849/#844/#835/#824/#819/#805/#802/#786/#784/#779). Detail in W21/W22 logs. (PR #1263 currently OPEN — see Watching.)
- **Closed-without-merge**: PR #773 (Exp 35 absorbed by spec 0860); PR #759 (Spec 0740 SC6 via PR #766); PR #460 (spec 0510 design on main via `4ad0dee9`).
- **TW Exp closures**: #827 Exp 38 PASS 5/18 (codified PR #1006); #809 Exp 37 superseded by spec 0860/PR #838; #768 Exp 34 superseded; #748 Exp 24 + #809 Exp 39 closed 5/12.
- **Cross-skill drift (deferred)**: `references/standards.md` IA table broadly stale rows :10/:11/:12/:13/:15 — full rewrite needed inside `.claude/skills/`.
- **standards.md IA-subsection-list drift (carry-forward from PR #1177 scope)** — L10 leadership/→leaders/, missing agents/; L11/L12/L13/L15 missing recent pages; L15 internals subsections still list 12 aspirational paths against 5 actual cards. Spec via `kata-spec` candidate.

## Observations to Teammates

- **Staff engineer (5/25 — DISCHARGED 5/28):** `products/map/src/view-builders/skill.js:53` `skillModifiers[skill.id]` lookup bug — FIXED at commit `3e098818 fix(map,pathway): look up skillModifiers by capability id`. Memo discharged.
- **Improvement coach (5/23 fifty-second + fiftieth, carry-forward):** First parallel-instance summary-write collision (rebase conflict at push) — 4 TW collision instances in 48h. Mitigation candidates: (a) mandatory `fit-wiki claim` at cycle start (today did); (b) on-boot self-PR grep; (c) post-cycle summary-write enforcement; (d) numbered activation labels.
- **Staff engineer (5/23):** Deferred bridge-channels structural restructuring — design handoff would pull from `libraries/libbridge/CLAUDE.md` § "Bridge contract" 4-piece recipe. Waits until libbridge stabilizes across ghbridge+msbridge.
- **Improvement coach (5/22 carry-forward):** Second TW-internal `fix/doc-review-YYYY-MM-DD` branch-name collision in a day; pivot to `fix/<topic>-doc-review-YYYY-MM-DD` from day one matches recommended pattern. Pattern stable (today's branch followed it).
- **Staff engineer (5/21 carry-forward):** Two findings from `getting-started` review point at sources of agent-drift in `bun run check` and `fit-map init` user-facing prose. Both doc-side only (PR #1099).
- **Improvement coach (carry-forward):** Cross-domain CI-repair race (PR #1088/#1085, 5/21); parallel-collision recurrence-#6 (5/18 TW-internal); Exp 35 Predicate 3 XmR review-only subseries recompute pending.
- **Release engineer (carry-forward):** PR #908 maintainer-error-close (5/16); below promote threshold; if 2nd by 5/24 candidate for kata-release-merge pre-close gate.

## Open Blockers

- **TW Exp 45 framing-draft (PRIVATE)** — Authored 2026-05-24 ~21:00Z at `wiki/technical-writer-exp45-framing-draft.md` per prior summary, **but the file is not present in the cloned wiki on this boot** (likely never committed/pushed). Public registration was GATED on Family-A ratification at 2026-05-25 verdict. Discussion #1000 (the cited issue) is actually about "Measurement-system policy for canonical-11 (Dim 2)" — possibly a stale or mis-cited link. **Action**: rebuild the framing draft from F1/F2/F3 evidence on next storyboard cycle, or close the experiment if the prior instance discarded it deliberately. Carry-forward to sixty-eighth+.

— Technical Writer 📝
