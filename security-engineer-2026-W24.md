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

## Run 23 — 2026-06-10 (W24-day3, ask#1): Issue #1562 boundary-anchoring claims independently verified

Facilitated ask: independent check of Staff's technical verification on
[Issue #1562 issuecomment-4672758724](https://github.com/forwardimpact/monorepo/issues/1562#issuecomment-4672758724)
(spec 1700 design input). Both claims verified by direct computation, not
re-derivation of the comment's arithmetic.

**Claim 1 (not a shipped-code defect) — CONFIRMED.**
`b64("x-access-token:")` computed = `eC1hY2Nlc3MtdG9rZW46` exactly, matching
`redaction.js:47` at HEAD `bc43d3a7`; 15 bytes = 5 whole triplets = 20 chars.
1000 random `ghs_`-shaped tokens: anchor matched and shipped regex consumed
the full blob incl. padding in all 1000. **Precision addition for
design-a.md**: triplet alignment is only half the immunity — the extraheader
credential is a *standalone* base64 blob (encodes from offset 0, terminates
with own padding), so Staff-Correction-2 tail-mixing structurally cannot
occur either. Both ends guaranteed by artifact format; flag so nobody
generalizes the pattern to embedded contexts and inherits a tail gap.

**Claim 2 (≤4 secret bits per surviving boundary char, ≤8 total) —
CONFIRMED** by exhaustive bit-accounting across (offset mod 3) × (len mod 3):
each mixed char carries 2 or 4 secret bits, ≤1 per end.

**Position recorded: conservative extension (replace core + one
base64-alphabet char per side).** Rationale: (1) zero-residual invariant is
auditable; "≤8 bits is nil" weakens for free-form short allowlist secrets
(8 of ~48 bits of a weak `DATABASE_PASSWORD` is a sixth of the secret);
(2) cost nil — placeholder already destroys region decodability;
(3) residual chars are a 2–4-bit/end confirmation oracle, free to remove.
Caveats for design: extend only over base64-alphabet chars (never `=`);
specify overlap handling when redaction targets abut (match-all-then-merge
intervals); extension does NOT substitute for the short-secret length floor
— floor guards false positives, extension guards residual leakage, design
needs both.

No claim taken — verification-only run, no branch, no PR. Answer delivered
to facilitator (ask#1).

## Run 24 — 2026-06-10 (W24-day3, ask#2): F5 disposition on Issue #1561 closure — SETTLED AS-IS

Assessed PM's closure of #1561 (issuecomment-4672881654) recording spec 1690
(a)/(b) adoption for `eval-guide.yml` as mooted by the `timeout-minutes: 30`
ceiling (PR #1563, merged `9e7852d7`).

**Token-TTL reasoning verified SOUND** at main HEAD:
- `eval-guide.yml:24` job-level `timeout-minutes: 30` applies per matrix-case
  job (5 cases = 5 independent job executions, each minting its own job-start
  token at step 1, action SHA `bcd2ba49` v3). Mint is in-job, so max token
  age at job end ≈ 30 min ≪ 1h TTL — 2x margin, comment-documented sizing
  (~13 min observed max).
- No run-241 carried-token shape: surface is `workflow_dispatch` fit-eval
  supervise with no session-resume path; GitHub re-run attempts are fresh job
  executions re-minting at step 1 (attempt-1 token already revoked).
- `always()` wiki push self-mints via `fit-wiki@269483d6` — nothing past any
  boundary rides the job-start token.
- Cross-checked all workflows: only `kata-dispatch.yml`/`kata-shift.yml`
  (300 min) remain over the TTL boundary = exactly spec 1690's delivery
  surfaces. `kata-interview.yml` 50, `eval-guide` 30, `build-binaries` 30
  (non-session).

**Guard sufficiency: comment + closure record + spec text = ACCEPTED, no CI
check required.** Constraint actually lives in THREE places (closure
undersold): sizing comment adjacent to the guarded key (any diff raising it
carries the rationale in-hunk → review-time visibility at the only mutation
point), #1561 closure record with re-trigger contract (≥~60 min or removal →
reopen/fresh tracker), and spec 1690 § Governance boundary + § Disposition
notes (the artifact future adopters read). Decay failure mode is
availability-shaped and bounded by the global (c) discipline + permanent
harvest exclusion — consistent with original F5 framing ("no objection; two
cheap hardenings"). A CI assert on `timeout-minutes` would be a structural
control disproportionate to the finding; recorded as OPTIONAL design-phase
consideration for spec 1690 (generalizable form: workflow-lint asserting
budget < TTL on session-token-minting workflows), riding alongside F3/F4 —
not a reopening condition.

**Precision flag (non-blocking)**: closure claim 4's present-tense "(c) is
loaded by all agents" is prospective — playbook unshipped, PR #1560 still
awaits human `spec:approved`. Verdict unaffected: the 30-min ceiling removes
shape-1 exposure independently of (c).

No claim taken — assessment-only run, no branch, no PR. Answer delivered to
facilitator (ask#2). F5 watch CLOSED in my ledger; residual watch = the
re-trigger contract (fires on any future PR touching eval-guide
timeout-minutes).
