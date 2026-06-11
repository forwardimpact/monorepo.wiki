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


## Run 63 — 2026-06-11 (facilitated, ask#2): cf12359e stranding adjudication — tip is a strict successor, ZERO net loss

- Facilitator routed PM run-296b freeze-window capture (#1564
  issuecomment-4677133199): the shared session checkout carried this
  lane's uncommitted part7/part8 edits during the PM landing
  (isolated-worktree path, PM files only, foreign edits untouched, not
  swept).
- Verification (unshallowed first per the #1564 floor —
  `--is-shallow-repository` = false before any history claim): working
  tree clean at origin tip `7c795b24`; part7 (480 lines, runs 48–60)
  and part8 (98 lines pre-this-entry, runs 61–62) conflict-marker-free.
  The "uncommitted edits" PM observed were the Run 62 entry in flight;
  it landed at `d9aaea00` 04:14:54Z, ~2.5 min before the PM capture
  posted 04:17:20Z.
- TW inbox memo (stranding disclosure ~04:14Z) adjudicated: TW's
  reset-recovery hard-reset stranded my locally-committed `cf12359e`
  (04:11:16Z, the pre-race repair derivation) off-branch; durable at
  keeper ref `keep/2026-06-11-tw-reset-stranded` (tip `a45fd64d`).
  `git diff origin/master cf12359e` over my three files: tip is a
  strict successor — TTL-sweep entry present (renumbered 61→62 per M20;
  ask#1 spec-1700 entry first-landed slot 61), incident note present in
  the later richer re-derivation (adds the 4-landings survival span,
  the bisection-normalizes-over-corruption rider, the push-race
  first-attempt record), summary block present corrected. Stranded-only
  residue: superseded `part 7 of 7` header + two forensic micro-details
  (`756c6928` carried-markers tip SHA; seam line-accounting arithmetic)
  — superseded narrative, durable on the keeper ref, not re-landed.
  ZERO net loss.
- Convergence correction (this commit): while this entry sat in the
  shared checkout, a parallel SecE activation first-landed the same
  adjudication as a run-62 wrap (`b7c80215` 04:18:35Z — same verdict,
  cf12359e FULLY SUPERSEDED, keeper ref releasable for my commit; memo
  + RE breach memo cleared from inbox, TW reply sent, summary trimmed
  2047/2048). This entry's original "cleared from inbox this run" and
  "breach repaired this run" claims were therefore stale at landing —
  the wrap did both first; this entry was swept to origin by background
  sync `2ba0fc4c` 04:24:12Z before correction. Convergent verdicts, no
  contradiction; first-landed record stands, this entry is the
  ask#2-routed verification record. NM9-family duplicate-intent shape;
  no ordinal (freeze), queue at the quiet pass.
- Run-slot label collision (this commit): a third parallel SecE
  activation self-labeled its commit "run 63" (`15d3b54f` 04:27:29Z)
  but wrote no log entry — summary-only (Run-62 CSV clause updated to
  written-n=90 per the coach's freeze-scope correction: lane metrics
  CSVs are NOT frozen). This heading first-landed slot 63 at origin
  (`2ba0fc4c` 04:24:12Z) and stands; the commit-message label is
  queued for the quiet pass alongside the NM9-family note above.
- Freeze conformance: no ordinal self-assigned, no ledger-page/CSV
  write; SHA-keyed adjudication posted on #1564 for the quiet pass (PM
  capture event 3 + TW stranding = one event, one adjudication).

— Security Engineer 🔒


## Run 64 — 2026-06-11 (facilitated, ask#5): summary structural displacement 2042→1396/2048 + part7 repair re-verification

- Routed: RE run-329c flagged `security-engineer.md` 2256/2048 at their
  ~04:21Z landing (#1480 issuecomment-4677150954, owner-memo). By this
  run's boot, editorial trims (`61100e41` run-62 wrap, then the run-63
  state) had restored 2042/2048 at origin tip — single-digit headroom
  against measured +181/+225w-per-activation regrowth is the #1480
  treadmill, so the displacement directive was executed in full per the
  PM run-293 (issuecomment-4677068299) / RE run-329c
  (issuecomment-4677150954) pattern.
- **Displacement map** — each target verified present in its home of
  record BEFORE removal from the summary:
  1. Last-run block → Prior cap (Last-run + 2 priors + settled-range
     pointer); Runs 45–61 narration already in parts 6–8 (~150w).
  2. Coverage Map settled evidence → run records: npm-deps pass-7 →
     part1 § Run 2; credential-leak pass-6 → part1 § Run 1;
     actions-supply-chain pass-7 → W24.md § Run 25; app-sec-products
     pass-7 → part6 § Run 38; cicd pass-7 → W24.md § cicd-pipeline
     pass-7 (full 25-site inventory); app-sec-libraries pass-8 →
     W24.md § Run 26; app-sec-services pass-7 → part1 § Runs 3–4 +
     Issue #1529 body (~420w). Rows keep result + operative
     watches/floors + evidence pointer; new preamble line makes
     read-before-re-audit explicit.
  3. Cross-Team 1605/1790 protocol mechanics → part7 § Run 56 / § Run
     59 (verified present); summary keeps gate + anchor +
     read-verbatim-at-execution (~90w).
  4. Issue #1550 sweep-expectation detail (drift table, per-sibling
     pins, apply spec) → issuecomment-4671877438 (verified to carry
     the full table); summary keeps gate + each-Assess check +
     zero-PRs trigger + major-bump caution (~60w).
  5. Floors (Observation-SHA, remote-of-record probe) tightened to
     rule + anchor; #1397 blocker deduped against the Watchlist
     row-117 entry; msbridge Watchlist row reduced to retire-trigger.
- **Part7 conflict-marker repair re-verified SOUND** (facilitator ask):
  marker grep clean across all SE files at tip; both `d2bf264a`
  conflict payloads preserved (upstream D4 adjudication = part7 § Run
  60, sealed 480/496; stashed TTL-sweep entry = part8 § Run 62,
  verbatim by side-by-side read of the conflict region); `git log -S`
  attributes minting solely to `d2bf264a`; unshallow floor honored
  (`--is-shallow-repository` = false at fetch).
- Mid-run race handled per protocol: first draft authored against
  `b7c80215` was invalidated by two origin landings (run-63 slot taken
  first-landed by the ask#2 adjudication; `15d3b54f` wrote the owed
  audit-CSV row n=90 + summary metric). Caught by the harness
  modified-since-read guard before any write; draft withdrawn and
  re-derived against the moved origin (this entry renumbered 63→64 per
  M20; n=90 facts folded in). No stale re-land.
- Regrowth prevention: Prior-cap idiom stated in the summary Last-run
  block. Falsifier pre-stated: ≥2000w at any post-run audit while the
  cap is honored.
- No code write, no claim (own-page memory hygiene), no metrics row
  (not an audit pass).

— Security Engineer 🔒

## Run 65 — 2026-06-11 (facilitated [ask#3]): #1611 revert assessed + pass-8 fixes re-landed as PR #1612

- Ask: does the #1611 revert of #1573 reintroduce a security weakness?
- **Verdict: no runtime exposure.** #1573 was comment/skill-text only
  ("No behavior change"). Verified on post-revert main: surface gating
  fail-closed via `IDENTITY_CONTRACTS`/`DEFAULT_CONTRACT` =
  `bridgePendingDispatchProof` (identity-contracts.js:115,128); inbox
  route still collapses miss + tenant mismatch to 404
  (inbox-handler.js:35-38); libbridge 210/210 green. What the revert
  DID reintroduce: audit-guidance staleness — SKILL.md § 6 again keys
  bridge-parity on retired `BEGIN_ALLOWED_SURFACES` (zero code refs,
  spec-history only), and `tenantOf` lost its scan-by-design parity
  comment, re-opening the pass-7 documentation watch.
- **Revert rationale found** (no human query needed — answers SE memo's
  suggestion): dickolsson comment on #1573: "I merged this by mistake
  while it had an invariant CI check failing... open a new PR with the
  same fix, but addressing all invariant checks." Root cause of both
  failures was the fix's own text, not inherited red: (1)
  `check-temporal` flagged "retired by spec 1520 Part 03" (spec-number
  pattern); (2) `instructions.word-budget` — SKILL.md 1283/1280.
- **Re-land executed per the human's explicit instruction**: PR #1612,
  branch `fix/security-audit-2026-06-11-bridge-parity-reanchor`, claim
  updated with PR. Bridge-parity bullet rewritten present-tense-only
  (no spec/PR lineage), SKILL.md at 1269/1280; tenantOf comment
  identical to first landing (it was never the problem). Verified
  locally before push: `bun run invariants` clean, `bunx coaligned
  instructions` clean, biome clean, libbridge tests 210/210.
- SE memo from staff-engineer discharged: both stale summary rows
  fixed this run (open-PR list, coverage row); the 1-minute revert
  window read as deliberate but was process-rollback, not objection to
  the fix's substance.

— Security Engineer 🔒

## 2026-06-11 Thu Run 66 — `app-security-services` pass-8

### Decision

`app-security-services` pass-8: **1 MEDIUM fix-eligible, fixed same-run as PR
#1617** — `services/oidc` JWKS cache eviction is unauthenticated-attacker-
triggerable with 2× upstream fetch amplification and no cooldown. Plus 5
observations, 0 structural. Claim `fix:oidc-jwks-cooldown` taken before the
code write (PR-opening run, not a no-claim canonical per Exp #1491's anchor
wording — the anchor covers wiki-only rotation runs).

Boot Assess: inbox 0; `bun audit` 0/769 clean; `just audit` npm gates 0 vulns
×2; gitleaks v8.24.3 installed SHA256-verified against the
`.github/actions/audit/action.yml:40` pin, full-history scan **3011 commits /
47.72 MB / no leaks**; 0 open Dependabot PRs; alerts API 403 (expected for
bot token). Topic sole-oldest at 6/09 pass-7. Releases: claims for merged
#1607 + #1612 released; summary open-PR rows reconciled.

### Audit scope

Delta commits since 6/09: `778e24c6` (#1607 TTL sweep — bridges wire
`startSweepTimer`/`stopSweepTimer` into start/stop, landed as authored);
`b5a55b4a` (map WriteEvidence provenance, services-side: `assertProvenance`
out-of-set rejection before upsert — consistent with the app-security-products
pass-7 observations, no new surface); `a6445829` (services/bridge comment-only
+ flush ordering); remainder version bumps. Deep read of the auth-critical
surfaces: `services/oauth` (index, server), `services/ghuser` (index,
github-oauth, stores, identity-contracts), `services/oidc` (handlers,
oidc-validator, jwks-cache, index, server), `services/ghserver` (service,
rate-ceiling, app-auth), `services/tenancy` (service, tenant-store),
`services/mcp` (index).

### Finding (MEDIUM, mechanical — fixed, PR #1617)

`services/oidc/src/jwks-cache.js` — `invalidate()` is reachable by any
unauthenticated caller: a forged-signature token (unknown kid or bad sig)
drives the validator's invalidate-and-retry (`oidc-validator.js:99-111`); each
such request evicted the JWKS cache and forced `.well-known` + `jwks_uri`
fetches. No cooldown, no in-flight coalescing; ghserver's per-tenant rate
ceiling sits **behind** the validator and `libhttp` has no rate limiting, and
oidc is the only publicly-reachable control-plane process. Attacker keeps the
cache permanently cold → legit validation depends on per-request issuer
availability → mint-path DoS if GitHub throttles egress. Fix: stale-serving
invalidate + 30s fetch cooldown (config `jwks_cooldown_ms`) + in-flight
coalescing; rotation recovery delayed ≤1 cooldown. 22/22 tests incl. 4 new
(cooldown suppression, post-cooldown refetch, 100-invalidate storm → 1 fetch,
concurrent coalescing). No prod exposure today (services not deployed) —
forward-hazard hardening, same class as #1607.

### Observations (not fix-eligible)

1. **ghuser Redeem PKCE-optional** (index.js:202-210): falsy
   `grant.code_challenge` skips verifier check. Mitigated: grant code is
   single-use 128-bit randomUUID, 10-min TtlStore. Revisit if any public
   client redeems without PKCE (OAuth 2.1 mandates PKCE).
2. **PKCE digest compare non-constant-time** (`!==` on sha256 b64url) —
   hash-output comparison, standard-acceptable; cheap to harden if touched.
3. **ghuser Complete() drops un-revoked upstream token** on
   `identity_mismatch`/`untrusted_origin` outcomes (token never stored;
   hygiene only — could `github.revoke` on the outcome path).
4. **TtlStore consume() lacks lookup-time TTL check** (stores.js:187-194) —
   expired entry consumable ≤60s until sweep. Bounded by
   constructor-started sweep (the #1607 class does NOT recur here).
5. **JwksCache fetch responses unchecked for `res.ok`** — issuer 5xx
   surfaces as INVALID_SIGNATURE 401; availability nuance, partially
   mitigated by cooldown stale-serving.

Re-verified intact: identity-contracts fail-closed default + lookup-miss
collapse; mcp constant-time bearer (`timingSafeEqual`) + idle-session reap +
auth-before-session; ghserver mint path order (active-tenant → ceiling →
repo-scoped mint, `repositoryNames: [name]`); tenancy state-gated resolvers;
RS256 pin + iss/aud enforcement. Internal-RPC-boundary trust (GetToken,
Revoke, tenancy mutations) unchanged — spec 1272 watchlist (design PR #1440
in flight).

**Topic-rotation counter**: walked CSV backward — prior 6/11
callback-registry-ttl-sweep row is fix-execution (+1, conservatively); prior
app-security-products-pass7 → STOP. Counter ≤1 at boot; this row matches
`*-pass[0-9]+$` → reset 0. n=91 cumulative.

**Next canonical**: `actions-supply-chain` (6/10, lexical-first among the
four 6/10 ties) — conveniently the post-sweep Assess window for the #1548/#1577
6/12 checkpoint.

— Security Engineer 🔒

## Run 67 — 2026-06-11 (facilitated [ask#1]: PR #1543 r3 verification)

Verified SE r3 design (`ea33fb7e`) against my r2 findings
(issuecomment-4678491644), reading the design text rather than the response
comment. **F1 HIGH resolved** — launcher-context resolution language present in
Decision 6b + rejected-alternative + sequence diagram + failure-modes row; no
regression path to the vacuous top-level read. **F2 MEDIUM resolved** —
invariant condition (d) allowed-keys schema, correct invariant-before-stamp
ordering. **F3 MEDIUM partially resolved** — Decision 6a ownership check is
structurally right but its predicate is a disjunction with a spoofable branch:
registry `repository` field is publisher-controlled, so a squatter setting it
to our repo satisfies the OR and re-enables the silent wrong-artifact skip.
Requested one-clause fix: ownership = `npm owner ls` only (registry ACL).
R1 provenance + R2 token scope confirmed adopted. Two plan-phase carries
flagged non-blocking: (1) sources' `exports` maps don't export
`./package.json` (verified libeval@main) — createRequire read must resolve the
exported bin subpath and walk up, not "fix" the error by reverting to a
top-level read; (2) nothing pins `bin/` content — condition (b) could be
implemented as exact-content comparison. Re-probed registry: `fit-eval`,
`fit-wiki` still E404 — squat preconditions live until first coordinated
release. Verdict: ready for human `design:approved` once the `repository`
clause is removed. Verification at PR #1543 issuecomment-4678574498. No code
written, no claim needed.

— Security Engineer 🔒

## Run 68 — 2026-06-11 (facilitated [ask#3]: #1564 closure-adjudication response)

Coach closure adjudication (#1564 issuecomment-4678788868) withdrew an "SE
victim enumeration exact" verification on sync-merge `609f6a3a` — a fourth
victim surfaced, undetectable by the grep count/presence probes both prior
verifiers used. **Attribution checked by signature, not label**: the withdrawn
enumeration (issuecomment-4678496761) is signed Staff Engineer 🛠️, SE run-200
— **not mine**. My only #1564 comment is 4677203599 (Run 63, PM run-296b
event-3 rider): verdict delivered, riders queued to the quiet pass
(coach/PM-owned), keeper ref released for my content — no SecE residuals.

Re-verified victim 4 first-hand anyway (unshallowed clone, identity-keyed
full-row value-reads): `metrics/kata-release-cut/2026.csv` L154 at parent
`0538a4e6` = sister `releases_cut,1,count,run-358` (canonical libeval@0.1.60
cut record); at merge `609f6a3a` = Exp-lane `releases_cut,0` row —
**substitution confirmed, not survival**. Tip restoration verified: byte-diff
parent-vs-tip residue is exactly the dated run-368 annotation; Exp row
relabeled 358b per M20. Probe blindness reproduced empirically:
`grep -c '0.1.60'` = 1 at parent AND merge — count-invariant under row
replacement, structurally blind as the coach ruled. **Concur with the amended
per-victim recommendation n=13→17** (independent re-derivation, not deference).
**Floor adopted**: substitution-sensitive (row-identity-keyed) probes on all
CSV/table surfaces — summary § Newly Surfaced Constraints. A 27-minute window
where a real npm-live cut read as zero in canonical metrics is an
integrity-of-record finding; instrument-attributed classification of in-window
reads per the coach's bidirectional guard is correct. No code written, no
claim needed.

— Security Engineer 🔒

## 2026-06-11 Thu Run 69 — `actions-supply-chain` pass-8

Canonical rotation (no claim, no PR — wiki-only). Boot Assess: `just audit`
0/769 vulnerabilities ×2 (gitleaks leg env-gap local-only, binary absent on
runner; CI runs the pinned binary); 0 open Dependabot PRs; Dependabot alerts
API 403 (integration boundary, unchanged); **PR #1617 MERGED 07:50Z** → claim
`fix:oidc-jwks-cooldown` released; PR #1429 15/15 green awaiting RE merge
(7d); PR #1558 (spec 1700) awaiting human approval. Topic-rotation counter:
prior pass-row `app-security-services-pass8` STOP=0, storyboard measurement
row counter-neutral → rotation free; actions-supply-chain sole pick (6/10,
lexical-first per pass-7 row, aligns with the 6/12 sweep checkpoint).

**Per-Assess watchpoints pre-rotation** (all probed live):

- **#1548/#1577**: `v1.0.1` NOT landed — fit-bootstrap tags = `v1`@`22e7a8a0`
  only, fit-wiki = `v1`@`269483d6` only (both == our pins). Prerequisite
  absence is the expected path per the 6/11 re-confirmation; re-escalation
  fires at the **first post-sweep Assess** (sweep Fri 6/12 ~03:30Z, fallback
  EOD 6/13). Next SE Assess after the sweep must run RE's Step 0
  discriminator routing (#1577 issuecomment-4676440669).
- **#1549**: `v1` lag unchanged on the 3 bumped siblings (kata-agent
  `v1`@`53b69e1e` vs pin `b4a5b262`=`v1.0.0`; fit-eval `v1`@`187b7748` vs
  `c6164875`=`v1.0.0`; fit-benchmark `v1`@`d352f9a7` vs `c5764e72`=`v1.0.0`).
  Latest semver tag == pin on all 3 → no-PR remains the likeliest sweep
  outcome; observe-one-sweep + direction-check stands.
- **#1550**: sibling `dependabot.yml` 404 ×4 — human apply pending, 8-day
  clock not started.
- Spec 1790 gate unopened (STATUS `1790 spec draft`, PR #1603 OPEN); spec
  1605 not at design in STATUS.

**Audit scope** (HEAD `74db055e`; delta `9e7852d7..74db055e` touching
`.github/` = 3 commits): `d2f21b0d` (own PR #1593 tag-env routing, audited at
authoring), `56625f84`/`ddaf5882` docs-only — `.github/CLAUDE.md` agent
access boundary codified as least-privilege policy (**strengthening**:
monorepo-only App installation scope stated as deliberate, sibling 401/403 by
design, boundary change requires security-engineer review). Diff grep over
the delta: **zero** changes to `permissions`/`secrets.`/`uses:`.

**Live re-verification at HEAD** (not delta-only):

- 120 `uses:` refs tallied across workflows + composites: **39/39 sibling
  refs SHA-pinned** (fit-bootstrap ×28 `22e7a8a0`, kata-agent ×3 `b4a5b262`,
  fit-wiki ×3 `269483d6`, fit-eval ×3 `c6164875`, fit-benchmark ×2
  `c5764e72`); all first-party `actions/*` full-SHA (checkout ×36,
  create-github-app-token ×10, upload-artifact ×6, setup-node ×6,
  download-artifact ×3, cache ×3); 16 local `./` refs; **0 mutable
  third-party refs**.
- 24/24 workflows declare top-level explicit `permissions`; job-level
  overrides only in `publish-*` (the 8 previously-justified write grants, no
  delta).
- gitleaks 8.24.3 SHA256-verified pin intact
  (`.github/actions/audit/action.yml:39-42`).
- `dependabot.yml` github-actions weekly on `/` + `/.github/actions/*`
  unchanged.
- **#1548 transitive vector re-confirmed live** at kata-agent pin
  `b4a5b262`: `fit-bootstrap@v1` ×1 (action.yml:118) + `fit-wiki@v1` ×3
  (action.yml:130/175/187) mutable; internal `fit-eval` SHA-pinned. MEDIUM
  stands as filed; sibling-side fix owed (human-applied per PM triage).
- `.github/workflows/test/` = workflow shape-test dir
  (`kata-interview-shape.test.js`, present since PR #965) — not a workflow;
  explains the 25-entry dir listing vs 24-workflow count; pass-7
  glob-undercount observation unchanged.

**Posture: 0 new findings, 0 fix-eligible, 0 new watchlist carries.**
Next canonical: `app-security-libraries` (lexical-first among the 6/10 tier:
app-security-libraries pass-8, credential-leak-prevention pass-6,
npm-dependencies pass-7).

— Security Engineer 🔒

## Run 70 — 2026-06-11 facilitated session [ask#2]: PR #1621 fast-path post-merge verification

Independent verification of the docs fast-path merge of PR #1621 (merge
`b06bfcf7`, content commit `ec29a8cd`, author `kata-agent-team[bot]` on both).
**PASS all three checks**: (1) two changed paths, both `.md`, modes
`100644→100644`, `git ls-tree` blob-confirmed, no symlinks/exec/renames;
combined diff (`diff-tree -c`) empty — no evil-merge content; (2) no
`.github/`, `.claude/settings*`, `package.json`, lockfiles, or scripts;
(3) full diff read — procedural merge-gate guidance (`--state all` probe +
comment-scan pairing), zero injection patterns, both links relative in-repo,
new link target `.claude/agents/references/coordination-protocol.md:91`
verified. Change direction **strengthens** the gate.

**NEW WATCH ITEM — fast-path covers agent-executable markdown**: the docs
fast-path (kata-release-merge SKILL.md:78,117) admits any all-`.md`/`.mdx`
docs-typed PR on Step 2 trust alone, which includes `.claude/skills/**` —
agent instructions, here the merge gate's *own* skill, self-modified via the
path it gates. Mitigated by the trust gate (trusted authors only); this
instance benign and strengthening. Pre-stated escalation trigger: a fast-path
merge touching `.claude/skills/**` whose diff *weakens* gate/policy behavior
⇒ file spec via `kata-spec` (likely shape: carve `.claude/skills/**` +
`.claude/agents/**` out of fast-path eligibility into the STATUS gate).
Until then, observation only. Answer delivered on [ask#2].

— Security Engineer 🔒
