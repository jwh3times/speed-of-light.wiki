# Owner-only docs for the Windows service (2026-11-26)

For [#36](https://github.com/jwh3times/speed-of-light/issues/36), from [#16](https://github.com/jwh3times/speed-of-light/issues/16). Two `owner-only` documents are stale now that `sol-service` installs as a LocalSystem Windows service. The text below is a suggestion: change it as you see fit.

**Access needed:** push to a branch and open a PR in `jwh3times/speed-of-light`. Do this after the #16 PR merges, so the docs describe `main`.

## Steps

1. Branch from `main`: `git switch -c docs/owner-docs-windows-service`. A docs-only change needs no issue.
2. **`docs/PRD.md`, §7.4:** change the SAF-4 status from `Planned (M1)` to `Done`.
3. **`docs/PRD.md`, §7.6:** change the PRO-3 status from `Done (CLI flag); config file planned` to:

   > Done (`--startup-profile` on `run` and `install`; the installed service applies an administrator-owned copy); config file planned (#17)

4. **`SECURITY.md`, "Threat model":** add these two bullets beside the pipe ones:

   > - **Admin-only binary.** `sol-service install` registers the service as LocalSystem and points it at a copy of `sol-service.exe` in `%ProgramFiles%\SpeedOfLight`, never at the folder it was run from, so a standard user can't replace what the service runs.
   > - **Admin-owned state.** `install` makes Administrators the owner of `%ProgramData%\SpeedOfLight` and gives it a protected ACL (SYSTEM and Administrators full control, Users read, nothing inherited), even if a standard user created the folder first. The service applies its startup profile only from the copy kept there, and skips it if a non-administrator could change it. See ADR 0002.

   The pipe DACL bullet stays accurate. Who may send writing requests over the pipe is still open in [#34](https://github.com/jwh3times/speed-of-light/issues/34).

5. Open the PR. `/open-pr` handles the changelog fragment.

## How to verify completion

The PR is merged, and on `main` `docs/PRD.md` shows SAF-4 as done and `SECURITY.md` has both bullets. Otherwise, a comment on #36 says why either stays as it is. Then close #36.
