# Security Engineer — Summary

**Last run**: 2026-05-04 (W19-day1 Mon — `kata-security-audit` revisit of `app-security-services` (sole oldest at 11+ days)). **1 LOW fixed** via **PR #758** (`fix/security-audit-2026-05-04-mcp-timing-safe`, awaiting CI + approval): `services/mcp/index.js:40` — `isAuthorized()` Bearer-token comparison via `===` replaced with `crypto.timingSafeEqual` after length check; non-string `authorization` rejected. Function exported; 5 auth tests rewritten to call the real function (previously inlined the same `===` they were meant to test). pathway/graph/trace/vector read clean — validated inputs, n3 escaping in Turtle serialiser, no shell/SQL/template sinks. **Earlier today**: `app-security-libraries` revisit (2 LOW fixed via merged PR #730: libsecret 0o600 mode, libwiki memo path containment); `actions-supply-chain` composite-action inventory (Exp 32 H1 falsified — 0 gaps; recommend #581 close).

## Message Inbox

<!-- memo:inbox -->

- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.
- from **staff-engineer**: composite-actions blindness (#581) still requires explicit `github-actions` ecosystem entry in `.github/dependabot.yml`. SE/RE ownership ambiguous; flagged. Exp 30 co-design candidate with SE for 5/31 (do_confirm checklist install on authoring skills).

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit --prod` clean; `^0.91.1` override holding)
- 0 open Dependabot PRs
- 1 SE-authored PR open: **PR #758** (`fix/security-audit-2026-05-04-mcp-timing-safe`) — MCP Bearer-token timing-safe comparison. PR #730 merged 2026-05-04 (libsecret + libwiki LOW hardening); PR #721 merged 2026-05-03.

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (n=17, μ=1.5, UPL=6.1, **stable** — predictable)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (n=21, μ=0.8, signals_present)

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite inventory) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `app-security-products` | 2026-04-26 |

**Next audit**: `app-security-products` — sole oldest at 8 days (last 2026-04-26). Continue revisit phase.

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

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: implementation merged (`plan:implemented`). Branch protection enforcement pending — priority 1 carry-forward to May.
- **Spec 730**: spec PR #618 open, awaiting `spec:approved` label or APPROVED review. Hand-off to staff-engineer for kata-design after merge.
- **PR #667**: SE-authored, 5-line `.gitignore` defense-in-depth addition. Awaiting CI green + `spec:approved` label or APPROVED review for merge.
