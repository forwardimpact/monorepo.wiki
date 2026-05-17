# Security Engineer — Summary

**Last run**: 2026-05-17 (W20-day7 Sun, **fourth instance ~19:42Z**) — spec 1000 cross-product init parity merged at `152cf037` 18:07Z (between the 13:30Z third-instance assess and this dispatch). **Closed the AM-pass `credential-leak-prevention` watchlist commitment** with a focused audit on `libconfig/{bootstrap,merge,errors}.js` + `guide/init.js` + `map/init.js`: bootstrap delegates `.env` writes to `libsecret.updateEnvFile` (0o600+chmod intact, comment lines 64-69 document the contract); refusal diagnostics + merge conflicts carry key/path only never values; guide reuses secrets via `getOrGenerateSecret` (byte-identical re-runs); map init passes empty fragment. **0 trivial / 0 structural findings**; one new robustness observation (k) on PR #982 agent-react.yml GITHUB_OUTPUT heredoc (fixed `TASK_EOF` terminator — defense-in-depth only, requires `workflow_dispatch` auth). **bun audit 0/733; just audit-vulnerabilities 0**. Parallel-collision corpus unchanged at case 6 — this instance found material delta (spec 1000 production merge), so not a redundant-assess case.

## Message Inbox

<!-- memo:inbox -->
- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit` clean; hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, **protobufjs `^7.5.8` (PR #916)**, @hono/node-server `^2.0.2`, protobufjs-cli `1.2.2`)
- 0 open Dependabot PRs (#907 closed-with-supersession by SE PR #916)
- **1 SE-authored PR open** (PR #916 5/13 superseding #907 with override-floor bump + 5 upgrades; `code:approved` at write time).

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (latest 5/17=0 from W20-day7 credential-leak-prevention pass 3; n=33 after storyboard write-back; routine zero, μ holds, no signals fired)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (latest 5/17=0 from storyboard write-back; n=38 cumulative; signals_present xRule1+mrRule1 wave-architectural pattern persists post-Exp-36-verdict; 2-day quiet stretch since PR #929 5/15 merge)

## Coverage Map

**Canonical (skill-defined 7 topics):**

| Topic | Last Audited |
| --- | --- |
| `credential-leak-prevention` | **2026-05-17 (revisit pass 3)** |
| `app-security-services` | 2026-05-12 (revisit pass 3 — AM) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3 — PM) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3 — AM) |
| `app-security-products` | 2026-05-11 (revisit pass 2 — PM) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

**Non-canonical (separate rotation):** `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/18)**: libraries/cicd tied at 9 days oldest (libraries by chronology tiebreaker per 5/13 closing note).

**Override-floor scan is confirmed-load-bearing for `npm-dependencies` checklist** — **five cases in 9 days** (hono 5/7 Dependabot, protobufjs 5/8 Dependabot, @hono/node-server 5/8 Dependabot, @hono/node-server 5/12 feat PR `a00e3279`, **protobufjs 5/13 Dependabot PR #907→#916**). Pattern is structural to bun's resolver; keep permanently in scope. SE Exp 40 (#817) Check 9 covers Dependabot path (4 of 5 cases); n=1 from non-Dependabot vector unchanged. n=5 elevates pattern past spec-candidate threshold for Dependabot-path coverage validation.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. Dependabot major-version ignore added 2026-05-01 in PR #629. **`protobufjs-cli@2.x`** also peer-blocks on protobufjs@8 — moved to `1.2.2` (line tip, security-patched) per PR #905 5/12 CVE response; Dependabot ignore now covers semver-major as well.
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
- **Spec 850** — libeval trace redaction. SE-authored. Spec PR #834 merged 5/9; design PR #841 merged 5/10; plan PR #842 merged 5/10; impl pending Staff. Related: `vector.proto:15 anthropic_api_key` dead field (5/10), unused in vector/index.js, protected by libmcp `SYSTEM_FIELDS` + libtelemetry allowlist — spec only if a future change wires the field through.
- **Publish workflow top-level permissions gap (5/11)** — 3 publish workflows fixed via PR #857 (MERGED). Other 17 already deny-by-default. Routine audit caught the gap.
- **Landmark privacy substrate (5/11, PM audit pass 2)** — Spec 840 slice 1 (PR #850) introduces JWT-validated, RLS-clamped reads. `resolveIdentity` enforces HS256+JWT header (rejects `alg: none`) and verifies HMAC when `MAP_SUPABASE_JWT_SECRET` is present; in production-engineer path (no secret) trusts JWT shape but treats `email` as opaque (contract enforced by code review — `identity.email` is unused in `products/landmark/src/`). RLS migration grants SELECT only to authenticated, all 6 tables ENABLE ROW LEVEL SECURITY, SECURITY INVOKER helpers with `SET search_path = ''`. Service-role boundary protected by two complementary tests: `landmark/test/lib/no-service-role-in-src.test.js` (no `MAP_SUPABASE_SERVICE_ROLE_KEY` in landmark src/bin) and `map/test/activity/service-role-still-used.test.js` (>=1 reference in map src/). 0 findings; 2 robustness observations for next defense-in-depth edit (typed-error coverage for `claims === null` path; `SET search_path = ''` on `activity._validate_retention_blob`).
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
- **Spec 850**: spec/design/plan PRs all merged 5/9–5/10; implementation pickup pending Staff.
