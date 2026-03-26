# Schemas

Schemas in flowo describe the shape of expected input data. They are used in two places:

1. **Step schemas** — defined with `workflow.defineSchema()`, required before calling `workflow.addStep()`
2. **Trigger schemas** — defined on a `TriggerDefinition`, used to validate the payload at `runner.fire()` time

## SchemaDefinition format

```typescript
{
  required?: string[],
  properties?: {
    [fieldName: string]: {
      type?: string,
      description?: string
    }
  }
}
```

| Field | Type | Description |
|---|---|---|
| `required` | `string[]` | List of field names that must be present in the input |
| `properties` | `object` | Describes individual fields. Each key is a field name. |
| `properties[field].type` | `string` | Expected type. Common values: `"string"`, `"number"`, `"boolean"`, `"object"`, `"array"` |
| `properties[field].description` | `string` | Human-readable description of the field. Used in docs and error messages. |

### Example

```typescript
{
  required: ["userId", "email", "planId"],
  properties: {
    userId: { type: "string", description: "The unique user identifier" },
    email: { type: "string", description: "The user's email address" },
    planId: { type: "string", description: "The subscription plan identifier" },
    referralCode: { type: "string", description: "Optional referral code" },
  },
}
```

Note that `referralCode` appears in `properties` but not in `required`, making it optional.

## Step schemas

Every step must have a schema defined before it is added to the workflow. This is enforced at `addStep()` call time, not at run time.

```typescript
workflow.defineSchema("createSubscription", {
  required: ["userId", "planId"],
  properties: {
    userId: { type: "string" },
    planId: { type: "string" },
  },
});

workflow.addStep("createSubscription", async (input, bag, ctx) => {
  // ...
});
```

If `addStep` is called without a prior `defineSchema` for the same step name, `SchemaNotDefinedError` is thrown.

### Step schema vs runtime validation

Step schemas are required structurally — you cannot add a step without one. However, step schemas do not automatically validate the `input` argument at runtime. Their primary purpose is to enforce the documentation-first pattern: you must declare what a step expects before you implement it.

Runtime validation at the trigger level is handled separately by the trigger schema.

## Trigger schemas

Trigger schemas are optional. When defined, they cause `runner.fire()` to validate the incoming payload before the workflow starts.

```typescript
runner.registerTrigger("subscription.created", {
  name: "subscription.created",
  schema: {
    required: ["userId", "planId"],
    properties: {
      userId: { type: "string" },
      planId: { type: "string" },
    },
  },
});
```

If `runner.fire("subscription.created", { planId: "pro" })` is called without `userId`, it throws `SchemaValidationError` before any step runs.

```typescript
// Throws SchemaValidationError: missing required field "userId"
await runner.fire("subscription.created", {
  planId: "pro",
});
```

## Minimal schemas

You can define a schema with only `required` and no `properties`:

```typescript
workflow.defineSchema("notifyUser", {
  required: ["userId"],
});
```

This is valid. The schema documents which fields are required without specifying types.

## Empty schemas

A schema with neither `required` nor `properties` is valid but effectively documents that the step accepts any input:

```typescript
workflow.defineSchema("logEvent", {});
```

This is still required before calling `addStep`. You cannot skip `defineSchema` even if the schema is empty.

## SchemaValidationError

When trigger schema validation fails, `runner.fire()` throws `SchemaValidationError` with a message identifying the missing field.

```typescript
try {
  await runner.fire("user.signup", { email: "alice@example.com" });
  // Missing "userId"
} catch (err) {
  if (err instanceof SchemaValidationError) {
    console.error("Invalid payload:", err.message);
    // "Invalid payload: missing required field: userId"
  }
}
```

See [Errors](errors.md) for the full list of error classes.
