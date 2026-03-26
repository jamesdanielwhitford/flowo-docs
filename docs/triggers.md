# Triggers

A trigger is a named event that starts a workflow. Triggers and workflows are always registered separately on the runner. They are linked by name.

## TriggerDefinition

```typescript
{
  name: string,
  description?: string,
  schema?: SchemaDefinition
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | The trigger name. Should match the key used in `registerTrigger()`. |
| `description` | `string` | No | Human-readable description of when this trigger fires. |
| `schema` | `SchemaDefinition` | No | If provided, the payload is validated against this schema before the workflow runs. |

## Registering a trigger

```typescript
runner.registerTrigger("invoice.created", {
  name: "invoice.created",
  description: "Fires when a new invoice is created in the billing system",
  schema: {
    required: ["invoiceId", "customerId", "amountCents"],
    properties: {
      invoiceId: { type: "string" },
      customerId: { type: "string" },
      amountCents: { type: "number" },
    },
  },
});
```

The first argument to `registerTrigger()` is the key used when calling `runner.fire()`. By convention, it should match the `name` field inside the trigger definition.

## Linking a trigger to a workflow

The connection between a trigger and a workflow is made through the `triggerName` field on the `Workflow` constructor.

```typescript
const workflow = new Workflow({
  name: "invoice-processing",
  triggerName: "invoice.created",   // <-- must match the registered trigger name
});
```

When `runner.fire("invoice.created", payload)` is called, the runner looks for a workflow whose `triggerName` is `"invoice.created"` and executes it.

There is no way to embed a trigger definition inside a workflow definition. The two are always separate registrations.

## Firing a trigger

```typescript
const result = await runner.fire("invoice.created", {
  invoiceId: "inv_001",
  customerId: "cust_42",
  amountCents: 4999,
});
```

If the trigger has a `schema` with `required` fields, the payload is validated before the workflow starts. Missing required fields throw `SchemaValidationError`.

## Trigger schema vs step schema

flowo has two levels of schema validation:

1. **Trigger schema** — validated by the runner when `fire()` is called, before any step runs. Defined on the `TriggerDefinition`.
2. **Step schema** — defined per step with `workflow.defineSchema()`. Required in order to call `workflow.addStep()`.

You can have both, one, or neither (though omitting step schemas is not possible — `addStep` requires them).

```typescript
// Trigger-level schema (validated at fire() time)
runner.registerTrigger("user.signup", {
  name: "user.signup",
  schema: { required: ["userId", "email"] },
});

// Step-level schema (required before addStep)
workflow.defineSchema("createAccount", {
  required: ["userId", "email"],
  properties: {
    userId: { type: "string" },
    email: { type: "string" },
  },
});
```

## Naming conventions

Trigger names are arbitrary strings. Common conventions:

- Dot-separated: `user.signup`, `order.placed`, `payment.failed`
- Hyphenated: `user-signup`, `order-placed`

Whatever convention you choose, trigger names must match exactly between `registerTrigger()`, `runner.fire()`, and `workflow.triggerName`.

## Error cases

| Situation | Error thrown |
|---|---|
| `runner.fire()` called with a name not in the trigger registry | `TriggerNotFoundError` |
| Trigger payload missing a required schema field | `SchemaValidationError` |
| No workflow has a `triggerName` matching the fired trigger | `WorkflowNotFoundError` |

See [Errors](errors.md) for details on handling these.
