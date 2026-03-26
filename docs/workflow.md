# Workflow

The `Workflow` class holds an ordered sequence of steps and configuration options. It is inert until registered on a `Runner`.

## Constructor

```typescript
new Workflow(options: WorkflowOptions)
```

### WorkflowOptions

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | `string` | Yes | — | Unique name for this workflow |
| `triggerName` | `string` | Yes | — | Name of the trigger that starts this workflow |
| `retries` | `number` | No | `0` | Number of retry attempts per failing step |
| `retryDelayMs` | `number` | No | `1000` | Milliseconds to wait between retry attempts |

### Example

```typescript
import { Workflow } from "flowo";

const workflow = new Workflow({
  name: "order-processing",
  triggerName: "order.placed",
  retries: 3,
  retryDelayMs: 2000,
});
```

### Important: retries apply to all steps

`retries` and `retryDelayMs` are workflow-level settings. There is no way to set different retry behaviour for individual steps. All steps in the workflow use the same retry configuration.

## workflow.defineSchema(stepName, schema)

Defines the expected input schema for a step. Must be called before `addStep` for the same `stepName`.

```typescript
workflow.defineSchema(stepName: string, schema: SchemaDefinition): void
```

### Parameters

- `stepName` — the name of the step this schema applies to. Must match the name used in `addStep`.
- `schema` — a schema definition object (see [Schemas](schemas.md))

### Example

```typescript
workflow.defineSchema("processOrder", {
  required: ["orderId", "customerId"],
  properties: {
    orderId: { type: "string", description: "The unique order identifier" },
    customerId: { type: "string", description: "The customer placing the order" },
    amount: { type: "number", description: "Order total in cents" },
  },
});
```

### Throws

- `SchemaNotDefinedError` is thrown by `addStep` if `defineSchema` was not called first for the same step name. The error is not thrown by `defineSchema` itself.

### Calling order

The pattern is always `defineSchema` then `addStep`, for each step in sequence:

```typescript
// Correct
workflow.defineSchema("stepA", { ... });
workflow.addStep("stepA", handlerA);

workflow.defineSchema("stepB", { ... });
workflow.addStep("stepB", handlerB);
```

```typescript
// Wrong — throws SchemaNotDefinedError when addStep is called
workflow.addStep("stepA", handlerA);
```

## workflow.addStep(stepName, handler)

Adds a step to the workflow. Steps execute in the order they are added.

```typescript
workflow.addStep(stepName: string, handler: StepHandler): void
```

### Parameters

- `stepName` — must match a step name for which `defineSchema` was already called
- `handler` — an async function with the signature `(input, bag, ctx) => Promise<void>`

### Handler arguments

| Argument | Type | Description |
|---|---|---|
| `input` | `unknown` | The original trigger payload. Same value for every step in the run. |
| `bag` | `Bag` | Mutable shared object. Write here to pass data to subsequent steps. |
| `ctx` | `StepContext` | Metadata about the current execution. |

### StepContext fields

| Field | Type | Description |
|---|---|---|
| `workflowName` | `string` | Name of the running workflow |
| `stepName` | `string` | Name of the current step |
| `stepIndex` | `number` | Zero-based index of the current step |
| `totalSteps` | `number` | Total number of steps in the workflow |
| `triggeredAt` | `Date` | When the trigger was fired |
| `runId` | `string` | Unique ID for this run |

### Return value

The return value of a step handler is always ignored. To pass data to subsequent steps, write to `bag`.

### Example

```typescript
workflow.addStep("processOrder", async (input, bag, ctx) => {
  const data = input as { orderId: string; customerId: string };

  console.log(`Step ${ctx.stepIndex + 1} of ${ctx.totalSteps}: ${ctx.stepName}`);

  const order = await db.getOrder(data.orderId);
  bag.order = order;

  // Return value is ignored — bag is the only way to pass state forward
});
```

### Throws

- `SchemaNotDefinedError` — if `defineSchema` was not called for `stepName` before calling `addStep`

## workflow.defineSchema + addStep: the required pattern

This is the most common mistake when using flowo. The full pattern for a multi-step workflow:

```typescript
const workflow = new Workflow({
  name: "checkout",
  triggerName: "cart.checkout",
});

// Step 1
workflow.defineSchema("validateCart", {
  required: ["cartId", "userId"],
});
workflow.addStep("validateCart", async (input, bag, ctx) => {
  bag.cartId = (input as any).cartId;
});

// Step 2
workflow.defineSchema("chargePayment", {
  required: ["cartId"],
});
workflow.addStep("chargePayment", async (input, bag, ctx) => {
  const result = await payments.charge(bag.cartId);
  bag.chargeId = result.id;
});

// Step 3
workflow.defineSchema("sendConfirmation", {
  required: ["cartId"],
});
workflow.addStep("sendConfirmation", async (input, bag, ctx) => {
  await email.send((input as any).userId, `Charged: ${bag.chargeId}`);
});
```

## Full RunResult

`runner.fire()` returns a `RunResult` when the workflow finishes:

```typescript
{
  runId: string,
  workflowName: string,
  triggerName: string,
  status: "success" | "failed" | "partial",
  stepsExecuted: number,
  failedStep?: string,
  error?: string,
  bag: Bag,
  startedAt: Date,
  completedAt: Date
}
```

See [Runner](runner.md) for full documentation of `RunResult`.
