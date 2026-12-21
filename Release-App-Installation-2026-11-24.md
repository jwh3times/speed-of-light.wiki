# Release App installation

**Done 2026-11-24** · [Issue #1](https://github.com/jwh3times/speed-of-light/issues/1) · [Human to-do](human-todo)

The [bootstrap PR](https://github.com/jwh3times/speed-of-light/pull/3) shipped as [v0.1.0](https://github.com/jwh3times/speed-of-light/releases/tag/v0.1.0). The [v0.24.3 release run](https://github.com/jwh3times/speed-of-light/actions/runs/50874847797) also completed successfully.

## Verify the installation

The repository owner can check the installation without changing access.

1. In the repository settings, find the installed GitHub Apps and confirm that `release-stamper` is listed.
2. In the App installation settings, check that repository access includes `speed-of-light`. If access is missing, ask the installation owner to restore access for this repository.
3. Open the latest [Release run](https://github.com/jwh3times/speed-of-light/actions/workflows/release.yml) on `main`. In the `tag` job, check that **Create release App token** succeeded and that the release tag points to the merge.

If the installation is present but token creation fails, check the [release environment secret](Release-App-Environment-Secret-2026-11-24) and the [merging guide](https://github.com/jwh3times/speed-of-light/blob/main/docs/agents/merging.md).
