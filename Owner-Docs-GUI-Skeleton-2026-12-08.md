# Owner-only docs for the GUI skeleton (2026-12-08)

For [#73](https://github.com/jwh3times/speed-of-light/issues/73), from [#64](https://github.com/jwh3times/speed-of-light/issues/64), the first ticket of spec [#23](https://github.com/jwh3times/speed-of-light/issues/23). #64 adds `sol-gui.exe`, the tray client with a read-only dashboard. `docs/PRD.md` is owner-only, so the agent didn't edit it.

**Access needed:** write access to the repository. This is a docs-only change, which the flow exempts from needing an issue.

## Steps

1. Wait for the #64 PR to merge, then branch from an up-to-date `main`: `git switch main`, `git pull`, `git switch -c docs/gui-prd-statuses`.
2. In `docs/PRD.md` §7.8, change the Status column of these rows. The text below is a suggestion; use the wording the PRD's other rows use for done and partial items.

   | ID | Now | Suggested |
   | --- | --- | --- |
   | GUI-1 | Planned (M2) | Done: `sol-gui` runs unelevated and talks to the service only over the pipe (#64) |
   | GUI-2 | Planned (M2) | In part: the dashboard (#64). The tuning panel, fan curve editor and profile manager are still planned (#23) |
   | GUI-4 | Planned (M2) | In part: the tray icon and close-to-tray, which destroys the webview (#64). Zero GPU usage when hidden was measured on #22's Tauri spike (0 % in every sample), not yet on this build; the history-graphs ticket (#68) re-measures the footprint. Your call whether that counts as done |
   | GUI-5 | Planned | In part: forced-colours styles, visible focus and a polite live region (#64). A Narrator pass is in [#72](https://github.com/jwh3times/speed-of-light/issues/72), and the audit is #23's last ticket |

3. Leave GUI-3 and MON-6 as they are: neither is in #64.
4. Optional: `ROADMAP.md`'s "GUI" item stays unticked, since #23 isn't finished. You can add a sub-line naming the skeleton, or leave it.
5. Run `node scripts/check-docs.mjs`, commit, push, and open the PR.

## Done when

`docs/PRD.md` on `main` shows the statuses above, or a comment on [#73](https://github.com/jwh3times/speed-of-light/issues/73) says why they stay as they are. Then mark this page done in [human-todo](human-todo).
