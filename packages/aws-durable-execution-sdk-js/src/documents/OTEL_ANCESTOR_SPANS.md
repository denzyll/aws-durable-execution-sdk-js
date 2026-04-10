# Handling Ancestor Spans and Lambda Freeze in Durable Executions

## The Problem in One Sentence

When a durable operation hits a termination point (a wait, retry timer, or invoke), the Lambda runtime suspends the process — and any OTel spans that are still open at that moment are lost forever.

---

## Background: Spans Are Transactions

The OTel specification is unambiguous: **all spans must be ended, and this is the responsibility of the implementer.** If a span is not ended before the process terminates, the OTel SDK's span processors — which only operate on finalized spans — will never see it. The span is gone. If that span happens to be a parent or ancestor span, all of its already-exported child spans become orphaned in the tracing backend.

This is not a display quirk. It is data loss.

The Embrace engineering team described this well: spans are essentially database transactions. They have a start time, an end time, and a duration. Sending a span to a backend is like committing a transaction. An unended span is an uncommitted transaction — and uncommitted transactions across a process boundary are one of the hardest problems in distributed systems.

---

## How This Manifests in Durable Executions

A durable execution is a workflow that can span many Lambda invocations. Operations like `wait`, `invoke`, and retry timers cause the Lambda to **terminate** — the process suspends, and a future invocation resumes from where it left off.

Consider this workflow:

```typescript
await context.runInChildContext("order", async (childCtx) => {
  await childCtx.step("validate", async () => validate());
  await childCtx.wait({ seconds: 30 }); // ← termination point
  await childCtx.step("process", async () => process());
});
```

When `childCtx.wait()` is reached, the Lambda terminates. At that moment, the following spans are still open:

- `order` (child-context span) — started at the top, not yet ended
- Any ancestor spans above it (e.g. an invocation-level root span)

These open spans will never be ended by their normal code path because the process is terminated. They are lost.

### What Happens to Child Spans

Child spans that completed _before_ the termination (e.g. `step: validate`) were already exported. But they were exported with a `parentSpanId` pointing to the `order` span — which is now lost. In the tracing backend, those child spans appear **orphaned**: present but unreachable from any trace root.

Sampling makes this worse. Many OTel backends make sampling decisions based on the root span. If the root span never arrives, the backend may discard the entire trace, including the child spans that were correctly exported.

---

## The Ancestor Problem

The termination problem is not just about the span that directly wraps the termination point. It is about the entire **ancestor chain**.

In a nested workflow, the span hierarchy at a termination point might look like:

```
[invocation root span]
  └── [child-context: order]
        └── [wait: 30s]   ← termination happens here
```

When termination occurs, all three spans are open. The `wait` span is the one that triggered the termination. But the `child-context` and `invocation root` spans are also open and will be lost.

This is the ancestor problem: **a termination at any depth in the operation tree leaves all ancestor spans open and unexportable.**

---

## Why "Just End the Span Early" Doesn't Fully Solve It

The instinct is to end the ancestor spans before termination. This is the right direction, but it introduces its own problems:

1. **Incorrect end time.** If you end the `child-context: order` span at termination time, its recorded duration is wrong — it ends at the termination point, not when the child context actually completes (which is after the wait resolves in a future invocation).

2. **Duplicate spans on resume.** When the Lambda resumes in a new invocation, the code replays from the top. The `runInChildContext` call runs again, creating a second `child-context: order` span. Now there are two spans with the same name and operation ID, neither representing the full logical duration.

3. **Split children.** `step: validate` is a child of the first `child-context` span. `step: process` is a child of the second. They are siblings in the trace tree but logically sequential steps in the same operation. The trace does not reflect the actual execution.

Ending spans early trades **total data loss** for **incorrect and fragmented data**. It is better than nothing, but it is not a correct solution.

---

## The Fundamental Constraint

OTel spans cannot be paused and resumed. A span has a single start time and a single end time. There is no mechanism to serialize an open span, terminate it, and reopen it in a future process. This is not a limitation of any particular OTel SDK — it is a constraint of the data model itself.

Any correct solution must work within this constraint.

---

## Viable Approaches

### Option A — End ancestors at termination, accept split traces

End all open ancestor spans at the termination point with the current timestamp. On resume, create new spans for the remaining operations. Use `durable.operation.id` attributes to correlate the two halves in post-processing.

**Trade-offs:**

- Simple to implement
- Timing is wrong on both halves
- Trace is split — no single span represents the full operation
- Correlation requires custom tooling or queries

### Option B — Span links for cross-invocation causality (recommended)

End all open ancestor spans at the termination point. On resume, create new root-level spans and **link** them to the spans from the previous invocation using `span.addLink()`. OTel links are designed exactly for this: expressing causal relationships between spans that are not in a strict parent-child hierarchy.

```typescript
// On resume, link the new span to the previous invocation's span context
const newSpan = tracer.startSpan("order", {
  links: [{ context: previousSpanContext }],
});
```

**Trade-offs:**

- Semantically correct — links honestly represent "this continues from that"
- Timing is still split across invocations, but each segment has accurate timing
- Requires storing the previous span context (e.g. in the checkpoint or operation metadata)
- Not all backends render links equally well, but all OTel-compliant backends support them

### Option C — Skip container spans at termination boundaries

Container spans (`child-context`, `parallel`, `map`) are only emitted if they complete within a single invocation without hitting a termination point. If a container crosses a termination boundary, the container span is **not created at all** — its children attach to the invocation root span instead.

This means children are never nested under a container span that would be incorrect or incomplete. The grouping relationship is not lost entirely — the SDK sets `durable.operation.parent_id` as an attribute on every child span, so the logical hierarchy is still queryable via attributes even without a span hierarchy.

A plugin can implement this by tracking which container spans are still open at `onInvocationEnd`. Any container span still open at that point is dropped (never ended and never exported) rather than ended with wrong timing. Container spans that completed cleanly within the invocation are exported normally.

```
Invocation 1 (container crosses termination boundary):
  [invocation root]
    └── [step: validate]    ← durable.operation.parent_id = "order"

Invocation 2:
  [invocation root]
    └── [step: process]     ← durable.operation.parent_id = "order"

(no "order" container span exists in either invocation)
```

Compare with a container that completes within one invocation — it is emitted normally:

```
Invocation N (container completes without termination):
  [invocation root]
    └── [child-context: order]   ← emitted correctly
          ├── [step: validate]
          └── [step: process]
```

**Trade-offs:**

- Zero incorrect timing data
- No duplicate or split container spans
- Loses span-hierarchy grouping for containers that cross termination boundaries
- Logical grouping is still available via `durable.operation.parent_id` attributes
- Requires the plugin to track open container spans and drop them at `onInvocationEnd`

### Option D — Span snapshots (requires backend support)

Periodically export in-progress spans as snapshots to a backend that holds them open until finalized. This is the approach Embrace built for mobile observability. It produces fully correct, single-span traces with accurate timing.

**Trade-offs:**

- Produces the most accurate traces
- Requires a custom span processor and a backend that supports span snapshots
- Not supported by standard OTel backends (Jaeger, Zipkin, Datadog, etc.) out of the box
- Significant implementation complexity

---

## What the SDK Provides

The SDK's instrumentation plugin interface exposes `onInvocationEnd` — a hook that fires once per Lambda invocation, right before the runtime terminates or the response is returned. This is the correct and only place to handle open ancestor spans.

```typescript
const otelPlugin: DurableInstrumentationPlugin = {
  onInvocationEnd({ requestId }) {
    // End all open spans for this invocation before the process terminates.
    // Choose Option A, B, or C based on your tracing backend and requirements.
    endAllOpenSpans();
  },
};
```

The SDK does **not** make this decision for you. The correct approach depends on:

- Whether your tracing backend renders span links
- Whether you need accurate per-operation timing
- Whether you need container-level grouping in traces

This is why the instrumentation is a plugin: the SDK provides the lifecycle hook at the right moment; the plugin decides what to do with it.

---

## Replay Guard: Preventing Duplicate Spans

A durable execution replays from the top on every invocation. Operations that already completed return their checkpointed results without re-executing — but the surrounding code still runs. Without a replay guard, a plugin would create spans for already-completed operations on every replay, producing duplicate and misleading data.

The SDK signals this through the operation hooks: `onOperationStart` and `onOperationAttemptStart` are **not called** for replayed (already-completed) operations. This is the replay guard — the SDK handles it, so the plugin does not need to.

However, if a plugin creates spans in `onInvocationStart` or other invocation-level hooks, it must be aware that those hooks fire on every invocation including replays. The `onExecutionStart` hook fires only on the first invocation and is the correct place for spans that should represent the full execution lifetime.

---

## Summary

| Approach                    | Timing accuracy         | Trace continuity                      | Backend requirements | Complexity |
| --------------------------- | ----------------------- | ------------------------------------- | -------------------- | ---------- |
| A — End early, accept split | ❌ Wrong on both halves | ❌ Split                              | Standard OTel        | Low        |
| B — Span links              | ✅ Accurate per segment | ⚠️ Split but linked                   | Standard OTel        | Medium     |
| C — Skip container spans    | ✅ Accurate             | ✅ No splits (grouped via attributes) | Standard OTel        | Medium     |
| D — Span snapshots          | ✅ Fully accurate       | ✅ Single span                        | Custom backend       | High       |

For most use cases, **Option B** (span links) or **Option C** (skip container spans) is the right starting point. Option B gives the most complete picture when your backend renders links. Option C is the safest choice when correctness matters more than grouping.
