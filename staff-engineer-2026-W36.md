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
