# OTel Ancestor Span Problem: Why Force-Ending Spans Is Wrong and What to Do Instead

## The Problem

When a durable execution hits a termination point (wait, retry timer, invoke), the Lambda process suspends. Any OTel span that is still open at that moment is held in memory. When the process is eventually terminated, that memory is wiped — the span is gone, never exported.

Child spans that completed before the termination were already exported. They carry a `parentSpanId` pointing to the lost parent. In the tracing backend, those children appear orphaned — present but with no parent to attach to.

---

## The Original "Solution": Force-Ending Spans Before Termination

`OTEL_SPAN_FREEZING_ISSUE.md` describes this problem and proposes `endAllActiveParentSpans()` as the fix: walk up the `AsyncLocalStorage` context stack and call `span.end()` on every open ancestor span before the Lambda terminates.

**This trades one problem for two worse ones.**

### Problem 1: Wrong end time

The parent span is ended at the termination point, not when the operation actually completes. A `runInChildContext` that takes 30 seconds total gets a span with a duration of 2 seconds (the time until the wait). The timing data is wrong.

### Problem 2: Split trace on resume

When the Lambda resumes in a new invocation, the code replays from the top. `runInChildContext` runs again, creating a **new** parent span with a **new random `spanId`**. Now there are two spans with the same name:

- Span v1 (`spanId: "abc123"`) — ended at termination, wrong end time, children from invocation 1 underneath it
- Span v2 (`spanId: "xyz789"`) — created on resume, children from invocation 2 underneath it

The trace is split. `step: validate` is under v1. `step: process` (which ran after the wait) is under v2. They are siblings in the trace tree but logically sequential steps in the same operation. The trace does not reflect reality.

`endAllActiveParentSpans()` does not solve the ancestor span problem — it produces incorrect and fragmented data instead of lost data.

---

## The Root Cause

The real issue is that OTel spans have **random `spanId`s** generated at creation time. Every invocation creates new spans with new IDs. There is no way to "resume" a span across a process boundary because the span object — including its ID — lives only in memory.

---

## Three Better Approaches

### Option 1 — Deterministic SpanId, Export Once on Completion

Derive `spanId` deterministically from `operationId` using a hash function. The same `operationId` is stable across all invocations for the same logical operation.

**Flow:**

1. On invocation 1: create parent span with `spanId = hash(operationId)`, `startTime = now`
2. On termination: **do not end the span** — let it be garbage collected, never exported
3. On invocation 2: recreate the span with the **same `spanId`** and **backfilled `startTime`** from checkpoint
4. When the operation completes: end the span — exported **once**, accurate start and end times

The backend receives child spans from all invocations with `parentSpanId = hash(operationId)`, and eventually receives the parent span with the matching `spanId`. The tree assembles correctly.

**How to set a deterministic spanId:**

The OTel SDK does not expose `spanId` as a `startSpan()` parameter. However, the OTel SDK for Node.js (`@opentelemetry/sdk-trace-node`) supports a custom **`IdGenerator`** — a documented extension point:

```typescript
class DurableIdGenerator {
  generateTraceId(): string {
    return crypto.randomBytes(16).toString("hex");
  }

  generateSpanId(): string {
    const operationId = getCurrentOperationId(); // set via context before startSpan()
    if (operationId) {
      return hashToSpanId(operationId); // 8-byte hex derived from operationId
    }
    return crypto.randomBytes(8).toString("hex");
  }
}

const provider = new NodeTracerProvider({
  idGenerator: new DurableIdGenerator(),
});
```

**Backfilling startTime** is already a supported `SpanOptions` field and the SDK already stores `StartTimestamp` in the checkpoint.

**Trade-offs:**

- ✅ Single span per operation, accurate timing, no splits
- ✅ Children from all invocations correctly nest under one parent
- ⚠️ Requires custom `IdGenerator` — SDK extension point, not the standard public API
- ⚠️ Backends using head-based sampling may drop child spans before the parent arrives
- ⚠️ If the execution never completes (timeout, permanent failure), the parent span is never exported — children remain orphaned forever

---

### Option 2 — Span Links Between Invocations

Each invocation creates its own root span with a random `spanId`. When a new invocation starts, it adds a **span link** from the new root span to the previous invocation's root span. OTel links express causal relationships between spans that are not in a strict parent-child hierarchy.

**Flow:**

1. Invocation 1: create root span, export it when the invocation ends (before termination)
2. Store the root span's `spanId` in the checkpoint
3. Invocation 2: create new root span, add a link to invocation 1's root span using the stored `spanId`
4. Each invocation is a complete, self-contained trace segment

```typescript
// On invocation start, retrieve previous invocation's spanId from checkpoint
const previousSpanId = checkpoint.getPreviousInvocationSpanId();

const invocationSpan = tracer.startSpan("durable-invocation", {
  links: previousSpanId
    ? [{ context: reconstructSpanContext(previousSpanId) }]
    : [],
});
```

**Trade-offs:**

- ✅ Standard OTel API, no custom `IdGenerator` needed
- ✅ Each invocation exports a complete, self-contained span immediately
- ✅ Works correctly with head-based sampling
- ✅ If execution never completes, links still connect the segments
- ❌ Trace is split — no single span represents the full operation lifetime
- ❌ Most backends render links as a secondary feature; the split is visible in the UI

---

### Option 3 — Hybrid: Deterministic SpanId + Span Links

Combine both approaches. Use a deterministic `spanId` for the logical operation span (exported once on completion), and also emit span links between invocation root spans as a fallback.

**Flow:**

1. Invocation 1: create operation span with `spanId = hash(operationId)` (not exported yet), create invocation root span (exported on termination)
2. Store invocation root `spanId` in checkpoint
3. Invocation 2: recreate operation span with same `spanId` + backfilled `startTime`, create new invocation root span with a link to invocation 1's root span
4. On completion: operation span exported once with accurate timing; invocation root spans are linked chain

**What each backend sees:**

- If execution completes → deterministic operation span arrives, full tree assembles correctly ✅
- If execution never completes → invocation root spans are linked, children aren't totally orphaned ✅
- Backends that render links get the invocation-by-invocation timeline as a bonus

**Trade-offs:**

- ✅ Single operation span with accurate timing when execution completes
- ✅ Fallback link chain covers the "never completes" edge case
- ✅ Richer view for backends that render links
- ⚠️ Requires both custom `IdGenerator` and storing previous invocation `spanId` in checkpoint
- ⚠️ Most complexity of the three options

---

## Comparison

| Approach                              | End time accurate | Single span  | No orphans on completion | No orphans if never completes | Standard API only     |
| ------------------------------------- | ----------------- | ------------ | ------------------------ | ----------------------------- | --------------------- |
| `endAllActiveParentSpans()` (current) | ❌ Wrong          | ❌ Two spans | ✅                       | ✅                            | ✅                    |
| Option 1 — Deterministic spanId       | ✅                | ✅           | ✅                       | ❌ Orphaned                   | ⚠️ Custom IdGenerator |
| Option 2 — Span links                 | ✅ Per segment    | ❌ Split     | ✅                       | ✅                            | ✅                    |
| Option 3 — Hybrid                     | ✅                | ✅           | ✅                       | ✅                            | ⚠️ Custom IdGenerator |

---

## What Changes in the SDK

Regardless of which option is chosen, `endAllActiveParentSpans()` and all its call sites in the handlers should be removed. It produces incorrect data and is not a valid solution to the ancestor span problem.

The SDK already provides everything needed for any of the three options:

- Stable `operationId` per operation (already used for `hashId()` in span attributes)
- `StartTimestamp` in checkpoint metadata (already used by `withWaitSpan`)
- `onInvocationEnd` plugin hook for flushing the exporter before termination

The choice between options belongs in the OTel adapter plugin, not in the SDK core.

---

## What Happens If Two Spans With the Same spanId Are Exported

With the deterministic spanId approach, the same spanId is generated for a given operation on every replay. The span is only exported once — when `span.end()` is called on completion. Since the SDK's replay logic returns checkpointed results without re-running completed operations, there is no normal path where the same span is exported twice.

If a bug caused it to happen, behavior is backend-dependent:

| Backend                                           | Behavior                                                                            |
| ------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Jaeger                                            | Both stored as separate records — duplicate spans visible in UI                     |
| Zipkin                                            | Merges spans with same `(traceId, spanId)` — later export overwrites earlier fields |
| AWS X-Ray                                         | Likely last write wins                                                              |
| OTLP backends (Honeycomb, Grafana Tempo, Datadog) | Undefined — generally last write wins, no deduplication guarantee                   |

No backend guarantees deduplication. This is not a concern in practice because the SDK prevents completed steps from re-executing on replay.
