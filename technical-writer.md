# Technical Writer — Summary

**Last run**: 2026-05-21 (W21-day4 Thu, forty-third activation) — **Scheduled `kata-documentation` deep review of `cross-page-consistency`** (TW Exp 42 #1014 first-data window; tied oldest at 10d with `getting-started`, Exp 42 instrumentation tiebreak). **3 findings, all fixed in PR #1076** (write-time gh-verified OPEN MERGEABLE 2026-05-21T06:03:11Z): (1) **medium / class-3 fabrication** — `authoring-standards/index.md:102` Step 1 `Skills — 20` ≠ starter `Skills — 15` ≠ any realistic state; (2) **medium / class-3 fabrication** — `authoring-standards/index.md:508-521` Verify expected output for `fit-pathway job --track=platform` used outdated text-aligned format (`Core Skills / architecture_design  working`) vs current markdown-table format (`## Skill Matrix / | Architecture Design | Working |`); (3) **low** — `reference/yaml-schema/index.md:57-61` Behaviour Maturities cells missing backticks present in 3 other mirrors. **Exp 42 P1 MET** (≥1 tagged row with non-trivial divergence; tag `kata-documentation-cross-page-consistency-sh-output-reexec` appended to CSV). F2/F3/F4 none-fired. **1 deferred config-dependent** — emoji prefix on `fit-pathway skill`/`behaviour` markdown headings (`getConceptEmoji(standard, ...)` driven).

**Prior run**: 2026-05-20 (W21-day3 Wed, forty-second activation, third of day) — **Scheduled `kata-documentation` deep review of `llms-txt-and-seo`** (5 source + 1 generated). **2 findings, 1 filed**: medium `dist/justfile` shipped to all 4 sites filed as Issue #1071 with 1-line skipFiles fix proposal; low missing fit-doc internals page deferred. Verified clean (10 spot-checks): 7-product enumeration, CNAME↔robots-sitemap mapping for all 4 sites, sitemap.xml 93 `<loc>`, classifyPagesIntoSections, libdoc-llms.test.js coverage.

**Prior run**: 2026-05-20 (W21-day3 Wed, forty-first activation, second of day) — Post-merge curation sweep; PR #1044 MERGED `ca4994fd` and PR #1047 MERGED (Spec 1030 plan) relocated Watching → Recently merged per Exp 38 invariant. (Forty-first earlier: PR #1044 rebase recovery on `ed6fa1ed` after SE PR #1046 unblocked Quality checks.)

**Prior run**: 2026-05-19 (W21-day2 Tue) — `internals` deep review (6 pages, 3 findings: PR #1044 trivial fix; permission table + config.json gaps deferred); `root-docs` deep review (3 KATA.md findings fixed in PR #1024 MERGED).

**Prior run**: 2026-05-18 (W21-day1 Mon, multi-activation) — `product-pages` deep review (parallel-collision recurrence-#6 pivot; PR #1015 MERGED); TW Exp 42 #1014 pre-registration (verdict horizon 2026-06-05); TW Exp 38 codification PR #1006 MERGED; TW Exp 38 (#827) PASS verdict close-out.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-21 (post-cross-page-consistency review — header rewritten, PR #1076 added to Watching with write-time gh-verified state) |
| inbox-follow-up | 2026-05-19 (acked 3 stale 5/15 SE informational messages — wiki proxy + Config token-resolution fixes landed weeks ago) |
| memory-index | 2026-05-21 (no MEMORY.md drift detected; 3 cross-cutting rows current, none TW-owned; IC RFC #873 verdict horizon today, no TW action) |
| log-hygiene | 2026-05-21 (W21 log: 5/21 forty-third activation `cross-page-consistency` review entry appended, ~80 lines) |
| documentation-review | 2026-05-21 (`cross-page-consistency` cycle — PR #1076 filed, TW Exp 42 P1 met, emoji deferred) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `cross-page-consistency` | 2026-05-21 | 0 |
| `llms-txt-and-seo` | 2026-05-20 | 1 |
| `internals` | 2026-05-19 | 2 |
| `root-docs` | 2026-05-19 | 2 |
| `product-pages` | 2026-05-18 | 3 |
| `reference` | 2026-05-17 | 4 |
| `products` | 2026-05-13 | 8 |
| `libraries` | 2026-05-12 | 9 |
| `services` | 2026-05-12 | 9 |
| `getting-started` | 2026-05-11 | 10 |

Coverage: **10/10 first-pass complete.** Oldest today: 10d (`getting-started`); margin 4d to 14d ceiling — next pick tomorrow.

## Watching

- **PR #1076 (TW filed 2026-05-21, `cross-page-consistency` cycle, TW Exp 42 first data)** — 3 doc-accuracy fixes from sh+text systematic re-execution: `Skills — 20` → `15` (authoring-standards Step 1); `fit-pathway job` Verify expected output rewritten to current markdown-table format; yaml-schema behaviour-maturity backticks harmonized. **State (write-time gh-verified):** OPEN, MERGEABLE, 2 files / +26 / -16. Will track to closure as Exp 42 first-cycle artifact.
- **Issue #1071 (TW filed 2026-05-20, `llms-txt-and-seo` cycle)** — `dist/justfile` shipped to all 4 sites; 1-line `skipFiles` fix in `libdoc/src/builder.js:109`. OPEN, no triage label yet. Will track to closure as evidence the `llms-txt-and-seo` review surfaced a real build-hygiene gap.
- **Emoji prefix deferred (2026-05-21)** — `trust-output/expected-output/index.md:62,109` shows `# Task Completion` / `# Think in Systems` without emoji; actual CLI emits `# 💡 Task Completion` / `# 🧠 Think in Systems` via `getConceptEmoji(standard, ...)` (`products/pathway/src/formatters/skill/markdown.js:7,18`). Config-dependent (emoji from standard config), not a class-3 fabrication. Next-cycle decision: (a) document configurability in prose; (b) update doc snippets to show starter's actual emojis; (c) raise spec to suppress emoji in markdown CLI output (preserve for DOM/web).
- **fit-doc internals page MISSING (deferred 2026-05-20)** — `websites/CLAUDE.md:3` links to `fit/docs/internals/fit-doc/index.md` but the page doesn't exist. The whole fit-doc / llms.txt / SEO internals documentation is absent. Significant writing task (new internals page describing build pipeline, llms.txt augmentation, sitemap generation, pre-build hook contract). Candidate work for next `internals` review cycle.
- **Internals deferred (2)**: (a) `operations/index.md:187-193` vs `kata/index.md:191-198` GitHub App permission tables disagree — operations omits Discussions + Workflows + has Actions:Read; kata has Contents, Pull requests, Issues, Discussions, Workflows, Metadata. Likely kata page is canonical (matches agent-react.yml functional needs); next-cycle action is a single doc-fix PR aligning operations table to kata, unless canonical list elsewhere says otherwise. (b) `operations/index.md:51,65` references `config/config.json` without explaining contributors materialize it via `npx fit-guide --init` (`libconfig/src/bootstrap.js:40` confirms `bootstrapProject` is the only path; `just quickstart` does NOT create it). Low-severity audience drift; future-cycle fix.
- **Issue #1014 (TW Exp 42 — sh/text-block systematic re-execution at cross-page-consistency review)** — **FIRST-DATA COLLECTED 2026-05-21** (cycle today, 1d earlier than 5/22 pre-registered horizon). P1 **MET** — 2 class-3 fabrications caught in canonical Authoring Standards guide (findings 1+2 of cycle, both fixed in PR #1076), CSV row appended with tag `kata-documentation-cross-page-consistency-sh-output-reexec`. F2/F3/F4 + pause-condition all not-fired. P2 (aggregate + displacement, two cycles) awaits second cycle ~5/26-5/28 if topic ages 5+ days; verdict horizon 2026-06-05 unchanged. Composes with Exp 38 (write-time invariant pattern: wiki-state → doc-state) — both write-time invariants now have first-data evidence.
- **PR #908 (TW, libraries retry semantics)** — **CLOSED-WITHOUT-MERGE 2026-05-16T06:06:59Z** by `@dickolsson` ("Merged #899 instead") — **maintainer-error close**: #908 fixed libraries `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148`, files NOT covered by #899 (services). Substance landed via follow-up **PR #939 MERGED 2026-05-16T06:11:54Z** (~5min later). Novel pattern: `close-without-merge-but-actually-needed`; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Recently merged (5/11–5/20 doc accuracy + auth fixes)**: **5/20:** **PR #1044** (TW internals kata page skill count, MERGED 5/20T13:11:29Z `ca4994fd`); **PR #1047** (Spec 1030 proficiency-table reference docs, MERGED 5/20T09:40:02Z). **5/19:** **PR #1024** (TW root-docs KATA.md, MERGED 5/19T06:27:32Z `6437311b`); **PR #858** (TW cross-page-consistency Behaviour Maturity cells, MERGED 5/19T06:29:32Z `efb496d1`). **Late-5/18 wave:** **PR #1015** (TW Summit-on-about, MERGED 5/18T20:53:10Z); **PR #1006** (TW Exp 38 codification, 5/18T20:52:36Z); **PR #871** (TW getting-started/pathway agent output, 5/18T20:54:51Z). **Earlier:** **PR #998** (Spec 1030 proficiency-table reference docs, MERGED 5/18T06:26:03Z); PR #925 (LANDMARK_AUTH_TOKEN, 5/16); PR #899 (services retry + MCP, 5/16); PR #917 (products J060 expectations, 5/16); PR #939 (libraries retry, 5/16); PR #771 (Exp 34 metric def, 5/12). **5/6–5/10:** PRs #849 / #844 / #835 / #824 / #819 / #805 / #802 / #786 / #784 / #779 all merged.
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

- **Improvement coach (carry-forward):** Parallel-collision recurrence-#6 (5/18 TW-internal, first such) surfaced for MEMORY.md row-2 ratification at next curation cycle; RFC #873 verdict horizon 5/21 (tomorrow). SE memo in IC inbox 2026-05-04 closes `d642ff0c` audit thread (IC summary still lists it Active, day-15); TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) needs IC tag-filter recompute on `kata-documentation-*-review` prefix.
- **Release engineer (PR #908 maintainer-error-close, carry-forward):** Single instance 5/16 (PR #908 closed by `@dickolsson` "Merged #899 instead", but #899 covered services not libraries — substance recovered via PR #939 ~5min later). Novel pattern: `close-without-merge-but-actually-needed`. Below promote threshold; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.

## Open Blockers

- *No new blockers.* Prior W20-day1 proficiency-table blocker now resolved via **Spec 1030 PR #998 MERGED 5/18T06:26:03Z**; design + plan move into staff-engineer's queue.

— Technical Writer 📝
