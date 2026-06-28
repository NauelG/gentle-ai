# Spec: systematic-debugging

> **Change**: `systematic-debugging`
> **Artifact store**: openspec + engram (`sdd/systematic-debugging/spec`)
> **Language**: English (gentle-ai artifact convention)

---

## Purpose

Define the behavioral requirements for the `systematic-debugging` bundled skill — a standalone, user-invocable root-cause-first debugging discipline that integrates with gentle-ai's SDD/Engram machinery. This is a NEW capability with no pre-existing spec to delta against.

---

## Requirements

### Requirement: Skill Placement and Embedding

The skill files MUST reside under `internal/assets/skills/systematic-debugging/` (the embedded, shipped catalog — NOT the top-level `skills/` directory). The directory MUST contain exactly 5 files: `SKILL.md`, `root-cause-tracing.md`, `defense-in-depth.md`, `condition-based-waiting.md`, and `references/debug-report-format.md`. The Go embed glob (`//go:embed all:skills` in `internal/assets/assets.go`) MUST pick up all 5 files including the `references/` subdirectory. The skill MUST install to the correct skill directory on `gentle-ai install` / `gentle-ai sync`.

#### Scenario: All 5 files present under embedded path

- GIVEN the change has been applied
- WHEN `go test ./internal/assets/...` runs `inject_test.go` assertions
- THEN `internal/assets/skills/systematic-debugging/SKILL.md` is readable and non-empty
- AND `internal/assets/skills/systematic-debugging/root-cause-tracing.md` is readable and non-empty
- AND `internal/assets/skills/systematic-debugging/defense-in-depth.md` is readable and non-empty
- AND `internal/assets/skills/systematic-debugging/condition-based-waiting.md` is readable and non-empty
- AND `internal/assets/skills/systematic-debugging/references/debug-report-format.md` is readable and non-empty

#### Scenario: References subdirectory copies on install

- GIVEN the change has been applied and `inject.go` supports recursive directory copy
- WHEN `gentle-ai install` runs for the Claude adapter
- THEN `~/.claude/skills/systematic-debugging/SKILL.md` exists on disk
- AND `~/.claude/skills/systematic-debugging/references/debug-report-format.md` exists on disk and is non-empty

---

### Requirement: Go Registration — SkillID Constant

`internal/model/types.go` MUST define `SkillSystematicDebugging SkillID = "systematic-debugging"`. The string value MUST equal the directory basename exactly.

#### Scenario: Constant value and type

- GIVEN the model package is compiled after the change
- WHEN `SkillSystematicDebugging` is accessed
- THEN its type is `SkillID` and its string value equals `"systematic-debugging"`

---

### Requirement: Go Registration — foundationSkills Preset

`internal/components/skills/presets.go` MUST append `model.SkillSystematicDebugging` to the `foundationSkills` slice. It MUST NOT appear in `sddSkills` or any other slice. After the append, `presets_test.go` MUST pass without modification other than the golden snapshot regeneration.

#### Scenario: Skill appears in foundationSkills

- GIVEN the change has been applied
- WHEN `go test ./internal/components/...` runs `presets_test.go`
- THEN the test reports `SkillSystematicDebugging` is present in the `foundationSkills` preset
- AND it is absent from `sddSkills`

---

### Requirement: Golden Snapshot Regenerated

`internal/testdata/golden/skills-presets.json` MUST be regenerated via `go test -run TestGoldenConfigs -update ./internal/components/` after the preset change. The regenerated file MUST include `"systematic-debugging"` in the foundation skills list. `go test ./...` MUST pass without the `-update` flag after regeneration.

#### Scenario: Golden test passes without update flag

- GIVEN the golden file has been regenerated after adding `SkillSystematicDebugging` to `foundationSkills`
- WHEN `go test ./...` is run without `-update`
- THEN `TestGoldenConfigs` passes
- AND the golden file contains `"systematic-debugging"` in the foundation tier entry

---

### Requirement: Frontmatter Validity

`SKILL.md` MUST contain a valid YAML frontmatter block at the top of the file. The following constraints MUST all hold:

- `name` equals `"systematic-debugging"` (the directory basename)
- `description` is a quoted single-line scalar ≤160 characters, starting with `"Trigger:"`
- `user-invocable: true` is present as a top-level key
- `license: MIT` is present
- `metadata.author` contains attribution referencing obra/Superpowers and Jesse Vincent
- No frontmatter keys are present outside the allowlist (`name`, `description`, `license`, `user-invocable`, `metadata`)
- `delegate_only` MUST NOT be present

#### Scenario: Frontmatter linter accepts the new skill

- GIVEN `internal/assets/skills/systematic-debugging/SKILL.md` carries the required frontmatter
- WHEN `go test ./internal/assets/...` runs `skills_frontmatter_test.go`
- THEN `TestSkillFrontmatterIsLintClean` passes with zero failures for `systematic-debugging`
- AND the `description` field is ≤160 characters (validated by the linter)
- AND `user-invocable: true` is present and accepted

#### Scenario: name matches directory basename

- GIVEN the SKILL.md frontmatter is parsed
- WHEN the `name` field is read
- THEN it equals `"systematic-debugging"` exactly

---

### Requirement: Iron Law Present

`SKILL.md` MUST contain an explicit, prominently placed Iron Law statement that prohibits applying or proposing any fix before Phase 1 (Root-Cause Investigation) is complete. The statement MUST make clear that Phase-1 completion is a hard gate — not a recommendation.

#### Scenario: Iron Law is present and unambiguous

- GIVEN `SKILL.md` is read
- WHEN its content is scanned
- THEN it contains a section or callout stating that fixes MUST NOT be proposed or applied before Phase 1 is complete
- AND the gate is stated as absolute (not advisory)

---

### Requirement: Four-Phase Method

`SKILL.md` MUST define exactly 4 named phases in order:

1. **Phase 1 — Root-Cause Investigation**: read errors completely, reproduce consistently, inspect recent changes, add diagnostic instrumentation at component boundaries, trace data flow backward to the origin.
2. **Phase 2 — Pattern Analysis**: find working analogues in the codebase, list every difference between working and broken.
3. **Phase 3 — Hypothesis and Test**: state one hypothesis, make the minimal change to test it; do NOT stack fixes.
4. **Phase 4 — Root-Cause Fix**: write a failing test first, implement one fix at source, verify no regressions, add defense-in-depth.

Phase 1 MUST be designated as the gate that all other phases depend on. The skill MUST reference the supporting technique files (`root-cause-tracing.md`, `defense-in-depth.md`, `condition-based-waiting.md`) from the relevant phases.

#### Scenario: All four phases present in order

- GIVEN `SKILL.md` is read
- WHEN its content is parsed for phase headings or numbered steps
- THEN all four phases are present in order (Investigate → Pattern → Hypothesis/Test → Root-Cause Fix)
- AND Phase 1 is explicitly marked as the prerequisite gate for all subsequent phases

#### Scenario: Technique files referenced

- GIVEN `SKILL.md` is read
- WHEN its content is scanned for cross-references
- THEN `root-cause-tracing.md` is referenced (at minimum in Phase 1 or Phase 4)
- AND `defense-in-depth.md` is referenced (at minimum in Phase 4)
- AND `condition-based-waiting.md` is referenced or linked from the skill

---

### Requirement: 3-Fixes Terminal Gate (ESCALATED)

`SKILL.md` MUST state that after 3 failed fix attempts the agent MUST STOP and enter the `ESCALATED` terminal state. Fix attempt #4 MUST NOT be attempted silently. The ESCALATED state requires the agent to surface the architectural question to the human and present options. This gate MUST be present in both the Hard Rules and the Decision Gates sections (or equivalents).

#### Scenario: ESCALATED gate triggers at attempt 3

- GIVEN a debugging session where the first 3 fix attempts have all failed
- WHEN the agent evaluates whether to attempt fix #4
- THEN the agent MUST NOT proceed with fix #4
- AND it MUST emit the ESCALATED terminal state in its debug report
- AND it MUST surface an architectural question and options to the human

#### Scenario: ESCALATED gate is present in skill body

- GIVEN `SKILL.md` is read
- WHEN its content is scanned
- THEN it contains a statement that 3 failed fixes triggers ESCALATED
- AND it states that fix #4 MUST NOT be attempted silently

---

### Requirement: Output Contract — Debug Report Envelope

Every completed invocation of the skill MUST produce a `## Debug Report` section. The report MUST include:

- Target identifier
- Mode (`inline` or `delegated`)
- SDD change name (or `"none"`)
- **Status** with exactly one of three terminal values: `RESOLVED`, `RESOLVED (external)`, or `ESCALATED`
- Root cause paragraph (WHAT and WHY, at the source — not the symptom)
- Evidence (repro steps, key stack/data-flow trace, instrumentation output)
- Fix (failing test path, single source change, defense-in-depth layers added)
- Verification (target test result, full suite result, build/type-check result)
- Fix attempts count
- Skill Resolution field

The format MUST be specified in `references/debug-report-format.md` and referenced from `SKILL.md`.

#### Scenario: Report produced on RESOLVED outcome

- GIVEN the agent completes investigation and a fix passes all tests
- WHEN the debug session ends
- THEN the agent emits a `## Debug Report` block
- AND Status equals `RESOLVED`
- AND Root cause describes the source cause (not the symptom)
- AND Fix section lists the test path and source-level change
- AND Verification section shows all tests passed

#### Scenario: Report produced on ESCALATED outcome

- GIVEN the agent has attempted 3 fixes and all have failed
- WHEN the agent enters the ESCALATED terminal state
- THEN the debug report Status equals `ESCALATED`
- AND the Fix attempts count equals 3
- AND the report contains an architectural question and options for the human

#### Scenario: Report produced on RESOLVED (external) outcome

- GIVEN investigation confirms the root cause is external (timing, environment, third-party)
- WHEN the agent documents the cause and adds appropriate handling
- THEN Status equals `RESOLVED (external)`
- AND the report includes the external cause explanation and the handling added (retry/timeout/monitoring)

---

### Requirement: SDD Persistence Hook

When the skill is invoked inside an active SDD change, it MUST persist the `## Debug Report` artifact to the active artifact store using topic key `sdd/{change-name}/debug-{n}` (where `n` is the sequential debug-report number for that change). For `engram` and `openspec` modes, the report MUST be persisted before the skill returns. For `hybrid` mode, BOTH engram and openspec persistence MUST occur. For `none` mode, the report MUST be returned inline only — no persistence calls are made. After persistence, the skill MUST hand the confirmed root cause back to `apply-progress` and `verify` artifacts of the same change.

#### Scenario: Debug report persisted in engram mode during active SDD change

- GIVEN the skill is invoked while `sdd/{change-name}/apply-progress` exists in engram
- WHEN the debug session reaches a terminal state (any of the three)
- THEN `mem_save` is called with `topic_key: "sdd/{change-name}/debug-1"` (or `debug-n` for subsequent calls)
- AND the root cause finding is appended to or referenced in `apply-progress`

#### Scenario: No persistence when artifact store is none

- GIVEN the artifact store mode is `none`
- WHEN the debug session reaches a terminal state
- THEN no `mem_save` call is made and no openspec file is written
- AND the `## Debug Report` is returned inline in the response

#### Scenario: No SDD context — skill runs standalone

- GIVEN no active SDD change is detected (no `apply-progress` artifact exists)
- WHEN the skill is invoked
- THEN it runs the full 4-phase method and returns the debug report inline
- AND it does NOT attempt to write any SDD artifact

---

### Requirement: Delegation Contract for Complex Bugs

For multi-component, deep-stack, or flaky bugs, `SKILL.md` MUST specify that the orchestrator delegates a fresh-context investigation sub-agent. The sub-agent MUST run only Phases 1–3 (Investigation, Pattern, Hypothesis) and return a structured root-cause finding. The sub-agent MUST NOT apply the fix. The fix (Phase 4) is applied by the orchestrator or a separate fix sub-agent from the confirmed root cause. The investigation sub-agent model MUST be `opus`. The fix sub-agent model MUST be `sonnet`. Omitting `model` in the Agent call is invalid per the mandatory model gate.

#### Scenario: Single-component shallow bug — inline

- GIVEN a failing test that is isolated to one package and the stack trace is shallow
- WHEN the skill evaluates the delegation gate
- THEN the agent investigates inline (no sub-agent delegation)
- AND proceeds through all 4 phases in the same context

#### Scenario: Multi-component bug — delegates investigation

- GIVEN a bug that spans multiple packages or involves a deep call stack
- WHEN the skill evaluates the delegation gate
- THEN the orchestrator launches one investigation sub-agent with model `opus`
- AND the sub-agent receives the repro, failing target, relevant skill paths, and SDD context
- AND the sub-agent runs only Phases 1–3 and returns a root-cause finding
- AND the sub-agent does NOT apply any fix

#### Scenario: Fix applied separately after delegated investigation

- GIVEN an investigation sub-agent has returned a confirmed root cause
- WHEN the orchestrator proceeds to Phase 4
- THEN the fix is applied inline or via a dedicated fix sub-agent with model `sonnet`
- AND the fix is NOT applied before the root cause is confirmed

---

### Requirement: Model Registration in Orchestrators

Two model-assignment rows MUST be added to all 7 orchestrator files that carry the `<!-- gentle-ai:sdd-model-assignments -->` sentinel (`claude/sdd-orchestrator.md`, `generic/sdd-orchestrator.md`, `cursor/sdd-orchestrator.md`, `windsurf/sdd-orchestrator.md`, `antigravity/sdd-orchestrator.md`, `kiro/sdd-orchestrator.md`, `opencode/sdd-orchestrator.md`). The rows MUST be:

- `systematic-debugging-investigate` → `opus`
- `systematic-debugging-fix` → `sonnet`

The 5 orchestrators WITHOUT the sentinel (`codex`, `gemini`, `hermes`, `kimi`, `qwen`) MUST NOT receive the rows. Omitting `model` in an Agent call referencing these keys remains invalid.

#### Scenario: Both rows present in all 7 tagged orchestrators

- GIVEN the change has been applied
- WHEN each of the 7 tagged `sdd-orchestrator.md` files is read
- THEN it contains a row assigning `systematic-debugging-investigate` to `opus`
- AND it contains a row assigning `systematic-debugging-fix` to `sonnet`

#### Scenario: Untagged orchestrators are not modified

- GIVEN the change has been applied
- WHEN the 5 untagged orchestrator files (`codex`, `gemini`, `hermes`, `kimi`, `qwen`) are read
- THEN none of them contains `systematic-debugging-investigate` or `systematic-debugging-fix` rows

---

### Requirement: Attribution and License

`SKILL.md` frontmatter MUST carry `license: MIT`. The `metadata.author` field MUST include the fork author's handle AND explicit attribution to obra/Superpowers (Jesse Vincent, MIT). The `SKILL.md` body MUST also contain a prose credit line attributing the method to obra/Superpowers. No section of the skill files MUST be a verbatim copy of the upstream obra/Superpowers `SKILL.md` — all wording MUST be original (adapted, not copied).

#### Scenario: MIT license and attribution in frontmatter

- GIVEN `SKILL.md` frontmatter is parsed
- WHEN the `license` and `metadata.author` fields are read
- THEN `license` equals `"MIT"`
- AND `metadata.author` contains both the fork author's handle and a reference to obra/Superpowers or Jesse Vincent

#### Scenario: Body credit line present

- GIVEN `SKILL.md` body (below the closing `---`) is read
- WHEN the content is scanned
- THEN it contains a credit line referencing obra/Superpowers or Jesse Vincent

#### Scenario: No verbatim upstream copy

- GIVEN the completed `SKILL.md` and its technique files
- WHEN each file's content is compared to the upstream obra/Superpowers `systematic-debugging` SKILL.md
- THEN no paragraph or multi-sentence block is an unmodified copy of the upstream source

---

### Requirement: Full Test Suite Green

After all changes are applied, `go test ./...` MUST pass. The following test files MUST pass individually:

- `internal/assets/skills_frontmatter_test.go` — frontmatter lint
- `internal/components/skills/presets_test.go` — preset membership
- `internal/testdata/golden/` via `TestGoldenConfigs` — golden snapshot
- `internal/components/skills/inject_test.go` — embed and install coverage

#### Scenario: go test ./... green after change

- GIVEN all 5 skill files are written, the SkillID const is added, foundationSkills is updated, the golden snapshot is regenerated, and the 7 orchestrators are updated
- WHEN `go test ./...` is run
- THEN all tests pass with zero failures and zero compilation errors

---

## Out of Scope

- Replacing `verify` or `judgment-day` (complementary, not a substitute).
- Language/stack-specific debugger tooling (methodology content only).
- Automatic fix application without the human gate.
- Promoting `systematic-debugging` to a formal `sdd-debug` DAG phase (deferred to v2).
- Adding model rows to the 5 untagged orchestrators (`codex`, `gemini`, `hermes`, `kimi`, `qwen`).

---

## References

- Proposal: `openspec/changes/systematic-debugging/proposal.md` / engram `sdd/systematic-debugging/proposal`
- Exploration: `openspec/changes/systematic-debugging/exploration.md`
- Design source: `/Users/gnaue/GIT/PERSONAL/gentle-ai/SPEC.md`
- Upstream method: obra/Superpowers `skills/systematic-debugging/` (MIT, Jesse Vincent)
- Precedent skill: `internal/assets/skills/judgment-day/SKILL.md`
- Frontmatter linter: `internal/assets/skills_frontmatter_test.go`
- Preset test: `internal/components/skills/presets_test.go`
- Golden test: `internal/testdata/golden/skills-presets.json`
