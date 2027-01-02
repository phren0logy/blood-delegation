# Working on Delegation

Work on a branch with one checkout per writer. Use Blood for implementation and
tests, and independently invented examples only.

## Mandatory startup

1. Run `blood --version` in `.` and verify it matches the `toolchain` pin in
   [package.blood](package.blood). Never set `BLOOD_TOOLCHAIN` or change the
   global default. Leave explicit compiler upgrades to the coordinator in a
   separate commit. If the pinned compiler is missing locally, follow
   [compiler setup](docs/workflow.md#toolchain-setup).
2. Verify `share/skill/.version` in the matching installed release before
   reading its `share/skill/SKILL.md`. If absent or mismatched, report it and
   use `blood guide` and `blood guide std`.
3. Read the [local skill](.agents/skills/delegation/SKILL.md).

## Keep callers independent of storage

Expose decisions in Delegation types. Keep database handles, clocks and
delivery code with the caller. When replacing storage, replay a confirmed
request after a lost reply. The same job must survive without a second
commitment. Reject incomplete recovery evidence before acting.

## Choose the task

- **Before writing Blood code:** follow the
  [built-in tool and package checks](docs/workflow.md#before-writing-blood-code).
- **Code changes:** demonstrate a failing case first, keep failing seeds, check
  unchanged state on refusal, and run `blood check`, `blood test`, and
  `blood lint` before committing. See
  [checks and proofs](docs/workflow.md#checks-and-proofs).
- **Docs and skills only:** skip implementation checks, clean builds, and test
  suites. Keep documentation checks. Review changed commands, paths, links, and claims against their
  sources. Mixed edits or changes affecting executable examples, generated
  inputs, dependencies, or check execution follow the code rules for affected
  behavior.

## Development privacy

Never search, open, or process real or scrubbed material, private run artifacts,
or blind evaluation sets in a development session. Scope searches to known
project files and keep restricted material out of every checkout (including
ignored folders), diagnostics, agent conversations, handoffs, and tickets. If
encountered, stop the affected work, quote nothing, and notify the owner
privately with only the kind of location—never paths, identifiers, or excerpts.
