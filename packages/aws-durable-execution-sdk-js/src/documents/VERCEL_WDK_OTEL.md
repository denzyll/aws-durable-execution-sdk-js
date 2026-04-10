# How Vercel Workflow Development Kit Handles OpenTelemetry Tracing

## Overview

Vercel's **Workflow Development Kit (WDK)** is an open-source TypeScript framework for building durable, multi-step applications and AI agents. It uses a replay-based execution model similar to the AWS Durable Execution SDK: workflows suspend at step boundaries, persist state, and resume deterministically. Vercel also offers a managed hosted version called **Vercel Workflow** (beta) built on top of the WDK.

---

## Execution Model

The WDK uses two directives to mark durable code:

```typescript
// 'use workflow' — marks a durable orchestrator function
export async function aiContentWorkflow(topic: string) {
  "use workflow";

  const draft = await generateDraft(topic); // calls a step
  const summary = await summarizeDraft(draft); // calls a step
  return { draft, summary };
}

// 'use step' — marks a durable unit of work (equivalent to context.step())
async function generateDraft(topic: string) {
  "use step";
  return await aiGenerate({ prompt: `Write about ${topic}` });
}
```

Under the hood, each `'use workflow'` function compiles into a route that orchestrates execution via **Vercel Queues**. Each `'use step'` function compiles into an isolated API route. When a step executes, the workflow suspends without consuming compute. When the step completes, the workflow resumes from exactly where it stopped via deterministic replay.

The WDK also supports `sleep()` (pause without compute) and `defineHook()` (wait for external events / human-in-the-loop) — equivalent to our `context.wait()` and `context.waitForCallback()`.

---

## Observability: Built-in, Platform-Managed

Vercel Workflow's observability story is similar to Cloudflare's two-layer model:

**Layer 1 — Vercel platform tracing (automatic):**
Vercel has a built-in OTel tracing system (`@vercel/otel`) that automatically instruments Vercel Functions — capturing invocation spans, outbound HTTP calls, and platform operations. This is configured at the platform level, not in user code.

**Layer 2 — Workflow-specific observability (built-in, dashboard-only):**
Every step, input, output, sleep, and error inside a workflow is recorded automatically in Vercel's managed persistence layer. This is viewable in the Vercel dashboard under Observability → Workflows. It is **not OTel** — it is a proprietary event log similar to Cloudflare's `workflowsAdaptiveGroups`.

From the docs:

> _"Every step, input, output, sleep, and error inside a workflow is recorded automatically. You can track runs in real time, trace failures, and analyze performance without writing extra code."_

---

## OTel Support: What Exists and What Doesn't

### What exists

**`@vercel/otel`** — a Vercel-maintained package that wraps the OTel SDK for easy setup on Vercel Functions:

```typescript
import { registerOTel } from "@vercel/otel";

export function register() {
  registerOTel({ serviceName: "my-workflow-app" });
}
```

This sets up a `TracerProvider` and exports spans to Vercel's observability backend or any OTLP-compatible destination. It instruments standard Vercel Function invocations automatically.

**Vercel AI SDK OTel** — the Vercel AI SDK (`ai` package) has built-in OTel telemetry for LLM calls (`generateText`, `streamText`, etc.), producing spans for model invocations, tool calls, and token usage. This is separate from the WDK.

### What doesn't exist (as of writing)

**No OTel spans for WDK workflow steps.** The WDK's `'use step'` directive does not produce OTel spans. Step executions appear in the Vercel dashboard's workflow event log but are not exported as OTel spans to external backends.

This is the same gap as Cloudflare Workflows — the platform has rich internal observability for workflow steps, but it is not surfaced as OTel.

---

## The Replay Problem

The WDK uses the same replay model as all other durable execution platforms. The workflow function re-executes from the beginning on every invocation, with completed steps returning cached results. Any OTel spans created in the workflow function body would be duplicated on every replay.

The WDK does not expose an `isReplaying` flag in its public API (unlike Temporal's `workflow.IsReplaying()` or Azure's `context.IsReplaying`). This means users who add custom OTel spans inside workflow functions have no built-in mechanism to suppress them during replay — they would need to track replay state themselves.

Steps (`'use step'`) execute exactly once per attempt and do not replay, so custom OTel spans inside step functions work correctly without any replay guard.

---

## Container Operations

The WDK has no explicit `parallel`, `map`, or `runInChildContext` primitives. It uses standard JavaScript patterns instead.

### Parallel Execution — `Promise.all()`

```typescript
export async function fetchUserData(userId: string) {
  "use workflow";

  // Standard Promise.all — no special parallel primitive
  const [user, orders, preferences] = await Promise.all([
    fetchUser(userId),
    fetchOrders(userId),
    fetchPreferences(userId),
  ]);

  return { user, orders, preferences };
}
```

No container span is created. Each step is an independent execution. The parallel grouping is visible in the WDK's event log (CLI/Web UI) but not in OTel.

### Workflow Composition — Two Patterns

**Direct await (equivalent to `runInChildContext`):** The child workflow's steps execute inline within the parent's context. The child's steps appear in the parent's event log as if called directly.

```typescript
export async function onboardUser(userId: string) {
  "use workflow";

  await createAccount(userId);
  await sendNotifications(userId); // child workflow — steps flattened into parent
  await setupPreferences(userId);
}
```

**Background execution via step (equivalent to a fire-and-forget child):** A step calls `start()` to launch a child workflow independently. The child gets its own event log and `runId`.

```typescript
async function triggerReportGeneration(reportId: string) {
  "use step";
  const run = await start(generateReport, [reportId]);
  return run.runId;
}
```

Neither pattern produces OTel spans. The WDK's observability for all of these is through the proprietary event log, not OTel.

**The key point:** The WDK avoids the ancestor span problem for all container-like operations by simply not having OTel spans for any of them. There are no container spans to leave open, no ancestor spans to worry about at termination points.

---

## Comparison with Other Platforms

| Aspect                        | Vercel WDK              | Temporal        | Cloudflare         | Restate        | Azure Durable           |
| ----------------------------- | ----------------------- | --------------- | ------------------ | -------------- | ----------------------- |
| Built-in OTel for steps       | ❌                      | ✅ Interceptors | ❌                 | ✅ Server-side | ✅ Extension            |
| Platform-level auto tracing   | ✅ `@vercel/otel`       | ❌              | ✅ Workers runtime | N/A            | ✅ Azure Functions host |
| Workflow event log (non-OTel) | ✅ Dashboard            | ❌              | ✅ GraphQL         | ✅ UI          | ✅ App Insights         |
| `isReplaying` guard           | ❌ Not exposed          | ✅              | N/A                | N/A            | ✅                      |
| Container spans               | ❌ No container ops     | ❌              | ❌                 | ❌             | ❌                      |
| Ancestor span problem         | Avoided (no step spans) | ⚠️ Split traces | Avoided            | ✅ Solved      | ⚠️ Phase-based          |

---

## Key Takeaways for the AWS Durable Execution SDK

| Vercel WDK                               | AWS Durable Execution SDK                                            |
| ---------------------------------------- | -------------------------------------------------------------------- |
| No OTel spans for steps by default       | Same — plugin model fills this role                                  |
| Platform auto-tracing via `@vercel/otel` | Lambda X-Ray / OTel Lambda layer                                     |
| No `isReplaying` exposed to users        | SDK handles via `onOperationStart` not firing for replayed ops       |
| No container operations                  | Our SDK has `parallel`/`map`/`runInChildContext` — unique to our SDK |
| Workflow event log in dashboard          | Our plugin's `onOperationStart/End` hooks serve this purpose         |

The WDK's approach is the simplest of all platforms surveyed: no OTel spans for workflow steps at all, rely on the platform's built-in event log for workflow-level observability, and let the platform's auto-instrumentation handle invocation-level tracing. This completely avoids the ancestor span problem by not having step spans — the same as Cloudflare's approach.

---

## References

- [Vercel Workflow Documentation](https://vercel.com/docs/workflow)
- [Workflow Development Kit (WDK)](https://useworkflow.dev)
- [Vercel Workflow GitHub Repository](https://github.com/vercel/workflow)
- [`@vercel/otel` on npm](https://www.npmjs.com/package/@vercel/otel)
- [Vercel AI SDK Observability with OTel](https://signoz.io/docs/vercel-ai-sdk-observability/)
