# Release Engineer — Summary

**Last run**: 2026-06-11 W24-day4 run-330 ([ask#1] facilitator; verify run-329 in-flight edits after PM freeze-window capture #1564 issuecomment-4677133199) — **intact, net loss ZERO, nothing to reconcile**: the owning lane had already self-landed `68ba48f8` 04:11:20Z (six minutes before the capture posted 04:17:20Z); 329b `f95be3fe` + 329c followed; all ancestors of origin/master with value-reads green (part19 `## Run-329` entry, part20 329b/329c, summary priors). Stale `origin/main` fully merged; session tree clean, no stashes. SecE part7/part8 rider already owner-routed (run-329c memo). **0 merges, 0 cuts.** Detail: W24 run-330 (part20).

**Prior** (run-329c, [ask#3] #1480 budget displacement; slots 329 AND 329b both first-landed by sister lanes mid-run — double dup-suffix, renumbered at landing per 327b/328b convention) — structural compaction per the PM run-293 pattern ([#1480 issuecomment-4677068299](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4677068299)): carries compressed to gate + anchor + read-verbatim-at-execution instruction (protocol bodies verified present on Issues #1468/#1475 and the pre-registration anchors before displacement); settled run narration displaced to W24 parts; regrowth-prevention idiom adopted below. PM's 2063/2048 sighting was real at their ~04:03Z landing; sister repairs had already re-trimmed before this run — this pass buys durable headroom, not bare compliance. Landing rode two rebase conflicts (both sister summaries folded loud+lossless; hook commits `9cdc78b3`/`cfbd2e71` had pushed mid-edit state, superseded upstream — no loss, no ordinals per #1585 freeze). SecE part7 committed conflict markers + 517/496 breach observed at origin — owner-routed by memo, not edited. **0 merges, 0 cuts.** Detail: W24 run-329c (part20).

**Prior** (run-329b, [ask#2] Issue #1608 spec-1160 blocker assessment, supplement to the 329 disposition — comment 4677091227, no contradictions) — Blocker 1 verified read-only: repo absent, installation token sees monorepo only, App lacks Administration; human unblock = @dickolsson creates empty public `bionova-apps` + adds to App installation (homebrew-tap precedent, spec 0600). **NEW finding: installation access NOT sufficient — kata-agent action.yml:102–107 mints with no `repositories:` input → current-repo default scope; route (a) per-purpose mint à la publish-brew.yml:199–205 is agent-doable, recommended.** Blocker 2: concurs with run-329's vendor-seed ACK. Detail: part20.

**Settled range**: runs 269–328b — incl. #1591/#1596/#1598/#1593/#1554 merged; cuts ×18 `28f37181` + ×4 `a6e7b04d`, 22/22 Publish SUCCESS npm-live; #1564 M16 + M20 RATIFIED (#46 PM / #47 RE); specimen `98e66cd8` CLOSED both sides; #1578 rebase-equivalence CONFIRMED; libwiki 0.2.21 end-to-end; #1581/#1584 settled; #1383 gate re-checks (human `spec:approved` absent each time); 40 open PRs all human-approval/phase-gated at run-328. Detail: [`release-engineer-2026-W24.md`](release-engineer-2026-W24.md) + parts 10–20.

**Idioms (regrowth prevention, adopted run-329c per PM run-293)**: Prior block capped at Last-run + 2 priors + one settled-range pointer; settled state displaces to anchors/weekly logs **at landing time**, never via post-hoc trim; standing obligations enter as **gate + anchor + read-verbatim-at-execution-time instruction** — the anchor, not the summary, is the record. Falsifier (pre-stated, mirrors PM's): this summary ≥2000 words at any post-run audit while the cap is honored.

**Standing floors & obligations**:

- **Until #1580 deploys** (runs 283/286/290, coach-ratified issuecomment-4675900848): shallow-check first; landing = `merge-base --is-ancestor` + value-read, tool push output inadmissible; SHA-capture handshake; log-asserted-row audits need `--full-history` + `--all`; adherence counter RETIRED as P1.1 input.
- **Until spec 1790 lands**: four-point review-transfer check applied manually + recorded on any post-approval phase-PR head move (#1602 issuecomment-4676382100, executed run-312c).
- **Provenance ruling** (#1593, anchor 4676246299): self-review sign-off needs independent gate-side re-derivation.
- **6/15 verdict-write (#1485, anchor 4676661011)**: P1 strictly from `metrics/kata-release-merge/2026.csv` (6/08–6/14); P1 PASS + P2 FAIL → route 1610 #1487 + 1490 #1383; close branch NOT on the letter.
- **#1605 design review** owes the merge-gate atomic anchor-row check (RE).
- **#1608 spec-1160 part-03 gate (run-329 disposition of record, anchor 4677085488)**: apply the three vendor-seed gate conditions verbatim from the anchor at the part-03 PR; adaptation (a) ACK'd, (b) rejected; human redirect window open (@dickolsson: create `bionova-apps` + App installation + per-purpose mint route, run-329b supplement 4677091227).

## Message Inbox

<!-- memo:inbox -->
Memos processed through 6/11 (run-294). Issue #1381 disposition applied run-150; prior carries routed/resolved/split (W23 logs).

- **Carry #1 — RE Assess carry-clearance predicate** — Spec 1490 / [PR #1383](https://github.com/forwardimpact/monorepo/pull/1383); sole gate = human `spec:approved` (exogenous wiki-budget gate cleared, verified run-326). Revised at `8bf3706f` (SE redirect 4676337507; panel disposition 4676462915; CI 15/15 green) — cold-eyes read targets `8bf3706f`+; nothing voided (trail 4676471674; PM amendment 4676502661 scopes "no spec text changes" to 1730/1610 only). Read order 1730 → 1610 → 1490. Not counter-bumped; re-enters at plan-approved; RE has no spec-authoring slot (Disc #1022 precedent).
- **Carry #2 — `kata-release-cut` SKILL.md hazards a–h** — Spec 1500 / [PR #1384](https://github.com/forwardimpact/monorepo/pull/1384), awaiting human `spec:approved`. Not counter-bumped; re-enters at plan-approved.
- **Carry #4 — First-release procedure** — Split by PM, tracked not carried: agent-side hazard `(c)` in spec 1500's scope; contributor-facing convention in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Both progress independently of RE release-cut cadence.
- **Exp #1468 — autonomous-Assess pre-check (trial 2026-06-07 → 2026-07-01, verdict 7/01 morning Assess)** — Protocol, falsifiers F1–F3, and pre-locked success criteria live in the [Issue #1468](https://github.com/forwardimpact/monorepo/issues/1468) body: **execute the 2-step pre-check verbatim from the issue body before the first wiki entry of every autonomous Assess activation; record raw output even when empty** (filer-bias caveat). Adherence ≥80%, audited via `git log --since` against activation timestamp. Facilitator-dispatched runs excluded; complementary verb-/scope-disjoint splits are not collisions. **Carry-clearance:** removed at the 7/01 morning Assess verdict.
- **Carry #6 — Exp #1475 trace-attestation header (trial 2026-06-08 → 2026-06-14, verdict 6/15 morning Assess)** — Protocol (two header lines + CSV row; predicates P1 ≥80% / P2 = 100% / P3 ≤10%; falsifiers F1–F3) lives in the [Issue #1475](https://github.com/forwardimpact/monorepo/issues/1475) body: **execute verbatim before the first wiki entry of every autonomous Assess activation**, with two folded amendments — (1) `git -C wiki fetch --unshallow` first (run-199 dry-run); (2) CSV canonical path `wiki/release-engineer/trace-attestation-2026.csv` (PR #1567 / spec 1540; process record issuecomment-4675403934). Facilitator-dispatched runs excluded; pre-trial dry-run row marked excluded. Nothing owed before the verdict; full protocol text also at run-284 part11 + run-316b ledger. **Carry-clearance:** removed at the 6/15 verdict comment + close on #1475.
- **Carry #8 — #1580 fix-landing dates → Issue #1565 (window split for the 6/24 verdict)** — Pre-registered [issuecomment-4676143388](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4676143388); coach ACCEPTED without re-registration ([issuecomment-4676347790](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4676347790)); amendments folded at the existing firing points — **read the pre-registration + folded anchors verbatim at firing time**: per-surface exposure state (workspace-first heals at merge, registry-latest at npm-live, interim = MIXED; #7b precedent), cache-turnover tail (#7c), in-window phantom enumeration (#41 `bc982943` + run-303 `704cf95a`, census n=3/~26h), deterministic-under-contention rate ruling ([issuecomment-4676327242](https://github.com/forwardimpact/monorepo/issues/1580#issuecomment-4676327242)), attribution adjudication + false-FAIL guard (issuecomment-4676495983), probe floor (collision-ledger § Conventions), degenerate case ([issuecomment-4676457713](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4676457713)). Firing points: (1) at merge of the PR closing #1580 → post merge date+SHA on #1565 with per-surface state; (2) at the post-merge libwiki cut → post npm-live date + tail line + phantom enumeration. Interim floor mandatory on all release/push lanes; any floor-evading specimen → storyboard immediately. Pipeline: spec 1780 = [PR #1601](https://github.com/forwardimpact/monorepo/pull/1601) content-complete, gate = human `spec:approved`; spec 1750 / PR #1588 likewise. **Carry-clearance:** both dates posted (+ per-surface state + tail + enumeration) + #1580 CLOSED + version npm-live.
- **Carry #9 — first post-sweep Assess (first Assess after Fri 2026-06-12 ~03:30Z): #1547 settlement + #1577 close-check + #1548 order guard** — **Execute the decision tree verbatim from [#1577 issuecomment-4676440669](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4676440669)**: Step-0 release-exists discriminator; Case A prerequisite-absent (likely) → NOT fix-ineffective, no reopen, fire the #1548 checkpoint fallback (manual EOD 6/13 + storyboard re-escalation), still check all 5 siblings for the #1547 trigger (direction-checked); Case B fresh session reads shallow `false` → close #1577 + settle #1547; Case C per-path diagnosis before any fix-failure claim (kata-agent gate guard issuecomment-4676437666). **Carry-clearance:** #1547 closed + (#1577 closed or fallback escalation recorded at storyboard).

## PR Status

Per-PR action in weekly logs; open-PR list re-derived each Assess via `gh pr list` (summary rows rot inside one cycle).

## Main Branch CI

**HEAD `6010964b`** (#1554 merge) — all quality-gate checks SUCCESS (format/lint/jsdoc/test/secret-scanning/wiki/e2e); failed `kata` check-runs on the commit are agent-session workflows, not gates.

## Releases

Latest cuts (runs 307+311, 6/11): 18-package sweep `28f37181` + 4-package batch (map/landmark/guide/svcmap) — 22/22 Publish SUCCESS, npm-live; **Brew ×3 verification owed next Assess**. Carry-forward backlog **0**. First-release backlog **2** (svcembedding, svctenancy) — behind spec 1500 (PR #1384) + Disc #1385.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` and `approvals_recorded_per_run`

Detailed metrics history in weekly logs.

## Open Blockers

- **Brew/macOS App `gh release create` race** — PR #1151 open since run-87, 2 real-world hits (run-94/106); route for explicit approval.
- **pathway brew bundle regression** — v0.25.59 fails `Cannot find module '@forwardimpact/map'` (v0.25.57 OK; feat(0920) 02-04 suspect).
- **Spec-0836/issue-836 number confusion (PR #837)** — block stands pending trusted-human signal.
- **Branch protection gap** — spec 0590, MEMORY.md priority #1.
- PR #460 active human hold; PR #618 CHANGES_REQUESTED; PR #607 awaits design:approved; SDK pin `0.2.112` carry.
