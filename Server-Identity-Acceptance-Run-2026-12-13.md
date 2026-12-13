# Server identity acceptance run (2026-12-13)

For [#126](https://github.com/jwh3times/speed-of-light/issues/126), from [#18](https://github.com/jwh3times/speed-of-light/issues/18) (ADR 0006). Before sending anything, `sol` and the GUI now read who owns the service's pipe. On the default pipe they trust only SYSTEM or Administrators; on a custom `--pipe` they also trust your own account. Anything else is an impostor: refused, with nothing sent. This run checks what the hermetic tests can't, because no unelevated test can create a pipe SYSTEM or Administrators owns:

- an unelevated `sol status` and GUI still connect to the installed LocalSystem service;
- an unelevated server on the default pipe is refused by `sol status` and shown as an impostor by the GUI;
- an elevated console session on the default pipe is still trusted;
- an unelevated console session on a custom pipe is trusted by its own user.

It uses **simulated GPUs only**: nothing here writes to your real GPU, so other tuning tools can stay open.

**Access needed:** one elevated PowerShell terminal (right-click it, then **Run as administrator**), called **Admin** below, and two ordinary ones, **User A** and **User B**. Start with the service not installed: `sol status` should say `the service is not installed`. If it is installed, run `sol-service uninstall` in Admin first.

Exact wording may differ slightly from the text below. A step passes when its output says the same thing.

## Steps

1. **Get a build with the check.** Use the first `v0.12.*` release (the #18 PR's merge) or later. Download its `speed-of-light-v0.12.<n>-windows-x64.zip` and `SHA256SUMS.txt` into one folder, then in **each** of the three terminals:

   ```powershell
   cd <that folder>
   (Get-FileHash .\speed-of-light-v0.12.<n>-windows-x64.zip -Algorithm SHA256).Hash.ToLower()   # once: compare with SHA256SUMS.txt
   Expand-Archive .\speed-of-light-v0.12.<n>-windows-x64.zip -DestinationPath .              # once
   cd .\speed-of-light-v0.12.<n>-windows-x64
   $env:Path = "$PWD;$env:Path"
   sol --version   # sol 0.12.<n>
   ```

   Or build `main` instead: `git switch main`, `git pull`, `cargo build --release`, then `$env:Path = "$PWD\target\release;$env:Path"` in each terminal.

2. **Install the service (Admin).**

   ```powershell
   sol-service install --simulate 1
   ```

   Expect it to install and start the service.

3. **An unelevated client trusts the installed service (User A).**

   ```powershell
   sol status; $LASTEXITCODE
   ```

   Expect the status of one simulated GPU and `0`.

4. **The GUI trusts it too (User A).** Run `sol-gui`. Expect the dashboard with one simulated GPU. Leave it open.

5. **Stop the service (Admin).**

   ```powershell
   Stop-Service SpeedOfLight
   ```

   Expect the GUI to show the service as stopped within a few seconds.

6. **Take the default pipe without elevation (User B).** Use a scratch state folder, since the installed one only administrators can write:

   ```powershell
   sol-service run --simulate 1 --state-dir $env:TEMP\sol-impostor
   ```

   Expect it to start and keep running. Leave it running: for this run it is the impostor.

7. **`sol` refuses it (Admin, then User A).** In **Admin**, to see that elevation changes nothing:

   ```powershell
   sol status; $LASTEXITCODE
   ```

   Expect `refused \\.\pipe\speed-of-light: the process serving it (PID <n>) runs as <your account>, not as SYSTEM or an administrator, so it isn't Speed of Light's service. Nothing was sent.`, nothing else (no `Caused by`), and `1`. Run the same in **User A**: the same message.

   Check the PID: `Get-Process -Id <n>` names `sol-service`.

8. **The GUI shows the impostor.** Within a few seconds the GUI shows **Something else is answering as the Speed of Light service.**, with *Process <n>, running as <your account>, holds the service's pipe, so the service can't start while it runs*, and Task Manager's Details tab to end it. Expect no *Install the service* button, no GPU, and its controls disabled.

9. **The real service can't start meanwhile (Admin).**

   ```powershell
   Start-Service SpeedOfLight; Get-Service SpeedOfLight
   ```

   Expect it to fail or not stay running, because the name is taken. Then `Stop-Service SpeedOfLight` so its recovery restarts stop.

10. **The GUI connects once the impostor is gone.** In **User B**, press **Ctrl+C**. In **Admin**: `Start-Service SpeedOfLight`. Expect the GUI to show the dashboard again by itself, and `sol status` in User A to work. Quit the GUI.

11. **An elevated console session on the default pipe is trusted (Admin, then User A).** In Admin: `Stop-Service SpeedOfLight`, then:

    ```powershell
    sol-service run --simulate 1 --state-dir $env:TEMP\sol-elevated
    ```

    In **User A**: `sol status; $LASTEXITCODE`. Expect one simulated GPU and `0`. Press **Ctrl+C** in Admin.

12. **An unelevated console session on a custom pipe is trusted by its own user (User B, then User A).** Run this from PowerShell (Git Bash mangles the backslashes):

    ```powershell
    sol-service run --simulate 1 --pipe \\.\pipe\sol-dev --state-dir $env:TEMP\sol-impostor
    ```

    In **User A**: `sol --pipe \\.\pipe\sol-dev status; $LASTEXITCODE`. Expect one simulated GPU and `0`. Press **Ctrl+C** in User B.

13. **Uninstall (Admin).**

    ```powershell
    sol-service uninstall
    sol status
    ```

    Expect the uninstall to finish, then `sol status` to say the service is not installed. Delete `$env:TEMP\sol-impostor` and `$env:TEMP\sol-elevated` if you like.

## Done when

Every step above passed, recorded as a comment on [#126](https://github.com/jwh3times/speed-of-light/issues/126) with any failures (each becomes a `bug` issue), and the service is uninstalled.

**Recovery:** if a console `sol-service run` is left running, end it with Ctrl+C or `Stop-Process -Name sol-service` (only while the installed service is stopped). If the service won't start after step 9, make sure no console run holds the pipe, then `Start-Service SpeedOfLight`, or uninstall and install again.
