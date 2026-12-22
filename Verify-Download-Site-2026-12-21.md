# Check the live download and repository profile

On 2026-12-22 the [v0.24.7 deployment](https://github.com/jwh3times/speed-of-light/actions/runs/51087348178/job/157752571291) published the [download page](https://speed-of-light.jerryholland00.workers.dev/). The downloaded ZIP matched the page and release checksums. The private-window check with JavaScript disabled and the repository profile updates remain open. If a newer release has shipped, repeat the checksum comparison for that release.

[Verification issue](https://github.com/jwh3times/speed-of-light/issues/198) · [Release integration](https://github.com/jwh3times/speed-of-light/issues/165) · [Setup prerequisite](https://github.com/jwh3times/speed-of-light/issues/197)

1. The repository maintainer needs admin access. Finish [Cloudflare setup](Cloudflare-Site-Setup-2026-12-21) first. Wait until the latest release's **Deploy download site** job reports deployment in its summary. A green release alone is insufficient. Copy the HTTPS URL from the Wrangler log.
2. Open the URL in a private browser window. Check that the button shows the latest tag, links directly to the Windows x64 ZIP under that tag and still works with JavaScript disabled. Confirm the page shows all 64 checksum digits. Compare against the release assets in PowerShell from a fresh download folder.

```powershell
$repo = 'jwh3times/speed-of-light'
$tag = gh release view -R $repo --json tagName --jq .tagName
$zip = "speed-of-light-$tag-windows-x64.zip"
"https://github.com/$repo/releases/download/$tag/$zip"
gh release download $tag -R $repo --pattern SHA256SUMS.txt --pattern $zip
Get-Content SHA256SUMS.txt
(Get-FileHash -Algorithm SHA256 -LiteralPath $zip).Hash.ToLowerInvariant()
```

3. Stop on any mismatch. Confirm the release tag and deployment summary, check whether a newer release is still packaging, then follow [setup recovery](Cloudflare-Site-Setup-2026-12-21). Keep the profile unchanged until verification passes.
4. Run the following from the same PowerShell session. Enter the verified HTTPS site URL at the prompt. Confirm both returned fields match.

```powershell
$url = Read-Host 'Verified public HTTPS URL'
gh repo edit $repo --homepage $url --description 'Open-source GPU monitoring, fan control and tuning for Windows. Checks what the driver applied. NVIDIA support in pre-alpha.'
gh repo view $repo --json description,homepageUrl
```

5. In repository **Settings → General → Social preview → Edit**, upload [the kit's GitHub image](https://github.com/jwh3times/speed-of-light/blob/main/assets/brand/kit/campaign/github.png) from `assets/brand/kit/campaign/github.png`. Follow [GitHub's preview instructions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview). Reload settings to confirm the image and check the About section on the repository home page.
6. Record the public URL, release tag, successful job link, checksum match and profile checks in [#198](https://github.com/jwh3times/speed-of-light/issues/198). Close it only after all checks pass. Omit credentials and account identifiers.
