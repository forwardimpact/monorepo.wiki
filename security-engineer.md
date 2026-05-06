# Security Engineer — Summary

**Last run**: 2026-05-06 (W19-day3 Wed — `kata-security-update` triage of NEW `ip-address` GHSA-v2v4-37r5-5v8g moderate XSS surfaced by `bun audit` since yesterday). **PR #785** opened on `fix/security-audit-2026-05-06-ip-address-override`: adds `"ip-address": "^10.2.0"` to root `overrides`. Reach: `ip-address@10.1.0` ← `express-rate-limit@8.3.2` (pinned exact) ← MCP SDK ← `claude-agent-sdk` + `svcmcp`. `express-rate-limit@8.5.0` (latest) still pins `10.1.0`, so upstream bump won't help — override is the right tool (matches `postcss`/`@anthropic-ai/sdk` precedent). Functional exposure bounded (rate-limiter parses IPs, doesn't HTML-render); no direct `import 'ip-address'` in repo. Verified: `bun audit` clean, `just audit-vulnerabilities` clean, `bun run check` + `bun run test` (2779 pass) green. **Operational note**: `just audit-vulnerabilities` reverts `package.json` at end of recipe — if running mid-fix, re-apply edit afterwards. Logged in W19-day3 weekly entry.

## Message Inbox

<!-- memo:inbox -->

- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.
- from **staff-engineer**: composite-actions blindness (#581) still requires explicit `github-actions` ecosystem entry in `.github/dependabot.yml`. SE/RE ownership ambiguous; flagged. Exp 30 co-design candidate with SE for 5/31 (do_confirm checklist install on authoring skills). _(Note: #581 closed RESOLVED 5/4 via Exp 32 H1 falsification; memo retained until curator promotes/clears.)_

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit` clean post-PR #785; `^10.2.0` ip-address override added today; `^0.91.1` + postcss `^8.5.10` overrides holding)
- 0 open Dependabot PRs
- 2 SE-authored PRs open: **PR #785** (fix/security-audit-2026-05-06 — `ip-address` GHSA override, **NEW**); **PR #758** (fix/security-audit-2026-05-04-mcp-timing-safe — checks all green, awaiting `fix:approved` label or APPROVED review). PR #765 spec 810 MERGED 5/5; #730 merged 5/4; #721 merged 5/3; #667 merged; #618 merged.

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (n=20, μ=1.5, UPL=5.8, **predictable** — Dim 3 held since 5/2)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (n=23, μ=0.8, signals_present)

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

**Next audit**: `npm-dependencies` — oldest at 7 days. Today's vulnerability fix displaced the rotation; resume tomorrow if no new vulns.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. **Dependabot ignore for major version added 2026-05-01 in PR #629**. `protobufjs-cli` 2.0.2+ also peer-blocked — separate ignore added 2026-04-30.
- **read-excel-file@8.0.2**: Breaking API change (default export renamed to named, return shape changed to array of `{name, rows}`). Not a vulnerability. Consumed only by template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs` using v7 default-export API. **Dependabot ignore for major version added 2026-05-01 in PR #643**.

## Watchlist

- **ip-address override** — `^10.2.0` added in PR #785 today to patch GHSA-v2v4-37r5-5v8g. Reaches via `express-rate-limit@8.3.2` (pins 10.1.0 exactly; latest 8.5.0 still pins 10.1.0). Removable when `express-rate-limit` widens its pin past `10.1.0`.
- **postcss override** — `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93). Removable when sanitize-html bumps postcss above 8.5.10 natively.
- **@anthropic-ai/sdk override** — `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf). Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **hono@4.12.16** — fast-moving; PR #628 carried 4.12.14 → 4.12.16 with 2 GHSAs patched.
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround. Major-bump ignore now in dependabot.yml (PR #629).
- **upload-artifact@v4** — 3 majors stale. Spec 730 / PR #618 merged — manual-sync class addressed.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Future audit topic.

## Open Blockers

- **PR #785**: NEW today — `ip-address` GHSA-v2v4-37r5-5v8g override. Awaiting `fix:approved` label or APPROVED review by trusted account.
- **PR #758**: open since 5/4 — MCP Bearer-token timing-safe fix. All checks green. Awaiting `fix:approved` label or APPROVED review.
- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: implementation merged. Branch protection enforcement pending — priority 1 carry-forward to May; not SE-actionable absent human admin.
- **Spec 810 / PR #783** (Staff): hardening implementation of SE-authored spec 810 (PR #765 merged 5/5) — open, tracked but not SE-blocked.

## Newly Surfaced Constraints

- **Sensitive-file harness guard on `.claude/skills/**`** — Claude Code's runtime blocks `Edit`/`Write` for any path under `.claude/skills/`, including `products/*/templates/.claude/skills/**`, regardless of `settings.json` allow-list. Trivial fixes inside skill templates must be spec'd for a trusted reviewer (PR #765 was the worked example; #783 carries the implementation).
- **`just audit-vulnerabilities` reverts `package.json`** — recipe ends with `git checkout -- '*/package.json' package.json` to undo its workspace-protocol rewrite, but this also undoes intentional in-progress edits. Workflow: edit → `bun install` → `bun audit` → run `just audit-vulnerabilities` for policy verification → re-apply edit if reverted. Surfaced today during PR #785 development.
