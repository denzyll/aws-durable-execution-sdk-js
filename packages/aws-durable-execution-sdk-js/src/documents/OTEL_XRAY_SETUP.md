# OTel + X-Ray on AWS Lambda Durable Executions — Setup Guide and Lessons Learned

## Overview

This document describes how to instrument a durable Lambda function with OpenTelemetry and send traces to AWS X-Ray. It covers the working setup, the edge cases discovered during implementation, and the lessons learned.

The working POC lives at `https://drive.corp.amazon.com/documents/parpooya@/durable-otel-poc.zip`.

---

## What You Need

### 1. OTel packages

```bash
npm install \
  @opentelemetry/api \
  @opentelemetry/sdk-trace-node \
  @opentelemetry/exporter-trace-otlp-grpc \
  @opentelemetry/id-generator-aws-xray \
  @opentelemetry/propagator-aws-xray \
  @grpc/grpc-js
```

### 2. ADOT Lambda Layer

The ADOT (AWS Distro for OpenTelemetry) collector runs as a Lambda Layer. It receives OTel spans from your code via gRPC on `localhost:4317` and forwards them to X-Ray.

Find the correct ARN for your region at: https://aws-otel.github.io/docs/getting-started/lambda/lambda-js

### 3. IAM permissions

```yaml
ManagedPolicyArns:
  - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicDurableExecutionRolePolicy
  - arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess # required for X-Ray
```

### 4. Lambda configuration

```yaml
Tracing: Active # enables X-Ray active tracing on the Lambda
Layers:
  - arn:aws:lambda:us-east-1:901920570463:layer:aws-otel-nodejs-amd64-ver-1-30-1:1
Environment:
  Variables:
    OPENTELEMETRY_COLLECTOR_CONFIG_URI: /var/task/collector.yaml
```

### 5. ADOT collector config (`collector.yaml`)

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "localhost:4317"
      http:
        endpoint: "localhost:4318"

exporters:
  awsxray:
    region: "us-east-1" # must be hardcoded — ${AWS_REGION} is NOT expanded

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [awsxray]
```

---

## Working Code

### `tracing.ts` — OTel setup (import this first)

```typescript
import {
  NodeTracerProvider,
  SimpleSpanProcessor,
} from "@opentelemetry/sdk-trace-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-grpc";
import { AWSXRayIdGenerator } from "@opentelemetry/id-generator-aws-xray";
import { AWSXRayPropagator } from "@opentelemetry/propagator-aws-xray";
import { credentials } from "@grpc/grpc-js";
import { diag, DiagConsoleLogger, DiagLogLevel } from "@opentelemetry/api";

diag.setLogger(new DiagConsoleLogger(), DiagLogLevel.DEBUG);

const exporter = new OTLPTraceExporter({
  url: "localhost:4317",
  credentials: credentials.createInsecure(), // ADOT collector runs without TLS
});

export const provider = new NodeTracerProvider({
  idGenerator: new AWSXRayIdGenerator(), // X-Ray requires timestamp-prefixed traceIds
  spanProcessors: [new SimpleSpanProcessor(exporter)], // SimpleSpanProcessor, not Batch
});

provider.register({
  propagator: new AWSXRayPropagator(),
});
```

### `handler.ts` — durable handler with trace context extraction

```typescript
import { provider } from "./tracing";
import {
  withDurableExecution,
  DurableContext,
} from "@aws/durable-execution-sdk-js";
import { Context } from "aws-lambda";
import {
  propagation,
  context as otelContext,
  ROOT_CONTEXT,
} from "@opentelemetry/api";

const durableHandler = withDurableExecution(
  async (event: any, context: DurableContext) => {
    const greeting = await context.step(
      "greet",
      async () => `Hello, ${event.name}!`,
    );
    await context.wait({ seconds: 2 });
    return await context.step("finalize", async () => ({ message: greeting }));
  },
);

export const handler = async (event: any, lambdaContext: Context) => {
  // CRITICAL: Extract X-Ray trace context from _X_AMZN_TRACE_ID each invocation.
  // The durable execution backend propagates the same Root traceId to every
  // invocation of the same execution — this is what connects all spans into one trace.
  const xrayTraceId = process.env._X_AMZN_TRACE_ID;
  const parentContext = xrayTraceId
    ? propagation.extract(ROOT_CONTEXT, { "x-amzn-trace-id": xrayTraceId })
    : ROOT_CONTEXT;

  return otelContext.with(parentContext, async () => {
    try {
      return await durableHandler(event, lambdaContext);
    } finally {
      // CRITICAL: forceFlush before Lambda freezes, or spans are lost
      await provider.forceFlush();
    }
  });
};
```

---

## Edge Cases and Lessons Learned

### 1. `BatchSpanProcessor` silently drops spans in Lambda

**Problem:** `BatchSpanProcessor` buffers spans and exports them asynchronously. Lambda freezes the Node.js event loop before the HTTP export completes. Spans are buffered but never sent.

**Fix:** Use `SimpleSpanProcessor`. It exports each span synchronously on `span.end()`. Combined with `forceFlush()` in the handler's `finally` block, spans are reliably exported before Lambda freezes.

---

### 2. The ADOT collector uses gRPC, not HTTP/JSON by default

**Problem:** The default ADOT Lambda layer listens on gRPC port `4317`. Using `OTLPTraceExporter` from `@opentelemetry/exporter-trace-otlp-proto` (HTTP/protobuf) or `@opentelemetry/exporter-trace-otlp-http` (HTTP/JSON) results in export failures with `retryable status` errors.

**Fix:** Use `@opentelemetry/exporter-trace-otlp-grpc` and point it at `localhost:4317`. Also configure `collector.yaml` to explicitly enable the gRPC receiver.

---

### 3. gRPC requires `credentials.createInsecure()`

**Problem:** The gRPC exporter defaults to TLS. The ADOT collector in Lambda runs without TLS. This causes `SSL routines: wrong version number` errors.

**Fix:**

```typescript
import { credentials } from "@grpc/grpc-js";

const exporter = new OTLPTraceExporter({
  url: "localhost:4317",
  credentials: credentials.createInsecure(),
});
```

---

### 4. `${AWS_REGION}` is not expanded in `collector.yaml`

**Problem:** The ADOT collector does not expand shell environment variables in its config file. Setting `region: "${AWS_REGION}"` results in `MissingEndpoint: 'Endpoint' configuration is required` errors from the X-Ray exporter.

**Fix:** Hardcode the region in `collector.yaml`:

```yaml
exporters:
  awsxray:
    region: "us-east-1"
```

---

### 5. OTel as a `dependency` in the SDK causes isolated module instances

**Problem:** If `@opentelemetry/api` is listed as a `dependency` in the SDK's `package.json`, npm may install it as a nested `node_modules` inside the SDK package. The SDK's `trace.getTracer()` calls then use a different OTel API instance than the one the user registered their provider on. The SDK's spans are no-ops.

**Fix:** Make `@opentelemetry/api` a `peerDependency` in the SDK so npm resolves to a single shared instance. Also add it to `devDependencies` for TypeScript compilation, and mark it as `external` in the rollup config so it's not bundled.

---

### 6. `.gitignore` blocks `dist/` from npm pack

**Problem:** The SDK's `.gitignore` lists `/dist`, `/dist-cjs`, `/dist-types`. When no `.npmignore` exists, npm uses `.gitignore` as an implicit exclude list. Running `npm pack` produces a `.tgz` that contains only `dist-types` and `package.json` — the actual compiled code is missing.

**Fix:** Add a `.npmignore` file that explicitly lists what to exclude (everything except dist folders). The `files` field in `package.json` alone is not sufficient to override `.gitignore`.

---

### 7. Spans are split across traces without `_X_AMZN_TRACE_ID` extraction

**Problem:** A durable execution spans multiple Lambda invocations. Each invocation gets a new `X-Amzn-Trace-Id` from the Lambda runtime. Without explicitly extracting this header and setting it as the OTel parent context, each invocation creates a new root span with a new `traceId`. Spans from different invocations end up in different traces.

**Root cause:** The durable execution backend **does** propagate the same `Root` traceId to every invocation of the same execution via `traceFields`. But the Lambda runtime generates a new `X-Amzn-Trace-Id` for each invocation — the `Root` is the same, but the `Parent` changes. The `AWSXRayPropagator` reads `X-Amzn-Trace-Id` from HTTP headers, not from the `_X_AMZN_TRACE_ID` environment variable. Without explicit extraction, OTel doesn't know about the X-Ray context.

**Fix:** At the start of each handler invocation, read `_X_AMZN_TRACE_ID` from the environment, extract the OTel context using `AWSXRayPropagator`, and run the handler inside that context:

```typescript
const xrayTraceId = process.env._X_AMZN_TRACE_ID;
const parentContext = xrayTraceId
  ? propagation.extract(ROOT_CONTEXT, { "x-amzn-trace-id": xrayTraceId })
  : ROOT_CONTEXT;

return otelContext.with(parentContext, () =>
  durableHandler(event, lambdaContext),
);
```

This must be done **per invocation** (inside the handler), not at module load time, because `_X_AMZN_TRACE_ID` changes with each invocation but module-level code only runs once on cold start.

---

### 8. `npm install` caches old `.tgz` integrity hashes

**Problem:** After rebuilding and repacking the SDK `.tgz`, `npm install` fails with `EINTEGRITY` because `package-lock.json` still has the old hash. Even `npm install --force` may install from cache.

**Fix:** Delete `package-lock.json` before reinstalling when the `.tgz` content has changed:

```bash
rm package-lock.json && npm install
```

---

## Final Trace Structure in X-Ray

With the working setup, a durable execution with 2 steps and a wait produces:

```
Trace: 1-69c186c6-...  (same traceId for all invocations)
│
├── [durable-otel-poc] Lambda invocation 1
│     [durable-execution] dur=1.961s
│       [greet] dur=0.001s
│
└── [durable-otel-poc] Lambda invocation 2
      [durable-execution] dur=0.161s
        [finalize] dur=0.057s
        [wait step] dur=3.537s
```

Both invocations share the same `traceId`. The `greet`, `wait step`, and `finalize` spans are all visible in X-Ray under one trace. The `durable-execution` root span appears twice (once per invocation) — this is the split-trace issue documented in `OTEL_ANCESTOR_SPANS.md` and `OTEL_BETTER_SOLUTION.md`.
