# Execution Summary Plugin (CloudWatch Logs)

## Overview

The Execution Summary plugin writes a structured JSON record to CloudWatch Logs at the end of each durable execution. This record captures the execution's input, output, status, duration, and operation breakdown — enabling operators to query and filter executions using CloudWatch Logs Insights.

This plugin implements `DurableInstrumentationPlugin` and requires no OTel dependency.

---

## The Problem It Solves

The durable execution service provides APIs to query execution status and history for a known execution ARN. However, there is no built-in way to answer questions like:

- Show me all executions that started between 2 and 4 days ago where the result had `ClaimStatus: approved`
- Show me all executions that failed in the last 24 hours
- Show me all executions that took longer than 10 minutes
- Show me all executions where the `process-claim` step was retried more than twice

By writing a structured summary to CloudWatch Logs, operators can answer these questions using CloudWatch Logs Insights queries.

---

## What Gets Logged

```typescript
interface ExecutionSummaryRecord {
  // Fixed fields always present
  type: "DURABLE_EXECUTION_SUMMARY";
  executionArn: string;
  status: "SUCCEEDED" | "FAILED";
  startTime: string; // ISO 8601
  endTime: string; // ISO 8601
  durationMs: number;
  totalOperations: number;
  totalAttempts: number;
  failedOperations: number;
  retriedOperations: number;
  operationsByType: Record<string, number>;

  // Configurable — included based on plugin config
  input?: unknown;
  result?: unknown;
  error?: string;
}
```

---

## Plugin Design

```typescript
interface ExecutionSummaryPluginConfig {
  /** Include the execution input in the summary (default: false) */
  includeInput?: boolean;
  /** Include the execution result in the summary (default: false) */
  includeResult?: boolean;
  /** Include the error message when execution fails (default: true) */
  includeError?: boolean;
  /**
   * Transform the input before logging — use to redact PII or sensitive fields.
   * Only called when includeInput is true.
   */
  transformInput?: (input: unknown) => unknown;
  /**
   * Transform the result before logging — use to redact PII or sensitive fields.
   * Only called when includeResult is true.
   */
  transformResult?: (result: unknown) => unknown;
  /**
   * Only log summaries that match this condition.
   * Default: log all executions.
   */
  filter?: (info: ExecutionEndInfo) => boolean;
}
```

---

## Example Usage

```typescript
import { withDurableExecution } from "@aws/durable-execution-sdk-js";
import { ExecutionSummaryPlugin } from "@aws/durable-execution-sdk-js-cloudwatch";

export const handler = withDurableExecution(myHandler, {
  plugins: [
    new ExecutionSummaryPlugin({
      includeInput: true,
      includeResult: true,
      includeError: true,
      // Redact sensitive fields before logging
      transformInput: (input: any) => ({
        ...input,
        ssn: undefined,
        creditCardNumber: undefined,
      }),
      // Only log failed executions or executions that took over 1 minute
      filter: (info) =>
        info.status === "FAILED" || info.getSummary().durationMs > 60_000,
    }),
  ],
});
```

---

## Example CloudWatch Logs Insights Queries

**Executions started between 2 and 4 days ago with a specific result field:**

```
fields @timestamp, executionArn, status, durationMs, result.ClaimStatus
| filter type = "DURABLE_EXECUTION_SUMMARY"
| filter @timestamp between ago(4d) and ago(2d)
| filter result.ClaimStatus = "approved"
| sort @timestamp desc
```

**Failed executions in the last 24 hours:**

```
fields @timestamp, executionArn, error, durationMs
| filter type = "DURABLE_EXECUTION_SUMMARY"
| filter status = "FAILED"
| filter @timestamp > ago(24h)
| sort @timestamp desc
```

**Executions with high retry counts:**

```
fields @timestamp, executionArn, retriedOperations, totalAttempts
| filter type = "DURABLE_EXECUTION_SUMMARY"
| filter retriedOperations > 2
| sort retriedOperations desc
```

**Average execution duration by day:**

```
filter type = "DURABLE_EXECUTION_SUMMARY"
| stats avg(durationMs) as avgDuration by bin(1d)
```

---

## Implementation Sketch

```typescript
export class ExecutionSummaryPlugin implements DurableInstrumentationPlugin {
  constructor(private readonly config: ExecutionSummaryPluginConfig = {}) {}

  onExecutionEnd(info: ExecutionEndInfo) {
    if (this.config.filter && !this.config.filter(info)) return;

    const summary = info.getSummary();

    const record: ExecutionSummaryRecord = {
      type: "DURABLE_EXECUTION_SUMMARY",
      executionArn: info.executionArn,
      status: info.status,
      startTime: new Date(Date.now() - summary.durationMs).toISOString(),
      endTime: new Date().toISOString(),
      durationMs: summary.durationMs,
      totalOperations: summary.totalOperations,
      totalAttempts: summary.totalAttempts,
      failedOperations: summary.failedOperations,
      retriedOperations: summary.retriedOperations,
      operationsByType: summary.operationsByType,
    };

    if (this.config.includeInput) {
      record.input = this.config.transformInput
        ? this.config.transformInput(info.executionInput)
        : info.executionInput;
    }

    if (this.config.includeResult && info.executionResult !== undefined) {
      record.result = this.config.transformResult
        ? this.config.transformResult(info.executionResult)
        : info.executionResult;
    }

    if (this.config.includeError !== false && info.executionError) {
      record.error = info.executionError.message;
    }

    // Write to stdout — Lambda runtime forwards to CloudWatch Logs
    console.log(JSON.stringify(record));
  }
}
```

---

## Design Notes

**stdout is sufficient:** Lambda automatically forwards `console.log` output to CloudWatch Logs. No CloudWatch SDK calls are needed — the plugin just writes JSON to stdout. This means zero IAM requirements and zero cold start overhead.

**`type` field for filtering:** The `type: 'DURABLE_EXECUTION_SUMMARY'` field makes it easy to filter summary records from regular application logs in Logs Insights queries.

**PII and sensitive data:** `includeInput` and `includeResult` are `false` by default. When enabled, always use `transformInput`/`transformResult` to redact sensitive fields before logging.

**`startTime` accuracy:** `getSummary().durationMs` is derived from `Operation.StartTimestamp` and `EndTimestamp` in the checkpoint — it reflects actual wall-clock execution time, not Lambda invocation time.

**`onExecutionEnd` is called once:** Unlike `onInvocationStart/End` which fire on every Lambda invocation, `onExecutionEnd` fires exactly once when the execution reaches a terminal state (SUCCEEDED or FAILED). The summary record is written exactly once per execution.

---

## Package

Can be shipped in the same package as the CloudWatch Metrics plugin: `@aws/durable-execution-sdk-js-cloudwatch`. Both plugins share the `@aws-sdk/client-cloudwatch` peer dependency (though the Summary plugin doesn't need it — it only uses `console.log`).
