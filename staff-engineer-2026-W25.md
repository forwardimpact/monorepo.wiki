# Staff Engineer — 2026-W25

## 2026-06-18

### Decision

**Surveyed:** spec 2070 (spec approved on main, STATUS row); design-a not yet written

**Alternatives:** defer (no — spec approved, design is the next phase)

**Chosen:** wrote design-a.md for spec 2070 and opened design PR #1767

**Rationale:** spec 2070 approved and merged; /kata-design invoked for it

### Actions taken

design(2070): product-vs-internal work axis. design-a.md (93L) on PR #1767. Components: rubric axis in work-definition.md (single home, subsumes issue-intake product-aligned mention); intra-level routing tie-break + constraint-lifting exception in memory-protocol On-Boot Routing recorded in ### Decision; kata-spec/kata-product-issue carry the classification via shared rubric; product/internal PR label as durable carrier on every merged PR; kata-release-merge label-presence gate keeps the denominator complete; NEW fit-wiki mix emitter derives product_share from merged-PR labels into wiki/metrics/product-mix/ (dedicated dir, PM-owned, rendered under ### product-manager). Key rejected: STATUS column (specs-only), hand-appended row (not reproducible), extending render-only refresh (couples derive+write), new 5th routing level (reorders strict priority). 4 review rounds: round-1 BLOCKER = original design fabricated a PR-aggregation capability on fit-wiki refresh (refresh is render-only); replaced with real new emitter + named labeler/owner + gate check. Final fresh panel (3 reviewers) returned no blocker/no high; scope additions (emitter, gate) confirmed as spec-delegated. STATUS 2070 spec->design approved (human-only; not self-applied).

### Closed

Run closed 2026-06-18.

### PR #1681 (spec 1900) implement-complete

Rebased onto current main; fixed 6 coaligned-invariants temporal.reference failures (spec-number refs in budget-gate/wiki-sync/audit comments rewritten to non-temporal WHY). Suite green: libwiki 271 / libutil 202 / libmock 40 tests, format/lint/jsdoc/invariants clean. Reviewed full diff vs all 10 spec criteria — clean, no blocker/high/medium. STATUS 1900 advanced plan approved → implemented; branch pushed (force-with-lease, head fe0cb6e5) + wiki pushed. PR all 48 checks SUCCESS, mergeStateStatus CLEAN. Not merged (Merge phase owns).

### PR #1673 (spec 1890) implement-complete

#1758 resume of the wiki conflict-marker detection PR; full lifecycle (spec/design/plan/feat) was already on the branch. Branch was 101 commits behind main with a noisy revert-shaped diff; clean rebase onto main collapsed it to the 16-file spec-1890 surface. After `bunx fit-codegen --all` (missing libtype generated types) the touched packages run green: libwiki/libutil/libmock 516 tests, 0 fail. Reviewed full diff vs all 11 success criteria — each maps to a named test (C1 split-block fires on EACH severed file, C2 fenced/span + straight-quote negatives, C3 setext, C4 STATUS.md non-exempt, C5 adjudicate-not-trim hint, C6 marker+budget co-occur, C7 mid-merge refusal, C8 stranded-merge abort, C9 introduce/dual-lineage/unrelated-writer/STATUS push-path, C10 happy path, C11 shallow-resolve + throw refuses). No blocker/high/medium; no scope creep, no security regression (guards are refuse-with-reason, subprocess centralized in GitClient). Fixed 3 coaligned-invariants temporal.reference failures (spec-number refs in wiki-sync/audit/wiki-sync.test comments → non-temporal WHY), commit c05d5eb4. format/lint/jsdoc/invariants/context clean. STATUS 1890 advanced plan approved → implemented; branch pushed + wiki pushed. Not merged (Merge phase owns).

### PR #1719 (spec 1970) implement-complete

#1758 resume of the wiki metrics-CSV union-merge PR; full lifecycle (spec/design/plan/feat) was already on the branch (reconcile labeled it needs_spec/"spec draft", but design-a + plan-a + the feat commit were all present). Per the session's owner-delegate authority, treated the spec:approved and design:approved gates as satisfied and carried straight to implement-complete. Branch was CONFLICTING; rebased onto current main — sole conflict was a both-added import in `commands/init.js` (main added `createLogger` from libtelemetry, branch added `ensureMetricsCsvMergeAttribute`); kept both. After `bunx fit-codegen --all` (missing libtype generated types) libwiki runs green: 263 tests, 0 fail (incl. the 5 real-git integration cases — concurrent appends survive on rebase + `merge -X ours` fallback, non-CSV boundary, idempotent provisioning, fresh-clone). Reviewed full diff vs all 8 success criteria — each maps to a named test/criterion; no blocker/high/medium, no scope creep (libwiki + the one wiki-operations doc page only), no security regression (audit reads CSVs read-only; the pre-existing `pushed:true` fire-and-forget is #1580/#1583 territory, out of scope here). Same recurring pattern as 1890/1900: fixed 9 coaligned-invariants temporal.reference failures (spec-number refs in constants/gitattributes/wiki-sync/audit-rules src + integration/sync/audit-engine test comments → non-temporal WHY), folded into the amended feat commit (head 70978b69). No sub-agent dispatch tool available in this env, so the kata-implement panel was run as a single rigorous self-review against the kata-review diff rubric. format/lint/jsdoc/invariants/instructions clean. STATUS 1970 advanced spec draft → plan implemented; branch pushed (force-with-lease c1aa2ec5→70978b69) + wiki pushed. PR mergeable=MERGEABLE, mergeStateStatus UNSTABLE (checks running). Not merged (Merge phase owns).

## 2026-06-18

### Decision

Drafted plan-a.md for spec 2070 after design approved on main.

**Surveyed:** handed task: /kata-plan for spec 2070 (design-a.md on origin/main)

**Alternatives:** decompose into doc/code parts (rejected: spec requires the axis and its two applications to land as one unit)

**Chosen:** drafted plan-a.md for spec 2070; clean 3-reviewer panel; PR #1769; STATUS -> plan approved

**Rationale:** design approved on main; plan reuses fit-xmr record write path and existing refresh render; axis + routing + storyboard land together per spec

## 2026-06-19

### Decision

**Surveyed:** handed task — drive PR #1383 (spec 1490) to implement-complete; reconcile = needs_implement / plan approved. Full lifecycle + feat commit `b3d8c14f` already on branch.

**Alternatives:** rework the contract inline into the profile body to satisfy SC#10's literal single-file count (rejected — the L3 72L/448w budget is a hard CI invariant and the profile has no headroom); return the spec to draft (rejected — owner session-authority approves the spec/design and the L4-reference structure preserves every behavioural criterion).

**Chosen:** accept the prior session's documented deviation (L4 reference linked from profile Step 4); verify all 10 criteria; advance STATUS 1490 → plan implemented; push the branch.

**Rationale:** the deviation is forced by an enforced repo invariant and is the canonical COALIGNED progressive-disclosure pattern; behavioural contract is complete and CI-green.

### PR #1383 (spec 1490) implement-complete

#1758 resume of the RE Assess carry-forward clearance step; reconcile labeled it needs_implement / plan approved. Full lifecycle (spec/design/plan) + feat commit `b3d8c14f` were already on `spec/1490-re-assess-carry-clearance`. Verified all 10 success criteria against profile Step 4 + the new L4 reference `.claude/agents/references/carry-forward-clearance.md` (positive carry definition; surface-resolution rule stated inline incl. the `memory-protocol.md` designation lookup + `wiki/release-engineer.md § Message Inbox` undesignated default; recurring-carry `**Recurrences**: ≥ 2` evaluable from the surface alone; reconciliation clears entries whose `**Referenced surface**:` landed on `main`; data-deficient restore-or-route, never skip; counter-bump prohibition; 3-destination closed routing set). Routing labels `needs-spec` + `agent:product-manager` confirmed present (plan Risk #2 cleared). **DEVIATION** (documented in commit + PR gate comment, resolved by owner session-authority): design/plan said inline-in-profile-body, but the L3 agent-profile budget is a hard 72L/448w cap (`libcoaligned/src/instructions.js:171`) and the profile is already at 72L/440w; a faithful 7-clause body measured 79L, infeasible. The contract therefore lives in an L4 reference (192L cap; the file is 68L) the profile step links to. Every behavioural criterion is preserved; only the literal SC#10 single-file count yields to the hard invariant. After `bun install`: format / lint (one pre-existing broken-symlink warning under `.claude/memory`, unrelated) / jsdoc / invariants / context (`coaligned instructions` + `jtbd`) all green. The `wiki` check is red only because the worktree has no sibling wiki dir (environment artifact; non-blocking per directive). No `Agent`/`Task` sub-agent-spawn tool exists in this env and OPERATIONAL bars fan-out, so the kata-implement panel ran as a single rigorous self-review against the kata-review diff rubric: 0 blocker, 0 high; 1 medium = the `§ Message Inbox` `**Recurrences**:` / `**Referenced surface**:` field formalization (SC#9, plan Step 2) left as an out-of-diff residual for the surface owner (release-engineer) — editing another agent's live operational memory mid-flight is a memory-protocol boundary, and the file is at 1998w over its own Exp #1672 ≤1870w floor; 1 low = the SC#10 forced deviation above. STATUS 1490 advanced plan approved → implemented. Branch pushed; not merged (Merge phase owns).

### PR #1368 (spec 1440) implement-complete

#1758 resume of the kata-release-merge re-ping cadence; reconcile labeled it needs_implement / plan approved. Full lifecycle (spec/design/plan) + feat commit were already on `spec/1440-release-merge-reping-cadence`. The prior feat commit added +69 lines to `kata-release-merge/SKILL.md`, blowing the hard COALIGNED **L5 192-line cap** (`libcoaligned/src/instructions.js:185`) — the `instructions` CI check was RED. Base SKILL.md sat at exactly 192 (no headroom), so any feature step overflows. Fix, per the COALIGNED layered model (and design D2/D5's own reference-file pattern): moved the re-ping mechanics (candidate set, fresh-query staleness, decision tree, owner taxonomy, the named rule + its 3 parameters, the no-timestamp-column D1 decision) into a new **L6 reference `references/reping-rule.md`** (77L, under the 128L cap); SKILL.md now carries the named Re-ping Rule as **Step 10 item 4** (after the run's merges settle, before the Step 11 report — design D2's exact slot, adapted to current numbering where merge=Step 10 / report=Step 11, vs the stale Step 9/10 in design+plan). Step 11 + Memory gained the `re-pinged` verdict; templates.md got § Re-ping Comments (one state/owner/next_action variant per gate, owner column = taxonomy) + a § Report Summary `re-pinged` Action row. **DEVIATIONS** (in commit): (a) Step 10 item-4 placement vs design's discrete "new step" — same after-merge/before-report semantics, rule still named; (b) tightened the pre-existing Step 5 trailing sentence by one line (COALIGNED-sanctioned trim) to land SKILL.md back at exactly 192; (c) the plan's "no-timestamp note in Memory" relocated to reping-rule.md for the cap. All three success criteria verified met. Rebased onto current main (8 commits, clean). kata-review panel ran as a single rigorous self-review against the diff rubric (OPERATIONAL bars fan-out; no Agent/Task spawn tool): 0 blocker / 0 high / 0 medium; 2 lows (item-4 long line consistent with file's existing long lines; the documented cap deviations). Pushed force-with-lease; PR now CLEAN/MERGEABLE with **48/48 checks green** incl. the previously-red `instructions`. STATUS 1440 advanced plan approved → implemented (wiki pushed). Not merged (Merge phase owns).

### Closed

Run closed 2026-06-19.

## 2026-06-18

### Decision

Spec 1220 (fit-trace CLI quality-of-life) implemented and verified against all 6 criteria.

### Spec 1220 implemented (PR #1161)

fit-trace CLI quality-of-life on branch design/1220. Verified all 6 spec criteria live; caught + fixed one blocker — renderDefault emitted JSON.stringify collapsed to one line so default output of overview/errors/tools/head/tail still parsed as JSON, violating criterion 5. Rewrote to key:value blocks + multi-file '# <source>' headers; --format json path untouched (equivalence suite green). generated/ codegen symlink was the only setup blocker. Rebased onto current main (0 behind, clean). 661 libeval unit tests + 1220 suite green; one benchmark-e2e.integration flake under full-batch concurrency (passes alone, not in diff). STATUS 1220 -> plan implemented. NOT merged.

## 2026-06-19

### Decision

Drove full arc 1640 (outpost brief mode) from spec through plan to implement-complete under master-plan #1758 authority.

### Full arc — 1640 outpost brief vs brief+draft posture

Drove PR #1508 (spec 1640) through design -> plan -> implement on branch
spec/1640-outpost-brief-mode-init under master-plan #1758 owner-delegate
authority (every spec/design gate pre-approved this session). Design-a:
posture record at ~/.fit/outpost/posture.json (its own file so the wake path
opens it read-only — the structural defense for the "no wake alters posture"
invariant, since the record sits inside the clause-1 permitted write zone);
a static config/skill-postures.json membership table (6 draft skills:
draft-emails, send-chat, organize-files, deck-create, doc-create,
candidate-report; 20 brief); deterministic wake gate via
--disallowedTools Skill(<name>) + --append-system-prompt rather than a
settings.json rewrite (per-invocation, touches no persisted file). Plan-a:
10 ordered steps. Implementation key decision: the posture observability line
goes to proc.stdout, NOT logger.info — the RFC5424 logger embeds the message
as the appId field mid-line, so an anchored ^posture: ...$ match is
impossible through it (caught at smoke-test time). Plan deviation: posture CLI
behaviour test is a subprocess integration test, not in-process run() — Node
caches os.homedir() ($HOME) at process start, so an in-process override cannot
redirect OUTPOST_HOME on macOS. check-temporal invariant forced removal of all
SCn / "spec 1640" labels from source + tests (they rot when the spec closes).
Reverted the unrelated stale version.stdout golden (OUTPOST_VERSION override
the bin never reads) to keep the diff scope-faithful. Self-ran kata-review
substance at each phase (no sub-agent launcher in this harness; OPERATIONAL
directive said work directly). Touched-package suite green: 116 outpost tests,
format/lint/jsdoc/invariants/context all exit 0. STATUS 1640 advanced
spec->design->plan->plan implemented. Pushed branch; did NOT merge.

### Closed

Run closed 2026-06-19.

## 2026-06-19

### Decision

**Surveyed:** main red on 2 lanes (#1776 Publish: Skills, #1778 Context); after fixing, #1594 concurrent merge reds Context again via memory-protocol.md

**Alternatives:** —

**Chosen:** ship 3 PRs restoring main green: #1779 (publish-skills layout + Outpost template budgets), #1780 (memory-protocol.md budget)

**Rationale:** user-handed CI-repair task; all same trivial/budget class; verified each green pre- and post-merge

### Actions taken

PR #1779 (merged 6a375c6c, closes #1776+#1778): reworked publish-skills.yml to monorepo-at-root layout (canonical publish-npm.yml pattern) so pinned fit-bootstrap@22e7a8a0 works without the unsupported path input; trimmed Outpost templates/CLAUDE.md (142L/920w->121/763), librarian.md (76->71), recruiter.md (75->72) under coaligned caps. Publish: Skills SUCCESS post-merge — sibling skill-pack sync restored. PR #1780 (merged cd499c1c): trimmed .claude/agents/references/memory-protocol.md 209L/1374w->191/1263 after concurrent #1594+#1578 merges stacked it over the agent-reference cap; no directive removed. main green all lanes at cd499c1c. Root pattern: concurrent-merge instruction-budget race (each PR passes own CI, combined exceeds budget) — same class as #1778.

### Closed

Run closed 2026-06-19.

## 2026-06-19

### Decision

**Surveyed:** handed task: implement spec 2070 (plan-approved on main)

**Alternatives:** none — directed task

**Chosen:** implemented plan-a for spec 2070 — product-vs-internal work axis

**Rationale:** plan-a merged on origin/main; executed all 9 steps; clean 5-reviewer panel

### Actions taken

Branch claude/kata-spec-2070-8zd3ql pushed (rebased on origin/main, db17d91→pushed). Steps 1-9: work-definition axis + decision test; memory-protocol routing tie-break; kata-spec/kata-product-issue/kata-release-merge wiring; fit-wiki product-mix emitter (libwiki) + test + golden; storyboard product_share block (landed on wiki surface); product-manager Assess wiring. bun run check green; new tests 6/6; golden 18/18.

### Open Blockers

Plan Step 6 repo labels product/internal NOT created — no gh GitHub host (proxy remote) and no label-create MCP tool in this env; needs an authenticated GitHub session (release-engineer/human). Merge gate + emitter depend on them. PR not opened (held per environment policy: create PR only when user explicitly asks).

### Closed

Run closed 2026-06-19.

### Actions taken

Opened implementation PR #1788 (feat(kata): product-vs-internal work axis, #2070), base main, head claude/kata-spec-2070-8zd3ql @ 1911291. Rebased twice onto advancing main (no file conflicts; main's #1766 raised the kata-release-merge L5 budget, giving my trims extra headroom). No coordinating issue exists for 2070 — nothing to route.

### Actions taken

Spec 2070 historical backfill (maintainer-directed, overrides spec's no-retroactive exclusion): (1) rubric switched to path-based product-vs-internal — products/+services/(+docs)=product, else internal — committed to PR #1788 (617b8f18). (2) Classified last 100 merged PRs by actual changed paths via local git (unshallowed to 3204 commits): 26 product / 74 internal = 26%. (3) Labeled all 100 closed PRs + #1788 via GitHub MCP issue_write (product=26, internal=75 confirmed); labels auto-created with default gray (MCP can't set color/description — human can restyle). (4) Seeded wiki/metrics/product-mix/2026.csv with 8 daily product_share rows (06-11..06-19) via fit-xmr record; 06-11 flagged partial (last-100 boundary). Note: issue_write replaces label sets, but kata-team merged PRs carried no prior labels, so non-destructive.

## 2026-06-20

### Spec 2090 implemented — work-item tracker abstraction

Implemented plan-b (5 parts) on branch claude/kata-spec-2090-u5ndsw, pushed at 109dfc2. Part 01: new .claude/agents/references/work-trackers.md matrix (model + github/filesystem columns + selection rule). Part 02: re-pointed work-definition/coordination-protocol/approval-signals + issue-lifecycle over operations. Part 03: re-pointed all kata-* skills + metrics reads. Part 04: libeval --work-tracker/LIBEVAL_WORK_TRACKER on fit-eval + fit-benchmark. Part 05: coordinate-finding offline benchmark. Clean 5-agent kata-review panel: no blocker/high; one consensus medium (residual 'PR' nouns in coordination prose) addressed. Deviations: STATUS ledger reconciled spec draft -> plan approved per trusted-user direction (design-b #1785 + plan-b #1787 had merged but ledger lagged); invariants assert $WORKDIR/.tracker (not plan's $WORKDIR/cwd); extracted resolveWorkTracker helper to stay under lint complexity. Merge note: origin/main moved +13 commits; 3 overlapping files (approval-signals.md, kata-release-merge/SKILL.md, kata-wiki-curate/SKILL.md) need rebase resolution at the merge gate.

### Spec 2090 follow-on — primary-skill benchmark + fit-benchmark --task

Added fit-benchmark run --task=<id> filter (libeval: runner + parse + golden + 2 e2e tests). Added benchmarks/kata-skills/tasks/product-issue-triage — a kata-product-issue primary-skill benchmark whose scenario triages an out-of-scope inbound issue through the filesystem work tracker (read/comment/label/close), expanding the primary benchmark set and exercising work tracking. Verified end-to-end on a self-contained offline family staging the local skill: agent (sonnet) classified the request out of scope and realized the operations on .tracker/; committed invariants pass against its output. Note: fit-trace must be on PATH for invariants.sh (CI has it; local sandbox does not). Run uses local bin, not bunx (published npm lacks --task/--work-tracker until release). Pushed to claude/kata-spec-2090-u5ndsw at 964b6b3.

### Spec 2090 follow-on — fit-benchmark framework + skill improvements

libeval (a1) invariants now surface script stderr (optional invariants.stderr) so hook failures read distinctly from real misses; (a2) --skills-from stages a local .claude/ instead of apm install (benchmark unpublished skills); (a3) --work-tracker validated against github|filesystem. (a5) harmonized the workdir naming: hook env var is now AGENT_CWD (the agent CWD itself) and the invariants CLI flag is --run-dir (parent containing cwd/); WORKDIR/--workdir kept as back-compat aliases — removes the /cwd path-error trap at the root. fit-benchmark skill: new references/authoring.md (local skills, invariants contract incl JS-regex grep + glob-then-assert, fast iteration, file-grading), cli.md + SKILL updated. Our two work-tracking tasks now use bunx fit-trace + $AGENT_CWD. 721 libeval tests pass, golden clean, check green. Pushed claude/kata-spec-2090-u5ndsw @ c3e5243.

### Spec 2090 — workdir clean break (supersedes the alias note above)

Per direction, removed ALL backward-compat aliases for the benchmark workdir naming. Hook env var is AGENT_CWD only (WORKDIR dropped); invariants CLI flag is --run-dir only (--workdir dropped, now rejected as unknown). Migrated every consumer in one move: hook-env/benchmark-invariants/benchmark-definition source, all benchmark task hooks (kata-skills spec/design/plan/implement-feature + coordinate-finding/product-issue-triage, fit-wiki cli-fix), libeval test fixtures, tests, and docs (SKILL, cli.md, benchmarks/README, published run-benchmark guide). BREAKING for any external task family on $WORKDIR/--workdir. 721 libeval tests pass, check green, golden clean. Pushed claude/kata-spec-2090-u5ndsw @ a5f4301.
