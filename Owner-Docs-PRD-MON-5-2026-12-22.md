# Owner-only docs: PRD MON-5 after sol record (2026-12-22)

For [#205](https://github.com/jwh3times/speed-of-light/issues/205), found by the docs refresh for [PR #204](https://github.com/jwh3times/speed-of-light/pull/204). `docs/PRD.md` is yours to edit. It lists MON-5, "Logging to CSV/JSON with a configurable interval", as Planned. `sol record` ([#20](https://github.com/jwh3times/speed-of-light/issues/20)) now writes JSON at an interval you set, but it was built for fault reports: no CSV, sealed and redacted files, and the CLI only. The options are in #205. The text below is a suggestion. Change it as you like.

## Steps

1. Pick an option in [#205](https://github.com/jwh3times/speed-of-light/issues/205) and record it there as a comment. If MON-5 stays Planned with its wording unchanged, close #205: nothing below is needed.

2. Update `main` and branch (or reuse a branch for [#79](https://github.com/jwh3times/speed-of-light/issues/79), [#112](https://github.com/jwh3times/speed-of-light/issues/112), [#116](https://github.com/jwh3times/speed-of-light/issues/116), [#127](https://github.com/jwh3times/speed-of-light/issues/127) or [#133](https://github.com/jwh3times/speed-of-light/issues/133), which edit the same file):

   ```powershell
   git switch main
   git pull
   git switch -c docs/205-prd-mon-5
   ```

3. In `docs/PRD.md`, find the `| MON-5 |` row: `| MON-5 | Logging to CSV/JSON with a configurable interval | P1 | Planned |`.

   For **in part**, for example:

   ```markdown
   | MON-5 | Logging to CSV/JSON with a configurable interval | P1 | In part: `sol record` writes JSON at a set interval (#20); CSV, and logging from the service or the GUI, are planned |
   ```

   For **done**, change the requirement as well, since there is no CSV:

   ```markdown
   | MON-5 | Logging to JSON with a configurable interval | P1 | Done: `sol record`, with `--interval-ms` and `--continuous` (#20) |
   ```

4. In `README.md`, make the Monitoring row under *Features* agree. For **in part**, add `sol record`'s JSON recordings to *Now* and keep "logging" in *Planned* with what is left. For **done**, move logging from *Planned* to *Now*.

5. For **in part**, open an issue for what is left (CSV, and logging from the service or the GUI).

6. Check the docs: `node scripts/check-docs.mjs`. Expect it to pass.

7. Commit, then open a docs-only PR with `/open-pr` (or by hand, its body opening with `Closes #205`).

## Done when

The decision is a comment on [#205](https://github.com/jwh3times/speed-of-light/issues/205), the PRD and the README's Monitoring row agree with it, and the docs check passes.
