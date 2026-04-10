# How AWS X-Ray Uses OpenTelemetry and the IdGenerator Pattern

## Overview

AWS X-Ray is AWS's native distributed tracing service. It predates OpenTelemetry and has its own trace ID format, propagation headers, and SDK. However, AWS now provides an OTel-compatible path to X-Ray through the **AWS Distro for OpenTelemetry (ADOT)** — a distribution of the OTel SDK with AWS-specific extensions. This is directly relevant to our SDK because it demonstrates the `IdGenerator` pattern in production at AWS scale, and because Lambda functions running our SDK already have X-Ray available as Layer 1 tracing.

---

## X-Ray's Trace ID Format

X-Ray uses a non-standard trace ID format that is incompatible with the default OTel random ID generator:

```
X-Ray format:  1-{8-hex-timestamp}-{24-hex-random}
Example:       1-58406520-a006649127e371903a2de979

OTel format:   {32-hex-random}
Example:       4bf92f3577b34da6a3ce929d0e0e4736
```

X-Ray embeds a Unix timestamp in the first 8 hex characters (4 bytes) of the trace ID. This enables X-Ray to:

- Sort traces chronologically without a separate timestamp field
- Efficiently query traces by time range
- Expire old traces based on the embedded timestamp

Standard OTel random IDs are rejected by X-Ray because they don't contain a valid timestamp in the expected position.

---

## The `AWSXRayIdGenerator` — A Production `IdGenerator` Implementation

To bridge OTel and X-Ray, AWS ships `@opentelemetry/id-generator-aws-xray` — a custom `IdGenerator` that produces X-Ray-compatible trace IDs:

```typescript
import { AWSXRayIdGenerator } from "@opentelemetry/id-generator-aws-xray";
import { AWSXRayPropagator } from "@opentelemetry/propagator-aws-xray";
import { NodeSDK } from "@opentelemetry/sdk-node";

const sdk = new NodeSDK({
  textMapPropagator: new AWSXRayPropagator(),
  // ...
});

// Configure the custom IdGenerator on the TracerProvider
sdk.configureTracerProvider(
  { idGenerator: new AWSXRayIdGenerator() },
  spanProcessor,
);
```

The `AWSXRayIdGenerator` implements the same `IdGenerator` interface we discussed for our deterministic `spanId` approach:

```typescript
class AWSXRayIdGenerator {
  generateTraceId(): string {
    // First 8 chars = current Unix timestamp in hex
    // Remaining 24 chars = random
    const timestamp = Math.floor(Date.now() / 1000)
      .toString(16)
      .padStart(8, "0");
    const random = crypto.randomBytes(12).toString("hex");
    return timestamp + random;
  }

  generateSpanId(): string {
    return crypto.randomBytes(8).toString("hex");
  }
}
```

This is exactly the `IdGenerator` extension point we identified for our deterministic `spanId` solution. AWS uses it in production to embed structured data (a timestamp) into trace IDs — we would use it to embed deterministic operation-derived data into span IDs.

---

## The `AWSXRayPropagator` — Cross-Service Context Propagation

X-Ray uses a different propagation header than W3C TraceContext:

```
W3C:    traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
X-Ray:  X-Amzn-Trace-Id: Root=1-58406520-a006649127e371903a2de979;Parent=53995c3f42cd8ad8;Sampled=1
```

The `AWSXRayPropagator` handles injection and extraction of the X-Ray header format, enabling OTel spans to propagate context to/from X-Ray-instrumented services (including Lambda's built-in X-Ray tracing).

---

## Lambda's Built-in X-Ray Tracing

When X-Ray active tracing is enabled on a Lambda function, the Lambda runtime automatically:

1. Creates an X-Ray segment for each invocation
2. Injects the `X-Amzn-Trace-Id` header into the Lambda context
3. Exports the segment to X-Ray after the invocation completes

This is **Layer 1** tracing for our SDK — it happens at the runtime level, before any user code runs, and covers the Lambda invocation boundary. It is equivalent to Cloudflare's Workers automatic tracing.

When the ADOT OTel SDK is also configured (with `AWSXRayPropagator`), it reads the `X-Amzn-Trace-Id` header from the Lambda context and uses it as the parent context for any OTel spans created in user code. This connects user-created OTel spans to the Lambda invocation segment in X-Ray.

---

## The Full Stack for Lambda + OTel + X-Ray

```
Lambda invocation
│
├── X-Ray segment (runtime-level, automatic)
│   └── [invocation metadata, cold start, init duration]
│
└── OTel spans (user code, via ADOT SDK)
      ├── Parent context extracted from X-Ray header
      ├── [custom span 1]  ← child of X-Ray segment
      └── [custom span 2]  ← child of X-Ray segment
```

The ADOT SDK exports OTel spans to the **ADOT Collector** (a sidecar process), which translates them to X-Ray format and sends them to the X-Ray service. The translation includes converting OTel `traceId`/`spanId` to X-Ray segment/subsegment IDs.

---

## Span Kind Matters for X-Ray

X-Ray distinguishes between **segments** (top-level) and **subsegments** (nested). The ADOT collector maps OTel span kinds:

- `SpanKind.SERVER` → X-Ray **segment**
- All other kinds (`INTERNAL`, `CLIENT`, `PRODUCER`, `CONSUMER`) → X-Ray **subsegment**

```typescript
// This span appears as a segment in X-Ray
const serverSpan = tracer.startActiveSpan("handler", { kind: SpanKind.SERVER });

// This span appears as a subsegment in X-Ray
const internalSpan = tracer.startActiveSpan("step-execution", {
  kind: SpanKind.INTERNAL,
});
```

---

## Relevance to the AWS Durable Execution SDK

| X-Ray / ADOT concept                                            | Relevance to our SDK                                                                  |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `AWSXRayIdGenerator` — custom `IdGenerator` in production       | Validates the `IdGenerator` approach for our deterministic `spanId` solution          |
| Timestamp embedded in `traceId`                                 | Same pattern: embed structured data (operationId hash) in `spanId`                    |
| Lambda X-Ray segment = Layer 1 tracing                          | Already exists; our plugin is Layer 2                                                 |
| `AWSXRayPropagator` reads `X-Amzn-Trace-Id` from Lambda context | OTel plugin can read this to nest step spans under the Lambda invocation segment      |
| ADOT Collector translates OTel → X-Ray format                   | Users who want X-Ray output use ADOT; users who want other backends use standard OTLP |

The most important takeaway: **AWS itself uses a custom `IdGenerator` in production** (`AWSXRayIdGenerator`) to embed structured data into trace IDs. This is the same mechanism we would use to embed deterministic `spanId`s derived from `operationId`. The pattern is not experimental — it is the official AWS-recommended way to use OTel with X-Ray.

---

## References

- [ADOT JavaScript SDK + X-Ray setup guide](https://aws-otel.github.io/docs/getting-started/js-sdk/trace-manual-instr)
- [`@opentelemetry/id-generator-aws-xray` on npm](https://www.npmjs.com/package/@opentelemetry/id-generator-aws-xray)
- [`@opentelemetry/propagator-aws-xray` on npm](https://www.npmjs.com/package/@opentelemetry/propagator-aws-xray)
- [AWS X-Ray trace ID format](https://docs.aws.amazon.com/xray/latest/devguide/xray-api-sendingdata.html#xray-api-traceids)
- [Instrumenting Node.js Lambda with X-Ray](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-tracing.html)
