# Development Workflow

Task details referenced from [AGENTS.md](../AGENTS.md) and the
[local skill](../.agents/skills/delegation/SKILL.md).

## Toolchain setup

- Verify `blood --version` in `.` against the `toolchain` pin in
  [package.blood](../package.blood). Never set `BLOOD_TOOLCHAIN` or change the
  global default.
- If the pinned compiler is missing locally on a trusted POSIX checkout, run
  `blood toolchain install X.Y.Z` with the pinned version or
  `BLOOD_TOOLCHAIN_AUTO=1 blood --version` before offline checks.
- Verify `share/skill/.version` in the matching installed release before
  reading `share/skill/SKILL.md`. If absent or mismatched, report the gap and
  consult `blood guide` and `blood guide std`.
- Leave explicit compiler upgrades to the coordinator in a separate commit.

## Before writing Blood code

For every implementation task—including fixes, tests, and small helpers—check
the pinned release before the first code edit and follow its skill:

1. Run `blood guide list` and the relevant guide or command help to check
   built-in tooling.
2. Consult `blood guide std`, search typed signatures with
   `blood map --sig 'std.*keyword*'`, and check official packages with
   `blood pkg search keyword` (substituting task terms).
3. Inspect likely matches with `blood show --docs` or the matching package
   guidance.

Prefer a suitable existing capability. Record the searches and what you reused
(or why a local implementation was needed) in a one-line handoff note. Repeat
for a new need or compiler change. A search never authorizes adding a
dependency or changing the toolchain.

### Naming, style, and obligations

Follow the pinned `blood guide naming` and `blood guide style`:

- Choose meaningful names that match Blood's standard vocabulary without
  stutter.
- Design types that make invalid states unrepresentable where practical.
- Document nonobvious obligations—such as caller preconditions, replay or
  cutoff rules, and evidence-retention invariants—when types alone do not
  enforce them.

## Checks and proofs

### Applicability

- **Ordinary prose and skill instructions alone:** skip implementation checks,
  clean builds, and test suites. Review changed commands, paths, links, and
  claims against their sources, and keep documentation-specific checks.
- **Executable or check-affecting edits:** treat executable examples, generated
  inputs, dependencies, and changes to how checks run according to the behavior
  they affect.
- **Mixed edits:** apply the implementation rules to the affected code.

### Required code checks

- Name and demonstrate a failing case before fixing it.
- Test the successful path, interruption, and replay.
- Keep failing seeds and check unchanged state on refusal.
- Keep deterministic rules independent of the host and never contact a paid
  service for a test.
- Run `blood check`, `blood test`, and `blood lint` before committing. Record
  the effective compiler, checks run, and limitations.

### Choosing checks by risk

- Use the VM (`--engine vm`) to replay duplicate and out-of-order events
  against the pure state machine. Check the returned decision and retained
  evidence. Leave claims about persistence to the caller that owns storage.
- Use the pinned release skill and `blood guide testing` for current syntax.
- Inspect callers and preview selection with `blood test TARGET --list` when
  scope is unclear. Widen to `--all-reaching` for indirect callers and check
  how many tests executed.
- Replay a failing seed or token before expanding the run.
- Record proof bounds and whether the case was reached. A sample or
  inconclusive result cannot establish a proof.
- When a required run is slow, use `--slowest` or phase profiling on that run.
- Reuse evidence only for matching inputs, compiler, dependencies, and
  assumptions. Give the required combined checks one owner.
