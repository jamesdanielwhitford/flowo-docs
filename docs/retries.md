# Retries

flowo supports automatic step retries when a step handler throws an exception. Retry configuration is set on the `Workflow` constructor and applies to all steps in the workflow.

## Configuration

```typescript
new Workflow({
  name: "my-workflow",
  triggerName: "my.trigger",
  retries: 3,          // number of retry attempts (default: 0)
  retryDelayMs: 2000,  // milliseconds between attempts (default: 1000)
})
```

| Option | Type | Default | Description |
|---|---|---|---|
| `retries` | `number` | `0` | How many times to retry a failing step. `0` means no retries — a failure ends the run immediately. |
| `retryDelayMs` | `number` | `1000` | Milliseconds to wait between the failed attempt and the next retry. |

## How retries work

When a step handler throws an exception:

1. flowo waits `retryDelayMs` milliseconds
2. It calls the step handler again with the same `input`, `bag`, and `ctx`
3. If the handler throws again, this repeats up to `retries` times
4. If all attempts fail, the run ends with `status: "failed"` or `"partial"` and no further steps run

The total number of attempts for a step is `retries + 1` (the initial attempt plus the retries).

```typescript
// retries: 3 means up to 4 total attempts
const workflow = new Workflow({
  name: "send-email",
  triggerName: "user.signup",
  retries: 3,
  retryDelayMs: 1000,
});
```

## Retries apply to all steps

There is no per-step retry configuration. The `retries` and `retryDelayMs` values on the workflow apply equally to every step.

```typescript
// Wrong assumption: you cannot do this
workflow.addStep("stepA", async (input, bag, ctx) => {
  // ...
}, { retries: 5 });  // Not a valid parameter
```

If you need different retry behaviour for different operations, consider splitting them into separate workflows.

## Retries and the bag

When a step is retried, the `bag` object passed to the retry is the same object that was passed to the failed attempt. Any writes the step made to `bag` before throwing are still present on retry.

This means step handlers should be written to be idempotent, or should account for the possibility that they may have partially written to the bag before failing.

```typescript
workflow.addStep("fetchAndStore", async (input, bag, ctx) => {
  // If this step is retried, bag.user may already be set from a previous attempt
  if (!bag.user) {
    bag.user = await db.getUser((input as any).userId);
  }
  // Continue with bag.user — safe to retry
  bag.processed = await processUser(bag.user);
});
```

## Retries and ctx

The `ctx.stepIndex` and other context fields do not change between retry attempts. There is no built-in way to detect from `ctx` whether the current call is a retry. If you need to track attempts, use the bag.

## What happens when all retries are exhausted

If a step fails after all retry attempts:

- The run stops. Subsequent steps do not run.
- `runner.fire()` resolves (it does not throw) with a `RunResult` where:
  - `status` is `"failed"` if no previous steps ran, or `"partial"` if some steps had already completed
  - `failedStep` is the name of the step that exhausted its retries
  - `error` is the error message from the last failed attempt
  - `bag` contains whatever was written before the final failure

```typescript
const result = await runner.fire("order.placed", { orderId: "ord_1" });

if (result.status !== "success") {
  console.log(`Status: ${result.status}`);
  console.log(`Failed step: ${result.failedStep}`);
  console.log(`Error: ${result.error}`);
  console.log(`Steps executed: ${result.stepsExecuted}`);
  console.log(`Bag at failure: ${JSON.stringify(result.bag)}`);
}
```

## Example: resilient workflow

```typescript
import { Workflow, Runner } from "flowo";

const workflow = new Workflow({
  name: "sync-inventory",
  triggerName: "inventory.update",
  retries: 5,
  retryDelayMs: 3000,
});

workflow.defineSchema("fetchExternalData", {
  required: ["productId"],
});

workflow.addStep("fetchExternalData", async (input, bag, ctx) => {
  // This step calls an external API that may be temporarily unavailable.
  // With retries: 5, it will attempt up to 6 times with 3-second delays.
  const data = await externalApi.getProduct((input as any).productId);
  bag.externalData = data;
});

workflow.defineSchema("updateDatabase", {
  required: ["productId"],
});

workflow.addStep("updateDatabase", async (input, bag, ctx) => {
  const data = bag.externalData as ExternalProductData;
  await db.updateProduct((input as any).productId, data);
  bag.updatedAt = new Date().toISOString();
});

const runner = new Runner({ name: "inventory-runner" });

runner.registerTrigger("inventory.update", {
  name: "inventory.update",
  schema: { required: ["productId"] },
});

runner.registerWorkflow("sync-inventory", workflow);

await runner.start();

const result = await runner.fire("inventory.update", { productId: "prod_42" });

if (result.status === "success") {
  console.log("Sync complete. Updated at:", result.bag.updatedAt);
} else {
  console.error(`Sync failed at: ${result.failedStep} — ${result.error}`);
}
```

## No retries (default)

By default, `retries` is `0`. A single exception in any step ends the run immediately with no retry.

```typescript
const workflow = new Workflow({
  name: "quick-task",
  triggerName: "task.run",
  // retries defaults to 0
});
```
