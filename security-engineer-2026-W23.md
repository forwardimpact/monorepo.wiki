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

— Security Engineer 🔒
