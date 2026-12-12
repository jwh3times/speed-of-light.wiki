# GUI startup profile re-check (2026-12-12)

For [#111](https://github.com/jwh3times/speed-of-light/issues/111), from [#106](https://github.com/jwh3times/speed-of-light/issues/106). The [GUI smoke check](GUI-Smoke-Check-2026-12-08) failed at step 30: after **Use at startup**, the Profiles badge and the dashboard kept naming the old startup profile until the service restarted, and **Clear startup profile** did the same the other way round. This re-runs those two steps on the fix, which makes the badge, **Clear** and a new dashboard row, **At the next start**, change as soon as you answer the prompt.

It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open. It installs a service through User Account Control prompts, and the last step uninstalls it.

**Access needed:** your normal (unelevated) PowerShell for the GUI, and an elevated PowerShell (right-click it, then **Run as administrator**) for the restarts and cleanup. Start with the service not installed: `sol status` should say `the service is not installed`. If it is installed, run `sol-service uninstall` from the elevated terminal first.

Exact wording may differ slightly from the text below. A step passes when it says the same thing.

## Steps

1. **Get a build with the fix.** Use the first `v0.11.*` release, or later. Download its `speed-of-light-v0.11.<n>-windows-x64.zip` and `SHA256SUMS.txt` into one folder, then in that folder:

   ```powershell
   (Get-FileHash .\speed-of-light-v0.11.<n>-windows-x64.zip -Algorithm SHA256).Hash.ToLower()   # compare with SHA256SUMS.txt
   Expand-Archive .\speed-of-light-v0.11.<n>-windows-x64.zip -DestinationPath .
   cd .\speed-of-light-v0.11.<n>-windows-x64
   $env:Path = "$PWD;$env:Path"
   sol --version   # 0.11.<n>
   ```

   Do the same `$env:Path` line in the elevated terminal. Or build `main` instead: `git switch main`, `git pull`, `cargo build --release`, then `$env:Path = "$PWD\target\release;$env:Path"` in both terminals.

2. **A scratch profile folder with one profile.** In the unelevated terminal:

   ```powershell
   $env:APPDATA = "$env:TEMP\sol-gui-recheck\appdata"
   $profiles = "$env:APPDATA\SpeedOfLight\profiles"
   New-Item -ItemType Directory -Force $profiles | Out-Null
   Set-Content "$profiles\every.toml" "schema = 1`nname = `"every`"`n[fan]`nmode = `"auto`""
   ```

3. **Install the service from the GUI**, as the smoke check's step 29:

   ```powershell
   sol-gui --install-simulate 1
   ```

   Click **Install the service…** and choose **Yes** at the prompt. Expect `The service is installed and running.`, then one simulated GPU on the dashboard. The dashboard's **Startup profile** reads **Profile** `none` and **At this start** `None set: the GPUs start at stock.`, with no **At the next start** row.

4. **Use at startup shows at once.** On **Profiles**, click **Use at startup…** on `every.toml`, and choose **Yes** at the prompt. Within a couple of seconds, and **without restarting the service**, expect:
   - the line `"every" is the startup profile now. It takes effect at the next service start: nothing changes now.`;
   - a **Startup profile** badge on the `every.toml` row, and **Clear startup profile** offered;
   - on the dashboard, **Profile** still `none` and **At this start** still `None set: the GPUs start at stock.` (nothing was applied), and a new row, **At the next start**: `"every", set since this start: the service applies it when it next starts.`

   If the row reads `Won't be used: ...` naming the stored file, the service doesn't trust its own stored copy: that's a failure.

5. **A restart applies it.** In the elevated terminal: `sc.exe stop SpeedOfLight`, then `sc.exe start SpeedOfLight`. Expect the dashboard to come back with **Profile** `every: the name of your profile every.toml`, **At this start** `Applied at this start.`, no **At the next start** row, and the badge still on `every.toml`.

6. **Clear shows at once.** Click **Clear startup profile**, and choose **Yes** at the prompt. Without restarting, expect:
   - `The startup profile is cleared. From the next service start, the GPUs start at stock.`;
   - the badge gone from `every.toml`, and **Clear startup profile** no longer offered;
   - on the dashboard, **Profile** still `every: ...` and **At this start** still `Applied at this start.`, and **At the next start**: `None, cleared since this start: the GPUs start at stock from the next start.`

7. **A restart clears it.** Restart the service as in step 5. Expect **Profile** `none`, **At this start** `None set: the GPUs start at stock.`, and no **At the next start** row.

8. **Clean up.** Quit the GUI (tray menu, **Quit**). In the elevated terminal: `sol-service uninstall`, then `sol status` says `the service is not installed`. Remove the scratch folder with `Remove-Item -Recurse $env:TEMP\sol-gui-recheck` if you like.

## Done when

Every check above passed. Record the result as a comment on [#111](https://github.com/jwh3times/speed-of-light/issues/111), with any failures; each failure becomes a `bug` issue (or reopens #106).

## Recovery

- If a step leaves the service installed, `sol-service uninstall` from an elevated terminal removes it. With simulated GPUs, uninstall touches no real GPU.
- If the GUI can't reach the service after a restart, wait a few seconds: it reconnects on its own once the service answers.
