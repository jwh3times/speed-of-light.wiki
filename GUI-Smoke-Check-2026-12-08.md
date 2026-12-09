# GUI smoke check (2026-12-08)

For [#72](https://github.com/jwh3times/speed-of-light/issues/72), from [#64](https://github.com/jwh3times/speed-of-light/issues/64) (the tray and the dashboard, steps 1 to 12) and [#65](https://github.com/jwh3times/speed-of-light/issues/65) (the tuning panel, steps 13 to 18). The GUI core has automated tests, but nothing tests the tray, the window as drawn, or Narrator. This page walks through them.

It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open. Every step runs in an ordinary (not elevated) PowerShell terminal, except optional step 10.

Exact wording may differ slightly from the text below. A step passes when the screen says the same thing.

## Steps

1. **Get a build.** #65 merged in v0.6.0 (the branch is gone), so build `main`:

   ```powershell
   cd C:\dev\speed-of-light
   git switch main; git pull
   cargo build --release -p sol-gui -p sol-service -p sol-cli
   $env:Path = "$PWD\target\release;$env:Path"
   sol-gui --version   # sol-gui 0.7.0 or later
   ```

   A release zip, [v0.6.0](https://github.com/jwh3times/speed-of-light/releases/tag/v0.6.0) or later, works the same way: unzip it, `cd` into its folder, and put that folder on `$env:Path`.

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
   - Right-click it. The menu has **Open**, **Return to stock** and **Quit**.
   - Click **Open**, or left-click the icon. The window opens.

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


## Known gaps, not failures

- A second launch with a different `--pipe` opens the first instance's window, still on the first pipe.
- The GUI needs the WebView2 runtime. Windows 11 includes it.

## Done when

Every step passed, or failed with a `bug` issue filed for each failure. Record the result as a comment on [#72](https://github.com/jwh3times/speed-of-light/issues/72), and say which optional steps were skipped. Then mark this page done in [human-todo](human-todo).

Clean up: `Remove-Item -Recurse $env:TEMP\sol-gui-smoke` (which also holds step 13's profile folder).
