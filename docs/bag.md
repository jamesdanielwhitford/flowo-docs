# The bag

The bag is the mechanism for passing state between steps in a workflow run.

## What the bag is

The bag is a plain mutable JavaScript object (`{}`) that is created at the start of each workflow run and passed to every step handler. Steps can read from it and write to it freely. Its final state is returned in the `RunResult` when the run completes.

Each run gets its own bag. The bag is not shared between runs.

## Why the bag exists

Step handler return values are discarded by flowo. This is intentional: it makes the data flow explicit and avoids ambiguity about what gets passed to the next step.

The bag is the only supported way to pass data from one step to the next.

```typescript
// Correct: write to bag to pass data forward
workflow.addStep("fetchUser", async (input, bag, ctx) => {
  const user = await db.getUser((input as any).userId);
  bag.user = user;
  // return value is ignored
});

workflow.addStep("sendEmail", async (input, bag, ctx) => {
  const user = bag.user;  // read what the previous step wrote
  await mailer.send(user.email, "Hello!");
});
```

```typescript
// Wrong: returning a value does nothing
workflow.addStep("fetchUser", async (input, bag, ctx) => {
  const user = await db.getUser((input as any).userId);
  return user;  // this is silently discarded
});

workflow.addStep("sendEmail", async (input, bag, ctx) => {
  // bag.user is undefined — the return value from fetchUser was ignored
  const user = bag.user;
});
```

## The bag type

The `Bag` type is defined as:

```typescript
type Bag = Record<string, unknown>;
```

It is a plain object with string keys and values of any type. You are responsible for typing the values when you read them:

```typescript
const email = bag.email as string;
const count = bag.retryCount as number;
const user = bag.user as { id: string; email: string };
```

## The bag and input

Every step also receives `input`, which is the original trigger payload. `input` is the same value for all steps in a run — it does not change.

Use `input` for data that came in with the trigger. Use `bag` for data that was computed or fetched during earlier steps.

```typescript
workflow.addStep("processOrder", async (input, bag, ctx) => {
  const data = input as { orderId: string };  // from the trigger payload
  const order = await db.getOrder(data.orderId);
  bag.order = order;  // fetched data goes in the bag
});

workflow.addStep("chargeCustomer", async (input, bag, ctx) => {
  const data = input as { orderId: string };  // same trigger payload
  const order = bag.order as Order;           // fetched by previous step
  await payments.charge(order.customerId, order.totalCents);
});
```

## Reading from the bag before writing

If a step reads a bag value that a previous step has not written, the value is `undefined`. flowo does not validate bag reads at runtime.

```typescript
workflow.addStep("stepB", async (input, bag, ctx) => {
  console.log(bag.someValue);  // undefined if stepA never wrote it
});
```

This is a common source of bugs. Make sure steps are added in the right order and that earlier steps write the values later steps depend on.

## The bag in RunResult

After `runner.fire()` resolves, the `RunResult.bag` contains the final bag state:

```typescript
const result = await runner.fire("user.signup", {
  userId: "usr_123",
  email: "alice@example.com",
});

console.log(result.bag);
// {
//   userId: "usr_123",
//   email: "alice@example.com",
//   welcomeEmailSentAt: "2024-01-15T10:30:00.000Z"
// }
```

This is useful for:
- Logging what the workflow did
- Returning computed values to the caller
- Debugging failed runs (the bag holds whatever state was written before the failure)

## The bag on failed runs

If a workflow run has `status: "failed"` or `"partial"`, `result.bag` still contains everything that was written before the failure. This lets you inspect partial state for debugging.

```typescript
const result = await runner.fire("checkout", { cartId: "cart_01" });

if (result.status !== "success") {
  console.log("Failed at step:", result.failedStep);
  console.log("Bag state at failure:", result.bag);
}
```

## Common mistakes

### Mistake 1: relying on return values

```typescript
// Wrong
workflow.addStep("getUser", async (input, bag, ctx) => {
  return await db.getUser(input.userId);  // return value is discarded
});

workflow.addStep("notify", async (input, bag, ctx) => {
  // bag.user is undefined
});
```

```typescript
// Correct
workflow.addStep("getUser", async (input, bag, ctx) => {
  bag.user = await db.getUser((input as any).userId);
});

workflow.addStep("notify", async (input, bag, ctx) => {
  const user = bag.user as User;
  await notify(user);
});
```

### Mistake 2: mutating input instead of bag

`input` is the trigger payload. Writing to it does not make the value available to other steps via `bag`.

```typescript
// Wrong — writing to input has no effect on bag
workflow.addStep("stepA", async (input, bag, ctx) => {
  (input as any).computed = "some value";
});

workflow.addStep("stepB", async (input, bag, ctx) => {
  console.log(bag.computed);  // undefined
});
```

```typescript
// Correct
workflow.addStep("stepA", async (input, bag, ctx) => {
  bag.computed = "some value";
});

workflow.addStep("stepB", async (input, bag, ctx) => {
  console.log(bag.computed);  // "some value"
});
```

### Mistake 3: expecting a fresh bag each step

The bag is shared and accumulates state across all steps. It is not reset between steps.

```typescript
workflow.addStep("stepA", async (input, bag, ctx) => {
  bag.x = 1;
});

workflow.addStep("stepB", async (input, bag, ctx) => {
  console.log(bag.x);  // 1 — still there from stepA
});
```

### Mistake 4: sharing bag state across runs

Each call to `runner.fire()` creates a new bag. Bag state does not carry over between runs.

```typescript
const result1 = await runner.fire("event.name", { id: "1" });
// result1.bag = { computed: "value-from-run-1" }

const result2 = await runner.fire("event.name", { id: "2" });
// result2.bag starts fresh — does not contain result1.bag values
```
