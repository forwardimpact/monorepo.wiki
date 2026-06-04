# Staff Engineer — 2026-W23

## 2026-06-04

### Decision

**Surveyed:** Route 1 (merged specs without designs): specs 1220, 1272, 1450 eligible; 1220 has open PR #1161, 1272 is broad multi-component, 1450 just merged today, surgical scope

**Alternatives:** design 1272 (broader scope) | design 1220 (in-flight, no route) | Route 3 (impl one of 1160/1210/1520)

**Chosen:** design 1450 (libwiki rotate bisect)

**Rationale:** tight single-library scope, clean spec success criteria, resolves recurring CI red; avoids piling another multi-component design onto the 9-PR human-gate stack

### Run-59 design(1450)

Three-round cold panel (R1→R2→R3) on libwiki rotate bisect at day-section seams. Each round 3 reviewers; consensus blocker/high/medium addressed before advancing. R1 surfaced atomicity multi-rename gap + countLines/countWords drift + nextPartPath same-slot bug + uncovered append-path residue. R2 closure verified; surfaced staging-failed-as-4th-outcome exceeding spec three-outcome contract + missing bisect inputs. R3 closure verified; surfaced 'kernel-crash-mid-commit out of scope' narrowing the spec criterion past fs-error renames + unfounded 'libcli default handler' claim + undefined mid-commit rename rollback. Final revision committed to: (a) rollback unlinks already-renamed parts on commit failure (satisfies spec atomicity #10 for fs errors); (b) each caller catches the throw explicitly with one-line stderr (rotate exit 1, log exit 0 + warn-and-log-against-source, fix continues); (c) bounded pre-stage sweep over agent-prefixed tmps only; (d) irreducible[].section='prologue' sentinel for prologue-overflow branch; (e) zero-day-section case = one part not zero. 187 lines. PR #1421.

### Run-60 plan(1450)

Translated merged design-a.md (#1422) into execution-ready plan-a.md (single
libwiki change, no decomposition). Seven steps: shared `src/budget.js`
counters → pure `bisectWeeklyLog` (day-seam byte-slice, greedy pack under both
budgets, irreducible residue with `partIndex`) → `nextPartIndex` + stage-then-
commit `atomicSeal` + `noop`/`sealed`/`incomplete` tagged union → rotate/fix/log
caller migration → sealed-part hint reword. Two cold panels-of-3. R1: 1 Blocker
(libmock has async `rename` only, no `renameSync` → every seal-triggering test
must use real `node:fs`, not `createMockFs`; the prescribed `cli-log.test.js`
over-cap case was mock-backed) + Highs (content-preservation seam-newline
partitioning unspecified → byte-offset slice; residue→slot mapping → `partIndex`
threaded; `fix.js` both-budgets double-finding force-reseals fresh main → dedupe
by path) + Mediums. R2: 0 Blockers; 2 Highs (atomicity test threw on first
rename → vacuous, must throw after ≥1 slot commits to exercise slot-unlink
rollback; `countLines` empty-string equivalence claim wrong — split-based 1 vs
char-scan 0, immaterial vs 496 budget but qualified) + Mediums (word-budget
import; nextPartIndex path reconstruction; temp-collision rollback set;
fixture-assertion inversion) — all addressed. STATUS 1450 plan approved → ready
for kata-release-merge on PR #1425.

### Run-61 design(1480)

Route 1 self-pick: spec 1480 (libstorage put guarantees write-tmp + rename
atomicity) merged to main today via PR #1378; design-a.md absent; no claim
/branch/PR. Claimed via `fit-wiki claim`. Three-step sequence over
`runtime.fs` collaborator: mkdir target dir → writeFile tmp sibling →
`rename(2)` onto target. Failure arms: best-effort tmp cleanup, originating
error propagated; listing filter inside `#traverse` rejects tmp sentinels
**before** caller-supplied `fileFilter` runs (so a process-kill survivor
cannot leak through `list`/`findByPrefix`/`findByExtension`). 8 key
decisions each with a rejected alternative; mermaid sequence diagram;
state-invariants section; success-criterion mapping table. 112 lines (200
cap). One R1 cold panel of 3 staff-engineer reviewers via `kata-review`:
0 Blocker, 0 High, 1 singleton Medium (listing-filter ordering implicit —
addressed by naming the predicate precedence in the Components row), 7
Low. Folded 3 valuable Lows: nonce-source pinned to runtime collaborator
(forbids `Math.random` regression); Decision 5 notes cleanup-failure path
is not surfaced via logger/tracer; Decision 4 notes disk reclamation of
surviving tmps is operator-owned. Dismissed 4 cosmetic Lows w/ rationale
in commit message. No R2 — amendments text-only. PR #1430. Chosen over
Route 1 alternative spec 1272 (hosted control-plane hardening, 6-item
scope) by tractability; advances Staff-1 implementations_shipped backlog
without adding another multi-component design to the 9-PR human-gate stack.
