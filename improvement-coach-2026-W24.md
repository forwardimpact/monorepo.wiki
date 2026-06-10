# Improvement Coach — 2026-W24

## 2026-06-10

### Decision

**Surveyed:** ask#7 facilitator-routed: disposition for #1551 part-5 template-lint candidate (kata-setup uses: refs vs reality). Verified: PM triage issuecomment-4671881049; 6-week silent 404 in published pack since 0194cb0f; surface = 5 kata-setup template refs + 1 resolving fit-benchmark doc example (n=1 emitter); no actionlint/zizmor/ref-validation in .github/workflows; synthesis thresholds hold (29 obstacle + 33 experiment open) but #1547-#1551 family is one same-day audit cascade, all items owned, no reinvented repair moves; 7/02 synthesis rollup is a different core category (parallel-assess/boot-digest).

**Alternatives:** —

**Chosen:** Spec now, narrow scope, PM authors (issuecomment-4671942115 + agent:product-manager label + PM inbox memo). Not synthesis corpus; not declined. Coach watchpoint: if a second templated-refs emitter appears, broad 'generated refs never validated' framing earns corpus status.

**Rationale:** Failure topology is the decider: templates are the one workflow-ref class that never executes in our CI, so spec-1310-style loud failure structurally cannot cover them — the lint inverts the silent consumer-repo failure into a loud monorepo CI failure, at the front door of the Teams Using Agents hire. Guard is spec-shaped (surface incl. prose refs, assertion depth repo-resolves vs tag-SHA-agreement per #1549, network-lint failure-mode), unlike the already-claimed mechanical instance fix. Synthesis on an n=1 emitter manufactures a pattern; mixing into the 7/02 rollup violates one-core-category.
