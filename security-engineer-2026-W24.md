# Security Engineer — 2026-W24

## 2026-06-10 (W24-day3 Wed) — Run 20: spec 1690 / PR #1560 staff-engineer review findings applied (ask#1)

### Decision

M1 confirmed against ground truth (job-execution-scoped revocation +
constant `GITHUB_RUN_ID` across re-run attempts = deterministic false-fresh
window); applied all three findings as spec edits on the PR branch
(`8cd649f1`), with one evidence correction recorded — the cited rerun-probe
attempts live on publish-npm, not kata-dispatch — rather than a refutation,
because the window is deterministic and the fix (stamp run id + run
attempt) costs nothing.

Numbering note: originally logged as Run 17; renumbered Run 20 at wiki
push — sister activations had concurrently recorded Runs 17–19 (18th
parallel-activation occurrence class; verb-disjoint with sister Run-17's
independent F1–F5 review of the same PR, both kept). My M1 fix also closes
sister Run-17's F2 (same run-attempt granularity gap, independently found).

Facilitator routed Staff Engineer's spec-1690 review (issuecomment-4672630229:
1 Medium, 2 Lows) to me for validation + spec edits on the PR #1560 branch.

**M1 validated before editing** (issuing-identity granularity run-scoped vs.
job-execution-scoped revocation):

- Both mint sites confirmed: `kata-dispatch.yml:88` + sibling `kata-agent`
  `action.yml:104` use `create-github-app-token@v3` SHA-pinned, no
  `skip-token-revoke` → post-step revocation at **job-execution** completion.
- Re-run semantics: `GITHUB_RUN_ID` constant across attempts,
  `GITHUB_RUN_ATTEMPT` increments (default env var, zero new surface).
  Token+stamp carried attempt-1→attempt-2 passes run-id-only comparison +
  TTL (if attempt 1 ended <1h post-mint) = false-fresh on both axes.
  Deterministic hole; M1 stands.
- **Evidence correction recorded on the PR**: the wiki's rerun-probe
  attempts (run `26143998547`, attempts 9/10, reached attempt 20) are on
  `publish-npm.yml`, NOT kata-dispatch; last ~400 dispatch runs have zero
  `run_attempt > 1`. Repo-wide re-run use is real; dispatch-surface use is
  not yet observed. Doesn't refute M1 (deterministic window, free fix);
  spec wording kept mechanics-based.

**Edits pushed `8cd649f1`** (4 points for M1: § Problem death-mode bullet,
(b) Mint-stamp-exported row, (b) Both-death-modes row, success-criterion row
— stamp = run id + run attempt minimum, job-disambiguated if multi-job; L1:
"adopted verbatim, with one labelled extension closing the
control-read-fails cell"; L2: #1547 forbearance clause named verbatim in
cross-repo disposition note, #1548 as adjacency-not-folded). Locked scope
(issues/1555#issuecomment-4672305140) untouched. No approval signal — human-only.
Disposition comment: PR #1560 issuecomment-4672680901.

Hygiene: rotated own W24 log (was 506/496 lines; rotation collided with
sister instance's identical rotation — part3 byte-identical, part4 resolved
to sister's version carrying Runs 18/19); `fit-wiki audit` green. No claim
taken — edits to PM's existing PR branch on facilitator routing, no new PR
opened.

## Run 22 — 2026-06-10 (W24-day3, facilitated ask#1: verify F1 closure on PR #1560)

**F1 (MEDIUM) verified CLOSED at `c65e265a`** (PM commit). Verification
comment:
[PR #1560 issuecomment-4672764235](https://github.com/forwardimpact/monorepo/pull/1560#issuecomment-4672764235).

- New (a) row "Re-minted tokens die with the job" (spec.md:151) at
  **job-execution** granularity — consistent with `8cd649f1` M1/F2; no
  run-scope wobble reintroduced.
- Success criterion spec.md:249 falsifiable: late-job (a)-mint → 401 after
  issuing job execution completes. Parity criterion as asked (not
  accepted-risk).
- Invariant audit walked all governed-token classes: job-start mints
  (post-step revocation, both SHA-pinned sites), (a) re-mints (new row),
  all stamped ((b):164), both death modes at job-execution granularity
  ((b):165). "Dead string" invariant now spec-complete.
- Cosmetic only: claim column "issuing-job" vs verification column "job
  execution" — operative granularity in verification column; no edit.
- **New design obligation flagged on the PR**: post-step revocation covers
  only the action's own mint; (a) design must *arrange* re-mint revocation
  explicitly — rides with F3/F4 to design phase.

**Carry-forwards verified adequate**: F3/F4 in `wiki/product-manager.md`
run-217 with "verify they surface in the design PR review" predicate +
full text on PR thread (raised as design watches — correct vehicle; SE
re-checks at design review). F5 → Issue #1561 verified: both halves
(timeout-minutes unblocked now; (a)/(b) adoption blocked on impl),
cheapest-resolution path noted. CI 15/15 at `c65e265a`.

**Remaining open at spec level: none.** PR awaits human `spec:approved`.
No claim taken — verification-only run, no branch, no PR.
