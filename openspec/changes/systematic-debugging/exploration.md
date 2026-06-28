# Exploration: systematic-debugging

> SDD exploration artifact. Inputs: `ISSUE.md`, `SPEC.md` (corrected). Backend: openspec + engram (`sdd/systematic-debugging/explore`).
> Language: English (gentle-ai artifact convention).

## Current State

gentle-ai covers the full build lifecycle (`sdd-explore` → `sdd-archive`) and the review lifecycle (`judgment-day`). The gap is the **debugging moment**: when something breaks mid-`apply` — a failing test, a regression, flaky behavior — there is no skill that enforces discipline. The agent falls back to symptom-patching (change a line, re-run, bundle "while I'm here" edits) — exactly the behavior the rest of gentle-ai is designed to prevent.

`systematic-debugging` fills this gap by enforcing root-cause-first investigation, with SDD/Engram integration as the gentle-ai-native differentiator over the upstream obra/Superpowers original.

## Affected Areas

| File | Why affected | Kind |
|------|-------------|------|
| `internal/assets/skills/systematic-debugging/SKILL.md` | Primary skill file | new |
| `internal/assets/skills/systematic-debugging/root-cause-tracing.md` | Technique file | new |
| `internal/assets/skills/systematic-debugging/defense-in-depth.md` | Technique file | new |
| `internal/assets/skills/systematic-debugging/condition-based-waiting.md` | Technique file | new |
| `internal/assets/skills/systematic-debugging/references/debug-report-format.md` | Output-contract template | new |
| `internal/model/types.go` | Add `SkillSystematicDebugging SkillID = "systematic-debugging"` | edit |
| `internal/components/skills/presets.go` | Append to `foundationSkills` slice | edit |
| `internal/testdata/golden/skills-presets.json` | Regenerate via `go test -run TestGoldenConfigs -update ./internal/components/` | regen |
| `internal/assets/{claude,generic,cursor,windsurf,antigravity,kiro,opencode}/sdd-orchestrator.md` | Add 2 model-assignment rows (7 files carry the `<!-- gentle-ai:sdd-model-assignments -->` sentinel) | edit |

**Verified facts:**
- Shipped skills are embedded from `internal/assets/skills/` (`//go:embed all:skills` in `internal/assets/assets.go`; injected via `internal/components/skills/inject.go`). Top-level `skills/` holds repo-local contributor variants only — NOT shipped.
- Only 7 of 12 orchestrators carry the model-assignment sentinel. The other 5 (`codex`, `gemini`, `hermes`, `kimi`, `qwen`) do not — rows go into the 7 only.
- `judgment-day` lives in `sddSkills` (always installed); `systematic-debugging` belongs in `foundationSkills` (recommended tier) — it is a discipline skill, not an SDD-phase executor.
- Frontmatter `description` must be a quoted single-line scalar ≤160 chars containing `Trigger:` — enforced by `internal/assets/skills_frontmatter_test.go`. CI gates: `skills_frontmatter_test.go`, `presets_test.go`, `golden_test.go`, `inject_test.go`. Test command `go test ./...`; `strict_tdd` is ON.

## Approaches

| Approach | Shape | Pros | Cons | Effort |
|----------|-------|------|------|--------|
| **A — Standalone user-invocable** (SPEC §8 default) | `user-invocable: true`, no `delegate_only`; mirrors `judgment-day`. SDD hooks internal to the skill. | Usable anywhere (in/out of SDD); no DAG coupling; no orchestrator routing code; maintenance isolated; fits `foundationSkills`; precedent = `judgment-day`. | `debug-report` is not a first-class DAG state node unless later promoted. | Medium |
| **B — `sdd-debug` delegate-only DAG phase** | `delegate_only: true`; slots between `apply` and `verify`; orchestrator fires it on apply failure. | `debug-report` becomes a first-class DAG artifact; orchestrator can auto-fire. | Conditional routing logic in all 7 orchestrators; new node in `sdd-status-contract.md`; unusable outside SDD; forced ceremony for simple bugs; high maintenance. | High |

## Recommendation

**Ship Approach A.**

1. `judgment-day` is the exact precedent: a cross-cutting, user-invocable discipline skill that delegates work to fresh agents and has terminal states. `systematic-debugging` is its debugging counterpart and should share the shape.
2. SDD integration stays internal to the skill (reads `_shared/sdd-status-contract.md` when present, persists a `debug-{n}` artifact, hands the root cause to `apply-progress`/`verify`). DAG coupling cost is zero.
3. Approach B's conditional routing across 7 orchestrators is a maintenance hazard; every future orchestrator would need the gate. Approach A adds only 2 rows to the existing model table — the established extension point.
4. SPEC §8 explicitly recommends shipping the standalone skill first; the DAG phase is a future promotion path.
5. Non-phase model-table keys (`systematic-debugging-investigate`, `systematic-debugging-fix`) have direct precedent in `jd-judge-a`/`jd-judge-b`/`jd-fix-agent`.

## Resolved Open Questions (ISSUE.md)

1. **Shape**: Standalone user-invocable (A). DAG phase deferred.
2. **SDD coupling**: Light cross-cutting integration. `debug-report` topic key `sdd/{change}/debug-{n}` is defined in the skill's Output Contract and written by the skill, not by an orchestrator state machine. Formal DAG-artifact promotion is a v2 decision.
3. **Model assignment**: Add 2 rows to all 7 tagged orchestrators — `systematic-debugging-investigate` → `opus` (Phases 1–3), `systematic-debugging-fix` → `sonnet` (Phase 4). Omitting `model` remains invalid per the mandatory model gate.
4. **Naming**: Keep `systematic-debugging`. `sdd-debug` would imply a DAG phase (B); `debug-loop` is less searchable.

## Scope

**In scope:** 5 files under `internal/assets/skills/systematic-debugging/`; `SkillID` const; `foundationSkills` append; golden regen; 2 model rows × 7 orchestrators.

**Non-goals (from ISSUE):** replacing `verify`/`judgment-day`; language/stack-specific debugger tooling (methodology only); auto-fixing without the human gate (3+ failed fixes → ESCALATED, never fix #4 silently); becoming a formal DAG phase in this iteration.

## Risks

- **400-line budget**: estimated ~500–530 changed lines → `size:exception` candidate. Delivery strategy chosen: `single-pr` → `size:exception` will be required and must be confirmed before `sdd-apply`.
- **Golden regeneration**: mechanical CI gate; re-run if preset ordering changes before apply.
- **Description char budget**: corrected SPEC value is 159 chars (verified) — implementer must re-count before commit.
- **Attribution convention**: every shipped skill uses `author: gentleman-programming`; this change uses `author: NauelG (method adapted from obra/Superpowers, MIT — Jesse Vincent)` (user-approved for the fork; flag for maintainer at PR).

## Ready for Proposal

Yes. Open questions resolved, scope confirmed, affected files identified, recommended shape clear. Next phase: `sdd-propose`.
