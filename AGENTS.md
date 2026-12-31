# Working on Delegation

Use a branch and one checkout per writer. In `.` run `blood --version`.
Read the matching installed release's `share/skill/SKILL.md` after checking
its `.version`. Use the active compiler's guides if it is missing. Leave
toolchain upgrades to the coordinator. Read the [local skill](.agents/skills/delegation/SKILL.md).

Use Blood for implementation and tests. Use invented material only.
Demonstrate a failing case before fixing it. Keep failing seeds and
check unchanged state on refusal. Run `blood check`, `blood test` and
`blood lint` before committing. Record compiler, checks and limitations.
