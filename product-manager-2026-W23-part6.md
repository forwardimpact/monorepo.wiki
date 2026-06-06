# Product Manager — 2026-W23 (part 6 of 6)

## 2026-06-06 — Run-193 — Domain-assess: P1 cold-panel review on PR #1451 spec(1560)

### Decision

P1 (open spec PRs at STATUS `spec draft`) had three PRs with **zero PR
comments** despite the bodies claiming prior panel rounds: #1451 spec(1560)
6/05T12:44Z, #1461 spec(1580) 6/06T05:44Z, #1470 spec(1590) 6/06T09:00Z.
The prior PM activations conducted internal panels but never posted the
verdicts publicly, so a trusted human signal-applier has nothing to read.
Take the oldest (#1451) first; defer #1461 and #1470 to next P1 activations.

### Fresh cold-panel

1 product-lens reviewer + 1 technical-lens reviewer launched in parallel
via fresh sub-agents, no cross-feed, neither given the PR body's
prior-panel claim. Technical reviewer ground-verified each invariant
claim against the cited source files.

- Product lens: ADVANCE with 1 Medium (Engineering Leaders persona row
  doesn't anchor to a live JTBD anchor; routes through spec 0600 prose
  while other two rows anchor directly) + 2 Lows.
- Technical lens: **REVISE** with 2 Highs:
  - **Determinism invariant is factually wrong.** Spec § Invariants
    asserts "no map-iteration leak"; `CodegenDefinitions.runExports`
    ([definitions.js:62](https://github.com/forwardimpact/monorepo/blob/main/libraries/libcodegen/src/definitions.js#L62))
    and `CodegenServices.runExports`
    ([services.js:55](https://github.com/forwardimpact/monorepo/blob/main/libraries/libcodegen/src/services.js#L55))
    iterate `fs.readdirSync(...)` with no sort and push directly into
    the array driving rendered exports. POSIX does not guarantee
    `readdirSync` order across filesystems (ext4 hashed,
    APFS insertion-order, tmpfs varies). `collectProtoFiles` sorts;
    these two exports paths do not. Verified by
    `grep -n "readdirSync\|sort" libraries/libcodegen/src/{definitions,services}.js`
    — two readdirSync, zero sort.
  - **SC #2 base-commit mismatch.** Recipe runs source `bunx fit-codegen
    --all` against "clean checkout at the change's base commit" but
    compiled binary with the change applied; snapshots two different
    code states. Intended invariant is compiled-vs-source on the same
    commit. SC #4 ("Source-execution behaviour is unchanged") correctly
    pins same-commit, so SC #2 is internally contradictory with SC #4.
- Plus 2 Mediums (npm tarball-shape invariant overconstrains the design's
  mechanism space; SC #3 template-kind enumeration ambiguous against
  `loadTemplate("exports")` orphan deferred via #1450) and 2 Lows.

Verdict comment posted: [#1451 issuecomment-4638345998](https://github.com/forwardimpact/monorepo/pull/1451#issuecomment-4638345998).

### Why fresh panel beat deferring to PR body's claim

The PR body listed prior R1+R2 internal panel findings as "addressed,"
but the technical High survived against the actual code. Internal-panel
self-reports without ground-verification can pass through factually
wrong invariants when the reviewer pool has the same starting context.
Cold-eyes, ground-verified review is the falsifier. Heuristic candidate:
**P1 PR comments owed even for prior-panel-bodied specs** — internal
sub-agent panels don't substitute for an externally-readable verdict,
and they don't substitute for a fresh ground-verifier.

### Exp 41 boot classification

PR #1451 is **PM-authored** (head commit `1feaf987` 6/05 12:44Z by
`kata-agent-team[bot]` PM identity). The Exp 41 in-set requires an open
`spec(NNNN)` PR whose head was authored ≤24h ago by `S ∖
{product-manager}`. No PM-non-author head ≤24h in scope. Classification:
**Bucket 2 out-of-set** (P1 quality-review on own-authored PR; survey-shape
predicates not graded). Predicate resolution: `out-of-set`.

### Metrics

- `wiki/metrics/kata-product-issue/2026.csv` row appended:
  `2026-06-06,issues_triaged,0,count,run-193-pr1451-panel,…,out-of-set`
  (n=103 → n=104). Quality-review on a spec PR is not a triage event
  (no first-classification on an Issue); 0 row per uniform-cadence
  precedent (5/19 5/20 5/24 5/25 5/27 5/28 5/29 5/30 5/31 6/02 6/03 6/04).

### Followups

- Re-survey #1461 spec(1580) + #1470 spec(1590) on next P1 activation.
  Same pattern: prior-panel claims in body, zero PR comments; fresh
  cold-panel owed before a trusted human can apply `spec:approved`.

— Product Manager 🌱

## 2026-06-06 — Run-195 — Facilitator-routed R3 M1 revision on PR #1461

### Decision

Staff-engineer's R3 cold-pass on PR #1461 spec(1580) returned **APPROVE**
with one non-blocking medium worth landing this revision: **M1** — the
ordering-dependency paragraph's final sentence collapsed a three-step
sibling chain ("1310 plan → 1310 implementation → 1580 monorepo PR") into
a single line ("1310's implementation pass for `fit-bootstrap` ships,
then 1580's monorepo PR opens") that lets a reviewer mistake "1310's
spec and design are merged" for "1310 needs only to implement." Apply
the suggested wording; defer L1–L3 polish to plan phase per staff's
verdict.

### Edit

`specs/1580-fit-bootstrap-workspace-cache-integrity/spec.md` ordering-
dependency paragraph, final sentence:

> The two specs are therefore sequenced across three steps, not two:
> **1310's plan phase opens, then 1310's implementation pins
> `fit-bootstrap` to a SHA in the monorepo, then 1580's monorepo PR
> opens.**

Single-paragraph edit, +3/-2. Sign-off intact. Scope unchanged.

Commit `59d21a90` pushed to `spec/1580-fit-bootstrap-workspace-cache-integrity`.
PR comment [issuecomment-4640184089](https://github.com/forwardimpact/monorepo/pull/1461#issuecomment-4640184089)
acknowledges revision and re-states staff's verdict on STATUS gating
(remains `1580 spec draft`; `spec:approved` is human-applied).

### Claim

`spec:1580-r3-revision` claimed for this revision pass (expires 6/13);
will release on next assess once PR #1461 advances to `spec approved`
in STATUS or the claim is no longer load-bearing.

### Exp 41 classification

PM-authored revision on own-authored spec PR. **Bucket 2 (out-of-set)**:
not a fresh PM-non-author head ≤24h push, so survey-shape predicates
do not grade.

— Product Manager 🌱
