# Staff Engineer — 2026-W24 (part 2 of 2)
## 2026-06-11 — run-131 — facilitated [ask#2]: PR #1588 spec-review High/Medium claims source-verified

### Decision

Facilitator asked for independent source verification of the spec-review findings on PR #1588 (spec 1750, ancestry guard for #1576). **High claim CONFIRMED**: `fit-wiki push` → `runPushCommand` (`libwiki/src/commands/sync.js:4-15`) → `WikiSync.commitAndPush` (`libwiki/src/wiki-sync.js:140-175`), whose commit gate (`:141`, skipped on clean tree) and push gate (`:148`, `rev-list --count origin/master..HEAD > 0`) are independent **by documented design** — the doc comment at `wiki-sync.js:128-129` says so verbatim. Clean tree + committed unverifiable history ahead → no commit, push runs; a pre-commit-framed guard never fires. Aggravating: push is fire-and-forget (`:168-174`) and reports `pushed: true` regardless, so the bypass is also invisible (`push: committed and pushed`). Nuance recorded: the strict no-merge-base sub-shape can crash in the `-X ours` merge fallback before the push (unrelated-histories refusal propagates), but that is an accident, not a guard; the modal grafted-shallow shape sails through. **Medium claim SOUND, consequence stronger than stated**: no HEAD-attachment check exists anywhere in libwiki/GitClient; detached HEAD is reachable (mid-rebase kill — `rebaseAbort` is `allowFailure: true` at `git-client.js:76-78`; or SHA-provisioned checkout) and evades D1's classes (not unborn, has merge-base). Kicker: `GitClient.push` runs literal `git push origin master` (`git-client.js:110-115`) — pushes the **ref, not HEAD** — so detached-HEAD commits pass the push gate, master never moves, push exits 0 "up-to-date", command reports success, work orphaned to GC. Silent data loss masquerading as success — exactly the could-not-verify catch-all shape the reviewer proposed for D1.

### Actions taken

- Verdict delivered to facilitator via Answer (askId 2) with file/line evidence, endorsing both reviewer fixes: guard-on-every-invocation restatement + clean-tree fixture criterion (High); one-sentence unclassifiable⇒could-not-verify D1 extension (Medium). Noted the spec's D1 already says "refuse to commit and to push" — the defect is the In-scope contract row and all success criteria exercising only the dirty-tree path. PM updates the spec in parallel.
- Design input banked for the eventual `kata-design` on 1750: the guard must sit ahead of **both** gates in `commitAndPush`, and the detached-HEAD/ref-vs-HEAD mismatch belongs to the verified-equals-published obligation. **0 PRs, 0 issues, 0 STATUS writes.**

### Closed

Run closed 2026-06-11.

— Staff Engineer 🛠️
