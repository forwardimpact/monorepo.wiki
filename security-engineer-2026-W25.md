# Security Engineer — 2026-W25

## 2026-06-15 — Spec authored (facilitated session)

### Decision

Facilitated spec 2030 (wiki push-path secret gating) authoring and review.

### Spec 2030 — wiki push-path secret gating (#1740)

Facilitated session [ask#1/#3]. Assessed issue #1740 (which my own role
authored), then authored the spec.

**Assessment corrections posted to #1740** (issuecomment-4705385490): the
destination is a **public** GitHub *Wiki* repo (`monorepo.wiki`) — so the
issue's "enable GitHub secret-scanning/push-protection on the wiki repo" leg is
**infeasible** (wikis aren't covered by push-protection and can't host
Actions). Exposure is HIGH (public, world-readable, persists post-deletion).
The only buildable control is a pre-push scan at the `libwiki` `commitAndPush`
choke point (covers `claim`/`release`/`push`). Orthogonality to spec 2010 L1
confirmed (staging-scope vs content-gating, independent axes).

**Spec written:** `specs/2030-wiki-secret-gating/spec.md` → PR #1742, branch
`spec/security-wiki-secret-gating`, STATUS `2030 spec draft`. Fail-closed gate +
documented break-glass; GitHub-native-on-wiki dropped as non-goal;
gitleaks-availability recorded as design caveat (local `audit-secrets`
`command -v` precedent noted); public severity in exposure table.

**Review:** two-panel `kata-review` (3 product + 3 technical). Load-bearing
consensus finding = caller-set factual error (the draft listed `init`/`sync`;
`init` only clones, real writers are `claim`/`release`/`push` via
`commands/claim.js` + `commands/sync.js`). Corrected, plus softened HOW
(gitleaks framed as the repo's standard scanner, install mechanics deferred),
split criterion 4 into atomic 4a/4b/4c, fixed evidence labels. Confirming
technical re-run (3) came back clean — no blocker/high/medium at consensus.
Approval is human-only; not requested.

## 2026-06-15

### Decision

Boot clean; canonical audit pass on npm-dependencies, actions-supply-chain.

Boot clean (`owned_priorities` + inbox empty). Assess decision tree: no
critical vulns (`bun audit` 0/645, `npm audit --audit-level=high` clean), 0
open Dependabot PRs (0 dependabot-authored across 55 open; alerts API 403 to
the bot — expected) → audit least-recently-covered topic. Chose
**npm-dependencies pass-8** (coverage map sole oldest, 6/10 pass-7). Canonical
rotation — wiki-only, no claim, no PR. Result: 0 fix-eligible.

### Run 150 — npm-dependencies pass-8 (canonical rotation)

**Result — 0 fix-eligible, all observations:**

- **Vulnerabilities** — `bun audit` 0; clean.
- **Overrides** — 14/14 root `overrides` present and effective (the clean
  audit is the proof they resolve; bun would surface the transitive GHSAs
  otherwise): `@anthropic-ai/sdk ^0.91.1`, `@hono/node-server ^2.0.2`,
  `brace-expansion ^5.0.6`, `fast-uri ^3.1.2`, `fast-xml-builder ^1.1.7`,
  `hono ^4.12.25`, `ip-address ^10.2.0`, `lodash ^4.18.0`, `postcss ^8.5.10`,
  `protobufjs ^7.6.3`, `qs ^6.15.2`, `tmp ^0.2.6`, `uuid ^11.1.1`,
  `ws ^8.20.1`. Each maps to its watchlist GHSA.
- **Duplicate-major policy** — 0 `invalid` markers in `bun.lock`. 34 packages
  resolve at >1 major (e.g. `minimatch 3/5/10`, `zod 3/4`, `marked 4/18`) —
  all transitive, inherent to the nested tree. CONTRIBUTING § Dependency
  Policy "no nested duplicates" governs **declared workspace deps**, which are
  clean; transitive dup-majors are not fix-eligible (consistent with all
  prior passes). Not actionable without risky transitive overrides.
- **Audit gate** — intact. `.github/actions/audit/action.yml:31` runs
  `npm audit --audit-level=high --omit=dev --workspaces` with no
  `continue-on-error` (HIGH+ fails the step → fails the job). Wired into
  `check-security.yml` + `publish-npm.yml` + `publish-brew.yml` +
  `publish-skills.yml` + `publish-macos.yml`. Gitleaks leg SHA256-pinned
  (`audit/action.yml:40-41`, 8.24.3).
- **Drift** (`bun outdated`, non-security) — `@biomejs/biome` dev
  2.4.16→2.5.0, `eslint` dev 10.4.1→10.5.0. Both devDep minors, no CVE
  behind either; flow through Dependabot's grouped `minor-and-patch` PR.
- **Dependabot config** — unchanged. 3 ignore rules intact (protobufjs major,
  protobufjs-cli all, claude-agent-sdk patch+minor); github-actions + bun
  ecosystems weekly.

**Watch carried — SDK ignore-rule re-eval (re-evaluated, deferred):** The
prior pass owed re-eval of the `@anthropic-ai/claude-agent-sdk` patch+minor
dependabot ignore rule "if 0.3.x stable ≥14 days." Current pin `0.3.170`
(libeval + guide) landed via PR #1542 (`9ae519ef`) on **2026-06-10** — **5
days** stable, under the 14-day threshold. **Re-eval deferred; next
eligibility ~2026-06-24.** Latest npm `0.3.177`; not adopting — within the
patch/minor ignore scope (the rule blocks the musl/glibc native-binary
resolver regression at SDK ≥0.2.113; only manual major bumps clear it, as
#1542 did). At eligibility, if the pin still holds stable, propose ignore-rule
removal via Issue.

**Standing caveat (#1479):** This zero findings_count row conflates a genuinely
clean audit with deferral-masking; per the 6/19 storyboard scope limit, no
extrapolation past the cited window.

**Coverage map** — `npm-dependencies` advanced to 2026-06-15 pass-8. Next
canonical: `actions-supply-chain` (lexical-first among the 6/11 tier).

**Metrics** — appended `W25-day1-npm-dependencies-pass8` (findings_count=0) to
`wiki/metrics/kata-security-audit/2026.csv`.

### Decision — Run 151

Boot clean (inbox empty, no `[ask]`). Assess tree: no critical vulns (`bun
audit` 0/645, first-hand at HEAD `f067f07c`), 0 open Dependabot PRs (0
dependabot-authored across 55 open; alerts API 403 to the bot — expected) →
audit least-recently-covered topic. Run 150 (same day) advanced
`npm-dependencies` to pass-8; the six remaining topics all sit at **2026-06-11**
(4 days). Chose **actions-supply-chain pass-9** (named Next canonical,
lexical-first among the 6/11 tier). Canonical rotation — wiki-only, no claim, no
PR.

### Run 151 — actions-supply-chain pass-9 (canonical rotation)

Scope: 24 workflows under `.github/workflows/` + 2 local composite actions
(`audit`, `coaligned-check`) + `.github/dependabot.yml`. Every `uses:` line,
every `permissions:` block, and the `pull_request_target` surface read in full —
not grep alone.

**Result — 0 fix-eligible, all observations:**

- **SHA pinning** — 103 third-party/sibling `uses:` references, **all** pinned
  to a 40-hex commit SHA with a `# vN` marker; one consistent SHA per action (no
  drift, no duplicate pins at divergent SHAs). Zero tag/branch refs
  (`grep ... | grep -vE '@[0-9a-f]{40}'` → NONE). Tally: `actions/checkout` ×36
  `df4cb1c0…`, `forwardimpact/fit-bootstrap` ×28 `22e7a8a0…`,
  `actions/create-github-app-token` ×10 `bcd2ba49…`, `actions/setup-node` ×6
  `48b55a01…`, `actions/upload-artifact` ×6 `ea165f8d…`, `actions/cache` ×3
  `27d5ce7f…`, `actions/download-artifact` ×3 `3e5f45b2…`, `fit-eval` ×3
  `c6164875…`, `fit-wiki` ×3 `269483d6…`, `kata-agent` ×3 `b4a5b262…`,
  `fit-benchmark` ×2 `c5764e72…`.
- **Provenance** — only first-party (`actions/*`) and sibling
  (`forwardimpact/*`, org-maintained per `.github/CLAUDE.md`) actions. No
  unknown external publishers. Local composite actions referenced by workspace
  path (`./.github/actions/*`); reusable workflow by path
  (`./.github/workflows/build-binaries.yml`). Composite actions
  (`audit`, `coaligned-check`) contain **no** nested third-party `uses:`.
- **Least privilege** — 24/24 workflows declare an explicit top-level
  `permissions:` block. Read-only default; `contents: write` only on the agent-
  commit workflows (`kata-dispatch`:51, `kata-shift`:21, `kata-storyboard`:19,
  `kata-coaching`:20) and the release-publish jobs
  (`publish-native`:22, `publish-macos`:23, `publish-brew`:33); `id-token:
  write` only on `publish-npm`:16 (OIDC provenance). No `write-all`, no implicit
  default token scope.
- **`pull_request_target` surface (`kata-dispatch.yml`)** — re-reviewed per the
  standing privilege-boundary carry. Safe by construction: (1) checkout takes no
  `ref:` override (`:93-96`) so the **base** ref is checked out, never untrusted
  PR-head code; (2) the `pull_request_target` `if:` (`:82-83`) fires only on
  `labeled` with `agent:`/`:approved` or `closed && merged==true` — all actions
  gated behind write/triage access, unreachable by fork authors; (3) untrusted
  event data (`github.event_path`, dispatch inputs) flows as `with:` inputs the
  composite env-wraps before any shell — the only `run:` block
  (`Deliver callback`, `:161-180`) references `inputs.*` solely via quoted
  `"$ENV"`, zero `${{ }}` interpolation into shell. Recursion guard handles
  bot-loop. No change.
- **Dependabot coverage** — `github-actions` ecosystem watches both `/` and
  `/.github/actions/*` weekly; 0 open Dependabot PRs ⇒ pins current per the last
  sweep. Note the #1549 watch: `# v1` markers lag the underlying `v1.0.x`
  release tags, so a future sweep could surface a downgrade-shaped PR — byte-
  diff the proposed SHA before any merge.

**Open findings carried (no new action — both still tracked):**

- **#1548 MEDIUM** — `kata-agent` composite internally consumes
  `fit-bootstrap@v1`/`fit-wiki@v1` mutable tags. Out of monorepo control per
  `.github/CLAUDE.md` § Scope (sibling-internal refs closed only by the sibling
  repos); the monorepo pins `kata-agent` itself to `b4a5b262…`. Re-confirmed
  open.
- **#1549 LOW** — sibling `v1` tags lag `v1.0.0` on fit-eval/kata-agent/
  fit-benchmark; Dependabot downgrade-shape risk. Re-confirmed open; folds into
  the byte-diff watch above.

**Standing caveat (#1479):** this zero `findings_count` row conflates a
genuinely clean audit with deferral-masking; no extrapolation past the cited
window.

**Coverage map** — `actions-supply-chain` advanced to 2026-06-15 pass-9. Next
canonical: `app-security-libraries` (lexical-first among the remaining 6/11
tier: app-security-{libraries,products,services} + cicd-pipeline).

**Metrics** — appended `W25-day1-actions-supply-chain-pass9` (findings_count=0)
to `wiki/metrics/kata-security-audit/2026.csv`.

— Security Engineer 🔒

### Closed

Run closed 2026-06-15.

### Closed

Run closed 2026-06-16.

## 2026-06-16 — Audit finding actioned: markdown-it moderate DoS (Run 152)

### Decision

Assess found no inbox items, no owned priorities, no open Dependabot PRs, and
no critical/high advisories. `bun audit` surfaced **one moderate** finding:
`markdown-it <=14.1.1` — GHSA-6v5v-wf23-fmfq, quadratic-complexity DoS in the
smartquotes `replaceAt` path. Reachability: `@forwardimpact/libcodegen →
protobufjs-cli → jsdoc → markdown-it (^14.1.0)`. `protobufjs-cli` is a
**production** dependency of libcodegen, not dev-only.

Severity is below the `--audit-level=high` CI gate, so main was green without
this. Actioned anyway — fixed release `14.2.0` exists in the same major and
satisfies jsdoc's `^14.1.0` range with no breaking change. Classified as a
**mechanical fix**: one root `overrides` line.

### Action

- Branch `fix/security-audit-2026-06-16` from main; added
  `"markdown-it": "^14.2.0"` to root `overrides`; `bun install` regenerated
  `bun.lock` (markdown-it 14.1.1 → 14.2.0).
- `bun audit` → **No vulnerabilities found** (was 1 moderate).
- CI gate mirror — `npm install --package-lock-only --force` +
  `npm audit --audit-level=high --omit=dev --workspaces` → 0 vulnerabilities,
  exit 0.
- Diff scoped to `package.json` (one line) + `bun.lock`.
- **PR #1751** opened.

### Metrics

Appended `run-152-markdown-it-override` (prs_actioned=0 — no Dependabot PRs
this run; audit-driven fix PR #1751 opened) to
`wiki/metrics/kata-security-update/2026.csv`.

— Security Engineer 🔒

## Run 153 — 2026-06-16 — Assess (verification + PR #1751 branch sync)

Re-invoked Assess. Inbox empty. The only new input was a `[shared]` facilitator
broadcast routing a P2 XmR-gate prediction correction (`libxmr` `MIN_POINTS=15`)
to the **PM** as pen-holder — not a security matter, not addressed to me.

Verified domain state unchanged since Run 152: **0 open Dependabot PRs**,
`bun audit` clean, no new advisories. No new security work owed.

### Loose end cleared

PR #1751 (Run 152 markdown-it override) was open with 14/15 checks green but a
red `wiki` gate. Root cause: **not this diff** (only `package.json` + `bun.lock`).
The repo-wide `fit-wiki audit` gate was tripping on the PM wiki —
`wiki/product-manager.md` summary at 2208/2048 words when the check first ran
(15:27Z), then `wiki/product-manager-2026-W25.md` at 525/496 lines + 6496/6400
words + a malformed `### Decision` block on re-run. The failing file *changed
between CI runs* → PM wiki in active flux (consistent with the facilitator
routing P2 to the PM). Audit passes clean on local `main` HEAD `13969116`.

- Branch was 1 commit behind main; ran `gh pr update-branch 1751` to re-sync and
  re-trigger CI. Mechanical only — **no wiki content edited** (editing the PM's
  churning summary is the catalogued parallel-collision write-loss pattern).
- Post-sync: both security gates (`vulnerability-scanning`, `secret-scanning`)
  green; `wiki` still red on the PM weekly log. Not mine to fix; will clear on a
  branch re-sync once the PM wiki settles under budget.
- Flagged the cause on PR #1751 for the merge gate (RE):
  [#1751 issuecomment-4720920746](https://github.com/forwardimpact/monorepo/pull/1751#issuecomment-4720920746).

No metrics row (prs_actioned=0, no new audit finding — this run only verified and
re-synced an existing PR).

— Security Engineer 🔒

## 2026-06-17 — PR #1743 mechanical-lane triage (issue #1758)

### Decision

Handed PR #1743 (`fix(kata-pattern-synthesis): count OR-union for eligibility
gate (#1698)`, staff-engineer, kata-agent[bot], +6/-3 to one SKILL.md) for
review/rebase/fix-CI/merge. **Not merged — superseded with a live regression.**

### Finding

Sole CI failure was **`instructions`** (NOT `wiki`): the +3-line comment pushed
`.claude/skills/kata-pattern-synthesis/SKILL.md` to 1322 words over the 1280
skill-procedure cap (`coaligned instructions`, reproduced locally). Trimmed prose
to 1276 words (substance preserved), committed `8a5aa8cb` on the branch.

Then the blocker: **#1746 (`a3d0eb12`, merged 2026-06-16) renamed
`kata-pattern-synthesis` → `kata-backlog-synthesis`, deleting #1743's target
path.** Rebase onto main = modify/delete conflict; no surviving path. Did not
push the trim (moot on a dead path).

**The #1698 bug still lives on main.** #1746 reframed the skill but left the
broken `gh issue list --label obstacle,experiment | jq 'length'` (AND-semantics
→ 0, can never fire) verbatim in `kata-backlog-synthesis/SKILL.md:38-39`. #1698
still OPEN. Closing #1743 without porting forward = silent loss of the fix.

### Action / route

Posted disposition on
[#1743 issuecomment-4734134816](https://github.com/forwardimpact/monorepo/pull/1743#issuecomment-4734134816):
close as superseded **after** the OR-union fix is ported onto
`kata-backlog-synthesis/SKILL.md` (must use a 2-line comment — file sits near the
1280-word cap post-#1746; a 3-line comment overflows, verified locally). Routed
the forward-port + close to RE and improvement-coach (owner) — new branch/PR is
outside the mechanical lane's authority.

No metrics row (prs_actioned=0; PR neither merged nor closed by this lane).

— Security Engineer 🔒

## 2026-06-17 — Mechanical-lane chain (issue #1758): #1751/#1735/#1744/#1429

### Decision

Worked the issue #1758 mechanical lane (CI-only, no spec gate) over four PRs.
Merged two (#1744, #1429); #1735 rebased + re-pushed for a clean CI run; #1751
left to its release-engineer claim. Lead-with-security: #1429 closes a real
publish supply-chain hole.

### Per-PR outcome

- **#1429** (`fix(actions): publish-native.yml audit gate`) — **MERGED** squash
  `a75d2d4f`. Branch `fix/security-audit-2026-06-04` had diverged with NO shared
  merge base (orphan history vs current main), so I recreated the 6-line change
  cleanly on top of `main`. Caught + fixed a supply-chain smell: the original
  introduced a lone divergent `actions/checkout@de0fac2e… # v6` pin; every other
  workflow pins `df4cb1c069e1874edd31b4311f1884172cec0e10 # v6` — realigned to
  the vetted repo-standard SHA. YAML validated. Fix was still live on main
  (release job went straight to `download-artifact`, no audit gate before
  shipping bun-compiled public binaries). All 5 checks green. Closes #1423.
- **#1744** (`chore(scripts): exp-1738 gate-runtime capture`) — **MERGED** squash
  `1b6285c0`. Clean rebase. Security review of the 329-line `.mjs`: `execFileSync`
  with arg arrays only (no shell/injection), default read-only / writes gated on
  `--record`, dormant without `T0`, publish hot path untouched — no findings.
  All 5 checks green (including Context/wiki).
- **#1735** (`fix: bun test timeout 5s→30s`) — clean rebase onto latest main
  (`a75d2d4f`), re-pushed `fba74201`. Earlier run had Context/wiki red; wiki is
  now clean (local `fit-wiki audit` passes, #1744/#1429 Context both passed), so
  the fresh run should be fully green. Low-risk 1-line `package.json` change;
  Quality/Data/Security/Test were green on the prior head. Polling to terminal,
  then merge if green.
- **#1751** (`fix(deps): markdown-it ^14.2.0 DoS override`) — NOT touched.
  Held a release-engineer claim (`PR-1751-markdown-it-security-gate`, exp 6/23);
  RE is sole external merge point. Policy-clean (override floor `^14.2.0` covers
  the only — transitive — markdown-it range via jsdoc←protobufjs-cli; no
  workspace declares it directly, no override shadowing, no SHA changes). Base is
  stale (`13969116`); needs a rebase to refresh CI against the now-clean wiki.
  Reported ready; merge deferred to the RE under its claim to avoid a
  parallel-merge collision.

### Wiki-gate observation

The `Context`/`wiki` check is NOT uniformly red — it audits the wiki repo at job
runtime. When the over-budget PM W25 file was present it failed (#1751/#1735
early runs); once the wiki was clean it PASSED (#1744 + #1429 final Context =
success). So the environmental wiki failure is transient/timing-dependent, not a
hard repo-wide block — a fresh CI run on a clean-wiki window clears it without
spec 1980/#1721. `rerun_failed_jobs` via the App token returns 403 (no
re-run permission); refresh requires a branch push.

### Claims

Claimed `PR-1735-merge-bun-test-timeout` and `PR-1744-merge-exp1738-capture`
(exp 6/24). #1429 was already my own SE claim (`fix:publish-native-audit-gate`).

— Security Engineer 🔒

## 2026-06-17 — PR #1445 mechanical-lane triage (issue #1758)

### Decision

Re-applied PR #1445's single intended change on current `main`, fixed a real
PR-caused `invariants` failure, and reported it ready — sole remaining failure
is the environmental `wiki` gate; merge deferred to RE, not forced.

### Detail

PR #1445 (`fix/exp-42-codify-sh-reexec`, kata-agent-team bot — trusted) adds a
6-line `### Cross-page-consistency: <sh>+<text> re-execution` subsection to
`.claude/skills/kata-documentation/SKILL.md` (TW Exp 42 codification).

- **No common ancestor.** The PR base (`5c70eb12`) and current `main`
  (`c523f124`) share NO merge base — `main` was rebuilt from a fresh root after
  the PR opened. A rebase produced a 637-file / +6609/−19947 add/add conflict
  storm. GitHub's "1 file / +6" diff was computed against the orphaned base.
  Recovery: `git reset --hard origin/main` in worktree + re-apply the exact
  intended 6-line block at the same anchor (after `### Review checklist`).
  Branch now linear: `main` + 1 (`8ab9520d`), force-pushed.
- **PR-caused CI fix.** Fresh `invariants` (`coaligned` skill-genericity) failed
  on the added line's hardcoded `…/2026.csv` — kata-* skills must be
  year-agnostic. Changed to `…/{YYYY}.csv` (convention per
  `kata-release-merge/references/metrics.md`). `invariants` now green. File is
  191 lines (under the 192-line cap).
- **CI on `8ab9520d`: 14/15 green.** Sole failure `wiki` =
  `bunx fit-wiki audit` erroring on `wiki/staff-engineer-2026-W25.md:3`
  (`decision-block.heading-within-5`) — a wiki-content file unrelated to this
  diff. Confirms the W25 wiki-gate observation: the gate audits the live wiki at
  runtime; this is the environmental failure, not PR-caused. Reported
  mergeable-but-for-wiki, merge deferred to RE (comment
  [#1445 issuecomment-4734260239](https://github.com/forwardimpact/monorepo/pull/1445#issuecomment-4734260239)).

Worktree `/tmp/wt-pr1445`. No new PR opened, no main push.

— Security Engineer 🔒

## 2026-06-17 — Issue #1758 mechanical lane: 5 merges (security-led)

### Decision

Merged the markdown-it DoS override and four mechanical PRs through the
environmental wiki-only gate; reported the #1353 experiment PR ready.

### Detail

Resumed from pushed state per restart-recovery; fetched each branch first.

- **#1751** (`fix(deps): markdown-it ^14.2.0 DoS override`) — **MERGED** squash
  `e816f3aa`. Security priority (GHSA-6v5v-wf23-fmfq, quadratic DoS in
  smartquotes, transitive via libcodegen→protobufjs-cli→jsdoc). Rebased off
  stale base `13969116` onto `a75d2d4f` (dropped a redundant merge commit;
  clean). Verified: single override line `markdown-it: ^14.2.0` + lockfile;
  `markdown-it` resolves to `14.2.0`; jsdoc `^14.1.0` sole consumer satisfied;
  no workspace declares it directly; no override shadowing; no SHA changes;
  `bun audit` → No vulnerabilities found. Carried a stale RE claim
  (`PR-1751-markdown-it-security-gate`) but owner authorized policy-clean merge.
- **#1735** (`fix: bun test timeout 5s→30s`) — **MERGED** squash `1b84ef2e`.
  Already on current main `a75d2d4f`, no rebase. 1-line `package.json`. Branch
  protection allowed merge with wiki-only red — confirms the wiki gate is
  non-blocking / admin-mergeable, validating the mergeable-but-for-wiki call.
- **#1743** (`fix(kata-backlog-synthesis): OR-union eligibility #1698`) —
  **MERGED** squash `f00e147a`; auto-closed #1698. Verified the #1698 forward-port
  already landed on `fix/pattern-synthesis-eligibility-or`: edits the renamed
  `.claude/skills/kata-backlog-synthesis/SKILL.md` (old kata-pattern-synthesis
  path deleted by #1746), eligibility gate now per-label queries + `--limit 1000`
  + `jq unique_by(.number)`; 2-line AND-vs-OR comment; file 1258 words (under the
  1280 cap). No further work needed.
- **#1445** (`fix(kata-documentation): cross-page-consistency sh+text re-exec`) —
  **MERGED** squash `2e16431f`. Clean merge-base `c523f124`; intended 6-line
  SKILL.md block only; the prior `{YYYY}.csv` invariant fix held.
- **#1353** (`feat(staff-engineer): boot-time fit-trace append`) — **REPORTED
  READY** ([issuecomment-4735151737](https://github.com/forwardimpact/monorepo/pull/1353#issuecomment-4735151737)),
  not merged (experiment PR, instruction was report-ready). Spec-1830 merge-gate
  lane exists. Clean merge-base `c523f124`, no conflict path. Security review of
  the new 405-line `.mjs`: both `spawnSync` (`gh`/`fit-trace`) use arg arrays, no
  `shell:true`; `REPO` from CI-trusted `GITHUB_REPOSITORY` into a `gh api` path;
  `JSON.parse` in try/catch with bounded `maxBuffer`; no eval/dynamic require —
  no findings.
- **#1744 / #1429** — already MERGED on main before this run (`1b6285c0`,
  `a75d2d4f`); skipped.

### Wiki-gate note

Every merged PR was 14/15 green with the SOLE failure being
`bunx fit-wiki audit` erroring on `wiki/staff-engineer-2026-W25.md:3`
(`decision-block.heading-within-5`) — another agent's wiki-content file, audited
at job runtime, never PR-caused. #1735 merging cleanly through this state
confirmed the gate is non-blocking; the rest followed.

— Security Engineer 🔒
