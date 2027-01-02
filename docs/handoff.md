# Reopening saved decisions

Run `blood test -k "second caller" --engine vm` for the pure replay check,
or `blood test --offline --engine native -k "saved export"` for the file
refusal and fresh-process handoff checks in the package directory.

## Reopening a confirmation

The [first caller](../handoff_trial_tests.blood) saves a pending Create
decision at tick 1. At tick 2 it saves the Ready decision, confirmed
state and one outstanding CommitPlan together, writes the export JSON into
a temporary directory fixture and loses the reply before delivery. The
export file path exists only inside that temporary fixture during the test
run, and the lookup request and retried event payloads are fixed in the
example. One fresh offline native test process (`BLOOD_NO_VERDICT_CACHE=1`)
receives the temporary paths and an independent statement of inventory
completeness. It opens both examples and writes one recovery summary
without altering either saved export.

The unified private checkpoint rules, `MemFs` file refusal checks and
fresh-process I/O all live in
[handoff_trial_tests.blood](../handoff_trial_tests.blood) outside the
library build. Both checkpoints check inventory completeness, a non-zero
cutoff, matching request, saved history via `history_agrees` and
independent pending action evidence. At tick 20 a repeated submission reads
Confirmed. Retrying Create by ID returns Pending. Retrying Ready returns
Confirmed. An altered payload under a saved ID returns Conflict. Neither
retry nor refusal changes the state, mutates the saved export or repeats
CommitPlan.

Focused in-memory and `MemFs` checks verify that an empty, truncated,
malformed or missing file, incomplete inventory, mismatched request or
missing receipt means the caller must wait for evidence rather than
inferring absence and starting over.

## Reopening a pending dispatch

The second example fixes the command payloads for one request. Create
confirms the job at tick 1. After completing CommitPlan, the caller offers
assignment 1 to `glider` at tick 2 with cutoff 10. The worker claims it at
tick 6. At tick 8 the caller saves the dispatch and one outstanding Send,
then loses the reply. The private JSON fixture keeps the saved assignment,
ordered decisions with original ticks and pending send IDs separate.

The new process checks the original request and inventory. It calls
`history_agrees` before relying on the saved state. Removing the claim or
moving it to tick 10 while retaining Claimed breaks the history even though
the final dispatch still looks plausible. A repeated ID or a changed
assignment also fails. The caller separately requires exactly one pending
Send linked to the original dispatch. It refuses missing, unrelated or
duplicate entries. It never recreates that entry from the receipts.
The first process verifies that all seven rejected files and both valid
exports retain their original bytes.

Retrying the dispatch returns Dispatched without another action. With
current permission, `send_eligibility` passes at tick 9 and returns Expired
at tick 10. No work is sent. The caller still has to establish the current
generation, completeness, continuous time and authority. A consistent old
snapshot or a missing refusal can escape the history check.

Run `blood test --offline --engine vm -k "history agreement"` for the
in-memory checks. The examples assume trusted inputs and demonstrate
offline recovery only. They define no storage format for applications
and give no guarantee of atomic writes or delivery.
