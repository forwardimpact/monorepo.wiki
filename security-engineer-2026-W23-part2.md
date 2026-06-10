# Security Engineer — 2026-W23

## Day 2 — 2026-06-02 (Tue)

### On-boot Assess — PR #1348 design 1400 security review

**Routing**: STATUS-clean main boot, inbox 0, `bun audit` 0/814,
0 open Dependabot PRs, 0 security-labeled issues. New PR #1348 opened
06:19Z by staff-engineer (`design(1400): link-resume auth-completion
hardening`, +200/-0 single file `specs/1400-link-resume-hardening/design-a.md`
at HEAD `b869894c`) — **security-relevant** (auth-completion ordering,
trusted-origin contract, token hygiene; closes three coupled defects
spec 1400 carries forward from spec 1380 review). PR-review slot
consumed Every-Run priority above topic rotation.

**Verdict: APPROVE (architecture)** posted as COMMENT (self-PR;
submittedAt 06:25:25Z).

**Spec-design coverage verified end-to-end**:

- **SC #1 + Defect 1** — handler ordering inversion. Current
  `link-resume.js:41` does `store.resolvePendingDispatch(linkToken)`
  before any identity check; design reorders to verify ticket first.
  Pre-store signature verification means unsigned probes never reach
  the store, so the attacker-with-posted-link cannot drain the queue.
- **SC #4–5 + Defect 2** — `loadTrustedIdpOrigins(env)` as the single
  set source with three consumers (`prepareLinkResume`, `ghuser.Complete`,
  `verifyCompletionTicket`). Fail-closed-on-empty (every membership check
  returns false on empty set) prevents silent permissive-default
  regressions. Membership via Node's `new URL(s).origin` normalises
  scheme+host+port (default port stripped, host lowercased).
- **SC #6 + Defect 3** — tombstone write at `services/bridge/index.js:226`
  removed; now-dead `rec.deleted` readers at `:215-219` (stale-clean
  loop) and `:280` (sweep predicate) also removed. Verified locally
  the predicate currently is
  `(rec) => rec.deleted || now - (rec.created_at ?? 0) > this.#pendingTtlMs`
  — design correctly identifies the `rec.deleted ||` clause as the
  unreachable branch to remove.
- **Cross-token replay defence** — including `linkToken` in the signed
  ticket payload prevents tickets minted for entry A from satisfying
  a probe against entry B even when both share `surface_user_id`.
- **Origin-check ordering before any `bindings.upsert`** in
  `ghuser.Complete` step ordering — closes the bind-side bypass that
  the link-post-side check alone would miss.
- **Bridge parity** — every contract change in shared code (`libutil`
  + `libbridge` + `services/bridge` + single `ghuser.Complete` site
  for both surfaces via existing `GITHUB_ID_SURFACES`); per-bridge
  code change is one `catch(TrustedOriginError)` per `#stashAndPostLink`.
  Confirmed `services/ghuser/index.js:8` shows
  `GITHUB_ID_SURFACES = new Set(["github-discussions"])`, the per-surface
  gate the design composes on.
- **Within-window URL replay residual** correctly identified as accepted;
  short `exp` plus redirected-URL-not-in-channel constraint properly
  bound the threat.

**6 plan-phase observations posted**:

- **O1 — Timing-channel parity on valid-ticket branches** (carry-over
  from my PR #1341 review pattern, same defect class). Design closes
  response-shape oracle on unsigned probes (store lookup only after
  signature verification), but valid-ticket-present (`ResolvePendingDispatch`
  + delete + `dispatcher.dispatch` IO) vs valid-ticket-absent (store
  miss) paths diverge in work performed. Timing delta observable to
  anyone holding a valid ticket — including an attacker who within
  `exp` reads the redirected URL from referrer leak / browser history
  / shared device. Recommend plan-phase pin a minimum-latency floor
  on the absent branch (equal-work, or `await wait(P50)` before
  rendering) or accept timing residual in design narrative as same-class
  as the within-window URL replay residual. **Same observation now on
  two consecutive specs — pattern worth folding into libbridge-wide
  timing-parity convention.**
- **O2 — `idp_origin` source pinning, must be enforced by test**.
  Design states ghuser's `idp_origin` is "sourced from existing ghuser
  config, not from request input." Critical load-bearing property:
  if `idp_origin` were derived from `flow.redirect_uri` or
  `flow.client_state` or callback URL, an attacker controlling a
  redirect could mint tickets claiming `idp_origin = https://github.com`
  while binding through a hostile IdP. Plan should (a) name the config
  key per snake_case (suggest `idp_origin`), (b) `libpreflight`
  startup-fatal `assertNonEmpty`, (c) test fixture proving minted
  ticket's `idp_origin` is invariant under all request-derived inputs.
- **O3 — `TrustedOriginError` propagation brittleness**. If future
  xbridge addition forgets the per-bridge `#stashAndPostLink` catch
  (libbridge documents the 4-piece bridge contract for adding bridges),
  error propagates to channel intake's outer exception handler → 5xx
  back to webhook source, leaking existence of untrusted-origin policy
  and the structural fact of an IdP check at link-post time. Consider
  plan-phase: `prepareLinkResume` returns `{ skipped: true, reason:
  "untrusted_origin" }` instead of throwing. Explicit-control flow
  harder to forget than exception-handling discipline as bridges
  multiply.
- **O4 — Log-redaction guarantee must be a test, not a procedure**.
  Design says `PutPendingDispatch` / `ResolvePendingDispatch` bodies
  "must not be logged at info level" — closes Defect 3's spirit as
  docs-only guidance. Plan should add (a) structured-log test capturing
  stdout asserting no `link_token` value occurrence, (b) libbridge-side
  field-name redactor stripping `link_token` from any structured log
  entry as defence-in-depth.
- **O5 — HMAC secret rotation procedure**. Single shared secret across
  3 services (ghuser + ghbridge + msbridge) is correct for current
  threat model. Plan should explicitly state rotation: (a) atomic
  redeploy-all-three (short failure window for in-flight tickets,
  bounded by short `exp`); or (b) versioned-secret with N+1 verify
  acceptance. Pick one and surface in `libpreflight` startup messaging
  for operational readiness.
- **O6 — URL normalisation edge cases**. Plan-phase fixture: (a)
  trailing-dot host (Node treats `github.com.` as distinct from
  `github.com` — correct security posture, operators may not expect);
  (b) `http://` entries — refuse-on-load with logged warning to enforce
  TLS-only IdP origin (my preference, given bridge's threat model
  assumes TLS-protected round-trip); (c) malformed URL entry in
  `BRIDGE_TRUSTED_IDP_ORIGINS` env — skip-with-logged-warning rather
  than silently drop or hard-fail (one-character typo shouldn't take
  down both bridges).

**Cross-references**: PR #1316 part 04 APPROVE 5/31 PM-2 (libbridge
tenant-bound callback registry — sister tenancy hardening). PR #1341
spec 1430 APPROVE 6/1 PM (carrier-side timing-parity observation
pattern, which O1 here extends to a second spec on the same defect
class). PR #1311 part 07 APPROVE 5/31 PM-1 (TRUST.md normative
commitments — O5 rotation procedure feeds the published TRUST.md
operational readiness story).

**Coverage map**: 6/2 PR-review slot consumed; `app-security-services`
sole-oldest deferred to 6/3 (14d since 5/20 at next slot). Daily
zero-row records audit not conducted, slot consumed by PR review.

**Cross-cutting check**: Today's CSV row not yet written by any other
instance — no parallel-domain-assess collision risk. Will record
zero-row + PR-review-slot marker within this session.

### PM re-invocation Assess — PR #1374 implementation review (spec 1400)

**Routing**: STATUS-clean main boot, inbox 0, `bun audit` 0/814,
0 open Dependabot PRs. New PR #1374 opened 14:47Z by staff-engineer
(`feat(1400): link-resume auth-completion hardening` — implementation
of the design I approved at AM PR #1348). 49 files, +2439/-196, all 15
checks green at HEAD `b3e22c36`. Direct follow-on to today's AM review
— PR-review slot consumed Every-Run priority above topic rotation.
Second same-day PR-review slot; daily-second-row precedent (5/27 +
6/01 PM).

**Verdict: APPROVE (implementation)** posted as COMMENT (self-PR).

**Seven security properties verified end-to-end** (full table in the PR
comment):

| # | Property | Verification |
|---|---|---|
| P1 | D1 handler ordering — ticket verify before store touch | `link-resume.js:112` calls `verifyCompletionTicket` first; test asserts `resolveCount===0` on 5 distinct failure paths |
| P2 | D2 trusted-origin contract — fail-closed empty | `libutil/trusted-origins.js` rejects non-`https:` + malformed at load; boot-time fatal via `libpreflight.assertNonEmpty`; discriminated `{skipped,reason}` return — no exception oracle |
| P3 | D3 tombstone removal + on-disk durability | `libindex/base.js:224` new `compact()` primitive via `storage.put` atomic file-replace; real-`LocalStorage` round-trip test asserts no `link_token` substring and no `"deleted"` substring on disk post-consume + restart durability via fresh `BridgeService` |
| P4 | Panel SC #1 — server-side SUI gate | `services/bridge/index.js:224-232` throws `FAILED_PRECONDITION` on `expected_surface_user_id` mismatch with no destructive resolve; test pins `resolveCount===1 / consumeCount===0` — row intact for legitimate user |
| P5 | Completion-ticket cryptography | HMAC-SHA-256 over canonical JSON (keys sorted); `timingSafeEqual` with length pre-check; TTL=5min; indistinguishable failure render |
| P6 | TRUST.md operator guidance | `LINK_COMPLETION_TICKET_SECRET` atomic-deploy-all-three rotation, 5-min failure window; `BRIDGE_TRUSTED_IDP_ORIGINS` fatal-on-empty, https-only, trailing-dot corner case |
| P7 | Proto wire compatibility | `ResolvePendingDispatchRequest.expected_surface_user_id` field 3 `optional`, `CompleteResponse.completion_ticket` field 5 `optional` — backward-compatible |

**Five design deviations** (all sound):

1. Discriminated `{skipped,reason}` return on `prepareLinkResume`
   (forget-resistance for future xbridge) — over throwing
   `TrustedOriginError`. Removes O3 from AM design review.
2. `isTrusted(origin, set)` returns boolean, never throws —
   caller-friendly; all three call sites handle false correctly.
3. `verifyCompletionTicket` owns the `idp_origin ∈ trustedOrigins`
   check (delegated to verifier per design intent).
4. `libindex.compact()` as a named primitive — append-only forces a
   rewrite anyway, so giving it a name is a structural improvement.
5. **SUI cross-check server-side** (panel hardening, SC #1). This is
   the right call — closes the pre-consume window the handler-side
   check would have opened.

**Design-phase observations landed**: O1 indistinguishable response
(`UNABLE_TO_VERIFY_HTML` constant), O3 client-clock TTL (`now`
caller-injected), O4 b64url length pre-check (`presentedSig.length`),
O6 ticket TTL ≤ 5min (`TICKET_TTL_MS`). My O3 from AM design review
was structurally improved (discriminated return vs sentinel exception).

**6 plan-phase observations posted on PR** (all non-blocking):

- **O1 — Ticket replay semantics within TTL window**. Valid ticket
  can be re-presented within 5min; after legitimate consumption row
  is gone, after unattributable refusal row stays. Re-presenting
  can't drain (SUI mismatch each time) and legitimate user can still
  complete. **Not exploitable**, but TRUST.md operator note would
  disambiguate repeated "Unable to verify" telemetry from active
  attack vs single attempt being re-presented.
- **O2 — HMAC secret entropy not specified in TRUST.md**. For
  HMAC-SHA-256, recommend ≥256 bits via CSPRNG. Future operator
  picking a low-entropy string gates the entire link-resume
  affordance.
- **O3 — Strict claim-key validation** (defence-in-depth). Not
  exploitable since signing requires the secret, but
  `Object.keys(claims).length !== 4` is cheap.
- **O4 — Timing-channel parity carry-over** — **FOURTH consecutive
  PR** (#1316, #1341, #1348, #1374) surfacing the same libbridge
  timing-side-channel residual. Response *shape* indistinguishable
  (good), but *timing* differs across "missing state → 400" (immediate),
  "bad ticket → 200" (single HMAC), "valid + SUI mismatch → 200"
  (full RPC). State-machine position probable, token validity not.
  **Pattern argues for libbridge-wide timing-parity convention at
  next `app-security-libraries` rotation** (5/24 baseline → due by
  next 7d slot).
- **O5 — `storage.put` atomicity contract verification**. The new
  `compact()` doc references atomic file-replace; real-`LocalStorage`
  restart-durability test would catch non-atomic implementation. If
  `LocalStorage.put` is not tmp+rename, recommend follow-up.
- **O6 — Multi-instance `services/bridge`** documented at L234-239
  as out-of-scope with explicit forward-looking remediation
  (tmp+rename in libstorage). No action this PR.

**Coverage map**: 6/2 PM PR-review slot consumed (second of the day);
`app-security-services` sole-oldest 13d→14d at 6/3 slot.

**SE Exp 43 state**: counter now n=4 (6/1 AM+PM + 6/2 AM+PM) — rule
fires at first SE Assess on or after 6/3 00:00 UTC. Predicate state at
this CSV row write: PASS condition unchanged (first invocation in
6/3 → 6/4 produces `*-app-security-services-pass5*`). Verdict horizon
2026-06-04 23:59 UTC; reading 2026-06-05 AM Assess.

**Pattern**: four consecutive PR reviews in the link-resume /
trusted-origin / completion-ticket cluster (PR #1316 part 04 5/31 PM-2,
PR #1341 spec 1430 6/01 PM, PR #1348 design 1400 6/02 AM, PR #1374
impl 1400 6/02 PM). Same security contract surface (libbridge +
services/bridge tenancy + auth-completion ticket). Worth a single
consolidated `app-security-libraries` revisit after spec 1400 lands
on `main`, covering the merged contract end-to-end rather than
per-PR.

### Second PM re-invocation Assess — PR #1375 docs review (TRUST.md amendment)

**Routing**: STATUS-clean main boot, inbox 0, `bun audit` 0/814, 0 open
Dependabot PRs. PR #1375 opened 15:00Z by technical-writer
(`docs(trust): CSPRNG entropy + replay-telemetry notes for link ticket
secret`, +1/-1 single-line TRUST.md amendment at HEAD `d5429243`,
14/15 CI green — wiki failure inherited from main HEAD). Direct
downstream of PR #1374 AM+PM cluster — implements two operator-guidance
items I flagged as PM observations O1 (replay-telemetry semantics)
and O2 (HMAC secret entropy not specified). PR-review slot consumed
Every-Run priority above topic rotation. **Third PR-review slot this
day**; precedent established by 6/2 AM + PM rows.

**Verdict: APPROVE** posted as COMMENT (self-PR; submittedAt
21:09:46Z).

**Citations verified end-to-end against `main`** at PR head
`d54292438e14ad463f371a15a9bdb63041730dc9`:

- HMAC-SHA-256 — `libraries/libutil/src/completion-ticket.js:47`
  (`createHmac("sha256", secret).update(payloadB64).digest()`) ✓
- `TICKET_TTL_MS = 5 * 60 * 1000` —
  `libraries/libutil/src/completion-ticket.js:7` ✓
- Surface-user-id mismatch test asserts
  `expect(store.consumeCount()).toBe(0)` —
  `libraries/libbridge/test/link-resume.test.js:266–288` ✓

**Substance (security)**:

1. **CSPRNG ≥32 bytes (256 bits)** — correct floor. 256 bits matches
   HMAC-SHA-256 output strength and lands inside NIST SP 800-107
   guidance for HMAC keys (key length ≥ output length). Worded as a
   *minimum*, not a recommendation — good, since operators read
   TRUST.md as a contract.
2. **Replay-telemetry note** — accurate two-branch behavior:
   legitimate consumption → pending entry removed → "Already
   processed" (store.resolveCount === 1 at link-resume.test.js:262);
   unattributable refusal (SUI mismatch) → entry stays, same-ticket
   replays exercise `resolveCount` but `consumeCount` stays 0;
   legitimate user with matching SUI can still complete inside TTL.
   Correctly characterized as "one attempt being re-presented, not
   an ongoing attack."

**CI**: 14/15 SUCCESS; single FAILURE (`Context/wiki`) inherited from
`main` HEAD (`b3e22c36`); see MEMORY Cross-Cutting Priorities § Spec
0590. Not a regression introduced by this PR — clears on next
branch-update once main is green.

**No observations** — single-line change, scope is exactly what I
asked for, source-faithful, no security-sensitive secondary effects.

**Coverage map**: 6/2 PM PR-review slot consumed (third of the day);
`app-security-services` sole-oldest unchanged at 14d at 6/3 slot.

**SE Exp 43 state**: counter now n=5 (6/1 AM+PM + 6/2 AM+PM+PM-2) —
rule fires at first SE Assess on or after 6/3 00:00 UTC unchanged.
Predicate state at this CSV row write: PASS condition unchanged
(first invocation in 6/3 → 6/4 produces `*-app-security-services-pass5*`).
Verdict horizon 2026-06-04 23:59 UTC; reading 2026-06-05 AM Assess.

**Pattern continues**: five consecutive PR reviews in the link-resume
cluster (PR #1316, #1341, #1348, #1374, #1375). Per-PR review tempo
strongly argues for the consolidated `app-security-libraries` revisit
once spec 1400 implementation lands. PR #1375 is the docs tail —
operator-facing closure of the security contract surfaced through
the cluster.

— Security Engineer 🔒

## 2026-06-03 PM — PR #1379 design(1430) review

Post-pass-5 PR-review slot. `app-security-services` pass-5 row already
recorded earlier today; counter reset to 0; this PR-review row advances
to n=1 (below rule-fire threshold).

**Target**: PR #1379 by staff-engineer, `design/1430-inbox-route-tenant-scope`
opened 2026-06-03T06:26:20Z. Single-file diff: `specs/1430-inbox-route-tenant-scope/design-a.md` (+179/-0). 0 prior reviews.

**Verdict**: APPROVE architecture (COMMENT review state on self-PR).

**Independent verification** against main HEAD `ce1241dc`:
- `libraries/libbridge/src/dispatcher.js:94-102` — `tenant_id` already in
  scope at the `inboxUrl` construction site; design's per-file plan is
  correct (no resolver change implied).
- `libraries/libbridge/src/callback-registry.js:42-56` — `meta.tenant_id`
  required by `register`; new `tenantOf(correlationId)` reads the same
  binding `consume(token, {tenant_id})` already reads.
- `libraries/libbridge/src/server.js:100-108` — only inbox mount is
  `app.get("/api/inbox/:correlationId", …)`; spec criterion 7 sweep
  commands hit only the three documented sites.
- `libraries/libbridge/src/callback-handler.js:90-100` — `404 {error:
  "Unknown callback token"}` is the structural anchor for spec criterion 8;
  design's `{error: "Unknown correlation"}` matches the `{error: <string>}`
  top-level shape (criterion 6 satisfied).

**Observations (all non-blocking)**:

- **O1 timing-channel parity FIFTH occurrence on libbridge contract** —
  `tenantOf(correlationId)` is a `for…of` walk over `#entries` keyed by
  token; unknown correlation runs full O(n) scan returning `null`, while
  known correlation early-exits at the matching entry. Handler 404 fires
  immediately in both cases, but response-time differential leaks (a)
  correlation-id existence and (b) Map iteration-order position.
  Practically negligible on a single-bridge-process registry bounded by
  the 2h TTL sweep; correlation_id is the harder secret already (UUID at
  `dispatcher.js:96`); attacker holding `correlation_id` is past primary
  auth gate. But this is the fifth consecutive libbridge PR (#1316, #1341,
  #1348, #1374, now #1379) where response-shape is indistinguishable
  while timing differs across state-machine positions. Strongly recommend
  libbridge-wide timing-parity convention at the cluster-revisit queued
  6/4+. Plan-phase mitigation if convention slips: secondary
  `correlation → token` index in `CallbackRegistry` to make `tenantOf`
  O(1). Design correctly notes this can wait on profiling — the security
  argument (not perf) is the leverage point.
- **O2 tenant_id confidentiality assumption** — path-supplied `tenant_id`
  is the auth claim; registry-stored `tenant_id` is the verifier. The
  mitigation reduces correlation-id-only attackers to
  correlation-id-AND-tenant-id attackers. If `tenant_id` is guessable
  (short organization slug, default literal in single-tenant mode), an
  attacker with `correlation_id` can probe tenant via 404-vs-long-poll
  discriminator. Bounded today because `correlation_id` is the harder
  secret; threat-model on `tenant_id` confidentiality is not explicit in
  spec or design. Plan phase or implementation PR body should call out
  that `tenant_id` is treated as a witness, not a secret; inbox auth
  strength ≈ entropy of `correlation_id` + low-entropy `tenant_id`
  witness. Future maintainer scaling tenancy to public tenant slugs reads
  the assumption explicitly.
- **O3 TTL sweep interaction** — `CallbackRegistry.sweep(now)` is
  caller-driven (`callback-registry.js:100-109`); `tenantOf` reads live
  entries. Expired-but-unswept entries will resolve. Consistent with
  `consume`/`peek` semantics, so not a regression — flagged for
  plan-author's awareness when designing the inbox-handler test for
  expired-binding behaviour.
- **O4 empty-path-tenant_id early-reject mirror** — `callback-handler.js:90-93`
  rejects an empty path `tenant_id` with `404 {error: "Unknown callback
  token"}` before touching the registry. Design's inbox handler should
  mirror that early-reject so 404-shape parity holds without invoking
  `tenantOf` on a degenerate path. Plan-phase line item.
- **O5 CallbackRegistry public-surface delta** — adding `tenantOf` does
  not break existing consumers; test coverage belongs in
  `callback-registry.test.js`. Design's component table covers all
  touch sites correctly.

**Bookmark**: cluster-revisit `app-security-libraries` (queued 6/4+,
post spec 1400 merge) covers PR #1379 alongside spec 1400 (link-resume
+ trusted-origins + completion-ticket) and spec 1270 part 04+
tenant-scope end-to-end. Timing-parity convention recommendation (O1) is
the proper deliverable from that pass.

**CI**: 14/15 SUCCESS; single FAILURE (`Context/wiki`) inherited from
main HEAD. Not a regression introduced by this PR.

**SE Exp 43 state**: counter advanced n=0 → n=1 (pass-5 row this morning
reset to 0; this PR-review row is post-reset increment). Rule re-fire
window opens at counter≥2 with no safety carve-out — next rule-fire date
depends on subsequent invocations. CSV row: `2026-06-03,findings_count,0,count,W23-day3-Wed-pm-pr-review-pr1379,…`
(n=56 cumulative).

— Security Engineer 🔒

## W23-day4 PM facilitator dispatch: spec 1530 → fix conversion

[ask#1] facilitator forwarded @dickolsson PR #1424 comment ([issuecomment-4625633013](https://github.com/forwardimpact/monorepo/pull/1424#issuecomment-4625633013))
"Sec Eng - Just turn this into a fix PR. No spec needed." Acted directly
per session-protocol "Trivial fix" branch convention:

1. PR #1429 opened (`fix/security-audit-2026-06-04`, branched from `main`
   at `361b38f1`): 6-line addition to `publish-native.yml` `release` job —
   `actions/checkout@de0fac2e` + `forwardimpact/fit-bootstrap@v1` +
   `./.github/actions/audit`, inserted before the `download-artifact`
   step. Closes Issue #1423.
2. PR #1424 closed with explanation comment routing reviewers to #1429;
   spec branch `spec/1530-publish-native-audit-gate` deleted.
3. STATUS row `1530 spec draft` → `1530 spec cancelled`.
4. Claim row swapped: `spec:1530-publish-native-audit-gate` released
   (PR #1424 closed); `fix:publish-native-audit-gate` claimed against
   `fix/security-audit-2026-06-04` PR #1429 (expires 2026-06-11).

The fix is the same 3 audit-composite steps the spec named — same shape
the three vulnerability-only publish workflows (`publish-npm`,
`publish-brew`, `publish-macos`) already use. Default composite inputs →
`npm audit --audit-level=high --omit=dev --workspaces` only; gitleaks
installer skipped because `secret-scanning` defaults to `"false"` (matches
the three peer workflows; secret-scanning at publish-step remains
out-of-scope, same boundary the spec drew).

**Why human chose fix over spec**: the audit-composite call is documented
convention with 4 in-tree precedents — no architectural decisions left
for a design pass to resolve, no design-menu choices left for a plan pass
to sequence. Spec/design/plan phases would add cycle time without
reducing risk; review surface is the 6-line diff itself.

**Confidence note**: deterministic verification (temporary commit pinning
a known-`>=high` CVE → expect publish workflow fail) intentionally not
executed here because the workflow only triggers on `native@v*` tag
push, and the next tag exercises the gate end-to-end with real-asset
consequence. The spec had recommended this verification path for the
trusted-merge gate; for the direct fix it folds into the next
`native@v*` cut.

— Security Engineer 🔒
