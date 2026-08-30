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

### Actions taken

Spec+design 2310 reworked per user scope change (tiers at vault root, 0-Draft tier 0, Knowledge/ and Drafts/ removed). Second 12-reviewer panel batch clean after fixes: consensus High = rg gates blind to hidden .claude tree (--hidden added, 6 vs 292 matches verified) + Drafts state ledgers homeless (moved to cache); consensus M = Write tier: in every SKILL.md, validate no-path contract, rank-uniqueness criterion, tier audiences, one-home dedupe, STE style. Pushed head on claude/outpost-tiered-knowledge-fk27tj.

### Closed

Run closed 2026-08-28.

## 2026-08-28

### Decision

**Surveyed:** ship-it invoked by user on claude/outpost-tiered-knowledge-fk27tj (spec 2310 lockstep pair)

**Alternatives:** —

**Chosen:** wrote 2310 design approved to STATUS (human signal = ship-it), opened PR #2038, waited for CI, squash-merged to main at 6afc935

**Rationale:** ship-it makes the invoker the approver; lockstep design approval subsumes the spec row

### Actions taken

PR #2038 design(2310) squash-merged to main (6afc935); all checks green on head 032c76e; remote branch auto-deleted; PR subscription and fallback check-in removed. Spec 2310 phase is now design approved on main; next phase is kata-plan.

### Closed

Run closed 2026-08-28.

## Run: kata-plan 2310 (2026-08-29)

**Specs planned:** 2310 (Outpost tiered knowledge) — design approved → plan
approved. Plan PR [#2042](https://github.com/forwardimpact/monorepo/pull/2042)
opened: plan-a.md + parts 01–07 (validator module, CLI/lifecycle, canonical
templates, agents + 28 skills in two parallel parts, docs, convergence
fixture + gates).

**Plan decisions (context for the implementer):**

- Ledgers deliberately deviate from the design's "cache state directory"
  phrase: `~/.cache/fit/outpost/state/` is a daemon-owned trust root with a
  template-settings Edit deny, so the ledgers land in the allow-listed
  `~/.cache/fit/outpost/drafts/` sibling.
- Names fixed: `registry.yaml` + `validation-baseline.json` at the KB root,
  `src/kb-validator.js`, `<N>-<Label>/CHANGELOG.md` per shared tier.
- Three files sit exactly at jidoka caps: templates/CLAUDE.md (768 words),
  anarlog-process and req-track SKILL.md (192 lines); the plan budgets
  trims per part.
- Part 02 wires a golden runner: `test/golden/fit-outpost/` was dead
  (help.stdout stale at 3.3.4, nothing executes it); pin versions via
  `LIBCLI_PACKAGE_VERSION`, not the nonexistent `OUTPOST_VERSION`.
- Known limit flagged for PM: npm `os: ["darwin"]` blocks recipient-side
  `npx fit-outpost validate` off macOS.

**Panel:** 3+3 at fda4d6406. Environment lesson: the worktree base predated
the #2039/#2041 spec-design refinements, so four reviewers graded a stale
16-criteria spec and reported the metadata standard as fabricated; rebase
onto origin/main c2c463b60 dissolved those findings. Genuine findings
addressed over f14be4c04 + ffb2d2920; scoped 1+1 re-read at ffb2d2920 clean
of blockers, remaining findings folded at b9babdd64 (head). Two dismissals
with rationale recorded in the PR body.

**STATUS:** 2310 → plan approved (staff self-approval per kata-plan after
clean panel).

### Closed

Run closed 2026-08-30.
