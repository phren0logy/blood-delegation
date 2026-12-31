# Reopening a confirmation

Run `blood test -k "second caller" --engine vm` for the pure replay check,
or `blood test --offline --engine native -k "saved export"` for the file
refusal and fresh-process handoff checks in the package directory.

The [first caller](../handoff_trial_tests.blood) saves a pending Create
decision at tick 1. At tick 2 it saves the Ready decision, confirmed
state and one outstanding CommitPlan together, writes the export JSON into
a temporary directory fixture and loses the reply before delivery. The
export file path exists only inside that temporary fixture during the test
run, and the lookup request and retried event payloads are fixed in the
example. Only that temporary path and an independent statement of inventory
completeness cross into one fresh offline native test process
(`BLOOD_NO_VERDICT_CACHE=1`), which opens the file and writes one recovery
summary back to the fixture without altering the saved export.

The pure [checkpoint rules](../handoff_trial.blood) validate one
confirmation with a non-zero cutoff before any assignment or outcome, while
file and process I/O stay in
[handoff_trial_tests.blood](../handoff_trial_tests.blood) outside the
library build so `package.blood`, the public API and zero-capability
consumers remain unchanged. At tick 20 a repeated submission reads
Confirmed. Retrying Create by ID returns Pending. Retrying Ready returns
Confirmed. An altered payload under a saved ID returns Conflict. Neither
retry nor refusal changes the state, mutates the saved export or repeats
CommitPlan.

Focused in-memory and `MemFs` checks verify that an empty, truncated,
malformed or missing file, incomplete inventory, mismatched request or
missing receipt means the caller must wait for evidence rather than
inferring absence and starting over. The example assumes a trusted export
for its fixed request and exercises an offline cross-process file handoff;
a standalone binary entry outside `blood test` would require a separate
workspace member package or a public `main`. It does not prove crash-safe
durable writes, action delivery or recovery at later checkpoints.
