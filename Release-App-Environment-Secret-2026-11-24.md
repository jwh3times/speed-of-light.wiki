# Release App private key

**Done 2026-11-24** · [Issue #2](https://github.com/jwh3times/speed-of-light/issues/2) · [Human to-do](human-todo)

The [bootstrap PR](https://github.com/jwh3times/speed-of-light/pull/3) shipped as [v0.1.0](https://github.com/jwh3times/speed-of-light/releases/tag/v0.1.0). The [v0.24.3 release run](https://github.com/jwh3times/speed-of-light/actions/runs/50874847797) also completed successfully.

The original issue describes the bootstrap setup. The [workflow change](https://github.com/jwh3times/speed-of-light/commit/b6bc4a13770a675e4cbe39a20d2565f2af524c04) moved the tag job to the `release` environment. The current [release configuration](https://github.com/jwh3times/speed-of-light/blob/main/docs/agents/releases.md) keeps the private key in that environment.

## Verify the current setup

Only the repository owner or an authorized administrator should manage this credential.

1. Confirm the [App installation](Release-App-Installation-2026-11-24) includes this repository.
2. In the repository settings, open **Environments** and select **release**. Confirm that only `main` can deploy and that the environment secrets list includes `RELEASE_APP_PRIVATE_KEY`. Check the name only.
3. In the latest [Release run](https://github.com/jwh3times/speed-of-light/actions/workflows/release.yml) on `main`, confirm that **Create release App token** succeeded in the `tag` job.

If the key is stale, the owner can restore the current key from the approved secret store to the `release` environment and follow the [recovery instructions](https://github.com/jwh3times/speed-of-light/blob/main/docs/agents/merging.md). Keep credential values out of issues, logs and wiki pages.
