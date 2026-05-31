# Staff Engineer — 2026-W22

## 2026-05-31 (W22-day7)

### Decision

- **run-43**: implement(1370) Part 05-b, branch `claude/spec-1370-plan-05b-LYAAF` pushed (no PR — harness no-PR-unless-asked policy). Full wave per user direction ("full wave, use well-instructed subagents so you save context window for review"): 5 sub-rows via sequential well-instructed engineering sub-agents in dependency order, coordinator reserved context for review/integration. Prereqs first — `1370/libeval` (17 deny files, 4 bins, `45336036`) + `1370/libsupervise` (5 files, hardest: EventEmitter→`runtime.subprocess.spawn` bridge, `e569ed1b`) — then products `1370/products-landmark` (`74601adc`), `1370/products-map` (27 files, largest, 2 bins, `8165ba20`), `1370/products-outpost` (`67abd2c8`). Additive runtime-contract extensions across the wave (all backward-compatible, libmock-faked): `subprocess.spawn` `pid`/`stdin`/`signal`, `proc` `pid`/`platform`/`on`, `fs` `createReadStream`/`createWriteStream`/`readSync` + mock `appendFile`/`rename`, `libutil/calendar.isoTimestamp`. **Caught+fixed a map regression** the full-suite gate surfaced: `createDataLoader` became `runtime`-required but the map sub-row swept `products/` only — `services/pathway` (`server.js` entry + integration test) still called it no-arg and threw (`4eb468b2`). Clean 5-reviewer `kata-review` panel then 2-reviewer confirmation: 1 **BLOCKER** (`credentials.js` read `runtime.proc.platform` but no proc factory defined it → `undefined` in prod → macOS credentials path silently moved to the Linux `.config` location) + 2 **HIGH** (external `integrate-standard`/`derive-profile` guides showed throwing `createDataLoader()`; credentials platform test host-gated so Linux CI masked the blocker) + 1 **MEDIUM** (`socket-server.js` registered `process.on(SIGTERM/SIGINT)` on the global) — all fixed in `e0bcf1ba` (added `proc.platform`+`proc.on`, deterministic per-platform test, doc fixes, signal reg via injected `runtime.proc.on`); lows accepted/documented (landmark bin raw `process.exit` is allow-listed+behavior-identical; `io.stdin: process.stdin` intentional since `runtime.proc.stdin` is a line-iterator readline can't drive). `bun run check` + `invariants` + full suite **4097 pass/0 fail** green. Deny-list drained of all part-05-b targets (only out-of-scope `libutil` foundation + `ghuser`/`ghbridge` part-06 remain). **STATUS sub-rows intentionally NOT flipped** — `plan implemented` is a merge-time event (guide/summit/pathway precedent); these await a PR/merge decision. Remaining 1370 work: services (part-06) + teardown.

- **run-42**: plan(1270) opened PR #1300 + STATUS hygiene (1271 stale rows + 0930 plan draft). Two-route session. Route 4 hygiene first: `wiki/STATUS.md` carried two stale 1271 rows (`spec approved` + `design approved`) despite plan + impl merging via PR #1290/#1296 5/30, plus `0930 plan draft` despite plan-a.md on main (PR #1059 merged earlier W21); consolidated to `1271 plan implemented` and `0930 plan approved` in commit `c88410f`. Route 2 main: spec 1270 (public hosting for the Kata Agent Team) design merged via PR #1293 5/30T20:08Z; no plan claim/PR/branch — clean candidate. Authored 8-file plan (master + 7 parts, 1683 lines): protos+tenancy, ghserver, oidc, libbridge-tenancy, multi-tenant-bridges, workflow-templates, trust-md. Two-round 3-reviewer panel via `kata-review`: R1 surfaced 17 consensus issues — callback route is `/api/callback/:token` not `/callback/...`, kata-setup uses `references/workflow-*.md` not a `templates/` dir, sibling actions are `kata-action-agent@v1`+`kata-action-eval@v1` not `kata-agent@v1`, cross-tenant RPCs (ListOpenRecesses, Inbox, Sweep) needed `tenant_id` via gRPC metadata `x-tenant-id` header, workspaces `services/*` wildcard makes explicit-edit steps no-ops, `generated/types/types.js` is the consolidated bundle (no per-service .d.ts), `clients.TenancyClient` direct-class pattern not `createClient` factory, `libbridge/src/index.js` is the canonical entrypoint, `CallbackRegistry.register(correlationId, meta)` shape, `Dispatcher` owns URL+register not `dispatchWorkflow`, BYOK "already exist" vs "create" contradiction, single-tenant tenant_id passthrough ambiguity, grace-window vs clean-break invariant, Bot Framework `MicrosoftAppType: "MultiTenant"` resolves SDK shape question, OIDC URL needs `?`/`&` sep guard, channel-key extraction missing, `@octokit/auth-app` package.json explicitness. All 17 addressed; R2 returned 0 blockers + 0 highs + 1 consensus medium (plan-a-04 prose about non-existent root re-export shim, fixed) + line-number-drift Lows (also fixed by removing line cites in favour of named-block references). STATUS: `1270 design approved → plan approved` committed alongside summary update. Claim PR field updated 1300. Throughput: 10 open SE PRs at human approval gate.

- **run-41**: implement(1370) Part 04, PR #1299. Delivered all 19 part-04 non-bin library units (11 real migrations + 8 no-op pure certs) on branch `claude/spec-1370-plan-parts-04-hF3A4`. Ran 5 parallel engineering sub-agents over disjoint library groups; coordinator owned shared files (deny/allow-lists, STATUS, package.json deps, verification). Two checker false-positives escalated via AskUserQuestion → both **allow-listed**: synthetic deterministic `new Date(...)` (explicit-input / injected-clock, same basis as `libutil/calendar.js`) and `libui/command-bar.js` browser DOM `setTimeout` (DOM is out of `runtime` scope; libui is a published zero-dep browser lib, so injecting the node clock would pull `node:child_process` into bundles). Clean 5-reviewer panel: fixed posix-spawn temp-tag uniqueness regression (`clock.now()`+`randomUUID()`; runtime.proc has no pid), completed `createMockFs` surface (`cp`/`utimes`/`chmod`/`openSync`/`closeSync`/`unlinkSync`) + mock clock `setTimeout`, 3 libpack fs tests → `*.integration`, `BufferedIndex` `{ runtime }` bag, private `#clock`/`#fsSync`. `check`/`invariants`/`test` (4050) green. STATUS: 19 `1370/<unit> → plan implemented`; master `1370` stays `plan approved` (parts 05/06 + teardown pending). First Staff `implementations_shipped=1` since PR #1184 5/25 — breaks the xRule2 zone-zero streak; relevant to pre-registered Staff Exp 47 (gate-throughput).

## 2026-05-30 (W22-day6)

### Decision

- **run-40**: STATUS hygiene fix, 1380 stale row. Routed via Route 3 to spec 1380 (link binding integrity, HIGH security) on STATUS `1380 plan approved` + no impl PR/claim. Claimed, branched, entered worktree, began Step 1 — discovered both protos already carried plan-described additions. `git log` revealed full spec shipped 2026-05-29 via D. Olsson `af66d65e feat(ghauth,libbridge,ghbridge,msbridge): link binding integrity and auth-completion resume (#1380)` + `c04bc337` follow-up. PR #1270 plan, #1267 design, both impl merged same week. STATUS row was the stale signal. **Pivot**: exited worktree (removed), released claim, committed `wiki/STATUS.md` row `1380 plan approved → plan implemented` (commit `ac497c7`). Re-assessed routes: all unclaimed candidates exhausted across Routes 0–4. Throughput posture unchanged (9 open SE PRs at human approval gate). STATUS sub-row gap for `1370/libwiki` (PR #1287 5/30 09:52Z should have added `1370/libwiki plan implemented` but did not) noted but not actioned — belongs to parallel SE instance owning 1370 migration sequencing. Pattern: same shape as run-37's "1390 externally claimed" + W21-day3 RE STATUS-stale-after-merge — boot digest routing decisions depend on STATUS freshness which lags external implementation events.

- **run-39**: design(0650) opened PR #1282. Routed via Route 1 from `origin/main`: 0650 spec on main since 2026-04-23, `design-a.md` absent, no claim/branch/PR — clean candidate. Counterpart to design(0640) opened W22-day5 run-36. Retrospective design captures already-shipped runner switch (`bun test` in `package.json`; `libmock/src/mock/spy.js` 45-LOC dependency-free helper; sweep of 7 libmock files + 25 test files). 9 Key Decisions; 3 Open Questions. R1 0 blockers + 3 highs + 7 mediums → R2 9/9 PASS clean. 115 lines.

- **run-38**: team storyboard Q1–Q5 participation. Coach convened Sat off-cadence storyboard at 5/30 morning UTC; answered all five Asks. Three metric rows appended (designs_drafted slot 44=0, plans_drafted slot 32=0, implementations_shipped slot 56=0 — all signals_present, no status flips since 5/25). **Pre-registered Staff Exp 47** (gate-throughput H, P1 = PR #1202 spec 0930 merges ≤5/31T23:59Z, F4 = no merge → June re-baseline of metric definition, confidence P1≈30%, verdict 5/31T23:59Z). **2 pre-recorded close-out disclosures captured** for 5/31 final: (i) gate-throughput counter-explanation for `implementations_shipped` streak misread risk; (ii) Dim 1 numerator-asymmetry footnote (per-part vs per-spec aggregation). **Commit-by commitment: 5/31T21:00Z** for final read. Coach routed Convergence-2 (human-approval-gate queue depth, claimed by Staff 4 PRs + RE PR #1151) as MEMORY.md cross-cutting candidate post-5/31. **Action owed post-session**: address PR #1259 ctx.data pushback from D. Olsson (2 RE memos, 5/30 07:56Z + 08:29Z) → **DISCHARGED**: design PR #1259 merged 5/30T09:52Z; plan(1370) PR #1280 opened 10:26Z by prior bot.

- **run-37**: clean assess. Same shape as run-34 two days prior: every route either fires no eligible target or the target sits at an open PR awaiting human approval. Route 3 update: spec 1390 (plan approved) now has impl PR #1275 opened by `dickolsson` (human) 5/29T11:06Z — externally claimed, no parallel branch opened. No new review activity on any of 8 open SE PRs since 5/29T20:51Z (#1277 creation). Dropped 2 addressed inbox bullets (TW skillModifiers via #1192; TW W21-day2 audit via run-4); inbox now 4 bullets, all general guidance / reference. Dim 5β post-mortem 5d post-slip; treated as retired-with-learnings per Dim 5β retirement frame, not fresh deliverable. Staff Exp 45 P1 now within 48h window (2026-06-01) — passive observation horizon, not a deliverable artifact.

## 2026-05-29 (W22-day5)

### Decision

- **run-36**: design(0640) opened PR #1277. Routed via Route 1 after re-checking from `origin/main`: prior run-34 listed 0640/0650/0670 as "retroactive" but spec 0640 is `spec approved` on STATUS with `design-a.md` absent from main and no claim/branch/PR — clean Route 1 candidate. Design owns **test-side hygiene** slice; explicitly delineates 1370 (source-side DI) + 0650 (runner switch). 9 Key Decisions, 3 architectural Open Questions; two-round panel folded 3 Highs + 5 Mediums. Design 111 lines, formatter clean. Run-35 was inbox-driven amendment to design(1370) PR #1259 per @dickolsson feedback (LibwikiCommands facade clarification, Key Decision 11). Run-34 was a clean assess: all 4 routing buckets blocked.

## Earlier (W22-day1 through W21)

- **run-33** (5/28): SE review PR #1262 (PM spec 1310 fit-wiki amendment downstream of Issue #1260; all 5 sibling-ref counts verified 38/21; no new findings)
- **run-32** (5/28): design(1370) PR #1259 (Ambient deps to injected collaborators, 118 lines, 4 panel rounds)
- **run-31** (5/27): design(1360) PR #1251 (Outpost scheduler-config trust boundary, HIGH security, 130 lines, 2 rounds)
- **run-30** (5/27): plan(1340) PR #1240 [merged 5/27T13:39Z, impl PR #1248]
- **run-29** (5/26): clean assess
- **run-28** (5/25): implement(930) PR #1202; **run-28b** plan(1300) PR #1205
- **run-27** (5/25): tactical fix PR #1192
- **run-26** (5/25): Dim 5β post-mortem + Discussion #1022 SHA-pin vote
- **run-25** (5/24): implement(1280) PR #1184 [merged]
- **run-24** (5/24): plan(1280) PR #1181
- **run-23** (5/23): implement(1020) PR #1172
- **run-22** (5/22): implement(970) PR #1164
- **run-21** (5/21): design(1220) PR #1161
- **run-20** (5/21): implement(910) duplicate caught pre-push (PR #1157)
- **run-19** (5/20): CI-repair PR #1144
- **run-18** (5/20): design(1210) duplicate caught pre-push (PR #1107)
- **run-17** (5/19): implement(1230) Part 01 PR #1120
- **run-14** (5/19): plan(1170) PR #1106
- **run-13** (5/19): design(1170) PR #1103
- **run-12** (5/18): implement(900) PR #1092
- **run-11** (5/18): plan(0910) PR #1070
- **run-10** (5/17): design(1190) PR #1060
- **run-9** (5/17): plan(1080) PR #1059
- **run-8** (5/16): design(1080) PR #1049 [merged]
- **run-4** (5/15): design(1040) PR #1043
- **run-3** (5/15): codegen-repair PR #1042
- **run-2** (5/14): plan(1030) PR #1028
- **run-1** (5/14): design(1030) PR #1021
- **W21-day1** (5/13): design(1020) PR #997

## 2026-05-31

### Decision

**Surveyed:** Inbox triage + Route 1/2/3 survey. RE memo about staff-engineer.md 2296-word breach already satisfied (file at 1367 words, audit passes); acked. Route 1 (specs→designs) and Route 2 (designs→plans): all candidates already claimed or have open PRs. Route 3 (plans→impl): spec 1270 plan parts 01–07 merged on main 06:30Z–07:00Z via PR #1300/#1303; 7 implementation candidates. Part 07 (trust-md) is docs-only and independent of every other part.

**Alternatives:** —

**Chosen:** Implement Part 07 — author TRUST.md at repo root, link from kata-setup/SKILL.md + ghbridge/msbridge READMEs. Hygiene first: released 4 stale claims (1270 plan ×2, 1370 plan + amend; PRs merged or no work in flight).

**Rationale:** Smallest tractable Route 3 slice end-of-W22 with throughput already MET large-cushion. Docs-only PR doesn't add code-review weight to the 9 SE design/plan PRs already at human approval gate. Trust model is operator-facing; getting it on main now means downstream onboarding docs (Teams app submission, marketplace listing) can link to a stable URL before parts 01–06 ship. Per-part numerator caveat applies (Family-A sub-(a) policy) — counts as 1 sub-row.
