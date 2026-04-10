# OTel Instrumentation Plugin for the Python SDK

## Overview

The Python SDK (`aws-durable-execution-sdk-python`) has the same execution model as the TypeScript SDK — replay-based, multi-invocation, with steps, waits, callbacks, parallel, map, and child contexts. All the OTel challenges documented for TypeScript apply equally to Python. This document describes what needs to be done to bring the Python SDK to parity with the TypeScript plugin design.

---

## What the Python SDK Has Today

The Python SDK has no OTel instrumentation. It has:

- `@durable_execution` decorator — wraps the Lambda handler
- `@durable_step` decorator — marks step functions
- `DurableContext` — provides `step()`, `wait()`, `invoke()`, `parallel()`, `map()`, `run_in_child_context()`, `wait_for_callback()`, `wait_for_condition()`
- A logger integration (`context.logger`) with structured output
- `boto3_client` as an optional config parameter — the only existing extension point

No plugin interface, no OTel hooks, no `traceId`/`spanId` in logs.

---

## Python OTel Ecosystem — All Pieces Are Available

Everything needed to implement the plugin approach exists in Python:

### `IdGenerator` — same interface as TypeScript

```python
from opentelemetry.sdk.trace.id_generator import IdGenerator

class DeterministicIdGenerator(IdGenerator):
    def generate_trace_id(self) -> int:
        # Return int (128-bit)
        return random.getrandbits(128)

    def generate_span_id(self) -> int:
        # Derive from current operation ID
        operation_id = get_current_operation_id()
        if operation_id:
            return int(hashlib.md5(operation_id.encode()).hexdigest()[:16], 16)
        return random.getrandbits(64)

provider = TracerProvider(id_generator=DeterministicIdGenerator())
```

### `TracerProvider` with `id_generator` — same as TypeScript

```python
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor, SimpleSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.propagators.aws.xray import AwsXRayPropagator
from opentelemetry.sdk.extension.aws.trace import AwsXRayIdGenerator

exporter = OTLPSpanExporter(endpoint="localhost:4317", insecure=True)
provider = TracerProvider(id_generator=AwsXRayIdGenerator())
provider.add_span_processor(SimpleSpanProcessor(exporter))

from opentelemetry import trace, propagate
trace.set_tracer_provider(provider)
propagate.set_global_textmap(AwsXRayPropagator())
```

### Context propagation — configurable `context_extractor`

Rather than hardcoding X-Ray extraction, the plugin accepts a `context_extractor` callable. The plugin calls it in `on_invocation_start` to get the parent context. Built-in extractors are provided as named exports:

```python
from opentelemetry import propagate, context as otel_context
from opentelemetry.propagators.aws.xray import AwsXRayPropagator
import os

def xray_context_extractor(info: InvocationInfo):
    """Default: extract from _X_AMZN_TRACE_ID (X-Ray users)"""
    xray_trace_id = os.environ.get("_X_AMZN_TRACE_ID")
    if xray_trace_id:
        return propagate.extract({"x-amzn-trace-id": xray_trace_id})
    return otel_context.get_current()

def w3c_client_context_extractor(info: InvocationInfo):
    """Extract traceparent from clientContext.custom (direct invoke callers)"""
    traceparent = (info.lambda_context.client_context or {}).get("custom", {}).get("traceparent")
    if traceparent:
        return propagate.extract({"traceparent": traceparent})
    return otel_context.get_current()
```

Must be called per invocation (not at module load) — `_X_AMZN_TRACE_ID` and `clientContext` are updated by the Lambda runtime before each invocation.

### `forceFlush` equivalent — `force_flush()`

```python
provider.force_flush()  # call before Lambda returns
```

### Replay guard — `context.is_replaying` (needs verification)

The Python SDK has the same replay model. The equivalent of TypeScript's `isReplaying` check needs to be exposed. Temporal's Python SDK exposes `workflow.is_replaying()` — the Python durable SDK should expose something similar, or the plugin hooks should simply not fire for replayed operations (same as TypeScript).

---

## Proposed Plugin Interface for Python

The Python equivalent of the TypeScript `DurableInstrumentationPlugin` interface:

```python
from abc import ABC
from dataclasses import dataclass
from typing import Optional, Dict, Any

@dataclass
class OperationInfo:
    operation_id: str
    operation_name: Optional[str]
    operation_type: str  # "step" | "wait" | "parallel" | "map" | "invoke" | "callback" | ...
    parent_operation_id: Optional[str] = None
    attempt: Optional[int] = None
    attributes: Optional[Dict[str, Any]] = None

@dataclass
class AttemptInfo(OperationInfo):
    attempt: int = 1

@dataclass
class AttemptEndInfo(AttemptInfo):
    outcome: str = "succeeded"  # "succeeded" | "failed" | "retrying"
    error: Optional[Exception] = None
    next_attempt_delay_seconds: Optional[float] = None

@dataclass
class InvocationInfo:
    request_id: str
    execution_arn: str

@dataclass
class ExecutionEndInfo(InvocationInfo):
    status: str  # "SUCCEEDED" | "FAILED"
    error: Optional[Exception] = None


class DurableInstrumentationPlugin(ABC):
    """Base class for instrumentation plugins. Override only the methods you need."""

    def on_execution_start(self, info: InvocationInfo) -> None:
        pass

    def on_execution_end(self, info: ExecutionEndInfo) -> None:
        pass

    def on_invocation_start(self, info: InvocationInfo) -> None:
        pass

    def on_invocation_end(self, info: InvocationInfo) -> None:
        pass

    def on_operation_start(self, info: OperationInfo) -> None:
        pass

    def on_operation_end(self, info: OperationInfo, error: Optional[Exception] = None) -> None:
        pass

    def on_operation_attempt_start(self, info: AttemptInfo) -> None:
        pass

    def on_operation_attempt_end(self, info: AttemptEndInfo) -> None:
        pass

    def enrich_log_context(self, info: Optional[OperationInfo]) -> Optional[Dict[str, Any]]:
        """Return key-value pairs to inject into every log line."""
        return None
```

### Registration

```python
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

class OtelPlugin(DurableInstrumentationPlugin):
    def __init__(self, context_extractor=None):
        exporter = OTLPSpanExporter(endpoint="localhost:4317", insecure=True)
        self.provider = TracerProvider(id_generator=AwsXRayIdGenerator())
        self.provider.add_span_processor(SimpleSpanProcessor(exporter))
        trace.set_tracer_provider(self.provider)
        propagate.set_global_textmap(AwsXRayPropagator())
        self.context_extractor = context_extractor or xray_context_extractor

    def on_invocation_start(self, info: InvocationInfo) -> None:
        ctx = self.context_extractor(info)
        otel_context.attach(ctx)

    def on_invocation_end(self, info: InvocationInfo) -> None:
        self.provider.force_flush()

    def on_operation_attempt_start(self, info: AttemptInfo) -> None:
        tracer = trace.get_tracer("aws-durable-execution-sdk-python")
        span = tracer.start_span(info.operation_name or info.operation_type)
        # store span keyed by operation_id

    def on_operation_attempt_end(self, info: AttemptEndInfo) -> None:
        # end span for info.operation_id

    def enrich_log_context(self, info: Optional[OperationInfo]) -> Optional[Dict[str, Any]]:
        span = trace.get_current_span()
        if span and span.is_recording():
            ctx = span.get_span_context()
            return {"traceId": format(ctx.trace_id, "032x"), "spanId": format(ctx.span_id, "016x")}
        return None


@durable_execution(plugins=[OtelPlugin()])
def handler(event: dict, context: DurableContext) -> dict:
    ...
```

---

## Key Differences from TypeScript

| Aspect                | TypeScript                                          | Python                                                        |
| --------------------- | --------------------------------------------------- | ------------------------------------------------------------- |
| Plugin registration   | `withDurableExecution(handler, { plugins: [...] })` | `@durable_execution(plugins=[...])`                           |
| `IdGenerator`         | `new AWSXRayIdGenerator()`                          | `AwsXRayIdGenerator()` from `opentelemetry-sdk-extension-aws` |
| Context propagation   | `propagation.extract(ROOT_CONTEXT, headers)`        | `propagate.extract(headers)`                                  |
| Active context        | `otelContext.with(ctx, fn)`                         | `context.attach(ctx)` / `context.detach(token)`               |
| `forceFlush`          | `await provider.forceFlush()`                       | `provider.force_flush()` (synchronous)                        |
| `SimpleSpanProcessor` | `@opentelemetry/sdk-trace-node`                     | `opentelemetry.sdk.trace.export.SimpleSpanProcessor`          |
| gRPC exporter         | `@opentelemetry/exporter-trace-otlp-grpc`           | `opentelemetry-exporter-otlp-proto-grpc`                      |
| X-Ray propagator      | `@opentelemetry/propagator-aws-xray`                | `opentelemetry-propagator-aws-xray`                           |
| X-Ray ID generator    | `@opentelemetry/id-generator-aws-xray`              | `opentelemetry-sdk-extension-aws` (`AwsXRayIdGenerator`)      |
| Peer dependency       | Move OTel to `extras_require` in `setup.py`         | Same concept — optional install                               |

### Python packages needed for OTel adapter

```bash
pip install \
  opentelemetry-api \
  opentelemetry-sdk \
  opentelemetry-exporter-otlp-proto-grpc \
  opentelemetry-propagator-aws-xray \
  opentelemetry-sdk-extension-aws
```

These should be in the user's Lambda deployment package, **not** in the SDK's `install_requires`.

---

## What Needs to Be Built

1. **`DurableInstrumentationPlugin` base class** — as defined above, in `aws_durable_execution_sdk_python/plugin.py`

2. **`plugins` parameter on `@durable_execution`** — accept a list of plugin instances

3. **Plugin runner** — fan out all hook calls to all registered plugins (same as TypeScript `createPluginRunner`)

4. **Hook call sites** — same locations as TypeScript:
   - `on_execution_start/end` in the `durable_execution` decorator
   - `on_invocation_start/end` in the decorator's `finally` block
   - `on_operation_start/end` and `on_operation_attempt_start/end` in each operation handler

5. **`enrich_log_context` in the logger** — call `plugin.enrich_log_context(current_operation_info)` and merge into log output

6. **No OTel in `install_requires`** — move any OTel imports to optional extras or remove entirely

---

## Python-Specific Considerations

**Threading:** Python Lambda functions may use threads (the SDK uses a background thread for checkpoint batching). OTel's context propagation in Python uses `contextvars.ContextVar` (similar to Node.js `AsyncLocalStorage`). Context must be explicitly propagated to background threads using `copy_context()`.

**GIL:** Python's GIL means true parallelism requires threads or async. The `force_flush()` call is synchronous — it blocks until spans are exported. This is fine for Lambda since we call it in the `finally` block before returning.

**`SimpleSpanProcessor` vs `BatchSpanProcessor`:** Same lesson as TypeScript — use `SimpleSpanProcessor` in Lambda to avoid losing spans when the process freezes. `BatchSpanProcessor` buffers spans and may not flush before Lambda suspends.

**`context_extractor` per invocation:** Must be called inside `on_invocation_start`, not in `__init__`. `_X_AMZN_TRACE_ID` and `clientContext` are updated by the Lambda runtime before each invocation. The plugin ships `xray_context_extractor` (default) and `w3c_client_context_extractor` as named exports.
