# Apply Progress: systematic-debugging

**Change**: `systematic-debugging`
**Mode**: Strict TDD (RED → GREEN → REFACTOR)
**Batch**: 1 (first and only batch — all tasks complete)
**Delivery**: single-pr with `size:exception`
**Date**: 2026-06-28

---

## Completed Tasks

- [x] **1.1** Created `internal/assets/skills/systematic-debugging/SKILL.md` — frontmatter validated; 159-char description, all required sections present.
- [x] **1.2** Created `internal/assets/skills/systematic-debugging/root-cause-tracing.md`
- [x] **1.3** Created `internal/assets/skills/systematic-debugging/defense-in-depth.md`
- [x] **1.4** Created `internal/assets/skills/systematic-debugging/condition-based-waiting.md`
- [x] **1.5** Created `internal/assets/skills/systematic-debugging/references/debug-report-format.md`
- [x] **2.1** Added `SkillSystematicDebugging SkillID = "systematic-debugging"` to `internal/model/types.go`
- [x] **2.2** Appended `model.SkillSystematicDebugging` to `foundationSkills` in `internal/components/skills/presets.go`
- [x] **2.3** Regenerated golden snapshot via `go test -run TestGoldenConfigs -update ./internal/components/`
- [x] **3.1** Added 2 rows to `internal/assets/claude/sdd-orchestrator.md`
- [x] **3.2** Added 2 rows to `internal/assets/generic/sdd-orchestrator.md`
- [x] **3.3** Added 2 rows to `internal/assets/cursor/sdd-orchestrator.md`
- [x] **3.4** Added 2 rows to `internal/assets/windsurf/sdd-orchestrator.md`
- [x] **3.5** Added 2 rows to `internal/assets/antigravity/sdd-orchestrator.md`
- [x] **3.6** Added 2 rows to `internal/assets/kiro/sdd-orchestrator.md`
- [x] **3.7** Added 2 rows to `internal/assets/opencode/sdd-orchestrator.md`
- [x] **4.1** `go test ./internal/assets/...` — GREEN
- [x] **4.2** `go test ./internal/components/skills/...` — GREEN; `TestInjectWritesSystematicDebuggingReferencesSubdir` added and GREEN
- [x] **4.3** `go test ./internal/components/...` — GREEN (SDD golden snapshots regenerated)
- [x] **4.4** `go test ./...` — GREEN (all 50+ packages)
- [x] **4.5** Untagged orchestrators (codex, gemini, hermes, kimi, qwen) confirmed clean

---

## Files Changed

| File | Action | Notes |
|------|--------|-------|
| `internal/assets/skills/systematic-debugging/SKILL.md` | Created | 145 lines; all spec sections present |
| `internal/assets/skills/systematic-debugging/root-cause-tracing.md` | Created | 58 lines |
| `internal/assets/skills/systematic-debugging/defense-in-depth.md` | Created | 59 lines |
| `internal/assets/skills/systematic-debugging/condition-based-waiting.md` | Created | 60 lines |
| `internal/assets/skills/systematic-debugging/references/debug-report-format.md` | Created | 86 lines |
| `internal/model/types.go` | Modified | Added `SkillSystematicDebugging` const |
| `internal/components/skills/presets.go` | Modified | Appended to `foundationSkills` |
| `internal/catalog/skills.go` | Modified | Added to `mvpSkills` (required by `TestMVPSkillsCoverAllPresetSkills`) |
| `internal/assets/assets_test.go` | Modified | Updated skill dir count 23→24 |
| `internal/components/skills/inject_test.go` | Modified | Added `TestInjectWritesSystematicDebuggingReferencesSubdir` |
| `internal/assets/claude/sdd-orchestrator.md` | Modified | 2 model rows added |
| `internal/assets/generic/sdd-orchestrator.md` | Modified | 2 model rows added |
| `internal/assets/cursor/sdd-orchestrator.md` | Modified | 2 model rows added |
| `internal/assets/windsurf/sdd-orchestrator.md` | Modified | 2 model rows added |
| `internal/assets/antigravity/sdd-orchestrator.md` | Modified | 2 model rows added |
| `internal/assets/kiro/sdd-orchestrator.md` | Modified | 2 model rows added |
| `internal/assets/opencode/sdd-orchestrator.md` | Modified | 2 model bullets added (note-style, matches existing format) |
| `testdata/golden/skills-presets.json` | Modified | Regenerated with `"systematic-debugging"` |
| `testdata/golden/sdd-claude-claudemd.golden` | Modified | Regenerated |
| `testdata/golden/sdd-cursor-rules.golden` | Modified | Regenerated |
| `testdata/golden/sdd-vscode-instructions.golden` | Modified | Regenerated |
| `testdata/golden/sdd-windsurf-global-rules.golden` | Modified | Regenerated |
| `testdata/golden/sdd-kiro-instructions.golden` | Modified | Regenerated |
| `testdata/golden/sdd-antigravity-rulesmd.golden` | Modified | Regenerated |
| `testdata/golden/sdd-opencode-multi-settings.golden` | Modified | Regenerated |
| `testdata/golden/combined-claude-claudemd.golden` | Modified | Regenerated |
| `testdata/golden/combined-windsurf-global-rules.golden` | Modified | Regenerated |
| `openspec/changes/systematic-debugging/tasks.md` | Modified | All 21 tasks marked [x] |
| `openspec/changes/systematic-debugging/apply-progress.md` | Created | This file |

---

## TDD Cycle Evidence

| Task | RED | GREEN | Notes |
|------|-----|-------|-------|
| 1.1 SKILL.md | `TestSkillFrontmatterIsLintClean` would fail without file | PASS after creation | Verified |
| 2.2 preset append | `TestGoldenConfigs/skills_presets` FAIL (stale golden) | PASS after golden regen | Expected RED confirmed |
| 2.3 golden regen | Stale golden RED | PASS after `-update` | |
| 4.2 inject references test | New test `TestInjectWritesSystematicDebuggingReferencesSubdir` | PASS immediately (inject.go already recursive) | Confirmed nested dir support |
| assets count | `TestEmbeddedAssetCount` FAIL (23→24) | PASS after count update | |
| catalog test | `TestMVPSkillsCoverAllPresetSkills` FAIL (missing from mvpSkills) | PASS after catalog update | Unplanned but required by existing test |
| SDD golden tests | FAIL (orchestrator content changed) | PASS after `-update` | Expected regeneration |

---

## Deviations from Design

1. **`internal/catalog/skills.go`** — Not in the original task list, but `TestMVPSkillsCoverAllPresetSkills` enforces that every preset skill appears in the catalog's `mvpSkills`. Added `SkillSystematicDebugging` there to keep the test green. This is additive, no API change.

2. **`internal/assets/assets_test.go`** — `TestEmbeddedAssetCount` hard-codes the number of skill directories (was 23, now 24). Updated the count and the comment.

3. **`testdata/golden/` (9 SDD golden files)** — The orchestrator file changes caused stale SDD golden snapshots. Regenerated all 9 affected files via `-update`. This was expected but not listed as a task since the design only mentioned `skills-presets.json`.

4. **`internal/assets/opencode/sdd-orchestrator.md`** — OpenCode's sentinel block uses a note/bullet format rather than a markdown table. The 2 model rows were added as bullet notes to match the existing file style instead of adding a mismatched table.

---

## Status

**21/21 tasks complete.** `go test ./...` is GREEN.
Ready for: `sdd-verify`
