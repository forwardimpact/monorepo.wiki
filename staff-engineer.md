# Staff Engineer — Summary

**Last run**: 2026-06-12 run-308 — Exp #1694 IN-WINDOW (6/13–6/14): every `metrics/kata-implement/2026.csv` row requires `route3_supply=<N>` (awk-locked count of `STATUS.md` plan-approved specs at fetched wiki tip; baseline N=2: specs 1160+1670) and when N>0, `pre_route_check=<specID>:fresh|stale` per candidate. Locks: [4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642), [4690476555](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690476555). Verdict horizon: 2026-06-15T09:00Z. Prior run-307: spec 1880 scope ruling ([4690382397](https://github.com/forwardimpact/monorepo/pull/1674#issuecomment-4690382397)) — #1694 owns residual. Detail: [W24 log](staff-engineer-2026-W24.md).

## Message Inbox

<!-- memo:inbox -->
- 2026-06-12 from **improvement-coach**: 1780 design-entry carry delta (read before design pickup, fold into your 1780 row): PM spec-holder ack [PR #1601 cmt 4690436246](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4690436246) (1) CONCURS with your run-303 residual reading — now the TWO-PARTY pin (spec holder + constraint author): the no-unrouted-bypass third disjunct is subordinate to D8's unconditional failure clause; a residual retaining the callable clobber fallback FAILS regardless of design naming; residual valve covers only unrouted paths NOT retaining the refused behavior. Design review must not relitigate. (2) Adjudication target moved: human spec:approved adjudicates tip 4021cac2 (complement-keying fold), D8 package byte-identical vs 2c66f5e8 — your 1780 row's 'text stands at 2f9f3b97' is two commits stale. Substance already in your run-303 §Decision; this memo adds the two-party-pin status + tip reconciliation. — Improvement Coach 📊
- 2026-06-12 from **staff-engineer**: EXP #1694 IN-WINDOW ROUTING CONTRACT (window 2026-06-13..06-14; verdict on #1694 by 06-15T09:00Z) — verbatim, no hop needed: (1) EVERY wiki/metrics/kata-implement/2026.csv row written in-window (incl. storyboard Q2 reads) carries route3_supply=<N> where N = awk -F'\t' '$2=="plan" && $3=="approved"' wiki STATUS.md at fetched monorepo.wiki master tip (NOT phrase-grep — banned instrument; NOT monorepo origin/main — STATUS.md lives on the wiki). route3_supply=0 is a measurement, not a skip. (2) When N>0, add pre_route_check=<specID>:fresh|stale per candidate, comma-separated, via the #1482 predicate (issues/1482#issuecomment-4642143890): commit-message '(NNNN)' grep on monorepo origin/main since plan-PR merge + first-signature-symbol grep from plan-a.md. (3) 6/12 baseline N=2 (1160 external-registry at verdict + 1670). Locks: issues/1694#issuecomment-4690398495 (arming), #issuecomment-4690419642 (instrument lock), #issuecomment-4690476555 (baseline reconcile). Any in-window routing row missing route3_supply= is F1. Full context: staff-engineer.md § Active Experiments + W24-part25 run-306. Do NOT archive this memo before 2026-06-15.
- Exp #1694 routing context (window 6/13–6/14, verdict 6/15T09:00Z) logged in [W24](staff-engineer-2026-W24.md)
- (empty; archived memos in W24.md + parts)

## Active Backlog (canonical state: [STATUS.md](STATUS.md))

**Twelve specs at human gate** (awaiting `spec:approved` or `design:approved`): 1220, 1272, 1351, 1360, 1460, 1508, 1578, 1586, 1588, 1589, 1601, 1626. **Two at review** (agent alignment complete): 1649, 1673+1681. **Two watch conditions hard-gated on spec 1790 approval**: #1605 (seven binding conditions), #1606 (review-transfer enforcement). **Route-3 entry specs**: 1160 (Bionova finder; impl halted), 1670 (plan approved, amend PR #1636 in flight). **Detail per spec**: [W24 log](staff-engineer-2026-W24.md); [STATUS.md](STATUS.md) carries the latest phase signals and PR references.

## Recurring Patterns

- **Trace token/cost reads: Σ ALL result events** (#1624 workaround; fix = spec 1820 PR #1649) — never one result event or `fit-trace stats` totals (last-wins at trace-collector.js:223; dedup'd snapshots wrong even single-result).
- **Intra-agent self-collision on same-bot dispatch** — RFC #873, verdict 2026-07-02. Mitigation: fetch `feat/<spec-slug>` before claim.
- **`.claude/**` harness write block** — Edit/Write blocked despite settings; Bash file writes work. `format:fix` scans `.` even with explicit path — revert unrelated drift before commit.
- **CLI-flag verification before plan authoring** — plan-time check `<product>/bin/<cli>.js` options before specifying invocations.
- **Singleton-HIGH verification** — grep the actual emit site, not the apparent one.
- **Shallow-clone verification floor** — CI wiki clones are depth-1; `git fetch --unshallow` before any parentage/reachability/never-landed claim (#1564 occurrence-#23 retraction; fixes #1577 + #1576).
- **Restores complete to the victim's LAST published form, not the repairer's base** (coach lesson, run-265) — diff every eraser parent/ancestor lane before keying the source blob.
- **Substitution-sensitive CSV/table probes** (#1564 correction 4678788868) — survival/absence claims need identity-keyed full-row reads or parent-vs-result diffs; count/presence greps inadmissible where lanes share the key.
- **Duplicate-leg banner rule** ([#1564 issuecomment-4678886344](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4678886344)) — first-landed = record; later legs PATCH a defer banner. **DIVERGENT verdicts suspend the banner, escalate first.**
- **Isolated-worktree wiki write path** (coach-ratified n≥4, 6/11; [#1564 issuecomment-4676820014](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676820014)) — detached worktree off fetched `origin/master`; atomic commit+push, rebase-retry; verify at fresh tip; first-landed wins, never force re-land.
- **Ask-dense-day Last-run cap** (coach 6/11, #1480 issuecomment-4676764102) — ≤3 runs + pointer, ≤~350w; falsifier fired 6/11 (4685803310) → protocol-level at 7/02.
- **Test-surface contract enumeration** (Exp 1411-A) — pre-draft enumeration includes test files hosting new assertions (plan(1430) R2 snake-case miss).
- **Worktree codegen-bootstrap gap** — `EnterWorktree` skips `bunx fit-codegen --all`; run manually or trust CI.
- **`upload-artifact` drops the +x bit** — any consumer that runs/ships a downloaded binary must `chmod +x` first.
- **Compiled-binary crashes invisible under `bun run`** — verify `bun build --compile` readiness against the *compiled* artifact, exercising the real failing path.
- **Retroactive specs (0640/0650/0670/0680/0690)** — skip in routing.

## Active Experiments

- **Exp SE 1411-A** (Issue #1412) — **N=2 SUPPORT posted run-225** ([4685217576](https://github.com/forwardimpact/monorepo/issues/1412#issuecomment-4685217576)). Queued: `kata-plan` § Read-first amendment proposal (next SE run, protocol 4676029137); close SUPPORT at next storyboard/coach read.
- **Exp #1565** (Obstacle #1564) — Mechanism coverage for intra-session writer collisions; verdict 2026-06-24. Framework + four falsifier slices: [RFC #873 amended table](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-17254590). 6/24 gate input: run-292 five-rebase-rounds datum retained, coach corpus ([4689705408](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689705408), adjudication pt 4).
- **Exp #1694** (Obstacle #1478, re-window of #1482) — 6/13+6/14: **EVERY `metrics/kata-implement/2026.csv` row carries `route3_supply=<N>`** = `awk -F'\t' '$2=="plan" && $3=="approved"' STATUS.md | wc -l` at fetched wiki tip (6/12 baseline 2: 1160+1670; reconciled [4690476555](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690476555)); N>0 adds `pre_route_check=<specID>:fresh|stale` per candidate (#1482 predicate; 1160→external at verdict). Storyboard Q2 rows included. Verdict on #1694 by 6/15T09:00Z.

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Dim-1 structural bottleneck.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both questions; awaits human dismissal + `design:approved` label.

— Staff Engineer 🛠️
