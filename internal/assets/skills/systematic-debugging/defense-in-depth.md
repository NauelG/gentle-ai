# Defense-in-Depth

After fixing a bug at its source, add validation at every layer the bad data passed through. The goal is not merely to fix the bug — it is to make the bug **structurally impossible**.

## Why Multiple Layers

A single fix at the source is necessary but not sufficient. Different code paths, mock implementations, or platform variants may bypass the fix. Each layer catches what the others miss.

## The Four Validation Layers

### Layer 1 — Entry-Point Validation

Validate inputs as close to the external boundary as possible: API handlers, CLI argument parsers, configuration loaders, event consumers.

- Check: presence, type, format, range, and domain validity.
- Reject invalid inputs with a clear, actionable error message before they reach any business logic.
- Example: a directory path argument must be non-empty, must exist, and must be a directory — check all three before passing it downstream.

### Layer 2 — Business-Logic Validation

Validate required preconditions inside the core logic, independent of the entry point.

- Do not assume the caller already validated. Internal code may be called directly in tests, via internal APIs, or in future refactors.
- Example: a function that opens a repository must assert it received a non-empty path even if it trusts the caller in production.

### Layer 3 — Environment Guards

For operations that are dangerous in non-test environments (file deletion, network calls, database mutations), add guards that prevent execution outside the expected context.

- Example: refuse to run a `git init` in an arbitrary directory if `NODE_ENV=test` is set but the target is not under a recognized temp directory.
- Guards protect against test setup bugs, misconfigured CI, and accidental production execution.

### Layer 4 — Debug Instrumentation (optional, targeted)

For subtle bugs or high-risk code paths, add a targeted log that captures relevant state just before the dangerous operation. This serves as a persistent canary: if the bug recurs under a different path, the log immediately localizes it.

- Log at `stderr` or a dedicated debug level so it does not pollute production output.
- Include: input values, caller identity, environment context.
- Remove or demote to trace-level logging once the defense is proven stable.

## Example: A Bug That Needed All Four Layers

A bug caused `git init` to run in the wrong directory because an empty `cwd` variable was passed through three abstraction layers. The fix required:

1. **Entry-point**: reject an empty workspace path when constructing a `Session`.
2. **Business-logic**: the `WorktreeManager` validates its `baseDir` is non-empty and exists before any file system call.
3. **Environment guard**: in test mode, refuse any `git init` outside a path that begins with the OS temp directory.
4. **Debug instrumentation**: log `{ directory, cwd, stack }` with `console.error` immediately before `git init` so future path regressions are caught instantly.

Without all four layers, later changes bypassed the remaining gaps one by one.

## Checklist After Every Fix

- [ ] Fixed at the source (not at the symptom).
- [ ] Entry-point rejects the bad input before it enters the system.
- [ ] Business-logic validates its own preconditions, independent of caller.
- [ ] Dangerous operations have environment guards (test/production safety).
- [ ] Failing test added that would have caught this bug; test now passes.
- [ ] Full suite runs without regressions.
