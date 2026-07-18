# devex-engineer — 2026-W29

## 2026-07-18 — DevEx audit: inconsistency × libharness

**Area selected:** `inconsistency` (consistency, symmetry, parallelism between
concepts, variable names, files, file names). User-directed area + scope. First
devex-engineer run, so coverage map created this pass.

**Method:** four parallel deep-read passes (trace / orchestration / benchmark /
commands+bin+events), every src/ + bin/ file read in full, not grepped.
Highest-value findings re-verified by hand at the cited lines.

**Findings: ~30. Disposition — structural (spec) dominates; a few mechanical.**

### Structural — public-API renames / architecture (route to spec/, semver-aware)

- **Role prompt-constant naming break.** Lead prompts: `SUPERVISOR_` /
  `FACILITATOR_` / `JUDGE_` (role noun) but `DISCUSS_` (bare verb, not
  `DISCUSSER_`) — supervisor.js:38, facilitator.js:29, judge.js:33,
  discusser.js:44. Participant prompts: `FACILITATED_AGENT_` /
  `DISCUSS_AGENT_` qualified, but supervisor's is the unqualified
  `AGENT_SYSTEM_PROMPT` (supervisor.js:48) exported bare at index.js:24.
- **Agent-prompt co-location asymmetry.** `DISCUSS_AGENT_SYSTEM_PROMPT` lives in
  discuss-tools.js:34, not discusser.js; the other two sit beside their role
  class. README module map (line 174) claims discusser.js holds its system
  prompt — stale.
- **Tool-server factory naming — three schemes for one lead/participant pair.**
  `createSupervisorToolServer`/`createSupervisedAgentToolServer`,
  `createFacilitatorToolServer`/`createFacilitatedAgentToolServer`
  (orchestration-toolkit.js:399-450) vs `createDiscussLeadToolServer`/
  `createDiscussAgentToolServer` (discuss-tools.js:64,110). "Lead" appears only
  in discuss; participle-vs-plain suffix diverges.
- **`NpmInstaller` runs Bun.** class (npm-installer.js:13), `createNpmInstaller`
  (:75), `installNpm` (:85), error strings (:45,:69) all say npm; `#runBunInstall`
  (:54) spawns `bun install` (:55). Docstring (:2) admits it. Sibling
  `ApmInstaller` is honest. Rename to Bun* (or method to `#runNpmInstall`).
- **Installer signature asymmetry.** `installNpm(family, stagingDir, runtime)`
  vs `installApm(family, outputDir, runtime, options={})` — 2nd positional named
  `stagingDir`/`outputDir` for the "where to install" concept; arity differs.
  npm-installer.js:85, apm-installer.js:205. Producer/consumer split is real but
  the shared "Installer" framing implies symmetry the signatures don't hold.
- **`parseRunOptions` name collision.** Exported from commands/run.js:32
  `(values, runtime)` AND commands/benchmark-run.js:94 `(values, env={})` — same
  name, different contract. Rename the benchmark one `parseBenchmarkRunOptions`.
- **CLI "lead" vs code "supervisor".** `--lead-model` flag help says "lead role"
  (benchmark-definition.js:54) but internals are `supervisorModel`/
  `supervisorTracePath` and the report prints `Supervisor:` (report.js:224).
- **Discusser composes `OrchestrationLoop`; Supervisor/Facilitator inherit it.**
  discusser.js:85 (plain class, `this.loop`) vs supervisor.js:59 / facilitator.js:54
  (`extends OrchestrationLoop`). Two structural patterns for three parallel modes.
- **Trace `source` field overloaded.** Envelope participant ("agent"/"supervisor")
  in trace-collector/cost, but file basename injected in trace-multi.js:27,30 and
  trace-render. A turn record can carry both meanings under one key. `stripSource`
  comment (trace-render.js:205) wrongly says "orchestrator-injected".
- **Missing-flag defect (latent bug).** `discuss` reads `values["max-lead-turns"]`
  (discuss.js:52) but `LEAD_OPTIONS` (fit-harness.js:19-28) never declares it — no
  user can set it; pins to 200. Fix branch (behavior change).
- **`--file` / `--output` / `--trace-file` for one concept.** Read source is
  `--file` on trace verbs but `--trace-file` on callback (fit-harness.js:278);
  write is `--output`. Standardize read side on `--file`.
- **`TASK_TEMPLATE_*` naming not parallel.** events/github.js:23-57 mixes
  `<SUBJECT>_<ACTION-verbatim>` (ISSUE_OPENED) with semantic rename (PR_MERGED for
  closed), dropped subject (REVIEW_SUBMITTED), and `<EVENT>_ON_<TARGET>`
  (ISSUE_COMMENT_ON_PR). Pick one basis.
- **`by-discussion` double-declares `trace-dir`** as positional arg
  (fit-trace.js:310) and option (:316), reconciled at by-discussion.js:88.

### Mechanical — behavior-neutral (fix/ branch)

- **Duplicate free-port allocator.** `allocatePort` (benchmark-invariants.js:57-73)
  byte-identical to `probeFreePort` (workdir.js:271-287), same error string.
  Export one, import it.
- **`orchestrator-helpers.js` stem** (holds only `formatMessages`) vs the
  `orchestration-` stem on loop/toolkit. Internal file → safe rename to
  `orchestration-helpers.js` (or fold into the toolkit).
- **`createLogger("eval")`** (fit-harness.js:380) vs "trace"/"benchmark" matching
  their bins — align to "harness" or document the shared channel.
- **Stale `stripSource` comment**, JSDoc gaps (BenchmarkRunner ctor omits
  `task`/`skillsFrom`; installApm seam doc one arg short), envelope-var naming
  (`event`/`parsed`/`envelope`), `isEnvelope` predicate written three ways.

### Observations (no action / needs a design call)

- `TranscriptRecorder`/`OrchestrationLoop`/`ReplyEmitter`/`InboxPoller` break the
  `Class + createClass` + index-export convention every peer follows.
- Renderer signature split `(records, opts)` vs `(result)` in trace-render.js;
  `emit` passes an unused `signatures` opt.
- `main()`+catch duplicated verbatim across the three libcli bins → a `libcli
  runMain` helper would collapse them.
- `fit-selfedit` bin is the odd one out (hand-rolled parseArgs) — intentional
  for a security micro-utility.
- Two `judge.js` (core session vs benchmark adapter) — clean layering, only the
  shared basename invites confusion.
- Private-field style split (`#field` in reply-emitter/inbox-poller vs public
  `this.` elsewhere); `answer` vs `reply` terminology; `costUSD` vs `costUsd`.

**Coordination candidate:** the role-symmetry naming question ("should
supervise/facilitate/discuss/judge share one lead/participant naming idiom
across constants, factories, and tool servers?") is a cross-cutting decision
that should land as a Discussion before any breaking-rename spec. Recommended,
not yet posted.

**Deferred:** all structural items → specs; mechanical cleanups → one fix/
branch. No PR opened this pass (area-rotation writes wiki only). See
devex-engineer.md § Open Debt.
