---
name: delegation
description: Apply local delegation rules when changing state transitions or recovery.
---

# Delegation

Follow startup, toolchain, and privacy rules in [AGENTS.md](../../../AGENTS.md).

## Domain rules

- Pure state machine for assigning work and replaying decisions; the caller
  supplies time, authority, verified facts, and durable storage.
- Return the current status for a repeated work submission and the saved
  decision for a repeated event. Preserve report evidence even on rejection.
- Leave accounting, I/O, and transport to the caller.
- Keep deterministic rules independent of the host, use standalone neutral
  examples, and never contact a paid service for a test.

## Style and obligations

Follow the pinned `blood guide naming` and `blood guide style`. Use meaningful
names and types that exclude invalid states where practical, and document
nonobvious caller preconditions, invariants, and replay or evidence obligations.

## Task references

- Blood preflight before any code edit:
  [docs/workflow.md#before-writing-blood-code](../../../docs/workflow.md#before-writing-blood-code)
- Risk-based VM replay, test selection, proof bounds, and docs-only
  applicability:
  [docs/workflow.md#checks-and-proofs](../../../docs/workflow.md#checks-and-proofs)
