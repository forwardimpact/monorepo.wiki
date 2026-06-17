# Downstream Skill Processing State

Last reviewed: 2026-06-17

## Processed

### fit-outpost
- **2026-05-20** Managing Agent Schedules section: Incorporated into canonical `.claude/skills/fit-outpost/SKILL.md`. Added "Managing Agent Schedules" subsection under Common Tasks (scheduler.json structure, schedule types, remove/disable/change recipes) and a "When to Use" bullet for schedule management. Verified `~/.fit/outpost/scheduler.json` matches `OUTPOST_HOME` in product code. Kept upstream's grouped When-to-Use structure rather than overwriting with downstream's flat list. Invariants pass.

### extract-entities
- **2026-04-06** Priority → Goal → Project hierarchy + Conditions layer: Incorporated Conditions entity type (Step 7d), outputs, Step 0 index, Step 10 bidirectional links, quality checklist. Also added Priority/Goal/Condition templates to TEMPLATES.md and Goals section to Project template. Specific priority name examples deferred (installation-specific).
- **2026-04-06** Teams chat source type: Already synced in prior wave.
- **2026-03-23** Recruitment signal detection: Already synced in prior wave.

### process-hyprnote
- **2026-04-06** Goals/Priorities awareness: Already synced. Added Conditions to Step 0 index scan.

### hiring-decision
- **2026-04-06** Goal/Priority context: Already synced. Specific priority wiki-link deferred (installation-specific). bunx→npx difference is installation-specific.
- **2026-03-23** Role context: Already synced in prior wave.

### manage-tasks
- **2026-04-06** Goal linking: Already synced (files identical).

### meeting-prep
- **2026-04-06** Goals/Priorities context: Already synced (files identical).
- **2026-03-23** Interview meeting context: Already synced in prior wave.

### weekly-update
- **2026-04-06** Goal/Priority connection: Already synced (files identical).

### draft-emails
- **2026-04-02** Script path fix: Already synced in prior wave.

### hyprnote-follow
- **2026-04-02** New skill: Already synced in prior wave.

### trim-transcript
- **2026-04-02** Audio deletion + new skill: Already synced in prior wave.

### create-documents
- **2026-04-27** New skill: Incorporated. Added SKILL.md and scripts/convert-to-pdf.mjs to template. General-purpose document creation complementing create-presentations.

### sync-teams
- **2026-04-28** Complete rebuild — IndexedDB reader: Incorporated. Replaced browser automation SKILL.md with LevelDB-based implementation. Added leveldb-reader.mjs, idb-reader.mjs, sync.mjs scripts. Generalized hardcoded user identity to read from USER.md with empty fallback. Updated CLAUDE.md skills table description.
- **2026-04-06** New skill: Already synced in prior wave.

### screen-cv
- **2026-03-23** Role file reading + filename convention: Already synced in prior wave.

### track-candidates
- **2026-03-23** Roles integration: Already synced in prior wave.

### workday-requisition
- **2026-03-23** Role file creation: Already synced in prior wave.

## Deferred
- **extract-entities** Step 2b/4/7c: Specific Priority name examples ("Hire World-Class Engineers", "Cultivate Culture and Community", "Shape Strategy with Data") — installation-specific, not generalizable.
- **hiring-decision** Inputs: Specific Priority wiki-link reference — installation-specific.
- **hiring-decision** CLI: bunx→npx change — installation-specific (downstream uses npm, upstream uses bun).
