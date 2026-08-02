# Portfolio Hugo

Bilingual CV portfolio (Vietnamese and English), ready for GitHub Pages.

## Customize

Edit personal information, experience, skills, projects, and Vietnamese CV content in [hugo.yaml](hugo.yaml). Edit English content in [data/en.yaml](data/en.yaml). Update `baseURL` only if needed; the GitHub Pages workflow sets the deployment URL automatically.

## Run locally

```powershell
hugo server -D
```

Open `http://localhost:1313/` for Vietnamese or `http://localhost:1313/en/` for English.

## Deploy to GitHub Pages

Push to the `main` branch and choose **GitHub Actions** under **Settings → Pages → Build and deployment**. The included workflow builds and deploys the site automatically.
