# Service config acceptance run (2026-11-27)

For [#48](https://github.com/jwh3times/speed-of-light/issues/48), from [#17](https://github.com/jwh3times/speed-of-light/issues/17). This run checks the parts of the service config that the hermetic tests can't reach:

- install refusing a bad config before it changes anything;
- the installed service reading its own copy;
- the service blocking writes when that copy is invalid;
- a console run ignoring the copy in the state folder;
- the config's `log_level` reaching the log;
- uninstall removing it.

It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open.

**Access needed:** an elevated PowerShell terminal (right-click it, then **Run as administrator**). Everything below runs in that terminal unless a step says otherwise. Start with the service not installed: `sol status` should say `the service is not installed`. If it is installed, run `sol-service uninstall` first.

Exact wording may differ slightly from the text below. A step passes when its output says the same thing.

## Steps

1. **Get a build with the service config.** Use the [v0.3.2 release](https://github.com/jwh3times/speed-of-light/releases/tag/v0.3.2) or later. v0.3.0 was the #17 PR's merge, but its `sol fan auto` is blocked on unverified GPUs ([#51](https://github.com/jwh3times/speed-of-light/issues/51)), which fails step 6. Download `speed-of-light-v0.3.2-windows-x64.zip` and `SHA256SUMS.txt` into one folder, then run this in that folder:

   ```powershell
   (Get-FileHash .\speed-of-light-v0.3.2-windows-x64.zip -Algorithm SHA256).Hash.ToLower()   # compare with SHA256SUMS.txt
   Expand-Archive .\speed-of-light-v0.3.2-windows-x64.zip -DestinationPath .
   cd .\speed-of-light-v0.3.2-windows-x64
   $env:Path = "$PWD;$env:Path"
   sol-service --version   # sol-service 0.3.2
   Get-Content .\examples\config.toml   # the example ships in the zip
   ```

   Or build `main` instead: `git switch main`, `git pull`, `cargo build --release`, then `$env:Path = "$PWD\target\release;$env:Path"`.

2. **Write the test files** in a scratch folder:

   ```powershell
   mkdir $env:TEMP\sol-config-run; cd $env:TEMP\sol-config-run
   Set-Content config.toml "schema = 1`nmax_power_percent = 80`nallow_unverified = true`nlog_level = `"debug`""
   Set-Content bad.toml "schema = 1`ntick_ms = 10"
   Set-Content startup.toml "schema = 1`nname = `"over the cap`"`n[target]`n[power]`npercent = 90`n[clocks]`nmemory_offset_mhz = 100"
   ```

3. **Install refuses a bad config.**

   ```powershell
   sol-service install --simulate 1 --config .\bad.toml; $LASTEXITCODE
   Get-Service SpeedOfLight
   Test-Path "$env:ProgramData\SpeedOfLight\config.toml"
   ```

   Expect:
   - an error naming `bad.toml` and `tick_ms = 10 must be in 250..=5000`, and a non-zero exit code;
   - `Get-Service` finds no service;
   - `Test-Path` prints `False`. Nothing was installed.

4. **Install with the config and an over-the-cap startup profile.**

   ```powershell
   sol-service install --simulate 1 --config .\config.toml --startup-profile .\startup.toml
   sc.exe qc SpeedOfLight
   ```

   Expect:
   - a `service config:  copied from ...config.toml` line and a `startup profile: copied from ...startup.toml` line;
   - in `qc`, a `BINARY_PATH_NAME` of exactly `"C:\Program Files\SpeedOfLight\sol-service.exe" service --simulate 1 --sim-load 0.6`, with no `--tick-ms`, `--log-level` or `--allow-unverified`.

5. **The caps bind the startup profile.**

   ```powershell
   Select-String "startup profile" "$env:ProgramData\SpeedOfLight\logs\sol-service.*" | Select-Object -Last 3
   ```

   Expect a `startup profile` line with `applied=false`, timestamped after step 4's install (the logs are kept across installs, so older lines can be from an earlier run). The 90 % power limit is over the 80 % cap, so it was refused, not lowered. Step 8b checks that `log_level` takes effect.

   Then, from any terminal, run `sol apply .\startup.toml` from the scratch folder. Expect a `rejected` line for the power limit that names the cap, and an `ok` line for the memory offset.

6. **An invalid installed copy blocks writes, and only writes.** Break the installed copy, then restart the service so it reads the file again:

   ```powershell
   Add-Content "$env:ProgramData\SpeedOfLight\config.toml" "tick_ms = 10"
   Restart-Service SpeedOfLight
   sol status
   ```

   Expect the service to stay running. Expect `sol status` to show the GPU, with a first notice like `! the service config was rejected, so writes are blocked: ...config.toml... tick_ms = 10 must be in 250..=5000. Fix it and run sol-service install --config again; sol reset and sol fan auto still work`.

   Then:

   ```powershell
   sol apply .\startup.toml
   sol fan fixed 60
   sol fan auto
   sol reset
   ```

   Expect:
   - `apply` and `fan fixed` both refused, with the same reason;
   - `fan auto` and `reset` both succeed.

7. **A console run ignores the installed copy.**

   ```powershell
   Stop-Service SpeedOfLight
   sol-service run --simulate 1
   ```

   It should start and say `Ctrl+C to stop`. In a second terminal, run `sol status`. Expect the simulated GPU with **no** "service config was rejected" notice. Press **Ctrl+C** in the first terminal.

   Then name the broken copy explicitly:

   ```powershell
   sol-service run --simulate 1 --config "$env:ProgramData\SpeedOfLight\config.toml"; $LASTEXITCODE
   ```

   Expect it to exit at once, with an error naming `tick_ms = 10` and a non-zero exit code. A console run stops on a bad config instead of blocking writes.

8. **Reinstalling fixes it.**

   ```powershell
   sol-service install --simulate 1 --config .\config.toml
   sol status
   ```

   Expect `removed the previous startup profile`, the service running, and no rejection notice.

8b. **`log_level` takes effect.** A service at `log_level = "warn"` must write no `INFO` lines. A WARN is needed to prove the log is still written, and a crash-guard trip gives one. Install with a memory offset in the startup profile, which arms the crash guard, then kill the service so Windows restarts it with the guard tripped:

   ```powershell
   Set-Content warn.toml "schema = 1`nallow_unverified = true`nlog_level = `"warn`""
   Set-Content mem.toml "schema = 1`nname = `"mem only`"`n[target]`n[clocks]`nmemory_offset_mhz = 100"
   Stop-Service SpeedOfLight
   $t = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ss')
   sol-service install --simulate 1 --config .\warn.toml --startup-profile .\mem.toml
   sol status   # profile mem only
   Stop-Process -Id (Get-CimInstance Win32_Service -Filter "Name='SpeedOfLight'").ProcessId -Force
   Start-Sleep 5; sol status
   Get-Content "$env:ProgramData\SpeedOfLight\logs\sol-service.*" | Where-Object { $_.Length -ge 19 -and $_.Substring(0, 19) -ge $t }
   sol guard clear
   ```

   Expect:
   - the first `sol status` shows `profile mem only`;
   - after the kill, `sol status` answers again, with a notice that the startup profile was skipped because the crash guard tripped;
   - the log lines since `$t` include a `WARN ... crash guard tripped` line and no `INFO` lines;
   - `sol guard clear` prints `crash guard cleared`.

9. **Uninstall removes the config.**

   ```powershell
   sol-service uninstall; $LASTEXITCODE
   Test-Path "$env:ProgramData\SpeedOfLight\config.toml"
   ```

   Expect:
   - `removed the service`, `installed with --simulate: no real GPU to reset` and exit code `0`;
   - `Test-Path` prints `False`.

## How to verify completion

Comment on [#48](https://github.com/jwh3times/speed-of-light/issues/48) with the step numbers that passed, plus the output of any that didn't. Open a `bug` issue for each failure. #48 closes when every step passed.

## Recovery

If a step leaves the service stuck, run this in an elevated terminal:

```powershell
sc.exe stop SpeedOfLight
sc.exe delete SpeedOfLight
Remove-Item -Recurse -Force "C:\Program Files\SpeedOfLight"
Remove-Item "$env:ProgramData\SpeedOfLight\config.toml", "$env:ProgramData\SpeedOfLight\startup-profile.toml" -ErrorAction SilentlyContinue
```

This is safe: the simulated install never changed your real GPU.
