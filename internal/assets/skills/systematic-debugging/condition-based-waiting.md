# Condition-Based Waiting

A technique for eliminating the most common source of flaky tests: arbitrary `sleep` calls and fixed timeouts.

## The Problem with `sleep`

A `sleep(500ms)` is a guess. It passes on a fast machine, fails on a slow CI runner, and passes again after the pipeline reboots. Each failure is a false negative that erodes trust in the test suite.

The underlying problem is that the test is waiting for time to pass when it should be waiting for a condition to become true.

## The Pattern

Replace every arbitrary `sleep` or `time.After` with a polling loop that checks the actual condition:

```go
// Instead of:
time.Sleep(500 * time.Millisecond)
assertCondition(t, isReady())

// Use:
waitFor(t, isReady, 5*time.Second, 50*time.Millisecond)
assertCondition(t, isReady())
```

Where `waitFor` is:

```go
func waitFor(t *testing.T, condition func() bool, timeout, interval time.Duration) {
    t.Helper()
    deadline := time.Now().Add(timeout)
    for time.Now().Before(deadline) {
        if condition() {
            return
        }
        time.Sleep(interval)
    }
    t.Fatalf("condition not met within %v", timeout)
}
```

Key properties:
- **Polls the actual condition**, not a proxy for it.
- **Max-timeout safety net** prevents infinite hangs.
- **Short poll interval** (typically 50–100ms) keeps the test fast on happy path.
- **Descriptive failure message** — include what the condition was when it timed out.

## When to Apply This

- Any test that calls `time.Sleep` followed by an assertion.
- Any test that is marked "flaky" or shows intermittent failures in CI.
- Any test that asserts the state of an asynchronous operation (goroutine result, file system event, server startup).

## Diagnosing the Root Cause First

Flaky timing failures are often a symptom of a deeper race condition or ordering guarantee that is missing in production code. Before applying condition-based waiting:

1. Identify what event the `sleep` was approximating.
2. Determine whether that event can be made synchronous (preferred) or only observable via polling.
3. If it can be made synchronous, fix the production code first; the test then needs no sleep at all.
4. If polling is genuinely required (external systems, OS events), apply condition-based waiting with a meaningful timeout.
