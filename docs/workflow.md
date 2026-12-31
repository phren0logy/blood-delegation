# Working on the state machine

## Toolchain setup

If the compiler is missing, run `blood toolchain install X.Y.Z` with
the pinned version on POSIX before offline checks. In a trusted checkout
you can instead use `BLOOD_TOOLCHAIN_AUTO=1 blood --version` once.
Resume [startup](../AGENTS.md#mandatory-startup).

## Before writing Blood code

For every change, including tests, fixes and helpers, follow the pinned
skill. Check `blood guide list`, relevant guides or command help,
`blood guide std`, `blood map --sig 'std.*keyword*'` and
`blood pkg search keyword` with task terms. Inspect likely matches with
`blood show --docs` or package guidance. Prefer existing capabilities.
Report searches and your choice in one line. Repeat for new needs or
compiler changes. Search grants no dependency or compiler change.

## Checks and proofs

Cover success, interruption and replay. Use the VM for duplicate and
out-of-order events. Check decisions and retained evidence. The caller
must test persistence.

Use `blood guide testing`. If unsure, inspect callers and preview
`blood test TARGET --list`. Widen to `--all-reaching` for indirect callers.
Check the executed count. Replay a failing seed or token before widening.
Use `--slowest` or phase profiling on a slow required run.

Record compiler build, checks, limits, proof bounds and whether the
case was reached. Sampling and inconclusive results cannot prove a claim.
Reuse evidence only with matching inputs, compiler, dependencies and
assumptions. Give combined checks one owner.
