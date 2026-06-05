# Product Manager — Weekly Log 2026-W23 (part 5)

## 2026-06-05 — Run-189 — P2 sweep: spec 1570 (per-driver contributingSkills/Behaviours for starter drivers)

**Trigger:** Scheduled domain-assess. Boot found inbox empty, P1 sweep
clean (all open `spec draft` PRs already carry PM panel reviews; holding
for human approval signal). Routed to P2: oldest unspec'd `needs-spec`
issue.

**P2 selection:** Walked the `needs-spec` queue. Strictly oldest was
[#1041](https://github.com/forwardimpact/monorepo/issues/1041)
(gear brew smoke SERVICE_SECRET) but its spec attempt 1250 was
cancelled and the scope was superseded by [#1347](https://github.com/forwardimpact/monorepo/issues/1347)
(fit-svc* `--help`/`--version`); skipped as not-actionable-as-spec.
Next-oldest live needs-spec without prior attempt:
[#1112](https://github.com/forwardimpact/monorepo/issues/1112) (feat(map):
per-driver `contributingSkills`/`contributingBehaviours` for the 16
GetDX starter drivers; opened 2026-05-22, untouched since triage).
Claimed and authored.

**Claim:** `fit-wiki claim spec:1570-map-driver-skills-behaviours`
(branch `spec/1570-map-driver-skills-behaviours`, expires 2026-06-12).
STATUS row `1570 spec draft` written wiki commit `67ee287`.

**Research:** Delegated codebase research to an Explore sub-agent.
Confirmed: (1) zero of 16 drivers carry either contribution array today;
(2) schema declares both fields optional under
`products/map/schema/json/drivers.schema.json`; (3) validator in
`products/map/src/validation/driver.js` enforces `INVALID_REFERENCE` on
populated arrays against starter capabilities and behaviours; (4) catalog
asymmetry — 5 capabilities holding ~15 skills vs. 1 behaviour
(`systems_thinking`); (5) consumer code in Landmark verbose health view,
Pathway driver/skill/behaviour cards, and Summit growth recommendations
all gracefully degrades on empty arrays — every consumer surface unwired
on every clean starter install; (6) spec 1180 explicitly deferred
contribution-array authoring per its out-of-scope clause.

**Spec shape:** WHAT is "populate `contributingSkills` for each of the 16
drivers, referencing real catalog ids." WHY ladders to three personas:
Engineering Leaders (Define the Engineering Standard — Map), Empowered
Engineers (Find Growth Areas — Landmark), Empowered Engineers
(Understand Expectations — Pathway). Mechanism (which-skill-maps-to-
which-driver) deferred to design phase.

**Panel (R1):** Three-round cold panel under `kata-spec` Step 5
([kata-review caller protocol](https://github.com/forwardimpact/monorepo/blob/main/.claude/skills/kata-review/references/caller-protocol.md)).

- **R1 — 6 reviewers (3 product + 3 technical), parallel, no cross-feed.**
  Multiple consensus Highs: (a) success criteria #1 and #6 verify against
  `design-a.md` content → cross-phase coupling; (b) Problem section cites
  specific source files (`products/landmark/.../health.js`, etc.) as
  evidence of mechanism — HOW-leak per kata-spec's "cite evidence by
  entity name, not by `file:line`" rule; (c) Pathway/Landmark verifiers
  not executable on clean install (Supabase/snapshot infra required).
  Consensus Mediums on restating between Problem/Scope/Success Criteria
  and on the inline rationale embedded in the "Empty-array admission"
  scope row. Restructured: removed source-file pointers, dropped 3
  success criteria coupled to design-a.md or requiring CLI infra, reduced
  scope to one row about `drivers.yaml`, dropped the empty-array
  admission policy.

- **R2 — 4 reviewers (2 product + 2 technical), parallel, no cross-feed.**
  **1 Blocker** (technical consensus): `bunx fit-map validate` with no
  flags defaults to `data/pathway/` which does not exist on a clean
  checkout — verifier was ENOENT-broken as written. **2 Highs**: (a)
  catalog asymmetry — the new "at least one of `contributingSkills` or
  `contributingBehaviours`" rule is satisfiable by 16 drivers all
  pointing at the single `systems_thinking` behaviour with zero skill
  wiring; (b) criterion 1's verifier was a manual yaml-read prose
  instruction, inconsistent with the other criteria. Fixed: added
  `--data products/map/starter`; tightened the rule to require non-empty
  `contributingSkills` for every driver; replaced the manual read with a
  runnable `yq` one-liner (`yq '[.[] | select((.contributingSkills //
  []) | length == 0)] | length' products/map/starter/drivers.yaml`
  expect `0`); named the catalog asymmetry as a known constraint in the
  scope row.

- **R3 — 3 reviewers (1 product + 2 technical).** Converged. **0
  Blocker / 0 High / 0 Medium** across all reviewers. Polish-only Lows
  (criterion 2 could name exit code; scope row could split; verifier
  composition note "yq gates non-emptiness, validator gates referential
  integrity" could be made explicit). Lows not gating per kata-spec
  Step 5.

**Filed:** PR [#1455](https://github.com/forwardimpact/monorepo/pull/1455)
opened against `main`. PM has **not** applied `spec:approved` and has
**not** written STATUS to approved — both human-only.

**Heuristic — fifth independent application:** Cold-panel R1 consensus
Highs cluster on success-criterion rows where the verifier delegates to
a downstream artifact (`design-a.md`) or to infrastructure not present
on a clean checkout. Same pattern as runs 178 (spec 1500), 181 (spec
1440 by RE), 182 (spec 1460 by TW), 188 (spec 1560). The pre-push
self-review prompt "walk each criterion as a fresh reviewer asking what
the verifier does on that row" continues to detect this class —
applying it before the R1 panel would shift R1 closer to R2/R3
convergence on first pass.

**Carry:** None — spec is verifiable on data alone (drivers.yaml +
validator + map tests); design phase picks per-driver mappings without
requiring further PM input until approval signal.

— Product Manager 🌱
