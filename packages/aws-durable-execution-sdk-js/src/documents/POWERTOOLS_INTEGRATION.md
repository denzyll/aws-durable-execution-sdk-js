# AWS Powertools for Lambda and Durable Execution Observability

## What Powertools Tracer Is

AWS Powertools for Lambda (`@aws-lambda-powertools/tracer`) is a developer toolkit that provides a thin, opinionated wrapper around the AWS X-Ray SDK for Node.js. It is one of the most widely adopted observability libraries for Lambda functions.

**What it provides:**

- Auto-captures cold starts, service name, responses, and errors as X-Ray annotations/metadata
- Patches AWS SDK clients for automatic X-Ray subsegments
- Traces HTTP/fetch requests automatically
- Supports decorators, Middy middleware, and manual instrumentation
- Available for TypeScript/JavaScript, Python, Java, and .NET

**What it explicitly does NOT support:**

> _"Tracer relies on AWS X-Ray SDK over OpenTelemetry Distro (ADOT) for optimal cold start (lower latency)."_

Powertools Tracer is X-Ray only. There is no OTel/W3C `traceparent` support, no `TracerProvider`, no OTLP export. Customers who want OTel use ADOT directly.

---

## Relevance to Durable Execution SDK

Customers using Powertools Tracer are X-Ray users. The durable execution SDK's existing approach — extracting `_X_AMZN_TRACE_ID` per invocation and using `AWSXRayPropagator` — already works correctly for them. No additional integration is needed for X-Ray users.

However, Powertools does not address the durable execution-specific observability challenges:

- No awareness of steps, waits, retries, or parallel operations
- No execution-level span continuity across multiple Lambda invocations
- No sampling based on execution ARN

These gaps are exactly what the `DurableInstrumentationPlugin` interface is designed to fill.

---

## Option: An Official OTel Plugin Under the Powertools Namespace

One option worth considering — subject to agreement between the Durable Functions team and the Powertools team — is shipping the official OTel adapter plugin as part of the Powertools ecosystem rather than as a standalone package.

**What this would look like:**

```typescript
// Hypothetical: @aws-lambda-powertools/tracer-durable-execution
import { DurableOtelPlugin } from "@aws-lambda-powertools/tracer-durable-execution";
import { withDurableExecution } from "@aws/durable-execution-sdk-js";

export const handler = withDurableExecution(myHandler, {
  plugins: [
    new DurableOtelPlugin({
      serviceName: "order-processor",
      samplingRate: 0.1,
    }),
  ],
});
```

**Why this could make sense:**

- Powertools is already the go-to observability toolkit for Lambda — customers already have it installed
- It would give the plugin a well-known, trusted home with existing documentation infrastructure
- Powertools already handles the X-Ray/OTel coexistence question for other utilities
- Consistent with how Powertools extends Lambda observability for other AWS services

**Why it might not make sense:**

- Powertools Tracer is explicitly X-Ray-only today — adding OTel support would be a significant direction change
- The durable execution SDK is a separate product with its own release cadence
- The plugin is general-purpose (not just OTel) — a Powertools home might imply OTel-only
- We have plan for some languages (Go, Rust, ...) that are not supported by Powertools
- Powertools team would need to own and maintain it

**The neutral alternative:**
Ship it as `@aws/durable-execution-sdk-js-otel` — a first-party package from the durable execution team, separate from Powertools. This keeps ownership clear and doesn't require cross-team coordination.
