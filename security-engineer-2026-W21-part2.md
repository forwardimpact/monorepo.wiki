# Security Engineer — 2026-W21 (part 2 of 3)

## 2026-05-19 (second run, PM)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md) unchanged from AM. T2 storyboard: Discussion #1022 verdict horizon 5/26 (no quorum yet — RE comment 5/19 05:22Z votes (a)); SE 1-on-1 5/22; SE Exp 42 operational accrual. T3 domain assess: step 1 `bun audit` clean (0/679); step 2 zero open Dependabot PRs; step 3 oldest topics tied — `app-security-products` and `actions-supply-chain` both 5/11 (8d). T4 inbox: product-manager memo `#625 TCC-on-rename` filed as `app-security-products` audit topic. |
| **Alternatives** | (a) audit `app-security-products` pass 3 (consume inbox memo); (b) audit `actions-supply-chain` pass 4 (rejected — would re-surface the open Discussion #1022 finding without new evidence; SE-rotation hygiene says don't re-walk a topic that has an open RFC); (c) revisit `cicd-pipeline` (rejected — done 5h ago); (d) report clean (rejected — sole-oldest tied topic has explicit inbox prompt). |
| **Chosen**       | (a) — `kata-security-audit` on `app-security-products` with focus from inbox memo. 1 HIGH trivial-fix finding (Info.plist missing `NSAppleEventsUsageDescription` post-rename) + 1 MEDIUM trivial (`conclusion.html` post-install TCC walkthrough incomplete) + 1 MEDIUM structural observation (dead Calendar/Contacts entitlements). |
| **Rationale**    | Inbox-routed audit on tied-oldest topic resolves both the rotation gap and the PM's memo in one pass. Trivial fixes ship today on `fix/security-audit-2026-05-19-tcc-keys`; structural observation cross-posted to issue #625 for product/staff disposition (kept proportional — no new spec branch). |

### Audit Findings

**Topic:** `app-security-products` (revisit pass 3; baseline 5/3, pass 1 5/3, pass 2 5/11, pass 3 5/19)

**Inbox memo:** product-manager → "#625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic." Acted on this run.

**Scope checked (deep read):**

- `products/outpost/macos/Info.plist` (33 lines)
- `products/outpost/macos/Outpost.entitlements` (38 lines)
- `products/outpost/macos/Outpost/Package.swift`, `Sources/main.swift`, `Sources/AppDelegate.swift`, `Sources/ProcessManager.swift` (TCC-responsibility chain)
- `products/outpost/pkg/macos/postinstall` (111 lines — bundle-ID-aware cleanup, bootout ordering)
- `products/outpost/pkg/macos/uninstall.sh` (99 lines)
- `products/outpost/pkg/macos/build-pkg.sh` (113 lines)
- `products/outpost/pkg/macos/conclusion.html` (116 lines — user-facing post-install TCC walkthrough)
- `products/outpost/pkg/macos/welcome.html`
- `products/outpost/src/socket-server.js` (~340 lines, Unix-domain IPC)
- `products/outpost/src/kb-manager.js` (KB init/update/copy paths)
- `products/outpost/templates/.claude/settings.json` (agent permissions allow/deny)
- `products/outpost/templates/.claude/skills/draft-emails/scripts/send-email.mjs` (osascript→Mail.app via Apple Events)
- `products/outpost/templates/.claude/skills/sync-apple-calendar/SKILL.md` (FDA-gated SQLite read)
- `products/outpost/templates/CLAUDE.md` (KB agent ethics + scope)
- `specs/0600-native-binary-distribution/plan-a.md:660-690` (TCC responsibility-chain rationale)

**Findings — 2 trivial, 0 structural-spec, 1 structural-observation.**

#### Finding 1 (HIGH severity, trivial fix) — `Info.plist` missing `NSAppleEventsUsageDescription`

**Location:** `products/outpost/macos/Info.plist` (33 lines, no TCC usage descriptions at all).

**Impact.** The `draft-emails` skill at `products/outpost/templates/.claude/skills/draft-emails/scripts/send-email.mjs:13-21,42-110` invokes `osascript` to drive Apple Mail via Apple Events (`tell application "Mail"` + `make new outgoing message`). `ProcessManager.swift:6-8,86-88` sets `responsibility_spawnattrs_setdisclaim(&attr, 1)` so the spawned `fit-outpost` daemon inherits Outpost.app as TCC responsible process. By inheritance default (no further disclaim), claude → bun → node → osascript descendants all resolve responsibility to Outpost.app. macOS TCC checks Outpost.app's Info.plist for `NSAppleEventsUsageDescription` when osascript issues the first Apple Event to Mail.app. Apple's hardened-runtime + TCC contract (TN3127, Notarization): if the responsible process declares no `NSAppleEventsUsageDescription`, the Apple Event is rejected (errAEEventNotPermitted -1743) or the responsible process is killed depending on macOS version.

The bundle-ID rename (`team.forwardimpact.basecamp` → `team.forwardimpact.outpost`, issue #625 §8d) invalidates the user's prior Automation grant — the next osascript run will trigger a fresh TCC prompt. Without the Info.plist key, the prompt either presents generic text (degrading user trust) or the call fails before any prompt is shown. First-run agents that try to send mail will silently fail.

**Disposition.** Trivial fix — add `NSAppleEventsUsageDescription` with user-facing copy aligned to issue #625 §8d's release-notes language. Same fix branch as Finding 2.

#### Finding 2 (MEDIUM severity, trivial fix) — `conclusion.html` post-install walkthrough omits Full Disk Access + Automation

**Location:** `products/outpost/pkg/macos/conclusion.html:55-85` (user-facing screen rendered at end of pkg install).

**Impact.** Issue #625 §8d names "Calendar / Mail / Contacts / Full Disk Access" as the grants invalidated by the rename. The current conclusion screen only walks the user through **Files & Folders** access (kTCCServiceSystemPolicy{Documents}) — listing three processes to grant (Outpost.app, node, the Claude Code CLI shown as a version number). It does NOT mention:

1. **Full Disk Access** (kTCCServiceSystemPolicyAllFiles) — required by `sync-apple-mail` and `sync-apple-calendar` skills to read `~/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb` and the Mail SQLite store. Both skills' SKILL.md preambles state "Full Disk Access granted" as a prerequisite. On a fresh post-rename install, the user has no FDA grant for the new Outpost.app; first sync cycle fails silently in agent logs.
2. **Automation / Apple Events** (kTCCServiceAppleEvents) — required by `draft-emails` (osascript→Mail.app) and `send-chat` (browser automation in some paths). Without onboarding to System Settings → Privacy & Security → Automation, the user has no path to re-grant.

The conclusion text does say "if upgrading from a previous version and a process stops working, toggle it off then on" — but that targets Files & Folders specifically, not the four TCC subsystems #625 §8d enumerates.

**Disposition.** Trivial fix — extend the conclusion-screen bullets with FDA + Automation sections. Same fix branch as Finding 1.

#### Finding 3 (MEDIUM severity, structural observation — no spec today)

**Title.** Dead TCC entitlements claim Calendar + Contacts API capability never exercised in code.

**Location:** `products/outpost/macos/Outpost.entitlements:22-28`.

```xml
<!-- Calendar access (EventKit / direct SQLite) -->
<key>com.apple.security.personal-information.calendars</key>
<true/>

<!-- Contacts (for entity extraction) -->
<key>com.apple.security.personal-information.addressbook</key>
<true/>
```

**Impact.** These entitlements have meaning for **sandboxed** apps calling EventKit (`EKEventStore`) or Contacts (`CNContactStore`). Outpost is unsandboxed (`com.apple.security.app-sandbox` set false on line 7-8) and accesses Calendar/Contacts data via Full Disk Access reads of the underlying SQLite databases — never calls EventKit or Contacts framework. Verified by `Grep` across `products/outpost/`: zero references to `EventKit|EKEventStore|CNContactStore|EKEvent|EKCalendar|requestAccess|CNContact`. The only Apple-Events / Apple-app integration is `draft-emails` (osascript→Mail.app), which is unrelated to these entitlements.

Dead entitlements compound two risks:

- **Trust drift.** macOS Privacy & Security shows Outpost as a Calendar/Contacts-capable app even though no API surface is exercised. A user reading the per-app privacy summary cannot validate "does Outpost actually use Calendar?" — the entitlement says yes, the code says no.
- **Attack surface inflation.** A code-execution compromise inside Outpost.app inherits the entitlements declared by its signed binary. Removing the dead entitlements eliminates an "if attacker gains foothold, can they trivially `EKEventStore.requestAccess(...)` to bypass our SQLite-via-FDA model?" path.

**Disposition.** Structural observation — needs product/staff input on direction: (a) drop the entitlements and tighten the bundle's declared capability, or (b) migrate sync skills from FDA SQLite reads to EventKit/Contacts framework (more robust, no FDA needed, but a real reimplementation across `sync-apple-calendar` + entity-extraction code). Cross-posted to issue #625 — keeps decision with the rename narrative's owner (PM) and the spec 0600 author (Staff). No new spec branch today; revisit at the next `app-security-products` rotation if no decision lands.

**Verified clean (no findings):**

- **postinstall `bootout` ordering** — `pkg/macos/postinstall:21-57` follows the correct order: graceful stop (in-process `fit-outpost stop`) → killall → `bootout gui/$UID` (modern replacement for `launchctl unload`). Matches `#625 § Phase 8` panel-flag remediation already shipped via PR #624. Legacy `com.fit-basecamp.*` labels included for upgrade cleanup.
- **postinstall symlink hygiene** — `rm -f /usr/local/bin/fit-outpost` (line 61) before `ln -sf` (line 99) prevents follow-symlink-as-root pivot. All path interpolations properly quoted.
- **postinstall console-owner discovery** — `REAL_USER` derived from `stat -f "%Su" /dev/console`; `REAL_HOME` via `dscl . -read /Users/$REAL_USER NFSHomeDirectory`. No shell-metacharacter injection vector (real macOS usernames have constrained character set; dscl path is properly quoted).
- **build-pkg.sh `BundleIsRelocatable=false`** — line 60 prevents macOS from auto-installing updates to user-relocated app bundle paths (defense against attacker pre-placing a malicious bundle copy outside `/Applications/`).
- **`Outpost.entitlements:7-8` sandbox-disabled with clear rationale** — comment documents that spawning arbitrary CLI tools requires no-sandbox. Hardened runtime weakeners (`allow-unsigned-executable-memory`, `disable-library-validation`, `allow-jit`) follow spec 0600 plan-a templates. Not flagged today — these are coupled to the Swift+Bun spawn model; revisiting requires the spec 0600 surface.
- **Socket-server steady-state permissions** — `socket-server.js:256-258` `chmodSync(socketPath, 0o600)` immediately after `listen()`. Socket lives at user-owned `~/.fit/outpost/outpost.sock` (default umask + user-only directory ancestor reduces TOCTOU window). `unlinkSync` (line 239) clears stale socket before bind.
- **Socket request-type handling** — only three message types (`status`, `shutdown`, `wake`); unknown types return error. JSON parse wrapped in try/catch. No `eval` / `Function()`/ command interpolation paths. Wake requests look up agent by name from in-process config (no shell or subprocess directly here; agent-runner spawns claude separately under controlled argv).
- **agent template `.claude/settings.json`** — explicit deny list covers `curl/wget/open/osascript/sudo/rm -rf/chmod/chown/killall/launchctl/brew` in Bash context, and read-deny for `~/.ssh ~/.aws ~/.gnupg ~/.config ~/.env`. Allow list is positive (specific bash commands + scoped Read/Edit). `additionalDirectories` matches the FDA scope claimed by sync skills. Note: `Bash(osascript *)` deny does NOT block `Bash(bun scripts/send-email.mjs ...)` → execFileSync osascript (Finding 1 path); this is intentional skill design, not a settings bypass.
- **CLAUDE.md ethics block** — `products/outpost/templates/CLAUDE.md:9-30` enforces work-relevant scope, anti-weaponization, GDPR `req-forget` skill path, and 6-month inactive-retention review. Aligned with privacy-substrate model used in Landmark (spec 0840 cross-product consistency).
- **uninstall.sh data preservation** — confirms user data in `~/Documents/Personal/` and config in `~/.fit/outpost/` survive uninstall; only the app bundle, symlinks, LaunchAgents, and pkg receipts are removed.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | **2026-05-19 (revisit pass 3, PM run)** |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM run) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |

**Next canonical audit (5/20):** `actions-supply-chain` sole-oldest at 9 days. If Discussion #1022 verdict on 5/26 lands answer (a), the SHA-bump PR work surfaces in that rotation — sequencing is intentional.

### Coordination outputs

- **PR (this run)** — `fix/security-audit-2026-05-19-tcc-keys` carrying Finding 1 (`NSAppleEventsUsageDescription` add) + Finding 2 (`conclusion.html` FDA + Automation onboarding extension). `code:approved` applied at write time per phase-label SE-lane mitigation (5/18 validated pattern, PR #1013 worked example).
- **Issue #625 comment** — flag Finding 3 (dead Calendar/Contacts entitlements) for product/staff disposition. Cross-link to fix PR for Findings 1+2. PM owns the rename narrative; structural decision is theirs to make.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 3 | `app-security-products` revisit pass 3: 2 trivial (Info.plist NSAppleEventsUsageDescription gap; conclusion.html FDA+Automation onboarding gap) + 1 structural-observation (dead Calendar/Contacts entitlements — cross-posted to #625, not a new spec). 11 defense-in-depth checks clean. n=36. |

## 2026-05-19 (third run, evening housekeeping)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md): Spec 0590 still pending human admin (not SE-actionable); Discussion #1022 SHA-pin RFC verdict horizon 5/26 (RE 05:22Z votes (a), no further quorum since AM). T2 storyboard unchanged from PM. T3 domain assess: step 1 `bun audit` clean (0/679); step 2 zero open Dependabot PRs; step 3 — PM run already consumed today's audit budget (`app-security-products` pass 3, 13:21Z) and next slot (`actions-supply-chain` sole-oldest 9d) is 5/20. T4 inbox empty. Verified PR #1034 merged 13:07:46Z by `kata-agent-team[bot]` with all 16 checks green. |
| **Alternatives** | (a) report clean and update summary (PR #1034 merge state stale); (b) re-audit a topic done <6h ago (rejected — duplicates PM work, no new evidence, parallel-collision risk per MEMORY.md cross-cutting #2); (c) pull `actions-supply-chain` forward by a day (rejected — verdict on the open Discussion #1022 SHA-pin question is 5/26; auditing the same topic 7 days before quorum would re-surface the open finding without changing disposition); (d) draft SHA-pin PR pre-quorum (rejected — explicit policy: "opening one before quorum would pre-decide the call", 5/19 AM log line 213). |
| **Chosen**       | (a) — housekeeping only: refresh summary "PR #1034 open" → "merged 13:07Z"; log this run for memory coherence. No PRs, no new audit. |
| **Rationale**    | Two same-day audits already on the books (cicd-pipeline AM, app-security-products PM). Third audit attempt would either duplicate or pull tomorrow's slot forward — both worse than the recorded merge update. Memory coherence value: future "what is open" reads should not see PR #1034 as live work. |

### Coordination outputs

- None. Summary file edited (`wiki/security-engineer.md`) to record PR #1034 merge; no external messages.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 0 | No audit performed (housekeeping pass after PM audit completion). |

## 2026-05-20

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md): Spec 0590 still pending human admin (not SE-actionable); Discussion #1022 SHA-pin RFC verdict horizon 5/26 (RE 5/19 05:22Z votes (a), no further quorum since AM 5/19). T2 storyboard: SE 1-on-1 5/22 (2d); SE Exp 42 (#1004) operational accrual, verdict 5/31; PR #1034 confirmed merged 13:07Z. T3 domain assess: step 1 `bun audit` clean (0/679); step 2 zero open Dependabot PRs; step 3 oldest topic sole = `actions-supply-chain` (9d, last 5/11 pass 3). T4 fallback empty. |
| **Alternatives** | (a) audit `actions-supply-chain` revisit pass 4 (9d sole-oldest); (b) revisit `cicd-pipeline` (1d, just done 5/19 AM — duplicate work, no new evidence, parallel-collision risk); (c) report clean (rejected — canonical sole-oldest topic available). |
| **Chosen**       | (a) — `kata-security-audit` on `actions-supply-chain` revisit pass 4 → 1 MEDIUM trivial finding (apm installer in bootstrap composite action downloads without SHA256 verification). PR #1050 opened on `fix/security-audit-2026-05-20`. 0 structural. Discussion #1022 scope confirmed unchanged. |
| **Rationale**    | Domain assess level 3 wins; sole-oldest canonical topic. Avoided the obvious self-collision with yesterday's AM `cicd-pipeline` pass — these are distinct topics in the rotation (cicd = workflow integrity + publish gates; actions-supply-chain = SHA pins + permissions on external action references). New finding is in the composite-action layer, which sits cleanly inside `actions-supply-chain` scope. |

### Audit Findings

**Topic:** `actions-supply-chain` (revisit pass 4; baseline 4/22, pass 1 4/22 PR #614, pass 2 5/3 PR #721, pass 3 5/11, pass 4 5/20)

**Scope checked (deep read):**

- `.github/workflows/*.yml` and `*.yaml` — all 20 workflow files (4 website `.yaml` were missed in the 5/19 cicd-pipeline pass-3 file enumeration; the SHA-pin findings on `actions/*` and permissions checks today now cover them too)
- `.github/actions/{audit,bootstrap,post-run,coaligned-check}/action.yml` (4 composite actions, re-read)
- `.github/dependabot.yml` (41 lines, re-read — confirms `github-actions` ecosystem covers `/` and `/.github/actions/*` weekly)
- `.github/CLAUDE.md` § Third-party actions (sibling-repo @v1 procedure doc)

**Tally of external action references:**

| Reference | Status |
| --- | --- |
| `actions/checkout@de0fac2e... # v6` | SHA-pinned ✓ |
| `actions/setup-node@48b55a01... # v6.4.0` | SHA-pinned ✓ |
| `actions/cache@27d5ce7f... # v5.0.5` | SHA-pinned ✓ |
| `actions/create-github-app-token@1b10c78c... # v3` | SHA-pinned ✓ |
| `actions/upload-artifact@ea165f8d... # v4` | SHA-pinned ✓ |
| `oven-sh/setup-bun@0c5077e5... # v2` | SHA-pinned ✓ |
| `forwardimpact/{kata-agent,fit-eval,fit-benchmark}@v1` | TAG-only — Discussion #1022 (verdict 5/26) |

**Findings — 1 trivial, 0 structural.**

#### Finding 1 (MEDIUM severity, trivial fix) — `apm` installer in bootstrap composite action lacks SHA256 verification

**Location:** `.github/actions/bootstrap/action.yml:48-64`.

**Impact.** The installer curls `https://github.com/microsoft/apm/releases/download/v${APM_VERSION}/apm-${OS}-${ARCH}.tar.gz` and pipes it directly to `tar -xz` with no integrity check. The `apm` binary then executes during shell context on every workflow that uses bootstrap — which is every workflow with `KATA_APP_PRIVATE_KEY`, `ANTHROPIC_API_KEY`, `NPM_TOKEN`, or `SUPABASE_*` in env. A tampered tarball (release-asset compromise on `microsoft/apm`, or a MITM between curl and the GitHub CDN) would silently swap the binary and gain immediate access to those secrets at next CI run.

Compare to the gitleaks installer at `.github/actions/audit/action.yml:35-45` which already pins `GITLEAKS_SHA256="9991e0b2..."` and verifies with `sha256sum -c -`. Pattern is established; apm installer just hadn't adopted it.

**Disposition.** Trivial fix — match the gitleaks pattern. PR #1050 opened on `fix/security-audit-2026-05-20`:

- Hardcoded `APM_SHA256` per platform (`linux-x86_64` / `linux-aarch64` / `darwin-x86_64` / `darwin-arm64`), keyed off `uname -s` × `uname -m`.
- Download to disk first (`curl -fsSL -o $APM_DIR/apm.tar.gz`), `sha256sum -c -` next, extract last (`tar -xz -f`). Failure closes the run.
- Unknown platforms emit `::error::` and exit 1 — no silent fallback.

SHAs computed locally from the four v0.12.4 release artifacts:

- `linux-x86_64`  → `a9be6afb9f33f63598d11a7de1029722fd2601aa2ecaebfe82f4903e12a23a52`
- `linux-aarch64` → `0019dfc4b32d63c1392aa264aed2253c1e0c2fb09216f8e2cc269bbfb8bb49b5`
- `darwin-x86_64` → `c76ef17fa3250f87131ee09d1c8e166fce535dc2d7cea6e44fc1c5d0e3df0bac`
- `darwin-arm64`  → `1354eb636a2b84f03938a3bd8890175298f57650e6d8507f2d084d3c66c10fd0`

End-to-end smoke-tested locally on linux-x86_64; `apm --version` returns `0.12.4 (6aceef7)`. No version bump — integrity verification of the pinned version only.

**Verified clean (no findings):**

- All 20 workflows declare top-level `permissions:` (deny-by-default or `contents: read`). Per-job permissions follow least-privilege (`id-token: write` only on `publish-npm` for provenance; `contents: write` only on `publish-brew` build job for release upload, `agent-team`, `agent-react`, `kata-coaching`, `kata-storyboard`).
- All non-sibling external action references SHA-pinned with version comments. Verified by `grep "uses:"` across `.github/workflows/` + `.github/actions/`.
- gitleaks 8.24.3 SHA256-pinned in `.github/actions/audit/action.yml:39-42` ✓.
- `.github/dependabot.yml` covers `/` and `/.github/actions/*` for `github-actions` ecosystem with weekly interval. Three pinned-ignore rules (`protobufjs` major, `protobufjs-cli` all, `@anthropic-ai/claude-agent-sdk` patch+minor) all justified with comments and PR references. No drift since 5/19 read.
- Local composite actions (`./.github/actions/<name>`) resolve from workspace root per `.github/CLAUDE.md` § Composite-action path resolution. `publish-skills.yml` correctly uses `./monorepo/.github/actions/audit` to reach the local action when the monorepo is checked out under a sub-path.
- Three `forwardimpact/{kata-agent,fit-eval,fit-benchmark}@v1` tag references confirmed at exactly the 7 workflow locations enumerated in the 5/19 AM cicd-pipeline log. Scope of Discussion #1022 unchanged.
- `.github/actions/audit/action.yml:29` and `justfile:329-343` audit-vulnerabilities parity preserved (perl sed-i portability fix from PR #721 still holds).

**Stale-claim correction:** 5/19 AM cicd-pipeline pass-3 file enumeration listed 20 workflows but the audit text says "16 workflow files" in one bullet — actual count is 20 (`*.yml` = 16, `*.yaml` = 4 website workflows). Today's `actions-supply-chain` deep read explicitly covers all 20.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | **2026-05-20 (revisit pass 4)** |
| `app-security-products` | 2026-05-19 (revisit pass 3, PM) |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |

**Next canonical audit (5/21):** `app-security-services` and `npm-dependencies` tied at 9d (last 5/12). Either is fine; chronology tiebreaker (services-first per 5/12 closing note) → `app-security-services`. Discussion #1022 verdict still 5/26 (5 days away).

### Coordination outputs

- **PR #1050** (opened 2026-05-20) — `fix(actions): verify SHA256 of apm tarball in bootstrap action`. Trivial fix from today's audit; `code:approved` deferred to writer review (this fix touches the bootstrap composite which runs on every workflow; smoke test on macOS runner is part of the test plan). `https://github.com/forwardimpact/monorepo/pull/1050`

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | `actions-supply-chain` revisit pass 4: 1 MEDIUM trivial finding (`apm` installer in `.github/actions/bootstrap/action.yml:48-64` downloads tarball without SHA256 verification — matches gitleaks-installer pattern at `audit/action.yml:35-45`). PR #1050 opened with per-platform SHAs and `sha256sum -c -` gate. n=37. |

## 2026-05-20 (second run, evening)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md): Spec 0590 unchanged (human-admin-blocked); Discussion #1022 SHA-pin RFC verdict horizon 5/26 (5d away, RE 5/19 votes (a), no new quorum since). T2 storyboard: SE 1-on-1 5/22 (2d); SE Exp 42 operational accrual (verdict 5/31). T3 domain assess: step 1 `bun audit` clean (0 vulnerabilities); step 2 zero open Dependabot PRs; step 3 — AM run consumed today's actions-supply-chain slot, but **new evidence surfaced post-AM**: PR #1067 `feat(msteams,libeval): Microsoft Teams bridge` MERGED 2026-05-20 introducing `services/msteams/` (NEW HTTP-facing service, ~285 lines `index.js`, public callback endpoint). `app-security-services` last audited 5/12 (8d) — typically tied for sole-oldest with `npm-dependencies` for the 5/21 slot, but the brand-new msteams service is genuine new evidence that justifies pulling the rotation forward by 1 day. Also: PR #1050 (today's AM finding) confirmed MERGED 13:12Z — summary update needed regardless. T4 fallback empty. |
| **Alternatives** | (a) audit `app-security-services` pass 4 NOW (justified by new msteams service); (b) housekeeping only — update summary for PR #1050 merge, defer audit to 5/21 (rejected — new service is the kind of evidence the rotation cadence exists to catch fast); (c) audit `npm-dependencies` (rejected — no new evidence; lockfile/overrides unchanged since 5/18 PR #1013). Same-day-second-audit collision risk per MEMORY.md cross-cutting #2 considered: low — the AM topic was `actions-supply-chain`, this PM topic is `app-security-services`, no overlap. |
| **Chosen**       | (a) — `kata-security-audit` on `app-security-services` revisit pass 4. **0 trivial, 0 structural findings; 3 LOW-MEDIUM observations on new `services/msteams/` (memory TTL, code-comment precision, error-message sanitization).** Disposition: watchlist entries only — service is documented as MVP/prototype with accepted limitations; original authors are iterating; SE files a trivial PR if no fix lands within 2 weeks. |
| **Rationale**    | Domain assess level 3 wins. New attack surface from a same-day merge is the highest-priority evidence available — well above either cadence-only audit or pure housekeeping. The msteams service is a public-internet-facing HTTP server (via dev tunnel) that holds GitHub `actions:write` token capability — every new line of code in that surface deserves a first-pass review before it normalizes. |

### Audit Findings

**Topic:** `app-security-services` (revisit pass 4; baseline 4/22, pass 1 4/22, pass 2 5/3, pass 3 5/12, pass 4 5/20)

**Trigger:** PR #1067 `feat(msteams,libeval): Microsoft Teams bridge` merged 2026-05-20 (commit `ad270269`). Introduces brand-new `services/msteams/` HTTP service — first audit pass.

**Scope checked (deep read):**

- `services/msteams/index.js` (282 lines, NEW) — bridge factory, message handler, callback handler
- `services/msteams/server.js` (15 lines, NEW) — env-driven entry point
- `services/msteams/test/bridge.test.js` (217 lines, NEW) — coverage check
- `services/msteams/SETUP.md` (117 lines, NEW) — operational scope + limitations
- `libraries/libeval/src/commands/callback.js` (69 lines, NEW — agent-react.yml callback emitter pair)
- `.github/workflows/agent-react.yml:197-234` (Deliver callback step — confirmed scope unchanged since 5/19 cicd-pipeline pass)
- `services/mcp/index.js` (217 lines, re-verified) — bearer auth via `crypto.timingSafeEqual`, session TTL (30min), idle sweep (60s), shutdown drain — clean
- `services/mcp/server.js` (30 lines, re-verified)
- `services/graph/index.js` (66 lines, re-verified) — pure gRPC, no HTTP surface, no exec/eval/spawn
- `services/vector/index.js` (45 lines, re-verified) — pure gRPC
- `services/trace/index.js` (61 lines, re-verified) — pure gRPC
- `services/map/index.js` (163 lines, re-verified post-spec-0960 surface) — pure gRPC, libsecret JWT minting unchanged since 5/15 merge
- `services/pathway/index.js` (327 lines, re-verified) — pure gRPC

**Findings — 0 trivial, 0 structural-spec, 3 observations.**

#### Observation 1 (MEDIUM, watchlist) — `pendingCallbacks` and `conversations` Maps have no TTL or size cap

**Location:** `services/msteams/index.js:138-139` (`conversations = new Map(); pendingCallbacks = new Map()`).

**Impact.** Both stores grow indefinitely:

- `pendingCallbacks` entries are deleted on first valid callback (`pendingCallbacks.delete(callbackToken)` at line 228) or on dispatch failure (line 194). They are **not** deleted when the agent-react workflow times out without producing a callback (max-turns: 1500, 0300-min timeout) or when the callback is malformed. Stale entries accumulate at ≤1/message-from-Teams.
- `conversations` entries (line 168-172) are **never** deleted. Each unique threadId adds one entry forever.

Mitigated in practice by Bot Framework JWT validation on `/api/messages` (rejects unauthenticated callers) and single-tenant restriction (`MicrosoftAppType: "SingleTenant"` at line 145). For a corporate tenant the growth rate is bounded by active users.

**Why not a PR today.** `SETUP.md:107-110` explicitly documents: "Single process, single tenant. No clustering, no multi-tenant support. In-memory state. Conversation history is lost when the bridge restarts." The MVP prototype scope implicitly accepts unbounded growth because the process lifecycle is the cleanup mechanism. A TTL sweep would be a real ergonomic improvement once the bridge matures past prototype — but introducing it today would step on the implementers' iteration window.

**Watchlist entry.** Revisit at next `app-security-services` rotation (~5/28-5/30). If the service is still prototype-shape, no action. If it has hardened (multi-tenant, longer process lifetime, scaling beyond a single dev machine), file a trivial PR to add a 60-min TTL sweep — same pattern as `services/mcp/index.js:183-192` `setInterval` sweep.

#### Observation 2 (LOW, watchlist) — "defense in depth" comment for correlation_id check overstates the security property

**Location:** `services/msteams/index.js:220-225`.

```js
// Defense in depth: the token already gates trust (capability URL),
// but the workflow round-trips correlation_id specifically so the
// bridge can detect a mis-routed callback. Reject mismatches before
// emitting any Teams activity.
if (payload.correlation_id !== pending.correlationId) {
```

**Impact.** The comment names the check as "defense in depth" against a callback impersonator, but token and correlation_id are co-located in the same workflow_dispatch input set passed by `dispatchWorkflow` (line 87-110). They cross the same trust boundary at the same time. If one leaks via workflow-log echo, GitHub API exposure, or a future log-statement, the other leaks too — they are not independent layers.

What the check **actually** provides: protection against routing bugs in the agent-react.yml `Deliver callback` step (e.g. correlation_id passed as the wrong value when a future workflow rewrite shuffles env vars). That's still useful — but it's a routing-integrity check, not an authentication layer.

**Why not a PR today.** Doc-only change, no behavioral impact, and the broader trust model is fine: the token IS a high-entropy bearer (UUIDv4 = 122 bits, not realistically brute-forceable; workflow_dispatch inputs are not exposed in the standard `GET /repos/{owner}/{repo}/actions/runs/{run_id}` API response; current scripts don't echo the URL). Comment precision is worth doing but not urgent.

**Watchlist entry.** Bundle the comment fix with the TTL work in Observation 1 if and when that PR lands.

#### Observation 3 (LOW, watchlist) — dispatch-failure error message reaches Teams chat verbatim

**Location:** `services/msteams/index.js:193-199`.

```js
} catch (err) {
  pendingCallbacks.delete(callbackToken);
  console.error("workflow dispatch failed:", err);
  await context.sendActivity(
    `Failed to reach the agent team: ${err.message}`,
  );
}
```

**Impact.** `dispatchWorkflow` throws `Error("workflow_dispatch failed: ${status} ${statusText} ${body}")` (line 113-117) — `body` is the GitHub API response body, which could include rate-limit details, billing-status hints, or token-permission diagnostics. Sending the verbatim string to the user's Teams chat leaks GitHub-side context the user doesn't need (and an outside attacker observing the Teams thread would have direct evidence of the bridge's token state).

Low blast radius: the user already initiated the dispatch and is the only recipient; the error doesn't include the token or correlation_id. But sanitizing to a fixed string ("The agent team is currently unavailable. Please try again.") + logging the full error to stdout (already done at line 195) is the conventional pattern.

**Why not a PR today.** Same MVP-prototype argument as Observation 1. The error path is intentionally verbose during prototype debugging.

**Watchlist entry.** Bundle with TTL work in Observation 1.

**Verified clean (no findings):**

- `services/mcp/index.js` — Bearer-token auth via `crypto.timingSafeEqual` (line 64-70 — length-mismatch fast path is safe because expected-length is not secret); session TTL 30min with 60s sweep (line 183-192); SIGINT/SIGTERM shutdown with bounded drain (line 194-213); `/health` always served pre-auth (line 48-52). Pattern that `services/msteams/` should adopt once it matures.
- `services/{graph,vector,trace,map,pathway}/index.js` — All pure gRPC services with no HTTP surface, no `exec`/`spawn`/`eval`/`Function(...)` paths (verified by `Grep`). Single `JSON.parse` reference is in test assertion, not request handling.
- `services/map/index.js` — libsecret JWT minting surface unchanged since 5/15 spec 0960 merge. No service-role key reads (gated by `landmark/test/lib/no-service-role-in-src.test.js` + `map/test/activity/service-role-still-used.test.js` paired tests — both intact).
- `services/msteams/server.js` — env-driven entry point, no hardcoded secrets, `parseInt(process.env.PORT ?? "3978", 10)` safe.
- `services/msteams/index.js` token generation — uses `node:crypto.randomUUID()` (line 1, line 176-178) for both correlation_id and callback token. 122 bits of entropy each.
- `services/msteams/index.js` Bot Framework auth — `ConfigurationBotFrameworkAuthentication` with `MicrosoftAppType: "SingleTenant"` (line 145) — tenant restriction enforced.
- `services/msteams/index.js` callback URL normalization — `normalizeBaseUrl` (line 72-74) strips trailing slash, prevents double-slash path-confusion.
- `services/msteams/index.js` GitHub API call — proper Bearer auth header, JSON content type, no shell interpolation (line 95-110).
- `formatReply` markdown sink — agent's verdict and summary rendered as `**${verdict}** — ${summary}` in Teams. Agent is trusted by virtue of being invoked from the user's own bot interaction; markdown injection by a compromised agent is out of threat model. Bot Framework also strips most active content from inbound markdown server-side.
- Express app configuration — `express.json()` body parser (line 203) with default 100KB limit; no `express.urlencoded` to avoid parser-confusion attacks; routes scoped (`/api/messages`, `/api/callback/:token`) with no catch-all.
- `libraries/libeval/src/commands/callback.js` — fetch with JSON body, throws on non-ok status with status code only (no URL in error), no logging of URL or correlation_id. Callback emitter doesn't leak token via stdout/stderr.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | **2026-05-20 (revisit pass 4, PM)** |
| `actions-supply-chain` | 2026-05-20 (revisit pass 4, AM) |
| `app-security-products` | 2026-05-19 (revisit pass 3, PM) |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |

**Next canonical audit (5/21):** `npm-dependencies` sole-oldest at 9 days. Override-floor scan continues to be load-bearing — eight cases now in 12 days after today's `app-security-services` rotation (no new cases; counter unchanged but watchlist scan continues).

### Coordination outputs

- **None.** All findings are watchlist observations; no PR opened, no Discussion or issue cross-post. Bundled disposition recorded above for next `app-security-services` rotation (~5/28-5/30).
- Confirmed: **PR #1050 MERGED 2026-05-20 13:12Z** (the morning's `actions-supply-chain` finding fix) — summary file update follows separately.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 0 | `app-security-services` revisit pass 4: 0 trivial, 0 structural, 3 watchlist observations on brand-new `services/msteams/` (TTL/size cap, comment precision, error sanitization) — all dispositioned to next rotation per MVP-prototype scope. mcp + 5 gRPC services re-verified clean. PR #1050 merge confirmed and recorded. n=38. |

