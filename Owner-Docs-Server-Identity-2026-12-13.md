# Owner-only docs: server identity (2026-12-13)

For [#127](https://github.com/jwh3times/speed-of-light/issues/127), from [#18](https://github.com/jwh3times/speed-of-light/issues/18) (ADR 0006, `docs/adr/0006-clients-trust-only-an-admin-owned-pipe.md`). `SECURITY.md` and `docs/PRD.md` are yours to edit. With #18 merged, `sol` and the GUI check who owns the service's pipe before sending anything, but both documents still describe that check as missing. The text below is a suggestion. Change it as you like.

## Steps

1. Update `main` and branch (or reuse a branch for [#79](https://github.com/jwh3times/speed-of-light/issues/79), [#112](https://github.com/jwh3times/speed-of-light/issues/112) or [#116](https://github.com/jwh3times/speed-of-light/issues/116), which edit the same files):

   ```powershell
   git switch main
   git pull
   git switch -c docs/127-server-identity
   ```

2. In `SECURITY.md`, under **Threat model**, add a bullet after **Anti-squatting**:

   ```markdown
   - **Server identity.** Before a client sends anything, even its handshake, it reads the owner of
     the pipe it opened. On `\\.\pipe\speed-of-light` it goes on only if SYSTEM or Administrators
     owns the pipe, which no non-administrator can arrange. A custom `--pipe` (a console session)
     may also be owned by the client's own account. Anything else is an impostor: a non-admin
     process that took the name while the service was stopped, another user's process, or a
     low-privilege service account. The client refuses it, sends nothing, and names its PID and
     account. An elevated server owns its pipe as Administrators explicitly, whatever the local
     default-owner policy says. Clients open the pipe for identification only, so a server can't
     act as the client, even an elevated one. A process running as an administrator or as SYSTEM
     can pass the check, but such an attacker already controls the machine and is out of scope.
     An external client that opens the pipe itself must run the same check before sending
     anything. See [ADR 0006](docs/adr/0006-clients-trust-only-an-admin-owned-pipe.md).
   ```

3. In `SECURITY.md`, under **Known gaps**, delete the first bullet, which starts "Clients don't yet verify that the process serving the pipe is the genuine, elevated service" and ends "Tracked in #18." Keep "Release binaries aren't signed yet."

4. In `docs/PRD.md`, find the `| INT-3 |` row: `| INT-3 | Clients verify the pipe server's identity | P1 | Planned |`. Change its status. For example: `Done: clients trust only a pipe SYSTEM or Administrators owns, or on a console session's pipe their own account (#18, ADR 0006)`.

5. Check the docs: `node scripts/check-docs.mjs`. Expect it to pass.

6. Commit, then open a docs-only PR with `/open-pr` (or by hand, its body opening with `Closes #127`).

## Done when

The PR is merged. `SECURITY.md` says what clients check and no longer lists it under Known gaps, PRD INT-3 says it is done, and the docs check passes. Record the PR's number as a comment on [#127](https://github.com/jwh3times/speed-of-light/issues/127), or say there why either document stays as it is.
