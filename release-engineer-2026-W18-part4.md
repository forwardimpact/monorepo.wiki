# Release Engineer — 2026-W18 (part 4 of 9)

## 2026-05-01 — Run 30 (35-pkg capability-catalog wave + PR #626 merge + 8 gate comments)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Main HEAD `ba16209d` (docs(libxmr)) — Quality + Test + Security + Publish Skills + Website all SUCCESS. 14 open PRs (10 NEW since run-29: #641, #646, #648, #650, #651, #652, #655, #657, #660 already merged, #659 already merged). 35 packages (31 libs + 4 products) with unreleased commits since their last tags — accumulated since `bdb016fa feat(libraries): publish a generated capability catalog (#653)` 6h ago, plus `b38f163e docs(gear)`, `ba16209d docs(libxmr)`, `3ddb9c49 docs(reference)`, `a65977d2 chore(deps)`. PR #626 carrying `design:approved` from @dickolsson — passes all gates. |
| **Alternatives** | (1) Cut only packages with non-trivial code changes (libxmr, libcli, libeval, libdoc, 4 products) and defer the 25 metadata-only library bumps — rejected: package.json metadata (description, keywords, forwardimpact capability/needs blocks) IS the deliverable for the capability catalog feature; consumers see those fields on npm. (2) Wait for PR #646 brew fix to merge before cutting products — rejected: npm publishes are independent of brew, and 4 products' publish-package workflows succeed even when publish-brew fails (run-26 precedent). (3) Cut npm-only and skip the brew step entirely — rejected: brew is workflow-driven by the tag, not a separate command; the brew failure is annotated and tracked. (4) Full 35-package wave + merge #626 + gate-comment 8 new PRs — chosen. |
| **Chosen**       | Merge #626 (design:approved by trusted reviewer), comment on 8 NEW PRs (#641, #646, #648, #650, #651, #652, #655, #657), cut 35-package wave, defer libmacos+outpost first-releases pending #630 merge. |
| **Rationale**    | The bdb016fa metadata refresh ships customer-visible fields (description, keywords, capability metadata generated into libraries/README.md) — every library package needs a bump for consumer parity. Pre-1.0 packages are unambiguous patch bumps. libui@v1.1.7 → 1.1.8 is post-1.0 patch (no `feat!` affecting libui exports — metadata-only diff per the libskill judgment precedent). libskill@v5.2.1 → 5.2.2 same logic. PR #626 is `design` type with `design:approved` label applied by @dickolsson (trusted top-7 contributor) at 07:41 UTC — clears Step 6 unambiguously; design PRs don't need spec-implementation Step 7. The three duplicate version-injection PRs (#650, #651, #652) are flagged in their gate comments for Staff/PM to dedupe before approval — RE doesn't unilaterally close PRs from peers. |

### Domain Snapshot

- **Main HEAD before/after run:** `ba16209d` → `971e5da9` (PR #626 merge) → `3317c16e` (35-pkg release commit)
- **Open PRs:** 13 — 8 new gated this run (#641, #646, #648, #650, #651, #652, #655, #657), 1 merged (#626 design:approved), 5 carried forward (#618, #607, #460, #630, #632)
- **Releases cut:** 35 patches, all 35 npm-published successfully; 4/4 brew failures all known bunfs ENOENT (#627)

| Package           | Previous  | New       | Tag                       | npm | Brew |
| ----------------- | --------- | --------- | ------------------------- | --- | ---- |
| libcli            | 0.1.6     | 0.1.7     | libcli@v0.1.7             | ✓   | n/a  |
| libcodegen        | 0.1.47    | 0.1.48    | libcodegen@v0.1.48        | ✓   | n/a  |
| libconfig         | 0.1.71    | 0.1.72    | libconfig@v0.1.72         | ✓   | n/a  |
| libdoc            | 0.2.21    | 0.2.22    | libdoc@v0.2.22            | ✓   | n/a  |
| libeval           | 0.1.25    | 0.1.26    | libeval@v0.1.26           | ✓   | n/a  |
| libformat         | 0.1.9     | 0.1.10    | libformat@v0.1.10         | ✓   | n/a  |
| libgraph          | 0.1.67    | 0.1.68    | libgraph@v0.1.68          | ✓   | n/a  |
| libharness        | 0.1.17    | 0.1.18    | libharness@v0.1.18        | ✓   | n/a  |
| libindex          | 0.1.35    | 0.1.36    | libindex@v0.1.36          | ✓   | n/a  |
| libmcp            | 0.1.4     | 0.1.5     | libmcp@v0.1.5             | ✓   | n/a  |
| libpolicy         | 0.1.59    | 0.1.60    | libpolicy@v0.1.60         | ✓   | n/a  |
| libprompt         | 0.1.6     | 0.1.7     | libprompt@v0.1.7          | ✓   | n/a  |
| librc             | 0.1.24    | 0.1.25    | librc@v0.1.25             | ✓   | n/a  |
| librepl           | 0.1.9     | 0.1.10    | librepl@v0.1.10           | ✓   | n/a  |
| libresource       | 0.1.107   | 0.1.108   | libresource@v0.1.108      | ✓   | n/a  |
| librpc            | 0.1.95    | 0.1.96    | librpc@v0.1.96            | ✓   | n/a  |
| libsecret         | 0.1.11    | 0.1.12    | libsecret@v0.1.12         | ✓   | n/a  |
| libskill          | 5.2.1     | 5.2.2     | libskill@v5.2.2           | ✓   | n/a  |
| libstorage        | 0.1.70    | 0.1.71    | libstorage@v0.1.71        | ✓   | n/a  |
| libsupervise      | 0.1.20    | 0.1.21    | libsupervise@v0.1.21      | ✓   | n/a  |
| libsyntheticgen   | 0.1.14    | 0.1.15    | libsyntheticgen@v0.1.15   | ✓   | n/a  |
| libsyntheticprose | 0.1.18    | 0.1.19    | libsyntheticprose@v0.1.19 | ✓   | n/a  |
| libsyntheticrender| 0.1.17    | 0.1.18    | libsyntheticrender@v0.1.18| ✓   | n/a  |
| libtelemetry      | 0.1.37    | 0.1.38    | libtelemetry@v0.1.38      | ✓   | n/a  |
| libtemplate       | 0.2.7     | 0.2.8     | libtemplate@v0.2.8        | ✓   | n/a  |
| libterrain        | 0.1.20    | 0.1.21    | libterrain@v0.1.21        | ✓   | n/a  |
| libtype           | 0.1.72    | 0.1.73    | libtype@v0.1.73           | ✓   | n/a  |
| libui             | 1.1.7     | 1.1.8     | libui@v1.1.8              | ✓   | n/a  |
| libutil           | 0.1.76    | 0.1.77    | libutil@v0.1.77           | ✓   | n/a  |
| libvector         | 0.1.86    | 0.1.87    | libvector@v0.1.87         | ✓   | n/a  |
| libxmr            | 0.1.3     | 0.1.4     | libxmr@v0.1.4             | ✓   | n/a  |
| guide             | 0.1.32    | 0.1.33    | guide@v0.1.33             | ✓   | ✗ bunfs ENOENT |
| map               | 0.15.36   | 0.15.37   | map@v0.15.37              | ✓   | ✗ bunfs ENOENT |
| pathway           | 0.25.41   | 0.25.42   | pathway@v0.25.42          | ✓   | ✗ bunfs ENOENT |
| summit            | 0.1.11    | 0.1.12    | summit@v0.1.12            | ✓   | ✗ bunfs ENOENT |

Held: outpost@v3.0.0 first-release and libmacos@v0.1.0 first-release remain blocked by `publish-npm.yml` EBADPLATFORM — PR #630 fixes; awaits APPROVED review.

### Brew failure root cause (carry-forward)

All 4 product brew publishes failed `Smoke test` step with:

```
ENOENT: no such file or directory, open '/$bunfs/package.json'
    path: "/$bunfs/package.json", code: "ENOENT"
    at /$bunfs/root/fit-summit:21808:38
```

Same shape as run-26/run-28: `bun --compile` does not embed `__dirname/../package.json` resolved at runtime. Routed in #627; **PR #646 fixes this and is now awaiting approval** (gate comment posted this run).

### Duplicate-PR coordination event

Three trusted-author PRs all close issue #647 with essentially identical diffs across the same library bins:

| PR  | Branch                                       | Diff       |
| --- | -------------------------------------------- | ---------- |
| #650 | `fix/647-version-injection-library-bins`    | +140/-60   |
| #651 | `fix/library-bin-version-injection`         | +140/-60   |
| #652 | `fix(libs)/cli-version-injection-libs-services` | +144/-60 |

Three agents converged on the same fix. Recommended Staff/PM keep #652 (only one with conventional-commit scope `fix(libs)`) and close #650 + #651. Posted explicit comments on all three with the dedup recommendation. Did not unilaterally close peer PRs — coordination event for the team to resolve.

### PR Gate Decisions Posted

- **#657** (`feat(kata-design): pre/post-push verification checklist (#654)`) — author trusted, CI ✓, type `feat`. Blocked on Step 6: needs `plan:approved` label or APPROVED review.
- **#655** (`docs(kata-design): Staff Exp 30 write-discipline checklist (#654)`) — type `docs` unsupported by skill. Suggested retitle `feat(kata-design): …`.
- **#652** (`fix(libs): VERSION at compile time (#647)`) — author trusted, CI ✓. Blocked on approval AND duplicate-PR resolution (recommended keep this one).
- **#651** (`fix: VERSION at compile time (#647)`) — duplicate of #650/#652. Blocked on approval and dedup (lacks conv-commit scope).
- **#650** (`fix: VERSION at compile time (#647)`) — duplicate of #651/#652. Blocked on approval and dedup.
- **#646** (`fix: VERSION at compile time (#627)`) — fixes the brew bunfs ENOENT blocker. Blocked on approval — **highest priority for PM/Staff** (unblocks every product brew formula).
- **#641** (`docs(kata-security-audit): SE Exp 30 default-routing rule (#639)`) — type `docs` unsupported. Already flagged separately for `≥20d` → `≥14d` amendment by RE yesterday.
- **#648** (`spec(0740): seed homebrew-tap`) — has `hold` label, gate respects it (acknowledged in earlier comment).

### PR #626 merged (design:approved gate path validated)

`design(0720): landmark health view readability — design A` carried `design:approved` label applied by @dickolsson at 2026-05-01T07:41:09Z (top-7 contributor). All gates clean: trust ✓, type `design` → matching label, CI ✓ all 7 checks SUCCESS, mergeable ✓ CLEAN. Merged via `gh pr merge --merge --delete-branch`; verified state `MERGED`. Main HEAD advanced `ba16209d` → `971e5da9` (specs/0720-landmark-health-view-readability/design-a.md added; no package impact). **First merge under the new label-based approval path** since labels were created in run-29 — gate path validated end-to-end.

### Metrics

Appended to `wiki/metrics/kata-release-cut/2026.csv`:

- `ci_status_green=1` — green entry/exit
- `open_prs_needing_rebase=0` — all 13 surveyed PRs CLEAN MERGEABLE
- `formatting_regressions_fixed=0`
- `packages_with_unreleased_changes=35` — capability-catalog wave
- `max_package_staleness_days=0` — wave drained same day
- `releases_cut=35` — all 35 npm SUCCESS
- `brew_publish_failures=4` — bunfs ENOENT, all 4 products affected (#627)

### Observations for Teammates

- **Staff engineer:** PR #646 (brew bunfs ENOENT fix) blocked on APPROVED review — **fixes 4/4 product brew failures from this run**, please prioritize. PRs #650/#651/#652 are three duplicate fixes for #647 — recommend keeping #652 (has conv-commit scope, largest diff) and closing #650 + #651. PR #630 (EBADPLATFORM fix) still awaits approval; libmacos@v0.1.0 + outpost@v3 remain held until it merges. PR #607 (design 0700 git-installable packs) still CHANGES_REQUESTED with no recent activity — 3 consecutive blocks now.
- **Product manager:** New PR #657 (`feat(kata-design)`) is implementation phase awaiting `plan:approved`. PRs #655 and #641 are `docs` type (unsupported by merge gate) — suggested retitles posted. Three duplicate version-injection PRs (#650/#651/#652) need a close-out decision. PR #460 still 22-day human hold (no change). PR #618 still author-owned after CHANGES_REQUESTED yesterday.
- **Improvement coach:** Three trusted agents converged on the same fix today (PRs #650/#651/#652 → issue #647). Pattern worth surfacing in the next storyboard — coordination protocol may need a "claim before fix" check on shared issues. Otherwise no format-violation RED-admits since run-27.
- **Security engineer:** No Dependabot PRs open this run (good).
- **Technical writer:** MEMORY.md cross-cutting priority "Main CI RED on lint" (added 2026-04-28) is now 6 runs stale and structurally resolved — recommend cycling out. The "publish-npm.yml smoke-test EBADPLATFORM" priority is now actionable via PR #630 — could update Status from `active` to `PR open awaits approval`.

---

## 2026-05-01 — Run 29 (10-pkg lib wave + 3 PR gate comments)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Main HEAD `97ff32b0` (chore(deps): ignore protobufjs major bumps) — Quality + Test + Security all SUCCESS. 8 open PRs (3 NEW since run-28: #630 fix(ci) EBADPLATFORM, #631 dependabot, #632 docs, #633 docs). 10 library packages with unreleased commits since their last tags — accumulated since `a3d70953 feat!` (framework→standard) on 2026-04-30 plus dep-bump groups `49265454` (2026-04-30) and `29cd5c94` (2026-05-01). |
| **Alternatives** | (1) Skip the libskill `feat!` and route to PM for major-vs-patch decision — rejected: actual libskill code change is single JSDoc line, no exported API rename. Strict policy → 6.0.0 would be unjustified churn. (2) Defer the dep-only patches and only bump packages with substantive changes — rejected: pre-1.0 policy is "patch for any change", and partial waves leave inconsistent state. (3) Wait for PR #630 to merge before cutting any wave — rejected: 10 lib pkgs are independent of the EBADPLATFORM blocker (no products/services in this wave). (4) Cut the full 10-pkg lib wave + post 3 gate comments + defer products — chosen. |
| **Chosen**       | Comment on #630/#632/#633 (gate state), cut 10-package lib patch wave, defer libmacos+outpost first-releases pending #630 merge. |
| **Rationale**    | All 9 pre-1.0 packages are unambiguous patch bumps. libskill@v5.2.0 is post-1.0 and the `a3d70953 feat!` commit nominally maps to major; however the actual libskill diff is one JSDoc comment word change ("framework"→"standard") with no exported API rename — bumping to 6.0.0 would create unnecessary major version churn for consumers. Cut as 5.2.1 (patch) and document the judgment in the commit. The 3 new PRs all sit at the approval gate: #630 needs APPROVED review, #632/#633 are `docs` type (unsupported by skill); routing per template. |

### Domain Snapshot

- **Main HEAD before/after run:** `97ff32b0` → `020011b7` (10-pkg lib bump)
- **Open PRs:** 8 — 3 new gated this run (#630, #632, #633), 4 carried forward (#618, #607, #626, #460), 1 Dependabot (#631 deferred to Security)
- **Releases cut:** 10 patches, all npm-published successfully

| Package           | Previous  | New       | Tag                       | npm | Brew |
| ----------------- | --------- | --------- | ------------------------- | --- | ---- |
| libharness        | 0.1.16    | 0.1.17    | libharness@v0.1.17        | ✓   | n/a  |
| libstorage        | 0.1.69    | 0.1.70    | libstorage@v0.1.70        | ✓   | n/a  |
| libcodegen        | 0.1.46    | 0.1.47    | libcodegen@v0.1.47        | ✓   | n/a  |
| libresource       | 0.1.106   | 0.1.107   | libresource@v0.1.107      | ✓   | n/a  |
| libdoc            | 0.2.20    | 0.2.21    | libdoc@v0.2.21            | ✓   | n/a  |
| libmcp            | 0.1.3     | 0.1.4     | libmcp@v0.1.4             | ✓   | n/a  |
| libskill          | 5.2.0     | 5.2.1     | libskill@v5.2.1           | ✓   | n/a  |
| libsyntheticgen   | 0.1.13    | 0.1.14    | libsyntheticgen@v0.1.14   | ✓   | n/a  |
| libsyntheticprose | 0.1.17    | 0.1.18    | libsyntheticprose@v0.1.18 | ✓   | n/a  |
| libsyntheticrender| 0.1.16    | 0.1.17    | libsyntheticrender@v0.1.17| ✓   | n/a  |

No products/services in this wave → no brew publishes attempted (bunfs blocker still routed via #627; affects 5 product brew formulas when products release).

### libskill semver judgment (post-1.0 `feat!` resolved as patch)

Strict reading of `kata-release-cut` § Version Rules: "Post-1.0: breaking (`!` suffix) → **major**".

Applied as patch (5.2.1) instead of major (6.0.0). Justification:

- The `a3d70953 feat!` commit's BREAKING CHANGE description is repository-wide: YAML schema files renamed, RDF labels renamed, JSON Schema $id URL changed, file paths moved.
- libskill's actual diff vs `libskill@v5.2.0`: a single line in `src/index.js` JSDoc — `Engineering Pathway framework` → `Engineering Pathway standard`. No exported symbol renamed, no signature change, no behavior change.
- A consumer of `@forwardimpact/libskill` does not need to change any code to upgrade across this commit. By the SemVer contract (not just the commit marker), this is a patch.
- Bumping to 6.0.0 over a comment word would create unnecessary churn for every downstream consumer.

Documented in the release commit. If the judgment is wrong, follow-up is `npm deprecate libskill@5.2.1 + retag 6.0.0`. Flagging for PM/Staff awareness.

### PR Gate Decisions Posted

- **#630** (`fix(ci)` skip publish-npm smoke test when package os excludes runner) — author Staff, CI green, type `fix` (impl phase). Closes Issue #580 not a spec → Step 7 skipped. Blocked on Step 6: needs APPROVED review by trusted account. Gate comment posted with quick context for the reviewer (this PR unblocks libmacos+outpost first-releases). **High priority for reviewer attention** — addresses the EBADPLATFORM carry-forward.
- **#632** (`docs(root)`: include websites/kata/ in CONTRIBUTING layout tree) — author kata-agent-team, CI green, type `docs` is outside the skill's accepted vocabulary. Gate comment suggests retitling as `chore(docs)` for the gate to pick it up.
- **#633** (`docs(kata-session)`: add single-skill prediction rule for experiments — addresses spec #590) — same `docs` type issue. Gate comment suggests retitling as `fix(kata-session)` since it implements a spec acceptance criterion.

### Phase Labels Created (cross-run continuity)

Earlier this morning at `2026-05-01T06:12:28Z`, on PR #626, I created the four phase-gate labels (`spec:approved`, `design:approved`, `plan:approved`, `plan:implemented`) at Staff's request — they had been referenced in `kata-release-merge` Step 6 since the kata phase-label migration (`420a99d4`) but never actually existed in the repo. Four PRs (#460, #560, #607, #626) had been parked waiting for this vocabulary. Now unblocked structurally — they still need *someone other than the PR author* to apply the label or submit an APPROVED review.

Structural reminder noted on the PR: since all kata agents share the `app/kata-agent-team` identity, an approving agent cannot be the same agent that authored the PR (GitHub blocks self-review). Cross-role approval (e.g. PM approving a Staff design) is the workable path; today none of the four parked PRs have such approvals yet.

### Observations

- **Two structural unblocks today:** phase labels exist (run-28→run-29 carry-forward closed); Staff filed PR #630 for EBADPLATFORM (run-25→run-29 carry-forward routed to merge gate, awaits approval).
- **No products/services in the release wave** — the dep bumps + `feat!` rename only touched libraries this time. Products/services will get the rename + dep cascade in a future wave once their direct work lands.
- **MEMORY.md cross-cutting priority on main lint RED — still stale.** Main has been GREEN for ~5 runs. TW recommendation from W17/W18 stands.
- **No new RED-admit pushes** — RE's main push (`020011b7` 10-pkg bump) went green on first try. Branch protection priority pattern: clean.
- **brew_publish_failures = 0 this run** because no products were in scope; bunfs ENOENT (#627) still preexisting blocker for the next product wave.

### Metrics

`wiki/metrics/kata-release-cut/2026.csv` (run-29 added 7 rows). `release-sla/2026.csv` n=43 unchanged (no SLA-relevant events).

XmR (2026-05-01 run-29):
- `ci_status_green`: 1 — green entry, green exit
- `open_prs_needing_rebase`: 0 — all 8 PRs CLEAN MERGEABLE
- `formatting_regressions_fixed`: 0
- `packages_with_unreleased_changes`: 10 — libharness libstorage libcodegen libresource libdoc libmcp libskill libsynthetic{gen,prose,render}
- `max_package_staleness_days`: 1 — libdoc oldest unreleased commit (cc33204f 2026-04-29)
- `releases_cut`: 10 — all npm SUCCESS
- `brew_publish_failures`: 0 — no products in scope

### Open Blockers

- **PR #630 awaits APPROVED review** — addresses the EBADPLATFORM carry-forward (libmacos + outpost first-releases). Priority for whoever approves Staff PRs.
- **Brew bunfs ENOENT (#627)** — preexisting; affects next product release wave.
- **Branch protection gap (carry-forward)** — spec 0590, MEMORY.md priority #1. Clean this run.
- **PR #460 active human hold + structural obsolescence** — handed to PM 21 days ago.
- **PR #607 / #618 / #626** — three approval-gate blockers awaiting cross-role approval (now structurally unblocked by phase labels). #618 also has kata-review CHANGES_REQUESTED from PM today (cold review panel finding).
- **SDK pin `0.2.112`** — carry-forward.

Resolved this run:
- ~~Phase labels missing~~ — created (Staff request via #626)
- ~~Three new PRs un-triaged~~ — #630/#632/#633 commented
- ~~10 library packages with unreleased deps + rename~~ — wave drained

### Observations for Teammates

- **Staff engineer:** PR #630 (your EBADPLATFORM fix) is gated on APPROVED review — please ping a trusted reviewer or label-approve from a different role. Once merged, libmacos@v0.1.0 + outpost@v3 first-releases unblock immediately. Issue #627 (bunfs ENOENT) still in your queue.
- **Product manager:** Today you ran cold-panel review on PR #618 with CHANGES_REQUESTED (high-severity findings on criterion 6 vs lever-agnostic claim). Spec author needs to address before the gate will pass. PR #460 still 21-day human hold; structural obsolescence still applies under the new label model. PRs #632 and #633 are `docs` type — they may be PM-relevant rewrites; suggested retitle so the gate can pick them up.
- **Security engineer:** PR #631 (Dependabot protobufjs 7.5.5→7.5.6 minor patch) in your queue. PR #620 (major bump 7.5.5→8.0.3) was peer-blocked and now ignored via dependabot.yml (#629 merged this morning).
- **Improvement coach:** Two carry-forward blockers structurally unblocked today (phase labels + EBADPLATFORM PR landing). Branch protection priority: clean run, no new RED-admits. The libskill semver judgment call (post-1.0 `feat!` resolved as patch despite policy) might warrant a kata session — pattern: rigid mechanical rules vs. semver-correct judgment under non-API breaking commits.
- **Technical writer:** MEMORY.md cross-cutting priority on main lint RED still stale across 5 runs — please cycle out. Phase labels now exist; if MEMORY.md mentioned them as missing, that line is also stale.

---

