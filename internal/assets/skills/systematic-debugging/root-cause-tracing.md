# Root-Cause Tracing

A technique for tracing a bug backward through the call chain until the true origin is found.

## The Backward-Tracing Method

Bugs present as symptoms, not causes. The fix must happen at the cause.

1. **Observe the symptom.** Read the full error output, stack trace, or test failure message — every line, every path.
2. **Find the immediate cause.** What code emitted this error? What value triggered this condition?
3. **Ask: "Who called this with the bad value?"** Walk up the call chain one level.
4. **Repeat until the origin.** Keep asking "who produced this input?" until you reach a point where no caller supplied the bad value — it was produced here. That is the source. Fix it there.
5. **Never fix the symptom.** A guard at the symptom is a bandage. The next path that bypasses the guard will re-introduce the bug.

## Add Instrumentation Before the Dangerous Operation

When the call chain is deep or involves multiple processes, add diagnostic logging BEFORE the operation fails — not after:

```go
// Go example: log all relevant state before the dangerous call
log.Printf("[DEBUG] Operation input: dir=%q cwd=%q caller=%s", dir, cwd, callerStack())
// ... then the operation
result, err := doRiskyOperation(dir)
```

Key points:
- Use `stderr` in tests so the output is captured with `2>&1`.
- Include enough context to locate the origin: directory values, connection strings, config paths, caller identity.
- Remove diagnostic instrumentation after the root cause is confirmed (or promote to structured logging if it belongs in production).

## Bisection for State-Pollution Bugs

When a test passes in isolation but fails when run with others, the most likely cause is shared mutable state leaking between tests.

Bisect to find the polluter:

1. Run the full failing suite and note which test fails.
2. Run only the first half of the suite plus the failing test. Passes? The polluter is in the second half.
3. Narrow by halving again. Repeat until one test is identified as the polluter.

```bash
# Minimal shell bisection — run tests 1..N then the failing test
for i in $(seq 1 $N); do
  go test -run "Test${i}|TestTargetThatFails" ./...
done
```

Once the polluter is identified, inspect what global or package-level state it mutates without cleanup. The fix belongs in the polluter (teardown or isolation), not in the victim test.

## Summary

| Step | Question to ask |
|------|-----------------|
| Symptom | What failed? Where exactly? |
| Immediate cause | What code produced the bad value / condition? |
| Caller | Who passed this bad value to that code? |
| Origin | Where was the bad value first created or allowed to exist? |
| Fix | Change the origin; add defense at every layer it passed through. |
