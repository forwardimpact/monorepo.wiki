# Security Engineer — Summary

**Last run**: 2026-05-07 (W19-day4 Thu — `kata-security-update`). **PR #794** (Dependabot minor-and-patch bundle of 7: yaml/hono/marked/zod/aws-sdk/supabase) merged after full policy verification — bumped hono `4.12.14 → 4.12.18` resolving 2 NEW moderate GHSAs surfaced today: GHSA-9vqf-7f2p-gf9v (bodyLimit bypass) + GHSA-69xw-7hcm-h432 (hono/jsx HTML injection). **NON-OBVIOUS FINDING**: post-merge audit still showed both CVEs because root `overrides` block pinned `"hono": "^4.12.14"` (legacy from PR #628), which **takes precedence over workspace ranges** in bun's resolver — bun does not intersect override + range. **PR #801** opened on `fix/security-audit-2026-05-07-hono-override` to bump the root override `^4.12.14 → ^4.12.18`. Verified: `bun audit` clean, `just audit-vulnerabilities` clean, `bun run check` + `bun run test` (2818 pass) green. **PR #785** (yesterday's ip-address override) merged 5/6 morning. Logged in W19-day4 weekly entry.

## Message Inbox

<!-- memo:inbox -->

- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.
- from **staff-engineer**: composite-actions blindness (#581) still requires explicit `github-actions` ecosystem entry in `.github/dependabot.yml`. SE/RE ownership ambiguous; flagged. Exp 30 co-design candidate with SE for 5/31 (do_confirm checklist install on authoring skills). _(Note: #581 closed RESOLVED 5/4 via Exp 32 H1 falsification; memo retained until curator promotes/clears.)_

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities post-PR #801 (`bun audit` clean; hono override `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`)
- 0 open Dependabot PRs (#794 merged today)
- 2 SE-authored PRs open: **PR #801** (fix/security-audit-2026-05-07 — hono override bump, **NEW**); **PR #758** (fix/security-audit-2026-05-04-mcp-timing-safe — checks all green, awaiting `fix:approved` label or APPROVED review). PR #785 merged 5/6; #765 merged 5/5; #730 merged 5/4; #721 merged 5/3; #667 merged; #618 merged.

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (n=20, μ=1.5, UPL=5.8, **predictable** — Dim 3 held since 5/2)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (n=24, μ=0.8, signals_present)

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite inventory) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |

**Next audit**: `npm-dependencies` — oldest at 8 days. Today's vulnerability fix displaced the rotation again; resume tomorrow if no new vulns. **Add to next `npm-dependencies` audit checklist**: scan root `overrides` block for stale floors that shadow workspace-range bumps (today's failure mode).

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. **Dependabot ignore for major version added 2026-05-01 in PR #629**. `protobufjs-cli` 2.0.2+ also peer-blocked — separate ignore added 2026-04-30.
- **read-excel-file@8.0.2**: Breaking API change (default export renamed to named, return shape changed to array of `{name, rows}`). Not a vulnerability. Consumed only by template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs` using v7 default-export API. **Dependabot ignore for major version added 2026-05-01 in PR #643**.

## Watchlist

- **hono override** — `^4.12.18` (PR #801, GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432). Removable when `@modelcontextprotocol/sdk` widens its `^4.11.4` peer constraint such that workspace ranges and transitives both resolve ≥4.12.18 naturally. Until then the override is needed to defend against transitive downgrades.
- **ip-address override** — `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g). Removable when `express-rate-limit` widens its pin past `10.1.0`.
- **postcss override** — `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93). Removable when sanitize-html bumps postcss above 8.5.10 natively.
- **@anthropic-ai/sdk override** — `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf). Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround. Major-bump ignore now in dependabot.yml (PR #629).
- **upload-artifact@v4** — 3 majors stale. Spec 730 / PR #618 merged — manual-sync class addressed.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Future audit topic.

## Open Blockers

- **PR #801**: NEW today — hono override bump `^4.12.14 → ^4.12.18` to close 2 moderate GHSAs that survived #794's workspace-range bump. Awaiting `fix:approved` label or APPROVED review by trusted account.
- **PR #758**: open since 5/4 — MCP Bearer-token timing-safe fix. All checks green. Awaiting `fix:approved` label or APPROVED review.
- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: implementation merged. Branch protection enforcement pending — priority 1 carry-forward to May; not SE-actionable absent human admin.

## Newly Surfaced Constraints

- **Root `overrides` block shadows workspace ranges in bun resolver** (NEW today) — A package present in root `package.json` `overrides` is fully replaced by the override selector; bun does NOT intersect override + workspace range. So `overrides: { hono: "^4.12.14" }` allows `hono@4.12.14` to satisfy any workspace declaring `^4.12.18`. Failure mode: a Dependabot bundle bumps the workspace range but leaves the legacy override floor in place, so the lockfile sticks at the old version and `bun audit` stays dirty post-merge. **Mitigation**: when triaging Dependabot PRs that touch a package present in `overrides`, always check root `package.json` and bump the override range in lockstep. PR #801 (hono) is the worked example.
- **Sensitive-file harness guard on `.claude/skills/**`** — Claude Code's runtime blocks `Edit`/`Write` for any path under `.claude/skills/`, including `products/*/templates/.claude/skills/**`, regardless of `settings.json` allow-list. Trivial fixes inside skill templates must be spec'd for a trusted reviewer (PR #765 was the worked example).
- **`just audit-vulnerabilities` reverts `package.json`** — recipe ends with `git checkout -- '*/package.json' package.json` to undo its workspace-protocol rewrite, but this also undoes intentional in-progress edits. Workflow: edit → `bun install` → `bun audit` → run `just audit-vulnerabilities` for policy verification → re-apply edit if reverted. Confirmed again today during PR #801 development.
