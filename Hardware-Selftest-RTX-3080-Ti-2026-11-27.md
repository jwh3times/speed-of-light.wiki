# Write self-test on the RTX 3080 Ti (2026-11-27)

For [#14](https://github.com/jwh3times/speed-of-light/issues/14). The issue holds why a human is needed, the prerequisites, and what counts as done; this page holds the steps.

## Steps

1. Close Afterburner, Fan Control and other tuning tools. Run `sol probe` and confirm it lists no conflicting tools.
2. `sol doctor -o report.json` (read-only).
3. In an elevated terminal: `sol selftest --write`. It moves each control for a few seconds (power −10 %, core +15 MHz, memory +50 MHz, fans 60 %), reads it back, and restores the original. Save the full output.
4. Run `sol probe` again and check that the card is back at stock: default power limit, offsets 0, fans on firmware auto.
5. Open a hardware report (issue template `hardware-report.yml`) with `report.json` and the self-test output.
6. On a branch, paste the entries the self-test printed into `compat/matrix.toml`. Set `evidence` to the report's URL, run `cargo test -p sol-core`, then `/open-pr`.

A `NotEnforced` or `Failed` result is a valid outcome too. Record it as a `broken` entry whose `note` says what happened.

## How to verify completion

- A `hardware-report` issue holds the doctor report and the self-test output for this card.
- `compat/matrix.toml` on `main` has an entry (`verified` or `broken`) for `power_limit`, `clock_offset` and `fan_control` on this card and driver, each pointing at that report.
- The README status note no longer says that no write is verified on any driver (if any feature verified).

Then record the outcome on [#14](https://github.com/jwh3times/speed-of-light/issues/14) and close it, and mark it done on [human-todo](human-todo).
