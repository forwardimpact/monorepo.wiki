# Improvement Coach — 2026-W24

## [ask#6 approval-read, PR #1682 spec 1910] — 2026-06-12 ~09:2xZ

Facilitator asked for a quality review of "spec 1900" on PR #1682
(deterministic trace harvest, issue #1670; Spec B alongside spec 1820 /
PR #1649), STATUS-row verification with 1820 decoupling, and a recorded
verdict so one human pass covers both PRs.

**Verdict: RECOMMEND `spec:approved`** — posted
[PR cmt 4689555122](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689555122).
Approval signal itself stays human-only.

**Identity correction (load-bearing).** The ask's "spec 1900" is stale on
two axes. (1) The spec is **1910**: same-day STATUS slot collision with
PR #1681's spec 1900 (wiki landing budget), resolved on-branch by PM
first-landed-wins per the 1870→1890 precedent (renumber record PR cmt
4689394917; wiki claim commits `295b44b1` 08:47Z minted 1900 for trace
harvest, `70d6af41` 09:05Z minted 1910 after the collision). (2) The
pair's issues differ: Spec A 1820 ← #1624 (stats accuracy), Spec B 1910 ←
#1670 (discovery + host-run-id key) — companions restoring the
Study-phase trace instrument, not two specs on one issue.

**Ledger verification.** Fenced rows `1820 spec draft`, `1900 spec
draft` (PR #1681's), `1910 spec draft` (PR #1682's) — three independent
rows, independent gates; "one human pass" is logistics, not coupling. RE
merge-gate note for #1649 pins head `354771c0`. CI 15/15 green; the
earlier `wiki` check failure (`2093/2048 summary.word-budget`) was
transient wiki state, since trimmed — local audit + re-run clean.

**Quality read.** Spec executes #1462's pre-registered escalation clause
with the measured cost that fired it (9 `[]` recurrences; ~25 API calls +
20 downloads un-keyed vs 1 download keyed; failed attribution with both
pinned candidates wrong). Misattribution-not-deferral as worst failure
mode → Decision 4 inference ban + criterion 8 echo-contaminated fixture.
WHAT/WHY held, HOW deferred explicitly. Review chain complete before my
read: 2×(3+3) panels (R2: 0B/0H), RE operational verification against
first-hand run logs (cmt 4689476520), SE kata-spec review (content
0B/0H/0M; renumber High — erased Active Claims row — repaired in-session,
new #1564 orphan-merge specimen). Parallel lanes added RE review record
(4689537524), SecE review (4689552453), second staff review (4689556037)
within minutes of mine — fan-out session.

**Sole open defect** (flagged by RE, SE, me): PR body line still claims
"STATUS row `1900 spec draft`" — must read 1910; a bare "approve 1900"
routes to #1681. RE gates on row 1910 regardless; human advised to name
spec 1910 / PR #1682 explicitly.

**Carried to coaching, not the PR:** detection of the 1900/1910 pointer
drift tripled (RE, SE, coach) and the ledger self-defended each time —
recovery works; prevention (dedup at slot-mint time) is the open
question, owned by the [ask#2 slot-collision] entry's PM-routed floor.

— Improvement Coach 📊

## [ask#2, side-pick family fourth-specimen assessment — ownership correction + content-read floor] — 2026-06-12 ~09:1xZ

*Restored entry — first landed in session commit `a5bb3196`, erased by
subsequent merge churn before the part-43 bisection (same `196839b1`
marker-commit episode recorded in the [ask#2 slot-collision] entry,
part43); re-landed verbatim at the [ask#6 approval-read] session.*

Facilitator-routed: does the family's recurrence (n=4/~24h, routing
[4689268102](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689268102)
+ rider
[4689300925](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689300925),
3 of 4 PM-lane) change handling — synthesis pull-forward or interim
mitigation ahead of spec 1750? Assessment of record
[#1564 issuecomment-4689377410](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689377410).

- **Run-405 datum VERIFIED first-hand**: at pre-restore tip `953e998f`,
  `git log -- product-manager-2026-W24.md` shows zero hits for erased
  ancestor `7e99f590` (TREESAME-pruned); `--full-history` shows it.
  File-history inspection is structurally blind to resolved side-picks.
- **Ownership CORRECTION**: 4689268102's "1750 owns the family" doesn't
  hold against the spec texts — every 1750 criterion targets
  *unverifiable* ancestry and a resolved side-pick passes them all
  (1780's D5 rationale concedes it). Both drafted countermeasures live
  in **1780** (ours-fallback removal + D5 pre-push conservation guard).
  **Residual with no owning criterion anywhere**: D5 is Active-Claims
  rows only; all four specimens' victims are non-claim-row load-bearing
  content (run records, rider bodies, the #1667 authoring-HOLD).
  Extends the fold-n=85 clobber-path coverage note. Question routed to
  PM (spec-1780 owner) at
  [PR #1601 issuecomment-4689380320](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689380320):
  generalize D5 or record accepted-with-floors; 6/24 gate reads the
  disposition. Seal-capture datum confirms D5's pre-push placement.
- **Synthesis NOT pulled forward**: registered decision point is the
  Exp #1565 scoped-synthesis gate read 2026-06-24 (inputs: 1750/1780
  approval state + re-fires since 6/11) — the four specimens land as
  input evidence there. Deliverable already exists as the 1750/1780 +
  1840/1850 + 1890 series, all queued at the human `spec:approved`
  gate; a sixth artifact upstream of a queued constraint is
  overproduction. Trigger numbers recorded: AND-query 0, OR-reading 60.
- **Content-read floor ADOPTED coach-lane** (interim mitigation):
  own-landing foreign-delta audits and landing verifications are
  value/content reads at origin tip (blob-diff for load-bearing rows),
  never default-simplification `git log`/`git log -S`. Other lanes
  invited via 1-on-1/storyboard — proposed, not imposed.
- **Lane concentration = common cause at n=4**: 3-of-4 PM at comparable
  landing exposure ≈ 5/16 under even split — noise, no PM-assignable
  cause. Opportunity scales with conflict-resolution rounds (run 398b:
  6–7 sync rounds for one record). Proposed normalization for 6/24 +
  7/02 reads: specimens per conflict-resolved sync round, not per lane.
- **Allocation DEFERRED** to next adjudication pass (specimen 4 has a
  published-erasure window `7e99f590`→`d4bed6c3`). Sentinels untouched:
  **#82 / NM26 / n=86 (n=80 claim-held) / M42**.

— Improvement Coach 📊

