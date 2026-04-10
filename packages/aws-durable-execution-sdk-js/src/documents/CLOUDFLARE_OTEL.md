# How Cloudflare Workflows Handles OpenTelemetry Tracing

## Overview

Cloudflare Workflows is a durable execution engine built on Cloudflare Workers. Like the AWS Durable Execution SDK, it supports multi-step workflows with automatic retries, state persistence, and the ability to pause for external events. Its approach to OTel tracing is fundamentally different from Temporal's — and reveals an important architectural choice about where observability responsibility lives.

---

## Two Separate Layers: Workers Tracing vs Workflow Observability

Cloudflare separates observability into two distinct layers that do not currently integrate with each other:

### Layer 1 — Workers Automatic Tracing (General Purpose)

Cloudflare Workers has **automatic, zero-code OTel tracing** built into the `workerd` runtime itself. Enable it with a single config flag:

```jsonc
// wrangler.jsonc
{
  "observability": {
    "traces": {
      "enabled": true,
      "head_sampling_rate": 0.05,
    },
  },
}
```

This automatically instruments every I/O operation in the Worker:

- **Fetch calls** — all outbound HTTP requests with timing, status codes, metadata
- **Binding calls** — KV reads/writes, R2 operations, Durable Object invocations
- **Handler calls** — fetch handlers, scheduled handlers, queue handlers

Traces are OTel-compliant and can be exported to any OTLP-compatible backend (Honeycomb, Grafana, Sentry, Axiom, etc.) with no code changes. Context propagation follows W3C TraceContext standards.

### Layer 2 — Workflows Metrics (Workflow-Specific)

Cloudflare Workflows has its own separate observability system based on **metrics and event logs**, not OTel spans. It exposes a `workflowsAdaptiveGroups` GraphQL dataset with step-level event types:

```
Workflow-level:  WORKFLOW_QUEUED, WORKFLOW_START, WORKFLOW_SUCCESS,
                 WORKFLOW_FAILURE, WORKFLOW_TERMINATED

Step-level:      STEP_START, STEP_SUCCESS, STEP_FAILURE,
                 SLEEP_START, SLEEP_COMPLETE,
                 ATTEMPT_START, ATTEMPT_SUCCESS, ATTEMPT_FAILURE
```

These are queryable via GraphQL with dimensions like `workflowName`, `instanceId`, `stepName`, `stepCount`. This is useful for dashboards and alerting but is **not OTel** — it does not produce spans, does not integrate with tracing backends, and does not connect to the Workers automatic tracing layer.

---

## The Gap: No OTel Spans for Workflow Steps

This is the critical finding: **Cloudflare Workflows does not produce OTel spans for `step.do()` executions**.

When a Workflow runs, the Workers automatic tracing captures the Worker invocation as a span (the handler call). But the individual `step.do()` calls inside the workflow — the logical units of durable work — are not represented as OTel spans. They appear in the Workflows metrics system as event log entries, but not in the trace tree.

```typescript
export class MyWorkflow extends WorkflowEntrypoint {
  async run(event: WorkflowEvent, step: WorkflowStep) {
    // This Worker invocation → automatic Workers span ✅

    const result = await step.do("fetch-data", async () => {
      // This step → Workflows metrics event ✅
      // This step → OTel span ❌ (not produced)
      return fetch("https://api.example.com/data");
      // This fetch → automatic Workers span ✅ (the outbound HTTP call)
    });

    await step.sleep("wait", "1 hour");
    // This sleep → Workflows metrics event ✅
    // This sleep → OTel span ❌ (not produced)
  }
}
```

What you get in the trace is the Worker invocation span with child spans for any I/O operations (fetch calls, KV reads, etc.) that happen inside the step. But there is no span representing the step itself as a logical unit.

---

## Why This Approach Sidesteps the Ancestor Span Problem

Cloudflare's architecture avoids the ancestor span problem described in `OTEL_ANCESTOR_SPANS.md` by simply not creating container or step spans at the workflow level. There are no open ancestor spans to worry about at termination points because the tracing layer (Workers automatic tracing) only sees individual Worker invocations — each of which is a short-lived, bounded execution.

When a workflow hits `step.sleep('1 hour')`:

- The current Worker invocation ends normally
- The Workers tracing span for that invocation ends cleanly ✅
- A future Worker invocation starts when the sleep completes
- That invocation gets its own fresh span ✅
- The two invocations are not connected in the trace tree ⚠️

The trade-off: **no ancestor span problem, but also no cross-invocation trace continuity**. The two Worker invocations that together represent one logical workflow execution appear as completely separate, unrelated traces.

---

## Comparison with Temporal's Approach

| Aspect                      | Cloudflare Workflows                  | Temporal                             |
| --------------------------- | ------------------------------------- | ------------------------------------ |
| OTel integration            | Automatic, runtime-level, zero-code   | Interceptor-based, opt-in            |
| Step/activity spans         | ❌ Not produced                       | ✅ Produced per activity             |
| Cross-invocation continuity | ❌ No connection between invocations  | ⚠️ Split but linked via headers      |
| Replay guard needed         | N/A (no workflow-level spans)         | ✅ Required (`IsReplaying()`)        |
| Ancestor span problem       | Avoided by not having container spans | Partially addressed via split traces |
| Workflow-specific metrics   | ✅ Rich step-level event log          | ✅ Via SDK metrics                   |
| Custom spans in steps       | ✅ Via standard OTel in step code     | ✅ Via standard OTel in activities   |

---

## What Custom Spans Look Like Inside Steps

Although Cloudflare does not produce step-level spans automatically, developers can add custom OTel spans inside step functions using the standard OTel JS API (browser-compatible subset, since Workers runs in V8 isolates, not Node.js):

```typescript
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("my-workflow");

export class MyWorkflow extends WorkflowEntrypoint {
  async run(event: WorkflowEvent, step: WorkflowStep) {
    const result = await step.do("process-order", async () => {
      // Custom span inside the step — this works
      const span = tracer.startActiveSpan("validate-order", (span) => {
        try {
          const validated = validateOrder(event.params);
          span.setStatus({ code: SpanStatusCode.OK });
          return validated;
        } catch (e) {
          span.recordException(e);
          throw e;
        } finally {
          span.end();
        }
      });
      return span;
    });
  }
}
```

These custom spans appear as children of the Worker invocation span. They are correctly bounded within a single invocation and have no ancestor span problem. However, they are not automatically connected to custom spans from a previous invocation of the same workflow.

---

## The V8 Isolate Constraint

Cloudflare Workers runs in V8 isolates, not Node.js. This has a direct impact on OTel:

- The standard `@opentelemetry/sdk-node` package does **not** work in Workers
- `AsyncLocalStorage` is available (Cloudflare added Node.js compatibility for it), so OTel's context propagation mechanism works
- The browser-compatible OTel packages (`@opentelemetry/api`, `@opentelemetry/sdk-trace-base`, OTLP HTTP exporter) work correctly
- The automatic Workers tracing is implemented at the `workerd` runtime level, bypassing the OTel SDK entirely

This is why Cloudflare chose runtime-level automatic instrumentation rather than SDK-level instrumentation — it works regardless of which OTel packages are available in the user's code.

---

## The AWS Lambda Equivalent

The AWS Durable Execution SDK already has the equivalent of Cloudflare's two-layer architecture — it just isn't framed that way.

**Layer 1 — Lambda automatic instrumentation (already exists):**
AWS Lambda provides X-Ray and Lambda Insights, which automatically trace Lambda invocations, outbound HTTP calls, and AWS SDK calls (DynamoDB, S3, etc.) at the runtime level. This is the direct equivalent of Cloudflare's Workers automatic tracing. It requires no code in the SDK and works regardless of what the user's workflow does.

**Layer 2 — Workflow-level observability (our plugin system):**
The SDK's instrumentation plugin interface (`onOperationStart`, `onOperationEnd`, `onOperationAttemptStart/End`, etc.) is the equivalent of Cloudflare's `workflowsAdaptiveGroups` event log. It provides step-level lifecycle events — start, success, failure, retry — that are specific to the durable execution model and not visible to Lambda's runtime-level tracing.

The parallel is exact:

| Cloudflare                                | AWS Lambda + Durable Execution SDK                               |
| ----------------------------------------- | ---------------------------------------------------------------- |
| Workers automatic tracing (runtime-level) | X-Ray / Lambda auto-instrumentation                              |
| Workflows metrics event log               | SDK instrumentation plugin hooks                                 |
| No step-level OTel spans by default       | Same — SDK does not produce them by default                      |
| Custom spans inside step code             | Same — standard OTel works inside `step.do()` / `context.step()` |

A user who wants step-level OTel spans writes a plugin that bridges Layer 2 into Layer 1 — calling the OTel API from `onOperationStart/End` to create spans that appear as children of the Lambda invocation span that X-Ray or the OTel Lambda layer already created. The SDK does not need to know about OTel at all.

---

## Key Takeaways for the AWS Durable Execution SDK

| Cloudflare approach                               | Relevance to AWS Durable Execution SDK                                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Separate metrics system for workflow-level events | Our plugin's `onOperationStart/End` hooks serve this purpose — step-level events without requiring OTel |
| No OTel spans for steps by default                | Validates the plugin model: step spans are opt-in, not automatic                                        |
| Runtime-level automatic tracing for I/O           | Lambda has X-Ray for this; not our SDK's concern                                                        |
| No cross-invocation trace continuity              | Same reality we face; Cloudflare accepts this trade-off                                                 |
| No ancestor span problem                          | Achieved by having no container/step spans — same as our Option C in `OTEL_ANCESTOR_SPANS.md`           |
| Custom spans work inside steps                    | Same in our SDK — step functions are regular async code, OTel works normally inside them                |

The most important insight: Cloudflare's production system ships with **no OTel spans for workflow steps** and relies on a separate metrics/event system for workflow-level observability. This is a deliberate choice, not a gap. It validates that the ancestor span problem is real enough that a major platform chose to avoid it entirely rather than solve it imperfectly.

---

## References

- [Cloudflare Workflows Overview](https://developers.cloudflare.com/workflows/)
- [Cloudflare Workflows Metrics and Analytics](https://developers.cloudflare.com/workflows/observability/metrics-analytics/)
- [Cloudflare Workers Traces](https://developers.cloudflare.com/workers/observability/traces/)
- [Announcing Workers Automatic Tracing (blog)](https://blog.cloudflare.com/workers-tracing-now-in-open-beta)
- [Cloudflare Workers Spans and Attributes](https://developers.cloudflare.com/workers/observability/traces/spans-and-attributes/)
