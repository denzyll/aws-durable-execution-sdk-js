# Durable Execution SDK — Instrumentation Plugin Spec

## Introduction

Observability is a first-class concern for long-running workflows. A durable execution can span many Lambda invocations over hours, days, or months — making distributed tracing, metrics, and operational summaries essential for understanding what happened and diagnosing failures.

### Why Not Build OTel Support Directly Into the SDK?

The most common observability request is OpenTelemetry (OTel) tracing. However, embedding OTel directly into the SDK has significant drawbacks:

- **Dependency bloat.** The SDK is bundled into every Lambda deployment package. Adding `@opentelemetry/api` and related packages increases bundle size for all users, including those who don't use OTel.
- **Library stability.** OTel's API and semantic conventions continue to evolve. Coupling the SDK to a specific OTel version creates upgrade friction and potential breaking changes.
- **Not everyone uses OTel.** Teams may use Datadog, AWS X-Ray, custom metrics pipelines, or no tracing at all. A hard OTel dependency forces an unwanted library on them.
- **One size doesn't fit all.** Even among OTel users, span granularity, attribute naming, and sampling strategies vary. Baking in one opinionated implementation satisfies few.

### The Plugin Model

Instead of implementing observability directly, the SDK exposes a lightweight instrumentation plugin interface. Plugins are:

- **Optional** — zero cost if unused, no dependencies added to the bundle
- **Composable** — multiple plugins can be registered and all receive every hook call
- **General-purpose** — the same interface supports tracing, metrics, cost tracking, execution summaries, audit logs, or anything else

A user who wants OTel tracing installs an OTel adapter package separately and passes it as a plugin. A user who wants CloudWatch metrics writes a small plugin that emits metrics at the right lifecycle points. Neither use case requires changes to the core SDK.

---

## Goals

- Zero runtime dependencies on any observability library
- Plugins are opt-in and composable (multiple plugins run side-by-side)
- Hooks are general-purpose: tracing, metrics, summaries, logging enrichment — anything
- Lifecycle is clearly defined around Lambda invocations and durable executions

---

## Lifecycle Model

A single durable execution may span many Lambda invocations. The SDK exposes hooks at three granularities: **execution**, **invocation**, and **operation/attempt**.

```
withDurableExecution(handler)
│
└── Lambda invocation 1  (first invocation)
│   ├── onExecutionStart(...)        ← once, only on first invocation
│   ├── onInvocationStart(...)
│   ├── onOperationStart(...)        ← logical operation starts (step / wait / parallel / etc.)
│   │   ├── onOperationAttemptStart(...)
│   │   └── onOperationAttemptEnd(...)   outcome: 'retrying' → retry timer, then next attempt
│   │   ├── onOperationAttemptStart(...)
│   │   └── onOperationAttemptEnd(...)   outcome: 'succeeded' | 'failed'
│   ├── onOperationEnd(...)          ← logical operation permanently done
│   ├── onOperationStart(...)
│   │   ├── onOperationAttemptStart(...)
│   │   └── onOperationAttemptEnd(...)
│   ├── onOperationEnd(...)
│   └── onInvocationEnd(...)         ← Lambda is about to freeze or return
│
└── Lambda invocation 2
│   ├── onInvocationStart(...)
│   ├── ...
│   └── onInvocationEnd(...)
│
└── Lambda invocation N  (execution completes)
    ├── onInvocationStart(...)
    ├── ...
    ├── onInvocationEnd(...)
    └── onExecutionEnd(...)           ← durable execution reached terminal state
```

**Key distinctions:**

- An **operation** is the logical unit (one step = one operation, regardless of retries)
- An **attempt** is one execution of the operation's function body
- `onOperationStart/End` bracket the full lifetime of the operation across all attempts
- `onOperationAttemptStart/End` bracket each individual attempt
- `onInvocationEnd` is the correct place for flushing spans/metrics before Lambda freezes

---

## Interface

```typescript
// types/instrumentation.ts

export interface OperationInfo {
  /** Internal SDK operation ID */
  operationId: string;
  /** User-provided name (e.g. "fetch-user") */
  operationName?: string;
  /** Operation type: "step" | "wait" | "parallel" | "map" | "invoke" | "callback" | "wait-for-callback" | "wait-for-condition" | "child-context" | "execution" */
  operationType: string;
  /** Parent operation ID, if nested */
  parentOperationId?: string;
  /** Additional SDK-provided key/value metadata */
  attributes?: Record<string, string | number | boolean>;
}

export interface AttemptInfo extends OperationInfo {
  /** Attempt number, starting at 1 */
  attempt: number;
}

export interface AttemptEndInfo extends AttemptInfo {
  /** What happened at the end of this attempt */
  outcome: 'succeeded' | 'failed' | 'retrying';
  error?: Error;
  /** Only present when outcome is 'retrying' */
  nextAttemptDelaySeconds?: number;
}

export interface InvocationInfo {
  /** Lambda request ID */
  requestId: string;
  /** Durable execution ARN */
  executionArn: string;
}

export interface ExecutionEndInfo extends InvocationInfo {
  /** Terminal status of the durable execution */
  status: 'SUCCEEDED' | 'FAILED';
  /** The result returned by the handler — only present when status is 'SUCCEEDED' */
  executionResult?: unknown;
  /** The error that caused the execution to fail — only present when status is 'FAILED' */
  executionError?: Error;
  /** The original input event passed to the durable function */
  executionInput: unknown;
  /**
   * Call this only if you need the summary — computed on demand from operation
   * state data. Iterates all operations once. Zero cost if not called.
   * Available data comes from Operation.StartTimestamp, EndTimestamp, Status,
   * StepDetails.Attempt, and Type fields.
   */
  getSummary(): ExecutionSummary;
}

export interface ExecutionSummary {
  /** Wall-clock duration from first operation StartTimestamp to last EndTimestamp */
  durationMs: number;
  /** Total number of completed operations */
  totalOperations: number;
  /** Total step attempts across all steps (includes retries) */
  totalAttempts: number;
  /** Number of operations that ended in FAILED status */
  failedOperations: number;
  /** Number of step operations that were retried (attempt > 1) */
  retriedOperations: number;
  /** Count of operations grouped by type: { STEP: 3, WAIT: 1, ... } */
  operationsByType: Record<string, number>;
}

export interface DurableInstrumentationPlugin {
  /**
   * Called once when the durable execution starts for the first time (not on replays).
   * Use this to start a root span/record that covers the full execution lifetime.
   */
  onExecutionStart?(info: InvocationInfo): void;

  /**
   * Called by the SDK logger before emitting each log line.
   * Return any key-value pairs to inject into the structured log entry.
   * Use this to add trace IDs, correlation IDs, feature flags, or any
   * custom context that should appear in every log line.
   * Return undefined or an empty object to add nothing.
   *
   * Example uses:
   * - OTel plugin: inject traceId and spanId from the active span
   * - Datadog plugin: inject dd.trace_id and dd.span_id
   * - Custom plugin: inject a business correlation ID or tenant metadata
   */
  enrichLogContext?(): Record<string, string | number | boolean> | undefined;

  /**
   * Called once when the durable execution reaches a terminal state (SUCCEEDED or FAILED).
   * May fire in a different invocation than the last onInvocationEnd.
   */
   add it ?(info: ExecutionEndInfo): void;

  /**
   * Called at the start of each Lambda invocation.
   * Use this to start an invocation-scoped span, reset per-invocation counters, etc.
   */
  onInvocationStart?(info: InvocationInfo): void;

  /**
   * Called at the end of each Lambda invocation, before the runtime freezes or returns.
   * Use this to flush spans, emit per-invocation metrics, etc.
   */
  onInvocationEnd?(info: InvocationInfo): void;

  /**
   * Called when a durable operation is first encountered.
   * Fires once per operation regardless of how many retries occur.
   * Not called for replayed (already-completed) operations.
   */
  onOperationStart?(info: OperationInfo): void;

  /**
   * Called when a durable operation is permanently done (succeeded or failed with no more retries).
   * Fires once per operation regardless of how many retries occurred.
   * Not called for replayed (already-completed) operations.
   */
  onOperationEnd?(info: OperationInfo & { error?: Error }): void;

  /**
   * Called at the start of each attempt to execute an operation.
   * For operations without retries, fires once. For retried operations, fires once per attempt.
   * Not called for replayed (already-completed) operations.
   */
  onOperationAttemptStart?(info: AttemptInfo): void;

  /**
   * Called at the end of each attempt.
   * outcome === 'retrying' means the attempt failed and will be retried.
   * outcome === 'succeeded' | 'failed' means the operation is permanently done.
   * Not called for replayed (already-completed) operations.
   */
  onOperationAttemptEnd?(info: AttemptEndInfo): void;
}
```

All methods are optional — a plugin only needs to implement the hooks it cares about.

---

## Registration — Multiple Plugins

Plugins are passed as an array in `DurableExecutionConfig`. All registered plugins receive every hook call. A second plugin does not override the first.

```typescript
// types/durable-execution.ts (updated)
export interface DurableExecutionConfig {
  client?: LambdaClient;
  plugins?: DurableInstrumentationPlugin[];
}
```

Usage:

```typescript
export const handler = withDurableExecution(myHandler, {
  plugins: [otelPlugin, metricsPlugin],
});
```

Internally the SDK fans out to all plugins:

```typescript
// utils/instrumentation/instrumentation-runner.ts
export function createPluginRunner(
  plugins: DurableInstrumentationPlugin[],
): DurableInstrumentationPlugin {
  const run = <K extends keyof DurableInstrumentationPlugin>(
    method: K,
    info: Parameters<NonNullable<DurableInstrumentationPlugin[K]>>[0],
  ) => plugins.forEach((p) => (p[method] as any)?.(info));

  return {
    onExecutionStart: (info) => run("onExecutionStart", info),
    onExecutionEnd: (info) => run("onExecutionEnd", info),
    onInvocationStart: (info) => run("onInvocationStart", info),
    onInvocationEnd: (info) => run("onInvocationEnd", info),
    onOperationStart: (info) => run("onOperationStart", info),
    onOperationEnd: (info) => run("onOperationEnd", info),
    onOperationAttemptStart: (info) => run("onOperationAttemptStart", info),
    onOperationAttemptEnd: (info) => run("onOperationAttemptEnd", info),
    // Merge all plugins' log context — later plugins override earlier ones on key conflicts
    enrichLogContext: () =>
      plugins.reduce((acc, p) => ({ ...acc, ...p.enrichLogContext?.() }), {}),
  };
}
```

---

## Where Hooks Fire

### `with-durable-execution.ts` (invocation + execution lifecycle)

```
Lambda invocation entry
├── plugins.onExecutionStart(...)     ← only on first invocation
├── plugins.onInvocationStart(...)
├── try {
│     runHandler(...)
│     on terminal result → plugins.onExecutionEnd(...)
│   } finally {
└──   plugins.onInvocationEnd(...)    ← always, even on freeze
    }
```

### Inside each handler (operation + attempt lifecycle)

```
step-handler / wait-handler / etc.
├── plugins.onOperationStart(...)
│   ├── plugins.onOperationAttemptStart(...)
│   ├── [execute fn()]
│   └── plugins.onOperationAttemptEnd(...)  outcome: 'succeeded' | 'failed' | 'retrying'
│       (if retrying: wait for retry timer, then repeat attempt hooks)
└── plugins.onOperationEnd(...)
```

---

## Use Case Examples

**Tracing (one span per attempt):**
Use `onOperationAttemptStart/End` to create and end a span per attempt. Use `onInvocationEnd` to flush before freeze.

**Metrics (count operations, not attempts):**
Use `onOperationStart/End` to increment operation counters. Use `onOperationAttemptEnd` with `outcome === 'retrying'` to increment a retry counter.

**Execution summary:**
Use `onExecutionStart` to record start time, `onExecutionEnd` to emit total duration and final status.

---

## What Changes in the SDK

| Change                                                                     | Detail                                                              |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| No observability dependencies in `package.json`                            | OTel and other libraries live in adapter packages, not the core SDK |
| Add `plugins?: DurableInstrumentationPlugin[]` to `DurableExecutionConfig` |                                                                     |
| Add `createPluginRunner` utility                                           | Fans out to all registered plugins                                  |
| Call invocation hooks in `with-durable-execution.ts`                       | In a try/finally around `runHandler`                                |
| Call operation + attempt hooks in each handler                             | At the appropriate start/end points per operation type              |
| Call `onExecutionEnd` when result is SUCCEEDED or FAILED                   | In `with-durable-execution.ts`                                      |

---

## Sampling

### The Requirement

Sampling must be **execution-level consistent**: once a sampling decision is made for a given execution, it must remain the same for every Lambda invocation of that execution. Per-invocation random sampling would cause some invocations to be traced and others not — producing incomplete, misleading traces.

The mechanism: `hash(executionArn) → float in [0, 1)` compared against a configured rate. Since `executionArn` is stable across all invocations, the same execution always gets the same decision.

### SDK Helper: `shouldSampleExecution`

The SDK exports a helper so plugins don't need to implement the hash themselves:

```typescript
// Exported from the SDK
export function shouldSampleExecution(
  executionArn: string,
  samplingRate: number, // 0.0 to 1.0 — e.g. 0.1 = 10%
): boolean {
  if (samplingRate >= 1.0) return true;
  if (samplingRate <= 0.0) return false;
  // FNV-1a hash of the executionArn, normalized to [0, 1)
  const hash = fnv1aHash(executionArn);
  return (hash >>> 0) / 0xffffffff < samplingRate;
}
```

Usage in a plugin:

```typescript
import { shouldSampleExecution } from "@aws/durable-execution-sdk-js";

class OtelPlugin implements DurableInstrumentationPlugin {
  constructor(private readonly samplingRate = 1.0) {}

  private sampled: boolean | undefined;

  onExecutionStart(info: InvocationInfo) {
    // Compute once at execution start, reuse for all subsequent hooks
    this.sampled = shouldSampleExecution(info.executionArn, this.samplingRate);
  }

  onOperationAttemptStart(info: AttemptInfo) {
    if (!this.sampled) return;
    // create span
  }

  onOperationAttemptEnd(info: AttemptEndInfo) {
    if (!this.sampled) return;
    // end span
  }

  onInvocationEnd(info: InvocationInfo) {
    if (!this.sampled) return;
    // flush
  }
}

// Register with 10% sampling
withDurableExecution(handler, {
  plugins: [new OtelPlugin(0.1)],
});
```

### Three Options

#### Option A — Sampling inside the plugin ✅ Recommended

Each plugin implements its own sampling logic using `shouldSampleExecution`. The SDK calls all hooks regardless; the plugin decides whether to act.

```typescript
class MetricsPlugin implements DurableInstrumentationPlugin {
  onOperationEnd(info: OperationInfo) {
    // Always emit metrics — 100% sampling for metrics
    emitMetric("operation.completed", info.operationType);
  }
}

class OtelPlugin implements DurableInstrumentationPlugin {
  constructor(private rate = 0.1) {}

  onOperationAttemptStart(info: AttemptInfo) {
    if (!shouldSampleExecution(info.executionArn, this.rate)) return;
    startSpan(info);
  }
}

withDurableExecution(handler, {
  plugins: [
    new MetricsPlugin(), // 100% — all executions
    new OtelPlugin(0.1), // 10% — sampled executions only
  ],
});
```

**Why recommended:**

- No SDK changes needed — sampling is entirely the plugin's concern
- Each plugin can have its own sampling rate (OTel at 10%, metrics at 100%)
- The SDK stays simple and doesn't need to know about sampling

**Trade-off:** The SDK still calls all hooks even for unsampled executions — minor overhead since the plugin returns immediately.

---

#### Option B — Sampling at the plugin runner level

The SDK's `createPluginRunner` accepts a sampler and gates all hook calls:

```typescript
const runner = createPluginRunner(plugins, {
  sampler: (executionArn) => shouldSampleExecution(executionArn, 0.1),
});
```

**Trade-offs:**

- ✅ Zero overhead for unsampled executions — no hooks called at all
- ❌ One sampling rate applies to all plugins — can't have metrics at 100% and OTel at 10%
- ❌ Adds complexity to the SDK's plugin runner

---

#### Option C — Sampling as a wrapper plugin

A `SamplingPlugin` wraps another plugin and gates it:

```typescript
// Provided by the SDK as a utility
class SamplingPlugin implements DurableInstrumentationPlugin {
  constructor(
    private readonly inner: DurableInstrumentationPlugin,
    private readonly rate: number,
  ) {}

  onOperationAttemptStart(info: AttemptInfo) {
    if (shouldSampleExecution(info.executionArn, this.rate)) {
      this.inner.onOperationAttemptStart?.(info);
    }
  }
  // ... delegate all other hooks similarly
}

withDurableExecution(handler, {
  plugins: [new MetricsPlugin(), new SamplingPlugin(new OtelPlugin(), 0.1)],
});
```

**Trade-offs:**

- ✅ No SDK changes — pure composition
- ✅ Each plugin can be wrapped with its own rate
- ✅ `SamplingPlugin` is reusable without writing sampling logic
- ❌ More verbose registration
- ❌ `SamplingPlugin` must delegate every hook method — boilerplate

---

### `shouldSampleExecution` Implementation

The hash algorithm used internally is **not a breaking change** — it only affects which executions fall into a given sampling bucket, not the API contract. The constraints are:

- No external dependencies (must use Node.js built-ins or pure JS)
- Fast — called once per invocation, but should not add measurable overhead

Two good options:

**Option A — Node.js `crypto` module**

```typescript
import { createHash } from "crypto";

export function shouldSampleExecution(
  executionArn: string,
  samplingRate: number,
): boolean {
  if (samplingRate >= 1.0) return true;
  if (samplingRate <= 0.0) return false;
  const hash = parseInt(
    createHash("md5").update(executionArn).digest("hex").slice(0, 8),
    16,
  );
  return hash / 0xffffffff < samplingRate;
}
```

Zero dependencies, familiar to Node.js developers. MD5 is used purely for its distribution properties — not for security.

**Option B — FNV-1a (pure JS, slightly faster, no I/O)**

```typescript
export function shouldSampleExecution(
  executionArn: string,
  samplingRate: number,
): boolean {
  if (samplingRate >= 1.0) return true;
  if (samplingRate <= 0.0) return false;
  let hash = 0x811c9dc5;
  for (let i = 0; i < executionArn.length; i++) {
    hash ^= executionArn.charCodeAt(i);
    hash = (hash * 0x01000193) >>> 0;
  }
  return hash / 0xffffffff < samplingRate;
}
```

No imports, no I/O, ~5 lines. Produces uniform distribution. Slightly faster than `crypto` since it avoids the hash object allocation.

Both produce deterministic, uniformly distributed values in `[0, 1)` for any `executionArn`. The same ARN always produces the same decision regardless of which Lambda invocation calls it. The choice between them can be changed at any time without affecting the plugin API.
