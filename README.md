# Delegation

Delegation is a [Blood](https://github.com/anomalyco/blood) library that
helps an app assign a job to a worker and decide what can happen next.
It tracks who claimed the job, when the assignment expires and whether
a result has arrived.

Suppose a photo app accepts a request to resize a photo and saves the
confirmation, but the reply gets lost. After a restart, the app
[reopens the saved record](docs/handoff.md) and asks Delegation about
the same request. It finds job 27 confirmed without creating a second job.

Confirmation means the app accepted the job. When the work finishes,
the app checks the report. A verified failure closes the job too, but
only a successful export gives you a file to collect.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/delegation.png">
  <img src="docs/media/delegation.gif" width="960" alt="After a restart the app finds job 27 confirmed. It later verifies two reports. Job 27 produced harbor.jpg and job 28 failed without a file.">
</picture>

[Watch the silent walkthrough (20 seconds)](docs/media/delegation.gif?raw=true) · [See the lookup result](docs/media/delegation.png) · [Walk through recovery](#recovering-a-lost-reply)

Your app saves the history, supplies the time, checks identities and
verifies results. It also sends messages and runs the work. Delegation
applies the rules to one job at a time, entirely in memory.

## Integration

1. **Identify the job.** Combine the authenticated requester and work ID
   into one `Request.key`. Encode the exact job in `binding` so two
   different jobs cannot share the same description. Include the coordinator,
   operation and version, options, target revision, and each input in order
   with its exact region, length, digest and dependencies. Keep this value
   fixed. Store routes separately. Give the cutoff in integer ticks.
2. **Look up the job first.** For a known key, call
   `delegation.status(state, request)`. A match gives you the current phase.
   If `status` returns `None`, the request conflicts with the saved job.
   For finished work, inspect `state.outcome`. This lookup creates no event.
   If history is uncertain, wait. For a submission, call
   `delegation.begin(request)` only after you know the key is absent and
   no newer request has replaced it.
   A new job stays provisional until `Create` succeeds. A revision notice
   can close it before that happens.
3. **Check each event.** To [read a past decision](#read-a-past-decision),
   use `delegation.lookup_event(state, event, history)`. To process an event,
   supply its unique saved `Receipt` from this job's history or pass `None`
   only if you have confirmed the ID is new. Call
   `delegation.decide(state, event, now, saved)` with the original
   authenticated event, including its authorization and verification facts.
   Use a monotonic clock for `now`. It can advance between retries.
4. **Save the decision.** For a `Fresh` step, check the version and owner
   and save everything in one transaction. Include `step.state`, a
   `Receipt` containing the original event and `step.decision`, the original
   decision tick, the evidence and the proposed action. Save refusals too.
   If another writer got there first, reload and retry. `Replay` gives you
   the old decision with the current state and no new action. `Conflict`
   leaves the original intact.
5. **Act only after the save succeeds.** Check access before sharing a
   result. Recheck permission, deadlines and the current assignment before
   sending anything. For a pending `Send`, [check eligibility](#check-a-pending-send).
   Your app delivers offers, records claims, forwards stop requests and
   prevents outdated messages from going out.

### Read a past decision

Check read permission first. Read the current state and trusted receipts
for one job from the same snapshot. If you cannot establish that the
history is complete and continuous, wait. Pass the original event,
including the original authorization and verification facts, to
`delegation.lookup_event(state, event, history)`.

- `Recorded(decision)` returns the decision for one exact match. Even
  `Recorded(Unauthorized)` is a saved answer.
- `Unknown` means the ID is missing from these receipts. The query never
  processes the event. For a lost reply, wait for evidence before retrying.
- `Refused` gives no answer. Check the request, changed event content or
  duplicate IDs before proceeding. Even identical duplicates are ambiguous.

For example, a worker claims offer 1 and loses the reply. The offer expires
without dispatch and the same worker receives offer 2. Looking up the first
claim returns `Recorded(Claimed)`. Offer 2 stays open and unclaimed. The
lookup grants no permission to dispatch either offer.

### When to confirm, dispatch or accept a result

Create and Ready take aggregate Inputs for the entire request. Confirm
only when every input is verified and independently held for the required
duration and the plan is ready to commit. Otherwise wait for a fresh
Ready event. Decline closes a pending request permanently.

Offer allocates the next number. Set overlap_safe only when earlier
execution cannot act again or overlap is safe and explicitly authorized.
Pass declines only its own offer. ClaimOffer precedes Dispatch. Cutoffs
are exclusive for new execution. Finish can arrive after either cutoff
for a previously dispatched current claim.

If assignment 2 passed, assignment 1 may still be running. The latest
`State` and an `Offered` decision, even with `overlap_safe` set to false,
cannot rule out an earlier dispatch. Before dispatching assignment 3,
review the assignment-bound receipts and current evidence for every
outstanding earlier execution. Require evidence that each can no longer
act or explicit authorization for safe overlap with assignment 3.
Authorization for assignments 1 and 2 alone does not cover assignment 3.
Wait if the history or authority is uncertain. A `Dispatched` decision
alone does not establish whether a send happened or remote execution stopped.

### Match an incoming report

Before creating a `Finish` event, keep the incoming report and its evidence,
even if the match fails. Authenticate the original request and the
`Dispatch` event ID echoed with the report. Never fill them in from the
destination job. Keep `Report.id` and the `Finish` event ID separate from
the dispatch ID.

Check access and generation independently. Read the current state and
trusted receipts for one job from the same complete snapshot. The query
cannot distinguish identical copies of a store. Call
`delegation.match_report(state, original, dispatch_id, report, history)`.

- `Current` means one authorized, successful dispatch matches the exact
  request, worker and assignment number, and that dispatch is still open.
  If the assignment expires at tick 10, a send at 10 is too late, but a
  verified report can still finish the job.
- `Historical` means the dispatch matched, but the assignment has been
  replaced or the job closed. A replacement counts even for the same worker.
- `Unknown` means the dispatch ID is missing from these receipts. Wait for
  evidence.
- `Refused` means the evidence conflicts or fails to establish a successful
  dispatch. Check the request, claimant and receipts, including repeated IDs.

The query changes nothing and grants no permission. For either match,
check authority and use the usual `Finish` rules for the decision, including
late reports, duplicates and review. A historical match cannot add a result.

Set `Report.outcome` to `Deliverable(reference)` for an immutable result
manifest or `Failure(identity)` for a terminal failure. Set `verified` only
after checking the manifest or confirming the failure. A missing reply
alone cannot establish failure. Either verified outcome can finish work.
`Accepted` and `SaveOutcome` record that decision. Only `Deliverable`
identifies a result for collection.

Save the variant along with its value. For an eligible report under a
fresh event ID, the same verified outcome is a duplicate. A different
value or a change between `Failure` and `Deliverable` requires review
and preserves the first outcome.

Every Finish returns the supplied report in `step.report`, including on
refusal. Preserve its identity and opaque evidence string unchanged.
A resend under a fresh event ID is a new decision. Validate and deduplicate
evidence independently of event IDs. This package does no accounting.

### When a revision arrives

Send the original coordinator a `Supersede` event with the exact original
`request` and the new `replacement_key`. Verify authority over both and
that the replacement has a fresh work ID. If the original key is known
to be absent, use `begin` with the original request and apply the notice
directly. There is no need to wait for either submission or the new inputs.

Save `state.superseded_by` with the rest of the decision. New, pending and
confirmed work now reads `Superseded`. A delayed `Create` is closed.
Pending and confirmed work also proposes `Stop`. Invalidate queued sends
and block new spending when saving the change. Keep prior terminal phases
and outcomes as history. Replaying a dispatch or acceptance returns its
old decision without an action. Fresh reports return `Closed` with their
evidence intact. The replacement goes through its own submission.

See [the executable examples](lib_tests.blood) for a two-clip mix, lost
confirmation, exact replay and competing delivery orders. Run `blood check`,
`blood test` and `blood lint` in this directory.

## Recovering a lost reply

Run `blood test -k "second caller" --engine vm` for the confirmation
recovery check and `blood test -k "history agreement" --engine vm` for the
pending dispatch check in [handoff_trial_tests.blood](handoff_trial_tests.blood).
Both checkpoints share one private export schema outside the library build,
validate saved history with `history_agrees` and require independent
evidence of inventory completeness and pending actions.

In the confirmation example, the caller saves a pending `Create` at tick 1,
then saves `Ready`, the confirmed state and one outstanding `CommitPlan`
at tick 2 before losing the reply. It refuses incomplete inventory, a zero
cutoff, a changed binding, or missing or inconsistent records. At tick 20
a repeated submission reads `Confirmed`. Replaying `Create` returns
`Pending` and replaying `Ready` returns `Confirmed`, without adding an
action. An altered payload under a saved ID returns `Conflict`.

In the dispatch example, after completing `CommitPlan`, `Offer` and
`ClaimOffer` establish assignment 1 for `glider` with cutoff 10. At tick 8
the caller saves the `Dispatched` decision and one pending `Send` ID, then
loses the reply. Recovery requires the full commit history, the exact
`Dispatched` assignment and independent evidence of that single pending
`Send`. The earlier confirmation alone cannot establish this checkpoint.
Replaying saved receipts past the cutoff returns each recorded decision
without emitting another action, while `send_eligibility` blocks delivery
once the cutoff is reached or permission is withdrawn.

### Check the saved history

Before relying on a reopened job, check read access and obtain the saved
state and complete receipts from the same current generation. Call
`delegation.history_agrees(request, saved, history)` with the original
request and one `TimedReceipt` per commit in commit order. Each pairs a
`receipt` with the `tick` used for its fresh decision. Keep refusals and
exclude retries. Two commits can share a tick.

The check starts from the original request, applies the rules at each
recorded tick and compares every decision and the entire final state.
It returns only a boolean. A different request, repeated event ID,
empty history or mismatch returns false. Wait for evidence in that case.
Never use this check to establish absence or rebuild a queue.

A consistent old prefix can pass. So can a history missing a refusal
that left the state unchanged. Verify completeness, generation and clock
continuity independently. For a [pending dispatch](docs/handoff.md#reopening-a-pending-dispatch),
also verify the outstanding action and current permission before delivery.

### Find the Finish event that established the outcome

If you reopen a job without a `Finish` event ID, call
`delegation.accepted_finish_id(request, saved, history)` with the same
inputs as [the history check](#check-the-saved-history). It checks the
whole history and returns the event ID whose decision was `Accepted`.
For example, if `amber` was accepted and `blue` reported the same mix
again, the answer is `amber`. Reverse their arrival order and the answer
is `blue`, even though the saved state is identical. A later `Review`
leaves the answer unchanged.

Compare the ID with the event your app expected. If they differ, or if
you get `None` (no acceptance or inconsistent records), wait and reconcile
the evidence. Even a match is historical. Check the original event content,
evidence, generation, continuity, outstanding action and current authority
independently. A superseded job keeps its old acceptance. A `Failure`
has no file to collect. This lookup issues no action or permission.

### Check a pending send

Link each outstanding `Send` to its trusted, committed `Dispatch` receipt.
Immediately before delivery, reload the current state and call
`delegation.send_eligibility(state, receipt, now, permitted)`. Your app
must establish that this exact action is still pending, check current
permission and the safety of any overlap, and keep the clock continuous
across restarts. If any of those facts are uncertain, wait.

Only `Eligible` passes this check. The query changes nothing, issues no
action and grants no authority. It cannot tell you whether delivery happened.
Withhold the send for any other answer.

- `InvalidReceipt` means the evidence fails to show a successful authorized
  dispatch for this exact request. Reconcile the saved records.
- `Obsolete` means the work is no longer open or the dispatched worker and
  assignment number no longer match. Retire the old send even if the same
  worker has a new assignment.
- `Expired` means the work or assignment reached its cutoff. Keep the
  receipt for replay and continue to evaluate late reports separately.
- `PermissionDenied` means current permission is missing. The original
  authorization cannot substitute for it.

With work cutoff 20 and assignment cutoff 10, the saved dispatch passes
at tick 9 with permission. Withdrawing permission at 9 blocks delivery.
At tick 10 even a permitted send has expired. Replay still returns
`Dispatched` without another `Send`.

Run `blood test -k "pending send" --engine vm` for the recovery checks and
`blood test -k "caller sends only" --engine vm` for reassignment.

### Recover a lost completion acknowledgment

Ask the original coordinator to look up the exact request and the
original `Finish` event ID. Read the current state and receipt together
from the same snapshot. If the receipt inventory is incomplete, wait.
The coordinator can process the event as new only after confirming
that the ID is absent.

Pass the current state, original event, current tick and saved receipt
to `decide`. A replay of `Accepted` must leave the state unchanged and
return no action.
Reconcile delivery against the original transaction. Check that the
verified report matches the dispatched worker, assignment number and
recorded outcome. Send discrepancies for review. Check `superseded_by`
even if the phase still reads `Finished`. A replacement key means the
outcome belongs to the previous work. Keep its acceptance as history and
[check the replacement](#recover-an-offline-revision) under its own request.
A current `Deliverable` can proceed to access and revision checks for
collection. A current `Failure` ends the lookup without a file to collect.

Run `blood test -k "caller completion recovery" --engine vm` for the
in-memory example. It recovers both outcome variants after the reply is
lost, including when a revision arrives before recovery. It also checks
that missing or inconsistent evidence cannot release a result.

The [fresh-process examples](docs/handoff.md) reopen a confirmation and
a pending dispatch. The app must test durable storage, atomic commits
and delivery of the original actions.

### Recover an offline revision

An editor swaps two clips offline before collecting a mix. Exclude the old
mix locally as soon as the editor saves the change. Keep both exact requests
and the original `Supersede` event. Even before the coordinator hears about
the edit, the accepted `Finish` event `blend` and its result `mix-a` count
only as history.

1. If the notice reply is lost, reconcile with the original coordinator.
   Seeing the new job in `Pending` tells you nothing about that reply.
   [Look up the exact event](#read-a-past-decision) or retry the identical
   notice with the same ID, original request, authorization and replacement
   key. The coordinator checks its saved receipts first. A replay returns
   the saved decision without repeating an action.
2. Require a trusted acknowledgment for that exact notice or an authoritative
   lookup returning `Recorded(Superseded)`. Check that the original job's
   `superseded_by` matches the intended key. With the same two saved jobs,
   receiving this evidence changes the next step to checking the replacement.
3. Call `status` with the full replacement request you saved locally. Wait
   while it is `Pending`. In this example only its own later `Ready` event
   confirms it. If evidence is missing, keep waiting. Review a conflicting
   target, a different binding under the same key or a further revision.

Check read access and authority over both jobs independently. For each job
verify snapshot freshness, generation and completeness before trusting the
records. The read-only caller in [lib_tests.blood](lib_tests.blood) grants
no permission to spend, release a hold or collect a result. It cannot prove
remote work stopped. Run the tests with
`blood test -k "offline revision" --engine vm`.
