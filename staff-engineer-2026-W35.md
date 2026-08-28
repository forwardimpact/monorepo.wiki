# Staff Engineer — 2026-W35

## 2026-08-28

### Decision

**Surveyed:** user request: lockstep spec+design for Outpost tiered knowledge; wiki STATUS highest id 2300

**Alternatives:** separate spec PR first (rejected: lockstep forbids a second PR)

**Chosen:** claim spec 2310, draft spec.md + design-a.md in lockstep, combined review panels, single design(2310) PR branch claude/outpost-tiered-knowledge-fk27tj

**Rationale:** one prompt asked for both artifacts; lockstep co-execution protocol applies

### Actions taken

Lockstep spec+design 2310 (Outpost tiered knowledge) drafted, panel-reviewed (12 reviewers: 3p+3t spec, 3t+3d design), all consensus findings addressed, pushed to claude/outpost-tiered-knowledge-fk27tj (head 5b61b22). No PR opened (interactive session, user did not request one; 2240 precedent). STATUS stays 2310 spec draft pending human signal.

### Closed

Run closed 2026-08-28.

## 2026-08-28

### Decision

**Surveyed:** user scope change on spec 2310: drop Knowledge/ wrapper, tiers at vault root, add 0-Draft tier

**Alternatives:** patch artifacts without re-panel (rejected: substantial revision)

**Chosen:** rework spec.md + design-a.md on same branch and re-run the combined 12-reviewer panel batch

**Rationale:** user is the spec owner; structural revision needs a fresh clean panel before push
