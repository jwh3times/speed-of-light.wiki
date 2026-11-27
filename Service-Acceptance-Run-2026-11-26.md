# Service acceptance run (2026-11-26)

For [#35](https://github.com/jwh3times/speed-of-light/issues/35), from [#16](https://github.com/jwh3times/speed-of-light/issues/16). PR #37 merged before this run, at the maintainer's word, and shipped in v0.2.0, so this checks the release. This run checks the parts of the Windows service the hermetic tests can't reach. It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open.

**Access needed:** an elevated PowerShell terminal (right-click it, then **Run as administrator**). Everything below runs in that terminal unless a step says otherwise.

## Steps

1. **Get the release.** Download `speed-of-light-v0.2.0-windows-x64.zip` and `SHA256SUMS.txt` from the [v0.2.0 release](https://github.com/jwh3times/speed-of-light/releases/tag/v0.2.0) into one folder, then run this in it:

   ```powershell
   (Get-FileHash .\speed-of-light-v0.2.0-windows-x64.zip -Algorithm SHA256).Hash.ToLower()   # compare with SHA256SUMS.txt
   Expand-Archive .\speed-of-light-v0.2.0-windows-x64.zip -DestinationPath .
   cd .\speed-of-light-v0.2.0-windows-x64
   $env:Path = "$PWD;$env:Path"
   sol-service --version   # sol-service 0.2.0
   ```

   Or build `main` instead: `git switch main`, `git pull`, `cargo build --release`, then `$env:Path = "$PWD\target\release;$env:Path"`.

2. **Install it with simulated GPUs.**

   ```powershell
   sol-service install --simulate 1
   ```

   Expect `installed and started Speed of Light (SpeedOfLight)`, the binary under `C:\Program Files\SpeedOfLight`, and `simulated GPUs only: no real GPU is touched`.

3. **Check the registration.**

   ```powershell
   sc.exe qc SpeedOfLight
   sc.exe qfailure SpeedOfLight
   ```

   Expect:
   - `qc`: `START_TYPE: 2 AUTO_START`, `SERVICE_START_NAME: LocalSystem`, and a `BINARY_PATH_NAME` of `"C:\Program Files\SpeedOfLight\sol-service.exe" service ... --simulate 1 ...`.
   - `qfailure`: `RESET_PERIOD (in seconds): 86400` and three `RESTART` actions with delays of 2000, 2000 and 10000 ms.

4. **Talk to it** from any terminal, elevated or not: `sol status`. Expect `Simulated GPU 0` with live readings.

5. **Kill it and watch Windows restart it.**

   ```powershell
   Stop-Process -Name sol-service -Force
   Start-Sleep -Seconds 5
   Get-Service SpeedOfLight
   sol status
   Select-String "service started" "$env:ProgramData\SpeedOfLight\logs\sol-service.*.log"
   ```

   Expect the service `Running` again, `sol status` answering, and at least two `service started` lines in today's log.

6. **A console run refuses while the service runs.** Run `sol-service run` with no `--simulate`. Expect an immediate `the installed service is running; it already owns the GPUs...` and exit. If it starts instead, press **Ctrl+C** at once: it would have opened your real GPU, though only to hand its fans back to firmware. Then report it as a bug.

7. **Stop and start it from the Services console.**
   1. Open `services.msc`, find **Speed of Light**, and choose **Stop**.
   2. Run `sol status`. Expect `the service is installed but stopped: start it with sc start SpeedOfLight ...`.
   3. Choose **Start** in the console, and run `sol status` again. Expect the GPU again.

8. **Check the state folder's owner and ACL.**

   ```powershell
   (Get-Acl "$env:ProgramData\SpeedOfLight").Owner
   icacls "$env:ProgramData\SpeedOfLight"
   Get-ChildItem "$env:ProgramData\SpeedOfLight\logs"
   ```

   Expect:
   - the owner is `BUILTIN\Administrators`;
   - exactly `NT AUTHORITY\SYSTEM:(OI)(CI)(F)`, `BUILTIN\Administrators:(OI)(CI)(F)` and `BUILTIN\Users:(OI)(CI)(RX)`, with no `(I)` (inherited) entries;
   - one or more `sol-service.<date>.log` files.

9. **Uninstall it.**

   ```powershell
   sol-service uninstall
   ```

   Expect `removed the service`, `installed with --simulate: no real GPU to reset`, `removed C:\Program Files\SpeedOfLight`, and `kept the logs and the crash guard in ...`. The exit code (`$LASTEXITCODE`) should be `0`.

10. **Check the client's message** from any terminal: `sol status`. Expect `the service is not installed: run sol-service install from an elevated terminal ...`.

## How to verify completion

Comment on [#35](https://github.com/jwh3times/speed-of-light/issues/35) with the step numbers that passed, plus the output of any that didn't. Open a `bug` issue for each failure. #35 closes when every step passed.

## Recovery

If a step leaves the service stuck, run this in an elevated terminal:

```powershell
sc.exe stop SpeedOfLight
sc.exe delete SpeedOfLight
Remove-Item -Recurse -Force "C:\Program Files\SpeedOfLight"
```

This is safe: the simulated install never changed your real GPU. `%ProgramData%\SpeedOfLight` holds only logs and the crash guard. Delete it the same way if you want them gone.
