# Reopening a confirmation

Run `blood test -k "second caller" --engine vm` in the package directory.

The [first caller](../handoff_trial_tests.blood) saves a pending Create
decision at tick 1. At tick 2 it saves the Ready decision, confirmed
state and one outstanding CommitPlan together. The reply is lost before
delivery. Only JSON and an independent statement of inventory completeness
cross the handoff, along with the request to look up.

The [second caller](../handoff_trial.blood) reads this one checkpoint
before any assignment or outcome. The request applies to both events.
Each entry carries its ID, authorization, input facts and saved decision.
At tick 20 a repeated submission reads Confirmed. Retrying Create by ID
returns Pending. Retrying Ready returns Confirmed. Neither retry changes
the state or adds an action.

An empty replacement, incomplete inventory or missing receipt means
the caller must wait for evidence. It cannot infer absence and start over.
The example assumes a trusted export. It tests an in-memory transfer,
without proving durable writes, delivery or recovery at other checkpoints.
