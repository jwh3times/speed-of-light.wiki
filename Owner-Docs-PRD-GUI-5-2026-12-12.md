# Owner-only docs: PRD GUI-5 after #107 (2026-12-12)

For [#116](https://github.com/jwh3times/speed-of-light/issues/116), from [#107](https://github.com/jwh3times/speed-of-light/issues/107). `docs/PRD.md` is yours to edit. Its GUI-5 row says the tray menu can't be opened from the keyboard. #107 was closed as not reproducible: with the icon reached by Win+B and the arrow keys, Shift+F10 opens the tray menu, and Enter opens the window, as a left click does. The smoke check's step 36 had expected Enter to open the menu ([GUI smoke check](GUI-Smoke-Check-2026-12-08), corrected in PR #117).

## Steps

1. Update `main` and branch (or reuse the branch for [#112](https://github.com/jwh3times/speed-of-light/issues/112) and [#79](https://github.com/jwh3times/speed-of-light/issues/79)):

   ```powershell
   git switch main
   git pull
   git switch -c docs/116-prd-gui-5
   ```

2. In `docs/PRD.md`, find the `| GUI-5 |` row. Its status reads `In part: the window passes the GUI accessibility pass, Narrator and high contrast included (#69, #72); the tray menu can't be opened from the keyboard (#107)`. Drop the tray clause. Whether GUI-5 then reads `Done` is your call; for example: `Done: the window passes the GUI accessibility pass, Narrator and high contrast included (#69, #72), and the tray opens by keyboard (#107)`.
3. Check the docs: `node scripts/check-docs.mjs`. Expect it to pass.
4. Commit, then open a docs-only PR with `/open-pr` (or by hand, its body opening with `Closes #116`).

## Done when

The GUI-5 row no longer says the tray menu can't be opened from the keyboard, the docs check passes, and the PR is merged. Record the PR's number as a comment on [#116](https://github.com/jwh3times/speed-of-light/issues/116).
