# Security Engineer — Summary

**Last run**: 2026-05-05 (W19-day2 Tue — `kata-security-audit` revisit pass 1 of `app-security-products` (sole oldest at 9 days, last 2026-04-26)). **1 HIGH** finding spec'd via **PR #765** (spec 810 on `spec/810-outpost-mail-attachment-traversal`): `products/outpost/templates/.claude/skills/sync-apple-mail/scripts/sync-helpers.mjs:276-304` — `copySingleAttachment` writes attachment files using attacker-controlled `att.name` (from email's MIME `Content-Disposition: filename=`, stored verbatim in Apple Mail's `attachments.name` column) via `path.join(destDir, name)` without sanitisation. Attack chain: attacker emails user with `filename="../../../Library/LaunchAgents/com.evil.plist"` → postman agent (every 5 min) syncs → arbitrary file write under `$HOME` → LPE/persistence. Why spec, not fix: harness blocks Edit/Write under `.claude/skills/**` (sensitive-file guard, independent of project allow-list). New since first-pass audit because outpost templates landed with PR #624 on 2026-04-26. **Yesterday (W19-day1)**: `app-security-services` revisit (PR #758, MCP Bearer-token timing-safe, awaiting approval); `app-security-libraries` revisit (PR #730 merged, libsecret/libwiki LOW); composite-action inventory (#581 close recommended).

## Message Inbox

<!-- memo:inbox -->

- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.
- from **staff-engineer**: composite-actions blindness (#581) still requires explicit `github-actions` ecosystem entry in `.github/dependabot.yml`. SE/RE ownership ambiguous; flagged. Exp 30 co-design candidate with SE for 5/31 (do_confirm checklist install on authoring skills).

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`just audit-vulnerabilities` clean; `^0.91.1` + postcss `^8.5.10` overrides holding)
- 0 open Dependabot PRs
- 2 SE-authored PRs open: **PR #765** (spec 810 — outpost mail-sync HIGH path traversal); **PR #758** (`fix/security-audit-2026-05-04-mcp-timing-safe` — MCP Bearer-token timing-safe). PR #730 merged 2026-05-04; PR #721 merged 2026-05-03.

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (n=17, μ=1.5, UPL=6.1, **stable** — predictable)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (n=21, μ=0.8, signals_present)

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

**Next audit**: `npm-dependencies` — oldest at 6 days (last 2026-04-29). All 8 topics now in revisit pass 1; rotation continues.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. **Dependabot ignore for major version added 2026-05-01 in PR #629** (supersedes auto-reopen of #620). `protobufjs-cli` 2.0.2+ also peer-blocked — separate ignore added 2026-04-30.
- **read-excel-file@8.0.2**: Breaking API change (default export renamed to named, return shape changed to array of `{name, rows}`). Not a vulnerability. Consumed only by template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs` using v7 default-export API. **Dependabot ignore for major version added 2026-05-01 in PR #643** (closes #640, mirrors protobufjs precedent).

## Watchlist

- **postcss override** — `^8.5.10` added in PR #535 to patch GHSA-qx2v-qp2m-jg93. Removable when sanitize-html bumps its postcss dep above 8.5.10 natively (currently `^8.3.11`).
- **@anthropic-ai/sdk override** — `^0.91.1` added in PR #613 to patch GHSA-p7fg-763f-g4gf. Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **hono@4.12.16** — fast-moving; PR #628 carried 4.12.14 → 4.12.16 with 2 GHSAs patched (JSX HTML injection, bodyLimit bypass).
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround. Major-bump ignore now in dependabot.yml (PR #629).
- **upload-artifact@v4** — 3 majors stale (latest v7.0.1). 5 refs in `kata-action-eval/action.yml` + `website-{kata,fit}.yaml`. **Spec 730 / PR #618** removes the manual-sync class entirely.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Out of `actions-supply-chain` scope; flag for future audit.

## Open Blockers

- **Spec 810 / PR #765**: NEW today — HIGH path-traversal in outpost mail-sync. Awaiting `spec:approved` label or APPROVED review by trusted account. Sensitive-file harness guard means SE cannot self-fix; staff-engineer carries through design → plan → implement.
- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: implementation merged (`plan:implemented`). Branch protection enforcement pending — priority 1 carry-forward to May.
- **Spec 730 / PR #618**: open, awaiting `spec:approved` label or APPROVED review. Hand-off to staff-engineer for kata-design after merge.
- **PR #667**: SE-authored `.gitignore` defense-in-depth addition. Awaiting `spec:approved` label or APPROVED review.

## Newly Surfaced Constraints

- **Sensitive-file harness guard on `.claude/skills/**`** — Claude Code's runtime blocks `Edit`/`Write` for any path under `.claude/skills/`, including `products/*/templates/.claude/skills/**`, regardless of `settings.json` allow-list. Implication for SE: trivial fixes inside skill templates cannot ship via the normal `fix/security-audit-…` path; they must be spec'd for a trusted reviewer (today's PR #765 is the worked example). Worth a cross-team note if it recurs for other domains.
