# Selftest recording capture (2026-12-20)

For [#184](https://github.com/jwh3times/speed-of-light/issues/184), from [#154](https://github.com/jwh3times/speed-of-light/issues/154) (released in v0.23.0). `sol selftest --write --record <file>` saves every call the selftest makes to the GPU: each change and its exact value, each read-back, what the driver returned and how long each call took. It's redacted as it's taken: the GPU's identifier becomes a `gpu:` pseudonym and driver messages are dropped. It has only been tested on simulated GPUs. This check records a real one, which means a write to real hardware, and only you run that.

**What it changes:** for a few seconds each, the power limit, the core and memory clock offsets and the fan duty, each put back afterwards, as the selftest for [#14](https://github.com/jwh3times/speed-of-light/issues/14) did. Recording adds no call of its own.

**Access needed:** an **elevated** PowerShell terminal (Run as administrator).

**Can share a sitting with** [#181](https://github.com/jwh3times/speed-of-light/issues/181)'s Ctrl+C check, as a separate run: don't press Ctrl+C during this one.

## Steps

1. **Get v0.23.0 or later.** Download `speed-of-light-v0.23.0-windows-x64.zip` and `SHA256SUMS.txt` from the release, check the hash (`Get-FileHash .\speed-of-light-v0.23.0-windows-x64.zip`), unzip it, `cd` into its folder, and run `$env:Path = "$PWD;$env:Path"`. Or, from a checkout of `main`: `cargo build --release -p sol-cli` and `$env:Path = "$PWD\target\release;$env:Path"`. Check with `sol --version`.

2. **Close other tuning tools** (MSI Afterburner, EVGA Precision, the GPU vendor's own tools). Their background services count too: on the test machine, ASUS Armoury Crate leaves services running after its tray icon quits, so stop them (`Get-Service *armoury*`, then `Stop-Service` on each, and check they show `Stopped`). `sol selftest` refuses to start while a tool it knows is running, and names it.

3. **Note the settings now.** Run `sol probe` and keep its output: the power limit, the two clock offsets and whether the fans are on firmware control.

4. **Run the recorded selftest**, into a file that doesn't exist yet:

   ```powershell
   sol selftest --write --record selftest-rtx3080ti.json
   $LASTEXITCODE
   ```

   Expected:
   - the same report as a plain `sol selftest --write`, ending `settings restored to original: yes`, followed by the compatibility-matrix entries;
   - then, on its own line, `recorded the selftest's N calls to selftest-rtx3080ti.json`, with N about 22;
   - `$LASTEXITCODE` is `0`. It's `2` if a test or restore failed, and `3` if only the recording couldn't be saved (stderr says why).

   If the file already exists, the selftest stops before changing anything and says so: pick a new name.

5. **Check the settings came back.** Run `sol probe` again. Expected: the same power limit and clock offsets as in step 3, and the fans back on firmware control.

6. **Validate the recording.**

   ```powershell
   sol recording validate selftest-rtx3080ti.json
   ```

   Expected: `selftest-rtx3080ti.json: valid selftest recording rec:…, schema 1, N calls, complete.`, then a line saying the SHA-256 checksum matches.

7. **Inspect it, and check what it would share.**

   ```powershell
   sol recording inspect selftest-rtx3080ti.json
   ```

   Expected: a `Selftest recording rec:…` line ending `complete`; a `GPU:` line with your GPU's model name, `backend nvidia-nvml` and `vendor Nvidia`; its architecture, driver and VBIOS; `Calls: N over …`; a `Changes:` list of nine changes (power limit, core and memory offsets, fan duty, each with its restore, then `set_fans_auto()`), each `accepted` or `refused (…)` with its time; and `Failed reads: none` or the reads that failed. Then open the file in a text editor (it's pretty-printed JSON) and check: the GPU's `id` starts with `gpu:`, and nothing in it is a serial number, a GPU UUID (`GPU-…`), a user name or a path.

8. **Record the result.** Comment on the issue with each step's outcome and the `inspect` output, and attach the recording if step 7 found nothing private (if GitHub won't take a `.json` file, rename it to `.txt` first; not verified whether it will). A failure becomes a `bug` issue linked from the comment, with the command and its full output.

## If something goes wrong

If a run is ended by force (the window closed, `sol` ended from Task Manager), a test setting can be left applied, and the recording is lost: an empty `.sol-selftest-…` file may be left beside where it would have gone, which you can delete. `sol probe` shows the settings. Return to stock with `sol reset` through a running service, or put each value back as step 3 recorded it.

## Done when

Steps 4 to 7 pass, recorded in a comment on the issue with the `inspect` output, or each failure is filed as a `bug` issue.
