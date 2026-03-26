# flowo

flowo is a lightweight workflow orchestration SDK for Node.js and TypeScript. It lets you define multi-step workflows triggered by named events, with built-in retry logic, schema validation, and shared state across steps.

## Install

```bash
npm install flowo
```

## Quick example

```typescript
import { Workflow, Runner } from "flowo";

const workflow = new Workflow({
  name: "user-onboarding",
  triggerName: "user.signup",
  retries: 2,
  retryDelayMs: 500,
});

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

const runner = new Runner({ name: "main", verbose: true });

runner.registerTrigger("user.signup", {
  name: "user.signup",
  description: "Fires when a new user signs up",
  schema: { required: ["userId", "email"] },
});

runner.registerWorkflow("user-onboarding", workflow);

await runner.start();

const result = await runner.fire("user.signup", {
  userId: "usr_123",
  email: "alice@example.com",
});

console.log(result.status); // "success"
console.log(result.bag);    // { userId: "usr_123", email: "alice@example.com" }
```

## Key concepts

- **Workflow** — a named sequence of steps triggered by a named event
- **Trigger** — a named event that starts a workflow
- **Step** — an async function that receives the trigger input, shared bag, and context
- **Bag** — a mutable object that persists across all steps in a run; used for inter-step state
- **Runner** — the runtime that manages triggers, workflows, and execution

## Documentation

- [Getting started](docs/getting-started.md) — full tutorial from install to first working workflow
- [Concepts](docs/concepts.md) — core concepts explained
- [Workflow API](docs/workflow.md) — Workflow class reference
- [Runner API](docs/runner.md) — Runner class reference
- [Triggers](docs/triggers.md) — TriggerDefinition and how triggers link to workflows
- [The bag](docs/bag.md) — inter-step state: what it is, how to use it, common mistakes
- [Schemas](docs/schemas.md) — schema definition format and validation
- [Errors](docs/errors.md) — all error classes, when they are thrown, how to handle them
- [Retries](docs/retries.md) — retry configuration and behaviour

## Non-obvious conventions

flowo has a few conventions that are easy to get wrong if you have not read the docs:

1. `defineSchema` must be called before `addStep` for each step name.
2. Triggers and workflows are registered separately on the runner. They are linked by the `triggerName` field on the workflow.
3. Step return values are ignored. Use the `bag` to pass data between steps.
4. `retries` and `retryDelayMs` are set on the `Workflow` constructor, not on individual steps.
5. `runner.start()` must be called before `runner.fire()`.
