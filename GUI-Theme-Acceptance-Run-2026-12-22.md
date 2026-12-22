# GUI theme acceptance run (2026-12-22)

For [#207](https://github.com/jwh3times/speed-of-light/issues/207), from [#166](https://github.com/jwh3times/speed-of-light/issues/166) (part of [#162](https://github.com/jwh3times/speed-of-light/issues/162)). The tray GUI now has the brand kit's colours, controls and icons. Nothing it does has changed. An agent checked the layout, the colours and the keyboard order through WebView2's debugger, with light, dark and high contrast emulated. This run covers what needs a person: real Windows themes, real zoom, Narrator, and whether it reads well.

It uses **console services on simulated GPUs**: nothing here writes to your real GPU, so other tuning tools can stay open, and nothing is installed. **Don't press *Install the service…*, *Use at startup…* or *Clear startup profile***: those change the real machine.

**Access needed:** ordinary (unelevated) PowerShell terminals, and Windows Settings.

## Set up

1. **Get a build with the theme.** #166 is merged ([PR #208](https://github.com/jwh3times/speed-of-light/pull/208)) and released in v0.24.11. Download that version's zip, or a later one's, from the [releases page](https://github.com/jwh3times/speed-of-light/releases), check its hash against `SHA256SUMS.txt`, unzip it, `cd` into its folder and run `$env:Path = "$PWD;$env:Path"`.

   To build `main` instead:

   ```powershell
   cargo build --release -p sol-gui -p sol-service
   $env:Path = "$PWD\target\release;$env:Path"
   ```

2. **Quit any running copy of the GUI** from the tray. Only one runs at a time.

3. **Start the service and the GUI**, in two terminals with that `Path`. The GUI gets a scratch profile folder, so your own profiles stay as they are:

   ```powershell
   # Terminal 1: the simulated GPUs ignore power and clock writes, so those come back Not enforced
   $state = (New-Item -ItemType Directory (Join-Path $env:TEMP ([guid]::NewGuid()))).FullName
   sol-service run --simulate 2 --allow-unverified --sim-ignore-writes --pipe \\.\pipe\sol-theme --state-dir $state
   ```

   ```powershell
   # Terminal 2
   $env:APPDATA = (New-Item -ItemType Directory (Join-Path $env:TEMP ([guid]::NewGuid()))).FullName
   sol-gui --pipe \\.\pipe\sol-theme
   ```

4. On the **Profiles** tab, create a profile named `gaming`. It opens in **Tuning**: set a power limit, a core clock offset and a fan curve, then **Save**.

## Steps

Do steps 5 to 13 once in **dark** mode and once in **light** mode (Settings > Personalization > Colors > *Choose your mode*). The window follows the setting at once.

5. **The header.** The split S is beside the name: orange in dark mode, near-black in light mode. *Return to stock* is a filled grey button, on every tab.
6. **The tabs.** Each has an icon and its name. The selected one has an orange underline.
7. **Every screen** (Dashboard, History, Tuning, Profiles): the text reads clearly, cards and boxes stand out from the background, borders show, the focus ring shows as you press Tab, and no part looks left over from the old theme.
8. **Orange.** In Tuning, **Apply** is the only orange button in the window.
9. **Results.** Press **Apply** in Tuning. Expected: *Not enforced* in amber for the power limit and the offset, with the value wanted and the one read back, and *Applied* in green (mint) for the fan curve. Each has an icon and its label. Then press **Return to stock**: every item is *Applied*.
10. **Blocked.** Stop the service (Ctrl+C) and start it again without `--allow-unverified`. **Apply** again: *Blocked* in amber, with **Apply anyway…** and **Open the hardware-report guide**. **Apply anyway…** opens a dialog with the focus on *Cancel*. Cancel it.
11. **The service offline.** Stop the service. Expected: a rose banner says nothing is serving the pipe, and the GPU picker, *Return to stock* and *Apply* are visibly disabled. *Apply* isn't orange now. Start the service again, with step 3's command, and they come back.
12. **The crash guard.** Press **Apply** on `gaming`, and within two minutes end the service without letting it stop cleanly, in a third terminal. Find the one on `sol-theme` first, so nothing else is ended:

    ```powershell
    Get-CimInstance Win32_Process -Filter "Name='sol-service.exe'" | Where-Object CommandLine -like '*sol-theme*' | ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
    ```

    In terminal 1, run the `sol-service run …` line again, but not the `$state` line: the guard is in that folder. Expected: an amber banner saying the crash guard tripped on `gaming`, with **Clear the crash guard**, which removes it. (Written from the source and its tests; this sequence hasn't been tried by hand.)
13. **History.** Lines differ by dash as well as by colour (Clocks has two lines, Fans two), and the axes read clearly.

Then, in either mode:

14. **Keyboard.** From the top of the window, press Tab through each screen. The order follows the page, and each stop shows a 2 px ring set off from the control (a curve point thickens its outline instead). The arrow keys move between the tabs.
15. **A narrow window.** Drag the window to its smallest width. The four tabs stay on one line, and nothing is cut off on the right on any screen.
16. **200 % zoom.** The window has no zoom keys, so set the display scale to 200 % (Settings > System > Display > Scale) and check the window at its opening size and at its narrowest. Everything can still be reached by scrolling down only.
17. **A dialog.** On Profiles, press **Delete…**, then *Cancel*. The dialog stands out from the dimmed window behind it.
18. **High contrast.** Turn on a dark contrast theme (Settings > Accessibility > Contrast themes, for example *Night sky*), then a light one (*Desert*). Repeat steps 5 to 13 in each, with these differences: every colour is one of the theme's, only the selected tab is underlined, *Return to stock* and *Apply* are outlined buttons with their icon showing, the graphs and the fan curve are redrawn in the theme's colours when it changes, the selected curve point and the focused control stand out, and nothing disappears.
19. **Narrator** (Ctrl+Win+Enter). Move through the tabs, the header and a result. It reads the same words as on screen (*Dashboard, tab*, *Return to stock, button*, *Not enforced: power limit …*) and never mentions an icon or a graphic.

**Not covered by a simulated GPU:** *Failed* (rose) and *Rejected* (amber). A driver error can't be made from the command line. An agent drew both with test data in light, dark and emulated high contrast, and they use the same layout as the others.

## Record the result

Comment on the issue with a table of the steps by mode (dark, light, dark contrast, light contrast), pass or fail, and the version or commit tested. For a failure, attach a screenshot and file a `bug` issue linked from the comment.

## Clean up

Quit the GUI from the tray, stop the service with Ctrl+C, close both terminals, and put your colour mode, contrast theme and any zoom or scale back.

## Done when

Every step passes in every mode it applies to, recorded in a comment on the issue, or each failure is filed as a `bug` issue.
