# GUI smoke check (2026-12-08)

For [#72](https://github.com/jwh3times/speed-of-light/issues/72), from [#64](https://github.com/jwh3times/speed-of-light/issues/64). The GUI core has automated tests, but nothing tests the tray, the window as drawn, or Narrator. This page walks through them.

It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open. Every step runs in an ordinary (not elevated) PowerShell terminal, except optional step 10.

Exact wording may differ slightly from the text below. A step passes when the screen says the same thing.

## Steps

1. **Get a build.** Before the merge, build the PR branch:

   ```powershell
   cd C:\dev\speed-of-light
   git fetch origin; git switch feat/64-gui-skeleton; git pull
   cargo build --release -p sol-gui -p sol-service -p sol-cli
   $env:Path = "$PWD\target\release;$env:Path"
   sol-gui --version   # sol-gui 0.5.0
   ```

   After the merge, the first `v0.5.*` release zip works the same way: unzip it, `cd` into its folder, and put that folder on `$env:Path`.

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
   - Right-click it. The menu has **Open** and **Quit**.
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

## Known gaps, not failures

- A second launch with a different `--pipe` opens the first instance's window, still on the first pipe.
- The GUI needs the WebView2 runtime. Windows 11 includes it.

## Done when

Every step passed, or failed with a `bug` issue filed for each failure. Record the result as a comment on [#72](https://github.com/jwh3times/speed-of-light/issues/72), and say which optional steps were skipped. Then mark this page done in [human-todo](human-todo).

Clean up: `Remove-Item -Recurse $env:TEMP\sol-gui-smoke`.
