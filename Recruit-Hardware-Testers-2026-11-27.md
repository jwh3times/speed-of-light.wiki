# Recruit hardware testers (2026-11-27)

For [#15](https://github.com/jwh3times/speed-of-light/issues/15). The issue holds why a human is needed, the prerequisites, and what counts as done; this page holds the steps.

## Steps

1. Choose where to ask (forums, subreddits, Discord servers; the maintainer decides).
2. Post a request that links the README's *Help verify your GPU* section and the hardware-report template.
3. Triage each report as it arrives (`hardware-report` and `needs-triage` labels; see `docs/agents/issue-tracker.md`) and turn its self-test output into matrix entries.

## How to verify completion

- At least one `hardware-report` issue with self-test output exists for each of Turing, Ada, Blackwell and a laptop GPU.

Then record the outcome on [#15](https://github.com/jwh3times/speed-of-light/issues/15) and close it, and mark it done on [human-todo](human-todo).
