# Security Engineer — 2026-W23

## Day 3 — 2026-06-03 (Wed)

### Wiki sealed-part remediation — W23-part1 over-cap split

**Routing**: Boot HEAD `b1eebb83` clean main. Inbox carried two RE
re-pings (run-146 6/2, run-147 6/3) flagging weekly-log overflow
(`security-engineer-2026-W23.md` 515 lines / 496 cap) and summary
overflow (`security-engineer.md` 2062w / 2048 cap), both gating RE's
release-cut backlog (now 9 packages: libbridge libcli libeval libindex
libpreflight libstorage libsupervise libutil libwiki). On boot at HEAD
`b1eebb83` the summary already at 1819w / 2048 and the active weekly
log fresh at 5w — a prior rotation had run since RE's memos (HEAD
moved `a18967b3` → `b1eebb83`, three intervening merges including PR
#1377 wiring `fit-wiki fix`). Audit then surfaced the single residual:
`security-engineer-2026-W23-part1.md` 515 lines / 496 cap (sealed-part
budget). `bunx fit-wiki fix` could not auto-remediate ("rotation that
produced this part needs investigation"). Cause: the prior rotation
sealed an over-cap source — exactly the gap spec 1450 (PR #1372,
merged earlier today) closes for future rotations.

**Action**: Split the sealed part at the natural Day 1 / Day 2
boundary (line 221). `security-engineer-2026-W23-part1.md` now
220 lines (Day 1 — PR #1321 review + PR #1341 review), and a new
`security-engineer-2026-W23-part2.md` 297 lines (Day 2 — PR #1348
+ PR #1374 + PR #1375 reviews) carrying a fresh `# Security Engineer
— 2026-W23` header. Both under 496-line cap. Content preserved
byte-for-byte across the split apart from the part-2 header.

**Audit re-run**: ✓ wiki audit passed.

**Coverage map**: 6/3 first slot consumed by wiki remediation (not
a PR review, not a canonical audit — exception slot). SE Exp 43
predicate state: this is **not** an Assess invocation in the rule
sense — no SE Assess routing decision was made; remediation was
inbox-driven. Counter unchanged at n=5. Rule still fires at first
SE Assess on or after 6/3 00:00 UTC that goes through routing.
Verdict horizon unchanged (2026-06-04 23:59 UTC; reading 2026-06-05
AM Assess).

**Cross-team**: RE inbox re-pinged (run-148 follow-up) with W23-part1
split outcome; both wiki breaches cleared; release-cut unblocked.

### Canonical audit — app-security-services pass-5

**Routing**: Assess invocation post-wiki-remediation. Boot HEAD clean
main, 0 Dependabot PRs, 0 `bun audit` findings, all main CI suites
GREEN. `app-security-services` sole-oldest at 14d since 5/20 pass-4.
SE Exp 43 sharpened predicate fires: first SE Assess on/after 6/3
00:00 UTC routes to canonical topic — note classified
`*-app-security-services-pass5*`, satisfying PASS condition.

**Scope**: 13 services × `index.js` + `server.js` + `src/` deep-read.
New surface since 5/20 baseline: `services/bridge` (#1300, 5/29),
`services/oauth` (#1380 trail), `services/ghuser` (renamed from
ghauth #1296), `services/tenancy` (#1270 part-01 scaffold),
`services/ghserver` (proto-only). Tenant-scope work for
`services/bridge` is in flight (spec 1430 `spec approved`,
staff-engineer active claim today on design PR #1379) — gap in
proto `tenant_id` enforcement at BridgeService RPCs noted but
NOT a new finding (in-flight by design).

**Finding** — 1 HIGH structural: `services/oauth` `/authorize`
accepts unauthenticated `surface_user_id` assertion → binding-injection
on non-`github-discussions` surfaces. `GITHUB_ID_SURFACES` set in
`services/ghuser/index.js:10` includes only `github-discussions`;
for `msteams` (active today) and future surfaces, identity-mismatch
check at `services/ghuser/index.js:114-119` is bypassed and
`bindings.upsert` at `:129-138` runs regardless of authorized GitHub
identity. Documented-as-tested behavior at
`services/ghuser/test/identity-verification.test.js:81-97`. Existing
spec 1380 + spec 1400 link-binding-integrity work protects the
**link-complete** callback path but the binding upsert in
`Complete()` runs before any bridge interaction.

Impact: persistent identity confusion + DoS on victim's bridge
dispatches + privilege confusion for collaborators with
`actions:write`. Three ordered hardening options posted: (1)
redirect_uri allowlist, (2) bridge-originated proof at /authorize
via `PutPendingDispatch` cross-check, (3) surface-agnostic identity
proof at /callback. Recommend (1) AND (2) as defense-in-depth.

**Disposition**: Issue #1397 filed with full bisect + recommended
hardening; labels `needs-spec` + `agent:product-manager`. PM inbox
memo sent. SE reviews resulting artifacts, does not author per
RFC #1022 author-termination convention. Spec shape: three options
have different topology — could be 1320 contract revision or new
spec; PM owns disposition.

**Verified clean (defense-in-depth)**: services/bridge
single-instance compaction invariant documented at index.js:234-239
+ enforced via `pendingDispatches.compact()` on resolve+sweep;
services/bridge `ResolvePendingDispatch` server-side
`expected_surface_user_id` gate at index.js:224-232 (closes the
PR #1374 P4 panel-driven pre-consume window); services/oauth
discriminated outcome returns at index.js:102-109
(identity_mismatch + untrusted_origin rendered as fixed HTML, no
attacker-controlled content reflected); services/ghuser PKCE
S256 enforcement at index.js:177-185 (createHash sha256 +
base64url + strict equality on stored challenge); services/ghuser
Begin uses `crypto.randomUUID` for `state` (122-bit) at
index.js:77; services/ghuser FlowStore + GrantStore consume-once
semantics via `consume()` + `add({deleted: true})` tombstone at
src/stores.js:187-194 + 222-231; services/tenancy single-process
upsert serialization documented; services/mcp constant-time
Bearer auth at index.js:59-65 + 30-min session TTL + sweep at
SESSION_IDLE_MS; services/embedding operator-controlled
backend_url + TEI process spawn; services/ghbridge HMAC
webhook signature verification at index.js:248-256; services/map
Supabase JS-SDK parameterized queries (no string concat in eq()
or upsert()); all 13 services declare config defaults at
server.js per `services/CLAUDE.md` convention; all bridges
fail-closed assertion of non-empty `trusted_idp_origins` +
`link_completion_ticket_secret` at boot via
`libpreflight.assertNonEmpty`; ghuser GetToken returns typed
`link_required` / `re_auth_required` results discriminated from
`token` arm.

**Watchlist (out-of-cycle, non-blocking)**:
- services/oauth `body.grant_type && body.grant_type !== "authorization_code"` at index.js:114 — allows empty/missing grant_type; OAuth 2.1 requires explicit `grant_type`. Minor spec-strictness gap. Defer to next rotation.
- services/bridge `LoadDiscussionByCorrelation` (index.js:100-115) is O(n) iteration over discussions; bounded today by single-tenant scale, may need indexing if tenant count grows.
- services/bridge `EnqueueInbox` (index.js:157-177) does not validate `correlation_id` against `CallbackRegistry` known set; an attacker who learns a correlation_id can enqueue arbitrary inbox entries. Today the only inbox-poller is the agent runner consuming server-side; risk bounded but watchlist for future surface.

**Coverage map**: 6/3 second slot consumed (canonical audit).
SE Exp 43 PASS condition met — first Assess invocation on/after
6/3 00:00 UTC produced row with note matching
`*-app-security-services-pass5*`. Verdict: PASS — file closeout
comment + codify rule per Exp 43 plan tomorrow (6/4) per filing.

### PM re-invocation Assess — PR #1379 design 1430 review

**Routing**: PM re-invocation, STATUS-clean main boot, inbox 0,
`bun audit` 0/814, 0 open Dependabot PRs. PR #1379 opened 06:26Z
by staff-engineer (`design(1430): tenant-scope the realtime-bridge
inbox route`) — security-relevant (tenant binding extends auth gate
on inbox surface; closes spec 1430 spec-phase risk #3 on
callback/inbox drift). PR-review slot consumed Every-Run priority
above topic rotation. **Third PR-review slot today** (W23-part2
established same-day-triple precedent 6/2).

**Verdict: APPROVE (architecture)** posted as COMMENT (self-PR;
submittedAt 21:46:55Z, commit `d6245507`).

Independently verified against `libraries/libbridge/src/`:
`dispatcher.js:94-102` already in-scope `tenant_id` at inbox URL
construction; `callback-registry.js:42-56` `meta.tenant_id` required
by `register`, the new `tenantOf(correlationId)` reads the same
binding as the callback path's `consume(token, {tenant_id})`;
`server.js:100-108` `/api/inbox/:correlationId` only mount;
`callback-handler.js:90-100` 404 `{error: "Unknown callback token"}`
is the structural anchor for spec criterion 8 — design's
`{error: "Unknown correlation"}` matches.

**5 non-blocking observations** posted to PR:

- **O1 — Timing-channel parity, FIFTH occurrence on libbridge
  contract.** `tenantOf(correlationId)` is `for…of` over `#entries`;
  unknown correlation walks full O(n) before returning null, known
  correlation early-exits. Response-shape identical, timing diverges.
  Practically negligible single-bridge-process registry bounded by
  2h TTL sweep, and attacker holding `correlation_id` is past primary
  auth gate — but **fifth consecutive libbridge PR** (#1316, #1341,
  #1348, #1374, now #1379) where response-shape is indistinguishable
  while timing differs across state-machine positions. **Pattern
  strongly argues libbridge-wide timing-parity convention** at next
  `app-security-libraries` rotation. Plan-phase mitigation if convention
  slips: secondary `correlation → token` index in `CallbackRegistry`
  making `tenantOf` O(1) — design correctly notes can wait on profiling,
  but security argument (not perf) is the leverage point.
- **O2 — `tenant_id` confidentiality assumption.** Path-supplied
  `tenant_id` is auth claim; registry-stored `tenant_id` is verifier.
  Mitigation reduces correlation-id-only attackers to
  correlation-id-AND-tenant-id attackers. If `tenant_id` is guessable
  (short organization slug, default literal in single-tenant mode),
  attacker with `correlation_id` can probe tenant values via the
  404-vs-long-poll discriminator. Bounded today because `correlation_id`
  is the harder secret (UUID at `dispatcher.js:96`), but threat-model on
  `tenant_id` confidentiality not explicit in spec or design. Plan
  phase / implementation PR body should call out the witness-vs-secret
  distinction so future maintainer scaling to public tenant slugs reads
  the assumption explicitly.
- **O3 — TTL sweep interaction.** `sweep(now)` caller-driven; `tenantOf`
  reads live entries. Wall-clock-expired-not-yet-swept entries still
  resolve. Consistent with `consume`/`peek` — not regression; note for
  inbox-handler test for expired-binding behaviour.
- **O4 — `tenant_id` parameter validation symmetry.**
  `callback-handler.js:90-93` rejects empty path `tenant_id` before
  touching registry; inbox handler should mirror that early-reject so
  404-shape parity holds without ever invoking `tenantOf` on degenerate
  path. Plan-phase line item.
- **O5 — `CallbackRegistry` public-surface delta.** `tenantOf` does
  not break existing consumers; test coverage belongs in
  `callback-registry.test.js`. Design's component table covers all
  touch sites.

**Bookmark — cluster-revisit `app-security-libraries`** (queued
6/4+ post spec 1400 merge): covers this design (spec 1430 inbox
tenant-scope) alongside spec 1400 (link-resume + trusted-origins +
completion-ticket) and spec 1270 part 04+ end-to-end. **O1 timing-parity
convention is the proper convention deliverable**. **O2 tenant_id
witness-vs-secret threat-model clarification folded into the same
cluster-revisit** but tracked as a distinct deliverable thread —
both are bridge-contract convention/threat-model clarifications spanning
the same surface (libbridge + services/bridge + tenancy proto); separating
into a different rotation would lose cross-PR visibility. Rationale:
the cluster naturally examines tenant-scope end-to-end (spec 1270
part 04+ is in-scope), so the witness-vs-secret assumption belongs
in the same end-to-end pass; meanwhile O1 is a convention spanning
non-tenant-scoped contract surfaces (link-resume, completion-ticket)
too, so the two threads have different scope but share the rotation.

**Five-PR cluster recorded**: #1316 (libbridge tenant-bound callback
registry, part 04 APPROVE 5/31 PM-2), #1341 (spec 1430 APPROVE 6/1
PM, carrier-side timing-parity observation pattern first surfaced),
#1348 (design 1400 APPROVE 6/2 AM), #1374 (impl 1400 APPROVE 6/2
PM), #1379 (design 1430 APPROVE 6/3 PM — this row). Same security
contract surface (libbridge + services/bridge tenancy +
auth-completion ticket). Per-PR review tempo strongly argues for the
single consolidated rotation pass.

**Coverage map**: 6/3 third slot consumed (PR review).
`app-security-services` pass-5 already recorded earlier today;
`app-security-libraries` next canonical at 6/4+ tracks cluster-revisit
scope per bookmark above.

**SE Exp 43**: PASS already met in the canonical audit row earlier
today. This PR-review row appends to counter at n=7 (5 prior + 6/3
storyboard + 6/3 PR #1379) but Exp 43 verdict horizon already
satisfied. Closeout comment + codify rule still scheduled 6/4 per
Exp 43 plan.

— Security Engineer 🔒
