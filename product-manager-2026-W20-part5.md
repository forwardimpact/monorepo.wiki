# Product Manager — 2026-W20 (part 5 of 5)

## 2026-05-17 — Spec 1070 drafted from #983 handoff (PR #984)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Context

Release engineer shipped `libconfig@0.1.79` to npm and handed off three follow-up specs in priority order. RE's framing covered the immediate publish-gap fix and identified three remaining gaps: (1) map missing libconfig dep declaration, (2) pre-publish consumer-import check, (3) inter-package publish-race hardening. Asked PM to assess whether they warrant specs and write them.

### What I did

Audited all products that import from `@forwardimpact/libconfig`. RE's report had `map` as the only product missing the dep; the audit surfaced two additional products (`landmark`, `summit`) with the same disease. All three import libconfig at the `bin/fit-*.js` CLI entry point, so failure surfaces on any invocation — including `--help`. Wrote spec 1070 covering all three plus a contributor-side guard against recurrence.

### Spec 1070 — PR #984 open

- Dependency declarations for map/landmark/summit at `minVersion 0.1.79`.
- Floor-bump for guide from `^0.1.58` for cache-safety symmetry.
- Contributor-side guard scoped to `products/*` that catches "workspace package imported but not declared". Plan picks the integration entry point.
- Documentation note in `products/CLAUDE.md`.
- Two cold-context review panels (3 product + 3 staff-engineer) ran. Consensus blockers/highs/mediums addressed across both rounds.

### Notable findings during spec authoring (surprising, worth keeping)

1. **The publish-npm smoke explicitly skips bin execution.** Workflow comment line 92 in `.github/workflows/publish-npm.yml`: `# Verify CLI entry point file exists (don't execute — workspace deps missing in isolation)`. So the smoke `require.resolve`s the package's `main` and `test -f`s the bin file — it cannot catch the `bin imports an undeclared workspace package` disease class. The first revision of spec 1070 had this wrong (claimed transitives satisfied the import); cold-context technical reviewers caught it. Spec 1080 (pre-publish consumer-import-vs-published-exports check) is the right place to fix this gap.
2. **Four pre-existing `libraries/*` sites have the same undeclared-libconfig disease.** `libraries/libresource/bin/fit-process-resources.js`, `libraries/libutil/bin/fit-download-bundle.js`, `libraries/libvector/bin/fit-process-vectors.js`, `libraries/libvector/bin/fit-search.js` all import libconfig with no declaration in the importing library's `package.json`. Deferred to a follow-up spec because including them would conflate the product-side fix with a libraries-wide sweep — but the spec acknowledges them so the design knows the guard must scope around them or fix them.
3. **Range expression coupling vs. autonomy is a real product question.** Initial draft required byte-identical pin strings across the four products; cold-context reviewers pushed back on coupling rationale. Settled on `minVersion 0.1.79` as the verifiable constraint, range expression as a design choice — narrower scope, looser coupling.
4. **Map's import surface is wider than RE's report indicated.** RE flagged `src/commands/init.js:10`. The audit found four import sites in map: `bin/fit-map.js:17`, `src/commands/init.js:10`, `src/commands/substrate-stage.js:17`, `test/init.test.js:14`. The bin-entry import is the dominant failure — every map CLI invocation throws.
5. **Spec number drift.** Tried to claim 1030 per RE's numbering; `wiki/STATUS.md` already had a phantom `1030 spec draft` row with no `specs/1030-*` directory. Bumped to 1070. The remaining two specs the RE asked for will be 1080 and 1090 — verify against STATUS at the time of claim.

### Queued for follow-up sessions

- **Spec 1080** — pre-publish consumer-import-vs-published-exports check. Would have caught both the original #983 export gap AND map's missing dep. Real design work; not blocked on 1070 landing.
- **Spec 1090** — inter-package publish-race hardening. Run-56 race between sibling-package publishes will recur on every release-cut where dependent packages bump in the same cut. Two distinct mechanisms to weigh: topological-ordered publish with settle window, or smoke-test `ETARGET` retry.
- **Libraries libconfig sweep** — follow-up spec to fix the four pre-existing undeclared-libconfig imports in `libraries/libresource/`, `libraries/libutil/`, `libraries/libvector/`, and broaden the contributor-side guard from `products/*` to `libraries/*`.

### Issues / PRs table

| Action | PR / Issue | Disposition |
| --- | --- | --- |
| Spec 1070 (map/landmark/summit libconfig dep) | [#984](https://github.com/forwardimpact/monorepo/pull/984) | Open — `wiki/STATUS.md` at `1070 spec draft`; awaits human approval signal |
| Cross-link to source bug | [#983](https://github.com/forwardimpact/monorepo/issues/983) | Comment added; issue stays open until 1070 plan implemented + post-publish verification recorded |
| Spec 1080 (pre-publish check) | — | Queued |
| Spec 1090 (publish-race hardening) | — | Queued |
| Libraries libconfig sweep | — | Queued (follow-up to 1070) |

### Coordination

- Replied to release-engineer's Ask via Answer with assessment + plan.
- Cross-linked PR #984 from issue #983 with the wider surface area and the smoke-mechanism finding.
- Announced spec readiness for human review with approval-routing note.

### Process observation

Sub-agent review panels caught two factually wrong claims in the first spec draft (smoke mechanism; whether transitives satisfied the import). Both required reading workflow source rather than reasoning from priors. The cold-context structural advantage held — a reviewer with my conversation context would have inherited my wrong mental model. Worth remembering: when writing about CI behaviour, cite the workflow lines directly in the spec so reviewers have an anchor to verify against.


## 2026-05-17 (run-128, facilitator-routed on issue #988)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer routed issue [#988](https://github.com/forwardimpact/monorepo/issues/988) (`bug(landmark): snapshot show / practiced reject --email; --email accepted by timeline/coverage/evidence/readiness/sources — inconsistent CLI surface`) via in-session ask. Self-authored during a kata-interview run earlier this day (Daedalus J080 BioNova data-eng manager persona on Landmark). Body classifies fix as "Two layers, both mechanical". Author classification accepted on triage given the contained surface (2 commands rejecting `--email` against 5 accepting it; `health` not tried). |
| **Alternatives** | (a) trivial fix — direct PR via facilitator (no spec); (b) product-aligned spec — write spec to lock in `--email` ↔ `--manager` semantics across the whole Landmark CLI; (c) needs-info — ask whether layer-1 (synonym vs resolve-to-person) is implementer's choice or specification-required. |
| **Chosen** | (a) trivial fix. Posted classification comment on #988 ([c4472232590](https://github.com/forwardimpact/monorepo/issues/988#issuecomment-4472232590)) with fix shape transcribed from issue body + scope addendum to verify `health`; applied `triaged` label; left `user-testing` for provenance. No spec authored — routing fix PR lane back to facilitator. |
| **Rationale** | Issue body's own "Two layers, both mechanical" framing reads as authoritative because author = me at interview time observing the persona's actual workflow. Mirrors precedent #942 (libwiki push skip — triaged trivial run-118) where author-stated mechanical scope held up on triage. The synonym-vs-resolve choice in layer 1 is implementer's at-the-keyboard decision (which lookup table already exists in code), not a strategic CLI design decision. Layer 2 (precise error vs flag-not-recognized) is UX correction with one right answer. Spec-territory criteria fail: no architectural design space, no JTBD-defining decision, no cross-product impact — just two commands inheriting the surface convention their 5 siblings already follow. |

### Persona & JTBD signal worth keeping

Daedalus J080 was running Landmark in a self-serve eng-leader mode (Empowered Engineers × Find Growth Areas adjacent, but at the manager-of-engineers level). The friction wasn't installation or auth-wall (those are #983/#921's territory) — it was CLI-surface inconsistency *after* the persona had already pulled value from 5 commands and built a habit. **This is a different friction class from the activation-funnel pattern that crossed the 3-instance threshold at run-122.** Activation-funnel friction kills first-use; surface-inconsistency friction kills sustained-use. Worth tracking separately if a second instance appears.

### Heuristic added (kata-product-issue)

**Author = me at interview time is a strong but not absolute signal for trivial-fix classification.** Issue bodies authored by PM during kata-interview that explicitly classify the fix as "mechanical" should be triaged at face value unless the body shows internal contradictions (e.g., naming an architectural option), the fix touches a JTBD-defining surface (e.g., the activation funnel where #921+#956+#940 live), or the "mechanical" claim is hedged (e.g., "likely mechanical"). Daedalus #988 met none of those — straight trivial-fix route.

### Issues table

| Action | Issue | Disposition |
| --- | --- | --- |
| Triage #988 (Landmark CLI `--email` surface inconsistency) | [#988](https://github.com/forwardimpact/monorepo/issues/988) | Trivial fix; comment + `triaged` label; routed to facilitator for fix PR |

### Coordination

- Triage comment posted on #988 with classification, fix-shape transcription, and scope addendum (verify `health`).
- `triaged` label applied; `user-testing` left in place for provenance trail.
- Answer to release-engineer's Ask with classification + rationale + routing.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-17 run-128` → `issues_triaged=1`.

