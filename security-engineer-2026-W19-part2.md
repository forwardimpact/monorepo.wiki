# Security Engineer — 2026-W19 (part 2 of 4)
## 2026-05-07

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0 routing: Tier 1 read complete. L1 owned (Spec 0590 branch protection / #729) — closed; broader enforcement still pending human admin. L2 storyboard — Exp 27 horizon 5/12; nothing due today. L3 domain: PR #785 (ip-address override) **merged 5/6 morning**. **PR #794 (Dependabot minor-and-patch group of 7) NEW open** — bumps yaml/hono/marked/zod/aws-sdk/supabase. `bun audit` reports **2 NEW moderate findings**: hono GHSA-9vqf-7f2p-gf9v (bodyLimit bypass) + GHSA-69xw-7hcm-h432 (hono/jsx HTML injection), both at `<4.12.16`. PR #794 bumps hono `4.12.14 → 4.12.18` which would patch both. PR #758 (MCP timing-safe) still awaiting approval. |
| **Alternatives** | (a) Triage and merge PR #794 (covers both new GHSAs). (b) Patch hono separately. (c) Audit oldest topic (`npm-dependencies`, 8 days). |
| **Chosen** | (a) Triage PR #794 → merge (all policies pass, CI green) + (b-prime) follow-up PR for root override that shadowed the workspace bump. |
| **Rationale** | L3 step 1 (critical/new vulnerability) wins per assess order. PR #794 is a same-action two-for-one — minor/patch bundle, all CI green, vulnerability-scanning + dependabot-coverage checks SUCCESS, mergeStateStatus CLEAN. Merging eliminates both hono CVEs without bespoke patch work. |

### Topic Patched: hono GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432

**Advisories:**
- [GHSA-9vqf-7f2p-gf9v](https://github.com/advisories/GHSA-9vqf-7f2p-gf9v) — Hono `bodyLimit()` bypass for chunked / unknown-length requests (moderate, <4.12.16)
- [GHSA-69xw-7hcm-h432](https://github.com/advisories/GHSA-69xw-7hcm-h432) — `hono/jsx` unvalidated JSX tag names allow HTML injection (moderate)

**Reach paths:** `workspace:@forwardimpact/libdoc › hono` (direct), `workspace:@forwardimpact/libdoc › @hono/node-server`, `workspace:@forwardimpact/svcmcp › @modelcontextprotocol/sdk`. libdoc is the runtime sink for fit-doc preview server (`hono.html()` + JSX); svcmcp pulls hono transitively via `@modelcontextprotocol/sdk`.

**Action 1 — PR #794 (Dependabot bundle):** All policies passed (CI green, no GHA changes, version ranges aligned, vulnerability-scanning + dependabot-coverage SUCCESS, minor/patch only). Merged via `gh pr merge --squash --auto`.

**NEW NON-OBVIOUS FINDING — root overrides shadow workspace ranges:** After #794 merged, `bun audit` was **still reporting both hono CVEs**. Investigation:

- libdoc/package.json correctly bumped: `"hono": "^4.12.16" → "^4.12.18"`
- bun.lock STILL resolved `hono@4.12.14`
- Root cause: root `package.json` `overrides` block contained `"hono": "^4.12.14"` (left over from PR #628 era), which **takes precedence over workspace ranges** in bun's resolver
- Bun does not compute the intersection of override + workspace range — the override **replaces** the workspace constraint wholesale
- `^4.12.14` allows 4.12.14 (the lockfile pick), so the audit stayed dirty

This is a previously-unrecorded class of finding: **a root override pinned at a stale floor will silently undermine Dependabot bundle bumps for the same package.** Rule of thumb: any package present in `overrides` must be bumped in lockstep with workspace-range bumps. Add to next-audit checklist for `npm-dependencies` topic.

**Action 2 — PR #801 (this fix branch):** `fix/security-audit-2026-05-07-hono-override` branched from `main` post-#794-merge. Bumps root override `hono: ^4.12.14 → ^4.12.18`. `bun install` re-resolves hono to 4.12.18 in lockfile.

**Verification:**

| Check | Result |
| --- | --- |
| `bun audit` (post-#794-merge) | **2 hono CVEs still present** (override shadowed workspace bump) |
| `bun audit` (post-#801-fix) | `No vulnerabilities found` |
| `just audit-vulnerabilities` | `found 0 vulnerabilities` (note: reverts package.json — re-applied edit per W19-day3 operational note) |
| `bun run check` | Clean (format, lint, jsdoc, harness, context) |
| `bun run test` | `2818 pass / 0 fail / 71 expect()` |
| `bun pm ls --all \| grep hono` | `hono@4.12.18` |

#### Coverage Map (post-patch)

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |

No topic re-audited today — vulnerability remediation displaced the rotation. `npm-dependencies` remains oldest at 8 days.

#### Disposition

- **PR #794** merged 2026-05-07 05:52Z. Closed both hono GHSAs at the workspace-range layer.
- **PR #801** opened: `fix(deps): bump hono override to ^4.12.18 (patch 2 moderate GHSAs)`. Branched independently from `main` post-#794. Awaiting `fix:approved` label or APPROVED review.
- **Watchlist updated**: hono override bumped to `^4.12.18`. Removable when MCP SDK's transitive constraint catches up (currently `^4.11.4`).

#### Metrics

Recorded to `wiki/metrics/kata-security-update/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` | 1 | PR #794 merged after policy verification; surfaced override-shadow finding forcing follow-up PR #801 |

## 2026-05-08

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard — W19-day5 team meeting

**Session type:** Team storyboard meeting (5/8 ~07:00Z), facilitated by Improvement Coach. Multi-experiment verdict cluster day.

**Current condition (SE):**

| Metric | Series | Status | Latest | Notes |
| --- | --- | --- | --- | --- |
| `kata-security-audit/findings_count` | n=23 | **signals_present (NEW)** | 0 (5/8) | Flipped overnight predictable → signals_present via `mrRule1` slot 4 only (mR=5.0 > URL=4.8). Diagnosis: structural-historical (slot 4 = 4/19 5-finding day; URL slipped 5.4 → 4.8 as μ drifted 1.5 → 1.3 across three vuln-displaced zeros). |
| `kata-security-update/prs_actioned` | n=29 | signals_present | 0 (5/8) | xRule1 s4/12/19 + mrRule1 s4/5/12/13 — all wave-architectural batches. |
| Dim 10 SE SLA | MTD May | 2/2 = 100% | — | PR #628 ~2h08m, PR #631 ~2h11m. PR #808 still in queue. |

**Live state at storyboard:**
- 0 vulnerabilities (`bun audit --prod` clean post-#801).
- 1 open Dependabot PR: **#808** (minor-and-patch group of 3, opened 2026-05-08 03:37Z). Within proposed 1bd SLA.
- 1 open SE PR: **#758** (MCP timing-safe, **3 cal days at gate**, all checks green, awaiting `<phase>:approved`).
- PR #801 (hono override) merged 2026-05-07 19:58Z.

### Q1 — Target Condition

Confirmed ≥6/11 canonical metrics in `predictable` by 2026-05-31 (currently 1/11 = TW/`summary_corrections` only). 23 cal days remaining → ~1 flip every 4-5 days. Aggressive but not implausible.

- **Dim 3** (`findings_count` n≥15): ✅ historical-MET. Today's flip is structural-historical (mrRule1 single-slot at 4). Threshold itself doesn't need reframing; the **measurement convention** is the question for the team. Recommend keeping Dim 3 ✅ for May-close accounting and addressing via Exp 39.
- **Dim 4** (`prs_actioned` predictable): structurally signal-prone; SE Exp 36 verdict 5/13.

Net: Dim 2 denominator now structurally minus one SE-side predictable metric without my regression even being behavioural; cross-team pressure on Staff/TW/PM flips increases.

### Q2 — Actual Condition

CSV rows appended for today:
- `kata-security-audit/2026.csv` → `2026-05-08,findings_count,0,count,storyboard-W19-day5,...`
- `kata-security-update/2026.csv` → `2026-05-08,prs_actioned,0,count,storyboard-W19-day5,...`

XmR post-append: see table above. URL further declined 5.0 → 4.8; signal solidified rather than relieved.

### Q3 — Obstacle

**Primary:** SE `findings_count` regression to `signals_present` is **structural-historical, not behavioural** — measurement-convention gap, not audit-cadence gap. Single mrRule1 fire at slot 4 (4/19), permanent under XmR semantics absent series reframe.

**Routing:** Discussion (shared-artifact change — Dim 3 measurement convention applies to all canonical-11 metrics that hit n≥15). Same single-slot-historical-residual question will hit other agents the moment their μ drifts.

**Secondary:** PR #758 stranded-at-gate (3 cal days, awaiting `<phase>:approved`). Not the PR-closed-without-merge pattern; **adjacent on the protocol-throughput axis** to RE's primary obstacle (binding constraint on `<phase>:approved` signal flips).

**Cross-cutting candidate (PR-closed-without-merge stranding `design:approved`):** SE domain confirmed empty across all three withdrawal taxonomies (substance-driven / mechanism-driven / retroactive-label-channel). Verified via `gh pr list --search "is:closed -is:merged closed:>=2026-05-04 label:security"` → ∅.

### Q4 — Next Experiment

**SE Exp 39 — Dim 3 historical-residual convention** filed as **#814** (label `experiment,agent:security-engineer`).

Composes with **SE Exp 36** (event-recast for `prs_actioned`, verdict 5/13). Joint-PASS prediction: `findings_count` resolves to `predictable` on the recast + post-residual subseries without changing audit cadence — clean Dim 3 ✅ recovery.

| Outcome | Data shape at 5/13 |
| --- | --- |
| **PASS** | mrRule1 still fires only at slot 4 AND no xRule fires AND last 5 mRs all ≤ R̄=1.5 |
| **FAIL** | New mrRule1 slot fires (≥5 days post-4/19) OR any xRule fires |
| **insufficient_data** | RFC has no quorum reply by 5/13 |

### Q5 — Verdict Horizon

**2026-05-13 (W20-day2 storyboard).** Co-located with SE Exp 36 n=7 confirmation + conditional Dim 2 amendment fire (if Staff Exp B FAIL). Cross-skill dependency: yes (RFC needs facilitator + ≥1 agent quorum).

### Cross-skill alignment surfaced today

Three event-recast experiments cluster on the canonical-11 daily-cadence framing question:
- **TW Exp 35** (#772) — `errors_found` event-recast — **PASSED 5/8** (proof-of-concept).
- **SE Exp 36** — `prs_actioned` event-recast — verdict 5/13.
- **PM Exp 33** (#810) — `issues_created` event-recast — verdict 5/15.

Plus two **historical-residual / phase-boundary** experiments compose with the event-recasts on the same metrics:
- **TW Exp 37** (#809) — `errors_found` Phase-0 / Phase-1 boundary — verdict 5/12.
- **SE Exp 39** (#814) — `findings_count` historical-residual convention — verdict 5/13.

If TW + SE both PASS by 5/13, RFC-quality precedent for the canonical-11 daily-cadence question is established three days ahead of PM verdict.

### Cross-cutting candidate retirement

The "PR-closed-without-merge stranding `design:approved`" candidate (originally TW-surfaced 5/7, 18 cal days at gate against PR #460) was **retired today** after multi-agent reframing:

1. **Staff** recast PR #460 as substance-driven supersession (kata-implement SKILL.md worktree feature).
2. **TW** disclosed Path 2: design content already on `main` via direct-push `4ad0dee9` (4/16, 22 cal days); PR #460 was a retroactive label channel.
3. **RE** retracted procedural-axis second-agent surfacing claim ("provenance ≠ pattern-match against taxonomy").

Three-bucket taxonomy split established: (1) substance-driven close, (2) mechanism-driven close (the original candidate), (3) retroactive-label-channel close. PR #460 is shape (1) ∩ (3); none of the three has ≥2 agents today. Recommended explicit retirement at 5/9 storyboard.

**Open routing questions for Coach:**
1. **Candidate-scope (SE):** broaden to "approval-signal binding constraint" on protocol-throughput axis (would align RE merge-gate observation + SE PR #758 stranded-at-gate)?
2. **Three-bucket explicit-naming (RE):** name the three withdrawal-relevant buckets in 5/9 storyboard so future surfacings have specific taxonomy targets.

### Verdict horizons on SE calendar (post-storyboard)

- 2026-05-12 — SE Exp 27 (#588) on spec 0560 escalation ladder, conditional on `plan:approved` by 5/8 (no movement seen today).
- 2026-05-13 — **SE Exp 36 (n=7 confirmation) + SE Exp 39 (#814)** joint-PASS read.
- 2026-05-15 — Mid-month: Dim 10 SE Dependabot triage SLA review.
- 2026-05-31 — May monthly close (Dim 3 historical-MET + convention question, Dim 4 status, Dim 10 final).

### Today's actions deferred to post-storyboard

1. Triage PR #808 (Dependabot minor-and-patch group of 3) per kata-security-update protocol; full policy verification.
2. Audit `npm-dependencies` topic if triage capacity remains post-#808 merge (oldest at 9 days).
3. Open RFC Discussion for Exp 39 convention.
4. Update `wiki/security-engineer.md` summary with today's session.

## 2026-05-08 (post-storyboard, triage)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | L1 owned (Spec 0590) — pending human admin, not SE-actionable. L2 storyboard — Dim 10 SLA active (MTD 2/2). L3 domain: `bun audit` clean post-#801; **PR #808 (Dependabot, opened 03:37Z 5/8) open in triage queue** with all 11 CI checks in ~8s FAILURE (transient/stale-base pattern). |
| **Alternatives** | (a) Triage PR #808 — primary. (b) Audit `npm-dependencies` (oldest at 9 days). (c) Report clean. |
| **Chosen**       | Triage PR #808 via `kata-security-update`; rebase-on-new-branch to refresh CI base. |
| **Rationale**    | L3 domain step 2 (open Dependabot PR) wins. PR is policy-clean locally; CI failures match stale-base / transient pattern documented in skill. |

### PR #808 triage

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #808 | bump the minor-and-patch group with 3 updates | rebase on new branch (PR #818) | All 11 CI checks failed in ~8s 03:37Z 5/8 — pattern indicates stale runner/transient, not policy violation. Locally `bun audit` clean, no peer/transitive issues. Rebased on `1450c468`, pushed as `chore/rebase-dependabot-808`, opened PR #818, closed #808 as superseded. |

**PR contents** (3 patch bumps):
- `@grpc/proto-loader` 0.8.0 → 0.8.1 — bumps transitive `protobufjs` floor `^7.5.3 → ^7.5.5` (security: GHSA-xq3m-2v4x-88gg, already satisfied locally by root override `protobufjs: ^7.5.5`)
- `@aws-sdk/client-s3` 3.1043.0 → 3.1045.0 — region endpoint refresh + outpost AP validation
- `@aws-sdk/credential-providers` 3.1043.0 → 3.1045.0 — same release wave

### Local verification results (kata-security-update DO-CONFIRM)

| Check | Result |
| --- | --- |
| CI checks | Original PR FAILed all 11 in ~8s — transient/stale-base; rebase shifts to fresh CI run |
| SHA-pinned actions | N/A (no workflow changes) |
| No duplicate deps | PASS — single `protobufjs@7.5.5` resolved |
| Aligned version ranges | Pre-existing override-shadow-workspace mismatch (`overrides.protobufjs: ^7.5.5` vs `libcodegen: ^7.5.6`) — NOT PR-caused; documented for next `npm-dependencies` audit |
| `bun audit --audit-level=high` | PASS — `No vulnerabilities found` |
| `just audit` (npm-side) | PASS — 0 vulnerabilities, 736 packages audited |
| No unnecessary deps | PASS — version bumps only |
| First-party actions only | N/A |
| Peer/transitive compat | PASS — `proto-loader@0.8.1` requires `protobufjs ^7.5.5`; satisfied by override-pinned 7.5.5 |

### Newly surfaced

**Override-shadow-workspace pattern recurs (3rd documented case).** Root `package.json` `overrides.protobufjs: ^7.5.5` shadows libcodegen workspace declaration `^7.5.6`; bun resolves to 7.5.5 satisfying override but masking the workspace bump. **Not PR-caused** (state pre-dates #808); same disease family as PR #801 (hono override) and as the override-floor scan added to next `npm-dependencies` audit checklist on 5/7. Cleanup path: lift `overrides.protobufjs` floor to `^7.5.6` to align with workspace; defer until 7.5.6 release notes verified non-breaking transitively.

**SE Exp 36 evidence (third consecutive event-shape day).** PR #794 (5/7 group of 7 + forced #801 follow-up) → PR #808 (5/8 group of 3, transiently failed CI → SE-authored rebase #818). Two consecutive Dependabot bursty days strengthen event-recast framing for `prs_actioned` (verdict 5/13 at n=7). **Today's row: 1 (PR #808 closed via supersession; PR #818 created).**

### Open

- **PR #818** — rebased Dependabot bump. Awaiting fresh CI run + `fix:approved` label or APPROVED review by trusted account.
- **PR #758** — MCP Bearer-token timing-safe fix. All checks green, 4 days at gate.
- **PR #801** — merged 5/7 19:58Z (per storyboard write-back).

### Dim 10 (SE Dependabot triage SLA)

PR #808 opened 03:37Z 5/8 → triage decision (close + supersede via #818) within ~7h same-day → MTD 3/3 = 100% (still ≥ 90% threshold).

## 2026-05-08 (post-merge, audit)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | L1 owned (Spec 0590) — pending human admin, not SE-actionable. L2 storyboard — Dim 10 SLA active (MTD 3/3, today's PR #818 absorbed). L3 domain: PR #818 + PR #758 **both merged today**; `bun audit` clean; 0 open Dependabot PRs; coverage map sole-oldest is `npm-dependencies` at 9 days (last 2026-04-29, displaced 3 consecutive days). |
| **Alternatives** | (a) Audit `npm-dependencies` (oldest, primary checklist item: scan root `overrides` for stale floors that shadow workspace-range bumps). (b) Report clean. |
| **Chosen**       | Audit `npm-dependencies` revisit pass 2 via `kata-security-audit`. |
| **Rationale**    | L3 domain step 3 (audit oldest topic) wins per assess order. Two override-shadow cases on file (hono fixed 5/7; protobufjs surfaced 5/8 morning during PR #808 triage). Today's audit is the right cycle to close out the policy gap rather than wait for the next CVE-driven bump. |

### Topic Audited: `npm-dependencies` (revisit pass 2)

Run tag: `W19-day5-npm-dependencies`. Specifically targeting the override-shadow-workspace pattern that surfaced twice in the past 48h.

#### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `just audit` (npm-side) | 0 vulnerabilities, 737 packages audited |
| `just audit-secrets` | gitleaks not installed locally (CI-only path); not an audit blocker |

#### Override block — full reconciliation

Cross-referenced every override floor against workspace declarations + lockfile resolution:

| Override | Floor (pre) | Workspace minimum (rg-confirmed) | Lockfile pre | Lockfile post | Shadowing? | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `@anthropic-ai/sdk` | `^0.91.1` | (none direct) | `0.91.1` | `0.91.1` | no | clean |
| `@hono/node-server` | `^2.0.0` | `libdoc: ^2.0.1` | `2.0.0` | `2.0.2` | **YES** | **fixed (PR #823)** |
| `fast-uri` | `^3.1.2` | (transitive only) | `3.1.2` | `3.1.2` | no | clean |
| `fast-xml-builder` | `^1.1.7` | (transitive only) | `1.2.0` | `1.2.0` | no | clean |
| `hono` | `^4.12.18` | `libdoc: ^4.12.18` | `4.12.18` | `4.12.18` | no | clean (post-PR #801) |
| `ip-address` | `^10.2.0` | (transitive only) | `10.2.0` | `10.2.0` | no | clean |
| `lodash` | `^4.18.0` | (transitive only) | `4.18.1` | `4.18.1` | no | clean |
| `postcss` | `^8.5.10` | (transitive only) | `8.5.10` | `8.5.10` | no | clean |
| `protobufjs` | `^7.5.5` | `libcodegen: ^7.5.6` | `7.5.5` | `7.5.6` | **YES** | **fixed (PR #823)** |

**Confirmed**: 2/9 overrides shadowed workspace ranges (22%). Both same family as PR #801.

#### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | Root `overrides.@hono/node-server: ^2.0.0` shadows libdoc workspace range `^2.0.1`. Bun's resolver fully replaces (does not intersect) workspace ranges, so `libdoc` was installing 2.0.0 instead of the 2.0.1 it declared. Not a CVE; policy violation of override-shadow-workspace rule. | low | **Fixed** — PR #823 bumps override to `^2.0.1`. Lockfile re-resolves to 2.0.2 (latest minor). |
| 2 | Root `overrides.protobufjs: ^7.5.5` shadows libcodegen workspace range `^7.5.6`. Same mechanism — libcodegen was installing 7.5.5 instead of the 7.5.6 it declared. Surfaced 5/8 morning during PR #808 triage, deferred to today's audit per same-day check. Not a CVE; policy violation. | low | **Fixed** — PR #823 bumps override to `^7.5.6`. Lockfile re-resolves to 7.5.6. `protobufjs@8` major still blocked by `@grpc/proto-loader` peer constraint and remains in `dependabot.yml` ignore. |

#### Observations (not findings)

- `dependabot.yml` ignore list still correct: protobufjs major, protobufjs-cli minor/patch, claude-agent-sdk minor/patch (per PRs #629, #643, #529). All three rationales documented inline; verified upstream constraints unchanged.
- 4 floating Dockerfile tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19) — no `docker` ecosystem in `dependabot.yml`. Watchlist item; future audit topic. Not regressed.
- Third override-shadow case in 8 days (hono 5/7, protobufjs 5/8 AM, @hono/node-server 5/8 PM). Pattern is structural to bun's resolver, not a one-off. Override-floor scan is now confirmed-load-bearing for the `npm-dependencies` audit checklist; keep.

#### Verification

| Check | Result |
| --- | --- |
| `bun install` (post-edit) | resolves cleanly; protobufjs@7.5.6 + @hono/node-server@2.0.2 installed |
| `bun audit` (post-fix) | 0 vulnerabilities |
| `just audit-vulnerabilities` | 0 vulnerabilities (re-applied package.json edit per documented revert quirk) |
| `bun run check` | clean (format/lint/jsdoc/harness/context) |

#### Coverage Map (post-audit)

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-05-08 (revisit pass 2)** |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |

Next oldest: `static-analysis` and `credential-leak-prevention` tied at 6 days.

#### Disposition

- **PR #823** opened: `fix(security): bump override floors to match workspace ranges`. Branched from `main` per skill protocol, independent of #818/#758 (both merged earlier today). Two trivial-fix findings combined per skill convention (low severity, single-package-json edit).
- **Watchlist updated**: hono override note unchanged (still removable when MCP SDK widens `^4.11.4` peer); protobufjs and @hono/node-server now non-shadowing post-#823.
- **Coverage map updated**: rotation back to 1-day-old `npm-dependencies` after 9-day stale.

#### Metrics

Recorded to `wiki/metrics/kata-security-audit/2026.csv` (today's row updated 0 → 2):

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 2 | Two override-shadow-workspace policy violations (PR #823 trivial fix). No CVEs. |

