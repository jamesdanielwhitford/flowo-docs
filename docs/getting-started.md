# Getting started

This guide walks through installing flowo and building your first workflow from scratch.

## Prerequisites

- Node.js 18 or later
- TypeScript 4.9 or later (if using TypeScript)

## Install

```bash
npm install flowo
```

## Overview of the steps

Building a working workflow involves four things:

1. Create a `Workflow` and define its steps (each step needs a schema defined before it is added)
2. Create a `Runner`
3. Register the trigger and the workflow on the runner
4. Call `runner.start()`, then `runner.fire()`

Each of these is covered below.

## Step 1: Create a workflow

A `Workflow` holds the step definitions and links to a trigger by name.

```typescript
import { Workflow } from "flowo";

const workflow = new Workflow({
  name: "user-onboarding",
  triggerName: "user.signup",
});
```

The `triggerName` is what connects this workflow to a trigger registered on the runner. The strings must match exactly.

## Step 2: Define schemas and add steps

Every step must have a schema defined before the step handler is added. Calling `addStep` before `defineSchema` for the same step name throws `SchemaNotDefinedError`.

The pattern is always: `defineSchema` first, then `addStep`.

```typescript
// Define the schema for the first step
workflow.defineSchema("validateUser", {
  required: ["userId", "email"],
  properties: {
    userId: { type: "string" },
    email: { type: "string" },
  },
});

// Now add the step handler
workflow.addStep("validateUser", async (input, bag, ctx) => {
  const data = input as { userId: string; email: string };
  // Store values in the bag so later steps can access them
  bag.userId = data.userId;
  bag.email = data.email;
});
```

Step handlers receive three arguments:

- `input` — the original trigger payload
- `bag` — a mutable object shared across all steps in this run
- `ctx` — metadata about the current execution (workflow name, step name, run ID, etc.)

Return values from step handlers are ignored. If you need to pass data to the next step, write it to `bag`.

### Adding a second step

Add as many steps as you need. Each follows the same defineSchema-then-addStep pattern.

```typescript
workflow.defineSchema("sendWelcomeEmail", {
  required: ["userId", "email"],
});

workflow.addStep("sendWelcomeEmail", async (input, bag, ctx) => {
  const email = bag.email as string;
  // bag.email was written by the previous step
  console.log(`Sending welcome email to ${email}`);
  bag.emailSentAt = new Date().toISOString();
});
```

## Step 3: Create a runner

The `Runner` is the runtime. It holds the trigger registry and the workflow registry.

```typescript
import { Runner } from "flowo";

const runner = new Runner({ name: "main", verbose: true });
```

## Step 4: Register the trigger and workflow

Triggers and workflows are registered separately. They are not embedded in each other. The link between them is the `triggerName` field on the workflow.

```typescript
runner.registerTrigger("user.signup", {
  name: "user.signup",
  description: "Fires when a new user signs up",
  schema: { required: ["userId", "email"] },
});

runner.registerWorkflow("user-onboarding", workflow);
```

Note: the first argument to `registerTrigger` is the trigger name used when calling `runner.fire()`. The `name` field inside the trigger definition should match it.

## Step 5: Start and fire

Call `runner.start()` before firing any triggers. Calling `runner.fire()` before `runner.start()` throws `RunnerNotStartedError`.

```typescript
await runner.start();

const result = await runner.fire("user.signup", {
  userId: "usr_123",
  email: "alice@example.com",
});

console.log(result.status);    // "success"
console.log(result.bag);       // { userId: "usr_123", email: "alice@example.com", emailSentAt: "..." }
console.log(result.stepsExecuted); // 2
```

When you are done, stop the runner:

```typescript
await runner.stop();
```

## Complete example

```typescript
import { Workflow, Runner } from "flowo";

// 1. Create the workflow
const workflow = new Workflow({
  name: "user-onboarding",
  triggerName: "user.signup",
  retries: 2,
  retryDelayMs: 500,
});

// 2. Define schemas and add steps
workflow.defineSchema("validateUser", {
  required: ["userId", "email"],
  properties: {
    userId: { type: "string" },
    email: { type: "string" },
  },
});

workflow.addStep("validateUser", async (input, bag, ctx) => {
  const data = input as { userId: string; email: string };
  bag.userId = data.userId;
  bag.email = data.email;
});

workflow.defineSchema("sendWelcomeEmail", {
  required: ["userId", "email"],
});

workflow.addStep("sendWelcomeEmail", async (input, bag, ctx) => {
  const email = bag.email as string;
  console.log(`Sending welcome email to ${email}`);
  bag.emailSentAt = new Date().toISOString();
});

// 3. Create the runner
const runner = new Runner({ name: "main", verbose: true });

// 4. Register trigger and workflow
runner.registerTrigger("user.signup", {
  name: "user.signup",
  description: "Fires when a new user signs up",
  schema: { required: ["userId", "email"] },
});

runner.registerWorkflow("user-onboarding", workflow);

// 5. Start and fire
await runner.start();

const result = await runner.fire("user.signup", {
  userId: "usr_123",
  email: "alice@example.com",
});

console.log(result.status);  // "success"
console.log(result.bag);

await runner.stop();
```

## Next steps

- Read [Concepts](concepts.md) for a mental model of how flowo works
- Read [The bag](bag.md) to understand inter-step state in detail
- Read [Errors](errors.md) to understand what can go wrong and how to handle it
- Read [Retries](retries.md) to configure retry behaviour
