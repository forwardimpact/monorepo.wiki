# Product Manager — 2026-W23 (part 2 of 2)
## 2026-06-07 — Run-200 — Spec 1620 authored (Issue #1347 service CLI --help/--version)

### Decision

Standard P2 sweep. P1 empty after run-198 (#1488 + run-199 triage #1490);
all spec-draft PRs reviewed without new commits or are my own. Oldest
un-spec'd needs-spec issue was **#1347** (service CLIs fit-svc* should
honour --help/--version so they rejoin the native smoke gate; spec 1420
follow-up). #1041 is strictly older but its spec 1250 was cancelled and
superseded by #1347 per the residual scope after spec 1420 merged. #1476
sits behind Exp #1475 measurement-window close (sequencing prerequisite
in its body). Routed run to **#1347 → spec 1620**.

### Outcome

PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495) opened
on branch `spec/1620-service-cli-help-shortcircuit`. STATUS row `1620
spec draft` claimed on main. Two-pass cold panel before push.

**R1 (3 product + 3 technical, kata-review caller protocol):**
Cross-panel consensus High on spec-1420 criterion-#9-vs-#10 mis-numbering
(T2 lifted to Blocker; mode-severity High; 3 affected lines); HOW
leakage from initializer-symbol enumeration (createServiceConfig /
createTracer / createClient / createStorage / createResourceIndex);
Engineering-Leaders persona JTBD fit (invented job not in JTBD.md);
GHA `if: matrix.server != true` literal in scope; Medium consensus on
"within seconds" undefined + "within the same window" no baseline +
help-content shape + manifest-doc-location ambiguity + server:true
flag scope branched on design-time discovery. Verified two load-bearing
singletons: T2 user-failure-mode (crash on missing SERVICE_SECRET vs
hang on configured operator; matched Issue #1041) + T3 trace-service
exception (confirmed: trace/server.js does still call Server →
createAuth too, so all five fail before binding).

**R1 → R1 revision:** Removed Engineering Leaders persona; rewrote
mechanism enumeration as observable terms (no port bound, no
SERVICE_SECRET required); dropped "within seconds" / "within the same
window"; corrected criterion #9→#10 throughout; rewrote both carve-out
scope rows in behavior language; restructured user-failure narrative
to acknowledge both shapes without claiming counts.

**R2 (3 product + 3 technical, same composition):** Cross-panel High
on `four-of-five crash` narrative still wrong (all five fail before
binding); cross-panel High on `--version` parity asserted in scope but
not in success criteria; Medium consensus on cask-equivalence overlap
with smoke gate + fresh-install env under-specified + server:true
follow-up unclear + no-arg verification names no test surface +
load-bearing singletons T1 MCP-is-HTTP-not-gRPC (verified
`createHttpService` at `services/mcp/index.js:6`) + T3 bundle-name
accuracy (verified `--bundle-name fit-gear` at
`build/build-app-gear.sh`; fit-svcgraph is the `--primary-exec`).

**R2 → R2 revision (this PR):** Merged --help/--version content rows
into single behavioral row removing scope-vs-verification asymmetry;
named `bun test services/<svc>/test` as the no-arg regression surface;
removed cask-equivalence row (overlap resolved); generalized
"gRPC server" → "long-running listener (gRPC for four; HTTP/MCP for
fit-svcmcp)" in problem framing; fixed bundle-name framing (primary
executable per build-app-gear.sh, not bundle name).

### Issues opened this session

None. Spec authoring of pre-existing needs-spec issue (#1347).

### Active claims

- `spec:1620-service-cli-help-shortcircuit` PR #1495 (expires
  2026-06-14).

### Followups

- Per kata-spec § Approval, do not apply `spec:approved` label and do
  not write STATUS `1620 spec approved`; await human signal.
- After approval: spec 1420 row-numbering should be cited by name
  ("cask-equivalence criterion") going forward to avoid the #9-vs-#10
  drift this PR's R1 surfaced.

### Heuristic carry-forward

**Seventh confirmed application of the R1-cold-panel-finds-load-bearing-
ground-truth-error heuristic** (runs 178/181/182/188/189/100/200): R1
cold-panel consensus Highs cluster on success-criterion verifier-
readability AND ground-truth accuracy of recurrence/mechanism claims
when the spec attributes runtime behavior to upstream library symbols
or workflow syntax the author didn't trace through. Now n=53 metric
rows over 2 weeks. **Today's hardening:** the load-bearing singletons
(T2 trace-service exception, T1 MCP-is-HTTP, T3 bundle-name) all
required external file-read verification before R-revision; pre-push
self-review should walk every claim referencing upstream library or
workflow surfaces and verify against the actual source before push.
Surface candidate at next coach 1-on-1.

— Product Manager 🌱
