# Concepts

This page explains the core concepts in flowo and how they relate to each other.

## Workflow

A `Workflow` is a named, ordered sequence of steps that runs when a trigger fires. Each workflow is associated with exactly one trigger via the `triggerName` field set in the constructor.

Workflows are inert until registered on a runner. They do not execute on their own.

Key properties:
- `name` — a unique identifier for this workflow
- `triggerName` — the name of the trigger that starts this workflow
- `retries` — how many times to retry a failing step (applies to all steps)
- `retryDelayMs` — how long to wait between retries

## Trigger

A trigger is a named event that starts a workflow. Triggers are registered on the runner with `runner.registerTrigger()`. They can optionally define a schema that validates the payload before the workflow begins.

The link between a trigger and a workflow is the `triggerName` field on the workflow. When `runner.fire("user.signup", payload)` is called, the runner looks for a workflow whose `triggerName` is `"user.signup"` and starts it.

Triggers and workflows are always registered separately. You cannot embed a trigger definition inside a workflow.

## Step

A step is a single unit of work within a workflow. It is an async function that receives three arguments:

- `input` — the original trigger payload (same value for every step in the run)
- `bag` — a mutable shared object for passing state between steps
- `ctx` — execution context (see below)

Steps are registered with `workflow.addStep(stepName, handler)`. Each step must have a schema defined for it before `addStep` is called. Attempting to call `addStep` without first calling `workflow.defineSchema` for that step name throws `SchemaNotDefinedError`.

Steps execute in the order they were added. The return value of a step handler is ignored — use the bag to pass data forward.

## Bag

The bag is a plain mutable object (`{}` at the start of each run) that is passed to every step handler. It is the only mechanism for passing state between steps.

Step return values are discarded. Writing to `bag` is the correct pattern:

```typescript
workflow.addStep("fetchUser", async (input, bag, ctx) => {
  const user = await db.getUser(input.userId);
  bag.user = user;  // Available to all subsequent steps
});

workflow.addStep("sendEmail", async (input, bag, ctx) => {
  const user = bag.user;  // Read what the previous step wrote
  await email.send(user.email, "Welcome!");
});
```

The bag is returned in the `RunResult` after the workflow completes, so you can inspect its final state.

See [The bag](bag.md) for detailed documentation and common mistakes.

## Runner

The runner is the runtime that manages the trigger registry, the workflow registry, and workflow execution. There is typically one runner per application.

The runner lifecycle is:

1. Register triggers with `runner.registerTrigger()`
2. Register workflows with `runner.registerWorkflow()`
3. Call `await runner.start()` — must be called before firing any triggers
4. Call `await runner.fire(triggerName, payload)` — executes the matching workflow
5. Call `await runner.stop()` when shutting down

Calling `fire()` before `start()` throws `RunnerNotStartedError`.

## Schema

Schemas describe the shape of data expected by a step. They are defined with `workflow.defineSchema(stepName, schema)` and must be called before `workflow.addStep` for the same step name.

Schemas use a subset of JSON Schema:

```typescript
{
  required?: string[],       // field names that must be present
  properties?: {
    [fieldName]: {
      type?: string,         // e.g. "string", "number", "boolean"
      description?: string
    }
  }
}
```

At trigger time, the runner also validates the incoming payload against any schema defined on the trigger. Missing required fields cause `SchemaValidationError` before the workflow starts.

## RunResult

When a workflow completes (or fails), `runner.fire()` resolves with a `RunResult`:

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

- `"success"` — all steps completed without error
- `"failed"` — the first step threw after all retries were exhausted; no subsequent steps ran
- `"partial"` — some steps ran successfully before a step failed

The `bag` reflects whatever state was written before the failure, even on `"failed"` or `"partial"` runs.

## How it all fits together

```
runner.registerTrigger("user.signup", triggerDef)
runner.registerWorkflow("user-onboarding", workflow)  // workflow.triggerName === "user.signup"

await runner.start()
await runner.fire("user.signup", payload)
  -> validates payload against trigger schema
  -> finds workflow with triggerName "user.signup"
  -> executes steps in order, passing (payload, bag, ctx) to each
  -> returns RunResult
```
