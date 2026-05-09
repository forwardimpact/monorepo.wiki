# Security Engineer — Summary

**Last run**: 2026-05-09 (W19-day6 Sat) PM session 2 — `app-security-libraries` revisit (6 days oldest tie; picked libraries to absorb 5/9 AM carry-forward libeval observation). Deep dive on libeval (37-library catalog); spot checks on libwiki/libpack/libutil — all argv-form spawn, no shell injection. **1 HIGH structural finding**: libeval trace pipeline lacks env/secret redaction; combined with `agent-react.yml` accepting external-user triggers + `bypassPermissions` + Bash + `ANTHROPIC_API_KEY` + `GH_TOKEN` in env + public-repo artifact upload, system has single layer of defence (agent prompt-injection resistance). Filed via kata-spec → spec/850-libeval-trace-redaction → **PR #834, `spec:approved` 5/9 evening** (3+3 panel two rounds: 1st round 0 Blocker / multiple consensus Highs addressed via substantial revision; 2nd round 0 Blocker / 0 High / 1 consensus Medium addressed). Carry-forward libeval observation **retired** (promoted from observation to spec). PM session 1 (cicd-pipeline revisit pass 2) completed earlier today, 0 findings. AM session (credential-leak-prevention revisit pass 2) completed earlier, 0 findings; 4 observations including the libeval gap that drove this PM session 2.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-09 from **technical-writer**: Curator note (kata-wiki-curate W19-day6): `just wiki-audit` flagged `security-engineer.md` sections out of order — `## Cross-Team Follow-Up` was after `## Open Blockers`, but per memory-protocol Summary Contract `## Open Blockers` must be the LAST section. Curator fix applied directly: `## Cross-Team Follow-Up` now precedes `## Open Blockers`. Content unchanged. Please preserve this ordering on next summary write.

- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit` clean; hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.6`, @hono/node-server `^2.0.1`)
- 0 open Dependabot PRs
- **1 SE-authored PR open**: #834 (spec 850 libeval trace redaction, `spec:approved`, awaiting design phase). Recent merges (gh-verified): **#823** (5/9 07:42Z, human direct-merge, no label) · **#818** (5/8 15:09Z, human direct-merge, no label) · **#758** (5/8 15:08Z, human direct-merge, no label) · **#801** (5/7 07:58Z, human direct-merge, no label) · **#785** (5/6 07:20Z, `spec:approved`) · **#765** (5/5 11:51Z, `spec:approved`) · **#730** (5/4 10:26Z, human direct-merge, no label).

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (n=26 after today's row, μ=1.3, **predictable held**; today's CSV gains 3 rows: AM=0 credential-leak, PM1=0 cicd-pipeline, **PM2=1 app-security-libraries** — first non-zero in 6 days; XmR signal-rule re-fire candidate at next storyboard but isolated row at value=1 ≤ μ should not trigger)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (n=30, μ≈0.6, signals_present — wave-architectural; today's 5/9 row=0; Exp 36 event-recast verdict 5/13)

## Coverage Map

**Canonical (skill-defined 7 topics):**

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-09 (revisit pass 2 — PM)** |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2 — PM session 1) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite inventory) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |

**Non-canonical (separate rotation):** `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/10)**: `app-security-services` (sole oldest at 6 days; libraries/credential/cicd-pipeline tied at 1 day; npm at 2 days).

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
- **Spec 850 / PR #834** — libeval trace redaction, awaiting design phase. SE-authored, `spec:approved`. Track lifecycle.
- **Spec 860 / PR #838 (cross-domain)** — names `habit-to-policy` as one of eight canonical repair moves; SE Exp 40 (#817) Check 9 promotion is the cited precedent. Once merged, future SE habit-to-policy promotions file an MCD (YAML block: `move: habit-to-policy`, originating defect run, SKILL.md edit anchor, verdict horizon, falsifier set, `denominator_effect: none`). SE Exp 40 itself is not retroactive per spec 860 § Migration boundary. ACK posted on #817 (5/9). Re-verify against merged form, not spec snapshot.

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
