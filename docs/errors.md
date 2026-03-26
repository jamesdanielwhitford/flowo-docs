# Errors

flowo defines six error classes. Each represents a distinct failure mode. All are exported from the `flowo` package.

## Error classes

### SchemaNotDefinedError

**Thrown by:** `workflow.addStep()`

**When:** `addStep` is called for a step name that has no prior `defineSchema` call.

This is the most common setup mistake. flowo requires you to call `defineSchema` for a step before calling `addStep` for the same step name. The order is enforced strictly.

```typescript
// Wrong — throws SchemaNotDefinedError
workflow.addStep("sendEmail", async (input, bag, ctx) => {
  // ...
});
```

```typescript
// Correct
workflow.defineSchema("sendEmail", {
  required: ["email"],
  properties: {
    email: { type: "string" },
  },
});

workflow.addStep("sendEmail", async (input, bag, ctx) => {
  // ...
});
```

The error message will include the step name that was missing a schema.

---

### RunnerNotStartedError

**Thrown by:** `runner.fire()`

**When:** `runner.fire()` is called before `runner.start()` has been called.

The runner must be started before it can accept trigger events. This is a lifecycle ordering requirement.

```typescript
// Wrong — throws RunnerNotStartedError
const result = await runner.fire("user.signup", { userId: "u1" });
```

```typescript
// Correct
await runner.start();
const result = await runner.fire("user.signup", { userId: "u1" });
```

If you are calling `fire()` in multiple places in your codebase, make sure `start()` is called once at application startup before any fires happen.

---

### TriggerNotFoundError

**Thrown by:** `runner.fire()`

**When:** The trigger name passed to `fire()` was not registered with `runner.registerTrigger()`.

```typescript
// Triggers registered: "order.placed", "order.cancelled"
await runner.fire("payment.failed", { ... });
// Throws TriggerNotFoundError: trigger "payment.failed" is not registered
```

Check that:
- The trigger name in `registerTrigger()` exactly matches what you pass to `fire()`
- `registerTrigger()` was called before `start()`

---

### WorkflowNotFoundError

**Thrown by:** `runner.fire()`

**When:** A matching trigger was found but no registered workflow has a `triggerName` matching the fired trigger.

This typically happens when you register a trigger but forget to register the workflow that should handle it, or when there is a mismatch between the trigger name and the workflow's `triggerName`.

```typescript
runner.registerTrigger("order.placed", { name: "order.placed" });
// Missing: runner.registerWorkflow("order-processing", workflow)
// where workflow.triggerName === "order.placed"

await runner.fire("order.placed", { ... });
// Throws WorkflowNotFoundError: no workflow found for trigger "order.placed"
```

Check that:
- `runner.registerWorkflow()` was called with a workflow whose `triggerName` matches the trigger name
- The `triggerName` on the `Workflow` constructor is spelled exactly the same as the registered trigger name

---

### SchemaValidationError

**Thrown by:** `runner.fire()`

**When:** The trigger has a schema with `required` fields and the payload passed to `fire()` is missing one or more of those fields.

```typescript
runner.registerTrigger("user.signup", {
  name: "user.signup",
  schema: { required: ["userId", "email"] },
});

await runner.fire("user.signup", { email: "alice@example.com" });
// Throws SchemaValidationError: missing required field: userId
```

This error is thrown before any step runs. No bag is created and no steps execute.

To handle it:

```typescript
try {
  await runner.fire("user.signup", payload);
} catch (err) {
  if (err instanceof SchemaValidationError) {
    console.error("Payload validation failed:", err.message);
    // Log, return error response, etc.
  }
}
```

---

### StepExecutionError

**Not thrown by `runner.fire()`** — this error is caught internally.

**When:** A step handler throws an exception after all retry attempts are exhausted.

`StepExecutionError` is not propagated out of `runner.fire()`. Instead, `fire()` resolves normally with a `RunResult` where:
- `status` is `"failed"` or `"partial"`
- `failedStep` contains the name of the step that failed
- `error` contains the error message

```typescript
const result = await runner.fire("order.placed", { orderId: "ord_01" });

if (result.status !== "success") {
  console.log(`Step failed: ${result.failedStep}`);
  console.log(`Error: ${result.error}`);
}
```

If you need to distinguish a step failure from a configuration error (such as `TriggerNotFoundError`), check `result.status` rather than catching exceptions from `fire()`.

---

## Handling errors in practice

### Wrapping fire() to handle all error cases

```typescript
import {
  RunnerNotStartedError,
  TriggerNotFoundError,
  WorkflowNotFoundError,
  SchemaValidationError,
} from "flowo";

async function safeFire(triggerName: string, payload: unknown) {
  try {
    const result = await runner.fire(triggerName, payload);

    if (result.status === "success") {
      console.log("Workflow completed:", result.bag);
    } else {
      // Step-level failure — fire() still resolved
      console.error(`Workflow ${result.status} at step: ${result.failedStep}`);
      console.error(`Error: ${result.error}`);
    }

    return result;
  } catch (err) {
    if (err instanceof RunnerNotStartedError) {
      console.error("Runner has not been started. Call runner.start() first.");
    } else if (err instanceof TriggerNotFoundError) {
      console.error(`Trigger "${triggerName}" is not registered.`);
    } else if (err instanceof WorkflowNotFoundError) {
      console.error(`No workflow is registered for trigger "${triggerName}".`);
    } else if (err instanceof SchemaValidationError) {
      console.error("Payload validation failed:", err.message);
    } else {
      throw err;  // Re-throw unexpected errors
    }
  }
}
```

### Setup errors vs runtime errors

| Error | When it occurs | How to fix |
|---|---|---|
| `SchemaNotDefinedError` | At `addStep()` call time | Call `defineSchema()` before `addStep()` |
| `RunnerNotStartedError` | At `fire()` call time | Call `runner.start()` before `fire()` |
| `TriggerNotFoundError` | At `fire()` call time | Register the trigger with `registerTrigger()` |
| `WorkflowNotFoundError` | At `fire()` call time | Register a workflow with a matching `triggerName` |
| `SchemaValidationError` | At `fire()` call time | Ensure the payload includes all required fields |
| `StepExecutionError` | During step execution | Inspect `result.failedStep` and `result.error` in RunResult |

`SchemaNotDefinedError` is a setup-time error — it happens when you are building the workflow, not when it runs. You will see it during development and it should never appear in production if your setup code is correct.

The other five errors can occur at runtime. `SchemaValidationError` and `StepExecutionError` are the ones most likely to occur in a correctly configured application.

## Importing error classes

```typescript
import {
  SchemaNotDefinedError,
  RunnerNotStartedError,
  TriggerNotFoundError,
  WorkflowNotFoundError,
  SchemaValidationError,
  StepExecutionError,
} from "flowo";
```
