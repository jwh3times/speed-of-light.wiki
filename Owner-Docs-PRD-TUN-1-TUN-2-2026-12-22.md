# Owner-only docs: PRD TUN-1 and TUN-2 after hardware verification (2026-12-22)

For [#206](https://github.com/jwh3times/speed-of-light/issues/206). `docs/PRD.md` is yours to edit. TUN-1 and TUN-2 still say "awaiting hardware verification", but `compat/matrix.toml` has had both verified on Ampere with driver 621.47 since v0.10.7 ([#14](https://github.com/jwh3times/speed-of-light/issues/14), report [#96](https://github.com/jwh3times/speed-of-light/issues/96)). The text below is a suggestion. Change it as you like.

## Steps

1. Update `main` and branch (or reuse a branch for [#79](https://github.com/jwh3times/speed-of-light/issues/79), [#112](https://github.com/jwh3times/speed-of-light/issues/112), [#116](https://github.com/jwh3times/speed-of-light/issues/116), [#127](https://github.com/jwh3times/speed-of-light/issues/127), [#133](https://github.com/jwh3times/speed-of-light/issues/133) or [#205](https://github.com/jwh3times/speed-of-light/issues/205), which edit the same file):

   ```powershell
   git switch main
   git pull
   git switch -c docs/206-prd-tun-1-tun-2
   ```

2. In `docs/PRD.md`, find the `| TUN-1 |` and `| TUN-2 |` rows. In both, replace the status `Implemented; awaiting hardware verification`. For example:

   ```markdown
   Done; verified on Ampere with driver 621.47 (#14), other architectures wait on testers (#15)
   ```

3. Check the docs: `node scripts/check-docs.mjs`. Expect it to pass.

4. Commit, then open a docs-only PR with `/open-pr` (or by hand, its body opening with `Closes #206`).

## Done when

The PR is merged, both rows agree with `compat/matrix.toml`, and the docs check passes. Record the PR's number as a comment on [#206](https://github.com/jwh3times/speed-of-light/issues/206), or say there why the PRD stays as it is.
