---
name: systematic-debugging
description: "Trigger: bug, test failure, regression, flaky test, crash, debug, depurar, no funciona. Root-cause investigation before any fix; persist findings to SDD store."
license: MIT
user-invocable: true
metadata:
  author: NauelG (method adapted from obra/Superpowers, MIT — Jesse Vincent)
  version: "0.1"
---

## Language Domain Contract

Generated artifacts (debug reports, SDD debug-report entries) default to English regardless of the active persona or conversation language. If Spanish debug artifacts are explicitly requested, use neutral/professional Spanish. Code comments follow the target codebase language. Explicit user language or tone overrides win.

## Activation Contract

Load this skill when a bug, test failure, regression, crash, or flaky test is reported — anything where a fix is tempting before the cause is understood. Target a specific, reproducible artifact: a failing test, an error output, a diff that introduced a regression.

If invoked inside an active SDD change, read the structured status from `skills/_shared/sdd-status-contract.md` first: `changeRoot`, `artifactPaths`, `applyProgress`, and the failing task. The debug report will be persisted to the active artifact store and the confirmed root cause handed back to `apply-progress` and `verify`.

## The Iron Law

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.**

If Phase 1 (Root-Cause Investigation) is not complete, you may not propose or apply a fix.
This gate is absolute, not advisory. Violating the letter of this process is violating the spirit of debugging.

> *Method adapted from obra/Superpowers `systematic-debugging` (Jesse Vincent, MIT); reimplemented and extended for gentle-ai SDD/Engram integration.*

## Hard Rules

- **Reproduce before you theorize.** If you cannot reproduce consistently, gather more data — do not guess.
- **One hypothesis at a time; one minimal change at a time.** No bundled edits, no "while I'm here" refactors.
- **A fix is valid only with a covering failing test that now passes.** Use the project's TDD setup when present (see `root-cause-tracing.md`).
- **Fix at the SOURCE, never at the symptom.** If the error is deep in the stack, trace backward to the origin (→ `root-cause-tracing.md`).
- **After the fix, add defense-in-depth** at every layer the bad data passed through (→ `defense-in-depth.md`).
- **Count your fix attempts.** After 3 failed fixes, STOP and question the architecture — do NOT attempt fix #4. This is an `ESCALATED` terminal state, not a recoverable bug.
- **Do not silently widen scope.** If the root cause sits outside the reported target, report it and ask before touching anything else.
- **Persist the debug-report** per the active artifact store mode (engram topic, openspec file, hybrid, or inline-only for none).
- **Resolve project skills from the registry** and load any matched by the target files before investigating.

## Decision Gates

| Condition | Action |
|-----------|--------|
| Target unclear or not reproducible | Gather evidence / ask for repro steps; do NOT propose fixes. |
| Single-component bug, shallow call stack | Investigate inline (no sub-agent delegation). |
| Multi-component / deep-stack / flaky timing bug | Delegate ONE fresh-context investigation sub-agent (see Delegation Contract). |
| Invoked inside an active SDD change | Read SDD status; persist `debug-report`; hand confirmed root cause to `apply-progress`/`verify`. |
| Hypothesis confirmed + test green + no regressions | Terminal `RESOLVED`. |
| Current fix failed AND fewer than 3 attempts so far | Return to Phase 1 with new evidence; form a new hypothesis. |
| ≥ 3 fixes failed, or each fix surfaces a new problem | Terminal `ESCALATED` — surface the architectural question to the human with options. |
| Investigation confirms a truly external cause (timing, env, third-party) | Document, add handling (retry/timeout/circuit-breaker), mark `RESOLVED (external)`. |

## Execution Steps

### Phase 1 — Root-Cause Investigation (gate: all other phases depend on this)

1. Read errors and stack traces **completely** — every line number, path, and error code.
2. Reproduce the failure consistently; capture the exact repro steps.
3. Check recent changes: `git diff`, new dependencies, config/environment changes.
4. For multi-component or deep-stack issues, add diagnostic instrumentation at each component boundary and run once to locate WHERE it breaks before deciding WHY.
5. Trace the data flow backward from the symptom to the origin — follow `root-cause-tracing.md` for the backward-tracing technique.

For flaky or timing-sensitive failures, check `condition-based-waiting.md` before adding any `sleep` or timeout.

### Phase 2 — Pattern Analysis

1. Find similar working code in the same codebase (a passing test, an analogous subsystem).
2. Read the working reference completely — no skimming.
3. List every difference between the working case and the broken case, however small.
4. Map all dependencies, configuration assumptions, and runtime environment expectations.

### Phase 3 — Hypothesis and Test

1. State ONE hypothesis: "X is the root cause because Y." Write it down explicitly.
2. Make the smallest possible change to test the hypothesis (change one variable at a time).
3. If confirmed, proceed to Phase 4. If not confirmed, form a new hypothesis — do NOT stack tentative fixes.
4. If you don't fully understand a subsystem, say so and research it; do not proceed on partial understanding.

### Phase 4 — Root-Cause Fix

1. Create the simplest failing test that captures the defect first (TDD where the project supports it).
2. Implement ONE fix at the confirmed source — not at the symptom layer.
3. Verify: target test passes, no regressions in the full suite, the issue is actually resolved.
4. Add defense-in-depth layers at every layer the bad data passed through — follow `defense-in-depth.md`.
5. If the fix fails: increment the attempt counter. If fewer than 3 attempts, return to Phase 1 with new evidence. At 3 failures, enter `ESCALATED`.

## Red Flags and Rationalizations

### Thoughts that must trigger "STOP — return to Phase 1"

| Warning thought | Required action |
|-----------------|-----------------|
| "Quick fix now, investigate later." | Stop. Root cause unknown. Return to Phase 1. |
| "Just try changing X and see." | Stop. One hypothesis at a time, with evidence. |
| "Add multiple changes and run tests." | Stop. Cannot isolate what worked if multiple changes land together. |
| "I don't fully understand this but it might work." | Stop. Partial understanding guarantees future bugs. |
| "One more fix attempt." (after 2 prior failures) | Stop. 3+ failures = architectural or systemic problem. |
| Each fix reveals a new problem elsewhere. | Stop. The root cause has not been identified. |

### Rationalizations vs. reality

| Rationalization | Reality |
|-----------------|---------|
| "The issue looks simple." | Simple-looking issues still have root causes that matter. |
| "Emergency — no time to investigate." | Systematic debugging is faster than thrashing through guesses. |
| "Try first, then investigate if it doesn't work." | The first fix attempt sets the pattern; guesses compound. |
| "Multiple fixes at once is faster." | You cannot determine which fix resolved the issue. |
| "The reference is too long — I'll adapt it." | Partial reference understanding is the most common source of subtle bugs. |

## Output Contract

Every completed invocation MUST produce a `## Debug Report` section using the envelope defined in `references/debug-report-format.md`. The report must carry exactly one terminal status: `RESOLVED`, `RESOLVED (external)`, or `ESCALATED`.

### SDD Persistence Hook

When invoked inside an active SDD change, persist the debug report before returning:

- **engram**: `mem_save` with `topic_key: "sdd/{change-name}/debug-{n}"` and `capture_prompt: false`. Compute `{n}` by searching existing `sdd/{change}/debug-*` artifacts and incrementing the highest; first run = `debug-1`.
- **openspec**: write `openspec/changes/{change}/debug-{n}.md`.
- **hybrid**: both of the above.
- **none**: return inline only — no persistence calls.

After persisting, summarize the confirmed root cause so the SDD orchestrator can merge it into `apply-progress` or feed it to `verify`. The skill does NOT mutate `apply-progress` directly.

## Delegation Contract

For multi-component, deep-stack, or flaky bugs:

1. The orchestrator delegates ONE investigation sub-agent (model key: `systematic-debugging-investigate` → `opus`).
2. The sub-agent receives: the repro, the failing target, relevant skill paths resolved from the registry, and the SDD status context.
3. The sub-agent runs **Phases 1–3 only** and returns a structured root-cause finding. It does NOT apply the fix.
4. The fix (Phase 4) is applied inline or via a dedicated fix sub-agent (model key: `systematic-debugging-fix` → `sonnet`).
5. Omitting `model` in the Agent call is invalid per the mandatory model gate.
6. Re-run tests after the fix before any commit, done, or session-summary.

Sub-agent context protocol: the orchestrator passes Engram context in the prompt; the investigation sub-agent saves significant findings via `mem_save` before returning.

## References

- [`root-cause-tracing.md`](root-cause-tracing.md) — backward-tracing technique: symptom → cause chain → origin → fix at source.
- [`defense-in-depth.md`](defense-in-depth.md) — post-fix multi-layer validation to make the bug structurally impossible.
- [`condition-based-waiting.md`](condition-based-waiting.md) — replace `sleep`/arbitrary timeouts with condition polling for flaky tests.
- [`references/debug-report-format.md`](references/debug-report-format.md) — the `## Debug Report` output envelope template.
