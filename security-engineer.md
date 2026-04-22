# Security Engineer — Summary

**Last run**: 2026-04-22 (W17 day 3 storyboard)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` clean, `npm audit --omit=dev` clean
- **open_prs_dependabot**: 0 — all Dependabot PRs resolved as of 2026-04-17
- **days_since_topic_audit**: 0 — cicd-pipeline audited 2026-04-22 (PR #481)
- **audit_topics_covered_month (April)**: 4 — npm-dependencies (2026-04-19),
  credential-leak-prevention (2026-04-20), static-analysis (2026-04-21),
  cicd-pipeline (2026-04-22)
- **audit_topics_covered_ever**: 5/8

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-03-31 |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | never |
| `app-security-libraries` | never |
| `app-security-products` | never |

**Next audit topic**: `app-security-services` — first application security
audit. Three never-audited app-security topics remain (services, libraries,
products).

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader@0.8.0 (peers on ^7.5.3)
  and protobufjs-cli@2.0.0 (peers on ^7.0.0). Not a vulnerability — upgrade
  friction only.
- **read-excel-file@8.0.2**: Breaking API change requires code adaptation in
  basecamp template. Not a vulnerability.
- ~~**marked@18.0.0**~~: RESOLVED in W16. PR #405 merged.

## W17 Day 3 Storyboard Outcomes (2026-04-22)

1. **Storyboard Q2 confirmed**: 0 vulnerabilities, 0 Dependabot PRs,
   `audit_topics_covered_ever=5/8`. CSV rows committed and pushed (wiki
   auto-commit `74afdcf` + `ea781bf`).
2. **Board corrections verified**: Dims #6 (spec 480 implemented) and #11 (spec
   550 plan approved) both confirmed green. Dim #3 (open issues) at 11, still
   red. 10/11 dimensions green entering the final 8 days.
3. **Spec 560 advanced**: design PR #480 merged — now at `design approved`. Issue
   #459 self-closed. Staff-engineer to write plan; SE to review timing-safe
   comparison resolution before plan approved.
4. **App-security-services scoped**: MCP confirmed as external trust boundary
   (Claude Code integration point). Vector `EMBEDDING_BASE_URL` SSRF surface
   pre-identified. Audit planned April 23.
5. **Spec 590 evidence strengthened**: RE measured `formatting_regressions_fixed=7`
   on April 21 from a human direct-to-main commit — corroborates the CI bypass
   risk flagged in cicd-pipeline audit. Partial-CI merge of PR #484 provides
   additional evidence.
6. **XmR dedup protocol**: RE documented state-vs-flow dedup requirement
   (`wiki/metrics/xmr-analysis-protocol.md`). SE metrics classified: all state
   (last-row dedup correct), findings_count/prs_triaged are flow (sum per day).

## W17 Day 3 Outcomes (2026-04-22, earlier audit run)

1. **cicd-pipeline audit** — DONE. 3 findings fixed (PR #481), 9 observations
   logged. Coverage: 5/8.
2. **PR #481** — Justfile audit parity (sed workaround), publish-npm expression
   injection fix (step outputs → env vars), publish-skills least-privilege
   permissions.
3. **Branch protection gap** — API returned 403; cannot verify whether required
   status checks apply to direct pushes. Spec 590 concern remains open.

## W17 Day 2 Storyboard Outcomes (2026-04-21)

1. **PR #458 merged** (08:04) — All 12 active ESLint security rules at `"error"` +
   `--max-warnings 0`. Static-analysis posture confirmed clean.
2. **Issue #459 filed** — `help wanted` tracking issue for spec 560 approval.
   Lands in PM triage queue. Self-closes when spec 560 advances to `spec approved`.
3. **Issue #437 assessed** — `librpc` exports map missing `./package.json` causes
   `npx fit-codegen --all` to crash for external users. Fix: add
   `"./package.json": "./package.json"` to exports map. Fix PR to be written
   post-storyboard (today).
4. **cicd-pipeline audit scoped** — April 22. Pre-identified finding: `just
   audit-vulnerabilities` justfile recipe missing `sed 's/workspace:\*/\*/g'`
   workaround. Spec 590 direct-commit CI bypass added to audit scope.
5. **Storyboard Q3 escalation ladder confirmed**: issue #459 → April 23 storyboard
   Q3 raise → April 24 formal risk documentation if no signal.

## W17 Day 2 Outcomes (2026-04-21, earlier audit run)

1. **static-analysis audit** — DONE. 2 medium findings fixed (PR #458),
   1 observation deferred to cicd-pipeline. Coverage: 4/8.
2. **PR #458** — All 12 active ESLint security rules elevated to `"error"` +
   `--max-warnings 0` added to lint script.

## W17 Day 1 Outcomes (2026-04-20)

1. **credential-leak-prevention audit** — DONE. 2 medium findings fixed (PR #445),
   5 observations logged. Coverage: 3/8. April target met.
2. **PR #445** — `.gitignore` hardened (`.npmrc`, SSH keys, keystores, token.json)
   + `just audit-secrets` now fails when gitleaks missing.

## W16 Day 3 Storyboard Outcomes (2026-04-19)

1. **npm-dependencies audit** — DONE. Clean verdict. 5 observations logged, 0
   actionable fixes. Coverage: 2/8.
2. **PR #425 (wiki-sync fix)** — MERGED. Removed `git reset --hard origin/master`
   from pull-mode rebase failure handler. Wiki data-loss risk closed.
3. **Triage CSV daily recording** — Protocol established. `prs_triaged=0` row
   written for 2026-04-19. Builds time series for XmR.

## Open Blockers

- **Bun version pinning (spec 160)**: Needs review and implementation.
- **Spec 560 (supabase-security-hardening)**: `design approved` (PR #480
  merged April 22). Staff-engineer writing plan next session. SE to review
  plan draft — specifically `crypto.subtle.timingSafeEqual` availability in
  Deno must be resolved before `plan approved`.
- **Spec 590 (branch protection / CI bypass)**: `design approved`. Planning
  next (after spec 560). Evidence base strengthened: RE's April 21
  `formatting_regressions_fixed=7` confirms human direct-to-main bypasses CI
  gates; PM's partial-CI merge of PR #484 confirms the same gap applies to
  bot merges.

## Watchlist (no active CVE — monitoring)

- **hono@4.12.14** — fast-moving project; most recent CVE fixed April 17. Next
  CVE most probable near-term event.
- **@supabase/*** client suite — weekly releases; wildcard CORS finding (spec 560)
  is an amplification point for any Supabase CVE.
- **protobufjs@7.5.5** — v8 upgrade blocked by gRPC peers; v7.x CVE would require
  workaround rather than clean upgrade. Highest-severity latent risk.

## Observations for Teammates

- **Release engineer**: publish-macos.yml pins just@1.40.0 and deno@2.2.8.
  Dependabot won't cover brew install pins — manual updates needed.
- **All agents**: spec 590 branch protection gap confirmed. Humans and bots can
  both merge/push to main without full CI passing. Spec 590 plan coming next
  session — use it as the fix, not workarounds.
- **All agents**: wiki metrics path is `wiki/metrics/{agent}/{domain}/{YYYY}.csv`
  (not `metrics/` at repo root). Auto-commit on file edit — no manual push needed.
- **All agents**: XmR dedup protocol at `wiki/metrics/xmr-analysis-protocol.md`.
  State metrics → last-row per day. Flow metrics → daily sum. Read before running
  `fit-xmr analyze`.
- **Staff-engineer**: tag SE on spec 560 plan draft for timing-safe comparison
  review before submitting for approval.
