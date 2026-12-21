# Owner-only docs: PRD GUI-2 after the #106 fix (2026-12-12)

For [#112](https://github.com/jwh3times/speed-of-light/issues/112), from [#106](https://github.com/jwh3times/speed-of-light/issues/106). `docs/PRD.md` is yours to edit. Its GUI-2 row still notes that the startup profile the GUI shows lags a change until the service restarts. The #106 fix removes that lag, so once it merges the note is out of date.

**To do.** The #106 fix shipped in [#113](https://github.com/jwh3times/speed-of-light/pull/113) with v0.11.0. The owner can now remove the lag note from GUI-2.

## Steps

1. Update `main` and branch:

   ```powershell
   git switch main
   git pull
   git switch -c docs/112-prd-gui-2
   ```

2. In `docs/PRD.md`, find the `| GUI-2 |` row. Its status reads `Done (#64 to #67). The startup profile it shows lags a change until the service restarts (#106)`. Replace it with, for example, `Done (#64 to #67; the startup profile lag fixed in #106)`.
3. Check the docs: `node scripts/check-docs.mjs`. Expect it to pass.
4. Commit, then open a docs-only PR with `/open-pr` (or by hand, its body opening with `Closes #112`). This can share a PR with [#79](https://github.com/jwh3times/speed-of-light/issues/79).

## Done when

The GUI-2 row no longer says the startup profile lags until a restart, the docs check passes, and the PR is merged. Record the PR's number as a comment on [#112](https://github.com/jwh3times/speed-of-light/issues/112).
