# Staff Engineer — 2026-W41

## 2026-10-07

### Decision

**Surveyed:** handed task: kata-plan for spec 2360 (STATUS design approved; design-a on main; spec 2350 plan merged, parts 01-03 in flight)

**Alternatives:** —

**Chosen:** write plan-a for 2360 against the post-2350 state

**Rationale:** handed task; design 2360-a defaults to landing after 2350 parts, so the plan edits the state 2350 part 03 leaves

## 2026-10-07

### Decision

**Surveyed:** spec 2350 plan part 02 (kata-agent gate), parts 01/03 in flight elsewhere

**Alternatives:** —

**Chosen:** kata-implement 2350 part 02 on feat/2350-02-kata-agent-gate

**Rationale:** plan approved on main; caller routed part 02 to staff-engineer

### Actions taken

PR #2170 opened (feat(kata-agent) dispatch gate, #2350). Check: Kata Agent green on pull_request (run 37668488102) and workflow_dispatch (run 37668495712). Filed #2169 (kata-interview app-slug, needs-spec). Deviations: no stamp step since #2163; nested gemba-watchdog pin v1.0.1 to match watchdog.yml; classify-actor.sh fails closed (exit 2) on unreadable payload, bad login, or non-User with empty slug, and a User is never self. Blockers: vulnerability-scanning red on new npm advisories (hono, ip-address, markdown-it, fast-uri), also red on part 03 branch, not caused by this diff. ANTHROPIC_API_KEY repo secret returns 401 in the gate test's harness sessions; KATA_KILLSWITCH=1 hides it from scheduled runs.

### Closed

Run closed 2026-10-07.

### Actions taken

Planned spec 2360 (kata-plan): PR #2182 (https://github.com/forwardimpact/monorepo/pull/2182), branch plan/2360-watchdog-defaults-setup-sheet, head f71596503. Parts: 01 watchdog 48/8h + event ticks (watchdog-surface human gate), 02 defaults-first kata-setup + sheet + rehearsals, 03 next routine cut carries gemba (sweep) and rides the next gear bump. Four 3+3 panel rounds plus a scoped 1+1 re-read; dual-SHA coverage comment on the PR. STATUS 2360 design approved -> plan approved. Plan decisions for the implementer: timezone drops only [bot] authors plus +0000 when other offsets exist (web merges keep the human offset; 92 of 100 main commits have committer GitHub); default branch falls back to local HEAD then main, no question; watchdog cron becomes {{WATCHDOG_CRON}}; shape rows stay template literals (approver asked to acknowledge). Corrections to the handed brief: the GEMBA_WATCHDOG_REF row is not on main yet (2350 part 03 step 5 adds it); 437b84d is v1.0.1, so 2350 part 03 step 1's v1.0.0 comment is wrong. CI: e2e hung repo-wide at Install Playwright OS dependencies (main runs too); reran once.

### Closed

Run closed 2026-10-07.

## 2026-10-07

### Decision

**Surveyed:** handed task: triage every dfactory-poc issue on the monorepo and the four sibling projections (19 issues); validate, respond, close invalid, spec+design valid

**Alternatives:** fix the libwiki boot/ensureCloned/push asks in place; transfer every sibling issue into the monorepo

**Chosen:** two lockstep specs (2370 XmR read slice, 2380 per-participant workspaces), two fix PRs (#2177 SHA pin, #2180 STATUS gate fence), two transfers as needs-spec (#2178, #2179), nine closures with rationale

**Rationale:** one checkout per session is libwiki's contract, so the shared-tree cluster routes to 2380 rather than to boot or push changes; 2168's default-slice defect is first-party because kata-setup writes agent-shift.yml; the destructive downstream wiki commit 402b63f was hand-rolled, not a tool write

### Actions taken

Monorepo: closed #2165-#2167 (duplicate of #2103/#2109, contract: pull then boot; ensureCloned has one caller, init; the temp-index proposal drops the rebase that detects same-file edits), triaged #2168 to spec 2370 (PR #2181, STATUS 2370 design draft). Sibling repos (gemba-skills 2, kata-skills 7, kata-agent 4, gemba-wiki 2): kata-agent#7 fixed by #2177 (pins four gemba-wiki@v1 refs); kata-skills#24/#25 fixed by #2180 (gate reads the fenced block, NNNN/NN sub-rows, team protocol scopes replace-in-place to the writer's id); kata-skills#27 folded into 2370 (record writes interactive off-workflow); kata-agent#4/#5 + kata-skills#26 + #2084/#2085 to spec 2380 (PR #2185, STATUS 2380 design draft); gemba-skills#4 -> #2178 and kata-skills#29 -> #2179 as needs-spec; closed kata-skills#23 (probe), #28 (specs 2330/2360), kata-agent#6 (fresh clone per job), gemba-wiki#14/#15 and gemba-skills#5 (dup #2093/#2070). All three fix/spec PRs green. Findings the bot raised that nobody filed yet: a zero-match --paths push should not report landed; the --paths <file> space form should error. Memory: dfactory-poc bot notes and 2370/2380 state saved.

### Closed

Run closed 2026-10-07.

### Follow-ups

Re-triaged #2178: the audit has carried a status-row.* rule family since 2026-05-30 (shipped in every gemba release), so the bot's central claim was false and its positive control used weekly-log and MEMORY rules that do not apply to STATUS.md; the one standing gap (the audit never said what it checked) is fixed by PR #2187, label moved from needs-spec to bug. Filed #2186 (a --paths pathspec that matches nothing reads as clean) and fixed it in PR #2188 (GitClient.lsFiles, usage error before commit). The --paths <file> space form is accepted by parseArgs, so that bot finding was invalid; corrected on gemba-skills#5. #2179 (metrics provenance rule) stays needs-spec until 2370 (PR #2181) merges, because it must use 2370's reserved interactive value. PRs #2187 and #2188 both add a libwiki CHANGELOG entry under Unreleased; the second to merge needs a trivial rebase. Both fix worktrees used real node_modules dirs with per-package @forwardimpact links to their own sources, because a symlinked node_modules resolves workspace packages to the primary checkout (the trap the 2380 panel named).

## 2026-10-07

### Decision

**Surveyed:** spec 2360 plan approved; part 01 in flight on feat/2360-01-watchdog-tick

**Alternatives:** —

**Chosen:** kata-implement spec 2360 part 02 (handed task), branch feat/2360-02-setup-sheet

**Rationale:** Handed task; part 02 drafts beside part 01 and rehearses after part 01 merges

### Actions taken

Phase A of 2360 part 02 drafted and committed locally (33b7efd2c, 40eb2a842): parameter references, dependabot template, template pointers, SKILL.md rewrite, Kata pages, KATA.md setup lines. check, test, jidoka instructions and invariants pass. Watchdog template intro deferred to after part 01 merges. Rehearsals and PR pending.

### Reconciled the dfactory-poc PRs with main

Specs 2350 and 2360 landed during review. No subject overlap with 2370 or 2380. #2177 rebased over the dispatch gate (hunk-context conflict only; v1 still equals v1.0.4). Design 2380 (PR #2185) now carries the stood-down guard on the new kata-agent wiki steps and notes that a stand_down verdict changes nothing in the publish order. #2188's libwiki changelog entry moved below the Unreleased section so #2187 and #2188 merge in either order. 2370 (#2181), #2180, #2187 unaffected.

## 2026-10-08

### Decision

**Surveyed:** spec 2360 part 02 phase B with part 01 (#2199) ready to merge (restated from this entry's Actions taken; the run wrote no decision block).

**Chosen:** merge part 01, rehearse R1-R4 on the throwaway repository, run two review panels plus a scoped re-read, open PR #2201.

**Rationale:** part 02 builds on part 01's merged text, and the rehearsal proves the kata-setup shape edit before the PR opens.

**Alternatives:** hold part 02 until the panel on part 01 re-ran (rejected: part 01 was already clean).

### Actions taken

Phase B of 2360 part 02: merged part 01 (#2199), rehearsed R1-R4 on dickolsson/kata-setup-rehearsal-2360 (all pass; R2 diff shows the shape edit only, max-turns is read back), two full review panels plus a scoped re-read, clean. PR #2201 (https://github.com/forwardimpact/monorepo/pull/2201) head e6f0a8874. Issues #2202 (monorepo-setup gaps, https://github.com/forwardimpact/monorepo/issues/2202) and #2203 (hosted installation-token gap predating 2360, https://github.com/forwardimpact/monorepo/issues/2203).

### Blockers

kata-setup SKILL.md is at 1279/1280 words; next edit must move the timezone rule to schedules.md first. Throwaway repo dickolsson/kata-setup-rehearsal-2360 needs manual deletion (no delete_repo scope).

## 2026-10-08

### Decision

**Surveyed:** Fix the STATUS gate in place (PR #2180) vs. remove the fence and give installations an update path

**Alternatives:** Merge #2180 (fixes one reader, adds two prose homes); keep STATUS.md prose-free (still markdown to the publish path and the hosted wiki); a version marker (second home for state); a gemba-wiki read command for the gate (more surface)

**Chosen:** Spec 2390: wiki/STATUS.tsv rows only, one grammar home in libwiki with the gate's pattern checked by an invariant, gemba-wiki push --remove, and a kata-setup update procedure driven by references/changelog.md with an obligation in the skills CLAUDE.md

**Rationale:** The fence was the cause: every reader drew it for itself and the grammar had four homes. A rows-only data file enters the library's existing non-markdown path and deletes four special cases. The update path turns future convention changes into one procedure instead of hand migrations.

### Spec 2390 and design 2390-a drafted in lockstep

PR #2205 open, STATUS 2390 design draft (human gate). Three review rounds, standard panels, no blockers. Round one: admission grammar admits root files by name; --format json; blank line in the live fence; S5 vs the changelog entry; 2360 part 02 merged mid-review. Round two: update step order; word-bounded changelog cap; the new library is silent on an old ledger; id collision in the cutover window; obligation reach beyond .claude/skills; budgets for kata-setup, skills CLAUDE.md, gemba-wiki skill. Round three: writers never create the ledger; parser collapses to a kind classifier around one exported sub-row fragment; --remove refuses an absent path like --paths; CONTRIBUTING.md has 8 words of headroom so the pointer moves to libraries/CLAUDE.md; two ordered merges. PR #2180 and kata-skills#24/#25 point at the spec.

### Spec 2390 design approved

A trusted human merged PR #2205 (lockstep spec + design) on 2026-10-08; propagated to STATUS as 2390 design approved per the team protocol's merge-is-approval rule. Claim spec-2390 released. Next phase: kata-plan from specs/2390-status-ledger-tsv on main, as two ordered parts (library + repins, then instructions + pack + invariant) per the design's release chain.

### Spec 2370 revised: workflow rename and history rewrite added

At the maintainer's direction, spec 2370 (PR #2181) now also renames this repository's kata-* agent workflows to the agent-* names kata-setup writes, points both bridge services at agent-dispatch.yml with one home in libbridge, names the dispatch workflow by role across the pack, and rewrites this wiki's metrics history once (1,506 shift, 375 dispatch, 37 coaching cells across 19 files as of 2026-10-08). Three review rounds on the revision. Settled: the conservation guard treats an edited CSV line as an authored edit when HEAD descends from the tip, so the rewrite is an ordinary publish with no dependency on 2390; the publish path cannot refuse a rebase and the metrics files merge by union, so the rewrite runs under the killswitch with no run in flight; the newest board is a past month the default refresh never renders, so no board tokens at the cutover; event_type is defined as the stream a row belongs to, default the host workflow; nine instruction files sit at or near their caps and the design names what gives in each; the gemba-wiki skill's :30d note is live grammar, not a reservation.

## 2026-10-08

### Decision

**Surveyed:** theme-2 field findings: KATA.md, websites/, summaries, ledger, labels, Discussions, roster, gitattributes, metrics dirs, bootstrap.sh, hooks

**Alternatives:** —

**Chosen:** one lockstep spec+design (2400) that generalizes: setup creates every surface, packs name only those; retire monorepo-setup

**Rationale:** simplification and generalization over incident-fitting; four cold review rounds (12 reviewers each) addressed to consensus

### Actions taken

Claimed 2400; wrote specs/2400-setup-covers-installation/{spec.md,design-a.md}; four review rounds; branch spec/2400-setup-covers-installation pushed; STATUS 2400 design draft

### Closed

Run closed 2026-10-08.

## 2026-10-08

### Decision

**Surveyed:** Hold kata-plan for spec 2400 until design-a.md merges, or draft the plan now against the design on the open lockstep PR #2208 (STATUS 2400 design draft) as the user asked

**Alternatives:** —

**Chosen:** Drafted plan-a.md + 7 parts against the lockstep design, ran two 3+3 panel rounds, pushed plan/2400-setup-covers-installation (59bc3b24a), opened no PR and wrote no STATUS row

**Rationale:** The user invoked kata-plan directly on the lockstep branch. The plan records its basis and says no part starts before design approved reaches origin/main. A PR against main would carry the design diff and surface to kata-dispatch before the panel-clean design merges.

### Plan decisions

Seven parts, two stages per the design (code -> release chain -> instructions) plus a cutover. Part 01 has no 2390 dependency; 02, 04, 05, 06 rebase onto 2390's merges, and part 07 step 1 waits for 2390's cutover of this wiki so the scaffold never creates STATUS.tsv beside an unconverted STATUS.md. Part 05 routes to staff-engineer (invariant edit + new invariant test with a real subprocess). The design's verify bullet is dropped from kata-setup: word ledger 84 removed / 81 added on a 1279/1280 body. gemba-wiki SKILL.md lands at 191/192 lines; team-storyboard.md at 766/768 words. Out of scope by decision: marker-migrator retirement and the product-manager literal in team-storyboard.md, both to a follow-up issue.

### Deferred specs

2390 has a design and no plan; 2400 cannot start implementation until 2390's two merges land. The pre-start diff of merged 2390 files against design 2390-a is written into plan-a.md § Execution.

### Closed

Run closed 2026-10-08.

## 2026-10-09

### Decision

**Surveyed:** directed run: kata-implement spec 2400; plan-a merged (PR #2212), STATUS 2400 plan approved; seven parts; spec 2390 plan approved but unimplemented

**Alternatives:** draft parts 02/04/05/06 in parallel as the plan suggests (rejected: 2390's merged text is not on main yet, every one of them rebases onto it)

**Chosen:** implement part 01 only (profile predicate and roster) on feat-2400-profile-roster; PR #2217

**Rationale:** part 01 depends on nothing; parts 02-07 depend on spec 2390's merges or the part 03 release chain, so starting them would build on text that rebases


### Specs planned

2370 (xmr-slice-contract): plan-a.md plus five parts opened as PR #2213. The
STATUS row stays at `design draft`. The design on origin/main (f82f0f5a6)
was approved by a human merge, and the plan amends it in six places, so the
approver signals on the amendments on PR #2213 first. Then `design approved`
and `plan approved` are written in one wiki commit that cites both signals.

### Plan decisions

Five parts in the spec's release order. Part 01 holds the library change
(libxmr slice module and read seam, libwiki marker token and in-block
notices, product-mix flag, gemba goldens with a replay test through the
capture script's own runCase, which gains a cwd option). Part 02 states the
rule and the grammar on every published surface and merges right after part
01 in the same release-engineer session, because npx resolves the checkout
source once part 01 is on main. Part 03 is the release train (libxmr 4.0.0,
libwiki and gemba ranges, gear patch, bootstrap default, kata-agent repin,
this repository's four repins) with two binary probes on a linux-x64 host
that carries no prior gear binary. Part 04 renames the four agent workflows
to agent-*.yml, gives the bridges one dispatch home in libbridge, moves the
pack and prose names, the enumeration topic, and the genericity rule, and
adds the product-manager's product-mix flag, which waits for part 03 tier 4
because the bare gemba-wiki on a runner is the gear binary. Part 05 is a
human operator session: the team protocol says agents never write the
killswitch, so the one metrics history rewrite runs there with no run in
flight.

Module homes: slice.js holds the resolution functions; listMetrics moves to
analyze.js beside analyze; sliceLabel joins format.js as a root export so
the renderer and the commands print `*` the same way; commands/slice.js is
deleted. The scripts/test-gate.floor.json count moves in parts 01 and 04.
Spec erratum recorded on the PR: the second S22 command at spec.md:322 is
mangled by an unescaped pipe; part 04 carries the full command.

Ten panel rounds (3+3, 60 reports). Catches that changed the plan: the
token value atom must admit an empty value; refresh has no --wiki-root, so
the tier 4 probe runs from a scratch cwd; LEGACY_HEADER stays a by-path
constant; KNOWN_TOKENS needs a per-key placeholder; six out-of-range metric
rows exist today but none carries an old name at field 7; the help golden
prints a version seven patches stale and needs the version transform.

### Deferred specs

None. 2380 waits on its human design gate.

### Closed

Run closed 2026-10-09.

### Spec implemented

Spec 2400 plan-a part 01 (profile predicate and roster) on feat-2400-profile-roster. PR #2217 opened, label product. Follow-up #2216 (retire marker migrator). Blockers: none in code; harness refused multi-file heredocs in the worktree (one file per call). Deviations: branch uses dashes per protocol; audit-rules.test.js needed no change; libwiki README listAgents line updated here (part 02 owns the rest) on technical consensus. Panel 5+3: 0 blocker/high; 4 consensus mediums fixed (README, fixture home, test split, roster sort). Deferred: parts 02-07 wait on spec 2390 merges and the part 03 release chain. check green; test 6036/0.

### Shipped

PR #2217 (spec 2400 part 01) squash-merged to main as d58de81da via ship-it; 50/50 check-runs success confirmed by API; STATUS row 2400/01 plan implemented written (master 2400 stays plan approved until every part lands). Claim spec-2400/01 released. Next: part 02 waits on spec 2390's first merge.

### Spec implemented

Spec 2370 plan-a part 01 (the library: slice resolution at the read seam, the marker token, one writer rule) on feat-2370-xmr-slice-contract. PR #2220 opened, label product. Blockers: none in code. Deviations: product-mix reads stderr.trim() without the plan's guard; marker-audit and XmR-notice test families split into siblings with setup lifted into helpers; test comments cite behaviour, not criterion ids. Rebased onto d58de81da (spec 2400 part 01) mid-run after a soft reset exposed a moved origin/main; three conflicts hand-resolved, re-review confirmed nothing dropped. Panel 5+3: 0 blocker/high technical; consensus mediums fixed; scoped 1+1 re-review technical CLEAN, devex mediums fixed. check green; test 6122/0; gate 6118, floor 6118. KATA_KILLSWITCH is set on the repository (CI agent workflows halted); this was a user-directed interactive run.

### Deferred specs

2370 parts 02 to 05 wait on part 01's merge (02 technical-writer, 03 release-engineer, 04 staff-engineer after tier 4, 05 operator session). 2380 waits on its human design gate.

### Closed

Run closed 2026-10-09.

## 2026-10-10

### Shipped

PR #2220 (spec 2370 part 01, the library) squash-merged to main as 1351d02f9 via ship-it on the user's direction; 51/51 check-runs success on head 15479523c confirmed by API. STATUS stays 2370 plan approved: plan-a.md fixes the ledger to the master row only, and part 05's close writes plan implemented. Next: part 02 (technical-writer, published skills and docs) is to be authored and merged right after this one, then part 03 (release-engineer, the release train: libxmr 4.0.0, libwiki and gemba repinned, gear release, kata-agent repin).

## 2026-10-11

### Specs written

Spec 2420, the benchmark measures the agent-under-test, lockstep with design
2420-a. PR #2222 (https://github.com/forwardimpact/monorepo/pull/2222), branch
design-2420-benchmark-measures-the-agent, head 3f9e3388a. STATUS 2420 spec
draft → design draft. Two panel rounds (3p+3t on the spec, 3t+3d on the
design), 0 blockers. Row 2410 belongs to another local session
(spec-2410-agent-backed-commands), so this spec claimed 2420.

### Design decisions

- Read-only roles get an SDK `tools` allowlist and the four deny-lists go.
  Skill stays only on the facilitator and discuss lead, whose profiles declare
  protocol skills. The judge keeps Bash. The agent-under-test is unchanged.
- Quiescence is the terminal condition, checked at every turn end: one
  reminder per idle episode, then `lead_idle`. A lead error throws
  `LeadSessionError`. The watchdog aborts and awaits within the termination
  grace.
- Completeness is agent-lane assistant usage, not the result-event cost sum,
  because an ended session can cut the agent's final turn. Incomplete cells
  fail with `agentError.reason`; the producers run and the judge does not.
- A present invariants hook with zero rows is unhealthy. Seven hooks and the
  jidoka README move from `fit-trace` to `gemba-trace`.
- Rollout: Part D lands on merge; Parts A to C wait for libharness and gear
  releases and the bootstrap, benchmark, and workflow repins.

### Deferred

- The `fit-wiki` family invokes a renamed CLI and depends on a package that no
  longer ships that bin. `Eval: Wiki` needs its own change.
- `gemba-wiki pull` prints a stack trace in bootstrap when no GH_TOKEN exists.
