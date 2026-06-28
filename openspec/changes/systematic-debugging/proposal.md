# Add `systematic-debugging` skill — root-cause discipline integrated with SDD

## Summary

Add a standalone, user-invocable `systematic-debugging` skill that enforces root-cause-first debugging and wires the result into gentle-ai's SDD/Engram machinery. Ship it as a bundled `foundationSkills` member, mirroring the `judgment-day` shape (no `delegate_only`, no DAG phase this iteration).

## Motivation

gentle-ai covers the **build** lifecycle (`explore → archive`) and the **review** lifecycle (`judgment-day`), but not the **debugging moment**. When a bug surfaces mid-`apply` — failing test, regression, flaky behavior — the agent defaults to symptom-patching and guess-and-check: exactly what the rest of gentle-ai is built to prevent. SDD makes the agent converge before coding; this skill makes it understand before fixing. The SDD/Engram integration (a persisted `debug-report` handed back to `apply`/`verify`) is the gentle-ai-native differentiator over the upstream obra/Superpowers original.

## Proposed changes (in scope)

- New bundled skill `internal/assets/skills/systematic-debugging/`: `SKILL.md`, `root-cause-tracing.md`, `defense-in-depth.md`, `condition-based-waiting.md`, `references/debug-report-format.md`.
- Register `SkillSystematicDebugging SkillID = "systematic-debugging"` in `internal/model/types.go`.
- Append the const to `foundationSkills` in `internal/components/skills/presets.go`.
- Regenerate `internal/testdata/golden/skills-presets.json` via `go test -run TestGoldenConfigs -update ./internal/components/`.
- Add 2 model-assignment rows — `systematic-debugging-investigate` → `opus`, `systematic-debugging-fix` → `sonnet` — to ALL 7 orchestrators carrying `<!-- gentle-ai:sdd-model-assignments -->` (`claude`, `generic`, `cursor`, `windsurf`, `antigravity`, `kiro`, `opencode`).

## Approach

**Shape A — standalone user-invocable** (exploration recommendation; SPEC §8 default). `user-invocable: true`, no `delegate_only`. SDD hooks live inside the skill: when invoked in an active change it reads `_shared/sdd-status-contract.md`, persists a `debug-report` to topic `sdd/{change}/debug-{n}`, and hands the confirmed root cause to `apply-progress`/`verify`. The `debug-report` is a light cross-cutting artifact, NOT a DAG state node. Rationale: `judgment-day` is the exact precedent for a cross-cutting discipline skill; Approach B (`sdd-debug` delegate-only DAG phase) would force conditional routing into 7 orchestrators and is deferred to a possible v2.

## Affected packages

| Area | Impact | Description |
|------|--------|-------------|
| `internal/assets/skills/systematic-debugging/` | New | 5 skill files |
| `internal/model/types.go` | Modified | New `SkillID` const |
| `internal/components/skills/presets.go` | Modified | `foundationSkills` append |
| `internal/testdata/golden/skills-presets.json` | Regen | Golden snapshot |
| `internal/assets/{claude,generic,cursor,windsurf,antigravity,kiro,opencode}/sdd-orchestrator.md` | Modified | 2 model rows × 7 |

## Non-goals

- Replacing `verify` or `judgment-day` (complementary, not a substitute).
- Language/stack-specific debugger tooling (methodology only).
- Auto-fixing without the human gate (3+ failed fixes → `ESCALATED`; never fix #4 silently).
- Becoming a formal `sdd-debug` DAG phase in this iteration (deferred to v2).

## Acceptance criteria

- [ ] Skill at `internal/assets/skills/systematic-debugging/` (the bundled `//go:embed` catalog, NOT top-level `skills/`); valid frontmatter; quoted single-line `description` ≤160 chars containing `Trigger:`.
- [ ] 3 technique files + `references/debug-report-format.md`.
- [ ] Iron Law + 3-fixes→`ESCALATED` gate present and unambiguous.
- [ ] Go registration: `SkillID` const + `foundationSkills` append.
- [ ] Golden snapshot regenerated.
- [ ] 2 model rows (`systematic-debugging-investigate`→opus, `systematic-debugging-fix`→sonnet) in all 7 tagged orchestrators.
- [ ] License MIT + attribution to obra/Superpowers (Jesse Vincent) in frontmatter metadata AND a body credit line.
- [ ] No verbatim copy of the upstream `SKILL.md` — wording original.
- [ ] `go test ./...` green (`skills_frontmatter_test.go`, `presets_test.go`, `golden_test.go`, `inject_test.go`).

## Risks

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Exceeds 400-line review budget (~500–530 lines) | High | `size:exception` required; delivery strategy is `single-pr` — confirm exception before `sdd-apply`. |
| Golden snapshot drifts on preset ordering | Med | Re-run `-update` immediately before apply if ordering changes. |
| `description` over 160 chars | Med | Corrected SPEC value is 159 chars (verified); implementer re-counts before commit. |
| Attribution convention break | Low | Every shipped skill uses `author: gentleman-programming`; this uses `author: NauelG (method adapted from obra/Superpowers, MIT — Jesse Vincent)` + body credit. User-approved for the fork; flag for maintainer at PR. |

## Issue-first / PR note

CONTRIBUTING requires an approved GitHub issue (`Closes #N`) before the PR, and `size:exception` for diffs over 400 lines. `ISSUE.md` exists locally as the motivation draft, but a real GitHub issue MUST be opened and approved before opening the PR. The PR must also carry the `size:exception` label/confirmation.

## Rollback plan

Atomic, additive change. To revert: delete `internal/assets/skills/systematic-debugging/`, remove the `SkillID` const, drop the `foundationSkills` entry, regenerate the golden snapshot, and remove the 2 model rows from the 7 orchestrators. No data migration, no runtime state, no public API change.

## Capabilities

### New Capabilities
- `systematic-debugging`: a bundled root-cause-first debugging discipline skill with a 4-phase method, terminal states (`RESOLVED`/`RESOLVED (external)`/`ESCALATED`), an SDD-persisted `debug-report` output contract, and a delegation contract for multi-component investigation.

### Modified Capabilities
- None.

## Dependencies

- Existing skill-registry refresh (`gentle-ai skill-registry refresh`) and golden-test tooling. No external dependencies.
