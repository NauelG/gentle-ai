# Design: systematic-debugging — Root-Cause Discipline Skill

## Technical Approach

Ship a standalone, user-invocable bundled skill that mirrors `judgment-day` (no `delegate_only`, no DAG node) and folds SDD/Engram integration *inside* the skill body. The skill is purely declarative content under `internal/assets/skills/systematic-debugging/` (embedded via `//go:embed all:skills`), plus three mechanical Go touch-points: a `SkillID` const, a `foundationSkills` append, and a golden-snapshot regen. Behavioral wiring (model rows) is documentation appended to the 7 orchestrators carrying the `<!-- gentle-ai:sdd-model-assignments -->` sentinel. The `sdd-debug` DAG phase is explicitly deferred to v2. SDD coupling cost at the engine level is therefore ZERO — the skill reads `_shared/sdd-status-contract.md` and persists a cross-cutting `debug-{n}` artifact at runtime; no orchestrator routing, no new state node.

## Architecture Decisions

| Decision | Choice | Alternatives | Rationale |
|----------|--------|--------------|-----------|
| Shape | Standalone user-invocable (Shape A) | `sdd-debug` delegate-only DAG phase (B) | `judgment-day` is the exact precedent for a cross-cutting discipline skill. B forces conditional routing into 7 orchestrators + a new `sdd-status-contract.md` node + makes it unusable outside SDD. A adds only 2 model rows to the existing extension point. |
| Preset tier | `foundationSkills` | `sddSkills` | `sddSkills` is reserved for SDD-phase executors (always installed). `systematic-debugging` is a discipline skill usable anywhere, like the other `foundationSkills` members; it belongs in the "recommended" tier, not the mandatory SDD core. |
| Language Domain Contract section | INCLUDE it | Omit (judgment-day omits) | `judgment-day` omits it but `sdd-verify` includes it. This skill PRODUCES a persisted artifact (the debug-report) that enters the SDD store, so artifact-language discipline matters exactly as it does for `sdd-verify`. Precedent tips toward inclusion for artifact-producing skills. |
| SDD coupling | Light cross-cutting; `debug-{n}` artifact, NOT a DAG state node | First-class DAG artifact | The report is a side-channel handed back to `apply-progress`/`verify`, not a routing dependency. Promotion to a formal node is a v2 decision. |
| Attribution | `author: NauelG (method adapted from obra/Superpowers, MIT — Jesse Vincent)` in frontmatter + body credit line | Keep `author: gentleman-programming` | Honors the upstream MIT method while marking the fork authorship. Body credit repeats it because the new author convention is non-standard for this repo. |
| Model keys | `systematic-debugging-investigate`→opus, `systematic-debugging-fix`→sonnet | Single key; reuse `default` | Non-phase keys have direct precedent in `jd-judge-a`/`jd-fix-agent`. Investigation is reasoning-heavy (opus); fix is mechanical (sonnet). Omitting `model` stays invalid per the mandatory gate. |

## SKILL.md Section Architecture

Order mirrors `judgment-day` then absorbs the artifact-producing additions from `sdd-verify`:

1. **Frontmatter** — §3 of spec (see Attribution below).
2. **Language Domain Contract** — included (see decision above); copy the standard gentle-ai block.
3. **Activation Contract** — when to load; if inside an active change, read `skills/_shared/sdd-status-contract.md` first (`changeRoot`, `artifactPaths`, `applyProgress`, failing task).
4. **The Iron Law** — `NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.` Kept prominent as its own section (this is the soul; `judgment-day` has no equivalent, so it is an intentional addition).
5. **Hard Rules** — the 9 bullets from spec §4.4 (reproduce-first, one-hypothesis, TDD-covered fix, fix-at-source, defense-in-depth, 3-fix→ESCALATED counter, no-scope-widening, persist per store, resolve registry skills).
6. **Decision Gates** — the 8-row table from spec §4.5 (drives inline-vs-delegate and SDD handoff).
7. **Execution Steps** — the 4 phases from spec §4.6, in gentle-ai numbered-step voice.
8. **Red Flags & Rationalizations** — condensed two-table behavioral teeth (spec §4.7 / Appendix A), reworded.
9. **Output Contract** — points to `references/debug-report-format.md`; terminal states `RESOLVED` / `RESOLVED (external)` / `ESCALATED`.
10. **References** — links the 3 technique files + the report template.

Justification vs precedents: `judgment-day` = Activation → Hard Rules → Decision Gates → Execution Steps → Output → References. We keep that spine and ADD Language Domain Contract + Iron Law + Red Flags because (a) this skill writes an SDD artifact (like `sdd-verify`, which carries the Language block) and (b) the Iron Law + Red Flags are the irreducible discipline content with no `judgment-day` analog.

## The 5 Files & Linking

| File | Responsibility | Linked from |
|------|---------------|-------------|
| `SKILL.md` | Frontmatter + 10 sections above; the orchestration spine. | — |
| `root-cause-tracing.md` | Backward tracing technique: symptom → immediate cause → "who called this with the bad value?" → origin; stack-trace-before-the-op instrumentation; bisection polluter-finder. | Phase 1.5 + Hard Rule "fix at source" |
| `defense-in-depth.md` | Post-fix validation at every layer the bad data crossed: entry-point, business-logic, environment guard, debug instrumentation. | Phase 4.4 + Hard Rule "defense-in-depth" |
| `condition-based-waiting.md` | Flaky/timing fix: replace `sleep`/timeout with condition polling + max-timeout safety net. | Decision Gate "external cause" + Phase 1 (flaky) |
| `references/debug-report-format.md` | The Output Contract template (the `## Debug Report` envelope). | Output Contract section |

## SDD Integration Mechanics

```
SKILL.md (Activation Contract)
   │  invoked inside an active change?
   ▼
read skills/_shared/sdd-status-contract.md  ──▶  changeName, changeRoot,
   │                                              artifactPaths, applyProgress,
   │                                              failing task
   ▼
run Phases 1–4  ──▶  Debug Report (root cause + fix + verification)
   │
   ▼  persist per artifact store:
   ├─ engram   → mem_save topic `sdd/{change}/debug-{n}` (capture_prompt:false)
   ├─ openspec → write openspec/changes/{change}/debug-{n}.md
   ├─ hybrid   → BOTH
   └─ none     → inline only (no files, no mem_save)
   │
   ▼  hand confirmed root cause back to apply-progress / verify
```

- **Active-change detection**: read the status per `sdd-status-contract.md`. For `openspec`/`hybrid` prefer `gentle-ai sdd-status --json`; for `engram` resolve via `mem_search`+`mem_get_observation`. If no active change → `SDD change: none`, persist nothing, return inline.
- **`debug-{n}` topic key**: `{n}` is a monotonic counter per change. Compute by searching existing `sdd/{change}/debug-*` artifacts and incrementing the highest; first run = `debug-1`. Keeps multiple debug episodes per change without overwrite (distinct from upsert-style phase keys).
- **Handoff**: the confirmed root cause + fix path is summarized so the orchestrator can merge it into `apply-progress` or feed `verify`. The skill does NOT mutate `apply-progress` directly — it returns the report; the SDD flow consumes it (no DAG coupling).

## Delegation Mechanics

Driven by the Decision Gates table:

| Bug shape | Mode |
|-----------|------|
| Single-component, shallow | Inline (no sub-agent) |
| Multi-component / deep-stack / flaky | Delegate ONE fresh-context investigation sub-agent |

- **Orchestrator passes**: repro steps, failing target, relevant skill paths (resolved from registry, matched to target files), and SDD status context.
- **Sub-agent runs** Phases 1–3 in fresh context and returns a structured root-cause finding. It does NOT apply the fix.
- **Fix**: orchestrator or a dedicated fix sub-agent applies the single Phase-4 change.
- **Model gate**: investigation → `opus` (`systematic-debugging-investigate`), fix → `sonnet` (`systematic-debugging-fix`). Omitting `model` is invalid. Re-run tests after the fix before commit/done/session-summary (same discipline as `judgment-day` re-judge).
- **Context protocol**: orchestrator passes Engram context in the prompt; sub-agent saves significant findings via `mem_save` before returning.

## Registration Design

`internal/model/types.go` — append inside the `SkillID` const block (after `SkillWorkUnitCommits`, line 89), preserving gofmt alignment:

```go
	SkillSystematicDebugging SkillID = "systematic-debugging"
```

`internal/components/skills/presets.go` — append to `foundationSkills` (after `model.SkillWorkUnitCommits`, line 31):

```go
	model.SkillSystematicDebugging,
```

`foundationSkills` (not `sddSkills`) per the tier decision above. No change to `SkillsForPreset`/`AllSkillIDs` — they iterate the slices.

Golden regen: `go test -run TestGoldenConfigs -update ./internal/components/` rewrites `internal/testdata/golden/skills-presets.json`.

Tests that verify registration: `presets_test.go` (slice membership/ordering), `golden_test.go` (snapshot match), `skills_frontmatter_test.go` (the new SKILL.md frontmatter — quoted single-line `description` ≤160 chars containing `Trigger:`), `inject_test.go` (injection wiring).

## Model-Table Edit Design

Append 2 rows to the table inside the sentinel block, after the `sdd-archive` row and before `default` (so the `default` fallback stays last), in all 7 files:

```
| systematic-debugging-investigate | opus   | Root-cause investigation (Phases 1–3) |
| systematic-debugging-fix         | sonnet | Single-change source fix (Phase 4)    |
```

Anchor: between `<!-- gentle-ai:sdd-model-assignments -->` and `<!-- /gentle-ai:sdd-model-assignments -->`. Target files: `claude`, `generic`, `cursor`, `windsurf`, `antigravity`, `kiro`, `opencode` `sdd-orchestrator.md`. Only 7 because the other 5 (`codex`, `gemini`, `hermes`, `kimi`, `qwen`) lack the sentinel — editing them would have no consistent anchor and would drift.

## Attribution Design

- **Frontmatter**: `license: MIT`; `metadata.author: NauelG (method adapted from obra/Superpowers, MIT — Jesse Vincent)`.
- **Body credit line**: a short line in the References section (or directly under the Iron Law), e.g. *"Method adapted from obra/Superpowers `systematic-debugging` (Jesse Vincent, MIT); reimplemented and extended for gentle-ai SDD/Engram integration."*
- No verbatim copy of the upstream SKILL.md — all wording original.

## Testing Strategy (strict TDD)

| Layer | What | Approach |
|-------|------|----------|
| Frontmatter | New SKILL.md valid; `description` quoted, single-line, ≤160 chars, has `Trigger:` | `skills_frontmatter_test.go` (existing, auto-covers new dir) |
| Preset | `systematic-debugging` in `foundationSkills`, correct ordering | `presets_test.go` |
| Golden | Snapshot reflects new preset | `golden_test.go` (after `-update`) |
| Injection | Skill embeds + injects | `inject_test.go` |

Build/verify sequence: (1) add SkillID const + frontmatter → run `skills_frontmatter_test.go`; (2) append preset → run `presets_test.go` (RED on stale golden); (3) `go test -run TestGoldenConfigs -update ./internal/components/`; (4) `go test ./...` green; (5) `go vet ./...`.

## Rollback / Affected Packages

Atomic, additive, no runtime state or public API change. Revert: delete `internal/assets/skills/systematic-debugging/`, remove the SkillID const, drop the `foundationSkills` entry, regen golden, remove the 2 rows from the 7 orchestrators. Affected `internal/` packages: `assets` (embedded skill + orchestrator docs), `model` (SkillID), `components/skills` (presets), `testdata/golden` (snapshot).

## Open Risks / Trade-offs

- [ ] **400-line budget**: ~500–530 changed lines → `size:exception` REQUIRED; delivery strategy `single-pr` — confirm exception before `sdd-apply`.
- [ ] **Attribution convention break**: every shipped skill uses `author: gentleman-programming`; the fork author handle is user-approved but must be flagged to the maintainer at PR.
- [ ] **Golden ordering drift**: re-run `-update` immediately before apply if preset ordering changes.
- [ ] **`debug-{n}` not a DAG node**: handoff to `apply-progress`/`verify` is advisory, not enforced by the engine — acceptable for v1, candidate for v2 promotion.
- [ ] **Description char budget**: corrected SPEC value is 159 chars — implementer MUST re-count before commit.
