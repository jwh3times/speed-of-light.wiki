# GUI smoke check (2026-12-08)

For [#72](https://github.com/jwh3times/speed-of-light/issues/72), from [#64](https://github.com/jwh3times/speed-of-light/issues/64) (the tray and the dashboard, steps 1 to 12) [#65](https://github.com/jwh3times/speed-of-light/issues/65) (the tuning panel, steps 13 to 18) [#66](https://github.com/jwh3times/speed-of-light/issues/66) (the fan-curve editor, steps 19 to 24) and [#67](https://github.com/jwh3times/speed-of-light/issues/67) (the profile manager and the elevated actions, steps 25 to 31) and [#68](https://github.com/jwh3times/speed-of-light/issues/68) (the history graphs, steps 32 to 35) and [#69](https://github.com/jwh3times/speed-of-light/issues/69) (the accessibility pass, steps 36 to 38). The GUI core has automated tests, but nothing tests the tray, the window as drawn, or Narrator. This page walks through them.

It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open. Every step runs in an ordinary (not elevated) PowerShell terminal, except optional step 10, the User Account Control prompts in steps 29 to 31, and their clean-up.

Exact wording may differ slightly from the text below. A step passes when the screen says the same thing.

## Steps

1. **Get a build.** #65 merged in v0.6.0, #66 in v0.8.0, #67 in v0.9.0 and #68 in v0.10.0 (their branches are gone), so build `main`.

   ```powershell
   cd C:\dev\speed-of-light
   git switch main; git pull
   cargo build --release -p sol-gui -p sol-service -p sol-cli
   $env:Path = "$PWD\target\release;$env:Path"
   sol-gui --version   # sol-gui 0.10.0 or later
   ```

   A release zip, [v0.10.3](https://github.com/jwh3times/speed-of-light/releases/tag/v0.10.3) or later, works the same way: unzip it, `cd` into its folder, and put that folder on `$env:Path`.

2. **Start a console service with simulated GPUs** in its own terminal, and leave it running:

   ```powershell
   sol-service run --simulate 2 --state-dir $env:TEMP\sol-gui-smoke --pipe \\.\pipe\sol-gui-smoke
   ```

3. **Start the GUI on that pipe** from a second terminal:

   ```powershell
   sol-gui --pipe \\.\pipe\sol-gui-smoke
   ```

   Expect a Speed of Light icon in the notification area. It may be hidden under the **^** overflow arrow; drag it out to keep it visible.

4. **The tray.**
   - Hover over the icon. The tooltip reads `Speed of Light`, then one line per GPU: `Simulated GPU …: <temperature> °C, firmware control`.
   - Right-click it. The menu has **Open Speed of Light**, **Apply profile** (a submenu of your saved profiles, or a greyed-out `No saved profiles`), **Return to stock** and **Quit**.
   - Click **Open Speed of Light**, or left-click the icon. The window opens.

5. **The dashboard shows every field.** For each simulated GPU, check that the card shows:
   - its readings: Temperature, Core clock, Memory clock, Power draw, Power limit, GPU utilization, Memory controller, VRAM, one line per fan and the P-state;
   - **Limited by**, **Fan mode** (`firmware control`) and **Active profile** (`none`).

   Below the cards: **Startup profile**: `none`, "None set: the GPUs start at stock." Under **Backends**, the simulated backend reads `OK`. The readings change about once a second.

6. **Close to the tray, and a single instance.**
   - Close the window with its **X**. The tray icon stays. In Task Manager, **Speed of Light** has no `msedgewebview2.exe` children left under it.
   - Run `sol-gui --pipe \\.\pipe\sol-gui-smoke` again. No second icon appears, and the first instance's window opens.

7. **The service goes away, then comes back.**
   - Stop the service in its terminal with **Ctrl+C**.
   - Within a second or two, the window shows a banner, `Nothing is serving \\.\pipe\sol-gui-smoke.`, with the `sol-service run --pipe …` command to fix it. The GPU cards are gone. The tooltip's second line reads the same as the banner.
   - Start the service again (step 2). The banner goes and the cards come back.

8. **A tripped crash guard, and Clear.**
   - Quit the GUI from its tray menu, and stop the service.
   - Write a profile and start the service with it, with the shortest stability window:

     ```powershell
     New-Item -ItemType Directory -Force $env:TEMP\sol-gui-smoke | Out-Null
     Set-Content $env:TEMP\sol-gui-smoke\oc.toml "schema = 1`nname = `"smoke`"`n[power]`npercent = 90"
     sol-service run --simulate 2 --state-dir $env:TEMP\sol-gui-smoke --pipe \\.\pipe\sol-gui-smoke --stability-secs 30 --startup-profile $env:TEMP\sol-gui-smoke\oc.toml
     ```

   - Within 30 seconds, from the other terminal, kill it the hard way, as a crash would: `Stop-Process -Name sol-service -Force`.
   - Start it again with the same command, and start the GUI (step 3).
   - Expect a banner: `The crash guard tripped: profile "smoke" didn't survive its stability window, so it wasn't applied again.` The tooltip's first line ends in `: crash guard tripped`. **Startup profile** reads `Not applied at this start: …`, naming the crash guard.
   - Click **Clear**. The banner goes.
   - Run `sol --pipe \\.\pipe\sol-gui-smoke guard`. It prints `clear`.

   If the guard didn't trip, the kill came after the 30 seconds were up: try again, faster.

9. **Light, dark and high contrast.** With the window open:
   - In **Settings > Personalization > Colors**, switch **Choose your mode** between **Light** and **Dark**. The window follows, and all its text stays readable.
   - In **Settings > Accessibility > Contrast themes**, apply **Night sky**, then **Desert**. Banners, buttons and the focus ring stay visible and use the theme's colours. Set it back to **None** afterwards.

10. **Optional: the stopped-service banner.** This needs an elevated terminal (right-click PowerShell, then **Run as administrator**), and it registers a service on your machine. Use the build from step 1:

    ```powershell
    sol-service install --simulate 1
    sc.exe stop SpeedOfLight
    ```

    In an ordinary terminal, start `sol-gui` with no `--pipe`. Expect the banner `The Speed of Light service is installed but stopped.`, with the `sc start SpeedOfLight` fix. Run `sc.exe start SpeedOfLight` elevated, and the dashboard comes back. Then clean up, elevated: `sol-service uninstall`. Afterwards `sol-gui`, started with no `--pipe`, says `The Speed of Light service isn't installed.`, with the install command.

11. **Optional: a service from another release.** Download the [v0.3.11 release](https://github.com/jwh3times/speed-of-light/releases/tag/v0.3.11) zip, whose service speaks protocol 2, and unzip it. Run its service on the smoke pipe with `.\sol-service.exe run --simulate 1 --pipe \\.\pipe\sol-gui-smoke`. Point this build's GUI at it (step 3). Expect `The service and this GUI come from different releases.`, with the install command and `(The service said: …)` quoting its refusal. No GPU card appears.

12. **Narrator.** Turn it on with **Ctrl+Win+Enter**, then open the window.
    - **Tab** moves through the controls in reading order, and the focus ring is visible on each.
    - Narrator reads the heading, each GPU card's name and each reading as a label and value.
    - Repeat step 7 with Narrator on. It announces the banner once, and the return to `Connected to the service.` once. It doesn't read every changing temperature.
    - With a tripped guard (step 8), Narrator reads the banner, and the **Clear** button has a name. After **Clear**, it announces `crash guard cleared`.

    Turn Narrator off with **Ctrl+Win+Enter**.

## The tuning panel (#65)

These steps start from a fresh service and GUI. Quit the GUI from its tray menu, and stop any service still running from the steps above.

13. **Start the service and the GUI, with a profile folder of their own.**
    - First terminal, without `--allow-unverified`, so every write is Blocked as unverified:

      ```powershell
      sol-service run --simulate 2 --state-dir $env:TEMP\sol-gui-smoke --pipe \\.\pipe\sol-gui-smoke
      ```

    - Second terminal. Setting `APPDATA` here keeps the profiles this page saves out of your real profile folder:

      ```powershell
      $env:APPDATA = "$env:TEMP\sol-gui-smoke\appdata"
      sol-gui --pipe \\.\pipe\sol-gui-smoke
      ```

    - Open the window. The header has a **GPU** picker, showing `Simulated GPU 0 (sim:0)`, and a **Return to stock** button. Under it are two tabs, **Dashboard** and **Tuning**. Left and right arrows move between the tabs.

14. **A draft, its sliders, and Blocked.**
    - Open **Tuning**. Type `smoke` in **New profile** and click **Start**. The box empties, and a draft named **smoke** appears, marked `Not saved yet`, targeting only `Simulated GPU 0 (sim:0)`.
    - Each control says where its slider stops: the power limit `From 32 % to 109 %: the driver's range.`, the core offset `From -1000 MHz to +1000 MHz`. Drag a slider past its end, or type a number past it: it stops there.
    - Switch the power limit to watts. The value converts (90 % becomes 288 W), and the bounds read in watts.
    - Set the power limit to 90 % and the core offset to +100 MHz, then click **Apply**. A result box shows `Applied "smoke" in part`, with each item **Blocked** and its explanation, `Not written: the compatibility matrix has no verified entry for this on your driver and card…`.
    - Click **Open the hardware-report guide**. Your browser opens the project's hardware-report form on GitHub. Close it without submitting.

15. **Apply anyway, once.**
    - Click **Apply anyway…**. A dialog titled `Apply anyway?` names the GPU, the items, the driver, and the risk. **Cancel** has the focus: pressing **Enter** cancels and writes nothing.
    - Click **Apply anyway…** again, then **Apply anyway, once**. The result now reads `Applied "smoke"`, `Every item is in effect.` On **Dashboard**, GPU 0's power limit reads 288.0 W.
    - Click **Apply** again. The items come back **Blocked**: the opt-in wasn't remembered.

16. **Return to stock.**
    - With `sim:0` picked, click **Return to stock** in the header, on either tab. It doesn't ask. The result reads `Returned to stock` for `Simulated GPU 0 (sim:0)` only, every item **Applied**. GPU 0's power limit is back to 320.0 W.
    - Repeat steps 14 and 15 to tune GPU 0 again. Then right-click the tray icon and choose **Return to stock**. Both GPUs go back to stock. The window doesn't open, because everything was applied.

17. **Save, a hand-edited file, Close and Quit.**
    - Click **Save**. The draft reads `Saved in smoke.toml`. Open `$env:TEMP\sol-gui-smoke\appdata\SpeedOfLight\profiles\smoke.toml` in Notepad, add the line `# my note` at the top, and save it.
    - Move the core offset slider, and click **Save**. A dialog asks `Overwrite smoke.toml?` and offers **Overwrite**, **Save as copy** and **Cancel**. Choose **Save as copy**. The draft now reads `Saved in smoke (copy).toml`, and `smoke.toml` still holds your note.
    - Move a slider again, and click **Close profile**. A dialog asks `Close smoke without saving?`. Choose **Cancel**: the draft stays.
    - Right-click the tray icon and choose **Quit**. The window opens on `Quit with unsaved changes?`. Choose **Cancel**: the GUI keeps running.

18. **Not enforced, several GPUs, and the themes.**
    - Quit the GUI (step 17's question: **Quit and discard them**), and stop the service. Start the service with GPUs that ignore writes, and the opt-in, so nothing is Blocked:

      ```powershell
      sol-service run --simulate 2 --sim-ignore-writes --allow-unverified --state-dir $env:TEMP\sol-gui-smoke --pipe \\.\pipe\sol-gui-smoke
      ```

    - Put a profile for every GPU in the folder, and start the GUI as in step 13:

      ```powershell
      Set-Content $env:TEMP\sol-gui-smoke\appdata\SpeedOfLight\profiles\every.toml "schema = 1`nname = `"every`"`n[clocks]`ncore_offset_mhz = 100"
      ```

    - On **Tuning**, pick **every** under **Profile**, click **Open**, then **Apply**. A dialog asks `Apply to 2 GPUs?`, naming both. Choose **Apply to all of them**.
    - The result reads `Applied "every" in part`. Each GPU shows **Not enforced**: core offset +100 MHz, `Not in effect: the driver accepted the value but reads back a different one…`, with **Wanted** `+100 MHz` and **Reads back** `+0 MHz`.
    - Repeat step 9's light, dark and contrast-theme changes on this screen, with the result box showing and a dialog open. Everything stays readable, and the focus ring stays visible.
    - With Narrator on (step 12): **Tab** reaches each slider and number box, which are read with their names and values; **Apply** announces the result's title once; and a dialog is read with its title and text when it opens.


## The fan-curve editor (#66)

These steps start from a fresh service and GUI again. Quit the GUI from its tray menu, and stop the service from step 18.

19. **Start the service with the opt-in, so the fans aren't Blocked, and a draft.**
    - First terminal:

      ```powershell
      sol-service run --simulate 2 --allow-unverified --state-dir $env:TEMP\sol-gui-smoke --pipe \\.\pipe\sol-gui-smoke
      ```

    - Second terminal: start the GUI as in step 13. Open **Tuning**, start a new profile named `fans`, and find its **Fans** box.
    - It offers four choices: **Leave as they are** (chosen), **Firmware control**, **Fixed duty** and **Curve**. Under them: `Not set: applying it leaves the fans as they are.`

20. **A curve, and the mouse.**
    - Choose **Curve**. A graph appears, temperature across (20 °C to 100 °C) and duty up (0 % to 100 %), with four points at 40 °C 30 %, 60 °C 45 %, 75 °C 70 % and 85 °C 100 %.
    - The graph shows, and the lines under it say:
      - a dashed floor at 30 %, with the area below it shaded: `The driver's minimum duty is 30 %: anything lower runs at 30 %.`;
      - a shaded band from 88 °C to the right edge, marked `100 %`: `From 88 °C the fans run at 100 %: your critical temperature of 90 °C, lowered to the GPU's slowdown temperature.`;
      - a dotted vertical line with a dot, at GPU 0's temperature and fan duty: `Simulated GPU 0 (sim:0) now: <temperature>, fans at <duty>.` The line moves as the simulated GPU warms or cools.
    - Drag the 60 °C point up and right. It follows the mouse in whole degrees and percent, and stops at its neighbours: it can't pass 74 °C or go above 70 %. Let go: it stays there.
    - Drag the 40 °C point below the floor, to 20 %. It's drawn dashed, because the fans run at 30 % there.
    - Click empty space just under the line, between the first two points. A point is added there.
    - Click empty space high up, between 60 °C and 75 °C, far above the line. Nothing is added. The error line under the header reads `The service would refuse that: fan curve: point <n>: duty must not decrease as temperature rises.`, and the curve stays as it was.

21. **The keyboard.**
    - **Tab** to a point (it gets a focus ring) and press the arrow keys: **Left** and **Right** move it 1 °C, **Up** and **Down** 1 %, and with **Shift** 5.
    - Press **Right** until it would pass the next point. The move is refused: `The service would refuse that: fan curve: point <n>: temperatures must strictly increase.`
    - Press **Insert**: a point is added after it, halfway to the next, on the curve. Press **Delete**: the focused point goes. **Add a point after the selected one** and **Remove the selected point** do the same.
    - Delete points until two are left, then press **Delete** once more. It's refused: `The service would refuse that: fan curve: a fan curve needs at least 2 points.`

22. **Advanced, and Save.**
    - Open **Advanced**. It has **Hysteresis** 3 °C, **Ramp-down rate** 10 % a second, **Ramp-up rate** empty (`unlimited`), **Critical temperature** 90 °C and **Sensor-failure threshold** 3 readings, each with a line saying what it does.
    - Set **Critical temperature** to 80 and press **Tab**. The band moves to start at 80 °C: `From 80 °C the fans run at 100 %: the critical temperature.`
    - Set **Hysteresis** to 25. It's refused, `The service would refuse that: fan.tuning.hysteresis must be in 0..=20 °C.`, and the box goes back to 3.
    - Set **Ramp-up rate** to 20, then click **Save**. Open `$env:TEMP\sol-gui-smoke\appdata\SpeedOfLight\profiles\fans.toml` in Notepad: `[fan]` has `mode = "curve"` and the points as drawn, and `[fan.tuning]` holds `critical_temp = 80.0` and `ramp_up_per_sec = 20.0`.

23. **Apply, and the fan mode on the dashboard.**
    - Click **Apply**. The result lists `fan curve`, **Applied**.
    - On **Dashboard**, GPU 0's **Fan mode** reads `curve, now <duty>`, and its fans' duty follows the curve as the temperature moves. GPU 1 still reads `firmware control`.
    - Back on **Tuning**, choose **Fixed duty**. A slider appears at 50 %, with the driver's-minimum line under it. Set it to 65 and click **Apply**: the dashboard reads `fixed at 65 %`.
    - Choose **Firmware control** and click **Apply**: the dashboard reads `firmware control`.
    - Choose **Curve** again: the curve you edited comes back, not the default one.
    - Click **Return to stock** in the header: GPU 0 reads `firmware control`.

24. **Themes and Narrator on the editor.**
    - Repeat step 9's light, dark and contrast-theme changes with the curve showing. The line, the points, the floor, the band and the marker stay visible in each, and a focused point's ring shows.
    - With Narrator on (step 12): **Tab** to a point. Narrator reads it as a curve point, for example `Point 2 of 4: 60 °C, 45 %`; the point below the floor adds `runs at 30 % (the driver's minimum)`. Moving it with the arrow keys reads the new values. A refused move is announced.

## The profile manager and the elevated actions (#67)

These steps start from a fresh GUI. Quit it from its tray menu first, and stop any console service still running from the steps above. They need the build from step 1 at 0.9.0 or later, the first release with #67.

Steps 25 to 28 use a console service, so nothing is installed. Steps 29 to 31 install a service with **simulated GPUs only**, through the GUI's own administrator prompts, and remove it at the end. Each of those steps shows a **User Account Control** prompt; nothing else on this page needs an elevated terminal except the clean-up.

25. **The Profiles tab.**
    - Start the service as in step 13, then the GUI with its own profile folder:

      ```powershell
      $env:APPDATA = "$env:TEMP\sol-gui-smoke\appdata"
      sol-gui --pipe \\.\pipe\sol-gui-smoke
      ```

    - Open the window. There is a third tab, **Profiles**. If you did steps 13 to 18, the profiles you saved there are listed, each with its file name, and a file that isn't a valid profile shows why.
    - Type `quiet` in the name box and click **Create**. The window switches to **Tuning** with the new profile open for the selected GPU. Back on **Profiles**, `quiet (quiet.toml)` is in the list.

26. **Rename, duplicate and delete.**
    - On `quiet`, click **Rename…**, type `silent` and confirm. The row reads `silent (silent.toml)`, and an open draft of it follows the new name.
    - Click **Duplicate**: `silent (copy)` appears beside it, and `silent` is unchanged.
    - On `silent (copy)`, click **Delete…**. The question `Delete silent (copy).toml?` asks first. Choose **Cancel**: nothing changes. Click **Delete…** again and choose **Delete it**: it's gone.
    - Optional: open `silent.toml` in Notepad, add a comment line such as `# mine`, and save it. **Rename…** it to `hushed`. The question `Rename silent.toml?` warns that the rewrite loses the text the GUI didn't write. Choose **Save a renamed copy**: `hushed.toml` appears, and `silent.toml` still has your comment.

27. **Apply, from the list and from the tray.**
    - On **Profiles**, click **Apply** on a profile. With 2 simulated GPUs and no GPU in its target, it asks `Apply to 2 GPUs?` first; confirm, and the result shows on **Tuning**.
    - Close the window to the tray. Right-click the tray icon: the menu has **Apply profile**, whose submenu lists every valid profile by name. Pick one that fully applies: the window stays closed.
    - Pick one that doesn't fully apply, such as one with an item Blocked as unverified from step 14 (the service runs without `--allow-unverified`): the window opens on its results.
    - Optional: with the window showing a question (click **Delete…** on a profile and leave the question open), apply a profile for both GPUs from the tray. The window stays on the delete question, and a line above it reads `<file> wasn't applied: Answer the question the window is asking first.`

28. **Autostart.**
    - On **Profiles**, **Start Speed of Light in the tray when I log in** is off. Turn it on, then check the entry in an ordinary terminal:

      ```powershell
      reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v SpeedOfLight
      ```

      Expect the full path of this `sol-gui.exe`, in quotes when it has a space, then `--background`.
    - Optional: sign out and back in. The tray icon appears with no window. (It connects to the installed service, so with none installed the banner says so when you open the window.)
    - Turn the option off. The `reg query` above now says it can't find the value.
    - Quit the GUI and stop the console service.

29. **Install the service from the GUI.** This registers a service on your machine, with **simulated GPUs only**:
    - Start the GUI with no `--pipe`, so it looks for the installed service, and tell its install button to use simulated GPUs:

      ```powershell
      $env:APPDATA = "$env:TEMP\sol-gui-smoke\appdata"
      sol-gui --install-simulate 1
      ```

    - The banner says `The Speed of Light service isn't installed.`, with an **Install the service…** button. Click it. A line above the window reads `Installing the service: answer the administrator prompt to go on.`, and a User Account Control prompt asks to run `sol-service.exe`.
    - First choose **No**. Expect `You said no to the administrator prompt, so nothing changed.`, and the banner stays.
    - Click **Install the service…** again and choose **Yes**. Expect `The service is installed and running.`, and within a few seconds the dashboard shows one simulated GPU.

30. **Use at startup, then a restart.**
    - On **Profiles**, click **Use at startup…** on a profile, and choose **Yes** at the prompt. Expect `"<name>" is the startup profile now. It takes effect at the next service start: nothing changes now.` The GPU doesn't change yet.
    - At once, without a restart: the row has a **Startup profile** badge and **Clear startup profile** is offered. The dashboard's startup profile still reads **Profile** `none` and **At this start** `None set: the GPUs start at stock.` (nothing was applied), with a new row, **At the next start**: `"<name>", set since this start: the service applies it when it next starts.` This needs 0.11.0 or later; before it, the badge and the dashboard waited for the restart ([#106](https://github.com/jwh3times/speed-of-light/issues/106)).
    - In an elevated terminal, restart the service: `sc.exe stop SpeedOfLight`, then `sc.exe start SpeedOfLight`. The dashboard comes back: its startup profile's **Profile** reads `<name>: the name of your profile <file>`, **At this start** reads `Applied at this start.`, and the **At the next start** row is gone.
    - Optional, the policy caps: if the installed service has caps (a `max_power_percent` in its service config), **Use at startup…** on a profile past them asks `Use <name> at startup anyway?` first, naming each item the service would refuse.

31. **Clear, and clean up.**
    - Click **Clear startup profile**, and choose **Yes** at the prompt. Expect `The startup profile is cleared. From the next service start, the GPUs start at stock.`
    - At once (0.11.0 or later): the badge goes and **Clear startup profile** is no longer offered. The dashboard still reads **At this start** `Applied at this start.`, and **At the next start** reads `None, cleared since this start: the GPUs start at stock from the next start.`
    - Restart the service as in step 30. The startup profile's **Profile** reads `none`, **At this start** reads `None set: the GPUs start at stock.`, and there is no **At the next start** row.
    - Quit the GUI. Clean up in an elevated terminal: `sol-service uninstall`. Then remove the folder as in **Done when**.

## The history graphs (#68)

These steps need the build from step 1 at 0.10.0 or later, the first release with #68. They use a console service, so nothing is installed. Start from a fresh GUI: quit it from its tray menu, and stop any service still running from the steps above. Then start the service (step 2) and the GUI (step 3) again.

32. **The graphs fill with the window closed.**
    - Close the window with its **X** straight away, and leave the GUI in the tray for about five minutes.
    - Open it from the tray and pick the **History** tab, between **Dashboard** and **Tuning**. Each graph already shows about five minutes of lines, from before you opened the window: **Temperature (°C)**, **Clocks (MHz)** with a Core and a Memory line, **Power draw (W)**, **Utilization (%)** and **Fan duty (%)** with one line per fan. The time axis shows your clock time, and the lines move on about once a second.
    - **Utilization** and **Fan duty** run from 0 to 100 whatever the readings. Under each graph, every line has a summary in words, such as `GPU: now 66 °C; over the last hour 48 to 71 °C`.

33. **A break, never a zero.**
    - Stop the service in its terminal with **Ctrl+C**, wait about ten seconds, and start it again (step 2).
    - On **History**, every line has a gap for those seconds, and none drops to 0.

34. **Switch GPU.**
    - Pick the other simulated GPU in the **GPU** list at the top. The graphs switch to its readings at once, with its own five minutes or more of history; nothing waits for new readings.

35. **Themes and Narrator on the graphs.**
    - Repeat step 9's light, dark and contrast-theme changes on **History**. The lines, the grid and the axis text stay visible in each, and each line keeps its own dash (solid, dashed, dotted, dash-dot), so two lines differ by more than colour.
    - With Narrator on (step 12), move through **History**. Narrator reads each graph's heading, such as `Temperature (°C)`, then each line's summary, and skips the drawing itself.

## The accessibility pass (#69)

These steps need the build from step 1 at 0.10.3 or later, the first release with #69. They use a console service, so nothing is installed. Start from a fresh GUI and service as for step 32, with the profile folder of step 13 so the Profiles tab has something to rename and delete.

The full checklist is the **GUI accessibility pass** in [`docs/testing.md`](https://github.com/jwh3times/speed-of-light/blob/main/docs/testing.md#gui-accessibility-pass-manual-gui-5), 18 items. The agent passed items 1 to 7, 9 and 17 through WebView2's remote debugger, and checked items 10 to 12 and 16 in the accessibility tree and 13 and 14 in the live region, without Narrator itself. These steps are the items only a person can check. Use the checklist's numbers when you record a failure.

36. **The tray, by keyboard (item 8).**
    - Press **Win+B**, then the arrow keys to the Speed of Light icon. If it's hidden in the overflow, **Enter** opens the overflow first.
    - **Enter** opens the window, as a left click does: close the window first to see it. **Shift+F10** (or the menu key) opens its menu, as a right click does. The arrow keys and **Enter** run *Open Speed of Light*, *Apply profile ▸* (its submenu opens with the right arrow) and *Return to stock*. Leave *Quit* for last.
    - If Shift+F10 doesn't open the menu, that's a failure: file it as a `bug`, with the Windows build. (#107 was filed from the earlier wording, which expected Enter to open the menu; it didn't reproduce.)

37. **Narrator (items 10 to 16).** Turn it on with **Ctrl+Win+Enter**, and walk every tab with **Tab** and the arrow keys.
    - Each slider is read with its name and range (`From 32 % to 109 %: the driver's range`), each curve point as `Point 2 of 4: 60 °C, 45 %`, each radio with its group (`Unit`, `Who drives the fans`), and the fan editor's live line in whole numbers (`now: 65 °C, fans at 81 %`).
    - Each GPU card, *Startup profile* and *Backends* is read by its heading, and each reading as its label and value.
    - On **History**, Narrator skips the drawings and reads each graph's heading and each line's summary.
    - Apply the same draft twice: Narrator announces the result both times. *Return to stock* is announced too.
    - Stop the console service with **Ctrl+C**: Narrator says `Nothing is serving …` once. Start it again: `Connected to the service.` once.
    - Trip the crash guard as in step 8: Narrator reads its banner, and after **Clear** it says the guard was cleared.
    - Open any question (Close a draft with unsaved changes): Narrator reads its title and its question.

    Turn Narrator off with **Ctrl+Win+Enter**.

38. **Real high contrast (item 18).** Turn on a dark contrast theme with **Left Alt+Left Shift+Print Screen** (or Settings › Accessibility › Contrast themes), then a light one such as **Desert**.
    - On every tab, every colour comes from the theme. The graphs and the fan curve redraw in its colours when it changes, their lines still differ by dash, the selected curve point and the focused control stand out, and nothing disappears.
    - Turn high contrast off again the same way.

## Known gaps, not failures

- A second launch with a different `--pipe` opens the first instance's window, still on the first pipe.
- The GUI needs the WebView2 runtime. Windows 11 includes it.

## Done when

Every step passed, or failed with a `bug` issue filed for each failure. Record the result as a comment on [#72](https://github.com/jwh3times/speed-of-light/issues/72), and say which optional steps were skipped. Then mark this page done in [human-todo](human-todo).

Clean up: `Remove-Item -Recurse $env:TEMP\sol-gui-smoke` (which also holds step 13's profile folder).
