# Who may send writing requests over the pipe (2026-11-27)

For [#34](https://github.com/jwh3times/speed-of-light/issues/34). The issue holds why a human is needed, the prerequisites, the options and their consequences, and what counts as done; this page holds the steps.

## Steps

1. Read the options and their consequences in [#34](https://github.com/jwh3times/speed-of-light/issues/34).
2. Weigh them against the GUI: an unelevated client (PRD GUI-1) only works with the first option.
3. Record the decision in a comment on #34. If it changes INT-2, also record it as an ADR in `docs/adr/` (the next free number there).
4. If writes will need an administrator token or a group, file a `ready-for-agent` spec issue for the change. It touches `sol-ipc`'s pipe and the service's request handling, and needs a `PROTOCOL_VERSION` decision.
5. Update the INT-2 row in `docs/PRD.md` and the pipe bullet in `SECURITY.md` (both owner-only) to say what was decided.

## How to verify completion

- The decision is recorded (as an ADR in `docs/adr/` if it changes INT-2), and PRD INT-2 says what it is.

Then record the outcome on [#34](https://github.com/jwh3times/speed-of-light/issues/34) and close it, and mark it done on [human-todo](human-todo).
