# Durable Execution OTel Plugin (TypeScript)

## Overview

`@aws/durable-execution-sdk-js-otel` is the official OpenTelemetry adapter plugin for the AWS Durable Execution SDK. It implements the `DurableInstrumentationPlugin` interface and produces OTel spans for every durable operation — steps, waits, invokes, parallel branches, map iterations, child contexts, and callbacks.

The plugin is a separate package from the SDK core. The SDK has zero OTel dependencies. Customers who want OTel tracing install this package alongside the SDK and register it as a plugin.

---

## Installation

```bash
npm install @aws/durable-execution-sdk-js-otel
npm install --save-peer @opentelemetry/api @opentelemetry/sdk-trace-node
```

The OTel packages are peer dependencies — you bring your own version. This avoids the isolated module instance problem that occurs when OTel is bundled as a regular dependency.

---

## Quick Start

```typescript
import { withDurableExecution } from "@aws/durable-execution-sdk-js";
import {
  DurableOtelPlugin,
  xRayContextExtractor,
} from "@aws/durable-execution-sdk-js-otel";
import { NodeTracerProvider } from "@opentelemetry/sdk-trace-node";
import { SimpleSpanProcessor } from "@opentelemetry/sdk-trace-base";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-grpc";
import { AWSXRayIdGenerator } from "@opentelemetry/id-generator-aws-xray";
import { AWSXRayPropagator } from "@opentelemetry/propagator-aws-xray";
import { credentials } from "@grpc/grpc-js";

// --- OTel provider setup (module level — runs once on cold start) ---
//
// NodeTracerProvider is the OTel SDK entry point. It holds the configuration
// for how spans are created, processed, and exported.
//
// AWSXRayIdGenerator produces trace IDs in the X-Ray format
// (required for spans to appear in AWS X-Ray console).
//
// SimpleSpanProcessor exports each span immediately when it ends.
// Use this instead of BatchSpanProcessor in Lambda — the batch processor
// relies on a background timer that doesn't run while Lambda is frozen.
//
// OTLPTraceExporter sends spans to the ADOT collector sidecar running
// on localhost:4317 via gRPC. The collector forwards them to X-Ray (or
// any other configured backend).
//
// AWSXRayPropagator teaches OTel how to read and write the X-Ray trace
// header format (X-Amzn-Trace-Id / _X_AMZN_TRACE_ID).
const provider = new NodeTracerProvider({
  idGenerator: new AWSXRayIdGenerator(),
  spanProcessors: [
    new SimpleSpanProcessor(
      new OTLPTraceExporter({
        url: "http://localhost:4317",
        credentials: credentials.createInsecure(),
      }),
    ),
  ],
});
provider.register({ propagator: new AWSXRayPropagator() });

// --- Handler registration ---
//
// DurableOtelPlugin is registered as a plugin on withDurableExecution.
// The SDK calls the plugin's lifecycle hooks at the right moments —
// the plugin creates and ends OTel spans in response.
//
// xRayContextExtractor is the default context extractor for X-Ray users.
// It reads _X_AMZN_TRACE_ID from the environment on each invocation and
// restores the OTel context so all spans are nested under the correct trace.
export const handler = withDurableExecution(myHandler, {
  plugins: [
    new DurableOtelPlugin({
      provider,
      contextExtractor: xRayContextExtractor, // default — can be omitted
    }),
  ],
});
```

---

## Configuration

```typescript
interface DurableOtelPluginConfig {
  /**
   * The OTel TracerProvider to use for creating spans.
   * If omitted, uses the global TracerProvider (set via provider.register()).
   * Providing an explicit provider is recommended to avoid conflicts with
   * other OTel instrumentation in the same Lambda.
   */
  provider?: TracerProvider;

  /**
   * Called once per invocation in onInvocationStart to extract the parent
   * trace context. The plugin runs the handler inside the returned context,
   * so all spans created during the invocation are children of that context.
   *
   * This must be called per invocation (not at module load) because
   * _X_AMZN_TRACE_ID and clientContext are updated by the Lambda runtime
   * before each invocation — module-level code only runs on cold start.
   *
   * Built-in extractors:
   *   - xRayContextExtractor (default) — reads _X_AMZN_TRACE_ID
   *   - w3cClientContextExtractor — reads clientContext.custom.traceparent
   */
  contextExtractor?: ContextExtractor;

  /**
   * Fraction of executions to trace. 0.0 = none, 1.0 = all (default).
   * Uses shouldSampleExecution(executionArn, rate) — a deterministic hash
   * of the executionArn — so the same execution is always either fully
   * sampled or fully unsampled across all its Lambda invocations.
   */
  samplingRate?: number;

  /**
   * OTel instrumentation scope name attached to all spans.
   * Default: 'aws-durable-execution-sdk-js'
   */
  instrumentationName?: string;
}

type ContextExtractor = (info: InvocationInfo) => Context;
```

### Built-in Context Extractors

The plugin ships three built-in extractors covering the most common trigger types. Choose the one that matches how your durable function is invoked.

```typescript
import {
  xRayContextExtractor, // X-Ray users — reads _X_AMZN_TRACE_ID
  w3cClientContextExtractor, // direct invoke callers — reads clientContext.custom.traceparent
} from "@aws/durable-execution-sdk-js-otel";
```

**`xRayContextExtractor` (default):** Reads `_X_AMZN_TRACE_ID` from the environment and extracts the X-Ray trace context using `AWSXRayPropagator`. The durable execution backend propagates the same `Root` trace ID to every invocation via `traceFields`, so all invocations of the same execution share one `traceId`. This is the right choice for X-Ray users and for ADOT setups that export to X-Ray.

**`w3cClientContextExtractor`:** Reads `traceparent` from `context.clientContext.custom.traceparent`. This is the right choice when the caller passes a W3C `traceparent` via `ClientContext` on direct Lambda invoke. Requires the backend `clientContext` propagation bug to be fixed — see `BACKEND_TRACE_PROPAGATION.md` Option 5.

**Custom extractor:** For other trigger types, provide your own:

```typescript
// W3C traceparent from API Gateway event headers
const apiGatewayExtractor: ContextExtractor = (info) =>
  propagation.extract(ROOT_CONTEXT, (info as any).event?.headers ?? {});

// Composite: try W3C first, fall back to X-Ray
const compositeExtractor: ContextExtractor = (info) => {
  const traceparent = (info as any).event?.headers?.traceparent;
  if (traceparent) return propagation.extract(ROOT_CONTEXT, { traceparent });
  return xRayContextExtractor(info);
};
```

---

## Span Structure

The plugin creates one span per logical operation. For a workflow with a step, a wait, and a parallel block:

```
[invocation]                          one per Lambda invocation
  ├── [step: fetch-data]              one per operation, regardless of retries
  │     └── [attempt 1]              one per attempt — shows retry history
  ├── [wait: approval-wait]          accurate start/end times from checkpoint
  └── [parallel: notify]             container span covering all branches
        ├── [step: email]
        └── [step: sms]
```

**One span per logical operation, not per invocation.** A step that runs across two Lambda invocations (e.g. because a wait follows it) still produces a single span. The span's `startTime` is backfilled from `Operation.StartTimestamp` stored in the checkpoint, and it is exported exactly once when the operation completes.

**Deterministic `spanId`.** The plugin derives `spanId` from a hash of `operationId`. This means the same span ID is used on every Lambda invocation for the same operation. The span is only exported once — on completion — so there are no duplicates. See `OTEL_BETTER_SOLUTION.md` for the full rationale.

**Attempt spans for retry visibility.** Each attempt gets its own child span under the operation span. The `durable.attempt.outcome` attribute (`succeeded` / `failed` / `retrying`) makes it easy to see retry history without cluttering the main trace.

---

## Span Attributes

Every span includes:

| Attribute                 | Value                                                                                                          |
| ------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `durable.execution.arn`   | Full execution ARN                                                                                             |
| `durable.operation.id`    | Stable operation ID                                                                                            |
| `durable.operation.type`  | `step` / `wait` / `invoke` / `parallel` / `map` / `child-context` / `wait-for-callback` / `wait-for-condition` |
| `durable.operation.name`  | User-provided name (e.g. `"fetch-data"`)                                                                       |
| `durable.attempt.number`  | Attempt number (attempt spans only)                                                                            |
| `durable.attempt.outcome` | `succeeded` / `failed` / `retrying` (attempt spans only)                                                       |

See `OTEL_SPAN_ATTRIBUTES.md` for the full attribute reference.

---

## Log Correlation

The plugin implements `enrichLogContext` to inject `traceId` and `spanId` into every SDK log line. The SDK logger calls this hook before writing each log entry and merges the returned fields into the log record.

```typescript
enrichLogContext(info?: OperationInfo) {
  // Gets the currently active OTel span — set by the plugin when an
  // operation span is started. Returns traceId and spanId so every log
  // line written during an operation is correlated to its span.
  const span = trace.getActiveSpan();
  if (!span?.isRecording()) return undefined;
  const ctx = span.spanContext();
  return {
    traceId: ctx.traceId,
    spanId: ctx.spanId,
  };
}
```

Every `context.logger` call automatically includes the active trace and span IDs — no manual instrumentation needed. In CloudWatch Logs, each log line will contain `traceId` and `spanId` fields that link directly to the corresponding span in your tracing backend. See `OTEL_LOG_CORRELATION.md` for details.

---

## Sampling

```typescript
new DurableOtelPlugin({
  provider,
  samplingRate: 0.1, // trace 10% of executions
});
```

Sampling is execution-level consistent. A durable execution spans multiple Lambda invocations — if the sampling decision were made independently per invocation, some invocations would be traced and others not, producing incomplete traces. Instead, the plugin uses `shouldSampleExecution(executionArn, rate)` which hashes the execution ARN deterministically. The same execution always produces the same sampling decision on every invocation.

---

## Custom IdGenerator

The plugin uses a custom `IdGenerator` to produce deterministic `spanId` values from `operationId`. This is the mechanism that allows a single span to represent an operation across multiple Lambda invocations with accurate timing.

```typescript
// Internally used by the plugin — not exposed directly
class DurableIdGenerator implements IdGenerator {
  // For durable operations: derive spanId from operationId hash.
  // This produces the same spanId on every invocation for the same operation,
  // so the span can be recreated with backfilled startTime and exported once.
  generateSpanId(operationId?: string): string {
    if (operationId) return fnv1aHex(operationId).slice(0, 16);
    return randomHex(16); // fallback for non-durable spans
  }

  // Delegates to AWSXRayIdGenerator to produce X-Ray-compatible trace IDs
  // (timestamp-prefixed format required by X-Ray).
  generateTraceId(): string {
    return new AWSXRayIdGenerator().generateTraceId();
  }
}
```

The plugin wraps the `IdGenerator` on the `TracerProvider` you pass in. If you pass your own provider with a different `IdGenerator`, the plugin replaces it with `DurableIdGenerator` which delegates `generateTraceId()` to the original.

---

## Flushing Before Lambda Freeze

Lambda freezes the execution environment after the handler returns. Any spans that haven't been exported yet will be lost. The plugin calls `provider.forceFlush()` in `onInvocationEnd` to drain the exporter's queue before the freeze.

```typescript
async onInvocationEnd(info: InvocationInfo) {
  // forceFlush waits for all pending span exports to complete.
  // With SimpleSpanProcessor this is fast — spans are exported synchronously
  // as they end, so the queue is usually already empty.
  // With BatchSpanProcessor this is critical — without it, buffered spans
  // would be lost when Lambda freezes.
  await provider.forceFlush();
}
```

This is why `SimpleSpanProcessor` is recommended over `BatchSpanProcessor` for Lambda: it exports spans immediately, making the flush a no-op in the common case. `BatchSpanProcessor` relies on a background timer that doesn't fire while Lambda is frozen.

---

## Peer Dependencies

| Package                                | Purpose                                                |
| -------------------------------------- | ------------------------------------------------------ |
| `@opentelemetry/api`                   | OTel API — span creation, context propagation          |
| `@opentelemetry/sdk-trace-node`        | OTel SDK — TracerProvider, SpanProcessor               |
| `@opentelemetry/id-generator-aws-xray` | X-Ray-compatible trace ID format (X-Ray users)         |
| `@opentelemetry/propagator-aws-xray`   | X-Ray header format extraction/injection (X-Ray users) |

---

## Related Documents

- `INSTRUMENTATION_PLUGIN.md` — plugin interface specification
- `OTEL_BETTER_SOLUTION.md` — why deterministic spanId, three options for container spans
- `OTEL_SPAN_ATTRIBUTES.md` — full span attribute reference
- `OTEL_LOG_CORRELATION.md` — log-trace correlation via enrichLogContext
- `OTEL_XRAY_SETUP.md` — POC setup guide and lessons learned
- `XRAY_OTEL.md` — AWS X-Ray + OTel concepts
- `BACKEND_TRACE_PROPAGATION.md` — W3C traceparent propagation options
