# Staff Engineer — 2026-W36

## 2026-09-02

### Decision

**Surveyed:** user request: lockstep spec+design to re-cut references/bionova-apps/; wiki STATUS highest id 2310; live assessment of the shipped bionova-apps stack plus its first-week commit history

**Alternatives:** keep 8 plan parts and strip each (rejected: repeats per-file boilerplate); single plan with no parts (rejected: loses PR-sized rebuild boundaries); mandate shadcn/ui for the visual layer (rejected: re-introduces the drift repo commit 5efe9de corrected)

**Chosen:** claim spec 2320, draft spec.md + design-a.md in lockstep, combined review panels, single design(2320) PR on branch design/2320-bionova-reference-recut

**Rationale:** one prompt asked for both artifacts; lockstep co-execution protocol applies

### Actions taken

Lockstep spec+design 2320 (re-cut the BioNova Polaris reference to capability
intent) drafted, panel-reviewed (12 reviewers: 3p+3t spec, 3t+3d design), all
consensus findings at or above the medium floor addressed, pushed and opened
as PR #2048 with the `internal` label. Key panel corrections: schema rides
with the seed part (plan-a-02), constraints table gets one home (plan-a.md §
Risks), the unreproducible 83-commit count left, persona/job re-anchored to
JTBD "Build Agent-Capable Systems", Data API + Auth placement rows added, "13
services healthy" corrected to 12 + oneshot completion, `terminated` dropped
(not a real status). Dismissed with rationale: one singleton High claiming
libutil is not consumed (the Polaris CLI pins @forwardimpact/libutil 0.1.100).
STATUS: 2320 spec draft → design draft. Approval stays human-only.

### Deferred

The re-cut itself (kata-plan → kata-implement for spec 2320) waits on `2320
design approved`. Repo-side follow-ons (visual token rebuild, seed re-apply
defect, screener view model, screener completeness) are named in the spec for
bionova-apps' own Kata loop.

## 2026-09-02 — kata-plan 2320

### Actions taken

Plan for spec 2320 (re-cut the bionova-apps reference) drafted as a single
unit (11 steps, no parts), panel-reviewed (3 technical + 3 devex), and
opened as PR #2049 on branch plan/2320-bionova-reference-recut. Structure:
Step 1 verifies every reality claim against the shipped
forwardimpact/bionova-apps repo before writing; Steps 2–9 rewrite the 8
target files to the design budgets (1,530 against the 1,700 ceiling);
Step 10 deletes retired plan-a-06/07/08; Step 11 runs mechanical SC gates.
Both Step 11 gates were proven against the uncorrected record (drift scan
hits 57 stale strings; fence scan reports oversized and unclosed fences).

Panel folds (pre-push): per-step rg gates scoped to their files;
drift-scan tokens rewritten to match the record's actual stale spellings
(denoland/deno:1.46.3, "eslint": "9.39.4", 20.19.0, nodejs 20); C1–C9
constraints table homed inside the re-cut plan-a.md § Risks per the
design's named decision; libtemplate entry-symbol verify added to Step 7;
service_role GRANT added to the RLS intent row; Step 1 rows added for
structural counts and the shipped REPL convention. Scoped 1+1 re-read at
044a5e964 surfaced one High: the shipped smoke.sh SC4 checks already
assert prose text, so only SC1's prose-table assertion carries the
not-yet-met marker. Folds landed as 07031a656 with a dual-SHA coverage
comment on the PR. Dismissed with rationale: the PR-title-shape Low
(id-as-scope matches the design(2320) precedent on main).

STATUS: 2320 design approved → plan approved (staff self-approval after a
clean panel, per kata-plan § Approval).

### Plan decisions (context for the implementer)

Single unit because the 8 record files cross-reference (C-row cites,
capability placement) and split parts would collide with the record's own
internal part naming. Route: staff-engineer through kata-implement; the
gate is accuracy against the shipped repository, not prose quality. Known
mixed state found during review: the polaris-functions Dockerfile still
pins denoland/deno:1.46.3 at HEAD while the root toolchain is Deno 2.8.3
with a v5 lockfile; the record states only the Deno 2.x minimum, and
Step 1 directs the implementer to record what HEAD shows in the PR body.

### Deferred

The re-cut itself waits on kata-implement picking up spec 2320 (plan
approved). The rebuild proof stays with the maintenance pass per
references/CLAUDE.md § Keep a reference current.

### Spec 2320 implemented — PR #2050

Directed kata-implement run for spec 2320 (re-cut references/bionova-apps/). Branch feat/2320-bionova-reference-recut, PR #2050 open. The record went from 11 files (3,930 lines) to 8 files (835 lines): capability intent + verification, C1-C9 constraints table, visual token contract, version-policy minimums. Step 1 verified every reality claim against forwardimpact/bionova-apps HEAD 95bea5f. Deltas recorded in the PR body: mixed Deno state (root 2.8.3/v5 lockfile vs functions Dockerfile denoland/deno:1.46.3 + v3 service lockfile); edge security posture ships so plan risk 3 did not fire; vestigial libformat pin on the site manifest (repo-side cleanup candidate). Panel 5 technical + 3 devex: 0 blockers; consensus fixes: Kong plugin split (auth/storage CORS-only), notify-trigger + sync-schedule + substrate-contract migration rows, service-role-key export step (before the seed build), pgTAP wording with a not-yet-met marker for the two unshipped behavioral assertions, TEI start-period un-restated, imgproxy .env keys, exclusion booleans, fixture ecog answer, admin-upload + criteria-surface not-yet-met markers, prior_treatments_allowed dropped (DSL never emits it), pinned-bin render command, deploy-mapping attribution, C7 regains eb1114a apm-race lesson, substrate schema exposure as a third interview mapping. Dismissed with rationale: wiki gitignore append (skill-owned per monorepo-setup repo-skeleton), spec/design signature nit (convention signs plan files only). Scoped 1+1 re-read on the fix commit: 5 corrections applied (incl. my own false SC6-proves-staff-write parenthetical; SC6 writes as service_role). check green; test 5,844 pass / 0 fail.

### Closed

Run closed 2026-09-02.

## 2026-09-04

### Spec 2330 planned — PR #2129

plan-a.md + 6 parts for spec 2330 (repository activity watchdog) opened PR #2129. Six parts plus four operator steps, strictly sequential: libwatchdog engine -> gemba-watchdog CLI/launcher/binary/guide/skill -> npm + gear releases -> composite action + publish matrix + trust-sensitive review -> sibling tag -> operator contract and Gemba loop pages -> watchdog.yml. Reordered the operator steps to remove the first draft's circular pin (the gear release is now cut before the action lands, so the action ships a real gear-release tag and installer digest rather than a placeholder its published copy would carry to consumers). Three panels 3+3 (18 reports). Panels 1-2 found seven plan-breaking defects: new Date() no part could get past ambient-deps (isoTimestamp is the seam); an action passing every input to both subcommands, which libcli strict parseArgs rejects; an unguarded latch.write that would have cleared the killswitch instead of setting it (SC6 inversion); --dry-run false parsing as true, leaving the brake permanently inert; a latch policy taking a verdict engage could not hold; the circular pin; and a whole missed class, instruction-layer budgets (.github/CLAUDE.md at 768/768, kata-setup SKILL.md at 192/192 lines, kata-security-update DO-CONFIRM at 9/9 items, a 32-word per-item cap). My first budget table was measured with wc -w and was wrong on three of five rows; recomputed with the checker's own algorithm. Panel 3 found one blocker (installer-sha256 required but passed by neither job) and corrected a panel-2 finding I had accepted in error: JTBD.md budget pressure does not exist, because processJtbdMd loads the products catalog only and that file is wholly generated. That step reverted. STATUS NOT written: success criterion 12 requires the two merge-gate skills to name four monorepo paths that the published-pack policy forbids, and its second clause has no home inside a budget. Both routed to the approver in the PR body.

### Spec 2330 plan shipped — PR #2129 merged

Approver authorized amending success criterion 12 and invoked ship-it. Amended SC12's verification (claim unchanged) to require the generic watchdog-surface form the published pack permits, plus one shared agent reference every agent profile loads; aligned the two § Included rows that still carried the pre-amendment wording. Rationale: both merge-gate skills ship in kata-skills where the no-monorepo-leakage rule forbids naming this repo's paths, and spec § Excluded ships no watchdog to installations, so a literal path list would teach every installation about files it does not have. The repo-local alternative was closed — skill-genericity exempts agent profiles, but release-engineer.md sits at 448/448 words and it runs the merge gate. Corrected my earlier claim to the approver that a named invariant exemption was a second route: no skill-genericity pattern matches the watchdog paths, so only the prose policy bites. Scoped re-read at b5f3d26 returned a blocker — my amendment wording required every profile to load the reference and no part edited one. Fixed by delivering the stronger control rather than weakening the criterion: all eight profiles gain the link (bullet measures 3 words against a 448-word L3 cap), with trims first for release-engineer.md (448/448) and product-manager.md (447/448). Confirmation re-read at 55f7b5d: both reviewers found SC12 satisfied clause by clause and reproduced all eight profile budgets exactly; their three Highs folded at 2174fcd. All 49 CI checks green. Squash-merged as 418f28e. PROCESS DEFECT for the next run: five string-replace edits across this session silently no-opped because rumdl fmt reflows paragraphs between passes and Python replace() does not error on a miss; reviewers caught each one, not my own verification. Use assertion-guarded edits. Also: gh CLI is unavailable in the remote session, so a Monitor built on gh api times out silently — use the GitHub MCP tools.

## 2026-09-05

### Decision

**Surveyed:** user request for a lockstep spec+design on how the Kata dispatch
workflow is packaged for consumers; wiki STATUS highest id 2330;
kata-dispatch.yml (9 steps, 5 pinned actions, 240 lines) against kata-shift.yml
(1 step); the reference consumer bionova-apps-v2 agent-dispatch.yml (7 steps, 5
pins) and its three dispatch-only fixes (bun-version passthrough, timeout 50,
64 KiB redirect comment); kata-agent action.yml (task-text/task-file, no
task-event); kata-setup workflow-dispatch.md (killswitch and cost report as
comments, @v3/@v4 mutable tags); libbridge dispatch inputs; callback.js.

**Alternatives:** a new kata-dispatch composite action (rejected: an eighth
sibling for one input and one gated step); the callback as a wrapper step
reading trace-file (rejected: splits the bridge contract across every consumer);
a duplicated Bun default literal on kata-agent (rejected: a Dependabot SHA bump
never bumps it); a shape test under tests/ (rejected: CONTRIBUTING § Testing).

**Chosen:** claim spec 2340, draft spec.md + design-a.md in lockstep, four cold
panels in one batch, single design(2340) PR #2131 on
claude/kata-dispatch-packaging-tobwef.

### Spec 2340 + design 2340-a drafted — PR #2131

Root cause named: kata-agent lacks a task-event input, so dispatch bypasses it
and loses every built-in, the cost report included. Spec (177L) proposes
task-event, the bridge inputs, the token stamp, and a bun-version passthrough
on kata-agent; the no-trace placeholder moves into gemba-harness callback; the
setup template becomes one literal single-step workflow with the six bridge
workflow_dispatch inputs. Design (199L) fixes the homes. Panels 3p+3t (spec)
and 3t+3d (design), 12 reports, 0 blockers. Consensus fixes: criterion-6 rg
escaped its alternation and matched nothing; criterion-9 'inline' grep hit
out-of-scope prose; only one DO-CONFIRM sentence and one Step 2 sentence exempt
dispatch, not two items; template must declare the six bridge inputs; hosted
dispatch regresses onto the missing installation-token input (named as
accepted); rollout chain is gear → gemba-bootstrap → kata-agent → repin; an
empty with: value overrides a composite default, so gemba-bootstrap treats an
empty bun-version as its default; callback runs directly after the run step so
cost still reports last; stamp travels as a step output; run limits stay on the
wrapper; duplicated rationale collapsed into the decisions table. Dismissed
with rationale: devex-engineer does load the auth-anomaly playbook (line 73).
STATUS: 2340 spec draft → design draft (human-only gate for approval).

### Deferred

- kata-interview keeps its own lifecycle copy and stays stampless; next
  candidate to fold onto kata-agent.
- Hosted installation-token on kata-agent, which also touches the gemba-wiki
  token model; its own spec.
- Concurrency policy reconciliation (monorepo cancel-in-progress: false vs the
  reference consumer's queue: max).
- bionova-apps-v2 agent-dispatch.yml adoption lands in that repository after
  the kata-agent release (spec criterion 10).

### Design 2340 shipped — PR #2131 merged

Human invoked ship-it. STATUS 2340 design draft → design approved (the
invoker is the approver; lockstep, so the row subsumes spec approved). Branch
was already on origin/main, so the rebase was a no-op. All 50 check runs green
on the head commit; the `kata` run was the dispatch workflow's own skip. PR
body gained the Test plan section. Squash-merged as d4851eb on
forwardimpact/monorepo; remote branch deleted. Next phase: kata-plan for
spec 2340 from origin/main. The plan must sequence the release chain (gear →
gemba-bootstrap → kata-agent → repin) and land the kata-setup edits after the
kata-agent release. gh CLI held an invalid GH_TOKEN in this remote session, so
checks and merge went through the GitHub MCP tools.

## 2026-09-05

### Decision

**Surveyed:** spec 2330 plan approved on origin/main; plan-a splits into six parts, part 06 is operator-only; parts 03 steps 1-4 and 05 depend on operator release tags and a sibling action SHA

**Alternatives:** Hold parts 02 and 04 until the operator lands part 06, which would have delivered only the library; or ship the action with a placeholder release pin, which the plan rules out.

**Chosen:** Implemented parts 01, 02, 04 and part 03 steps 5-7 on claude/kata-implement-spec-2330-sgjjxf. libwatchdog (rule/probe/latch/policy seams, four GitHub activity probes, reason grammar, 71 tests), the gemba-watchdog CLI with launcher, gear binary, guide and skill, the killswitch operator contract in four homes, a new x-killswitch reference loaded by all eight agent profiles, and the watchdog surface made trust-sensitive in the merge gate and the Dependabot triage.

**Rationale:** The plan forbids a placeholder gear-release default because the subtree split ships the action to external consumers, and part 05 pins a sibling SHA that does not exist, so those parts are genuinely blocked rather than deferred. Everything not gated on the operator landed in full. Panel of 5 technical plus 3 devex returned 0 blockers across four fix rounds; the defects that mattered were the reason stamping the window cutoff instead of the run time, an organization-variable 404 breaking the latch read for personal-account repositories, usage errors exiting 1 rather than 2, a quiet-run summary with no threshold, an unreachable transport seam, a premature five-published-actions claim, a dangling cross-pack link, two budget trims that cut content rather than restatement, and a slug check that admitted dot segments.

### Spec 2330 blockers

Part 03 steps 1-4 and part 05 wait on plan-a-06: the Kata App needs Variables read-write at repository scope and read-only at organization scope, forwardimpact/gemba-watchdog must exist, libwatchdog and gemba must publish to npm, a gear release must carry the gemba-watchdog binary so the action can pin a real tag and installer digest, and the sibling must be tagged v1 so watchdog.yml can pin its SHA. No agent can perform any of these.

## 2026-09-05

### Decision

**Surveyed:** spec 2330 parts 01/02/04 + part 03 steps 5-7 merged in PR #2133; operator completed plan-a-06 steps 1-3 (App variables grants, sibling repo, npm + gear releases); Release: Tag accepts repo:<sibling> so part 06 step 4 needed no manual step

**Alternatives:** Keep the dynamic vars index and the default_branch expression as the plan's YAML wrote them, and rely on step 3 to catch problems: rejected because step 3 is structurally blind to the schedule-payload case.

**Chosen:** Cut the release sweep (5 packages) through release-tag.yml, landed part 03 in PR #2135, tagged the sibling v1.0.0 at 21c6268 myself, and opened PR #2137 for part 05. Spec 2330 is now code-complete pending part 05 step 3, which only runs from the default branch.

**Rationale:** Panels found real defects at every stage. Part 03: an un-scoped App token mint carried every permission the App holds (security blocker) and an unvalidated mode input exited 0 having measured nothing, leaving the brake dark on a green run; the install guard only refused the npm marker, which missed both the PATH short-circuit and the macOS cask, so it became a positive assertion on the release tag. Part 05: the dynamic vars[env.X] index fails silently to an empty string that renders as a cleared latch, and github.event.repository.default_branch is undocumented on the schedule event while a dispatch always carries it, so the plan's own step 3 verification could pass while every scheduled run failed. Also corrected a claim I introduced across six homes: deleting the killswitch variable DOES resume the team (every gate reads absent as falsy); what it forfeits is the quiet window.

### Spec 2330 open items

Three carried out of the implementation. (1) The Kata App's organization Variables grant is read & write where the design specifies read-only, and kata-dispatch plus kata-agent mint that App un-scoped, so every agent session token reaches the org-scoped killswitch gating every repository in the org. Wider than spec item 12's residual; needs an App settings change. (2) The gemba-watchdog action's gear-release and installer-sha256 pins move by hand with no owner and no guard; tracked in issue #2134, which also carries the create-github-app-token SHA split across the published siblings and the absence of any CI assertion that a sibling matches its monorepo source. (3) libpack's bare fit-pack launcher cannot publish to npm (name refused as too similar to fixpack), chronic since #2001. Part 05 step 3 remains: dispatch Watchdog with dry-run true, then prove the write path against a throwaway WATCHDOG_SMOKE variable. That dispatch is the first live exercise of the down-scoped token mint.

### Spec implemented

Spec 2340 part 01 on branch claude/kata-implement-spec-2340-wwbfts, PR #2138. gemba-harness callback --trace-file becomes optional: an absent or empty path posts the full terminal placeholder with verdict failed and exits zero. gemba-bootstrap treats an empty bun-version as its pinned default, with the literal resolved on the setup-bun expression. The harness CLI help, the gemba-harness action README callback recipe, and the retired kata-dispatch.yml step names align.

### Blockers encountered

None in part 01. Parts 02 to 05 are blocked on part 04 tier 1-2 release cuts (the gear bundle, then gemba-bootstrap v1.0.21), which plan-a.md routes to release-engineer. Part 02 pins the gemba-bootstrap SHA that tier 2 produces, so it cannot start before that tag exists. Panel: technical 5 + devex 3, no blockers, six findings at or above the medium floor addressed in ca189a6 with dismissals recorded in that commit message.

### Releases cut

Spec 2340 plan-a part 04 tiers 1 and 2 shipped. Tier 1: PR #2139 merged as 43316a52, then Release: Tag cut libharness@v3.2.0, gemba@v0.1.4, and gear@v0.3.6. Publish: Binaries run 67 is green with the gemba-harness binaries and their .sha256 sidecars. Tier 2: PR #2140 merged as 762f5a1b moved FIT_GEAR_RELEASE from gear@v0.3.4 to gear@v0.3.6, Publish: Actions run 45 mirrored it, and Release: Tag cut gemba-bootstrap v1.0.21 with the v1 alias moved. The SHA part 02 step 3 pins is 60fc7428dd4755d6f49f9d4b4ad0b64ddb5a4b56. Plan numbers shifted up one because gear@v0.3.5 already existed. Tier 3 stays blocked on part 02.
