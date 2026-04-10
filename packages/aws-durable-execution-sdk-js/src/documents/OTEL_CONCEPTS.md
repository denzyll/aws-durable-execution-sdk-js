# OpenTelemetry (OTel) — Concepts and Architecture

## What Is OpenTelemetry?

OpenTelemetry is an open-source observability framework and a project under the **Cloud Native Computing Foundation (CNCF)** — the vendor-neutral foundation that also hosts Kubernetes, Prometheus, and Jaeger. Being a CNCF project means no single company controls it: AWS, Google, Microsoft, Datadog, Honeycomb, and others all contribute to and agree on the specification. This is what makes OTel a genuine industry standard rather than a vendor SDK — you instrument your application once against the OTel API, and the choice of backend (X-Ray, Datadog, Jaeger, Grafana, etc.) is a deployment-time configuration decision, not a code change.

---

## The Three Signals

### Traces

A trace represents the journey of a single request through a distributed system. It is composed of **spans** — timed units of work. Spans form a tree: a root span represents the top-level operation, and child spans represent sub-operations.

### Metrics

Numeric measurements over time: counters, gauges, histograms. Used for dashboards, alerting, and capacity planning.

### Logs

Structured or unstructured text records of events. OTel can correlate logs with traces via `traceId` and `spanId` injection.

---

## Core Concepts

### Span

A span is the fundamental unit of a trace. It represents a single operation with:

```
spanId       - 8-byte unique identifier for this span
traceId      - 16-byte identifier shared by all spans in the same trace
parentSpanId - spanId of the parent span (absent for root spans)
name         - human-readable operation name
startTime    - when the operation started
endTime      - when the operation ended (set on span.end())
status       - OK, ERROR, or UNSET
attributes   - key-value metadata (strings, numbers, booleans)
events       - timestamped log entries attached to the span
links        - references to other spans (for causal relationships)
```

**Critical:** A span is only exported when `span.end()` is called. Unended spans are never exported and are lost when the process exits.

### Trace

A trace is the complete picture of a request's journey. All spans in a trace share the same `traceId`. The backend reconstructs the tree using `parentSpanId` references. Spans can arrive out of order — the backend assembles them by ID relationships, not arrival order.

### SpanContext

The minimal information needed to identify a span and propagate it across process boundaries:

```typescript
interface SpanContext {
  traceId: string; // 32 hex chars (16 bytes)
  spanId: string; // 16 hex chars (8 bytes)
  traceFlags: number; // sampling flag (01 = sampled)
  traceState?: string; // vendor-specific key-value pairs
}
```

### Context

OTel uses `AsyncLocalStorage` (in Node.js) to track the "active span" in the current async execution context. When you call `startActiveSpan()`, the new span is set as active. Any subsequent `startActiveSpan()` calls within that async context automatically use it as the parent. When the span ends, the previous active span is restored.

This is how parent-child relationships are established implicitly — you don't pass parent spans explicitly; the context propagation handles it.

---

## Key Components

### API (`@opentelemetry/api`)

The public interface — what application code and instrumentation libraries use. Contains:

- `trace.getTracer(name)` — get a tracer
- `tracer.startSpan()` / `tracer.startActiveSpan()` — create spans
- `span.setAttribute()`, `span.addEvent()`, `span.setStatus()`, `span.end()`
- `context.with()` — run code in a specific context
- `propagation.inject()` / `propagation.extract()` — serialize/deserialize context

The API is a **no-op by default** — if no SDK is registered, all calls are silently ignored. This allows libraries to instrument themselves without forcing a dependency on a specific SDK.

### SDK (`@opentelemetry/sdk-node`, `@opentelemetry/sdk-trace-base`)

The implementation of the API. Responsible for:

- Creating real span objects (vs. no-op spans)
- Managing the active context via `AsyncLocalStorage`
- Running span processors
- Exporting spans to backends

The SDK is configured once at application startup via `NodeTracerProvider` or `NodeSDK`.

### TracerProvider

The central registry. Holds the SDK configuration and creates `Tracer` instances:

```typescript
const provider = new NodeTracerProvider({
  idGenerator: new AWSXRayIdGenerator(), // custom ID generation
  sampler: new TraceIdRatioBased(0.1), // sample 10% of traces
  resource: Resource.default() // auto-detects: host name, OS, process, runtime version
    .merge(
      new Resource({
        // SEMRESATTRS_SERVICE_NAME = 'service.name' — the standard attribute key
        // that backends use to identify which service a span came from.
        // Without this, your spans show up as "unknown_service" in most backends.
        [SEMRESATTRS_SERVICE_NAME]: "my-service",
      }),
    ),
  // Resource describes the entity producing telemetry (the service/process itself),
  // not the individual operations. It's attached to every span automatically.
  // merge() combines the auto-detected defaults with your custom attributes,
  // with your custom values taking precedence on conflicts.
});
provider.addSpanProcessor(new BatchSpanProcessor(exporter));
provider.register(); // sets as global provider
```

### Tracer

Obtained from the `TracerProvider`. Used to create spans:

```typescript
const tracer = trace.getTracer("my-library", "1.0.0");

// Creates span, sets as active, runs fn, ends span
tracer.startActiveSpan("operation", (span) => {
  span.setAttribute("key", "value");
  // ... do work ...
  span.end();
});

// Creates span without setting as active
const span = tracer.startSpan("operation", { startTime: Date.now() });
```

### Span Processor

Intercepts spans at two points: when they start (`onStart`) and when they end (`onEnd`). Only `onEnd` is used for export — spans are only exported after `span.end()` is called.

Built-in processors:

- `SimpleSpanProcessor` — exports each span immediately on end (good for development)
- `BatchSpanProcessor` — buffers spans and exports in batches (good for production)

Custom processors can be used for filtering, enrichment, or the "span snapshot" approach described in `OTEL_ANCESTOR_SPANS.md`.

### Exporter

Sends finalized spans to a backend. The exporter is called by the span processor.

Common exporters:

- `OTLPTraceExporter` — sends to any OTLP-compatible backend (Jaeger, Grafana, Honeycomb, etc.)
- `ConsoleSpanExporter` — prints to stdout (development/debugging)
- `AWSXRayExporter` — sends to AWS X-Ray via ADOT Collector

### IdGenerator

Controls how `traceId` and `spanId` are generated. The default generates random IDs. Custom implementations (like `AWSXRayIdGenerator`) can embed structured data. This is the extension point used for our deterministic `spanId` approach described in `OTEL_BETTER_SOLUTION.md`.

```typescript
interface IdGenerator {
  generateTraceId(): string; // must return 32 lowercase hex chars
  generateSpanId(): string; // must return 16 lowercase hex chars
}
```

### Propagator

Serializes and deserializes `SpanContext` for cross-process propagation (HTTP headers, message queue headers, etc.).

Standard propagators:

- `W3CTraceContextPropagator` — uses `traceparent` and `tracestate` headers (default, recommended)
- `AWSXRayPropagator` — uses `X-Amzn-Trace-Id` header (for X-Ray compatibility)
- `B3Propagator` — Zipkin's format (legacy)

```typescript
// Inject context into outgoing request headers
propagation.inject(context.active(), headers);

// Extract context from incoming request headers
const ctx = propagation.extract(context.active(), headers);
```

### Sampler

Decides whether a trace should be recorded and exported. Sampling reduces overhead and cost.

Built-in samplers:

- `AlwaysOnSampler` — record everything (default)
- `AlwaysOffSampler` — record nothing
- `TraceIdRatioBased(ratio)` — record a percentage of traces
- `ParentBased` — respect the sampling decision from the parent span (for distributed systems)

---

## Span Lifecycle

```
tracer.startSpan() or startActiveSpan()
  │
  ├── IdGenerator.generateSpanId() called
  ├── Sampler consulted (should this span be recorded?)
  ├── SpanProcessor.onStart() called
  └── Span object returned (recording or no-op)

span.setAttribute() / span.addEvent() / span.setStatus()
  └── Attributes/events added to in-memory span object

span.end()
  ├── endTime recorded
  ├── SpanProcessor.onEnd() called
  │     └── Exporter.export() called (batched or immediate)
  └── Active context restored to parent span
```

---

## Context Propagation Across Process Boundaries

When a request crosses a service boundary (HTTP call, message queue, etc.), the trace context must be serialized into the transport and deserialized on the other side:

```
Service A                          Service B
─────────────────────────────────────────────────────
span = startActiveSpan('call')
propagation.inject(ctx, headers)  →  headers: { traceparent: "00-abc123-def456-01" }
                                      ctx = propagation.extract(ctx, headers)
                                      childSpan = startActiveSpan('handle', {}, ctx)
                                      // childSpan.parentSpanId = "def456"
```

The child span in Service B is automatically linked to the parent span in Service A via `parentSpanId`.

---

## Semantic Conventions

OTel defines standard attribute names for common operations to ensure consistency across libraries and backends:

```typescript
// HTTP
span.setAttribute("http.method", "GET");
span.setAttribute("http.url", "https://api.example.com/users");
span.setAttribute("http.status_code", 200);

// Database
span.setAttribute("db.system", "postgresql");
span.setAttribute("db.statement", "SELECT * FROM users WHERE id = ?");

// Messaging
span.setAttribute("messaging.system", "kafka");
span.setAttribute("messaging.destination", "orders-topic");
```

Custom attributes (like our `durable.operation.id`, `durable.operation.type`) follow the same pattern but use a custom namespace prefix.

---

## Span Links

Links express causal relationships between spans that are not in a strict parent-child hierarchy. Unlike `parentSpanId` (which implies synchronous nesting), links say "this span is causally related to that span."

```typescript
const span = tracer.startSpan("resume-operation", {
  links: [
    {
      context: previousInvocationSpanContext,
      attributes: { "link.type": "continuation" },
    },
  ],
});
```

Links are the standard OTel mechanism for connecting spans across async boundaries — exactly the use case described in `OTEL_ANCESTOR_SPANS.md` Option B.

---

## The ADOT Collector

The **AWS Distro for OpenTelemetry (ADOT) Collector** is a sidecar process that receives OTel spans (via OTLP), processes them, and exports to one or more backends. For Lambda, it runs as a Lambda Layer.

```
Lambda function
  └── OTel SDK (in user code)
        └── OTLP exporter → localhost:4317
                              └── ADOT Collector (Lambda Layer)
                                    ├── X-Ray exporter → AWS X-Ray
                                    └── OTLP exporter → any other backend
```

This architecture means the Lambda function itself doesn't need AWS credentials for X-Ray — the collector handles authentication. It also enables sending to multiple backends simultaneously.

---

## Component Relationships

```
Application code
  │
  ├── uses → OTel API (@opentelemetry/api)
  │             └── delegates to → SDK (registered at startup)
  │
SDK (NodeTracerProvider / NodeSDK)
  ├── IdGenerator    → generates traceId / spanId
  ├── Sampler        → decides whether to record
  ├── SpanProcessor  → intercepts onStart / onEnd
  │     └── Exporter → sends to backend
  └── Propagator     → serializes/deserializes context across boundaries
```
