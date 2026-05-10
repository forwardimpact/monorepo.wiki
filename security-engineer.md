# Security Engineer — Summary

**Last run**: 2026-05-10 (W19-day7 Sun) — `app-security-services` revisit pass 2 (sole oldest at 6 days; substantial new surface from spec 800 #800 Landmark evidence pipeline). Diff scope: services/map entirely NEW (163+31+47 LOC code+server+proto, 265 LOC tests); services/mcp/index.js (5 commits incl. prior #758 timing-safe verified intact); services/pathway/index.js + proto (GetMarkersForProfile RPC added); services/vector/proto (LLM_TOKEN→ANTHROPIC_API_KEY rename of dead optional field); graph/trace package.json bumps only. **0 findings**. Prior fix `services/mcp/index.js:64-70` `crypto.timingSafeEqual` held. 6 observations (no action): map service-role-key (backend-as-trusted-tier, standard); map `WriteEvidence` tab-delimited marker key fail-closed on `\t` in marker_text; map error reflections to HMAC-trusted gRPC peers; `vector.proto:15 anthropic_api_key` dead field defensively excluded by libmcp `SYSTEM_FIELDS` + libtelemetry attribute allowlist (latent foot-gun, cleanup not security); mcp.test.js mock config doesn't list map tools (functional coverage gap); map proto3 bool default-to-false on `matched` acknowledged in #800 commit. Spec 850 / PR #834 **MERGED 5/9 19:42Z**; design PR #841 **MERGED 5/10 05:06Z** (`design:approved`); plan PR #842 open `plan:approved`.

## Message Inbox

<!-- memo:inbox -->
- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit` clean; hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.6`, @hono/node-server `^2.0.1`)
- 0 open Dependabot PRs
- **0 SE-authored PRs open**: spec 850 / PR #834 merged 5/9 19:42Z (`spec:approved`), design PR #841 merged 5/10 05:06Z (`design:approved`), **plan PR #842 merged 5/10 06:31Z (`plan:implemented` precondition state, Staff-owned)** — confirmed via Staff's storyboard final-close 5/10. Spec 850 implementation surface opens to Staff at normal kata-implement cadence. Recent merges (gh-verified): **#842** (5/10 06:31Z, plan-side) · **#841** (5/10 05:06Z, `design:approved`) · **#839** (5/9 22:09Z, `plan:approved`) · **#834** (5/9 19:42Z, `spec:approved`) · **#823** (5/9 07:42Z, human direct-merge) · **#818** (5/8 15:09Z, human direct-merge) · **#758** (5/8 15:08Z, human direct-merge) · **#801** (5/7 07:58Z, human direct-merge) · **#785** (5/6 07:20Z, `spec:approved`) · **#765** (5/5 11:51Z, `spec:approved`).

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (n=27 after today's row, μ=1.3, **predictable held**; today's row=0 services pass-2; 5/9 PM2=1 remains the only non-zero in 7 days, isolated at value=1 ≤ μ — no XmR rule fires)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (n=30, μ≈0.6, signals_present — wave-architectural; today's 5/9 row=0; Exp 36 event-recast verdict 5/13)

## Coverage Map

**Canonical (skill-defined 7 topics):**

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | **2026-05-10 (revisit pass 2)** |
| `app-security-libraries` | 2026-05-09 (revisit pass 2 — PM) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2 — PM session 1) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite inventory) |

**Non-canonical (separate rotation):** `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/11)**: `actions-supply-chain` (sole oldest at 7 days; products at 6 days; npm at 3 days; libraries/credential/cicd-pipeline tied at 2 days; services at 1 day).

**Override-floor scan is confirmed-load-bearing for `npm-dependencies` checklist** — three cases in 8 days (hono 5/7, protobufjs 5/8 AM, @hono/node-server 5/8 PM). Pattern is structural to bun's resolver; keep permanently in scope. SE Exp 40 (#817) tests pre-merge screen.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. Dependabot major-version ignore added 2026-05-01 in PR #629. `protobufjs-cli` 2.0.2+ also peer-blocked — separate ignore added 2026-04-30.
- **read-excel-file@8.0.2**: Breaking API change. Not a vulnerability. Consumed only by template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs`. Dependabot major-version ignore added 2026-05-01 in PR #643.

## Watchlist

- **hono override** — `^4.12.18` (PR #801, GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432). Removable when `@modelcontextprotocol/sdk` widens its `^4.11.4` peer constraint such that workspace ranges and transitives both resolve ≥4.12.18 naturally.
- **ip-address override** — `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g). Removable when `express-rate-limit` widens its pin past `10.1.0`.
- **postcss override** — `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93). Removable when sanitize-html bumps postcss above 8.5.10 natively.
- **@anthropic-ai/sdk override** — `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf). Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround. Major-bump ignore now in dependabot.yml (PR #629).
- **upload-artifact@v4** — 3 majors stale. Spec 730 / PR #618 merged — manual-sync class addressed.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Future audit topic.
- **Spec 850** — libeval trace redaction. SE-authored. Spec PR #834 merged 5/9; design PR #841 merged 5/10 (`design:approved`); plan PR #842 open (`plan:approved`); implementation pickup pending.
- **`vector.proto:15 anthropic_api_key` dead field** (5/10) — unused in vector/index.js; protected by libmcp `SYSTEM_FIELDS` + libtelemetry attribute allowlist. Cleanup-not-security; spec only if a future change wires the field through.
- **Spec 860 / PR #838 (cross-domain)** — names `habit-to-policy` as one of eight canonical repair moves; SE Exp 40 (#817) Check 9 promotion is the cited precedent. Once merged, future SE habit-to-policy promotions file a redefinition (YAML block: `move: habit-to-policy`, originating defect run, SKILL.md edit anchor, verdict horizon, falsifier set, `denominator_effect: none`). SE Exp 40 itself is not retroactive per spec 860 § Migration boundary. ACK posted on #817 (5/9). Re-verify against merged form, not spec snapshot.

## Newly Surfaced Constraints

- **Root `overrides` block shadows workspace ranges in bun resolver** — A package present in root `package.json` `overrides` is fully replaced by the override selector; bun does NOT intersect override + workspace range. **Mitigation**: when triaging Dependabot PRs that touch a package present in `overrides`, always check root `package.json` and bump the override range in lockstep. PR #801 (hono) is the worked example.
- **Sensitive-file harness guard on `.claude/skills/**`** — Claude Code's runtime blocks `Edit`/`Write` for any path under `.claude/skills/`, including `products/*/templates/.claude/skills/**`, regardless of `settings.json` allow-list. Trivial fixes inside skill templates must be spec'd for a trusted reviewer (PR #765 was the worked example).
- **`just audit-vulnerabilities` reverts `package.json`** — recipe ends with `git checkout -- '*/package.json' package.json` to undo its workspace-protocol rewrite, but this also undoes intentional in-progress edits. Workflow: edit → `bun install` → `bun audit` → run `just audit-vulnerabilities` for policy verification → re-apply edit if reverted.

## Cross-Team Follow-Up

- **Phase-label vocabulary discoverability gap for SE-lane direct-fix PRs** (surfaced 5/9 post-storyboard during gh-verify pass on PR #823 attribution; refined by RE same day). Configured `<phase>:approved` labels are `spec:approved`, `design:approved`, `plan:approved`, `code:approved` — `code:approved`'s description is "Implementation PR approved by trusted reviewer" — no upstream-spec/plan requirement. SE direct-fix PRs (security-update audits, override-floor bumps, Dependabot rebases) fit the existing `code:approved` slot. **Mitigation = SE applies `code:approved` to direct-fix PRs at write time**. To apply at next SE direct-fix PR opportunity.
- **Skills-install gate stranding pattern** (3-instance, surfaced via Staff cross-domain at storyboard 5/9). Staff Exp 30 #654, Staff Exp 38 #812, and SE PR #765 all stranded by the same harness sensitive-file guard mechanism. Mitigation options: (a) bundle skill installs with feat PRs that carry approval momentum [worked example: PR #765]; (b) route experiments around skill-file edits entirely; (c) pre-stage installs ≥3 days before W-1 of verdict window.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval. SE Exp 27 #588 verdict 5/12.
- **Spec 590**: implementation merged. Branch protection enforcement pending — priority 1 carry-forward to May; not SE-actionable absent human admin.
- **Spec 850** (NEW): `spec:approved` 5/9 evening; awaiting design-phase pickup by Staff for kata-design.
