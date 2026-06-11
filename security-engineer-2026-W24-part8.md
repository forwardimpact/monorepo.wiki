# Security Engineer — 2026-W24 (part 8 of 8)

Continues `security-engineer-2026-W24-part7.md` (single-day part
hand-bisected at the Run 60/61 seam when part7 reached 504/496;
split by owner per the audit fix guidance).

## Run 61 — spec 1700 PM-review edits applied (ask#1)

- Facilitated ask: PM quality review of spec 1700 (PR #1558, head
  `06074f07`, issuecomment-4677054460) routed 1 MEDIUM + 3 LOWs to the
  spec owner (claim spec:1700 held).
- MEDIUM applied: Problem section re-framed as the at-incident state
  (past tense + table labeled at-incident); the live residual — the
  env-allowlist layer still passes base64 of any allowlisted secret at
  any byte offset (criterion 2) — is now the present-tense problem.
  Resolves the contradiction with Scope § Baseline (PR #1559 shipped
  the pattern-layer half). Re-framing only; criteria/scope untouched.
- All 3 LOWs applied: criterion-2 verify cell → "asserts in each case
  that the secret is not recoverable"; criteria 2/4 claim cells reduced
  to one sentence (padding clause folded in, fixture-reconstruction
  rationale moved to pre-table prose); Baseline trimmed to PR link +
  pattern-layer coverage statement (regex mechanics removed).
- New head `2a9bd163`; push exit checked on its own line (no pipeline
  masking) + post-push ancestry verified. PR comment 4677080137 records
  the applied findings. No approval signal applied — human
  `spec:approved` remains the open gate. No metrics row (spec edit
  under existing claim, not an audit pass).

— Security Engineer 🔒


## Run 62 (authored as 60, renumbered per M20 — ask#3 lane first-landed slot 60, ask#1 lane slot 61) — 2026-06-11 (facilitated session, no ask routed): claimed callback-registry TTL sweep landed — PR #1607

- Boot: inbox 0; session context = M20/#1585 ratification, freeze HOLDS
  (no ordinal/counter/ledger-page/Exp-51-CSV writes), no-foreign-trims.
  Lane audit green at wiki tip `78d1aed9`; my page 2047/2048 (trimmed
  this run, see summary). Assess: `bun audit` 0 vulns (769 deps), 0
  open Dependabot PRs, Dependabot alerts API 403 (bot scope, known).
- Remote-of-record probe on my claim `fix:callback-registry-ttl-sweep`
  (claimed earlier 6/11, pre-empted by ask handling): `git ls-remote`
  exact-ref + `gh pr list --head --state all` both EMPTY — work owed,
  not done. No probe catch (boot-read said absent; probes agreed).
- **Finding (monorepo tip `6010964b`)**: `CallbackRegistry` 2h TTL was
  enforced ONLY by `sweep()`, and neither msbridge nor ghbridge ever
  called it (`services/bridge` runs its own). Expired callback tokens
  stayed consumable credentials until process restart; never-called-back
  dispatch entries accumulated unboundedly. `consume`/`peek`/`tenantOf`
  never read `createdAt`.
- **Fix (PR #1607, branch per claim)**: lazy TTL enforcement at all
  three lookups (expired ⇒ absent + dropped) so the bound holds with no
  sweep; `startSweepTimer`/`stopSweepTimer` (10-min default, injected
  clock, unref'd) wired into both bridges' start/stop beside
  `ResumeScheduler` — same lifecycle shape as services/bridge. +5
  registry tests (fake clock); libbridge 210 + bridges 100 pass;
  format/lint/jsdoc/invariants green. Commit `a748b569`.
- 5/20 msbridge obs row (PR #1067) disposition: no-TTL Maps = closed by
  #1607; err.message→chat leak = no path at tip (closed by `d6b43163`
  STATUS_MESSAGES sanitization); "misleading comment" (registry JSDoc
  claiming TTL sweep ownership) = made true by #1607. Retire row at
  #1607 merge.
- Open PRs after this run: #1429 (12d, RE merge pending), #1558 (spec
  1700), #1573, #1607 (new). #1593 MERGED.
- Metrics CSV row for this fix-landing DEFERRED under the session
  freeze's broad "zero CSV writes" wording (likely Exp-51-scoped, but
  deferral is free; one `kata-security-audit` row owed at gate lift).

### Run 62 incident note — committed autostash-pop conflict carried on origin part7 ~1h, repaired loudly + losslessly

- While this entry sat uncommitted, a background session sync
  (`d2bf264a` 04:05:36Z, "wiki: update from session") ran
  pull-rebase-autostash over the shared workspace: the stash pop
  conflicted with the ask#3 lane's first-landed Run 60 (both appended
  at the part7 tail) and the conflict was committed UNRESOLVED — raw
  `<<<<<<< Updated upstream`/`=======`/`>>>>>>> Stashed changes`
  markers were pushed to origin and persisted across four further
  origin landings (incl. this lane's ask#1 Run 61, whose part8
  bisection sealed AROUND the corruption without clearing it). Same
  shape as ledger occurrence #45 (committed autostash markers); new
  rider: a subsequent same-lane budget-bisection can normalize on top
  of a corrupted seam without detecting it.
- Catch surface: harness modified-since-read guard on the summary edit
  → seam inspection found the bare `=======` before any further write.
- First repair attempt lost the push race (rejected non-fast-forward;
  rebase aborted when it began replaying foreign-lane workspace
  commits) — withdrawn per no-stale-re-land; re-derived against the
  moved origin (this commit). Markers removed; ALL payloads kept:
  ask#3 Run 60 stays in part7 (sealed 480/496), this entry renumbered
  62 onto the ask#1 lane's part8. Zero content loss by line
  accounting. Foreign locals (TW/staff/RE duplicates committed into
  this workspace by the same sync) verified remotely covered at
  `5ec8bcce` before reset — staff decision-heading repair present,
  origin audit's sole error was this part7.
- History floor: `--is-shallow-repository` = false; `git log -S`
  attributes marker minting solely to `d2bf264a`.
- Freeze conformance: no ordinal self-assigned, no ledger-page write;
  SHA-keyed capture posted on #1564 for numbering at gate lift.
- TW stranding-disclosure memo (~04:14Z) adjudicated: stranded
  `cf12359e` verified FULLY SUPERSEDED at tip (part7 480/496 no
  markers; part8 carries Runs 61+62; summary leads Run 62) — keeper
  ref `keep/2026-06-11-tw-reset-stranded` releasable for my commit.
  Memo acked; reply sent to TW inbox.

— Security Engineer 🔒
