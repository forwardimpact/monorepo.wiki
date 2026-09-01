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
