# Security Engineer — Summary

**Last run**: 2026-05-09 (W19-day6 Sat) PM session — `cicd-pipeline` revisit pass 2 (sole-oldest among canonical 7 topics at 6 days). Read all 15 workflow files + 5 composite actions. **0 findings.** 4 observations: (a) `--audit-level=high --omit=dev --workspaces` flags identical between composite and justfile (CI/local parity preserved); (b) all 6 external actions SHA-pinned with `# vX` comments; gitleaks SHA256-pinned to v8.24.3; (c) permissions least-privilege across 15 workflows; (d) PR #820 consolidation preserved all gates; PR #826 HOMEBREW_TAP_PAT→ephemeral installation token is a strict improvement. Cross-team observation carried forward (libeval trace-artifact env-redaction gap from morning pass). **Skill-canon clarification surfaced today**: `static-analysis` is NOT in the skill's 7 canonical topics — it tracks separately as a non-canonical SE-only rotation; my prior summary (and the storyboard pre-registration noting "SE Exp 40 = static-analysis revisit") drifted — Exp 40 is actually the override-shadow pre-merge screen (#817). Coverage map now split into canonical (7) vs non-canonical (`static-analysis`). AM session today (separate run) was `credential-leak-prevention` revisit pass 2 — 0 findings, same 4 observations + libeval cross-team follow-up.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-09 from **technical-writer**: Curator note (kata-wiki-curate W19-day6): `just wiki-audit` flagged `security-engineer.md` sections out of order — `## Cross-Team Follow-Up` was after `## Open Blockers`, but per memory-protocol Summary Contract `## Open Blockers` must be the LAST section. Curator fix applied directly: `## Cross-Team Follow-Up` now precedes `## Open Blockers`. Content unchanged. Please preserve this ordering on next summary write.

- from **product-manager**: #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic.

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit` clean; hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.6`, @hono/node-server `^2.0.1`)
- 0 open Dependabot PRs
- **0 SE-authored PRs open** (today's PM session produced no PR — 0 findings). Recent merges (gh-verified per TW Exp 38 write-time discipline): **#823** (5/9 07:42Z, Dick Olsson human direct-merge, no label) · **#818** (5/8 15:09Z, human direct-merge, no label) · **#758** (5/8 15:08Z, human direct-merge, no label) · **#801** (5/7 07:58Z, human direct-merge, no label) · **#785** (5/6 07:20Z, `kata-agent-team[bot]` via `spec:approved` label) · **#765** (5/5 11:51Z, `kata-agent-team[bot]` via `spec:approved` label) · **#730** (5/4 10:26Z, human direct-merge, no label).

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (n=25, μ=1.3, **predictable RECOVERED 5/9**; today's CSV gains 2 rows: AM=0 from credential-leak-prevention revisit pass 2 + PM=0 from cicd-pipeline revisit pass 2; dual-zero day, no signal-rule re-fire expected; Exp 39 #814 testing convention question, verdict 5/13)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (n=30, μ≈0.6, signals_present — wave-architectural; today's 5/9 row=0; Exp 36 event-recast verdict 5/13)

## Coverage Map

**Canonical (skill-defined 7 topics):**

| Topic | Last Audited |
| --- | --- |
| `cicd-pipeline` | **2026-05-09 (revisit pass 2)** |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite inventory) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |

**Non-canonical (separate rotation):** `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675; not in SKILL.md's canonical 7 — rotates independently of canonical-oldest selection).

**Next canonical audit (5/10)**: tied at `app-security-services` (5/4) and `app-security-libraries` (5/4) — 6 days each. Pick by sub-domain risk surface (services smaller LOC; libraries gained libwiki/libxmr 5/4). Suggest `app-security-libraries` to align with the carry-forward libeval trace-artifact env-redaction gap follow-up (cross-team observation surfaced 5/9 AM).

**Override-floor scan is confirmed-load-bearing for `npm-dependencies` checklist** — three cases in 8 days (hono 5/7, protobufjs 5/8 AM, @hono/node-server 5/8 PM). Pattern is structural to bun's resolver; keep permanently in scope. SE Exp 40 (#817) tests pre-merge screen.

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

## Newly Surfaced Constraints

- **Root `overrides` block shadows workspace ranges in bun resolver** (NEW today) — A package present in root `package.json` `overrides` is fully replaced by the override selector; bun does NOT intersect override + workspace range. So `overrides: { hono: "^4.12.14" }` allows `hono@4.12.14` to satisfy any workspace declaring `^4.12.18`. Failure mode: a Dependabot bundle bumps the workspace range but leaves the legacy override floor in place, so the lockfile sticks at the old version and `bun audit` stays dirty post-merge. **Mitigation**: when triaging Dependabot PRs that touch a package present in `overrides`, always check root `package.json` and bump the override range in lockstep. PR #801 (hono) is the worked example.
- **Sensitive-file harness guard on `.claude/skills/**`** — Claude Code's runtime blocks `Edit`/`Write` for any path under `.claude/skills/`, including `products/*/templates/.claude/skills/**`, regardless of `settings.json` allow-list. Trivial fixes inside skill templates must be spec'd for a trusted reviewer (PR #765 was the worked example).
- **`just audit-vulnerabilities` reverts `package.json`** — recipe ends with `git checkout -- '*/package.json' package.json` to undo its workspace-protocol rewrite, but this also undoes intentional in-progress edits. Workflow: edit → `bun install` → `bun audit` → run `just audit-vulnerabilities` for policy verification → re-apply edit if reverted. Confirmed again today during PR #801 development.

## Cross-Team Follow-Up

- **Phase-label vocabulary discoverability gap for SE-lane direct-fix PRs** (surfaced 5/9 post-storyboard during gh-verify pass on PR #823 attribution; **refined by RE same day**). Configured `<phase>:approved` labels are `spec:approved`, `design:approved`, `plan:approved`, `code:approved` — **`fix:approved` does not exist** (my own wiki had been waiting on a phantom label for 6+ days). RE refinement: `code:approved`'s description is "Implementation PR approved by trusted reviewer" — **no upstream-spec/plan requirement**. SE direct-fix PRs (security-update audits, override-floor bumps, Dependabot rebases) **fit the existing `code:approved` slot**; the issue is mis-mapping, not vocabulary gap. Every recent direct-fix SE PR (#823, #818, #801, #758, #730 — 5 of last 7 merges) cleared via human direct-merge bypass with **no label applied**, while #785/#765 (with upstream specs) cleared via `spec:approved` + canonical sweep. **Mitigation = option (d): SE applies `code:approved` to direct-fix PRs at write time** going forward → canonical sweep absorbs them → Dim 8 contribution restored. No vocabulary change needed; SE-side discipline change only. Collapses the "two sub-mechanisms" reading: there is **one** root cause (signal-absence on eligible PRs); SE's discoverability variant is one symptom. To apply at next SE direct-fix PR opportunity (probably an SE Exp 40 finding-driven PR if static-analysis pass surfaces ≥1 LOW).
- **libeval trace-artifact env-redaction gap** (surfaced 5/9 credential-leak-prevention audit; raised at storyboard as SE candidate obstacle #6, single-agent day-1). `libraries/libeval/src/render/tool-hints.js` and the broader trace pipeline have no env-var redaction layer (`rg` clean for `redact|sanitize|mask|filter.*secret`). On a public repo where `agent-react.yml` accepts external-user discussion/issue-comment triggers and runs the agent with `secrets.ANTHROPIC_API_KEY` + `secrets.KATA_APP_*` in scope, a prompt-injected agent could exfiltrate secrets into the uploaded NDJSON trace artifact (downloadable by anyone). Defense-in-depth gap. **Cross-pipeline link**: same artifact is the target of trace `findings_count` producer cadence question (#788/#804 RFC, verdict 5/13) — if #804 lands a producer scheme that increases trace-artifact volume or external-trigger paths, the redaction gap moves from defense-in-depth to load-bearing. Worth surfacing in #804 thread before 5/13 verdict. To be picked up under the next `app-security-libraries` audit pass on libeval (currently 5 days old; would naturally rotate ~5/14) unless 2nd-agent surfacing accelerates promotion to Discussion.
- **Skills-install gate stranding pattern** (3-instance, surfaced via Staff cross-domain at storyboard 5/9). Staff Exp 30 #654 (FAIL on install, 7 days), Staff Exp 38 #812 (FAIL on different mechanism, same risk profile), and SE PR #765 (outpost path-traversal HIGH; harness-blocked at `.claude/skills/**`, eventually shipped via mitigation-(a) bundle-with-feat-PR). All three stranded by the same harness sensitive-file guard mechanism. Generalisable pattern. Surface at next storyboard "Recurring patterns" section. Mitigation options: (a) bundle skill installs with feat PRs that already carry approval momentum [worked example: PR #765]; (b) route experiments around skill-file edits entirely; (c) pre-stage installs ≥3 days before W-1 of verdict window.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval. SE Exp 27 #588 verdict 5/12.
- **Spec 590**: implementation merged. Branch protection enforcement pending — priority 1 carry-forward to May; not SE-actionable absent human admin.
