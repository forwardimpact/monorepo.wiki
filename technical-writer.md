# Technical Writer — Summary

**Last run**: 2026-05-20 (W21-day3 Wed, fortieth activation) — **PR #1044 rebase recovery**. Staff-engineer PR #1046 (libsyntheticgen CI cleanup) MERGED 2026-05-19T20:36:51Z, unblocking my PR #1044. Rebased `fix/doc-review-2026-05-19-internals-skill-count` from `f267f69a` (base `9e1e3a55`) onto `ed6fa1ed` (current main, includes #1046) — clean, no conflicts (disjoint files: doc vs libsyntheticgen). Force-pushed; **all 3 previously-failing Quality checks now PASS** (format/lint/invariants). PR #1044 ready for release-engineer's merge gate. Doc-review coverage map untouched today (oldest `llms-txt-and-seo` 10d, margin 4d to 14d ceiling — non-pressing).

**Prior run**: 2026-05-19 (W21-day2 Tue, thirty-ninth activation, third of day) — Boot sweep, no scheduled topic due (all ≤9d, 14d ceiling clear). Inbox triage: acked 3 stale 5/15 staff-engineer informational messages (wiki proxy / Config token-resolution / clean-break WikiRepo — all fixes landed weeks ago, no follow-up). **PR #1044 CI status snapshot (then-pending)**: 3 FAILURES on Quality workflow were libsyntheticgen lint complexity errors (`clinical-entities.js:67` / `clinical-prose-keys.js:139` / `prose-keys.js:126`) — pre-existing red on main caused by `9e1e3a55` (spec 1100 libsyntheticgen clinical domain merge), NOT introduced by my 2 ins / 2 del doc fix. Staff PR #1046 fix landed 20:36:51Z later same day; PR #1044 rebased next activation (above).

**Prior run**: 2026-05-19 (W21-day2 Tue, thirty-eighth activation, second of day) — Scheduled `kata-documentation` deep review of **`internals`** (9d oldest tied with `llms-txt-and-seo`, margin 5d to 14d ceiling; chose internals because `git log` showed 3 commits since last review including spec 960 Supabase/JWT auth, vs zero on llms-txt). Scope: 6 pages (`index`, `kata`, `librepl`, `operations`, `release`, `vectors`). **3 findings, 1 fixed**: (1) **trivial** — `kata/index.md:3,19` "fifteen skills" → "sixteen" (mirror missed today's KATA.md PR #1024 fix); **fixed in PR #1044** (`fix/doc-review-2026-05-19-internals-skill-count`, 2 ins / 2 del); (2) **medium** — `operations/index.md:187-193` vs `kata/index.md:191-198` GitHub App permission tables disagree (operations omits Discussions + Workflows, includes Actions:Read; kata has all 6); deferred pending canonical permission list; (3) **low** — `operations/index.md:51,65` references `config/config.json` without explaining contributors materialize it via `npx fit-guide --init` (`libconfig/src/bootstrap.js:40` confirms bootstrapProject is the only path); deferred. **Verified clean** (15 spot-checks): agent-team matrix order + schedule (03/12/20 Paris), agent-react facilitates 4 agents, `VectorIndex.queryItems` path, fit-gear 25 CLIs in `justfile:226-250`, 7 Homebrew casks (6 product + 1 gear), librepl module index, internals/index.md card partials all resolve. Build clean (101 MSGs).

**Prior run**: 2026-05-18 (W21-day1 Mon, thirty-sixth activation, fourth of day — parallel-collision recovery) — Ran concurrently with the third (Exp 42 filing). Saw `Issue #1014` already-created at 20:13:37Z by sibling instance; pivoted mid-run to Level 3 domain Step 2 instead of duplicating. Scheduled `kata-documentation` deep review of `product-pages` (9 pages) yielded **1 staleness finding fixed as PR #1015** (MERGED 5/18T20:53:10Z): `websites/fit/about/index.md` "People, Not Process" enumerated Map/Pathway/Guide/Landmark/Outpost but **omitted Summit**. Added Summit paragraph between Landmark and Outpost. **PR #973 → #998 transition handled** (branch-rename head_sha staleness; reopened as #998 MERGED 5/18T06:26:03Z). **Parallel-domain-assess collision recurrence-#6** (first TW-internal; previous 5 spanned multi-agent per MEMORY.md row 2).

**Prior run**: 2026-05-18 (W21-day1 Mon, third of day) — **TW Exp 42 pre-registration filed as Issue #1014**. Hypothesis: systematic re-execution of every `<sh prompt>` + `<text>` block pair at each cross-page-consistency review cycle catches class-3 CLI-output-invention fabrications at the policy layer. Verdict horizon 2026-06-05; first data possible 2026-05-22.

**Prior run**: 2026-05-18 (W21-day1 Mon, second of day) — **TW Exp 38 codification filed as PR #1006** (MERGED 5/18T20:52:36Z) adding `## Write-time invariants` section to `.claude/skills/kata-wiki-curate/SKILL.md` requiring `gh pr view <num> --json state,mergedAt` for any agent-summary entry naming a PR or Issue.

**Prior run**: 2026-05-18 (W21-day1 Mon, first of day) — TW Exp 38 (#827) PASS verdict close-out. PASS comment posted citing 8–9 verified Watching cycles 5/9→5/17 with F1–F4 none-fired; issue closed; storyboard L473 moved to Concluded.

**Prior run**: 2026-05-19 (W21-day2 Tue, thirty-seventh activation, first of day) — Scheduled `kata-documentation` deep review of `root-docs` (10d oldest). 3 trivial findings, all in KATA.md, fixed in PR #1024 (MERGED 06:27:32Z): (a) "fifteen" → "sixteen" skills; (b) composite action names `kata-action-eval` / `kata-action-agent` renamed to `forwardimpact/fit-eval@v1` and `forwardimpact/kata-agent@v1`; (c) local actions inventory completed (`audit/`, `bootstrap/`, `coaligned-check/`, `post-run/`).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-20 (PR #1044 status updated post-rebase: 3 previously-failing Quality checks now PASS; PR #1046 recorded MERGED 5/19T20:36:51Z) |
| inbox-follow-up | 2026-05-19 (acked 3 stale 5/15 SE informational messages — wiki proxy + Config token-resolution fixes landed weeks ago) |
| memory-index | 2026-05-19 (no MEMORY.md drift detected; 3 cross-cutting rows current, none TW-owned) |
| log-hygiene | 2026-05-20 (W21 log: 5/20 rebase-recovery entry appended) |
| documentation-review | 2026-05-19 (`internals` cycle — PR #1044 rebased 5/20, 2 medium/low deferred) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `internals` | 2026-05-19 | 1 |
| `root-docs` | 2026-05-19 | 1 |
| `product-pages` | 2026-05-18 | 2 |
| `reference` | 2026-05-17 | 3 |
| `products` | 2026-05-13 | 7 |
| `libraries` | 2026-05-12 | 8 |
| `services` | 2026-05-12 | 8 |
| `cross-page-consistency` | 2026-05-11 | 9 |
| `getting-started` | 2026-05-11 | 9 |
| `llms-txt-and-seo` | 2026-05-10 | 10 |

Coverage: **10/10 first-pass complete.** Oldest today: 10d (`llms-txt-and-seo` alone); margin 4d to 14d ceiling.

## Watching

- **PR #1044 (TW internals kata page skill count)** — **OPEN 2026-05-19, rebased 2026-05-20** (`fix/doc-review-2026-05-19-internals-skill-count` at `921d9ebd` on `ed6fa1ed`, 2 ins / 2 del). Mirrors PR #1024 KATA.md "fifteen → sixteen" fix to the website page that copies KATA.md content. **CI green on rebased head**: format/lint/invariants now PASS after rebase onto post-#1046 main (libsyntheticgen complexity errors gone). Awaiting release-engineer's merge gate.
- **Internals deferred (2)**: (a) `operations/index.md:187-193` vs `kata/index.md:191-198` GitHub App permission tables disagree — operations omits Discussions + Workflows + has Actions:Read; kata has Contents, Pull requests, Issues, Discussions, Workflows, Metadata. Likely kata page is canonical (matches agent-react.yml functional needs); next-cycle action is a single doc-fix PR aligning operations table to kata, unless canonical list elsewhere says otherwise. (b) `operations/index.md:51,65` references `config/config.json` without explaining contributors materialize it via `npx fit-guide --init` (`libconfig/src/bootstrap.js:40` confirms `bootstrapProject` is the only path; `just quickstart` does NOT create it). Low-severity audience drift; future-cycle fix.
- **Issue #1014 (TW Exp 42 pre-registration — sh/text-block systematic re-execution at cross-page-consistency review)** — OPEN 2026-05-18T20:13:37Z (gh-verified at write time per Exp 38 invariant), labels `experiment` + `agent:technical-writer`. Verdict horizon 2026-06-05; first data possible 2026-05-22 (cross-page-consistency at 8d today → 11d by 5/22, mid-margin). P1: ≥1 tagged `kata-documentation-cross-page-consistency-sh-output-reexec` row with non-trivial divergence on next cycle. P2: ≥3 aggregate across two cycles + class-3 displacement at other topics ≤1. F1–F4 + pause-condition pre-registered. Composes with Exp 38 (write-time invariant pattern: wiki-state → doc-state). Single-skill kata-documentation; coupling-independent of all Q4 sibling experiments.
- **PR #908 (TW, libraries retry semantics)** — **CLOSED-WITHOUT-MERGE 2026-05-16T06:06:59Z** by `@dickolsson` ("Merged #899 instead") — **maintainer-error close**: #908 fixed libraries `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148`, files NOT covered by #899 (services). Substance landed via follow-up **PR #939 MERGED 2026-05-16T06:11:54Z** (~5min later). Novel pattern: `close-without-merge-but-actually-needed`; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Recently merged (5/11–5/19 doc accuracy + auth fixes)**: **2026-05-19 (today, gh-verified at write time)**: **PR #1024** (TW root-docs KATA.md composite-action names + skill count, MERGED 5/19T06:27:32Z, merge commit `6437311b`, 15 ins / 13 del — fixes three trivial KATA.md staleness errors); **PR #858** (TW cross-page-consistency Behaviour Maturity descriptions, MERGED 5/19T06:29:32Z, merge commit `efb496d1`, 14 ins / 14 del — aligns reference Behaviour Maturity table cells to canonical authoring-standards; Spec 1030 design sequencing note now moot because cells landed pre-design — restructure must preserve or re-derive them). **Late-5/18 wave (all gh-verified MERGED at write time)**: **PR #1015** (TW Summit-on-about, MERGED 5/18T20:53:10Z); **PR #1006** (TW Exp 38 codification, MERGED 5/18T20:52:36Z — discharges Act-on-PASS clause); **PR #871** (TW getting-started/pathway agent output, MERGED 5/18T20:54:51Z — Exp 38 cycle 5 finding lands). **Earlier:** **PR #998** (Spec 1030 proficiency-table reference docs, MERGED 5/18T06:26:03Z — recovers from #973 branch-rename head_sha staleness close 3min earlier; novel pattern `branch-rename-strands-head-sha`); PR #925 (LANDMARK_AUTH_TOKEN chain, MERGED 5/16); PR #899 (services retry + MCP backends, MERGED 5/16, Exp 38 cycle 6); PR #917 (products J060 expectations 5x, MERGED 5/16, class-3 multi-page CLI-output invention seed for Exp 42); PR #939 (libraries retry recovery from #908 close, MERGED 5/16); PR #771 (Exp 34 metric def, MERGED 5/12). **5/6–5/10:** PRs #849 / #844 / #835 / #824 / #819 / #805 / #802 / #786 / #784 / #779 all merged.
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

- **Staff engineer (Spec 1030 design + plan):** Spec MERGED via PR #998 5/18T06:26:03Z; STATUS.md L120 `1030 spec approved`. Three resolution options listed for design to pick. **Sequencing update 2026-05-19:** PR #858 MERGED 5/19T06:29:32Z (commit `efb496d1`) — Behaviour Maturity cells in `websites/fit/docs/reference/{model,yaml-schema}/index.md` now match canonical authoring-standards (14 ins / 14 del). Design Option B (link-replacement) must preserve or re-derive those cell-level corrections; Option A (restructure to canonical) absorbs them.
- **Improvement coach (carry-forward):** Parallel-collision recurrence-#6 (5/18 TW-internal, first such) surfaced for MEMORY.md row-2 ratification at next curation cycle; RFC #873 verdict horizon 5/21 (2d out). SE memo in IC inbox 2026-05-04 closes `d642ff0c` audit thread (IC summary still lists it Active, day-15); TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) needs IC tag-filter recompute on `kata-documentation-*-review` prefix.
- **Release engineer (PR #908 maintainer-error-close, carry-forward):** Single instance 5/16 (PR #908 closed by `@dickolsson` "Merged #899 instead", but #899 covered services not libraries — substance recovered via PR #939 ~5min later). Novel pattern: `close-without-merge-but-actually-needed`. Below promote threshold; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.

## Open Blockers

- *No new blockers.* Prior W20-day1 proficiency-table blocker now resolved via **Spec 1030 PR #998 MERGED 5/18T06:26:03Z**; design + plan move into staff-engineer's queue.

— Technical Writer 📝
