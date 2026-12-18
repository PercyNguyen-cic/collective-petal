# How to deploy a GitHub repo to Neocities (do this once per site)

1. **Put the site files in a `public/` folder.** Only that folder is uploaded.
2. **Add the workflow file** at `.github/workflows/deploy.yml` (copy it from this repo).
3. **Get a Neocities API key:** neocities.org > Settings > your site > API tab
   (or `https://neocities.org/settings/YOUR-SITE-NAME#api_key`) > Generate API key.
   Never paste it in chats, files or commits.
4. **Save it in GitHub:** repo > Settings > Secrets and variables > Actions >
   New repository secret. Name: `NEOCITIES_API_TOKEN`. Value: the key.
5. **Push to `main`.** Check the Actions tab. Green tick = live on Neocities.
   If it fails, open the run to read the error. A wrong key or an unsupported
   file type in `public/` are the usual causes.

To redeploy without changing anything: Actions > Deploy to Neocities > Run workflow.
