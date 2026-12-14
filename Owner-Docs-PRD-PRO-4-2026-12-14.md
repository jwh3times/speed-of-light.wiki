# Owner-only docs: PRD PRO-4 after app rules (2026-12-14)

For [#133](https://github.com/jwh3times/speed-of-light/issues/133), from [#19](https://github.com/jwh3times/speed-of-light/issues/19) (ADR 0007, `docs/adr/0007-the-gui-switches-profiles-for-applications.md`). `docs/PRD.md` is yours to edit. With #19 merged, the tray GUI switches profiles for applications (app rules). Hotkeys, the other half of PRO-4, are [#130](https://github.com/jwh3times/speed-of-light/issues/130). The PRD still lists PRO-4 as one planned requirement. The text below is a suggestion. Change it as you like.

## Steps

1. Update `main` and branch (or reuse a branch for [#79](https://github.com/jwh3times/speed-of-light/issues/79), [#112](https://github.com/jwh3times/speed-of-light/issues/112), [#116](https://github.com/jwh3times/speed-of-light/issues/116) or [#127](https://github.com/jwh3times/speed-of-light/issues/127), which edit the same file):

   ```powershell
   git switch main
   git pull
   git switch -c docs/133-prd-pro-4
   ```

2. In `docs/PRD.md`, find the `| PRO-4 |` row: `| PRO-4 | Hotkeys and per-application profiles (switch on game launch) | P1 | Planned |`. Split it in two. For example:

   ```markdown
   | PRO-4 | Per-application profiles (switch on game launch) | P1 | Done: app rules in the tray GUI apply an application's profile while it runs and return to the earlier one when it exits (#19, ADR 0007) |
   | PRO-6 | Hotkeys: apply a profile, return to stock, turn automatic switching on and off | P1 | Planned (#130) |
   ```

   Pick another number for hotkeys if you prefer, or keep both halves in PRO-4 with a status that says which half is done.

3. Optionally, where the PRD's M3 row lists "per-app profiles", note that they landed early (in 0.13.0, before M1 closed).

4. Check the docs: `node scripts/check-docs.mjs`. Expect it to pass.

5. Commit, then open a docs-only PR with `/open-pr` (or by hand, its body opening with `Closes #133`).

## Done when

The PR is merged, PRD PRO-4 says per-application profiles are done and hotkeys are still planned, and the docs check passes. Record the PR's number as a comment on [#133](https://github.com/jwh3times/speed-of-light/issues/133), or say there why the PRD stays as it is.
