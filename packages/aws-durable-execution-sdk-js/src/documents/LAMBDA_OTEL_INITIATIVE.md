# Lambda Platform OTel Initiative and Durable Executions

## What the Lambda Team Is Building

The Lambda platform team is working on native OpenTelemetry support across the Lambda service. Key components:

**OTLP Forwarder (P0)** — A local in-sandbox OTLP endpoint (via FluxPump) that collects OTel signals from the runtime and delivers them to CloudWatch OTLP endpoints. Customers would point their OTLP exporter at a local address instead of running a sidecar collector.

**W3C Context Propagation (P0)** — Native support for `traceparent`/`tracestate` headers across Lambda frontends and execution environments, including API Gateway integration.

**OTel-format platform signals (P0)** — Platform traces, logs, and metrics emitted in OTel format instead of (or alongside) the current X-Ray/CloudWatch formats.

**Cold start reduction (P0)** — Reducing the latency overhead of OTel auto-instrumentation at the runtime level.

**3P egress via CloudWatch Telemetry Pipelines (P1)** — Routing OTel signals through CloudWatch first, then to third-party backends (Datadog, Grafana, etc.) via Telemetry Pipelines.

---

## What the Lambda Team Said About Durable Executions

The initiative explicitly calls out durable executions as a known gap (`[P?] Durable Functions - Enhanced Observability`):

> - _tracing might be broken_
> - _Sandbox unaware of DAR context_

Meeting notes from the DAR sync (2026-02-05) confirm:

> - _traces for 3P are broken currently — need problem statement & desired CX doc_
> - _no DAR execution info available to their extension_
> - _info can be propagated from DAR SDK_

This is consistent with our own findings documented in `BACKEND_TRACE_PROPAGATION.md` and `OTEL_GOALS.md`. Our documents could directly feed into the problem statement they need.

---

## These Projects Are Independent and Not Blocking Each Other

The durable execution OTel plugin approach does not depend on any Lambda platform OTel work, and the Lambda platform work does not depend on us. Both can ship independently:

- Our plugin works today with the existing ADOT sidecar + gRPC exporter setup (as demonstrated in the POC)
- Customers can adopt our plugin before the Lambda platform OTel work ships
- When the Lambda platform work ships, customers benefit automatically — no plugin changes required in most cases

---

## How the Lambda Platform Work Improves the Experience for Durable Execution Customers

### OTLP Forwarder — Simpler setup

Today, customers need to configure an ADOT Lambda layer with a `collector.yaml`, use a gRPC exporter, and deal with `SimpleSpanProcessor` vs `BatchSpanProcessor` tradeoffs. Once the OTLP Forwarder ships, customers point their exporter at a local endpoint and the platform handles delivery:

```typescript
// Today: requires ADOT sidecar + gRPC exporter + collector.yaml
new OTLPTraceExporter({
  url: "http://localhost:4317",
  credentials: createInsecure(),
});

// After OTLP Forwarder: local endpoint, no sidecar needed
new OTLPTraceExporter({ url: "http://localhost:4318/v1/traces" });
```

No changes to the plugin interface or plugin implementation are needed.

### W3C Context Propagation — Solves the invocation 2+ gap

Today, W3C `traceparent` is not propagated by the Lambda service across durable execution invocations. This is the core problem described in `BACKEND_TRACE_PROPAGATION.md` — invocation 2+ has no access to the upstream `traceparent`.

If the Lambda platform adds native W3C propagation (passing `traceparent` through the same mechanism as `traceFields`/`_X_AMZN_TRACE_ID`), this gap is solved at the platform level. The plugin would read `traceparent` from a standard env var or context field on every invocation — no backend-specific fix needed.

Until then, Options 1-5 in `BACKEND_TRACE_PROPAGATION.md` remain the available paths, with Option 5 (`clientContext` fix) being the most actionable near-term solution.

### Cold start reduction — Better plugin initialization

OTel SDK initialization (setting up `TracerProvider`, `IdGenerator`, exporters) adds cold start latency. Runtime-level cold start optimizations benefit all OTel users including durable execution customers using our plugin — no changes needed.

### 3P egress via Telemetry Pipelines — Simpler Datadog/Grafana integration

Today, customers who want to send spans to Datadog or Grafana must configure their OTLP exporter to point directly at the 3P endpoint. Once Telemetry Pipelines supports 3P egress, customers configure the destination in CloudWatch and the plugin's exporter just targets the local OTLP Forwarder endpoint — same config regardless of backend.

---

## What We May Need to Change in the Plugin

In most cases: nothing. The plugin interface (`DurableInstrumentationPlugin`) is backend-agnostic and exporter-agnostic. The hooks (`onInvocationStart`, `onOperationStart`, etc.) remain valid regardless of how the underlying OTel SDK is configured.

The one area to watch: **W3C propagation**. If the Lambda platform exposes `traceparent` via a new env var or context field, customers would provide a new `contextExtractor` to the plugin pointing at the new location. This is a one-line config change, not a plugin code change.

---

## Summary

| Lambda Platform Feature         | Impact on Durable Executions             | Plugin changes needed                                     |
| ------------------------------- | ---------------------------------------- | --------------------------------------------------------- |
| OTLP Forwarder                  | Simpler exporter setup — no ADOT sidecar | None                                                      |
| W3C propagation                 | Solves invocation 2+ gap natively        | Minor: read new propagation source in `onInvocationStart` |
| Cold start reduction            | Lower plugin initialization overhead     | None                                                      |
| OTel platform signals           | Platform traces/logs in OTel format      | None                                                      |
| 3P egress (Telemetry Pipelines) | Simpler 3P backend configuration         | None                                                      |
