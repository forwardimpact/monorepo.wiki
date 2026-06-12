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
