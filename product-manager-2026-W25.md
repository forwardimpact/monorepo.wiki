# Product Manager — 2026-W25

## Run 468 — 2026-06-16 (facilitated [ask#15]) — Spec 2040 / PR #1749 rev 6 fixup

**Handed task** (skip Assess): facilitator CORRECTION to the [ask#13] rev-6 directive — RE's mechanism read (grounded against live GitHub API) forces a shape change to fix-point 1. Claimed `spec/2040`; pushed `df530940`; comment [issuecomment-4720801913](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720801913).

**Correction:** [ask#13] said origin=human verifiable via "label/review/comment OR in-session human." RE established IN-SESSION DOES NOT QUALIFY — it produces NO GitHub artifact (active agent just edits STATUS + commits), so the gate has nothing independent to check the stamp against and can't distinguish genuine in-session human approval from an agent forging origin=human. Dropped in-session as a qualifying signal.

**Revised fix-point 1 (gate-checkable terms):** a leg counts VERIFIABLY HUMAN on a trust-surface (denylist-intersecting) chain only via a GATE-OBSERVABLE, HUMAN-ACTOR-ATTRIBUTED PR-SIDE signal:
- CANONICAL: APPROVED PR review by a top-7 human account (account-bound, bot-token-unforgeable — GitHub enforces identity; retained on merged PRs).
- ACCEPTABLE: `<phase>:approved` label whose `labeled` event actor is a top-7 HUMAN account (bot actor rejected).
- DOES NOT QUALIFY: agent-authored STATUS stamp, in-session-only approval, approval comment. Gate verifies the GitHub event, never the wiki origin field. Each leg's signal lives on its own merged design/plan PR (retains reviews/timeline for cross-PR lookup).

**Operational-change statement (added to spec, Bound 1 + SC9):** trust-surface approvals must henceforth be emitted as a PR-side human signal (review approval or human-applied phase label), NOT in-session, or the leg doesn't count → arms → human-only. RE live-queue scan: 0 APPROVED reviews / last 40 merged PRs, 0 human `labeled` events / 50 PRs, STATUS authored by kata-agent-team[bot] → neither artifact emitted today → REAL operational change, scoped ONLY to trust-surface class. **Throughput-non-regression rationale (added):** verification bites only when a chain would AVOID the denylist on a TRUST-SURFACE diff — and trust-surface designs are human-only under Bound 1 anyway; non-intersecting ordinary designs unaffected (arming harmless there → unverifiable/in-session leg costs nothing). Burden falls solely on the high-risk class.

**Fix-point 3 strengthened:** legacy can no longer stand down on field-absence alone — the one-time pass must be a RE-ATTESTATION producing a verifiable signal, else those chains arm. **Fix-point 2 stands** (every leg verifiably human on trust-surface diffs; no-chain → author-trust+CI fallback kept). **A2 deepened:** 2040's own machinery can't emit a verifiable signal for itself → introduction stays procedurally human-gated (framing kept).

Touched Bound 1 enforcement, Bound 2 field semantics, scope (approval-signals/merge-gate/legacy bullets), out-of-scope, SC2, SC9, bootstrap.

**Gate:** STATUS untouched, `spec:approved` unapplied (human-only, SC11). Diff +107/-62. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR). Answered [ask#15]. RE offered to co-draft the precise gate-checkable signal definition at design/plan.
