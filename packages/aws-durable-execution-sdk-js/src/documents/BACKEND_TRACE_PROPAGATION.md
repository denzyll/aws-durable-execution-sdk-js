# Trace Context Propagation in the Durable Execution Backend

## What the Backend Does Today

When the durable execution service invokes a Lambda function, it passes trace context via the `traceFields` field on the invoke request (see `InvokeLambdaTask.java`):

```java
Invoke20150331Request invoke20150331Request = Invoke20150331Request.builder()
    .traceFields(segmentState.getSwfExecutionMetadata().traceFields())
    // ...
    .build();
```

`traceFields` contains the AWS X-Ray trace header (`X-Amzn-Trace-Id`) from the original invocation. It is stored in `SwfExecutionMetadata` when the execution is first created and passed unchanged to every subsequent Lambda invocation for the lifetime of the execution.

The Lambda runtime reads `traceFields` and sets `_X_AMZN_TRACE_ID` in the environment before the function runs. This is why all invocations of the same durable execution share the same X-Ray `Root` trace ID — the backend ensures continuity.

**Result:** X-Ray tracing works end-to-end across all invocations with no SDK changes needed. The `AWSXRayPropagator` in the OTel adapter reads `_X_AMZN_TRACE_ID` and restores the correct trace context automatically.

---

## The Gap: W3C `traceparent` Is Not Propagated

When a caller invokes a durable function from a service that uses W3C TraceContext (the OTel standard), the initial request carries a `traceparent` header:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

**However, external callers cannot invoke Lambda directly.** Lambda functions are invoked through AWS services — API Gateway, ALB, SQS, SNS, EventBridge, Step Functions, or another Lambda. This means:

- An external service's `traceparent` header reaches API Gateway (or another AWS service), not Lambda directly
- Whether that header reaches the Lambda function depends entirely on the intermediary service

**How AWS services handle `traceparent` today:**

| Trigger                 | `traceparent` handling                                                     |
| ----------------------- | -------------------------------------------------------------------------- |
| API Gateway (REST/HTTP) | Passes through as a request header — available in the Lambda event payload |
| ALB                     | Passes through as a request header — available in the Lambda event payload |
| SQS                     | Message attributes — only if the producer explicitly added them            |
| SNS                     | Message attributes — only if the publisher explicitly added them           |
| EventBridge             | Event detail — only if the event source embedded it                        |
| Direct Lambda invoke    | Caller must pass it in `ClientContext.Custom` or in the payload            |
| Step Functions          | Not propagated automatically                                               |

## AWS-Wide OTel Migration Context (Step Functions Findings)

Step Functions (SFN) investigation into OTel support reveals that this is a **platform-wide challenge** AWS is actively working on, not just a durable execution problem. Key findings from their work that directly apply to us:

**SkyTree SDK** is AWS's internal OTel SDK (built on top of the OTel spec) that AWS services use to migrate from the X-Ray SDK. It is the internal equivalent of what we'd use to support OTel in the durable execution backend.

**The async segment problem is identical to ours:**

> _"SFN starts and ends the segments and subsegments asynchronously... our Decider receives the ExecutionStarted message from SWF we start the segment. Later within the period of a year, Decider receives the terminal SWF event... and it ends the same segment. Hence, in the scenario segments start and end operation performed asyncly. However, by design SkyTree expects that the segment's start and end operation happens as part of single process."_

This is exactly the same problem as our `OTEL_ANCESTOR_SPANS.md` — OTel spans can't span process boundaries. SFN needed a SkyTree SDK change (SKYTREE_TASK_4) to support async start/end. We face the same constraint.

**Both X-Ray and W3C headers coexist in practice:**
SFN's metrics show customers are already sending all three W3C headers (`traceparent`, `tracestate`, `baggage`) alongside `X-Amzn-Trace-Id`. When both are present and point to **different** traces (which happens when API Gateway or Lambda injects `X-Amzn-Trace-Id` independently), SFN must choose which to prioritize. They chose X-Ray for backward compatibility.

**The `OPTIONAL_W3C_HEADER` pattern:**
SFN's new trace data format stores the W3C `traceparent` separately when X-Ray is prioritized for contribution, so it can still be propagated downstream:

```
NEW_VERSION|SAMPLE_DECISION|...|TRACEPARENT|TRACESTATE|BAGGAGE|OPTIONAL_W3C_HEADER
```

`OPTIONAL_W3C_HEADER` holds the W3C header when X-Ray was chosen for contribution — it's passed downstream without being used for tracing. This is the pattern we could adopt: store `traceparent` in our execution metadata even when X-Ray is the active tracing mechanism.

**API changes may be required:**
SFN initially aimed for no API changes but found that without them, customers who send W3C headers pointing to a different trace than X-Ray cannot get OTel benefits. They are gathering data to decide whether to add an API field for customers to specify which header to prioritize.

**CloudWatch Transaction Search:**
SkyTree SDK uploads traces to CloudWatch Transaction Search (not just X-Ray). This is a new AWS observability surface that supports both X-Ray and W3C traces — relevant for our future observability story.

**Key difference from durable executions:**

SFN faces a hard problem because it is a managed service that must make a single, opinionated decision about how to accept and prioritize trace headers on behalf of all customers. It must decide:

- Which headers to accept at the API level (`traceparent`, `X-Amzn-Trace-Id`, or both)
- What to do when both headers are present and point to different traces
- How to propagate the chosen header to downstream services

Durable executions do not have this problem. Developers write their own Lambda handler code and can extract trace context in whatever way matches how their function is triggered:

- Triggered via API Gateway → extract from `event.headers.traceparent`
- Triggered via direct invoke → extract from `context.clientContext.custom.traceparent`
- Triggered via SQS → extract from message attributes
- Using X-Ray → read `_X_AMZN_TRACE_ID` automatically

The instrumentation plugin's `onInvocationStart` hook gives developers the right place to implement whichever extraction strategy fits their architecture. **No SDK or backend changes are required for this** — the plugin handles it entirely in user code. The only backend fix needed is the `clientContext` propagation bug (Option 5), which is a correctness fix independent of OTel.

---

The situation is more nuanced than a simple "not supported":

**API Gateway (HTTP API v2):**

- Passes all HTTP headers through to the Lambda event payload, including `traceparent`
- The header is available in `event.headers["traceparent"]` — but it is **not** set as `_X_AMZN_TRACE_ID`
- When X-Ray active tracing is enabled, API Gateway generates a **new** X-Ray trace ID and passes it as `X-Amzn-Trace-Id` — the upstream `traceparent` is ignored for X-Ray purposes
- An OTel plugin can extract `traceparent` from `event.headers` manually

**API Gateway (REST API v1):**

- Same as v2 — headers pass through to the event payload
- Header casing may be mixed (not lowercased automatically)

**Direct Lambda invoke (AWS SDK):**

- The `traceparent` can be passed via `clientContext.Custom.traceparent` (as shown in the OTel community issue)
- Available in the Lambda context object as `context.clientContext.custom.traceparent`
- This is the mechanism an internal AWS service (like our durable execution backend) could use

**SQS, SNS, EventBridge:**

- `traceparent` must be explicitly embedded in message attributes or event detail by the producer
- Not propagated automatically

**Key finding from the OTel community:** The `AwsLambdaInstrumentation` package has a `disableAwsContextPropagation` option. When set to `true`, it reads `traceparent` from the event headers instead of `_X_AMZN_TRACE_ID`. This is the standard pattern for non-X-Ray OTel setups with API Gateway.

```typescript
new AwsLambdaInstrumentation({
  disableAwsContextPropagation: true, // read traceparent from event headers, not X-Ray
});
```

**Composite propagator pattern:** The recommended approach is to try W3C format first, then fall back to X-Ray format:

```typescript
// Try traceparent from event headers first, then fall back to X-Amzn-Trace-Id
const parentContext =
  propagation.extract(ROOT_CONTEXT, event.headers) ||
  propagation.extract(ROOT_CONTEXT, {
    "x-amzn-trace-id": process.env._X_AMZN_TRACE_ID,
  });
```

---

## The Remaining Gap

Developers can extract `traceparent` from invocation 1 themselves in the plugin's `onInvocationStart` — the mechanism depends on how the function is triggered (API Gateway headers, `clientContext`, SQS attributes, etc.). **No SDK or backend changes are needed for invocation 1.**

The gap is invocation 2+:

- **Invocation 1** — plugin extracts `traceparent` from wherever the caller passed it ✅
- **Invocation 2+** — triggered by the durable execution service, only `_X_AMZN_TRACE_ID` is set ❌ (unless the backend propagates it)

**Impact:** For non-X-Ray backends, invocation 1 can be connected to the upstream trace, but invocation 2+ cannot — unless the backend or SDK propagates the `traceparent` across invocations.

---

## Options

The options below address the invocation 2+ gap only. Invocation 1 is already handled by the plugin without any changes.

### Option 1 — Store and propagate `traceparent` alongside `traceFields`

Extract the W3C `traceparent` header from the initial invoke request and store it in `SwfExecutionMetadata`. Pass it to every subsequent Lambda invocation — symmetric with how `traceFields` works for X-Ray.

**Backend changes:**

1. Extract `traceparent` from the initial invoke request
2. Add `traceparent` field to `SwfExecutionMetadata`
3. Pass it on every `Invoke20150331Request`

**Plugin changes:**

- Read `traceparent` from wherever the backend passes it in `onInvocationStart`

**Trade-offs:**

- ✅ Full end-to-end trace continuity for all OTel backends
- ✅ Symmetric with `traceFields` — store once, propagate forever
- ⚠️ Backend change required
- ⚠️ Only captures `traceparent` — not other formats (Datadog, Jaeger B3)

### Option 2 — Store all propagation headers as a generic blob

Store the full set of propagation headers (`traceparent`, `tracestate`, `x-b3-traceid`, etc.) as a map in `SwfExecutionMetadata` and pass to every invocation.

**Trade-offs:**

- ✅ Supports any propagation format
- ⚠️ More complex backend change
- ⚠️ Backend must know which headers to capture

### Option 3 — SDK stores `traceparent` in the checkpoint

The plugin extracts `traceparent` from invocation 1 and passes it to the SDK, which stores it in the checkpoint. On invocation 2+, the SDK reads it from the checkpoint and passes it back to the plugin via `onInvocationStart`.

**Backend changes:** None  
**SDK changes:** Store/restore `traceparent` in checkpoint metadata  
**Plugin changes:** Pass extracted `traceparent` to SDK; read it back in `onInvocationStart`

**Trade-offs:**

- ✅ No backend change required
- ✅ Works for any propagation format
- ⚠️ Small checkpoint overhead
- ⚠️ Couples SDK slightly to observability concerns

### Option 4 — Accept the split, use span links

Don't propagate `traceparent` across invocations. The plugin uses span links to express causality between the upstream trace and the durable execution trace.

**Backend changes:** None  
**SDK changes:** None  
**Plugin changes:** Create span link from upstream `traceId` (embedded in payload by caller)

**Trade-offs:**

- ✅ No changes anywhere
- ✅ Semantically correct for async causality
- ❌ Caller must embed `traceId` in payload
- ❌ Links are secondary in most backends — less visible than parent-child

### Option 5 — Fix the `clientContext` bug and propagate via `ClientContext.Custom`

The Lambda invoke API supports a `ClientContext` field. Callers pass `traceparent` in `ClientContext.Custom`; the Lambda reads it from `context.clientContext.custom.traceparent`.

**The current bug:** The backend does not store or forward `clientContext` across invocations (`InvokeLambdaTask.java` never calls `.clientContext(...)` and `SwfExecutionMetadata` has no field for it). Any `clientContext` from the original caller is silently lost after invocation 1.

**What needs to change:**

1. Extract `clientContext` from the initial invoke request and store it in `SwfExecutionMetadata`
2. Pass it on every `Invoke20150331Request` via `.clientContext(storedClientContext)`

**How callers pass it:**

```typescript
const clientContext = Buffer.from(
  JSON.stringify({
    Custom: {
      traceparent: "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
    },
  }),
).toString("base64");

await lambdaClient.send(
  new InvokeCommand({
    FunctionName: "my-durable-function:$LATEST",
    InvocationType: "Event",
    ClientContext: clientContext,
    Payload: JSON.stringify(event),
  }),
);
```

**How the plugin reads it:**

```typescript
onInvocationStart(info: InvocationInfo) {
  const traceparent = info.lambdaContext?.clientContext?.custom?.traceparent;
  if (traceparent) {
    const ctx = propagation.extract(ROOT_CONTEXT, { traceparent });
    // restore OTel context
  }
}
```

**Trade-offs:**

- ✅ No payload changes — trace context is separate from business data
- ✅ Works for any trace format
- ✅ Clean, standard Lambda mechanism
- ✅ No SDK changes needed
- ⚠️ Only works for direct Lambda invoke — not API Gateway, SQS, SNS triggers
- ⚠️ Requires fixing the backend bug (open ticket)
- ⚠️ 3583-byte limit on `ClientContext` (sufficient for `traceparent` at 55 bytes)

---

## Recommendation

**The practical reality:** For most production setups, the upstream `traceparent` never reaches Lambda in a standard way. API Gateway generates a new X-Ray trace ID and discards the upstream OTel context. The durable execution is effectively always a new trace root from X-Ray's perspective.

**For X-Ray users:** Already works. No changes needed.

**For non-X-Ray OTel users who want upstream correlation:**

- The plugin must extract `traceparent` from the event payload (e.g. API Gateway passes HTTP headers in the event) — this is trigger-specific and requires custom plugin logic
- **Option 5 (`clientContext`)** is the cleanest path for direct Lambda invoke once the backend bug is fixed — no payload changes, standard Lambda mechanism, works for any trace format
- Option 3 (SDK stores in checkpoint) is the most practical path once the plugin has extracted it from invocation 1
- Option 4 (span links) is the fallback when extraction isn't possible

**Alignment with SFN's approach:** Step Functions is adopting the `OPTIONAL_W3C_HEADER` pattern — storing `traceparent` in execution metadata even when X-Ray is the active tracing mechanism, so it can be propagated downstream. We should adopt the same pattern: store `traceparent` in `SwfExecutionMetadata` alongside `traceFields`, and pass it to every Lambda invocation. This is Option 1, and it's the direction AWS is moving platform-wide.

**Backend change (Option 1/2):** Only useful if the `traceparent` actually reaches the backend in the first place — which requires the trigger service (API Gateway, SQS, etc.) to pass it through. This is a prerequisite that's outside our control for external callers, but for internal AWS-to-AWS calls (including direct Lambda invoke), it's achievable.

---

## Current State Summary

| Backend                    | Trace continuity across invocations | What's needed                              |
| -------------------------- | ----------------------------------- | ------------------------------------------ |
| AWS X-Ray                  | ✅ Works today                      | Nothing — `traceFields` already propagated |
| OTel → X-Ray (ADOT)        | ✅ Works today                      | Nothing — reads `_X_AMZN_TRACE_ID`         |
| OTel → any (direct invoke) | ✅ After backend fix                | Fix `clientContext` bug (Option 5)         |
| OTel → Datadog             | ❌ Broken                           | Option 1, 3, 4, or 5                       |
| OTel → Jaeger/Zipkin       | ❌ Broken                           | Option 1, 3, 4, or 5                       |
| OTel → Honeycomb/Grafana   | ❌ Broken                           | Option 1, 3, 4, or 5                       |
