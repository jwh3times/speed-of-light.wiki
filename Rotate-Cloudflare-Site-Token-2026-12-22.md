# Rotate the download site's deployment token

[Rotation issue](https://github.com/jwh3times/speed-of-light/issues/202) · [Initial setup](https://github.com/jwh3times/speed-of-light/issues/197) · [Release workflow](https://github.com/jwh3times/speed-of-light/pull/200)

The repository maintainer needs Cloudflare account token administration and GitHub repository admin access. The original credential expires on **March 22, 2027**. Start early enough to verify the replacement before expiry.

1. In GitHub **Settings → Environments → site**, confirm selected branches and tags lists only the branch `main`. Stop and correct any broader access before updating secrets.
2. In the same Cloudflare account, open **Settings → Access management → Account API tokens**. Choose **Create token → Start from scratch**. Give the replacement a distinct name. Select only **Workers Scripts → Edit** on this account. Use a 90-day lifetime and review the exact expiry date. The GitHub-hosted runners use changing IPs. Verify the scope before creating the token.
3. Leave the existing token active during verification. In a private terminal, run the first command below and enter the new value at the prompt. Run the second to check the updated timestamp. Keep the account ID and the public Web Analytics token unchanged.

```powershell
gh secret set CLOUDFLARE_API_TOKEN --env site -R jwh3times/speed-of-light
gh secret list --env site -R jwh3times/speed-of-light
```

4. Verify the next release's **Deploy download site** job, including its deployment step and the live tag. If needed, retry just the latest release's site job using its numeric ID with `gh run rerun --job JOB_ID -R jwh3times/speed-of-light`. A stale-tag skip does not verify the credential. If authentication fails, check the account and scope and correct the secret before retrying.
5. Once the new token has worked, revoke only the superseded token in Cloudflare. Confirm the new one is active. File the next rotation follow-up using its actual expiry. Record the run link, revocation and next deadline in [#202](https://github.com/jwh3times/speed-of-light/issues/202). Never include secret values or account identifiers.
