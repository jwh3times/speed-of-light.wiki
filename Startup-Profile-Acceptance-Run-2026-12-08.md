# Startup profile acceptance run (2026-12-08)

For [#78](https://github.com/jwh3times/speed-of-light/issues/78), from [#63](https://github.com/jwh3times/speed-of-light/issues/63). This run checks the parts of `sol-service set-startup-profile` that the hermetic tests can't reach, because they need an elevated terminal and an installed service:

- refusing when the service isn't installed;
- a missing or invalid file changing nothing;
- a good file replacing the startup profile in a folder only administrators own, and taking effect only at the next start;
- `--clear` removing it;
- from v0.11.0 ([#106](https://github.com/jwh3times/speed-of-light/issues/106)), `sol status` showing a change at once as what the next start applies, which means the running service reads its stored copy back as trusted (only administrators can change it). The hermetic tests can't check that, because a test's own files are never administrator-owned. On an older build, skip the checks marked **v0.11.0+**.

The unelevated refusal was already checked by hand: both forms print the "needs an elevated terminal" message and exit 1.

It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open.

**Access needed:** an elevated PowerShell terminal (right-click it, then **Run as administrator**). Everything below runs in that terminal unless a step says otherwise. Start with the service not installed: `sol status` should say `the service is not installed`. If it is installed, run `sol-service uninstall` first.

Exact wording may differ slightly from the text below. A step passes when its output says the same thing.

## Steps

1. **Get a build with `set-startup-profile`.** Use the [v0.7.0 release](https://github.com/jwh3times/speed-of-light/releases/tag/v0.7.0), the #63 PR's merge, or later. Download `speed-of-light-v0.7.0-windows-x64.zip` and `SHA256SUMS.txt` into one folder, then run this in that folder:

   ```powershell
   (Get-FileHash .\speed-of-light-v0.7.0-windows-x64.zip -Algorithm SHA256).Hash.ToLower()   # compare with SHA256SUMS.txt
   Expand-Archive .\speed-of-light-v0.7.0-windows-x64.zip -DestinationPath .
   cd .\speed-of-light-v0.7.0-windows-x64
   $env:Path = "$PWD;$env:Path"
   sol-service --version   # sol-service 0.7.0
   sol-service set-startup-profile --help
   ```

   To include the **v0.11.0+** checks, use the first `v0.11.*` release instead (the version in the file names changes to match).

   Or build `main` instead: `git switch main`, `git pull`, `cargo build --release`, then `$env:Path = "$PWD\target\release;$env:Path"`.

   Expect the help to describe `[FILE]` and `--clear`, and to say nothing is applied now.

2. **Write the test files** in a scratch folder:

   ```powershell
   mkdir $env:TEMP\sol-startup-run; cd $env:TEMP\sol-startup-run
   Set-Content first.toml "schema = 1`nname = `"First`"`n[fan]`nmode = `"auto`""
   Set-Content second.toml "schema = 1`nname = `"Second`"`n[fan]`nmode = `"auto`""
   Set-Content typo.toml "schema = 1`nname = `"Typo`"`nfan_speed = 50"
   Set-Content too-much.toml "schema = 1`nname = `"Too much`"`n[power]`npercent = 500"
   ```

3. **It refuses while the service isn't installed.**

   ```powershell
   sol-service set-startup-profile .\first.toml; $LASTEXITCODE
   Test-Path "$env:ProgramData\SpeedOfLight\startup-profile.toml"
   ```

   Expect an error saying the service isn't installed and naming `sol-service install --startup-profile <file>`, a non-zero exit code, and `False`.

4. **Install with the first profile.**

   ```powershell
   sol-service install --simulate 1 --startup-profile .\first.toml
   sol status
   ```

   Expect:
   - a ``startup profile: copied from ...first.toml (change it with `sol-service set-startup-profile`)`` line in the install summary;
   - a `startup profile: First, ...` line in `sol status` (with simulated GPUs, `applied`).

5. **A bad file changes nothing.**

   ```powershell
   sol-service set-startup-profile .\nowhere.toml; $LASTEXITCODE
   sol-service set-startup-profile .\typo.toml; $LASTEXITCODE
   sol-service set-startup-profile .\too-much.toml; $LASTEXITCODE
   Get-Content "$env:ProgramData\SpeedOfLight\startup-profile.toml"
   ```

   Expect:
   - `reading ...nowhere.toml: ...` (the file isn't there), then `checking ...typo.toml: ...` naming the unknown field `fan_speed`, then `checking ...too-much.toml: ...` naming `power.percent = 500 must be in (0, 200]`, each with a non-zero exit code;
   - the stored file still holds `name = "First"`.

6. **A good file replaces it, and only at the next start.**

   ```powershell
   sol-service set-startup-profile .\second.toml
   sol status
   Get-Content "$env:ProgramData\SpeedOfLight\startup-profile.toml"
   (Get-Acl "$env:ProgramData\SpeedOfLight").Owner
   icacls "$env:ProgramData\SpeedOfLight"
   icacls "$env:ProgramData\SpeedOfLight\startup-profile.toml"
   ```

   Expect:
   - `the startup profile is now a copy of ...second.toml (editing the original later changes nothing); the service applies it when it next starts, and nothing changes now`;
   - `sol status` still says `startup profile: First, ...`: nothing was applied;
   - **v0.11.0+:** the next line of `sol status` reads `at the next start: Second (set since this start)`. If it says `REJECTED` instead, the service doesn't trust its own stored copy: that's a failure;
   - the stored file holds `name = "Second"`;
   - the folder's owner is `BUILTIN\Administrators`;
   - on both the folder and the file, `NT AUTHORITY\SYSTEM` and `BUILTIN\Administrators` have full control (`F`) and `BUILTIN\Users` only read (`RX` or `R`), with nothing marked `(I)` inherited and no other user or group.

   Then restart the service and check it took the new one:

   ```powershell
   Restart-Service SpeedOfLight
   sol status
   ```

   Expect `startup profile: Second, ...` (**v0.11.0+:** with no `at the next start` line, since the next start is this one again).

7. **Editing the original changes nothing.**

   ```powershell
   Add-Content .\second.toml "# edited after setting it"
   Get-Content "$env:ProgramData\SpeedOfLight\startup-profile.toml"
   ```

   Expect the stored copy without the `# edited after setting it` line.

8. **`--clear` removes it.**

   ```powershell
   sol-service set-startup-profile --clear
   Test-Path "$env:ProgramData\SpeedOfLight\startup-profile.toml"
   sol status
   sol-service set-startup-profile --clear
   Restart-Service SpeedOfLight
   sol status
   ```

   Expect:
   - `removed the startup profile: from its next start, the service applies none`, then `False`;
   - the first `sol status` still says `startup profile: Second, ...`, and (**v0.11.0+**) its next line reads `at the next start: none (cleared since this start)`;
   - the second `--clear` says `there was no startup profile to remove` and succeeds;
   - after the restart, `startup profile: none`, with no `at the next start` line.

9. **Neither or both is refused.**

   ```powershell
   sol-service set-startup-profile; $LASTEXITCODE
   sol-service set-startup-profile .\first.toml --clear; $LASTEXITCODE
   ```

   Expect a usage error each time (a missing `<FILE>`, then `--clear` that can't be used with `[FILE]`), and exit code `2`.

10. **Uninstall.**

    ```powershell
    sol-service uninstall
    sol status
    ```

    Expect `sol status` to say `the service is not installed`. Remove the scratch folder with `Remove-Item -Recurse $env:TEMP\sol-startup-run` if you like.

## Done when

Every check above passed. Record the result as a comment on [#78](https://github.com/jwh3times/speed-of-light/issues/78), with any failures; each failure becomes a `bug` issue.

## Recovery

- If a step leaves the service installed, `sol-service uninstall` from an elevated terminal removes it. With `--simulate 1`, uninstall touches no real GPU.
- If `startup-profile.toml` is left behind with the wrong content, `sol-service set-startup-profile --clear`, or `sol-service uninstall` then a fresh install, puts it right.
