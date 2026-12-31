# Working on Delegation

Use a branch and one checkout per writer. In `.` run `blood --version`
and verify the exact `package.blood` pin. Never set `BLOOD_TOOLCHAIN`
or change the global default. If the pin is missing locally, on a trusted
POSIX checkout run `blood toolchain install X.Y.Z` with the pinned version
or `BLOOD_TOOLCHAIN_AUTO=1 blood --version` before offline checks.

Verify `share/skill/.version` in the matching installed release before
reading its `share/skill/SKILL.md`. If absent or mismatched, report it and
use `blood guide` and `blood guide std`. Then read the [local skill](.agents/skills/delegation/SKILL.md).
Leave explicit compiler upgrades to the coordinator in a separate commit.

Use Blood for implementation and tests. Use invented material only.
Demonstrate a failing case before fixing it. Keep failing seeds and
check unchanged state on refusal. For code changes run `blood check`, `blood test` and
`blood lint` before committing. Record compiler, checks and limitations.

## Before writing Blood code

For every implementation task, including fixes, tests and small helpers,
check the pinned release before the first code edit. Follow its skill.
Use `blood guide list` and the relevant guide or command help to check
built-in tooling. Consult `blood guide std`, search typed signatures with
`blood map --sig 'std.*keyword*'` and check official packages with
`blood pkg search keyword`. Substitute terms from the task. Inspect likely
matches with `blood show --docs` or the matching package guidance.

Prefer a suitable existing capability. In the handoff record the searches,
what you reused or why a local implementation was needed. One line is
enough. Repeat for a new need or compiler change. A search never authorizes
adding a dependency or changing the toolchain.

## Development privacy

Use independently invented examples only. Never search, open or process
real or scrubbed material, private run artifacts or blind evaluation sets
in a development session. Scope searches to known project files. Keep
these materials out of every checkout, including ignored folders, and
out of diagnostics, agent conversations, handoffs and tickets. If you
encounter them, stop the affected work, quote nothing and notify the
owner privately with only the kind of location. Never include paths,
identifiers or excerpts.

## Documentation and skills

For ordinary prose and skill instructions alone, skip implementation
checks, clean builds and test suites. Review changed commands, paths and
claims against their sources. Keep documentation-specific checks.
Treat executable examples, generated inputs, dependencies and changes
to how checks run according to the behavior they affect. For mixed edits,
apply the implementation rules to the affected code.
