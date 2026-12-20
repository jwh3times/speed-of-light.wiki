# sol record Ctrl+C check (2026-12-20)

For [#179](https://github.com/jwh3times/speed-of-light/issues/179), from [#151](https://github.com/jwh3times/speed-of-light/issues/151) (PR [#176](https://github.com/jwh3times/speed-of-light/pull/176), released in v0.20.0). `sol record` now catches Ctrl+C and Ctrl+Break: the first ends the recording, saving the segment being written marked `interrupted`; a second stops at once. The tests drive the stop request through the code, but none presses the real key in a real console, which only a person can do here.

It uses **simulated GPUs**: nothing here touches your real GPU, so other tuning tools can stay open, and nothing is installed.

**Access needed:** an ordinary (unelevated) PowerShell terminal or Windows Terminal tab. Use a real console window, not an IDE's output pane, so Ctrl+C reaches the program as a console signal.

## Steps

1. **Get v0.20.0 or later.** Download `speed-of-light-v0.20.0-windows-x64.zip` and `SHA256SUMS.txt` from the release, check the hash (`Get-FileHash .\speed-of-light-v0.20.0-windows-x64.zip`), unzip it, `cd` into its folder, and run `$env:Path = "$PWD;$env:Path"`. Or, from a checkout of `main`: `cargo build --release -p sol-cli` and `$env:Path = "$PWD\target\release;$env:Path"`. Check with `sol --version`.

2. **Work in an empty folder**, so no earlier capture's names get in the way:

   ```powershell
   mkdir $env:TEMP\sol-ctrl-c; cd $env:TEMP\sol-ctrl-c
   ```

3. **One Ctrl+C saves the recording.**

   ```powershell
   sol record --simulate 1 --continuous --out test.json
   ```

   Wait about three seconds, then press **Ctrl+C** once. Expected:
   - it prints `stopping after this sample; press Ctrl+C again to stop at once, leaving it unfinished`, then `wrote ...\test.json` and `recording interrupted; saved ...\test.json`;
   - `$LASTEXITCODE` is `0`;
   - `sol recording inspect test.json` shows `interrupted: stopped early, as by Ctrl+C` and a few samples, and `sol recording validate test.json` says it's valid.

4. **Ctrl+Break does the same.** Run step 3's command again with `--out break.json`, and press **Ctrl+Break** (on keyboards without a Break key it may be Ctrl+Fn+B or Ctrl+Fn+P; not verified which yours uses; skip this step if you have none). Expected: the same output for `break.json`, exit code `0`.

5. **A second Ctrl+C stops at once.** Run it again with `--out twice.json`, and press **Ctrl+C twice**, quickly. Expected:
   - the first press prints the "stopping after this sample" line, and the second prints `stopped at once; the segment being written is left unfinished, as a .partial file beside it: recover its samples with sol recording recover` (on v0.20.0, `stopped at once; the segment being written is lost`);
   - `$LASTEXITCODE` is `130`;
   - `twice.json` usually doesn't exist: from v0.21.0, `twice.json.partial` holds what was written, and `sol recording recover twice.json.partial --out recovered.json` recovers it (on v0.20.0 it was lost). If the first press had already finished saving before the second, `twice.json` exists and validates; that is fine too: the point is that it stops at once.

6. **With a storage budget.** Run `sol record --simulate 1 --continuous --max-storage-mib 64 --out budget.json`, wait a few seconds, press Ctrl+C once. Expected: as step 3, and `sol recording inspect budget.json` shows a `Rolling retention: kept within a 64 MiB storage budget` line.

7. **Record the result.** Comment on the issue with each step's outcome. A failure becomes a `bug` issue linked from the comment, with the command and its full output.

8. **Clean up.** `cd ..; Remove-Item -Recurse $env:TEMP\sol-ctrl-c`.

## Done when

Steps 3, 5 and 6 pass (and step 4, where your keyboard can send Ctrl+Break), recorded in a comment on the issue, or each failure is filed as a `bug` issue.
