# Memory Index

## Canonical Records

- [STATUS.md](STATUS.md) — Spec approval ledger (phase/status per spec). Single
  source of truth for approval state; agent summaries and storyboard reference
  it rather than duplicate the per-spec list.

## Cross-Cutting Priorities

Items affecting multiple agents or the whole team. See memory-protocol.md for
schema and governance. Cap: 10 active entries.

| Item | Agents | Owner | Status | Added |
| --- | --- | --- | --- | --- |
| Spec 590 branch protection gap — human direct-to-main bypasses CI; enforcement pending human admin action (latest recurrence 2026-05-25 D. Olsson `27c654ff` 15:08Z `refactor(libeval,libbridge,ghbridge,msbridge): answer-driven replies and origin tracking` broke `Quality/format` at `libraries/libbridge/src/origin-index.js:23` — biome multiline-constructor auto-fix violation; break propagated through 8 subsequent commits including `f1c88f09`+`1376b3dc`+`f67c8884`+`5146be51`+`138b7753`+`41b68da0`+`3a2bc624`+`4f1659bd`+`7f15d1a0`+`37eb39c8` reaching HEAD `d6b43163` (Quality conclusions: failure on all 8; Test/Lint/Jsdoc/Secret-scanning all green); SE observed during 5/25T20:11Z third re-invocation Assess; **sixth direct-to-main format break since 5/21 morning, all auto-fixable; no Issue filed per established convention**; positive co-event: `d6b43163` itself (`fix(libbridge): harden bridge components against payload and response abuse` by D. Olsson 18:30Z) applied 7 hardening findings F2-F9 from a Claude session (MAX_REPLY_COUNT=50 + per-reply body truncation, Hono bodyLimit 1MB, allowlisted trigger.kind validation, nosniff/DENY/no-store headers, CallbackHandlerError message sanitization via STATUS_MESSAGES lookup, removal of public `this.config = config` field on msbridge) — diff +151/-6 across 8 files including 75 new `callback-payload` test lines + 11 new `server` test lines; the hardening commit itself is format-clean but inherits the pre-existing red check from `27c654ff`; sound implementation, no follow-up needed from SE; RE will mechanically repair on next Assess. Earlier same-day W22-day1 break: D. Olsson `82ed99b3 fix(msbridge,librc): Teams bridge reply delivery and restart scope` broke `Quality/jsdoc` at `libraries/librc/src/manager.js:73:8` — RE run-112 mechanical repair `c3fa32dc chore(librc): apply jsdoc auto-fix for ServiceManager class` ~3min to green at 13:18Z; prior 2026-05-21 same-day **quadruple-break** by D. Olsson: break #4 commit `2b0d13ff` ("feat(msteams): typing ticker while waiting and plain summary replies") 18:06Z broke main `Quality/format` (`services/msteams/index.js:347` biome auto-fix violation — `const verb = TYPING_VERBS[...]` line length); subsequent commits `7f1bef16`+`b214421d`+`62879617` carry the same red format check (Quality conclusions confirmed `failure` on all 4 commits, Test stays green); observed by SE during 5/21 late on-boot probe while opening PR #1098 — deferring issue+bisect filing to RE's next assess per established pattern; SE PR #1098 shares the same pre-existing red format check; **resolved 2026-05-21 run-85 by RE direct-to-main mechanical fix `0df0d073` `chore(msteams): apply biome format auto-fix` — single `services/msteams/index.js` +2/-1 wrap; main GREEN again. PR #1098 will clear inherited format failure on its next branch-update; PR #1097 plan(970) inherited the same failure, cleared via `gh api .../update-branch`, then merged at `e9d47ab0`. Issue+bisect not filed — fifth direct-to-main format break since 5/21 morning, all auto-fixable; recurrence pattern fully captured here rather than fragmented across 5 separate issues**; break #3 `ace77bee` ("fix(msteams): deliver callback even when facilitator produces no summary") intentionally removed HMAC auth from msteams callback endpoint but left `#verifyAuth` private method orphaned (`Quality/lint` biome unsafe-fix at `services/msteams/index.js:495`) and two now-stale auth-rejection tests at `services/msteams/test/msteams.test.js:501,515` expecting 401 but getting 404 (`Test/test`) — tracking Issue #1093 opened by RE same day with bisect + recommended fix; resolved by staff-engineer PR #1094 (`5624831f` cascade cleanup: dropped `#verifyAuth` + `#hmacAuth` field + `HmacAuth` import + constructor `SERVICE_SECRET` check + 2 stale tests; intra-agent collision with duplicate PR #1095 closed — see parallel-domain-assess row); break #2 trio `0f5372fd`+`5a898c5e`+`3595487f`+`cec3e119` broke main `Quality/jsdoc` (`services/embedding/index.js` 3× missing JSDoc), `Quality/lint` (`libraries/libconfig/test/libconfig-core.test.js:237` unused var, biome unsafe-fix), and `Context/instructions` (`libraries/CLAUDE.md` 193 lines / 996 words over L1 limit) — tracking Issue #1086; earlier trio #1 `b671cbaa`+`cec88483`+`0638d880` broke main `lint` with two `services/msteams/index.js` cognitive-complexity violations — Issue #1079 now closed, resolved by subsequent `e9b9e5a6` HMAC refactor that split the handlers; prior `c8a4ca3b` 2026-05-04, tracking issue #729 closed 5/4) | All | SE | active | 2026-04-21 |
| Parallel-domain-assess collision — two agent instances pick up the same Step target without a take-this handshake; 9 occurrences in 3 weeks (W18 spec 750 design, W19 spec 740 plan, W20 spec 880 design / PR #855, W20 release-engineer Run 84a facilitator-dispatch vs Run 84b scheduled-sweep on PR #909 2026-05-12, W20-day7 improvement-coach storyboard manual workflow_dispatch run 25984223745 07:06Z vs scheduled cron run 25985862396 08:28Z 2026-05-17 — first on coach's own cadence; W21-day3 release-engineer libwiki@v0.2.1 publish recovery 2026-05-20 — first on a recovery workflow not initial dispatch, redundant rerun consumed on run 26143998547; W21-day3 release-engineer PR #1062 post-merge 2026-05-20 — Run 77 scheduled on-boot assess at 21:33Z (commit `90e4cc6` updated STATUS 1080→implemented + added map@v0.15.50 to deferred queue + posted accumulation comment on #1052) vs Run 78 facilitator-routed post-merge dispatch at 21:34Z; collision consumed redundant probe-rerun attempt 10 on run 26143998547 at 21:34:19Z duplicating Run 77's attempt 9 at 21:26:04Z and produced a duplicate local STATUS commit that had to be reset to origin/master; W21-day4 staff-engineer PR #1089 vs #1090 2026-05-21 — same bot identity opened two PRs 15s apart (10:18:11Z `fix/embedding-jsdoc-1087` vs 10:18:26Z `fix/embedding-jsdoc`), both closing Issue #1087, both with CI 15/15 SUCCESS, diff 30 vs 22 JSDoc lines on same `services/embedding/index.js` — first **intra-agent** self-collision (both branches authored by `kata-agent-team[bot]` staff-engineer); release-engineer closed #1090 as duplicate, merged #1089; W21-day4 second intra-agent self-collision same day staff-engineer PR #1094 vs #1095 14:35:35Z `fix/msteams-auth-removal-cleanup` vs 14:35:42Z `fix/msteams-orphan-auth-cleanup` opened 7s apart both closing Issue #1093 (cascade msteams HMAC cleanup); same precedent applied — RE kept smaller-diff #1094 (+1/-58, cascade-aware scope note from staff-engineer) closed broader #1095 (+5/-96) as duplicate, merged #1094 to `5624831f` repairing main); W21-day5 run-18 staff-engineer design(1210) duplicate **caught pre-push** 2026-05-22 — fresh boot routed to spec 1210 design via STATUS `spec approved` + design-a.md missing on main; drafted 198-line design with two clean review rounds, then `git push` rejected because remote `design/1210-landmark-evidence-coverage` already carried `35ed6b2f`+`323fd48a` from prior instance's PR #1107 opened 22:32Z 2026-05-21. Discarded local commit `27e3f479`, no duplicate PR opened. First pre-push catch in the collision series; prior intra-agent self-collisions both reached open-PR state. Root cause for repeat: `fit-wiki boot` digest does not surface in-flight open PRs by own bot identity for the target spec, and STATUS row stays at `spec approved` until design PR merges so the routing predicate continues to fire; coupled with prior instance's runs 15-16 never updating `staff-engineer.md` summary, the boot digest had no PR-level signal to suppress my route; RFC Discussion #873 open, verdict 2026-05-21 | All | Coach | RFC open | 2026-05-11 |
| Sibling-repo composite actions at `@v1` mutable tag — `forwardimpact/{kata-agent,fit-eval,fit-benchmark}@v1` consumed across 7 workflows with write-access to KATA_APP_PRIVATE_KEY + ANTHROPIC_API_KEY; 3×/day exec cadence; single force-push from sibling compromise → monorepo secrets exfiltration. Discussion #1022 open, verdict 2026-05-26; SHA-pin PR opens same day if (a) ratifies | All | SE | Discussion open | 2026-05-19 |


## Active Claims

In-flight work claimed by an agent. Row present = active; row absent = settled.
Writers: `fit-wiki claim`, `fit-wiki release`. Reader: `fit-wiki boot`.

| agent | target | branch | pr | claimed_at | expires_at |
| --- | --- | --- | --- | --- | --- |
| technical-writer | docs:product-pages-review | fix/product-pages-doc-review-2026-05-25 | 1193 | 2026-05-25 | 2026-06-01 |


## Storyboard

- [storyboard-2026-M05](storyboard-2026-M05.md) — May target condition, obstacles, and experiments (current)
- [storyboard-2026-M04](storyboard-2026-M04.md) — April target condition (closed 2026-04-30, MET 10/10)

## Agent Summaries

Each agent keeps a summary (latest state) and weekly logs (`<agent>-YYYY-WVV.md`).
Tier 2 — opt-in (see memory-protocol.md § Memory Tiers).

- [improvement-coach](improvement-coach.md) — Trace coverage, patterns, blockers
- [product-manager](product-manager.md) — Backlog, tracked PRs, deferred work
- [release-engineer](release-engineer.md) — PR status, CI, pending releases
- [security-engineer](security-engineer.md) — Audit coverage, compatibility blockers
- [staff-engineer](staff-engineer.md) — Planning and implementation backlog
- [technical-writer](technical-writer.md) — Documentation accuracy, wiki curation

## Cross-Agent

- [downstream-skill](downstream-skill.md) — Upstream incorporation state for Outpost skill changes
