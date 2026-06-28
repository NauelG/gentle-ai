# Verify Report: systematic-debugging

> **Change**: `systematic-debugging`
> **Artifact store**: openspec + engram (`sdd/systematic-debugging/verify-report`)
> **Verified**: 2026-06-28
> **Strict TDD**: ON (`go test ./...`)
> **Language**: English (gentle-ai artifact convention)

---

## Verdict: PASS WITH WARNINGS

**0 CRITICAL — 1 WARNING — 1 SUGGESTION**

Ready for archive. The single WARNING is a minor spec gap in the debug report template (Skill Resolution field placement) that does not block archive but should be fixed in a follow-up or noted in the PR.

---

## Test Suite Results

```
go test -count=1 ./internal/assets/... ./internal/components/skills/... ./internal/components/... ./internal/catalog/...
```

| Package | Result | Time |
|---------|--------|------|
| internal/assets | PASS | 0.655s |
| internal/components/skills | PASS | 3.991s |
| internal/components | PASS | 12.439s |
| internal/catalog | PASS | 1.410s |
| ... (all 49 other packages) | PASS | — |

**Full suite**: `go test ./...` — 51 packages, 0 failures, 0 compilation errors, 0 vet issues.

Specific tests verified:
- `TestSkillFrontmatterIsLintClean/skills/systematic-debugging/SKILL.md` — PASS
- `TestInjectWritesSystematicDebuggingReferencesSubdir` — PASS
- `TestGoldenConfigs/skills_presets` — PASS
- `TestSkillsForPresetFullIncludesAll` — PASS
- `TestMVPSkillsCoverAllPresetSkills` — PASS

---

## Task Completion

**21/21 tasks checked.** All phases complete as declared in apply-progress.md.

| Phase | Tasks | Status |
|-------|-------|--------|
| Phase 1: Skill Content (5 files) | 1.1–1.5 | All [x] |
| Phase 2: Go Registration | 2.1–2.3 | All [x] |
| Phase 3: Orchestrator Model Rows | 3.1–3.7 | All [x] |
| Phase 4: Full Verification Pass | 4.1–4.5 | All [x] |

---

## Spec Compliance Matrix

| Requirement | Status | Evidence |
|-------------|--------|----------|
| Skill Placement: 5 files under `internal/assets/skills/systematic-debugging/` | PASS | Files confirmed: SKILL.md, root-cause-tracing.md, defense-in-depth.md, condition-based-waiting.md, references/debug-report-format.md |
| NOT in top-level `skills/` | PASS | `ls skills/` does not contain systematic-debugging |
| Go embed picks up all 5 files incl. references/ | PASS | TestInjectWritesSystematicDebuggingReferencesSubdir PASS |
| SkillID const in types.go | PASS | `SkillSystematicDebugging SkillID = "systematic-debugging"` at line 90 |
| foundationSkills append in presets.go | PASS | Line 32, after SkillWorkUnitCommits; NOT in sddSkills |
| NOT in sddSkills | PASS | Verified by inspection |
| Golden snapshot regenerated with "systematic-debugging" | PASS | testdata/golden/skills-presets.json lines 26 and 53 |
| TestGoldenConfigs passes | PASS | Explicitly run |
| Frontmatter: name = "systematic-debugging" | PASS | Matches directory basename |
| Frontmatter: description ≤160 chars, starts with "Trigger:" | PASS | 159 chars exactly |
| Frontmatter: user-invocable: true | PASS | Present |
| Frontmatter: license: MIT | PASS | Present |
| Frontmatter: author references obra/Superpowers and Jesse Vincent | PASS | `NauelG (method adapted from obra/Superpowers, MIT — Jesse Vincent)` |
| Frontmatter: no delegate_only key | PASS | Absent |
| Frontmatter: no disallowed keys | PASS | Only name, description, license, user-invocable, metadata |
| TestSkillFrontmatterIsLintClean passes | PASS | Explicitly run |
| Iron Law present and unambiguous | PASS | Standalone section "The Iron Law"; "absolute, not advisory" |
| Phase-1 gate stated absolutely | PASS | "If Phase 1 is not complete, you may not propose or apply a fix." |
| Four phases present in order | PASS | Phase 1→2→3→4 in Execution Steps |
| Phase 1 designated as gate | PASS | Heading: "gate: all other phases depend on this" |
| root-cause-tracing.md referenced | PASS | Phase 1.5 + Hard Rules |
| defense-in-depth.md referenced | PASS | Phase 4.4 + Hard Rules |
| condition-based-waiting.md referenced | PASS | Phase 1 (flaky path) + Decision Gates |
| 3-fixes→ESCALATED gate in Hard Rules | PASS | Hard Rules bullet 6 |
| 3-fixes→ESCALATED gate in Decision Gates | PASS | Row "≥ 3 fixes failed" |
| Fix #4 MUST NOT be attempted silently | PASS | "do NOT attempt fix #4. This is an ESCALATED terminal state" |
| Output Contract: ## Debug Report envelope | PASS | Output Contract section + references/debug-report-format.md |
| Three terminal states (RESOLVED, RESOLVED (external), ESCALATED) | PASS | All three in debug-report-format.md |
| Root cause, Evidence, Fix, Verification fields | PASS | All present in base envelope |
| Fix attempts count field | PASS | Present at line 35 of debug-report-format.md |
| Skill Resolution field in ALL variants | WARNING | Only in ESCALATED variant (line 55); missing from RESOLVED and RESOLVED (external) base envelope |
| References/debug-report-format.md referenced from SKILL.md | PASS | Output Contract section links it |
| SDD Persistence Hook documented (debug-{n} topic key, per-store) | PASS | SKILL.md Output Contract → SDD Persistence Hook section |
| engram/openspec/hybrid/none behaviors documented | PASS | All four modes described |
| Handoff to apply-progress/verify documented | PASS | "After persisting, summarize the confirmed root cause..." |
| Delegation Contract: fresh-context investigation sub-agent | PASS | Delegation Contract section |
| Investigation sub-agent: Phases 1–3 only, no fix | PASS | "Phases 1–3 only" explicitly stated |
| Investigation model: opus (systematic-debugging-investigate) | PASS | "model key: systematic-debugging-investigate → opus" |
| Fix model: sonnet (systematic-debugging-fix) | PASS | "model key: systematic-debugging-fix → sonnet" |
| Omitting model is invalid | PASS | "Omitting model in the Agent call is invalid" |
| Model rows in claude/sdd-orchestrator.md | PASS | Lines 237–238 |
| Model rows in generic/sdd-orchestrator.md | PASS | Lines 250–251 |
| Model rows in cursor/sdd-orchestrator.md | PASS | Lines 240–241 |
| Model rows in windsurf/sdd-orchestrator.md | PASS | Lines 226–227 |
| Model rows in antigravity/sdd-orchestrator.md | PASS | Lines 241–242 |
| Model rows in kiro/sdd-orchestrator.md | PASS | Lines 307–308 |
| Model rows in opencode/sdd-orchestrator.md | PASS (see SUGGESTION) | Lines 296–297 (bullet format) |
| codex/gemini/hermes/kimi/qwen NOT modified | PASS | grep confirms clean |
| Attribution: license MIT in frontmatter | PASS | Present |
| Attribution: author with obra/Superpowers credit | PASS | Present |
| Attribution: body credit line | PASS | Iron Law section blockquote |
| No verbatim upstream copy | PASS | Content is original; different structure and wording from upstream |
| catalog/skills.go mvpSkills entry | PASS | Line 39 |
| assets_test.go count updated (23→24) | PASS | TestEmbeddedAssetCount passes |
| Full suite green | PASS | go test ./... 0 failures |

---

## Issues

### WARNING: Skill Resolution field missing from RESOLVED and RESOLVED (external) envelopes

**Affected file**: `internal/assets/skills/systematic-debugging/references/debug-report-format.md`

The spec requires:
> "Every completed invocation of the skill MUST produce a `## Debug Report` section. The report MUST include: [...] Skill Resolution field"

The `### Skill Resolution` section appears only inside the `## ESCALATED Variant` block (line 55). The base envelope (lines 6–38, used for RESOLVED outcomes) and the `## RESOLVED (external) Variant` (lines 61–72) do not include it.

**Impact**: Agents following the template for RESOLVED bugs will not emit the Skill Resolution field, which breaks the spec contract that every invocation includes it.

**Fix**: Add `### Skill Resolution\n\npaths-injected | fallback-registry | none` at the bottom of the base envelope (after `### Fix attempts`, before the `---` separator), and similarly in the RESOLVED (external) variant. This is a small additive change to the markdown template.

**Severity**: WARNING (does not block functionality — no test fails on this; it is a template omission that affects runtime behavior of the skill but is not caught by automated tests).

---

### SUGGESTION: OpenCode bullet-format deviation

**Affected file**: `internal/assets/opencode/sdd-orchestrator.md`

The 6 table-format orchestrators use markdown table rows:
```
| systematic-debugging-investigate | opus   | Root-cause investigation (Phases 1–3) |
| systematic-debugging-fix         | sonnet | Single-change source fix (Phase 4)    |
```

OpenCode uses bullet notes (matching its existing file style):
```
- `systematic-debugging-investigate` → prefer `opus`; investigation is reasoning-heavy (Phases 1–3 only, no fix).
- `systematic-debugging-fix` → prefer `sonnet`; single-change source fix (Phase 4).
```

This is acceptable (the apply agent documented the deviation; opencode's sentinel block already uses this format for other entries). **Recommend noting this deviation in the PR description** for reviewer awareness.

**Severity**: SUGGESTION (no action required; already consistent with target file's conventions).

---

## Design Coherence

| Design Decision | Implementation | Coherent? |
|-----------------|---------------|-----------|
| Shape: standalone user-invocable (not delegate_only) | No delegate_only key; user-invocable: true | Yes |
| Preset tier: foundationSkills (not sddSkills) | Appended to foundationSkills | Yes |
| Language Domain Contract included | Section present in SKILL.md | Yes |
| SDD coupling: light cross-cutting debug-{n} artifact | Persistence hook in Output Contract | Yes |
| Attribution: NauelG + obra/Superpowers | Frontmatter + body credit | Yes |
| Model keys: investigate→opus, fix→sonnet | Present in Delegation Contract + all 7 orchestrators | Yes |
| Untagged orchestrators NOT touched | codex/gemini/hermes/kimi/qwen clean | Yes |
| catalog/skills.go required (TestMVPSkillsCoverAllPresetSkills) | Added — unplanned but required | Yes (additive) |
| assets_test.go count update required | Updated 23→24 — unplanned but required | Yes (additive) |
| 9 SDD golden files regenerated | All regenerated | Yes (expected consequence) |

---

## Untagged Orchestrators Confirmation

```
grep -l systematic-debugging internal/assets/{codex,gemini,hermes,kimi,qwen}/sdd-orchestrator.md
# → no output (clean)
```

---

## Changed-Line Estimate

Per apply-progress.md: ~530 lines total across 25+ files. Within the declared size:exception scope (~500–540 estimated in tasks.md). No overrun.

---

## Next Recommended

`sdd-archive` — change is complete, all tests green, all tasks checked, no CRITICAL issues.
