# Reopening a confirmation

Run `blood test -k "second caller" --engine vm` for the pure replay check,
or `blood test --offline --engine native -k "saved export"` for the file
refusal and fresh-process handoff checks in the package directory.

The [first caller](../handoff_trial_tests.blood) saves a pending Create
decision at tick 1. At tick 2 it saves the Ready decision, confirmed
state and one outstanding CommitPlan together, writes the export JSON to a
file and loses the reply before delivery. Only the saved JSON path and an
independent statement of inventory completeness cross into a fresh offline
process, along with the request to look up.

The pure [checkpoint rules](../handoff_trial.blood) validate one
confirmation before any assignment or outcome, while file and process I/O
stay in [handoff_trial_tests.blood](../handoff_trial_tests.blood) outside
the library build so `package.blood`, the public API and zero-capability
consumers remain unchanged. To open a saved export directly in a fresh
process offline, run:

```sh
DELEGATION_SAVED_EXPORT=confirmation.json DELEGATION_INVENTORY=complete \
  blood test --offline --engine native -k "fresh process opens saved export"
```

The request applies to both events and must carry a non-zero cutoff. Each
entry carries its ID, authorization, input facts and saved decision. At
tick 20 a repeated submission reads Confirmed. Retrying Create by ID
returns Pending. Retrying Ready returns Confirmed. An altered payload under
a saved ID returns Conflict. Neither retry nor refusal changes the state,
mutates the saved export or repeats CommitPlan.

An empty, truncated, malformed or unreadable file, incomplete inventory,
mismatched request or missing receipt means the caller must wait for
evidence. It cannot infer absence and start over. The example assumes a
trusted export and exercises an offline cross-process file handoff; a
standalone binary entry outside `blood test` would require a separate
workspace member package or a public `main`. It does not prove crash-safe
durable writes, action delivery or recovery at later checkpoints.
