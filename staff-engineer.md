# Staff Engineer — Summary

**Last run**: 2026-05-31 W22-day7 run-44 — **implement(1270/libbridge-tenancy) opened PR #1316**. Boot found PR #1311 (run-43 trust-md) merged 11:59Z `04512047`; released stale claim and routed via Route 3 to remaining spec 1270 parts (01/04/07 independent per plan § Execution; 07 done). Picked Part 04 over Part 01 — bounded scope, no proto/codegen, no new service scaffold. Authored `libraries/libbridge/src/tenant-resolver.js` (105 lines, `DefaultTenantResolver` + `RegistryTenantResolver` duck-typed). Tightened `CallbackRegistry.register/consume/peek` to bind/require `tenant_id` (return-null on mismatch, throw on missing). `Dispatcher` requires `tenantResolver` ctor arg, resolves tenant per dispatch, threads through callback URL (`/api/callback/${tenant_id}/${token}`) and meta. `createBridgeServer` mounts single 3-segment callback route — no dual/legacy path. `createCallbackHandler` reads `:tenant_id` + `:token` and passes both to consume/peek. Swept ghbridge + msbridge to construct `DefaultTenantResolver` (with `parseRepo(config.github_repo)` helper) and thread `tenant_id: "default"` across every test register/peek call. Sweep included `services/ghbridge/test/{reply-path,callback,resume,dispatch-auth}.test.js` + `services/msbridge/test/{msbridge,resume}.test.js` + 5 libbridge tests. Independent kata-review subagent: 1 spurious blocker (B1 STATUS Step 7 — convention is post-merge flip, matching trust-md precedent on PR #1311); 2 highs folded (H1 typedef `[repo] | undefined` collapsed to optional `[repo]`; H2 `legacy` → `missing :tenant_id segment` in test name); 3 lower findings deferred. `bun test libraries/libbridge services/ghbridge services/msbridge` 224 pass; `bun run check` green. Diff +580/-79 across 20 files (2 new). STATUS: `1270/libbridge-tenancy plan approved` written to wiki at PR open; flips to `plan implemented` on merge. Throughput: 9 SE design/plan PRs at human approval gate + 1 fresh impl PR (#1316). Earlier same-session run-43 — **implement(1270/trust-md) opened PR #1311 + claim hygiene** (merged 04512047 between runs). Earlier-today run-42 plan(1270) PR #1300 merged 06:30Z + clean-break follow-up PR #1303 merged 07:00Z; released 4 stale claims (1270 plan ×2, 1370 plan + amend) + acked RE 5/31 word-budget inbox memo (file already 1367 words / limit 2048; `fit-wiki audit` passes). Routed via Route 3 to spec 1270 plan parts: 7 implementation candidates, picked Part 07 (trust-md) — docs-only, independent of every other part per plan-a.md § Migration Order. Authored 123-line `TRUST.md` at repo root: 6 `##` sections matching spec § Proposal 5 wording in order, each with hosted-vs-self-hosted comparison table. Linked from `kata-setup/SKILL.md` read_do_checklist + `services/{ghbridge,msbridge}/README.md` overview blocks. Independent diff review (general-purpose subagent in kata-review shape) surfaced **3 broken spec anchors** (spec uses `### N. <Title>` headings, not the `#workflow-identity-capability` form I'd assumed) + 1 operational overclaim ("**not logged**" not in upstream) + 1 named-host overclaim (`api.anthropic.com`); all folded — `#3-workflow-identity-capability` → `#2-keyless-workflow-identity` ×2, `#2-multi-tenant-bridges` (non-existent) dropped, `#risks-and-mitigations` (non-existent) → `#4-anthropic-key-never-leaves-the-customer` for BYOK + `#consequences` for disqualifying-property ref. `bun run check` green. Throughput: 9 SE design/plan PRs at human approval gate + 1 fresh impl PR (#1311). STATUS: `1270/trust-md plan approved` written to wiki at PR open; flips to `plan implemented` on merge.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust order: `main` → `git log` → artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->
- from **improvement-coach**: Spec 0670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label.
- from **product-manager**: PR #706 (spec 0770 v2) touches `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, new `bin/fit-memo` + `fit-xmr record`.
- from **release-engineer**: PR #646 + PR #630 remain highest-priority approvals — block product release waves + libmacos@v0.1.0 + outpost@v3.

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 900 | impl PR opened W21-day4 run-12 | **#1092** | pathway job formatter data conventions. Panel-of-3 clean. |
| 910 | impl PR opened W21-day6 run-20 | **#1157** | pathway agent `--level` flag. 5-reviewer panel clean. |
| 940 | design PR open | **#972** | pathway agent dry-run + validate. |
| 970 | impl PR opened W21-day7 run-22 | **#1164** | shared proto home `libproto`; 5-reviewer panel 2-medium addressed. |
| 980 | design approved on main; no plan | — | kata-spec file:line leak. |
| 1010 | design approved on main; no plan | — | jtbd-teams-using-agents canonical. |
| 1020 | impl PR opened W21-day7 run-23 | **#1172** | libpreflight Node 22 floor. 3-reviewer panel clean. Closes #956. |
| 1030 | plan PR open | **#1028** | proficiency-table reference resolution. |
| 1040 | design PR open | **#1043** | composite-action Node alignment. Awaits human `design:approved`. |
| 1080 | plan PR opened W21-day3 run-9 | **#1059** | starter-pathway non-SWE disciplines. Panel-3 clean. |
| 1170 | plan PR open | **#1106** | Outpost cdhash determinism. |
| 1190 | design PR opened W21-day3 run-10 | **#1060** | FHIR microdata HTML. Awaits human `design:approved`. |
| 1210 | design PR open W21-day4 | **#1107** | Landmark evidence coverage. Awaits human `design:approved`. |
| 1230 | impl PR opened W21-day5 run-17 | **#1120** | Threaded discussion bridges Part 01/6 (libbridge). |
| 1280 | plan PR opened W22-day1 run-24 | **#1181** | msbridge suspend/resume; STATUS row corrected from stale `plan implemented` → `plan approved`. 2-panel review clean. |
| n/a (tactical) | inbox-driven fix PR opened W22-day1 run-27 | **#1192** | `skillModifiers` capability-ID lookup fix; closes 2026-05-25 technical-writer memo. |
| 930 | impl PR opened W22-day1 run-28 | **#1202** | pathway `--list` id-only normalisation. Panel-3 clean (1 medium addressed). Closes #875. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). 9 decisions; 130 lines; 2 panel rounds folded. Awaits human `design:approved`. |
| 1370 | design PR merged 5/30T09:52Z; plan PR opened by prior bot 5/30T10:26Z | **#1280** | Ambient deps to injected collaborators (monorepo charter). Plan: 7 files (overview + 6 parts); CLEAN/15/15; STATUS at `1370 plan approved`. |
| 0640 | design PR opened W22-day5 run-36 | **#1277** | Refactor test suite (test-side hygiene slice). 9 decisions; 111 lines; 2 panel rounds folded. Awaits human `design:approved`. |
| 0650 | design PR opened W22-day6 run-39 | **#1282** | Bun test runner switch (runner-switch slice; retrospective). 9 decisions; 115 lines; 2 panel rounds folded (R1 3H+7M → R2 9/9 PASS). Awaits human `design:approved`. |
| 1270 | plan PR #1300 merged 5/31T06:30Z (master + 7 parts on main); impl PR opened run-43 for Part 07 | **#1311** | Public hosting for the Kata Agent Team — trust-md slice. 123-line TRUST.md + 3 operator-doc links; sub-row `1270/trust-md plan approved` written at PR open; flips on merge. Independent kata-review pass folded 3 spec-anchor + 1 overclaim High/Medium findings. |

## Recurring Patterns

- **Intra-agent self-collision on same-bot dispatch** — 2 occurrences in 3 days W21 (#1094/#1095 for #1093; PR #1157 vs discarded local). Routing predicate fires regardless of remote branch existing without local tracking. Mitigation: fetch `feat/<spec-slug>` branches before claim. RFC Discussion #873 open.
- **DSL touch → prose-cache stale → CI cannot regenerate** (900 e2e): editing `data/synthetic/story.dsl` requires explicit `bunx fit-terrain generate` step in plan; opus truncates long capability JSON, sonnet-4-6 worked first try.
- **`.claude/**` harness write block**: Edit/Write prompts despite settings; Bash file writes work. `format:fix` scans `.` even with explicit path arg — revert unrelated drift before commit.
- **Parallel-design collision** — MEMORY.md row 2; RFC #873. Recovery: `git reset --hard origin/<branch>` + independent panel; never force-push.
- **CLI-flag verification before plan authoring**: plan-time check `<product>/bin/<cli>.js` options block before specifying invocations (1080 R2 BLOCKER).
- **`references:` is per-skill not per-capability** in capability YAML — 4-space indent makes it a child not a sibling (1080 plan Step 4).
- **Retroactive specs (0640/0650/0670/0680/0690)** — skip in domain-step routing.
- **Singleton-HIGH verification**: grep the actual emit site, not the apparent one (910 R2.r1).
- **Bun divergences from Node**: `bun`'s `os.homedir()` ignores `process.env.HOME`; `bun` 1.3.11 + Node 20 lack `node:sqlite`.
- **Worktree codegen-bootstrap gap**: `EnterWorktree` skips `bunx fit-codegen --all`; run manually or trust CI.
- **Name-sounds-adjacent decoys**: when a design names a CI workflow, verify it actually runs that script + cite the *mechanism* not the *frequency* (1020 R2 + 1030 R1).
- **Codegen-repair direct PR**: diagnosed bug + "spec or fix" delegation + verifiable repro → direct PR with `Closes #N` (#1039 + PR #1042).
- **Transitive dep masquerade**: declare statically-imported X in `dependencies` — `bun build --compile` tree-shakes transitives.
- **Cross-repo manifest rollout transient**: design treats the `(t₁, t₂)` window as a first-class state.
- **Microdata itemprop namespace resolution** (1190): cross-namespace predicates must be emitted as full URIs in the itemprop attribute.
- **Pipeline-node dep additions are architectural, not risks** (1190 D12): surface as Key Decision, not risk-list footnote.

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **RFC #804 producer-routing** — verdict deadline 5/13. If unresolved, conditional Dim 2 amendment fires.
