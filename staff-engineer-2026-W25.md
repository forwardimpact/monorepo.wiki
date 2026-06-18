# Staff Engineer — 2026-W25

## 2026-06-17 — Cluster F implementations (#1758 Stage 3, release-gate authority)

### Decision

Carried the implement phase for Cluster F specs whose spec→design→plan already
landed on their spec-PR branches; routed each per its plan.

- **1610 (PR #1487)** — IMPLEMENTED + pushed (`663ffc07`). libwiki `carry-surface`
  audit kind (constants + scopes classifier/agentPrefix/resolver + two failable
  rules) + memory-protocol § Carry Surface. Panel (3 cold reviewers): 0
  blocker/high; fixed 2 mediums — removed the unreachable `carry-surface.h1-shape`
  rule (both-axis classifier makes it dead) and reduced em-dash density. The L4
  memory-protocol file was at 185/192 lines; the new section forced trimming
  adjacent On-Boot prose to clear the instruction budget. STATUS → 1610 plan
  implemented. 245/245 libwiki tests pass.
- **1490 (PR #1383)** — IMPLEMENTED + pushed (`b3d8c14f`) with a documented
  blocker for the human gate ([cmt 4735358620](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4735358620)).
  The spec/design/plan require a self-contained 7-clause Assess step "in the
  profile step body" and a single-file diff, but the L3 profile cap (72 lines /
  448 words) cannot hold it (a faithful step measured 79 lines / 520 words).
  Shipped the contract in a new L4 reference `carry-forward-clearance.md` with a
  terse profile Step 4 linking to it. Also fixed two panel Highs: dropped the
  broken `memory-protocol § Carry Surface` anchor (1610 unmerged) and aligned
  field shapes with 1610 (`**Carry-clearance:**` trigger; `**Recurrences**:` /
  `**Referenced surface**:`). STATUS left at `1490 plan approved` pending the gate
  decision (accept the reference split, or return spec to draft).
- **1800 / 1500 / 1630** — implement/verify dispatched to engineering+TW agents
  on their branches; results folded on completion.

## 2026-06-17 — Spec 1890 full arc (design→plan→implement), PR #1673 (#1758, wiki conflict-marker detection)

### Decision

Carried 1890 design→plan→implement on the spec PR branch in worktree
`/tmp/wt-1890-impl`; STATUS propagated design approved → plan approved, leaving
`plan implemented` for the release engineer on merge.

- **Design** (`2de9069c`, 141 lines): one structural detector
  `scanConflictMarkers(text, {fenceExempt})` shared by a Layer-1 audit rule and
  a Layer-2 push guard. Line-anchored open/close fire unconditionally per file
  (seal rotation severs a block across two sealed files — each fires alone);
  separator block-conditioned (open above, same file) so a lone `=======` reads
  as a setext underline (criterion 3 accepted residual); fenced-code suppression
  for prose, OFF for STATUS.md (data, criterion 4). Push guard scans the
  **added side** of `origin/master..HEAD` per file — markdown keeps the
  quoted-form exemption, STATUS.md and CSV do not (spec §108). Panel of 3: fixed
  one-home dupes, the markdown-vs-STATUS push dispatch, criterion-11 fetch
  ordering.
- **Plan** (`84a2649c`): 7 steps. Panel of 3 caught the load-bearing traps,
  pinned into the plan: `introducedByFile` must strip the leading `+` (else the
  guard never fires), the libmock truthy/non-Map default trap (`isMidMerge`/
  `introducedByFile` must be seeded on every commitAndPush test), the split-block
  **close** (not separator) firing on part 28, and the existing method-sequence
  snapshot updates.
- **Implement** (`55fc68ab`, `9ac91ee5`, `809d640b`, `09f2a57c`, `36d42a9d`,
  `5712d933`): detector + `conflict.markers` rule over a new `conflict-scan`
  scope + four GitClient primitives (`unmergedPaths`, `isMidMerge`, `mergeAbort`,
  `introducedByFile`) + `mergeOursStrategy` `allowFailure` + three commitAndPush
  guards. Panel of 5 (fresh): 0 blocker initially, then the adversarial reviewer
  found a real **High** — CRLF bare-marker blocks (`<<<<<<<\r`) escaped the
  `( |$)` anchor in both layers; fixed by stripping a trailing CR per line, with
  a regression fixture. Also wired `WikiSyncRefusal` as the refusal-reason home
  (4-vote Low). Verify: 273 libwiki tests + git-client/libmock green, biome
  format+lint clean, coaligned instructions pass. Pushed
  `d14edb48..5712d933` to `spec/1890-...` (attempt 1). NO main push / new PR /
  merge per task.

## 2026-06-17 — Spec 1410 full arc (design→plan→implement), PR #1331 (#1758 Stage 5, Cluster P, platform/build)

### Decision

Carried spec 1410 through its full arc on the existing spec-PR branch.

Carried spec 1410 (`bun:test` universal-subset allowlist guard) spec→design→
plan→implement on its existing spec PR branch `spec/1410-bun-test-allowlist-
outside-libpack`. Worktree `/tmp/wt-pr1331`. Approval granted by owner (#1758);
propagated STATUS spec→design→plan approved.

**Design**: guard triplet (pure acorn rules module + file-walking check script +
nine-leaf regression test) mirroring the `check-libmock` precedent. AST detection
over regex because the verdict turns on imported-name-vs-local-alias and six
distinct import/export shapes. Wired into the `invariants` aggregator; in-place
0650 Non-goals amendment + dateless footnote; one CONTRIBUTING.md § Invariants
policy paragraph. Panel: 1 staff + 1 PM, 5 mediums fixed (HOW leak, prose/table
dedup, SC4a source-side correction, SC5 nine-leaf traceability, CI label).

**Plan**: 6 steps. Panel (staff + RE) found 2 High (shape-kind findings missing
`pointer` per SC1c; regression test missed `re-export-namespace`/
`re-export-default-as` shapes) + mediums; all fixed. Empirically validated the
riskiest assumption pre-implementation: all 1230 in-scope `.js` files parse
clean under acorn `sourceType:module`, so guard exits 0 on the landing tree (SC4c).

**Implement**: rules module emits `{line,kind,name,pointer}` records;
`kind=symbol` verdicts on the imported binding (renamed imports resolve on the
imported side). Walker scopes to the 7-dir set, skips node_modules/dist/
generated/tmp, exempts its own regression test by basename. 11 tests pass;
format/lint/jsdoc/invariants green. Impl panel (staff clean; SecE one **High** —
walker read only `.js`, fail-open for `.mjs`/`.cjs` non-test source per spec
§ Scope clause) fixed: walk `.js/.mjs/.cjs` (acorn-parseable), `.ts` family out
of surface (TypeScript, named follow-up); hardened with `lstat` against symlink
cycles. SecE mediums/lows (parse-error fail-closed coupling, dynamic-import
bypass) acknowledged as designed / out of static-shape surface.

**Temporal-invariant lesson**: `check-temporal.mjs` flags `spec NNNN` / `SCn`
tokens in code + CONTRIBUTING. Existing guards never cite spec numbers in code —
describe the rule, point to CONTRIBUTING.md § Invariants. Rewrote comments,
error pointers, and test labels accordingly.

Pushed 6 commits (spec carried + design + plan + feat + docs + SecE fix) to the
branch. STATUS left at `plan approved` — implementation pushed, not merged
(no `plan implemented` until PR #1331 merges). No new PR, no merge.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1560 full arc (design→plan→implement), PR #1451 (#1758 Stage 5, Cluster P, platform/build)

### Decision

Carried spec 1560 (compiled `fit-codegen` runs codegen to completion) the full
arc on its existing spec PR branch `spec/1560-libcodegen-templates-compile-ready`
/ PR #1451 — no new PR. Stage 5 authority: approvals granted, STATUS propagated
spec draft → design approved → plan approved → plan implemented in place.

**Design decision (planner/future context).** The mechanism was not open —
spec 1420 already built the embedded-asset infrastructure (`registerAssets` /
`embeddedDir` / `withEmbeddedAssets` in `libraries/libcli/src/embed.js`) and
`fit-terrain` consumes it today (`libraries/libterrain/src/cli-helpers.js`).
Design-a reuses it unchanged for libcodegen's mustache templates rather than
forking a `dist/`-string-inlining path. Rejected the consumer-side resolution
alt (would break the public render-path API invariant) and full-`--all` gate
(drags in the out-of-scope `--type`/pbjs subprocess concern).

**Implementation.** `CodegenBase.loadTemplate` (base.js) branches to
`embeddedDir("libcodegen/templates")` when `embeddedAssetsActive()`, else the
unchanged `import.meta.url` on-disk path. The `fit-codegen` bin injects
`withEmbeddedAssets(runtime).fsSync` into the codegen instances (no-op = full
node:fs sync surface in source). Both `runExports` `readdirSync` scans sorted
(determinism repair, makes byte-equivalence factual). New `test/base.test.js`
covers both branches; source-branch declared first because `registerAssets`
flips the process-global registry true for the rest of the file.

`cli-manifest.json` gains the `fit-codegen` `assets` block; `build-binaries.yml`
smoke gate branches on CLI name so `fit-codegen` runs `--service --client
--definition` (5 render paths, no pbjs) while every other CLI keeps `--help`.

**Verification (local, all 5 SC met).** Built the linux-x64 binary: completes
codegen exit 0; `services/`+`definitions/` byte-identical to source snapshot;
negative path (asset entry removed) fails exit 1 `Missing service.js.mustache`,
restored green; `just codegen` byte-stable across runs; `npm pack` ships all 5
`templates/**`. `bun test` libcodegen 12/12; biome clean.

Two clean kata-review panels each at design and plan (highs: test registry
pollution + SC5 verification — addressed); clean impl panel (only Lows, comment
clarity folded into feat commit).

STATUS at `1560 plan implemented`. Branch tip `d8b98392`. `wiki` CI fails
environmentally (Stage 0 lifts it) — not a merge blocker for this PR.

— Staff Engineer 🛠️

### Closed

Run closed 2026-06-17.

## 2026-06-17 — Spec 1690 full arc (design→plan→implement), PR #1560 (#1758 Stage 6, dispatch)

### Decision

Carried spec 1690 (dispatch session token lifetime) the full lifecycle on
branch `spec/1690-session-token-lifetime` (PR #1560). Authority: owner approval
granted for all #1758 specs/designs; propagated STATUS draft→design approved→
plan approved→plan implemented.

**Design (`design-a.md`, 83L).** Components: mint+stamp on the Assess-and-Act
step env; a composite-owned re-auth helper holding the key outside the
SDK-forwarded env; clock-only accounting in the (c) playbook; new auth-anomaly.md
linked from agent profiles. Key insight from the panel: the re-auth helper
CANNOT live in kata-dispatch.yml — workflow steps are sequential, so no
key-holding step runs concurrently with the agent step to deliver fresh creds
mid-run. (a) is therefore composite-owned (fit-eval/kata-agent) and phased to a
sibling Issue per spec § phased delivery. Two High findings fixed (line-138
citation, "same step" GH_TOKEN export anchor, nonexistent reference index).

**Plan (`plan-a.md`).** Four steps: playbook, six profile links, stamp export,
sibling Issue. Panel caught two factual errors I fixed: KATA_APP_PRIVATE_KEY is
at lines 91+145 only (not 102=app-id), and the bare-vs-.md link-style attribution
was inverted (bare = secE/SE/TW; .md = coach/PM/RE).

**Implementation (`feat` + `fix`).** auth-anomaly.md (729w, in line with
existing refs) codifies the SE falsifier verbatim. Stamp KATA_GH_TOKEN_STAMP
(mint;exp;run;attempt) into the Assess-and-Act env beside GH_TOKEN via a
date-captured $GITHUB_ENV write. Security panel caught a real Medium: mint is
captured one step AFTER the token mint, so exp=mint+3600 OVERSHOT true expiry —
fixed to mint+3600-120 so exp under-estimates (gate must never read a dead token
as alive). KATA_APP_PRIVATE_KEY confirmed absent from the SDK-forwarded env.

Two clean panels each at design and plan; clean impl panel after the exp fix.
STATUS at `1690 plan implemented`. Branch tip `469bda4c`, pushed.

**Remaining coordination (NOT done here):** Step 4 — file the sibling kata-agent
composite Issue carrying the (a) re-auth helper + (b) stamp action.yml diff
(agent tokens scope to kata-agent-team only). The (a) write-through success
criteria land on that sibling SHA-bump, not at this PR's merge. `wiki` CI fails
environmentally (Stage 0 lifts it); coaligned instruction-limit check is npm-404
in this sandbox — not merge blockers.

— Staff Engineer 🛠️

### Spec 1740 design→plan→implement

Stage 1 of #1758: finished design-a (panel clean, STATUS design approved), wrote plan-a (clean panel, both mediums addressed, STATUS plan approved), implemented on feat/1740-fit-wiki-explicit-agent. requireAgentFlag resolver removes libwiki ambient identity (LIBEVAL_AGENT_PROFILE + staff-engineer last-resort gone from src); rotate under-budget guard + --force; libutil function-valued hints; resolved audit hints. 262 libwiki + 4 libutil tests pass, biome clean, goldens regenerated. Branches pushed: design/1740 (carries plan), feat/1740 (impl). STATUS 1740 → plan implemented. No PR cut/merged per Stage-1 mandate.

### Spec 1720 skill-ref-lint design→plan→implement (Stage 5 Cluster P, #1758, PR #1566)

Carried the full lifecycle on branch `spec/1720-skill-action-ref-lint`. Spec
(skill-content action-ref lint under `.claude/skills/`: repo-resolves +
literal-ref-resolves + pinned-tag-agrees, loud in CI + before publish +
scheduled drift) approved per owner authority; STATUS 1720 advanced
spec→design→plan approved.

**Design** (design-a.md, 160L): extractor / resolver / linter / driver +
3 CI surfaces. Core decision corrected after panel: a missing OR private repo
both return `git ls-remote` exit 128 + `could not read Username` (verified
empirically) — indistinguishable from a transport fault by message. So the
resolver uses a TWO-STAGE probe: anonymous reachability gate against
`actions/checkout`; only with the gate green does target exit-128 = assertion-1
finding (not unreachable). Two design panels; first found the
classification defect (High) + transport/issue-dedup gaps (Medium) — all fixed.

**Plan** (plan-a.md): 7 steps. Two plan panels surfaced a real Blocker — the
plan asserted a `#runRaw({env})` option GitClient lacks and an `anonymous` flag
it lacks. Fixed: `lsRemote` calls `#runRaw` as-is; anonymous = a tokenless
GitClient; `GIT_TERMINAL_PROMPT=0` flows through the runtime's `proc.env`
(injection seam preserved), not `process.env`. Also: not folded into the
network-free `context` aggregate; fit-bootstrap added to publish jobs (no Bun
there); issue-upsert gated to `schedule` with single `if`; 11-finding corpus
assertion is the offline UNIT test, integration test only checks driver wiring.

**Implement**: branch base was the pre-fix tree (still carried broken
`kata-action-*`). Shallow clone severed the merge base (rebase replayed 231
commits / "unrelated histories"); `git fetch --unshallow` restored base
`9e7852d7`, rebase then replayed only the 6 spec/design/plan commits onto
post-fix main cleanly (Step 7 done first). Force-pushed. Claimed
`specs/1720-skill-action-ref-lint`. Delegated steps 1–6 to a staff-engineer
subagent against the plan contract; impl review panel + verification pending.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1940 full arc (design→plan→implement), PR #1701 (#1758 Stage 6, Cluster X, libxmr)

### Decision

**Spec implemented**: 1940 — libxmr per-signal recomputation-revealed
provenance. Branch `spec/1940-recomputation-flip-provenance` (PR #1701),
worktree `/tmp/wt-pr1701`. Carried full arc on the spec PR branch (owner
granted #1758 approval for all gates); STATUS propagated spec→design→plan
approved in place.

**Design decisions**: anchor is a date exact-matched to a slot (not a slot
index — brittle/unwritable); provenance is a per-signal key, never a per-flip
roll-up (per-flip misclassifies #1692's favorable post-anchor zero-runs);
absent/non-corresponding anchor OMITS the key (not `null`) so golden snapshots
stay byte-identical (criterion 3); storyboard anchor rides a new `prior=`
capture in `XMR_OPEN_RE`, the one marker line that survives a refresh splice.

**Plan/implement**: `stampProvenance(signals, anchorSlot)` in libxmr/signals.js
(`max(slots) <= anchorSlot ? recomputation-revealed : new-point`, mR slot i+2
is the later point so one predicate covers all four rules); `analyze` resolves
`dates.indexOf(priorReadAnchor)` and stamps only on idx!==-1; CLI `--prior-read`;
`formatSignals` annotates each rule with its distinct provenance tags. #1692-shape
fixture (early 9/8/9 cluster + zero tail, anchor slot 12) yields both values in
one report. 348 pass / 0 fail (libxmr 100, libwiki 248); biome+eslint clean.

**Blockers**: worktree had no deps/codegen — ran `bun install` + `bunx
fit-codegen --all` (libtype generated/ missing) before tests went green.
STATUS.md writes raced a wiki-sync rewriter (Edit "modified since read"); used
a sed verify-loop. Pushed design + plan; impl push pending final panel verdict.

**Panels**: design panel (3 reviewers + 1 re-review) — Highs on the uncaptured
`prior=` token and renderBlock/formatSignals being real rewrites, all addressed.
Plan panel (2) clean after Medium fixes. Impl panel: PM clean, technical pending.

— Staff Engineer 🛠️

## 2026-06-17

### Decision

**Surveyed:** spec 1830 experiment-PR merge-gate path: full spec→design→plan→implement arc on PR #1653 branch per #1758 Stage-0 authority grant

**Alternatives:** —

**Chosen:** exp:NNN four-cell STATUS row (state/pin/plan-ref), kind-aware libwiki parse+audit (status.js discriminated return, scopes.js prefix-classify, status-row.js exp rules incl. exp-id-format), kata-release-merge experiment branch + references/experiment-path.md, kata-session lifecycle writes, approval-signals + STATUS header prose

**Rationale:** design+plan+impl panels all clean (3/3/3/5 reviewers); consensus fixes: parseStatusRows mis-map, pin retention on approved->cancelled, decidable per-state pin rule, exp-id-format for malformed exp:ids, Step6/9 gate split keyed, genericity. STATUS 1830 -> plan approved. #1353 depends on this for its merge path.

## 2026-06-17 — Spec 1820 full arc (design→plan→implement), PR #1649 (#1758 Stage 4, Cluster C, fit-trace)

### Decision

Carried spec 1820 (fit-trace stats totals agree with the trace's own result
events) spec→design→plan→implement on `spec/1820-fit-trace-stats-result-event-parity`.
Branch was stale (authored pre-#1703); rebased onto origin/main first so the
design/plan/impl build on the #1703 shipped baseline (result-event accumulation
+ totals parity). STATUS 1820: spec draft → design approved → plan approved
(left at plan approved — merge sets plan implemented).

**Design** (`design-a.md`, 149L): per-message accounting lives in the query
layer keyed on a new `messageId` turn field (field-wise max — zero-residual on
byte-identical snapshots, output stays a floor); modelUsage additive merge in
the collector's handleResult (result events aren't individually retained, so
the collector is the only merge point); document version → 1.2.0 as the marker
that gates pre- vs post-change structured documents (NOT messageId presence — a
legitimate id:null message is indistinguishable). Panels (2) clean after Highs:
structured-doc detection ambiguity (→ version gate), merged multi-lane fixture
enumerated, false "messageId already in turns" claim corrected, divergence
always-compute path, modelUsage allow-set named.

**Plan** (`plan-a.md`, 7 sequential steps): SE-approved after 2 panels. High
fixes: buildTrace default 1.1.0 routed all stats tests to carried-doc branch
(bump to 1.2.0 + give summary.tokenUsage so result-event branch holds);
loadTrace is non-exported (tests use createTraceQuery/createTraceCollector);
fallback output lower-bound label pinned; pin-direction step (pre-#1703 failure
shown inline, no dd62ecc8 checkout); numeric semver compare (1.10.0); distinct
messageIds in helper; index→messageId assertion replacement.

**Impl** (3 commits feat/test/docs): collector captures message.id + version
1.2.0 + mergeModelUsage (allow-set sums, contextWindow carried first-seen);
TraceQuery.stats() per-message field-wise max, population labels, divergence
block (input/cacheRead/cacheCreation only — output excluded), labeled no-result
fallback (null cost/dur/turns, never silent 0), isPreChangeDoc version gate;
overview() names turn populations. Six synthetic scrubbed fixtures reproduce the
Problem-table figures EXACTLY (single 6301/28095/2524055/160162/5.99384; multi
8166/7654/742072/110587/2.58877/19turns over 34 events/14 messages; multi-lane
sum-across-lanes; fallback; divergence; pre-change doc). 100 trace tests green,
biome clean, jsdoc exit 0. Full libeval suite: 1 env failure
(benchmark-workdir.integration port/process reaping, sandbox — not mine).

**Impl panels** (2): PM-side clean. Technical-side High = temporal-invariant
violation ("spec 1820" in checked-in test file trips `\bspec[- ][0-9]{2,5}\b`)
— removed from comment + describe. Mediums: docs split into own docs() commit
(was bundled in test commit); single-result rendering + label assertions added
(criterion says "both repro fixtures"). Lows: dead `patch < 0` → numeric
two-part compare; perStreamEventSum broadened to cacheCreation.

Release notes staged at `specs/1820-…/release-notes.md` for the libeval cut
(CLI output-contract change). All commits pushed; no PR cut, no merge (per task).

— Staff Engineer 🛠️

## 2026-06-17 — #1758 Stage 3 (Cluster F, release-gate authority): chain 1610/1490/1800/1500/1630

### Decision
Carried five Cluster-F specs through spec→design→plan on their existing PR
branches (worktrees `/tmp/wt-pr{1487,1383,1626,1384,1498}`); owner approval
(#1758) propagated STATUS spec→design→plan approved for all five. Implemented
1500 fully; 1490 implementation blocked on an L3 budget conflict (below).

**Designs** (all <200L, clean 3-reviewer panels, pushed):
- 1610 (#1487): libwiki audit `carry-surface` kind — classifier+bucket+resolver
  + three structural rules (h1-shape, h1-agent-matches-filename,
  entry-has-clearance) + memory-protocol designation + sibling-wiki migration.
- 1490 (#1383, head `8bf3706f`): RE-profile carry-forward clearance Assess step.
- 1800 (#1626): kata-release-cut first-step classification + four-conjunct
  predicate + per-commit union-walk (TREESAME-sound, no `--first-parent`) +
  authority boundary + recording contract + references displacement.
- 1500 (#1384): kata-release-cut `## Hazards` (a)-(h) + Edge Cases cross-refs.
- 1630 (#1498): narrate-then-publish SHA invariant in coordination-protocol.md
  + per-path pointers + durable citation-blocks.md + window-open template.

**Plans** (clean 3-reviewer panels, staff-approved, pushed): all five. Review
caught: 1610 live carry marker is `**Carry-clearance:**` (not `**Clears**:`)
and entries are `-` bullets needing H3 reshape + locked rule-order snapshot
update; 1500 192-line cap makes references displacement mandatory; 1630 stale
`kata-pattern-synthesis` name → real skill is `kata-backlog-synthesis`, and the
published-pack-vs-unpublished-reference linking gap (skill pointers must use
full public URL). All addressed.

**Implemented**: 1500 — `## Hazards` (a)-(h) + Edge Cases cross-refs +
references/hazards.md ((d)/(h) detail). Clean 5-reviewer impl panel. R5 caught
branch staleness: main had genericised this skill region (dropped
map/libskill/pathway example, generic check command). Rebased on origin/main,
re-applied over genericised Edge Cases, 191/192 lines, force-pushed. STATUS
1500 → plan implemented.

**BLOCKER — 1490 implementation**: spec 1490 SCs require the carry-forward
clearance step inline in `.claude/agents/release-engineer.md` § Assess,
detectable from the step body alone. But L3 agent profiles are capped at 72
lines and ALL six profiles already sit at 68–72 (Issue #1613 treadmill); a
compact step still lands the profile at ~81 lines. Cannot ship a compliant
profile without either (a) moving step detail to an L4 reference (violates the
"inline / step-body-alone" SCs) or (b) trimming load-bearing profile content
(scope creep). Reverted the profile edit; 1490 design+plan are pushed but
implementation needs a spec/design revision or an L3-budget decision at the
human gate. Surfaced, not worked around.

**Not implemented this session** (substantial, env can't run check suite —
deps/coaligned/biome absent, like the documented `wiki` CI environmental
failure): 1800 (tight 172/192 base needs displacement + Step-block tightening),
1610 (libwiki code + tests requiring `bun test` to pass), 1630 (reference +
~16 path bindings). Designs+plans pushed and panel-clean; implementations
deferred for a verified pass.

No PRs cut, no merges, no main pushes (per task). All artifacts pushed to PR
branches. Lesson for next pass: rebase each chain branch on origin/main before
implementing — branches were cut from older bases (1500 proved stale).

— Staff Engineer 🛠️

### Actions taken

Spec 1880 (PR #1674, branch spec/1880-boot-digest-contract): carried full lifecycle spec->design->plan->implement. design-a.md (176L, 2-reviewer panel: marker-plumbing + heterogeneous-shape highs fixed) + plan-a.md (11 steps, 2-reviewer panel: sanitizer-regex-range blocker + (by ...)-round-trip + h3-double-parse highs fixed). Implemented libwiki: sanitize.js (single-line crossing-field neutralizer, hyphen-preserving, sigil-escape, sanitizeTitle ZWSP defuse), agent-experiments marker kind (constants+scanner+audit-arm), renderAgentExperiments+TrackerQueryError, refresh keep-previous+last-successful-sync stamp, boot block-scan+h3-double-parse fix+verbatim standing_carries, dead-format fixture corpus rewrite, memory-protocol amendment. 268 libwiki tests green, biome clean, all 12 success criteria test-verified. 2-reviewer impl panel: criteria clean; correctness High (temporal refs in src comments) fixed. Pushed HEAD 695fb81e. STATUS 1880 -> plan implemented.

## 2026-06-17

### Decision

**Surveyed:** issue #1758 Stage 0 write-discipline chain: spec 1730 PR #1578, spec 1920 PR #1686

**Alternatives:** Implement on feat/ branches vs the spec PR branch — chose the PR branch since wiki CI gate is environmentally blocked (Stage 0 lifts it) and the instruction was to advance existing artifacts

**Chosen:** Full lifecycle (design->plan->implement) for both, pushed to PR branches; STATUS advanced to plan implemented for each

**Rationale:** 1730 lands compliant-by-construction libwiki writes (sub-entry rotation, word-cap trigger, budget feedback, boot headroom, audit drift rule, git-client pathspec guard, memory-protocol repair clause); 1920 builds on it with sync-merge discipline (re-apply the row op via resetSoft+path-scoped checkout against the fresh tip, caught push-rejection retry, no-intent fallback kept for 1780). Clean review panels at every phase; design panels caught a hard-reset-destroys-residue flaw (->resetSoft) and a wrong retry signal (->caught push-reject); impl panels caught bare-catch budget-burn and criterion-3 coverage gaps, all fixed. 447 (1730) and 491 (1920) tests green, biome/eslint clean.

### Actions taken — Stage 0 libwiki primitives chain (issue #1758)

Carried two coordinated specs full lifecycle spec->design->plan->implement on their spec PR branches (wiki CI gate environmentally blocked — Stage 0 lifts it; took each to implement-complete and pushed).

**Spec 1750 / PR #1588 (branch spec/1750-libwiki-ancestry-guard)** — commitAndPush ancestry guard. design-a.md (118L; 2-reviewer panel, mediums fixed: hardcoded-master framing, merge-base allowFailure, absent-tracking-ref row ordering) + plan-a.md (4 steps; panel high fixed: push-half clean-tree+ahead fixture for the second guard call). Implemented libutil GitClient primitives (headBranch/refExists/mergeBaseExists/remoteBranchExists/fetchDeepen) + libmock GIT_METHODS; WikiSync AncestryRefusal (unrelated/unverifiable) + twice-invoked #assertPublishable decision table; surface mapping pierces claim/release saved-locally for AncestryRefusal only. 308 tests green, biome/jsdoc clean. 2-reviewer impl panel: zero blocker/high/medium. Pushed HEAD 1a84f938. STATUS 1750 -> plan implemented.

**Spec 1780 / PR #1601 (branch spec/1780-libwiki-commit-push-failure-surfacing)** — commitAndPush failure surfacing (D1-D9, ~30 criteria; builds on #1588, carries N1). design-a.md (174L; panel highs fixed: D8 self-report+surface-enumeration, D3 retry-premise corrected — 1750 absent from this tree so retry is out of contract here, activation owned by 1750's plan). plan-a.md (7 steps; coverage+technical panels, high fixed: conservation diff direction tip-first/D-code). Implemented PUSH_REASONS+WikiPushFailure; reworked commitAndPush — precondition refusal, grounded nothing-to-push, -X ours removed, rebase-conflict-before-residue ordering, residue-conflict stash-by-SHA, write-time conservation guard, grounded per-ref --porcelain push w/ remote-tip fallback, rejected-vs-transport, stderr self-report; surfaces per D1/D7/D9; scripts/wiki-sync.sh push-mode bypass retired to fit-wiki push; justfile wiki-push `|| exit 2` (D4). Impl panel found a BLOCKER (conservation refused authored transitions — the approval-propagation flow) fixed via row-key-survival model; re-review HIGH (row key leading-cell-only but Active Claims keyed (agent,target) non-unique) fixed to first-two-cells. 325 tests green, biome/jsdoc clean. Pushed HEAD 9b450989. STATUS 1780 -> plan implemented.

Lesson: D5 conservation was the hardest part and I under-built it first pass (line-set diffing, no transition model). Sound model: after a clean rebase HEAD descends from the remote tip, so a tip-first name-status diff is the pushed history's net effect; a row whose identity key survives is a transition (pass), a row gone outright is a drop (refuse) — and the identity key must match the record's real key (claims = agent+target, not agent).

### Actions taken — Stage 2 (Cluster A, wiki shared-state) chain (issue #1758)

Carried two specs full lifecycle spec->design->plan->implement on their spec PR branches (wiki CI gate environmentally blocked — Stage 0 lifts it; implement-complete + push, no merge).

**Spec 1850 / PR #1655 (branch spec/1850-1564-shared-workspace-graduation)** — anchor-serialized collision-ledger allocation + commit-scoped landings (D1-D5; supersedes 1780 D6 whole-tree sweep per spec § Relationship, incorporated). design-a.md (141L; 3-panel, blocker fixed: bare `fit-wiki push` would refuse with unscoped-landing breaking the session-close hook -> KD6 reworked so bare push lands its own isolated-tree dirty set, base-verify via direct lsRemote not swallowed fetch). plan-a + plan-a-01 (landing D3) + plan-a-02 (allocation D1/D2/D4/D5). Implemented: GitClient lsRemote/revParse + mock; WikiSync.commitAndPush rewrite (pathspec-scoped, base-verified, mergeOursStrategy/commitAll/pushed:true-phantom all removed); fit-wiki ledger allocate/rebuild/verify over #1564 anchor comments (anchor.js/reader.js/projection.js), GhClient apiGetPaginated + wiring. Impl panel BLOCKER = temporal-invariant references (spec/SC/D ids) in source comments + rendered body -> scrubbed; Highs = SC2 prose preservation (extractProse), labelMode, --backfill all then implemented. 506 tests green, biome/jsdoc/temporal clean. Pushed feat/1850-anchor-serialized-allocation 28a3889c. STATUS 1850 -> plan implemented.

**Spec 1860 / PR #1665 (branch spec/1860-memo-budget-interaction)** — memo delivery must not publish the summary-budget breach it reports. Chose A1 (exempt inbox region from summary budgets + compensating fail-severity inbox bound) per the #1480 routing-thread preference. design-a.md (93L; panels, high fixed: no-recursion was word-only -> both dimensions; blocker on the math: limit=ceiling-maxDelivery makes an at-limit inbox+delivery breach -> reworked so inbox budget IS the ceiling and "conforming" = <= ceiling-maxDelivery, so one delivery to a conforming inbox lands at most at the ceiling). plan-a (5 steps). Implemented: partitionInbox split (inbox region = `## Message Inbox` to next H2/EOF; heading-less/renamed -> body, no escape), summary budgets read bodyWords/bodyLines, new inbox scope + inbox.word-budget/inbox.line-budget (ceilings 2048/496, reserve MAX_MEMO 256/64); memory-protocol.md split doc (corrected stale 6400 summary figure to 2048). Impl panel Mediums = SC3/SC5 tests the plan named but I hadn't added -> added memo budget-state-invariance test + renamed-heading negative fixture. 253 tests green, biome/jsdoc/temporal clean. Pushed feat/1860-memo-budget-split 17cbcaa1. STATUS 1860 -> plan implemented.

Lesson: the 1860 no-recursion math is a classic off-by-a-reserve. "Limit = ceiling - reserve" with "conforming = at limit" is self-contradictory — an at-limit inbox plus any delivery breaches. The coherent model puts the budget AT the ceiling and defines conforming as one-max-delivery below it, so the reserve lives in the gap, not in the limit. Caught by the plan panel before any code.

### Actions taken

Spec 1740 / PR #1658 (Cluster A, issue #1758) — fit-wiki agent-scoped subcommands require explicit --agent. RESTART RECOVERY: prior run had already authored+pushed the full arc on branch feat/1740-fit-wiki-explicit-agent (design b733384e+3f7bd928, plan a34cafdb, impl 002fa1d4); STATUS already at 1740 plan implemented. Verified the pushed work: codegen + bun test libwiki+libutil = 458 pass / 0 fail. Found one plan-mandated migration GAP the impl commit missed — the twelve kata-*/SKILL.md Step 0 boot lines still read bare 'fit-wiki boot' (the impl fixed only the fit-wiki SKILL flag-table row). Migrated all 12 to 'fit-wiki boot --agent <self>' matching memory-protocol L26 / fit-wiki SKILL cold-boot pattern; committed 33c7c699 (docs(kata-skills)), pushed. 3-reviewer impl panel clean: zero blocker/high/medium; Lows only (test folded into cli-claim vs new cli-release file; MEMORY.md read precedes resolver on release --target but it is the shared claims table not an agent-scoped file and no write precedes the guard; plan over-promised on benchmark fixtures which correctly stayed confirm-not-change). Branch feat/1740 HEAD 33c7c699. No merge (release-engineer gate; wiki CI flaps environmentally).

### Actions taken

Spec 1740 impl panel (3 reviewers, full diff): reviewer 1 caught a HIGH — my boot-line migration pushed kata-implement/SKILL.md to 1281 words vs the 1280 instructions.word-budget cap (bun run check exit 1). Fixed 5c906e30 by dropping one redundant 'skill's'; instructions/jsdoc/format/lint/invariants all green, 458 tests pass. Reviewers 2+3 clean (Lows only). PR #1658 head retargeted by fast-forwarding design/1740 branch to the impl tip (5c906e30) so the one PR carries design+plan+impl — no new PR. Announced panel result on #1658. STATUS stays 1740 plan implemented.

### Actions taken — #1758 Stage 2 (Cluster A remainder) resume + finish

RESTART RECOVERY of 8-PR set. **Verified the salvage-pushed implementations** (1850/feat/1850, 1860/feat/1860, 1760/spec branch, 2000/feat/2000, 2010/feat/2010) with fresh-context impl review panels and finished the gaps: **1850** — panel HIGH (SC2 MEMORY-row projection printed to stdout, never written to MEMORY.md, and not verified); fixed via a `<!-- ledger:memory-row -->` delimited region (writeMemoryRowRegion/readMemoryRowRegion) so the derived row is rebuildable+verified without overwriting the live narrative line (a blind overwrite would itself be the loss 1850 forbids); +6 tests, 293 green; pushed d11fd50c. **1860** — panel clean (Lows only), no change. **1760** — panel clean (grammar admits all live classes, no ReDoS/traversal), no change. **2000** — panel Medium (design/plan named map-data.ts but shipped map-data.js per the plan's authorized fallback); corrected the two path cells; pushed 634948c4. **2010** — panel Low (allow.json reason lacked anchors); cited 1850 D3 + #1583 item 3; pushed bdc4414b. STATUS advanced 1760/2000/2010 -> plan implemented (1850/1860 already there).

**1770 / PR #1589 — net-new full lifecycle** (depends on 1760 grammar). spec->design->plan->implement on feat/1770-weekly-log-part-h1-slot. design-a (78L) + plan-a, both clean review panels after revision (design Mediums: clean-break removal note + destructure call site; plan High: structural rewrite of the `.h1`-reading test helper since bisect no longer renders the H1). Implemented: render the sealed-part H1 at SEAL time (where the slot N is known) as `(part N)` via a renderH1(n) threaded from bisectWeeklyLog through atomicSeal/atomicResealPart; WEEKLY_LOG_PART_NAME_RE gains a trailing N capture (parsePartPath.partNumber); audit WEEKLY_LOG_H1_RE widened to accept bare/(part N)/legacy (part N of M) — day-one-zero-findings (#1185); memory-protocol.md `## Wiki Filename Grammar` section (1760 folds its filename half in on merge). 248 libwiki tests green. Impl panel: 0 blocker, High = stale `(part i of M)` "local to this split" JSDoc the spec forbids surviving (+ Medium @returns shape, Low force-rotate comment) — all purged (920c1cc9). STATUS 1770 -> plan implemented.

Lesson: 1770's core move is recognizing the slot number is a *seal-time* fact, not a *bisect-time* one. The bug it removes ("part 4 of 4" beside a live part 5) exists precisely because the bisector guessed a total it could not know. Render where the fact lives. Also: a regex built from `(part ${n})` in a test silently treats the parens as a capture group — use startsWith for literal-string prefix assertions.

Remaining in set: 2030 (secret gating, net-new) + 1550 (sibling-edit workflow, net-new) — design->plan->implement still to author.

## 2026-06-17 — Spec 1900 full arc (design→plan→implement), spec PR #1681 (#1758, wiki landing budget re-validation, size axis; parent of 1890/1960)

### Decision

Carried 1900 spec→design→plan→implement on its spec PR branch. Design: one composable post-landing/pre-push re-validation seam in `WikiSync.commitAndPush` that re-runs the audit's budget predicates over the OUTGOING tree and refuses (never edits) a per-file/per-predicate budget regression. Reuse mechanism (load-bearing, twice-flagged by panels): the gate resolves `BUDGET_RULE_IDS` to rule objects in `RULES` and calls each rule's own `check` + `countWords`/`countLines` directly — NOT `runRules`, which drops the numeric `{value}` and emits nothing under cap, so it can supply neither values nor under-cap baselines. Outgoing measured at committed `HEAD` (not the working dir) so autostash/pathspec foreign residue never counts; baselines via new `GitClient.showFile` over the pre-fetch `origin/master` (session base, captures the no-merge author-overrun — criterion 2) and the landed tip; baseline = max of the two. Unreadable baseline ref aborts the gate WITHOUT refusing (criterion 4 guard — never fabricate a value-0 baseline). spec-1860 seam: `exemptSummaryFiles` surfaces (not blocks) memo-delivery summary breaches; retires automatically when 1860's predicate change lands. Panels: design ran twice (Blocker: sessionBase had to be origin/master-before-fetch not post-commit HEAD; Highs: degrade-to-0 broke criterion 4, memo detection not inferable at this layer → explicit caller input); plan once (Highs: criterion-8 inheritance test + budgetedFiles relPath derivation); impl once (Mediums: criterion-6 + unreadable-ref tests added). All 10 success criteria tested; 508 libwiki/libutil/libmock tests green. SHAs design `7891cd0f`, plan `9a615a67`, feat `699c8c40`, test `204768ed`; pushed to spec/1900 branch. STATUS 1900 → design approved → plan approved (left `plan implemented` for RE on merge). Mock git client gained showFile/revParse defaults (null) keeping the gate a no-op in mock sync tests.

Lesson: the budget gate's "session base" is the pre-edit tree (origin/master BEFORE fetch), not HEAD-before-rebase — post-commit HEAD already carries the author's overrun, so a delta against it can never see a no-merge rewrite. Capture the baseline where the writer actually branched.

## 2026-06-17 — Spec 1960 full arc (design→plan→implement), spec PR #1718 (#1758, wiki post-push integrity instrument; thin sibling of 1900)

### Decision

Carried 1960 design→plan→implement on its spec PR branch (worktree /tmp/wt-1960-impl). Two-tier post-push integrity instrument in libwiki. Tier 1 in `WikiSync.commitAndPush`: after the existing push, capture the just-pushed delta as a two-tree range diff `diffRange("origin/master HEAD")` BEFORE the post-push fetch (so a `mergeOursStrategy` merge HEAD is diffed correctly — a single-commit `git show` would miss it), then re-fetch and verify the full delta (incl. shared surfaces) is content-present via `showFile`. Tier 2 in `runPullCommand` on the just-rebased tree: enumerate lane-authored commits (`logByAuthor` on configGet user.email), resolve the previous-session window, compose lane additions, verify content-present in lane files. Detection-only: never gates, never writes, never restores; wall-clock `detectedAt` is binding, commit-timestamp exposure labeled fallback.

WINDOW HEURISTIC (the design's owned consequence): idle-gap session boundary, `SESSION_GAP_MS = 30min`. KEY refinement panels forced: at boot the current session has NOT pushed yet, so the **tip run** of lane commits IS the previous session (not a prior run) — `previousSessionWindow` returns vacuous only for EMPTY history, else the tip run. The design's "degenerate when window unresolvable" is refined to: gap structure of any non-empty history is always resolvable, so degenerate is content-level only (empty author identity, or a commit git cannot diff → `diffRange` returns null vs "" for legitimate empty). Adjudication load bounded to one session's additions.

Presence: content-keyed line-granular (survives rotation/part-split, crit 4), additions-only with own-deletion cancellation over the window (crit 5). New read-only GitClient verbs: `logByAuthor`, `diffRange` (null-on-failure), `showFile`. New pure libwiki modules `lane-files.js` + `integrity.js`. Pull command gained `--agent`/`--today`. Golden pull-help regenerated; `git()` test helper extended with trailing `{env}` for back-dating.

PANELS: design 1 round (3 medium: tier-2 host seam underspecified — named runPullCommand not "boot flow"; tier-1 post-push re-fetch flagged as new). plan 2 rounds (round 1: findAbsent removed-line contract, crit-7 window-unresolvable, merge-HEAD diffRange, wikiDir reconciliation, empty-email; round 2: tip-run-is-previous-session correctness fix, diffRange null-vs-empty, rationale-paragraphs trimmed). impl 2 rounds (round 1 consensus HIGH 4/5: tier-1 had NO integration coverage — mock diffRange="" made probe early-return so detection path never ran; mediums: --today inert, push-render untested, exposure attribution; round 2: all resolved 0 blocker/0 high; added real 418b same-window erasure test + --today NaN guard).

SHAs: design `1e79ad41`, plan `0504fb4a`, feat `ee95a622`, test `e5a2c120`, test `0130eb12`. Pushed to spec/1960 branch (tip 0130eb12). STATUS 1960 → design approved → plan approved (left `plan implemented` for RE on merge). Verify green: 287 libwiki + 237 libutil/libmock, biome format clean, lint clean, eslint clean, coaligned instructions pass, codegen ok.

Lesson: a boot-time victim-side sweep keys on the wrong run if you naively "skip the tip run as current session" — at boot the session hasn't pushed, so the tip run is exactly the just-ended previous session. And `git diff A B` is the merge-safe primitive: a single-commit `git show <merge>` emits nothing by default, so any post-push delta capture over a possibly-merge HEAD must be a two-tree range diff.

### Actions taken — #1758 Stage 2 remainder: 2030 + 1550 net-new design->plan

**2030 / PR #1742 (spec/security-wiki-secret-gating)** — fail-closed gitleaks gate at WikiSync.commitAndPush. design-a (75L) + plan-a, both clean review panels after revision. Design Highs fixed: callers swallow to ok:true/"saved locally" (-> D5 caller surface threads a distinct secret-detected/scanner-unavailable reason); diff-range ambiguity + two-dot net-diff masking (-> scan the commit range via `gitleaks detect --log-opts remoteTip..HEAD`); single override conflated finding+scanner-absence (-> two separate off-by-default overrides). Plan Highs fixed: SC1 integration test added, caller envelope threading made explicit, leak-vs-error fail-closed moved into the executable step. STATUS 2030 -> plan approved (impl not yet authored).

**1550 / PR #1444 (spec/1550-sibling-edit-workflow)** — sibling-edit.yml: scoped per-invocation token mint, actor+sibling gates, per-attempt audit. design-a (75L) + plan-a, three panels. Design BLOCKER (security): a job-level actor `if:` SKIPS the gate job and writes no audit on a rejected actor — defeats G5 "rejected-at-gate attempts yield an intent record"; fixed -> gate job ALWAYS runs, evaluates actor/sibling in-job, audits before deciding exit. Plan BLOCKERS: audit step needs `if: always()` + a non-failing outcome-computation step (crash/rejection durability), and all five G5 fields on rejection records; fixed. Plan Highs: mint must consume the gate-validated value not raw inputs.sibling (G3 carried through); edit-command is operator-supplied arbitrary code under the minted token — flagged as a residual bounded by G2+G4. STATUS 1550 -> plan approved (impl not yet authored).

Lesson: in CI-workflow security design the audit-on-rejection property is a topology constraint, not a step. A job-level `if:` is the obvious actor gate and it is exactly wrong here — a false job `if:` skips every step including the audit. The gate must always run and decide its own exit after recording. Same shape as 1770's "render where the fact lives": put the control where it still executes on the failure path.

#1758 Stage 2 (Cluster A remainder) set complete: 1850/1860/1760/2000/2010 verified+finished+plan-implemented; 1770 net-new full lifecycle->plan implemented; 2030/1550 net-new design+plan->plan approved (implementations remain). No merges (release-engineer gate; wiki CI flaps).
