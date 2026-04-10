# How Restate Handles OpenTelemetry Tracing

## Overview

Restate is a durable execution platform with a replay-based execution model similar to the AWS Durable Execution SDK. Its approach to OTel tracing is architecturally the most interesting of the three platforms surveyed (Temporal, Cloudflare, Restate) because it solves the ancestor span problem in a fundamentally different way: **tracing is owned by the Restate server, not the SDK or the user's code**.

---

## Architecture: Server-Side Tracing

The most important distinction about Restate's tracing model is where spans are created:

- **Temporal**: Spans created in the SDK (interceptors in user code)
- **Cloudflare**: Spans created in the Workers runtime (automatic, zero-code)
- **Restate**: Spans created in the **Restate server** (the sidecar/infrastructure component)

Restate is a separate server process that sits between the caller and the user's service. Every invocation goes through the Restate server, which manages the journal, handles retries, and orchestrates execution. Because the server sees every operation — including sleeps, state reads, service calls — it can produce accurate, complete OTel spans without any involvement from the user's code.

Configuration is on the server, not in the SDK:

```bash
# Configure tracing on the Restate server
restate-server --tracing-endpoint http://localhost:4317

# Or in config file
[tracing-headers]
authorization = "Bearer some-auth-token"
```

No SDK changes, no OTel packages in user code, no interceptors to register.

---

## Span Structure

The Restate server produces a two-level span structure per invocation:

```
[ingress_invoke]          ← HTTP request received by Restate server
  └── [invoke]            ← Restate invoked the service deployment
        ├── [sleep]       ← ctx.sleep() call recorded in journal
        ├── [call]        ← ctx.serviceClient().method() call
        ├── [state_get]   ← ctx.get() state read
        └── [state_set]   ← ctx.set() state write
```

Key points:

- `ingress_invoke` represents the external HTTP request arriving at Restate
- `invoke` represents Restate dispatching the invocation to the service
- All context operations (`sleep`, `call`, `state_get`, etc.) appear as child spans of `invoke`
- Span tags contain metadata: call arguments, invocation ID, service name

For cross-service calls, child invocations are **automatically linked** to the parent invocation in the trace. One-way calls (fire-and-forget) are shown as separate traces, linked by the `restate.invocation.id` tag rather than parent-child span nesting.

---

## How Restate Solves the Ancestor Span Problem

Restate's server-side tracing model sidesteps the ancestor span problem entirely, but through a different mechanism than Cloudflare (which avoids it by having no step spans) or Temporal (which accepts split traces).

**The key insight:** The Restate server has a persistent view of the entire invocation lifecycle. It knows when an invocation started, when it suspended (e.g. for a sleep), and when it resumed. It does not need to create spans in the user's process — it creates them in the server process, which never freezes.

When a service hits `ctx.sleep('1 hour')`:

- The user's service process returns (the invocation suspends)
- The Restate server records the sleep in the journal
- The Restate server creates a `sleep` span with the correct start time
- One hour later, the Restate server resumes the invocation
- The `sleep` span ends with the correct end time (1 hour duration)
- The `invoke` span remains open in the server throughout

The `invoke` span is never in the user's process — it lives in the Restate server, which is always running. There is no freeze problem because the span owner never freezes.

```
Restate Server (always running):
  [invoke span — open for entire invocation lifetime]
    ├── [sleep span — accurate 1-hour duration] ✅
    └── [call span — accurate duration] ✅

User's Service Process (freezes/resumes):
  (no spans — tracing is not the service's responsibility)
```

---

## The Replay Model and Tracing

Restate uses the same journal-based replay model as the AWS Durable Execution SDK. When a service resumes after a suspension, it replays from the beginning, with completed journal entries returning their cached results.

Because tracing is server-side, **replay is completely invisible to the tracing system**. The server does not re-emit spans for replayed operations — it already has the correct spans from the original execution. There is no replay guard needed, no duplicate spans, no `IsReplaying()` check.

This is the cleanest solution to the replay problem of any platform surveyed.

---

## Custom Spans in User Code

Restate does not prevent users from adding custom OTel spans inside their service handlers. Standard OTel SDK usage works normally:

```typescript
import * as restate from "@restatedev/restate-sdk";
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("my-service");

const myService = restate.service({
  name: "myService",
  handlers: {
    processOrder: async (ctx: restate.Context, order: Order) => {
      // Custom span inside handler — works normally
      return tracer.startActiveSpan("validate-order", async (span) => {
        try {
          const result = await ctx.run("validate", () => validate(order));
          span.setStatus({ code: SpanStatusCode.OK });
          return result;
        } finally {
          span.end();
        }
      });
    },
  },
});
```

These custom spans appear as children of the `invoke` span that the Restate server created. The W3C TraceContext header is propagated from the server to the service, so custom spans automatically nest under the server-created `invoke` span.

However, custom spans inside `ctx.run()` (the equivalent of our `context.step()`) face the same replay problem as any other platform: if the handler replays, the custom span code runs again. Restate's documentation does not provide a built-in replay guard for user-created spans — users must handle this themselves if they add custom spans inside handlers.

---

## Context Propagation

Restate propagates trace context using W3C TraceContext headers, compatible with all standard OTel backends. When an HTTP request arrives at Restate with a `traceparent` header, the `ingress_invoke` span is created as a child of the incoming trace context, connecting the Restate invocation to the upstream caller's trace.

For cross-service calls within Restate, context propagation is automatic — the server injects the trace context into the outbound invocation, so child service spans are correctly nested under the parent.

---

## Comparison with Other Platforms

| Aspect                      | Restate                          | Temporal                     | Cloudflare                      |
| --------------------------- | -------------------------------- | ---------------------------- | ------------------------------- |
| Where spans are created     | Restate server                   | SDK interceptors (user code) | Workers runtime (automatic)     |
| Step/operation spans        | ✅ Server creates them           | ✅ SDK creates per activity  | ❌ Not produced                 |
| Ancestor span problem       | ✅ Solved (server never freezes) | ⚠️ Split traces              | ✅ Avoided (no container spans) |
| Replay guard needed         | ✅ Not needed (server-side)      | ✅ Required                  | N/A                             |
| Cross-invocation continuity | ✅ Single `invoke` span          | ⚠️ Split but linked          | ❌ No connection                |
| Custom spans in handlers    | ✅ Works, but replay risk        | ✅ Works with guard          | ✅ Works                        |
| OTel in user code required  | ❌ Not required                  | ✅ Required (interceptors)   | ❌ Not required                 |
| Infrastructure dependency   | ✅ Requires Restate server       | ✅ Requires Temporal server  | ✅ Requires Cloudflare          |

---

## Container Operations: Parallel, Map, and Nested Calls

Restate does not have explicit container operations like our `runInChildContext`, `parallel`, or `map`. Instead, it uses two patterns:

### Parallel Execution — `RestatePromise.all()` / `restate.gather()`

Restate explicitly **disallows** native `Promise.all()` over context operations because parallel calls that use the Restate context can execute in a different order during replays, breaking determinism. Instead it provides its own durable parallel primitive:

```typescript
// TypeScript
const [result1, result2] = await RestatePromise.all([
  ctx.run("task1", () => doTask1()),
  ctx.run("task2", () => doTask2()),
]);
```

```python
# Python
result1, result2 = await restate.gather(
    ctx.run("task1", do_task1),
    ctx.run("task2", do_task2),
)
```

From a tracing perspective, `RestatePromise.all()` is not a container span. Each `ctx.run()` inside it produces its own `run` span as a child of the parent `invoke` span. The parallel grouping is visible in the Restate UI (which shows concurrent execution) but is not represented as a dedicated span in the OTel trace.

### Nested Service Calls — The Restate Equivalent of `runInChildContext`

Restate's equivalent of `runInChildContext` is calling another Restate service or workflow:

```typescript
const result = await ctx.serviceClient(AnotherService).process(input);
```

This creates a **child invocation** in the Restate server — a separate `invoke` span linked to the parent. The parent `invoke` span records a `call` child span showing when the call was scheduled. The child invocation gets its own full `invoke` span with its own journal. This is the same model as Temporal's child workflows — the child is a separate trace segment linked to the parent.

### How This Compares to Our SDK

| Our SDK                       | Restate equivalent             | Tracing                                                |
| ----------------------------- | ------------------------------ | ------------------------------------------------------ |
| `context.runInChildContext()` | `ctx.serviceClient().method()` | Child invocation — separate `invoke` span, linked      |
| `context.parallel()`          | `RestatePromise.all()`         | No container span — each `ctx.run()` is a sibling span |
| `context.map()`               | Loop + `RestatePromise.all()`  | No container span — each item is a sibling span        |

**The critical difference from our SDK:** Restate has no container spans for `parallel` or `map`. The parallel grouping is implicit from the fact that the child spans share the same parent `invoke` span and overlap in time. Our SDK creates explicit `parallel` and `map` container spans, which is why we have the ancestor span problem for those operations — Restate avoids it by not having them.

For `runInChildContext`, Restate's model (separate child invocation = separate `invoke` span) is cleaner than our model (nested span within the same invocation) precisely because the child invocation's span lives in the server and never freezes.

---

## Key Takeaways for the AWS Durable Execution SDK

Restate's approach is the most elegant solution to the ancestor span problem, but it requires a persistent server component that owns the invocation lifecycle. AWS Lambda durable execution does not have an equivalent — the Lambda service manages execution state, but it does not produce OTel spans on behalf of user code.

| Restate approach                                  | AWS Durable Execution SDK situation                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Server-side tracing — server never freezes        | No equivalent; Lambda service does not produce user-level OTel spans                 |
| Single `invoke` span for full invocation lifetime | Not achievable without a persistent server component                                 |
| No replay guard needed                            | Replay guard needed; SDK handles via `onOperationStart` not firing for replayed ops  |
| Custom spans in handlers face replay risk         | Same — custom spans inside `context.step()` are fine; outside steps require care     |
| W3C TraceContext propagation from server          | Lambda/X-Ray propagates context; OTel plugin can read it via `trace.getActiveSpan()` |

The fundamental constraint is that AWS Lambda is a serverless, stateless compute model. There is no persistent Restate-equivalent server that could own the `invoke` span across a freeze/resume cycle. The plugin model is the correct response to this constraint: give users the lifecycle hooks to implement whatever tracing strategy fits their needs, rather than attempting to produce spans that would be incorrect or incomplete.

---

## References

- [Restate Tracing Documentation](https://docs.restate.dev/server/monitoring/tracing)
- [Restate Observability & Control](https://docs.restate.dev/ai/patterns/observability-control)
- [Restate Architecture](https://docs.restate.dev/references/architecture)
