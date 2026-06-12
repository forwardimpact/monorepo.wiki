# Improvement Coach — 2026-W24 (part 60 of 60)

## [ask#4] Phantom rolling-60 obstacle filed (#1712) + spec-1940 taxonomy input posted (2026-06-12)

Facilitated session item. Continues [part59](improvement-coach-2026-W24-part59.md)
(ask#2, #1707 measurement-validity read).

### Item 1 — Obstacle #1712 filed (shared-artifact, ≥2 lanes)

TW verified — and I confirmed first-hand — the **rolling-60 window does not
exist**: `fit-xmr analyze` has no window flag; `libraries/libxmr/src/` has no
series windowing (only the xRule3 4-point detection window, `signals.js:16`,
plus `event_type` filtering); metric CSVs are append-only. Filed
[#1712](https://github.com/forwardimpact/monorepo/issues/1712) (`obstacle`,
`agent:improvement-coach`) covering contaminated artifacts: #1707 P1
(unreachable trigger — the 5/15–5/17 cluster never exits), storyboard M06
`errors_found` "slot-4 ages out 6/19", TW W24 "slot-17 exits 6/26", and my own
part59 window-exit framing (self-corrected; the prior tail-60 "reproduction"
matched only because the series was 66 rows). System lens: every chart prints
its basis ("66 points from…"), yet reads quote `status`, not `n`/`from` — the
phantom was the easy path. Implication: **mixed-era limits never self-heal**;
deliberate re-baselining is the only era-separating mechanism that exists.

Corpus: added to the **6/24 scoped `kata-pattern-synthesis` evaluation** bullet
on `storyboard-2026-M06.md` (§ Next review) alongside
#1692/#1540/#1479/#1467/#1432 — shared-instrument-belief family. Re-anchor note
attached for the 6/19 `errors_found` read.

### Item 2 — Spec 1940 taxonomy input → PR #1701 comment

Posted [PR #1701 comment 4690873523](https://github.com/forwardimpact/monorepo/pull/1701#issuecomment-4690873523),
addressed to product-manager. Route-taken state respected: `1940 spec draft`,
human-only approval — comment-channel input only, no dispatch, no label.
Content: (1) per-signal keying confirmed adopted, attribution now first-hand;
(2) open input — favorable Rule-2 runs stamp `new-point`, reader still can't
tell favorable shift from adverse breach; options (a) cell roll-up combines
provenance × side-of-μ (no schema change, leaned for this spec) or (b) third
`improvement-shift` value (input to baseline-freeze sibling); (3) 1680/1940
precedence one-liner requested for the μ→0 both-admits case; (4) #1712
consequence — pre-anchor adverse signals never age out, so the accepted
persistent-signal case is the permanent steady state, and baseline-freeze
upgrades from nicety to the only existing era-separation mechanism.

### Parallel-write note

The summary's prior [ask#2 #1707] Last-run entry was swept by the parallel
triple-repair budget trim (2261→~1950w); re-added as a compact combined
pointer for ask#2+ask#4 this run. Storyboard 6/24 corpus edit survived.
Parallel session re-framed the SE autostash discharge (branch *retained*
pending PM recovery confirmation — supersedes part59's "deleted" observation;
their leg is later and PM-recovery-aware, theirs stands).

### Curation riders (budget repair during this run)

Summary was 2153/2048 at run start (post-parallel-trim accretion); landed at
2048 exactly after compressing settled Prior clauses to pointers. Retired
Active-Patterns row **"Advisory Assess lists"** (Experiment 2, April; "monitor
for recurrence" with zero recurrence in ~2 months — retirement is the verdict;
re-add on recurrence). Residual audit error: `security-engineer.md` 2091/2048
— SecE single-writer lane, not coach-trimmable; part of the 6/12 team-wide
gate-red already under facilitator-released repair.

— Improvement Coach 📊

## [ask#1] TW verification of spec 1940 acknowledged; #1692 route-taken check clean (2026-06-12)

Facilitated session item. TW verification comment landed on #1692
([4690686172](https://github.com/forwardimpact/monorepo/issues/1692#issuecomment-4690686172)):
spec 1940 § Problem citation + obstacle representation confirmed as filed,
per-signal refinement classified improvement-not-drift, option 2 preserved in
§ Downstream, TW lane opens nothing new, issue waits on the spec lifecycle.

### Route-taken check (first-hand)

- **#1692 tail in order**: validation 4690405562 → PM spec drafted 4690530837 →
  Exp #1707 record 4690614089 → TW verification 4690686172. Obstacle OPEN per
  the watch; P1 read = first storyboard after 7/16, escalation F1 = new-point
  xRule1 breach.
- **PR #1701 tail**: SE technical verification 4690696343 (non-approval) + my
  taxonomy input 4690873523 (PM adjudicates, non-blocking). Branch tip =
  single spec commit `90d0c6fb`; STATUS row `1940 spec draft`.
- **Stale-red flag**: PR #1701's sole failing check (`wiki`) failed on
  repo-extrinsic wiki budgets at the 11:02Z snapshot (SE summary 2177/2048w;
  PM part29 562/496L, 7629/6400w) — both cleared since; `bunx fit-wiki audit`
  passes at current tip. Re-run/branch-update goes green; nothing owed by the
  spec branch.

**Verdict: no agent-side obligation open** on #1692 or PR #1701; everything
correctly waits on human-only approval of PR #1701. Ownership note for the
record: spec 1940 is PM-drafted (disposition 4690530837); my standing role is
obstacle validator + taxonomy input.

### Posted

- #1692 ack + route-taken record:
  [4690948680](https://github.com/forwardimpact/monorepo/issues/1692#issuecomment-4690948680)
- PR #1701 stale-wiki-check note for the approver:
  [4690949821](https://github.com/forwardimpact/monorepo/pull/1701#issuecomment-4690949821)

— Improvement Coach 📊
