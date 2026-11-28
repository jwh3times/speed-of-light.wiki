# Owner-only docs for the service config (2026-11-27)

For [#47](https://github.com/jwh3times/speed-of-light/issues/47), from [#17](https://github.com/jwh3times/speed-of-light/issues/17). Two `owner-only` documents are stale now that the installed service takes its settings from an administrator-owned service config, `%ProgramData%\SpeedOfLight\config.toml`. The text below is a suggestion: change it as you see fit.

**Access needed:** push to a branch and open a PR in `jwh3times/speed-of-light`. Do this after the #17 PR merges, so the docs describe `main`.

## Steps

1. Branch from `main`: `git switch -c docs/owner-docs-service-config`. A docs-only change needs no issue.
2. **`docs/PRD.md`, §7.2:** change the TUN-4 status from `Done (core), config file planned` to:

   > Done (the service config's `max_power_percent`, `max_core_offset_mhz` and `max_memory_offset_mhz`; they bind the startup profile and every request)

3. **`docs/PRD.md`, PRO-3:** the startup profile stays its own file (`--startup-profile`); the service config holds the policy and the service's settings, not the profile. Change the status to:

   > Done (`--startup-profile` on `run` and `install`; the installed service applies an administrator-owned copy)

4. **`SECURITY.md`, "Threat model", the "Admin-owned state" bullet:** it says the service trusts only the startup profile kept there. Replace its last two sentences with:

   > The service reads its service config and its startup profile only from the copies kept there. A startup profile a non-administrator could change is skipped. A service config a non-administrator could change, or that can't be read or parsed, blocks every write except a return to stock (`sol reset`, `sol fan auto`) until it is fixed, so a tampered file can't lift the policy caps. See ADR 0002 and [ADR 0003](https://github.com/jwh3times/speed-of-light/blob/main/docs/adr/0003-a-bad-service-config-blocks-every-write.md).

   The pipe DACL bullet stays accurate. Who may send writing requests over the pipe, and so who may send a per-request `allow_unverified`, is still open in [#34](https://github.com/jwh3times/speed-of-light/issues/34).

5. Open the PR. `/open-pr` handles the changelog fragment.

## How to verify completion

The PR is merged, and on `main` `docs/PRD.md` shows TUN-4 done without "config file planned", PRO-3 no longer says a config file is planned, and `SECURITY.md`'s "Admin-owned state" bullet covers the service config. Otherwise, a comment on #47 says why either stays as it is. Then close #47.
