# sol selftest Ctrl+C check (2026-12-20)

For [#181](https://github.com/jwh3times/speed-of-light/issues/181), from [#153](https://github.com/jwh3times/speed-of-light/issues/153) (released in v0.22.0). `sol selftest --write` now catches Ctrl+C and Ctrl+Break: the step under way finishes and puts its setting back, no other change starts, and a later press only warns. The tests drive this through the code on simulated GPUs, where a selftest finishes before any key can land. Only a real GPU leaves time: its fan step waits 3 seconds for the fans to spin up. That means a write to real hardware, which only you run.

**What it changes:** for a few seconds each, the power limit, the core and memory clock offsets and the fan duty, each put back afterwards, as the selftest for [#14](https://github.com/jwh3times/speed-of-light/issues/14) did.

**Access needed:** an **elevated** PowerShell terminal (Run as administrator) in a real console window, not an IDE's output pane, so Ctrl+C reaches the program as a console signal.

## Steps

1. **Get v0.22.0 or later.** Download `speed-of-light-v0.22.0-windows-x64.zip` and `SHA256SUMS.txt` from the release, check the hash (`Get-FileHash .\speed-of-light-v0.22.0-windows-x64.zip`), unzip it, `cd` into its folder, and run `$env:Path = "$PWD;$env:Path"`. Or, from a checkout of `main`: `cargo build --release -p sol-cli` and `$env:Path = "$PWD\target\release;$env:Path"`. Check with `sol --version`.

2. **Close other tuning tools** (MSI Afterburner, EVGA Precision, the GPU vendor's own tools). Their background services count too: on the test machine, ASUS Armoury Crate leaves services running after its tray icon quits, so stop them (`Get-Service *armoury*`, then `Stop-Service` on each, and check they show `Stopped`). `sol selftest` refuses to start while a tool it knows is running, and names it.

3. **Note the settings now.** Run `sol probe` and keep its output: the power limit, the two clock offsets and whether the fans are on firmware control.

4. **Press Ctrl+C during the run.**

   ```powershell
   sol selftest --write
   ```

   Press **Ctrl+C** once, about one second after pressing Enter, then press it a **second** time straight away. The run takes about three seconds, most of it in the fan step, so the press most likely lands there. Expected:
   - the first press prints `stopping after the step under way, once its setting is put back`;
   - the second press prints `still finishing the step under way and putting its setting back: wait for it. ...`, and `sol` keeps running;
   - the report ends with `settings restored to original: yes`.

   Then one of two outcomes is right, depending on where the press landed. Note which:
   - **During the fan step (most likely):** all four tests are listed, with no `cancelled:` line, the matrix entries print, and `$LASTEXITCODE` is `0`. That step was the last, so nothing was left to skip.
   - **During an earlier step:** a `cancelled: N of 4 tests not run` line, `No compatibility matrix entries: the selftest was cancelled ...` instead of entries, and `$LASTEXITCODE` is `130`.

   If any test or restore line says `FAIL` or `restore failed`, the exit code is `2`: record it.

5. **Check the settings came back.** Run `sol probe` again. Expected: the same power limit and clock offsets as in step 3, and the fans back on firmware control.

6. **Ctrl+Break, if your keyboard has it.** Repeat step 4 pressing **Ctrl+Break** once (on keyboards without a Break key it may be Ctrl+Fn+B or Ctrl+Fn+P; not verified which yours uses; skip this step if you have none). Expected: the first message of step 4, then one of its two outcomes. Then repeat step 5.

7. **Record the result.** Comment on the issue with each step's outcome and which outcome step 4 gave. A failure becomes a `bug` issue linked from the comment, with the command and its full output.

## If something goes wrong

If a run is ended by force (the window closed, `sol` ended from Task Manager), a test setting can be left applied. `sol probe` shows it. Return to stock with `sol reset` through a running service, or put each value back as step 3 recorded it.

## Done when

Steps 4 and 5 pass (and step 6, where your keyboard can send Ctrl+Break), recorded in a comment on the issue, or each failure is filed as a `bug` issue.
