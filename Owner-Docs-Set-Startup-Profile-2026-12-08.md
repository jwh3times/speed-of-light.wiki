# Owner-only docs for set-startup-profile (2026-12-08)

For [#79](https://github.com/jwh3times/speed-of-light/issues/79), from [#63](https://github.com/jwh3times/speed-of-light/issues/63). Two `owner-only` documents predate `sol-service set-startup-profile <file>` / `--clear`, which lets an administrator change or clear the installed service's startup profile without reinstalling. Both are still accurate; the text below is a suggestion, so change it as you see fit or leave either as it is.

**Access needed:** push to a branch and open a PR in `jwh3times/speed-of-light`. Do this after the #63 PR merges, so the docs describe `main`. The PRD edit can share a PR with [#73](https://github.com/jwh3times/speed-of-light/issues/73) ([Owner-Docs-GUI-Skeleton-2026-12-08](Owner-Docs-GUI-Skeleton-2026-12-08)).

## Steps

1. Branch from `main`: `git switch -c docs/owner-docs-set-startup-profile`. A docs-only change needs no issue.
2. **`docs/PRD.md`, PRO-3:** change the status to:

   > Done (`--startup-profile` on `run` and `install`, and `sol-service set-startup-profile <file>` / `--clear` to change or clear it without reinstalling, which the GUI's *Use at startup* and *Clear startup profile* run through one administrator prompt (#67); the installed service applies an administrator-owned copy)

3. **`SECURITY.md`, "Threat model", the "Admin-owned state" bullet:** its first sentence names only `install`. Replace it with:

   > `install` and `sol-service set-startup-profile` (both elevated) make Administrators the owner of `%ProgramData%\SpeedOfLight` and give it a protected ACL (SYSTEM and Administrators full control, Users read, nothing inherited), even if a standard user created the folder first.

   The rest of the bullet stays.

4. Open the PR. `/open-pr` handles the changelog fragment.

## How to verify completion

The PR is merged, and on `main` PRO-3 and the "Admin-owned state" bullet name `set-startup-profile`. Otherwise, a comment on #79 says why either stays as it is. Then close #79.
