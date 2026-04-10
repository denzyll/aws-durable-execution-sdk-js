# How Microsoft Azure Durable Functions Handles OpenTelemetry Tracing

## Overview

Azure Durable Functions is Microsoft's durable execution framework built on Azure Functions. Like the AWS Durable Execution SDK, it uses an event-sourcing replay model where the orchestrator function re-executes from the beginning on every invocation. Its approach to OTel tracing is the closest analog to our SDK's situation: same serverless compute model, same replay problem, same lack of a persistent server component.

---

## Execution Model

Durable Functions uses a **task hub** backed by Azure Storage (queues, blobs, tables) to persist orchestration state. The orchestrator function does not run continuously — it is triggered each time an activity completes or an external event arrives, replays from the beginning, and suspends again. This is functionally identical to the AWS Durable Execution SDK's replay model.

```
Client → Start orchestration
Orchestrator runs → schedules Activity A → suspends
Activity A executes → completes → stored in task hub
Orchestrator replays from top → Activity A returns cached result
  → schedules Activity B → suspends
Activity B executes → completes
Orchestrator replays from top → A cached, B cached → orchestration complete
```

The `context.IsReplaying` property (available in all SDK languages) is the built-in replay guard, equivalent to Temporal's `workflow.IsReplaying()`.

---

## Built-in Distributed Tracing (V2)

Durable Functions has a built-in distributed tracing feature called **Distributed Tracing V2**, enabled via `host.json`:

```json
{
  "extensions": {
    "durableTask": {
      "tracing": {
        "distributedTracingEnabled": true,
        "version": "V2"
      }
    }
  }
}
```

This produces OTel-compatible spans visible in Application Insights as a Gantt chart. The span structure per orchestration:

```
[orchestration: OrderOrchestrator]     ← orchestration-level span
  ├── [activity: ValidateOrder]        ← per activity execution
  ├── [activity: ProcessPayment]
  └── [activity: ShipOrder]
```

Key characteristics:

- Spans are produced by the **Durable Task Framework extension**, not user code
- Activity spans are created per execution (not per replay)
- The orchestration span covers the full logical lifetime of the orchestration
- W3C TraceContext propagation is used for cross-service correlation
- Replay events are filtered out by default (`isReplay: false` filter)

The built-in tracking also emits lifecycle events to Application Insights with an `isReplay` field, allowing queries to filter out replay noise:

```kusto
traces
| where customDimensions["prop__isReplay"] != true
| where customDimensions["prop__instanceId"] == "my-instance-id"
| sort by timestamp asc
```

---

## Custom OTel Spans: The Replay Guard Pattern

For custom spans beyond what the built-in tracing provides, the `context.IsReplaying` check is mandatory:

```csharp
// C# — replay-aware custom span
[Function("OrderOrchestrator")]
public async Task<OrderResult> RunOrchestrator(
    [OrchestrationTrigger] TaskOrchestrationContext context)
{
    // Only create span when NOT replaying
    using var span = !context.IsReplaying
        ? activitySource.StartActivity("orchestration.order-processing",
            tags: new() { ["order.id"] = context.GetInput<string>() })
        : null;

    var result = await context.CallActivityAsync<OrderResult>("ProcessOrder", input);

    span?.SetTag("order.status", result.Status);
    return result;
}
```

```javascript
// JavaScript — replay guard
module.exports = df.orchestrator(function* (context) {
  if (!context.df.isReplaying) {
    // safe to create spans or log here
  }
  yield context.df.callActivity("ProcessOrder", input);
});
```

Activity functions have no replay concern — they execute exactly once per attempt:

```csharp
[Function("ProcessOrder")]
public async Task<OrderResult> ProcessOrder([ActivityTrigger] string orderId)
{
    // No replay guard needed — activities never replay
    using var span = activitySource.StartActivity("activity.process-order");
    span?.SetTag("order.id", orderId);
    // ...
}
```

---

## Context Propagation Between Orchestrator and Activities

Durable Functions runs orchestrators and activities in separate function invocations. Trace context is **not automatically propagated** between them for custom spans — it must be passed explicitly as part of the activity input:

```csharp
// Orchestrator: inject trace context into activity input
var activityInput = new ActivityInput
{
    OrderId = orderId,
    TraceContext = GetCurrentTraceContext() // serialize W3C traceparent
};
await context.CallActivityAsync("ProcessOrder", activityInput);

// Activity: extract and restore parent context
[Function("ProcessOrder")]
public async Task<OrderResult> ProcessOrder([ActivityTrigger] ActivityInput input)
{
    var parentContext = ExtractTraceContext(input.TraceContext);
    using var span = activitySource.StartActivity(
        "activity.process-order",
        ActivityKind.Internal,
        parentContext);  // ← linked to orchestrator's span
    // ...
}
```

The built-in Distributed Tracing V2 handles this automatically. Manual propagation is only needed for custom spans beyond the built-in ones.

---

## Container Operations: Fan-Out/Fan-In and Sub-Orchestrations

Durable Functions has explicit container-like operations:

### Fan-Out/Fan-In (equivalent to our `parallel`/`map`)

```csharp
// Fan-out: start multiple activities in parallel
var tasks = new List<Task<int>>();
foreach (var item in items)
{
    tasks.Add(context.CallActivityAsync<int>("ProcessItem", item));
}
// Fan-in: wait for all
var results = await Task.WhenAll(tasks);
```

From a tracing perspective, **there is no container span for fan-out/fan-in**. Each `CallActivityAsync` produces its own `activity:` span as a sibling under the orchestration span. The parallel grouping is visible from the overlapping timestamps in the Gantt chart, but there is no dedicated "fan-out" or "parallel" span wrapping them.

This is the same approach as Temporal and Restate — no container spans for parallel operations.

### Sub-Orchestrations (equivalent to our `runInChildContext`)

```csharp
// Call a sub-orchestration
var result = await context.CallSubOrchestratorAsync<string>(
    "SubOrchestrator", instanceId, input);
```

Sub-orchestrations create a **child orchestration instance** — a separate orchestration with its own instance ID, its own replay lifecycle, and its own span tree. The built-in tracing links the child orchestration's spans to the parent via the W3C trace context propagated through the sub-orchestration input.

The span structure:

```
[orchestration: MainOrchestrator]
  ├── [activity: PrepareData]
  └── [orchestration: SubOrchestrator]    ← child orchestration span
        ├── [activity: SubTask1]
        └── [activity: SubTask2]
```

Sub-orchestrations are the closest thing Durable Functions has to a container span — but like Temporal's child workflows, the child is a separate execution with its own lifecycle, not a nested span within the parent's execution.

---

## The Ancestor Span Problem

Durable Functions faces the same ancestor span problem as our SDK. The built-in Distributed Tracing V2 solves it by having the **Durable Task Framework extension** (not user code) manage the orchestration-level span. The extension knows the full lifecycle of the orchestration — when it started, when it suspended, when it resumed — and can produce a single orchestration span with accurate timing.

For custom spans created in user code, the `IsReplaying` guard prevents duplicate spans but does not solve the timing problem for spans that cross suspension points. The recommended pattern (from Microsoft's documentation) is to use **phase-based spans** — create a span for each logical phase of the orchestration, end it before the suspension point, and start a new span after resumption:

```csharp
// Phase 1: submission
using (var submitSpan = !context.IsReplaying
    ? activitySource.StartActivity("phase.submit") : null)
{
    await context.CallActivityAsync("SendRequest", input);
} // span ends here, before suspension

// Suspension point — waiting for external event (could be days)
var approval = await context.WaitForExternalEvent<string>("Approved");

// Phase 2: post-approval (new span, no ancestor span problem)
using (var processSpan = !context.IsReplaying
    ? activitySource.StartActivity("phase.process") : null)
{
    await context.CallActivityAsync("ExecuteApproval", approval);
}
```

This is essentially **Option A from `OTEL_ANCESTOR_SPANS.md`** — accept split traces, use phase-level spans with accurate timing per phase.

---

## Comparison with Other Platforms

| Aspect                         | Azure Durable Functions                                     | Temporal                    | Cloudflare              | Restate                  |
| ------------------------------ | ----------------------------------------------------------- | --------------------------- | ----------------------- | ------------------------ |
| Built-in OTel tracing          | ✅ Distributed Tracing V2                                   | ✅ Interceptors             | ❌ (Workers layer only) | ✅ Server-side           |
| Orchestration-level span       | ✅ Via extension                                            | ✅ Via interceptor          | ❌                      | ✅ Via server            |
| Activity/step spans            | ✅ Per activity                                             | ✅ Per activity             | ❌                      | ✅ Per ctx.run()         |
| Replay guard                   | ✅ `context.IsReplaying`                                    | ✅ `workflow.IsReplaying()` | N/A                     | N/A (server-side)        |
| Container spans (parallel/map) | ❌ No container span                                        | ❌ No container span        | ❌ No container span    | ❌ No container span     |
| Sub-orchestration spans        | ✅ Child orchestration span                                 | ✅ Child workflow span      | N/A                     | ✅ Child invocation span |
| Ancestor span problem          | ⚠️ Solved by extension for built-in; phase-based for custom | ⚠️ Split traces             | ✅ Avoided              | ✅ Solved (server-side)  |

---

## Key Takeaways for the AWS Durable Execution SDK

Azure Durable Functions is the closest analog to our situation:

| Azure Durable Functions                             | AWS Durable Execution SDK                                             |
| --------------------------------------------------- | --------------------------------------------------------------------- |
| `context.IsReplaying` replay guard                  | SDK handles via `onOperationStart` not firing for replayed ops        |
| Built-in Distributed Tracing V2 (extension-managed) | No equivalent built-in; plugin model fills this role                  |
| Phase-based spans for cross-suspension tracing      | Same recommendation in `OTEL_ANCESTOR_SPANS.md` Option A/B            |
| No container spans for fan-out/fan-in               | Our SDK has `parallel`/`map` container spans — unique to our SDK      |
| Sub-orchestration = child orchestration instance    | Our `runInChildContext` runs in the same invocation — different model |
| Manual context propagation for custom spans         | Same — OTel plugin must propagate context through checkpoint metadata |

The most important observation: **Azure Durable Functions is the only platform surveyed that has a built-in solution for the orchestration-level span** (Distributed Tracing V2) while still running on serverless compute without a persistent server. It achieves this by having the Durable Task Framework extension — which runs as part of the Azure Functions host — manage the span lifecycle. The extension has access to the full orchestration history and can produce accurate spans without relying on user code.

Our SDK does not have an equivalent extension layer. The plugin model is the correct response: give users the lifecycle hooks to implement whatever tracing strategy fits their needs.

---

## References

- [Diagnostics in Durable Functions](https://docs.azure.cn/en-us/azure-functions/durable/durable-functions-diagnostics)
- [Distributed Tracing V2 for Durable Functions (Public Preview)](https://azure.microsoft.com/en-us/updates/public-preview-distributed-tracing-v2-for-durable-functions/)
- [How to Instrument Azure Durable Functions with OpenTelemetry (OneUptime)](https://oneuptime.com/blog/post/2026-02-06-instrument-azure-durable-functions-opentelemetry/view)
- [Fan-out/fan-in scenarios in Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-cloud-backup)
