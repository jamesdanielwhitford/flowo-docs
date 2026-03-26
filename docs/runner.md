# Runner

The `Runner` is the runtime that manages the trigger registry, the workflow registry, and workflow execution.

## Constructor

```typescript
new Runner(options?: RunnerOptions)
```

### RunnerOptions

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | `string` | No | `"default"` | A name for this runner instance, used in logs |
| `verbose` | `boolean` | No | `false` | If true, logs step execution details to stdout |

### Example

```typescript
import { Runner } from "flowo";

const runner = new Runner({ name: "main", verbose: true });
```

## runner.registerTrigger(name, triggerDef)

Registers a trigger definition. Triggers must be registered before calling `runner.start()`.

```typescript
runner.registerTrigger(name: string, triggerDef: TriggerDefinition): void
```

### Parameters

- `name` — the trigger name. This is the string used in `runner.fire()` and must match the `triggerName` on the workflow that should respond to it.
- `triggerDef` — a `TriggerDefinition` object (see [Triggers](triggers.md))

### Example

```typescript
runner.registerTrigger("order.placed", {
  name: "order.placed",
  description: "Fires when a new order is placed",
  schema: {
    required: ["orderId", "customerId"],
    properties: {
      orderId: { type: "string" },
      customerId: { type: "string" },
    },
  },
});
```

### Throws

- `TriggerNotFoundError` — thrown at `fire()` time if you fire a trigger name that was never registered

## runner.registerWorkflow(name, workflow)

Registers a workflow. The workflow's `triggerName` must match a registered trigger name.

```typescript
runner.registerWorkflow(name: string, workflow: Workflow): void
```

### Parameters

- `name` — a unique name for this registration. Does not need to match `workflow.name`, but using the same value is conventional.
- `workflow` — a `Workflow` instance

### Example

```typescript
runner.registerWorkflow("order-processing", orderWorkflow);
```

### Throws

- `WorkflowNotFoundError` — thrown at `fire()` time if the fired trigger has no matching workflow registered

## runner.start()

Starts the runner. Must be called before `runner.fire()`.

```typescript
await runner.start(): Promise<void>
```

### Example

```typescript
await runner.start();
```

### Throws

- This method does not throw. However, calling `runner.fire()` before `runner.start()` throws `RunnerNotStartedError`.

## runner.fire(triggerName, data)

Fires a trigger and executes the matching workflow. Returns a `RunResult` when the workflow completes.

```typescript
await runner.fire(triggerName: string, data: unknown): Promise<RunResult>
```

### Parameters

- `triggerName` — must match a trigger registered with `runner.registerTrigger()`
- `data` — the payload passed to the workflow. Validated against the trigger's schema if one is defined.

### RunResult

| Field | Type | Description |
|---|---|---|
| `runId` | `string` | Unique identifier for this run |
| `workflowName` | `string` | Name of the workflow that ran |
| `triggerName` | `string` | Name of the trigger that was fired |
| `status` | `"success" \| "failed" \| "partial"` | Outcome of the run |
| `stepsExecuted` | `number` | Number of steps that ran (including the failing step if any) |
| `failedStep` | `string \| undefined` | Name of the step that failed, if any |
| `error` | `string \| undefined` | Error message from the failing step, if any |
| `bag` | `Bag` | The bag state at the end of the run |
| `startedAt` | `Date` | When the run started |
| `completedAt` | `Date` | When the run ended |

### Status values

- `"success"` — all steps completed without error
- `"failed"` — the workflow failed before completing any steps, or the first step failed and no steps had yet succeeded
- `"partial"` — one or more steps succeeded before a step failed

### Example

```typescript
const result = await runner.fire("order.placed", {
  orderId: "ord_456",
  customerId: "cust_789",
});

if (result.status === "success") {
  console.log("Workflow completed:", result.bag);
} else {
  console.error(`Failed at step: ${result.failedStep}`);
  console.error(`Error: ${result.error}`);
  console.log("Bag state at failure:", result.bag);
}
```

### Throws

- `RunnerNotStartedError` — if `runner.start()` has not been called
- `TriggerNotFoundError` — if `triggerName` was not registered
- `WorkflowNotFoundError` — if no workflow has `triggerName` matching the fired trigger
- `SchemaValidationError` — if the trigger has a schema and `data` is missing required fields

Note: `StepExecutionError` is not thrown by `fire()`. If a step fails after all retries, the run ends with `status: "failed"` or `"partial"` and the error is recorded in `result.error`. `fire()` still resolves normally.

## runner.stop()

Stops the runner gracefully. Call this when shutting down.

```typescript
await runner.stop(): Promise<void>
```

### Example

```typescript
process.on("SIGTERM", async () => {
  await runner.stop();
  process.exit(0);
});
```

## Full lifecycle example

```typescript
import { Workflow, Runner } from "flowo";

// Build workflows
const workflow = new Workflow({
  name: "notify-user",
  triggerName: "payment.failed",
});

workflow.defineSchema("sendAlert", {
  required: ["userId", "reason"],
});

workflow.addStep("sendAlert", async (input, bag, ctx) => {
  const { userId, reason } = input as { userId: string; reason: string };
  await notifications.send(userId, `Payment failed: ${reason}`);
  bag.notified = true;
});

// Set up runner
const runner = new Runner({ name: "payments-runner", verbose: false });

runner.registerTrigger("payment.failed", {
  name: "payment.failed",
  schema: { required: ["userId", "reason"] },
});

runner.registerWorkflow("notify-user", workflow);

await runner.start();

// Fire from your application code
const result = await runner.fire("payment.failed", {
  userId: "usr_001",
  reason: "Insufficient funds",
});

console.log(result.status);     // "success"
console.log(result.bag);        // { notified: true }

await runner.stop();
```
