# Prepare the download site

Setup completed on 2026-12-22 with the [v0.24.7 deployment](https://github.com/jwh3times/speed-of-light/actions/runs/51087348178/job/157752571291). For routine renewals, follow the [token rotation guide](Rotate-Cloudflare-Site-Token-2026-12-22).

For the repository maintainer with Cloudflare account administration and GitHub repository admin access. [Setup issue](https://github.com/jwh3times/speed-of-light/issues/197) · [Release integration](https://github.com/jwh3times/speed-of-light/issues/165)

1. Choose or create a Cloudflare account. Under Workers & Pages confirm the [workers.dev subdomain](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/). Create one if needed. Avoid renaming a subdomain other Workers already use. Confirm that the Worker name `speed-of-light` is available. The public host will be `speed-of-light.<subdomain>.workers.dev`.
2. If the hostname is missing from Cloudflare Web Analytics, choose **Add a site** and register it using [manual setup](https://developers.cloudflare.com/web-analytics/get-started/). If the public analytics token changes, update only the token in `data-cf-beacon` in `site/index.html` through a reviewed PR. Keep all deploy credentials out of the repository. Run `node scripts/site.mjs check` and include the change in the release being deployed.
3. From Cloudflare's [API token settings](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/), create a custom token limited to **Account → Workers Scripts → Edit** on that one account. Keep it in a secret manager and obtain the account ID from the same account. Avoid broad template grants.
4. In GitHub **Settings → Environments**, create or inspect `site`. Under **Deployment branches and tags**, choose **Selected branches and tags** and add only a branch rule for `main`. Verify there are no tag rules or other branches. Do this before adding secrets, even if Actions already created the environment.
5. In a private terminal, run each command and enter the corresponding value at the prompt. Keep these names exclusive to the environment. Check the names with the last command.

```powershell
gh secret set CLOUDFLARE_API_TOKEN --env site -R jwh3times/speed-of-light
gh secret set CLOUDFLARE_ACCOUNT_ID --env site -R jwh3times/speed-of-light
gh secret list --env site -R jwh3times/speed-of-light
```

6. Record the policy, permission scope and analytics PR link in the setup issue. Never paste credentials, identifiers or screenshots containing values. Close it when all setup checks pass. The next packaged release runs **Deploy download site**. If the latest release already contains the correct page but deployment failed, correct the setup and retry just that job with `gh run rerun --job JOB_ID -R jwh3times/speed-of-light`. Use the numeric job ID in its Actions URL. A retry uses the same tag, so page changes require a new release.
7. Once the job summary confirms deployment, continue with [live verification](Verify-Download-Site-2026-12-21).
