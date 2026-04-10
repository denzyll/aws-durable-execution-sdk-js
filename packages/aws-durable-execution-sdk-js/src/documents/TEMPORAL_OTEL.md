# How Temporal Handles OpenTelemetry Tracing

## Overview

Temporal is a durable workflow orchestration platform with the same fundamental challenge as the AWS Durable Execution SDK: workflow executions span multiple process invocations, involve retries, and coordinate work across distributed workers. Temporal's approach to OTel tracing is well-documented and battle-tested in production, making it a useful reference for understanding the tradeoffs.

---

## The Interceptor Model

Temporal does not embed OTel directly into its core SDK. Instead, it ships OTel support as an **interceptor** — a separate, optional component that wraps the SDK's internal call points. This is the same philosophy as the plugin model described in `INSTRUMENTATION_PLUGIN.md`.

The interceptor is registered at startup on both the client and the worker:

```typescript
// TypeScript
import { OpenTelemetryWorkflowClientCallsInterceptor } from "@temporalio/interceptors-opentelemetry";

const worker = await Worker.create({
  interceptors: {
    workflowModules: [require.resolve("./otel-workflow-interceptor")],
    activityInbound: [
      (ctx) => new OpenTelemetryActivityInboundInterceptor(ctx),
    ],
  },
});
```

```python
# Python
from temporalio.contrib.opentelemetry import TracingInterceptor

client = await Client.connect(
    "localhost:7233",
    interceptors=[TracingInterceptor()],
)
```

```go
// Go
tracingInterceptor, _ := opentelemetry.NewTracingInterceptor(
    opentelemetry.TracerOptions{},
)
c, _ := client.Dial(client.Options{
    Interceptors: []interceptor.ClientInterceptor{tracingInterceptor},
})
```

---

## Context Propagation: Headers, Not AsyncLocalStorage

The most important design decision in Temporal's OTel implementation is **how trace context crosses boundaries**.

In a standard Node.js application, OTel uses `AsyncLocalStorage` to propagate the active span context through async call chains. This works within a single process but breaks completely when:

- A workflow suspends and resumes on a different worker
- An activity runs on a different machine than the workflow
- A retry happens after a process restart

Temporal solves this by **serializing the trace context into Temporal's message headers** — the same protobuf headers used to pass workflow input and activity arguments. When a workflow schedules an activity, the interceptor injects the current `traceparent` header into the activity task. When the worker picks up that task (potentially on a different machine), the interceptor extracts the header and restores the trace context before executing the activity.

```
Client                    Temporal Server              Worker
  │                            │                          │
  │── StartWorkflow ──────────>│                          │
  │   headers: {traceparent}   │                          │
  │                            │── DispatchWorkflowTask ->│
  │                            │   headers: {traceparent} │
  │                            │                          │── extract context
  │                            │                          │── create "RunWorkflow" span
  │                            │                          │── execute workflow code
  │                            │                          │── schedule activity
  │                            │                          │   inject traceparent into task
  │                            │<── ActivityTask ─────────│
  │                            │── DispatchActivityTask ->│ (same or different worker)
  │                            │   headers: {traceparent} │
  │                            │                          │── extract context
  │                            │                          │── create "RunActivity" span
  │                            │                          │── execute activity code
```

This is compatible across all Temporal SDKs (Go, Java, Python, TypeScript, .NET) as long as they use compatible W3C TraceContext propagators.

---

## Span Structure

The interceptor creates two spans per operation — one on the **caller side** and one on the **executor side**:

```
[StartWorkflow: OrderWorkflow]          ← created by client when workflow is started
  └── [RunWorkflow: OrderWorkflow]      ← created by worker when workflow task executes
        ├── [StartActivity: Validate]   ← created by workflow when activity is scheduled
        │     └── [RunActivity: Validate] ← created by worker when activity executes
        │           ├── [check_inventory]  ← custom span inside activity
        │           └── [validate_address] ← custom span inside activity
        ├── [StartActivity: Payment]
        │     └── [RunActivity: Payment]
        │           └── [payment_api.charge]
        └── [StartActivity: Fulfill]
              └── [RunActivity: Fulfill]
```

The gap between `StartActivity` and `RunActivity` shows how long the activity waited in the task queue — a useful signal for worker scaling.

---

## The Replay Problem

Temporal workflows use the same replay model as the AWS Durable Execution SDK: on every worker invocation, the workflow function re-executes from the beginning, with completed steps returning their checkpointed results.

Without a replay guard, the interceptor would create duplicate spans on every replay. Temporal's solution is a **`workflow.IsReplaying()` check** built into the interceptor:

```go
// From Temporal's Go SDK internals
if !workflow.IsReplaying(ctx) {
    // Only create spans during live execution, not replay
    _, span := tracer.Start(ctx, "workflow-operation")
    defer span.End()
}
```

The Python SDK exposes this as `always_create_workflow_spans=False` (the default) on the `TracingInterceptor`:

```python
# Default: spans only created during live execution
TracingInterceptor(always_create_workflow_spans=False)

# Set to True only for debugging — will produce duplicate spans on replay
TracingInterceptor(always_create_workflow_spans=True)
```

The TypeScript SDK handles this through the workflow sandbox — workflow code runs in an isolated V8 context where direct OTel calls are not available. Tracing in workflows goes through **Sinks**, which have a `callDuringReplay: false` option:

```typescript
// Sinks are the TypeScript mechanism for side effects from workflow code
const sinks: InjectedSinks<TracingSinks> = {
  tracer: {
    startSpan: {
      fn(workflowInfo, name, attributes) {
        /* create span */
      },
      callDuringReplay: false, // ← replay guard
    },
  },
};
```

---

## Span Links for Async Causality

For cases where a parent-child span relationship would misrepresent causality — such as a long-running workflow that was started by an HTTP request that returned 202 immediately — Temporal recommends **span links** rather than parent-child nesting:

```go
// Extract the upstream trace context from the HTTP request
carrier := propagation.MapCarrier{}
otel.GetTextMapPropagator().Inject(ctx, carrier)

// Store it in workflow input
workflowInput := OrderInput{
    TraceCarrier: carrier,
}

// On the worker side, reconstruct as a link, not a parent
if !workflow.IsReplaying(ctx) {
    parentCtx := otel.GetTextMapPropagator().Extract(
        context.Background(),
        propagation.MapCarrier(workflowInput.TraceCarrier),
    )
    _, span := tracer.Start(parentCtx, "order-workflow",
        trace.WithLinks(trace.LinkFromContext(parentCtx)),
        trace.WithSpanKind(trace.SpanKindConsumer),
    )
    defer span.End()
}
```

The reasoning: a parent-child relationship implies the child is synchronously nested within the parent. A workflow that runs for four hours after an HTTP request that returned in 50ms is not synchronously nested — it is causally downstream. Span links represent this honestly.

---

## Activities vs Workflows: Where Telemetry Lives

Temporal's production guidance is clear: **put most telemetry in activities, not workflows**.

|              | Workflows                              | Activities                        |
| ------------ | -------------------------------------- | --------------------------------- |
| Replay       | Re-executes on every replay            | Executes exactly once per attempt |
| OTel spans   | Require replay guard                   | Standard OTel, no guard needed    |
| Metrics      | Must guard with `!IsReplaying()`       | Standard metrics, no guard needed |
| Logging      | Use SDK context logger (replay-safe)   | Any logger works                  |
| Custom spans | Via Sinks (TypeScript) or replay guard | Direct OTel API calls             |

This maps directly to the AWS Durable Execution SDK model: operations inside `context.step()` are like Temporal activities — they execute once per attempt and are the right place for detailed telemetry. Code outside steps (in the workflow body) is like Temporal workflow code — it replays and requires guards.

---

## Scheduled Workflows: Avoid Mega-Traces

A specific pitfall Temporal documents: when using scheduled (recurring) workflows, the default interceptor behavior can reuse the same parent trace context across multiple scheduled runs. This causes all runs to accumulate under one trace — a "mega-trace" that is unusable during incident response.

The fix is to break trace context at the schedule boundary and start a new root span per scheduled run, using links only where intentional causal relationships exist.

---

## Container Operations: Child Workflows and Parallel Activities

The AWS Durable Execution SDK has explicit container operations — `runInChildContext`, `parallel`, and `map` — that act as parent spans for nested operations. Temporal has equivalents, but they work fundamentally differently, which is why Temporal largely avoids the ancestor span problem for these cases.

| AWS Durable Execution SDK     | Temporal equivalent                                   |
| ----------------------------- | ----------------------------------------------------- |
| `context.runInChildContext()` | `workflow.executeChildWorkflow()`                     |
| `context.parallel()`          | `Promise.all([executeActivity(), executeActivity()])` |
| `context.map()`               | Loop + `Promise.all()` over `executeActivity()`       |

### Child Workflows Are Separate Executions

In Temporal, `executeChildWorkflow()` does not run nested code in the same process. It launches a **separate, independent workflow execution** on the Temporal server — with its own workflow ID, its own event history, and its own worker invocations. This means:

- The child workflow gets its own `RunWorkflow` span, created in its own worker invocation
- The parent workflow's `RunWorkflow` span ends when the parent's workflow task completes (which may be while waiting for the child)
- The child's spans are linked back to the parent via the `traceparent` header injected when `executeChildWorkflow` was called

There is no "open parent span waiting for a child to finish." The parent span ends at the task boundary. The child is a separate trace segment, linked via headers. The ancestor span problem does not arise.

### Parallel Activities Have No Container Span

For `Promise.all` over activities (the equivalent of our `parallel`), Temporal schedules multiple activities in one workflow task and then suspends. The `RunWorkflow` span ends at suspension. Each activity gets its own `RunActivity` span. On resume, a new `RunWorkflow` span is created. There is **no parallel container span** wrapping the activities — the grouping is implicit from the shared `traceId` and the fact that all activity spans were scheduled in the same workflow task.

### Why This Matters for Our SDK

Temporal avoids the ancestor span problem for container operations because it has **no container spans**. The trace hierarchy is flat: `RunWorkflow` → `RunActivity`. There is no `RunChildContext`, `RunParallel`, or `RunMap` span wrapping children.

Our SDK's `runInChildContext`, `parallel`, and `map` create explicit container spans that have no equivalent in Temporal's model. This is a deliberate design choice — container spans provide useful grouping and timing information — but it is the root cause of the ancestor span problem described in `OTEL_ANCESTOR_SPANS.md`. Temporal sidesteps the problem by not having container spans at all.

---

## What Temporal Does Not Solve

Temporal's OTel implementation does not solve the ancestor span problem described in `OTEL_ANCESTOR_SPANS.md`. When a workflow suspends (e.g. waiting for a timer or signal), any open spans are terminated at the suspension point. On resume, new spans are created. The trace is split across invocations.

Temporal's approach is essentially **Option A** from `OTEL_ANCESTOR_SPANS.md`: end spans at the suspension point, create new spans on resume, and rely on the shared `traceId` and span links to correlate the segments. The `RunWorkflow` span ends when the workflow task completes (which may be mid-execution if the workflow suspends), and a new `RunWorkflow` span is created when the next workflow task executes.

This means a single logical workflow execution produces multiple `RunWorkflow` spans — one per workflow task. They share the same `traceId` and are linked, but each has its own start and end time representing only the compute time of that task, not the full wall-clock duration of the workflow.

---

## Key Takeaways for the AWS Durable Execution SDK

| Temporal approach                                  | Relevance to AWS Durable Execution SDK                                  |
| -------------------------------------------------- | ----------------------------------------------------------------------- |
| OTel as an interceptor/plugin, not core SDK        | Same: plugin model in `INSTRUMENTATION_PLUGIN.md`                       |
| Context propagated via message headers             | SDK can propagate via checkpoint metadata or operation attributes       |
| Replay guard (`IsReplaying()`)                     | SDK handles this: `onOperationStart` not called for replayed operations |
| Span links for async causality                     | Recommended approach in `OTEL_ANCESTOR_SPANS.md` Option B               |
| Activities as the primary telemetry surface        | Steps are the equivalent — leaf operations with accurate timing         |
| Span per workflow task, not per workflow execution | Same split-trace reality; no magic solution exists                      |

---

## References

- [Temporal TypeScript SDK — Observability](https://docs.temporal.io/develop/typescript/observability)
- [Temporal Python SDK — TracingInterceptor](https://python.temporal.io/temporalio.contrib.opentelemetry.TracingInterceptor.html)
- [Temporal Observability in Production Guide (Xgrid)](https://www.xgrid.co/resources/temporal-observability-in-production-guide/)
- [How to Instrument Temporal.io Workflows with OpenTelemetry (OneUptime)](https://oneuptime.com/blog/post/2026-02-06-instrument-temporal-io-workflows-opentelemetry/view)
- [Temporal interceptors-opentelemetry sample (GitHub)](https://github.com/temporalio/samples-typescript/tree/main/interceptors-opentelemetry)
