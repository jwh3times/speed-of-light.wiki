# App icon scaling check (2026-12-18)

For [#167](https://github.com/jwh3times/speed-of-light/issues/167), from [#163](https://github.com/jwh3times/speed-of-light/issues/163) (part of [#162](https://github.com/jwh3times/speed-of-light/issues/162)). The GUI's icon is now the brand kit's "split S", generated from two masters: the **micro tile** (the S's tips joined, no cuts) for the 16, 20 and 24 px frames, and the **full tile** (with the two cuts at the S's ends) for 32 px and up. The tests check the `.ico`'s frames and the build embeds them. This check covers what only a person can see: that Windows picks a sensible frame at each display scale and that the icon reads well on light and dark taskbars.

It uses a **console service on one simulated GPU**: nothing here writes to your real GPU, so other tuning tools can stay open, and nothing is installed.

**Access needed:** an ordinary (unelevated) PowerShell terminal, and Windows Settings. Changing the display scale may ask you to sign out for some apps; the GUI is restarted for each scale below, so it doesn't matter for it.

## Steps

1. **Get a build with the new icon.** Use the first release that contains #163, or build the branch before it merges:

   ```powershell
   git fetch origin
   git switch feat/163-brand-kit   # or main, once #163 has merged
   cargo build --release -p sol-gui -p sol-service
   $env:Path = "$PWD\target\release;$env:Path"
   ```

   With a release zip instead, check its hash against `SHA256SUMS.txt`, unzip it, `cd` into its folder and run `$env:Path = "$PWD;$env:Path"`.

2. **Start the service and the GUI** (two terminals, or the service in a second tab):

   ```powershell
   sol-service run --simulate 1 --pipe \\.\pipe\sol-icon   # terminal 1
   sol-gui --pipe \\.\pipe\sol-icon                        # terminal 2
   ```

   If the taskbar still shows the old gauge icon, Windows has cached it for that path. Quit the GUI, run `ie4uinit.exe -show`, and start it again. If it is still the old icon, copy `sol-gui.exe` into a new folder and run it from there. (Not verified here which of the two your Windows build needs.)

3. **Check each combination.** For each display scale, **100 %, 125 %, 150 % and 200 %** (Settings > System > Display > Scale), and each taskbar theme, **Light and Dark** (Settings > Personalization > Colors > *Choose your mode*, or *Custom* > *Choose your default Windows mode*), restart the GUI (quit it from the tray, then step 2's `sol-gui` command) and look at:
   - the **taskbar button**,
   - the **window's title bar** icon (top left of the GUI window),
   - **Alt+Tab**,
   - the **tray icon** (it may be in the overflow flyout, the `^` by the clock).

   Expected at every combination:
   - the icon is the orange rounded tile with the dark split S, not the old gauge;
   - edges are sharp, with no blur or a smaller icon padded inside a bigger one;
   - where Windows uses a small frame (the tray and title bar at 100 % to 150 %, the taskbar at 100 %), the S is solid, with its tips joined; at 200 % the same places may show the full tile, with its two cuts, and that's right too;
   - the tile stands out from both the light and the dark taskbar.

   Your monitor's scale may make some values unavailable; check the ones it offers and note the rest.

4. **Optional: Explorer.** In the build's folder, view `sol-gui.exe` as *Small icons*, *Medium icons* and *Extra large icons*. Expected: the same tile, sharp at each size.

5. **Record the result.** Comment on the issue with a table of scale × theme, pass or fail. For any failure, attach a screenshot and say which place (taskbar, title bar, Alt+Tab, tray) and which scale. A failure becomes a `bug` issue linked from the comment.

6. **Clean up.** Quit the GUI from the tray, stop the service with Ctrl+C, and put your display scale and colour mode back.

## Done when

All four scales (or every one your monitor offers) pass on both the light and the dark taskbar, recorded in a comment on the issue, or each failure is filed as a `bug` issue.
