# OTel Instrumentation Plugin for the Java SDK

## Overview

The Java SDK (`aws-durable-execution-sdk-java`) has the same execution model as the TypeScript and Python SDKs — replay-based, multi-invocation, with steps, waits, callbacks, parallel, map, and child contexts. Handlers extend `DurableHandler<I, O>` and implement `handleRequest(I input, DurableContext ctx)`.

The Java SDK already has a `DurableConfig` extension point (via `createConfiguration()`) and a `DurableLogger` via `ctx.getLogger()` that uses MDC for structured logging. This document describes what needs to be added to support the instrumentation plugin approach.

---

## What the Java SDK Has Today

**Extension point:** `DurableConfig.builder()` in `createConfiguration()`:

```java
@Override
protected DurableConfig createConfiguration() {
    return DurableConfig.builder()
        .withLambdaClientBuilder(lambdaClientBuilder)
        .withSerDes(new MyCustomSerDes())
        .withExecutorService(Executors.newFixedThreadPool(10))
        .withLoggerConfig(LoggerConfig.withReplayLogging())
        .build();
}
```

**Logger:** `ctx.getLogger()` returns a `DurableLogger` that:

- Suppresses duplicate logs during replay by default
- Injects execution metadata via MDC: `durableExecutionArn`, `requestId`, `operationId`, `operationName`
- Works with any SLF4J-compatible logging framework

**What's missing:** No OTel hooks, no `traceId`/`spanId` in logs, no plugin interface.

---

## Java OTel Ecosystem — All Pieces Are Available

### `IdGenerator` — same interface as TypeScript/Python

```java
import io.opentelemetry.sdk.trace.IdGenerator;
import io.opentelemetry.sdk.extension.aws.trace.AwsXRayIdGenerator;

// AWS-provided X-Ray compatible ID generator (same concept as TypeScript's AWSXRayIdGenerator)
IdGenerator xrayIdGenerator = AwsXRayIdGenerator.getInstance();
```

### `SdkTracerProvider` with `IdGenerator`

```java
import io.opentelemetry.sdk.OpenTelemetrySdk;
import io.opentelemetry.sdk.trace.SdkTracerProvider;
import io.opentelemetry.sdk.trace.export.SimpleSpanProcessor;
import io.opentelemetry.exporter.otlp.grpc.OtlpGrpcSpanExporter;
import io.opentelemetry.extension.aws.AwsXrayPropagator;
import io.opentelemetry.context.propagation.ContextPropagators;

OtlpGrpcSpanExporter exporter = OtlpGrpcSpanExporter.builder()
    .setEndpoint("http://localhost:4317")
    .build();

SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
    .setIdGenerator(AwsXRayIdGenerator.getInstance())
    .addSpanProcessor(SimpleSpanProcessor.create(exporter)) // SimpleSpanProcessor, not Batch
    .build();

OpenTelemetrySdk.builder()
    .setTracerProvider(tracerProvider)
    .setPropagators(ContextPropagators.create(AwsXrayPropagator.getInstance()))
    .buildAndRegisterGlobal();
```

### Context propagation — configurable `ContextExtractor`

Rather than hardcoding X-Ray extraction, the plugin accepts a `ContextExtractor` functional interface. Built-in extractors are provided as static factory methods:

```java
@FunctionalInterface
public interface ContextExtractor {
    Context extract(InvocationInfo info);
}

// Built-in extractors:
ContextExtractor xRayContextExtractor = info -> {
    String xrayTraceId = System.getenv("_X_AMZN_TRACE_ID");
    if (xrayTraceId == null) return Context.current();
    return GlobalOpenTelemetry.getPropagators().getTextMapPropagator()
        .extract(Context.current(), Map.of("x-amzn-trace-id", xrayTraceId),
            (carrier, key) -> carrier.get(key));
};

ContextExtractor w3cClientContextExtractor = info -> {
    String traceparent = Optional.ofNullable(info.clientContext())
        .map(cc -> cc.getCustom().get("traceparent")).orElse(null);
    if (traceparent == null) return Context.current();
    return GlobalOpenTelemetry.getPropagators().getTextMapPropagator()
        .extract(Context.current(), Map.of("traceparent", traceparent),
            (carrier, key) -> carrier.get(key));
};
```

Must be called per invocation (not in the constructor) — `_X_AMZN_TRACE_ID` and `clientContext` are updated by the Lambda runtime before each invocation.

### `forceFlush`

```java
tracerProvider.forceFlush().join(); // blocking — call before Lambda returns
```

---

## Proposed Plugin Interface for Java

```java
package software.amazon.lambda.durable.plugin;

import java.util.Map;
import java.util.Optional;

public interface DurableInstrumentationPlugin {

    default void onExecutionStart(InvocationInfo info) {}
    default void onExecutionEnd(ExecutionEndInfo info) {}
    default void onInvocationStart(InvocationInfo info) {}
    default void onInvocationEnd(InvocationInfo info) {}
    default void onOperationStart(OperationInfo info) {}
    default void onOperationEnd(OperationInfo info, Optional<Exception> error) {}
    default void onOperationAttemptStart(AttemptInfo info) {}
    default void onOperationAttemptEnd(AttemptEndInfo info) {}

    /**
     * Return key-value pairs to inject into every log line via MDC.
     * Use for trace IDs, correlation IDs, or any custom log context.
     * The Java SDK already uses MDC for structured logging — returned
     * entries are merged into the MDC context before each log call.
     */
    default Map<String, String> enrichLogContext(Optional<OperationInfo> info) {
        return Map.of();
    }
}
```

Supporting types:

```java
public record InvocationInfo(String requestId, String executionArn) {}

public record ExecutionEndInfo(String requestId, String executionArn,
                               String status, Optional<Exception> error) {}

public record OperationInfo(String operationId, Optional<String> operationName,
                            String operationType, Optional<String> parentOperationId,
                            Optional<Integer> attempt) {}

public record AttemptInfo(String operationId, Optional<String> operationName,
                          String operationType, int attempt) {}

public record AttemptEndInfo(String operationId, Optional<String> operationName,
                             String operationType, int attempt,
                             String outcome, // "succeeded" | "failed" | "retrying"
                             Optional<Exception> error,
                             Optional<Double> nextAttemptDelaySeconds) {}
```

### Registration via `DurableConfig`

The natural place to register plugins is `DurableConfig`, consistent with the existing extension point:

```java
@Override
protected DurableConfig createConfiguration() {
    return DurableConfig.builder()
        .withPlugins(List.of(new OtelPlugin()))
        .build();
}
```

---

## OTel Adapter Plugin Example

```java
public class OtelPlugin implements DurableInstrumentationPlugin {
    private final SdkTracerProvider tracerProvider;
    private final Map<String, Span> activeSpans = new ConcurrentHashMap<>();
    private Scope invocationScope;

    public OtelPlugin() {
        OtlpGrpcSpanExporter exporter = OtlpGrpcSpanExporter.builder()
            .setEndpoint("http://localhost:4317")
            .build();

        this.tracerProvider = SdkTracerProvider.builder()
            .setIdGenerator(AwsXRayIdGenerator.getInstance())
            .addSpanProcessor(SimpleSpanProcessor.create(exporter))
            .build();

        OpenTelemetrySdk.builder()
            .setTracerProvider(tracerProvider)
            .setPropagators(ContextPropagators.create(AwsXrayPropagator.getInstance()))
            .buildAndRegisterGlobal();
    }

    @Override
    public void onInvocationStart(InvocationInfo info) {
        // Use configurable extractor — called per invocation, not in constructor
        Context ctx = contextExtractor.extract(info);
        invocationScope = ctx.makeCurrent();
    }

    @Override
    public void onInvocationEnd(InvocationInfo info) {
        if (invocationScope != null) {
            invocationScope.close();
            invocationScope = null;
        }
        tracerProvider.forceFlush().join();
    }

    @Override
    public void onOperationAttemptStart(AttemptInfo info) {
        Tracer tracer = GlobalOpenTelemetry.getTracer("aws-durable-execution-sdk-java");
        Span span = tracer.spanBuilder(info.operationName().orElse(info.operationType()))
            .setAttribute("durable.operation.id", info.operationId())
            .setAttribute("durable.operation.attempt", info.attempt())
            .startSpan();
        activeSpans.put(info.operationId(), span);
    }

    @Override
    public void onOperationAttemptEnd(AttemptEndInfo info) {
        Span span = activeSpans.remove(info.operationId());
        if (span != null) {
            if (!"succeeded".equals(info.outcome())) {
                span.setStatus(StatusCode.ERROR);
            }
            span.end();
        }
    }

    @Override
    public Map<String, String> enrichLogContext(Optional<OperationInfo> info) {
        // Inject traceId/spanId into MDC for log-trace correlation
        Span span = Span.current();
        if (span.getSpanContext().isValid()) {
            SpanContext ctx = span.getSpanContext();
            return Map.of(
                "traceId", ctx.getTraceId(),
                "spanId", ctx.getSpanId()
            );
        }
        return Map.of();
    }
}
```

---

## Logger Integration — MDC

The Java SDK already uses MDC (Mapped Diagnostic Context) for structured logging. The `enrichLogContext` return value is merged into MDC before each log call, making `traceId` and `spanId` automatically available in log output:

```json
{
  "timestamp": "2024-01-15T10:30:00.000Z",
  "level": "INFO",
  "message": "Processing order: ORD-123",
  "durableExecutionArn": "arn:aws:lambda:...",
  "requestId": "a1b2c3d4-...",
  "operationId": "1",
  "operationName": "validate",
  "traceId": "69c18d7c541e59917a2cf7b2730cca77",
  "spanId": "a1b2c3d4e5f67890"
}
```

This works with any SLF4J-compatible framework (Logback, Log4j2, etc.) that outputs MDC fields.

---

## Key Differences from TypeScript and Python

| Aspect              | TypeScript                    | Python                     | Java                                           |
| ------------------- | ----------------------------- | -------------------------- | ---------------------------------------------- |
| Plugin registration | `{ plugins: [...] }`          | `plugins=[...]`            | `DurableConfig.builder().withPlugins(...)`     |
| Handler base        | `withDurableExecution(fn)`    | `@durable_execution`       | `extends DurableHandler<I, O>`                 |
| `IdGenerator`       | `new AWSXRayIdGenerator()`    | `AwsXRayIdGenerator()`     | `AwsXRayIdGenerator.getInstance()`             |
| Context propagation | `otelContext.with(ctx, fn)`   | `context.attach(ctx)`      | `ctx.makeCurrent()` → `Scope`                  |
| `forceFlush`        | `await provider.forceFlush()` | `provider.force_flush()`   | `tracerProvider.forceFlush().join()`           |
| Active span         | `trace.getActiveSpan()`       | `trace.get_current_span()` | `Span.current()`                               |
| Log enrichment      | Custom fields in JSON         | Custom fields in JSON      | MDC entries                                    |
| Thread safety       | Single-threaded (Node.js)     | GIL + threads              | Full multi-threading — use `ConcurrentHashMap` |
| Context model       | `AsyncLocalStorage`           | `contextvars.ContextVar`   | `ThreadLocal` via `Context.makeCurrent()`      |

### Maven dependencies for OTel adapter

```xml
<!-- User's pom.xml — NOT in the SDK's pom.xml -->
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-api</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-sdk</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry.contrib</groupId>
    <artifactId>opentelemetry-aws-xray</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry.contrib</groupId>
    <artifactId>opentelemetry-aws-xray-propagator</artifactId>
</dependency>
```

---

## Java-Specific Considerations

**Thread safety:** The SDK uses a background thread pool for checkpoint batching and parallel operations. OTel's `Context.makeCurrent()` uses `ThreadLocal` — context set on one thread is not visible on another. When the SDK runs user operations on background threads, the OTel context must be explicitly propagated:

```java
Context parentContext = Context.current();
executorService.submit(() -> {
    try (Scope scope = parentContext.makeCurrent()) {
        // OTel context is now active on this thread
        doWork();
    }
});
```

**`SimpleSpanProcessor` vs `BatchSpanProcessor`:** Same lesson as TypeScript and Python — use `SimpleSpanProcessor` in Lambda. `BatchSpanProcessor` uses a background thread that may not flush before Lambda freezes.

**`forceFlush` is blocking:** `tracerProvider.forceFlush()` returns a `CompletableResultCode`. Call `.join()` to block until complete. This is correct in `onInvocationEnd` since it runs before Lambda returns.

**`contextExtractor` per invocation:** Java Lambda containers reuse the JVM across invocations. The `ContextExtractor` must be called inside `onInvocationStart`, not in the constructor. `_X_AMZN_TRACE_ID` and `clientContext` are updated by the Lambda runtime before each invocation. The plugin ships `xRayContextExtractor` (default) and `w3cClientContextExtractor` as static factory methods.

**`Scope` lifecycle:** `Context.makeCurrent()` returns a `Scope` that must be closed to restore the previous context. Close it in `onInvocationEnd` to avoid context leaks across invocations.

---

## References

- [Java SDK GitHub](https://github.com/aws/aws-durable-execution-sdk-java)
- [Java SDK Configuration](https://github.com/aws/aws-durable-execution-sdk-java/blob/main/docs/advanced/configuration.md)
- [Java SDK Logging](https://github.com/aws/aws-durable-execution-sdk-java/blob/main/docs/advanced/logging.md)
- [OpenTelemetry Java SDK](https://opentelemetry.io/docs/languages/java/)
- [opentelemetry-aws-xray (Java)](https://github.com/open-telemetry/opentelemetry-java-contrib/tree/main/aws-xray)
