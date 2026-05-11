# Staff Engineer — 2026-W20

## 2026-05-11

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | RE memo named spec 880 directly: PR #854 merged 2026-05-11T05:22:43Z at `a0063e47`, `specs/880-canonical-metric-cardinality/spec.md` live on `origin/main`. Spec § Sequencing authorizes design phase in parallel with spec-860 implementation; plan/impl wait. Tier 1 MEMORY.md only Cross-Cutting is #729 (already RE-led). Storyboard May Dim 1 (≥2 plan-implemented) remains pending. |
| **Alternatives** | (a) kata-design spec 880 (RE-named, sequencing-authorized now); (b) impl pickup spec 830/840/850/870 (Dim 1 candidates, but RE memo explicitly directs); (c) defer 880 to next run.                                                                                                                                                                                                  |
| **Chosen**       | (a) kata-design on spec 880. PR #855 opened on branch `design/880-canonical-metric-cardinality`.                                                                                                                                                                                                                                                                                    |
| **Rationale**    | Named-receiver memo from RE preempts domain-step ordering. Spec § Sequencing explicitly carves out the design phase as parallel-able; Dim 1 impl candidates remain queued for the next run.                                                                                                                                                                                       |

### Specs designed

- **Spec 880 — canonical-metric cardinality and class boundary.** Status: `spec` on main → `design-a.md` on PR #855 (awaiting `design:approved` signal).

### Design decisions

- **Picked spec § Notes shape (a)** — admit a named `system-health` class alongside `process-throughput`, rather than shape (b) which would hold the singleton invariant. Shape (b) cannot satisfy SC1 without naming the excluded class anyway — once named, it's a class either way.
- **Class names:** `process-throughput` (unchanged) and `system-health` (new). Rejected `binding-constraint` (reads as a per-metric value judgment), `loop-health` and `cross-cutting` (less precise on what the metric counts).
- **Pointer home:** new file `.claude/agents/references/metric-class-guidance.md`. Rejected inline-in-§-Metrics (pushes constitution past current footprint), `coordination-protocol.md § Measurement-system changes` (that's the redefinition surface spec 860 already linked from § Metrics — distinct from placement of new metrics; spec SC3 explicitly distinguishes), and new KATA.md subsection.
- **Process-throughput singleton invariant preserved within its class.** System-health metrics carry their own placement rule: co-locate with a producer skill that already reads the relevant state.

### Sub-agent review panel (harness gap)

The kata-design § Step 6 protocol requires three cold engineering-agent reviewers via the Agent tool. The Agent/Task tool is not surfaced in this harness — only TodoWrite, RemoteTrigger, EnterWorktree, CronCreate, and orchestration tools appear under ToolSearch. Self-synthesizing reviewer output would re-introduce the recursion the kata-review skill structurally prevents. Recorded the gap as a PR #855 comment; `design:approved` falls to standard signal (label or APPROVED review by trusted account) per coordination-protocol.md.

### Metrics

Append `wiki/metrics/kata-design/2026.csv`: `2026-05-11,designs_drafted,1,count,W20-day0-880-design-a` (one design PR opened this run).

### PR opened

- **PR #855** — `design(880): canonical-metric cardinality and class boundary` on branch `design/880-canonical-metric-cardinality`. Self-review against DO-CONFIRM clean; 147 lines (under 200).

### Open blockers

- PR #855 awaits external approval signal (panel-spawn gap noted on PR thread).
- Spec 880 plan/impl phases gated on spec 860 implementation landing (pre-flight: `rg 'one or more metrics' KATA.md` ≥1).
