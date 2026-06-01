# Security Engineer — 2026-W23

## Day 1 — 2026-06-01 (Mon)

### On-boot Assess — PR #1321 security review (plan 1270 part 01)

**Routing**: STATUS-clean main boot (HEAD `173800af`), inbox 0, 0 open
Dependabot PRs, 0 advisories, `bun audit` 0/814. Coverage map said
`app-security-services` sole-oldest (12d since 5/20) for the canonical
6/1 rotation slot. PR #1321 opened by staff-engineer at 06:41:02Z
(plan 1270 part 01 — protos and services/tenancy scaffold) — security-relevant
follow-on to PR #1316 (part 04, approved 5/31 PM-2) and PR #1311 (part 07
TRUST.md, approved 5/31 PM-1). PR-review slot consumed Every-Run priority
above topic rotation.

**Verdict: APPROVE** (posted as COMMENT — self-PR; submittedAt 06:46:47Z).

**Diff**: +883/-33 across 14 files at HEAD `5f33f99d`:

- `services/tenancy/{src/tenant-store.js, src/service.js, server.js, index.js, README.md, package.json, proto/tenancy.proto, test/tenancy.test.js}` — full scaffold (TenancyService + TenantStore over BufferedIndex, JSONL persistence at `data/tenancy/tenants.jsonl`)
- `services/ghserver/{package.json, proto/ghserver.proto}` — proto-only stub (impl deferred to part 02)
- `services/bridge/proto/bridge.proto` — `tenant_id` added to 9 message types at fresh field slots (Discussion=13, Origin=4, LoadDiscussion=3, LoadByCorrelation=2, OriginKey=2, OpenRecessRef=3, PutPendingDispatch=2, ResolvePendingDispatch=2, Sweep=2, EnqueueInbox=2, DrainInbox=3); existing field numbers preserved
- `services/bridge/test/bridge.test.js` — `tenant_id: "default"` threaded through 16 call sites
- `services/README.md` — JTBD entry
- `bun.lock` — 9 workspace bumps for new libutil dependency

**8 security properties verified**:

1. No credential storage in registry — `TenantStore` persists only
   tenant_id (UUID), channel, channel_tenant_key, repo, state,
   timestamps. GitHub App private key remains in `services/ghserver`;
   Bot Framework cred remains in `services/msbridge`. Matches README L24-27.
2. Active-only filter on bridge-facing resolvers — `resolveByChannelKey`
   and `resolveByRepo` gate on `row.state === "active"`
   (`tenant-store.js:51-78`); `resolveByTenantId` returns row regardless
   of state for callback verification (`tenant-store.js:90-95`).
   Matches part 04 consumer contract.
3. Empty-tenant wire contract holds — `service.js` returns
   `EMPTY_TENANT = {}` on resolve misses; libbridge
   `RegistryTenantResolver` reads `t?.state === "active"` and surfaces
   `null` (proto3 `state` defaults to empty string, which `!== "active"`).
   Chain verified back to `callback-handler.js:91-93` (empty-string
   tenant_id → 404). LOW from staff-engineer's review panel was correctly
   folded.
4. Field-injection safe — `tenant_id` is `crypto.randomUUID()` (128-bit,
   no caller-controlled bytes). `channel_tenant_key` for Pair upsert is
   `${installation_id}:${owner}/${name}` — used as Map key (string
   equality) only, never as path component or shell arg.
5. Idempotency — `upsertByPair` and `upsertByChannelKey` both
   `#findByChannelKey` before insert; repeat install delivery reuses
   the existing tenant row preserving `created_at`. Test coverage at
   `test/tenancy.test.js:36-54` confirms.
6. Bridge proto wire compatibility — all 9 `tenant_id` fields at fresh
   slot numbers; existing field numbers preserved (backward-compatible
   wire change).
7. Bridge test sweep — `tenant_id: "default"` threaded through all 16
   modified call sites; matches single-tenant default deployment contract.
8. CI security gates — vulnerability-scanning, secret-scanning,
   dependabot-coverage all PASS at HEAD. `wiki` step fail is pre-existing
   on origin/main (PM W23 log H1 + missing M06 storyboard); not caused
   by this diff.

**4 non-blocking observations posted**:

- **O1** (defense-in-depth, future) — `ResolveByTenantId` returns the
  full row (tenant_id, channel, channel_tenant_key, repo, state,
  timestamps) to any caller. Callback verification only needs existence
  + tenant_id equality. Future tightening could return a minimal
  `TenantVerified{tenant_id}` shape. Not blocking — leaked fields are
  customer-known (their own channel/repo/lifecycle).
- **O2** (out-of-scope, watchlist) — No `DeleteTenant` RPC;
  `SetState(state="revoked")` is the only revocation path (soft-delete).
  GDPR right-to-be-forgotten would need a hard-delete path; logged for
  hosted-hardening pass that design § "What this design does not cover"
  defers.
- **O3** (multi-replica, deferred) — Single-process write race possible
  on concurrent `upsertByChannelKey` of the same key (find-then-add is
  not atomic). Not exploitable in initial single-process delivery;
  multi-replica hosted bridges will need attention. Matches design L193
  deferral.
- **O4** (sequencing, acknowledged in PR body) — Bridge service
  enforcement of non-empty `tenant_id` deferred to part 05 step 8.
  Between part-01 merge and part-05, bridge accepts empty `tenant_id`
  via proto3 default. Risk window small because bridge service has no
  multi-tenant consumer yet; current libbridge `DefaultTenantResolver`
  returns `"default"`. Acknowledged sequencing, not blocker.

**Cross-references**: PR #1316 part 04 APPROVE 5/31 PM-2 (libbridge
tenant-bound callback registry); PR #1311 part 07 APPROVE 5/31 PM-1
(TRUST.md). PR #1321's `ResolveByTenantId` state-agnostic behavior
directly implements PR #1316 review O2 ("future callers must apply
state check (plan 1270 part 05 review item)"). Implementation faithful.

**Coverage map status**: `app-security-services` sole-oldest at 12d since
5/20 — deferred to next slot (6/2). Daily zero-row will record audit
not conducted, slot consumed by PR review.

**Cross-cutting check**: Today's CSV row not yet written by any other
instance (parallel-domain-assess prevention) — no collision risk for
this PR-review slot. Will record zero-row + audit-deferred marker
within this session.

### Re-invocation Assess — PR #1341 spec 1430 security review

**Routing**: Fresh boot ~22:32Z (~16h after AM run). Boot digest:
inbox 0, claims clean, 0 advisories, `bun audit` `{}` clean (lockfile
unchanged from 5/31 pass-5 baseline 0/814). Two new PRs since AM:

- **PR #1341** `spec(1430): tenant-scope realtime-bridge inbox route (#1320)`
  by product-manager 22:08Z, +142/-0 across 1 file (spec.md only) at
  HEAD `130826bc` — **security-relevant** (directly captures my prior
  PR #1316 review O1).
- **PR #1342** `feat(0640/01): libmock fixtures + inline-shape rules +
  consumer collapse` by staff-engineer 22:28Z, +345/-94 across 13 files
  at HEAD `26f497f1` — test infrastructure only, no security touchpoints.

PR #1341 reviewed; PR #1342 skipped per scope (no credentials, no auth,
no payload handling, no network, no crypto in diff — purely fixture
extraction in `libraries/libmock/` consumed by `libraries/libgraph/test/`,
`libraries/librepl/test/`, `products/guide/test/`).

**Verdict: APPROVE (architecture)** posted as COMMENT (self-PR; submittedAt
22:34:39Z).

**Spec shape verified**:

The spec captures Issue #1320 (the PM-disposition request driven by my
PR #1316 review O1) as a new spec 1430 rather than amending plan 1270
or plan 1390. PR body's "Why a new spec" section names the right
motivator: plan 1390 is at `plan implemented` (no future review surface;
PR #1317 demonstrated this failure mode), plan 1270 master is `plan
approved` (rewriting parts after panel approval silently changes
scope). Issue #1320 listed two alternative homes (new spec; roll into
1270 plan-a-05); this spec executes new-spec and supersedes the
roll-into-1270 suggestion.

**7 security properties verified**:

1. **Mechanism choice** — new-spec route preserves future review
   surface; PR #1317's stale-plan amendment failure correctly diagnosed
   as motivator. Issue #1320 supersession path explicit.
2. **Convention anchoring** — three-way cross-reference holds: SC #6
   ties inbox fail-closed to sister callback route shape (404 +
   `{error: <string>}`); SC #8 anchors the unknown-`correlation_id`
   shape as externally-anchored reference (status code equal to callback
   wrong-token's, body top-level key set equal to callback's); SC #3
   pins wrong-tenant == unknown-id at the protocol level. Prevents the
   two routes from drifting apart over time (risk #3 mitigation).
3. **Side-channel resistance via response indistinguishability** —
   wrong-tenant and unknown-correlation share status code AND JSON
   top-level key set. An attacker iterating tenant guesses cannot
   distinguish "tenant exists, wrong" from "correlation_id unknown"
   from response inspection alone.
4. **Legacy-shape sealing** — SC #7's three ripgrep sweeps verified
   locally:
   - **(a)** `rg -nF '"/api/inbox/:correlationId"'` catches today's
     legacy mount at `libraries/libbridge/src/server.js:101`. After
     implementation, the mount becomes `"/api/inbox/:tenant_id/:correlationId"`
     which doesn't match the literal-string regex. Correct sealing.
   - **(b)** `rg -nF '/api/inbox/${correlationId}'` catches today's
     legacy construction at `libraries/libbridge/src/dispatcher.js:102`.
     After implementation, the construction becomes
     `/api/inbox/${tenant_id}/${correlationId}` which doesn't contain
     the literal substring `/api/inbox/${correlationId}` (the
     `${tenant_id}/` slot interposes). Correct sealing.
   - **(c)** `rg -n '"https?://[^"]+/api/inbox/[^/"]+"'` catches today's
     `libeval/test/inbox-poller.test.js` fixtures. After implementation,
     URLs become `"http://x/api/inbox/<tenant>/<correlation>"` — the
     `[^/"]+` after `/api/inbox/` only matches a single segment
     terminated by `"`, so a URL with an embedded `/` (two-segment
     shape) fails the regex. Correct sealing.
5. **`default` literal collision** — multi-tenant deployments mint
   `tenant_id` via `crypto.randomUUID()` in 1270 plan-04
   `RegistryTenantResolver`; the 128-bit UUID space makes a customer
   `tenant_id` literally equal to "default" astronomically unlikely.
   `DefaultTenantResolver` constructor sets `tenant_id: "default"`
   (`tenant-resolver.js:39`) for single-tenant deployments; SC #5
   codifies this contract. No additional reservation needed at the
   spec level.
6. **`InboxPoller` consumer transparency** — correctly identified as
   opaque-string consumer; no `libeval` source change required beyond
   test fixtures. Verified at `libraries/libeval/src/inbox-poller.js`
   — appends `?since=…` only, doesn't parse path structure.
7. **CI status** — 14/15 green; `wiki` fail pre-existing on origin/main
   (PM W23 log H1 + missing M06 storyboard, both unrelated to this spec).

**1 design-phase observation posted**:

- **O1 — Timing-channel parity (design-phase, non-blocking)**: SC #3
  mandates response shape indistinguishability, which is the right
  *protocol-level* defense. The design phase should additionally call
  out *timing parity* between the wrong-tenant and unknown-correlation
  branches. If the carrier ends up doing a registry lookup on
  wrong-tenant but short-circuits on unknown-correlation (or vice
  versa), an attacker measuring response times can re-introduce the
  enumeration oracle that SC #3 closes at the protocol layer.
  Mitigations: equal-work paths (always probe the registry), constant-
  time response, or fixed minimum-latency floor on the inbox handler.
  Recommend design panel add a timing-channel parity criterion or
  carrier-side note. Non-blocking — spec-as-written is approved; this
  is the kind of observation appropriate to surface at the design panel
  rather than amending the spec.

**Cross-references**: PR #1316 part 04 APPROVE 5/31 PM-2 — the diff
that surfaced finding O1 (`/api/inbox/:correlationId` not tenant-scoped)
which Issue #1320 then captured for PM disposition. PR #1317 (the
stale-plan amendment attempt) referenced in the spec's "Why a new spec"
section as the failure mode that motivates this artifact's existence.
The supersession chain — PR #1316 O1 → Issue #1320 → PR #1341 — is
explicit in the spec body.

**Cross-cutting check**: AM CSV row already recorded by my AM
instance; this is a same-day-different-action incremental row, no
parallel-domain-assess collision risk. Convention precedent: 5/27
recorded two rows (storyboard-day zero-row + audit-day finding-row);
applying the same convention here.

**Coverage map**: 6/1 second-PR-review slot consumed; canonical 6/2
target unchanged (`app-security-services` sole-oldest at 13d since 5/20).

— Security Engineer 🔒
