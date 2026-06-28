# Tasks: systematic-debugging

> **Change**: `systematic-debugging`
> **Artifact store**: openspec + engram (`sdd/systematic-debugging/tasks`)
> **Delivery strategy**: single-pr
> **Strict TDD**: ON (`go test ./...`)
> **Language**: English (gentle-ai artifact convention)

---

## Review Workload Forecast

| Field | Value |
|-------|-------|
| Estimated changed lines | ~510–540 |
| 400-line budget risk | High |
| Chained PRs recommended | No (all additive; no runtime state change) |
| Suggested split | Single PR with `size:exception` — content is additive skill files + 2 Go lines + 7 doc rows |
| Delivery strategy | single-pr |
| Chain strategy | size-exception |

Decision needed before apply: Yes
Chained PRs recommended: No
Chain strategy: size-exception
400-line budget risk: High

> **size:exception rationale**: ~350 of the ~530 lines are new skill/technique markdown files (non-reviewable logic). Go changes are 2 lines (const + slice append). 7 orchestrator edits are 2 rows each. A size:exception is appropriate — the PR is wide but not complex.

### Suggested Work Units

| Unit | Goal | Likely PR | Notes |
|------|------|-----------|-------|
| 1 | Skill content (5 files) + Go registration (const + preset + golden) | PR 1 (with size:exception) | Foundation; all CI gates must be green before merge |
| 2 | Orchestrator model rows (7 files × 2 rows) | Same PR 1 | Additive doc change; no compilation dependency |

---

## Phase 1: Skill Content — 5 Files Under `internal/assets/skills/systematic-debugging/`

> **TDD note**: `skills_frontmatter_test.go` auto-covers every `SKILL.md` in the embedded catalog. Write `SKILL.md` first, run the test (RED on missing frontmatter field), then fix until GREEN. Technique files and `references/debug-report-format.md` are validated by `inject_test.go` (embedded file assertions).

- [x] **1.1** Create `internal/assets/skills/systematic-debugging/SKILL.md`
  - Frontmatter: `name: systematic-debugging`, `description` quoted single-line ≤160 chars starting with `"Trigger: bug, test failure, regression, flaky test, crash, debug, depurar, no funciona. Root-cause investigation before any fix; persist findings to SDD store."` (count chars — must be ≤160), `user-invocable: true`, `license: MIT`, `metadata.author: NauelG (method adapted from obra/Superpowers, MIT — Jesse Vincent)`, `metadata.version: "0.1"`. No `delegate_only` key.
  - Body sections in order: Language Domain Contract → Activation Contract → The Iron Law → Hard Rules (9 bullets) → Decision Gates (8-row table) → Execution Steps (4 phases) → Red Flags & Rationalizations (2 condensed tables) → Output Contract (points to `references/debug-report-format.md`) → References (links 3 technique files + report template + body credit line for obra/Superpowers).
  - Iron Law must be a standalone section with the statement: `NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.` and explicit gate: `If Phase 1 is not complete, you may not propose or apply a fix.`
  - Hard Rules must include: 3-failed-fixes → ESCALATED counter, fix-at-source, defense-in-depth, persist debug-report per mode, no silent scope widening, resolve registry skills before investigating.
  - Decision Gates table must include the ESCALATED row (`≥ 3 fixes failed → Terminal ESCALATED`) and the external-cause row.
  - Phase 4 must reference `defense-in-depth.md`; Phase 1 must reference `root-cause-tracing.md`; delegation gate must reference `condition-based-waiting.md` (for flaky/timing path).
  - Delegation contract section: orchestrator delegates ONE investigation sub-agent (model `opus`, key `systematic-debugging-investigate`) for multi-component/deep-stack/flaky bugs; sub-agent runs Phases 1–3 only, does NOT apply fix; fix sub-agent uses model `sonnet` (key `systematic-debugging-fix`); omitting `model` is invalid.
  - SDD persistence hook: when invoked inside active SDD change, read `skills/_shared/sdd-status-contract.md`, persist debug report to `sdd/{change}/debug-{n}` (engram) or `openspec/changes/{change}/debug-{n}.md` (openspec), inline-only for `none`.
  - No verbatim copy of upstream obra/Superpowers wording — all text must be original.
  - **Acceptance check**: `go test -run TestSkillFrontmatterIsLintClean ./internal/assets/...` passes for `systematic-debugging`.

- [x] **1.2** Create `internal/assets/skills/systematic-debugging/root-cause-tracing.md`
  - Content: backward-tracing technique — observe symptom → find immediate cause → ask "what called this with the bad value?" → trace to origin → fix at source.
  - Include: "add instrumentation BEFORE the dangerous operation" pattern (log with `stderr`, capture with `2>&1`); bisection approach for state-pollution discovery.
  - Non-empty, original wording (not verbatim from obra/Superpowers Appendix B).
  - **Acceptance check**: embedded file readable and non-empty via `go test ./internal/assets/...` embed walk assertions.

- [x] **1.3** Create `internal/assets/skills/systematic-debugging/defense-in-depth.md`
  - Content: post-fix multi-layer validation — (1) entry-point validation, (2) business-logic validation, (3) environment guards (e.g., refuse dangerous ops outside test temp dir), (4) debug instrumentation. Goal: make the bug structurally impossible, not just fixed.
  - Non-empty, original wording (not verbatim from Appendix C).
  - **Acceptance check**: embedded file readable and non-empty.

- [x] **1.4** Create `internal/assets/skills/systematic-debugging/condition-based-waiting.md`
  - Content: for flaky/timing bugs, replace `sleep`/arbitrary timeout with condition polling (poll actual condition, add max-timeout safety net). Short technique note.
  - Non-empty, original wording.
  - **Acceptance check**: embedded file readable and non-empty.

- [x] **1.5** Create `internal/assets/skills/systematic-debugging/references/debug-report-format.md`
  - Content: the `## Debug Report` envelope template — fields: target, mode (inline|delegated), SDD change name or "none", Status (exactly one of: `RESOLVED`, `RESOLVED (external)`, `ESCALATED`), Root cause paragraph, Evidence (repro steps + key trace + instrumentation output), Fix (failing test path + single source change + defense-in-depth layers), Verification (target test + full suite + build/type-check), Fix attempts count, Skill Resolution.
  - ESCALATED variant must include: architectural question + options for the human.
  - Must be referenced from `SKILL.md` Output Contract section.
  - **Acceptance check**: `inject_test.go` embed assertions pass; `SKILL.md` references section links this file.

---

## Phase 2: Go Registration

> **TDD note**: `presets_test.go` will turn RED after the `foundationSkills` append because the golden snapshot is stale. That is expected — RED is the correct state after 2.2. Fix it in 2.3 (golden regen). `inject_test.go` (`TestBundledSkillsAreEmbedded`) should auto-cover the new skill once the files exist from Phase 1.

- [x] **2.1** Add `SkillSystematicDebugging SkillID = "systematic-debugging"` to the `SkillID` const block in `internal/model/types.go`, after `SkillWorkUnitCommits` (line 89). Preserve gofmt alignment.
  - **Acceptance check**: `go build ./internal/model/...` compiles with zero errors; const value equals directory basename `"systematic-debugging"`.

- [x] **2.2** Append `model.SkillSystematicDebugging,` to `foundationSkills` slice in `internal/components/skills/presets.go`, after `model.SkillWorkUnitCommits` (line 31).
  - Do NOT add to `sddSkills`.
  - **Acceptance check**: `go build ./internal/components/skills/...` compiles; `go test -run TestSkillsForPreset ./internal/components/skills/...` turns RED on stale golden (expected RED — proceed to 2.3).

- [x] **2.3** Regenerate golden snapshot: run `go test -run TestGoldenConfigs -update ./internal/components/`
  - Rewrites `internal/testdata/golden/skills-presets.json`.
  - Verify the regenerated file contains `"systematic-debugging"` in the foundation skills list.
  - **Acceptance check**: `go test ./internal/components/...` passes GREEN (no `-update` flag) after regen; `"systematic-debugging"` present in `internal/testdata/golden/skills-presets.json`.

---

## Phase 3: Orchestrator Model Rows

> **TDD note**: No automated test covers orchestrator file content. Manual verification is the check. Scope is strictly the 7 files with the `<!-- gentle-ai:sdd-model-assignments -->` sentinel — the 5 untagged orchestrators (`codex`, `gemini`, `hermes`, `kimi`, `qwen`) must NOT be modified.

- [x] **3.1** Add 2 rows to `internal/assets/claude/sdd-orchestrator.md` — inside the sentinel block, between the `sdd-archive` row and the `default` row:
  ```
  | systematic-debugging-investigate | opus   | Root-cause investigation (Phases 1–3) |
  | systematic-debugging-fix         | sonnet | Single-change source fix (Phase 4)    |
  ```
  - **Acceptance check**: file contains both rows; `default` row remains last in the table.

- [x] **3.2** Same 2-row edit to `internal/assets/generic/sdd-orchestrator.md`.
  - **Acceptance check**: both rows present; sentinel intact.

- [x] **3.3** Same 2-row edit to `internal/assets/cursor/sdd-orchestrator.md`.
  - **Acceptance check**: both rows present; sentinel intact.

- [x] **3.4** Same 2-row edit to `internal/assets/windsurf/sdd-orchestrator.md`.
  - **Acceptance check**: both rows present; sentinel intact.

- [x] **3.5** Same 2-row edit to `internal/assets/antigravity/sdd-orchestrator.md`.
  - **Acceptance check**: both rows present; sentinel intact.

- [x] **3.6** Same 2-row edit to `internal/assets/kiro/sdd-orchestrator.md`.
  - **Acceptance check**: both rows present; sentinel intact.

- [x] **3.7** Same 2-row edit to `internal/assets/opencode/sdd-orchestrator.md`.
  - **Acceptance check**: both rows present; sentinel intact.

---

## Phase 4: Full Verification Pass

- [x] **4.1** Run `go test ./internal/assets/...` — confirms `TestSkillFrontmatterIsLintClean` passes for `systematic-debugging` and embedded file walk finds all 5 files (SKILL.md + 3 technique files + `references/debug-report-format.md`).
  - **Acceptance check**: zero failures; no "file not found" errors from the walk.

- [x] **4.2** Run `go test ./internal/components/skills/...` — confirms `presets_test.go` and `inject_test.go` pass. Specifically: `TestInjectCopiesNonSDDSkillReferences` behavior (inject copies `references/` subdirectory) works for `systematic-debugging` if a similar test is added, or confirm the existing recursive copy logic covers it.
  - **If `inject_test.go` does NOT already assert the `references/` subdir for `systematic-debugging`**: add an explicit check — `TestInjectWritesSystematicDebuggingReferencesSubdir` — that calls `Inject()` with `model.SkillSystematicDebugging` and asserts `~/.claude/skills/systematic-debugging/references/debug-report-format.md` exists and is non-empty. This satisfies spec requirement "References subdirectory copies on install".
  - **Acceptance check**: `go test ./internal/components/skills/...` GREEN; `references/debug-report-format.md` asserted present on install.

- [x] **4.3** Run `go test ./internal/components/...` — confirms `TestGoldenConfigs` passes (golden snapshot matches regenerated file containing `"systematic-debugging"`).
  - **Acceptance check**: zero test failures.

- [x] **4.4** Run `go test ./...` — full suite green.
  - **Acceptance check**: zero failures, zero compilation errors, zero vet issues.

- [x] **4.5** Confirm `internal/assets/codex/sdd-orchestrator.md`, `internal/assets/gemini/sdd-orchestrator.md`, `internal/assets/hermes/sdd-orchestrator.md`, `internal/assets/kimi/sdd-orchestrator.md`, `internal/assets/qwen/sdd-orchestrator.md` do NOT contain `systematic-debugging-investigate` or `systematic-debugging-fix`.
  - **Acceptance check**: `grep -l systematic-debugging-investigate internal/assets/*/sdd-orchestrator.md` lists exactly 7 files (claude, generic, cursor, windsurf, antigravity, kiro, opencode) — not the 5 untagged ones.

---

## Implementation Order and Parallelism

```
Phase 1 (tasks 1.1–1.5) → Phase 2 (2.1 → 2.2 → 2.3) → Phase 3 (3.1–3.7) → Phase 4 (4.1–4.5)
                                                                ↑
                                               3.1–3.7 can run in parallel with each other
                                               but depend on Phase 2 completing (for a clean build)
```

- Tasks 1.1–1.5 can be written in parallel (no inter-dependency among the 5 files), but 1.1 (`SKILL.md`) must satisfy the frontmatter linter before Phase 2 starts.
- Tasks 2.1 and 2.2 are sequential (const must exist before slice append compiles). Task 2.3 must follow 2.2.
- Tasks 3.1–3.7 are independent of each other and can be applied in any order; do all 7 before Phase 4.
- Phase 4 is a verification-only phase — no new code, run after all prior phases are done.

---

## Spec Requirements Coverage

| Requirement | Covered by |
|-------------|------------|
| Skill Placement and Embedding (5 files, `references/`) | 1.1–1.5, 4.1 |
| Go Registration — SkillID Const | 2.1 |
| Go Registration — foundationSkills Preset | 2.2 |
| Golden Snapshot Regenerated | 2.3, 4.3 |
| Frontmatter Validity | 1.1, 4.1 |
| Iron Law Present | 1.1 |
| Four-Phase Method | 1.1 |
| 3-Fixes Terminal Gate (ESCALATED) | 1.1 |
| Output Contract — Debug Report Envelope | 1.1, 1.5 |
| SDD Persistence Hook | 1.1 |
| Delegation Contract for Complex Bugs | 1.1 |
| Model Registration in Orchestrators | 3.1–3.7, 4.5 |
| Attribution and License | 1.1 |
| Full Test Suite Green | 4.1–4.4 |
| References subdirectory copies on install | 4.2 |
