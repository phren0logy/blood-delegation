# Delegation

Pure Blood rules for one work record. The caller owns the durable history,
time, authentication, verification and all external actions.

## Integration

1. Look up the authenticated requester and work ID as one `Request.key`.
   Use an unambiguous immutable encoding for `binding` that includes the
   coordinator, operation and version, options, target revision, ordered
   occurrences with exact regions, lengths, digests and dependencies.
   Keep routes separate. Supply the work cutoff in integer ticks.
2. For known work call `delegation.status(state, request)`. Return the
   phase and any `state.outcome` on a match. None means conflict. This
   read creates no event. Use `delegation.begin(request)` only after
   establishing absence and checking for supersession. Wait on uncertain
   history. The New state is provisional until Create succeeds.
3. For internal events call `delegation.decide(state, event, now, saved)`.
   Use monotonic ticks and supply the original authenticated Event with
   its authorization and verification facts. Look up the Receipt by event
   ID in this work's history. Pass None only for an unseen ID. The current
   time is evaluation context and may differ at replay.
4. For a Fresh step atomically save `step.state`, the original Event and
   `step.decision` as a Receipt, associated evidence and proposed action
   under a version and ownership check. Include refusals in the log.
   Reload and retry on contention. Replay returns the historical decision
   with current state and no action. Conflict leaves the original intact.
   Check current access before returning information to a caller.
5. Only perform proposed actions after commit. Recheck authority, cutoffs
   and the current assignment before sending. The caller delivers offers,
   records claims, propagates stops and fences obsolete sends.

Create and Ready take aggregate Inputs for the entire request. Confirm
only when every input is verified and independently held for the required
duration and the plan is ready to commit. Otherwise wait for a fresh
Ready event. Decline closes a pending request permanently.

Offer allocates the next number. Set overlap_safe only when earlier
execution cannot act again or overlap is safe and explicitly authorized.
Pass declines an offer. ClaimOffer precedes Dispatch. Cutoffs are exclusive
for new execution. Finish can arrive after either cutoff for a previously
dispatched current claim. A different verified outcome needs review.

Every Finish returns the supplied report in `step.report`, including on
refusal. Preserve its identity and opaque evidence string unchanged.
A resend under a fresh event ID is a new decision. Validate and deduplicate
evidence independently of event IDs. This package does no accounting.

See [the executable examples](lib_tests.blood) for a two-clip mix, lost
confirmation, exact replay and competing delivery orders. Run `blood check`,
`blood test` and `blood lint` in this directory.

## Recovering a lost reply

Run `blood test -k "caller handoff" --engine vm` for the two-clip example.
The caller saves the confirmation but loses the reply before delivering
`CommitPlan`. It rebuilds the state from the saved request and phase.
At this point there has been no assignment or outcome.

The example expects two specific receipts and one outstanding action.
It refuses a missing handoff, a changed binding or incomplete or inconsistent
records. A repeated submission reads Confirmed. Replaying Create returns
Pending and replaying Ready returns Confirmed, even after the cutoff.
Neither replay adds an action. The original commitment remains pending.

The dispatch example continues after the caller completes `CommitPlan`.
Offer and ClaimOffer establish assignment 1 for `speaker` with cutoff 10.
At tick 8 the caller saves the Dispatched decision and one pending `Send`,
then loses the reply. Recovery requires all five receipts, the exact
assignment in the Dispatched stage and the single outstanding action.
The earlier confirmation alone cannot establish this checkpoint.

At tick 30 the work still reads Confirmed. Each replay returns its saved
decision without emitting another action. The pending `Send` remains on
record, but its cutoff has passed and the caller must not send it.

These in-memory examples use one implementation. They exercise caller
recovery without testing durable storage, atomic commits or exactly-once
delivery.
