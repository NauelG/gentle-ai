# Debug Report Format

Every completed invocation of `systematic-debugging` MUST produce a `## Debug Report` section using the envelope below. The report is the artifact of record for a debugging session — fill every field, and persist it per the active artifact store before returning.

---

## Debug Report — {target}

- **Mode:** inline | delegated
- **SDD change:** {change-name or "none"}
- **Status:** RESOLVED | RESOLVED (external) | ESCALATED

### Root cause

{One paragraph: WHAT was wrong and WHY it happened — described at the source of the defect, not at the symptom layer. If the root cause was external (timing, environment, third-party), describe the external factor and how it manifested.}

### Evidence

- **Repro steps:** {exact steps to reproduce the failure consistently}
- **Key trace:** {the call chain or data-flow path from origin to symptom — abbreviated to the critical hops}
- **Instrumentation output:** {the diagnostic log or test output that localized the failing component}

### Fix

- **Failing test added:** {path to the new test, e.g. `internal/foo/bar_test.go:TestFooWithEmptyInput`}
- **Single change at source:** {file:line or function that was changed, and what changed}
- **Defense-in-depth layers added:** {list the validation or guard layers added per `defense-in-depth.md`; write "none" only if the fix is a pure deletion of incorrect code with no downstream exposure}

### Verification

- **Target test:** PASS
- **Full suite / affected tests:** PASS ({n} passed, 0 regressions)
- **Build / type-check:** {result — e.g., `go build ./...` clean, `tsc --noEmit` clean}

### Fix attempts

{count — e.g., "1"}

### Skill Resolution

paths-injected | fallback-registry | none

---

## ESCALATED Variant

When the status is `ESCALATED`, the Fix section is replaced with:

### Architectural question

{The structural or design question that 3+ failed fix attempts surfaced. What assumption proved wrong? What invariant is violated?}

### Options for the human

1. {Option A — brief description and trade-off}
2. {Option B — brief description and trade-off}
3. {Option C — brief description and trade-off, if applicable}

### Skill Resolution

paths-injected | fallback-registry | none

---

## RESOLVED (external) Variant

When the root cause is external (timing, environment, third-party service):

### External cause

{What external factor caused the failure — e.g., "CI runner clock drift caused a 10ms window to close before polling completed."}

### Handling added

{What retry logic, timeout, circuit-breaker, or monitoring was added to handle the external condition gracefully.}

---

## Persistence Instructions

Persist this report before returning, per the active artifact store:

| Store | Action |
|-------|--------|
| engram | `mem_save` with `topic_key: "sdd/{change}/debug-{n}"`, `capture_prompt: false` |
| openspec | write `openspec/changes/{change}/debug-{n}.md` |
| hybrid | both of the above |
| none | return inline only — no persistence calls |

Compute `{n}` by searching existing `sdd/{change}/debug-*` artifacts and incrementing the highest. First report = `debug-1`.
