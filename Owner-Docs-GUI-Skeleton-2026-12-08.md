# Owner-only docs for the GUI skeleton (2026-12-08)

For [#73](https://github.com/jwh3times/speed-of-light/issues/73), from [#64](https://github.com/jwh3times/speed-of-light/issues/64), [#65](https://github.com/jwh3times/speed-of-light/issues/65), [#66](https://github.com/jwh3times/speed-of-light/issues/66), [#67](https://github.com/jwh3times/speed-of-light/issues/67) and [#68](https://github.com/jwh3times/speed-of-light/issues/68), the first five tickets of spec [#23](https://github.com/jwh3times/speed-of-light/issues/23). #64 adds `sol-gui.exe`, the tray client with a dashboard; #65 adds its tuning panel, item-by-item apply results and Return to stock; #66 adds the fan-curve editor; #67 adds the profile manager and the elevated actions; #68 adds the history graphs. `docs/PRD.md` is owner-only, so the agent didn't edit it.

**Access needed:** write access to the repository. This is a docs-only change, which the flow exempts from needing an issue.

## Steps

1. The first four PRs have merged (#64 in v0.5.0, #65 in v0.6.0, #66 in v0.8.0, #67 in v0.9.0); the MON-6 and GUI-4 rows wait for #68's PR, which is released as v0.10.0 when it merges. Branch from an up-to-date `main`: `git switch main`, `git pull`, `git switch -c docs/gui-prd-statuses`. The edits for [#79](Owner-Docs-Set-Startup-Profile-2026-12-08) can go in the same branch.
2. In `docs/PRD.md` §7.8, change the Status column of these rows. The text below is a suggestion; use the wording the PRD's other rows use for done and partial items.

   | ID | Now | Suggested |
   | --- | --- | --- |
   | GUI-1 | Planned (M2) | Done: `sol-gui` runs unelevated and talks to the service only over the pipe (#64) |
   | GUI-2 | Planned (M2) | Done: the dashboard (#64), the tuning panel for the power limit and clock offsets, with named profile drafts saved as TOML (#65), the drag-the-points fan curve editor with its Advanced tuning section (#66, merged in v0.8.0), and the profile manager: create, rename, duplicate, delete and apply, the tray's *Apply profile* menu, and *Use at startup* / *Clear* through one administrator prompt (#67, merged in v0.9.0) |
   | GUI-3 | Planned (M2) | Done: every item of an apply or a return to stock is shown with its outcome and a plain-language explanation; Not enforced shows the value set and the one read back, and Blocked says whether the item is unverified (with a one-shot Apply anyway) or known broken (#65) |
   | GUI-4 | Planned (M2) | In part: the tray icon and close-to-tray, which destroys the webview (#64), and Return to stock in the tray menu (#65). Zero GPU usage when hidden was measured on this build by #68: with the window closed, 0 % GPU in all 78 samples over an hour on 2 simulated GPUs, and 6.5 to 7.0 MiB private memory with an hour of history buffered. Done once #68's PR merges, if you agree the measurement covers it |
   | GUI-5 | Planned | In part: forced-colours styles, visible focus and a polite live region (#64), and the tuning panel's labelled controls, modal questions with Cancel focused, and announced apply results (#65). A Narrator pass is in [#72](https://github.com/jwh3times/speed-of-light/issues/72), and the audit is #23's last ticket |

3. Change MON-6 (§7.1 Monitoring) from `Planned (M2)` to, for example: `Done: the GUI's History tab graphs each GPU's last hour (temperature, clocks, power, utilization and each fan's duty), recorded once a second from the GUI's start, even in the tray; a missing reading is a gap, never zero (#68)`. Only once #68's PR has merged.
4. Optional: `ROADMAP.md`'s "GUI" item stays unticked, since #23 isn't finished. You can add a sub-line naming what has landed, or leave it.
5. Run `node scripts/check-docs.mjs`, commit, push, and open the PR.

## Done when

`docs/PRD.md` on `main` shows the statuses above, or a comment on [#73](https://github.com/jwh3times/speed-of-light/issues/73) says why they stay as they are. Then mark this page done in [human-todo](human-todo).
