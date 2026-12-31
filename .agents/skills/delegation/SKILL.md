---
name: delegation
description: Apply local delegation rules when changing state transitions or recovery.
---

# Delegation

In the repository root, verify `blood --version` against `package.blood` and read
the installed release skill with matching `.version`. For a missing compiler,
follow [AGENTS.md](../../../AGENTS.md) before offline checks. Never override
the pin or change the global default. Keep upgrades in a separate commit.

A proposed pure state machine for assigning work and replaying decisions. The caller supplies time, authority, verified facts and durable storage.

Return the current status for a repeated work submission and the saved decision for a repeated event. Preserve report evidence even on rejection. Leave accounting, I/O and transport to the caller. Use neutral examples that stand alone.

Test the successful path, interruption and replay. Keep deterministic rules
independent of the host. Never contact a paid service for a test.

## Choose checks by risk

For prose or skill instructions alone, follow the documentation rule in
[AGENTS.md](../../../AGENTS.md). For code, name the failure first.

Use the VM to replay duplicate and out-of-order events against the pure
state machine. Check the returned decision and retained evidence. Leave
claims about persistence to the caller that owns storage.

Use the pinned release skill and `blood guide testing` for current syntax.
Inspect callers and preview selection with `blood test TARGET --list`
when scope is unclear. Widen to `--all-reaching` for indirect callers.
Check how many tests executed. Replay a failing seed or token before
expanding the run. Record proof bounds and whether the case was reached.
A sample or inconclusive result cannot establish a proof.

When a required run is slow, use `--slowest` or phase profiling on that
run. Reuse evidence only for matching inputs, compiler, dependencies and
assumptions. Give the required combined checks one owner.
