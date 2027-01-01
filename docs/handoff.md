# Recovering a lost reply in a fresh process

Run `blood test -k "second caller" --engine vm` for the pure replay check,
or `blood test --offline --engine native -k "saved export"` in the package
directory to check file refusals and recovery in a fresh process.

## After a lost confirmation

The [first caller](../handoff_trial_tests.blood) saves a pending Create
decision at tick 1. At tick 2 it saves the Ready decision, confirmed
state and one outstanding CommitPlan together, writes the export JSON into
a temporary directory fixture and loses the reply before delivery. The
second caller opens the file in a fresh offline native test process with
`BLOOD_NO_VERDICT_CACHE=1`. It knows the expected request and retry payloads
independently. The parent supplies the temporary path and confirms that
the inventory is complete. The child writes one recovery summary and
leaves the saved export unchanged.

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

If the file is missing, empty, truncated or unreadable, wait for evidence.
Do the same for incomplete inventory or a missing receipt. Resolve a
request mismatch with the coordinator before proceeding. None of these
cases establishes that the job is absent.

## After a lost Finish reply

The confirmation file alone cannot tell you whether work finished.
Ask the original coordinator for the latest `State` and the `Receipt`
for the exact Finish event ID under that request. Read both from one
consistent version. Keep the original authenticated event, including
the report evidence, so you can compare it with the saved event.

Follow [`recover_completion`](../lib_tests.blood) with those records.
If the receipt is missing, wait for the coordinator to establish what
happened. Pass the saved receipt to `decide` with the original event.
Look for `Replay`, `Accepted`, unchanged state and no action. Check the
dispatched claim and the full outcome against the verified report.
Send discrepancies for review. Never dispatch again or repeat
`SaveOutcome` to recover the reply.

The [test caller](../handoff_trial_tests.blood) tries three independent
continuations of the same confirmation. In each, the caller has delivered
`CommitPlan` and `Send` and saved the accepted Finish at tick 21. The
reply is lost. In the last case a revision arrives at tick 22. All three
still read `Finished` when the child retries at tick 30.

| What the child finds | What the caller should do |
| --- | --- |
| Current `Deliverable("fold-a")` | Check access and the current revision before collection. |
| Current `Failure("fold-a")` | Record the terminal failure. There is no file to collect. |
| `superseded_by` is `kite-b` | Keep the old acceptance as history. Look up `kite-b` under its own request. |

The parent passes the later state and receipt fields through the test
process environment using invented data. This simulates a trusted lookup
and keeps the confirmation file unchanged. The child never recreates
the decisions by running the job. The test checks replay across a process
boundary. Your app must separately test persistence, atomic saves and
delivery of the original actions.
