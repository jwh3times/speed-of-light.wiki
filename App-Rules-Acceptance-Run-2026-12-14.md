# App rules acceptance run (2026-12-14)

For [#132](https://github.com/jwh3times/speed-of-light/issues/132), from [#19](https://github.com/jwh3times/speed-of-light/issues/19) (ADR 0007). While the tray GUI runs, an application with an app rule gets its profile when it starts, and the GPUs go back to what they had when it exits. The hermetic tests drive the GUI core against a simulated service. This run checks what they can't: the real process snapshot, the tray's *Automatic switching* item, the *App rules* section on the Profiles tab, and quitting from the tray.

It uses a **console service on one simulated GPU** and Notepad and Character Map as the "games": nothing here writes to your real GPU, so other tuning tools can stay open, and nothing is installed. The simulated GPU's stock power limit is 320 W.

**Access needed:** two ordinary (unelevated) PowerShell terminals, called **Service** and **GUI** below. Pass `--pipe` from PowerShell, not Git Bash, which mangles the backslashes.

Exact wording may differ slightly from the text below. A step passes when it says the same thing.

## Steps

1. **Get a build with app rules.** Use the first `v0.13.*` release (the #19 PR's merge) or later. Download its `speed-of-light-v0.13.<n>-windows-x64.zip` and `SHA256SUMS.txt` into one folder, then in **both** terminals:

   ```powershell
   cd <that folder>
   (Get-FileHash .\speed-of-light-v0.13.<n>-windows-x64.zip -Algorithm SHA256).Hash.ToLower()   # once: compare with SHA256SUMS.txt
   Expand-Archive .\speed-of-light-v0.13.<n>-windows-x64.zip -DestinationPath .              # once
   cd .\speed-of-light-v0.13.<n>-windows-x64
   $env:Path = "$PWD;$env:Path"
   sol --version   # sol 0.13.<n>
   ```

   Or build `main` instead: `git switch main`, `git pull`, `cargo build --release`, then `$env:Path = "$PWD\target\release;$env:Path"` in both terminals.

2. **Two test profiles.** In **GUI**, write them into your profile folder (this keeps any profiles you already have):

   ```powershell
   $p = "$env:APPDATA\SpeedOfLight\profiles"
   New-Item -ItemType Directory -Force $p | Out-Null
   Set-Content "$p\acceptance-game.toml" "schema = 1`nname = `"acceptance-game`"`n`n[power]`npercent = 105`n"
   Set-Content "$p\acceptance-desk.toml" "schema = 1`nname = `"acceptance-desk`"`n`n[power]`npercent = 80`n"
   ```

   If `%APPDATA%\SpeedOfLight\app-rules.toml` already exists, copy it aside first and put it back in step 13.

3. **Start the service and the GUI.**

   ```powershell
   # Service:
   sol-service run --simulate 1 --pipe \\.\pipe\sol-accept
   # GUI:
   sol-gui --pipe \\.\pipe\sol-accept
   ```

   Expected: the GUI's dashboard shows one simulated GPU. On the **Profiles** tab, the *App rules* section at the bottom says *No app rules yet.*, and *Automatic switching* is ticked. Right-click the tray icon (it may be in the overflow flyout): the menu has a ticked **Automatic switching** between **Return to stock** and **Quit**.

4. **Apply the desk profile.** On the Profiles tab, click **Apply** on `acceptance-desk`. Expected: the dashboard's active profile is `acceptance-desk`, and `sol --pipe \\.\pipe\sol-accept status` in another ordinary terminal shows a power limit of 256 W.

5. **Add a rule from the running applications.** Start Notepad. In *App rules*, click the **Application** box: the list offers `Notepad.exe` (and other running `.exe` names, never one that already has a rule). Pick it, choose `acceptance-game` under **Profile**, and click **Add**. Expected, within 2 seconds:
   - the rule is listed with a **Switched now** badge, and the box empties;
   - the status line reads `acceptance-desk → Notepad.exe: acceptance-game`;
   - hovering the tray icon shows that line as the tooltip's second line;
   - the dashboard's active profile is `acceptance-game` (336 W in `sol status`).

6. **Exit switches back.** Close Notepad. Expected within 2 seconds: the active profile is `acceptance-desk` again (256 W), and the switching line is gone.

7. **A change by hand wins.** Start Notepad again (it switches to `acceptance-game`). Then, from the tray menu, click **Return to stock**. Expected: the status line reads `Automatic switching stepped aside: you returned to stock by hand, so it stays when Notepad.exe exits.` Close Notepad: the GPU stays at stock (320 W).

8. **Browse for an application; the most recent launch wins.** Click the **Browse** file picker next to the Application box, choose `C:\Windows\System32\charmap.exe` (Character Map), and add it with `acceptance-desk`. The box takes the file's name only. Start Notepad, wait for the switch to `acceptance-game`, then start Character Map (`charmap` in the Run box). Expected: its profile takes over (`... → charmap.exe: acceptance-desk`, 256 W). Close Character Map: back to `acceptance-game` for Notepad. Close Notepad: back to stock, which was in effect before.

9. **The toggle.** Start Notepad (switched). Untick **Automatic switching** in the tray menu. Expected: back to stock at once, the Profiles tab's checkbox is unticked too, and `app-rules.toml` contains `switching = false`. Close and restart the GUI (step 3's GUI command): the toggle is still off and nothing switches while Notepad runs. Tick it on the Profiles tab: Notepad's profile is applied straight away.

10. **Quitting switches back.** With Notepad still running and switched, choose **Quit** from the tray menu. Expected: the GUI exits, and `sol --pipe \\.\pipe\sol-accept status` shows stock (320 W), not `acceptance-game`.

11. **A broken rules file is never saved over.** Open `%APPDATA%\SpeedOfLight\app-rules.toml` in an editor, add a line `colour = "red"` at the top, and save. Start the GUI again. Expected: the *App rules* section shows `app-rules.toml can't be read: ...`, the toggle is disabled, and **Add** is greyed out. The file still has your `colour` line. Remove the line: within 2 seconds the rules come back.

12. **Accessibility of the new controls.** `docs/testing.md`'s *GUI accessibility pass* is rerun when the GUI's screens or tray change. With the rules from step 8 still in the file, check just the new parts:
    - **Keyboard, no mouse.** On the Profiles tab, Tab reaches *Automatic switching*, then each rule's profile picker and **Remove**, then the Application box, Browse, Profile and **Add**, all with a visible focus ring. Typing `notepad.exe` in the Application box and pressing Enter adds the rule. After a rule's profile is changed, the focus stays on that row's profile picker. After **Remove**, it is on the next rule's profile picker, or the one before when the last rule went, or the Application box when none is left, never the top of the window.
    - **Narrator** (Ctrl+Win+Enter). Each rule is read as a group named by its application. The **Switched now** badge and a missing-profile warning are read. The checkbox reads as *Automatic switching*, checked or not.
    - **High contrast** (Left Alt+Left Shift+Print Screen). The section, its warning text and the badge stay readable.
    - **Tray.** With the tray menu open by keyboard (Win+B, the arrow keys to the icon, Shift+F10), the arrow keys reach **Automatic switching**, and Enter toggles it.

13. **Clean up.** Stop the service with Ctrl+C in **Service**, quit the GUI, then delete the two test profiles and the rules file (or put your own rules file back):

    ```powershell
    Remove-Item "$env:APPDATA\SpeedOfLight\profiles\acceptance-*.toml"
    Remove-Item "$env:APPDATA\SpeedOfLight\app-rules.toml"
    ```

## Done when

Every step passed. Record the result as a comment on [#132](https://github.com/jwh3times/speed-of-light/issues/132), with any failures; each failure becomes a `bug` issue.

## If something goes wrong

- Nothing switches within a few seconds: check the status line. `Automatic switching is waiting: ...` means the GUI can't reach the service (check both used the same `--pipe`). `Automatic switching is paused: the crash guard tripped ...` means a test profile hung a previous run: click **Clear** on the dashboard's banner.
- The GPU is left on a test profile: run `sol --pipe \\.\pipe\sol-accept reset`, or stop the console service. It is simulated, so nothing real changed.
